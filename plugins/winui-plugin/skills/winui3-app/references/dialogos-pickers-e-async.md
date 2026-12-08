# Diálogos, pickers e async

## ContentDialog

**O WinUI só permite um `ContentDialog` aberto por vez na janela** — abrir um segundo lança exceção. Centralizar todos os diálogos numa fila:

```csharp
private readonly SemaphoreSlim _filaDialogos = new(1, 1);

private async Task<ContentDialogResult> MostrarDialogoAsync(ContentDialog dialogo)
{
    await _filaDialogos.WaitAsync();
    try
    {
        dialogo.XamlRoot = grdRaiz.XamlRoot;
        dialogo.Style ??= (Style)Application.Current.Resources["DefaultContentDialogStyle"];
        dialogo.RequestedTheme = grdRaiz.ActualTheme;
        return await dialogo.ShowAsync();
    }
    finally
    {
        _filaDialogos.Release();
    }
}

public Task AvisarAsync(string titulo, string mensagem) => MostrarDialogoAsync(new ContentDialog
{
    Title = titulo,
    Content = new ScrollViewer
    {
        MaxHeight = 420,
        Content = new TextBlock { Text = mensagem, TextWrapping = TextWrapping.Wrap, IsTextSelectionEnabled = true },
    },
    CloseButtonText = Textos.Obter("Ok"),
    DefaultButton = ContentDialogButton.Close,
});
```

- Sempre: `XamlRoot`, `DefaultContentDialogStyle`, `RequestedTheme` do raiz e `DefaultButton`.
- Com várias janelas: um semáforo por janela (`ConditionalWeakTable<Window, SemaphoreSlim>`).
- Helpers típicos: `AvisarAsync`, `PerguntarSimNaoAsync`, `PerguntarSalvarAsync` (Salvar / Não salvar / Cancelar → enum).
- O diálogo de erro inesperado captura a própria falha (não pode entrar em laço).
- Diálogo largo: sobrescrever recursos no próprio diálogo — `<x:Double x:Key="ContentDialogMaxWidth">900</x:Double>`.

### Dentro de um diálogo, nunca abrir outro

- Confirmação → `Flyout` ancorado no botão (`flyConfirmarRemocao.ShowAt(btnRemover)`).
- Erro → `InfoBar` dentro do próprio diálogo.
- Botão que **não fecha** o diálogo (ex.: "Copiar" no "Sobre"): tratar `PrimaryButtonClick` com `args.Cancel = true` e dar retorno mudando o texto do próprio botão. Chamar `AvisarAsync` dali **trava** (a fila de diálogos está ocupada).

### Botão primário assíncrono (validar antes de fechar)

```csharp
private async void dlgLogin_PrimaryButtonClick(ContentDialog sender, ContentDialogButtonClickEventArgs args)
{
    var adiamento = args.GetDeferral();
    try { args.Cancel = !await ViewModel.ConectarAsync(); }   // erros viram InfoBar no diálogo
    finally { adiamento.Complete(); }
}
```

### Formulários em diálogo

`TextBox.Header` para o rótulo; `NumberBox` com `SpinButtonPlacementMode.Hidden`, `ValidationMode.InvalidInputOverwritten`, `DecimalFormatter` com `IncrementNumberRounder` e `double.NaN` representando vazio; foco no primeiro campo no `Opened`.

## Pickers (Windows App SDK)

Usar os pickers **novos** do Windows App SDK, que recebem o `AppWindow.Id` — **sem** `InitializeWithWindow`/HWND:

```csharp
using Microsoft.Windows.Storage.Pickers;

var picker = new FileOpenPicker(AppWindow.Id) { FileTypeFilter = { ".mp3", ".flac" } };
var arquivos = await picker.PickMultipleFilesAsync();          // resultados têm .Path (string)

var pasta = await new FolderPicker(AppWindow.Id) { SuggestedFolder = ultimaPasta }.PickSingleFolderAsync();

var salvar = new FileSavePicker(AppWindow.Id)
{
    SuggestedFolder = Path.GetDirectoryName(caminhoAtual),
    SuggestedFileName = Path.GetFileName(caminhoAtual),
    DefaultFileExtension = ".md",
    ShowOverwritePrompt = true,
    FileTypeChoices = { ["Markdown"] = [".md"] },
};
var resultado = await salvar.PickSaveFileAsync();
if (resultado is not null) Salvar(resultado.Path);
```

O resultado é um caminho (`string`), não `StorageFile`.

## Threads e DispatcherQueue

- **A propriedade `DispatcherQueue` da janela só pode ser lida na thread de UI**: guardar num campo no construtor (`_filaInterface = DispatcherQueue;`) e usar esse campo a partir de outras threads.
- Eventos que chegam em outra thread (`FileSystemWatcher`, `MediaPlayer`, `AppInstance.Activated`, serviços): `_filaInterface.TryEnqueue(() => ...)`.
- `Application.Current` não é seguro em thread de fundo.
- Ações que dependem de layout (abrir menu depois de a seleção ser redesenhada, rolar até item recém-expandido): `TryEnqueue(DispatcherQueuePriority.Low, ...)`.
- Timers:

```csharp
// debounce: reinicia a cada chamada
_timerFiltro = _filaInterface.CreateTimer();
_timerFiltro.Interval = TimeSpan.FromMilliseconds(150);
_timerFiltro.IsRepeating = false;
_timerFiltro.Tick += (_, _) => AplicarFiltro();
void AoDigitar() { _timerFiltro.Stop(); _timerFiltro.Start(); }

// limite de taxa sem adiar: não reinicia se já está contando
void AgendarResumo() { if (!_timerResumo.IsRunning) _timerResumo.Start(); }
```

- Contadores de **versão/geração** para descartar resultados assíncronos obsoletos (carga de faixa, carga de metadados após limpar a lista).
- Arquivo bloqueado logo após soltar o `MediaPlayer` (`0x80070020`, violação de compartilhamento): tentar de novo 3 vezes com 250 ms de espera.

## async void e exceções

**O único `async void` da app é o `Disparar(Task)`** — handlers de evento chamam `=> Disparar(XxxAsync())`. Uma exceção relançada por `async void` volta pela `DispatcherQueue` **sem passar pelo `Application.UnhandledException`** e o WinUI encerra o processo (`0xc000027b`):

```csharp
// Ponto único de "dispara e esquece". A exceção é tratada aqui: relançada pelo async void, ela volta
// pela DispatcherQueue sem passar pelo Application.UnhandledException e o WinUI encerra o processo.
private async void Disparar(Task tarefa)
{
    try
    {
        await tarefa;
    }
    catch (Exception ex)
    {
        RegistroErros.Gravar(nameof(Disparar), ex);
        MostrarErroInesperado(ex);
    }
}
```

Exceções (handlers da UI que exigem `async void` por assinatura, como `Expanding` ou `PrimaryButtonClick` com deferral) devem envolver todo o corpo em try/catch ou delegar a um método que já trata os erros.

### Exceções

No construtor da `App`:

```csharp
UnhandledException += (_, e) => { e.Handled = true; Log.Gravar(e.Exception); MostrarErro(e.Exception); };
AppDomain.CurrentDomain.UnhandledException += (_, e) => Log.Gravar(e.ExceptionObject as Exception);
TaskScheduler.UnobservedTaskException += (_, e) => { Log.Gravar(e.Exception); e.SetObserved(); };
// opcional: algumas falhas do WinUI fecham o processo sem passar pelo UnhandledException
AppDomain.CurrentDomain.FirstChanceException += (_, e) => LogDiagnostico.Gravar(e.Exception);
```

- Log de erros em `%LocalAppData%\<App>\erros.log`, com tamanho máximo (ex.: 1 MB) e `Lock`.
- Em MVVM, a lógica que pode falhar fica **dentro** da operação (`ExecutarAsync`), nunca depois dela no comando.

## Clipboard

```csharp
var pacote = new DataPackage();
pacote.SetText(texto);
try
{
    Clipboard.SetContent(pacote);
    Clipboard.Flush();          // o texto continua disponível depois que a app fecha
}
catch (Exception ex)            // outro programa pode estar com o clipboard aberto
{
    MostrarAviso(Textos.Obter("ErroClipboard"), InfoBarSeverity.Warning);
    Log.Gravar(ex);
}
```

## Animação enquanto a UI está ocupada

Operações que precisam rodar na thread de UI de uma vez (ex.: `Move` em massa) travam animações XAML. Usar animação de **compositor**, que roda fora da thread de UI:

```csharp
var visual = ElementCompositionPreview.GetElementVisual(fntOrdenar);
visual.CenterPoint = new Vector3((float)fntOrdenar.ActualWidth / 2, (float)fntOrdenar.ActualHeight / 2, 0);
var animacao = visual.Compositor.CreateScalarKeyFrameAnimation();
animacao.InsertKeyFrame(1f, 360f, visual.Compositor.CreateLinearEasingFunction());
animacao.Duration = TimeSpan.FromMilliseconds(700);
animacao.IterationBehavior = AnimationIterationBehavior.Forever;
visual.StartAnimation(nameof(Visual.RotationAngleInDegrees), animacao);

await Task.Delay(32);   // dois quadros: o compositor recebe a animação antes de a thread ficar ocupada
AplicarNovaOrdem();
// manter pelo menos uma volta (700 ms) para não "piscar" em listas pequenas
```

- Respeitar `new UISettings().AnimationsEnabled` (se desligado, só trocar o glifo).
- Animar `Translation` exige `ElementCompositionPreview.SetIsTranslationEnabled(elemento, true)` antes.
- Não desabilitar o botão cujo ícone está girando (fica cinza): usar uma flag para ignorar cliques repetidos.

## Imagens e miniaturas

- `StorageFile.GetThumbnailAsync(ThumbnailMode.MusicView)` devolve o **ícone do tipo de arquivo** quando não há capa: conferir `miniatura.Type == ThumbnailType.Image`.
- Manter o stream da miniatura vivo enquanto outro consumidor (SMTC) ainda pode lê-lo; para o `BitmapImage`, usar `SetSourceAsync(miniatura.CloneStream())` e conferir se ela ainda é a atual depois do `await`.
- Um `BitmapImage` pode ser compartilhado por vários `Image`; fallback por glifo alternando `Visibility`.
- Imagem com cantos arredondados: `Image Stretch="UniformToFill"` dentro de um `Grid` com `CornerRadius="{ThemeResource OverlayCornerRadius}"`.

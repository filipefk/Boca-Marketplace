# Arquitetura

## Escolha por porte

| Situação | Arquitetura |
|---|---|
| Uma janela, uma ferramenta (editor, player, visualizador) | **Code-behind em partials da janela**, sem ViewModel nem DI. Modelos de item observáveis e lógica sem UI num projeto/pasta "Núcleo". |
| Várias telas/ferramentas, várias janelas, regras de negócio, banco de dados | **MVVM** (CommunityToolkit.Mvvm) + **DI** (Generic Host) + projeto **Core sem WinUI** (modelos, serviços, ViewModels). |

Em ambos os casos: lógica testável e sem dependência de UI fora do projeto WinUI; o projeto WinUI só tem janelas, páginas, controles e adaptadores.

## Code-behind em partials

```
JanelaPrincipal.xaml
JanelaPrincipal.xaml.cs          # construtor, Loaded, Closed, Disparar, tamanho da janela
JanelaPrincipal.Arvore.cs        # TreeView
JanelaPrincipal.Fila.cs          # ListView principal
JanelaPrincipal.Filtro.cs
JanelaPrincipal.Dialogos.cs      # fila de ContentDialog e helpers
JanelaPrincipal.ArrastarSoltar.cs
JanelaPrincipal.Idioma.cs        # AplicarIdioma()
JanelaPrincipal.Sobre.cs
```

- Cada partial agrupa uma funcionalidade; aninhados no XAML com `DependentUpon`.
- Handlers ligados no XAML precisam ser de instância (suprimir CA1822 com justificativa quando o analisador reclamar).
- Item de lista como `ObservableObject` com propriedades parciais:

```csharp
public sealed partial class ItemFila : ObservableObject
{
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(PrefixoSubtitulo))]
    public partial string Artista { get; set; }

    // Definido pela FilaReproducao: é o item em reprodução (ou pausado).
    [ObservableProperty]
    public partial bool EhAtual { get; set; }

    public string PrefixoSubtitulo => string.IsNullOrEmpty(Artista) ? "" : $"{Artista} · ";
}
```

- Propriedade calculada + `[NotifyPropertyChangedFor]` é melhor que função de `x:Bind` com vários argumentos (mais simples de atualizar).

## MVVM

```csharp
public abstract partial class FerramentaViewModelBase : ObservableObject
{
    private readonly SynchronizationContext? _contextoUi = SynchronizationContext.Current;

    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(Ocioso))]
    public partial bool Ocupado { get; set; }

    public bool Ocioso => !Ocupado;

    partial void OnOcupadoChanged(bool value) => AtualizarComandos();

    protected async Task ExecutarAsync(string descricao, Func<IProgress<Progresso>, CancellationToken, Task> operacao)
    {
        if (Ocupado) return;
        // ... pedir login se necessário; o login pode disparar outra operação,
        // por isso o Ocupado é conferido DE NOVO depois do diálogo.
        if (Ocupado) return;
        Ocupado = true;
        using var cts = _cancelamento = new CancellationTokenSource();
        try
        {
            await operacao(new Progress<Progresso>(MostrarProgresso), cts.Token);
        }
        catch (OperationCanceledException) { MostrarAviso("Operação cancelada", TipoAviso.Info); }
        catch (Exception ex) { Log.Gravar(ex); MostrarAviso(ex.Message, TipoAviso.Erro); }
        finally { Ocupado = false; }
    }
}
```

- `[RelayCommand(CanExecute = nameof(Ocioso))]` e, ao mudar `Ocupado`, `NotifyCanExecuteChanged` em todos os comandos (pode ser por reflexão num método `AtualizarComandos`).
- **Toda a lógica que pode falhar fica dentro da operação** (`ExecutarAsync`): exceção lançada depois, num comando assíncrono, fecha o processo — o WinUI não a recupera nem com `Handled = true`.
- Trabalho pesado/banco: `await Task.Run(() => _repositorio.ListarAsync(..., ct), ct)` dentro da operação; aplicar o resultado na `ObservableCollection` depois do `await` (já de volta na UI).
- Atualização linha a linha durante a operação: um segundo `Progress<T>` **criado na thread de UI**.
- Eventos de serviços (que chegam em outra thread) passam para a UI pelo `SynchronizationContext` capturado no construtor do ViewModel.
- ViewModels **não conhecem tipos do WinUI**: diálogos, pickers, trazer a janela para frente via interface (`IHostFerramenta`); clipboard via `IServicoClipboard`.

### DI com Generic Host

```csharp
private static IHost CriarHost()
{
    var builder = Host.CreateApplicationBuilder();
    builder.Services.AddSingleton<IConfiguracoes, ConfiguracoesRegistro>();
    builder.Services.AddSingleton<IServicoClipboard, ServicoClipboard>();
    builder.Services.AddTransient<ExtrairDdlViewModel>();
    return builder.Build();
}

public static T ObterServico<T>() where T : class => ((App)Current)._host.Services.GetRequiredService<T>();
```

Serviços singleton, ViewModels transient; páginas e janelas não precisam ser registradas (a página resolve o ViewModel antes do `InitializeComponent`).

### Navegação

- `NavigationView` + `Frame`; menu montado em código a partir de um catálogo de ferramentas.
- Páginas com `NavigationCacheMode = NavigationCacheMode.Required` para manter o estado.
- **Seleção do menu feita por código dispara `SelectionChanged`**: usar uma flag `_suprimirNavegacao`.
- O `SettingsItem` do `NavigationView` só existe depois que o template é aplicado (renomear no `Loaded`).
- Itens de rodapé que não devem ficar selecionados (ex.: "Sobre"): `SelectsOnInvoked="False"` e tratar no `ItemInvoked`.
- A página que precisa da janela (diálogos, pickers) a encontra no `Loaded` comparando `janela.Content.XamlRoot == XamlRoot` (o `Frame` só tem a página depois que a janela carrega).
- Várias janelas: um serviço que registra as janelas abertas e a última ativa (`Activated`); fechar a principal pergunta antes de fechar as outras.

## Configurações e estado

```csharp
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase, WriteIndented = true)]
[JsonSerializable(typeof(Configuracoes))]
internal sealed partial class ContextoJson : JsonSerializerContext;
```

- JSON em `%LocalAppData%\<App>\configuracoes.json` com `JsonSerializerContext` gerado (compatível com trimming).
- Arquivo ausente ou inválido → valores padrão; normalizar/limitar valores lidos.
- **O gerador do System.Text.Json passa `null` para propriedades `init` ausentes no JSON**: `public List<string> Pastas { get; init => field = value ?? []; } = [];`
- Salvar no `Window.Closed`.
- Alternativa: registro (`HKCU\Software\<App>`) — por isso a app não usa MSIX (que virtualizaria o HKCU).

## Localização

- Textos em `Strings\<idioma>\Resources.resw` (pt-BR, en-US, ...); **nunca texto fixo no código**.
- **Chaves sem ponto** (`MenuCopiarCaminho`, não `Menu.CopiarCaminho` — o ponto é interpretado como propriedade).
- `PrimaryLanguageOverride` no construtor da `App`, **antes** do `InitializeComponent` (vale também para os textos internos dos controles do WinUI). Ler a cultura de UI do Windows antes de sobrescrevê-la.
- Troca de idioma em tempo de execução: `ResourceManager` do MRT Core com **`ResourceContext` próprio**:

```csharp
internal static class Textos
{
    private static readonly ResourceManager Gerenciador = new();
    private static readonly ResourceContext Contexto = Gerenciador.CreateResourceContext();

    public static void DefinirIdioma(string idioma) => Contexto.QualifierValues["Language"] = idioma;

    public static string Obter(string chave) =>
        Gerenciador.MainResourceMap.GetValue("Resources/" + chave, Contexto).ValueAsString;
}
```

- Os textos da app trocam na hora (`AplicarIdioma()` define `Label`, `ToolTip`, `Content`, textos de menus). Os textos internos dos controles do WinUI só mudam totalmente depois de reiniciar: avisar o usuário.
- Por isso, `Label`/`ToolTip`/`Text` são definidos em código (`AplicarIdioma`), não no XAML.

## x:Bind

- Padrão: `x:Bind` com `x:DataType` no `DataTemplate` (compilado, verificado no build, mais rápido).
- `Mode=OneWay` só no que muda; o padrão do `x:Bind` é `OneTime`.
- `bool` → `Visibility` funciona direto, sem conversor.
- Funções estáticas no lugar de conversores:

```csharp
public static class AuxiliaresBinding
{
    public static Visibility VisivelQuando(bool valor) => valor ? Visibility.Visible : Visibility.Collapsed;
    public static Visibility VisivelSeNaoVazio(string? texto) => string.IsNullOrEmpty(texto) ? Visibility.Collapsed : Visibility.Visible;
    public static bool Nao(bool valor) => !valor;
    public static InfoBarSeverity Severidade(TipoAviso tipo) => ...;
}
```

```xml
<InfoBar Severity="{x:Bind ui:AuxiliaresBinding.Severidade(ViewModel.TipoAviso), Mode=OneWay}" />
```

- Exceção: colunas de texto da WinUI.TableView exigem `{Binding}` (ver [listas-e-tabelas.md](listas-e-tabelas.md#winuitableview)).
- `TextBox` cujo Enter executa um comando: `Text="{x:Bind ViewModel.Filtro, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"` — senão o ViewModel ainda não tem o texto quando o Enter chega.

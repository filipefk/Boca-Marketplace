# WebView2

Use WebView2 para conteúdo que o XAML não faz bem: pré-visualização de HTML/Markdown, editor de código (Monaco), diff com destaque de sintaxe.

## Pasta de dados

Em app sem pacote, o padrão é criar a pasta de dados ao lado do exe (Program Files, não gravável). No construtor da `App`, antes de qualquer WebView2:

```csharp
Environment.SetEnvironmentVariable("WEBVIEW2_USER_DATA_FOLDER",
    Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "MinhaApp", "WebView2"));
```

## Inicialização segura

```csharp
private async Task InicializarAsync()
{
    await wvwPrevia.EnsureCoreWebView2Async();
    var core = wvwPrevia.CoreWebView2;

    // Origem https virtual: navigator.clipboard funciona e localStorage persiste.
    core.SetVirtualHostNameToFolderMapping("app.local",
        Path.Combine(AppContext.BaseDirectory, "wwwroot"), CoreWebView2HostResourceAccessKind.Allow);

    core.Settings.AreHostObjectsAllowed = false;
    core.Settings.AreBrowserAcceleratorKeysEnabled = false;   // F5 não recarrega a página, Ctrl+P não imprime...
#if !DEBUG
    core.Settings.AreDevToolsEnabled = false;
#endif
    core.NavigationStarting += (_, e) => { if (!e.Uri.StartsWith("https://app.local/")) e.Cancel = true; };
    core.NewWindowRequested += (_, e) => e.Handled = true;
    core.WebMessageReceived += Core_WebMessageReceived;

    core.Navigate("https://app.local/previa.html");
}
```

- Várias WebView2: inicializar juntas com `Task.WhenAll(...)`.
- Criação **preguiçosa** quando possível: só chamar `EnsureCoreWebView2Async` quando o primeiro conteúdo chegar.
- "Pronto": um `TaskCompletionSource<bool>` completado quando a página avisa (`postMessage("pronto")`) ou no `NavigationCompleted`; conteúdo que chega antes fica pendente.
- A janela pode fechar no meio de uma chamada assíncrona: tratar `ObjectDisposedException`/`COMException` nesse caso.

## Comunicação

C# → página: sempre serializar argumentos com `JsonSerializer` (nada de concatenar strings):

```csharp
await wvwPrevia.ExecuteScriptAsync($"mostrar({JsonSerializer.Serialize(html)})");
```

Página → C#: `window.chrome.webview.postMessage(...)`; no C#, conferir a origem:

```csharp
private void Core_WebMessageReceived(CoreWebView2 sender, CoreWebView2WebMessageReceivedEventArgs e)
{
    if (!e.Source.StartsWith("https://app.local/")) return;
    var mensagem = e.TryGetWebMessageAsString();
    ...
}
```

Callbacks do WebView2 que mexem na UI: `DispatcherQueue.TryEnqueue`.

## Tema

- Definir `wvw.DefaultBackgroundColor` conforme o tema (ex.: `#1E1E1E` no escuro, branco no claro) — evita o "flash" branco/preto ao carregar.
- Repassar o tema à página no `ActualThemeChanged` do controle.

## Runtime ausente

```csharp
private static bool RuntimeDisponivel()
{
    try { return !string.IsNullOrEmpty(CoreWebView2Environment.GetAvailableBrowserVersionString()); }
    catch { return false; }
}
```

Sem o runtime, cair para um `TextBox` monoespaçado somente leitura (`FontFamily="Cascadia Mono, Consolas"`) ou avisar o usuário.

## Recursos

- Imagens locais referenciadas pelo conteúdo: `AddWebResourceRequestedFilter(..., CoreWebView2WebResourceContext.Image)` + `WebResourceRequested` com `GetDeferral()`.
- Estender o menu de contexto nativo: `ContextMenuRequested` (itens customizados; o `CustomItemSelected` chega fora da UI → `TryEnqueue`).
- Scripts injetados em toda página: `AddScriptToExecuteOnDocumentCreatedAsync`.

## Editor Monaco

- Servir o Monaco localmente (`wwwroot`), não por CDN.
- **Monaco 0.52.2 é a última versão com build AMD** (`min/vs/loader.js`); a 0.53+ não tem — fixar a versão.
- Envolver num `UserControl` (`VisualizadorCodigo`) com uma `DependencyProperty Documento`.

## Arrastar e soltar sobre o WebView2

O WebView2 do WinUI **não repassa arquivos soltos ao HTML**: tratar no WinUI, no raiz, com `handledEventsToo` (ver [eventos-teclado-e-foco.md](eventos-teclado-e-foco.md#arrastar-e-soltar-do-explorer)). Na página, o `dragover` ainda precisa de `e.preventDefault(); e.dataTransfer.dropEffect = 'copy';`, senão o cursor fica "proibido".

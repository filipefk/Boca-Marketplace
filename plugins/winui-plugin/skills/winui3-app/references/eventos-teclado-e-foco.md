# Eventos, teclado e foco

## Clique × seleção × ação

| Evento | Uso |
|---|---|
| `SelectionChanged` | **Só estado**: habilitar/desabilitar ações, atualizar painel de detalhes, sincronizar `Selecionados` do ViewModel. Nunca executar a ação principal aqui (dispara também por teclado, por código e ao filtrar). |
| `DoubleTapped` (ListView) | Ação principal (abrir, tocar). Resolver o item pelo contêiner sob `e.OriginalSource`. |
| `CellDoubleTapped` (TableView) | Ação principal na tabela — `RowDoubleTapped`/`DoubleTapped` não disparam em tabela somente leitura. |
| `ItemClick` + `IsItemClickEnabled` | Listas/grades de navegação sem seleção (`SelectionMode="None"`): cartões, menus. Ler `e.ClickedItem`. |
| `Invoked` / `ItemInvoked` | `NavigationView` (itens com `SelectsOnInvoked="False"`). |
| `KeyDown` da lista | Enter = ação principal, Delete = remover; `e.Handled = true`. |
| `ContextRequested` | Menu de contexto — ver [menus-de-contexto-e-selecao.md](menus-de-contexto-e-selecao.md). |

```csharp
private void lvwFila_DoubleTapped(object sender, DoubleTappedRoutedEventArgs e)
{
    if (ItemDoElemento(e.OriginalSource as DependencyObject) is { } item)
        Disparar(TocarAsync(item));
}

private void lvwFila_KeyDown(object sender, KeyRoutedEventArgs e)
{
    switch (e.Key)
    {
        case VirtualKey.Enter:
            TocarSelecionado();
            e.Handled = true;
            break;
        case VirtualKey.Delete:
            RemoverSelecionados();
            e.Handled = true;
            break;
    }
}
```

Usar o item sob o duplo clique (pelo contêiner), não o `SelectedItem`: com multisseleção, o duplo clique deve agir no item clicado.

## `handledEventsToo`

Vários controles **marcam o evento como tratado** antes do seu handler. Nesses casos, registrar em código com `AddHandler(..., handledEventsToo: true)`:

| Controle | Evento engolido |
|---|---|
| `ListView` com reordenação | `DragOver`, `Drop` |
| `ScrollViewer` interno das listas | `PointerWheelChanged` |
| `Slider` | `PointerPressed`, `PointerReleased`, `PointerCaptureLost` |
| WinUI.TableView | `PointerPressed`, `PointerReleased` |
| `WebView2` | `DragOver`, `Drop` |
| Botões e caixas de texto (tecla global) | `KeyDown` → usar `PreviewKeyDown` |

```csharp
grdRaiz.AddHandler(UIElement.DragOverEvent, new DragEventHandler(grdRaiz_DragOver), true);
```

Exemplo do `Slider` de posição: com `handledEventsToo` chegam o início e o fim do arraste; durante o arraste só o texto do tempo é atualizado e a busca (`seek`) acontece ao soltar; uma flag `_atualizandoPosicao` evita o laço `ValueChanged` → posição → `ValueChanged`.

## Aceleradores

```xml
<AppBarButton x:Name="abbSalvar" Icon="Save" KeyboardAcceleratorPlacementMode="Hidden">
  <AppBarButton.KeyboardAccelerators>
    <KeyboardAccelerator Modifiers="Control" Key="S" />
  </AppBarButton.KeyboardAccelerators>
</AppBarButton>
```

- **`KeyboardAcceleratorPlacementMode="Hidden"`** em todo elemento com acelerador (botões, tabela, árvore, grid raiz) — senão o WinUI acrescenta "Ctrl+S" à dica, inclusive mostrando "Ctrl+F" ao passar o mouse sobre a janela inteira quando o acelerador está no raiz.
- **Acelerador em botão desabilitado ou colapsado não dispara.** Se o atalho precisa funcionar com o botão escondido, coloque-o num elemento sempre ativo.
- Atalhos globais (Ctrl+F para focar a busca, F1 para "Sobre") como `KeyboardAccelerator` no `grdRaiz`:

```csharp
var ctrlF = new KeyboardAccelerator { Modifiers = VirtualKeyModifiers.Control, Key = VirtualKey.F };
ctrlF.Invoked += (_, a) => { asbFiltro.Focus(FocusState.Keyboard); a.Handled = true; };
grdRaiz.KeyboardAccelerators.Add(ctrlF);
grdRaiz.KeyboardAcceleratorPlacementMode = KeyboardAcceleratorPlacementMode.Hidden;
```

- F5 = atualizar/listar, Esc = cancelar operação (acelerador no botão "Cancelar" da barra de status), Delete na tabela/lista.

### Botões laterais do mouse (Voltar/Avançar)

- `VirtualKey.GoBack`/`GoForward` **não são convertidos pelo parser XAML**: adicionar em código.

```csharp
abbVoltar.KeyboardAccelerators.Add(new KeyboardAccelerator { Key = VirtualKey.GoBack });
abbAvancar.KeyboardAccelerators.Add(new KeyboardAccelerator { Key = VirtualKey.GoForward });
```

- **Não tratar `XButton1`/`XButton2` no `PointerPressed`**: os botões laterais já chegam como `WM_APPCOMMAND` → `GoBack`/`GoForward`. Tratar os dois faz navegar **duas vezes** (uma no "down" pelo ponteiro, outra no "up" pelo comando do Windows).

## Tecla global (ex.: Espaço = tocar/pausar)

```csharp
grdRaiz.AddHandler(UIElement.PreviewKeyDownEvent, new KeyEventHandler(grdRaiz_PreviewKeyDown), true);

private void grdRaiz_PreviewKeyDown(object sender, KeyRoutedEventArgs e)
{
    if (e.Key == VirtualKey.Space && EspacoEhDoPlayer(e.OriginalSource as DependencyObject))
    {
        AlternarPausa();
        e.Handled = true;
    }
}
```

`EspacoEhDoPlayer` ignora quando o foco está em `TextBox`, `PasswordBox`, `RichEditBox`, `AutoSuggestBox`, `NumberBox` **e quando o elemento não está dentro do `grdRaiz`** — diálogos e menus ficam numa camada de popups fora do raiz, mas a tecla também chega ali.

## Caixas de texto e busca

- Enter num `TextBox` executa a ação via `KeyDown` com `e.Handled = true`; em MVVM, `UpdateSourceTrigger=PropertyChanged` no `Text`, senão o ViewModel ainda não tem o texto.
- Esc no campo de busca limpa o filtro.
- `AutoSuggestBox`: abrir sugestões no `GotFocus`; filtrar só quando `args.Reason == AutoSuggestionBoxTextChangeReason.UserInput`.
- **Botão "X" (`DeleteButton`) do `AutoSuggestBox`/`TextBox`** só aparece com foco (estado visual `ButtonVisible`) e só limpa com foco. Para mantê-lo visível com texto: achar o `DeleteButton` no template (`VisualTreeHelper`, por nome), definir `Visibility = Visible` localmente (vence o estado do template), tratar o `Click` dele chamando `LimparFiltro()`, e `ClearValue(VisibilityProperty)` quando a caixa ficar vazia.

## Foco

- Foco inicial num diálogo: no `Opened` (`dialogo.Opened += (_, _) => txtNome.Focus(FocusState.Programmatic);`).
- Depois de trazer um item/nó à vista: `container.Focus(FocusState.Programmatic)`.
- Busca por atalho: `Focus(FocusState.Keyboard)` (mostra o indicador de foco).
- WebView2: `wvw.Focus(FocusState.Programmatic)` **e** uma função JS `focar()` na página.

## Arrastar e soltar do Explorer

```csharp
// Registrado com handledEventsToo: o ListView marca o arraste como tratado (é ele que reordena a fila),
// mas arquivos vindos do Explorer devem ser aceitos em qualquer ponto da janela, inclusive sobre a lista.
// O arraste interno da reordenação não traz StorageItems e por isso é ignorado aqui.
grdRaiz.AllowDrop = true;
grdRaiz.AddHandler(UIElement.DragOverEvent, new DragEventHandler(grdRaiz_DragOver), true);
grdRaiz.AddHandler(UIElement.DropEvent, new DragEventHandler(grdRaiz_Drop), true);

private void grdRaiz_DragOver(object sender, DragEventArgs e)
{
    if (!e.DataView.Contains(StandardDataFormats.StorageItems)) return;
    e.AcceptedOperation = DataPackageOperation.Copy;
    e.DragUIOverride.Caption = Textos.Obter("SoltarAdicionar");
}

private void grdRaiz_Drop(object sender, DragEventArgs e)
{
    if (!e.DataView.Contains(StandardDataFormats.StorageItems)) return;
    Disparar(SoltarAsync(e));
}

private async Task SoltarAsync(DragEventArgs e)
{
    // A lista de itens só pode ser lida durante o evento: deferral antes do primeiro await.
    var adiamento = e.GetDeferral();
    IReadOnlyList<IStorageItem> itens;
    try { itens = await e.DataView.GetStorageItemsAsync(); }
    finally { adiamento.Complete(); }          // completar ANTES de mostrar diálogos
    await AdicionarAsync(itens.Select(i => i.Path));
}
```

- `AllowDrop` no **raiz** (num grid interno pode não funcionar).
- O handler do `Drop` é síncrono e chama `Disparar(...)` (nada de `async void` no handler).
- Sobre `WebView2`: tratar no WinUI, não na página (o WebView2 do WinUI não repassa o arquivo ao HTML); a página ainda precisa de `dragover` com `dropEffect = 'copy'`, senão o cursor fica "proibido".
- `TreeView` anula o arraste sobre ela.

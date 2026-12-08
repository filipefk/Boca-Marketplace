# Menus de contexto e seleção

## Regra geral: `ContextRequested`

Use o evento **`ContextRequested`** da lista/árvore (não `RightTapped`, não `ContextFlyout` fixo quando o menu depende do item). Ele cobre:

- clique direito do mouse;
- tecla **Menu** e **Shift+F10** (sem posição);
- pressionar e segurar no toque/caneta.

Passos:

1. `e.Handled = true`.
2. Achar o **contêiner** subindo de `e.OriginalSource` com `VisualTreeHelper.GetParent` até `ListViewItem` / `TreeViewItem` / `TableViewRow`.
3. Converter em item: `ItemFromContainer` (ListView), `NodeFromContainer` (TreeView por nós), `Content` (TableViewRow) ou `DataContext`.
4. Sem contêiner (veio do teclado) → usar o item **selecionado**.
5. Ajustar textos, visibilidade e habilitação dos itens do menu **conforme o item**, a cada abertura (também resolve a troca de idioma).
6. `e.TryGetPosition(alvo, out var ponto)` → `ShowAt(alvo, new FlyoutShowOptions { Position = ponto })`; sem posição → `ShowAt(contêiner)`.
7. Guardar o alvo do menu num campo e **revalidar no `Click`** (o item pode ter sido removido enquanto o menu estava aberto).

```csharp
private static T? AncestralDoTipo<T>(DependencyObject? elemento) where T : DependencyObject
{
    while (elemento is not null and not T)
        elemento = VisualTreeHelper.GetParent(elemento);
    return elemento as T;
}
```

O `MenuFlyout` é criado **uma vez, em código** (ou declarado em recursos), com ícones `FontIcon`:

```csharp
_mfoFila = new MenuFlyout();
_mfiTocar = new MenuFlyoutItem { Icon = new FontIcon { Glyph = Glifos.Tocar } };
_mfiTocar.Click += (_, _) => TocarSelecionado();
_mfoFila.Items.Add(_mfiTocar);
```

## Lista estilo Explorer: clique direito seleciona

Se o item clicado **não** estava selecionado, passa a selecionar só ele; se estava (multisseleção), mantém a seleção e o menu age sobre todos os selecionados.

```csharp
// Clique direito num item não selecionado passa a selecionar só ele (como no Explorer).
private void lvwFila_ContextRequested(UIElement sender, ContextRequestedEventArgs e)
{
    var item = ItemDoElemento(e.OriginalSource as DependencyObject);
    if (item is not null && !lvwFila.SelectedItems.Contains(item))
    {
        lvwFila.SelectedItems.Clear();
        lvwFila.SelectedItems.Add(item);
    }
    if (lvwFila.SelectedItems.Count == 0)
        return;

    _mfiTocar.Text = Textos.Obter("MenuTocar");
    _mfiRemover.Text = Textos.Obter(lvwFila.SelectedItems.Count == 1 ? "MenuRemover" : "MenuRemoverSelecionadas");

    var opcoes = new FlyoutShowOptions();
    if (e.TryGetPosition(lvwFila, out var ponto))
        opcoes.Position = ponto;
    _mfoFila.ShowAt(lvwFila, opcoes);
    e.Handled = true;
}

private ItemFila? ItemDoElemento(DependencyObject? elemento) =>
    AncestralDoTipo<ListViewItem>(elemento) is { } container ? lvwFila.ItemFromContainer(container) as ItemFila : null;
```

As ações do menu trabalham sobre `lvwFila.SelectedItems.OfType<ItemFila>().ToList()`.

## Árvore de navegação: menu sem mudar a seleção

Quando a seleção da árvore abre um documento (mudar a seleção teria efeito colateral), o menu abre para o **nó sob o clique**, sem selecioná-lo:

```csharp
// Criado em código porque é aberto manualmente no ContextRequested, para o nó sob o clique
// (ou o selecionado, pelo teclado) sem alterar a seleção.
private void trvPastas_ContextRequested(UIElement sender, ContextRequestedEventArgs e)
{
    e.Handled = true;
    var container = AncestralDoTipo<TreeViewItem>(e.OriginalSource as DependencyObject);
    var no = container != null ? trvPastas.NodeFromContainer(container) : trvPastas.SelectedNode;
    if (no?.Content is not ItemArvore item) return;

    _itemMenuContexto = item;
    _noMenuContexto = no;
    mfiAtualizar.Visibility = item.EhArquivo ? Visibility.Collapsed : Visibility.Visible;

    var alvo = (FrameworkElement?)container ?? trvPastas;
    if (e.TryGetPosition(alvo, out var posicao))
        mfoArvore.ShowAt(alvo, new FlyoutShowOptions { Position = posicao });
    else
        mfoArvore.ShowAt(alvo);
}

private void mfiAtualizar_Click(object sender, RoutedEventArgs e)
{
    if (_noMenuContexto is { } no && PertenceAArvore(no))   // pode ter sido removido
        AtualizarPasta(no);
}
```

## Árvore com `ItemsSource`: `ContextFlyout` compartilhado

Um `MenuFlyout` em recurso, atribuído ao `ContextFlyout` de cada `TreeViewItem` no template; no `Opening`, o nó vem de `menu.Target.DataContext`:

```csharp
private void mfoNo_Opening(object sender, object e)
{
    var menu = (MenuFlyout)sender;
    var no = (menu.Target as FrameworkElement)?.DataContext as NoUsuario;
    menu.Items.Clear();
    if (no is null) return;
    if (!ViewModel.Ocioso)
    {
        menu.Items.Add(new MenuFlyoutItem { Text = "Aguarde o fim da operação em andamento", IsEnabled = false });
        return;
    }
    trvUsuario.SelectedItem = no;      // aqui o menu seleciona o nó
    ViewModel.NoSelecionado = no;
    ...
}
```

## Menu montado na abertura

Para menus que variam muito por item, limpar e remontar a cada abertura; cancelar quando ocupado ou vazio. Um auxiliar evita separadores no início, no fim e duplicados:

```csharp
public static class MontadorMenu
{
    public static MenuFlyoutItem Adicionar(this MenuFlyout menu, string texto, string? glifo, Action acao)
    {
        var item = new MenuFlyoutItem { Text = texto };
        if (glifo is not null) item.Icon = new FontIcon { Glyph = glifo };
        item.Click += (_, _) => acao();
        menu.Items.Add(item);
        return item;
    }

    public static void AdicionarSeparador(this MenuFlyout menu)
    {
        if (menu.Items.Count > 0 && menu.Items[^1] is not MenuFlyoutSeparator)
            menu.Items.Add(new MenuFlyoutSeparator());
    }
}
```

---

## Subclasse da TableView

A WinUI.TableView (1.5.x) tem problemas de mouse que exigem uma subclasse:

- **Seleção por arraste** não pode ser desligada por propriedade (mesmo com `ShowDragRectangle=False` a base estende a seleção e rola).
- O **menu de contexto da biblioteca é ancorado na linha**, que é redesenhada quando a seleção muda — **às vezes o menu não abre**.
- A biblioteca trata o ponteiro antes: os handlers próprios precisam de `handledEventsToo: true`.
- As cores de seleção são resolvidas no dicionário da biblioteca: **sobrescrever as chaves no App.xaml não tem efeito**.

Comportamento resultante: clique esquerdo seleciona só a linha; Ctrl alterna; Shift seleciona o intervalo; clique direito seleciona só a linha e abre o menu ancorado na tabela, na posição do clique; teclado (Shift+F10/Menu) abre ancorado na linha.

```csharp
using Microsoft.UI.Dispatching;
using Microsoft.UI.Input;
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Microsoft.UI.Xaml.Controls.Primitives;
using Microsoft.UI.Xaml.Data;
using Microsoft.UI.Xaml.Input;
using Microsoft.UI.Xaml.Media;
using Windows.Foundation;
using WinUI.TableView;
using VirtualKeyModifiers = Windows.System.VirtualKeyModifiers;

namespace MinhaApp.Controles;

// Comportamento de mouse das listas, por cima do WinUI.TableView:
// - sem seleção por arraste (a biblioteca não tem opção para desligá-la);
// - clique esquerdo seleciona só o item, Ctrl alterna itens e Shift seleciona o intervalo;
// - clique direito seleciona só o item e abre o RowContextFlyout ancorado na tabela. A biblioteca o
//   ancora na linha, que é redesenhada quando a seleção muda, e às vezes o menu não abria.
public partial class TabelaFerramenta : TableView
{
    private static readonly Windows.UI.ViewManagement.AccessibilitySettings Acessibilidade = new();

    private HashSet<object> _selecaoAntesDoClique = new(ReferenceEqualityComparer.Instance);
    private bool _instantaneoPendente;
    private int? _indiceAncora;
    private List<int>? _selecaoPendente;
    private object? _itemClicadoDireito;
    private bool _ignorarProximoContextRequested;
    private bool _abrindoMenu;

    public TabelaFerramenta()
    {
        AddHandler(PointerPressedEvent, new PointerEventHandler(Tabela_PointerPressed), handledEventsToo: true);
        AddHandler(PointerReleasedEvent, new PointerEventHandler(Tabela_PointerReleased), handledEventsToo: true);
        ContextRequested += Tabela_ContextRequested;
        SelectionChanged += (_, _) => AgendarInstantaneoSelecao();
        ContainerContentChanging += Tabela_ContainerContentChanging;
    }

    // Célula do último clique direito, usada pelo "Copiar célula" do menu de contexto.
    public TableViewColumn? ColunaContexto { get; private set; }

    public object? ItemContexto { get; private set; }

    // A base estende a seleção pelo retângulo de arraste (e rola a lista) enquanto o botão esquerdo
    // está pressionado; sem chamá-la, o clique seleciona só a linha sob o mouse.
    protected override void OnPointerMoved(PointerRoutedEventArgs e)
    {
        if (e.GetCurrentPoint(this).Properties.IsLeftButtonPressed)
            return;
        base.OnPointerMoved(e);
    }

    // A biblioteca abre o menu pelo ContextRequested da célula/linha; ele é aberto só por MostrarMenuLinha.
    protected override void OnRowContextFlyoutOpening(TableViewRowContextFlyoutEventArgs args)
    {
        if (!_abrindoMenu)
        {
            args.Handled = true;
            return;
        }
        base.OnRowContextFlyoutOpening(args);
    }

    // Roda depois do tratamento da biblioteca (handledEventsToo) e define a seleção final.
    private void Tabela_PointerPressed(object sender, PointerRoutedEventArgs e)
    {
        var origem = e.OriginalSource as DependencyObject;
        if (AncestralDoTipo<TableViewRow>(origem) is not { Content: { } item } linha || DentroDeBotao(origem, linha))
            return;

        var indice = Items.IndexOf(item);
        if (indice < 0)
            return;

        var propriedades = e.GetCurrentPoint(this).Properties;
        if (propriedades.IsLeftButtonPressed)
        {
            _ignorarProximoContextRequested = false;
            _selecaoPendente = SelecaoDoClique(indice, e.KeyModifiers);
            AplicarSelecao(_selecaoPendente);
        }
        else if (propriedades.IsRightButtonPressed)
        {
            _ignorarProximoContextRequested = true;
            _itemClicadoDireito = item;
            ItemContexto = item;
            ColunaContexto = AncestralDoTipo<TableViewCell>(origem)?.Column;
            _indiceAncora = indice;
            AplicarSelecao([indice]);
        }
    }

    private void Tabela_PointerReleased(object sender, PointerRoutedEventArgs e)
    {
        var ponto = e.GetCurrentPoint(this);
        switch (ponto.Properties.PointerUpdateKind)
        {
            // O ListView nativo pode mudar a seleção no próprio clique (ex.: com Shift); reaplica a do clique.
            case PointerUpdateKind.LeftButtonReleased when _selecaoPendente is { } selecao:
                _selecaoPendente = null;
                DispatcherQueue.TryEnqueue(() => AplicarSelecao(selecao));
                break;

            // Adiado para depois de a tabela reaplicar os estilos das linhas cuja seleção mudou.
            case PointerUpdateKind.RightButtonReleased when _itemClicadoDireito is { } item:
                _itemClicadoDireito = null;
                var posicao = ponto.Position;
                DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () => MostrarMenuLinha(item, posicao));
                break;
        }
    }

    // Clique direito do mouse já tratado em Tabela_PointerReleased; aqui ficam o teclado (Shift+F10,
    // tecla Menu), sem posição, e o toque/caneta (pressionar e segurar).
    private void Tabela_ContextRequested(UIElement sender, ContextRequestedEventArgs e)
    {
        e.Handled = true;
        if (e.TryGetPosition(this, out var posicao))
        {
            if (_ignorarProximoContextRequested)
            {
                _ignorarProximoContextRequested = false;
                return;
            }
            if (AncestralDoTipo<TableViewRow>(e.OriginalSource as DependencyObject) is { Content: { } tocado })
            {
                SelecionarParaMenu(tocado, AncestralDoTipo<TableViewCell>(e.OriginalSource as DependencyObject)?.Column);
                DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () => MostrarMenuLinha(tocado, posicao));
            }
            return;
        }

        var item = AncestralDoTipo<TableViewRow>(e.OriginalSource as DependencyObject)?.Content ?? SelectedItem;
        if (item is not null)
        {
            SelecionarParaMenu(item, null);
            DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () => MostrarMenuLinha(item, null));
        }
    }

    private void SelecionarParaMenu(object item, TableViewColumn? coluna)
    {
        ItemContexto = coluna is null ? null : item;
        ColunaContexto = coluna;
        var indice = Items.IndexOf(item);
        if (indice >= 0)
        {
            _indiceAncora = indice;
            AplicarSelecao([indice]);
        }
    }

    // Sem posição (teclado), o menu é ancorado na linha.
    private void MostrarMenuLinha(object item, Point? posicao)
    {
        var indice = Items.IndexOf(item);
        if (RowContextFlyout is not { } menu || indice < 0 || ContainerFromIndex(indice) is not TableViewRow linha)
            return;

        var args = new TableViewRowContextFlyoutEventArgs(indice, linha, item, menu);
        _abrindoMenu = true;
        try { OnRowContextFlyoutOpening(args); }
        finally { _abrindoMenu = false; }

        if (args.Handled || menu is MenuFlyout { Items.Count: 0 })
            return;

        var opcoes = new FlyoutShowOptions { ShowMode = FlyoutShowMode.Standard };
        if (posicao is { } ponto)
        {
            opcoes.Position = ponto;
            menu.ShowAt(this, opcoes);
        }
        else
        {
            menu.ShowAt(linha, opcoes);
        }
    }

    private List<int> SelecaoDoClique(int indice, VirtualKeyModifiers modificadores)
    {
        var ctrl = modificadores.HasFlag(VirtualKeyModifiers.Control);
        var shift = modificadores.HasFlag(VirtualKeyModifiers.Shift);
        if (SelectionMode is not (ListViewSelectionMode.Extended or ListViewSelectionMode.Multiple))
        {
            _indiceAncora = indice;
            return [indice];
        }

        if (shift && _indiceAncora is { } ancora && ancora < Items.Count)
        {
            var intervalo = Enumerable.Range(Math.Min(ancora, indice), Math.Abs(ancora - indice) + 1);
            return ctrl ? [.. IndicesAntesDoClique().Union(intervalo).Order()] : [.. intervalo];
        }

        _indiceAncora = indice;
        if (!ctrl)
            return [indice];

        var selecionados = IndicesAntesDoClique();
        if (!selecionados.Remove(indice))
            selecionados.Add(indice);
        return [.. selecionados.Order()];
    }

    // Seleção antes do clique: a biblioteca já mudou a seleção quando este código roda, mas o
    // instantâneo só é atualizado depois do processamento do clique (AgendarInstantaneoSelecao).
    private HashSet<int> IndicesAntesDoClique()
    {
        var indices = new HashSet<int>();
        for (var i = 0; i < Items.Count; i++)
            if (Items[i] is { } item && _selecaoAntesDoClique.Contains(item))
                indices.Add(i);
        return indices;
    }

    private void AgendarInstantaneoSelecao()
    {
        if (_instantaneoPendente)
            return;
        _instantaneoPendente = true;
        DispatcherQueue.TryEnqueue(() =>
        {
            _instantaneoPendente = false;
            _selecaoAntesDoClique = new HashSet<object>(SelectedItems, ReferenceEqualityComparer.Instance);
        });
    }

    // Só altera a seleção se ela for diferente, para não disparar SelectionChanged à toa.
    private void AplicarSelecao(List<int> indices)
    {
        var validos = indices.Where(i => i >= 0 && i < Items.Count).ToList();
        var atual = SelectedRanges.SelectMany(r => Enumerable.Range(r.FirstIndex, (int)r.Length)).ToHashSet();
        if (atual.SetEquals(validos))
            return;

        if (SelectionMode is ListViewSelectionMode.Single)
        {
            SelectedIndex = validos.Count > 0 ? validos[0] : -1;
            return;
        }

        SelectedItems.Clear();
        var inicio = 0;
        for (var i = 1; i <= validos.Count; i++)
        {
            if (i == validos.Count || validos[i] != validos[i - 1] + 1)
            {
                SelectRange(new ItemIndexRange(validos[inicio], (uint)(i - inicio)));
                inicio = i;
            }
        }
    }

    // O template da linha resolve as cores de seleção no próprio dicionário da biblioteca, então
    // substituir as chaves no App.xaml não tem efeito. As cores (SelecaoAccent*) são aplicadas
    // direto no ListViewItemPresenter da linha.
    private void Tabela_ContainerContentChanging(ListViewBase sender, ContainerContentChangingEventArgs args)
    {
        if (args.ItemContainer is not TableViewRow linha)
            return;
        linha.Loaded -= Linha_Loaded;
        linha.Loaded += Linha_Loaded;
        linha.ActualThemeChanged -= Linha_ActualThemeChanged;
        linha.ActualThemeChanged += Linha_ActualThemeChanged;
        AplicarCoresSelecao(linha);
    }

    private static void Linha_Loaded(object sender, RoutedEventArgs e) => AplicarCoresSelecao((TableViewRow)sender);

    private static void Linha_ActualThemeChanged(FrameworkElement sender, object args) => AplicarCoresSelecao((TableViewRow)sender);

    private static void AplicarCoresSelecao(TableViewRow linha)
    {
        if (VisualTreeHelper.GetChildrenCount(linha) == 0
            || VisualTreeHelper.GetChild(linha, 0) is not ListViewItemPresenter apresentador
            || Acessibilidade.HighContrast)
            return;

        var tema = linha.ActualTheme == ElementTheme.Light ? "Light" : "Dark";
        if (PincelDoTema(tema, "SelecaoAccentBrush") is { } selecionado)
            apresentador.SelectedBackground = selecionado;
        if (PincelDoTema(tema, "SelecaoAccentPointerOverBrush") is { } sobre)
            apresentador.SelectedPointerOverBackground = sobre;
        if (PincelDoTema(tema, "SelecaoAccentPressedBrush") is { } pressionado)
            apresentador.SelectedPressedBackground = pressionado;
        if (PincelDoTema(tema, "SelecaoAccentDisabledBrush") is { } desabilitado)
            apresentador.SelectedDisabledBackground = desabilitado;
    }

    private static Brush? PincelDoTema(string tema, string chave)
    {
        foreach (var dicionario in Application.Current.Resources.MergedDictionaries)
        {
            if (dicionario.ThemeDictionaries.TryGetValue(tema, out var tematico) && tematico is ResourceDictionary recursos
                && recursos.TryGetValue(chave, out var valor) && valor is Brush pincel)
                return pincel;
        }
        return null;
    }

    // Cliques em CheckBox/botões/caixas de texto dentro da linha seguem o comportamento normal.
    private static bool DentroDeBotao(DependencyObject? elemento, DependencyObject linha)
    {
        for (; elemento is not null && elemento != linha; elemento = VisualTreeHelper.GetParent(elemento))
            if (elemento is ButtonBase or TextBox)
                return true;
        return false;
    }

    private static T? AncestralDoTipo<T>(DependencyObject? elemento) where T : DependencyObject
    {
        while (elemento is not null and not T)
            elemento = VisualTreeHelper.GetParent(elemento);
        return elemento as T;
    }
}
```

Na tabela, **não** usar `ForceRowOrCellSelectionOnContextRequested` (a subclasse já seleciona no clique direito) nem um fallback por `RightTapped`.

Menu da página, montado na abertura:

```csharp
private void tbvObjetos_RowContextFlyoutOpening(object? sender, TableViewRowContextFlyoutEventArgs e)
{
    if (e.Flyout is not MenuFlyout menu) return;
    menu.Items.Clear();
    if (ViewModel.Objetos.ItemSelecionado is { } item && ViewModel.Ocioso)
    {
        menu.Adicionar($"Abrir {item.Nome}", Glifos.Abrir, () => ViewModel.AbrirCommand.Execute(item));
        menu.AdicionarSeparador();
    }
    menu.AdicionarItensCopia(tbvObjetos, e.Item, ViewModel.Objetos.TemSelecao);   // ver listas-e-tabelas.md
}
```

---

## Destaque de seleção (cores)

A seleção padrão do Fluent é discreta demais em listas densas. Use o accent com transparência, definido **uma vez** num dicionário de estilos da app, para os temas claro e escuro, nos **quatro estados**:

```xml
<ResourceDictionary.ThemeDictionaries>
  <ResourceDictionary x:Key="Light">
    <SolidColorBrush x:Key="SelecaoAccentBrush"            Color="{ThemeResource SystemAccentColor}" Opacity="0.22" />
    <SolidColorBrush x:Key="SelecaoAccentPointerOverBrush" Color="{ThemeResource SystemAccentColor}" Opacity="0.30" />
    <SolidColorBrush x:Key="SelecaoAccentPressedBrush"     Color="{ThemeResource SystemAccentColor}" Opacity="0.16" />
    <SolidColorBrush x:Key="SelecaoAccentDisabledBrush"    Color="{ThemeResource SystemAccentColor}" Opacity="0.12" />

    <StaticResource x:Key="NavigationViewItemBackgroundSelected"            ResourceKey="SelecaoAccentBrush" />
    <StaticResource x:Key="NavigationViewItemBackgroundSelectedPointerOver" ResourceKey="SelecaoAccentPointerOverBrush" />
    <StaticResource x:Key="NavigationViewItemBackgroundSelectedPressed"     ResourceKey="SelecaoAccentPressedBrush" />
    <StaticResource x:Key="TreeViewItemBackgroundSelected"                  ResourceKey="SelecaoAccentBrush" />
    <StaticResource x:Key="TreeViewItemBackgroundSelectedPointerOver"       ResourceKey="SelecaoAccentPointerOverBrush" />
    <StaticResource x:Key="TreeViewItemBackgroundSelectedPressed"           ResourceKey="SelecaoAccentPressedBrush" />
    <StaticResource x:Key="TreeViewItemBackgroundSelectedDisabled"          ResourceKey="SelecaoAccentDisabledBrush" />
  </ResourceDictionary>
  <ResourceDictionary x:Key="Dark">
    <SolidColorBrush x:Key="SelecaoAccentBrush"            Color="{ThemeResource SystemAccentColorLight2}" Opacity="0.28" />
    <SolidColorBrush x:Key="SelecaoAccentPointerOverBrush" Color="{ThemeResource SystemAccentColorLight2}" Opacity="0.36" />
    <SolidColorBrush x:Key="SelecaoAccentPressedBrush"     Color="{ThemeResource SystemAccentColorLight2}" Opacity="0.20" />
    <SolidColorBrush x:Key="SelecaoAccentDisabledBrush"    Color="{ThemeResource SystemAccentColorLight2}" Opacity="0.14" />
    <!-- mesmos StaticResource do tema claro -->
  </ResourceDictionary>
</ResourceDictionary.ThemeDictionaries>
```

| Controle | Como aplicar |
|---|---|
| `TreeView`, `NavigationView` | Sobrescrever as chaves `TreeViewItemBackgroundSelected*` / `NavigationViewItemBackgroundSelected*` (no App ou em `TreeView.Resources`) — funciona. |
| WinUI.TableView | Chaves no App.xaml **não funcionam**: aplicar no `ListViewItemPresenter` da linha (subclasse acima), em `ContainerContentChanging`, `Loaded` e `ActualThemeChanged`; pular em alto contraste. |
| `ListView` | Manter o estilo padrão; o item "atual" é sinalizado no template (glifo/cor accent), não pela seleção. |

Em alto contraste, nunca sobrescrever cores de seleção (o sistema define).

---

## Checklist

Ao terminar uma lista, árvore ou tabela, testar:

- [ ] Clique, Ctrl+clique, Shift+clique, Ctrl+A.
- [ ] Clique direito em item **não** selecionado e em item já selecionado (com multisseleção).
- [ ] Clique direito em área vazia da lista.
- [ ] Shift+F10 e tecla Menu com um item focado (menu abre ancorado no item).
- [ ] Menu com item removido/alterado enquanto aberto.
- [ ] Duplo clique e Enter executam a ação principal; Delete remove.
- [ ] Ctrl+C copia o que o usuário espera (com cabeçalho, em tabela).
- [ ] Seleção visível nos temas claro e escuro (e não sobrescrita em alto contraste).
- [ ] Item "atual" continua marcado após ordenar, filtrar e reordenar.
- [ ] Lista com milhares de itens: rolagem fluida, sem piscar ao ordenar.
- [ ] Seleção feita por código não dispara a lógica de seleção do usuário.

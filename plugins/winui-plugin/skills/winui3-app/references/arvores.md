# Árvores (TreeView)

## Dois modos — escolha um

| Modo | Quando usar | Como |
|---|---|---|
| **Nós** (`TreeViewNode`) | Árvore montada em código, carga sob demanda pesada (sistema de arquivos), muitas operações de inserir/remover | `trv.RootNodes.Add(new TreeViewNode { Content = item, HasUnrealizedChildren = true })` |
| **ItemsSource** | Hierarquia vinda do ViewModel (MVVM), nós observáveis | `ItemsSource="{x:Bind ViewModel.NosRaiz}"` + `TreeViewItem` no template |

Não misture os dois na mesma árvore.

### Modo nós

```xml
<TreeView x:Name="trvPastas" SelectionMode="Single"
          CanDragItems="False" CanReorderItems="False" AllowDrop="False"
          Expanding="trvPastas_Expanding"
          SelectionChanged="trvPastas_SelectionChanged"
          ContextRequested="trvPastas_ContextRequested">
  <TreeView.ItemTemplate>
    <DataTemplate x:DataType="TreeViewNode">
      <StackPanel Orientation="Horizontal" Spacing="8">
        <Image Width="16" Height="16" Source="{x:Bind ((local:ItemArvore)Content).Icone, Mode=OneWay}" />
        <TextBlock Text="{x:Bind ((local:ItemArvore)Content).Nome, Mode=OneWay}" TextTrimming="CharacterEllipsis" />
      </StackPanel>
    </DataTemplate>
  </TreeView.ItemTemplate>
</TreeView>
```

- `x:DataType="TreeViewNode"` com **cast dentro do `x:Bind`** para chegar ao modelo em `Content`.
- `Mode=OneWay` quando o nome/ícone pode mudar (ex.: troca de idioma renomeia os nós raiz).

### Modo ItemsSource

```xml
<TreeView x:Name="trvUsuario" SelectionMode="Single" KeyboardAcceleratorPlacementMode="Hidden"
          ItemsSource="{x:Bind ViewModel.NosRaiz}"
          Expanding="trvUsuario_Expanding" SelectionChanged="trvUsuario_SelectionChanged">
  <TreeView.ItemTemplate>
    <DataTemplate x:DataType="vm:NoUsuario">
      <TreeViewItem ItemsSource="{x:Bind Filhos}"
                    IsExpanded="{x:Bind Expandido, Mode=TwoWay}"
                    HasUnrealizedChildren="{x:Bind CargaPendente, Mode=OneWay}"
                    ContextFlyout="{StaticResource mfoNo}">
        <TextBlock Text="{x:Bind Texto}" Opacity="{x:Bind local:PaginaUsuario.OpacidadeNo(Apagado)}" />
      </TreeViewItem>
    </DataTemplate>
  </TreeView.ItemTemplate>
</TreeView>
```

- Nós são `ObservableObject` com `ObservableCollection<T> Filhos`, `Expandido` e `CargaPendente`; guardam o `Pai` para subir na árvore.
- Peso/opacidade/ícone por tipo de nó via funções estáticas no `x:Bind`.

## Carga sob demanda (`Expanding`)

Modo nós:

```csharp
private TreeViewNode CriarNo(ItemArvore item) =>
    new() { Content = item, HasUnrealizedChildren = !item.EhArquivo };

private void trvPastas_Expanding(TreeView sender, TreeViewExpandingEventArgs args) => CarregarFilhos(args.Node);

private void CarregarFilhos(TreeViewNode no)
{
    if (!no.HasUnrealizedChildren) return;
    no.HasUnrealizedChildren = false;          // limpar ANTES de adicionar
    foreach (var filho in ListarFilhos((ItemArvore)no.Content))
        no.Children.Add(CriarNo(filho));
}
```

- Acesso negado / erro de E/S → nó sem filhos (não derrubar a árvore).
- Expansão programática chama `CarregarFilhos(no)` **antes** de `no.IsExpanded = true`.

Modo ItemsSource (MVVM):

```csharp
private async void trvUsuario_Expanding(TreeView sender, TreeViewExpandingEventArgs args)
{
    if (args.Item is NoUsuario { CargaPendente: true } no)
        await ViewModel.ExpandirNoAsync(no);   // tratamento de erro dentro do ViewModel
}
```

- No ViewModel: carregar com `Task.Run` numa lista temporária, aplicar em `no.Filhos` na UI (`Clear` + `Add`), `CargaPendente = false`; **se falhar, `Expandido = false`** (senão fica um nó aberto e vazio).
- "Expandir tudo": repetir "achar nós pendentes → carregar" até não sobrar nenhum.

## Seleção

### Seleção feita por código não é seleção do usuário

```csharp
// Toda seleção feita pelo programa passa por aqui; o SelectionChanged só trata as do usuário.
private void SelecionarNo(TreeViewNode? no)
{
    _noSelecionado = no;
    _ignorarSelecao = true;
    try { trvPastas.SelectedNode = no; }
    finally { _ignorarSelecao = false; }
}
```

Atualizações em massa da árvore (recarregar pasta) também ficam dentro de `_ignorarSelecao = true`, e no fim limpa-se a seleção se o nó selecionado foi removido.

### Ler o nó novo de `args.AddedItems`

```csharp
// Durante o evento o SelectedItem da TreeView pode ainda ser o anterior.
private void trvArtefatos_SelectionChanged(TreeView sender, TreeViewSelectionChangedEventArgs args)
{
    var adicionado = args.AddedItems.FirstOrDefault();
    var no = adicionado as NoArtefato ?? (adicionado as TreeViewNode)?.Content as NoArtefato;
    if (no is not null)
        ViewModel.NoSelecionado = no;
    else if (args.RemovedItems.Count > 0 && sender.SelectedItem is null)
        ViewModel.NoSelecionado = null;
}
```

### Não existe "BeforeSelect" cancelável

Para "há alterações não salvas, deseja descartar?": deixar a seleção acontecer, **voltar** ao nó anterior, perguntar (assíncrono) e só então reaplicar — rechecando se o nó ainda existe:

```csharp
// O TreeView não tem um "BeforeSelect" cancelável: com alterações pendentes, a seleção volta ao
// nó anterior e só é refeita depois da confirmação (que é assíncrona e pode salvar).
private void trvPastas_SelectionChanged(TreeView sender, TreeViewSelectionChangedEventArgs args)
{
    var no = trvPastas.SelectedNode;
    if (_ignorarSelecao || no == _noSelecionado) return;
    Disparar(TrocarSelecaoAsync(no));
}

private async Task TrocarSelecaoAsync(TreeViewNode? no)
{
    if (_modificado)
    {
        SelecionarNo(_noSelecionado);                                   // reverte
        if (!await ConfirmarDescarteAsync() || (no is not null && !PertenceAArvore(no)))
            return;                                                     // o nó pode ter sido removido no meio
    }
    SelecionarNo(no);
    Abrir(no);
}
```

### `SelectedItem` por código às vezes é ignorado

No modo ItemsSource, `trv.SelectedItem = item` definido por código às vezes só "pega" depois do primeiro clique na árvore. Com o contêiner em mãos, usar **`SelectedNode`**:

```csharp
if (container is not null && trvArtefatos.NodeFromContainer(container) is { } noArvore)
    trvArtefatos.SelectedNode = noArvore;
else
    trvArtefatos.SelectedItem = item;
```

## Trazer um nó à vista (virtualização)

A árvore é **virtualizada**: por dentro é um `ListView` (`TreeViewList`) com os nós "achatados". Um nó longe da área visível **não tem contêiner** (`ContainerFromNode`/`ContainerFromItem` = null) e só existe na lista se todos os pais estiverem expandidos; o `IsExpanded` de um item só é aplicado quando o contêiner do pai existe. Só `StartBringIntoView` não funciona para nós fora da área já renderizada.

Receita: percorrer o caminho **do topo até o nó**, realizando e expandindo cada pai pelo próprio contêiner; depois selecionar e rolar **no passo seguinte** (os itens recém-expandidos só têm a posição final depois de medidos):

```csharp
private void SelecionarETrazerAVista(NoArtefato no)
{
    trvArtefatos.UpdateLayout();
    var caminho = new List<NoArtefato>();
    for (var atual = no; atual is not null; atual = atual.Pai)
        caminho.Insert(0, atual);

    TreeViewItem? container = null;
    foreach (var item in caminho)
    {
        container = RealizarContainer(item);
        if (container is null) break;
        if (item != no && !container.IsExpanded)
        {
            container.IsExpanded = true;
            trvArtefatos.UpdateLayout();
        }
    }

    container ??= RealizarContainer(no);
    if (container is not null && trvArtefatos.NodeFromContainer(container) is { } noArvore)
        trvArtefatos.SelectedNode = noArvore;
    else
        trvArtefatos.SelectedItem = no;

    // Os itens acabados de expandir só têm a posição final depois de medidos: rola no passo seguinte.
    DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () =>
    {
        trvArtefatos.UpdateLayout();
        if (RealizarContainer(no) is { } alvo)
        {
            alvo.StartBringIntoView(new BringIntoViewOptions { VerticalAlignmentRatio = 0.4, AnimationDesired = false });
            alvo.Focus(FocusState.Programmatic);
        }
    });
}

// A lista interna da TreeView contém TreeViewNode (com o item em Content) ou o próprio item.
private TreeViewItem? RealizarContainer(NoArtefato item)
{
    if (trvArtefatos.ContainerFromItem(item) is TreeViewItem realizado)
        return realizado;
    if (DescendenteDoTipo<ListViewBase>(trvArtefatos) is not { } lista
        || lista.Items.FirstOrDefault(i => i == item || (i as TreeViewNode)?.Content == item) is not { } itemLista)
        return null;
    lista.ScrollIntoView(itemLista, ScrollIntoViewAlignment.Leading);
    lista.UpdateLayout();
    return trvArtefatos.ContainerFromItem(item) as TreeViewItem ?? lista.ContainerFromItem(itemLista) as TreeViewItem;
}

private static T? DescendenteDoTipo<T>(DependencyObject raiz) where T : DependencyObject
{
    for (var i = 0; i < VisualTreeHelper.GetChildrenCount(raiz); i++)
    {
        var filho = VisualTreeHelper.GetChild(raiz, i);
        if ((filho as T ?? DescendenteDoTipo<T>(filho)) is { } achado) return achado;
    }
    return null;
}
```

Modo nós (mesma ideia, mais curta):

```csharp
private void TrazerParaVisao(TreeViewNode no)
{
    trvPastas.UpdateLayout();
    if (DescendenteDoTipo<ListView>(trvPastas) is ListView lista)
    {
        lista.ScrollIntoView(no);
        lista.UpdateLayout();
    }
    if (trvPastas.ContainerFromNode(no) is UIElement container) { container.StartBringIntoView(); return; }
    DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, () =>
        (trvPastas.ContainerFromNode(no) as UIElement)?.StartBringIntoView());
}
```

Se o pedido vem de outra tela (trocar de aba e ir para o nó), adiar o início com `DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Low, ...)` depois de trocar a aba.

## Atualização incremental (sem perder a expansão)

Recarregar uma pasta **sem** recriar os nós existentes (o que perderia o estado de expansão):

1. Dicionário dos filhos atuais por chave (ex.: `(Caminho, EhArquivo)`).
2. Remover os nós que não existem mais.
3. Inserir **só os novos, no índice certo**.
4. Recursão nas subpastas **expandidas**; pastas carregadas mas recolhidas voltam a `Children.Clear()` + `HasUnrealizedChildren = true`.

- Nó raiz sai de `RootNodes`; os demais de `Parent.Children`.
- Para achar um caminho na árvore, percorrer **só os nós já carregados**, sem expandir (o mesmo caminho pode aparecer sob raízes diferentes, ex.: Área de Trabalho e C:).

## Árvore filtrada

- Para filtro, substituir a coleção raiz inteira (`IReadOnlyList` nova) em vez de remover nós um a um; filhos podem ser `List` simples.
- Expandir tudo só quando há poucos resultados (limite configurável), senão a árvore fica enorme.

## Outras lições

- O `TreeView` **anula o arrastar e soltar** sobre ele: `CanDragItems="False" CanReorderItems="False" AllowDrop="False"`, e drops de arquivos tratados no raiz (ver [eventos-teclado-e-foco.md](eventos-teclado-e-foco.md#arrastar-e-soltar-do-explorer)).
- Ícones de arquivos/pastas do Explorer: `SHGetFileInfo` + `DrawIconEx` num DIB 32 bits no tamanho físico (16 × `RasterizationScale`) → `WriteableBitmap`, **com cache por extensão/tipo** e carregado de forma síncrona (o ícone já existe quando o nó é criado). `StorageFile.GetThumbnailAsync` **não** exibiu os ícones — não usar para isso.
- Ctrl+C na árvore: `KeyboardAccelerator` na própria `TreeView` com `KeyboardAcceleratorPlacementMode="Hidden"`.
- Cores de seleção mais visíveis: chaves `TreeViewItemBackgroundSelected*` (ver [menus-de-contexto-e-selecao.md](menus-de-contexto-e-selecao.md#destaque-de-seleção-cores)).
- Menu de contexto da árvore: ver [menus-de-contexto-e-selecao.md](menus-de-contexto-e-selecao.md#árvore-de-navegação-menu-sem-mudar-a-seleção).

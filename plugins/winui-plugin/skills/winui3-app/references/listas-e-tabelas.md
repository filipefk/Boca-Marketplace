# Listas e tabelas

Qual controle usar:

| Necessidade | Controle |
|---|---|
| Lista de itens com 1–2 linhas de texto, reordenável | `ListView` |
| Cartões/ladrilhos clicáveis | `GridView` (`SelectionMode="None"`, `IsItemClickEnabled="True"`) |
| Tabela com colunas, ordenação, filtro, redimensionar, copiar | **WinUI.TableView** (subclasse própria) |
| Itens sem seleção, layout livre | `ItemsControl`/`ItemsRepeater` |
| Hierarquia | `TreeView` → [arvores.md](arvores.md) |

Menus de contexto e cores de seleção: [menus-de-contexto-e-selecao.md](menus-de-contexto-e-selecao.md). Clique, duplo clique e teclado: [eventos-teclado-e-foco.md](eventos-teclado-e-foco.md).

---

## ListView

### Declaração e template

```xml
<!-- Reordenar arrastando: o ListView move o item na ObservableCollection. -->
<ListView x:Name="lvwFila" Padding="0,0,0,8"
          SelectionMode="Extended"
          AllowDrop="True" CanDragItems="True" CanReorderItems="True"
          ContextRequested="lvwFila_ContextRequested"
          DoubleTapped="lvwFila_DoubleTapped"
          KeyDown="lvwFila_KeyDown"
          SelectionChanged="lvwFila_SelectionChanged">
  <ListView.ItemTemplate>
    <DataTemplate x:DataType="nucleo:ItemFila">
      <Grid Padding="0,6" ColumnSpacing="12">
        <Grid.ColumnDefinitions>
          <ColumnDefinition Width="16" />
          <ColumnDefinition Width="*" />
          <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>
        <!-- item "atual": marcado no template, independente da seleção -->
        <FontIcon FontSize="14" Glyph="&#xE767;"
                  Foreground="{ThemeResource AccentTextFillColorPrimaryBrush}"
                  Visibility="{x:Bind EhAtual, Mode=OneWay}" />
        <StackPanel Grid.Column="1" VerticalAlignment="Center">
          <TextBlock Text="{x:Bind Titulo, Mode=OneWay}" TextTrimming="CharacterEllipsis" />
          <TextBlock Style="{StaticResource CaptionTextBlockStyle}" TextTrimming="CharacterEllipsis"
                     Foreground="{ThemeResource TextFillColorSecondaryBrush}">
            <Run Text="{x:Bind PrefixoSubtitulo, Mode=OneWay}" /><Run Foreground="{ThemeResource TextFillColorDisabledBrush}" Text="{x:Bind Caminho}" />
          </TextBlock>
        </StackPanel>
        <TextBlock Grid.Column="2" VerticalAlignment="Center" Text="{x:Bind DuracaoTexto, Mode=OneWay}" />
      </Grid>
    </DataTemplate>
  </ListView.ItemTemplate>
</ListView>
```

- `x:DataType` pode apontar para tipo de outro projeto (`xmlns:nucleo="using:MinhaApp.Nucleo"`).
- `Mode=OneWay` só nas propriedades que mudam; imutáveis ficam no padrão (`OneTime`).
- Dois `Run` num mesmo `TextBlock` (cores diferentes, um único corte com reticências): `</Run><Run>` **na mesma linha**, senão entra um espaço entre eles.
- `ItemsSource` = `ObservableCollection<T>` (em code-behind: `lvwFila.ItemsSource = _fila.Itens;`).
- **Não** trocar o estilo do `ListViewItem` sem necessidade: o padrão Fluent já tem seleção, hover e foco corretos.
- Lista sem seleção que ocupa a largura toda (ex.: lista de `SettingsCard`):

```xml
<ListView SelectionMode="None">
  <ListView.ItemContainerStyle>
    <Style TargetType="ListViewItem" BasedOn="{StaticResource DefaultListViewItemStyle}">
      <Setter Property="Padding" Value="0" />
      <Setter Property="HorizontalContentAlignment" Value="Stretch" />
    </Style>
  </ListView.ItemContainerStyle>
</ListView>
```

- Agrupamento: `CollectionViewSource IsSourceGrouped="True"` + `ItemsSource="{x:Bind Grupos.View}"` + `GroupStyle.HeaderTemplate` com `x:DataType`.
- Templates diferentes por tipo de item: `DataTemplateSelector` sobrescrevendo **as duas** sobrecargas de `SelectTemplateCore`.

### Item "atual" × seleção

O item em reprodução/aberto/em edição **não é a seleção**:

- Fica numa propriedade do item (`EhAtual`), definida pelo modelo, e é mostrado no template (glifo com cor accent, negrito...).
- O modelo guarda o atual **por referência** (`ItemFila? Atual`), não por índice — assim reordenar, filtrar ou remover itens não "muda" o atual.
- Ao trocar: `anterior.EhAtual = false; novo.EhAtual = true;`.
- Selecionar o atual só quando faz sentido (ex.: botão "ir para o que está tocando"): `lvwFila.SelectedItem = atual; lvwFila.ScrollIntoView(atual);`.

### Ordenar, embaralhar e reordenar

- O `ListView` com `CanReorderItems` faz Remove/Insert na `ObservableCollection` sozinho — por isso o atual é guardado por referência.
- Ordenação/embaralhamento em lote: calcular a nova ordem no modelo e aplicar com **`Move`** (não `Clear` + `Add`: o `ListView` mantém os contêineres e a seleção):

```csharp
// Move (e não Clear + Add) faz o ListView manter os itens e a seleção.
for (var destino = 0; destino < novaOrdem.Count; destino++)
{
    var origem = Itens.IndexOf(novaOrdem[destino]);
    if (origem != destino) Itens.Move(origem, destino);
}
```

- **Aplicar tudo de uma vez**, na thread de UI: em fatias (com progresso) a lista é redesenhada várias vezes e **pisca**.
- Como a UI fica ocupada durante o `Move`, um indicador de progresso precisa ser **animação de compositor** (roda fora da thread de UI) — ver [dialogos-pickers-e-async.md](dialogos-pickers-e-async.md#animação-enquanto-a-ui-está-ocupada).
- Depois de ordenar: `lvwFila.ScrollIntoView(atual ?? primeiro)`.
- Comparação de texto para ordenar: `CompareOptions.IgnoreCase | IgnoreNonSpace | NumericOrdering` (ignora acento e ordena "2" antes de "10"); vazios por último; critérios de desempate com `ThenBy`.

### Filtro

- Quando filtrado, o `ListView` mostra uma **segunda `ObservableCollection`** sincronizada por Move/Insert/Remove (mantém contêineres e seleção):

```csharp
for (var i = _itensFiltrados.Count - 1; i >= 0; i--)
    if (!manter.Contains(_itensFiltrados[i])) _itensFiltrados.RemoveAt(i);

for (var i = 0; i < desejados.Count; i++)
{
    var item = desejados[i];
    if (i < _itensFiltrados.Count && ReferenceEquals(_itensFiltrados[i], item)) continue;
    var origem = _itensFiltrados.IndexOf(item);
    if (origem >= 0) _itensFiltrados.Move(origem, i);
    else _itensFiltrados.Insert(i, item);
}
```

- Trocar o `ItemsSource` só quando muda (`if (!ReferenceEquals(lvwFila.ItemsSource, fonte)) lvwFila.ItemsSource = fonte;`).
- **Desligar a reordenação enquanto filtrado** (`CanReorderItems = CanDragItems = false`): reordenar só faz sentido com a lista completa.
- Ao voltar para a lista completa: reselecionar o atual e rolar até ele.
- **`ScrollIntoView` de um item que não está na fonte atual não tem para onde ir**: conferir antes.
- Debounce do texto: `DispatcherQueueTimer` de ~150 ms, `IsRepeating = false`, reiniciado (`Stop()` + `Start()`) a cada `TextChanged`.
- Busca: cada palavra precisa casar com algum campo, com `CompareInfo.IndexOf(..., CompareOptions.IgnoreCase | IgnoreNonSpace)`.
- Esc no campo de filtro limpa o filtro.
- Estado vazio / sem resultados: um `StackPanel` com glifo e texto **sobreposto** à lista, com `IsHitTestVisible="False"`, trocando o texto entre "lista vazia" e "nenhum resultado".

### Desempenho com muitos itens

- Confiar na virtualização padrão (`ItemsStackPanel`); não colocar o `ListView` dentro de um `ScrollViewer` ou `StackPanel` (mata a virtualização).
- Handler de `CollectionChanged` faz **só o que é barato por item**. Totais (soma de duração, contagem) e refiltragem vão **em lote**, por um timer de taxa que **não adia**:

```csharp
// Limita a frequência sem adiar: chamadas seguidas não reiniciam a espera.
private void AgendarResumo()
{
    if (!_timerResumo.IsRunning) _timerResumo.Start();   // Interval ~200 ms, IsRepeating = false
}
```

- Carga de dados por item (metadados, miniaturas) em segundo plano com poucos leitores fixos (ex.: 8 laços puxando de um conjunto de pendentes), **priorizando os itens visíveis**:

```csharp
if (lvwFila.ItemsPanelRoot is ItemsStackPanel painel && painel.FirstVisibleIndex >= 0)
{
    var ultimo = Math.Min(painel.LastVisibleIndex, lvwFila.Items.Count - 1);
    for (var i = painel.FirstVisibleIndex; i <= ultimo; i++)
        if (lvwFila.Items[i] is ItemFila visivel && _pendentes.Remove(visivel)) return visivel;
}
```

- **Contador de geração** (`_geracaoCarga++` ao limpar a lista) para descartar resultados de cargas obsoletas.
- **O `ItemsPanelRoot` é recriado quando o `ItemsSource` troca**: não guardar referência a ele.
- Enquanto uma operação longa roda: desabilitar a lista/filtro e mostrar uma `ProgressBar` **sobreposta** (não numa linha própria, para a lista não "pular").
- Leitura em massa de propriedades de arquivos: `QueryOptions` + `SetPropertyPrefetch` + `IndexerOption.UseIndexerWhenAvailable`, em páginas de ~200; copiar cada página dentro de try (o serviço de consulta do Windows pode morrer no meio — `RPC_E_SERVER_DIED_DNE`) e completar o resto com leitura individual.

### Visual de rolagem

- O `ScrollViewer` interno marca a roda do mouse como tratada: para reagir à roda, `AddHandler(PointerWheelChangedEvent, ..., handledEventsToo: true)`.
- Encontrar o `ScrollViewer` interno com busca recursiva no `VisualTreeHelper` no `Loaded`. Ao comparar offsets, usar tolerância de 0,5 px (DPI fracionário).

---

## GridView de cartões

```xml
<GridView SelectionMode="None" IsItemClickEnabled="True" ItemClick="gvwFerramentas_ItemClick"
          ItemsSource="{x:Bind Ferramentas}">
  <GridView.ItemTemplate>
    <DataTemplate x:DataType="local:Ferramenta"> ... </DataTemplate>
  </GridView.ItemTemplate>
</GridView>
```

```csharp
private void gvwFerramentas_ItemClick(object sender, ItemClickEventArgs e)
{
    if (e.ClickedItem is Ferramenta ferramenta) Abrir(ferramenta);
}
```

Botão dentro de um item de `ItemsControl`/`ListView` sem seleção: no `Click`, o item vem de `(sender as FrameworkElement)?.DataContext`.

---

## WinUI.TableView

Biblioteca de tabela sobre `ListView` (pacote `WinUI.TableView`). Usar sempre uma **subclasse própria** (`TabelaFerramenta : TableView`) que corrige o comportamento de mouse, menu de contexto e cores de seleção — código completo em [menus-de-contexto-e-selecao.md](menus-de-contexto-e-selecao.md#subclasse-da-tableview).

### Estilo padrão

```xml
<Style x:Key="TabelaStyle" TargetType="tv:TableView">
  <Setter Property="AutoGenerateColumns" Value="False" />
  <Setter Property="IsReadOnly" Value="True" />
  <Setter Property="SelectionMode" Value="Extended" />
  <Setter Property="SelectionUnit" Value="Row" />
  <Setter Property="CanFilterColumns" Value="True" />
  <Setter Property="CanSortColumns" Value="True" />
  <Setter Property="CanResizeColumns" Value="True" />
  <Setter Property="CornerButtonMode" Value="SelectAll" />
  <Setter Property="GridLinesVisibility" Value="Horizontal" />
  <Setter Property="ShowDragRectangle" Value="False" />
  <Setter Property="MaxColumnWidth" Value="450" />
  <Setter Property="Background" Value="{ThemeResource CardBackgroundFillColorDefaultBrush}" />
  <Setter Property="BorderBrush" Value="{ThemeResource CardStrokeColorDefaultBrush}" />
  <Setter Property="BorderThickness" Value="1" />
  <Setter Property="CornerRadius" Value="{StaticResource OverlayCornerRadius}" />
</Style>
```

### Colunas

```xml
<controles:TabelaFerramenta x:Name="tbvObjetos" Style="{StaticResource TabelaStyle}"
                            ItemsSource="{x:Bind ViewModel.Objetos.Itens}">
  <controles:TabelaFerramenta.RowContextFlyout>
    <MenuFlyout />
  </controles:TabelaFerramenta.RowContextFlyout>
  <controles:TabelaFerramenta.ConditionalCellStyles>
    <tv:TableViewConditionalCellStyle Predicate="{x:Bind EhInvalido}" Style="{StaticResource CelulaCriticaStyle}" />
  </controles:TabelaFerramenta.ConditionalCellStyles>
  <controles:TabelaFerramenta.Columns>
    <tv:TableViewTemplateColumn Header="" Width="48" CanSort="False" CanFilter="False" CanResize="False">
      <tv:TableViewTemplateColumn.CellTemplate>
        <DataTemplate x:DataType="vm:ItemObjeto">
          <CheckBox IsChecked="{x:Bind Marcado, Mode=TwoWay}" MinWidth="0" Padding="0" HorizontalAlignment="Center" />
        </DataTemplate>
      </tv:TableViewTemplateColumn.CellTemplate>
    </tv:TableViewTemplateColumn>
    <tv:TableViewTextColumn Header="Nome" Binding="{Binding Nome}" />
    <tv:TableViewTextColumn Header="Criado em" Binding="{Binding CriadoEmTexto}" SortMemberPath="CriadoEm" />
  </controles:TabelaFerramenta.Columns>
</controles:TabelaFerramenta>
```

Os eventos da biblioteca são assinados no construtor da página (como no projeto de origem):

```csharp
tbvObjetos.RowContextFlyoutOpening += tbvObjetos_RowContextFlyoutOpening;
tbvObjetos.CellDoubleTapped += tbvObjetos_CellDoubleTapped;
AuxiliarTabela.Anexar(tbvObjetos, ViewModel.Objetos);   // seleção → ViewModel, Ctrl+C, largura das colunas
```

- **Propriedades da subclasse qualificadas com o nome da subclasse** (`controles:TabelaFerramenta.Columns`, não `tv:TableView.Columns`).
- **Colunas de texto exigem `{Binding}`** (não `x:Bind`). Colunas de template podem usar `x:Bind` com `x:DataType`.
- Datas, durações, números: coluna com o **texto formatado** e `SortMemberPath` apontando para o **valor bruto** (ordena certo e exibe bonito).
- Cores de linha: `ConditionalCellStyles` com predicado definido na página:

```csharp
public Predicate<TableViewConditionalCellStyleContext> EhInvalido { get; } =
    contexto => contexto.DataItem is ItemObjeto { Invalido: true };
```

```xml
<Style x:Key="CelulaCriticaStyle" TargetType="tv:TableViewCell">
  <Setter Property="Foreground" Value="{ThemeResource SystemFillColorCriticalBrush}" />
</Style>
<!-- também: SystemFillColorCautionBrush, SystemFillColorSuccessBrush, TextFillColorTertiaryBrush (apagado),
     Background SystemFillColorNeutralBackgroundBrush (destacado) -->
```

### Colunas dinâmicas (resultado de consulta)

```csharp
tbvResultado.Columns.Clear();
for (var i = 0; i < ViewModel.Colunas.Count; i++)
    tbvResultado.Columns.Add(new TableViewTextColumn
    {
        Header = ViewModel.Colunas[i],
        Binding = new Binding { Path = new PropertyPath($"Valores[{i}]") },
    });
AuxiliarTabela.ObservarColunas(tbvResultado);   // ver "bug da largura da coluna"
```

- Linha = objeto com `List<string> Valores` já formatados (e `ValoresBrutos` se precisar).
- Recriar colunas **só se os nomes mudaram** (`if (!Colunas.SequenceEqual(resultado.Colunas)) { Linhas.Clear(); Colunas = ...; }`), senão a tabela perde largura e ordenação a cada atualização.

### Bug da largura da coluna

Ao redimensionar a coluna pelo cabeçalho, as células das linhas já exibidas podem ficar com a largura antiga. Reaplicar a largura nas células visíveis sempre que a largura de uma coluna mudar:

```csharp
// WinUI.TableView 1.5.x: ao redimensionar a coluna pelo cabeçalho, as células das linhas já
// exibidas podem ficar com a largura antiga.
private static readonly ConditionalWeakTable<TableView, SincroniaLargura> Sincronias = new();

public static void ManterLargurasSincronizadas(TableView tabela)
{
    Sincronias.GetOrCreateValue(tabela).Tabela = tabela;
    ObservarColunas(tabela);
    if (tabela.Columns is INotifyCollectionChanged observavel)
        observavel.CollectionChanged += (_, _) => ObservarColunas(tabela);
}

// Colunas criadas depois (ex.: a partir do resultado de uma consulta) precisam ser registradas:
// a coleção de colunas do TableView nem sempre avisa as inclusões.
public static void ObservarColunas(TableView tabela)
{
    if (!Sincronias.TryGetValue(tabela, out var sincronia)) return;
    foreach (var coluna in tabela.Columns) sincronia.Observar(coluna);
    sincronia.Agendar();
}

private sealed class SincroniaLargura
{
    private readonly ConditionalWeakTable<TableViewColumn, object> _observadas = new();
    private bool _pendente;
    public TableView? Tabela { get; set; }

    public void Observar(TableViewColumn coluna)
    {
        if (_observadas.TryGetValue(coluna, out _)) return;
        _observadas.Add(coluna, new object());
        coluna.RegisterPropertyChangedCallback(TableViewColumn.ActualWidthProperty, (_, _) => Agendar());
        coluna.RegisterPropertyChangedCallback(TableViewColumn.WidthProperty, (_, _) => Agendar());
    }

    public void Agendar()
    {
        if (_pendente || Tabela is not { } tabela) return;
        _pendente = true;
        tabela.DispatcherQueue.TryEnqueue(() => { _pendente = false; SincronizarCelulas(tabela); });
    }
}

private static void SincronizarCelulas(TableView tabela)
{
    if (tabela.ItemsPanelRoot is not { } painel) return;
    foreach (var linha in painel.Children.OfType<TableViewRow>())
    {
        var mudou = false;
        foreach (var celula in linha.Cells)
        {
            if (celula.Column is not { } coluna || double.IsNaN(coluna.ActualWidth)) continue;
            if (celula.Width != coluna.ActualWidth || Math.Abs(celula.ActualWidth - coluna.ActualWidth) > 0.5)
            {
                celula.Width = coluna.ActualWidth;
                celula.InvalidateMeasure();
                mudou = true;
            }
        }
        if (mudou) { linha.InvalidateMeasure(); linha.InvalidateArrange(); }
    }
}
```

### Duplo clique

```csharp
// Usa o evento da célula: com a tabela somente leitura, a célula marca o duplo clique como
// tratado e o RowDoubleTapped nunca dispara. A coluna do checkbox fica de fora.
private void tbvObjetos_CellDoubleTapped(object? sender, TableViewCellDoubleTappedEventArgs e)
{
    if (e.Cell.Column is not TableViewTemplateColumn && e.Item is ItemObjeto item && ViewModel.Ocioso)
        Disparar(ViewModel.AbrirAsync(item));
}
```

**Não** usar `DoubleTapped` (do XAML) nem `RowDoubleTapped` em tabela somente leitura.

### Copiar

- Tratar o evento `CopyToClipboard` da tabela (`e.Handled = true`) para Ctrl+C copiar as **linhas selecionadas como TSV com cabeçalho**.
- Copiar o **texto exibido** (`coluna.GetCellContent(item)`), só das colunas `TableViewBoundColumn` visíveis que não são `TableViewCheckBoxColumn`, na ordem `coluna.Order ?? int.MaxValue`.
- No menu de contexto, sempre: "Copiar célula" (se a célula clicada é conhecida), "Copiar linhas selecionadas" (se há seleção) e "Copiar toda a lista".
- `RowContextFlyoutOpening` não informa a célula: a subclasse guarda a coluna do clique direito; pelo teclado, usar `tabela.CurrentCellSlot` (`slot.Row`, `slot.Column`).

```csharp
public static class AuxiliarTabela
{
    // Mantém a seleção do ViewModel em sincronia e faz Ctrl+C copiar as linhas selecionadas com cabeçalho.
    public static void Anexar<T>(TabelaFerramenta tabela, ListaItens<T> lista) where T : class
    {
        tabela.SelectionChanged += (_, _) => lista.Selecionados = tabela.SelectedItems.OfType<T>().ToList();
        tabela.CopyToClipboard += (_, e) =>
        {
            e.Handled = true;
            CopiarLinhas(tabela, tabela.SelectedItems.Cast<object>());
        };
        ManterLargurasSincronizadas(tabela);
    }

    public static void AdicionarItensCopia(this MenuFlyout menu, TableView tabela, object? item, bool temSelecao)
    {
        if (item is not null && ColunaClicada(tabela, item) is { } coluna)
            menu.Adicionar("Copiar célula", Glifos.Copiar, () => CopiarCelula(coluna, item));
        if (temSelecao)
            menu.Adicionar("Copiar linhas selecionadas", Glifos.Copiar, () => CopiarLinhas(tabela, tabela.SelectedItems.Cast<object>()));
        menu.Adicionar("Copiar toda a lista", null, () => CopiarLinhas(tabela, tabela.Items.Cast<object>()));
    }

    // Copia o texto exibido nas colunas de dados (as colunas de checkbox ficam de fora).
    public static void CopiarLinhas(TableView tabela, IEnumerable<object> itens)
    {
        var linhas = itens.ToList();
        if (linhas.Count == 0) return;
        var colunas = tabela.Columns.OfType<TableViewBoundColumn>().Where(EhColunaDeDados)
            .OrderBy(c => c.Order ?? int.MaxValue).ToList();
        var texto = new StringBuilder();
        texto.AppendLine(string.Join('\t', colunas.Select(c => c.Header?.ToString() ?? "")));
        foreach (var item in linhas)
            texto.AppendLine(string.Join('\t', colunas.Select(c => c.GetCellContent(item)?.ToString() ?? "")));
        ServicoClipboard.DefinirTexto(texto.ToString());
    }

    private static bool EhColunaDeDados(TableViewColumn coluna) =>
        coluna is TableViewBoundColumn and not TableViewCheckBoxColumn && coluna.Visibility == Visibility.Visible;

    // O RowContextFlyoutOpening não informa a célula; a TabelaFerramenta guarda a do clique direito.
    private static TableViewColumn? ColunaClicada(TableView tabela, object item)
    {
        TableViewColumn? coluna = null;
        if (tabela is TabelaFerramenta { ItemContexto: { } itemContexto } ferramenta && ReferenceEquals(itemContexto, item))
            coluna = ferramenta.ColunaContexto;
        // Menu aberto pelo teclado (Shift+F10): usa a célula atual.
        else if (tabela.CurrentCellSlot is { } slot && slot.Column >= 0 && slot.Column < tabela.Columns.Count
                 && slot.Row >= 0 && slot.Row < tabela.Items.Count && ReferenceEquals(tabela.Items[slot.Row], item))
            coluna = tabela.Columns[slot.Column];
        return coluna is not null && EhColunaDeDados(coluna) ? coluna : null;
    }
}
```

(Tabulações ou quebras de linha dentro dos valores devem ser trocadas por espaço antes de montar o TSV.)

### Seleção × checkbox

- Seleção (linhas destacadas) e marcação (checkbox) são **conceitos diferentes**: o menu fala em "linhas selecionadas"; ações em lote (extrair, encerrar) usam marcados **e** selecionados conforme o caso, e o texto deixa isso claro.
- Sincronizar a seleção com o ViewModel no `SelectionChanged`: `lista.Selecionados = tabela.SelectedItems.OfType<T>().ToList();` e expor `ItemSelecionado` só quando há exatamente uma linha selecionada.
- "Marcar todos" com `CheckBox IsThreeState="False"` ligado a um `bool?`: **ao ser clicado ele passa por `null`** — tratar `null` como "desmarcar todos".
- Recarregar a lista: `Itens.Clear()` + `Add` por item e limpar a seleção do ViewModel.

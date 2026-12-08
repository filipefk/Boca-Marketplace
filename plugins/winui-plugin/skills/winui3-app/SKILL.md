---
name: winui3-app
description: Regras, boas práticas e lições aprendidas para criar e manter aplicações WinUI 3 (Windows App SDK, .NET 10) com visual Fluent Design do Windows 11 — configuração do projeto e publicação não empacotada, janela com Mica e TitleBar, temas por ThemeResource, arquitetura (code-behind ou MVVM) e, principalmente, ListView, TreeView e tabelas (WinUI.TableView) — seleção, clique e duplo clique, menu de contexto, destaque de seleção, virtualização, filtro, ordenação e arrastar e soltar. Use ao criar, revisar ou corrigir código XAML/C# de apps WinUI 3. Não requer variáveis de ambiente.
---

## Como usar

Esta é uma skill de **conhecimento**: não chama API nem precisa de credenciais. Aplique-a sempre que for criar, alterar, revisar ou depurar uma aplicação WinUI 3.

1. Antes de escrever código de um tema (lista, árvore, tabela, menu, diálogo...), leia a referência correspondente no índice abaixo. As lições ali vieram de bugs reais e quase sempre contrariam o "jeito óbvio".
2. Se o projeto já existe, leia o `CLAUDE.md` dele e siga as convenções já adotadas; esta skill complementa, não substitui.
3. Não faça build automaticamente — o usuário compila no Visual Studio. Só faça build se ele pedir.
4. Ao terminar uma funcionalidade com lista/árvore/tabela, confira o checklist de [menus-de-contexto-e-selecao.md](references/menus-de-contexto-e-selecao.md#checklist).

```
/winui3-app                                  # aplica as regras na tarefa atual
/winui3-app nova app <nome>                  # cria a estrutura de uma app nova seguindo as regras
/winui3-app revisar <arquivo ou pasta>       # revisa código existente contra as regras
```

## Regras essenciais

**Projeto e publicação** — [projeto-e-publicacao.md](references/projeto-e-publicacao.md)
1. App **não empacotado** (`WindowsPackageType=None`), Windows App SDK junto do app (`WindowsAppSDKSelfContained=true`) e .NET dependente do framework (`SelfContained=false`).
2. **`EnableMsixTooling=true` é obrigatório**: sem ele o `.pri` (XAML compilado) não é publicado e o exe instalado fecha ao abrir (`0xC000027B`).
3. Nada é gravado na pasta do programa: dados em `%LocalAppData%` (ou registro), inclusive `WEBVIEW2_USER_DATA_FOLDER`.

**Janela e Fluent** — [janela-e-fluent.md](references/janela-e-fluent.md)
4. `MicaBackdrop` + controle `TitleBar` com `ExtendsContentIntoTitleBar = true` e `SetTitleBar(...)`.
5. Cores **só por `{ThemeResource}`** (nada fixo). Em controles criados em código, `Application.Current.Resources[...]` devolve o pincel do tema do Windows, não do elemento.
6. `AppWindow.Resize` usa pixels físicos: multiplicar pelo `XamlRoot.RasterizationScale`, no `Loaded` (o `XamlRoot` é nulo no construtor).
7. `AdaptiveTrigger` em `Window` não é confiável: layout responsivo no `SizeChanged`.

**Arquitetura** — [arquitetura.md](references/arquitetura.md)
8. Por porte: app de uma janela → code-behind em partials da janela por funcionalidade; app com várias telas → MVVM (CommunityToolkit.Mvvm) + DI (Generic Host) + projeto Core sem referência ao WinUI.
9. `x:Bind` (compilado, com `x:DataType`) por padrão; funções estáticas no `x:Bind` no lugar de conversores.

**Listas e tabelas** — [listas-e-tabelas.md](references/listas-e-tabelas.md)
10. O item "atual" (tocando, aberto, em edição) é marcado **no template**, por uma propriedade do item, e guardado **por referência** — nunca confundir com a seleção nem guardar por índice.
11. Reordenar/ordenar com `ObservableCollection.Move` (nunca `Clear` + `Add`) e **numa passada só** — em fatias a lista pisca.
12. Filtro: segunda coleção sincronizada por Move/Insert/Remove; trocar o `ItemsSource` só quando muda; desligar a reordenação enquanto filtrado.
13. WinUI.TableView: subclasse própria; colunas de texto com `{Binding}` (não `x:Bind`); duplo clique pelo **`CellDoubleTapped`** (em tabela somente leitura o `RowDoubleTapped`/`DoubleTapped` não dispara).

**Árvores** — [arvores.md](references/arvores.md)
14. Carga sob demanda no `Expanding` com `HasUnrealizedChildren` (limpar a flag antes de adicionar os filhos).
15. Toda seleção feita por código passa por um método com flag (`_ignorarSelecao`); o `SelectionChanged` trata só a do usuário e lê o nó de `args.AddedItems`.
16. A árvore é virtualizada: para trazer um nó à vista, expandir os pais pelo contêiner, usar o `ListView` interno (`ScrollIntoView` + `UpdateLayout`) e depois `StartBringIntoView` adiado em `DispatcherQueuePriority.Low`.

**Menu de contexto e seleção** — [menus-de-contexto-e-selecao.md](references/menus-de-contexto-e-selecao.md)
17. Menu de contexto pelo **`ContextRequested`** (mouse, tecla Menu, Shift+F10 e toque longo), achando o item pelo contêiner sob `e.OriginalSource`; sem contêiner (teclado) → item selecionado; `TryGetPosition` → `ShowAt` com `Position`.
18. Clique direito em lista: se o item não estava selecionado, seleciona só ele (como o Explorer). Em árvore de navegação: abrir o menu para o nó sob o clique **sem mudar a seleção**.
19. Destaque de seleção: sobrescrever as chaves `TreeViewItemBackgroundSelected*` / `NavigationViewItemBackgroundSelected*` em `ThemeDictionaries` (Light e Dark, os 4 estados). Na TableView isso não funciona: aplicar no `ListViewItemPresenter` da linha.

**Eventos, teclado e foco** — [eventos-teclado-e-foco.md](references/eventos-teclado-e-foco.md)
20. `SelectionChanged` só atualiza estado (habilita ações); a ação principal vai no duplo clique / `ItemClick` / Enter.
21. Quando o controle já trata o evento (ListView no arraste, ScrollViewer na roda, Slider e TableView no ponteiro, WebView2 no drop), registrar com `AddHandler(..., handledEventsToo: true)`.
22. `KeyboardAcceleratorPlacementMode="Hidden"` nos aceleradores, senão o WinUI acrescenta "Ctrl+X" às dicas.
23. Não tratar `XButton1/2` no `PointerPressed`: os botões laterais do mouse já chegam como `GoBack`/`GoForward` (navegaria duas vezes).

**Diálogos, pickers e async** — [dialogos-pickers-e-async.md](references/dialogos-pickers-e-async.md)
24. Um `ContentDialog` aberto por vez por janela: fila com `SemaphoreSlim(1,1)`; dentro de um diálogo, nunca abrir outro (usar Flyout/InfoBar).
25. **O único `async void` é o `Disparar(Task)` com try/catch** — exceção relançada por `async void` derruba o processo mesmo com `UnhandledException.Handled = true`.
26. Pickers novos `Microsoft.Windows.Storage.Pickers.*(AppWindow.Id)` — sem `InitializeWithWindow`/HWND.
27. A propriedade `DispatcherQueue` da janela só pode ser lida na thread de UI: guardar no construtor e usar `TryEnqueue` a partir de outras threads.

**WebView2** — [webview2.md](references/webview2.md)
28. Origem virtual (`SetVirtualHostNameToFolderMapping`), navegação travada, `DefaultBackgroundColor` pelo tema e queda para `TextBox` sem o runtime.

## Referências

- [projeto-e-publicacao.md](references/projeto-e-publicacao.md) — csproj modelo, `.slnx`, manifest, instância única, publicação e instalador
- [janela-e-fluent.md](references/janela-e-fluent.md) — Mica, TitleBar, tamanho da janela, temas, estilos, CommandBar, InfoBar, ícones
- [arquitetura.md](references/arquitetura.md) — code-behind × MVVM, configurações, localização, navegação
- [listas-e-tabelas.md](references/listas-e-tabelas.md) — ListView, GridView, filtro, ordenação, desempenho e WinUI.TableView
- [arvores.md](references/arvores.md) — TreeView por nós ou ItemsSource, carga sob demanda, seleção, trazer à vista, atualização incremental
- [menus-de-contexto-e-selecao.md](references/menus-de-contexto-e-selecao.md) — ContextRequested, seleção no clique direito, menu da TableView, cores de seleção
- [eventos-teclado-e-foco.md](references/eventos-teclado-e-foco.md) — clique × seleção, teclado, aceleradores, handledEventsToo, arrastar e soltar
- [dialogos-pickers-e-async.md](references/dialogos-pickers-e-async.md) — ContentDialog, pickers, DispatcherQueue, async e tratamento de exceções
- [webview2.md](references/webview2.md) — WebView2 seguro, comunicação com a página e editor Monaco

## Convenções de código

- **Nomes em português**: classes, métodos, campos e propriedades (`JanelaPrincipal`, `ItemFila`, `CarregarFilhos`, `_noSelecionado`).
- **`x:Name` com prefixo do tipo + nome em português**:

  | Prefixo | Controle | Prefixo | Controle |
  |---|---|---|---|
  | `grd` | Grid | `lvw` | ListView |
  | `stk` | StackPanel | `gvw` | GridView |
  | `brd` | Border | `trv` | TreeView |
  | `tlb` | TitleBar | `tbv` | TableView |
  | `cbr` | CommandBar | `mfo` | MenuFlyout |
  | `abb` | AppBarButton | `mfi` | MenuFlyoutItem |
  | `atb` | AppBarToggleButton | `rmi` | RadioMenuFlyoutItem |
  | `btn` | Button | `fly` | Flyout |
  | `txt` | TextBox | `ifb` | InfoBar |
  | `txb` | TextBlock | `dlg` | ContentDialog |
  | `asb` | AutoSuggestBox | `wvw` | WebView2 |
  | `nbx` | NumberBox | `nav` | NavigationView |
  | `chk` | CheckBox | `frm` | Frame |
  | `tgs` | ToggleSwitch | `col` | ColumnDefinition |
  | `fnt` | FontIcon | `img` | Image |

- Partials da janela/página aninhados no XAML com `DependentUpon` (`JanelaPrincipal.Arvore.cs`, `JanelaPrincipal.Fila.cs`...).
- Sem comentários XML `<summary>`; comentar só o que não é óbvio — **principalmente os contornos de bugs do WinUI**, explicando o porquê (é isso que evita que alguém "simplifique" e reintroduza o bug).
- Textos da interface nunca fixos no código: arquivos `.resw` (veja [arquitetura.md](references/arquitetura.md#localização)).
- Ícones: glifos da **Segoe Fluent Icons** (`FontIcon Glyph="&#xE8C8;"`), com tooltip e `AutomationProperties.Name` em botões só de ícone.
- `Nullable` ligado, `AnalysisLevel` `latest-recommended` e **zero warnings**.
- P/Invoke só quando nenhuma API WinUI/WinRT resolve, com `LibraryImport` em `NativeMethods.cs` (`DllImport` só onde o `LibraryImport` não suporta, ex.: structs com `ByValTStr`).
- Verificação é feita executando a app (não há testes automatizados de UI): descreva ao usuário o que testar com mouse, teclado (Shift+F10, Enter, Delete, Ctrl/Shift+clique) e nos temas claro e escuro.

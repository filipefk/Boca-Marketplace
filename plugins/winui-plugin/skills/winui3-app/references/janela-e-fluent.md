# Janela e Fluent Design

## App.xaml

```xml
<Application.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <XamlControlsResources xmlns="using:Microsoft.UI.Xaml.Controls" />
      <ResourceDictionary Source="/Estilos/EstilosApp.xaml" />
    </ResourceDictionary.MergedDictionaries>
  </ResourceDictionary>
</Application.Resources>
```

- **Não** definir `RequestedTheme` na `Application`: a app segue o tema do Windows.
- No construtor da `App`, **antes** do `InitializeComponent`: `PrimaryLanguageOverride`, `WEBVIEW2_USER_DATA_FOLDER` e os tratadores de exceção (veja [dialogos-pickers-e-async.md](dialogos-pickers-e-async.md#exceções)).

## Janela: Mica + TitleBar

```xml
<Window x:Class="MinhaApp.JanelaPrincipal" ...>
  <Window.SystemBackdrop>
    <MicaBackdrop />
  </Window.SystemBackdrop>

  <Grid x:Name="grdRaiz">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />   <!-- TitleBar -->
      <RowDefinition Height="Auto" />   <!-- CommandBar -->
      <RowDefinition Height="Auto" />   <!-- InfoBar -->
      <RowDefinition Height="*" />      <!-- conteúdo -->
    </Grid.RowDefinitions>

    <TitleBar x:Name="tlbTitulo" Title="Minha App"
              IsBackButtonVisible="False" IsPaneToggleButtonVisible="True"
              PaneToggleRequested="tlbTitulo_PaneToggleRequested">
      <TitleBar.IconSource>
        <ImageIconSource ImageSource="ms-appx:///Assets/MinhaApp.ico" />
      </TitleBar.IconSource>
      <TitleBar.RightHeader>
        <!-- botões SubtleButtonStyle opcionais -->
      </TitleBar.RightHeader>
    </TitleBar>
    ...
```

```csharp
public JanelaPrincipal()
{
    InitializeComponent();
    _filaInterface = DispatcherQueue;          // só pode ser lido na thread de UI: guardar aqui
    ExtendsContentIntoTitleBar = true;
    SetTitleBar(tlbTitulo);
    AppWindow.SetIcon(Path.Combine(AppContext.BaseDirectory, "Assets", "MinhaApp.ico"));
    AppWindow.Closing += AppWindow_Closing;
    grdRaiz.Loaded += grdRaiz_Loaded;
}
```

- `ms-appx:///` funciona em app sem pacote graças ao `.pri`.
- Atualizar `Title` da janela **e** `tlbTitulo.Title` juntos (a barra de tarefas usa o da janela).
- Com `NavigationView`: `IsPaneToggleButtonVisible="False"` e `IsTitleBarAutoPaddingEnabled="False"` nela, e o botão de painel fica no `TitleBar` (`PaneToggleRequested` → `navMenu.IsPaneOpen = !navMenu.IsPaneOpen`).

## Tamanho e posição

`AppWindow` trabalha em **pixels físicos**; os tamanhos em XAML são lógicos. O `XamlRoot` é nulo no construtor, então isso vai no `Loaded`:

```csharp
private void grdRaiz_Loaded(object sender, RoutedEventArgs e)
{
    var escala = grdRaiz.XamlRoot.RasterizationScale;
    if (AppWindow.Presenter is OverlappedPresenter presenter)
    {
        presenter.PreferredMinimumWidth = (int)(640 * escala);
        presenter.PreferredMinimumHeight = (int)(480 * escala);
    }
    AppWindow.Resize(new SizeInt32((int)(1100 * escala), (int)(720 * escala)));

    var area = DisplayArea.GetFromWindowId(AppWindow.Id, DisplayAreaFallback.Nearest).WorkArea;
    AppWindow.Move(new PointInt32(area.X + (area.Width - AppWindow.Size.Width) / 2,
                                  area.Y + (area.Height - AppWindow.Size.Height) / 2));
}
```

## Fechar com alterações pendentes

```csharp
private bool _fechamentoConfirmado;

private void AppWindow_Closing(AppWindow sender, AppWindowClosingEventArgs args)
{
    if (_fechamentoConfirmado || !_modificado) return;
    args.Cancel = true;
    Disparar(ConfirmarFechamentoAsync());
}

private async Task ConfirmarFechamentoAsync()
{
    if (!await ConfirmarDescarteAsync()) return;
    _fechamentoConfirmado = true;
    Close();
}
```

Salvar configurações/estado e liberar recursos (`MediaPlayer`, timers) no `Window.Closed`. `Window` não é `IDisposable`: suprimir o CA1001 com justificativa.

## Temas

- **Cores só por `{ThemeResource}`** — nada de cor fixa, para funcionar no claro, escuro e alto contraste.
- Troca de tema pela app (opcional): `grdRaiz.RequestedTheme = ElementTheme.Dark` no elemento raiz (Mica, TitleBar, menus e diálogos seguem) **e** `AppWindow.TitleBar.PreferredTheme = TitleBarTheme.Dark` para os botões de legenda. Tema inicial: `Application.Current.RequestedTheme`.
- Reagir a troca de tema em código: `ActualThemeChanged` do elemento.
- **Lição**: `Application.Current.Resources["TextFillColorSecondaryBrush"]` devolve o pincel do tema **do aplicativo** (o do Windows), fixo; o `{ThemeResource}` é resolvido pelo tema **efetivo do elemento**. Em controles criados em código, use `XamlReader.Load`:

  ```csharp
  private static TextBlock CriarTextoSecundario() => (TextBlock)XamlReader.Load(
      "<TextBlock xmlns=\"http://schemas.microsoft.com/winfx/2006/xaml/presentation\" " +
      "Foreground=\"{ThemeResource TextFillColorSecondaryBrush}\"/>");
  ```

### Pincéis Fluent mais usados

| Uso | Recurso |
|---|---|
| Área de conteúdo (cartão sobre Mica) | `LayerFillColorDefaultBrush` ou `CardBackgroundFillColorDefaultBrush` + `CardStrokeColorDefaultBrush` + `OverlayCornerRadius` |
| Barra de status | `LayerOnMicaBaseAltFillColorDefaultBrush` |
| Texto secundário / terciário / desabilitado | `TextFillColorSecondaryBrush` / `TextFillColorTertiaryBrush` / `TextFillColorDisabledBrush` |
| Destaque (accent) em texto/ícone | `AccentTextFillColorPrimaryBrush` |
| Estados (erro, aviso, sucesso) | `SystemFillColorCriticalBrush`, `SystemFillColorCautionBrush`, `SystemFillColorSuccessBrush` |
| Botão transparente | `SubtleFillColorTransparentBrush` / `SubtleButtonStyle` |

## Estilos compartilhados

```xml
<Style x:Key="CartaoStyle" TargetType="Border">
  <Setter Property="Background" Value="{ThemeResource LayerFillColorDefaultBrush}" />
  <Setter Property="BorderBrush" Value="{ThemeResource CardStrokeColorDefaultBrush}" />
  <Setter Property="BorderThickness" Value="1" />
  <Setter Property="CornerRadius" Value="{ThemeResource OverlayCornerRadius}" />
  <Setter Property="Padding" Value="16,12" />
</Style>

<Style x:Key="BotaoTransporteStyle" TargetType="Button" BasedOn="{StaticResource DefaultButtonStyle}">
  <Setter Property="Background" Value="{ThemeResource SubtleFillColorTransparentBrush}" />
  <Setter Property="BorderThickness" Value="0" />
</Style>

<Style x:Key="BotaoPrincipalRedondoStyle" TargetType="Button" BasedOn="{StaticResource AccentButtonStyle}">
  <Setter Property="CornerRadius" Value="24" />
</Style>
```

Sempre `BasedOn` o estilo padrão (`DefaultButtonStyle`, `AccentButtonStyle`, `DefaultListViewItemStyle`, `DefaultTextBoxStyle`...) para não perder estados visuais.

## CommandBar

```xml
<CommandBar x:Name="cbrPrincipal" DefaultLabelPosition="Right" Background="Transparent"
            IsDynamicOverflowEnabled="False" HorizontalAlignment="Left">
  <AppBarButton x:Name="abbSalvar" Icon="Save" Click="abbSalvar_Click">
    <AppBarButton.KeyboardAccelerators>
      <KeyboardAccelerator Modifiers="Control" Key="S" />
    </AppBarButton.KeyboardAccelerators>
  </AppBarButton>
  <AppBarButton x:Name="abbIdioma">
    <AppBarButton.Icon><FontIcon Glyph="&#xE774;" /></AppBarButton.Icon>
    <AppBarButton.Flyout>
      <MenuFlyout Placement="Bottom">
        <RadioMenuFlyoutItem x:Name="rmiPortugues" GroupName="Idioma" />
        <RadioMenuFlyoutItem x:Name="rmiIngles" GroupName="Idioma" />
      </MenuFlyout>
    </AppBarButton.Flyout>
  </AppBarButton>
  <CommandBar.SecondaryCommands>
    <!-- ações raras -->
  </CommandBar.SecondaryCommands>
</CommandBar>
```

- `KeyboardAcceleratorPlacementMode="Hidden"` nos botões com atalho (ver [eventos-teclado-e-foco.md](eventos-teclado-e-foco.md#aceleradores)).
- Controles que não são AppBar (ex.: `Segmented`) entram com `AppBarElementContainer`.
- Sem overflow (`OverflowButtonVisibility="Collapsed"`) quando não há comandos secundários.

## Layout responsivo

**`AdaptiveTrigger` dentro de `Window` não é confiável.** Fazer em código no `SizeChanged` do raiz (ex.: recolher textos dos botões, esconder o painel "tocando agora" abaixo de certa largura).

## Painel lateral redimensionável (GridSplitter)

```xml
<Grid.ColumnDefinitions>
  <ColumnDefinition x:Name="colArvore" Width="280" MinWidth="160" />
  <ColumnDefinition Width="Auto" />
  <ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<toolkit:GridSplitter Grid.Column="1" Width="12" ResizeBehavior="PreviousAndNext" ResizeDirection="Columns"
                      Background="{ThemeResource SubtleFillColorTransparentBrush}" />
```

Ocultar: guardar `colArvore.ActualWidth`, zerar `MinWidth`, `Width = new GridLength(0)` e colapsar o painel **e** o splitter. Restaurar: devolver `MinWidth` e a largura guardada.

## InfoBar

- Uma `InfoBar` (`ifbAviso`) numa linha própria do grid, para avisos não bloqueantes e confirmações de sucesso (`InfoBarSeverity.Success`).
- **Fechar antes de reabrir** (`IsOpen = false; ... IsOpen = true;`) — senão ela não reaparece se a mensagem anterior ainda estiver visível.
- Com MVVM: `IsOpen="{x:Bind ViewModel.AvisoAberto, Mode=TwoWay}"` e `Severity` via função estática no `x:Bind`.

## Ícones

- Glifos da **Segoe Fluent Icons** via `FontIcon Glyph="&#xE8C8;"` (fonte padrão do `FontIcon`; os mesmos códigos existem na Segoe MDL2 Assets do Windows 10). Em C#, constantes numa classe `Glifos`.
- `AppBarButton Icon="Save"` (Symbol) é aceitável para ícones comuns.
- Botão só com ícone: `ToolTipService.ToolTip` **e** `AutomationProperties.Name`.
- Estado "desligado" de um toggle visual: `Opacity="0.45"` no glifo.
- **Não desabilitar um botão cujo ícone está animando** (o ícone fica cinza): ignore cliques repetidos com uma flag.

## Outros controles Fluent úteis

- `SelectorBar` para abas dentro de uma página (alternar `Visibility` das seções).
- `Expander` com resumo no cabeçalho.
- `SettingsCard` (CommunityToolkit) para telas de configurações.
- `ContentControl IsEnabled="{x:Bind ViewModel.Ocioso}"` envolvendo um grupo de filtros para desabilitar tudo de uma vez.
- `NumberBox` (`SpinButtonPlacementMode="Hidden"`, `ValidationMode="InvalidInputOverwritten"`, `NaN` = vazio), `CalendarDatePicker` com `DateFormat`, `TimePicker` com `ClockIdentifier="24HourClock"`.

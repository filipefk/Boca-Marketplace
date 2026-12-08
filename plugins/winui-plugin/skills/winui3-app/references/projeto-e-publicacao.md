# Projeto e publicação

## csproj modelo (app WinUI 3 não empacotado)

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows10.0.26100.0</TargetFramework>
    <TargetPlatformMinVersion>10.0.19041.0</TargetPlatformMinVersion>
    <SupportedOSPlatformVersion>10.0.19041.0</SupportedOSPlatformVersion>
    <RootNamespace>MinhaApp</RootNamespace>
    <ApplicationManifest>app.manifest</ApplicationManifest>
    <ApplicationIcon>Assets\MinhaApp.ico</ApplicationIcon>

    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <!-- preview: propriedades parciais do [ObservableProperty] do CommunityToolkit.Mvvm -->
    <LangVersion>preview</LangVersion>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <!-- necessário para o código gerado do LibraryImport -->
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>

    <NeutralLanguage>pt-BR</NeutralLanguage>
    <DefaultLanguage>pt-BR</DefaultLanguage>

    <UseWinUI>true</UseWinUI>
    <!-- Sem MSIX: o MSIX virtualizaria o HKCU e a pasta de dados -->
    <WindowsPackageType>None</WindowsPackageType>
    <WindowsAppSDKSelfContained>true</WindowsAppSDKSelfContained>
    <SelfContained>false</SelfContained>
    <!-- Gera e publica o MinhaApp.pri (XAML compilado e textos); sem ele o exe publicado fecha ao abrir. -->
    <EnableMsixTooling>true</EnableMsixTooling>
    <!-- Gera Microsoft.WindowsAppSDK.Release.* (versão do SDK para o "Sobre") -->
    <WindowsAppSdkIncludeVersionInfo>true</WindowsAppSdkIncludeVersionInfo>

    <Platforms>x64</Platforms>
    <PlatformTarget>x64</PlatformTarget>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <AppendPlatformToOutputPath>false</AppendPlatformToOutputPath>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.WindowsAppSDK" Version="2.*" />
    <PackageReference Include="Microsoft.Windows.SDK.BuildTools" Version="10.0.*" />
    <!-- conforme a necessidade: -->
    <PackageReference Include="CommunityToolkit.Mvvm" Version="8.*" />
    <PackageReference Include="CommunityToolkit.WinUI.Controls.Sizers" Version="8.*" />          <!-- GridSplitter -->
    <PackageReference Include="CommunityToolkit.WinUI.Controls.SettingsControls" Version="8.*" /> <!-- SettingsCard -->
    <PackageReference Include="CommunityToolkit.WinUI.Controls.Segmented" Version="8.*" />
    <PackageReference Include="WinUI.TableView" Version="1.*" />
  </ItemGroup>

  <ItemGroup>
    <Content Include="wwwroot\**" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

  <!-- partials da janela aninhados no XAML no Solution Explorer -->
  <ItemGroup>
    <Compile Update="JanelaPrincipal.*.cs" DependentUpon="JanelaPrincipal.xaml" />
  </ItemGroup>
</Project>
```

Use as versões estáveis mais recentes dos pacotes (fixe a versão exata no projeto real).

### Lições

- **`EnableMsixTooling=true`** mesmo sem MSIX: é ele que publica o `.pri`. Sem o `.pri`, o exe publicado fecha na hora com `0xC000027B` (no Debug funciona, o que engana).
- **Versão do Windows App SDK no "Sobre"**: use as constantes `Microsoft.WindowsAppSDK.Release.Major/Minor/Patch` geradas por `WindowsAppSdkIncludeVersionInfo`. A API WinRT `ReleaseInfo` falha em apps com o SDK self-contained.
- Se quiser ARM64 também: `RuntimeIdentifiers` `win-x64;win-arm64` e um `RuntimeIdentifier` padrão escolhido pelo `Platform` (o modo self-contained exige um RID).

## Solução (`.slnx`)

Mapear cada projeto para x64 explicitamente; sem isso o Visual Studio avisa sobre "unknown project configuration mappings":

```xml
<Solution>
  <Configurations>
    <Platform Name="x64" />
  </Configurations>
  <Project Path="MinhaApp.Nucleo/MinhaApp.Nucleo.csproj">
    <Platform Project="x64" />
  </Project>
  <Project Path="MinhaApp/MinhaApp.csproj">
    <Platform Project="x64" />
  </Project>
</Solution>
```

Projeto "Núcleo"/"Core" (modelos, serviços, ViewModels): mesmo TFM, **sem** `UseWinUI` e sem referência a tipos do WinUI.

## app.manifest

- `dpiAwareness` **PerMonitorV2**.
- `longPathAware` = true.
- `supportedOS` do Windows 10/11.
- `assemblyIdentity version` acompanha a versão da app.

## Program.cs próprio (instância única)

Quando a app deve ter uma instância só (ex.: abrir arquivos na janela já aberta), use `DISABLE_XAML_GENERATED_MAIN` e um `Main` próprio:

```xml
<DefineConstants>$(DefineConstants);DISABLE_XAML_GENERATED_MAIN</DefineConstants>
```

```csharp
[STAThread]
private static int Main(string[] args)
{
    WinRT.ComWrappersSupport.InitializeComWrappers();
    if (RedirecionarParaInstanciaPrincipal())
        return 0;

    Application.Start(p =>
    {
        var contexto = new DispatcherQueueSynchronizationContext(DispatcherQueue.GetForCurrentThread());
        SynchronizationContext.SetSynchronizationContext(contexto);
        _ = new App();
    });
    return 0;
}

private static bool RedirecionarParaInstanciaPrincipal()
{
    var ativacao = AppInstance.GetCurrent().GetActivatedEventArgs();
    var principal = AppInstance.FindOrRegisterForKey("principal");
    if (principal.IsCurrent)
    {
        principal.Activated += Principal_Activated;   // chega numa thread de fundo!
        return false;
    }
    // Esperar o RedirectActivationToAsync sem bloquear a thread STA:
    // CreateEvent + CoWaitForMultipleObjects, depois SetForegroundWindow na instância principal.
    ...
    return true;
}
```

- O evento `Activated` chega numa **thread de fundo**: não tocar em `Application.Current` nem na UI ali; guardar a instância da `App` num campo estático e passar para a UI com `DispatcherQueue.TryEnqueue`.
- O Explorer abre **um processo por arquivo selecionado**: agrupar as ativações com um timer curto (~400 ms) antes de processar.
- Associação de arquivo simples (sem instância única): `Environment.GetCommandLineArgs().Skip(1).FirstOrDefault(File.Exists)` no `OnLaunched`.

## Dados da aplicação

- App sem pacote instalado em Program Files **não pode gravar** na pasta do programa. Configurações, estado, logs e cache em `%LocalAppData%\<App>` (ou no registro, em `HKCU\Software\<App>`).
- WebView2: definir `WEBVIEW2_USER_DATA_FOLDER` **antes** de qualquer WebView2 ser criada (no construtor da `App`, antes do `InitializeComponent`), senão ele tenta criar a pasta ao lado do exe.

## Publicação e instalador

```cmd
dotnet publish MinhaApp\MinhaApp.csproj -c Release -r win-x64 --self-contained false -p:Platform=x64 -o MinhaApp\bin\Publicar
iscc Instalador.iss
```

- O PC de destino precisa só do **.NET Runtime base** (`Microsoft.NETCore.App`), não do Desktop Runtime; o Windows App SDK vai junto na pasta.
- No `.iss` (Inno Setup), copiar só as pastas necessárias: raiz, `Assets`, `Microsoft.UI.Xaml`, `wwwroot` e as pastas de idioma do WinUI usadas pela app. Ao atualizar o Windows App SDK, conferir se o publish ganhou uma pasta nova (que não seja de idioma) e incluí-la.
- A versão fica em **três lugares**: csproj, `app.manifest` e `.iss` — atualizar juntos.
- Não fazer build/publish automaticamente: o usuário compila no Visual Studio.

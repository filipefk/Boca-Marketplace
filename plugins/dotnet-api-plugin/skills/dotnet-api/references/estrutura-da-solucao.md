# Estrutura da solução

## Árvore

```
{NomeApi}/
├── {NomeApi}.slnx
├── Directory.Build.props            # propriedades comuns (versoes-e-pacotes.md)
├── Directory.Packages.props         # versões centralizadas
├── Dockerfile, .dockerignore, .gitignore, .editorconfig
├── CLAUDE.md, README.md
├── {NomeApi}.postman_collection.json, {NomeApi}.postman_environment.json   # postman.md
├── src/
│   ├── Backend/
│   │   ├── {NomeApi}.API/             # Presentation: controllers, filtros, middlewares, segurança, Swagger, jobs, health checks
│   │   ├── {NomeApi}.Application/     # Use cases, validators, mapeamento (MapearAuto), OData
│   │   ├── {NomeApi}.Domain/          # Entidades, enums, interfaces de repositório e de serviço, opções de configuração
│   │   ├── {NomeApi}.Infrastructure/  # EF Core, repositórios, JWT, BCrypt, e-mail, mensageria, arquivos, tenant
│   │   └── {NomeApi}.Initialization/  # Seed idempotente
│   └── Shared/
│       ├── {NomeApi}.Communication/   # DTOs Request*/Response* (sem lógica, sem dependência)
│       └── {NomeApi}.Exceptions/      # Exceções + ResourceMessagesException.resx
└── tests/
    ├── TestUtil/                      # Builders Bogus/Moq compartilhados
    ├── UseCases.Test/                 # Unitários dos use cases
    ├── Validators.Test/               # Unitários dos validators
    ├── WebApi.Test/                   # Integração: WebApplicationFactory + Testcontainers PostgreSQL
    └── E2E.Test/                      # Aceitação contra ambiente real
```

**Regra: o nome da pasta é o nome do `.csproj`** (`tests/E2E.Test/E2E.Test.csproj`). Pasta `E2E.Test` com `Aceitacao.Test.csproj` dentro confunde o `dotnet test --filter`, os caminhos do Dockerfile e quem procura o projeto.

### Pastas internas

```
{NomeApi}.Domain/
  Entities/  Enums/  Repositories/  Configuracoes/  Constantes/  Dtos/  Extension/
  Security/Criptografia/  Security/Tokens/  Security/Credenciais/
  Services/{Acesso,Arquivos,Auditoria,Email,Jobs,Mensageria,Tenant,UsuarioLogado}/

{NomeApi}.Application/
  Extension/            # DependencyInjectionExtension, FluentValidationExtension
  IUseCases/            # interfaces genéricas
  Mapeamento/           # AutoMapping (perfil MapearAuto)
  Pesquisa/             # PaginacaoOData
  UseCases/{Entidade}/{Operacao}/
  Validators/           # IdValidator, DataValidator, SenhaValidator

{NomeApi}.Infrastructure/
  DataAccess/           # {NomeApi}DbContext, FiltrosConsulta
  DataAccess/Repositories/
  DataConfigurations/   # EntityBaseConfiguration<T> + uma por entidade
  Extension/            # DependencyInjectionExtension, MigrationExtension, ConfigurationExtension
  Migrations/
  Security/{Criptografia,Tokens,Credenciais}/
  Services/{Acesso,Arquivos,Auditoria,Email,Mensageria,Tenant,UsuarioLogado}/

{NomeApi}.API/
  Attributes/  Filters/  Middleware/  Security/  Controllers/  Converters/
  BackgroundServices/   # CatalogoJobs, GerenciadorJobs*, jobs, HangfireExtension
  Documentation/        # exemplos do Swagger
  HealthCheck/  Pesquisa/ (ConsultaOData)  Tratamento/ (TratadorExcecoes)
```

## Dependências entre camadas

| Projeto | Referencia | Pacotes | Regra |
|---|---|---|---|
| `Domain` | — | — | Só entidades, enums, interfaces, opções (POCO) e regra de negócio pura. Nada de EF, HTTP ou pacote |
| `Exceptions` | — | — | Exceções e o `.resx` |
| `Communication` | — | — | DTOs puros. **Sem** `Microsoft.AspNetCore.*`: o front pode consumir este projeto |
| `Application` | Domain, Communication, Exceptions | FluentValidation, MapearAuto, Microsoft.AspNetCore.OData | Orquestra; não conhece EF nem `HttpRequest` |
| `Infrastructure` | Domain, Exceptions | EF Core, Npgsql, BCrypt, Polly.Core, RabbitMQ.Client, Http.Resilience (só com MailerSend), JsonWebTokens + `FrameworkReference` | Implementa as interfaces do Domain |
| `Initialization` | Domain, Infrastructure | — | Seed. **Não referencia projeto de teste** |
| `API` | Application, Infrastructure, Initialization, Communication, Exceptions | JwtBearer, Swashbuckle, Serilog, Hangfire, HealthChecks | Controllers finos; Infrastructure só para DI |
| `TestUtil` | Application, Infrastructure, Initialization, Communication | Bogus, Moq, NUnit | Builders |
| `UseCases.Test` / `Validators.Test` | Application, TestUtil | NUnit, adapter, Test.Sdk, coverlet | Sem I/O |
| `WebApi.Test` | API, TestUtil | Mvc.Testing, Testcontainers.PostgreSql | Integração |
| `E2E.Test` | Communication, TestUtil | NUnit | HTTP contra ambiente real |

> **Correção em relação a projetos antigos:** o `Initialization` referenciava o `TestUtil` para reaproveitar builders no seed. Isso puxava Bogus e Moq para o binário de produção. O seed usa dados próprios; quem reaproveita é o teste (que lê `DadosIniciais`).

## `.slnx`

```xml
<Solution>
  <Folder Name="/Solution Items/">
    <File Path="CLAUDE.md" />
    <File Path="Directory.Build.props" />
    <File Path="Directory.Packages.props" />
  </Folder>
  <Folder Name="/src/" />
  <Folder Name="/src/Backend/">
    <Project Path="src/Backend/{NomeApi}.API/{NomeApi}.API.csproj" />
    <Project Path="src/Backend/{NomeApi}.Application/{NomeApi}.Application.csproj" />
    <Project Path="src/Backend/{NomeApi}.Domain/{NomeApi}.Domain.csproj" />
    <Project Path="src/Backend/{NomeApi}.Infrastructure/{NomeApi}.Infrastructure.csproj" />
    <Project Path="src/Backend/{NomeApi}.Initialization/{NomeApi}.Initialization.csproj" />
  </Folder>
  <Folder Name="/src/Shared/">
    <Project Path="src/Shared/{NomeApi}.Communication/{NomeApi}.Communication.csproj" />
    <Project Path="src/Shared/{NomeApi}.Exceptions/{NomeApi}.Exceptions.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/E2E.Test/E2E.Test.csproj" />
    <Project Path="tests/TestUtil/TestUtil.csproj" />
    <Project Path="tests/UseCases.Test/UseCases.Test.csproj" />
    <Project Path="tests/Validators.Test/Validators.Test.csproj" />
    <Project Path="tests/WebApi.Test/WebApi.Test.csproj" />
  </Folder>
</Solution>
```

## `.csproj` de cada projeto

`TargetFramework`, `Nullable` e `ImplicitUsings` vêm do `Directory.Build.props`; versões, do `Directory.Packages.props`.

### Domain, Communication

```xml
<Project Sdk="Microsoft.NET.Sdk">
</Project>
```

Communication gera XML para o Swagger:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>
</Project>
```

### Exceptions

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <Compile Update="ResourceMessagesException.Designer.cs">
      <DesignTime>True</DesignTime>
      <AutoGen>True</AutoGen>
      <DependentUpon>ResourceMessagesException.resx</DependentUpon>
    </Compile>
    <EmbeddedResource Update="ResourceMessagesException.resx">
      <Generator>PublicResXFileCodeGenerator</Generator>
      <LastGenOutput>ResourceMessagesException.Designer.cs</LastGenOutput>
    </EmbeddedResource>
  </ItemGroup>
</Project>
```

O `ResourceMessagesException.Designer.cs` é gerado pelo Visual Studio ao salvar o `.resx`. Ao gerar fora do VS, escreva o Designer à mão (modelo em [exceptions-e-communication.md](exceptions-e-communication.md#resourcemessagesexceptiondesignercs)) — sem ele o `dotnet build` pela linha de comando não acha `ResourceMessagesException.X`.

### Application

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="FluentValidation" />
    <PackageReference Include="MapearAuto" />
    <PackageReference Include="Microsoft.AspNetCore.OData" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\Shared\{NomeApi}.Communication\{NomeApi}.Communication.csproj" />
    <ProjectReference Include="..\..\Shared\{NomeApi}.Exceptions\{NomeApi}.Exceptions.csproj" />
    <ProjectReference Include="..\{NomeApi}.Domain\{NomeApi}.Domain.csproj" />
  </ItemGroup>
</Project>
```

### Infrastructure

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="BCrypt.Net-Next" />
    <PackageReference Include="Microsoft.EntityFrameworkCore" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Relational" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" />
    <PackageReference Include="Microsoft.IdentityModel.JsonWebTokens" />
    <PackageReference Include="Microsoft.Extensions.Http.Resilience" />   <!-- só com MailerSend -->
    <PackageReference Include="Polly.Core" />
    <PackageReference Include="RabbitMQ.Client" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\Shared\{NomeApi}.Exceptions\{NomeApi}.Exceptions.csproj" />
    <ProjectReference Include="..\{NomeApi}.Domain\{NomeApi}.Domain.csproj" />
  </ItemGroup>
</Project>
```

### Initialization

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\{NomeApi}.Domain\{NomeApi}.Domain.csproj" />
    <ProjectReference Include="..\{NomeApi}.Infrastructure\{NomeApi}.Infrastructure.csproj" />
  </ItemGroup>
</Project>
```

### API

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <UserSecretsId>{NomeApi}-api</UserSecretsId>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="AspNetCore.HealthChecks.NpgSql" />
    <PackageReference Include="Hangfire.AspNetCore" />
    <PackageReference Include="Hangfire.Core" />
    <PackageReference Include="Hangfire.Console" />
    <PackageReference Include="Hangfire.PostgreSql" />
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Serilog.AspNetCore" />
    <PackageReference Include="Swashbuckle.AspNetCore" />
    <PackageReference Include="Swashbuckle.AspNetCore.Filters" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\Shared\{NomeApi}.Communication\{NomeApi}.Communication.csproj" />
    <ProjectReference Include="..\..\Shared\{NomeApi}.Exceptions\{NomeApi}.Exceptions.csproj" />
    <ProjectReference Include="..\{NomeApi}.Application\{NomeApi}.Application.csproj" />
    <ProjectReference Include="..\{NomeApi}.Infrastructure\{NomeApi}.Infrastructure.csproj" />
    <ProjectReference Include="..\{NomeApi}.Initialization\{NomeApi}.Initialization.csproj" />
  </ItemGroup>
</Project>
```

### TestUtil

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="Bogus" />
    <PackageReference Include="Moq" />
    <PackageReference Include="NUnit" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Backend\{NomeApi}.Application\{NomeApi}.Application.csproj" />
    <ProjectReference Include="..\..\src\Backend\{NomeApi}.Infrastructure\{NomeApi}.Infrastructure.csproj" />
    <ProjectReference Include="..\..\src\Backend\{NomeApi}.Initialization\{NomeApi}.Initialization.csproj" />
    <ProjectReference Include="..\..\src\Shared\{NomeApi}.Communication\{NomeApi}.Communication.csproj" />
  </ItemGroup>
</Project>
```

### UseCases.Test e Validators.Test

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="coverlet.collector">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.NET.Test.Sdk" />
    <PackageReference Include="NUnit" />
    <PackageReference Include="NUnit3TestAdapter" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Backend\{NomeApi}.Application\{NomeApi}.Application.csproj" />
    <ProjectReference Include="..\TestUtil\TestUtil.csproj" />
  </ItemGroup>
</Project>
```

### WebApi.Test

Igual ao anterior, trocando as referências e acrescentando:

```xml
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
    <PackageReference Include="Testcontainers.PostgreSql" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Backend\{NomeApi}.API\{NomeApi}.API.csproj" />
    <ProjectReference Include="..\TestUtil\TestUtil.csproj" />
  </ItemGroup>
```

### E2E.Test

Igual ao de UseCases.Test, referenciando `Communication` e `TestUtil`, e copiando o `appsettings.E2E.json` para a saída:

```xml
  <ItemGroup>
    <None Update="appsettings.E2E.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
```

## Comandos

Prefira **escrever os arquivos diretamente** (os templates `dotnet new webapi` trazem `WeatherForecast`, OpenAPI nativo e `Program.cs` que seriam apagados). Se o usuário quiser pelos comandos, informe-os para ele rodar:

```
dotnet new sln -n {NomeApi} --format slnx
dotnet new classlib -n {NomeApi}.Domain -o src/Backend/{NomeApi}.Domain
dotnet new classlib -n {NomeApi}.Application -o src/Backend/{NomeApi}.Application
dotnet new classlib -n {NomeApi}.Infrastructure -o src/Backend/{NomeApi}.Infrastructure
dotnet new classlib -n {NomeApi}.Initialization -o src/Backend/{NomeApi}.Initialization
dotnet new web -n {NomeApi}.API -o src/Backend/{NomeApi}.API
dotnet new classlib -n {NomeApi}.Communication -o src/Shared/{NomeApi}.Communication
dotnet new classlib -n {NomeApi}.Exceptions -o src/Shared/{NomeApi}.Exceptions
dotnet new classlib -n TestUtil -o tests/TestUtil
dotnet new nunit -n UseCases.Test -o tests/UseCases.Test
dotnet new nunit -n Validators.Test -o tests/Validators.Test
dotnet new nunit -n WebApi.Test -o tests/WebApi.Test
dotnet new nunit -n E2E.Test -o tests/E2E.Test
dotnet sln add (Get-ChildItem -Recurse -Filter *.csproj)
```

Depois de criados, remova `Version=` dos `PackageReference` (gestão central) e apague os `Class1.cs`.

## Ordem de geração

1. Raiz: `Directory.Build.props`, `Directory.Packages.props` (com as versões conferidas), `.slnx`, `.gitignore`, `.editorconfig`.
2. `.csproj` de todos os projetos.
3. **Domain** ([dominio.md](dominio.md)): `EntityBase`, `IEntidadeDaOrganizacao`, enums, entidades, constantes, opções, interfaces.
4. **Exceptions** e **Communication** ([exceptions-e-communication.md](exceptions-e-communication.md)).
5. **Application** ([application.md](application.md) e [fluxos-de-conta.md](fluxos-de-conta.md)).
6. **Infrastructure** ([infraestrutura.md](infraestrutura.md) e [seguranca.md](seguranca.md#tokens-senhas-e-refresh-token)).
7. **Initialization** ([inicializacao-e-configuracao.md](inicializacao-e-configuracao.md)).
8. **API** ([api-e-pipeline.md](api-e-pipeline.md), [seguranca.md](seguranca.md), [jobs-mensageria-email.md](jobs-mensageria-email.md)).
9. **Testes** ([testes.md](testes.md)).
10. `appsettings*.json`, `Dockerfile`, `.dockerignore`, `README.md`, `CLAUDE.md`.
11. `{NomeApi}.postman_collection.json` e `{NomeApi}.postman_environment.json` ([postman.md](postman.md)) — por último, porque saem dos controllers e DTOs já escritos e do `launchSettings.json`.
12. Informe ao usuário os comandos `dotnet build`, `dotnet user-secrets set ...` (lista em [inicializacao-e-configuracao.md](inicializacao-e-configuracao.md#user-secrets)), `dotnet ef migrations add Inicial` e `dotnet test`.

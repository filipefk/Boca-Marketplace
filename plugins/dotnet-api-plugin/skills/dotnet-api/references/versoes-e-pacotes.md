# Versões e pacotes

## Versões-base

Conferidas no NuGet em dezembro de 2026. São o **ponto de partida**: na hora de gerar, siga o [procedimento](#procedimento-na-hora-de-gerar) para pegar a versão mais nova compatível.

| Item | Versão | Observação |
|---|---|---|
| .NET (TargetFramework) | `net10.0` | LTS, suporte até nov/2028. O .NET 11 já saiu, mas é STS (18 meses): não usar sem o usuário pedir |
| Microsoft.EntityFrameworkCore / .Design / .Relational | 10.0.16 | Linha 10.x, igual ao runtime |
| Npgsql.EntityFrameworkCore.PostgreSQL | 10.0.4 | Linha 10.x (a 11.x exige EF Core 11) |
| Microsoft.AspNetCore.Authentication.JwtBearer | 10.0.16 | Linha 10.x |
| Microsoft.IdentityModel.JsonWebTokens | 8.25.0 | Para o `JsonWebTokenHandler` na Infrastructure |
| FluentValidation | 12.2.0 | |
| MapearAuto | 1.0.0 | Substituto do AutoMapper, API compatível com o subconjunto mais usado |
| Swashbuckle.AspNetCore | 10.3.1 | Linha 10 (Microsoft.OpenApi v2). A 11.x também atende net10, mas mudou API de novo: só subir junto com o Filters |
| Swashbuckle.AspNetCore.Filters | 10.0.1 | Depende de `Swashbuckle.AspNetCore.SwaggerGen` 10.0.0 → compatível com a linha 10 |
| Microsoft.AspNetCore.OData | 9.7.0 | |
| Hangfire.Core / Hangfire.AspNetCore | 1.8.25 | |
| Hangfire.PostgreSql | 1.21.1 | |
| Hangfire.Console | 1.4.3 | |
| Newtonsoft.Json | 13.0.4 | **Só pinning transitivo**: o `Hangfire.Core` depende de `Newtonsoft.Json >= 11.0.1` e, sem o pin, resolve a 11.0.1 (vulnerabilidade alta GHSA-5crp-9r3c-p9vr, aviso NU1903) |
| RabbitMQ.Client | 7.3.0 | API 100% async (`IChannel`, `BasicPublishAsync`) |
| Polly.Core | 8.9.1 | `ResiliencePipeline` (a API `Policy.Handle<>` da v7 não é usada) |
| Microsoft.Extensions.Http.Resilience | 10.11.1 | `AddStandardResilienceHandler` no `HttpClient` do MailerSend (fora quando o e-mail é só fake) |
| BCrypt.Net-Next | 4.2.0 | |
| Serilog.AspNetCore | 10.0.0 | Já traz Console, File e Settings.Configuration |
| AspNetCore.HealthChecks.NpgSql | 9.0.0 | Última publicada; funciona com Npgsql 10 |
| NUnit | 4.6.1 | Travado na 4: a 5.0 é major nova com mudanças incompatíveis |
| NUnit3TestAdapter | 6.2.0 | Combinação verificada com NUnit 4.6 (o nome "3" é histórico) |
| Microsoft.NET.Test.Sdk | 18.13.0 | |
| Moq | 4.21.0 | |
| Bogus | 35.6.5 | |
| Testcontainers.PostgreSql | 4.17.0 | Construtor com a imagem: `new PostgreSqlBuilder("postgres:17-alpine")` |
| Microsoft.AspNetCore.Mvc.Testing | 10.0.16 | Linha 10.x |
| coverlet.collector | 10.1.1 | |

**Proibidos:**

| Pacote | Por quê | No lugar |
|---|---|---|
| AutoMapper | Licença comercial a partir da v15; ficar preso a uma versão antiga significa ficar sem correções | MapearAuto |
| Microsoft.EntityFrameworkCore.InMemory | Não reproduz o PostgreSQL (sem `citext`, sem FK, sem índice único, sem tradução real de SQL): testes passam e a produção quebra | Testcontainers.PostgreSql |
| Microsoft.AspNetCore.Http.Abstractions 2.x | Pacote do ASP.NET Core 2, sem manutenção; costumava entrar no Communication por causa do `IFormFile` e arrastava dependências antigas para o front que consome os DTOs | `FrameworkReference Microsoft.AspNetCore.App` só onde precisa |
| Polly (v7, `Policy.Handle<Exception>`) | Fazia retry de erro de validação, de violação de unicidade e de cancelamento | `EnableRetryOnFailure` + Polly.Core 8 |
| Microsoft.Extensions.Http.Polly | Integração da Polly v7 | Microsoft.Extensions.Http.Resilience |
| System.IdentityModel.Tokens.Jwt (uso direto) | `JwtSecurityTokenHandler` é legado; o JwtBearer já valida com `JsonWebTokenHandler` | Microsoft.IdentityModel.JsonWebTokens |
| Newtonsoft.Json (como `PackageReference`) | Desnecessário: tudo é `System.Text.Json`. Ele só aparece no `Directory.Packages.props` para fixar a versão transitiva do Hangfire | — |

## `Directory.Build.props`

Na raiz da solução. Vale para todos os projetos, inclusive os de teste.

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>latest</LangVersion>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
    <!-- CS1591: falta de XML doc. Só API e Communication geram documentação (Swagger). -->
    <NoWarn>$(NoWarn);CS1591</NoWarn>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <!-- Garante que um pacote transitivo com versão no props central também seja fixado. -->
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
</Project>
```

## `Directory.Packages.props`

Na raiz. Os `.csproj` usam `<PackageReference Include="X" />` **sem** `Version`.

```xml
<Project>
  <ItemGroup>
    <!-- Framework (linha 10.x — sobe junto com o runtime) -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="10.0.16" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Relational" Version="10.0.16" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.16" />
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.0.4" />
    <PackageVersion Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="10.0.16" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.16" />
    <PackageVersion Include="Microsoft.Extensions.Http.Resilience" Version="10.11.1" />
    <PackageVersion Include="Microsoft.IdentityModel.JsonWebTokens" Version="8.25.0" />

    <!-- Aplicação -->
    <PackageVersion Include="FluentValidation" Version="12.2.0" />
    <PackageVersion Include="MapearAuto" Version="1.0.0" />
    <PackageVersion Include="Microsoft.AspNetCore.OData" Version="9.7.0" />
    <PackageVersion Include="Swashbuckle.AspNetCore" Version="10.3.1" />
    <PackageVersion Include="Swashbuckle.AspNetCore.Filters" Version="10.0.1" />
    <PackageVersion Include="Serilog.AspNetCore" Version="10.0.0" />
    <PackageVersion Include="AspNetCore.HealthChecks.NpgSql" Version="9.0.0" />

    <!-- Infraestrutura -->
    <PackageVersion Include="BCrypt.Net-Next" Version="4.2.0" />
    <PackageVersion Include="Polly.Core" Version="8.9.1" />
    <PackageVersion Include="RabbitMQ.Client" Version="7.3.0" />
    <PackageVersion Include="Hangfire.Core" Version="1.8.25" />
    <PackageVersion Include="Hangfire.AspNetCore" Version="1.8.25" />
    <PackageVersion Include="Hangfire.PostgreSql" Version="1.21.1" />
    <PackageVersion Include="Hangfire.Console" Version="1.4.3" />
    <!-- Fixado: Hangfire.Core puxa Newtonsoft.Json 11.0.1 (GHSA-5crp-9r3c-p9vr) -->
    <PackageVersion Include="Newtonsoft.Json" Version="13.0.4" />

    <!-- Testes -->
    <PackageVersion Include="NUnit" Version="4.6.1" />
    <PackageVersion Include="NUnit3TestAdapter" Version="6.2.0" />
    <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="18.13.0" />
    <PackageVersion Include="Moq" Version="4.21.0" />
    <PackageVersion Include="Bogus" Version="35.6.5" />
    <PackageVersion Include="Testcontainers.PostgreSql" Version="4.17.0" />
    <PackageVersion Include="coverlet.collector" Version="10.1.1" />
  </ItemGroup>
</Project>
```

## Procedimento na hora de gerar

1. Para cada pacote da tabela, consulte a versão estável mais nova (leitura apenas, não altera nada):
   ```
   dotnet package search <Pacote> --exact-match --format json
   ```
   Descarte `-preview`, `-rc`, `-alpha`, `-beta`.
2. **Pacotes do framework** (EF Core, Npgsql, `Microsoft.AspNetCore.*`, `Microsoft.Extensions.*`): pegue a mais nova **da linha 10.x**. A 11.x exige `net11.0`/EF Core 11 e quebra a restauração.
3. **NUnit**: mais nova da linha 4.x. **Swashbuckle**: mais nova da linha 10.x, e confira se o `Swashbuckle.AspNetCore.Filters` dessa versão depende do `SwaggerGen` da mesma major (no `.nuspec`: `https://api.nuget.org/v3-flatcontainer/<id>/<versao>/<id>.nuspec`).
4. **Swashbuckle.AspNetCore.Filters sem versão compatível**: não adicione o pacote. Os exemplos passam a sair por um `ISchemaFilter` próprio ([api-e-pipeline.md](api-e-pipeline.md#exemplos-sem-o-swashbuckleaspnetcorefilters)).
5. Demais pacotes: mais nova estável, desde que suporte `net10.0` ou `netstandard2.0`.
6. Se não conseguir consultar o NuGet (sem rede), use a tabela acima e avise o usuário.
7. Atualize a data de conferência no topo do `Directory.Packages.props` gerado (comentário `<!-- Versões conferidas em AAAA-MM-DD -->`).
8. **Dependências transitivas vulneráveis** (avisos NU1901–NU1904, que o Visual Studio mostra só como "pacotes com vulnerabilidades"): descubra quais são com `dotnet list package --vulnerable --include-transitive` e de onde vêm com `dotnet nuget why <projeto> <Pacote>`. A correção é um `<PackageVersion>` com a versão corrigida no `Directory.Packages.props` (o `CentralPackageTransitivePinningEnabled` faz valer para o transitivo), **nunca** um `PackageReference` direto no projeto. Ao subir a versão do Hangfire, confira se o pin do `Newtonsoft.Json` ainda é necessário.

## Por que centralizar

- Sem `Directory.Packages.props`, cada projeto tinha sua versão do EF Core e o projeto de teste resolvia uma versão diferente da API — erro `MissingMethodException` em runtime, não em build.
- O `Microsoft.EntityFrameworkCore.Design` é `PrivateAssets=all`: ele **não flui** para quem referencia a Infrastructure. Sem o `Relational` explícito, um projeto que referencia a Infrastructure pode resolver uma versão mais velha exigida pelo Npgsql e falhar em runtime. O pinning transitivo resolve isso de uma vez.

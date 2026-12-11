# Inicialização e configuração

## Migrations e seed no startup

Projeto `{NomeApi}.Initialization` (referencia Domain e Infrastructure; **nunca** projeto de teste).

```csharp
using {NomeApi}.Infrastructure.DataAccess;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace {NomeApi}.Initialization;

public static partial class InicializacaoBancoExtension
{
    public static async Task InicializarBancoAsync(this IServiceProvider servicos, CancellationToken cancellationToken = default)
    {
        await using var escopo = servicos.CreateAsyncScope();
        var dbContext = escopo.ServiceProvider.GetRequiredService<{NomeApi}DbContext>();
        var logger = escopo.ServiceProvider.GetRequiredService<ILoggerFactory>().CreateLogger("Inicializacao");

        // O EF 9+ trava a tabela de histórico durante a migração: duas instâncias subindo juntas não aplicam a mesma
        // migration duas vezes.
        await dbContext.Database.MigrateAsync(cancellationToken);

        await ActivatorUtilities.CreateInstance<SeedDadosIniciais>(escopo.ServiceProvider).ExecutarAsync(cancellationToken);
        LogBancoInicializado(logger);
    }

    [LoggerMessage(Level = LogLevel.Information, Message = "Banco migrado e dados iniciais conferidos")]
    private static partial void LogBancoInicializado(ILogger logger);
}
```

- Migrations no startup é a escolha para um time pequeno com uma API por banco: o deploy é só subir a imagem. Com várias APIs no mesmo banco, ou DBA aprovando DDL, gere o script (`dotnet ef migrations script --idempotent`) e tire o `MigrateAsync` do startup.
- A migration é **criada pelo desenvolvedor** (`dotnet ef migrations add Nome -p src/Backend/{NomeApi}.Infrastructure -s src/Backend/{NomeApi}.API`) e revisada antes do commit: confira nomes de índice, `citext` e o `Restrict` das FKs.
- A primeira migration precisa da extensão `citext` (o `HasPostgresExtension("citext")` gera o `CREATE EXTENSION IF NOT EXISTS`); o usuário do banco deve ter permissão para criar extensão, ou o DBA a cria antes.

### Seed idempotente

```csharp
using {NomeApi}.Domain.Constantes;

namespace {NomeApi}.Initialization;

// Dados fixos do sistema. Públicos e estáticos para os testes conferirem nomes e quantidades sem duplicar a lista.
public static class DadosIniciais
{
    public static readonly IReadOnlyList<(string Nome, string Descricao)> Permissoes =
    [
        (NomesPermissoes.CadastroUsuarios, "Cadastrar, alterar e excluir usuários da organização"),
        (NomesPermissoes.CadastroOrganizacoes, "Cadastrar, alterar e excluir organizações"),
        (NomesPermissoes.CadastroSistemasCliente, "Cadastrar, alterar e excluir sistemas cliente")
        // Novas permissões entram aqui (crud.md)
    ];

    public static readonly IReadOnlyList<(string Nome, string Descricao, string[] Permissoes)> Perfis =
    [
        (NomesPerfis.Administrador, "Acesso total ao sistema", Permissoes.Select(p => p.Nome).ToArray())
    ];
}
```

```csharp
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Enums;
using {NomeApi}.Domain.Security.Criptografia;
using {NomeApi}.Infrastructure.DataAccess;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace {NomeApi}.Initialization;

public sealed class SeedDadosIniciais(
    {NomeApi}DbContext dbContext,
    IEncriptadorSenha encriptadorSenha,
    IOptions<AdministradorInicialOptions> administrador,
    ILogger<SeedDadosIniciais> logger)
{
    public async Task ExecutarAsync(CancellationToken cancellationToken)
    {
        await GarantirPermissoes(cancellationToken);
        await GarantirPerfis(cancellationToken);
        await GarantirAdministrador(cancellationToken);
    }

    // Idempotente: cria só o que falta, pelo nome. Roda a cada startup, então permissão nova entra no próximo deploy.
    private async Task GarantirPermissoes(CancellationToken cancellationToken)
    {
        var existentes = await dbContext.Permissoes.Select(p => p.Nome).ToListAsync(cancellationToken);
        var novas = DadosIniciais.Permissoes
            .Where(p => !existentes.Contains(p.Nome, StringComparer.OrdinalIgnoreCase))
            .Select(p => new Permissao { Nome = p.Nome, Descricao = p.Descricao });

        dbContext.Permissoes.AddRange(novas);
        await dbContext.SaveChangesAsync(cancellationToken);
    }

    private async Task GarantirPerfis(CancellationToken cancellationToken)
    {
        var permissoes = await dbContext.Permissoes.ToListAsync(cancellationToken);
        var perfis = await dbContext.PerfisAcesso.Include(p => p.Permissoes).ToListAsync(cancellationToken);

        foreach (var (nome, descricao, nomesPermissoes) in DadosIniciais.Perfis)
        {
            var perfil = perfis.FirstOrDefault(p => p.Nome.Equals(nome, StringComparison.OrdinalIgnoreCase));
            if (perfil is null)
            {
                perfil = new PerfilAcesso { Nome = nome, Descricao = descricao };
                dbContext.PerfisAcesso.Add(perfil);
            }

            // Acrescenta as permissões que faltam ao perfil; nunca remove (o cliente pode ter acrescentado outras).
            foreach (var permissao in permissoes.Where(p => nomesPermissoes.Contains(p.Nome, StringComparer.OrdinalIgnoreCase)
                         && !perfil.Permissoes.Any(existente => existente.Id == p.Id)))
                perfil.Permissoes.Add(permissao);
        }

        await dbContext.SaveChangesAsync(cancellationToken);
    }

    private async Task GarantirAdministrador(CancellationToken cancellationToken)
    {
        var opcoes = administrador.Value;
        if (string.IsNullOrWhiteSpace(opcoes.Email))
            return;

        if (await dbContext.Usuarios.AnyAsync(u => u.Email == opcoes.Email, cancellationToken))
            return;

        // Sem senha configurada, não cria: um administrador com senha conhecida (do appsettings ou do código)
        // é a primeira coisa que alguém tenta numa API nova.
        if (string.IsNullOrWhiteSpace(opcoes.Senha))
        {
            LogAdministradorSemSenha(logger);
            return;
        }

        var organizacao = await dbContext.Organizacoes.FirstOrDefaultAsync(o => o.Nome == opcoes.NomeOrganizacao, cancellationToken)
            ?? dbContext.Organizacoes.Add(new Organizacao { Nome = opcoes.NomeOrganizacao, Descricao = opcoes.NomeOrganizacao }).Entity;

        var perfilAdministrador = await dbContext.PerfisAcesso.FirstAsync(p => p.Nome == NomesPerfis.Administrador, cancellationToken);

        dbContext.Usuarios.Add(new Usuario
        {
            Nome = opcoes.Nome,
            Email = opcoes.Email.Trim().ToLowerInvariant(),
            Cpf = new string(opcoes.Cpf.Where(char.IsDigit).ToArray()),
            Senha = encriptadorSenha.Encriptar(opcoes.Senha),
            Status = StatusUsuario.Ativo,
            Organizacao = organizacao,
            PerfisAcesso = [perfilAdministrador]
        });

        await dbContext.SaveChangesAsync(cancellationToken);
        LogAdministradorCriado(logger, opcoes.Email);
    }

    [LoggerMessage(Level = LogLevel.Warning, Message = "Administrador inicial não criado: configure Configuracoes:AdministradorInicial:Senha (user-secrets ou variável de ambiente)")]
    private static partial void LogAdministradorSemSenha(ILogger logger);

    [LoggerMessage(Level = LogLevel.Information, Message = "Administrador inicial criado: {Email}")]
    private static partial void LogAdministradorCriado(ILogger logger, string email);
}
```

- O seed **não usa Bogus nem builder de teste**: ele roda em produção.
- Nada de `IgnoreQueryFilters` aqui: `Usuario`, `Organizacao`, perfis e permissões não são `IEntidadeDaOrganizacao`.
- Dado de demonstração (organizações e usuários fictícios) não entra no seed: vai para os testes ou para um script à parte.

## appsettings

`appsettings.json` — **sem nenhum segredo** (chaves, senhas, tokens e connection string vêm de user-secrets ou variáveis de ambiente):

```json
{
  "ConnectionStrings": {
    "Conexao": ""
  },
  "Configuracoes": {
    "JwtUsuario": { "ChaveAssinatura": "", "Emissor": "{NomeApi}", "Audiencia": "{NomeApi}.Usuario", "TempoValidadeMinutos": 15 },
    "JwtSistemaCliente": { "ChaveAssinatura": "", "Emissor": "{NomeApi}", "Audiencia": "{NomeApi}.SistemaCliente", "TempoValidadeMinutos": 30 },
    "TokensFluxo": { "RefreshTokenDias": 7, "TokenAtivacaoHoras": 12, "TokenNovaSenhaHoras": 1, "MaximoTentativasEnvioEmail": 5 },
    "TokensAplicacao": { "TokensPermitidos": [], "TokenHealthCheck": "" },
    "Front": { "Url": "https://app.exemplo.com.br", "NomeSistema": "{NomeApi}" },
    "Limpeza": { "AuditoriaSegurancaDias": 15, "ArquivosLogDias": 10, "TokensDias": 30 },
    "AdministradorInicial": { "Nome": "Administrador", "Email": "", "Cpf": "", "Senha": "", "NomeOrganizacao": "Organização Principal" },
    "Email": {
      "Provedor": "Fake",
      "UrlApi": "https://api.mailersend.com/v1/email",
      "UrlApiQuota": "https://api.mailersend.com/v1/api-quota",
      "Token": "",
      "RemetenteEmailPadrao": "nao-responda@exemplo.com.br",
      "RemetenteNomePadrao": "{NomeApi}"
    },
    "RabbitMq": { "Habilitado": false, "Host": "", "Porta": 5672, "Usuario": "", "Senha": "", "NomeFila": "{nomeapi}" },
    "ArmazenamentoArquivos": { "Pasta": "arquivos", "TamanhoMaximoBytes": 10485760 },
    "Jobs": { "Habilitado": true, "Dashboard": { "Usuario": "", "Senha": "" } },
    "RateLimit": { "Global": 2000, "PorIp": 200, "Autenticacao": 10 },
    "ProxyReverso": { "RedesConfiaveis": [ "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16" ] },
    "Cors": { "OrigensPermitidas": [ "https://app.exemplo.com.br" ] }
  },
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning",
        "Hangfire": "Warning"
      }
    },
    "WriteTo": [
      { "Name": "Console" },
      { "Name": "File", "Args": { "path": "logs/{nomeapi}-.log", "rollingInterval": "Day" } }
    ]
  },
  "AllowedHosts": "*"
}
```

`appsettings.Development.json` — gere com **todas** as seções abaixo, para o desenvolvedor ver o que configurar em desenvolvimento; os campos de credencial (`Conexao`, `ChaveAssinatura`, `TokensPermitidos`, `TokenHealthCheck`) ficam **vazios**, e os valores reais vão no user-secrets ([abaixo](#user-secrets)):

```json
{
  "ConnectionStrings": {
    "Conexao": ""
  },
  "Configuracoes": {
    "JwtUsuario": {
      "ChaveAssinatura": "",
      "Emissor": "{NomeApi}",
      "Audiencia": "{NomeApi}.Usuario",
      "TempoValidadeMinutos": 15
    },
    "JwtSistemaCliente": {
      "ChaveAssinatura": "",
      "Emissor": "{NomeApi}",
      "Audiencia": "{NomeApi}.SistemaCliente",
      "TempoValidadeMinutos": 30
    },
    "TokensAplicacao": {
      "TokensPermitidos": [],
      "TokenHealthCheck": ""
    },
    "TokensFluxo": {
      "RefreshTokenDias": 7,
      "TokenAtivacaoHoras": 12,
      "TokenNovaSenhaHoras": 1,
      "MaximoTentativasEnvioEmail": 5
    },
    "Front": { "Url": "http://localhost:5173" },
    "AdministradorInicial": {
      "Email": "admin@{nomeapi}.local",
      "Cpf": "52998224725"
    },
    "RabbitMq": {
      "Habilitado": false,
      "Host": "localhost",
      "Usuario": "guest"
    },
    "Jobs": { "Dashboard": { "Usuario": "admin" } }
  },
  "Serilog": { "MinimumLevel": { "Default": "Debug" } }
}
```

- Nunca preencha senha, chave ou token neste arquivo, nem com valor "de exemplo": ele é commitado. String vazia aqui não apaga o valor do user-secrets, que é carregado depois e prevalece.

- Com `ChaveAssinatura`, `TokensPermitidos` e `Conexao` vazios **a API não sobe** (`ValidateOnStart`), e a mensagem diz qual seção falta. É de propósito: melhor do que subir com chave vazia.
- `Emissor` e `Audiencia` diferentes por esquema de JWT ([seguranca.md](seguranca.md#jwt-bearer-com-dois-esquemas)).
- O `Serilog.AspNetCore` já traz os sinks de console e arquivo. Em container, prefira só o console (o orquestrador coleta) ou monte a pasta `logs` num volume.

## User-secrets

Em desenvolvimento, os segredos ficam no user-secrets (fora do repositório; o `UserSecretsId` está no `.csproj` da API). Informe ao usuário os comandos — **não** os execute sem ele pedir:

```powershell
$api = "src/Backend/{NomeApi}.API"
dotnet user-secrets set "ConnectionStrings:Conexao" "Host=localhost;Port=5432;Database={nomeapi};Username=postgres;Password=<senha>" -p $api
dotnet user-secrets set "Configuracoes:JwtUsuario:ChaveAssinatura" "<64+ caracteres aleatórios>" -p $api
dotnet user-secrets set "Configuracoes:JwtSistemaCliente:ChaveAssinatura" "<outros 64+ caracteres aleatórios>" -p $api
dotnet user-secrets set "Configuracoes:TokensAplicacao:TokensPermitidos:0" "<token do front, 32+ caracteres>" -p $api
dotnet user-secrets set "Configuracoes:TokensAplicacao:TokenHealthCheck" "<token do health check>" -p $api
dotnet user-secrets set "Configuracoes:AdministradorInicial:Senha" "<senha forte>" -p $api
dotnet user-secrets set "Configuracoes:Jobs:Dashboard:Senha" "<senha do dashboard>" -p $api
```

Para gerar um valor aleatório no PowerShell:

```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
```

Opcionais: `Configuracoes:Email:Token` (com `Provedor` = `MailerSend`) e `Configuracoes:RabbitMq:Senha` (com `Habilitado` = `true`).

Em homologação e produção, os mesmos valores vão em **variáveis de ambiente**, com `__` no lugar de `:` (`Configuracoes__JwtUsuario__ChaveAssinatura`, `ConnectionStrings__Conexao`, `Configuracoes__TokensAplicacao__TokensPermitidos__0`), ou num cofre de segredos do provedor.

Por que nunca no `appsettings`: segredo commitado fica no histórico do Git para sempre, mesmo apagado depois; e o mesmo `appsettings` costuma ir para todos os ambientes, então a chave de desenvolvimento acabava valendo em produção.

## Docker

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Props centrais primeiro: sem o Directory.Packages.props o restore falha por falta de versão.
COPY Directory.Build.props Directory.Packages.props ./
COPY src/Backend/{NomeApi}.API/{NomeApi}.API.csproj src/Backend/{NomeApi}.API/
COPY src/Backend/{NomeApi}.Application/{NomeApi}.Application.csproj src/Backend/{NomeApi}.Application/
COPY src/Backend/{NomeApi}.Domain/{NomeApi}.Domain.csproj src/Backend/{NomeApi}.Domain/
COPY src/Backend/{NomeApi}.Infrastructure/{NomeApi}.Infrastructure.csproj src/Backend/{NomeApi}.Infrastructure/
COPY src/Backend/{NomeApi}.Initialization/{NomeApi}.Initialization.csproj src/Backend/{NomeApi}.Initialization/
COPY src/Shared/{NomeApi}.Communication/{NomeApi}.Communication.csproj src/Shared/{NomeApi}.Communication/
COPY src/Shared/{NomeApi}.Exceptions/{NomeApi}.Exceptions.csproj src/Shared/{NomeApi}.Exceptions/
RUN dotnet restore src/Backend/{NomeApi}.API/{NomeApi}.API.csproj

COPY src/ src/
RUN dotnet publish src/Backend/{NomeApi}.API/{NomeApi}.API.csproj -c Release -o /app/publish --no-restore /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
ENV ASPNETCORE_HTTP_PORTS=8080 \
    TZ=America/Sao_Paulo

# A imagem roda como usuário sem privilégio ($APP_UID); as pastas onde a API escreve precisam ser dele.
RUN mkdir -p /app/logs /app/arquivos && chown -R $APP_UID /app/logs /app/arquivos
USER $APP_UID

COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "{NomeApi}.API.dll"]
```

- Cópia dos `.csproj` antes do código: o `restore` fica em cache de camada e só roda de novo quando um pacote muda.
- Os testes não entram na imagem.
- **`USER $APP_UID`**: a imagem oficial já traz o usuário `app`; rodar como root dá ao invasor de uma falha na API o container inteiro. As pastas de log e de arquivos precisam do `chown`, senão o Serilog falha ao abrir o arquivo.
- A imagem `aspnet` padrão traz o banco de fusos (`tzdata`); nas variantes *chiseled* e Alpine ele não vem, e `FindSystemTimeZoneById("America/Sao_Paulo")` quebra os jobs.
- Health check do orquestrador em `/health/live` (sem token).

`.dockerignore`:

```
**/bin/
**/obj/
**/.vs/
**/.vscode/
**/*.user
**/logs/
**/arquivos/
tests/
.git/
*.md
```

## `.gitignore` e `.editorconfig`

- `.gitignore`: o modelo do `dotnet new gitignore`, mais `logs/` e `arquivos/`.
- `.editorconfig`: `charset = utf-8`, `indent_size = 4`, `end_of_line = crlf` (ou `lf`, decida e mantenha), `csharp_style_namespace_declarations = file_scoped:warning`, `dotnet_style_prefer_collection_expression = true:suggestion`. O `charset = utf-8` é o que impede o editor de gravar o `.resx` em outra codificação. No fim, uma seção só para os testes, que usam `Sucesso_X`/`Erro_X` de propósito:
  ```ini
  # Testes seguem a convenção Sucesso_X / Erro_X
  [tests/**.cs]
  dotnet_diagnostic.CA1707.severity = none
  ```

## `CLAUDE.md` da API

Gere na raiz da solução. Ele é lido pelo Claude Code em toda sessão dentro da API e mantém as convenções mesmo sem esta skill carregada.

```markdown
# CLAUDE.md

API REST {NomeApi} em .NET 10 com DDD em camadas. Gerada e mantida com a skill `dotnet-api` (plugin dotnet-api-plugin).

## Comandos

- Build: `dotnet build`
- Testes: `dotnet test` (os de integração usam Testcontainers: precisam do Docker rodando)
- Nova migration: `dotnet ef migrations add <Nome> -p src/Backend/{NomeApi}.Infrastructure -s src/Backend/{NomeApi}.API`
- Rodar: `dotnet run --project src/Backend/{NomeApi}.API` (segredos em user-secrets, ver README)

## Estrutura

- `src/Backend`: API (controllers, filtros, middlewares, jobs), Application (use cases, validators, MapearAuto, OData), Domain (entidades, interfaces, opções), Infrastructure (EF Core/PostgreSQL, segurança, e-mail, RabbitMQ), Initialization (migrations + seed)
- `src/Shared`: Communication (DTOs Request*/Response*), Exceptions (exceções + ResourceMessagesException.resx)
- `tests`: TestUtil, UseCases.Test, Validators.Test, WebApi.Test (integração), E2E.Test

## Regras

- Nunca rodar build, migration ou teste sem pedido explícito.
- Português em nomes de classes, métodos, rotas e mensagens. Mensagens só do `.resx` (e no Designer.cs).
- Use case por pasta `UseCases/{Entidade}/{Operacao}/`, interface concreta, validação acumulada e um único ErrorOnValidationException.
- Entidade de negócio implementa `IEntidadeDaOrganizacao` (filtro de tenant automático). Ignorar o filtro só com `IgnoreQueryFilters([FiltrosConsulta.Organizacao])` em método de repositório de administrador.
- Endpoints protegidos com `[UsuarioAutenticado(Permissao = NomesPermissoes.X)]`, `[UsuarioAdministrador]` ou `[SistemaClienteAutenticado]`; nunca `[Authorize]`.
- AutoMapper é proibido; mapeamento com MapearAuto (sem ReverseMap/ProjectTo).
- Testes de integração com Testcontainers PostgreSQL; EF InMemory é proibido.
- Nenhum segredo em appsettings: user-secrets ou variáveis de ambiente.
- Arquivos em UTF-8.

## Decisões desta API

(Registre aqui o que divergir do padrão da skill e o porquê.)
```

## Checklist

- [ ] `MigrateAsync` + seed idempotente no startup; seed sem Bogus/builders.
- [ ] Administrador inicial só com senha vinda de segredo.
- [ ] `appsettings.json` sem segredo; API não sobe sem as chaves (`ValidateOnStart`).
- [ ] Comandos de user-secrets informados ao usuário; variáveis de ambiente com `__` em produção.
- [ ] Dockerfile multi-stage, copiando `Directory.*.props`, `USER $APP_UID`, `chown` nas pastas de escrita, `TZ`.
- [ ] `CLAUDE.md` da API gerado.

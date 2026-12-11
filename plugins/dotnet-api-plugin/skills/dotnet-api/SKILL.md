---
name: dotnet-api
description: Cria, amplia e revisa APIs REST em .NET 10 / C# com DDD em camadas (API, Application, Domain, Infrastructure, Initialization, Communication, Exceptions), PostgreSQL com EF Core 10, autenticação JWT Bearer em dois esquemas (usuário e sistema cliente M2M), permissões no banco, multi-tenant por organização com filtro global do EF, FluentValidation, MapearAuto, OData, Swagger, Hangfire, RabbitMQ, e-mail com outbox, Serilog, health checks e testes NUnit (unitários e de integração com WebApplicationFactory + Testcontainers). Gera a solução completa já com Usuário, Sistema Cliente e Organização (`/dotnet-api nova`), adiciona um CRUD completo em todas as camadas com testes (`/dotnet-api crud`) e revisa uma API existente contra as regras (`/dotnet-api revisar`). Use ao criar, alterar ou revisar código de APIs .NET nesse padrão. Não requer variáveis de ambiente.
---

## Como usar

Esta é uma skill de **conhecimento e geração de código**: não chama API externa nem precisa de credenciais. Todo o código-modelo está nas referências; `{NomeApi}` é o placeholder do nome da solução (ex.: `Estoque`, que gera `Estoque.API`, `Estoque.Domain`...); `{nomeapi}` é o mesmo nome em minúsculas, usado em banco, fila e arquivos de log.

```
/dotnet-api nova <NomeApi> [pasta]                  # cria a solução completa (Usuario, SistemaCliente, Organizacao, auth, jobs, testes)
/dotnet-api crud <Entidade> [Plural] [Permissao]    # adiciona um CRUD completo em todas as camadas + testes
/dotnet-api revisar [pasta]                         # revisa uma API existente contra as regras
/dotnet-api                                         # aplica as regras na tarefa atual
```

### `nova`

1. Pergunte com `AskUserQuestion` o que faltar: nome da solução (PascalCase, sem espaços), pasta de destino, banco (só PostgreSQL é suportado — confirme), e os opcionais: RabbitMQ (sim/não), e-mail real (MailerSend) ou só fake, Docker (sim/não).
2. Siga a ordem de [estrutura-da-solucao.md](references/estrutura-da-solucao.md#ordem-de-geração): props centrais → projetos → Domain → Exceptions/Communication → Application → Infrastructure → Initialization → API → testes → arquivos da raiz.
3. Antes de gravar os `.csproj`, confira as versões como manda [versoes-e-pacotes.md](references/versoes-e-pacotes.md#procedimento-na-hora-de-gerar).
4. Gere também o `CLAUDE.md` da nova API ([inicializacao-e-configuracao.md](references/inicializacao-e-configuracao.md#claudemd-da-api)).
5. Gere na raiz da solução `{NomeApi}.postman_collection.json` e `{NomeApi}.postman_environment.json`, com todas as rotas dos controllers gerados e **sem nenhuma credencial**: tokens, e-mail e senhas ficam como variáveis vazias que o desenvolvedor preenche no Postman ([postman.md](references/postman.md)).
6. Ao terminar, mencione que o painel administrativo web da API sai com a skill irmã `dotnet-api-front` (`/dotnet-api-front novo`).

### `crud`

Siga [crud.md](references/crud.md): pergunte os campos, se a entidade é da organização e a permissão; gere os arquivos na ordem listada, acrescente a pasta da entidade na collection do Postman e a variável `{entidade}Id` no environment ([postman.md](references/postman.md#dotnet-api-crud)) e termine com os comandos de migration e teste.

### `revisar`

Leia o `CLAUDE.md` da API, percorra as regras essenciais abaixo e o checklist de cada referência, e entregue os achados por gravidade (bug de segurança → bug funcional → desvio de padrão), com arquivo e linha. Não corrija sem o usuário pedir.

### Sempre

- **Não faça build, migration nem teste automaticamente** (preferência do usuário). Ao terminar, informe os comandos para ele rodar:
  ```
  dotnet build
  dotnet ef migrations add Inicial -p src/Backend/{NomeApi}.Infrastructure -s src/Backend/{NomeApi}.API
  dotnet test
  ```
  (O `dotnet test` dos testes de integração precisa do Docker rodando, por causa do Testcontainers.)
- Se a API já existe, leia o `CLAUDE.md` dela e siga as convenções já adotadas; esta skill complementa, não substitui.
- Arquivos sempre em **UTF-8** (o `.resx` e os DTOs com acento quebram em outra codificação).

## Regras essenciais

**Versões e estrutura** — [versoes-e-pacotes.md](references/versoes-e-pacotes.md), [estrutura-da-solucao.md](references/estrutura-da-solucao.md)
1. .NET 10 (LTS), EF Core 10 e Npgsql 10, com versões centralizadas em `Directory.Packages.props` e propriedades comuns em `Directory.Build.props`. **AutoMapper é proibido** (licença comercial): o mapeamento é com **MapearAuto**.
2. Solução `.slnx` com 7 projetos em `src/` e 5 em `tests/`; **nome da pasta = nome do `.csproj`**; Domain não depende de nada; Communication não depende de ASP.NET; nenhum projeto de `src/` referencia projeto de teste.

**Domínio** — [dominio.md](references/dominio.md)
3. Toda entidade herda de `EntityBase` (`Guid Id`, `DataCriacaoUtc`); todo enum começa com `Indefinido = 0`.
4. Entidade de negócio que pertence a um tenant implementa `IEntidadeDaOrganizacao`. `Usuario` é identidade global (é lido antes de o tenant existir) e tem os métodos com escopo de organização explícitos.
5. Toda dependência externa é uma interface no Domain; as que dependem de serviço externo têm `EstaDisponivel()` para os health checks.

**Application** — [application.md](references/application.md)
6. Um use case por pasta `UseCases/{Entidade}/{Operacao}/`, interface concreta herdando a genérica, registrado por reflection.
7. Validação acumulada numa `List<string>` (FluentValidation + regras de banco) e **um único** `ErrorOnValidationException` no fim. Mensagens só do `.resx`.
8. `IMapper` do MapearAuto como **singleton**; o que o MapearAuto não suporta (`ReverseMap`, `ProjectTo`, `Condition`, `ForPath`, `Include`) não é usado.
9. Pesquisa OData: a Application recebe `ODataQueryOptions<T>` (montado na API, EDM em cache), valida com `MaxTop`, **conta com o filtro aplicado**, ordena de forma estável e consulta de forma assíncrona. Pesquisa sem resultado é 200 com lista vazia.

**Infraestrutura** — [infraestrutura.md](references/infraestrutura.md)
10. Configurações EF por reflection, `citext` em todo texto, nomes `PK_`/`UK_`/`IX_`/`FK_`, enum gravado como string.
11. Filtro de tenant **nomeado** (EF 10) aplicado por reflection em toda `IEntidadeDaOrganizacao`, **fechado por padrão** (sem tenant, nada é retornado); ignorar o filtro é sempre explícito (`IgnoreQueryFilters([FiltrosConsulta.Organizacao])`).
12. Resiliência do banco com `EnableRetryOnFailure` do Npgsql; Polly 8 (`ResiliencePipeline`) só para operações idempotentes. **Nunca `Handle<Exception>`**.
13. Leituras com `AsNoTracking`; configurações com Options pattern (`ValidateOnStart`), nunca classes estáticas inicializadas no startup; `FindAsync([id], ct)` — nunca `FindAsync([id, ct])`.

**Segurança** — [seguranca.md](references/seguranca.md)
14. Três camadas: token de aplicação (`x-app-token`, comparação em tempo constante) → JWT Bearer (dois esquemas, chaves, emissor e audiência separados) → status e permissões **no banco** a cada requisição.
15. Atributos `[UsuarioAutenticado(Permissao = NomesPermissoes.X)]`, `[UsuarioAdministrador]`, `[SistemaClienteAutenticado]` — nunca `[Authorize]` nem `[AllowAnonymous]` soltos.
16. Senha com BCrypt enhanced custo 13 e **hash fictício no login** quando o usuário não existe; tokens de fluxo com 32 bytes aleatórios em base64url; **refresh token gravado como hash SHA-256 e rotacionado a cada uso**, com detecção de reuso.
17. `ForwardedHeaders` primeiro na pipeline, com redes confiáveis; rate limit global + por IP + política estrita de autenticação; cabeçalhos de segurança sem `X-XSS-Protection`; auditoria de 401/403/429 com senhas e tokens mascarados.

**Fluxos de conta** — [fluxos-de-conta.md](references/fluxos-de-conta.md)
18. E-mail de ativação e de nova senha por **outbox** (token com `EmailEnviado`, tentativa e erro, enviado por job); tokens de ativação e de reset vão **no corpo de um POST**, nunca na URL.

**API e pipeline** — [api-e-pipeline.md](references/api-e-pipeline.md)
19. Controllers finos e `sealed`, use case por `[FromServices]` no método, rotas em minúsculas, `ProducesResponseType` de todos os status.
20. Erros por `IExceptionHandler` devolvendo `ResponseErro` (com `TokenEstaExpirado`), **logando a exceção com stack trace**; 500 nunca vaza detalhe.
21. Swagger (UI e JSON) só em Development, com `ConsumesAttribute("application/json")` global no `AddControllers` (sem ele o OData anuncia XML e o `swagger.json` dá 500); Serilog por `ReadFrom.Configuration`; `/health/live` sem token.

**Exceções e DTOs** — [exceptions-e-communication.md](references/exceptions-e-communication.md)
22. Toda exceção de negócio herda de `ExceptionBase`; DTOs `Request*`/`Response*` sem lógica; respostas genéricas `ResponseErro`, `ResponsePaginado<T>`, `ResponseCadastrarEmLote<TReq,TRes>`.

**Jobs, mensageria e e-mail** — [jobs-mensageria-email.md](references/jobs-mensageria-email.md)
23. `CatalogoJobs` é a fonte única dos jobs (fuso `America/Sao_Paulo`); `IGerenciadorJobs` com implementação desabilitada; dashboard `/jobs` protegido.
24. RabbitMQ 7 singleton thread-safe com degradação graciosa; provedor de e-mail escolhido por **configuração** (nunca `#if DEBUG`), com `IHttpClientFactory` + resiliência.

**Inicialização e configuração** — [inicializacao-e-configuracao.md](references/inicializacao-e-configuracao.md)
25. Migrations + seed idempotente no startup; **nenhum segredo no repositório** (senha do admin, chaves JWT e tokens vêm de user-secrets ou variáveis de ambiente).

**Testes** — [testes.md](references/testes.md)
26. Unitários com Moq + builders Bogus; integração com `WebApplicationFactory` + **Testcontainers PostgreSQL** (container único, migrations reais, seed); **EF InMemory é proibido** (não aplica filtros nomeados como o Npgsql, não tem `citext`, não valida FK nem índice único).
27. Nomes `Sucesso`/`Erro_<Motivo>` e os casos obrigatórios por use case e por endpoint.

**CRUD** — [crud.md](references/crud.md)
28. Um CRUD novo mexe em todas as camadas; siga a lista de arquivos e a ordem, e termine com a migration (rodada pelo usuário).

## Referências

- [versoes-e-pacotes.md](references/versoes-e-pacotes.md) — versões-base, `Directory.Packages.props`, `Directory.Build.props`, o que travar e por quê
- [estrutura-da-solucao.md](references/estrutura-da-solucao.md) — árvore, dependências entre camadas, csproj de cada projeto, comandos `dotnet new`
- [dominio.md](references/dominio.md) — entidades, enums, interfaces de repositório e de serviço
- [application.md](references/application.md) — use cases, validação, FluentValidation, MapearAuto, OData, cadastro em lote, DI
- [infraestrutura.md](references/infraestrutura.md) — DbContext, configurações EF, filtro de tenant, repositórios, resiliência, Options
- [seguranca.md](references/seguranca.md) — app token, JwtBearer, atributos, cabeçalhos, auditoria, rate limit, proxy, CORS, senhas e tokens
- [fluxos-de-conta.md](references/fluxos-de-conta.md) — login, tokens, usuário, sistema cliente e organização (endpoints e use cases)
- [api-e-pipeline.md](references/api-e-pipeline.md) — `Program.cs`, controllers, tratamento de exceções, Swagger, health checks, Serilog
- [exceptions-e-communication.md](references/exceptions-e-communication.md) — exceções, `.resx`, DTOs genéricos
- [jobs-mensageria-email.md](references/jobs-mensageria-email.md) — Hangfire, catálogo de jobs, RabbitMQ, e-mail
- [inicializacao-e-configuracao.md](references/inicializacao-e-configuracao.md) — migrations, seed, appsettings, user-secrets, Docker, `CLAUDE.md` da API
- [testes.md](references/testes.md) — TestUtil, unitários, integração com Testcontainers, E2E, casos obrigatórios
- [postman.md](references/postman.md) — collection e environment do Postman gerados com a API (pastas, auth, scripts que encadeiam tokens e ids, exemplos de resposta)
- [crud.md](references/crud.md) — roteiro do `/dotnet-api crud`

## Convenções de código

- **Português do Brasil em tudo**: entidades, use cases, métodos, variáveis, rotas, mensagens. Termos técnicos consagrados ficam em inglês só quando são nomes de API (`Execute`, `CommitAsync`, `AsQueryable`).
- Sufixos de operação: `Cadastrar`, `Alterar`, `Excluir`, `Pegar`, `Pesquisar`, `CadastrarEmLote`. Interfaces `I*UseCase`, `I*Repository`, `I*Service`. DTOs `Request*`/`Response*`.
- Toda operação async recebe `CancellationToken cancellationToken` como **último** parâmetro e o repassa.
- Sem comentários XML `<summary>` em métodos e classes de código; a exceção são os DTOs de Communication e os controllers, cujo XML alimenta o Swagger. Comente só o não óbvio — principalmente o **porquê** de um contorno.
- `Nullable` ligado, `ImplicitUsings`, `AnalysisLevel latest-recommended`, `file-scoped namespace`, coleções com `[]`.
- **O código gerado compila com zero avisos** no `AnalysisLevel latest-recommended`. Os que mais aparecem e como evitar:
  - Log sempre por `[LoggerMessage]` (CA1848/CA1873): a classe vira `partial` e cada mensagem é um `private static partial void LogX(ILogger logger, ...)`; nunca `logger.LogInformation("...", args)`. Exceção vai como parâmetro `Exception ex`.
  - `ToString()`/formatação de número com `CultureInfo.InvariantCulture` (CA1305); `ResourceManager.GetString` com cultura explícita (CA1304).
  - Nenhum tipo que não seja exceção termina em `Exception` (CA1711).
  - Arquivo `<auto-generated>` escrito à mão que usa `?` declara `#nullable enable` (CS8669).
  - Nos testes, o retorno de `Assert.ThrowsAsync` é anulável: `excecao!.PegarMensagensDeErro()` (CS8602). O CA1707 (sublinhado em `Sucesso_X`/`Erro_X`) é desligado só em `tests/` pelo `.editorconfig`.
- Classes que não são herdadas são `sealed` (controllers, use cases, repositórios, serviços).
- Nada de mensagem de erro, nome de permissão ou nome de perfil escrito à mão: `ResourceMessagesException.*`, `NomesPermissoes.*`, `NomesPerfis.*`.

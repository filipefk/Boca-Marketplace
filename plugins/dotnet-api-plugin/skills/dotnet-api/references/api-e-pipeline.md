# API e pipeline

Projeto `{NomeApi}.API`: `Program.cs`, controllers, filtros, middlewares, Swagger, health checks e jobs. Controllers finos — toda regra está nos use cases.

## `Program.cs`

```csharp
using System.Globalization;
using {NomeApi}.API.BackgroundServices;
using {NomeApi}.API.Converters;
using {NomeApi}.API.Documentation;
using {NomeApi}.API.HealthCheck;
using {NomeApi}.API.Middleware;
using {NomeApi}.API.Security;
using {NomeApi}.API.Tratamento;
using {NomeApi}.Application.Extension;
using {NomeApi}.Application.Pesquisa;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Exceptions;
using {NomeApi}.Infrastructure.Extension;
using {NomeApi}.Initialization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.OData;
using Serilog;

Log.Logger = new LoggerConfiguration().WriteTo.Console(formatProvider: CultureInfo.InvariantCulture).CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Host.UseSerilog((contexto, servicos, log) => log
        .ReadFrom.Configuration(contexto.Configuration)
        .ReadFrom.Services(servicos)
        .Enrich.FromLogContext());

    builder.WebHost.ConfigureKestrel(opcoes => opcoes.AddServerHeader = false);

    builder.Services.AddRouting(opcoes => opcoes.LowercaseUrls = true);
    builder.Services
        // A API só recebe JSON. Sem isto o OData anuncia application/xml no corpo e o Swagger (exemplos) falha ao gerar o XML.
        .AddControllers(opcoes => opcoes.Filters.Add(new ConsumesAttribute("application/json")))
        .AddJsonOptions(opcoes => opcoes.JsonSerializerOptions.Converters.Add(new StringConverter()))
        .AddOData(opcoes => opcoes.Filter().OrderBy().SetMaxTop(PaginacaoOData.TamanhoMaximo))
        .ConfigureApiBehaviorOptions(opcoes =>
            // JSON malformado ou tipo errado: mesmo formato de erro do resto da API, não o ProblemDetails padrão.
            opcoes.InvalidModelStateResponseFactory = _ =>
                new BadRequestObjectResult(new ResponseErro(ResourceMessagesException.DADOS_INVALIDOS)));

    builder.Services.AddProblemDetails();
    builder.Services.AddExceptionHandler<TratadorExcecoes>();

    builder.Services.AddApplication();
    builder.Services.AddInfrastructure(builder.Configuration);
    builder.Services.AddAutenticacaoJwt();
    builder.Services.AddLimiteRequisicoes(builder.Configuration);
    builder.Services.AddProxyReverso(builder.Configuration);
    builder.Services.AddCorsFront(builder.Configuration, builder.Environment);
    builder.Services.AddDocumentacao();
    builder.Services.AddVerificacoesSaude(builder.Configuration);
    builder.Services.AddJobs(builder.Configuration);

    var app = builder.Build();

    // A ordem importa — ver a tabela abaixo.
    app.UseForwardedHeaders();
    app.UseExceptionHandler();
    if (!app.Environment.IsDevelopment())
        app.UseHsts();
    app.UseMiddleware<CabecalhosSegurancaMiddleware>();
    app.UseSerilogRequestLogging();

    if (app.Environment.IsDevelopment())
    {
        app.UseSwagger();
        app.UseSwaggerUI();
    }

    app.UseCors(CorsExtension.Politica);
    app.UseMiddleware<EventosSegurancaMiddleware>();
    app.UseRateLimiter();
    app.UseMiddleware<TokenAplicacaoMiddleware>();

    app.UseDashboardJobs();
    app.MapControllers();
    app.MapVerificacoesSaude();

    await app.Services.InicializarBancoAsync();   // migrations + seed (inicializacao-e-configuracao.md)
    app.AgendarJobs();

    await app.RunAsync();
}
catch (Exception ex) when (ex is not HostAbortedException)
{
    // HostAbortedException é lançada de propósito pelo "dotnet ef" ao ler o modelo; não é erro.
    Log.Fatal(ex, "A API parou na inicialização");
    throw;
}
finally
{
    await Log.CloseAndFlushAsync();
}

public partial class Program;
```

`public partial class Program;` existe para a `WebApplicationFactory<Program>` dos testes de integração.

O `ConsumesAttribute("application/json")` global é obrigatório: o `AddOData` registra formatadores de entrada que aceitam `application/xml`, o Swagger passa a listar XML no corpo das requisições e o `Swashbuckle.AspNetCore.Filters` tenta serializar os exemplos em XML. Sem formatador de saída XML, isso lança `FormatterNotFoundException` e o `/swagger/v1/swagger.json` responde 500 ("Failed to load API definition"). Como filtro global, vale também para os controllers criados depois.

### Ordem da pipeline

| Posição | Middleware | Por que aqui |
|---|---|---|
| 1 | `UseForwardedHeaders` | Tudo depois precisa do IP e do esquema reais (rate limit por IP, auditoria, HSTS, log) |
| 2 | `UseExceptionHandler` | Captura erro de qualquer middleware seguinte, não só dos controllers |
| 3 | `UseHsts` (fora de Development) | Em Development o navegador guardaria o HSTS para `localhost` e quebraria outros projetos |
| 4 | Cabeçalhos de segurança | Antes de qualquer resposta, inclusive 401/429 dos middlewares seguintes |
| 5 | `UseSerilogRequestLogging` | Uma linha por requisição, com status e tempo, inclusive das negadas |
| 6 | Swagger (só Development) | Antes do token de aplicação, para a UI carregar |
| 7 | `UseCors` | Responde o preflight antes do token de aplicação (o `OPTIONS` não leva cabeçalho customizado) |
| 8 | Auditoria (401/403/429) | Envolve o rate limit e o token de aplicação para registrar as recusas deles |
| 9 | `UseRateLimiter` | Antes do token de aplicação: tentativa de adivinhar o token também é limitada |
| 10 | Token de aplicação | Última barreira antes dos endpoints |
| — | Sem `UseAuthentication`/`UseAuthorization` | A autenticação é feita pelos filtros dos atributos, no esquema certo ([seguranca.md](seguranca.md#jwt-bearer-com-dois-esquemas)) |

## Controllers

```csharp
using {NomeApi}.API.Attributes;
using {NomeApi}.API.Pesquisa;
using {NomeApi}.Application.UseCases.Organizacao.Alterar;
using {NomeApi}.Application.UseCases.Organizacao.Cadastrar;
using {NomeApi}.Application.UseCases.Organizacao.Excluir;
using {NomeApi}.Application.UseCases.Organizacao.PegarPorId;
using {NomeApi}.Application.UseCases.Organizacao.Pesquisar;
using {NomeApi}.Communication.Requests;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Constantes;
using {NomeApi}.Domain.Entities;
using Microsoft.AspNetCore.Mvc;

namespace {NomeApi}.API.Controllers;

/// <summary>Cadastro de organizações (tenants).</summary>
[ApiController]
[Route("organizacao")]
[Produces("application/json")]
[ProducesResponseType<ResponseErro>(StatusCodes.Status401Unauthorized)]
[ProducesResponseType<ResponseErro>(StatusCodes.Status403Forbidden)]
[ProducesResponseType<ResponseErro>(StatusCodes.Status429TooManyRequests)]
public sealed class OrganizacaoController : ControllerBase
{
    /// <summary>Cadastra uma organização.</summary>
    [HttpPost]
    [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroOrganizacoes)]
    [ProducesResponseType<ResponseOrganizacao>(StatusCodes.Status201Created)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> Cadastrar(
        [FromServices] ICadastrarOrganizacaoUseCase useCase,
        [FromBody] RequestCadastrarOrganizacao request,
        CancellationToken cancellationToken)
    {
        var resposta = await useCase.Execute(request, cancellationToken);
        return CreatedAtAction(nameof(PegarPorId), new { id = resposta.Id }, resposta);
    }

    /// <summary>Retorna uma organização pelo id.</summary>
    [HttpGet("{id}")]
    [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroOrganizacoes)]
    [ProducesResponseType<ResponseOrganizacao>(StatusCodes.Status200OK)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> PegarPorId(
        [FromServices] IPegarOrganizacaoPorIdUseCase useCase,
        [FromRoute] string? id,
        CancellationToken cancellationToken) =>
        Ok(await useCase.Execute(id, cancellationToken));

    /// <summary>Pesquisa organizações com $filter, $orderby, $top e $skip (OData).</summary>
    [HttpGet("pesquisar")]
    [PesquisaOData]
    [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroOrganizacoes)]
    [ProducesResponseType<ResponsePaginado<ResponseOrganizacao>>(StatusCodes.Status200OK)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Pesquisar(
        [FromServices] IPesquisarOrganizacaoUseCase useCase,
        CancellationToken cancellationToken) =>
        Ok(await useCase.Execute(ConsultaOData.Criar<Organizacao>(Request), cancellationToken));

    /// <summary>Altera uma organização.</summary>
    [HttpPut("{id}")]
    [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroOrganizacoes)]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status404NotFound)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> Alterar(
        [FromServices] IAlterarOrganizacaoUseCase useCase,
        [FromRoute] string? id,
        [FromBody] RequestAlterarOrganizacao request,
        CancellationToken cancellationToken)
    {
        await useCase.Execute(id, request, cancellationToken);
        return NoContent();
    }

    /// <summary>Exclui uma organização sem usuários nem dados.</summary>
    [HttpDelete("{id}")]
    [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroOrganizacoes)]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status404NotFound)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> Excluir(
        [FromServices] IExcluirOrganizacaoUseCase useCase,
        [FromRoute] string? id,
        CancellationToken cancellationToken)
    {
        await useCase.Execute(id, cancellationToken);
        return NoContent();
    }
}
```

Regras:
- `sealed`, herda `ControllerBase`, `[ApiController]`, **rota explícita em minúsculas** (`[Route("sistema-cliente")]`): `[controller]` geraria `SistemaCliente`, e renomear a classe mudaria a URL pública.
- Use case por **`[FromServices]` no método**, não no construtor: o controller não instancia os cinco use cases (e suas dependências) para atender uma única action.
- Uma linha de lógica: chamar o use case e escolher o status. Nada de `if`, mapeamento ou acesso a repositório.
- **`ProducesResponseType` de todos os status possíveis** — o Swagger é o contrato com o front. 401/403/429 vão na classe.
- Status: cadastrar = 201 com `CreatedAtAction`; alterar/excluir = 204; consultar/pesquisar = 200; lote = 200 com `ResponseCadastrarEmLote`.
- Sempre `CancellationToken cancellationToken` como último parâmetro (o ASP.NET Core injeta o `RequestAborted`).
- XML doc (`/// <summary>`) em controller e action: é a descrição no Swagger.
- Download de arquivo: `File(stream, contentType, nome)` — o use case devolve o `Stream`, nunca `byte[]` do arquivo inteiro.

## Tratamento de exceções

```csharp
using {NomeApi}.Communication.Responses;
using {NomeApi}.Exceptions;
using {NomeApi}.Exceptions.ExceptionsBase;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.OData;

namespace {NomeApi}.API.Tratamento;

public sealed partial class TratadorExcecoes(ILogger<TratadorExcecoes> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken cancellationToken)
    {
        if (exception is OperationCanceledException && httpContext.RequestAborted.IsCancellationRequested)
        {
            // O cliente desistiu: não há para quem responder, e não é erro do servidor.
            LogRequisicaoCancelada(logger, httpContext.Request.Method, httpContext.Request.Path);
            return true;
        }

        var (status, resposta) = exception switch
        {
            ExceptionBase excecao => ((int)excecao.PegarStatusCode(), new ResponseErro(excecao.PegarMensagensDeErro())),
            ODataException excecao => (StatusCodes.Status400BadRequest,
                new ResponseErro(ResourceMessagesException.PARAMETROS_PESQUISA_INVALIDOS.Replace("{detalhes}", excecao.Message))),
            BadHttpRequestException excecao => (excecao.StatusCode, new ResponseErro(ResourceMessagesException.DADOS_INVALIDOS)),
            _ => (StatusCodes.Status500InternalServerError, new ResponseErro(ResourceMessagesException.ERRO_DESCONHECIDO))
        };

        if (status >= StatusCodes.Status500InternalServerError)
            LogErroNaoTratado(logger, exception, httpContext.Request.Method, httpContext.Request.Path);
        else
            LogErroTratado(logger, status, httpContext.Request.Method, httpContext.Request.Path, resposta.MensagensDeErro);

        httpContext.Response.StatusCode = status;
        await httpContext.Response.WriteAsJsonAsync(resposta, cancellationToken);
        return true;
    }

    [LoggerMessage(Level = LogLevel.Information, Message = "Requisição cancelada pelo cliente: {Metodo} {Caminho}")]
    private static partial void LogRequisicaoCancelada(ILogger logger, string metodo, PathString caminho);

    [LoggerMessage(Level = LogLevel.Error, Message = "Erro não tratado em {Metodo} {Caminho}")]
    private static partial void LogErroNaoTratado(ILogger logger, Exception ex, string metodo, PathString caminho);

    // A lista vai direto: o gerador do [LoggerMessage] formata coleções. Um string.Join aqui seria avaliado
    // mesmo com o log desligado (CA1873).
    [LoggerMessage(Level = LogLevel.Information, Message = "{Status} em {Metodo} {Caminho}: {Mensagens}")]
    private static partial void LogErroTratado(ILogger logger, int status, string metodo, PathString caminho, IList<string> mensagens);
}
```

- **Loga a exceção inteira (com stack trace) no 500.** Um tratador que só devolvia `ERRO_DESCONHECIDO` sem logar deixava o erro de produção invisível.
- **500 nunca vaza detalhe** (mensagem da exceção, SQL, stack) para o cliente.
- Erros de negócio (4xx) vão em `Information`, sem stack: são fluxo esperado e poluiriam os alertas de erro.
- Registro: `AddProblemDetails()` + `AddExceptionHandler<TratadorExcecoes>()` + `app.UseExceptionHandler()`. Sem o `AddProblemDetails`, o `UseExceptionHandler()` sem parâmetros lança na inicialização.

## Conversor de texto

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

namespace {NomeApi}.API.Converters;

// Apara espaços de todo texto recebido. " joao@x.com" e "joao@x.com" eram e-mails diferentes para o índice único,
// e o usuário não conseguia logar digitando sem o espaço.
public sealed class StringConverter : JsonConverter<string>
{
    public override string? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options) =>
        reader.GetString()?.Trim();

    public override void Write(Utf8JsonWriter writer, string value, JsonSerializerOptions options) =>
        writer.WriteStringValue(value);
}
```

Vale também para senhas — de forma consistente no cadastro e no login, então uma senha com espaço no fim funciona igual nos dois.

## OData

```csharp
using System.Collections.Concurrent;
using {NomeApi}.Domain.Entities;
using Microsoft.AspNetCore.OData.Query;
using Microsoft.OData.Edm;
using Microsoft.OData.ModelBuilder;
using Microsoft.OData.UriParser;

namespace {NomeApi}.API.Pesquisa;

public static class ConsultaOData
{
    // Só o modelo EDM é cacheado (é imutável e caro de montar). O ODataQueryContext e o ODataQueryOptions são
    // por requisição: guardá-los em cache estático misturava o $filter de uma requisição com o de outra.
    private static readonly ConcurrentDictionary<Type, IEdmModel> Modelos = new();

    // Propriedades que não podem ser filtradas nem ordenadas. Senha fora do modelo impede adivinhar o hash por
    // $filter=startswith(senha,'$2a$13$a'). Toda entidade nova com campo sensível entra aqui.
    private static readonly Dictionary<Type, Action<ODataConventionModelBuilder>> Ajustes = new()
    {
        [typeof(Usuario)] = builder => builder.EntityType<Usuario>().Ignore(usuario => usuario.Senha),
        [typeof(SistemaCliente)] = builder => builder.EntityType<SistemaCliente>().Ignore(sistema => sistema.Senha)
    };

    public static ODataQueryOptions<TEntidade> Criar<TEntidade>(HttpRequest request) where TEntidade : class
    {
        var modelo = Modelos.GetOrAdd(typeof(TEntidade), _ => CriarModelo<TEntidade>());
        var contexto = new ODataQueryContext(modelo, typeof(TEntidade), new ODataPath());
        return new ODataQueryOptions<TEntidade>(contexto, request);
    }

    private static IEdmModel CriarModelo<TEntidade>() where TEntidade : class
    {
        var builder = new ODataConventionModelBuilder();
        builder.EnableLowerCamelCase();             // mesmos nomes do JSON: $filter=nome eq 'X'
        builder.EntitySet<TEntidade>(typeof(TEntidade).Name);

        if (Ajustes.TryGetValue(typeof(TEntidade), out var ajustar))
            ajustar(builder);

        return builder.GetEdmModel();
    }
}
```

```csharp
namespace {NomeApi}.API.Pesquisa;

// Marca a action de pesquisa para o Swagger documentar $filter, $orderby, $top e $skip.
[AttributeUsage(AttributeTargets.Method)]
public sealed class PesquisaODataAttribute : Attribute;
```

- O `AddOData(o => o.Filter().OrderBy().SetMaxTop(...))` no `Program.cs` registra os serviços que o `ODataQueryOptions` usa e libera `$filter`/`$orderby` no modelo; a validação fina (`MaxTop`, opções permitidas) está na `PaginacaoOData` ([application.md](application.md#pesquisa-odata)).
- Não use `[EnableQuery]` nem devolva `IQueryable` do controller: a contagem, a ordem estável e o mapeamento para o `Response*` ficariam fora do nosso controle.
- Exemplo de chamada: `GET /usuario/pesquisar?$filter=contains(nome,'silva') and status eq 'Ativo'&$orderby=nome&$top=20&$skip=40`.

## Swagger

Só em Development (UI **e** JSON): em produção o documento entrega o mapa completo da API a quem procura brecha.

```csharp
using System.Reflection;
using {NomeApi}.API.Middleware;
using Microsoft.OpenApi;
using Swashbuckle.AspNetCore.Filters;

namespace {NomeApi}.API.Documentation;

public static class SwaggerExtension
{
    public static IServiceCollection AddDocumentacao(this IServiceCollection services)
    {
        services.AddEndpointsApiExplorer();
        services.AddSwaggerExamplesFromAssemblyOf<Program>();
        services.AddSwaggerGen(opcoes =>
        {
            opcoes.SwaggerDoc("v1", new OpenApiInfo { Title = "{NomeApi}", Version = "v1" });

            // XML da API (controllers) e do Communication (DTOs).
            IncluirXml(opcoes, Assembly.GetExecutingAssembly());
            IncluirXml(opcoes, typeof({NomeApi}.Communication.Responses.ResponseErro).Assembly);

            opcoes.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
            {
                Type = SecuritySchemeType.Http,
                Scheme = "bearer",
                BearerFormat = "JWT",
                Description = "JWT de acesso (usuário ou sistema cliente)."
            });

            opcoes.AddSecurityDefinition("AppToken", new OpenApiSecurityScheme
            {
                Type = SecuritySchemeType.ApiKey,
                In = ParameterLocation.Header,
                Name = TokenAplicacaoMiddleware.Cabecalho,
                Description = "Token da aplicação."
            });

            opcoes.AddSecurityRequirement(documento => new OpenApiSecurityRequirement
            {
                [new OpenApiSecuritySchemeReference("Bearer", documento)] = [],
                [new OpenApiSecuritySchemeReference("AppToken", documento)] = []
            });

            opcoes.OperationFilter<PesquisaODataOperationFilter>();
            opcoes.ExampleFilters();
        });

        return services;
    }

    private static void IncluirXml(Swashbuckle.AspNetCore.SwaggerGen.SwaggerGenOptions opcoes, Assembly assembly)
    {
        var caminho = Path.Combine(AppContext.BaseDirectory, $"{assembly.GetName().Name}.xml");
        if (File.Exists(caminho))
            opcoes.IncludeXmlComments(caminho);
    }
}
```

```csharp
using System.Reflection;
using {NomeApi}.API.Pesquisa;
using Microsoft.OpenApi;
using Swashbuckle.AspNetCore.SwaggerGen;

namespace {NomeApi}.API.Documentation;

public sealed class PesquisaODataOperationFilter : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        if (context.MethodInfo.GetCustomAttribute<PesquisaODataAttribute>() is null)
            return;

        operation.Parameters ??= [];
        operation.Parameters.Add(Parametro("$filter", "Filtro OData. Ex.: contains(nome,'silva') and status eq 'Ativo'", JsonSchemaType.String));
        operation.Parameters.Add(Parametro("$orderby", "Ordenação. Ex.: nome desc", JsonSchemaType.String));
        operation.Parameters.Add(Parametro("$top", "Itens por página (máximo 100, padrão 20)", JsonSchemaType.Integer));
        operation.Parameters.Add(Parametro("$skip", "Itens a pular", JsonSchemaType.Integer));
    }

    private static OpenApiParameter Parametro(string nome, string descricao, JsonSchemaType tipo) => new()
    {
        Name = nome,
        In = ParameterLocation.Query,
        Required = false,
        Description = descricao,
        Schema = new OpenApiSchema { Type = tipo }
    };
}
```

O Swashbuckle 10 usa o **Microsoft.OpenApi 2.x**: os tipos estão em `using Microsoft.OpenApi;` (não mais `Microsoft.OpenApi.Models`), `Type` do schema é `JsonSchemaType`, e o requisito de segurança é montado com `OpenApiSecuritySchemeReference` a partir do documento. Código copiado de exemplo do Swashbuckle 6 não compila.

### Exemplos

Com o `Swashbuckle.AspNetCore.Filters`, um `IExamplesProvider<T>` por DTO em `Documentation/Exemplos/`, achado pelo `AddSwaggerExamplesFromAssemblyOf<Program>()`:

```csharp
using {NomeApi}.Communication.Requests;
using Swashbuckle.AspNetCore.Filters;

namespace {NomeApi}.API.Documentation.Exemplos;

public sealed class RequestCadastrarOrganizacaoExemplo : IExamplesProvider<RequestCadastrarOrganizacao>
{
    public RequestCadastrarOrganizacao GetExamples() => new()
    {
        Nome = "Organização Exemplo",
        Descricao = "Organização de demonstração",
        RemetenteEmail = "contato@exemplo.com.br",
        RemetenteNome = "Organização Exemplo"
    };
}
```

### Exemplos sem o Swashbuckle.AspNetCore.Filters

Se o pacote não tiver versão compatível com o Swashbuckle em uso ([versoes-e-pacotes.md](versoes-e-pacotes.md#procedimento-na-hora-de-gerar)), remova-o e use um `ISchemaFilter` com os mesmos exemplos:

```csharp
using System.Text.Json;
using {NomeApi}.Communication.Requests;
using Microsoft.OpenApi;
using Swashbuckle.AspNetCore.SwaggerGen;

namespace {NomeApi}.API.Documentation;

public sealed class ExemplosSchemaFilter : ISchemaFilter
{
    private static readonly Dictionary<Type, object> Exemplos = new()
    {
        [typeof(RequestCadastrarOrganizacao)] = new RequestCadastrarOrganizacao
        {
            Nome = "Organização Exemplo",
            Descricao = "Organização de demonstração"
        }
    };

    public void Apply(IOpenApiSchema schema, SchemaFilterContext context)
    {
        if (schema is OpenApiSchema concreto && Exemplos.TryGetValue(context.Type, out var exemplo))
            concreto.Example = JsonSerializer.SerializeToNode(exemplo, JsonSerializerOptions.Web);
    }
}
```

Registro: `opcoes.SchemaFilter<ExemplosSchemaFilter>()` no lugar de `ExampleFilters()` e sem `AddSwaggerExamplesFromAssemblyOf`.

## Health checks

```csharp
using {NomeApi}.Domain.Services.Email;
using {NomeApi}.Domain.Services.Mensageria;
using {NomeApi}.Exceptions;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace {NomeApi}.API.HealthCheck;

public static class HealthChecksExtension
{
    private const string Pronto = "pronto";

    public static IServiceCollection AddVerificacoesSaude(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddHealthChecks()
            .AddNpgSql(configuration.GetConnectionString("Conexao")!, name: "postgresql", tags: [Pronto])
            // E-mail e mensageria fora do ar deixam a API "Degraded", não "Unhealthy": o orquestrador não deve
            // tirar a instância do balanceador porque o provedor de e-mail caiu — login e cadastros seguem funcionando.
            .AddCheck<EmailHealthCheck>("email", HealthStatus.Degraded, [Pronto])
            .AddCheck<MensageriaHealthCheck>("mensageria", HealthStatus.Degraded, [Pronto]);

        return services;
    }

    public static void MapVerificacoesSaude(this WebApplication app)
    {
        // Vivo: o processo responde. Sem dependências, sem token — é o que o Docker/Kubernetes chama a cada poucos segundos.
        app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });

        // Pronto: banco e serviços externos. Exige o TokenHealthCheck (detalha a infraestrutura).
        app.MapHealthChecks("/health/ready", new HealthCheckOptions
        {
            Predicate = verificacao => verificacao.Tags.Contains(Pronto),
            ResultStatusCodes =
            {
                [HealthStatus.Healthy] = StatusCodes.Status200OK,
                [HealthStatus.Degraded] = StatusCodes.Status200OK,
                [HealthStatus.Unhealthy] = StatusCodes.Status503ServiceUnavailable
            }
        });
    }
}

public sealed class EmailHealthCheck(IEnviarEmailService enviarEmailService) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = default) =>
        await enviarEmailService.EstaDisponivelAsync(cancellationToken)
            ? HealthCheckResult.Healthy(ResourceMessagesException.ENVIAR_EMAIL_DISPONIVEL)
            : new HealthCheckResult(context.Registration.FailureStatus, ResourceMessagesException.ENVIAR_EMAIL_INDISPONIVEL);
}
```

`MensageriaHealthCheck` é igual, com `IPublicarMensagemService` e as chaves `MENSAGERIA_*`. Com a mensageria desabilitada por configuração, a implementação fake responde disponível.

## Serilog

- Configuração **só** por `ReadFrom.Configuration` (seção `Serilog` do appsettings, modelo em [inicializacao-e-configuracao.md](inicializacao-e-configuracao.md#appsettings)): nível e destino mudam por ambiente sem recompilar.
- Logger de bootstrap no início do `Program.cs`: erro de configuração no startup (Options inválidas, banco fora) aparece no console em vez de sumir.
- Log estruturado com propriedades (`{Caminho}`), nunca interpolação (`$"..."`): a interpolação perde os campos para busca e gera uma mensagem diferente por valor.
- Nunca logar senha, token, corpo de requisição de login ou `ConnectionString`.

## Checklist da API

- [ ] Pipeline na ordem da tabela; sem `UseAuthentication`/`UseAuthorization`.
- [ ] Controllers `sealed`, rota explícita minúscula, use case por `[FromServices]`, `ProducesResponseType` de todos os status, `CancellationToken`.
- [ ] `TratadorExcecoes` loga o 500 com stack trace e não vaza detalhe; `InvalidModelStateResponseFactory` devolve `ResponseErro`.
- [ ] Swagger só em Development; esquemas Bearer e AppToken; `[PesquisaOData]` nas pesquisas.
- [ ] `ConsumesAttribute("application/json")` como filtro global no `AddControllers` (senão o `swagger.json` dá 500 por causa do XML do OData).
- [ ] `ConsultaOData` com cache só do EDM e campos sensíveis fora do modelo.
- [ ] `/health/live` sem dependência e sem token; `/health/ready` com token; e-mail e mensageria como `Degraded`.
- [ ] `public partial class Program;` no fim do `Program.cs`.

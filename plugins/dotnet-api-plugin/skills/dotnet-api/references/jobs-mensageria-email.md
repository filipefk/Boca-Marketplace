# Jobs, mensageria e e-mail

## Jobs (Hangfire)

Os jobs ficam na API (`BackgroundServices/`), com armazenamento no mesmo PostgreSQL (schema `hangfire`). O Domain só conhece `IGerenciadorJobs` ([dominio.md](dominio.md#serviços)).

### Catálogo: a fonte única

```csharp
using Hangfire.Common;
using Hangfire.Server;

namespace {NomeApi}.API.BackgroundServices;

public interface IJob
{
    // PerformContext e CancellationToken são preenchidos pelo Hangfire na execução.
    Task Executar(PerformContext? contexto, CancellationToken cancellationToken);
}

public sealed record DefinicaoJob(string Id, string Descricao, string Cron, Func<Job> CriarJob)
{
    public static DefinicaoJob Criar<TJob>(string id, string descricao, string cron) where TJob : IJob =>
        new(id, descricao, cron, () => Job.FromExpression<TJob>(job => job.Executar(null, CancellationToken.None)));
}

public static class CatalogoJobs
{
    // Cron no horário de Brasília. Sem fuso explícito o Hangfire usa UTC e "0 3 * * *" roda à meia-noite.
    // No container, o fuso vem do pacote tzdata (presente na imagem aspnet padrão; ausente na chiseled e na Alpine).
    public static readonly TimeZoneInfo FusoHorario = TimeZoneInfo.FindSystemTimeZoneById("America/Sao_Paulo");

    public static readonly IReadOnlyList<DefinicaoJob> Jobs =
    [
        DefinicaoJob.Criar<EnvioEmailAtivacaoJob>("email-ativacao", "Envia os e-mails de ativação pendentes", "*/2 * * * *"),
        DefinicaoJob.Criar<EnvioEmailNovaSenhaJob>("email-nova-senha", "Envia os e-mails de nova senha pendentes", "* * * * *"),
        DefinicaoJob.Criar<LimpezaAuditoriaJob>("limpeza-auditoria", "Apaga a auditoria de segurança antiga", "0 3 * * *"),
        DefinicaoJob.Criar<LimpezaLogsJob>("limpeza-logs", "Apaga arquivos de log antigos", "15 3 * * *"),
        DefinicaoJob.Criar<LimpezaTokensJob>("limpeza-tokens", "Apaga refresh tokens vencidos ou revogados", "30 3 * * *")
    ];

    public static DefinicaoJob? Pegar(string id) => Jobs.FirstOrDefault(job => job.Id == id);
}
```

Por que um catálogo: o id, o cron e a descrição ficavam espalhados entre o agendamento no startup, o controller de jobs e a documentação, e divergiam (o controller listava um job que já não era agendado). Job novo = uma linha aqui + a classe.

### Registro e agendamento

```csharp
using Hangfire;
using Hangfire.Console;
using Hangfire.PostgreSql;
using {NomeApi}.Domain.Services.Jobs;

namespace {NomeApi}.API.BackgroundServices;

public static class HangfireExtension
{
    public static IServiceCollection AddJobs(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<EnvioEmailAtivacaoJob>();
        services.AddScoped<EnvioEmailNovaSenhaJob>();
        services.AddScoped<LimpezaAuditoriaJob>();
        services.AddScoped<LimpezaLogsJob>();
        services.AddScoped<LimpezaTokensJob>();

        // Desligado nos testes de integração e em instâncias que só atendem HTTP.
        if (!configuration.GetValue("Configuracoes:Jobs:Habilitado", true))
        {
            services.AddSingleton<IGerenciadorJobs, GerenciadorJobsDesabilitado>();
            return services;
        }

        services.AddHangfire(config => config
            .SetDataCompatibilityLevel(CompatibilityLevel.Version_180)
            .UseSimpleAssemblyNameTypeSerializer()
            .UseRecommendedSerializerSettings()
            .UsePostgreSqlStorage(
                opcoes => opcoes.UseNpgsqlConnection(configuration.GetConnectionString("Conexao")),
                new PostgreSqlStorageOptions { SchemaName = "hangfire", PrepareSchemaIfNecessary = true })
            .UseConsole());

        services.AddHangfireServer(opcoes => opcoes.WorkerCount = Math.Min(Environment.ProcessorCount, 4));
        services.AddSingleton<IGerenciadorJobs, GerenciadorJobsHangfire>();
        return services;
    }

    // Com os jobs desabilitados não há o que agendar (e não há storage do Hangfire).
    public static void AgendarJobs(this WebApplication app)
    {
        if (app.Services.GetRequiredService<IGerenciadorJobs>() is GerenciadorJobsHangfire gerenciador)
            gerenciador.SincronizarCatalogo();
    }
}
```

### Gerenciador

```csharp
using Hangfire;
using Hangfire.States;
using Hangfire.Storage;
using {NomeApi}.Domain.Dtos;
using {NomeApi}.Domain.Services.Jobs;

namespace {NomeApi}.API.BackgroundServices;

public sealed class GerenciadorJobsHangfire(IRecurringJobManager recurringJobManager, IBackgroundJobClient backgroundJobClient, JobStorage storage)
    : IGerenciadorJobs
{
    // O Hangfire não tem "pausar" job recorrente: desativar é remover o agendamento. A lista dos desativados fica
    // no próprio storage; sem isso, o próximo deploy reagendava tudo e o job desativado voltava a rodar.
    private const string ChaveDesativados = "catalogo-jobs:desativados";

    public void SincronizarCatalogo()
    {
        var desativados = Desativados();
        foreach (var definicao in CatalogoJobs.Jobs)
        {
            if (desativados.Contains(definicao.Id))
                recurringJobManager.RemoveIfExists(definicao.Id);
            else
                Agendar(definicao);
        }
    }

    public IList<InfoJob> Listar()
    {
        using var conexao = storage.GetConnection();
        var agendados = conexao.GetRecurringJobs().ToDictionary(job => job.Id);
        var desativados = Desativados();

        return CatalogoJobs.Jobs.Select(definicao =>
        {
            agendados.TryGetValue(definicao.Id, out var agendado);
            return new InfoJob(
                definicao.Id,
                definicao.Descricao,
                definicao.Cron,
                CatalogoJobs.FusoHorario.Id,
                !desativados.Contains(definicao.Id),
                agendado?.LastExecution,
                agendado?.LastJobState,
                agendado?.NextExecution);
        }).ToList();
    }

    public bool Existe(string id) => CatalogoJobs.Pegar(id) is not null;

    public void Ativar(string id)
    {
        AlterarDesativados(id, desativar: false);
        Agendar(CatalogoJobs.Pegar(id)!);
    }

    public void Desativar(string id)
    {
        AlterarDesativados(id, desativar: true);
        recurringJobManager.RemoveIfExists(id);
    }

    // Enfileira pelo catálogo (não por TriggerJob): funciona também com o job desativado.
    public string Executar(string id) => backgroundJobClient.Create(CatalogoJobs.Pegar(id)!.CriarJob(), new EnqueuedState());

    private void Agendar(DefinicaoJob definicao) =>
        recurringJobManager.AddOrUpdate(definicao.Id, definicao.CriarJob(), definicao.Cron,
            new RecurringJobOptions { TimeZone = CatalogoJobs.FusoHorario });

    // Hash id -> "true"/"false". Gravar "false" ao reativar (em vez de remover a chave) usa só a API básica do storage.
    private HashSet<string> Desativados()
    {
        using var conexao = storage.GetConnection();
        var entradas = conexao.GetAllEntriesFromHash(ChaveDesativados) ?? new Dictionary<string, string>();
        return entradas.Where(entrada => entrada.Value == "true").Select(entrada => entrada.Key).ToHashSet();
    }

    private void AlterarDesativados(string id, bool desativar)
    {
        using var conexao = storage.GetConnection();
        conexao.SetRangeInHash(ChaveDesativados, [new KeyValuePair<string, string>(id, desativar ? "true" : "false")]);
    }
}
```

```csharp
// Usado quando Configuracoes:Jobs:Habilitado = false. O JobController continua respondendo, sem quebrar o front.
public sealed class GerenciadorJobsDesabilitado : IGerenciadorJobs
{
    public IList<InfoJob> Listar() =>
        CatalogoJobs.Jobs.Select(d => new InfoJob(d.Id, d.Descricao, d.Cron, CatalogoJobs.FusoHorario.Id, false, null, "Jobs desabilitados", null)).ToList();

    public bool Existe(string id) => CatalogoJobs.Pegar(id) is not null;
    public void Ativar(string id) { }
    public void Desativar(string id) { }
    public string Executar(string id) => string.Empty;
}
```

### Classe de job

```csharp
using Hangfire;
using Hangfire.Console;
using Hangfire.Server;
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Domain.Repositories;
using Microsoft.Extensions.Options;

namespace {NomeApi}.API.BackgroundServices;

// DisableConcurrentExecution: com duas instâncias da API, o mesmo job não roda em paralelo.
// AutomaticRetry(0): a repetição de jobs recorrentes é a próxima execução; retentativa automática do Hangfire
// somada à próxima execução multiplicava as chamadas ao banco num dia ruim.
[DisableConcurrentExecution(timeoutInSeconds: 600)]
[AutomaticRetry(Attempts = 0)]
public sealed class LimpezaAuditoriaJob(IAuditoriaSegurancaRepository auditoriaRepository, IOptions<LimpezaOptions> opcoes) : IJob
{
    public async Task Executar(PerformContext? contexto, CancellationToken cancellationToken)
    {
        var limiteUtc = DateTime.UtcNow.AddDays(-opcoes.Value.AuditoriaSegurancaDias);
        var apagados = await auditoriaRepository.ApagarAnterioresA(limiteUtc, cancellationToken);
        contexto?.WriteLine($"Registros de auditoria apagados: {apagados} (anteriores a {limiteUtc:O})");
    }
}
```

- Os jobs usam **as mesmas interfaces de repositório** dos use cases; o Hangfire cria um escopo de DI por execução.
- `contexto?.WriteLine` (Hangfire.Console) aparece no dashboard; logs importantes vão também para o `ILogger`.
- `LimpezaTokensJob`: `refreshTokenRepository.ApagarVencidosAntesDe(DateTime.UtcNow.AddDays(-TokensDias))` (vencidos ou revogados antes do limite).
- `LimpezaLogsJob`: apaga da pasta de logs os arquivos com `LastWriteTimeUtc` anterior a `ArquivosLogDias`. O `retainedFileCountLimit` do Serilog conta arquivos, não dias, e não pega arquivos de outra configuração.

### Jobs com tenant

Job não tem requisição, então não tem tenant: consultas a entidades `IEntidadeDaOrganizacao` voltam **vazias** (o filtro é fechado por padrão). Job de negócio percorre as organizações, **um escopo por organização**:

```csharp
public async Task Executar(PerformContext? contexto, CancellationToken cancellationToken)
{
    var idsOrganizacoes = await executorConsulta.ListarAsync(organizacaoRepository.AsQueryable().Select(o => o.Id), cancellationToken);

    foreach (var idOrganizacao in idsOrganizacoes)
    {
        await using var escopo = scopeFactory.CreateAsyncScope();
        escopo.ServiceProvider.GetRequiredService<ITenantAtual>().Definir(idOrganizacao);
        var servico = escopo.ServiceProvider.GetRequiredService<IProcessamentoDaOrganizacao>();
        await servico.ProcessarAsync(cancellationToken);
    }
}
```

Escopo por organização porque o `TenantAtual` é scoped e não troca de organização ([infraestrutura.md](infraestrutura.md#tenant-e-usuário-logado)); reaproveitar o escopo misturaria o change tracker de duas organizações.

### Outbox de e-mail

```csharp
[DisableConcurrentExecution(timeoutInSeconds: 600)]
[AutomaticRetry(Attempts = 0)]
public sealed partial class EnvioEmailAtivacaoJob(
    ITokenAtivacaoRepository tokenAtivacaoRepository,
    IEnviarEmailService enviarEmailService,
    IUnitOfWork unitOfWork,
    IOptions<TokensFluxoOptions> tokensFluxo,
    IOptions<FrontOptions> front,
    ILogger<EnvioEmailAtivacaoJob> logger) : IJob
{
    public async Task Executar(PerformContext? contexto, CancellationToken cancellationToken)
    {
        var criadosApos = DateTime.UtcNow.AddHours(-tokensFluxo.Value.TokenAtivacaoHoras);   // token vencido não é enviado
        var pendentes = await tokenAtivacaoRepository.PegarPendentesDeEnvio(criadosApos, tokensFluxo.Value.MaximoTentativasEnvioEmail, cancellationToken);

        foreach (var token in pendentes)
        {
            var usuario = token.Usuario;
            var organizacao = usuario.Organizacao;

            var mensagem = new MensagemEmail
            {
                RemetenteEmail = organizacao.RemetenteEmail,
                RemetenteNome = organizacao.RemetenteNome,
                DestinatarioEmail = usuario.Email,
                DestinatarioNome = usuario.Nome,
                Assunto = $"Ative seu acesso ao {front.Value.NomeSistema}",
                Modelo = organizacao.ModeloEmailAtivacao,
                Texto = organizacao.ModeloEmailAtivacao is null ? MontarTexto(usuario.Nome, token.Valor) : null,
                Variaveis = new() { ["nome"] = usuario.Nome, ["link"] = Link(token.Valor), ["sistema"] = front.Value.NomeSistema }
            };

            token.TentativasEnvioEmail++;
            token.UltimaTentativaEnvioEmailUtc = DateTime.UtcNow;

            var resposta = await enviarEmailService.EnviarEmailAsync(mensagem, cancellationToken);
            token.EmailEnviado = resposta.Enviado;
            token.ErroEnvioEmail = resposta.Enviado ? null : resposta.Mensagem;

            // Commit por item: se o job cair no meio, os já enviados estão marcados e não são reenviados.
            await unitOfWork.CommitAsync(cancellationToken);

            if (!resposta.Enviado)
                LogFalhaEnvio(logger, usuario.Id, resposta.Mensagem);
        }

        contexto?.WriteLine($"E-mails de ativação processados: {pendentes.Count}");
    }

    // Token no fragmento (#): não vai ao servidor do front, não fica em log nem no Referer.
    private string Link(string token) => $"{front.Value.Url.TrimEnd('/')}/ativacao#token={Uri.EscapeDataString(token)}";

    private string MontarTexto(string nome, string token) =>
        $"Olá, {nome}.\n\nPara ativar seu acesso ao {front.Value.NomeSistema}, defina sua senha em:\n{Link(token)}\n\n" +
        $"O link vale por {tokensFluxo.Value.TokenAtivacaoHoras} horas.";

    [LoggerMessage(Level = LogLevel.Warning, Message = "Falha no e-mail de ativação do usuário {IdUsuario}: {Erro}")]
    private static partial void LogFalhaEnvio(ILogger logger, Guid idUsuario, string erro);
}
```

Por que outbox e não enviar no use case:
- **O cadastro não depende do provedor de e-mail.** Enviando no use case, o provedor fora do ar fazia o cadastro falhar — ou, pior, o usuário era gravado e o e-mail se perdia sem registro.
- **Há rastro e repetição:** `TentativasEnvioEmail`, `UltimaTentativaEnvioEmailUtc` e `ErroEnvioEmail` mostram o que aconteceu; o job tenta de novo até `MaximoTentativasEnvioEmail`.
- `PegarPendentesDeEnvio` traz `EmailEnviado = false`, `TentativasEnvioEmail < maximo`, `BaseExpiracaoUtc > criadosApos`, com `Usuario.Organizacao` carregado e **com tracking** (o job altera o token).

`EnvioEmailNovaSenhaJob` é igual, com `TokenNovaSenha`, `ModeloEmailNovaSenha`, link `/nova-senha#token=` e `TokenNovaSenhaHoras`.

### JobController

```csharp
/// <summary>Administração dos jobs agendados.</summary>
[ApiController]
[Route("job")]
[Produces("application/json")]
[UsuarioAdministrador]
public sealed class JobController : ControllerBase
{
    /// <summary>Lista os jobs do catálogo com a situação de cada um.</summary>
    [HttpGet]
    [ProducesResponseType<IList<ResponseJob>>(StatusCodes.Status200OK)]
    public IActionResult Listar([FromServices] IListarJobsUseCase useCase) => Ok(useCase.Execute());

    /// <summary>Ativa ou desativa o agendamento de um job.</summary>
    [HttpPut("{id}/situacao")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status404NotFound)]
    public IActionResult AlterarSituacao([FromServices] IAlterarSituacaoJobUseCase useCase, [FromRoute] string id, [FromBody] RequestAlterarSituacaoJob request)
    {
        useCase.Execute(id, request);
        return NoContent();
    }

    /// <summary>Enfileira a execução imediata de um job, mesmo desativado.</summary>
    [HttpPost("{id}/executar")]
    [ProducesResponseType<ResponseExecucaoJob>(StatusCodes.Status202Accepted)]
    [ProducesResponseType<ResponseErro>(StatusCodes.Status404NotFound)]
    public IActionResult Executar([FromServices] IExecutarJobUseCase useCase, [FromRoute] string id) =>
        Accepted(useCase.Execute(id));
}
```

Os use cases (`Application/UseCases/Job/...`) só validam (`JOB_NAO_ENCONTRADO`, `ATIVO_VAZIO`) e chamam o `IGerenciadorJobs`; são síncronos porque a API do Hangfire é.

### Dashboard `/jobs`

```csharp
using System.Security.Cryptography;
using System.Text;
using Hangfire.Dashboard;

namespace {NomeApi}.API.BackgroundServices;

public sealed class DashboardBasicAuthFilter(string usuario, string senha) : IDashboardAsyncAuthorizationFilter
{
    public Task<bool> AuthorizeAsync(DashboardContext context)
    {
        var httpContext = context.GetHttpContext();
        var cabecalho = httpContext.Request.Headers.Authorization.ToString();

        if (cabecalho.StartsWith("Basic ", StringComparison.OrdinalIgnoreCase)
            && Credenciais(cabecalho["Basic ".Length..].Trim()) is { } credenciais
            && CryptographicOperations.FixedTimeEquals(
                SHA256.HashData(Encoding.UTF8.GetBytes(credenciais)),
                SHA256.HashData(Encoding.UTF8.GetBytes($"{usuario}:{senha}"))))
            return Task.FromResult(true);

        httpContext.Response.Headers.WWWAuthenticate = "Basic realm=\"jobs\"";
        return Task.FromResult(false);
    }

    private static string? Credenciais(string base64)
    {
        var bytes = new byte[base64.Length];
        return Convert.TryFromBase64String(base64, bytes, out var lidos) ? Encoding.UTF8.GetString(bytes, 0, lidos) : null;
    }
}

public static class DashboardJobsExtension
{
    public static void UseDashboardJobs(this WebApplication app)
    {
        var usuario = app.Configuration["Configuracoes:Jobs:Dashboard:Usuario"];
        var senha = app.Configuration["Configuracoes:Jobs:Dashboard:Senha"];

        // Sem credenciais configuradas (ou jobs desligados), não há dashboard. Nunca um dashboard aberto.
        if (!app.Configuration.GetValue("Configuracoes:Jobs:Habilitado", true)
            || string.IsNullOrWhiteSpace(usuario) || string.IsNullOrWhiteSpace(senha))
            return;

        app.UseHangfireDashboard("/jobs", new DashboardOptions
        {
            AsyncAuthorization = [new DashboardBasicAuthFilter(usuario, senha)],
            DisplayStorageConnectionString = false,
            DashboardTitle = "{NomeApi} - Jobs"
        });
    }
}
```

O dashboard padrão do Hangfire só permite acesso local; atrás de proxy "local" é o próprio proxy — o dashboard ficava aberto para a internet. Basic auth só sobre HTTPS.

## E-mail

O provedor é escolhido por **configuração** (`EmailOptions.Provedor`: `Fake` | `MailerSend`), nunca por `#if DEBUG`: com diretiva de compilação o build de homologação mandava e-mail de verdade para clientes, e o fake não era testável em Release.

Dê à classe o **nome do provedor real** (`EnviarEmailMailerSendService`). Uma classe-base chamada "SendGrid" que na verdade chamava a API do MailerSend fez gente configurar a chave do provedor errado.

```csharp
using System.Net.Http.Json;
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Domain.Services.Email;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace {NomeApi}.Infrastructure.Services.Email;

public sealed partial class EnviarEmailMailerSendService(HttpClient httpClient, IOptions<EmailOptions> opcoes, ILogger<EnviarEmailMailerSendService> logger)
    : IEnviarEmailService
{
    public async Task<RespostaEnvioEmail> EnviarEmailAsync(MensagemEmail mensagem, CancellationToken cancellationToken)
    {
        var configuracao = opcoes.Value;
        var corpo = new Dictionary<string, object?>
        {
            ["from"] = new { email = mensagem.RemetenteEmail ?? configuracao.RemetenteEmailPadrao, name = mensagem.RemetenteNome ?? configuracao.RemetenteNomePadrao },
            ["to"] = new[] { new { email = mensagem.DestinatarioEmail, name = mensagem.DestinatarioNome } },
            ["subject"] = mensagem.Assunto
        };

        if (mensagem.Modelo is not null)
        {
            corpo["template_id"] = mensagem.Modelo;
            corpo["personalization"] = new[] { new { email = mensagem.DestinatarioEmail, data = mensagem.Variaveis } };
        }
        else
        {
            corpo["text"] = mensagem.Texto;
        }

        try
        {
            using var resposta = await httpClient.PostAsJsonAsync(configuracao.UrlApi, corpo, cancellationToken);
            if (resposta.IsSuccessStatusCode)
                return new RespostaEnvioEmail { Enviado = true, Mensagem = "Enviado" };

            var detalhe = await resposta.Content.ReadAsStringAsync(cancellationToken);
            return new RespostaEnvioEmail { Enviado = false, Mensagem = $"{(int)resposta.StatusCode}: {detalhe}" };
        }
        catch (HttpRequestException ex)
        {
            LogFalhaComunicacao(logger, ex);
            return new RespostaEnvioEmail { Enviado = false, Mensagem = ex.Message };
        }
    }

    public async Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken)
    {
        try
        {
            using var resposta = await httpClient.GetAsync(opcoes.Value.UrlApiQuota, cancellationToken);
            return resposta.IsSuccessStatusCode;
        }
        catch (HttpRequestException)
        {
            return false;
        }
    }

    [LoggerMessage(Level = LogLevel.Error, Message = "Falha de comunicação com o MailerSend")]
    private static partial void LogFalhaComunicacao(ILogger logger, Exception ex);
}
```

```csharp
// Provedor "Fake": registra no log e responde enviado. Para desenvolvimento e testes.
public sealed partial class EnviarEmailFakeService(ILogger<EnviarEmailFakeService> logger) : IEnviarEmailService
{
    public Task<RespostaEnvioEmail> EnviarEmailAsync(MensagemEmail mensagem, CancellationToken cancellationToken)
    {
        LogEmailFake(logger, mensagem.DestinatarioEmail, mensagem.Assunto, mensagem.Variaveis);
        return Task.FromResult(new RespostaEnvioEmail { Enviado = true, Mensagem = "Enviado (fake)" });
    }

    public Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken) => Task.FromResult(true);

    [LoggerMessage(Level = LogLevel.Information, Message = "E-mail (fake) para {Destinatario}: {Assunto} {Variaveis}")]
    private static partial void LogEmailFake(ILogger logger, string destinatario, string assunto, Dictionary<string, string> variaveis);
}
```

```csharp
public static IServiceCollection AddEmail(this IServiceCollection services)
{
    services.AddHttpClient<EnviarEmailMailerSendService>((provedor, httpClient) =>
        {
            var opcoes = provedor.GetRequiredService<IOptions<EmailOptions>>().Value;
            httpClient.DefaultRequestHeaders.Authorization = new("Bearer", opcoes.Token);
        })
        // Retentativa só em GET: repetir um POST de envio que deu timeout manda o e-mail duas vezes.
        .AddStandardResilienceHandler(opcoes => opcoes.Retry.DisableForUnsafeHttpMethods());

    services.AddScoped<EnviarEmailFakeService>();
    services.AddScoped<IEnviarEmailService>(provedor =>
        provedor.GetRequiredService<IOptions<EmailOptions>>().Value.Provedor == "MailerSend"
            ? provedor.GetRequiredService<EnviarEmailMailerSendService>()
            : provedor.GetRequiredService<EnviarEmailFakeService>());

    return services;
}
```

- `AddHttpClient` (via `IHttpClientFactory`) e nunca `new HttpClient()` por chamada: cada instância abre conexões novas e esgota as portas do servidor sob carga.
- `AddStandardResilienceHandler`: timeout, retentativa com backoff e circuit breaker prontos — com a retentativa desligada para métodos não idempotentes.
- O fake **registra o link com o token no log**: só para Development/testes. Em produção a validação de `EmailOptions` pode exigir `MailerSend` fora de Development, se o time quiser essa trava.

### Variante só fake (sem e-mail real)

Quando o usuário escolhe "só fake" no `nova`, não gere nada do MailerSend:

- `AddEmail` registra só `services.AddScoped<IEnviarEmailService, EnviarEmailFakeService>();` (sem `AddHttpClient`, sem fábrica por provedor).
- `EmailOptions` só com `Provedor`, `RemetenteEmailPadrao` e `RemetenteNomePadrao`; validação `Provedor == "Fake"` ([infraestrutura.md](infraestrutura.md#injeção-de-dependência)). Sem `Token`, `UrlApi` e `UrlApiQuota` no appsettings.
- Remova `Microsoft.Extensions.Http.Resilience` do `Directory.Packages.props` e do csproj da Infrastructure: o pacote só existe para o `AddStandardResilienceHandler` do MailerSend.
- O health check de e-mail continua (responde saudável com o fake); o README e o CLAUDE.md da API registram que, para enviar de verdade, basta acrescentar o provedor e liberá-lo na validação.

## Mensageria (RabbitMQ 7)

```csharp
using System.Text.Json;
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Domain.Services.Mensageria;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using RabbitMQ.Client;
using RabbitMQ.Client.Exceptions;

namespace {NomeApi}.Infrastructure.Services.Mensageria;

// Singleton: conexão AMQP é cara e feita para durar. O canal do RabbitMQ.Client não é thread-safe para
// publicações concorrentes, por isso o SemaphoreSlim. Conexão preguiçosa: a API sobe com o RabbitMQ fora do ar
// (degradação graciosa) e reconecta na próxima publicação.
public sealed partial class PublicarMensagemRabbitMqService(IOptions<RabbitMqOptions> opcoes, ILogger<PublicarMensagemRabbitMqService> logger)
    : IPublicarMensagemService, IAsyncDisposable
{
    private readonly SemaphoreSlim _trava = new(1, 1);
    private readonly HashSet<string> _filasDeclaradas = [];
    private IConnection? _conexao;
    private IChannel? _canal;

    public async Task PublicarAsync<T>(T mensagem, string? nomeFila = null, CancellationToken cancellationToken = default) where T : class
    {
        var fila = nomeFila ?? opcoes.Value.NomeFila;
        var corpo = JsonSerializer.SerializeToUtf8Bytes(mensagem);

        await _trava.WaitAsync(cancellationToken);
        try
        {
            var canal = await GarantirCanal(cancellationToken);

            if (_filasDeclaradas.Add(fila))
                await canal.QueueDeclareAsync(fila, durable: true, exclusive: false, autoDelete: false, cancellationToken: cancellationToken);

            var propriedades = new BasicProperties
            {
                Persistent = true,
                ContentType = "application/json",
                MessageId = Guid.CreateVersion7().ToString()
            };

            await canal.BasicPublishAsync(string.Empty, fila, mandatory: false, propriedades, corpo, cancellationToken);
        }
        catch (Exception ex) when (ex is BrokerUnreachableException or AlreadyClosedException or OperationInterruptedException)
        {
            LogFalhaPublicar(logger, ex, fila);
            await Descartar();     // força reconexão na próxima tentativa
            throw;
        }
        finally
        {
            _trava.Release();
        }
    }

    public async Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken = default)
    {
        await _trava.WaitAsync(cancellationToken);
        try
        {
            return (await GarantirCanal(cancellationToken)).IsOpen;
        }
        catch (BrokerUnreachableException)
        {
            return false;
        }
        finally
        {
            _trava.Release();
        }
    }

    private async Task<IChannel> GarantirCanal(CancellationToken cancellationToken)
    {
        if (_canal is { IsOpen: true })
            return _canal;

        await Descartar();
        var configuracao = opcoes.Value;
        var fabrica = new ConnectionFactory
        {
            HostName = configuracao.Host,
            Port = configuracao.Porta,
            UserName = configuracao.Usuario,
            Password = configuracao.Senha,
            AutomaticRecoveryEnabled = true
        };

        _conexao = await fabrica.CreateConnectionAsync(cancellationToken);
        _canal = await _conexao.CreateChannelAsync(cancellationToken: cancellationToken);
        _filasDeclaradas.Clear();
        return _canal;
    }

    private async Task Descartar()
    {
        if (_canal is not null) await _canal.DisposeAsync();
        if (_conexao is not null) await _conexao.DisposeAsync();
        _canal = null;
        _conexao = null;
    }

    public async ValueTask DisposeAsync()
    {
        await Descartar();
        _trava.Dispose();
    }

    [LoggerMessage(Level = LogLevel.Error, Message = "Falha ao publicar na fila {Fila}")]
    private static partial void LogFalhaPublicar(ILogger logger, Exception ex, string fila);
}
```

```csharp
// RabbitMQ desabilitado por configuração: publicação vira log de depuração.
public sealed partial class PublicarMensagemDesabilitadaService(ILogger<PublicarMensagemDesabilitadaService> logger) : IPublicarMensagemService
{
    public Task PublicarAsync<T>(T mensagem, string? nomeFila = null, CancellationToken cancellationToken = default) where T : class
    {
        LogMensagemDescartada(logger, typeof(T).Name);
        return Task.CompletedTask;
    }

    public Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken = default) => Task.FromResult(true);

    [LoggerMessage(Level = LogLevel.Debug, Message = "Mensageria desabilitada; mensagem {Tipo} descartada")]
    private static partial void LogMensagemDescartada(ILogger logger, string tipo);
}

public static IServiceCollection AddMensageria(this IServiceCollection services)
{
    services.AddSingleton<PublicarMensagemRabbitMqService>();
    services.AddSingleton<PublicarMensagemDesabilitadaService>();
    services.AddSingleton<IPublicarMensagemService>(provedor =>
        provedor.GetRequiredService<IOptions<RabbitMqOptions>>().Value.Habilitado
            ? provedor.GetRequiredService<PublicarMensagemRabbitMqService>()
            : provedor.GetRequiredService<PublicarMensagemDesabilitadaService>());
    return services;
}
```

- **API assíncrona do RabbitMQ.Client 7** (`CreateConnectionAsync`, `CreateChannelAsync`, `BasicPublishAsync`); a 6.x síncrona (`IModel`, `CreateModel`) não existe mais.
- **Sem `BasicQos` no publicador**: QoS (prefetch) é configuração de **consumidor**; no publicador não faz nada e engana quem lê.
- Fila `durable` + mensagem `Persistent`: sobrevivem a reinício do broker.
- Publicação **não** tem retentativa automática (Polly): repetir após timeout pode duplicar a mensagem. Quem precisa de garantia grava num outbox, como o e-mail.
- Consumidor, se houver, é um `BackgroundService` separado com o próprio canal, `BasicQosAsync(0, prefetch, false)` e ack manual depois de processar.

## Armazenamento de arquivos

`ArmazenadorDeArquivoLocalService` (Infrastructure) grava em `ArmazenamentoArquivosOptions.Pasta` com **nome gerado** (`Guid.CreateVersion7()` + extensão permitida), nunca com o nome enviado pelo cliente: `../../appsettings.json` como nome de arquivo sobrescreveria arquivos do servidor (path traversal). O nome original fica no banco, só para exibir. Confira `TamanhoMaximoBytes` antes de gravar e `EstaDisponivel()` testa se a pasta existe e aceita escrita. Registro: `services.AddSingleton<IArmazenadorDeArquivoService, ArmazenadorDeArquivoLocalService>()` em `AddArmazenamentoArquivos()`.

## Checklist

- [ ] Todo job está no `CatalogoJobs`, com fuso `America/Sao_Paulo`, `[DisableConcurrentExecution]` e `[AutomaticRetry(Attempts = 0)]`.
- [ ] Desativação persistida no storage; `GerenciadorJobsDesabilitado` quando `Configuracoes:Jobs:Habilitado = false`.
- [ ] Job de negócio define o tenant num escopo por organização.
- [ ] Dashboard `/jobs` só com usuário e senha configurados.
- [ ] E-mail por outbox, commit por item; provedor por configuração; classe com o nome do provedor real.
- [ ] `IHttpClientFactory` + `AddStandardResilienceHandler` sem retentativa em POST.
- [ ] RabbitMQ singleton, API async da v7, `SemaphoreSlim`, conexão preguiçosa, sem `BasicQos` no publicador.
- [ ] Arquivo gravado com nome gerado, nunca o do cliente.

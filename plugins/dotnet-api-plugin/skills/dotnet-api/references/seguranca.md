# Segurança

Três camadas, nesta ordem, em toda requisição:

1. **Token de aplicação** (`x-app-token`) — middleware; identifica o front/sistema autorizado a falar com a API.
2. **JWT Bearer** — validado pelo `JwtBearer` do ASP.NET Core, em dois esquemas: usuário e sistema cliente.
3. **Status e permissões no banco** — o filtro do atributo carrega o usuário a cada requisição e confere se está apto e se tem a permissão.

A terceira camada é o que faz suspender um usuário ou tirar uma permissão valer **na hora**, sem esperar o JWT expirar. Por isso o JWT não carrega permissões nem perfis: só o `sub`.

## Token de aplicação

```csharp
using System.Security.Cryptography;
using System.Text;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Exceptions;
using Microsoft.Extensions.Options;

namespace {NomeApi}.API.Middleware;

public sealed class TokenAplicacaoMiddleware(RequestDelegate next, IOptionsMonitor<TokensAplicacaoOptions> opcoes, IHostEnvironment ambiente)
{
    public const string Cabecalho = "x-app-token";

    public async Task InvokeAsync(HttpContext context)
    {
        var caminho = context.Request.Path;

        // /health/live: o orquestrador (Docker, Kubernetes) não envia cabeçalho. /jobs: dashboard com autenticação própria.
        if (caminho.StartsWithSegments("/health/live")
            || caminho.StartsWithSegments("/jobs")
            || (ambiente.IsDevelopment() && caminho.StartsWithSegments("/swagger")))
        {
            await next(context);
            return;
        }

        var configuracao = opcoes.CurrentValue;
        string[] permitidos = caminho.StartsWithSegments("/health") ? [configuracao.TokenHealthCheck] : configuracao.TokensPermitidos;

        var recebido = context.Request.Headers[Cabecalho].ToString();
        if (string.IsNullOrWhiteSpace(recebido))
        {
            await Negar(context, ResourceMessagesException.TOKEN_APLICACAO_AUSENTE);
            return;
        }

        if (!TokenPermitido(recebido, permitidos))
        {
            await Negar(context, ResourceMessagesException.TOKEN_APLICACAO_INVALIDO);
            return;
        }

        await next(context);
    }

    // Hash dos dois lados + FixedTimeEquals: tempo constante e independente do tamanho. Com "==" a resposta
    // demora mais quanto mais caracteres iniciais batem, e o token pode ser descoberto por medição de tempo.
    private static bool TokenPermitido(string recebido, string[] permitidos)
    {
        var hashRecebido = SHA256.HashData(Encoding.UTF8.GetBytes(recebido));
        var valido = false;

        foreach (var permitido in permitidos.Where(p => !string.IsNullOrEmpty(p)))
            valido |= CryptographicOperations.FixedTimeEquals(hashRecebido, SHA256.HashData(Encoding.UTF8.GetBytes(permitido)));

        return valido;
    }

    private static async Task Negar(HttpContext context, string mensagem)
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsJsonAsync(new ResponseErro(mensagem));
    }
}
```

- `IOptionsMonitor`: trocar ou acrescentar um token na configuração vale sem reiniciar (rotação sem downtime: os dois tokens ficam válidos durante a troca).
- O middleware vem **depois do `UseCors`**: o preflight `OPTIONS` do navegador não leva cabeçalhos customizados e seria negado, quebrando o CORS inteiro.

## JWT Bearer com dois esquemas

```csharp
namespace {NomeApi}.API.Security;

public static class EsquemasAutenticacao
{
    public const string Usuario = "Usuario";
    public const string SistemaCliente = "SistemaCliente";
}
```

```csharp
using System.Text;
using {NomeApi}.Domain.Configuracoes;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.Tokens;

namespace {NomeApi}.API.Security;

public static class AutenticacaoExtension
{
    public static IServiceCollection AddAutenticacaoJwt(this IServiceCollection services)
    {
        // Sem esquema padrão: nenhum endpoint é autenticado "por acidente"; quem autentica é o filtro do atributo,
        // que escolhe o esquema. Por isso também não há UseAuthentication() na pipeline.
        services.AddAuthentication()
            .AddJwtBearer(EsquemasAutenticacao.Usuario)
            .AddJwtBearer(EsquemasAutenticacao.SistemaCliente);

        services.AddOptions<JwtBearerOptions>(EsquemasAutenticacao.Usuario)
            .Configure<IOptions<JwtUsuarioOptions>>((bearer, jwt) => Configurar(bearer, jwt.Value));

        services.AddOptions<JwtBearerOptions>(EsquemasAutenticacao.SistemaCliente)
            .Configure<IOptions<JwtSistemaClienteOptions>>((bearer, jwt) => Configurar(bearer, jwt.Value));

        return services;
    }

    private static void Configurar(JwtBearerOptions bearer, JwtOptions jwt)
    {
        // Sem isto o "sub" vira ClaimTypes.NameIdentifier e FindFirst("sub") devolve nulo.
        bearer.MapInboundClaims = false;

        bearer.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = jwt.Emissor,
            ValidateAudience = true,
            ValidAudience = jwt.Audiencia,
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30),     // o padrão é 5 minutos: um token de 15 minutos valeria 20
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.ChaveAssinatura)),
            ValidAlgorithms = [SecurityAlgorithms.HmacSha256],
            NameClaimType = "sub"
        };
    }
}
```

Por que dois esquemas com **chave, emissor e audiência separados**: com uma chave só, o token de um sistema cliente passava no filtro de usuário (e vice-versa) sempre que o `sub` coincidisse com um id existente — a única barreira era uma claim de "tipo" que alguém esquecia de conferir. Com audiências diferentes, o `JwtBearer` recusa o token no esquema errado antes de qualquer código nosso.

Não existe "validador de token" próprio no Domain nem `ITokenRecebido`: validar assinatura, emissor, audiência e expiração é trabalho do `JwtBearer`, que já faz isso certo.

### Geração (Infrastructure)

```csharp
using System.Text;
using {NomeApi}.Domain.Configuracoes;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace {NomeApi}.Infrastructure.Security.Tokens;

internal static class GeradorJwt
{
    private static readonly JsonWebTokenHandler Handler = new();

    public static string Gerar(JwtOptions jwt, Guid id)
    {
        var descritor = new SecurityTokenDescriptor
        {
            Issuer = jwt.Emissor,
            Audience = jwt.Audiencia,
            Claims = new Dictionary<string, object>
            {
                [JwtRegisteredClaimNames.Sub] = id.ToString(),
                [JwtRegisteredClaimNames.Jti] = Guid.NewGuid().ToString()
            },
            IssuedAt = DateTime.UtcNow,
            Expires = DateTime.UtcNow.AddMinutes(jwt.TempoValidadeMinutos),
            SigningCredentials = new SigningCredentials(
                new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.ChaveAssinatura)), SecurityAlgorithms.HmacSha256)
        };

        return Handler.CreateToken(descritor);
    }
}

public sealed class GeradorTokenUsuario(IOptions<JwtUsuarioOptions> opcoes) : IGeradorTokenUsuario
{
    public string Gerar(Guid idUsuario) => GeradorJwt.Gerar(opcoes.Value, idUsuario);
}

public sealed class GeradorTokenSistemaCliente(IOptions<JwtSistemaClienteOptions> opcoes) : IGeradorTokenSistemaCliente
{
    public string Gerar(Guid idSistemaCliente) => GeradorJwt.Gerar(opcoes.Value, idSistemaCliente);
}
```

`JsonWebTokenHandler` (e não o antigo `JwtSecurityTokenHandler`): é o que o `JwtBearer` usa desde o .NET 8, mais rápido, e o antigo está em manutenção.

## Atributos e filtros

Nunca `[Authorize]` nem `[AllowAnonymous]` soltos: sem esquema padrão eles não funcionam, e a regra de status/permissão fica nos atributos abaixo.

```csharp
using {NomeApi}.API.Filters;
using Microsoft.AspNetCore.Mvc;

namespace {NomeApi}.API.Attributes;

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public sealed class UsuarioAutenticadoAttribute : TypeFilterAttribute
{
    private string _permissao = string.Empty;

    public UsuarioAutenticadoAttribute() : base(typeof(UsuarioAutenticadoFilter)) =>
        Arguments = [_permissao, false];

    // [UsuarioAutenticado(Permissao = NomesPermissoes.CadastroUsuarios)]
    public string Permissao
    {
        get => _permissao;
        set
        {
            _permissao = value;
            Arguments = [value, false];
        }
    }
}

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public sealed class UsuarioAdministradorAttribute : TypeFilterAttribute
{
    public UsuarioAdministradorAttribute() : base(typeof(UsuarioAutenticadoFilter)) =>
        Arguments = [string.Empty, true];
}

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public sealed class SistemaClienteAutenticadoAttribute : TypeFilterAttribute
{
    public SistemaClienteAutenticadoAttribute() : base(typeof(SistemaClienteAutenticadoFilter)) { }
}
```

```csharp
using System.Net;
using {NomeApi}.API.Security;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Services.Tenant;
using {NomeApi}.Domain.Services.UsuarioLogado;
using {NomeApi}.Exceptions.ExceptionsBase;
using {NomeApi}.Exceptions;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.IdentityModel.Tokens;

namespace {NomeApi}.API.Filters;

public sealed class UsuarioAutenticadoFilter(
    string permissao,
    bool somenteAdministrador,
    IUsuarioLogadoService usuarioLogado,
    ITenantAtual tenantAtual) : IAsyncAuthorizationFilter
{
    public async Task OnAuthorizationAsync(AuthorizationFilterContext context)
    {
        var httpContext = context.HttpContext;
        var resultado = await httpContext.AuthenticateAsync(EsquemasAutenticacao.Usuario);

        if (!resultado.Succeeded)
        {
            context.Result = RespostaFalhaAutenticacao(resultado);
            return;
        }

        httpContext.User = resultado.Principal;

        if (!Guid.TryParse(resultado.Principal.FindFirst("sub")?.Value, out _))
        {
            context.Result = Negar(HttpStatusCode.Unauthorized, ResourceMessagesException.TOKEN_INVALIDO);
            return;
        }

        // A cada requisição, do banco: suspender o usuário ou tirar a permissão vale na hora.
        // Pelo IUsuarioLogadoService (scoped, com cache): o use case que pede o usuário logado reaproveita esta
        // leitura. Indo direto ao repositório, toda requisição autenticada consultava o usuário duas vezes.
        Domain.Entities.Usuario usuario;
        try
        {
            usuario = await usuarioLogado.PegarUsuarioLogadoAtivo(httpContext.RequestAborted);
        }
        catch (UnauthorizedException)
        {
            context.Result = Negar(HttpStatusCode.Unauthorized, ResourceMessagesException.USUARIO_NAO_ENCONTRADO);
            return;
        }

        if (somenteAdministrador && !usuario.TemPerfilAdministrador())
        {
            context.Result = Negar(HttpStatusCode.Forbidden, ResourceMessagesException.SOMENTE_ADMINISTRADOR);
            return;
        }

        if (!string.IsNullOrEmpty(permissao) && !usuario.TemPermissao(permissao))
        {
            context.Result = Negar(HttpStatusCode.Forbidden, ResourceMessagesException.SEM_PERMISSAO.Replace("{permissao}", permissao));
            return;
        }

        tenantAtual.Definir(usuario.IdOrganizacao);
    }

    internal static IActionResult RespostaFalhaAutenticacao(AuthenticateResult resultado)
    {
        if (resultado.None)
            return Negar(HttpStatusCode.Unauthorized, ResourceMessagesException.SEM_TOKEN);

        if (resultado.Failure is SecurityTokenExpiredException)
            return new ObjectResult(new ResponseErro(ResourceMessagesException.TOKEN_EXPIRADO) { TokenEstaExpirado = true })
            {
                StatusCode = StatusCodes.Status401Unauthorized
            };

        return Negar(HttpStatusCode.Unauthorized, ResourceMessagesException.TOKEN_INVALIDO);
    }

    internal static ObjectResult Negar(HttpStatusCode status, string mensagem) =>
        new(new ResponseErro(mensagem)) { StatusCode = (int)status };
}
```

```csharp
public sealed class SistemaClienteAutenticadoFilter(ISistemaClienteRepository sistemaClienteRepository) : IAsyncAuthorizationFilter
{
    public async Task OnAuthorizationAsync(AuthorizationFilterContext context)
    {
        var httpContext = context.HttpContext;
        var resultado = await httpContext.AuthenticateAsync(EsquemasAutenticacao.SistemaCliente);

        if (!resultado.Succeeded)
        {
            context.Result = UsuarioAutenticadoFilter.RespostaFalhaAutenticacao(resultado);
            return;
        }

        httpContext.User = resultado.Principal;

        if (!Guid.TryParse(resultado.Principal.FindFirst("sub")?.Value, out var idSistemaCliente)
            || !await sistemaClienteRepository.ExisteSistemaClienteAtivoComId(idSistemaCliente, httpContext.RequestAborted))
            context.Result = UsuarioAutenticadoFilter.Negar(HttpStatusCode.Unauthorized, ResourceMessagesException.TOKEN_INVALIDO);
    }
}
```

Regras:
- **`TokenEstaExpirado = true` só para expiração**: o front usa esse campo para decidir entre renovar com o refresh token e mandar para o login. Responder "expirado" para token inválido faz o front tentar renovar em loop.
- O filtro **define o tenant** (`ITenantAtual.Definir`) depois de carregar o usuário; é isso que liga o filtro global do EF ([infraestrutura.md](infraestrutura.md#filtro-de-tenant-ef-10-filtros-nomeados)).
- O resultado é escrito em `context.Result`, não por exceção: exceção em filtro de autorização passa pelo tratador global como erro e polui o log.
- O administrador tem todas as permissões (`TemPermissao` devolve `true`), mas continua com o tenant da própria organização; operação em outra organização é método explícito de repositório.
- Atributo na **classe** e no **método** combinam (os dois filtros rodam); prefira no método, que deixa a regra visível ao lado da rota.

## Tokens, senhas e refresh token

### Senha (BCrypt)

```csharp
using {NomeApi}.Domain.Security.Criptografia;

namespace {NomeApi}.Infrastructure.Security.Criptografia;

public sealed class EncriptadorSenha : IEncriptadorSenha
{
    private const int Custo = 13;

    // Hash calculado uma vez, só para gastar o mesmo tempo quando o usuário não existe.
    private static readonly Lazy<string> HashFicticio =
        new(() => BCrypt.Net.BCrypt.EnhancedHashPassword(Guid.NewGuid().ToString(), Custo));

    public string Encriptar(string senha) => BCrypt.Net.BCrypt.EnhancedHashPassword(senha, Custo);

    public bool SenhaValida(string senha, string senhaEncriptada) => BCrypt.Net.BCrypt.EnhancedVerify(senha, senhaEncriptada);

    public void SimularVerificacao(string senha) => BCrypt.Net.BCrypt.EnhancedVerify(senha, HashFicticio.Value);
}
```

- **Enhanced** (pré-hash SHA-384): o BCrypt puro só considera os primeiros 72 bytes; duas senhas longas com o mesmo começo seriam iguais.
- **Custo 13**: ~0,5 s por verificação num servidor comum; junto com o rate limit de autenticação torna a força bruta inviável. Não suba sem medir: o login fica lento e vira vetor de DoS.
- **`SimularVerificacao`** no login quando o e-mail não existe: sem ela, "e-mail inexistente" responde em 5 ms e "senha errada" em 500 ms, e qualquer um descobre quais e-mails têm conta.

### Tokens aleatórios e hash

```csharp
using System.Buffers.Text;
using System.Security.Cryptography;
using System.Text;
using {NomeApi}.Domain.Security.Credenciais;

namespace {NomeApi}.Infrastructure.Security.Credenciais;

public sealed class GeradorToken : IGeradorToken
{
    // 32 bytes do gerador criptográfico em base64url (seguro em URL e JSON). Guid.NewGuid() não serve:
    // tem só 122 bits aleatórios e a especificação não garante que venham de um gerador criptográfico.
    public string GerarToken(int tamanhoEmBytes = 32) => Base64Url.EncodeToString(RandomNumberGenerator.GetBytes(tamanhoEmBytes));

    public string CalcularHash(string valor) => Convert.ToHexStringLower(SHA256.HashData(Encoding.UTF8.GetBytes(valor)));
}
```

```csharp
public sealed class GeradorSenhaValida : IGeradorSenhaValida
{
    private const string Maiusculas = "ABCDEFGHJKLMNPQRSTUVWXYZ";
    private const string Minusculas = "abcdefghijkmnopqrstuvwxyz";
    private const string Numeros = "23456789";
    private const string Especiais = "!@#$%&*?-_";

    // Garante um caractere de cada grupo (passa no SenhaValidator) e embaralha com o gerador criptográfico.
    public string GerarSenha(int tamanho = 12)
    {
        var todos = Maiusculas + Minusculas + Numeros + Especiais;
        var caracteres = new List<char>
        {
            Sortear(Maiusculas), Sortear(Minusculas), Sortear(Numeros), Sortear(Especiais)
        };

        while (caracteres.Count < Math.Max(tamanho, 8))
            caracteres.Add(Sortear(todos));

        return new string(caracteres.OrderBy(_ => RandomNumberGenerator.GetInt32(int.MaxValue)).ToArray());
    }

    private static char Sortear(string grupo) => grupo[RandomNumberGenerator.GetInt32(grupo.Length)];
}
```

### Refresh token

```csharp
using {NomeApi}.Domain.Configuracoes;
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Security.Credenciais;
using {NomeApi}.Domain.Security.Tokens;
using Microsoft.Extensions.Options;

namespace {NomeApi}.Infrastructure.Security.Tokens;

public sealed class GeradorRefreshToken(IGeradorToken geradorToken, IOptions<TokensFluxoOptions> opcoes) : IGeradorRefreshToken
{
    public (string Valor, RefreshToken Entidade) Gerar(Guid idUsuario)
    {
        var valor = geradorToken.GerarToken();

        var entidade = new RefreshToken
        {
            ValorHash = geradorToken.CalcularHash(valor),
            IdUsuario = idUsuario,
            ExpiraEmUtc = DateTime.UtcNow.AddDays(opcoes.Value.RefreshTokenDias)
        };

        return (valor, entidade);
    }

    public string CalcularHash(string valor) => geradorToken.CalcularHash(valor);
}
```

Regras do refresh token (o fluxo está em [fluxos-de-conta.md](fluxos-de-conta.md#refresh-token)):

| Regra | Por quê |
|---|---|
| Gravado como **hash SHA-256**, nunca o valor | Um dump da tabela (backup, log de SQL) dava sessões válidas de todos os usuários. SHA-256 sem salt basta: o valor tem 256 bits aleatórios, não há o que adivinhar por dicionário |
| **Rotação a cada uso**: o usado é revogado (`RevogadoEmUtc`, `IdSubstituto`) e um novo é emitido | Um refresh token roubado só vale até o dono legítimo usar o dele |
| **Reuso de token revogado revoga todos os do usuário** | Se um revogado aparece, alguém tem uma cópia; não dá para saber quem é o legítimo, então as duas sessões caem |
| Várias sessões por usuário (um registro por login) | Apagar todos os tokens do usuário a cada login derrubava o celular quando ele entrava pelo computador |
| Expirados e revogados apagados pelo job `limpeza-tokens` | A tabela cresce a cada renovação |

### Tokens de ativação e de nova senha

```csharp
public sealed class GeradorTokenAtivacao(IGeradorToken geradorToken, IOptions<TokensFluxoOptions> opcoes) : IGeradorTokenAtivacao
{
    public uint TempoValidadeHoras => opcoes.Value.TokenAtivacaoHoras;

    public string Gerar() => geradorToken.GerarToken();

    public bool TokenValido(TokenAtivacao tokenAtivacao) =>
        tokenAtivacao.BaseExpiracaoUtc.AddHours(TempoValidadeHoras) > DateTime.UtcNow;
}
```

`GeradorTokenNovaSenha` é igual, com `TokenNovaSenhaHoras` e `TokenNovaSenha`.

Estes ficam **gravados como valor** (não hash), diferente do refresh token: o e-mail é enviado depois, pelo job do outbox, que precisa do valor para montar o link. A compensação é a validade curta (12 h para ativação, 1 h para nova senha), o uso único (o token é apagado ao ser usado) e o envio no **corpo de um POST**, nunca na URL ([fluxos-de-conta.md](fluxos-de-conta.md#ativação-e-nova-senha)).

### Registro

```csharp
public static IServiceCollection AddSeguranca(this IServiceCollection services)
{
    services.AddSingleton<IEncriptadorSenha, EncriptadorSenha>();
    services.AddSingleton<IGeradorToken, GeradorToken>();
    services.AddSingleton<IGeradorSenhaValida, GeradorSenhaValida>();
    services.AddSingleton<IGeradorTokenUsuario, GeradorTokenUsuario>();
    services.AddSingleton<IGeradorTokenSistemaCliente, GeradorTokenSistemaCliente>();
    services.AddSingleton<IGeradorRefreshToken, GeradorRefreshToken>();
    services.AddSingleton<IGeradorTokenAtivacao, GeradorTokenAtivacao>();
    services.AddSingleton<IGeradorTokenNovaSenha, GeradorTokenNovaSenha>();
    return services;
}
```

## Cabeçalhos de segurança

```csharp
namespace {NomeApi}.API.Middleware;

public sealed class CabecalhosSegurancaMiddleware(RequestDelegate next)
{
    public Task InvokeAsync(HttpContext context)
    {
        var cabecalhos = context.Response.Headers;
        cabecalhos.XContentTypeOptions = "nosniff";
        cabecalhos.XFrameOptions = "DENY";
        cabecalhos["Referrer-Policy"] = "no-referrer";
        cabecalhos["Permissions-Policy"] = "camera=(), microphone=(), geolocation=()";

        // A API só devolve JSON: nada deve ser carregado nem embutido. Swagger e dashboard precisam de script e estilo.
        var caminho = context.Request.Path;
        if (!caminho.StartsWithSegments("/swagger") && !caminho.StartsWithSegments("/jobs"))
            cabecalhos.ContentSecurityPolicy = "default-src 'none'; frame-ancestors 'none'";

        return next(context);
    }
}
```

- **Sem `X-XSS-Protection`**: é obsoleto, os navegadores atuais ignoram, e nos antigos o filtro criava vazamento entre sites (XS-Leak). A proteção equivalente é a CSP.
- HSTS por `app.UseHsts()` fora de Development (com HTTPS terminando no proxy, o proxy também deve enviar).
- `Server` removido no Kestrel: `builder.WebHost.ConfigureKestrel(o => o.AddServerHeader = false)`.

## Auditoria de 401, 403 e 429

```csharp
using System.Text;
using System.Text.RegularExpressions;
using {NomeApi}.Domain.Services.Auditoria;

namespace {NomeApi}.API.Middleware;

public sealed partial class EventosSegurancaMiddleware(RequestDelegate next)
{
    private const int LimiteBytes = 32 * 1024;
    private static readonly int[] StatusAuditados = [StatusCodes.Status401Unauthorized, StatusCodes.Status403Forbidden, StatusCodes.Status429TooManyRequests];

    public async Task InvokeAsync(HttpContext context, IAuditoriaSegurancaService auditoria)
    {
        var caminho = context.Request.Path;
        if (caminho.StartsWithSegments("/swagger") || caminho.StartsWithSegments("/jobs") || caminho.StartsWithSegments("/health"))
        {
            await next(context);
            return;
        }

        var corpoRequisicao = await LerCorpoRequisicao(context.Request);
        var original = context.Response.Body;
        // await using: a captura guarda um MemoryStream interno; sem descarte, cada requisição auditada o deixa para o GC.
        await using var captura = new RespostaCapturadaStream(original, LimiteBytes);
        context.Response.Body = captura;

        try
        {
            await next(context);
        }
        finally
        {
            context.Response.Body = original;
        }

        if (!StatusAuditados.Contains(context.Response.StatusCode))
            return;

        var detalhes = $"Requisição: {Mascarar(corpoRequisicao)} | Resposta: {Mascarar(captura.Conteudo())}";

        // CancellationToken.None: o registro deve acontecer mesmo que o cliente já tenha desconectado.
        await auditoria.RegistrarAsync(
            $"{context.Response.StatusCode} {(System.Net.HttpStatusCode)context.Response.StatusCode}",
            context.User.FindFirst("sub")?.Value,
            caminho.Value,
            context.Request.Method,
            context.Connection.RemoteIpAddress?.ToString(),
            detalhes,
            CancellationToken.None);
    }

    private static async Task<string> LerCorpoRequisicao(HttpRequest request)
    {
        // Upload não é lido: arquivo grande na memória e conteúdo binário no banco.
        if (request.ContentLength is null or 0 || request.HasFormContentType)
            return string.Empty;

        request.EnableBuffering();
        var buffer = new byte[Math.Min(request.ContentLength.Value, LimiteBytes)];
        var lidos = await request.Body.ReadAtLeastAsync(buffer, buffer.Length, throwOnEndOfStream: false);
        request.Body.Position = 0;
        return Encoding.UTF8.GetString(buffer, 0, lidos);
    }

    // Toda chave JSON que contenha "senha" ou "token" (senha, novaSenha, refreshToken, accessToken...) tem o valor trocado.
    private static string Mascarar(string json) => string.IsNullOrEmpty(json) ? json : CamposSensiveis().Replace(json, "\"${chave}\":\"***\"");

    [GeneratedRegex("\"(?<chave>[^\"]*(senha|token)[^\"]*)\"\\s*:\\s*\"(?:[^\"\\\\]|\\\\.)*\"", RegexOptions.IgnoreCase)]
    private static partial Regex CamposSensiveis();
}
```

```csharp
namespace {NomeApi}.API.Middleware;

// Escreve no stream original e guarda uma cópia até o limite. Não troca o corpo por um MemoryStream inteiro:
// isso seguraria downloads grandes na memória e atrasaria o primeiro byte para o cliente.
public sealed class RespostaCapturadaStream(Stream original, int limiteBytes) : Stream
{
    private readonly MemoryStream _copia = new();

    public string Conteudo() => System.Text.Encoding.UTF8.GetString(_copia.GetBuffer(), 0, (int)_copia.Length);

    public override void Write(byte[] buffer, int offset, int count)
    {
        Copiar(buffer.AsSpan(offset, count));
        original.Write(buffer, offset, count);
    }

    public override async ValueTask WriteAsync(ReadOnlyMemory<byte> buffer, CancellationToken cancellationToken = default)
    {
        Copiar(buffer.Span);
        await original.WriteAsync(buffer, cancellationToken);
    }

    public override Task WriteAsync(byte[] buffer, int offset, int count, CancellationToken cancellationToken) =>
        WriteAsync(buffer.AsMemory(offset, count), cancellationToken).AsTask();

    public override void Flush() => original.Flush();
    public override Task FlushAsync(CancellationToken cancellationToken) => original.FlushAsync(cancellationToken);

    public override bool CanRead => false;
    public override bool CanSeek => false;
    public override bool CanWrite => true;
    public override long Length => throw new NotSupportedException();
    public override long Position { get => throw new NotSupportedException(); set => throw new NotSupportedException(); }
    public override int Read(byte[] buffer, int offset, int count) => throw new NotSupportedException();
    public override long Seek(long offset, SeekOrigin origin) => throw new NotSupportedException();
    public override void SetLength(long value) => throw new NotSupportedException();

    private void Copiar(ReadOnlySpan<byte> dados)
    {
        var restante = limiteBytes - (int)_copia.Length;
        if (restante > 0)
            _copia.Write(dados[..Math.Min(restante, dados.Length)]);
    }

    protected override void Dispose(bool disposing)
    {
        if (disposing)
            _copia.Dispose();
        base.Dispose(disposing);
    }
}
```

```csharp
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Repositories;
using {NomeApi}.Domain.Services.Auditoria;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace {NomeApi}.Infrastructure.Services.Auditoria;

public sealed class AuditoriaSegurancaService(IServiceScopeFactory scopeFactory, ILogger<AuditoriaSegurancaService> logger) : IAuditoriaSegurancaService
{
    public async Task RegistrarAsync(string evento, string? usuario, string? caminho, string? metodo, string? ip, string? detalhes, CancellationToken cancellationToken)
    {
        try
        {
            // Escopo (e DbContext) próprio: o DbContext da requisição pode ter alterações pendentes de um use case
            // que falhou; um Commit aqui as gravaria junto com a auditoria.
            await using var escopo = scopeFactory.CreateAsyncScope();
            var repositorio = escopo.ServiceProvider.GetRequiredService<IAuditoriaSegurancaRepository>();
            var unitOfWork = escopo.ServiceProvider.GetRequiredService<IUnitOfWork>();

            await repositorio.Adicionar(new AuditoriaSeguranca
            {
                Evento = evento,
                Usuario = usuario,
                Caminho = caminho,
                Metodo = metodo,
                EnderecoIp = ip,
                Detalhes = detalhes
            }, cancellationToken);

            await unitOfWork.CommitAsync(cancellationToken);
        }
        catch (Exception ex)
        {
            // Falha na auditoria não pode virar 500 para o cliente; fica no log.
            LogFalhaAuditoria(logger, ex, evento, caminho);
        }
    }

    [LoggerMessage(Level = LogLevel.Error, Message = "Falha ao registrar auditoria de segurança {Evento} em {Caminho}")]
    private static partial void LogFalhaAuditoria(ILogger logger, Exception ex, string evento, string? caminho);
}
```

- **Mascarar antes de gravar**: o corpo de um 401 no login tem a senha digitada (muitas vezes a senha certa de outro sistema). Sem a máscara a tabela de auditoria vira uma lista de senhas.
- Limite de 32 KB por corpo; uploads ignorados.
- Limpeza pelo job `limpeza-auditoria` (`LimpezaOptions.AuditoriaSegurancaDias`).

## Rate limit

```csharp
using System.Globalization;
using System.Threading.RateLimiting;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Exceptions;

namespace {NomeApi}.API.Security;

public static class PoliticasRateLimit
{
    public const string Autenticacao = "autenticacao";
}

public static class RateLimitExtension
{
    public static IServiceCollection AddLimiteRequisicoes(this IServiceCollection services, IConfiguration configuration)
    {
        // Limites por configuração: os testes de integração (sem IP remoto, uma partição só) sobem os valores.
        var limites = configuration.GetSection("Configuracoes:RateLimit");
        var limiteGlobal = limites.GetValue("Global", 2000);
        var limitePorIp = limites.GetValue("PorIp", 200);
        var limiteAutenticacao = limites.GetValue("Autenticacao", 10);

        services.AddRateLimiter(opcoes =>
        {
            opcoes.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
            opcoes.OnRejected = async (contexto, cancellationToken) =>
            {
                if (contexto.Lease.TryGetMetadata(MetadataName.RetryAfter, out var aguardar))
                    contexto.HttpContext.Response.Headers.RetryAfter = ((int)aguardar.TotalSeconds).ToString(CultureInfo.InvariantCulture);

                await contexto.HttpContext.Response.WriteAsJsonAsync(
                    new ResponseErro(ResourceMessagesException.LIMITE_REQUISICOES_EXCEDIDO), cancellationToken);
            };

            // Encadeados: o global protege o servidor; o por IP impede um cliente de consumir a cota de todos.
            opcoes.GlobalLimiter = PartitionedRateLimiter.CreateChained(
                PartitionedRateLimiter.Create<HttpContext, string>(_ =>
                    RateLimitPartition.GetFixedWindowLimiter("global", _ => new FixedWindowRateLimiterOptions
                    {
                        PermitLimit = limiteGlobal,
                        Window = TimeSpan.FromMinutes(1),
                        QueueLimit = 0
                    })),
                PartitionedRateLimiter.Create<HttpContext, string>(contexto =>
                    RateLimitPartition.GetFixedWindowLimiter(Ip(contexto), _ => new FixedWindowRateLimiterOptions
                    {
                        PermitLimit = limitePorIp,
                        Window = TimeSpan.FromMinutes(1),
                        QueueLimit = 0
                    })));

            // Login, refresh e pedidos de token: poucas tentativas por IP. É o que torna força bruta de senha inviável.
            opcoes.AddPolicy(PoliticasRateLimit.Autenticacao, contexto =>
                RateLimitPartition.GetFixedWindowLimiter(Ip(contexto), _ => new FixedWindowRateLimiterOptions
                {
                    PermitLimit = limiteAutenticacao,
                    Window = TimeSpan.FromMinutes(1),
                    QueueLimit = 0
                }));
        });

        return services;
    }

    private static string Ip(HttpContext contexto) => contexto.Connection.RemoteIpAddress?.ToString() ?? "desconhecido";
}
```

Nas actions de login, refresh, nova senha e ativação: `[EnableRateLimiting(PoliticasRateLimit.Autenticacao)]`. Os limites (`Configuracoes:RateLimit:Global`, `PorIp`, `Autenticacao`, por minuto) são ponto de partida — ajuste com o tráfego real.

O limite por IP **depende do `ForwardedHeaders`**: sem ele, atrás de proxy, `RemoteIpAddress` é o IP do proxy para todo mundo, e um único cliente abusivo bloqueia todos os usuários.

## Proxy reverso (ForwardedHeaders)

```csharp
using Microsoft.AspNetCore.HttpOverrides;
// Alias obrigatório: Microsoft.AspNetCore.HttpOverrides também tem um IPNetwork (obsoleto) e o nome fica ambíguo.
using IPNetwork = System.Net.IPNetwork;

namespace {NomeApi}.API.Security;

public static class ProxyReversoExtension
{
    public static IServiceCollection AddProxyReverso(this IServiceCollection services, IConfiguration configuration)
    {
        var redes = configuration.GetSection("Configuracoes:ProxyReverso:RedesConfiaveis").Get<string[]>() ?? [];

        services.Configure<ForwardedHeadersOptions>(opcoes =>
        {
            opcoes.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
            opcoes.ForwardLimit = 1;
            opcoes.KnownProxies.Clear();
            opcoes.KnownIPNetworks.Clear();

            foreach (var rede in redes.Select(IPNetwork.Parse))
            {
                opcoes.KnownIPNetworks.Add(rede);

                // Cobre o endereço IPv4 visto como IPv6 mapeado (::ffff:10.0.0.5), comum em socket dual-stack.
                if (rede.BaseAddress.AddressFamily == System.Net.Sockets.AddressFamily.InterNetwork)
                    opcoes.KnownIPNetworks.Add(new IPNetwork(rede.BaseAddress.MapToIPv6(), rede.PrefixLength + 96));
            }
        });

        return services;
    }
}
```

- **Primeiro middleware da pipeline** (`app.UseForwardedHeaders()`): tudo que vem depois (rate limit, auditoria, HTTPS redirect, log) usa o IP e o esquema reais.
- **Só redes confiáveis**: aceitar `X-Forwarded-For` de qualquer origem deixa o cliente escolher o próprio IP e escapar do rate limit por IP.
- `KnownIPNetworks` com `System.Net.IPNetwork` (no .NET 10 `KnownNetworks` e o `IPNetwork` de `HttpOverrides` estão obsoletos).
- Configuração: `"Configuracoes:ProxyReverso:RedesConfiaveis": ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]` — ajuste para a rede onde o proxy realmente está.

## CORS

```csharp
namespace {NomeApi}.API.Security;

public static class CorsExtension
{
    public const string Politica = "Front";

    public static IServiceCollection AddCorsFront(this IServiceCollection services, IConfiguration configuration, IHostEnvironment ambiente)
    {
        var origens = configuration.GetSection("Configuracoes:Cors:OrigensPermitidas").Get<string[]>() ?? [];

        services.AddCors(opcoes => opcoes.AddPolicy(Politica, politica =>
        {
            if (ambiente.IsDevelopment())
                politica.SetIsOriginAllowed(origem => new Uri(origem).IsLoopback);
            else
                politica.WithOrigins(origens);

            politica.WithMethods("GET", "POST", "PUT", "DELETE")
                .WithHeaders("Authorization", "Content-Type", TokenAplicacaoMiddleware.Cabecalho)
                .SetPreflightMaxAge(TimeSpan.FromHours(1));
        }));

        return services;
    }
}
```

- **Nunca `AllowAnyOrigin`** fora de Development: qualquer site poderia chamar a API com o token que o usuário tem no navegador.
- Em produção as origens vêm da configuração do ambiente; lista vazia = nenhuma origem de navegador permitida (o que é o certo para API só de sistemas).

## Checklist de segurança

- [ ] Token de aplicação comparado em tempo constante; `/health/live` e `/jobs` fora; middleware depois do `UseCors`.
- [ ] Dois esquemas JwtBearer com chave, emissor e audiência próprios; `MapInboundClaims = false`; `ClockSkew` curto; sem esquema padrão.
- [ ] Todo endpoint não público tem `[UsuarioAutenticado]`, `[UsuarioAdministrador]` ou `[SistemaClienteAutenticado]`; nenhum `[Authorize]`.
- [ ] Permissão por `NomesPermissoes.*`; status e permissão conferidos no banco a cada requisição.
- [ ] BCrypt enhanced custo 13; `SimularVerificacao` quando o usuário não existe; mesma mensagem para e-mail e senha errados.
- [ ] Refresh token só como hash, rotacionado, com detecção de reuso.
- [ ] Cabeçalhos de segurança sem `X-XSS-Protection`; HSTS fora de Development.
- [ ] Auditoria de 401/403/429 com senhas e tokens mascarados, em escopo próprio.
- [ ] Rate limit global + por IP + política de autenticação; `ForwardedHeaders` primeiro, com redes confiáveis.
- [ ] CORS sem `AllowAnyOrigin` fora de Development.

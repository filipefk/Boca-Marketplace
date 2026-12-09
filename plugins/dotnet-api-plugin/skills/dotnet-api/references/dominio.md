# Domínio

Projeto `{NomeApi}.Domain`, sem nenhuma dependência. Namespaces: `{NomeApi}.Domain.Entities`, `.Enums`, `.Repositories`, `.Configuracoes`, `.Constantes`, `.Dtos`, `.Extension`, `.Security.*`, `.Services.*`.

## Base

```csharp
namespace {NomeApi}.Domain.Entities;

public class EntityBase
{
    public Guid Id { get; set; } = Guid.CreateVersion7();
    public DateTime DataCriacaoUtc { get; set; } = DateTime.UtcNow;
}
```

`Guid.CreateVersion7()` (ordenado por tempo) no lugar de `Guid.NewGuid()`: índices de PK em B-tree fragmentam muito menos com chaves crescentes. O banco mantém `gen_random_uuid()` como default só para inserts feitos fora da aplicação.

```csharp
namespace {NomeApi}.Domain.Entities;

// Marca uma entidade cujos dados pertencem a uma organização (tenant). O DbContext aplica nela, por reflection,
// o filtro global nomeado FiltrosConsulta.Organizacao e preenche IdOrganizacao no insert.
public interface IEntidadeDaOrganizacao
{
    Guid IdOrganizacao { get; set; }
}
```

**Quem implementa `IEntidadeDaOrganizacao`:** as entidades de negócio (as que o `/dotnet-api crud` gera com "por organização = sim").
**Quem não implementa:** `Organizacao` (é o próprio tenant), `Usuario`, `PerfilAcesso`, `Permissao`, `SistemaCliente`, tokens e auditoria. `Usuario` é lido **antes** de o tenant existir (login, filtro de autenticação, a própria resolução do tenant, jobs de e-mail); filtrá-lo obrigaria a usar `IgnoreQueryFilters` em quase toda consulta, o que inverte a segurança (o "esquecer" passaria a vazar). Por isso o repositório de usuário tem os métodos com escopo de organização **explícitos** (`AsQueryable(idOrganizacao)`, `PegarUsuarioPorId(id, idOrganizacao, ...)`).

## Entidades de conta

```csharp
namespace {NomeApi}.Domain.Entities;

public class Organizacao : EntityBase
{
    public string Nome { get; set; } = string.Empty;
    public string Descricao { get; set; } = string.Empty;
    public string? RemetenteEmail { get; set; }
    public string? RemetenteNome { get; set; }
    // Id do template no provedor de e-mail. Nulo = e-mail em texto montado pelo use case.
    public string? ModeloEmailAtivacao { get; set; }
    public string? ModeloEmailNovaSenha { get; set; }
}
```

```csharp
using {NomeApi}.Domain.Constantes;
using {NomeApi}.Domain.Enums;

namespace {NomeApi}.Domain.Entities;

public class Usuario : EntityBase
{
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string? Senha { get; set; }
    public string Cpf { get; set; } = string.Empty;
    public string? Telefone { get; set; }
    public StatusUsuario Status { get; set; } = StatusUsuario.Indefinido;
    public ICollection<PerfilAcesso> PerfisAcesso { get; set; } = [];
    public ICollection<Permissao> Permissoes { get; set; } = [];
    public Guid IdOrganizacao { get; set; }
    public Organizacao Organizacao { get; set; } = default!;

    public bool EstaApto() => Status is StatusUsuario.Ativo or StatusUsuario.Ausente;

    public bool TemPerfilAdministrador() => TemPerfil(NomesPerfis.Administrador);

    public bool TemPerfil(string nomePerfil) =>
        PerfisAcesso.Any(perfil => perfil.Nome.Equals(nomePerfil, StringComparison.OrdinalIgnoreCase));

    // Permissão efetiva = diretas ∪ as dos perfis. Calculada na hora: copiar as permissões do perfil para o
    // usuário (como já foi feito) deixava o usuário sem a permissão nova quando o perfil ganhava uma.
    // Exige PerfisAcesso.Permissoes carregado (o repositório faz o ThenInclude).
    public bool TemPermissao(string nomePermissao)
    {
        if (TemPerfilAdministrador())
            return true;

        return Permissoes.Any(permissao => permissao.Nome.Equals(nomePermissao, StringComparison.OrdinalIgnoreCase))
            || PerfisAcesso.SelectMany(perfil => perfil.Permissoes)
                .Any(permissao => permissao.Nome.Equals(nomePermissao, StringComparison.OrdinalIgnoreCase));
    }

    public static List<string> StatusPermitidosAoAlterarStatusDeOutroUsuario() =>
        EnumUtil.PegarListaNomesEnum<StatusUsuario>(removerEstes: [nameof(StatusUsuario.Indefinido), nameof(StatusUsuario.Excluido)]);

    public static List<string> StatusPermitidosAoAlterarSeuProprioStatus() =>
        [nameof(StatusUsuario.Ativo), nameof(StatusUsuario.Ausente)];
}
```

```csharp
namespace {NomeApi}.Domain.Entities;

public class PerfilAcesso : EntityBase
{
    public string Nome { get; set; } = string.Empty;
    public string Descricao { get; set; } = string.Empty;
    public ICollection<Permissao> Permissoes { get; set; } = [];
}

public class Permissao : EntityBase
{
    public string Nome { get; set; } = string.Empty;
    public string Descricao { get; set; } = string.Empty;
}
```

(Cada classe no seu arquivo.)

```csharp
using {NomeApi}.Domain.Enums;

namespace {NomeApi}.Domain.Entities;

// Sistema que consome a API sem usuário (M2M): login por AppId + senha, JWT no esquema SistemaCliente.
public class SistemaCliente : EntityBase
{
    public Guid AppId { get; set; } = Guid.NewGuid();
    public string Nome { get; set; } = string.Empty;
    public string Descricao { get; set; } = string.Empty;
    public string Senha { get; set; } = string.Empty;
    public StatusSistemaCliente Status { get; set; } = StatusSistemaCliente.Indefinido;
}
```

```csharp
namespace {NomeApi}.Domain.Entities;

// O valor entregue ao cliente nunca é gravado: só o hash SHA-256 (hex). Um vazamento da tabela não permite
// renovar sessões. A cada uso o token é revogado e substituído (rotação); usar um revogado revoga a família.
public class RefreshToken : EntityBase
{
    public string ValorHash { get; set; } = string.Empty;
    public Guid IdUsuario { get; set; }
    public Usuario Usuario { get; set; } = default!;
    public DateTime ExpiraEmUtc { get; set; }
    public DateTime? RevogadoEmUtc { get; set; }
    public Guid? IdSubstituto { get; set; }

    public bool EstaAtivo(DateTime agoraUtc) => RevogadoEmUtc is null && ExpiraEmUtc > agoraUtc;
}
```

```csharp
namespace {NomeApi}.Domain.Entities;

// Outbox do e-mail de ativação: o use case só grava; o job envia e registra a tentativa.
public class TokenAtivacao : EntityBase
{
    public string Valor { get; set; } = string.Empty;
    public DateTime BaseExpiracaoUtc { get; set; } = DateTime.UtcNow;
    public Guid IdUsuario { get; set; }
    public Usuario Usuario { get; set; } = default!;
    public bool EmailEnviado { get; set; }
    public int TentativasEnvioEmail { get; set; }
    public DateTime? UltimaTentativaEnvioEmailUtc { get; set; }
    public string? ErroEnvioEmail { get; set; }
}
```

`TokenNovaSenha` é idêntica (mesmas propriedades), em arquivo próprio. `BaseExpiracaoUtc` é separada de `DataCriacaoUtc` porque "renovar ativação" reinicia a validade sem trocar o registro.

```csharp
namespace {NomeApi}.Domain.Entities;

public class AuditoriaSeguranca : EntityBase
{
    public string Evento { get; set; } = string.Empty;   // "401 Unauthorized", "403 Forbidden", "429 TooManyRequests"
    public string? Usuario { get; set; }
    public string? EnderecoIp { get; set; }
    public string? Caminho { get; set; }
    public string? Metodo { get; set; }
    public string? Detalhes { get; set; }                // request/response com senhas e tokens mascarados
}
```

## Enums

**Todo enum começa com `Indefinido`** (valor 0). Sem isso, uma propriedade não preenchida ou um texto inválido vira silenciosamente o primeiro valor "de verdade" (ex.: `Ativo`). Os enums são gravados como texto ([infraestrutura.md](infraestrutura.md#configurações-por-entidade)), então reordenar não corrompe dados.

```csharp
namespace {NomeApi}.Domain.Enums;

public enum StatusUsuario { Indefinido, Inativo, Ativo, Ausente, Suspenso, Excluido }

public enum StatusSistemaCliente { Indefinido, Inativo, Ativo }
```

```csharp
using {NomeApi}.Domain.Extension;

namespace {NomeApi}.Domain.Enums;

public static class EnumUtil
{
    public static bool TextoEnumValido<T>(string? texto, List<string>? removerEstes = null) where T : struct, Enum
    {
        if (string.IsNullOrWhiteSpace(texto) || !Enum.TryParse<T>(texto.Trim(), true, out var valor))
            return false;

        // Enum.TryParse aceita números ("2"): só nomes declarados valem.
        if (!Enum.IsDefined(valor) || int.TryParse(texto, out _))
            return false;

        return removerEstes is null || !removerEstes.Contains(valor.ToString(), StringComparer.OrdinalIgnoreCase);
    }

    public static T ConverterTextoParaEnum<T>(string? texto) where T : struct, Enum =>
        TextoEnumValido<T>(texto) ? Enum.Parse<T>(texto!.Trim(), true) : default;

    public static List<string> PegarListaNomesEnum<T>(List<string>? removerEstes = null) where T : struct, Enum
    {
        var remover = new HashSet<string>(removerEstes ?? [], StringComparer.OrdinalIgnoreCase);
        return Enum.GetNames<T>().Where(nome => !remover.Contains(nome)).ToList();
    }

    public static string PegarNomesEnumSeparadosPorVirgula<T>(List<string>? removerEstes = null) where T : struct, Enum =>
        PegarListaNomesEnum<T>(removerEstes).ListaSeparadaPorVirgula();

    public static List<T> PegarListaEnum<T>(List<T>? removerEstes = null) where T : struct, Enum =>
        Enum.GetValues<T>().Where(valor => removerEstes is null || !removerEstes.Contains(valor)).ToList();
}
```

```csharp
namespace {NomeApi}.Domain.Extension;

public static class EnumerableExtension
{
    public static string ListaSeparadaPorVirgula(this IEnumerable<string> lista) => string.Join(", ", lista);

    public static bool ListaNulaOuVazia(this IEnumerable<string>? lista) =>
        lista is null || !lista.Any(item => !string.IsNullOrWhiteSpace(item));
}
```

## Constantes

Nomes de perfil e permissão são dados (seed) e também código (atributos). Centralizar evita o 403 eterno causado por um acento diferente entre o seed e o atributo.

```csharp
namespace {NomeApi}.Domain.Constantes;

public static class NomesPerfis
{
    public const string Administrador = "Administrador";
}

public static class NomesPermissoes
{
    public const string CadastroUsuarios = "Cadastro de Usuários";
    public const string CadastroOrganizacoes = "Cadastro de Organizações";
    public const string CadastroSistemasCliente = "Cadastro de Sistemas Cliente";
    // Novas permissões entram aqui e no seed (crud.md)
}
```

## Opções de configuração

POCOs em `Domain/Configuracoes`, ligados por Options pattern na Infrastructure ([infraestrutura.md](infraestrutura.md#options-pattern)). Ficam no Domain para Application e Infrastructure usarem sem referência cruzada. Cada uma declara a própria seção.

```csharp
namespace {NomeApi}.Domain.Configuracoes;

public class JwtOptions
{
    public string ChaveAssinatura { get; set; } = string.Empty;   // >= 32 bytes, só em user-secrets/variável de ambiente
    public string Emissor { get; set; } = string.Empty;
    public string Audiencia { get; set; } = string.Empty;
    public uint TempoValidadeMinutos { get; set; } = 15;
}

public sealed class JwtUsuarioOptions : JwtOptions { public const string Secao = "Configuracoes:JwtUsuario"; }

public sealed class JwtSistemaClienteOptions : JwtOptions { public const string Secao = "Configuracoes:JwtSistemaCliente"; }

public sealed class TokensFluxoOptions
{
    public const string Secao = "Configuracoes:TokensFluxo";
    public uint RefreshTokenDias { get; set; } = 7;
    public uint TokenAtivacaoHoras { get; set; } = 12;
    public uint TokenNovaSenhaHoras { get; set; } = 1;
    public int MaximoTentativasEnvioEmail { get; set; } = 5;
}

public sealed class TokensAplicacaoOptions
{
    public const string Secao = "Configuracoes:TokensAplicacao";
    public string[] TokensPermitidos { get; set; } = [];
    public string TokenHealthCheck { get; set; } = string.Empty;
}

public sealed class FrontOptions
{
    public const string Secao = "Configuracoes:Front";
    public string Url { get; set; } = string.Empty;
    public string NomeSistema { get; set; } = string.Empty;
}

public sealed class LimpezaOptions
{
    public const string Secao = "Configuracoes:Limpeza";
    public uint AuditoriaSegurancaDias { get; set; } = 15;
    public uint ArquivosLogDias { get; set; } = 10;
    public uint TokensDias { get; set; } = 30;
}

public sealed class AdministradorInicialOptions
{
    public const string Secao = "Configuracoes:AdministradorInicial";
    public string Nome { get; set; } = "Administrador";
    public string Email { get; set; } = string.Empty;
    public string Cpf { get; set; } = string.Empty;
    public string Senha { get; set; } = string.Empty;        // só em user-secrets/variável de ambiente
    public string NomeOrganizacao { get; set; } = string.Empty;
}

public sealed class EmailOptions
{
    public const string Secao = "Configuracoes:Email";
    public string Provedor { get; set; } = "Fake";            // "Fake" | "MailerSend"
    public string UrlApi { get; set; } = string.Empty;
    public string UrlApiQuota { get; set; } = string.Empty;
    public string Token { get; set; } = string.Empty;
    public string RemetenteEmailPadrao { get; set; } = string.Empty;
    public string RemetenteNomePadrao { get; set; } = string.Empty;
}

public sealed class RabbitMqOptions
{
    public const string Secao = "Configuracoes:RabbitMq";
    public bool Habilitado { get; set; }
    public string Host { get; set; } = string.Empty;
    public int Porta { get; set; } = 5672;
    public string Usuario { get; set; } = string.Empty;
    public string Senha { get; set; } = string.Empty;
    public string NomeFila { get; set; } = string.Empty;
}

public sealed class ArmazenamentoArquivosOptions
{
    public const string Secao = "Configuracoes:ArmazenamentoArquivos";
    public string Pasta { get; set; } = "arquivos";
    public long TamanhoMaximoBytes { get; set; } = 10 * 1024 * 1024;
}
```

## Repositórios

Interfaces em `Domain/Repositories`. **Toda** operação async recebe `CancellationToken` por último. Escrita não faz commit: quem confirma é o `IUnitOfWork`, chamado pelo use case.

```csharp
namespace {NomeApi}.Domain.Repositories;

public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken cancellationToken);
}

// Executa de forma assíncrona um IQueryable montado na Application, que não conhece o EF Core.
// Sem isto a Application chamaria .ToList()/.Count() síncronos e bloquearia threads do pool.
public interface IExecutorConsulta
{
    Task<List<T>> ListarAsync<T>(IQueryable<T> consulta, CancellationToken cancellationToken);
    Task<long> ContarAsync<T>(IQueryable<T> consulta, CancellationToken cancellationToken);
}
```

```csharp
using {NomeApi}.Domain.Entities;

namespace {NomeApi}.Domain.Repositories;

public interface IUsuarioRepository
{
    Task Adicionar(Usuario usuario, CancellationToken cancellationToken);
    Task<bool> ExisteUsuarioComEmail(string email, CancellationToken cancellationToken);
    Task<bool> ExisteOutroUsuarioComEmail(string email, Guid idUsuario, CancellationToken cancellationToken);
    Task<bool> ExisteUsuarioComCpf(string cpf, Guid idOrganizacao, CancellationToken cancellationToken);
    Task<bool> ExisteOutroUsuarioComCpf(string cpf, Guid idOrganizacao, Guid idUsuario, CancellationToken cancellationToken);
    Task<bool> ExisteUsuarioAptoComId(Guid id, CancellationToken cancellationToken);
    Task<Usuario?> PegarUsuarioAptoPorEmail(string email, CancellationToken cancellationToken);
    Task<Usuario?> PegarUsuarioAptoComAcessosPorId(Guid id, CancellationToken cancellationToken);   // sem tracking
    Task<Usuario?> PegarUsuarioPorId(Guid id, CancellationToken cancellationToken);                 // com tracking, para alterar
    Task<Usuario?> PegarUsuarioPorId(Guid id, Guid idOrganizacao, CancellationToken cancellationToken);
    Task<IList<Usuario>> PegarUsuariosInativosSemTokenAtivacao(CancellationToken cancellationToken);
    Task RemoverTodosTokensDoUsuario(Guid idUsuario, CancellationToken cancellationToken);
    IQueryable<Usuario> AsQueryable();                       // sem tracking, sem excluídos — só administrador
    IQueryable<Usuario> AsQueryable(Guid idOrganizacao);     // sem tracking, sem excluídos, da organização
}

public interface IOrganizacaoRepository
{
    Task Adicionar(Organizacao organizacao, CancellationToken cancellationToken);
    void Remover(Organizacao organizacao);
    Task<Organizacao?> PegarOrganizacaoPorId(Guid id, CancellationToken cancellationToken);
    Task<Organizacao?> PegarOrganizacaoPorNome(string nome, CancellationToken cancellationToken);
    Task<bool> ExisteOrganizacaoComNome(string nome, CancellationToken cancellationToken);
    Task<bool> ExisteOutraOrganizacaoComNome(string nome, Guid idOrganizacao, CancellationToken cancellationToken);
    Task<IList<string>> PegarNomesExistentes(IList<string> nomes, CancellationToken cancellationToken);   // cadastro em lote
    Task<bool> PossuiUsuarios(Guid idOrganizacao, CancellationToken cancellationToken);
    IQueryable<Organizacao> AsQueryable();
}

public interface ISistemaClienteRepository
{
    Task Adicionar(SistemaCliente sistemaCliente, CancellationToken cancellationToken);
    void Remover(SistemaCliente sistemaCliente);
    Task<SistemaCliente?> PegarSistemaClientePorId(Guid id, CancellationToken cancellationToken);
    Task<SistemaCliente?> PegarSistemaClienteAtivoPorAppId(Guid appId, CancellationToken cancellationToken);
    Task<bool> ExisteSistemaClienteAtivoComId(Guid id, CancellationToken cancellationToken);
    IQueryable<SistemaCliente> AsQueryable();
}

public interface IPerfilAcessoRepository
{
    Task<IList<PerfilAcesso>> PegarPorNomes(IList<string> nomes, CancellationToken cancellationToken);
}

public interface IPermissaoRepository
{
    Task<IList<Permissao>> PegarPorNomes(IList<string> nomes, CancellationToken cancellationToken);
}

public interface IRefreshTokenRepository
{
    Task Adicionar(RefreshToken refreshToken, CancellationToken cancellationToken);
    Task<RefreshToken?> PegarPorHash(string valorHash, CancellationToken cancellationToken);        // com Usuario
    Task RevogarTodosDoUsuario(Guid idUsuario, DateTime agoraUtc, CancellationToken cancellationToken);
    Task<int> ApagarVencidosAntesDe(DateTime limiteUtc, CancellationToken cancellationToken);
}

public interface ITokenAtivacaoRepository
{
    Task Adicionar(TokenAtivacao tokenAtivacao, CancellationToken cancellationToken);
    Task<TokenAtivacao?> PegarPorValor(string valor, CancellationToken cancellationToken);          // com Usuario
    Task<TokenAtivacao?> PegarPorUsuario(Guid idUsuario, CancellationToken cancellationToken);
    Task<IList<TokenAtivacao>> PegarPendentesDeEnvio(DateTime criadosApos, int maximoTentativas, CancellationToken cancellationToken); // com Usuario.Organizacao
    Task RemoverDoUsuario(Guid idUsuario, CancellationToken cancellationToken);
}

// ITokenNovaSenhaRepository: mesmos métodos, com TokenNovaSenha.

public interface IAuditoriaSegurancaRepository
{
    Task Adicionar(AuditoriaSeguranca auditoria, CancellationToken cancellationToken);
    Task<int> ApagarAnterioresA(DateTime limiteUtc, CancellationToken cancellationToken);
}
```

(Uma interface por arquivo.)

## Serviços

Interfaces em `Domain/Services/<Area>` e `Domain/Security/<Area>`. Implementações na Infrastructure ([infraestrutura.md](infraestrutura.md), [seguranca.md](seguranca.md), [jobs-mensageria-email.md](jobs-mensageria-email.md)).

```csharp
namespace {NomeApi}.Domain.Services.UsuarioLogado;

public interface IUsuarioLogadoService
{
    // Id do claim "sub" do JWT já validado pelo filtro de autenticação. Nulo fora de uma requisição autenticada.
    Guid? IdUsuario();
    Task<Usuario> PegarUsuarioLogadoAtivo(CancellationToken cancellationToken);   // com perfis, permissões e organização
}
```

```csharp
namespace {NomeApi}.Domain.Services.Tenant;

// Organização da requisição atual. Definida pelo filtro [UsuarioAutenticado]; lida pelo DbContext no filtro global.
public interface ITenantAtual
{
    Guid? IdOrganizacao { get; }
    void Definir(Guid idOrganizacao);
}
```

```csharp
namespace {NomeApi}.Domain.Services.Acesso;

public interface IAcessoService
{
    Task<bool> UsuarioTemPermissaoAsync(Guid idUsuario, string nomePermissao, CancellationToken cancellationToken);
    Task<bool> UsuarioAdministradorAsync(Guid idUsuario, CancellationToken cancellationToken);
}
```

```csharp
namespace {NomeApi}.Domain.Security.Criptografia;

public interface IEncriptadorSenha
{
    string Encriptar(string senha);
    bool SenhaValida(string senha, string senhaEncriptada);
    // Gasta o mesmo tempo de uma verificação real; usado quando o usuário não existe (evita enumerar e-mails por tempo).
    void SimularVerificacao(string senha);
}
```

```csharp
namespace {NomeApi}.Domain.Security.Credenciais;

public interface IGeradorToken
{
    string GerarToken(int tamanhoEmBytes = 32);        // base64url, criptograficamente aleatório
    string CalcularHash(string valor);                 // SHA-256 em hex minúsculo
}

public interface IGeradorSenhaValida
{
    string GerarSenha(int tamanho = 12);
}
```

```csharp
namespace {NomeApi}.Domain.Security.Tokens;

public interface IGeradorTokenUsuario { string Gerar(Guid idUsuario); }

public interface IGeradorTokenSistemaCliente { string Gerar(Guid idSistemaCliente); }

public interface IGeradorRefreshToken
{
    // Valor para o cliente e o hash para gravar.
    (string Valor, RefreshToken Entidade) Gerar(Guid idUsuario);
    string CalcularHash(string valor);
}

public interface IGeradorTokenAtivacao
{
    uint TempoValidadeHoras { get; }
    string Gerar();
    bool TokenValido(TokenAtivacao tokenAtivacao);
}

public interface IGeradorTokenNovaSenha
{
    uint TempoValidadeHoras { get; }
    string Gerar();
    bool TokenValido(TokenNovaSenha tokenNovaSenha);
}
```

Não há "validador de token" no Domain: quem valida o JWT é o `JwtBearer` do ASP.NET Core ([seguranca.md](seguranca.md#jwt-bearer-com-dois-esquemas)).

```csharp
namespace {NomeApi}.Domain.Services.Email;

public interface IEnviarEmailService
{
    Task<RespostaEnvioEmail> EnviarEmailAsync(MensagemEmail mensagem, CancellationToken cancellationToken);
    Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken);
}

public sealed class MensagemEmail
{
    public string? RemetenteEmail { get; init; }
    public string? RemetenteNome { get; init; }
    public required string DestinatarioEmail { get; init; }
    public required string DestinatarioNome { get; init; }
    public required string Assunto { get; init; }
    public string? Modelo { get; init; }                         // id do template no provedor
    public string? Texto { get; init; }                          // usado quando não há modelo
    public Dictionary<string, string> Variaveis { get; init; } = [];
}

public sealed class RespostaEnvioEmail
{
    public bool Enviado { get; init; }
    public string Mensagem { get; init; } = string.Empty;
}
```

```csharp
namespace {NomeApi}.Domain.Services.Mensageria;

public interface IPublicarMensagemService
{
    Task PublicarAsync<T>(T mensagem, string? nomeFila = null, CancellationToken cancellationToken = default) where T : class;
    Task<bool> EstaDisponivelAsync(CancellationToken cancellationToken = default);
}
```

```csharp
namespace {NomeApi}.Domain.Services.Arquivos;

public interface IArmazenadorDeArquivoService
{
    Task<string> SalvarAsync(Stream conteudo, string nomeArquivo, CancellationToken cancellationToken);   // devolve o nome de armazenamento
    Task<Stream?> ObterAsync(string nomeArmazenamento, CancellationToken cancellationToken);
    Task RemoverAsync(string nomeArmazenamento, CancellationToken cancellationToken);
    bool EstaDisponivel();
}
```

```csharp
namespace {NomeApi}.Domain.Services.Auditoria;

public interface IAuditoriaSegurancaService
{
    Task RegistrarAsync(string evento, string? usuario, string? caminho, string? metodo, string? ip, string? detalhes, CancellationToken cancellationToken);
}
```

```csharp
using {NomeApi}.Domain.Dtos;

namespace {NomeApi}.Domain.Services.Jobs;

// Administra os jobs recorrentes. Implementado com o Hangfire na API; GerenciadorJobsDesabilitado quando o Hangfire não sobe.
public interface IGerenciadorJobs
{
    IList<InfoJob> Listar();
    bool Existe(string id);
    void Ativar(string id);
    void Desativar(string id);
    string Executar(string id);       // enfileira agora, mesmo desativado; devolve o id da execução
}
```

```csharp
namespace {NomeApi}.Domain.Dtos;

public sealed record InfoJob(
    string Id,
    string Descricao,
    string Cron,
    string FusoHorario,
    bool Ativo,
    DateTime? UltimaExecucaoUtc,
    string? SituacaoUltimaExecucao,
    DateTime? ProximaExecucaoUtc);
```

## Checklist do domínio

- [ ] Nenhum `using Microsoft.EntityFrameworkCore`/`Microsoft.AspNetCore` no Domain.
- [ ] Todo enum começa com `Indefinido`.
- [ ] Entidade de negócio com dados de cliente implementa `IEntidadeDaOrganizacao`.
- [ ] Nome de permissão/perfil só por `NomesPermissoes`/`NomesPerfis`.
- [ ] Interface de serviço externo tem `EstaDisponivel`/`EstaDisponivelAsync`.

# Testes

| Projeto | O quê | Dependências externas |
|---|---|---|
| `TestUtil` | Builders (Bogus), mocks (Moq), `MapperBuilder` | — |
| `UseCases.Test` | Cada use case isolado, com repositórios mockados | Nenhuma |
| `Validators.Test` | Cada regra de cada validator | Nenhuma |
| `WebApi.Test` | A API inteira em memória (`WebApplicationFactory`) contra um **PostgreSQL real em container** (Testcontainers) | Docker |
| `E2E.Test` | Fluxos de aceitação contra um ambiente publicado | O ambiente |

NUnit 4 (`Assert.That`, `Assert.ThrowsAsync`, `Assert.EnterMultipleScope`). Nomes: classe `{Operacao}{Entidade}Test` (ou `{Operacao}{Entidade}UseCaseTest`/`...ValidatorTest`), métodos **`Sucesso`**, **`Sucesso_<Variacao>`** e **`Erro_<Motivo>`** — o nome do teste que falhou já diz o cenário.

## Por que Testcontainers e não EF InMemory

**EF InMemory é proibido.** Ele não é um banco relacional e deixa passar justamente os bugs que importam aqui:
- não tem `citext` — o teste de "e-mail já existe com outra caixa" passa no InMemory e falha no PostgreSQL (ou o contrário);
- não valida índice único nem FK — o 409 por concorrência e o `REGISTRO_EM_USO` nunca acontecem;
- não executa `ExecuteUpdate`/`ExecuteDelete` (revogação de refresh token, limpezas);
- não roda as migrations — uma migration quebrada só aparece no deploy;
- traduz LINQ de outro jeito — consulta que o Npgsql não traduz passa no teste.

O SQLite em memória resolve parte disso, mas não tem `citext` nem o mesmo dialeto. Com o Testcontainers, o teste usa a mesma imagem do PostgreSQL de produção, as migrations reais e o seed real.

## TestUtil

```csharp
using Bogus;
using Bogus.Extensions.Brazil;

namespace TestUtil.Extensions;

public static class BogusExtensions
{
    public const string Localidade = "pt_BR";

    public static string CpfValido(this Faker faker) => faker.Person.Cpf(includeFormatSymbols: false);

    // Sufixo aleatório: os testes de integração compartilham o banco, e nomes/e-mails repetidos entre testes
    // davam "já existe" em teste que não tinha nada a ver com unicidade.
    public static string EmailUnico(this Faker faker) =>
        $"{faker.Internet.UserName().ToLowerInvariant()}.{faker.Random.AlphaNumeric(8)}@teste.com.br";

    public static string NomeUnico(this Faker faker, string prefixo) => $"{prefixo} {faker.Random.AlphaNumeric(10)}";

    public static string Telefone(this Faker faker) => faker.Phone.PhoneNumber("###########");
}
```

```csharp
using Bogus;
using {NomeApi}.Communication.Requests;
using TestUtil.Extensions;

namespace TestUtil.Requests;

public static class RequestCadastrarOrganizacaoBuilder
{
    public static RequestCadastrarOrganizacao Build() =>
        new Faker<RequestCadastrarOrganizacao>(BogusExtensions.Localidade)
            .RuleFor(request => request.Nome, faker => faker.NomeUnico(faker.Company.CompanyName()))
            .RuleFor(request => request.Descricao, faker => faker.Company.CatchPhrase())
            .RuleFor(request => request.RemetenteEmail, faker => faker.EmailUnico())
            .RuleFor(request => request.RemetenteNome, faker => faker.Company.CompanyName())
            .Generate();
}
```

```csharp
public static class RequestCadastrarUsuarioBuilder
{
    public static RequestCadastrarUsuario Build(string? idOrganizacao = null) =>
        new Faker<RequestCadastrarUsuario>(BogusExtensions.Localidade)
            .RuleFor(request => request.Nome, faker => faker.Person.FullName)
            .RuleFor(request => request.Email, faker => faker.EmailUnico())
            .RuleFor(request => request.Cpf, faker => faker.CpfValido())
            .RuleFor(request => request.Telefone, faker => faker.Telefone())
            .RuleFor(request => request.IdOrganizacao, _ => idOrganizacao)
            .RuleFor(request => request.PerfisAcesso, _ => [])
            .RuleFor(request => request.Permissoes, _ => [])
            .Generate();
}
```

Builders de entidade (`OrganizacaoBuilder`, `UsuarioBuilder`) seguem o mesmo padrão e aceitam parâmetros para o que o teste precisa fixar (status, organização, perfis).

```csharp
using {NomeApi}.Application.Mapeamento;
using MapearAuto;

namespace TestUtil.Mapeamento;

public static class MapperBuilder
{
    public static IMapper Build() => new MapperConfiguration(opcoes => opcoes.AddProfile(new AutoMapping())).CreateMapper();
}
```

```csharp
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Repositories;
using Moq;

namespace TestUtil.Repositories;

public sealed class OrganizacaoRepositoryBuilder
{
    private readonly Mock<IOrganizacaoRepository> _mock = new();

    public OrganizacaoRepositoryBuilder ExisteComNome(string nome)
    {
        _mock.Setup(repositorio => repositorio.ExisteOrganizacaoComNome(nome, It.IsAny<CancellationToken>())).ReturnsAsync(true);
        return this;
    }

    public OrganizacaoRepositoryBuilder PegarPorId(Organizacao organizacao)
    {
        _mock.Setup(repositorio => repositorio.PegarOrganizacaoPorId(organizacao.Id, It.IsAny<CancellationToken>())).ReturnsAsync(organizacao);
        return this;
    }

    public IOrganizacaoRepository Build() => _mock.Object;
}

public static class UnitOfWorkBuilder
{
    public static IUnitOfWork Build() => new Mock<IUnitOfWork>().Object;
}
```

- `IEncriptadorSenha` é **mockado** nos unitários: o BCrypt real com custo 13 leva ~0,5 s por chamada e deixaria a suíte lenta. O real é exercitado nos testes de integração.
- Mock sem `Setup` devolve `false`/`null`: o builder só configura o que o cenário precisa, e o resto é "não existe".

## UseCases.Test

```csharp
using {NomeApi}.Application.UseCases.Organizacao.Cadastrar;
using {NomeApi}.Exceptions;
using {NomeApi}.Exceptions.ExceptionsBase;
using TestUtil.Mapeamento;
using TestUtil.Repositories;
using TestUtil.Requests;

namespace UseCases.Test.Organizacao;

public sealed class CadastrarOrganizacaoUseCaseTest
{
    [Test]
    public async Task Sucesso()
    {
        var request = RequestCadastrarOrganizacaoBuilder.Build();

        var resposta = await CriarUseCase().Execute(request, CancellationToken.None);

        using (Assert.EnterMultipleScope())
        {
            Assert.That(resposta.Id, Is.Not.EqualTo(Guid.Empty));
            Assert.That(resposta.Nome, Is.EqualTo(request.Nome));
        }
    }

    [Test]
    public void Erro_NomeJaExiste()
    {
        var request = RequestCadastrarOrganizacaoBuilder.Build();
        var useCase = CriarUseCase(new OrganizacaoRepositoryBuilder().ExisteComNome(request.Nome!));

        var excecao = Assert.ThrowsAsync<ErrorOnValidationException>(() => useCase.Execute(request, CancellationToken.None));

        Assert.That(excecao!.PegarMensagensDeErro(), Is.EquivalentTo([ResourceMessagesException.NOME_DE_ORGANIZACAO_JA_EXISTE]));
    }

    [Test]
    public void Erro_NomeVazioEDescricaoVazia()
    {
        var request = RequestCadastrarOrganizacaoBuilder.Build();
        request.Nome = string.Empty;
        request.Descricao = null;

        var excecao = Assert.ThrowsAsync<ErrorOnValidationException>(() => CriarUseCase().Execute(request, CancellationToken.None));

        // Todos os erros de uma vez, não só o primeiro.
        // ThrowsAsync devolve T?: o "!" evita o CS8602 (se não lançar, o próprio ThrowsAsync já falhou o teste).
        Assert.That(excecao!.PegarMensagensDeErro(),
            Is.EquivalentTo([ResourceMessagesException.NOME_VAZIO, ResourceMessagesException.DESCRICAO_VAZIA]));
    }

    private static CadastrarOrganizacaoUseCase CriarUseCase(OrganizacaoRepositoryBuilder? repositorio = null) =>
        new((repositorio ?? new OrganizacaoRepositoryBuilder()).Build(), UnitOfWorkBuilder.Build(), MapperBuilder.Build());
}
```

- Compare a **lista inteira** de mensagens (`Is.EquivalentTo`), não `Contains`: um erro extra indevido passaria despercebido.
- Mensagem comparada pela chave do `.resx` (`ResourceMessagesException.X`), nunca pelo texto: corrigir uma vírgula na mensagem não quebra teste.
- Use case que commita: verifique com `Mock.Get(unitOfWork).Verify(u => u.CommitAsync(It.IsAny<CancellationToken>()), Times.Once)` no `Sucesso` e `Times.Never` nos erros.

### Mapeamento

```csharp
using {NomeApi}.Application.Mapeamento;
using MapearAuto;

namespace UseCases.Test.Mapeamento;

public sealed class AutoMappingTest
{
    // Falha quando um membro do destino não tem origem nem Ignore(): pega o campo novo esquecido no perfil.
    [Test]
    public void Sucesso_ConfiguracaoValida() =>
        Assert.DoesNotThrow(() => new MapperConfiguration(opcoes => opcoes.AddProfile(new AutoMapping())).AssertConfigurationIsValid());
}
```

## Validators.Test

Um teste por regra, partindo de um request válido do builder e quebrando só um campo:

```csharp
public sealed class CadastrarUsuarioValidatorTest
{
    [Test]
    public void Sucesso() =>
        Assert.That(new CadastrarUsuarioValidator().Validate(RequestCadastrarUsuarioBuilder.Build()).IsValid, Is.True);

    [TestCase(null)]
    [TestCase("")]
    [TestCase("   ")]
    public void Erro_EmailVazio(string? email)
    {
        var request = RequestCadastrarUsuarioBuilder.Build();
        request.Email = email;

        var resultado = new CadastrarUsuarioValidator().Validate(request);

        Assert.That(resultado.ToListErros(), Is.EquivalentTo([ResourceMessagesException.EMAIL_VAZIO]));
    }

    [TestCase("123.456.789-00")]
    [TestCase("11111111111")]
    [TestCase("1234")]
    public void Erro_CpfInvalido(string cpf) { /* mesmo padrão, CPF_INVALIDO */ }
}
```

`SenhaValidator`, `DataValidator` e `IdValidator` têm testes próprios com `TestCase` dos limites (7 e 8 caracteres, sem especial, data `31/02/2026`, `Guid.Empty`). Um teste confere que `IGeradorSenhaValida` gera senhas que passam no `SenhaValidator` (gere 100).

## WebApi.Test

### Fábrica

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;

namespace WebApi.Test.Infraestrutura;

public sealed class CustomWebApplicationFactory(string conexao) : WebApplicationFactory<Program>
{
    public const string TokenAplicacao = "token-de-aplicacao-dos-testes-com-mais-de-32-caracteres";
    public const string TokenHealthCheck = "token-de-health-check-dos-testes-com-mais-de-32-caracteres";
    public const string ChaveJwtUsuario = "chave-jwt-de-usuario-dos-testes-com-pelo-menos-32-bytes";
    public const string ChaveJwtSistemaCliente = "chave-jwt-de-sistema-cliente-dos-testes-com-32-bytes";
    public const string SenhaPadrao = "Senha@Teste123";
    public const string EmailAdministrador = "admin@teste.com.br";

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Test");

        // UseSetting (e não ConfigureAppConfiguration): o Program.cs lê parte da configuração durante o registro
        // dos serviços, antes de o ConfigureAppConfiguration da fábrica ser aplicado.
        builder.UseSetting("ConnectionStrings:Conexao", conexao);
        builder.UseSetting("Configuracoes:JwtUsuario:ChaveAssinatura", ChaveJwtUsuario);
        builder.UseSetting("Configuracoes:JwtSistemaCliente:ChaveAssinatura", ChaveJwtSistemaCliente);
        builder.UseSetting("Configuracoes:TokensAplicacao:TokensPermitidos:0", TokenAplicacao);
        builder.UseSetting("Configuracoes:TokensAplicacao:TokenHealthCheck", TokenHealthCheck);
        builder.UseSetting("Configuracoes:AdministradorInicial:Email", EmailAdministrador);
        builder.UseSetting("Configuracoes:AdministradorInicial:Cpf", "52998224725");
        builder.UseSetting("Configuracoes:AdministradorInicial:Senha", SenhaPadrao);
        builder.UseSetting("Configuracoes:Email:Provedor", "Fake");
        builder.UseSetting("Configuracoes:RabbitMq:Habilitado", "false");
        builder.UseSetting("Configuracoes:Jobs:Habilitado", "false");
        // No TestServer não há IP remoto: todas as requisições cairiam na mesma partição do rate limit por IP.
        builder.UseSetting("Configuracoes:RateLimit:Global", "100000");
        builder.UseSetting("Configuracoes:RateLimit:PorIp", "100000");
        builder.UseSetting("Configuracoes:RateLimit:Autenticacao", "100000");
    }
}
```

### Container único para a suíte

```csharp
using Testcontainers.PostgreSql;
using WebApi.Test.Infraestrutura;

namespace WebApi.Test;

// No namespace raiz do projeto: o [SetUpFixture] vale para todos os testes deste namespace e dos internos.
[SetUpFixture]
public sealed class AmbienteTeste
{
    private static PostgreSqlContainer _container = null!;

    public static CustomWebApplicationFactory Fabrica { get; private set; } = null!;
    public static DadosTeste Dados { get; private set; } = null!;

    [OneTimeSetUp]
    public async Task Iniciar()
    {
        // Mesma versão de PostgreSQL da produção. Um container para a suíte inteira: subir um por classe
        // custava ~3 s cada e multiplicava o tempo da suíte.
        _container = new PostgreSqlBuilder("postgres:17-alpine").Build();
        await _container.StartAsync();

        Fabrica = new CustomWebApplicationFactory(_container.GetConnectionString());
        _ = Fabrica.Server;                               // sobe a API: migrations e seed reais
        Dados = await DadosTeste.Criar(Fabrica.Services);
    }

    [OneTimeTearDown]
    public async Task Encerrar()
    {
        await Fabrica.DisposeAsync();
        await _container.DisposeAsync();
    }
}
```

### Dados pré-criados

```csharp
using {NomeApi}.Domain.Constantes;
using {NomeApi}.Domain.Enums;
using {NomeApi}.Domain.Security.Criptografia;
using {NomeApi}.Infrastructure.DataAccess;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
// Alias obrigatório: os testes ficam em WebApi.Test.Organizacao, WebApi.Test.Usuario...; dentro de WebApi.Test.*
// o nome "Organizacao" resolve para o namespace de teste antes do using (CS0118).
using Entidades = {NomeApi}.Domain.Entities;

namespace WebApi.Test.Infraestrutura;

public enum PerfilTeste { Administrador, ComPermissao, SemPermissao, OutraOrganizacao, Inativo }

public sealed class DadosTeste
{
    public required Entidades.Organizacao OrganizacaoA { get; init; }
    public required Entidades.Organizacao OrganizacaoB { get; init; }
    public required IReadOnlyDictionary<PerfilTeste, Entidades.Usuario> Usuarios { get; init; }
    public required Entidades.SistemaCliente SistemaCliente { get; init; }

    public static async Task<DadosTeste> Criar(IServiceProvider servicos)
    {
        await using var escopo = servicos.CreateAsyncScope();
        var dbContext = escopo.ServiceProvider.GetRequiredService<{NomeApi}DbContext>();
        var senha = escopo.ServiceProvider.GetRequiredService<IEncriptadorSenha>().Encriptar(CustomWebApplicationFactory.SenhaPadrao);

        var organizacaoA = OrganizacaoBuilder.Build();
        var organizacaoB = OrganizacaoBuilder.Build();
        var cadastroUsuarios = await dbContext.Permissoes.FirstAsync(p => p.Nome == NomesPermissoes.CadastroUsuarios);

        var usuarios = new Dictionary<PerfilTeste, Entidades.Usuario>
        {
            [PerfilTeste.Administrador] = await dbContext.Usuarios.Include(u => u.Organizacao)
                .FirstAsync(u => u.Email == CustomWebApplicationFactory.EmailAdministrador),   // criado pelo seed
            [PerfilTeste.ComPermissao] = UsuarioBuilder.Build(organizacaoA, senha, permissoes: [cadastroUsuarios]),
            [PerfilTeste.SemPermissao] = UsuarioBuilder.Build(organizacaoA, senha),
            [PerfilTeste.OutraOrganizacao] = UsuarioBuilder.Build(organizacaoB, senha, permissoes: [cadastroUsuarios]),
            [PerfilTeste.Inativo] = UsuarioBuilder.Build(organizacaoA, senha: null, status: StatusUsuario.Inativo)
        };

        var sistemaCliente = SistemaClienteBuilder.Build(senha);

        dbContext.Organizacoes.AddRange(organizacaoA, organizacaoB);
        dbContext.Usuarios.AddRange(usuarios.Where(u => u.Key != PerfilTeste.Administrador).Select(u => u.Value));
        dbContext.SistemasCliente.Add(sistemaCliente);
        await dbContext.SaveChangesAsync();

        return new DadosTeste { OrganizacaoA = organizacaoA, OrganizacaoB = organizacaoB, Usuarios = usuarios, SistemaCliente = sistemaCliente };
    }
}
```

A mesma colisão vale em `UseCases.Test` e em qualquer projeto de teste com pastas por entidade: arquivo em `*.Test.Organizacao`/`*.Test.Usuario` que usa a entidade declara `using Entidades = {NomeApi}.Domain.Entities;` e escreve `Entidades.Usuario`, como a Application já faz.

Os testes **não apagam o banco** entre si: cada um cria os próprios dados com nomes únicos (`NomeUnico`, `EmailUnico`) e usa os pré-criados só para ler ou autenticar. Teste que altera um pré-criado (suspender, trocar senha) cria o próprio usuário. Assim a ordem de execução não importa.

### Base dos testes

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text;
using System.Text.Json;
using {NomeApi}.Domain.Security.Tokens;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace WebApi.Test.Infraestrutura;

public abstract class WebApiTestBase
{
    protected static DadosTeste Dados => AmbienteTeste.Dados;

    protected HttpClient Cliente { get; private set; } = null!;

    [SetUp]
    public void CriarCliente()
    {
        Cliente = AmbienteTeste.Fabrica.CreateClient();
        Cliente.DefaultRequestHeaders.Add("x-app-token", CustomWebApplicationFactory.TokenAplicacao);
    }

    [TearDown]
    public void DescartarCliente() => Cliente.Dispose();

    protected Task<HttpResponseMessage> Post(string rota, object? corpo, string? token = null) => Enviar(HttpMethod.Post, rota, corpo, token);
    protected Task<HttpResponseMessage> Put(string rota, object? corpo, string? token = null) => Enviar(HttpMethod.Put, rota, corpo, token);
    protected Task<HttpResponseMessage> Get(string rota, string? token = null) => Enviar(HttpMethod.Get, rota, null, token);
    protected Task<HttpResponseMessage> Delete(string rota, string? token = null) => Enviar(HttpMethod.Delete, rota, null, token);

    // Token gerado direto pelo gerador da API (mais rápido que logar a cada teste); o login tem testes próprios.
    protected static string Token(PerfilTeste perfil) =>
        AmbienteTeste.Fabrica.Services.GetRequiredService<IGeradorTokenUsuario>().Gerar(Dados.Usuarios[perfil].Id);

    protected static string TokenExpirado(PerfilTeste perfil) => new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
    {
        Issuer = "{NomeApi}",
        Audience = "{NomeApi}.Usuario",
        Claims = new Dictionary<string, object> { [JwtRegisteredClaimNames.Sub] = Dados.Usuarios[perfil].Id.ToString() },
        IssuedAt = DateTime.UtcNow.AddMinutes(-30),
        NotBefore = DateTime.UtcNow.AddMinutes(-30),
        Expires = DateTime.UtcNow.AddMinutes(-5),          // além do ClockSkew de 30 s
        SigningCredentials = new SigningCredentials(
            new SymmetricSecurityKey(Encoding.UTF8.GetBytes(CustomWebApplicationFactory.ChaveJwtUsuario)), SecurityAlgorithms.HmacSha256)
    });

    protected static async Task<T> Ler<T>(HttpResponseMessage resposta) =>
        (await resposta.Content.ReadFromJsonAsync<T>(JsonSerializerOptions.Web))!;

    private async Task<HttpResponseMessage> Enviar(HttpMethod metodo, string rota, object? corpo, string? token)
    {
        using var requisicao = new HttpRequestMessage(metodo, rota);
        if (corpo is not null)
            requisicao.Content = JsonContent.Create(corpo);
        if (token is not null)
            requisicao.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return await Cliente.SendAsync(requisicao);
    }
}
```

### Exemplo de teste de endpoint

```csharp
using System.Net;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Exceptions;
using TestUtil.Requests;
using WebApi.Test.Infraestrutura;

namespace WebApi.Test.Organizacao;

public sealed class CadastrarOrganizacaoTest : WebApiTestBase
{
    private const string Rota = "organizacao";

    [Test]
    public async Task Sucesso()
    {
        var request = RequestCadastrarOrganizacaoBuilder.Build();

        var resposta = await Post(Rota, request, Token(PerfilTeste.Administrador));

        Assert.That(resposta.StatusCode, Is.EqualTo(HttpStatusCode.Created));
        var organizacao = await Ler<ResponseOrganizacao>(resposta);
        using (Assert.EnterMultipleScope())
        {
            Assert.That(organizacao.Nome, Is.EqualTo(request.Nome));
            Assert.That(resposta.Headers.Location, Is.Not.Null);
        }
    }

    [Test]
    public async Task Erro_SemToken()
    {
        var resposta = await Post(Rota, RequestCadastrarOrganizacaoBuilder.Build());

        Assert.That(resposta.StatusCode, Is.EqualTo(HttpStatusCode.Unauthorized));
        Assert.That((await Ler<ResponseErro>(resposta)).MensagensDeErro, Is.EquivalentTo([ResourceMessagesException.SEM_TOKEN]));
    }

    [Test]
    public async Task Erro_TokenExpirado()
    {
        var resposta = await Post(Rota, RequestCadastrarOrganizacaoBuilder.Build(), TokenExpirado(PerfilTeste.Administrador));

        var erro = await Ler<ResponseErro>(resposta);
        using (Assert.EnterMultipleScope())
        {
            Assert.That(resposta.StatusCode, Is.EqualTo(HttpStatusCode.Unauthorized));
            Assert.That(erro.TokenEstaExpirado, Is.True);
        }
    }

    [Test]
    public async Task Erro_SemPermissao()
    {
        var resposta = await Post(Rota, RequestCadastrarOrganizacaoBuilder.Build(), Token(PerfilTeste.SemPermissao));

        Assert.That(resposta.StatusCode, Is.EqualTo(HttpStatusCode.Forbidden));
    }

    [Test]
    public async Task Erro_NomeJaExiste()
    {
        var request = RequestCadastrarOrganizacaoBuilder.Build();
        request.Nome = Dados.OrganizacaoA.Nome.ToUpperInvariant();   // citext: outra caixa também é repetido

        var resposta = await Post(Rota, request, Token(PerfilTeste.Administrador));

        Assert.That(resposta.StatusCode, Is.EqualTo(HttpStatusCode.BadRequest));
        Assert.That((await Ler<ResponseErro>(resposta)).MensagensDeErro,
            Is.EquivalentTo([ResourceMessagesException.NOME_DE_ORGANIZACAO_JA_EXISTE]));
    }
}
```

## Casos obrigatórios

### Por use case (UseCases.Test)

| Caso | Exemplo |
|---|---|
| `Sucesso` | Resposta correta e `CommitAsync` uma vez |
| Um `Erro_` por regra de validação | `Erro_NomeVazio`, `Erro_CpfInvalido`, `Erro_StatusInvalido` |
| Vários erros juntos | `Erro_NomeVazioEDescricaoVazia` (prova a validação acumulada) |
| Um `Erro_` por regra de banco | `Erro_NomeJaExiste`, `Erro_NaoEncontrado`, `Erro_PerfisNaoEncontrados` |
| Regras de acesso dentro do use case | `Erro_AlterarOutroUsuarioSemPermissao`, `Erro_ConcederPermissaoQueNaoPossui`, `Erro_AutoExclusao` |

### Por endpoint (WebApi.Test)

| Caso | Status esperado |
|---|---|
| `Sucesso` | 200/201/204 e o corpo |
| `Erro_SemToken` | 401 `SEM_TOKEN` |
| `Erro_TokenExpirado` | 401 com `TokenEstaExpirado = true` |
| `Erro_SemPermissao` | 403 (quando o endpoint exige permissão) |
| `Erro_OutraOrganizacao` | **404** em toda entidade de organização (prova o filtro de tenant) |
| `Erro_IdInvalido` / `Erro_NaoEncontrado` | 400 `ID_INVALIDO` / 404 |
| Validação principal | 400 com a lista de mensagens |
| Pesquisa: `Sucesso_ListaVazia` | 200 com `Resultados` vazio |
| Pesquisa: `Sucesso_SomenteDaOrganizacao` | Não traz dados da outra organização, mesmo com `$filter` sem restrição |
| Pesquisa: `Erro_TopAcimaDoMaximo` | 400 `PARAMETROS_PESQUISA_INVALIDOS` |
| Pesquisa: `Sucesso_Filtro` | Valor do `$filter` com `'` dobrado e a expressão em `Uri.EscapeDataString` (nomes do Bogus têm `'` e `&`, que quebravam o literal OData ou a query string de forma intermitente) |
| Lote: `Sucesso_Parcial` | 200 com `Resultado = SucessoParcial` |

Uma vez por API (não por endpoint): `Erro_SemTokenAplicacao` (401), `Sucesso_HealthLiveSemToken`, refresh token com reuso (revoga todos), login com usuário inexistente e com senha errada devolvendo a **mesma** mensagem, nova senha com e-mail inexistente respondendo 200.

## E2E.Test

Fluxos completos contra um ambiente publicado (homologação), por HTTP, usando os DTOs do Communication:

- Configuração em `appsettings.E2E.json` (URL base) + variáveis de ambiente para os segredos (`E2E__TokenAplicacao`, `E2E__SenhaAdministrador`).
- **Sem configuração, o teste é ignorado** (`Assert.Ignore("E2E não configurado")` no `[OneTimeSetUp]`): `dotnet test` na máquina do desenvolvedor e no CI comum não falha por falta de ambiente.
- Os dados criados usam prefixo identificável (`E2E-` + data) para limpeza.
- Rodar só eles: `dotnet test tests/E2E.Test`.

## Checklist de testes

- [ ] Nenhuma referência a `Microsoft.EntityFrameworkCore.InMemory`.
- [ ] Um container PostgreSQL por suíte (`[SetUpFixture]` no namespace raiz), migrations e seed reais.
- [ ] Configuração da fábrica por `UseSetting`; jobs, RabbitMQ e e-mail real desligados; rate limit alto.
- [ ] Dados únicos por teste; testes independentes da ordem.
- [ ] Mensagens comparadas pela chave do `.resx` e pela lista inteira.
- [ ] `AssertConfigurationIsValid` do perfil de mapeamento.
- [ ] Casos obrigatórios de use case e de endpoint cobertos, incluindo `Erro_OutraOrganizacao`.

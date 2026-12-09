# Infraestrutura

Projeto `{NomeApi}.Infrastructure`: implementa as interfaces do Domain com EF Core 10 + Npgsql, e os serviços (segurança em [seguranca.md](seguranca.md), e-mail e mensageria em [jobs-mensageria-email.md](jobs-mensageria-email.md)).

## DbContext

```csharp
using System.Reflection;
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Services.Tenant;
using Microsoft.EntityFrameworkCore;

namespace {NomeApi}.Infrastructure.DataAccess;

public sealed class {NomeApi}DbContext(DbContextOptions<{NomeApi}DbContext> options, ITenantAtual tenantAtual) : DbContext(options)
{
    public DbSet<Organizacao> Organizacoes { get; set; }
    public DbSet<Usuario> Usuarios { get; set; }
    public DbSet<PerfilAcesso> PerfisAcesso { get; set; }
    public DbSet<Permissao> Permissoes { get; set; }
    public DbSet<SistemaCliente> SistemasCliente { get; set; }
    public DbSet<RefreshToken> RefreshTokens { get; set; }
    public DbSet<TokenAtivacao> TokensAtivacao { get; set; }
    public DbSet<TokenNovaSenha> TokensNovaSenha { get; set; }
    public DbSet<AuditoriaSeguranca> AuditoriasSeguranca { get; set; }

    // Lido pelo filtro global a cada consulta. Precisa ser membro do DbContext: o EF parametriza membros do
    // contexto por instância; uma variável capturada no OnModelCreating ficaria congelada no primeiro valor.
    internal Guid? IdOrganizacaoAtual => tenantAtual.IdOrganizacao;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasPostgresExtension("citext");
        modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());

        AplicarCitextNosTextos(modelBuilder);
        AplicarFiltroDeOrganizacao(modelBuilder);
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        PreencherOrganizacao();
        return await base.SaveChangesAsync(cancellationToken);
    }

    // citext em todo texto que a configuração da entidade não tipou: comparação e índice único sem diferenciar
    // maiúsculas ("Joao@x.com" e "joao@x.com" eram dois usuários). Valores de token, hash e senha são tipados
    // como "text" na configuração, porque ali maiúscula e minúscula são caracteres diferentes.
    private static void AplicarCitextNosTextos(ModelBuilder modelBuilder)
    {
        var propriedades = modelBuilder.Model.GetEntityTypes()
            .SelectMany(entidade => entidade.GetProperties())
            .Where(propriedade => propriedade.ClrType == typeof(string) && propriedade.GetColumnType() is null);

        foreach (var propriedade in propriedades)
            propriedade.SetColumnType("citext");
    }

    private void AplicarFiltroDeOrganizacao(ModelBuilder modelBuilder)
    {
        var metodo = typeof({NomeApi}DbContext).GetMethod(nameof(FiltrarPorOrganizacao), BindingFlags.NonPublic | BindingFlags.Instance)!;

        var entidades = modelBuilder.Model.GetEntityTypes()
            .Where(entidade => typeof(IEntidadeDaOrganizacao).IsAssignableFrom(entidade.ClrType) && entidade.BaseType is null);

        foreach (var entidade in entidades)
            metodo.MakeGenericMethod(entidade.ClrType).Invoke(this, [modelBuilder]);
    }

    // Fechado por padrão: sem tenant definido (IdOrganizacaoAtual nulo) a consulta não retorna nada.
    // Um job ou endpoint que esqueça de definir o tenant falha "vazio", nunca vaza dados de todas as organizações.
    private void FiltrarPorOrganizacao<TEntidade>(ModelBuilder modelBuilder) where TEntidade : class, IEntidadeDaOrganizacao =>
        modelBuilder.Entity<TEntidade>().HasQueryFilter(
            FiltrosConsulta.Organizacao,
            entidade => IdOrganizacaoAtual != null && entidade.IdOrganizacao == IdOrganizacaoAtual);

    private void PreencherOrganizacao()
    {
        foreach (var entrada in ChangeTracker.Entries<IEntidadeDaOrganizacao>())
        {
            if (entrada.State == EntityState.Added && entrada.Entity.IdOrganizacao == Guid.Empty)
            {
                entrada.Entity.IdOrganizacao = IdOrganizacaoAtual
                    ?? throw new InvalidOperationException($"Inserção de {entrada.Entity.GetType().Name} sem organização: defina o tenant ou o IdOrganizacao.");
            }
            else if (entrada.State == EntityState.Modified && entrada.Property(e => e.IdOrganizacao).IsModified)
            {
                // Trocar de organização por um Map(request, entidade) descuidado moveria o registro de tenant.
                throw new InvalidOperationException($"Não é permitido alterar a organização de {entrada.Entity.GetType().Name}.");
            }
        }
    }
}
```

```csharp
namespace {NomeApi}.Infrastructure.DataAccess;

public static class FiltrosConsulta
{
    public const string Organizacao = "Organizacao";
}
```

### Filtro de tenant (EF 10, filtros nomeados)

- O EF 10 permite **vários filtros por entidade, cada um com nome**, e desligar só um deles: `IgnoreQueryFilters([FiltrosConsulta.Organizacao])`. Antes do EF 10 havia um filtro único e `IgnoreQueryFilters()` desligava tudo — inclusive um futuro filtro de exclusão lógica.
- Ignorar o filtro é **sempre explícito e só em repositório**, em método com nome que deixa isso claro, chamado só por use case de administrador:

```csharp
public IQueryable<Produto> AsQueryableTodasOrganizacoes() =>
    dbContext.Produtos.AsNoTracking().IgnoreQueryFilters([FiltrosConsulta.Organizacao]);
```

- `FindAsync` também respeita o filtro (quando vai ao banco).
- O filtro vale para **leitura**. Na escrita, o `SaveChangesAsync` preenche o `IdOrganizacao` no insert e impede a troca no update.
- Jobs não têm requisição nem tenant: job que precisa ler entidades de negócio percorre as organizações e chama `ITenantAtual.Definir(id)` num escopo por organização ([jobs-mensageria-email.md](jobs-mensageria-email.md#jobs-com-tenant)).

## Configurações por entidade

Uma classe `IEntityTypeConfiguration<T>` por entidade em `DataConfigurations/`, todas derivadas de `EntityBaseConfiguration<T>`, aplicadas pelo `ApplyConfigurationsFromAssembly` (reflection): entidade nova não precisa de linha no `OnModelCreating`.

```csharp
using {NomeApi}.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace {NomeApi}.Infrastructure.DataConfigurations;

public abstract class EntityBaseConfiguration<TEntidade> : IEntityTypeConfiguration<TEntidade> where TEntidade : EntityBase
{
    protected static string Tabela => typeof(TEntidade).Name;

    public void Configure(EntityTypeBuilder<TEntidade> builder)
    {
        builder.ToTable(Tabela);
        builder.HasKey(entidade => entidade.Id).HasName($"PK_{Tabela}");
        builder.Property(entidade => entidade.Id).HasDefaultValueSql("gen_random_uuid()");
        builder.Property(entidade => entidade.DataCriacaoUtc).HasDefaultValueSql("now()");

        ConfigurarEntidade(builder);
    }

    protected abstract void ConfigurarEntidade(EntityTypeBuilder<TEntidade> builder);
}
```

```csharp
public sealed class UsuarioConfiguration : EntityBaseConfiguration<Usuario>
{
    protected override void ConfigurarEntidade(EntityTypeBuilder<Usuario> builder)
    {
        builder.Property(usuario => usuario.Nome).IsRequired();
        builder.Property(usuario => usuario.Email).IsRequired();
        builder.Property(usuario => usuario.Cpf).IsRequired();
        builder.Property(usuario => usuario.Senha).HasColumnType("text");                        // hash BCrypt: diferencia maiúsculas
        builder.Property(usuario => usuario.Status).HasConversion<string>().HasMaxLength(30).IsRequired();

        builder.HasIndex(usuario => usuario.Email).IsUnique().HasDatabaseName($"UK_{Tabela}_Email");
        builder.HasIndex(usuario => new { usuario.IdOrganizacao, usuario.Cpf }).IsUnique().HasDatabaseName($"UK_{Tabela}_IdOrganizacao_Cpf");
        builder.HasIndex(usuario => usuario.Status).HasDatabaseName($"IX_{Tabela}_Status");

        builder.HasOne(usuario => usuario.Organizacao).WithMany()
            .HasForeignKey(usuario => usuario.IdOrganizacao)
            .HasConstraintName($"FK_{Tabela}_Organizacao")
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(usuario => usuario.PerfisAcesso).WithMany()
            .UsingEntity("UsuarioPerfilAcesso",
                direita => direita.HasOne(typeof(PerfilAcesso)).WithMany().HasForeignKey("IdPerfilAcesso").HasConstraintName("FK_UsuarioPerfilAcesso_PerfilAcesso"),
                esquerda => esquerda.HasOne(typeof(Usuario)).WithMany().HasForeignKey("IdUsuario").HasConstraintName("FK_UsuarioPerfilAcesso_Usuario"),
                juncao => juncao.HasKey("IdUsuario", "IdPerfilAcesso").HasName("PK_UsuarioPerfilAcesso"));

        builder.HasMany(usuario => usuario.Permissoes).WithMany()
            .UsingEntity("UsuarioPermissao",
                direita => direita.HasOne(typeof(Permissao)).WithMany().HasForeignKey("IdPermissao").HasConstraintName("FK_UsuarioPermissao_Permissao"),
                esquerda => esquerda.HasOne(typeof(Usuario)).WithMany().HasForeignKey("IdUsuario").HasConstraintName("FK_UsuarioPermissao_Usuario"),
                juncao => juncao.HasKey("IdUsuario", "IdPermissao").HasName("PK_UsuarioPermissao"));
    }
}
```

Regras e o porquê:

| Regra | Por quê |
|---|---|
| Tabela com o nome da classe, no singular (`ToTable(Tabela)`) | O nome do `DbSet` mudava a tabela ao renomear a propriedade, gerando migration de rename sem querer |
| `PK_`, `UK_`, `IX_`, `FK_` com nome explícito | Os nomes gerados pelo EF mudam com a versão e com o nome da propriedade; a mensagem de violação (e o tratamento de 23505) fica legível |
| Enum com `HasConversion<string>()` e `HasMaxLength` | Gravado como número, reordenar o enum troca o significado de todos os registros |
| `OnDelete(DeleteBehavior.Restrict)` nas FKs de negócio | Cascata apaga dados de cliente sem aviso; com `Restrict` a exclusão de algo em uso vira 409 (`REGISTRO_EM_USO`) |
| `HasColumnType("text")` em `Senha`, `ValorHash`, `Valor` de token | O citext tornaria a comparação insensível a maiúsculas, juntando tokens diferentes |
| Índice único com `IdOrganizacao` na frente (`UK_Usuario_IdOrganizacao_Cpf`) para dados por tenant | Unicidade é por organização; o índice também serve à consulta filtrada pelo tenant |
| `IsRequired()` nos campos obrigatórios | `string` não anulável no C# não garante `NOT NULL` se o projeto desligar o Nullable |

Demais configurações:

- `Organizacao`: `UK_Organizacao_Nome`.
- `PerfilAcesso` e `Permissao`: `UK_*_Nome`; `PerfilAcesso` ↔ `Permissao` em `PerfilAcessoPermissao` (como acima).
- `SistemaCliente`: `UK_SistemaCliente_AppId`, `Senha` como `text`, `Status` como string.
- `RefreshToken`: `UK_RefreshToken_ValorHash` (`text`), `IX_RefreshToken_IdUsuario`, FK para `Usuario` com `Cascade` (token não sobrevive ao usuário).
- `TokenAtivacao`/`TokenNovaSenha`: `UK_*_Valor` (`text`), `IX_*_IdUsuario`, `IX_*_EmailEnviado`, FK `Cascade`.
- `AuditoriaSeguranca`: `IX_AuditoriaSeguranca_DataCriacaoUtc` (a limpeza apaga por data).
- Entidade de negócio (`IEntidadeDaOrganizacao`): FK para `Organizacao` com `Restrict` e índice começando por `IdOrganizacao` ([crud.md](crud.md)).

## Repositórios

```csharp
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Enums;
using {NomeApi}.Domain.Repositories;
using Microsoft.EntityFrameworkCore;

namespace {NomeApi}.Infrastructure.DataAccess.Repositories;

public sealed class UsuarioRepository({NomeApi}DbContext dbContext) : IUsuarioRepository
{
    public async Task Adicionar(Usuario usuario, CancellationToken cancellationToken) =>
        await dbContext.Usuarios.AddAsync(usuario, cancellationToken);

    public Task<bool> ExisteUsuarioComEmail(string email, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.Email == email, cancellationToken);

    public Task<bool> ExisteOutroUsuarioComEmail(string email, Guid idUsuario, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.Email == email && usuario.Id != idUsuario, cancellationToken);

    public Task<bool> ExisteUsuarioComCpf(string cpf, Guid idOrganizacao, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.Cpf == cpf && usuario.IdOrganizacao == idOrganizacao, cancellationToken);

    public Task<bool> ExisteOutroUsuarioComCpf(string cpf, Guid idOrganizacao, Guid idUsuario, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.Cpf == cpf && usuario.IdOrganizacao == idOrganizacao && usuario.Id != idUsuario, cancellationToken);

    public Task<bool> ExisteUsuarioAptoComId(Guid id, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.Id == id
            && (usuario.Status == StatusUsuario.Ativo || usuario.Status == StatusUsuario.Ausente), cancellationToken);

    public Task<Usuario?> PegarUsuarioAptoPorEmail(string email, CancellationToken cancellationToken) =>
        dbContext.Usuarios
            .Where(usuario => usuario.Email == email
                && (usuario.Status == StatusUsuario.Ativo || usuario.Status == StatusUsuario.Ausente))
            .FirstOrDefaultAsync(cancellationToken);

    // Usado a cada requisição autenticada: sem tracking e com split query (três coleções num JOIN só
    // multiplicam as linhas: 5 perfis x 10 permissões x 8 diretas = 400 linhas para um usuário).
    public Task<Usuario?> PegarUsuarioAptoComAcessosPorId(Guid id, CancellationToken cancellationToken) =>
        dbContext.Usuarios
            .AsNoTracking()
            .AsSplitQuery()
            .Include(usuario => usuario.Organizacao)
            .Include(usuario => usuario.Permissoes)
            .Include(usuario => usuario.PerfisAcesso).ThenInclude(perfil => perfil.Permissoes)
            .Where(usuario => usuario.Id == id
                && (usuario.Status == StatusUsuario.Ativo || usuario.Status == StatusUsuario.Ausente))
            .FirstOrDefaultAsync(cancellationToken);

    public Task<Usuario?> PegarUsuarioPorId(Guid id, CancellationToken cancellationToken) =>
        dbContext.Usuarios
            .AsSplitQuery()
            .Include(usuario => usuario.Organizacao)              // OrganizacaoNome na resposta de alterar/consultar
            .Include(usuario => usuario.PerfisAcesso)
            .Include(usuario => usuario.Permissoes)
            .FirstOrDefaultAsync(usuario => usuario.Id == id && usuario.Status != StatusUsuario.Excluido, cancellationToken);

    public Task<Usuario?> PegarUsuarioPorId(Guid id, Guid idOrganizacao, CancellationToken cancellationToken) =>
        dbContext.Usuarios
            .AsSplitQuery()
            .Include(usuario => usuario.Organizacao)              // OrganizacaoNome na resposta de alterar/consultar
            .Include(usuario => usuario.PerfisAcesso)
            .Include(usuario => usuario.Permissoes)
            .FirstOrDefaultAsync(usuario => usuario.Id == id && usuario.IdOrganizacao == idOrganizacao
                && usuario.Status != StatusUsuario.Excluido, cancellationToken);

    public async Task<IList<Usuario>> PegarUsuariosInativosSemTokenAtivacao(CancellationToken cancellationToken) =>
        await dbContext.Usuarios
            .Where(usuario => usuario.Status == StatusUsuario.Inativo
                && !dbContext.TokensAtivacao.Any(token => token.IdUsuario == usuario.Id))
            .ToListAsync(cancellationToken);

    public async Task RemoverTodosTokensDoUsuario(Guid idUsuario, CancellationToken cancellationToken)
    {
        await dbContext.RefreshTokens.Where(token => token.IdUsuario == idUsuario).ExecuteDeleteAsync(cancellationToken);
        await dbContext.TokensAtivacao.Where(token => token.IdUsuario == idUsuario).ExecuteDeleteAsync(cancellationToken);
        await dbContext.TokensNovaSenha.Where(token => token.IdUsuario == idUsuario).ExecuteDeleteAsync(cancellationToken);
    }

    // Os Includes são os que o mapeamento para ResponseDadosUsuario lê: sem eles a pesquisa devolvia
    // OrganizacaoNome, PerfisAcesso e Permissoes vazios.
    public IQueryable<Usuario> AsQueryable() =>
        dbContext.Usuarios.AsNoTracking()
            .AsSplitQuery()
            .Include(usuario => usuario.Organizacao)
            .Include(usuario => usuario.PerfisAcesso)
            .Include(usuario => usuario.Permissoes)
            .Where(usuario => usuario.Status != StatusUsuario.Excluido);

    public IQueryable<Usuario> AsQueryable(Guid idOrganizacao) =>
        AsQueryable().Where(usuario => usuario.IdOrganizacao == idOrganizacao);
}
```

```csharp
public sealed class OrganizacaoRepository({NomeApi}DbContext dbContext) : IOrganizacaoRepository
{
    public async Task Adicionar(Organizacao organizacao, CancellationToken cancellationToken) =>
        await dbContext.Organizacoes.AddAsync(organizacao, cancellationToken);

    public void Remover(Organizacao organizacao) => dbContext.Organizacoes.Remove(organizacao);

    // FindAsync([id], cancellationToken): o array é a chave. FindAsync([id, cancellationToken]) compila
    // (params object[]) e falha em tempo de execução dizendo que a chave tem 2 valores — bug real já cometido.
    public async Task<Organizacao?> PegarOrganizacaoPorId(Guid id, CancellationToken cancellationToken) =>
        await dbContext.Organizacoes.FindAsync([id], cancellationToken);

    public Task<Organizacao?> PegarOrganizacaoPorNome(string nome, CancellationToken cancellationToken) =>
        dbContext.Organizacoes.AsNoTracking().FirstOrDefaultAsync(organizacao => organizacao.Nome == nome, cancellationToken);

    public Task<bool> ExisteOrganizacaoComNome(string nome, CancellationToken cancellationToken) =>
        dbContext.Organizacoes.AnyAsync(organizacao => organizacao.Nome == nome, cancellationToken);

    public Task<bool> ExisteOutraOrganizacaoComNome(string nome, Guid idOrganizacao, CancellationToken cancellationToken) =>
        dbContext.Organizacoes.AnyAsync(organizacao => organizacao.Nome == nome && organizacao.Id != idOrganizacao, cancellationToken);

    public async Task<IList<string>> PegarNomesExistentes(IList<string> nomes, CancellationToken cancellationToken) =>
        await dbContext.Organizacoes
            .Where(organizacao => nomes.Contains(organizacao.Nome))
            .Select(organizacao => organizacao.Nome)
            .ToListAsync(cancellationToken);

    public Task<bool> PossuiUsuarios(Guid idOrganizacao, CancellationToken cancellationToken) =>
        dbContext.Usuarios.AnyAsync(usuario => usuario.IdOrganizacao == idOrganizacao, cancellationToken);

    public IQueryable<Organizacao> AsQueryable() => dbContext.Organizacoes.AsNoTracking();
}
```

Regras:
- **Leitura sem tracking** (`AsNoTracking`). Só o método que carrega para alterar (`Pegar...PorId` usado por Alterar/Excluir) rastreia. Tracking em leitura gasta memória e faz um `SaveChanges` posterior gravar o que não devia.
- Comparação de texto direto (`==`): a coluna é `citext`, não precisa de `ToLower()` — que, além disso, impede o uso do índice.
- Métodos async com `CancellationToken` repassado ao EF: requisição cancelada pelo cliente cancela a consulta no banco.
- `ExecuteDeleteAsync`/`ExecuteUpdateAsync` para operações em massa (limpezas, revogação). Eles **não passam pelo `SaveChanges`** nem pelo change tracker e executam na hora, fora do commit do `UnitOfWork` — use só onde isso é aceitável.

### Unit of Work

```csharp
using {NomeApi}.Domain.Repositories;
using {NomeApi}.Exceptions;
using {NomeApi}.Exceptions.ExceptionsBase;
using Microsoft.EntityFrameworkCore;
using Npgsql;

namespace {NomeApi}.Infrastructure.DataAccess;

public sealed class UnitOfWork({NomeApi}DbContext dbContext) : IUnitOfWork
{
    public async Task CommitAsync(CancellationToken cancellationToken)
    {
        try
        {
            await dbContext.SaveChangesAsync(cancellationToken);
        }
        catch (DbUpdateException ex) when (ex.InnerException is PostgresException { SqlState: PostgresErrorCodes.UniqueViolation })
        {
            // Duas requisições simultâneas passam pela checagem "Existe..." do use case; o índice único é a garantia final.
            throw new ConflictException(ResourceMessagesException.REGISTRO_DUPLICADO);
        }
        catch (DbUpdateException ex) when (ex.InnerException is PostgresException { SqlState: PostgresErrorCodes.ForeignKeyViolation })
        {
            throw new ConflictException(ResourceMessagesException.REGISTRO_EM_USO);
        }
    }
}
```

### Executor de consulta

```csharp
public sealed class ExecutorConsulta : IExecutorConsulta
{
    public Task<List<T>> ListarAsync<T>(IQueryable<T> consulta, CancellationToken cancellationToken) =>
        consulta.ToListAsync(cancellationToken);

    public Task<long> ContarAsync<T>(IQueryable<T> consulta, CancellationToken cancellationToken) =>
        consulta.LongCountAsync(cancellationToken);
}
```

## Resiliência

### Banco: `EnableRetryOnFailure`

```csharp
services.AddDbContext<{NomeApi}DbContext>(opcoes => opcoes.UseNpgsql(
    configuration.GetConnectionString("Conexao"),
    npgsql =>
    {
        npgsql.MigrationsAssembly(typeof({NomeApi}DbContext).Assembly.FullName);
        npgsql.EnableRetryOnFailure(maxRetryCount: 3, maxRetryDelay: TimeSpan.FromSeconds(5), errorCodesToAdd: null);
    }));
```

A estratégia do Npgsql sabe quais erros são transitórios (queda de conexão, failover, deadlock) e reexecuta o `SaveChanges`/consulta inteiro. Polly em volta de repositório não sabe disso e reexecutava até erro de constraint.

Com retry ligado, **transação explícita** (`BeginTransactionAsync`) precisa rodar dentro de `dbContext.Database.CreateExecutionStrategy().ExecuteAsync(...)`; sem isso o EF lança `InvalidOperationException`. Evite transação explícita: um `SaveChanges` já é uma transação.

### Polly 8: só operação idempotente

Para o que não é banco nem HTTP (arquivo em disco de rede, SDK de terceiro), um `ResiliencePipeline` com exceções **específicas**:

```csharp
using Polly;
using Polly.Retry;

private static readonly ResiliencePipeline Pipeline = new ResiliencePipelineBuilder()
    .AddRetry(new RetryStrategyOptions
    {
        ShouldHandle = new PredicateBuilder().Handle<IOException>().Handle<TimeoutException>(),
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential,
        UseJitter = true,
        Delay = TimeSpan.FromMilliseconds(200)
    })
    .AddTimeout(TimeSpan.FromSeconds(10))
    .Build();

await Pipeline.ExecuteAsync(async token => await LerArquivo(caminho, token), cancellationToken);
```

- **Nunca `Handle<Exception>()`**: repete erro de validação, `OperationCanceledException` (o cliente desistiu e o servidor insiste) e bug, multiplicando o tempo de resposta do erro.
- **Nunca** em operação não idempotente (inserir, enviar e-mail, publicar mensagem): uma resposta perdida faz a operação acontecer duas vezes.
- HTTP usa `AddStandardResilienceHandler` no `HttpClient` ([jobs-mensageria-email.md](jobs-mensageria-email.md#e-mail)), não Polly à mão.

## Options pattern

As classes de opções ficam em `Domain/Configuracoes` ([dominio.md](dominio.md#opções-de-configuração)); a Infrastructure liga cada uma à sua seção com validação no startup.

```csharp
using System.Text;
using {NomeApi}.Domain.Configuracoes;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace {NomeApi}.Infrastructure.Extension;

public static class ConfigurationExtension
{
    public static IServiceCollection AddOpcoes(this IServiceCollection services)
    {
        AdicionarJwt<JwtUsuarioOptions>(services, JwtUsuarioOptions.Secao);
        AdicionarJwt<JwtSistemaClienteOptions>(services, JwtSistemaClienteOptions.Secao);

        services.AddOptions<TokensFluxoOptions>().BindConfiguration(TokensFluxoOptions.Secao)
            .Validate(o => o.RefreshTokenDias > 0 && o.TokenAtivacaoHoras > 0 && o.TokenNovaSenhaHoras > 0 && o.MaximoTentativasEnvioEmail > 0,
                $"{TokensFluxoOptions.Secao}: prazos e tentativas devem ser maiores que zero.")
            .ValidateOnStart();

        services.AddOptions<TokensAplicacaoOptions>().BindConfiguration(TokensAplicacaoOptions.Secao)
            .Validate(o => o.TokensPermitidos.Length > 0 && o.TokensPermitidos.All(t => t.Length >= 32),
                $"{TokensAplicacaoOptions.Secao}: informe ao menos um token com 32 caracteres ou mais.")
            .ValidateOnStart();

        services.AddOptions<FrontOptions>().BindConfiguration(FrontOptions.Secao)
            .Validate(o => Uri.TryCreate(o.Url, UriKind.Absolute, out _), $"{FrontOptions.Secao}:Url inválida.")
            .ValidateOnStart();

        services.AddOptions<LimpezaOptions>().BindConfiguration(LimpezaOptions.Secao).ValidateOnStart();
        services.AddOptions<AdministradorInicialOptions>().BindConfiguration(AdministradorInicialOptions.Secao);
        services.AddOptions<EmailOptions>().BindConfiguration(EmailOptions.Secao)
            .Validate(o => o.Provedor is "Fake" or "MailerSend", $"{EmailOptions.Secao}:Provedor deve ser Fake ou MailerSend.")
            .Validate(o => o.Provedor == "Fake" || (!string.IsNullOrWhiteSpace(o.Token) && !string.IsNullOrWhiteSpace(o.UrlApi)),
                $"{EmailOptions.Secao}: Token e UrlApi são obrigatórios para o MailerSend.")
            .ValidateOnStart();
        // Sem e-mail real (opcional "só fake"): as duas validações acima viram uma só,
        //     .Validate(o => o.Provedor == "Fake", $"{EmailOptions.Secao}:Provedor deve ser Fake.")
        // e o EmailOptions fica só com Provedor, RemetenteEmailPadrao e RemetenteNomePadrao.
        services.AddOptions<RabbitMqOptions>().BindConfiguration(RabbitMqOptions.Secao)
            .Validate(o => !o.Habilitado || (!string.IsNullOrWhiteSpace(o.Host) && !string.IsNullOrWhiteSpace(o.NomeFila)),
                $"{RabbitMqOptions.Secao}: Host e NomeFila são obrigatórios quando habilitado.")
            .ValidateOnStart();
        services.AddOptions<ArmazenamentoArquivosOptions>().BindConfiguration(ArmazenamentoArquivosOptions.Secao).ValidateOnStart();

        return services;
    }

    private static void AdicionarJwt<TOpcoes>(IServiceCollection services, string secao) where TOpcoes : JwtOptions =>
        services.AddOptions<TOpcoes>().BindConfiguration(secao)
            .Validate(o => Encoding.UTF8.GetByteCount(o.ChaveAssinatura) >= 32, $"{secao}:ChaveAssinatura precisa de ao menos 32 bytes.")
            .Validate(o => !string.IsNullOrWhiteSpace(o.Emissor) && !string.IsNullOrWhiteSpace(o.Audiencia), $"{secao}: Emissor e Audiencia são obrigatórios.")
            .Validate(o => o.TempoValidadeMinutos is > 0 and <= 60, $"{secao}:TempoValidadeMinutos entre 1 e 60.")
            .ValidateOnStart();
}
```

Por que Options e não classe estática `Configuracao*.Inicializar(configuration)`:
- **Falha no startup** (`ValidateOnStart`) com a seção e o motivo, em vez de `NullReferenceException` na primeira requisição que usa a configuração.
- **Testável**: o teste injeta `Options.Create(new JwtUsuarioOptions { ... })` ou sobrescreve a configuração na `WebApplicationFactory`; com estática, um teste alterava o valor para todos os outros que rodavam em paralelo.
- `IOptionsMonitor<T>` quando o valor pode mudar sem reiniciar (tokens de aplicação); `IOptions<T>` no resto.

## Tenant e usuário logado

```csharp
using {NomeApi}.Domain.Services.Tenant;

namespace {NomeApi}.Infrastructure.Services.Tenant;

// Scoped: um por requisição (ou por escopo de job).
public sealed class TenantAtual : ITenantAtual
{
    public Guid? IdOrganizacao { get; private set; }

    public void Definir(Guid idOrganizacao)
    {
        if (IdOrganizacao is not null && IdOrganizacao != idOrganizacao)
            throw new InvalidOperationException("O tenant desta requisição já foi definido com outra organização.");

        IdOrganizacao = idOrganizacao;
    }
}
```

```csharp
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Repositories;
using {NomeApi}.Domain.Services.UsuarioLogado;
using {NomeApi}.Exceptions;
using {NomeApi}.Exceptions.ExceptionsBase;
using Microsoft.AspNetCore.Http;

namespace {NomeApi}.Infrastructure.Services.UsuarioLogado;

public sealed class UsuarioLogadoService(IHttpContextAccessor httpContextAccessor, IUsuarioRepository usuarioRepository) : IUsuarioLogadoService
{
    private Usuario? _usuario;

    public Guid? IdUsuario()
    {
        var sub = httpContextAccessor.HttpContext?.User.FindFirst("sub")?.Value;
        return Guid.TryParse(sub, out var id) ? id : null;
    }

    // Cacheado na requisição: o filtro de autenticação e o use case pedem o mesmo usuário.
    public async Task<Usuario> PegarUsuarioLogadoAtivo(CancellationToken cancellationToken)
    {
        if (_usuario is not null)
            return _usuario;

        var id = IdUsuario() ?? throw new UnauthorizedException(ResourceMessagesException.SEM_TOKEN);

        _usuario = await usuarioRepository.PegarUsuarioAptoComAcessosPorId(id, cancellationToken)
            ?? throw new UnauthorizedException(ResourceMessagesException.USUARIO_NAO_ENCONTRADO);

        return _usuario;
    }
}
```

O claim é lido como `"sub"` porque o JwtBearer está com `MapInboundClaims = false` ([seguranca.md](seguranca.md#jwt-bearer-com-dois-esquemas)); com o mapeamento ligado ele vira `ClaimTypes.NameIdentifier` e `FindFirst("sub")` devolve nulo.

`IAcessoService` (`AcessoService`) usa `PegarUsuarioAptoComAcessosPorId` e os métodos `TemPermissao`/`TemPerfilAdministrador` da entidade — a regra fica no Domain, não em SQL espalhado.

## Injeção de dependência

```csharp
using {NomeApi}.Infrastructure.DataAccess;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace {NomeApi}.Infrastructure.Extension;

public static class DependencyInjectionExtension
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddOpcoes();
        services.AddHttpContextAccessor();

        AdicionarDbContext(services, configuration);
        AdicionarRepositorios(services);

        services.AddScoped<ITenantAtual, TenantAtual>();
        services.AddScoped<IUsuarioLogadoService, UsuarioLogadoService>();
        services.AddScoped<IAcessoService, AcessoService>();
        services.AddScoped<IAuditoriaSegurancaService, AuditoriaSegurancaService>();

        services.AddSeguranca();          // seguranca.md: encriptador, geradores de token
        services.AddEmail();              // jobs-mensageria-email.md
        services.AddMensageria();
        services.AddArmazenamentoArquivos();

        return services;
    }

    private static void AdicionarDbContext(IServiceCollection services, IConfiguration configuration) =>
        services.AddDbContext<{NomeApi}DbContext>(opcoes => opcoes.UseNpgsql(
            configuration.GetConnectionString("Conexao"),
            npgsql =>
            {
                npgsql.MigrationsAssembly(typeof({NomeApi}DbContext).Assembly.FullName);
                npgsql.EnableRetryOnFailure(3, TimeSpan.FromSeconds(5), null);
            }));

    // Todo repositório concreto é registrado pelas interfaces "I*Repository" e pelo IUnitOfWork/IExecutorConsulta.
    private static void AdicionarRepositorios(IServiceCollection services)
    {
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IExecutorConsulta, ExecutorConsulta>();

        var repositorios = typeof(DependencyInjectionExtension).Assembly.GetTypes()
            .Where(tipo => tipo is { IsClass: true, IsAbstract: false } && tipo.Name.EndsWith("Repository", StringComparison.Ordinal));

        foreach (var repositorio in repositorios)
            foreach (var interfaceRepositorio in repositorio.GetInterfaces().Where(i => i.Name.EndsWith("Repository", StringComparison.Ordinal)))
                services.AddScoped(interfaceRepositorio, repositorio);
    }
}
```

## Checklist da infraestrutura

- [ ] Nenhuma consulta de leitura com tracking; nenhum `ToLower()` em comparação de `citext`.
- [ ] `FindAsync([id], cancellationToken)`.
- [ ] Toda `IEntidadeDaOrganizacao` recebe o filtro (por reflection) e índice começando por `IdOrganizacao`.
- [ ] `IgnoreQueryFilters([FiltrosConsulta.Organizacao])` só em método `...TodasOrganizacoes` de repositório, usado por administrador.
- [ ] `PK_`/`UK_`/`IX_`/`FK_` nomeados; enum como string; `text` em senha, hash e token.
- [ ] `EnableRetryOnFailure`; nenhum `Handle<Exception>`; Polly só em operação idempotente.
- [ ] Toda opção com `BindConfiguration` + `Validate` + `ValidateOnStart`; nenhuma classe estática de configuração.

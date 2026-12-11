# Roteiro do `/dotnet-api crud`

Adiciona uma entidade com cadastrar, pegar por id, pesquisar (OData), alterar e excluir em **todas as camadas**, com testes. Placeholders: `{Entidade}` (PascalCase singular, ex.: `Produto`), `{Entidades}` (plural, ex.: `Produtos`), `{entidade}` (rota, minúsculas com hífen, ex.: `produto`), `{ENTIDADE}` (chave do `.resx`, ex.: `PRODUTO`).

## 1. Perguntar

Com `AskUserQuestion`, o que não veio no comando:

1. **Nome** singular e plural (`Produto`/`Produtos`; `SistemaCliente`/`SistemasCliente`).
2. **Campos**: nome, tipo (`string`, `int`, `decimal`, `bool`, `DateOnly`, `DateTime`, enum, `Guid` de outra entidade), obrigatório ou não, tamanho máximo, **único** (e se é único na organização ou no sistema todo).
3. **É da organização?** (padrão: sim). Sim → implementa `IEntidadeDaOrganizacao` e ganha o filtro de tenant. Não → dado global (tabela de apoio), editado só por quem tem a permissão.
4. **Permissão**: nome da constante e do texto (padrão: `Cadastro{Entidades}` = "Cadastro de {Entidades}"). Leitura também exige permissão, ou basta estar autenticado?
5. **Exclusão** física (padrão) ou lógica (status `Excluido`)?
6. Opcionais: cadastro em lote por sistema cliente; administrador pesquisando todas as organizações.

Leia o `CLAUDE.md` da API e um CRUD existente (Organização) antes de gerar: as convenções da API vencem as desta skill.

## 2. Arquivos, na ordem

| # | Camada | Arquivo | Referência |
|---|---|---|---|
| 1 | Domain | `Entities/{Entidade}.cs` (+ enum em `Enums/`, começando por `Indefinido`) | [dominio.md](dominio.md) |
| 2 | Domain | `Repositories/I{Entidade}Repository.cs` | [dominio.md](dominio.md#repositórios) |
| 3 | Domain | `Constantes/NomesPermissoes.cs` — nova constante | [dominio.md](dominio.md#constantes) |
| 4 | Exceptions | `ResourceMessagesException.resx` **e** `.Designer.cs` — chaves novas | [abaixo](#chaves-do-resx) |
| 5 | Communication | `Requests/RequestCadastrar{Entidade}.cs`, `Requests/RequestAlterar{Entidade}.cs`, `Responses/Response{Entidade}.cs` | [exceptions-e-communication.md](exceptions-e-communication.md#communication) |
| 6 | Application | `UseCases/{Entidade}/{Cadastrar,PegarPorId,Pesquisar,Alterar,Excluir}/` — interface, use case e validator | [application.md](application.md) |
| 7 | Application | `Mapeamento/AutoMapping.cs` — mapas request → entidade (com `Ignore`) e entidade → response | [application.md](application.md#mapeamento-mapearauto) |
| 8 | Infrastructure | `DataConfigurations/{Entidade}Configuration.cs` | [infraestrutura.md](infraestrutura.md#configurações-por-entidade) |
| 9 | Infrastructure | `DataAccess/Repositories/{Entidade}Repository.cs` + `DbSet<{Entidade}> {Entidades}` no DbContext | [infraestrutura.md](infraestrutura.md#repositórios) |
| 10 | Initialization | `DadosIniciais.Permissoes` — a permissão nova (o perfil Administrador a recebe sozinho) | [inicializacao-e-configuracao.md](inicializacao-e-configuracao.md#seed-idempotente) |
| 11 | API | `Controllers/{Entidade}Controller.cs`; `ConsultaOData.Ajustes` se houver campo sensível; exemplos do Swagger | [api-e-pipeline.md](api-e-pipeline.md#controllers) |
| 12 | TestUtil | `Requests/RequestCadastrar{Entidade}Builder.cs`, `Entities/{Entidade}Builder.cs`, `Repositories/{Entidade}RepositoryBuilder.cs` | [testes.md](testes.md#testutil) |
| 13 | Testes | `UseCases.Test/{Entidade}/`, `Validators.Test/{Entidade}/`, `WebApi.Test/{Entidade}/` com os casos obrigatórios | [testes.md](testes.md#casos-obrigatórios) |
| 14 | Raiz | `{NomeApi}.postman_collection.json` — pasta `{Entidade}`; `{NomeApi}.postman_environment.json` — variável `{entidade}Id` | [postman.md](postman.md#dotnet-api-crud) |

Use cases e repositórios são registrados por reflection; configurações EF, pelo `ApplyConfigurationsFromAssembly`; o filtro de tenant, pela interface. **Nenhum arquivo de DI precisa mudar** — se precisou, algo saiu do padrão.

## 3. Modelos

### Entidade da organização

```csharp
namespace {NomeApi}.Domain.Entities;

public class {Entidade} : EntityBase, IEntidadeDaOrganizacao
{
    public string Nome { get; set; } = string.Empty;
    public string? Descricao { get; set; }
    public decimal Preco { get; set; }
    public bool Ativo { get; set; } = true;
    public Guid IdOrganizacao { get; set; }
    public Organizacao Organizacao { get; set; } = default!;
}
```

### Repositório

```csharp
namespace {NomeApi}.Domain.Repositories;

public interface I{Entidade}Repository
{
    Task Adicionar({Entidade} {entidadeVar}, CancellationToken cancellationToken);
    void Remover({Entidade} {entidadeVar});
    Task<{Entidade}?> Pegar{Entidade}PorId(Guid id, CancellationToken cancellationToken);          // com tracking, para alterar/excluir
    Task<{Entidade}?> Pegar{Entidade}PorIdSemRastreio(Guid id, CancellationToken cancellationToken);
    Task<bool> Existe{Entidade}ComNome(string nome, CancellationToken cancellationToken);
    Task<bool> ExisteOutro{Entidade}ComNome(string nome, Guid id, CancellationToken cancellationToken);
    IQueryable<{Entidade}> AsQueryable();
}
```

```csharp
public sealed class {Entidade}Repository({NomeApi}DbContext dbContext) : I{Entidade}Repository
{
    public async Task Adicionar({Entidade} {entidadeVar}, CancellationToken cancellationToken) =>
        await dbContext.{Entidades}.AddAsync({entidadeVar}, cancellationToken);   // IdOrganizacao preenchido no SaveChanges

    public void Remover({Entidade} {entidadeVar}) => dbContext.{Entidades}.Remove({entidadeVar});

    // O filtro global já restringe à organização do usuário: id de outra organização volta nulo (404).
    public async Task<{Entidade}?> Pegar{Entidade}PorId(Guid id, CancellationToken cancellationToken) =>
        await dbContext.{Entidades}.FindAsync([id], cancellationToken);

    public Task<{Entidade}?> Pegar{Entidade}PorIdSemRastreio(Guid id, CancellationToken cancellationToken) =>
        dbContext.{Entidades}.AsNoTracking().FirstOrDefaultAsync(e => e.Id == id, cancellationToken);

    // Unicidade por organização: o filtro global limita o Any à organização atual.
    public Task<bool> Existe{Entidade}ComNome(string nome, CancellationToken cancellationToken) =>
        dbContext.{Entidades}.AnyAsync(e => e.Nome == nome, cancellationToken);

    public Task<bool> ExisteOutro{Entidade}ComNome(string nome, Guid id, CancellationToken cancellationToken) =>
        dbContext.{Entidades}.AnyAsync(e => e.Nome == nome && e.Id != id, cancellationToken);

    public IQueryable<{Entidade}> AsQueryable() => dbContext.{Entidades}.AsNoTracking();
}
```

`{entidadeVar}` é o nome em camelCase (`produto`). Se o administrador pesquisa todas as organizações (pergunta 6), acrescente só então `AsQueryableTodasOrganizacoes()` com `IgnoreQueryFilters([FiltrosConsulta.Organizacao])` ([infraestrutura.md](infraestrutura.md#filtro-de-tenant-ef-10-filtros-nomeados)) e escolha a consulta-base no use case pelo `TemPerfilAdministrador()` do usuário logado.

### Configuração EF

```csharp
public sealed class {Entidade}Configuration : EntityBaseConfiguration<{Entidade}>
{
    protected override void ConfigurarEntidade(EntityTypeBuilder<{Entidade}> builder)
    {
        builder.Property(e => e.Nome).IsRequired().HasMaxLength(200);
        builder.Property(e => e.Preco).HasPrecision(18, 2);   // decimal sem precisão vira numeric sem escala

        builder.HasIndex(e => new { e.IdOrganizacao, e.Nome }).IsUnique().HasDatabaseName($"UK_{Tabela}_IdOrganizacao_Nome");

        builder.HasOne(e => e.Organizacao).WithMany()
            .HasForeignKey(e => e.IdOrganizacao)
            .HasConstraintName($"FK_{Tabela}_Organizacao")
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

### Use cases

Siga os exemplos de [application.md](application.md#exemplo-completo-cadastrar) trocando `Organizacao` por `{Entidade}`:

- **Cadastrar**: validator + `Existe{Entidade}ComNome` → `{ENTIDADE}_..._JA_EXISTE`; não preencha `IdOrganizacao` (o DbContext preenche).
- **PegarPorId**: `IdValidator.ConverterOuFalhar(id)` → `Pegar{Entidade}PorIdSemRastreio` → `NotFoundException({ENTIDADE}_NAO_ENCONTRADO)`.
- **Pesquisar**: `PaginacaoOData.Paginar(repositorio.AsQueryable(), ...)`.
- **Alterar**: carrega com tracking, `ExisteOutro...`, `mapper.Map(request, entidade)`. O mapa de `RequestAlterar{Entidade}` ignora `Id`, `DataCriacaoUtc`, `IdOrganizacao` e `Organizacao` — e o DbContext barra a troca de organização mesmo assim.
- **Excluir**: carrega com tracking, `Remover`, commit; FK em uso vira 409 `REGISTRO_EM_USO` pelo `UnitOfWork`.

### Controller

Igual ao `OrganizacaoController` ([api-e-pipeline.md](api-e-pipeline.md#controllers)), com `[Route("{entidade}")]`, `[UsuarioAutenticado(Permissao = NomesPermissoes.Cadastro{Entidades})]` e `ConsultaOData.Criar<{Entidade}>(Request)` na pesquisa.

## Chaves do resx

Acrescente no `.resx` **e** no `.Designer.cs` (em ordem alfabética), em pt-BR:

| Chave | Texto |
|---|---|
| `{ENTIDADE}_NAO_ENCONTRADO` | {Entidade} não encontrado. (ou `_NAO_ENCONTRADA`, conforme o gênero) |
| `{CAMPO}_VAZIO` / `{CAMPO}_VAZIA` | O {campo} deve ser informado. — só se a chave ainda não existir (`NOME_VAZIO` já existe) |
| `{CAMPO}_INVALIDO` | O {campo} informado é inválido. |
| `{CAMPO}_MUITO_LONGO` | O {campo} pode ter no máximo {maximo} caracteres. |
| `{CAMPO}_DE_{ENTIDADE}_JA_EXISTE` | Já existe {um/uma} {entidade} com este {campo}. |

Reaproveite as chaves genéricas que já existem (`ID_VAZIO`, `ID_INVALIDO`, `NOME_VAZIO`, `DESCRICAO_VAZIA`, `STATUS_INVALIDO`) em vez de criar sinônimos. O `HasMaxLength` da configuração EF e a regra `MaximumLength` do validator usam o **mesmo** número — sem a regra no validator, o texto longo só falha no banco, como 500.

## 4. Terminar

1. Confira a lista do passo 2 — em especial o Designer do `.resx`, o `DbSet` e a permissão em `DadosIniciais`, que são os esquecimentos comuns.
2. **Não** rode build, migration nem teste. Informe os comandos ao usuário:

```powershell
dotnet build
dotnet ef migrations add Adicionar{Entidade} -p src/Backend/{NomeApi}.Infrastructure -s src/Backend/{NomeApi}.API
dotnet test
```

3. Peça para revisar a migration gerada antes do commit: tabela `{Entidade}`, colunas `citext`, `UK_{Entidade}_IdOrganizacao_Nome`, `FK_{Entidade}_Organizacao` com `RESTRICT`.
4. Se a API tem painel gerado pela `dotnet-api-front`, mencione que as telas da entidade saem com `/dotnet-api-front tela {Entidade}`.

## Checklist do CRUD

- [ ] Entidade da organização implementa `IEntidadeDaOrganizacao`; índice único começa por `IdOrganizacao`.
- [ ] Permissão em `NomesPermissoes` e em `DadosIniciais.Permissoes`; atributo em todas as actions.
- [ ] Chaves no `.resx` e no Designer; nenhuma mensagem fixa.
- [ ] Mapas com `Ignore` de `Id`, `DataCriacaoUtc`, `IdOrganizacao` e navegações.
- [ ] Campos sensíveis fora do EDM (`ConsultaOData.Ajustes`).
- [ ] Testes: use cases, validators e endpoints, incluindo `Erro_OutraOrganizacao` (404).
- [ ] Pasta da entidade na collection do Postman e `{entidade}Id` no environment.
- [ ] Comandos de build, migration e teste informados, não executados.

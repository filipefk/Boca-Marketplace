# Application

Projeto `{NomeApi}.Application`: orquestra as regras. Conhece Domain, Communication e Exceptions; **não conhece EF Core nem `HttpRequest`** (a consulta assíncrona passa pelo `IExecutorConsulta`, e o OData chega pronto como `ODataQueryOptions<T>`).

## Use cases

### Interfaces genéricas (`IUseCases/`)

```csharp
using {NomeApi}.Communication.Responses;
using Microsoft.AspNetCore.OData.Query;

namespace {NomeApi}.Application.IUseCases;

public interface ICadastrarUseCase<TRequest, TResponse>
{
    Task<TResponse> Execute(TRequest request, CancellationToken cancellationToken);
}

public interface IAlterarUseCase<TRequest>
{
    Task Execute(string? id, TRequest request, CancellationToken cancellationToken);
}

public interface IExcluirUseCase
{
    Task Execute(string? id, CancellationToken cancellationToken);
}

public interface IPegarPorIdUseCase<TResponse>
{
    Task<TResponse> Execute(string? id, CancellationToken cancellationToken);
}

public interface IPesquisarUseCase<TEntidade, TResponse>
{
    Task<ResponsePaginado<TResponse>> Execute(ODataQueryOptions<TEntidade> opcoes, CancellationToken cancellationToken);
}

public interface ICadastrarEmLoteUseCase<TRequest, TResponse>
{
    Task<ResponseCadastrarEmLote<TRequest, TResponse>> Execute(IList<TRequest> requests, CancellationToken cancellationToken);
}
```

(Uma interface por arquivo.) Operações que não cabem nesses formatos (login, trocar senha, ativar) declaram a própria assinatura, ainda com `Execute(..., CancellationToken)`.

### Interface concreta e pasta

Cada use case fica em `UseCases/{Entidade}/{Operacao}/` com três arquivos:

```
UseCases/Organizacao/Cadastrar/
  ICadastrarOrganizacaoUseCase.cs
  CadastrarOrganizacaoUseCase.cs
  CadastrarOrganizacaoValidator.cs
```

```csharp
namespace {NomeApi}.Application.UseCases.Organizacao.Cadastrar;

public interface ICadastrarOrganizacaoUseCase : ICadastrarUseCase<RequestCadastrarOrganizacao, ResponseOrganizacao>;
```

A interface concreta existe para o DI e para o controller pedirem **um** use case específico: injetar `ICadastrarUseCase<RequestX, ResponseX>` funciona até aparecerem dois use cases com os mesmos tipos (cadastrar pelo usuário e pelo sistema cliente), e aí o DI passa a resolver o último registrado, em silêncio.

> Como as pastas têm o nome da entidade (`UseCases/Organizacao`), dentro delas `Organizacao` é o namespace e não a classe. Use o alias `using Entidades = {NomeApi}.Domain.Entities;` e escreva `Entidades.Organizacao`, ou o compilador reclama de "namespace usado como tipo".

### Exemplo completo: cadastrar

```csharp
using {NomeApi}.Application.Extension;
using {NomeApi}.Communication.Requests;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Repositories;
using {NomeApi}.Exceptions;
using {NomeApi}.Exceptions.ExceptionsBase;
using MapearAuto;
using Entidades = {NomeApi}.Domain.Entities;

namespace {NomeApi}.Application.UseCases.Organizacao.Cadastrar;

public sealed class CadastrarOrganizacaoUseCase(
    IOrganizacaoRepository organizacaoRepository,
    IUnitOfWork unitOfWork,
    IMapper mapper) : ICadastrarOrganizacaoUseCase
{
    public async Task<ResponseOrganizacao> Execute(RequestCadastrarOrganizacao request, CancellationToken cancellationToken)
    {
        await Validar(request, cancellationToken);

        var organizacao = mapper.Map<Entidades.Organizacao>(request);
        await organizacaoRepository.Adicionar(organizacao, cancellationToken);
        await unitOfWork.CommitAsync(cancellationToken);

        return mapper.Map<ResponseOrganizacao>(organizacao);
    }

    private async Task Validar(RequestCadastrarOrganizacao request, CancellationToken cancellationToken)
    {
        var erros = new CadastrarOrganizacaoValidator().Validate(request).ToListErros();

        if (!string.IsNullOrWhiteSpace(request.Nome)
            && await organizacaoRepository.ExisteOrganizacaoComNome(request.Nome.Trim(), cancellationToken))
            erros.Add(ResourceMessagesException.NOME_DE_ORGANIZACAO_JA_EXISTE);

        if (erros.Count > 0)
            throw new ErrorOnValidationException(erros);
    }
}
```

```csharp
using {NomeApi}.Communication.Requests;
using {NomeApi}.Exceptions;
using FluentValidation;

namespace {NomeApi}.Application.UseCases.Organizacao.Cadastrar;

public sealed class CadastrarOrganizacaoValidator : AbstractValidator<RequestCadastrarOrganizacao>
{
    public CadastrarOrganizacaoValidator()
    {
        RuleFor(request => request.Nome).NotEmpty().WithMessage(ResourceMessagesException.NOME_VAZIO);
        RuleFor(request => request.Descricao).NotEmpty().WithMessage(ResourceMessagesException.DESCRICAO_VAZIA);
        RuleFor(request => request.RemetenteEmail).EmailAddress().WithMessage(ResourceMessagesException.EMAIL_REMETENTE_INVALIDO)
            .When(request => !string.IsNullOrWhiteSpace(request.RemetenteEmail));
    }
}
```

### Regras do use case

1. **Validação acumulada, uma exceção só.** FluentValidation e as regras que dependem do banco (unicidade, existência de perfis) vão para a mesma `List<string>`, e no fim lança **um** `ErrorOnValidationException`. Lançar no primeiro erro obriga o cliente a corrigir um campo por requisição.
2. **Regra de banco só depois de o campo passar no básico** (`!string.IsNullOrWhiteSpace(...)`): consultar o banco com `null` gera erro duplicado ("vazio" e "já existe") ou exceção.
3. **Id chega como `string?`** e é convertido por `IdValidator` (abaixo). `Guid` na assinatura faria o model binding responder 400 com mensagem padrão do ASP.NET, fora do formato `ResponseErro`.
4. **Não encontrado = `NotFoundException`** (404). Registro de outra organização também é "não encontrado" — nunca 403, que confirmaria que o id existe.
5. **Commit uma vez**, no fim, pelo `IUnitOfWork`. Repositório não faz `SaveChanges`.
6. **Concorrência de unicidade:** a checagem `Existe...` evita a maioria dos duplicados, mas dois requests simultâneos passam por ela. O índice único no banco é a garantia final, e o `UnitOfWork` traduz a violação (SQLSTATE `23505`) em `ConflictException` 409 ([infraestrutura.md](infraestrutura.md#unit-of-work)).
7. **Use case não chama outro use case.** Lógica comum vai para um serviço no Domain/Infrastructure ou para um método estático na Application. Use case chamando use case duplica validação e commits.
8. `sealed`, construtor primário, `CancellationToken` repassado a **toda** chamada async.

### Alterar, excluir e pegar por id

```csharp
public async Task Execute(string? id, RequestAlterarOrganizacao request, CancellationToken cancellationToken)
{
    var erros = new List<string>();
    var idOrganizacao = IdValidator.Converter(id, erros);
    erros.AddRange(new AlterarOrganizacaoValidator().Validate(request).ToListErros());

    if (erros.Count > 0)
        throw new ErrorOnValidationException(erros);

    var organizacao = await organizacaoRepository.PegarOrganizacaoPorId(idOrganizacao, cancellationToken)
        ?? throw new NotFoundException(ResourceMessagesException.ORGANIZACAO_NAO_ENCONTRADA);

    if (await organizacaoRepository.ExisteOutraOrganizacaoComNome(request.Nome!.Trim(), organizacao.Id, cancellationToken))
        throw new ErrorOnValidationException([ResourceMessagesException.NOME_DE_ORGANIZACAO_JA_EXISTE]);

    mapper.Map(request, organizacao);          // destino existente, rastreado pelo EF
    await unitOfWork.CommitAsync(cancellationToken);
}
```

- Alterar carrega **com tracking** (`PegarOrganizacaoPorId`) e mapeia por cima (`mapper.Map(request, entidade)`); o `Id`, o `DataCriacaoUtc` e o `IdOrganizacao` são `Ignore()` no perfil, senão um request sem esses campos zera os valores.
- Excluir: usuário é exclusão **lógica** (`Status = Excluido`, os tokens removidos); as demais entidades são exclusão física, com `ORGANIZACAO_POSSUI_USUARIOS` ou a FK do banco (`23503` → `ConflictException`) impedindo apagar o que está em uso.
- Pegar por id devolve 404 quando não acha; nunca `null` com 200.

## Validação

### `FluentValidationExtension`

```csharp
using System.Text.RegularExpressions;
using {NomeApi}.Exceptions;
using FluentValidation;
using FluentValidation.Results;

namespace {NomeApi}.Application.Extension;

public static partial class FluentValidationExtension
{
    public static List<string> ToListErros(this ValidationResult resultado) =>
        resultado.Errors.Select(erro => erro.ErrorMessage).Distinct().ToList();

    public static IRuleBuilderOptions<T, string?> Cpf<T>(this IRuleBuilder<T, string?> regra) =>
        regra.Must(CpfValido).WithMessage(ResourceMessagesException.CPF_INVALIDO);

    public static IRuleBuilderOptions<T, string?> Telefone<T>(this IRuleBuilder<T, string?> regra) =>
        regra.Must(telefone => string.IsNullOrWhiteSpace(telefone) || ApenasDigitos(telefone).Length is 10 or 11)
            .WithMessage(ResourceMessagesException.TELEFONE_INVALIDO);

    public static IRuleBuilderOptions<T, string?> IdValido<T>(this IRuleBuilder<T, string?> regra) =>
        regra.Must(id => Guid.TryParse(id, out var valor) && valor != Guid.Empty)
            .WithMessage(ResourceMessagesException.ID_INVALIDO);

    public static IRuleBuilderOptions<T, string?> DataValida<T>(this IRuleBuilder<T, string?> regra, string mensagem) =>
        regra.Must(data => DataValidator.TentarConverter(data, out _)).WithMessage(mensagem);

    public static IRuleBuilderOptions<T, string?> SenhaForte<T>(this IRuleBuilder<T, string?> regra) =>
        regra.Must(SenhaValidator.SenhaForte).WithMessage(ResourceMessagesException.SENHA_INVALIDA);

    public static string ApenasDigitos(string texto) => DigitosRegex().Replace(texto, string.Empty);

    private static bool CpfValido(string? cpf)
    {
        if (string.IsNullOrWhiteSpace(cpf))
            return false;

        var digitos = ApenasDigitos(cpf);
        if (digitos.Length != 11 || digitos.Distinct().Count() == 1)
            return false;

        var numeros = digitos.Select(c => c - '0').ToArray();
        return DigitoVerificador(numeros, 9) == numeros[9] && DigitoVerificador(numeros, 10) == numeros[10];
    }

    private static int DigitoVerificador(int[] numeros, int quantidade)
    {
        var soma = 0;
        for (var i = 0; i < quantidade; i++)
            soma += numeros[i] * (quantidade + 1 - i);

        var resto = soma % 11;
        return resto < 2 ? 0 : 11 - resto;
    }

    [GeneratedRegex(@"\D")]
    private static partial Regex DigitosRegex();
}
```

O CPF é **gravado só com dígitos** (o perfil de mapeamento aplica `ApenasDigitos`): `123.456.789-09` e `12345678909` gravados como textos diferentes furam o índice único.

### `Validators/`

```csharp
using {NomeApi}.Exceptions;

namespace {NomeApi}.Application.Validators;

// FluentValidation não valida instância nula (AbstractValidator<string?> lança com null), por isso o id é estático.
public static class IdValidator
{
    public static Guid Converter(string? id, List<string> erros)
    {
        if (string.IsNullOrWhiteSpace(id))
        {
            erros.Add(ResourceMessagesException.ID_VAZIO);
            return Guid.Empty;
        }

        if (!Guid.TryParse(id.Trim(), out var valor) || valor == Guid.Empty)
        {
            erros.Add(ResourceMessagesException.ID_INVALIDO);
            return Guid.Empty;
        }

        return valor;
    }

    public static Guid ConverterOuFalhar(string? id)
    {
        var erros = new List<string>();
        var valor = Converter(id, erros);
        return erros.Count == 0 ? valor : throw new ErrorOnValidationException(erros);
    }
}
```

```csharp
using System.Globalization;

namespace {NomeApi}.Application.Validators;

public static class DataValidator
{
    public const string Formato = "dd/MM/yyyy";

    // InvariantCulture: com a cultura do servidor (en-US num container) "31/12/2026" não converte.
    public static bool TentarConverter(string? texto, out DateOnly data) =>
        DateOnly.TryParseExact(texto?.Trim(), Formato, CultureInfo.InvariantCulture, DateTimeStyles.None, out data);
}
```

```csharp
namespace {NomeApi}.Application.Validators;

public static class SenhaValidator
{
    public const int TamanhoMinimo = 8;

    public static bool SenhaForte(string? senha) =>
        !string.IsNullOrEmpty(senha)
        && senha.Length >= TamanhoMinimo
        && senha.Any(char.IsUpper)
        && senha.Any(char.IsLower)
        && senha.Any(char.IsDigit)
        && senha.Any(c => !char.IsLetterOrDigit(c));
}
```

O `IGeradorSenhaValida` (Infrastructure) gera senhas que passam nesta regra; os testes conferem isso.

### Validar enum vindo como texto

```csharp
RuleFor(request => request.Status)
    .NotEmpty().WithMessage(ResourceMessagesException.STATUS_VAZIO)
    .Must(status => EnumUtil.TextoEnumValido<StatusUsuario>(status, [nameof(StatusUsuario.Indefinido)]))
    .When(request => !string.IsNullOrWhiteSpace(request.Status))
    .WithMessage(ResourceMessagesException.STATUS_INVALIDO.Replace("{lista}",
        EnumUtil.PegarNomesEnumSeparadosPorVirgula<StatusUsuario>([nameof(StatusUsuario.Indefinido)])));
```

O `When` antes do `WithMessage` vale para a regra inteira encadeada; repita `NotEmpty` numa regra separada quando precisar das duas mensagens independentes.

## Mapeamento (MapearAuto)

**AutoMapper é proibido** (licença comercial a partir da v15). O **MapearAuto** tem a mesma API para o que usamos: `using MapearAuto;`, `Profile`, `CreateMap`, `ForMember(...Ignore/MapFrom)`, `ConvertUsing`, `ConstructUsing`, `BeforeMap`/`AfterMap`, `mapper.Map<T>(origem)`, `mapper.Map(origem, destino)`, coleções, enum ↔ string, `AssertConfigurationIsValid()`.

**Não suportado** — não use: `ReverseMap` (declare os dois `CreateMap`), `ProjectTo` (consulte e mapeie a lista), `ITypeConverter`/`IValueResolver` (use `MapFrom`/`ConvertUsing` com lambda), `Condition`, `ForPath`, `Include`/herança de mapas, mapeamento por construtor (DTOs com setter).

```csharp
using {NomeApi}.Application.Extension;
using {NomeApi}.Communication.Requests;
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Entities;
using MapearAuto;

namespace {NomeApi}.Application.Mapeamento;

public sealed class AutoMapping : Profile
{
    public AutoMapping()
    {
        RequestParaDominio();
        DominioParaResponse();
    }

    private void RequestParaDominio()
    {
        CreateMap<RequestCadastrarOrganizacao, Organizacao>()
            .ForMember(destino => destino.Id, opcao => opcao.Ignore())
            .ForMember(destino => destino.DataCriacaoUtc, opcao => opcao.Ignore())
            .ForMember(destino => destino.Nome, opcao => opcao.MapFrom(origem => origem.Nome!.Trim()));

        CreateMap<RequestAlterarOrganizacao, Organizacao>()
            .ForMember(destino => destino.Id, opcao => opcao.Ignore())
            .ForMember(destino => destino.DataCriacaoUtc, opcao => opcao.Ignore())
            .ForMember(destino => destino.Nome, opcao => opcao.MapFrom(origem => origem.Nome!.Trim()));

        CreateMap<RequestCadastrarUsuario, Usuario>()
            .ForMember(destino => destino.Id, opcao => opcao.Ignore())
            .ForMember(destino => destino.DataCriacaoUtc, opcao => opcao.Ignore())
            .ForMember(destino => destino.Senha, opcao => opcao.Ignore())               // o use case encripta
            .ForMember(destino => destino.Status, opcao => opcao.Ignore())              // nasce Inativo
            .ForMember(destino => destino.IdOrganizacao, opcao => opcao.Ignore())       // resolvida pelo use case
            .ForMember(destino => destino.Organizacao, opcao => opcao.Ignore())
            .ForMember(destino => destino.PerfisAcesso, opcao => opcao.Ignore())        // carregados do banco pelo nome
            .ForMember(destino => destino.Permissoes, opcao => opcao.Ignore())
            .ForMember(destino => destino.Email, opcao => opcao.MapFrom(origem => origem.Email!.Trim().ToLowerInvariant()))
            .ForMember(destino => destino.Cpf, opcao => opcao.MapFrom(origem => FluentValidationExtension.ApenasDigitos(origem.Cpf!)));
    }

    private void DominioParaResponse()
    {
        CreateMap<Organizacao, ResponseOrganizacao>();

        CreateMap<Usuario, ResponseDadosUsuario>()
            // Explícito e protegido contra nulo: no cadastro a navegação Organizacao ainda não foi carregada
            // (só o IdOrganizacao foi atribuído) e o flattening implícito lançava NullReferenceException.
            .ForMember(destino => destino.OrganizacaoNome, opcao => opcao.MapFrom(origem => origem.Organizacao != null ? origem.Organizacao.Nome : string.Empty))
            .ForMember(destino => destino.PerfisAcesso, opcao => opcao.MapFrom(origem => origem.PerfisAcesso.Select(perfil => perfil.Nome).ToList()))
            .ForMember(destino => destino.Permissoes, opcao => opcao.MapFrom(origem => origem.Permissoes.Select(permissao => permissao.Nome).ToList()));
        // Status sai como texto (enum → string).
    }
}
```

Regras:
- **Singleton**: `services.AddSingleton(new MapperConfiguration(o => o.AddProfile(new AutoMapping())).CreateMapper())`. A configuração é imutável; `AddScoped` refaz tudo a cada requisição.
- Todo campo do destino que **não** vem do request é `Ignore()` explícito — em especial `Id`, `DataCriacaoUtc`, `IdOrganizacao`, `Senha`, `Status` e navegações. Sem isso, um request com um campo de mesmo nome sobrescreve o que não devia (mass assignment).
- Response **nunca** tem `Senha`, hash de token ou `IdOrganizacao` de outra organização.
- Um teste chama `AssertConfigurationIsValid()` ([testes.md](testes.md#mapeamento)).

## Pesquisa OData

A action recebe `ODataQueryOptions<TEntidade>` já montado pela API ([api-e-pipeline.md](api-e-pipeline.md#odata)) e o repassa ao use case. O use case escolhe a consulta-base (com o escopo certo) e chama `PaginacaoOData`.

```csharp
using {NomeApi}.Communication.Responses;
using {NomeApi}.Domain.Entities;
using {NomeApi}.Domain.Repositories;
using MapearAuto;
using Microsoft.AspNetCore.OData.Query;
using Microsoft.AspNetCore.OData.Query.Validator;

namespace {NomeApi}.Application.Pesquisa;

public static class PaginacaoOData
{
    public const int TamanhoPadrao = 20;
    public const int TamanhoMaximo = 100;

    private static readonly ODataValidationSettings Validacao = new()
    {
        MaxTop = TamanhoMaximo,
        MaxNodeCount = 100,
        AllowedQueryOptions = AllowedQueryOptions.Filter | AllowedQueryOptions.OrderBy
            | AllowedQueryOptions.Top | AllowedQueryOptions.Skip
    };

    private static readonly ODataQuerySettings Configuracao = new()
    {
        // O EF traduz o acesso a navegação nula; a checagem de nulo do OData só polui o SQL.
        HandleNullPropagation = HandleNullPropagationOption.False
    };

    public static async Task<ResponsePaginado<TResponse>> Paginar<TEntidade, TResponse>(
        IQueryable<TEntidade> consulta,
        ODataQueryOptions<TEntidade> opcoes,
        IExecutorConsulta executorConsulta,
        IMapper mapper,
        CancellationToken cancellationToken) where TEntidade : EntityBase
    {
        // Lança ODataException (400 PARAMETROS_PESQUISA_INVALIDOS no tratador): $top acima do máximo, $expand, $select...
        opcoes.Validate(Validacao);

        var filtrada = opcoes.Filter is null
            ? consulta
            : (IQueryable<TEntidade>)opcoes.Filter.ApplyTo(consulta, Configuracao);

        // Conta DEPOIS do filtro: contar a consulta-base dava "1.000 resultados" para um filtro que achou 3.
        var quantidadeTotal = await executorConsulta.ContarAsync(filtrada, cancellationToken);

        // Ordem estável: sem ThenBy(Id), registros com o mesmo valor de ordenação trocam de página entre requisições.
        var ordenada = opcoes.OrderBy is null
            ? filtrada.OrderBy(entidade => entidade.Id)
            : opcoes.OrderBy.ApplyTo(filtrada, Configuracao).ThenBy(entidade => entidade.Id);

        var tamanho = opcoes.Top?.Value is > 0 and var top ? top : TamanhoPadrao;
        var pular = opcoes.Skip?.Value ?? 0;

        var itens = await executorConsulta.ListarAsync(ordenada.Skip(pular).Take(tamanho), cancellationToken);

        return new ResponsePaginado<TResponse>(mapper.Map<List<TResponse>>(itens), pular / tamanho + 1, tamanho, quantidadeTotal);
    }
}
```

Use case de pesquisa:

```csharp
public sealed class PesquisarOrganizacaoUseCase(
    IOrganizacaoRepository organizacaoRepository,
    IExecutorConsulta executorConsulta,
    IMapper mapper) : IPesquisarOrganizacaoUseCase
{
    public Task<ResponsePaginado<ResponseOrganizacao>> Execute(ODataQueryOptions<Entidades.Organizacao> opcoes, CancellationToken cancellationToken) =>
        PaginacaoOData.Paginar<Entidades.Organizacao, ResponseOrganizacao>(
            organizacaoRepository.AsQueryable(), opcoes, executorConsulta, mapper, cancellationToken);
}
```

Regras:
- **Sem resultado = 200 com `Resultados` vazio.** 204/404 numa pesquisa obriga o cliente a tratar três respostas para a mesma situação.
- **Escopo antes do filtro do cliente.** A consulta-base já vem restrita: entidade de negócio pelo filtro global de tenant; usuário por `AsQueryable(idOrganizacao)` quando quem pesquisa não é administrador. O `$filter` do cliente só estreita, nunca amplia.
- **Nada de `$expand` e `$select`**: o resultado passa pelo MapearAuto para o `Response*`, e expandir navegações abriria o grafo (incluindo `Senha` de usuário).
- Propriedades sensíveis ficam **fora do modelo EDM** (`Senha`, hashes), senão `$filter=startswith(Senha,'$2a$13$a')` permite adivinhar o hash por tentativa. Quem monta o EDM é a API ([api-e-pipeline.md](api-e-pipeline.md#odata)).
- A consulta-base vem **sem tracking** (`AsNoTracking` no repositório).

## Cadastro em lote

Endpoint para sistema cliente (`POST /organizacao/lote`, `[SistemaClienteAutenticado]`). Processa o que for válido e devolve o que foi recusado com o motivo — o lote não falha inteiro por um item ruim.

```csharp
public sealed class CadastrarOrganizacaoEmLoteUseCase(
    IOrganizacaoRepository organizacaoRepository,
    IUnitOfWork unitOfWork,
    IMapper mapper) : ICadastrarOrganizacaoEmLoteUseCase
{
    public const int TamanhoMaximoLote = 500;

    public async Task<ResponseCadastrarEmLote<RequestCadastrarOrganizacao, ResponseOrganizacao>> Execute(
        IList<RequestCadastrarOrganizacao> requests, CancellationToken cancellationToken)
    {
        var resposta = new ResponseCadastrarEmLote<RequestCadastrarOrganizacao, ResponseOrganizacao>();

        if (requests is null || requests.Count == 0)
            throw new ErrorOnValidationException([ResourceMessagesException.LISTA_DE_ORGANIZACAO_VAZIA]);

        if (requests.Count > TamanhoMaximoLote)
            throw new ErrorOnValidationException([ResourceMessagesException.LOTE_MUITO_GRANDE.Replace("{maximo}", TamanhoMaximoLote.ToString(CultureInfo.InvariantCulture))]);   // using System.Globalization

        var validator = new CadastrarOrganizacaoValidator();
        var nomes = requests.Where(r => !string.IsNullOrWhiteSpace(r?.Nome)).Select(r => r.Nome!.Trim()).ToList();

        // Uma consulta para o lote inteiro, não uma por item.
        var existentes = new HashSet<string>(
            await organizacaoRepository.PegarNomesExistentes(nomes, cancellationToken), StringComparer.OrdinalIgnoreCase);
        var vistosNoLote = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
        var cadastradas = new List<Entidades.Organizacao>();

        foreach (var request in requests)
        {
            List<string> erros = request is null ? [ResourceMessagesException.DADOS_INVALIDOS] : validator.Validate(request).ToListErros();

            if (request is not null && !string.IsNullOrWhiteSpace(request.Nome))
            {
                var nome = request.Nome.Trim();
                if (existentes.Contains(nome))
                    erros.Add(ResourceMessagesException.NOME_DE_ORGANIZACAO_JA_EXISTE);
                else if (!vistosNoLote.Add(nome))
                    erros.Add(ResourceMessagesException.NOME_DE_ORGANIZACAO_REPETIDO);
            }

            if (erros.Count > 0)
            {
                resposta.Erros.Add(new ResponseErroCadastroLote<RequestCadastrarOrganizacao> { Request = request, MensagensDeErro = erros });
                continue;
            }

            var organizacao = mapper.Map<Entidades.Organizacao>(request!);
            await organizacaoRepository.Adicionar(organizacao, cancellationToken);
            cadastradas.Add(organizacao);
        }

        if (cadastradas.Count > 0)
            await unitOfWork.CommitAsync(cancellationToken);

        resposta.Cadastrados = mapper.Map<List<ResponseOrganizacao>>(cadastradas);
        return resposta;
    }
}
```

- **Limite de tamanho** (`LOTE_MUITO_GRANDE`): sem ele um lote de 100 mil itens segura uma transação e a memória do processo.
- **Repetidos dentro do lote** são detectados à parte (`NOME_DE_ORGANIZACAO_REPETIDO`): a consulta ao banco não os vê, e o índice único derrubaria o commit inteiro.
- **Um commit** no fim. Se ele falhar por concorrência (`ConflictException`), o lote inteiro volta com 409 — o cliente reenvia.
- O status HTTP é 200 mesmo com erros parciais; o campo `Resultado` (`SucessoTotal`, `SucessoParcial`, `Falha`) diz o que houve.

## Injeção de dependência

```csharp
using {NomeApi}.Application.Mapeamento;
using MapearAuto;
using Microsoft.Extensions.DependencyInjection;

namespace {NomeApi}.Application.Extension;

public static class DependencyInjectionExtension
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddSingleton(new MapperConfiguration(opcoes => opcoes.AddProfile(new AutoMapping())).CreateMapper());
        AdicionarUseCases(services);
        return services;
    }

    // Todo use case concreto é registrado pelas suas interfaces não genéricas terminadas em "UseCase".
    // Um use case novo não precisa de linha aqui; esquecer o registro era o erro mais comum.
    private static void AdicionarUseCases(IServiceCollection services)
    {
        var useCases = typeof(DependencyInjectionExtension).Assembly.GetTypes()
            .Where(tipo => tipo is { IsClass: true, IsAbstract: false } && tipo.Name.EndsWith("UseCase", StringComparison.Ordinal));

        foreach (var useCase in useCases)
            foreach (var interfaceUseCase in useCase.GetInterfaces()
                         .Where(i => !i.IsGenericType && i.Name.EndsWith("UseCase", StringComparison.Ordinal)))
                services.AddScoped(interfaceUseCase, useCase);
    }
}
```

`Microsoft.Extensions.DependencyInjection.Abstractions` chega pela `FrameworkReference` que o pacote `Microsoft.AspNetCore.OData` traz; não adicione o pacote à parte.

## Checklist da Application

- [ ] Nenhum `using Microsoft.EntityFrameworkCore` (`ToListAsync`/`CountAsync` só pelo `IExecutorConsulta`).
- [ ] Use case `sealed`, interface concreta, pasta `UseCases/{Entidade}/{Operacao}/`.
- [ ] Erros acumulados e um único `ErrorOnValidationException`; mensagens do `.resx`.
- [ ] Id como `string?` convertido por `IdValidator`.
- [ ] Registro de outra organização devolve 404.
- [ ] `Ignore()` em `Id`, `DataCriacaoUtc`, `IdOrganizacao`, `Senha`, `Status` e navegações nos mapas de request.
- [ ] Pesquisa: conta com filtro, `ThenBy(Id)`, `MaxTop`, sem `$expand`/`$select`, 200 com lista vazia.
- [ ] Lote com tamanho máximo e detecção de repetidos no próprio lote.

# Exceptions e Communication

## Regra de arquivos

Todos os `.cs`, `.resx` e `.json` em **UTF-8** (com ou sem BOM, mas sempre UTF-8). Arquivos em Windows-1252 aparecem como `Organiza��o` no Swagger e no `.resx` e geram mensagens corrompidas para o cliente. Ao gerar com o Claude isso já sai certo; ao revisar, procure `�` nos arquivos.

## Exceptions

Projeto `{NomeApi}.Exceptions`, sem dependências. Namespace das exceções: `{NomeApi}.Exceptions.ExceptionsBase`.

```csharp
using System.Net;

namespace {NomeApi}.Exceptions.ExceptionsBase;

public abstract class ExceptionBase : SystemException
{
    protected ExceptionBase(string message) : base(message) { }

    public abstract IList<string> PegarMensagensDeErro();
    public abstract HttpStatusCode PegarStatusCode();
}

public sealed class ErrorOnValidationException : ExceptionBase
{
    private readonly IList<string> _mensagensDeErro;

    public ErrorOnValidationException(IList<string> mensagensDeErro) : base(string.Join(" | ", mensagensDeErro)) =>
        _mensagensDeErro = mensagensDeErro;

    public override IList<string> PegarMensagensDeErro() => _mensagensDeErro;
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.BadRequest;
}

public sealed class NotFoundException(string message) : ExceptionBase(message)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.NotFound;
}

public sealed class UnauthorizedException(string message) : ExceptionBase(message)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Unauthorized;
}

public sealed class ForbiddenException(string message) : ExceptionBase(message)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Forbidden;
}

public sealed class ConflictException(string message) : ExceptionBase(message)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Conflict;
}

public sealed class ExpiredSessionException() : ExceptionBase(ResourceMessagesException.SESSAO_EXPIRADA)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Unauthorized;
}

public sealed class InvalidLoginUsuarioException() : ExceptionBase(ResourceMessagesException.EMAIL_OU_SENHA_INVALIDOS)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Unauthorized;
}

public sealed class InvalidLoginSistemaClienteException() : ExceptionBase(ResourceMessagesException.APP_ID_OU_SENHA_INVALIDOS)
{
    public override IList<string> PegarMensagensDeErro() => [Message];
    public override HttpStatusCode PegarStatusCode() => HttpStatusCode.Unauthorized;
}
```

(Uma classe por arquivo.) `ErrorOnValidationException` passa as mensagens para a `Message` da base: com `string.Empty`, como já foi, o log mostrava "Exception of type ..." sem dizer o que estava errado.

```csharp
using System.Globalization;

namespace {NomeApi}.Exceptions;

// Para testes que comparam a mensagem pelo nome da chave. O nome não termina em "Exception" (CA1711): não é exceção.
public static class MensagensExcecao
{
    public static string PegarTexto(string chave) =>
        ResourceMessagesException.ResourceManager.GetString(chave, ResourceMessagesException.Culture ?? CultureInfo.CurrentUICulture)!;
}
```

### Uso das mensagens

- Nunca texto fixo em exceção, validator ou filtro: `ResourceMessagesException.CHAVE`.
- Chaves em `SNAKE_CASE_MAIUSCULO`, texto em pt-BR.
- Placeholders `{nome}` substituídos com `.Replace("{nome}", valor)`.
- Mensagens de login **não dizem qual campo errou** (`EMAIL_OU_SENHA_INVALIDOS`) — dizer "e-mail não encontrado" permite enumerar usuários.

### Chaves necessárias para Usuário, Sistema Cliente e Organização

| Chave | Texto |
|---|---|
| `ERRO_DESCONHECIDO` | Ocorreu um erro inesperado. Tente novamente mais tarde. |
| `NENHUMA_ALTERACAO` | Nenhuma alteração foi informada. |
| `DADOS_INVALIDOS` | Os dados informados não conferem. |
| `ID_VAZIO` | O identificador deve ser informado. |
| `ID_INVALIDO` | O identificador informado é inválido. |
| `NOME_VAZIO` | O nome deve ser informado. |
| `DESCRICAO_VAZIA` | A descrição deve ser informada. |
| `STATUS_VAZIO` | O status deve ser informado. |
| `STATUS_INVALIDO` | Status inválido. Valores permitidos: {lista}. |
| `REGISTRO_DUPLICADO` | Já existe um registro com estes dados. |
| `REGISTRO_EM_USO` | O registro está em uso e não pode ser excluído. |
| `LOTE_MUITO_GRANDE` | O lote pode ter no máximo {maximo} itens. |
| `PARAMETROS_PESQUISA_INVALIDOS` | Parâmetros de pesquisa inválidos: {detalhes} |
| `LIMITE_REQUISICOES_EXCEDIDO` | Limite de requisições excedido. Aguarde e tente novamente. |
| `SEM_TOKEN` | O token de acesso não foi informado. |
| `TOKEN_INVALIDO` | O token de acesso é inválido. |
| `TOKEN_EXPIRADO` | O token de acesso expirou. |
| `SESSAO_EXPIRADA` | A sessão expirou. Faça login novamente. |
| `SEM_PERMISSAO` | Você não tem a permissão "{permissao}". |
| `SOMENTE_ADMINISTRADOR` | Somente administradores podem executar esta operação. |
| `TOKEN_APLICACAO_AUSENTE` | O token da aplicação não foi informado. |
| `TOKEN_APLICACAO_INVALIDO` | O token da aplicação é inválido. |
| `EMAIL_OU_SENHA_INVALIDOS` | E-mail ou senha inválidos. |
| `APP_ID_OU_SENHA_INVALIDOS` | AppId ou senha inválidos. |
| `REFRESH_TOKEN_VAZIO` | O refresh token deve ser informado. |
| `USUARIO_NAO_ENCONTRADO` | Usuário não encontrado. |
| `EMAIL_VAZIO` | O e-mail deve ser informado. |
| `EMAIL_INVALIDO` | O e-mail informado é inválido. |
| `EMAIL_JA_EXISTE` | Já existe um usuário com este e-mail. |
| `CPF_VAZIO` | O CPF deve ser informado. |
| `CPF_INVALIDO` | O CPF informado é inválido. |
| `CPF_JA_EXISTE` | Já existe um usuário com este CPF na organização. |
| `TELEFONE_INVALIDO` | O telefone informado é inválido. |
| `SENHA_VAZIA` | A senha deve ser informada. |
| `SENHA_INVALIDA` | A senha deve ter no mínimo 8 caracteres, com letra maiúscula, minúscula, número e caractere especial. |
| `SENHA_ATUAL_INCORRETA` | A senha atual não confere. |
| `PERFIL_ACESSO_VAZIO` | Há perfil de acesso vazio na lista. |
| `PERMISSAO_VAZIA` | Há permissão vazia na lista. |
| `PERFIS_ACESSO_NAO_ENCONTRADOS` | Perfis de acesso não encontrados: {lista}. |
| `PERMISSOES_NAO_ENCONTRADAS` | Permissões não encontradas: {lista}. |
| `AUTO_EXCLUSAO` | Não é possível excluir o próprio usuário. |
| `USUARIO_JA_EXCLUIDO` | O usuário já foi excluído. |
| `SEM_PERMISSAO_ALTERAR_ORGANIZACAO` | Somente administradores podem alterar a organização de um usuário. |
| `SEM_PERMISSAO_ALTERAR_OUTRO_USUARIO` | Você só pode alterar outro usuário com a permissão "{permissao}". |
| `TOKEN_ATIVACAO_VAZIO` | O token de ativação deve ser informado. |
| `TOKEN_ATIVACAO_NAO_ENCONTRADO` | Token de ativação não encontrado. |
| `TOKEN_ATIVACAO_EXPIRADO` | O token de ativação expirou. Solicite um novo. |
| `TOKEN_NOVA_SENHA_VAZIO` | O token de nova senha deve ser informado. |
| `TOKEN_NOVA_SENHA_NAO_ENCONTRADO` | Token de nova senha não encontrado. |
| `TOKEN_NOVA_SENHA_EXPIRADO` | O token de nova senha expirou. Solicite um novo. |
| `ATIVACAO_SOMENTE_USUARIOS_INATIVOS` | Só é possível renovar a ativação de usuários inativos. |
| `ORGANIZACAO_NAO_ENCONTRADA` | Organização não encontrada. |
| `ORGANIZACAO_VAZIA` | A organização deve ser informada. |
| `NOME_DE_ORGANIZACAO_JA_EXISTE` | Já existe uma organização com este nome. |
| `NOME_DE_ORGANIZACAO_REPETIDO` | O nome da organização está repetido no lote. |
| `LISTA_DE_ORGANIZACAO_VAZIA` | A lista de organizações está vazia. |
| `ORGANIZACAO_POSSUI_USUARIOS` | A organização possui usuários e não pode ser excluída. |
| `EMAIL_REMETENTE_INVALIDO` | O e-mail do remetente é inválido. |
| `SISTEMA_CLIENTE_NAO_ENCONTRADO` | Sistema cliente não encontrado. |
| `APP_ID_VAZIO` | O AppId deve ser informado. |
| `APP_ID_INVALIDO` | O AppId informado é inválido. |
| `JOB_NAO_ENCONTRADO` | Job não encontrado. |
| `ATIVO_VAZIO` | Informe se o job deve ficar ativo. |
| `MENSAGERIA_DISPONIVEL` | Mensageria disponível. |
| `MENSAGERIA_INDISPONIVEL` | Mensageria indisponível. |
| `ENVIAR_EMAIL_DISPONIVEL` | Envio de e-mail disponível. |
| `ENVIAR_EMAIL_INDISPONIVEL` | Envio de e-mail indisponível. |
| `ARMAZENADOR_DE_ARQUIVOS_DISPONIVEL` | Armazenamento de arquivos disponível. |
| `ARMAZENADOR_DE_ARQUIVOS_INDISPONIVEL` | Armazenamento de arquivos indisponível. |

O `/dotnet-api crud` acrescenta `{ENTIDADE}_NAO_ENCONTRADO(A)` e as de cada campo ([crud.md](crud.md#chaves-do-resx)).

### `ResourceMessagesException.resx`

Cabeçalho padrão de `.resx` (o `resheader` e o `xsd:schema` que o Visual Studio gera) seguido de um `data` por chave:

```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
  <!-- xsd:schema padrão do .resx (copie de qualquer .resx gerado pelo VS) -->
  <resheader name="resmimetype"><value>text/microsoft-resx</value></resheader>
  <resheader name="version"><value>2.0</value></resheader>
  <resheader name="reader"><value>System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value></resheader>
  <resheader name="writer"><value>System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value></resheader>
  <data name="ERRO_DESCONHECIDO" xml:space="preserve">
    <value>Ocorreu um erro inesperado. Tente novamente mais tarde.</value>
  </data>
  <!-- ... uma entrada por chave, em ordem alfabética ... -->
</root>
```

### `ResourceMessagesException.Designer.cs`

Sem o Visual Studio, gere o Designer no formato abaixo (uma propriedade por chave). Ao adicionar chave nova no `.resx`, acrescente a propriedade aqui também. O `#nullable enable` é obrigatório: arquivo marcado `<auto-generated>` fica fora do contexto anulável do projeto e cada `?` vira aviso CS8669.

```csharp
//------------------------------------------------------------------------------
// <auto-generated>
//     Gerado a partir de ResourceMessagesException.resx. Mantenha em sincronia com o .resx.
// </auto-generated>
//------------------------------------------------------------------------------
#nullable enable
namespace {NomeApi}.Exceptions;

using System.Globalization;
using System.Resources;

public class ResourceMessagesException
{
    private static ResourceManager? _resourceManager;

    public static ResourceManager ResourceManager =>
        _resourceManager ??= new ResourceManager("{NomeApi}.Exceptions.ResourceMessagesException", typeof(ResourceMessagesException).Assembly);

    public static CultureInfo? Culture { get; set; }

    private static string Texto(string chave) => ResourceManager.GetString(chave, Culture)!;

    public static string ERRO_DESCONHECIDO => Texto(nameof(ERRO_DESCONHECIDO));
    public static string NENHUMA_ALTERACAO => Texto(nameof(NENHUMA_ALTERACAO));
    // ... uma linha por chave
}
```

## Communication

Projeto `{NomeApi}.Communication`, **sem nenhuma dependência** (nem `Microsoft.AspNetCore.App`): o front em .NET (Blazor, MAUI) pode referenciar os DTOs sem arrastar o ASP.NET Core. Pastas `Requests/` e `Responses/`.

Regras:
- Prefixo obrigatório `Request*`/`Response*` e o nome da operação: `RequestCadastrarUsuario`, `ResponseDadosUsuario`.
- Só propriedades públicas, **sem lógica e sem métodos** (exceto as propriedades calculadas das respostas genéricas abaixo).
- Propriedades de request são **anuláveis** (`string?`, `IList<string>?`): o validator decide o que é obrigatório e devolve a mensagem certa; um `string` não anulável faria o model binding responder 400 com mensagem padrão em inglês.
- Ids de rota e de corpo chegam como `string?` e são validados por `IdValidator` (Guid inválido vira 400 com `ID_INVALIDO`, não 500).
- XML doc (`/// <summary>`) em toda classe e propriedade: é o que aparece no Swagger. Comece com "Obrigatório -" ou "Opcional -".
- Datas em texto `dd/MM/yyyy` nos requests (validadas por `DataValidator`); nas respostas, `DateTime` em UTC (ISO 8601).
- Upload: o DTO de request **não** usa `IFormFile` (exigiria ASP.NET no Communication). O controller recebe `IFormFile` e passa `Stream` + nome + tipo ao use case num DTO da Application.

### Respostas genéricas

```csharp
using System.Text.Json.Serialization;

namespace {NomeApi}.Communication.Responses;

/// <summary>Resposta de erro da API.</summary>
public sealed class ResponseErro
{
    /// <summary>Mensagens de erro.</summary>
    public IList<string> MensagensDeErro { get; set; }

    /// <summary>Verdadeiro quando o erro é token de acesso expirado (o cliente deve usar o refresh token).</summary>
    public bool TokenEstaExpirado { get; set; }

    // [JsonConstructor]: com dois construtores públicos o System.Text.Json não escolhe nenhum e a resposta de erro
    // não desserializa (front em .NET, testes de integração e E2E).
    [JsonConstructor]
    public ResponseErro(IList<string> mensagensDeErro) => MensagensDeErro = mensagensDeErro;

    public ResponseErro(string mensagemDeErro) => MensagensDeErro = [mensagemDeErro];
}
```

```csharp
namespace {NomeApi}.Communication.Responses;

/// <summary>Página de resultados de uma pesquisa.</summary>
public sealed class ResponsePaginado<T>
{
    /// <summary>Itens da página atual.</summary>
    public IList<T> Resultados { get; init; }
    /// <summary>Página atual, começando em 1.</summary>
    public int PaginaAtual { get; init; }
    /// <summary>Quantidade de páginas com o filtro aplicado.</summary>
    public int TotalDePaginas { get; init; }
    /// <summary>Itens por página.</summary>
    public int TamanhoDaPagina { get; init; }
    /// <summary>Quantidade de itens que atendem ao filtro.</summary>
    public long QuantidadeTotal { get; init; }

    public ResponsePaginado(IList<T> resultados, int paginaAtual, int tamanhoDaPagina, long quantidadeTotal)
    {
        Resultados = resultados;
        PaginaAtual = paginaAtual;
        TamanhoDaPagina = tamanhoDaPagina;
        QuantidadeTotal = quantidadeTotal;
        TotalDePaginas = tamanhoDaPagina > 0 ? (int)Math.Ceiling(quantidadeTotal / (double)tamanhoDaPagina) : 0;
    }
}
```

```csharp
namespace {NomeApi}.Communication.Responses;

/// <summary>Resultado de um cadastro em lote: o que entrou e o que foi recusado, com os motivos.</summary>
public sealed class ResponseCadastrarEmLote<TRequest, TResponse>
{
    /// <summary>Itens cadastrados.</summary>
    public IList<TResponse> Cadastrados { get; set; } = [];
    /// <summary>Itens recusados e os motivos.</summary>
    public IList<ResponseErroCadastroLote<TRequest>> Erros { get; set; } = [];
    /// <summary>Quantidade cadastrada.</summary>
    public int TotalCadastrados => Cadastrados.Count;
    /// <summary>Quantidade recusada.</summary>
    public int TotalErros => Erros.Count;
    /// <summary>SucessoTotal, SucessoParcial, Falha ou Indefinido (lote vazio).</summary>
    public string Resultado => (Cadastrados.Count, Erros.Count) switch
    {
        (0, 0) => "Indefinido",
        (> 0, 0) => "SucessoTotal",
        (> 0, > 0) => "SucessoParcial",
        _ => "Falha"
    };
}

/// <summary>Item recusado num cadastro em lote.</summary>
public sealed class ResponseErroCadastroLote<TRequest>
{
    /// <summary>O item como foi enviado (nulo quando o erro é do lote inteiro).</summary>
    public TRequest? Request { get; set; }
    /// <summary>Motivos da recusa.</summary>
    public IList<string> MensagensDeErro { get; set; } = [];
}
```

```csharp
namespace {NomeApi}.Communication.Responses;

/// <summary>Tokens de acesso do usuário.</summary>
public sealed class ResponseTokens
{
    /// <summary>JWT de acesso (validade curta). Enviar em Authorization: Bearer.</summary>
    public string AccessToken { get; set; } = string.Empty;
    /// <summary>Token para renovar o acesso em /token/refresh-token. É trocado a cada uso: guarde sempre o último.</summary>
    public string RefreshToken { get; set; } = string.Empty;
}
```

Os demais DTOs (login, usuário, organização, sistema cliente, jobs) estão em [fluxos-de-conta.md](fluxos-de-conta.md#dtos).

### Parâmetros de pesquisa no Swagger

Não há DTO de parâmetros OData no Communication. A action de pesquisa é marcada com `[PesquisaOData]` e um `IOperationFilter` da API documenta `$filter`, `$orderby`, `$top` e `$skip` com os nomes reais ([api-e-pipeline.md](api-e-pipeline.md#swagger)).

## Checklist

- [ ] Nenhuma mensagem fixa fora do `.resx`; chave nova também no Designer.
- [ ] Arquivos em UTF-8 (sem `�`).
- [ ] Communication sem `PackageReference` nem `FrameworkReference`.
- [ ] Request com propriedades anuláveis; Id como `string?`.
- [ ] XML doc em todo DTO.

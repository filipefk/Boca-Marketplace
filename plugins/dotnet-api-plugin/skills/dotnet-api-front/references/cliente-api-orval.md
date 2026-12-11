# Cliente da API com Orval

O Orval lê o Swagger da API e gera os tipos (`Request*`, `Response*`) e um hook do TanStack Query por endpoint. Todas as chamadas passam por um único **mutator** (`src/api/cliente-http.ts`), onde ficam o token de aplicação, o bearer, a renovação e a conversão de erro.

## Pré-requisitos na API

Mudanças que o painel precisa na API gerada pela `dotnet-api`. **Proponha, mostre o diff e só altere com a confirmação do usuário.**

### 1. operationId estável no Swagger

Sem `operationId`, o Orval monta o nome a partir do verbo e da rota, e qualquer ajuste de rota renomeia hooks em todo o front. Em `API/Documentation/SwaggerExtension.cs`, dentro do `AddSwaggerGen`:

```csharp
// operationId = {Controller}{Action} (ex.: UsuarioPesquisar). O cliente gerado do painel usa esses nomes.
opcoes.CustomOperationIds(api => api.ActionDescriptor is ControllerActionDescriptor acao
    ? $"{acao.ControllerName}{acao.ActionName}"
    : null);
```

(`using Microsoft.AspNetCore.Mvc.Controllers;`). Os nomes das actions são únicos por controller nas APIs da `dotnet-api`, então o operationId não repete.

### 2. Tipos de resposta obrigatórios

Os DTOs de resposta declaram `string`/`IList<string>` não anuláveis, mas, sem configuração, o Swagger marca tudo como opcional e o TypeScript obriga `usuario.nome ?? ""` em toda parte. No mesmo `AddSwaggerGen`:

```csharp
// Propriedade não anulável no C# vira obrigatória no OpenAPI: o cliente TypeScript gerado deixa de ter tudo opcional.
opcoes.SupportNonNullableReferenceTypes();
opcoes.NonNullableReferenceTypesAsRequired();
```

Confira se os dois métodos existem na versão do Swashbuckle da API. Os `Request*` continuam opcionais (propriedades `string?`), que é o esperado: a validação é da API.

### 3. Token de aplicação do painel

O painel envia `x-app-token`. Gere um valor aleatório de 32+ caracteres, ponha no `.env.development` do painel e cadastre na API:

```
dotnet user-secrets set "Configuracoes:TokensAplicacao:TokensPermitidos:0" "<mesmo valor do VITE_APP_TOKEN>" -p src/Backend/{NomeApi}.API
```

Se já houver tokens cadastrados, use o próximo índice (`:1`, `:2`...) para não sobrescrever o de outra aplicação.

### 4. URL do front e CORS

- `Configuracoes:Front:Url` em `appsettings.Development.json` = `http://localhost:5173` (os e-mails de ativação e nova senha montam `{Url}/ativacao#token=` e `{Url}/nova-senha#token=` com ela). Em produção, a URL pública do painel.
- `Configuracoes:Cors:OrigensPermitidas` em produção com a origem do painel. Em Development a API já aceita qualquer origem loopback.
- O CORS da API libera só `GET`, `POST`, `PUT`, `DELETE` e os cabeçalhos `Authorization`, `Content-Type` e `x-app-token`. Não invente cabeçalho novo no mutator (ex.: `X-Requested-With`): o preflight falha.

## orval.config.ts

```ts
import { defineConfig } from "orval";

export default defineConfig({
  api: {
    input: { target: "./openapi/api.json" },
    output: {
      mode: "tags-split",                 // um arquivo por controller: src/api/gerado/usuario/usuario.ts
      target: "./src/api/gerado",
      schemas: "./src/api/gerado/modelos",
      client: "react-query",
      httpClient: "fetch",
      clean: true,                        // apaga o gerado antes de gerar: endpoint removido na API some do front
      formatter: "prettier",
      override: {
        mutator: { path: "./src/api/cliente-http.ts", name: "clienteHttp" },
        fetch: { includeHttpResponseReturnType: false }, // devolve só o corpo, não { data, status, headers }
      },
    },
  },
});
```

- Não ligue `override.query.useQuery` explicitamente: definido à mão, vale para **todos** os verbos e gera `useQuery` para POST/PUT/DELETE. O padrão (query para GET, mutation para o resto) é o certo.
- Os endpoints de sistema cliente (`POST /login/sistema-cliente`, `POST /organizacao/lote`) também são gerados. Não use esses hooks no painel, porque eles exigem o JWT de sistema cliente.

## Erro da API

`src/api/erro-api.ts`:

```ts
// Formato do ResponseErro da API (System.Text.Json em camelCase).
interface RespostaErro {
  mensagensDeErro?: string[];
  tokenEstaExpirado?: boolean;
}

export class ErroApi extends Error {
  readonly status: number;
  readonly mensagens: string[];
  readonly tokenEstaExpirado: boolean;

  constructor(status: number, mensagens: string[], tokenEstaExpirado = false) {
    super(mensagens[0] ?? "Erro ao comunicar com o servidor.");
    this.name = "ErroApi";
    this.status = status;
    this.mensagens = mensagens.length > 0 ? mensagens : ["Erro ao comunicar com o servidor."];
    this.tokenEstaExpirado = tokenEstaExpirado;
  }
}

const mensagensPorStatus: Record<number, string> = {
  0: "Não foi possível conectar ao servidor.",
  403: "Você não tem permissão para esta ação.",
  404: "Registro não encontrado.",
  429: "Muitas tentativas. Aguarde um pouco e tente de novo.",
  500: "Erro inesperado no servidor.",
};

export async function lerErroApi(resposta: Response): Promise<ErroApi> {
  let corpo: RespostaErro | undefined;
  try {
    corpo = (await resposta.json()) as RespostaErro;
  } catch {
    // 403 do filtro, 429 do rate limit e erros de proxy podem vir sem corpo JSON.
  }
  const mensagens = corpo?.mensagensDeErro?.filter(Boolean) ?? [];
  const padrao = mensagensPorStatus[resposta.status];
  return new ErroApi(resposta.status, mensagens.length > 0 ? mensagens : padrao ? [padrao] : [], corpo?.tokenEstaExpirado ?? false);
}

export const ehErroApi = (erro: unknown): erro is ErroApi => erro instanceof ErroApi;
```

As mensagens de negócio vêm prontas do `.resx` da API e são exibidas como vieram. O front só cria texto para o que a API não manda (sem conexão, 429 sem corpo, etc.).

## Mutator

`src/api/cliente-http.ts`. Assinatura do Orval 8 com `httpClient: 'fetch'`: recebe a URL já com a query string e um `RequestInit` com método, cabeçalhos e corpo já serializado. **Confira na primeira geração** abrindo um arquivo de `src/api/gerado` e vendo como `clienteHttp` é chamado. Se a assinatura for outra, ajuste só este arquivo.

```ts
import { ambiente } from "@/config/ambiente";
import { sessao } from "@/autenticacao/sessao";
import { renovarSessao } from "@/autenticacao/renovacao";
import { ErroApi, lerErroApi } from "./erro-api";

export type ErrorType<Erro> = ErroApi & { corpo?: Erro };
export type BodyType<Corpo> = Corpo;

async function enviar(url: string, init: RequestInit): Promise<Response> {
  const cabecalhos = new Headers(init.headers);
  cabecalhos.set("x-app-token", ambiente.tokenAplicacao);
  cabecalhos.set("Accept", "application/json");

  const token = sessao.tokenAcesso();
  if (token) cabecalhos.set("Authorization", `Bearer ${token}`);

  try {
    return await fetch(`${ambiente.urlApi}${url}`, { ...init, headers: cabecalhos });
  } catch (erro) {
    if (erro instanceof DOMException && erro.name === "AbortError") throw erro; // query cancelada pelo TanStack Query
    throw new ErroApi(0, []);
  }
}

async function lerCorpo<T>(resposta: Response): Promise<T> {
  if (resposta.status === 204) return undefined as T;
  const texto = await resposta.text();
  if (!texto) return undefined as T;
  const tipo = resposta.headers.get("content-type") ?? "";
  return (tipo.includes("json") ? JSON.parse(texto) : texto) as T;
}

export async function clienteHttp<T>(url: string, init: RequestInit = {}): Promise<T> {
  let resposta = await enviar(url, init);

  if (resposta.status === 401) {
    const erro = await lerErroApi(resposta);

    // Só o access token venceu: renova (uma vez, serializado) e repete a mesma requisição.
    // O corpo já é string ou FormData, então pode ser reenviado.
    if (erro.tokenEstaExpirado && sessao.temRefreshToken()) {
      await renovarSessao(); // se falhar, encerra a sessão e lança
      resposta = await enviar(url, init);
    } else {
      // 401 sem tokenEstaExpirado = sessão inválida (SESSAO_EXPIRADA, usuário suspenso, token revogado).
      // Tentar renovar aqui derrubaria as outras sessões do usuário por "reuso".
      if (sessao.estaAutenticado()) sessao.encerrar("expirada");
      throw erro;
    }

    if (resposta.status === 401) {
      sessao.encerrar("expirada");
      throw await lerErroApi(resposta);
    }
  }

  if (!resposta.ok) throw await lerErroApi(resposta);
  return lerCorpo<T>(resposta);
}
```

- As rotas públicas (login, refresh, ativação, nova senha) passam pelo mesmo mutator, sem bearer. No login, um 401 com `EMAIL_OU_SENHA_INVALIDOS` vem sem `tokenEstaExpirado` e sem sessão ativa, e por isso só vira `ErroApi` para o formulário mostrar.
- O **refresh** não usa o hook gerado: `renovacao.ts` chama `tokenRefreshToken` (função gerada, sem hook) ou um `fetch` direto. Se passasse pelo mutator, um 401 no refresh tentaria renovar de novo, em loop.

## TanStack Query

`src/main.tsx` cria um `QueryClient` com:

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      refetchOnWindowFocus: false, // painel com formulários: recarregar ao voltar para a aba apagaria a edição em curso
      retry: (tentativas, erro) =>
        // Não repete erro do cliente (400, 401, 403, 404): a resposta seria a mesma.
        !(ehErroApi(erro) && erro.status >= 400 && erro.status < 500) && tentativas < 2,
    },
    mutations: { retry: false },
  },
  queryCache: new QueryCache({
    onError: (erro) => {
      if (ehErroApi(erro) && erro.status === 403) toast.error(erro.mensagens[0]);
    },
  }),
});
```

- Ao encerrar a sessão (logout, sessão expirada ou troca de usuário), `queryClient.clear()`. Sem isso, o próximo usuário logado na mesma aba vê, por alguns instantes, dados em cache do anterior, que podem ser de outra organização.
- Invalidação após mutação: use a `queryKey` gerada (`getUsuarioPesquisarQueryKey()` sem parâmetros invalida todas as páginas e filtros, porque a chave começa pela URL).

## Pesquisa OData

Os endpoints `GET /{entidade}/pesquisar` aceitam `$filter`, `$orderby`, `$top` (padrão 20, **máximo 100**) e `$skip`, e devolvem `ResponsePaginado<T>`:

```ts
{ resultados: T[]; paginaAtual: number; totalDePaginas: number; tamanhoDaPagina: number; quantidadeTotal: number }
```

`src/api/odata.ts`:

```ts
export type Ordenacao = { campo: string; direcao: "asc" | "desc" };

export type CondicaoOData =
  | { tipo: "contem"; campo: string; valor: string }
  | { tipo: "igual"; campo: string; valor: string | number | boolean }
  | { tipo: "diferente"; campo: string; valor: string | number | boolean }
  | { tipo: "em"; campo: string; valores: string[] };

// Aspas simples dobradas: é o escape do OData. Sem isso, "D'Ávila" quebra a consulta (400) ou muda o filtro.
const texto = (valor: string) => `'${valor.replace(/'/g, "''")}'`;

const literal = (valor: string | number | boolean) => (typeof valor === "string" ? texto(valor) : String(valor));

function condicao(c: CondicaoOData): string | undefined {
  switch (c.tipo) {
    case "contem":
      return c.valor.trim() ? `contains(${c.campo},${texto(c.valor.trim())})` : undefined;
    case "igual":
      return `${c.campo} eq ${literal(c.valor)}`;
    case "diferente":
      return `${c.campo} ne ${literal(c.valor)}`;
    case "em":
      return c.valores.length ? `(${c.valores.map((v) => `${c.campo} eq ${texto(v)}`).join(" or ")})` : undefined;
  }
}

export const TAMANHO_MAXIMO_PAGINA = 100;

export function montarConsultaOData(opcoes: {
  pagina: number;            // começa em 1
  tamanho: number;
  ordenacao?: Ordenacao;
  condicoes?: CondicaoOData[];
}) {
  const tamanho = Math.min(Math.max(opcoes.tamanho, 1), TAMANHO_MAXIMO_PAGINA);
  const filtros = (opcoes.condicoes ?? []).map(condicao).filter((f): f is string => !!f);

  return {
    $top: tamanho,
    $skip: (Math.max(opcoes.pagina, 1) - 1) * tamanho,
    // A API já acrescenta ThenBy(Id) para a ordem ser estável entre páginas; o front só manda o critério escolhido.
    $orderby: opcoes.ordenacao ? `${opcoes.ordenacao.campo} ${opcoes.ordenacao.direcao}` : "dataCriacaoUtc desc",
    ...(filtros.length ? { $filter: filtros.join(" and ") } : {}),
  };
}
```

`$skip` é sempre múltiplo de `$top`: a API calcula a `paginaAtual` como `skip / top + 1`.

- Os campos do `$filter`/`$orderby` são as **propriedades da entidade** em camelCase (`EnableLowerCamelCase` na API), não as do DTO. Exemplo: `ResponseDadosUsuario.organizacaoNome` não existe na entidade `Usuario`, então essa coluna não é filtrável nem ordenável (deixe o cabeçalho sem ordenação). Antes de filtrar ou ordenar por um campo, confira a entidade no `Domain` da API. Um campo errado volta como 400 `PARAMETROS_PESQUISA_INVALIDOS`.
- A API valida no máximo 100 nós no filtro (`MaxNodeCount`): um filtro "em" com dezenas de valores estoura esse limite.
- Enum é filtrado pelo nome entre aspas: `status eq 'Ativo'`. Para o "todos menos excluídos" da tela de usuários, use `status ne 'Excluido'`.
- `contains` não diferencia maiúsculas, porque o texto é `citext` no PostgreSQL.
- A pesquisa sem resultado é 200 com `resultados: []`. Trate como "nenhum registro", não como erro.

## Nomes gerados

Com o operationId `{Controller}{Action}`, o Orval gera (camelCase do operationId):

| Endpoint | Função | Hook | Chave |
|---|---|---|---|
| `GET /usuario/pesquisar` (`UsuarioPesquisar`) | `usuarioPesquisar(params)` | `useUsuarioPesquisar(params)` | `getUsuarioPesquisarQueryKey(params)` |
| `GET /usuario/{id}` (`UsuarioPegarPorId`) | `usuarioPegarPorId(id)` | `useUsuarioPegarPorId(id)` | `getUsuarioPegarPorIdQueryKey(id)` |
| `GET /usuario` (`UsuarioPegarLogado`) | `usuarioPegarLogado()` | `useUsuarioPegarLogado()` | |
| `POST /usuario` (`UsuarioCadastrar`) | `usuarioCadastrar(body)` | `useUsuarioCadastrar()` → `mutate({ data })` | |
| `PUT /usuario/{id}` (`UsuarioAlterar`) | `usuarioAlterar(id, body)` | `useUsuarioAlterar()` → `mutate({ id, data })` | |
| `DELETE /usuario/{id}` (`UsuarioExcluir`) | `usuarioExcluir(id)` | `useUsuarioExcluir()` → `mutate({ id })` | |
| `POST /login/usuario` (`LoginLoginUsuario`) | `loginLoginUsuario(body)` | `useLoginLoginUsuario()` | |
| `POST /token/refresh-token` (`TokenRefreshToken`) | `tokenRefreshToken(body)` | — (não use o hook) | |

O tipo dos parâmetros da pesquisa é `{OperationId}Params` (ex.: `UsuarioPesquisarParams`, com as chaves `$filter`, `$orderby`, `$top`, `$skip`). Os tipos genéricos do Swashbuckle ganham nome composto (ex.: `ResponseDadosUsuarioResponsePaginado`). **Depois de gerar, confira os nomes reais em `src/api/gerado`** em vez de supor. A tabela é a convenção, não uma garantia.

## Checklist do cliente

- [ ] Nenhum `fetch` fora de `cliente-http.ts`, `renovacao.ts` e `scripts/`.
- [ ] Nada editado à mão em `src/api/gerado`; `openapi/api.json` atualizado junto com o gerado.
- [ ] Mutator: `x-app-token` sempre, bearer quando há sessão, 401 tratado pelo `tokenEstaExpirado`, repetição só uma vez.
- [ ] `queryClient.clear()` ao encerrar a sessão.
- [ ] OData só por `montarConsultaOData`; `$top` ≤ 100; campos da entidade, não do DTO.

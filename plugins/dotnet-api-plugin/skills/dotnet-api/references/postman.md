# Collection e environment do Postman

Toda API criada com `/dotnet-api nova` sai com dois arquivos na **raiz** da solução, ao lado do `.slnx`:

```
{NomeApi}/
├── {NomeApi}.postman_collection.json    # todas as rotas da API, com testes que encadeiam tokens e ids
└── {NomeApi}.postman_environment.json   # environment "{NomeApi} - Local"
```

Eles são gerados **a partir dos controllers e DTOs que acabaram de ser escritos** (rota, verbo, corpo, códigos de `ProducesResponseType`), nunca de memória: rota ou campo inventado faz o desenvolvedor achar que a API está quebrada no primeiro teste. Modelo pronto: `ApiTeste.postman_collection.json` / `ApiTeste.postman_environment.json` (API gerada por esta skill).

## Formato

- Collection no schema **v2.1.0** (`https://schema.getpostman.com/json/collection/v2.1.0/collection.json`), environment com `"_postman_variable_scope": "environment"`. `_postman_id` e `id` são UUIDs novos.
- JSON indentado com 2 espaços, **UTF-8** (nomes com acento: "Autenticação", "Organização").
- Para não errar à mão um arquivo desse tamanho (centenas de KB por causa dos exemplos de resposta), gere com um script descartável (Node ou PowerShell) no scratchpad que monta os objetos e grava os dois arquivos; o script não fica no repositório.

## Collection

### `info`

- `name`: `{NomeApi}`.
- `description`: o passo a passo para usar —
  1. selecionar o Environment `"{NomeApi} - Local"`;
  2. subir o banco (`docker compose up -d`, se gerou Docker) e rodar `dotnet run --project src/Backend/{NomeApi}.API --launch-profile https`, com a URL do `launchSettings.json`;
  3. rodar primeiro **Autenticação > Login Usuário** (administrador do seed);
  4. preencher no Environment `appToken`, `healthCheckToken`, `loginEmail`, `loginSenha` e `novaSenha` (os arquivos saem sem credenciais; os valores de desenvolvimento estão nos user-secrets); o header `x-app-token` vem de `{{appToken}}` e os health checks usam `{{healthCheckToken}}`;
  5. os scripts da aba Tests salvam tokens e ids no Environment para encadear as requisições.

### Autenticação

- **Na collection**: `auth` bearer com `{{accessToken}}`. Todas as requisições de usuário herdam — não repita `auth` nelas.
- **`noauth`** nas rotas anônimas: logins, refresh token, solicitar nova senha, consultar token de ativação/nova senha, ativar usuário, definir nova senha, health. Sem isso o Postman manda um bearer velho e o rate limit de autenticação conta tentativas que não deviam existir.
- **Bearer `{{sistemaClienteAccessToken}}`** nas rotas `[SistemaClienteAutenticado]` (ex.: `POST /organizacao/lote`): o token de usuário é de outro esquema e dá 401.
- **Header `x-app-token`** em **todas** as requisições, explícito em cada uma (`{{appToken}}`; `{{healthCheckToken}}` nas de `/health`). Sem ele o `TokenAplicacaoMiddleware` barra antes da autenticação, e o 401 confunde quem testa. Requisição com corpo leva também `Content-Type: application/json`.

### Pastas e requisições

Uma pasta por controller, na ordem abaixo; nome da requisição em português, no padrão "Verbo Entidade". Para a solução-base:

| Pasta | Requisições |
|---|---|
| `Autenticação` | Login Usuário (`POST /login/usuario`), Login Sistema Cliente (`POST /login/sistema-cliente`), Renovar Token (Refresh Token), Solicitar Token de Nova Senha, Consultar Usuário por Token de Ativação, Consultar Usuário por Token de Nova Senha, Renovar Token de Ativação |
| `Usuario` | Cadastrar, Pegar por Id, Pegar Usuário Logado, Pesquisar, Alterar, Alterar Permissões, Trocar Senha, Ativar, Definir Nova Senha, Excluir |
| `Organizacao` | Cadastrar, Cadastrar em Lote (sistema cliente), Pegar, Pesquisar, Alterar, Excluir |
| `SistemaCliente` | Cadastrar, Pegar, Pesquisar, Alterar, Gerar Nova Senha (se a API tiver), Excluir |
| `Job` | Listar Jobs, Alterar Situação do Job, Executar Job (perfil Administrador) |
| `Health` | Health Ready, Health Live — e os demais endpoints de health que a API mapear |
| `{Entidade}` | uma pasta por CRUD acrescentado com `/dotnet-api crud` |

Ordem dentro da pasta de CRUD: **Cadastrar → (Cadastrar em Lote) → Pegar → Pesquisar → Alterar → Excluir**. É a ordem em que o Collection Runner consegue rodar a pasta inteira: o cadastro grava o id que os demais usam, e o excluir vem por último.

### Corpo das requisições

- Campos em **camelCase**, exatamente os dos `Request*` do Communication.
- Valores que passam nos validators: CPF válido (ex.: `11144477735`), telefone `+5511912345678`, status pelo **nome** do enum (`"Ativo"`), permissões e perfis pelos nomes de `NomesPermissoes`/`NomesPerfis`.
- Campo único (e-mail, nome) com `{{$timestamp}}` (`joao.silva.{{$timestamp}}@email.com`): sem isso a segunda execução dá 409.
- **Nenhuma credencial escrita no corpo**: login usa `{{loginEmail}}`/`{{loginSenha}}`; a senha definida em Ativar Usuário e em Definir Nova Senha usa `{{novaSenha}}`; Trocar Senha usa `{{loginSenha}}` nos dois campos (mantém a senha para não invalidar o login de teste). Senha fixa no JSON acaba commitada e vira senha real de alguém.
- Ids de rota e de corpo sempre por variável (`/usuario/{{usuarioId}}`, `"idOrganizacao": "{{organizacaoId}}"`), nunca um GUID fixo.
- Pesquisa OData com os parâmetros reais do `ODataQueryOptions`: `$filter=contains(Nome, 'a')&$orderby=Nome asc&$top=10&$skip=0`, também preenchidos em `url.query`.

### `description` da requisição

Diga a permissão ou o perfil exigido e o que o testador precisa fazer antes: "Requer a permissão 'Cadastro de Usuários'", "Preencha 'tokenAtivacao' no Environment com o token recebido por e-mail (com o provedor Fake, consulte o log da API)".

### Scripts de teste

Cada requisição tem um `event` `test` com o código de sucesso do controller (201 no cadastro, 204 em alterar/excluir, 200 nos demais, 202 no executar job) e, quando a resposta traz algo que outra requisição usa, grava no Environment:

```javascript
pm.test("Usuário cadastrado com sucesso", function () {
    pm.response.to.have.status(201);
});

if (pm.response.code === 201) {
    const jsonData = pm.response.json();
    pm.environment.set("usuarioId", jsonData.id);
}
```

- **Login Usuário** grava `accessToken` e `refreshToken` (`jsonData.tokens.*`); **Renovar Token** e **Trocar Senha** regravam os dois (os anteriores deixam de valer).
- **Login Sistema Cliente** grava `sistemaClienteAccessToken`.
- **Cadastrar Sistema Cliente** grava `sistemaClienteId`, `sistemaClienteAppId` e `sistemaClienteSenha` — a senha é gerada pela API e só aparece nessa resposta; **Gerar Nova Senha** regrava `sistemaClienteSenha`.
- **Pegar Usuário Logado** preenche `usuarioId` e `organizacaoId` só se estiverem vazios.
- **Excluir** faz `pm.environment.unset` do id excluído (e das variáveis que dependem dele): id de registro apagado no Environment produz 404 em cadeia na próxima rodada.
- Requisição cujo dado vem por e-mail (solicitar nova senha, renovar ativação) faz `console.log` avisando qual variável preencher à mão.

### Exemplos de resposta (`response`)

Um exemplo por código de `ProducesResponseType` da action (os de nível de controller incluídos, como 401/403/429), com nome `"{código} {texto}"` (`"201 Created"`, `"404 Not Found"`):

- `originalRequest`: cópia da requisição (sem `description`).
- Sucesso: corpo com a forma do `Response*` (camelCase, `"string"`, GUID de exemplo, datas ISO); `204` com corpo vazio.
- Erro: o `ResponseErro` — `{ "mensagensDeErro": ["..."], "tokenEstaExpirado": false }`.

Health checks não precisam de exemplos.

## Environment

`name`: `"{NomeApi} - Local"`. Variáveis com `type: "secret"` para tokens e senhas e `"default"` para o resto. **Nenhuma credencial é gravada**: só `baseUrl` e `jobId` têm valor inicial.

| Variável | Valor inicial |
|---|---|
| `baseUrl` | URL `https` do `launchSettings.json` (ex.: `https://localhost:7080`) |
| `appToken` (secret) | vazio — o desenvolvedor preenche com um dos `Configuracoes:TokensAplicacao:TokensPermitidos` |
| `healthCheckToken` (secret) | vazio — preencher com o `Configuracoes:TokensAplicacao:TokenHealthCheck` |
| `loginEmail` | vazio — preencher com o `Configuracoes:AdministradorInicial:Email` |
| `loginSenha` (secret) | vazio — preencher com a `Configuracoes:AdministradorInicial:Senha` |
| `novaSenha` (secret) | vazio — senha a definir em Ativar Usuário e Definir Nova Senha |
| `accessToken`, `refreshToken`, `sistemaClienteAccessToken`, `sistemaClienteSenha` (secret) | vazio — preenchidos pelos scripts |
| `sistemaClienteAppId`, `usuarioId`, `organizacaoId`, `sistemaClienteId`, `tokenAtivacao`, `tokenNovaSenha` | vazio |
| `jobId` | um id do catálogo de jobs (ex.: `limpeza-tokens`) |
| `{entidade}Id` | vazio — uma por CRUD |

Por que vazio: os dois arquivos vão para o repositório, e a regra da API é **nenhum segredo no repositório** (os valores de desenvolvimento ficam nos user-secrets — [inicializacao-e-configuracao.md](inicializacao-e-configuracao.md#user-secrets)). Mesmo token "só de desenvolvimento" commitado acaba copiado para homologação. Não leia `appsettings.Development.json` nem os user-secrets para preencher o environment, mesmo que tenham valores. Ao entregar, avise o usuário de quais variáveis preencher no Postman — sem elas o primeiro request volta 401 por app token ausente.

## `/dotnet-api crud`

Ao acrescentar um CRUD, acrescente também, nos arquivos existentes:

- na collection, a pasta `{Entidade}` (antes de `Job`/`Health`) com Cadastrar, Pegar, Pesquisar, Alterar e Excluir — e Cadastrar em Lote, se houver —, seguindo as regras acima;
- no environment, a variável `{entidade}Id`.

Edite preservando o resto do arquivo (o desenvolvedor pode ter acrescentado requisições à mão).

## Checklist do Postman

- [ ] Os dois arquivos na raiz, schema v2.1.0, UTF-8.
- [ ] Toda rota de todo controller presente, com verbo, rota e corpo conferidos contra o código.
- [ ] Bearer na collection; `noauth` nas rotas anônimas; bearer de sistema cliente nas rotas `[SistemaClienteAutenticado]`.
- [ ] `x-app-token` em todas as requisições (`{{healthCheckToken}}` no health).
- [ ] Teste de status em todas; ids e tokens gravados no cadastro/login e limpos no excluir.
- [ ] Exemplos de resposta para cada `ProducesResponseType`.
- [ ] Nenhuma credencial nos dois arquivos: tokens, e-mail e senhas do environment vazios e nenhuma senha fixa nos corpos da collection.
- [ ] Environment com todas as variáveis usadas na collection.

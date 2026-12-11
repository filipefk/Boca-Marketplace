# Estrutura do projeto

## Árvore

```
{nomeapi}-painel/
  openapi/
    api.json                       # cópia do Swagger da API (versionada: o build não depende da API no ar)
  public/
    favicon.svg                    # da marca
  scripts/
    baixar-openapi.mjs             # baixa o swagger.json para openapi/api.json
  src/
    api/
      cliente-http.ts              # mutator do Orval: app token, bearer, renovação, ErroApi
      erro-api.ts                  # classe ErroApi e helpers
      odata.ts                     # montarConsultaOData
      gerado/                      # SAÍDA DO ORVAL — nunca editar; versionada (ver abaixo)
        modelos/                   # tipos Request*/Response*
        usuario/usuario.ts         # hooks por tag (controller)
        ...
    autenticacao/
      sessao.ts                    # store da sessão (access em memória, refresh no localStorage)
      renovacao.ts                 # renovação serializada (promessa única + navigator.locks)
      usePermissoes.ts             # temPermissao / ehAdministrador
      ExigePermissao.tsx           # componente que esconde filhos sem permissão
    componentes/
      ui/                          # gerados pelo shadcn (button, input, table, dialog...)
      layout/                      # Shell, MenuLateral, Cabecalho, MenuUsuario, AlternarTema
      comum/                       # TabelaPaginada, BarraPesquisa, AlertaErros, ConfirmarExclusao, EstadoVazio, Carregando, SemPermissao, CampoFormulario
    config/
      ambiente.ts                  # lê e valida VITE_API_URL e VITE_APP_TOKEN
      marca.ts                     # nome do sistema, logo, textos de rodapé (white label)
      menu.ts                      # itens do menu com a permissão de cada um
    dominio/
      permissoes.ts                # espelho de NomesPermissoes e NomesPerfis da API
      status.ts                    # espelho dos enums de status (rótulo e variante do Badge)
    estilos/
      tema.css                     # tokens do sistema de design (claro e escuro)
      global.css                   # @import "tailwindcss", @import "./tema.css", base
    lib/
      utils.ts                     # cn() do shadcn
      formatacao.ts                # datas, CPF, telefone
    rotas/                         # TanStack Router por arquivo
      __root.tsx
      login.tsx
      esqueci-senha.tsx
      ativacao.tsx                 # lê #token=
      nova-senha.tsx               # lê #token=
      _app.tsx                     # layout autenticado (guarda de sessão)
      _app/index.tsx               # início
      _app/usuarios/index.tsx
      _app/usuarios/novo.tsx
      _app/usuarios/$id.tsx
      _app/organizacoes/...
      _app/sistemas-cliente/...
      _app/jobs.tsx
      _app/minha-conta.tsx
    telas/                         # conteúdo das telas (a rota só liga URL, guarda e tela)
      usuarios/TelaListaUsuarios.tsx, FormularioUsuario.tsx, esquema-usuario.ts
      ...
    testes/
      configuracao.ts              # jest-dom, polyfills do jsdom, MSW server
      manipuladores.ts             # handlers MSW
      renderizar.tsx               # app inteiro num router de memória
    main.tsx
    routeTree.gen.ts               # gerado pelo plugin do Router — nunca editar
  .env.example
  .env.development                 # sem segredo: URL local e token de app de desenvolvimento
  components.json                  # shadcn
  orval.config.ts
  vite.config.ts
  vitest.config.ts (ou bloco test no vite.config.ts)
  tsconfig.json / tsconfig.app.json / tsconfig.node.json
  .oxlintrc.json                   # ou eslint.config.js, conforme o linter que o template trouxer
  .prettierrc
  Dockerfile / nginx.conf          # se pedido
  CLAUDE.md
  README.md
```

O código do Orval (`src/api/gerado`) **é versionado**: assim o diff de um PR mostra o que mudou no contrato da API, e o build do front não depende da API no ar. O `routeTree.gen.ts` também é versionado (recomendação do TanStack Router).

Separar `rotas/` de `telas/` mantém a rota pequena (URL, search params, guarda de permissão, `loader` se houver) e deixa a tela testável sem o Router.

## Ordem de geração

1. **Scaffold:** `pnpm create vite@latest {pasta} --template react-ts`; apague o conteúdo de demonstração (`App.tsx`, `App.css`, `assets/react.svg`).
2. **Pacotes:** conforme [versoes-e-pacotes.md](versoes-e-pacotes.md#procedimento-na-hora-de-gerar).
3. **Configuração:** `vite.config.ts`, `tsconfig*.json` (alias `@/`), `.env.example`, `.env.development`, scripts do `package.json`, linter do template e Prettier.
4. **shadcn:** `pnpm dlx shadcn@latest init -b radix -p nova` (o CLI 4 pergunta base e preset; sem `-b`/`-p` ele para esperando resposta). Antes do `add`, troque os aliases do `components.json` para `@/componentes`, `@/componentes/ui`, `@/hooks` e `@/lib` (senão os componentes vão para `src/components/ui`). Depois: `add button input label textarea select checkbox switch table dialog alert-dialog alert dropdown-menu sheet sidebar badge card field collapsible separator skeleton tooltip sonner pagination avatar tabs`. **Não existe mais `form`** no shadcn 4: os campos usam `field` (`Field`, `FieldLabel`, `FieldError`...) com o `Controller` do React Hook Form ([telas-e-componentes.md](telas-e-componentes.md#formulários)).
5. **Tema e marca:** `src/estilos/tema.css` e `src/config/marca.ts` a partir do sistema de design escolhido ([design-system.md](design-system.md)).
6. **Cliente HTTP:** `erro-api.ts`, `cliente-http.ts`, `odata.ts`, `orval.config.ts`, `scripts/baixar-openapi.mjs`; gere o cliente se a API estiver no ar ([cliente-api-orval.md](cliente-api-orval.md)).
7. **Domínio:** `permissoes.ts` e `status.ts` copiados da API.
8. **Autenticação:** `sessao.ts`, `renovacao.ts`, `usePermissoes.ts`, `ExigePermissao.tsx`, rotas públicas (login, esqueci a senha, ativação, nova senha) ([autenticacao-e-permissoes.md](autenticacao-e-permissoes.md)).
9. **Layout:** `__root.tsx`, `_app.tsx`, menu, cabeçalho, componentes comuns ([telas-e-componentes.md](telas-e-componentes.md)).
10. **Telas padrão:** usuários, organizações, sistemas cliente, jobs, minha conta e, para cada CRUD que a API já tiver além desses, o roteiro de [tela-crud.md](tela-crud.md).
11. **Testes:** [testes.md](testes.md).
    Antes de escrever os testes, gere o `routeTree.gen.ts` (ver [abaixo](#routetreegents-sem-rodar-o-dev-server)): os testes e o typecheck importam dele.
12. **Raiz:** `CLAUDE.md`, `README.md`, `.gitignore`, Docker se pedido.

## vite.config.ts

```ts
import path from "node:path";
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
import { tanstackRouter } from "@tanstack/router-plugin/vite";

export default defineConfig({
  plugins: [
    // O plugin do Router precisa vir antes do react(): ele gera o routeTree.gen.ts que o react() compila.
    // Sem code splitting no Vitest: cada rota viraria um import dinâmico transformado na primeira navegação do teste,
    // e a tela demora mais que o timeout do findBy* (o DOM aparece vazio e o teste falha de forma intermitente).
    tanstackRouter({ target: "react", autoCodeSplitting: !process.env.VITEST, routesDirectory: "./src/rotas" }),
    react(),
    tailwindcss(),
  ],
  resolve: { alias: { "@": path.resolve(import.meta.dirname, "./src") } },
  server: { port: 5173, strictPort: true },
  test: {
    environment: "jsdom",
    setupFiles: ["./src/testes/configuracao.ts"],
    globals: true,
  },
});
```

- **Porta 5173 fixa** (`strictPort`): é a `Configuracoes:Front:Url` de Development da API. Se o Vite trocar de porta sozinho, os links dos e-mails de ativação apontam para o lugar errado.
- Confira o nome da exportação do plugin do Router na versão instalada (`tanstackRouter`; versões antigas usavam `TanStackRouterVite`).
- Importe o `defineConfig` de `"vitest/config"` (e não de `"vite"`) quando o bloco `test` ficar no `vite.config.ts`: o de `"vite"` não conhece a chave `test` e o typecheck do `tsconfig.node.json` falha.

### routeTree.gen.ts sem rodar o dev server

O plugin do Router só gera o `routeTree.gen.ts` no `dev`/`build`, e a skill não roda nenhum dos dois. Gere-o com o gerador do próprio plugin, num script descartável (fora do projeto):

```js
// node gerar-rotas.mjs {pasta do painel}
import path from "node:path";
import { pathToFileURL } from "node:url";
import { createRequire } from "node:module";

const raiz = path.resolve(process.argv[2]);
const requireDoPainel = createRequire(path.join(raiz, "package.json"));
// O @tanstack/router-generator é dependência do router-plugin: no pnpm ele não fica na raiz do node_modules.
const plugin = requireDoPainel.resolve("@tanstack/router-plugin/package.json");
const gerador = createRequire(plugin).resolve("@tanstack/router-generator");
const { Generator, getConfig } = await import(pathToFileURL(gerador).href);

const config = getConfig({ target: "react", autoCodeSplitting: true, routesDirectory: "./src/rotas" }, raiz);
await new Generator({ config, root: raiz }).run();
```

Rode de novo sempre que criar ou renomear arquivo em `src/rotas`. Arquivo `.d.ts` dentro de `src/rotas` vira aviso do gerador: declarações de tipo ficam em `src/tipos/`.
- Sem `proxy` do Vite para a API: o CORS da API em Development já aceita qualquer origem loopback, e o proxy esconderia em desenvolvimento um erro de CORS que só apareceria em produção.

## tsconfig

No `tsconfig.app.json`, além do que o template traz:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "paths": { "@/*": ["./src/*"] }
  }
}
```

Sem `baseUrl`: o TypeScript 7 (o do template atual do Vite) não aceita mais a opção, e o `paths` com `./` já resolve a partir do `tsconfig`. O shadcn lê o alias do `tsconfig.json` raiz: repita o `paths` nele também. Inclua `"types": ["vite/client", "vitest/globals", "@testing-library/jest-dom/vitest"]` no `tsconfig.app.json` e o `orval.config.ts` no `include` do `tsconfig.node.json`.

## Ambiente

`src/config/ambiente.ts`:

```ts
import { z } from "zod";

const esquema = z.object({
  VITE_API_URL: z.url(),
  VITE_APP_TOKEN: z.string().min(1),
});

const resultado = esquema.safeParse(import.meta.env);
if (!resultado.success)
  // Falha cedo e com mensagem clara: sem isso, a primeira requisição dá um 401 genérico de "token de aplicação ausente".
  throw new Error(`Variáveis de ambiente inválidas: ${resultado.error.issues.map((i) => i.path.join(".")).join(", ")}`);

export const ambiente = {
  urlApi: resultado.data.VITE_API_URL.replace(/\/+$/, ""),
  tokenAplicacao: resultado.data.VITE_APP_TOKEN,
} as const;
```

`.env.example` (versionado) e `.env.development` (versionado, só valores locais):

```
VITE_API_URL=http://localhost:5080
VITE_APP_TOKEN={token aleatório de 32+ caracteres, o mesmo cadastrado em TokensPermitidos da API}
VITE_INATIVIDADE_MINUTOS=30
```

Gere o token de desenvolvimento com 32 bytes aleatórios em base64url (`node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`): a API recusa tokens de aplicação com menos de 32 caracteres. No `.env.example`, deixe só a descrição.

- O `x-app-token` **não é segredo** num SPA: vai no bundle e qualquer um lê no DevTools. Ele identifica qual aplicação chama a API e permite revogá-la (removendo o token de `TokensPermitidos`), mas a proteção real é o JWT. Por isso pode ir num `.env.development` versionado. O token de produção vai na variável de ambiente do pipeline de build.
- A porta vem do `launchSettings.json` da API (perfil `http`). Use `http` em desenvolvimento para não brigar com o certificado de desenvolvimento do .NET.
- `pnpm build` usa o modo `production`, que lê `.env.production` (e não o `.env.development`). Sem ele, o build sai sem `VITE_API_URL` e a tela quebra com "Variáveis de ambiente inválidas". Para testar o build localmente, `pnpm build --mode development` e `pnpm preview --mode development`; para produção, crie o `.env.production` (ou passe as variáveis no pipeline). Diga isso no `README.md` do painel.
- Variáveis `VITE_*` são fixadas **no build**. Se a mesma imagem precisar rodar em vários ambientes, troque por um `config.json` lido no `main.tsx` antes do `createRoot`. Faça isso só se o usuário pedir.

## Scripts do package.json

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "oxlint",
    "format": "prettier --write .",
    "test": "vitest run",
    "test:watch": "vitest",
    "api:baixar": "node scripts/baixar-openapi.mjs",
    "api:gerar": "orval --config orval.config.ts"
  }
}
```

`scripts/baixar-openapi.mjs`:

```js
import { writeFile, mkdir } from "node:fs/promises";

const url = process.env.OPENAPI_URL ?? "http://localhost:5080/swagger/v1/swagger.json";

const resposta = await fetch(url).catch((erro) => {
  console.error(`Não consegui acessar ${url}. A API está rodando em Development? (${erro.message})`);
  process.exit(1);
});
if (!resposta.ok) {
  console.error(`${url} respondeu ${resposta.status}. O Swagger só existe em Development.`);
  process.exit(1);
}

await mkdir("openapi", { recursive: true });
await writeFile("openapi/api.json", JSON.stringify(await resposta.json(), null, 2) + "\n", "utf8");
console.log("openapi/api.json atualizado.");
```

Baixar e gerar ficam separados: `api:gerar` funciona sem a API no ar (lê o arquivo versionado), e o diff de `openapi/api.json` mostra exatamente o que mudou no contrato.

## Linter e Prettier

Use o linter que o template trouxer (o atual traz **oxlint**; templates antigos, ESLint com `eslint.config.js`). Com o oxlint, o `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc", "vitest"],
  "ignorePatterns": ["dist", "src/api/gerado", "src/routeTree.gen.ts", "src/componentes/ui", "src/hooks/use-mobile.ts"],
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  },
  "overrides": [{ "files": ["src/rotas/**", "src/testes/**"], "rules": { "react/only-export-components": "off" } }]
}
```

- Código gerado (Orval, Router) e do shadcn (`componentes/ui`, `hooks/use-mobile.ts`) fica de fora: não é editado à mão, então aviso nele não tem conserto.
- `only-export-components` desligado só em `src/rotas` (o arquivo de rota exporta o `Route` e define o componente; o `autoCodeSplitting` do plugin separa os dois) e em `src/testes`.
- Em `telas/` e `componentes/`, um `.tsx` exporta **só componentes** (constantes são toleradas). Esquema de search params, função utilitária e evento vão para um `.ts` ao lado (`busca-usuarios.ts`, `onda.ts`): senão o Fast Refresh recarrega a página inteira a cada edição.
- `.prettierignore` com as mesmas pastas geradas. `.prettierrc`: `{ "printWidth": 120 }` (os nomes em português são longos).

## Content Security Policy e cabeçalhos de segurança

O refresh token fica no `localStorage`, ao alcance de qualquer XSS: a CSP é a principal barreira. Ela vai em **dois lugares**, gerada por uma função só, para não divergirem:

`src/config/cabecalhos-seguranca.ts` (sem import do app: roda no Node, dentro do `vite.config.ts`):

```ts
export function montarCsp(urlApi: string, opcoes: { meta?: boolean } = {}) {
  const diretivas: Record<string, string[]> = {
    "default-src": ["'self'"],
    "script-src": ["'self'"], // sem 'unsafe-inline' e sem 'unsafe-eval': o build do Vite não precisa
    // Radix, motion e sonner aplicam style="..." e o sonner injeta um <style>: sem 'unsafe-inline' aqui, a tela quebra.
    "style-src": ["'self'", "'unsafe-inline'"],
    "img-src": ["'self'", "data:", "blob:"],
    "font-src": ["'self'", "data:"],
    "connect-src": ["'self'", new URL(urlApi).origin], // fetch só para a própria origem e a API
    "object-src": ["'none'"],
    "base-uri": ["'self'"],
    "form-action": ["'self'"],
    "frame-src": ["'none'"],
    "worker-src": ["'self'"],
    "manifest-src": ["'self'"],
  };
  // frame-ancestors é ignorado (com aviso no console) em <meta>: só vale como cabeçalho HTTP.
  if (!opcoes.meta) diretivas["frame-ancestors"] = ["'none'"];
  return Object.entries(diretivas).map(([nome, valores]) => `${nome} ${valores.join(" ")}`).join("; ");
}

export const cabecalhosSeguranca = (urlApi: string): Record<string, string> => ({
  "Content-Security-Policy": montarCsp(urlApi),
  "X-Content-Type-Options": "nosniff",
  "Referrer-Policy": "no-referrer",
  "X-Frame-Options": "DENY",
  "Permissions-Policy": "camera=(), microphone=(), geolocation=(), payment=(), usb=()",
  "Cross-Origin-Opener-Policy": "same-origin",
});
```

No `vite.config.ts` (que passa a ser `defineConfig(({ mode }) => { const env = loadEnv(mode, import.meta.dirname, "VITE_"); ... })`):

```ts
import { cabecalhosSeguranca, montarCsp } from "./src/config/cabecalhos-seguranca.ts"; // .ts: o tsconfig.node usa module nodenext

// <meta> no index.html do build: vale mesmo se a hospedagem não mandar o cabeçalho.
// Só no build: o dev server injeta script inline (preâmbulo do React Refresh) que a CSP bloquearia.
function csp(urlApi: string): Plugin {
  return {
    name: "painel:csp",
    apply: "build",
    transformIndexHtml: () => [
      { tag: "meta", attrs: { "http-equiv": "Content-Security-Policy", content: montarCsp(urlApi, { meta: true }) }, injectTo: "head-prepend" },
    ],
  };
}
// plugins: [..., csp(env.VITE_API_URL)]
// `pnpm preview` com os mesmos cabeçalhos da produção, para testar a CSP localmente:
// preview: { port: 4173, strictPort: true, headers: cabecalhosSeguranca(env.VITE_API_URL) },
```

- Acrescente `src/config/cabecalhos-seguranca.ts` ao `include` do `tsconfig.node.json`.
- `<meta name="referrer" content="no-referrer">` no `index.html`.
- **Servidor de produção** (nginx, IIS, CDN): mande os cabeçalhos de `cabecalhosSeguranca()` com a URL de produção da API. Só o cabeçalho aplica `frame-ancestors` (clickjacking). O `README.md` do painel traz o bloco pronto.
- A CSP só é verificada de verdade no navegador: `pnpm build --mode development && pnpm preview --mode development` e conferir o console (violações aparecem como `Refused to ...`). Diga ao usuário para fazer isso; a skill não roda build. Se o usuário pedir que você confira (com o navegador do app), o roteiro que funcionou:
  1. Ler os cabeçalhos com `fetch(location.origin + "/")` e o `<meta>` com `document.head.firstElementChild`.
  2. Provar o bloqueio: `fetch("https://example.com")` tem que falhar por `connect-src`, e um `<script>` inline criado no DOM não pode executar. As violações aparecem **duplicadas** no console (o `<meta>` e o cabeçalho são aplicados os dois), o que é esperado.
  3. Registrar `document.addEventListener("securitypolicyviolation", ...)` guardando numa variável da `window`, e navegar **por dentro do app** (cliques no menu, sem recarregar, senão o observador some): listagem, menus de ação, selects, diálogos, formulário com erros de validação, seção recolhível, jobs, minha conta. Ao fim, a lista tem que estar vazia.
  4. As telas internas precisam de login: peça ao usuário para entrar no navegador do app (você não digita a senha dele).
- Teste unitário de `montarCsp`: `connect-src` só com a origem da API, `script-src` só `'self'`, `frame-ancestors` ausente na versão `meta`.

## Docker (se pedido)

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
ARG VITE_API_URL
ARG VITE_APP_TOKEN
RUN pnpm build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

`nginx.conf`: `try_files $uri /index.html;` (rotas do SPA), cache longo em `/assets/` (nomes com hash) e `no-cache` no `index.html`, além dos cabeçalhos de `cabecalhosSeguranca()` ([acima](#content-security-policy-e-cabeçalhos-de-segurança)) com a URL de produção da API. A CSP é a principal defesa do refresh token no `localStorage` ([autenticacao-e-permissoes.md](autenticacao-e-permissoes.md#onde-guardar-os-tokens)).

## CLAUDE.md do painel

```markdown
# CLAUDE.md

Painel administrativo de {NomeApi} em React + Vite + TypeScript. Gerado e mantido com a skill `dotnet-api-front` (plugin dotnet-api-plugin). API: {caminho relativo da API}.

## Comandos

- Rodar: `pnpm dev` (API em http://localhost:{porta})
- Atualizar o cliente da API: `pnpm api:baixar && pnpm api:gerar` (a API precisa estar rodando em Development)
- Tipos: `pnpm typecheck` · Testes: `pnpm test` · Lint: `pnpm lint`

## Regras

- Nunca rodar build, dev server, lint ou teste sem pedido explícito.
- Nunca editar `src/api/gerado` nem `src/routeTree.gen.ts` (gerados).
- Todo acesso à API pelo cliente do Orval; nada de `fetch` em tela.
- Permissões só por `src/dominio/permissoes.ts`, com o mesmo texto de `NomesPermissoes` da API.
- Visual só por tokens (`src/estilos/tema.css`) e marca (`src/config/marca.ts`); nenhuma cor fixa em componente.
- Português em componentes, rotas e textos. Arquivos em UTF-8.

## Decisões deste painel

- Sistema de design: {básico | descrição do escolhido e de onde vieram os tokens}.
- Gerenciador de pacotes: {pnpm}.
- {Docker sim/não, efeitos sim/não, demais desvios do padrão da skill}
```

## README.md do painel

Seções: o que é; pré-requisitos (Node 24 LTS, pnpm, API rodando); configuração (`.env`, token de aplicação cadastrado nos `TokensPermitidos` da API); como rodar; como atualizar o cliente da API; como trocar o sistema de design (arquivos `tema.css` e `marca.ts`); "Versões conferidas em AAAA-MM-DD".

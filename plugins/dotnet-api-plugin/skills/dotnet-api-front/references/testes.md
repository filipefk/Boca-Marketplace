# Testes

Vitest + Testing Library + MSW. A API é simulada no nível da rede (MSW), e não com mock do cliente gerado: assim o mutator, o Orval e a tela são testados juntos, do jeito que rodam.

**Não rode os testes automaticamente**; ao terminar, informe `pnpm test`.

## Configuração

`src/testes/configuracao.ts`:

```ts
import "@testing-library/jest-dom/vitest";
import { afterAll, afterEach, beforeAll } from "vitest";
import { cleanup } from "@testing-library/react";
import { setupServer } from "msw/node";
import { sessao } from "@/autenticacao/sessao";
import { manipuladores } from "./manipuladores";

// APIs do navegador que o jsdom não tem e que o Radix, a sidebar (use-mobile) e o fundo de efeitos usam.
// Sem elas, a tela quebra no render com "matchMedia is not a function" e afins.
window.matchMedia ??= (consulta: string) =>
  ({
    matches: false,
    media: consulta,
    onchange: null,
    addEventListener: () => undefined,
    removeEventListener: () => undefined,
    addListener: () => undefined,
    removeListener: () => undefined,
    dispatchEvent: () => false,
  }) as MediaQueryList;
globalThis.ResizeObserver ??= class {
  observe() {}
  unobserve() {}
  disconnect() {}
};
Element.prototype.scrollIntoView ??= () => undefined; // AlertaErros rola até o erro
Element.prototype.hasPointerCapture ??= () => false; // Select do Radix
Element.prototype.releasePointerCapture ??= () => undefined;
// Sem canvas no jsdom: o fundo de efeitos recebe null e não desenha (em vez do "Not implemented" no console).
HTMLCanvasElement.prototype.getContext = (() => null) as unknown as HTMLCanvasElement["getContext"];

export const servidor = setupServer(...manipuladores);

// "error": requisição sem handler falha o teste. Sem isso, um endpoint esquecido passa em silêncio.
// MSW 3 renomeou a opção: onUnhandledFrame (no MSW 2 era onUnhandledRequest).
beforeAll(() => servidor.listen({ onUnhandledFrame: "error" }));
afterEach(() => {
  servidor.resetHandlers();
  cleanup();
  // A sessão é estado de módulo: zera para um teste não herdar o login do anterior.
  sessao.encerrar("saiu");
  sessao.limparMotivo();
  localStorage.clear();
  window.location.hash = "";
});
afterAll(() => servidor.close());
```

Confira as opções do `listen` no `.d.ts` do MSW instalado (`node_modules/msw/lib/_chunks/shared-options.d.ts`) antes de escrever: a major muda nomes, e a opção errada só aparece no typecheck.

No `__root.tsx`, carregue os devtools só com `import.meta.env.DEV && import.meta.env.MODE !== "test"`: no Vitest o `DEV` também é `true`, e os devtools entrariam no DOM de todas as telas testadas.

As variáveis `VITE_API_URL` e `VITE_APP_TOKEN` dos testes ficam num `.env.test` versionado (valores fictícios, ex.: `http://api.teste` e um token de 32 caracteres qualquer).

`src/testes/manipuladores.ts`: handlers padrão (login, `GET /usuario` com um administrador, pesquisas vazias) usando a URL de `ambiente.urlApi`. Cada teste sobrescreve com `servidor.use(...)`.

`src/testes/renderizar.tsx`: `renderizar(rota, { sessao? })` cria um `QueryClient` novo com `retry: false`, o router com o `routeTree` de verdade num `createMemoryHistory({ initialEntries: [rota] })` e, se pedido, uma sessão (`sessao.definirTokens`). Devolve também o `roteador`, para conferir a navegação (`roteador.state.location.pathname`). Um `QueryClient` por teste evita que o cache de um teste vaze para o outro. Renderizar o app inteiro numa URL testa rota, guarda, search params e tela juntos; para um componente isolado (ex.: `ExigePermissao`), exporte também o `Provedores` (QueryClient + TooltipProvider + Toaster).

- **`autoCodeSplitting: !process.env.VITEST`** no plugin do Router ([vite.config.ts](estrutura-do-projeto.md#viteconfigts)). Com o code splitting ligado nos testes, a tela de cada rota só é transformada na primeira navegação, passa do timeout de 1 s do `findBy*` e o teste falha com o DOM vazio (só o `Toaster`). As falhas mudam a cada execução, o que parece bug de tela, mas não é. Aumentar o timeout não resolve essa causa: o code splitting tem que sair.
- **`configure({ asyncUtilTimeout: 5_000 })`** no `configuracao.ts` (de `@testing-library/react`). Mesmo sem code splitting, o primeiro teste de cada arquivo sobe o app inteiro com os módulos frios e, com os arquivos rodando em paralelo, leva 1–2 s: com o 1 s padrão, um teste por execução falha aleatoriamente. 5 s ainda pega tela que nunca aparece. Confira a estabilidade rodando a suíte três ou quatro vezes seguidas, e não só uma.
- Timers (inatividade): `vi.useFakeTimers()` no `beforeEach` (finge `setInterval` **e** `Date`), `act(() => vi.advanceTimersByTime(ms))` para avançar e `fireEvent` em vez de `userEvent` (o `userEvent` espera timers reais e trava). Renderize só o componente com `Provedores`, não o app inteiro.
- O token de ativação/nova senha vem no fragmento (`#token=`), que o histórico em memória não carrega: no teste, ponha em `window.location.hash` antes de renderizar.
- Rótulo com asterisco de obrigatório (`<span aria-hidden>*</span>`): busque o campo por `getByRole("textbox", { name: "Nome" })` (o nome acessível ignora o `aria-hidden`), não por `getByLabelText("Nome")`, que compara o texto todo do rótulo (`"Nome*"`).
- `CopiarTexto` mostra o valor num `<code>`: confira com `getByText`, não `getByDisplayValue`.

## Casos obrigatórios

| Área | Casos |
|---|---|
| `cliente-http` | envia `x-app-token` e `Authorization`; 401 com `tokenEstaExpirado` renova e repete **uma vez**; duas requisições simultâneas com token vencido geram **um** refresh; 401 sem a flag encerra a sessão sem chamar o refresh; 400 vira `ErroApi` com as `mensagensDeErro`; 204 devolve `undefined`; falha de rede vira `ErroApi` status 0 |
| `renovacao` | refresh 401 encerra a sessão; refresh 429/500 **não** encerra; grava o refresh token novo |
| `odata` | escapa aspas simples (`D'Ávila` → `'D''Ávila'`); texto vazio não gera filtro; `$top` limitado a 100; `$skip` = (página − 1) × tamanho |
| `usePermissoes` / `ExigePermissao` | administrador vê tudo; sem a permissão não renderiza; com perfil desconhecido renderiza |
| Login | sucesso grava a sessão e navega; erro mostra a mensagem da API; `redirecionar` externo é ignorado |
| Ativação / nova senha | lê o token do fragmento e o remove da URL; token inválido mostra "Link inválido"; envia `{ token, senha }` no corpo |
| Esqueci a senha | mesma mensagem para qualquer resposta 200 |
| Cada listagem | renderiza as linhas; estado vazio; erro com "Tentar de novo"; mudar de página altera `$skip` na requisição |
| Cada formulário | validação do Zod bloqueia o envio; erro da API aparece no `AlertaErros`; sucesso invalida a pesquisa e navega |
| Sistemas cliente | a senha aparece no diálogo depois do cadastro e some ao fechar |
| Inatividade | `situacaoInatividade` (ativo/aviso/expirado); `retomarSessao` não renova depois do limite; o aviso aparece antes do fim, "Continuar conectado" renova, tecla durante o aviso não o fecha, ao fim a sessão é encerrada com motivo `inatividade` |
| Menu no celular | com `matchMedia` devolvendo `matches: true` e `window.innerWidth` < 768, abrir o menu, escolher um item: navega **e** o `dialog` do `Sheet` some |
| CSP | `montarCsp`: `connect-src` só com a origem da API, `script-src 'self'`, sem `frame-ancestors` na versão `meta` |

Nomes dos testes em português e no padrão do back: `it("Sucesso ...")`, `it("Erro_<Motivo> ...")`, por exemplo `it("Erro_TokenExpirado renova uma única vez para requisições simultâneas")`.

## O que não testar

- Componentes de `componentes/ui` (são do shadcn).
- Código gerado pelo Orval.
- Estilo e cores: a garantia do white label é a busca por cores fixas do [design-system.md](design-system.md#regras-de-uso-dos-tokens), não teste de snapshot.

## Checklist dos testes

- [ ] MSW com `onUnhandledFrame: "error"` (MSW 3); `QueryClient` novo por teste; polyfills do jsdom no `configuracao.ts`.
- [ ] Mutator e renovação cobertos, inclusive a concorrência.
- [ ] Cada listagem e cada formulário com os casos da tabela.

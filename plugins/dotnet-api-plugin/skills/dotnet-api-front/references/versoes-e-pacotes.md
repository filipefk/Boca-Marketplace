# Versões e pacotes

## Versões-base

Conferidas no npm em dezembro de 2026. São o **ponto de partida**: na hora de gerar, siga o [procedimento](#procedimento-na-hora-de-gerar).

| Pacote | Versão | Tipo | Observação |
|---|---|---|---|
| `vite` | 8.4.x | dev | |
| `@vitejs/plugin-react` | 6.3.x | dev | |
| `typescript` | a que o template do Vite instalar | dev | O template atual traz o **TypeScript 7**, que não aceita `baseUrl` no `tsconfig` (use só `paths`). Não force outra major |
| `react` / `react-dom` | 19.3.x | prod | |
| `@tanstack/react-router` | 1.171.x | prod | Rotas por arquivo |
| `@tanstack/router-plugin` | 1.170.x | dev | Plugin do Vite que gera o `routeTree.gen.ts`; vem **antes** do `react()` no `vite.config.ts` |
| `@tanstack/react-query` | 5.108.x | prod | |
| `@tanstack/react-query-devtools` | 5.x | dev | Só em desenvolvimento |
| `orval` | 8.52.x | dev | Linha 8: `httpClient` padrão `fetch`, opção `formatter` |
| `tailwindcss` / `@tailwindcss/vite` | 4.3.x | dev | Tailwind 4: configuração no CSS (`@theme`), sem `tailwind.config.js` |
| `shadcn` | 4.x | prod | O `init` o instala como dependência: o CSS importa `shadcn/tailwind.css`. Ele também traz `cn` (substitui `clsx` + `tailwind-merge`), `radix-ui`, `class-variance-authority` e `tw-animate-css`; o componente `sonner` traz `next-themes` |
| `react-hook-form` | 7.93.x | prod | |
| `@hookform/resolvers` | 7.x | prod | Precisa ser a linha compatível com o Zod instalado |
| `zod` | 4.6.x | prod | |
| `sonner` | 2.x | prod | Avisos (o shadcn usa) |
| `lucide-react` | 1.x | prod | Ícones (o shadcn usa) |
| `date-fns` | 4.x | prod | Formatação de datas em pt-BR |
| `motion` | 15.x | prod | **Só se** o sistema de design pedir efeitos ([design-system.md](design-system.md#efeitos)) |
| `vitest` | 5.x | dev | |
| `@testing-library/react` / `@testing-library/user-event` / `@testing-library/jest-dom` / `@testing-library/dom` | 16.x / 14.x / 8.x / 10.x | dev | O jest-dom 8 exporta `@testing-library/jest-dom/vitest` e exige Vitest 5 |
| `msw` | 3.x | dev | Mock da API nos testes. Na 3, `server.listen({ onUnhandledFrame })` (era `onUnhandledRequest`) |
| `jsdom` | mais nova | dev | Ambiente do Vitest |
| Linter (`oxlint` no template atual; `eslint` + `typescript-eslint` em templates antigos), `prettier` | as do template / mais novas | dev | Configuração em [estrutura-do-projeto.md](estrutura-do-projeto.md#linter-e-prettier) |

**Proibidos ou desnecessários:**

| Pacote | Por quê | No lugar |
|---|---|---|
| `axios` | Mais uma dependência para o que o `fetch` faz; o Orval 8 já gera com `fetch` | `fetch` no mutator |
| `next`, `@tanstack/react-start` | SSR não traz ganho num painel autenticado e exige servidor Node em produção | SPA com Vite servida como arquivos estáticos |
| `redux`, `zustand` para dados da API | Estado do servidor duplicado e desatualizado | TanStack Query; a sessão fica num store mínimo próprio ([autenticacao-e-permissoes.md](autenticacao-e-permissoes.md#sessão)) |
| `@tanstack/react-table` | A paginação, a ordenação e o filtro são feitos no servidor (OData); a tabela só desenha linhas. A linha 9 mudou a API e o exemplo de tabela do shadcn ainda pode estar na 8 | `TabelaPaginada` própria sobre o `Table` do shadcn ([telas-e-componentes.md](telas-e-componentes.md#tabela-paginada)) |
| `moment` | Pesado e em modo de manutenção | `date-fns` ou `Intl` |
| Biblioteca de componentes concorrente (MUI, Ant Design, Chakra...) | Duas bibliotecas de componentes = dois sistemas de tema | shadcn/ui com os tokens do sistema de design ([design-system.md](design-system.md#bibliotecas-de-componentes-de-terceiros)) |

## Procedimento na hora de gerar

1. Crie o projeto com o template oficial: `pnpm create vite@latest {pasta} --template react-ts` (ou `npm create vite@latest ...`). As versões de `vite`, `react`, `typescript` e do linter ficam as que o template trouxer. Use `--no-interactive` para o `create-vite` não parar em perguntas.
2. Para os demais pacotes, consulte a versão estável mais nova (leitura apenas): `npm view <pacote> version`. Descarte `-alpha`, `-beta`, `-rc`, `-next`.
3. Confira as combinações que já quebraram:
   - `@hookform/resolvers` × `zod`: o resolver precisa suportar a major do Zod (`npm view @hookform/resolvers peerDependencies`).
   - Se o template trouxer ESLint: o `peerDependencies` do `typescript-eslint` tem que aceitar a versão do TypeScript do template.
   - **Majors novas** (ex.: MSW, jest-dom, shadcn): antes de escrever código com elas, confira os nomes exportados e as opções no `.d.ts` instalado. O typecheck pega o nome antigo, mas a skill não roda o typecheck sozinha.
   - `@tanstack/router-plugin` × `@tanstack/react-router`: mesma linha 1.x, instaladas juntas.
4. **Orval:** antes de escrever o mutator, confira na documentação da versão instalada (orval.dev, guia "Fetch Client" e "Custom HTTP Client") a assinatura do mutator para `httpClient: 'fetch'`. Se mudou em relação a [cliente-api-orval.md](cliente-api-orval.md#mutator), **adapte o mutator**, nunca o código gerado.
5. **shadcn:** use o CLI (`pnpm dlx shadcn@latest init -b radix -p nova` e `add`); ele grava os componentes no projeto e instala as dependências do Radix certas para a versão. Detalhes do `components.json` em [estrutura-do-projeto.md](estrutura-do-projeto.md#ordem-de-geração).
   **pnpm 10+** não roda scripts de instalação sem permissão: se o `pnpm install` avisar `Ignored build scripts: esbuild`, acrescente `allowBuilds: { esbuild: true }` no `pnpm-workspace.yaml` e instale de novo (sem o binário do esbuild, o Vite não sobe).
6. Sem rede: use a tabela acima e avise o usuário.
7. Registre a data no `README.md` do painel ("Versões conferidas em AAAA-MM-DD").
8. **Um único gerenciador de pacotes.** Se aparecer um segundo lockfile (`package-lock.json` junto de `pnpm-lock.yaml`, por exemplo), apague o que não é do gerenciador escolhido: dois lockfiles fazem cada pessoa instalar uma árvore diferente.

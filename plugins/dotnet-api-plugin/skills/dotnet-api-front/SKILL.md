---
name: dotnet-api-front
description: Cria, amplia e revisa o painel administrativo web (white label) de uma API gerada pela skill dotnet-api — React + Vite + TypeScript, TanStack Router e TanStack Query, shadcn/ui + Tailwind, React Hook Form + Zod e cliente HTTP gerado pelo Orval a partir do Swagger da API. Já sabe o contrato dessas APIs, gerando telas e comportamentos compatíveis: token de aplicação (x-app-token), JWT com refresh token rotacionado (renovação serializada entre abas), ResponseErro/TokenEstaExpirado, permissões e perfil Administrador, multi-tenant por organização, pesquisa OData paginada (ResponsePaginado), fluxos de ativação e nova senha com o token no fragmento da URL, sistema cliente com senha exibida uma única vez e jobs. Pergunta qual sistema de design usar (tokens, marca, site ou projeto de referência) e, sem resposta, gera um design básico neutro. Comandos: `/dotnet-api-front novo` gera o painel completo (login, usuários, organizações, sistemas cliente, jobs, minha conta); `/dotnet-api-front tela <Entidade>` cria as telas de um CRUD feito com `/dotnet-api crud`; `/dotnet-api-front design` aplica ou troca o sistema de design; `/dotnet-api-front revisar` confere um painel existente contra as regras. Não requer variáveis de ambiente.
---

## Como usar

Esta é uma skill de **conhecimento e geração de código**, par da skill [dotnet-api](../dotnet-api/SKILL.md): o painel conversa com uma API gerada por ela e segue o contrato descrito lá (principalmente [fluxos-de-conta.md](../dotnet-api/references/fluxos-de-conta.md) e [seguranca.md](../dotnet-api/references/seguranca.md)). Não chama API externa nem usa credenciais. Placeholders: `{NomeApi}` (nome da solução .NET, ex.: `Estoque`), `{nomeapi}` (o mesmo em minúsculas), `{NomeSistema}` (nome exibido no painel, vem da marca).

```
/dotnet-api-front novo [pasta-da-api] [pasta-do-front]   # gera o painel completo
/dotnet-api-front tela <Entidade> [Plural] [Permissao]   # telas de listagem, cadastro e edição de um CRUD da API
/dotnet-api-front design                                 # aplica ou troca o sistema de design (white label)
/dotnet-api-front revisar [pasta-do-front]               # revisa um painel existente contra as regras
/dotnet-api-front                                        # aplica as regras na tarefa atual
```

### `novo`

1. **Localize a API.** Pergunte a pasta da solução .NET se não foi informada e leia: o `CLAUDE.md` dela, `Domain/Constantes/NomesPermissoes.cs` e `NomesPerfis.cs`, os enums de `Domain/Enums`, os DTOs de `Communication`, `API/Properties/launchSettings.json` (porta), `appsettings*.json` (`Configuracoes:Front:Url`, `Configuracoes:Cors`) e a lista de controllers. É desse código que sai o que o painel precisa saber; nunca invente rota, DTO ou permissão.
2. **Pergunte com `AskUserQuestion`** o que faltar:
   - pasta do front (padrão: `src/Frontend/{nomeapi}-painel` dentro da solução);
   - gerenciador de pacotes (padrão `pnpm`; aceita `npm` e `bun`; **só um** lockfile);
   - **sistema de design**: siga [design-system.md](references/design-system.md#a-pergunta). Sem resposta ou "não sei", gere o **design básico**;
   - nome exibido do sistema (`{NomeSistema}`; padrão: `Configuracoes:Front:NomeSistema` da API ou `{NomeApi}`) e se há logotipo;
   - Docker (sim/não).
3. **Prepare a API** ([cliente-api-orval.md](references/cliente-api-orval.md#pré-requisitos-na-api)): proponha as mudanças que o painel precisa na API (operationId estável no Swagger, token de aplicação do painel, URL do front e CORS) e **só altere a API com a confirmação do usuário**. Essas mudanças são da skill `dotnet-api`: siga as regras dela.
4. Gere na ordem de [estrutura-do-projeto.md](references/estrutura-do-projeto.md#ordem-de-geração): scaffold → pacotes → configuração → tema/marca → cliente HTTP e Orval → autenticação → layout → telas → testes → `CLAUDE.md` e `README.md`.
5. Antes de instalar, confira as versões como manda [versoes-e-pacotes.md](references/versoes-e-pacotes.md#procedimento-na-hora-de-gerar).
6. **Cliente gerado:** o Orval lê o Swagger, que a API só publica em Development. Se `http://localhost:{porta}/swagger/v1/swagger.json` não responder, **peça ao usuário para subir a API** (`dotnet run --project src/Backend/{NomeApi}.API`) — não rode a API por conta própria. Sem o Swagger, escreva as telas com os nomes previstos pela convenção de operationId ([cliente-api-orval.md](references/cliente-api-orval.md#nomes-gerados)) e avise que falta rodar `api:gerar`.

### `tela`

Siga [tela-crud.md](references/tela-crud.md): leia o controller, os DTOs e a permissão da entidade na API, regenere o cliente e gere listagem, formulário, rotas, item de menu e testes.

### `design`

Siga [design-system.md](references/design-system.md): pergunte o sistema de design, troque **só** os tokens (`src/estilos/tema.css`), a marca (`src/config/marca.ts`) e, se pedido, os efeitos. Telas e componentes não mudam: se for preciso mexer neles para trocar o visual, a regra 20 foi quebrada em algum lugar.

### `revisar`

Leia o `CLAUDE.md` do painel, percorra as regras essenciais e o checklist de cada referência e entregue os achados por gravidade (falha de segurança → bug funcional → desvio de padrão → design hard-coded), com arquivo e linha. Não corrija sem o usuário pedir.

### Sempre

- **Não rode build, dev server, lint nem testes automaticamente** (preferência do usuário). Pode rodar o scaffold e a instalação de pacotes (`create vite`, `pnpm add`, `shadcn add`), a geração do cliente (`api:baixar`/`api:gerar`) quando a API estiver no ar e a geração do `routeTree.gen.ts` pelo script de [estrutura-do-projeto.md](references/estrutura-do-projeto.md#routetreegents-sem-rodar-o-dev-server) (que não é build nem dev server). Ao terminar, informe os comandos:
  ```
  pnpm api:baixar && pnpm api:gerar
  pnpm dev
  pnpm typecheck
  pnpm test
  ```
- Se o painel já existe, leia o `CLAUDE.md` dele e siga as convenções já adotadas; esta skill complementa, não substitui.
- **Código gerado pelo Orval nunca é editado à mão**: ele é apagado e recriado a cada `api:gerar`. Ajuste o mutator, a configuração do Orval ou a API.
- Arquivos em **UTF-8** (nomes de permissão têm acento e precisam bater byte a byte com os da API).
- Como o typecheck não roda sozinho, **escreva já do jeito que compila e passa no lint**: search params com `.default()` antes do `.catch()`, `useWatch` em vez de `watch()`, `.tsx` de tela exportando só componentes, nomes de opções conferidos no `.d.ts` das majors novas. Essas armadilhas estão nas referências, cada uma com o erro que evita.

## Regras essenciais

**Stack e estrutura** — [versoes-e-pacotes.md](references/versoes-e-pacotes.md), [estrutura-do-projeto.md](references/estrutura-do-projeto.md)
1. SPA com **Vite + React + TypeScript (strict)**, **TanStack Router** (rotas por arquivo, tipadas), **TanStack Query**, **shadcn/ui + Tailwind 4**, **React Hook Form + Zod**, **Orval** e **Sonner** para avisos. Sem SSR, sem Next.js e sem axios: um painel administrativo não precisa de SEO, e o `fetch` atende.
2. Configuração de ambiente só por `VITE_API_URL` e `VITE_APP_TOKEN`; nenhum outro segredo no front (todo o bundle é público).
3. Pastas por responsabilidade (`api`, `autenticacao`, `componentes`, `telas`, `rotas`, `dominio`, `config`, `estilos`); nomes em **português**, como na API.

**Cliente da API** — [cliente-api-orval.md](references/cliente-api-orval.md)
4. Todo acesso à API passa pelo cliente gerado pelo Orval e pelo **mutator** `src/api/cliente-http.ts`; nenhum `fetch` solto em tela.
5. O Swagger usa operationId `{Controller}{Action}` (mudança proposta na API) e o Orval gera em `tags-split`, `httpClient: 'fetch'`, `includeHttpResponseReturnType: false`.
6. O mutator envia `x-app-token` e `Authorization`, converte respostas de erro em `ErroApi` (a partir do `ResponseErro`) e trata 401 conforme o `tokenEstaExpirado`.
7. Pesquisa OData só por `montarConsultaOData` (aspas escapadas, `$top` ≤ 100, ordenação estável); o filtro usa os **nomes das propriedades da entidade** em camelCase, não os do DTO.

**Autenticação e permissões** — [autenticacao-e-permissoes.md](references/autenticacao-e-permissoes.md)
8. Access token **só em memória**; refresh token em `localStorage`, rotacionado a cada uso.
9. Renovação **serializada**: uma promessa única por aba e `navigator.locks` entre abas. Duas renovações com o mesmo refresh token parecem reuso para a API, que derruba todas as sessões do usuário.
10. 401 com `tokenEstaExpirado` → renova e repete a requisição **uma vez**; 401 sem a flag (`SESSAO_EXPIRADA`) → limpa a sessão e vai para o login, sem tentar renovar.
11. Permissões só pelas constantes de `src/dominio/permissoes.ts` (texto idêntico ao `NomesPermissoes` da API); perfil `Administrador` = tudo. Esconder menu e botão é **conforto**: o 403 da API é tratado do mesmo jeito.
12. Tokens de ativação e de nova senha são lidos do **fragmento** (`#token=`), removidos da barra de endereço na hora e enviados só no corpo do POST/PUT.
13. **Logout por inatividade** (padrão 30 min, aviso 2 min antes): marca da última interação no `localStorage`, compartilhada entre abas; só interação do usuário conta; conferida também ao retomar a sessão no F5, senão reabrir a aba no dia seguinte entra direto.
14. **CSP** gerada por uma função só (`config/cabecalhos-seguranca.ts`): `<meta>` no `index.html` do build e cabeçalhos (com `frame-ancestors 'none'`, `nosniff`, `no-referrer`) no `pnpm preview` e no servidor de produção. É a principal defesa do refresh token no `localStorage`.

**Telas** — [telas-e-componentes.md](references/telas-e-componentes.md), [tela-crud.md](references/tela-crud.md)
15. Listagens paginadas **no servidor** (`$top`/`$skip`/`$orderby`/`$filter`) com estado na URL (search params do Router), para F5 e link compartilhado manterem página e filtro.
16. Formulário com React Hook Form + Zod para o que dá para validar no cliente; as mensagens da API (`mensagensDeErro`) aparecem num alerta no topo do formulário, nunca engolidas.
17. Mutação bem-sucedida invalida as queries da entidade (`queryKey` gerada pelo Orval) e mostra um aviso; exclusão pede confirmação num `AlertDialog`.
18. Senha de sistema cliente aparece **uma única vez**, num diálogo com copiar e aviso; nunca vai para cache (nem o `MutationCache`: `gcTime: 0` + `reset()`), log ou estado global.
19. Toda tela trata carregando, vazio, erro e sem permissão.

**Design (white label)** — [design-system.md](references/design-system.md)
20. Nenhuma cor, fonte, raio ou sombra fixa em componente ou tela: só as classes semânticas do Tailwind ligadas aos tokens do shadcn (`bg-primary`, `text-muted-foreground`, `rounded-lg`...). Trocar de cliente = trocar `tema.css` e `marca.ts`.
21. Tema claro e escuro (ou só o que o sistema de design tiver, se o usuário escolher assim); contraste AA; foco visível; `prefers-reduced-motion` respeitado por qualquer efeito.

**Testes** — [testes.md](references/testes.md)
22. Vitest + Testing Library + MSW nos fluxos críticos: mutator (renovação, 401, erro), guarda de permissão, login, montagem do OData.

## Referências

- [versoes-e-pacotes.md](references/versoes-e-pacotes.md) — versões-base, o que travar e por quê, procedimento de conferência
- [estrutura-do-projeto.md](references/estrutura-do-projeto.md) — árvore, ordem de geração, Vite, TypeScript, scripts, `.env`, Docker, `CLAUDE.md` e `README.md` do painel
- [cliente-api-orval.md](references/cliente-api-orval.md) — pré-requisitos na API, configuração do Orval, mutator, `ErroApi`, OData, nomes gerados
- [autenticacao-e-permissoes.md](references/autenticacao-e-permissoes.md) — sessão, renovação entre abas, guardas de rota, permissões, fluxos de conta
- [telas-e-componentes.md](references/telas-e-componentes.md) — layout, menu, tabela paginada, formulários, diálogos, telas padrão (usuários, organizações, sistemas cliente, jobs, minha conta)
- [tela-crud.md](references/tela-crud.md) — roteiro do `/dotnet-api-front tela`
- [design-system.md](references/design-system.md) — pergunta do sistema de design, design básico, aplicação de tokens e marca, efeitos
- [testes.md](references/testes.md) — Vitest, Testing Library, MSW e os casos obrigatórios

## Convenções de código

- **Português do Brasil** em componentes, hooks, funções, rotas e textos: `TelaUsuarios`, `usePermissoes`, `/usuarios/novo`. Ficam em inglês só nomes de API de bibliotecas e os gerados pelo Orval.
- Componentes em `PascalCase.tsx`, hooks `useAlgo.ts`, demais arquivos em `kebab-case.ts`. Um componente exportado por arquivo.
- `strict`, `noUncheckedIndexedAccess`, sem `any` (use `unknown` e refine). Import com alias `@/`.
- Componentes do shadcn ficam em `src/componentes/ui/` como o CLI gera; ajustes de visual vão para os tokens, não para dentro deles.
- Textos de interface centralizados por tela (constantes no topo do arquivo ou em `textos.ts` da tela); mensagens de erro de negócio vêm da API e não são reescritas no front.
- Comente só o não óbvio, principalmente o **porquê** de um contorno (ex.: por que o lock entre abas existe).

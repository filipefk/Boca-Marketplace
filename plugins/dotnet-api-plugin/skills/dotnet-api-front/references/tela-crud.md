# Roteiro do `/dotnet-api-front tela`

Cria as telas de uma entidade que a API ganhou com `/dotnet-api crud` ([crud.md](../../dotnet-api/references/crud.md)). Placeholders: `{Entidade}` (PascalCase singular, ex.: `Produto`), `{Entidades}` (plural, ex.: `Produtos`), `{entidade}` (rota da API, ex.: `produto`), `{entidades-rota}` (rota do painel, plural com hífen, ex.: `produtos`).

## Antes de gerar

1. Leia o `CLAUDE.md` do painel e uma tela existente (Organizações) e siga o padrão já adotado.
2. Na API, leia:
   - `{Entidade}Controller.cs`: rotas, atributo de permissão e quais operações existem (nem todo CRUD tem todas);
   - `Request{Operacao}{Entidade}.cs` e `Response{Entidade}.cs`: campos, obrigatórios (XML doc "Obrigatório - ...") e tipos;
   - a entidade no `Domain`: campos filtráveis e ordenáveis pelo OData;
   - o validator da operação: tamanhos máximos, formatos, regras que valem repetir no Zod;
   - `NomesPermissoes.cs`: o nome **exato** da permissão nova.
3. Pergunte com `AskUserQuestion` o que não dá para deduzir: quais colunas na listagem (padrão: até 5 campos mais relevantes + criado em), por quais campos buscar (padrão: o primeiro texto, normalmente `nome`), ícone do menu e seção do menu.
4. Atualize o cliente: `pnpm api:baixar && pnpm api:gerar` (a API precisa estar rodando em Development; se não estiver, peça ao usuário para subi-la). Confira os nomes gerados em `src/api/gerado/{entidade}/`.

## Arquivos

| # | Arquivo | O que tem |
|---|---|---|
| 1 | `src/dominio/permissoes.ts` | `Cadastro{Entidades}: "<texto exato da API>"` |
| 2 | `src/dominio/status.ts` | Enum novo da entidade, se houver |
| 3 | `src/telas/{entidades-rota}/esquema-{entidade}.ts` | Esquema Zod do formulário, espelhando o validator |
| 4 | `src/telas/{entidades-rota}/colunas-{entidade}.tsx` | `Coluna<Response{Entidade}>[]` com `campoOrdenacao` só nos campos da entidade |
| 5 | `src/telas/{entidades-rota}/TelaLista{Entidades}.tsx` | `CabecalhoPagina` + `BarraPesquisa` + `TabelaPaginada` + ações por linha + `ConfirmarAcao` |
| 6 | `src/telas/{entidades-rota}/Formulario{Entidade}.tsx` | Formulário único para cadastrar e alterar (props `modo` e `valoresIniciais`) |
| 7 | `src/rotas/_app/{entidades-rota}/index.tsx` | Rota da lista, `validateSearch`, `ExigePermissao` |
| 8 | `src/rotas/_app/{entidades-rota}/novo.tsx` | Rota do cadastro |
| 9 | `src/rotas/_app/{entidades-rota}/$id.tsx` | Rota da edição |
| 10 | `src/config/menu.ts` | Item novo com ícone e permissão |
| 11 | `src/testes/manipuladores.ts` | Handlers MSW da entidade |
| 12 | `src/telas/{entidades-rota}/*.test.tsx` | Testes da lista e do formulário ([testes.md](testes.md#casos-obrigatórios)) |

## Regras

- **Cadastro**: `use{Entidade}Cadastrar` → aviso → invalida `get{Entidade}PesquisarQueryKey()` → volta para a lista (ou vai para a edição do criado, se a entidade tiver partes que só existem depois de criada).
- **Alteração**: `use{Entidade}PegarPorId(id)` carrega; `use{Entidade}Alterar` → invalida a pesquisa **e** `get{Entidade}PegarPorIdQueryKey(id)`.
- **Exclusão**: `ConfirmarAcao` com o nome do registro; 409 `REGISTRO_EM_USO` aparece no diálogo.
- **Campos**: `string` → `Input` (ou `Textarea` se o validator permitir mais de ~200 caracteres); `bool` → `Switch`; enum → `Select` de `dominio/status.ts`; data → `Input type="date"` (envie ISO); número → `Input inputMode="decimal"` com conversão no esquema; id de outra entidade → `Select` (ou combobox com busca, se a outra entidade passar de ~50 registros) alimentado pela pesquisa dela.
- **Entidade da organização** (`IEntidadeDaOrganizacao`): o front não envia nem mostra `idOrganizacao`. O filtro de tenant da API cuida disso.
- **Permissão**: botão "Novo", editar e excluir dentro de `ExigePermissao` com a permissão da entidade; a rota inteira também.
- Nenhuma cor fixa e nenhum texto de erro de negócio escrito no front ([design-system.md](design-system.md#regras-de-uso-dos-tokens)).

## Ao terminar

Informe o que foi criado e os comandos para o usuário rodar (não rode):

```
pnpm typecheck
pnpm test
pnpm dev
```

## Checklist da tela

- [ ] Permissão com o texto idêntico ao da API; menu, rota e botões protegidos.
- [ ] Cliente regenerado; nada editado em `src/api/gerado`.
- [ ] Lista com estado na URL; ordenação só em campos da entidade.
- [ ] Formulário com Zod espelhando o validator e `AlertaErros` da API.
- [ ] Invalidação da pesquisa (e do registro, na alteração) após mutação.
- [ ] Testes da lista e do formulário com MSW.

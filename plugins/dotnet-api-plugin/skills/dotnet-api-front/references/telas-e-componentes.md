# Telas e componentes

## Layout

- **`__root.tsx`**: `QueryClientProvider`, `Toaster` (sonner), provedor de tema (claro/escuro/sistema, salvo no `localStorage`), `TooltipProvider` e, só em desenvolvimento, os devtools do Query e do Router. Também define `errorComponent` (tela "Algo deu errado" com botão de recarregar) e `notFoundComponent`.
- **`Shell`** (dentro de `_app`): `Sidebar` do shadcn com o logotipo e o nome da marca no topo e os itens de `config/menu.ts` filtrados por permissão; cabeçalho com o título da página, o alternador de tema e o `MenuUsuario` (nome, "Minha conta", "Sair"); conteúdo com largura máxima e espaçamento padrão. No celular, a sidebar vira `Sheet`, e **escolher um item não fecha o `Sheet` sozinho**: a navegação acontece, mas a tela nova fica escondida atrás do menu. Em todo `Link` do menu (itens e logotipo), `onClick={() => setOpenMobile(false)}` com o `setOpenMobile` de `useSidebar()`; no desktop a chamada não tem efeito. Pelo clique, e não num `useEffect` no caminho (o lint acusa `set-state-in-effect`).
- **Layout de autenticação** (login, esqueci a senha, ativação, nova senha): cartão centralizado com o logotipo, sem menu.

`src/config/menu.ts`:

```ts
import { Building2, Cpu, LayoutDashboard, Timer, Users } from "lucide-react";
import { Permissoes, type Permissao } from "@/dominio/permissoes";

export type ItemMenu = {
  titulo: string;
  rota: string;
  icone: LucideIcon;
  permissao?: Permissao;
  somenteAdministrador?: boolean;
};

export const itensMenu: ItemMenu[] = [
  { titulo: "Início", rota: "/", icone: LayoutDashboard },
  { titulo: "Usuários", rota: "/usuarios", icone: Users, permissao: Permissoes.CadastroUsuarios },
  { titulo: "Organizações", rota: "/organizacoes", icone: Building2, permissao: Permissoes.CadastroOrganizacoes },
  { titulo: "Sistemas cliente", rota: "/sistemas-cliente", icone: Cpu, permissao: Permissoes.CadastroSistemasCliente },
  { titulo: "Jobs", rota: "/jobs", icone: Timer, somenteAdministrador: true },
];
```

Um item novo por CRUD da API ([tela-crud.md](tela-crud.md)). Agrupe em seções ("Cadastros", "Administração") quando passar de uns sete itens.

## Componentes comuns

Em `src/componentes/comum/`, todos só com classes semânticas ([design-system.md](design-system.md#regras-de-uso-dos-tokens)):

| Componente | Faz |
|---|---|
| `TabelaPaginada` | Tabela do servidor: colunas, ordenação, paginação, estados ([abaixo](#tabela-paginada)) |
| `BarraPesquisa` | Campo de busca com debounce (400 ms) + filtros (selects de status) + botão "Limpar". Quando o texto da URL muda por fora (voltar, "Limpar"), o campo acompanha ajustando o estado **durante a renderização** (`if (texto !== textoAnterior) { setTextoAnterior(texto); setValor(texto); }`), não num `useEffect(() => setValor(texto))`, que renderiza uma vez com o valor velho e o lint acusa (`set-state-in-effect`) |
| `AlertaErros` | `Alert` destrutivo com a lista de `mensagensDeErro` de um `ErroApi` |
| `ConfirmarAcao` | `AlertDialog` com título, descrição, botão destrutivo e estado de envio |
| `EstadoVazio` | Ícone, texto e ação opcional ("Cadastrar o primeiro") |
| `Carregando` | `Skeleton` no formato do conteúdo (linhas de tabela, campos de formulário) |
| `SemPermissao` | Mensagem de 403 com link para o início |
| `CabecalhoPagina` | Título, descrição e ações (ex.: botão "Novo") |
| `BadgeStatus` | Rótulo e variante a partir de `dominio/status.ts` |
| `CampoSenha` | `Input` com botão de mostrar/ocultar |
| `CopiarTexto` | Texto monoespaçado + botão copiar com confirmação visual |

## Tabela paginada

A API pagina, ordena e filtra. A tabela só desenha a página recebida, sem TanStack Table.

```tsx
export type Coluna<T> = {
  id: string;
  titulo: string;
  celula: (linha: T) => ReactNode;
  campoOrdenacao?: string;      // propriedade da ENTIDADE em camelCase; sem isto, a coluna não ordena
  className?: string;
};

type Props<T> = {
  colunas: Coluna<T>[];
  dados: ResponsePaginado<T> | undefined;   // { resultados, paginaAtual, totalDePaginas, tamanhoDaPagina, quantidadeTotal }
  carregando: boolean;
  erro: unknown;
  ordenacao?: Ordenacao;
  aoOrdenar: (ordenacao: Ordenacao | undefined) => void;
  aoMudarPagina: (pagina: number) => void;
  aoMudarTamanho: (tamanho: number) => void;
  chaveLinha: (linha: T) => string;
  acoesLinha?: (linha: T) => ReactNode;     // menu "..." com editar/excluir
  vazio?: ReactNode;
};
```

- Cabeçalho ordenável alterna asc → desc → sem ordenação, com `aria-sort`.
- Rodapé: "Mostrando 21–40 de 135", seletor de tamanho (10, 20, 50, 100) e paginação do shadcn.
- `placeholderData: keepPreviousData` na query: ao trocar de página, a tabela mantém a anterior esmaecida em vez de piscar o skeleton.
- Se a página pedida passou do fim (ex.: excluiu o último item da última página), volte para `totalDePaginas`.
- Estados: `carregando` sem dados → skeleton; `erro` → `AlertaErros` com "Tentar de novo"; `resultados.length === 0` → `EstadoVazio` (diferenciando "nenhum cadastro" de "nenhum resultado para o filtro").

### Estado na URL

O estado da listagem fica nos search params da rota, validados com Zod:

```ts
// telas/busca-listagem.ts (comum às listagens) e telas/usuarios/busca-usuarios.ts — num .ts, não no .tsx da tela.
export const buscaListagem = z.object({
  pagina: z.number().int().min(1).default(1).catch(1),
  tamanho: z.number().int().min(1).max(100).default(20).catch(20),
  ordem: z.string().optional().catch(undefined), // "nome:asc"
  texto: z.string().optional().catch(undefined),
});
export const buscaUsuarios = buscaListagem.extend({ status: z.string().optional().catch(undefined) });

export const Route = createFileRoute("/_app/usuarios/")({
  validateSearch: buscaUsuarios,
  component: RotaUsuarios,
});
```

Na tela:

```ts
const busca = Route.useSearch();
const navegar = Route.useNavigate();
const parametros = montarConsultaOData({
  pagina: busca.pagina,
  tamanho: busca.tamanho,
  ordenacao: lerOrdem(busca.ordem),
  condicoes: [
    { tipo: "contem", campo: "nome", valor: busca.texto ?? "" },
    // Sem filtro de status = todos menos os excluídos (exclusão de usuário é lógica).
    busca.status
      ? { tipo: "igual", campo: "status", valor: busca.status }
      : { tipo: "diferente", campo: "status", valor: "Excluido" },
  ],
});
const consulta = useUsuarioPesquisar(parametros, { query: { placeholderData: keepPreviousData } });
```

Mudar o filtro ou o texto volta para `pagina: 1`.

- **`.default()` antes do `.catch()`** em todo parâmetro com valor padrão. O Router tipa a **entrada** do esquema: com só `.catch(1)`, a entrada de `pagina` é `number` obrigatório, e todo `<Link to="/usuarios">` ou `navegar({ to: "/usuarios" })` sem `search` deixa de compilar (`Property 'search' is missing`). O `.default()` torna o parâmetro opcional na entrada; o `.catch()` troca valor inválido na URL (`?pagina=abc`) pelo padrão em vez de cair no `errorComponent`.
- Links do menu tipados com uma união de rotas (`rota: "/" | "/usuarios" | ...`) escondem esse erro: só os links com rota literal o mostram.

## Formulários

React Hook Form + Zod + `Field` do shadcn. O shadcn 4 não tem mais o componente `form` (`FormField`/`FormItem`): o `CampoFormulario` comum liga o `Controller` do React Hook Form ao `Field`:

```tsx
// componentes/comum/CampoFormulario.tsx
export function CampoFormulario<TValores extends FieldValues, TNome extends FieldPath<TValores>>({
  control, name, rotulo, descricao, obrigatorio, children,
}: {
  control: Control<TValores>;
  name: TNome;
  rotulo: string;
  descricao?: ReactNode;
  obrigatorio?: boolean;
  children: (campo: ControllerRenderProps<TValores, TNome> & { id: string; "aria-invalid": boolean; "aria-describedby"?: string }) => ReactNode;
}) {
  const id = `campo-${String(name).replace(/\W/g, "-")}`;
  return (
    <Controller
      control={control}
      name={name}
      render={({ field, fieldState }) => {
        const descritores = [descricao ? `${id}-descricao` : null, fieldState.error ? `${id}-erro` : null].filter(Boolean).join(" ");
        return (
          <Field data-invalid={fieldState.invalid}>
            <FieldLabel htmlFor={id}>
              {rotulo}
              {obrigatorio && <span aria-hidden className="text-destructive">*</span>}
            </FieldLabel>
            {children({ ...field, id, "aria-invalid": fieldState.invalid, "aria-describedby": descritores || undefined })}
            {descricao && <FieldDescription id={`${id}-descricao`}>{descricao}</FieldDescription>}
            <FieldError id={`${id}-erro`} errors={[fieldState.error]} />
          </Field>
        );
      }}
    />
  );
}
```

O formulário:

```tsx
const esquema = z.object({
  nome: z.string().trim().min(1, "Informe o nome."),
  email: z.email("E-mail inválido."),
  cpf,
  telefone,
});
type Valores = z.infer<typeof esquema>;

const formulario = useForm<Valores>({ resolver: zodResolver(esquema), defaultValues: { nome: "", email: "", cpf: "", telefone: "" } });
const cadastrar = useUsuarioCadastrar();

const enviar = formulario.handleSubmit((valores) =>
  cadastrar.mutate(
    { data: valores },
    {
      onSuccess: () => {
        queryClient.invalidateQueries({ queryKey: getUsuarioPesquisarQueryKey() });
        toast.success("Usuário cadastrado. O link de ativação será enviado por e-mail.");
        navegar({ to: "/usuarios" });
      },
    },
  ),
);
```

- **Erros da API**: `{cadastrar.error && <AlertaErros erro={cadastrar.error} />}` no topo do formulário, com rolagem até ele. As mensagens do `ResponseErro` são frases soltas (não vêm por campo), por isso não tente encaixá-las em campos.
- Botão de enviar com `disabled={cadastrar.isPending}` e indicador; `Esc`/"Cancelar" volta sem salvar; aviso ao sair com alterações não salvas (`useBlocker` do Router quando `formState.isDirty`).
- Edição: carregue com `use{Entidade}PegarPorId(id)` e faça `formulario.reset(dados)` quando chegar; 404 → "Registro não encontrado" com link para a lista.
- **Selects de enum** a partir de `dominio/status.ts`, nunca com o texto escrito na tela.
- Para reagir ao valor de um campo (ex.: mostrar permissões conforme os perfis marcados), use `useWatch({ control, name })`, e não `formulario.watch()`: o `watch()` devolve um valor novo a cada render, o lint (`react/incompatible-library`) acusa e o React Compiler desiste de memoizar o componente.
- Campos de texto: a API já apara os espaços (`StringConverter`), e o front só faz `trim()` para validar o obrigatório.
- Máscaras de CPF e telefone só na exibição e na digitação; envie como digitado (a API aceita com ou sem máscara).

## Exclusão e ações destrutivas

`ConfirmarAcao` com o nome do registro no texto ("Excluir a organização **Matriz**? Esta ação não pode ser desfeita."). Ao confirmar: `mutate`, aviso, invalida a pesquisa e fecha. 409 `REGISTRO_EM_USO` e `ORGANIZACAO_POSSUI_USUARIOS` aparecem dentro do próprio diálogo, que não fecha, para o usuário entender por que não excluiu.

## Datas e números

`src/lib/formatacao.ts`: datas `*Utc` da API vêm em ISO UTC. Exiba no fuso do navegador com `Intl.DateTimeFormat("pt-BR", { dateStyle: "short", timeStyle: "short" })`, e mostre relativo ("há 5 minutos") só onde for útil (jobs). Números com `Intl.NumberFormat("pt-BR")`.

## Telas padrão

O que o `/dotnet-api-front novo` gera para os cadastros que toda API da `dotnet-api` já tem. Rotas e DTOs conforme [fluxos-de-conta.md](../../dotnet-api/references/fluxos-de-conta.md#endpoints).

### Início (`/`)

Saudação com o nome do usuário e atalhos (cartões) para as áreas que ele pode acessar. Sem métricas inventadas: a API não tem endpoint de dashboard. Se o usuário quiser indicadores, é um endpoint novo na API.

### Usuários (`/usuarios`) — `Cadastro de Usuários`

- Lista: nome, e-mail, organização (`organizacaoNome`, sem ordenação: não é campo da entidade), status (`BadgeStatus`), criado em. Busca por nome e filtro de status. Por padrão, oculta os `Excluido`.
- Ações por linha: editar, permissões, reenviar ativação (só `Inativo`: `PUT /token/ativacao` `{ idUsuario }`, aviso "E-mail de ativação reenviado"), excluir (não aparece para o próprio usuário: a API recusa com `AUTO_EXCLUSAO`).
- Cadastro: nome, e-mail, CPF, telefone, organização (**só para administrador**: select alimentado por `useOrganizacaoPesquisar`; para os demais, o campo não aparece e a API assume a do usuário), perfis e permissões (checkboxes com os nomes de `dominio/permissoes.ts`; o perfil `Administrador` só aparece para administrador). Ao salvar: "Usuário cadastrado. Ele receberá o link de ativação por e-mail."
- Edição: os mesmos dados + status (select sem `Excluido`; para o próprio usuário, só `Ativo`/`Ausente`). Permissões numa aba ou diálogo próprio (`PUT /usuario/{id}/permissoes`), porque é outro endpoint e outra regra.
- Mensagens de escalada de privilégio (`SEM_PERMISSAO`, `SOMENTE_ADMINISTRADOR`) vêm da API, e o front só esconde o que já sabe que não pode.

### Organizações (`/organizacoes`) — `Cadastro de Organizações`

- Lista: nome, descrição, criado em. Busca por nome.
- Formulário: nome, descrição e uma seção recolhível "E-mails" com remetente (e-mail e nome) e os modelos de e-mail de ativação e de nova senha (textarea; em branco = texto padrão da API).

### Sistemas cliente (`/sistemas-cliente`) — `Cadastro de Sistemas Cliente`

- Lista: nome, `appId` (com `CopiarTexto`), status, criado em.
- Cadastro: nome e descrição. A resposta (`ResponseSistemaClienteCadastrado`) traz a **senha uma única vez**:

```tsx
// Diálogo que não fecha clicando fora nem com Esc: o usuário precisa confirmar que guardou a senha.
<Dialog open={!!credenciais} onOpenChange={() => undefined}>
  <DialogContent onInteractOutside={(e) => e.preventDefault()} onEscapeKeyDown={(e) => e.preventDefault()}>
    <DialogTitle>Guarde a senha agora</DialogTitle>
    <DialogDescription>Ela não será exibida de novo. Se perder, gere uma nova.</DialogDescription>
    <CopiarTexto rotulo="AppId" valor={credenciais.appId} />
    <CopiarTexto rotulo="Senha" valor={credenciais.senha} />
    <Button onClick={() => setCredenciais(null)}>Já guardei a senha</Button>
  </DialogContent>
</Dialog>
```

  A senha fica só no `useState` desse diálogo. Não passe pelo cache do Query: use `mutate` com `onSuccess` gravando no estado local, e não `invalidate` + refetch, que não traria a senha de volta. Ao fechar, o estado é zerado.
  A própria mutação também guarda a resposta (`mutation.data`) no `MutationCache` até o `gcTime` (5 minutos por padrão), visível no Devtools. Crie a mutação com `useSistemaClienteCadastrar({ mutation: { gcTime: 0 } })` (e o mesmo no gerar nova senha) e chame `reset()` no `onSuccess` depois de copiar a resposta para o estado local.
- Ação "Gerar nova senha" (`POST /sistema-cliente/{id}/nova-senha`), com `ConfirmarAcao` avisando que a senha atual deixa de funcionar na hora, e depois o mesmo diálogo.
- Edição: nome, descrição, status.

### Jobs (`/jobs`) — só administrador

- `GET /job`: descrição, cron em texto legível quando possível, fuso, ativo (`Switch` → `PUT /job/{id}/situacao` `{ ativo }`), última execução (relativa + situação), próxima execução.
- "Executar agora" (`POST /job/{id}/executar`) com confirmação e aviso com o `idExecucao`.
- Link "Abrir painel do Hangfire" para `{urlApi}/jobs` (abre em nova aba; o dashboard tem autenticação própria).
- `refetchInterval: 30_000` só nesta tela.

### Minha conta (`/minha-conta`)

Ver [autenticacao-e-permissoes.md](autenticacao-e-permissoes.md#minha-conta-autenticada).

## `dominio/status.ts`

```ts
// Espelho dos enums da API (Domain/Enums). O JSON traz o nome do enum como texto.
export const StatusUsuario = {
  Inativo: { rotulo: "Inativo (aguardando ativação)", variante: "secondary" },
  Ativo: { rotulo: "Ativo", variante: "default" },
  Ausente: { rotulo: "Ausente", variante: "outline" },
  Suspenso: { rotulo: "Suspenso", variante: "destructive" },
  Excluido: { rotulo: "Excluído", variante: "outline" },
} as const;

export const StatusSistemaCliente = {
  Ativo: { rotulo: "Ativo", variante: "default" },
  Inativo: { rotulo: "Inativo", variante: "secondary" },
} as const;
```

`Indefinido` (valor 0 de todo enum da API) nunca aparece em select. Confira os valores reais nos enums da API antes de gerar.

## Acessibilidade e usabilidade

- Todo campo com `Label`; erros ligados por `aria-describedby` (o `FormMessage` do shadcn já faz isso).
- Foco vai para o primeiro campo com erro ao enviar e para o título ao trocar de página.
- Botões só com ícone têm `aria-label` e `Tooltip`.
- Ações principais também por teclado; nada depende só de cor (status tem texto).
- Título da aba: `"{Página} · {NomeSistema}"`.

## Checklist das telas

- [ ] Listagem com estado na URL, paginação no servidor, `keepPreviousData` e os quatro estados (carregando, vazio, erro, sem permissão).
- [ ] Coluna só ordena se o campo existe na entidade.
- [ ] Formulário com Zod + `AlertaErros` da API; botão desabilitado durante o envio.
- [ ] Mutação invalida a pesquisa da entidade e avisa.
- [ ] Exclusão com confirmação, e o erro aparece no diálogo.
- [ ] Senha de sistema cliente só no estado local do diálogo.
- [ ] Organização no cadastro de usuário só para administrador.

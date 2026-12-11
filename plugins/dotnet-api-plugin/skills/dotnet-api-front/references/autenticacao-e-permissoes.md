# Autenticação e permissões

O contrato do lado da API está em [fluxos-de-conta.md](../../dotnet-api/references/fluxos-de-conta.md) e [seguranca.md](../../dotnet-api/references/seguranca.md). Resumo do que importa ao front:

| Fato da API | Consequência no front |
|---|---|
| Login devolve `{ id, nome, tokens: { accessToken, refreshToken } }` | Inicia a sessão; os dados completos (permissões) vêm de `GET /usuario` |
| Access token dura minutos; 401 com `tokenEstaExpirado: true` quando vence | Renova e repete a requisição |
| Refresh token é **rotacionado** a cada uso; reapresentar um já usado **revoga todas as sessões** do usuário | Renovação serializada na aba e entre abas |
| 401 `SESSAO_EXPIRADA` (sem a flag) | Sessão morta: vai para o login sem tentar renovar |
| Status e permissões conferidos no banco a cada requisição | Suspender um usuário derruba a sessão dele no próximo clique; o front só precisa tratar o 401/403 |
| Não há endpoint de logout | Sair = apagar os tokens no navegador. O refresh token segue válido no servidor até expirar, e a troca de senha o revoga |
| Permissões efetivas não são expostas; `GET /usuario` traz só `perfisAcesso` e `permissoes` **diretos** | Ver [Permissões](#permissões) |
| Links de e-mail: `{Front.Url}/ativacao#token=...` e `{Front.Url}/nova-senha#token=...` | Rotas `/ativacao` e `/nova-senha` que leem o fragmento |

## Onde guardar os tokens

- **Access token: só em memória** (variável do módulo `sessao.ts`). Some no F5, e é isso que se quer: é o token que abre a API, e em memória um XSS precisa agir na hora em vez de copiá-lo do storage.
- **Refresh token: `localStorage`**, com a chave prefixada pela marca (`{chave}:refresh`). A API devolve o refresh token no corpo (não em cookie `HttpOnly`), e o painel precisa dele para sobreviver ao F5 e a várias abas. O risco é o XSS. As defesas são: CSP ([estrutura-do-projeto.md](estrutura-do-projeto.md#content-security-policy-e-cabeçalhos-de-segurança)), em `<meta>` no build e como cabeçalho no servidor, nada de `dangerouslySetInnerHTML` com dado da API e a detecção de reuso da própria API.
- Nunca em cookie criado pelo JavaScript (sem `HttpOnly`, não protege nada a mais e ainda vai em toda requisição) e nunca em `sessionStorage` (cada aba teria a sua cópia, e duas abas renovando com cópias do mesmo token é exatamente o reuso que derruba a sessão).

## Sessão

`src/autenticacao/sessao.ts`, um store mínimo lido pelo React com `useSyncExternalStore`:

```ts
import { useSyncExternalStore } from "react";
import { marca } from "@/config/marca";

const CHAVE_REFRESH = `${marca.chaveArmazenamento}:refresh`;

export type MotivoEncerramento = "saiu" | "expirada" | "inatividade";
type Estado = { tokenAcesso: string | null; motivoEncerramento: MotivoEncerramento | null };

let estado: Estado = { tokenAcesso: null, motivoEncerramento: null };
const ouvintes = new Set<() => void>();
const notificar = () => ouvintes.forEach((ouvinte) => ouvinte());

export const sessao = {
  tokenAcesso: () => estado.tokenAcesso,
  refreshToken: () => localStorage.getItem(CHAVE_REFRESH),
  temRefreshToken: () => localStorage.getItem(CHAVE_REFRESH) !== null,
  estaAutenticado: () => estado.tokenAcesso !== null,

  definirTokens(tokens: { accessToken: string; refreshToken: string }) {
    localStorage.setItem(CHAVE_REFRESH, tokens.refreshToken);
    estado = { tokenAcesso: tokens.accessToken, motivoEncerramento: null };
    notificar();
  },

  encerrar(motivo: MotivoEncerramento) {
    localStorage.removeItem(CHAVE_REFRESH); // o evento "storage" avisa as outras abas
    estado = { tokenAcesso: null, motivoEncerramento: motivo };
    notificar();
  },

  assinar(ouvinte: () => void) {
    ouvintes.add(ouvinte);
    return () => ouvintes.delete(ouvinte);
  },
  obter: () => estado,
};

// Logout ou sessão derrubada em outra aba: esta aba também sai.
window.addEventListener("storage", (evento) => {
  if (evento.key === CHAVE_REFRESH && evento.newValue === null && estado.tokenAcesso) sessao.encerrar("saiu");
});

export const useSessao = () => useSyncExternalStore(sessao.assinar, sessao.obter);
```

No `main.tsx`, um efeito no componente raiz observa `motivoEncerramento`. Quando a sessão for encerrada, ele chama `queryClient.clear()` e navega para `/login` (com o aviso "Sua sessão expirou" quando o motivo for `expirada`).

## Renovação serializada

`src/autenticacao/renovacao.ts`:

```ts
import { ambiente } from "@/config/ambiente";
import { marca } from "@/config/marca";
import { lerErroApi } from "@/api/erro-api";
import { sessao } from "./sessao";

let emAndamento: Promise<void> | null = null;

// Todas as requisições que receberam tokenEstaExpirado nesta aba esperam a MESMA renovação.
export function renovarSessao(): Promise<void> {
  emAndamento ??= renovarEntreAbas().finally(() => (emAndamento = null));
  return emAndamento;
}

async function renovarEntreAbas() {
  // navigator.locks: uma aba renova por vez. Sem isso, duas abas mandam o mesmo refresh token,
  // a API entende a segunda como reuso de token roubado e revoga todas as sessões do usuário.
  if ("locks" in navigator) await navigator.locks.request(`${marca.chaveArmazenamento}:renovacao`, renovar);
  else await renovar();
}

async function renovar() {
  // Lido DENTRO do lock: se outra aba acabou de renovar, este já é o token novo.
  const refreshToken = sessao.refreshToken();
  if (!refreshToken) {
    sessao.encerrar("expirada");
    throw new Error("Sem refresh token.");
  }

  // fetch direto, fora do mutator: um 401 aqui não pode disparar outra renovação.
  const resposta = await fetch(`${ambiente.urlApi}/token/refresh-token`, {
    method: "POST",
    headers: { "Content-Type": "application/json", "x-app-token": ambiente.tokenAplicacao },
    body: JSON.stringify({ refreshToken }),
  });

  if (!resposta.ok) {
    const erro = await lerErroApi(resposta);
    // 400/401 = refresh token inválido, vencido ou revogado. 429 e 5xx não encerram: a sessão pode estar boa.
    if (resposta.status === 400 || resposta.status === 401) sessao.encerrar("expirada");
    throw erro;
  }

  sessao.definirTokens((await resposta.json()) as { accessToken: string; refreshToken: string });
}
```

O tipo da resposta pode ser o `ResponseTokens` gerado pelo Orval (`import type { ResponseTokens } from "@/api/gerado/modelos"`).

## Guardas de rota

`src/rotas/_app.tsx`, o layout autenticado. Toda rota dentro de `_app/` exige sessão:

```tsx
import { createFileRoute, Outlet, redirect } from "@tanstack/react-router";
import { sessao } from "@/autenticacao/sessao";
import { retomarSessao } from "@/autenticacao/inatividade";
import { Shell } from "@/componentes/layout/Shell";

export const Route = createFileRoute("/_app")({
  beforeLoad: async ({ location }) => {
    // F5: o access token sumiu da memória, mas o refresh token continua no localStorage (se não passou da inatividade).
    await retomarSessao();
    if (!sessao.estaAutenticado()) throw redirect({ to: "/login", search: { redirecionar: location.href } });
  },
  component: () => (
    <Shell>
      <Outlet />
    </Shell>
  ),
});
```

- No login, aceite `redirecionar` só se começar com `/` e não com `//`. Se não for assim, ignore: um `?redirecionar=https://site-falso` levaria o usuário para fora depois de digitar a senha (open redirect).
- A rota `/login` faz o inverso: com sessão ativa (ou retomada com `retomarSessao()`), redireciona para `/`.
- A permissão por tela fica no componente (`ExigePermissao`), porque o `beforeLoad` não tem acesso aos hooks do Query e não deve bloquear a navegação esperando `GET /usuario`.

## Permissões

`src/dominio/permissoes.ts`, cópia **literal** das constantes da API (`Domain/Constantes/NomesPermissoes.cs` e `NomesPerfis.cs`):

```ts
// Espelho de NomesPermissoes e NomesPerfis da API. O texto precisa ser idêntico (acentos inclusive):
// é comparado com o que GET /usuario devolve.
export const Permissoes = {
  CadastroUsuarios: "Cadastro de Usuários",
  CadastroOrganizacoes: "Cadastro de Organizações",
  CadastroSistemasCliente: "Cadastro de Sistemas Cliente",
} as const;
export type Permissao = (typeof Permissoes)[keyof typeof Permissoes];

export const Perfis = { Administrador: "Administrador" } as const;
```

Cada `/dotnet-api crud` que cria uma permissão nova (`Cadastro{Entidades}`) exige a linha correspondente aqui ([tela-crud.md](tela-crud.md)).

`src/autenticacao/usePermissoes.ts`:

```ts
import { useUsuarioPegarLogado } from "@/api/gerado/usuario/usuario";
import { Perfis, type Permissao } from "@/dominio/permissoes";

export function usePermissoes() {
  const { data: usuario, isPending } = useUsuarioPegarLogado({ query: { staleTime: 5 * 60_000 } });

  const perfis = usuario?.perfisAcesso ?? [];
  const ehAdministrador = perfis.includes(Perfis.Administrador);
  // A API não informa as permissões que vêm de outros perfis. Quem tem perfil além do Administrador
  // vê o item e, se não puder, recebe o 403 da API, que é tratado igual.
  const temPerfilDesconhecido = perfis.some((perfil) => perfil !== Perfis.Administrador);

  const temPermissao = (permissao: Permissao) =>
    ehAdministrador || temPerfilDesconhecido || (usuario?.permissoes ?? []).includes(permissao);

  return { usuario, carregando: isPending, ehAdministrador, temPermissao };
}
```

- **Limitação conhecida:** `GET /usuario` traz só as listas diretas ([fluxos-de-conta.md](../../dotnet-api/references/fluxos-de-conta.md#dtos)). Se a API passar a ter perfis além do `Administrador`, proponha ao usuário um endpoint de permissões efetivas na API (ex.: `GET /usuario/permissoes`, feito com a skill `dotnet-api`) e troque o `temPerfilDesconhecido` por ele.
- Itens só de administrador (jobs, troca de organização de um usuário, conceder o perfil `Administrador`) usam `ehAdministrador`.
- Depois de `PUT /usuario/{id}/permissoes` no **próprio** usuário, invalide `getUsuarioPegarLogadoQueryKey()` para o menu refletir na hora.

`src/autenticacao/ExigePermissao.tsx`:

```tsx
export function ExigePermissao(props: { permissao?: Permissao; administrador?: boolean; children: ReactNode; senao?: ReactNode }) {
  const { carregando, ehAdministrador, temPermissao } = usePermissoes();
  if (carregando) return null;
  const pode = props.administrador ? ehAdministrador : props.permissao ? temPermissao(props.permissao) : true;
  return pode ? props.children : (props.senao ?? null);
}
```

Usado em volta de botões (sem `senao`) e em volta da tela inteira na rota (`senao={<SemPermissao />}`).

## Fluxos de conta (rotas públicas)

Todas fora de `_app`, com o layout de autenticação (cartão centralizado com a marca).

### `/login`

- Campos e-mail e senha (`autoComplete="username"` e `"current-password"`), botão desabilitado durante o envio.
- `useLoginLoginUsuario` → `registrarAtividade()` → `sessao.definirTokens(resposta.tokens)` → `queryClient.clear()` → navega para `redirecionar` (validado) ou `/`.
- Erro: mostra `mensagensDeErro` no `AlertaErros`. A API usa a mesma mensagem para e-mail inexistente, usuário inapto e senha errada, e o front **não** tenta distinguir. 429 mostra a mensagem de "muitas tentativas".
- Link "Esqueci minha senha".

### `/esqueci-senha`

`POST /token/nova-senha` `{ email }` e, **sempre**, a mesma mensagem de sucesso: "Se o e-mail estiver cadastrado, você receberá um link para criar uma nova senha." A API responde 200 exista o e-mail ou não, e o front não pode vazar essa informação.

### `/ativacao` e `/nova-senha`

```tsx
// O token vem no fragmento (#token=...): o fragmento não vai ao servidor, nem ao log do proxy, nem ao Referer.
const [token] = useState(() => new URLSearchParams(window.location.hash.slice(1)).get("token"));

useEffect(() => {
  // Tira o token da barra de endereço e do histórico assim que foi lido.
  if (window.location.hash) history.replaceState(null, "", window.location.pathname + window.location.search);
}, []);
```

(O `useState` com inicializador roda duas vezes no `StrictMode`, as duas antes do efeito. Por isso a leitura fica no inicializador e a limpeza no efeito.)

1. Sem token → "Link inválido".
2. `POST /token/ativacao/consultar` (ou `/token/nova-senha/consultar`) `{ token }` → mostra nome, e-mail e validade. 404 → "Link inválido ou já utilizado". 400 expirado → mensagem da API e orientação para pedir um novo link (ativação: ao administrador; nova senha: pela tela "Esqueci minha senha").
3. Formulário senha + confirmação, com o esquema `senhaForte` abaixo → `PUT /usuario/ativar` ou `PUT /usuario/nova-senha` `{ token, senha }` → mensagem de sucesso e botão para o login (não loga automaticamente; a API não devolve tokens aqui).
4. O token fica só no estado do componente: nunca em query string, storage ou log.

### Minha conta (autenticada)

`/minha-conta`: dados do próprio usuário (`PUT /usuario/{id}` com nome, e-mail, telefone e status entre `Ativo` e `Ausente`) e troca de senha (`PUT /usuario/trocar-senha` `{ senhaAtual, novaSenha }`). A troca **devolve tokens novos** (a API revoga todos os refresh tokens e devolve um par para a sessão atual), e é preciso chamar `sessao.definirTokens(resposta)`. Sem isso, a próxima renovação usa um refresh token revogado e a sessão cai.

### Sair

Menu do usuário → `sessao.encerrar("saiu")` → `queryClient.clear()` → `/login`.

## Encerramento da sessão (`ObservadorSessao`)

No `__root.tsx`, um componente observa `motivoEncerramento` (`useSessao()`) e, quando ele aparece: `queryClient.clear()` (o próximo usuário da aba não vê dados do anterior), aviso conforme o motivo (`expirada` → "Sua sessão expirou", `inatividade` → "encerrada por inatividade"), `sessao.limparMotivo()` e, fora das rotas públicas, navega para `/login` com `redirecionar` (exceto quando o motivo é `saiu`).

## Logout por inatividade

Painel administrativo esquecido aberto é sessão sequestrável por quem senta na frente do computador. O refresh token vale dias, então sem isso a sessão nunca cai sozinha. Padrão: **30 minutos** sem interação (`VITE_INATIVIDADE_MINUTOS`, opcional, no `ambiente.ts` com `z.coerce.number().int().min(1).default(30)`), com **aviso 2 minutos antes** (ou metade do limite, se for curto).

`src/autenticacao/inatividade.ts`:

```ts
// A última interação fica no localStorage, compartilhada entre as abas: quem usa o painel numa aba mantém as
// outras abertas, e a sessão expira para todas ao mesmo tempo.
const CHAVE = `${marca.chaveArmazenamento}:ultima-atividade`;

export const avisoMs = () => Math.min(2 * 60_000, ambiente.inatividadeMs / 2);
export const registrarAtividade = (agora = Date.now()) => localStorage.setItem(CHAVE, String(agora));
export function lerUltimaAtividade(): number | null {
  const valor = Number(localStorage.getItem(CHAVE));
  return Number.isFinite(valor) && valor > 0 ? valor : null;
}

export function situacaoInatividade(ultima: number, agora: number, limiteMs = ambiente.inatividadeMs, antecedencia = avisoMs()) {
  const restanteMs = Math.max(0, limiteMs - (agora - ultima));
  const estado = restanteMs === 0 ? "expirado" : restanteMs <= antecedencia ? "aviso" : "ativo";
  return { estado, restanteMs } as const;
}

// F5 ou navegador reaberto: antes de renovar pelo refresh token, confere a inatividade.
// Sem isso, reabrir a aba no dia seguinte entraria direto, e o logout por inatividade seria só cosmético.
export async function retomarSessao() {
  if (sessao.estaAutenticado() || !sessao.temRefreshToken()) return;
  const ultima = lerUltimaAtividade();
  if (ultima !== null && situacaoInatividade(ultima, Date.now()).estado === "expirado") {
    sessao.encerrar("inatividade");
    return;
  }
  await renovarSessao().catch(() => undefined);
}
```

`src/componentes/layout/AvisoInatividade.tsx`, montado no `Shell` (só nas rotas autenticadas):

- **O que conta como presença:** `pointerdown`, `keydown`, `wheel`, `touchstart` e `scroll`, ouvidos na `window` com `{ passive: true, capture: true }` (o `scroll` não sobe por bolha). **Não** conta `mousemove`: um mouse esbarrado manteria aberta a sessão de um computador abandonado. **Não** contam requisições (refetch, `refetchInterval` dos jobs, renovação do token): por isso a marca não é gravada no `definirTokens`, e sim no login (`registrarAtividade()` **antes** do `definirTokens`, para uma marca velha de outro login não expirar a sessão nova) e nas interações.
- Grava no `localStorage` no máximo a cada 5 s (escrita síncrona a cada tecla pesa).
- Confere a cada 1 s com `setInterval` **e** no `visibilitychange`: o navegador atrasa timers de aba em segundo plano e o computador pode ter dormido. Comparar com `Date.now()`, nunca contar ticks.
- No estado `aviso`, abre um `AlertDialog` ("Você ainda está aí?", contagem `m:ss`, botões "Sair agora" e "Continuar conectado"). Durante o aviso, **só o botão renova**: um clique ou tecla qualquer fecharia o aviso sem o usuário perceber. Atividade em outra aba (a chave mudou) fecha o aviso aqui também.
- No estado `expirado`: `sessao.encerrar("inatividade")`; o `ObservadorSessao` limpa o cache, avisa e vai para o login com `redirecionar`.
- A API não tem logout: encerrar é apagar os tokens deste navegador. O refresh token é removido do `localStorage`, e o evento `storage` derruba as outras abas.

## Validações espelhadas da API

`src/dominio/validacoes.ts`. Mesmas regras dos validators da API, para o usuário ver o erro antes de enviar. A API continua sendo a palavra final.

```ts
import { z } from "zod";

const apenasDigitos = (texto: string) => texto.replace(/\D/g, "");

// SenhaValidator.SenhaForte: 8+ caracteres, maiúscula, minúscula, dígito e símbolo.
export const senhaForte = z
  .string()
  .min(8, "A senha deve ter pelo menos 8 caracteres.")
  .regex(/\p{Lu}/u, "Inclua uma letra maiúscula.")
  .regex(/\p{Ll}/u, "Inclua uma letra minúscula.")
  .regex(/\d/, "Inclua um número.")
  .regex(/[^\p{L}\p{N}]/u, "Inclua um símbolo.");

// Telefone(): vazio ou 10/11 dígitos.
export const telefone = z
  .string()
  .refine((valor) => !valor.trim() || [10, 11].includes(apenasDigitos(valor).length), "Telefone com DDD (10 ou 11 dígitos).");

export function cpfValido(cpf: string) {
  const d = apenasDigitos(cpf);
  if (d.length !== 11 || /^(\d)\1+$/.test(d)) return false;
  const digito = (n: number) => {
    const soma = [...d.slice(0, n)].reduce((total, c, i) => total + Number(c) * (n + 1 - i), 0);
    const resto = (soma * 10) % 11;
    return resto === 10 ? 0 : resto;
  };
  return digito(9) === Number(d[9]) && digito(10) === Number(d[10]);
}
export const cpf = z.string().refine(cpfValido, "CPF inválido.");
```

Antes de gerar, abra `Application/Validators` e `Application/Extension/FluentValidationExtension.cs` da API e confira se as regras ainda são essas. Se mudaram, siga a API.

## Checklist de autenticação

- [ ] Access token só em memória; refresh token só no `localStorage`, com chave prefixada.
- [ ] Renovação com promessa única e `navigator.locks`; refresh token lido dentro do lock.
- [ ] 401 sem `tokenEstaExpirado` encerra a sessão sem renovar; 429/5xx na renovação não encerram.
- [ ] `queryClient.clear()` ao entrar e ao sair.
- [ ] `redirecionar` validado contra open redirect.
- [ ] Token de ativação/nova senha lido do fragmento, removido da URL, enviado só no corpo.
- [ ] Logout por inatividade: marca compartilhada entre abas, aviso antes, só interação conta, conferida também no `retomarSessao()` do F5.
- [ ] CSP no `<meta>` do build e nos cabeçalhos do servidor (com `frame-ancestors 'none'`).
- [ ] "Esqueci minha senha" responde sempre a mesma coisa.
- [ ] Troca de senha grava os tokens novos.
- [ ] `permissoes.ts` idêntico ao `NomesPermissoes` da API.

---
name: wordpress-post
description: Lista, busca, lê e edita posts de um site WordPress via API REST (/wp-json/wp/v2/posts) — título, conteúdo, resumo, slug, status, data, categorias e tags — e consulta o histórico de revisões. O post é resolvido por ID, URL, slug ou título. NÃO cria posts novos nem exclui (nem manda para a lixeira) posts existentes. Requer WORDPRESS_URL, WORDPRESS_USER e WORDPRESS_APP_PASSWORD (Application Password do WordPress).
---

## Como usar

```
/wordpress-post listar
/wordpress-post listar status:"draft" categoria:"Notícias"
/wordpress-post buscar "reforma tributária"
/wordpress-post ler <ID | URL do post | slug | título aproximado>
/wordpress-post editar <post> <instrução do que mudar>
/wordpress-post editar <post> arquivo:"conteudo.html"
/wordpress-post revisoes <post>
/wordpress-post revisoes <post> <id da revisão>
```

## Referências

- [Configuração das credenciais](references/credentials-setup.md) — Application Password, variáveis de ambiente, papéis e validação
- [Regras dos posts](references/post-rules.md) — operações proibidas, blocos do Gutenberg, encoding, concorrência, status
- [Referência da API REST](references/api-reference.md) — endpoints, campos, paginação e códigos de erro

## ⛔ Operações proibidas

Esta skill **só lê e edita posts que já existem**. Em nenhuma hipótese, nem a pedido do usuário:

- **Criar post** — nunca `POST ${API}/posts` sem ID na URL, nem duplicar/clonar um post.
- **Excluir post** — nunca `DELETE` em `${API}/posts/*` (com ou sem `force=true`), nem em `/posts/{id}/revisions/*` ou `/autosaves`.
- **Mandar para a lixeira** — nunca enviar `"status": "trash"`.
- **Criar categorias ou tags** — só é permitido associar termos que já existem.
- **Contornar a restrição** — não usar `mcp__wordpress__*`, `wp_rest_request`, `wp-cli`, `/wp-admin` via navegador ou qualquer outro caminho para fazer o que está acima.

Se o usuário pedir uma dessas ações, recuse sem chamar a API, explique que a skill é limitada a leitura e edição, e oriente a fazer pelo painel do WordPress (`<WORDPRESS_URL>/wp-admin`). Detalhes em [post-rules.md](references/post-rules.md).

## Variáveis de ambiente

| Variável                 | Obrigatória | Descrição                                                                 |
|--------------------------|-------------|---------------------------------------------------------------------------|
| `WORDPRESS_URL`          | sim         | URL do site, sem barra final e sem `/wp-json` (ex.: `https://meusite.com.br`) |
| `WORDPRESS_USER`         | sim         | Nome de usuário (login) do WordPress dono da Application Password         |
| `WORDPRESS_APP_PASSWORD` | sim         | Application Password gerada no perfil do usuário                          |

Valide no início de cada fluxo:

```bash
WORDPRESS_URL="${WORDPRESS_URL:?Variável WORDPRESS_URL não encontrada — veja references/credentials-setup.md}"
WORDPRESS_USER="${WORDPRESS_USER:?Variável WORDPRESS_USER não encontrada — veja references/credentials-setup.md}"
WORDPRESS_APP_PASSWORD="${WORDPRESS_APP_PASSWORD:?Variável WORDPRESS_APP_PASSWORD não encontrada — veja references/credentials-setup.md}"
API="${WORDPRESS_URL%/}/wp-json/wp/v2"
```

Toda chamada é autenticada por Basic Auth com `-u "${WORDPRESS_USER}:${WORDPRESS_APP_PASSWORD}"`. **Nunca imprima o valor de `WORDPRESS_APP_PASSWORD`**, nunca o coloque na URL nem em arquivo — deixe sempre o shell expandir a variável dentro do `curl`.

Nos exemplos abaixo, `AUTH` representa `-u "${WORDPRESS_USER}:${WORDPRESS_APP_PASSWORD}"`; escreva a forma completa em cada comando (variáveis de shell não persistem entre chamadas).

## Instruções de execução

Ao ser invocada, verifique `$ARGUMENTS` na ordem abaixo (a primeira regra que casar vence):

1. Pede para **criar, duplicar, apagar, excluir, deletar ou mandar para a lixeira** um post → **recusa** (seção "Operações proibidas"). Não chame a API.
2. Começa com `listar` ou `buscar` → **fluxo de listagem**.
3. Começa com `ler`, ou é só uma URL do site / um ID → **fluxo de leitura**.
4. Começa com `editar`, `atualizar`, `alterar`, `corrigir`, `publicar` ou `despublicar` → **fluxo de edição**.
5. Começa com `revisoes` (ou `revisões`, `historico`) → **fluxo de revisões**.
6. Nenhum verbo reconhecido → pergunte com `AskUserQuestion` o que fazer, listando as opções mais prováveis.

---

## Passo comum A — Resolver o post → `POST_ID`

Aceite estas formas:

- **ID numérico** (`123`) → use direto.
- **URL** do site:
  - contém `?p=<id>` ou `post=<id>` (ex.: link do `wp-admin/post.php?post=123&action=edit`) → o ID é esse número;
  - caso contrário, o **slug** é o último segmento não vazio do caminho (`https://site/2026/11/meu-post/` → `meu-post`).
- **Slug** (texto sem espaços, com hífens) → busque por slug.
- **Título aproximado** → busque por termo.

Busca por slug:

```bash
curl -s -G "${API}/posts" AUTH \
  --data-urlencode "slug=<slug>" \
  --data-urlencode "status=publish,future,draft,pending,private" \
  --data-urlencode "_fields=id,slug,status,link,modified,title" \
  -o "<scratchpad>/wp-find.json" -w "%{http_code}\n"
```

Busca por título/termo — grave o termo com a tool `Write` em `<scratchpad>/wp-search.txt` (UTF-8, sem quebra de linha no fim) e envie por arquivo, para não corromper acentos no Git Bash:

```bash
curl -s -G "${API}/posts" AUTH \
  --data-urlencode "search@<scratchpad>/wp-search.txt" \
  --data-urlencode "status=publish,future,draft,pending,private" \
  --data-urlencode "per_page=20" \
  --data-urlencode "_fields=id,slug,status,link,modified,title" \
  -o "<scratchpad>/wp-find.json" -w "%{http_code}\n"
```

Leia o resultado com a tool `Read`. Zero resultados → informe e encerre (não ofereça criar). Um resultado → é o post. Mais de um → `AskUserQuestion` com até 4 opções (`#ID — título (status)`); se houver mais, avise e peça um termo mais específico.

Guarde `POST_ID` e confira que é **numérico e não vazio** — ele vai na URL de toda escrita.

## Passo comum B — Resolver categorias e tags por nome

Para filtros ou edição, converta nomes em IDs:

```bash
curl -s -G "${API}/categories" AUTH \
  --data-urlencode "search@<scratchpad>/wp-term.txt" \
  --data-urlencode "per_page=100" \
  --data-urlencode "_fields=id,name,slug,parent" \
  -o "<scratchpad>/wp-terms.json"
```

(Troque `categories` por `tags` para tags.) Case por `name` ou `slug`, case-insensitive. Mais de um → `AskUserQuestion`. **Nenhum → informe que o termo não existe e não o crie**; ofereça escolher um existente.

Para exibir nomes a partir de IDs: `GET ${API}/categories?include=1,5,9&_fields=id,name`.

---

## Fluxo de listagem

### Passo 1 — Extrair filtros

De `$ARGUMENTS`: termo de busca (texto após `buscar`), `status:"..."` (`publish`, `draft`, `pending`, `private`, `future`; padrão: todos esses), `categoria:"..."`, `tag:"..."`, `autor:"..."`, `pagina:N` (padrão 1). Resolva categoria/tag pelo Passo comum B e autor por `GET ${API}/users?search=...&_fields=id,name`.

### Passo 2 — Consultar

```bash
curl -s -G "${API}/posts" AUTH \
  --data-urlencode "status=publish,future,draft,pending,private" \
  --data-urlencode "per_page=20" \
  --data-urlencode "page=1" \
  --data-urlencode "orderby=modified" \
  --data-urlencode "order=desc" \
  --data-urlencode "_fields=id,date,modified,status,slug,link,title,categories" \
  -D "<scratchpad>/wp-headers.txt" \
  -o "<scratchpad>/wp-posts.json" -w "%{http_code}\n"
```

Acrescente `search@arquivo`, `categories=<ids>`, `tags=<ids>` ou `author=<id>` conforme os filtros. Leia `X-WP-Total` e `X-WP-TotalPages` em `wp-headers.txt` e o corpo com `Read`.

### Passo 3 — Exibir

```
Posts de <WORDPRESS_URL> — <X-WP-Total> no total (página <N> de <X-WP-TotalPages>)

  ID    Status    Modificado         Título
  123   publish   2026-11-20 14:32   Título do post
  118   draft     2026-11-18 09:10   Outro post
```

Use `title.rendered` (decodifique entidades HTML como `&#8211;`). Se houver mais páginas, ofereça a próxima. `page` além do total devolve `400 rest_post_invalid_page_number` — trate como "não há mais resultados".

---

## Fluxo de leitura

### Passo 1 — Resolver o post

Passo comum A.

### Passo 2 — Buscar com `context=edit`

```bash
curl -s -G "${API}/posts/${POST_ID}" AUTH \
  --data-urlencode "context=edit" \
  -o "<scratchpad>/wp-post.json" -w "%{http_code}\n"
```

`context=edit` devolve `title.raw`, `content.raw` e `excerpt.raw` — o texto original salvo no editor, com os comentários de bloco do Gutenberg. É **essa** versão que deve ser usada como base para qualquer edição (o `rendered` é HTML processado e não pode ser enviado de volta).

### Passo 3 — Exibir

```
Post:        #<id> — <title.raw>
Status:      <status>
Slug:        <slug>
Link:        <link>
Publicação:  <date>      Modificado: <modified>
Autor:       <nome do autor>
Categorias:  <nomes>     Tags: <nomes>
Resumo:      <excerpt.raw>

<content.raw>
```

Os campos de texto vêm como strings JSON escapadas (`\n`, `\"`, `\/`, `ç`) — converta ao exibir. Se o conteúdo for longo, mostre as primeiras ~80 linhas e ofereça **exportar**: gravar o `content.raw` completo com a tool `Write` em `post-<id>.html` (ou `destino:"..."`) no diretório de trabalho, confirmando sobrescrita com `AskUserQuestion` se o arquivo existir.

---

## Fluxo de edição

Altera campos de um post **existente**. Campos permitidos: `title`, `content`, `excerpt`, `slug`, `status` (`draft`, `pending`, `publish`, `private`, `future`), `date`, `categories`, `tags`, `sticky`, `comment_status`. Qualquer outro campo — e `status: "trash"` — é recusado.

### Passo 1 — Resolver e ler o estado atual

Passo comum A, depois o fluxo de leitura (Passo 2). Guarde o `modified_gmt` lido como `MODIFIED_BASE`.

### Passo 2 — Montar o novo conteúdo

- **Instrução pontual** ("corrija o segundo parágrafo", "acrescente uma seção X") → parta do `content.raw` atual, aplique só a mudança e produza o conteúdo **completo**. Preserve integralmente os comentários de bloco `<!-- wp:... -->` / `<!-- /wp:... -->` e seus atributos JSON; ao inserir conteúdo novo num post de blocos, envolva-o nos blocos correspondentes (ver [post-rules.md](references/post-rules.md)).
- **`arquivo:"..."`** → use o arquivo como `content` (confira se está em UTF-8).
- **Status, slug, data, categorias, tags** → resolva termos pelo Passo comum B (IDs, sem criar termos). `categories`/`tags` substituem a lista inteira: para "acrescentar uma tag", envie a lista atual + a nova.

### Passo 3 — Gravar o payload

Grave com a tool `Write` (UTF-8) `<scratchpad>/wp-post-update.json` contendo **somente os campos que mudam**:

```json
{
  "title": "Novo título",
  "content": "<!-- wp:paragraph -->\n<p>Texto com acentuação.</p>\n<!-- /wp:paragraph -->"
}
```

Antes de seguir, confira o arquivo: não pode conter `"status": "trash"`, nem campos fora da lista permitida.

### Passo 4 — Confirmar

Exiba `#ID — título`, o link e um resumo do que muda (diff resumido do conteúdo: parágrafos/seções adicionados, removidos e alterados; valores antigo → novo dos demais campos). Destaque:

- `status` mudando para `publish` ou `future` → o post **ficará público** (ou será agendado);
- `status` saindo de `publish` → o post **sai do ar**;
- `slug` alterado → a URL muda e links externos podem quebrar.

Confirme com `AskUserQuestion`: **Salvar alterações** ou **Cancelar**.

### Passo 5 — Checar concorrência

Logo antes de enviar, releia só o carimbo:

```bash
curl -s -G "${API}/posts/${POST_ID}" AUTH \
  --data-urlencode "context=edit" \
  --data-urlencode "_fields=id,modified_gmt" \
  -o "<scratchpad>/wp-post-check.json"
```

Se `modified_gmt` for diferente de `MODIFIED_BASE`, alguém editou o post nesse meio-tempo: avise, **não envie**, e ofereça recarregar e refazer a alteração sobre a versão nova.

### Passo 6 — Enviar

Confirme que `POST_ID` é numérico e não vazio (sem ele a URL viraria `/posts`, que **cria** post). Então:

```bash
[[ "${POST_ID}" =~ ^[0-9]+$ ]] || { echo "POST_ID inválido — abortando"; exit 1; }
curl -s -X POST "${API}/posts/${POST_ID}" AUTH \
  -H "Content-Type: application/json; charset=utf-8" \
  --data-binary "@<scratchpad>/wp-post-update.json" \
  -o "<scratchpad>/wp-post-result.json" -w "%{http_code}\n"
```

### Passo 7 — Reportar

Sucesso (`200`): confira que o `id` devolvido é o mesmo `POST_ID`, e exiba os campos alterados, o novo `modified`, o `status` e o `link`. Lembre que o WordPress guarda uma revisão a cada salvamento — o estado anterior pode ser consultado em `revisoes`. Erro: exiba `code` e `message` do corpo e consulte a tabela em [api-reference.md](references/api-reference.md).

---

## Fluxo de revisões

Somente leitura.

### Listar

```bash
curl -s -G "${API}/posts/${POST_ID}/revisions" AUTH \
  --data-urlencode "per_page=20" \
  --data-urlencode "_fields=id,date,modified,author,title" \
  -o "<scratchpad>/wp-revisions.json" -w "%{http_code}\n"
```

Exiba ID da revisão, data, autor e título, da mais recente para a mais antiga.

### Ler uma revisão

```bash
curl -s -G "${API}/posts/${POST_ID}/revisions/<REV_ID>" AUTH \
  --data-urlencode "context=edit" \
  -o "<scratchpad>/wp-revision.json" -w "%{http_code}\n"
```

Mostre o conteúdo e, se o usuário quiser, um diff resumido contra a versão atual.

### Restaurar

Restaurar é uma **edição**: use o `title.raw`/`content.raw`/`excerpt.raw` da revisão como novo conteúdo e siga o fluxo de edição a partir do Passo 3 (com confirmação). Nunca apague revisões.

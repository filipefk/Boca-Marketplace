# Referência da API REST de posts do WordPress

Documentação oficial: https://developer.wordpress.org/rest-api/reference/posts/ (revisões: https://developer.wordpress.org/rest-api/reference/post-revisions/)

- Base: `${WORDPRESS_URL}/wp-json/wp/v2`
- Autenticação: Basic Auth com Application Password (`-u "${WORDPRESS_USER}:${WORDPRESS_APP_PASSWORD}"`)
- Nenhum segredo vai em query string.

## Endpoints usados pela skill

| Operação | Método e caminho | Parâmetros relevantes |
|---|---|---|
| Listar/buscar posts | `GET /posts` | `search`, `slug`, `status`, `categories`, `tags`, `author`, `per_page` (máx. 100), `page`, `orderby`, `order`, `_fields`, `context` |
| Ler um post | `GET /posts/{id}` | `context=edit`, `_fields` |
| **Editar** um post | `POST /posts/{id}` (ou `PUT`/`PATCH`) | corpo JSON só com os campos que mudam |
| Listar revisões | `GET /posts/{id}/revisions` | `per_page`, `page`, `_fields` |
| Ler uma revisão | `GET /posts/{id}/revisions/{rev}` | `context=edit` |
| Categorias | `GET /categories` | `search`, `include`, `per_page`, `_fields` |
| Tags | `GET /tags` | `search`, `include`, `per_page`, `_fields` |
| Usuários | `GET /users`, `GET /users/me` | `search`, `include`, `context=edit` |

## Endpoints proibidos nesta skill

| Método e caminho | Efeito |
|---|---|
| `POST /posts` (sem `{id}`) | **Cria** um post |
| `DELETE /posts/{id}` | Manda para a lixeira (`force=true` exclui definitivamente) |
| `POST /posts/{id}` com `"status": "trash"` | Manda para a lixeira |
| `DELETE /posts/{id}/revisions/{rev}` | Exclui revisão |
| `POST /posts/{id}/autosaves` | Cria autosave |
| `POST /categories`, `POST /tags` | Cria termos |

Atenção à semelhança: `POST /posts/123` **edita**, `POST /posts` **cria**. Por isso a skill valida que `POST_ID` é numérico e não vazio antes de qualquer escrita.

## `context=edit` × `view`

| Campo | `view` (padrão) | `edit` |
|---|---|---|
| `title` | `{ "rendered": "..." }` | `{ "raw": "...", "rendered": "..." }` |
| `content` | `{ "rendered": "...", "protected": false }` | `{ "raw": "...", "rendered": "...", "block_version": 1, "protected": false }` |
| `excerpt` | `{ "rendered": "..." }` | `{ "raw": "...", "rendered": "..." }` |
| `modified_gmt`, `password`, `permalink_template` | parcial | sim |

`context=edit` exige permissão de edição no post (`403 rest_forbidden_context` sem ela). **Edite sempre a partir do `raw`**: o `rendered` passou por filtros (shortcodes expandidos, `wpautop`, blocos dinâmicos renderizados) e reenviá-lo destrói a estrutura do post.

Na escrita, os campos de texto podem ir como string simples (`"title": "Novo título"`) — o WordPress grava como `raw`.

## Campos editáveis

| Campo | Tipo | Observações |
|---|---|---|
| `title` | string | |
| `content` | string | Conteúdo completo; substitui o atual (não há patch parcial) |
| `excerpt` | string | Vazio = WordPress gera o resumo automaticamente |
| `slug` | string | Muda a URL do post |
| `status` | `publish`, `future`, `draft`, `pending`, `private` | `trash` proibido nesta skill |
| `date` / `date_gmt` | ISO 8601 (`2026-12-01T09:00:00`) | Data futura + `status: future` agenda |
| `categories` | array de IDs | Substitui a lista inteira |
| `tags` | array de IDs | Substitui a lista inteira |
| `sticky` | boolean | Fixa o post no topo |
| `comment_status` | `open`, `closed` | |

## Status e o parâmetro `status` na listagem

Sem `status`, `GET /posts` devolve só `publish`. Para incluir rascunhos e outros, passe a lista separada por vírgula (`status=publish,future,draft,pending,private`) — exige autenticação com permissão de edição. `status=any` também funciona, mas inclui `trash`; a skill não lista nem mexe em posts da lixeira.

## Paginação

Cabeçalhos da resposta (salve com `-D arquivo`):

- `X-WP-Total` — total de posts que casam com o filtro;
- `X-WP-TotalPages` — total de páginas para o `per_page` usado.

`per_page` máximo é 100. Página além do total → `400 rest_post_invalid_page_number`.

## `_fields`

Restringe os campos devolvidos (`_fields=id,title,status,link`). Use em listagens: o `content` completo de 20 posts gera respostas grandes. Subcampos com ponto funcionam (`_fields=id,title.raw`) em WordPress ≥ 5.3.

## Códigos de erro comuns

O corpo do erro é `{"code": "...", "message": "...", "data": {"status": N}}`. Use `-w "%{http_code}"` no `curl`.

| HTTP | `code` | Causa provável |
|---|---|---|
| `400` | `rest_invalid_param` | Campo com valor inválido (`status` desconhecido, data mal formatada, ID de categoria inexistente) |
| `400` | `rest_post_invalid_page_number` | `page` além do total |
| `401` | `rest_not_logged_in` | Header `Authorization` não chegou ao WordPress — ver [credentials-setup.md](credentials-setup.md) |
| `401` | `incorrect_password`, `invalid_username` | Credenciais erradas ou senha de aplicativo revogada |
| `403` | `rest_cannot_edit` | Usuário sem permissão para editar este post (ex.: Autor editando post de outro) |
| `403` | `rest_cannot_publish` | Usuário sem permissão para publicar (`status: publish`) |
| `403` | `rest_forbidden_context` | `context=edit` sem permissão de edição |
| `404` | `rest_post_invalid_id` | ID inexistente (ou post na lixeira) |
| `404` | `rest_no_route` | Caminho errado, ou API REST desabilitada por plugin |

**Corpo em HTML em vez de JSON** — a requisição não chegou à API: permalinks configurados como "Simples" (use `${WORDPRESS_URL}/?rest_route=/wp/v2/posts` no lugar de `/wp-json/wp/v2/posts`), página de bloqueio de WAF/CDN (Cloudflare, Sucuri) ou plugin de segurança.

## Ferramentas disponíveis no ambiente

Não há `jq` nem `python` no PATH desta máquina. Redirecione as respostas do `curl` para arquivos no scratchpad da sessão (`-o`, `-D`) e leia com a tool `Read`. Para enviar texto com acentos, grave o JSON ou o termo de busca com a tool `Write` e envie por arquivo (`--data-binary @arquivo`, `--data-urlencode "campo@arquivo"`) — nunca inline na linha de comando, onde o Git Bash corrompe caracteres acentuados.

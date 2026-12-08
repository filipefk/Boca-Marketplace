# Regras para ler e editar posts

## 1. O que a skill nunca faz

| Pedido do usuário | Resposta |
|---|---|
| "Crie um post sobre X" / "duplique este post" | Recusar. Oferecer, no lugar, redigir o texto para o usuário colar num post novo pelo `wp-admin`, ou editar um rascunho já existente |
| "Apague / exclua / mande para a lixeira o post X" | Recusar. Oferecer despublicar (mudar `status` para `draft` ou `private`), que tira o post do ar sem excluí-lo |
| "Restaure o post da lixeira" | Recusar — exige mexer em post com `status: trash` |
| "Crie a categoria/tag X" | Recusar. Oferecer associar uma categoria/tag existente |
| "Apague a revisão X" | Recusar |

A recusa acontece **antes** de qualquer chamada à API. Não procure caminhos alternativos (outras tools, MCP, navegador, `wp-cli`) para cumprir esses pedidos.

Despublicar e mudar o status para `private`/`draft` **são edições permitidas**, sempre com confirmação.

## 2. Leitura antes de escrita

- Toda edição começa lendo o post com `context=edit`.
- O `content` enviado **substitui o conteúdo inteiro**. Para mudanças pontuais, aplique a alteração sobre o `content.raw` atual e envie o texto completo — enviar só o trecho novo apagaria o resto do post.
- Envie **só os campos que mudam**. Não reenvie `title`, `excerpt`, `categories` etc. se não foram alterados.

## 3. Editor de blocos (Gutenberg)

Um post criado no editor de blocos tem `content.raw` assim:

```html
<!-- wp:heading {"level":2} -->
<h2 class="wp-block-heading">Seção</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Parágrafo.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":42,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="..." alt="" class="wp-image-42"/></figure>
<!-- /wp:image -->
```

Regras:

- **Preserve todos os comentários de bloco** (`<!-- wp:nome {atributos} -->` … `<!-- /wp:nome -->`) e seus atributos JSON exatamente como estão.
- O HTML dentro do bloco precisa continuar coerente com os atributos (ex.: `level: 2` ↔ `<h2>`; `class="wp-block-heading"`). Se não bater, o editor mostra "Este bloco contém conteúdo inesperado ou inválido".
- Conteúdo novo vai em blocos novos do tipo certo. Os mais comuns:
  - parágrafo: `<!-- wp:paragraph --><p>…</p><!-- /wp:paragraph -->`
  - título: `<!-- wp:heading {"level":3} --><h3 class="wp-block-heading">…</h3><!-- /wp:heading -->` (`level` 2 é o padrão e pode ser omitido)
  - lista: `<!-- wp:list --><ul class="wp-block-list"><!-- wp:list-item --><li>…</li><!-- /wp:list-item --></ul><!-- /wp:list -->`
  - citação: `<!-- wp:quote --><blockquote class="wp-block-quote"><!-- wp:paragraph --><p>…</p><!-- /wp:paragraph --></blockquote><!-- /wp:quote -->`
- Blocos dinâmicos ou autocontidos (`<!-- wp:latest-posts {...} /-->`, blocos reutilizáveis `<!-- wp:block {"ref":12} /-->`, blocos de plugins) não têm HTML interno: mantenha-os como estão.
- Não mexa em blocos que o usuário não pediu para alterar.

**Editor Clássico** — se o `content.raw` não tem comentários `<!-- wp:`, é HTML/texto puro, com parágrafos separados por linha em branco (o `wpautop` gera os `<p>` na renderização). Mantenha esse estilo; não converta para blocos sem pedido.

**Page builders** (Elementor, Divi, WPBakery) — o conteúdo real costuma ficar em metadados ou em shortcodes (`[vc_row]…`). Avise o usuário de que editar o `content` pode não ter efeito visível ou quebrar o layout, e confirme antes de prosseguir.

## 4. Encoding

- O JSON de atualização é gravado com a tool `Write` (UTF-8) e enviado com `--data-binary "@arquivo"` e `Content-Type: application/json; charset=utf-8`.
- Termos de busca e nomes de categoria/tag vão por arquivo (`--data-urlencode "search@arquivo"`).
- Nunca passe texto acentuado inline na linha de comando do Git Bash (`-d '{"title":"Atenção"}'`): os bytes são corrompidos antes de chegar ao `curl` no Windows.
- Arquivo local informado em `arquivo:"..."` precisa estar em UTF-8; se estiver em ISO-8859-1/Windows-1252, converta antes de usar.
- As respostas trazem `\uXXXX` e entidades HTML (`&#8211;`, `&amp;`) — decodifique ao exibir, mas nunca grave o `rendered` de volta.

## 5. Concorrência

A API não tem trava de edição (o "fulano está editando" do `wp-admin` não se aplica à REST). Por isso:

1. Guarde o `modified_gmt` lido no início.
2. Logo antes do envio, releia `modified_gmt`.
3. Se mudou, **não envie**: avise e ofereça refazer a alteração sobre a versão nova.

## 6. Status, data e slug

| Mudança | Cuidado na confirmação |
|---|---|
| `draft`/`pending` → `publish` | O post fica público imediatamente; e-mails/feeds/integrações podem disparar |
| `publish` → `draft`/`private`/`pending` | O post sai do ar; links passam a dar 404 para visitantes |
| `future` | Exige `date` no futuro; sem ela o WordPress publica na hora |
| `date` em post publicado | Muda a ordem no blog e, em permalinks com data, a URL |
| `slug` | A URL muda; o WordPress costuma redirecionar o slug antigo, mas links externos ficam obsoletos |
| `private` | Só usuários logados com permissão veem |

Posts protegidos por senha (`content.protected: true`) podem ser editados normalmente; não exiba nem altere o campo `password` sem pedido explícito.

## 7. Depois de salvar

- Confira que o `id` da resposta é o mesmo `POST_ID` (garante que nada foi criado).
- Toda atualização gera uma revisão (salvo se o site desativou `WP_POST_REVISIONS`); informe isso como forma de desfazer.
- Plugins de cache (WP Rocket, W3 Total Cache, LiteSpeed, Cloudflare) podem continuar servindo a versão antiga por alguns minutos — avise se o usuário disser que "não mudou".

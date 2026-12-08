# Configuração de acesso ao WordPress

A skill fala com a **API REST do WordPress** (`/wp-json/wp/v2`) usando uma **Application Password** enviada por Basic Auth. Não usa OAuth, cookies, plugin de JWT nem a senha normal de login.

As variáveis têm os mesmos nomes usados pelo servidor `wordpress-mcp` (`WORDPRESS_URL`, `WORDPRESS_USER`, `WORDPRESS_APP_PASSWORD`) — se ele já está configurado nesta máquina, a skill funciona sem configuração adicional.

## 1. Gerar a Application Password

Application Passwords fazem parte do núcleo do WordPress desde a versão 5.6.

1. Entre no painel do site (`<site>/wp-admin`) com o usuário que vai editar os posts.
2. Abra **Usuários → Perfil** (ou **Usuários → Todos os usuários → Editar**).
3. Role até **Senhas de aplicativo** (*Application Passwords*).
4. Em **Nome da nova senha de aplicativo**, informe algo como `claude-code` e clique em **Adicionar nova senha de aplicativo**.
5. Copie a senha exibida (formato `abcd EFGH 1234 ijkl MNOP 5678`) — ela só aparece uma vez. Os espaços podem ser mantidos ou removidos; o WordPress aceita as duas formas.

Se a seção **Senhas de aplicativo** não aparecer:

- o site não está em **HTTPS** (por padrão o WordPress só habilita o recurso com HTTPS, exceto em ambiente `local`);
- um plugin de segurança (Wordfence, iThemes/Solid Security, etc.) desabilitou o recurso ou a API REST;
- o filtro `wp_is_application_passwords_available` foi desligado no tema/plugin.

### Papel do usuário

A senha herda as permissões do usuário:

| Papel | O que a skill consegue fazer |
|---|---|
| **Editor** (recomendado) | Ler e editar qualquer post, inclusive publicados de outros autores |
| **Autor** | Ler e editar apenas os próprios posts, e publicá-los |
| **Colaborador** | Editar apenas os próprios rascunhos, sem publicar |
| **Administrador** | Tudo — evite, use o menor papel suficiente |

Não existe permissão nativa "editar sem excluir": qualquer papel que edita um post também pode excluí-lo. A proibição de criar e excluir é garantida **pela skill**, não pelo WordPress. Se precisar de garantia no servidor, crie um papel customizado (ex.: com o plugin *Members*) sem `delete_posts`, `delete_others_posts`, `delete_published_posts` e `publish_posts`.

## 2. Definir as variáveis de ambiente

No PowerShell, de forma persistente para o usuário:

```powershell
[Environment]::SetEnvironmentVariable('WORDPRESS_URL','https://meusite.com.br','User')
[Environment]::SetEnvironmentVariable('WORDPRESS_USER','meu-login','User')
[Environment]::SetEnvironmentVariable('WORDPRESS_APP_PASSWORD','<senha-de-aplicativo>','User')
```

Observações:

- `WORDPRESS_URL` é a raiz do site, **sem barra final** e **sem** `/wp-json` — a skill acrescenta o caminho. Se o WordPress estiver numa subpasta, inclua-a (`https://meusite.com.br/blog`).
- `WORDPRESS_USER` é o **login** (nome de usuário), não o nome de exibição. O e-mail também costuma funcionar.
- Depois de definir as variáveis, **reinicie o Claude Code** para que ele as enxergue.

## 3. Validar a configuração

API REST acessível:

```bash
curl -s -o /dev/null -w "%{http_code}\n" "${WORDPRESS_URL%/}/wp-json/"
```

- `200` — ok.
- `404` ou HTML no corpo — permalinks em "Simples" ou API bloqueada; teste `${WORDPRESS_URL%/}/?rest_route=/` (ver [api-reference.md](api-reference.md)).

Credenciais válidas:

```bash
curl -s -u "${WORDPRESS_USER}:${WORDPRESS_APP_PASSWORD}" \
  "${WORDPRESS_URL%/}/wp-json/wp/v2/users/me?context=edit&_fields=id,name,roles" \
  -w "\n%{http_code}\n"
```

- `200` com `roles` — autenticado; confira se o papel é suficiente.
- `401` `rest_not_logged_in` — o header `Authorization` não chegou ao WordPress (ver abaixo).
- `401` `incorrect_password` / `invalid_username` — senha ou usuário errados, ou senha revogada.
- `403` — plugin de segurança/WAF bloqueando a API REST.

### Servidor que descarta o header `Authorization`

Em hospedagens com Apache + PHP-CGI/FastCGI o header pode ser removido antes de chegar ao PHP, e o WordPress responde `rest_not_logged_in` mesmo com a senha correta. A correção (feita por quem administra o servidor) é acrescentar ao `.htaccess`, antes das regras do WordPress:

```apache
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

## Segurança

- Nunca cole a senha de aplicativo na conversa, em arquivo do projeto ou em URL.
- A skill só a usa via `-u "${WORDPRESS_USER}:${WORDPRESS_APP_PASSWORD}"`, expandida pelo shell.
- Use sempre HTTPS: Basic Auth sobre HTTP expõe a senha.
- Se a senha vazar, revogue-a na mesma tela (**Senhas de aplicativo → Revogar**) e gere outra. Revogar não afeta a senha de login do usuário.
- Editar um post publicado é **publicar**: a alteração fica visível imediatamente para os visitantes do site.

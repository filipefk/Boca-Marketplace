# Fluxos de conta

O que o `/dotnet-api nova` gera para Usuário, Sistema Cliente e Organização: endpoints, regras de cada use case e DTOs. O padrão dos use cases está em [application.md](application.md); a segurança dos tokens em [seguranca.md](seguranca.md#tokens-senhas-e-refresh-token).

## Endpoints

Todas as rotas em minúsculas. "Público" = só o token de aplicação (`x-app-token`). Login, refresh e pedidos de token usam `[EnableRateLimiting(PoliticasRateLimit.Autenticacao)]`.

| Método e rota | Acesso | Use case |
|---|---|---|
| `POST /login/usuario` | Público | `LoginUsuario` |
| `POST /login/sistema-cliente` | Público | `LoginSistemaCliente` |
| `POST /token/refresh-token` | Público | `RefreshToken` |
| `POST /token/nova-senha` | Público | `SolicitarNovaSenha` (sempre 200) |
| `POST /token/nova-senha/consultar` | Público | `ConsultarTokenNovaSenha` (body `{ Token }`) |
| `POST /token/ativacao/consultar` | Público | `ConsultarTokenAtivacao` (body `{ Token }`) |
| `PUT /token/ativacao` | `CadastroUsuarios` | `RenovarAtivacao` (body `{ IdUsuario }`) |
| `POST /usuario` | `CadastroUsuarios` | `CadastrarUsuario` |
| `GET /usuario` | Autenticado | `PegarUsuarioLogado` |
| `GET /usuario/{id}` | Autenticado (o próprio, ou `CadastroUsuarios`) | `PegarUsuarioPorId` |
| `GET /usuario/pesquisar` | `CadastroUsuarios` | `PesquisarUsuario` (OData) |
| `PUT /usuario/{id}` | Autenticado (o próprio, ou `CadastroUsuarios`) | `AlterarUsuario` |
| `PUT /usuario/{id}/permissoes` | `CadastroUsuarios` | `AlterarPermissoesUsuario` |
| `DELETE /usuario/{id}` | `CadastroUsuarios` | `ExcluirUsuario` (lógica) |
| `PUT /usuario/trocar-senha` | Autenticado | `TrocarSenha` |
| `PUT /usuario/ativar` | Público | `AtivarUsuario` (body `{ Token, Senha }`) |
| `PUT /usuario/nova-senha` | Público | `NovaSenha` (body `{ Token, Senha }`) |
| `POST /sistema-cliente` · `GET /sistema-cliente/{id}` · `GET /sistema-cliente/pesquisar` · `PUT /sistema-cliente/{id}` · `DELETE /sistema-cliente/{id}` | `CadastroSistemasCliente` | CRUD |
| `POST /sistema-cliente/{id}/nova-senha` | `CadastroSistemasCliente` | `GerarNovaSenhaSistemaCliente` (devolve a senha nova uma única vez) |
| `POST /organizacao` · `GET /organizacao/{id}` · `GET /organizacao/pesquisar` · `PUT /organizacao/{id}` · `DELETE /organizacao/{id}` | `CadastroOrganizacoes` | CRUD |
| `POST /organizacao/lote` | `[SistemaClienteAutenticado]` | `CadastrarOrganizacaoEmLote` |
| `GET /job` · `PUT /job/{id}/situacao` · `POST /job/{id}/executar` | `[UsuarioAdministrador]` | [jobs-mensageria-email.md](jobs-mensageria-email.md#jobcontroller) |

O perfil `Administrador` tem todas as permissões ([seguranca.md](seguranca.md#atributos-e-filtros)); as permissões existem para delegar partes da administração sem dar o perfil inteiro.

Rotas literais (`/usuario/pesquisar`, `/usuario/trocar-senha`) e com parâmetro (`/usuario/{id}`) convivem porque o roteamento prefere a literal; mesmo assim, use `{id}` sem restrição de tipo (o id chega como `string?`, ver [application.md](application.md#regras-do-use-case)).

## Login do usuário

```csharp
public sealed class LoginUsuarioUseCase(
    IUsuarioRepository usuarioRepository,
    IRefreshTokenRepository refreshTokenRepository,
    IEncriptadorSenha encriptadorSenha,
    IGeradorTokenUsuario geradorTokenUsuario,
    IGeradorRefreshToken geradorRefreshToken,
    IUnitOfWork unitOfWork) : ILoginUsuarioUseCase
{
    public async Task<ResponseLoginUsuario> Execute(RequestLoginUsuario request, CancellationToken cancellationToken)
    {
        var erros = new LoginUsuarioValidator().Validate(request).ToListErros();
        if (erros.Count > 0)
            throw new ErrorOnValidationException(erros);

        var usuario = await usuarioRepository.PegarUsuarioAptoPorEmail(request.Email!.Trim().ToLowerInvariant(), cancellationToken);

        if (usuario is null || string.IsNullOrEmpty(usuario.Senha))
        {
            encriptadorSenha.SimularVerificacao(request.Senha!);   // mesmo tempo de resposta de uma senha errada
            throw new InvalidLoginUsuarioException();
        }

        if (!encriptadorSenha.SenhaValida(request.Senha!, usuario.Senha))
            throw new InvalidLoginUsuarioException();

        var (valorRefreshToken, refreshToken) = geradorRefreshToken.Gerar(usuario.Id);
        await refreshTokenRepository.Adicionar(refreshToken, cancellationToken);
        await unitOfWork.CommitAsync(cancellationToken);

        return new ResponseLoginUsuario
        {
            Id = usuario.Id,
            Nome = usuario.Nome,
            Tokens = new ResponseTokens
            {
                AccessToken = geradorTokenUsuario.Gerar(usuario.Id),
                RefreshToken = valorRefreshToken
            }
        };
    }
}
```

- Usuário inexistente, inativo, suspenso ou com senha errada: **a mesma exceção e a mesma mensagem** (`EMAIL_OU_SENHA_INVALIDOS`). Mensagem diferente para "usuário suspenso" confirma que o e-mail tem conta.
- Cada login cria um refresh token novo **sem apagar os outros** (várias sessões).
- O validator só exige e-mail e senha não vazios; não valida a força da senha no login (a regra pode ter mudado depois que a senha foi criada).

## Login do sistema cliente

Mesmo desenho: `PegarSistemaClienteAtivoPorAppId`, `SimularVerificacao` quando não existe, `InvalidLoginSistemaClienteException` (`APP_ID_OU_SENHA_INVALIDOS`). Devolve **só o access token** (`ResponseTokenSistemaCliente`): sistema cliente guarda a própria senha e faz login de novo quando o token expira, então refresh token seria só mais um segredo para vazar.

## Refresh token

```csharp
public sealed class RefreshTokenUseCase(
    IRefreshTokenRepository refreshTokenRepository,
    IGeradorRefreshToken geradorRefreshToken,
    IGeradorTokenUsuario geradorTokenUsuario,
    IUnitOfWork unitOfWork) : IRefreshTokenUseCase
{
    public async Task<ResponseTokens> Execute(RequestRefreshToken request, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(request.RefreshToken))
            throw new ErrorOnValidationException([ResourceMessagesException.REFRESH_TOKEN_VAZIO]);

        var agoraUtc = DateTime.UtcNow;
        var atual = await refreshTokenRepository.PegarPorHash(geradorRefreshToken.CalcularHash(request.RefreshToken), cancellationToken)
            ?? throw new ExpiredSessionException();

        if (atual.RevogadoEmUtc is not null)
        {
            // Token já trocado apareceu de novo: alguém tem uma cópia. Derruba todas as sessões do usuário.
            // RevogarTodosDoUsuario usa ExecuteUpdate e vale mesmo com a exceção a seguir.
            await refreshTokenRepository.RevogarTodosDoUsuario(atual.IdUsuario, agoraUtc, cancellationToken);
            throw new ExpiredSessionException();
        }

        if (!atual.EstaAtivo(agoraUtc) || !atual.Usuario.EstaApto())
            throw new ExpiredSessionException();

        var (valor, novo) = geradorRefreshToken.Gerar(atual.IdUsuario);
        atual.RevogadoEmUtc = agoraUtc;
        atual.IdSubstituto = novo.Id;

        await refreshTokenRepository.Adicionar(novo, cancellationToken);
        await unitOfWork.CommitAsync(cancellationToken);

        return new ResponseTokens { AccessToken = geradorTokenUsuario.Gerar(atual.IdUsuario), RefreshToken = valor };
    }
}
```

- `PegarPorHash` carrega **com tracking** e com o `Usuario` (o use case altera o token e confere o status).
- `ExpiredSessionException` (401, `SESSAO_EXPIRADA`) e **não** `TokenEstaExpirado = true`: o front deve ir para o login, não tentar renovar de novo.
- **O front precisa serializar a renovação**: duas abas renovando com o mesmo refresh token ao mesmo tempo fazem a segunda parecer reuso e derrubam a sessão. No front, uma única promessa de renovação compartilhada por todas as requisições que receberam `TokenEstaExpirado`.

## Ativação e nova senha

### Ciclo da ativação

1. `CadastrarUsuario` grava o usuário **`Inativo` e sem senha** e um `TokenAtivacao` (`EmailEnviado = false`). Não envia e-mail.
2. O job `email-ativacao` ([jobs-mensageria-email.md](jobs-mensageria-email.md#outbox-de-e-mail)) pega os pendentes, envia e marca `EmailEnviado`/tentativa/erro.
3. O e-mail leva o link do front com o token **no fragmento**: `{Front.Url}/ativacao#token={valor}`. O fragmento (`#...`) não é enviado ao servidor, não aparece em log de proxy nem no cabeçalho `Referer`.
4. O front lê o fragmento e chama `POST /token/ativacao/consultar` `{ Token }` para mostrar o nome e o e-mail (`ResponseConsultaToken`).
5. O usuário define a senha: `PUT /usuario/ativar` `{ Token, Senha }`.

Por que o token vai **no corpo de um POST/PUT** e não em `GET /token/ativacao/{token}`: a URL fica no log de acesso do proxy, no histórico do navegador e em ferramentas de monitoramento; o corpo não.

```csharp
public async Task Execute(RequestAtivarUsuario request, CancellationToken cancellationToken)
{
    var erros = new AtivarUsuarioValidator().Validate(request).ToListErros();   // Token não vazio, SenhaForte
    if (erros.Count > 0)
        throw new ErrorOnValidationException(erros);

    var token = await tokenAtivacaoRepository.PegarPorValor(request.Token!, cancellationToken)
        ?? throw new NotFoundException(ResourceMessagesException.TOKEN_ATIVACAO_NAO_ENCONTRADO);

    if (!geradorTokenAtivacao.TokenValido(token))
        throw new ErrorOnValidationException([ResourceMessagesException.TOKEN_ATIVACAO_EXPIRADO]);

    if (token.Usuario.Status != StatusUsuario.Inativo)
        throw new NotFoundException(ResourceMessagesException.TOKEN_ATIVACAO_NAO_ENCONTRADO);

    token.Usuario.Senha = encriptadorSenha.Encriptar(request.Senha!);
    token.Usuario.Status = StatusUsuario.Ativo;
    await tokenAtivacaoRepository.RemoverDoUsuario(token.IdUsuario, cancellationToken);   // uso único
    await unitOfWork.CommitAsync(cancellationToken);
}
```

`RenovarAtivacao` (`PUT /token/ativacao`): só para usuário `Inativo` (`ATIVACAO_SOMENTE_USUARIOS_INATIVOS`) da organização de quem pede (admin: qualquer). Se já há token, troca o `Valor`, reinicia `BaseExpiracaoUtc` e zera `EmailEnviado`, `TentativasEnvioEmail` e `ErroEnvioEmail` — o job envia de novo. Sem token, cria um.

### Nova senha

- `POST /token/nova-senha` `{ Email }`: **sempre 200 com a mesma resposta**, exista o e-mail ou não. Se existe e está apto, remove o token anterior e grava um `TokenNovaSenha`; o job `email-nova-senha` envia. Responder 404 para e-mail inexistente transforma o endpoint num verificador de contas.
- `POST /token/nova-senha/consultar` `{ Token }`: 404 se não existe, 400 `TOKEN_NOVA_SENHA_EXPIRADO` se venceu.
- `PUT /usuario/nova-senha` `{ Token, Senha }`: valida, grava a senha nova, apaga o token e **revoga todos os refresh tokens** do usuário — quem pede nova senha geralmente suspeita de acesso indevido.

### Trocar senha (logado)

`PUT /usuario/trocar-senha` `{ SenhaAtual, NovaSenha }`: confere a atual (`SENHA_ATUAL_INCORRETA`), exige `SenhaForte` na nova, grava, revoga todos os refresh tokens e devolve um par novo (`ResponseTokens`) para a sessão atual continuar.

## Usuário

### Cadastrar

1. Validator: nome, e-mail, CPF (`Cpf()`), telefone (`Telefone()`), listas de perfis e permissões sem item vazio.
2. **Organização:** quem não é administrador cadastra **só na própria** — `IdOrganizacao` informado e diferente da sua dá `SEM_PERMISSAO_ALTERAR_ORGANIZACAO`; vazio assume a sua. O administrador pode informar qualquer uma (deve existir: `ORGANIZACAO_NAO_ENCONTRADA`).
3. Unicidade: e-mail global (`EMAIL_JA_EXISTE`), CPF por organização (`CPF_JA_EXISTE`).
4. Perfis e permissões carregados **pelo nome** (`PegarPorNomes`); os que não existem voltam na mensagem (`PERFIS_ACESSO_NAO_ENCONTRADOS`/`PERMISSOES_NAO_ENCONTRADAS` com `{lista}`).
5. **Sem escalada de privilégio:** quem não é administrador não concede o perfil `Administrador` (`SOMENTE_ADMINISTRADOR`) nem permissão que ele próprio não tem (`SEM_PERMISSAO`). Sem isso, quem tem `CadastroUsuarios` cria um usuário com todas as permissões e entra com ele.
6. Grava `Inativo`, sem senha, com `TokenAtivacao` pendente (ver acima). Responde 201 com `ResponseDadosUsuario`.

### Alterar

- O próprio usuário altera nome, e-mail e telefone, e o status só entre `StatusPermitidosAoAlterarSeuProprioStatus()` (`Ativo`/`Ausente`).
- Outro usuário exige `CadastroUsuarios` (`SEM_PERMISSAO_ALTERAR_OUTRO_USUARIO`), é buscado com `PegarUsuarioPorId(id, idOrganizacao)` para quem não é admin (outra organização = 404), e o status fica entre `StatusPermitidosAoAlterarStatusDeOutroUsuario()` (nunca `Excluido` por aqui).
- Trocar `IdOrganizacao` só o administrador.
- Mudança para `Suspenso` ou `Inativo` **revoga os refresh tokens** do usuário — o JWT de acesso ainda vive até 15 minutos, mas o filtro já o barra porque confere o status no banco.
- O atributo do endpoint é `[UsuarioAutenticado]` sem permissão; a regra "o próprio ou com permissão" fica no use case (`usuarioLogado.TemPermissao(...)`), porque o atributo não sabe de quem é o id da rota.

### Permissões, exclusão e pesquisa

- `PUT /usuario/{id}/permissoes` `{ PerfisAcesso, Permissoes }`: substitui as listas, com as mesmas regras de escalada do cadastro.
- `DELETE /usuario/{id}`: não exclui a si mesmo (`AUTO_EXCLUSAO`); exclusão **lógica** (`Status = Excluido`) e `RemoverTodosTokensDoUsuario`. Lógica porque o usuário é referenciado por auditoria e por registros de negócio.
- `GET /usuario/pesquisar`: administrador pesquisa em `AsQueryable()`; os demais em `AsQueryable(idOrganizacao)`. `Senha` fora do modelo EDM ([api-e-pipeline.md](api-e-pipeline.md#odata)).

## Sistema cliente

- Cadastrar gera o `AppId` (`Guid`) e uma senha forte de 32 caracteres (`IGeradorSenhaValida.GerarSenha(32)`), grava o **hash BCrypt** e devolve a senha em texto **uma única vez** (`ResponseSistemaClienteCadastrado`). Não há "ver senha" depois; perdeu, gera outra em `POST /sistema-cliente/{id}/nova-senha` (use case `GerarNovaSenhaSistemaCliente`, devolve `ResponseSistemaClienteCadastrado` com a senha nova; a anterior deixa de valer na hora). Endpoint próprio, e não uma flag no `PUT`: o `PUT` responde 204 sem corpo, e a senha gerada não teria como chegar ao cliente.
- Status `Inativo` bloqueia o login e, pelo filtro, os tokens já emitidos.

## Organização

- CRUD padrão ([application.md](application.md#exemplo-completo-cadastrar)) com nome único.
- Excluir: `ORGANIZACAO_POSSUI_USUARIOS` se houver usuários; dados de negócio presos pela FK `Restrict` viram 409 `REGISTRO_EM_USO`.
- Lote: [application.md](application.md#cadastro-em-lote).
- `RemetenteEmail`/`RemetenteNome` e `ModeloEmail*` personalizam os e-mails da organização; nulos usam o remetente padrão de `EmailOptions` e o texto montado pelo job.

## DTOs

Todos em `{NomeApi}.Communication`, propriedades anuláveis nos requests, XML doc em tudo ([exceptions-e-communication.md](exceptions-e-communication.md#communication)). Exemplo completo:

```csharp
namespace {NomeApi}.Communication.Requests;

/// <summary>Dados para cadastrar um usuário. Ele nasce inativo e recebe por e-mail o link de ativação.</summary>
public sealed class RequestCadastrarUsuario
{
    /// <summary>Obrigatório - Nome completo.</summary>
    public string? Nome { get; set; }
    /// <summary>Obrigatório - E-mail, único no sistema. Usado no login.</summary>
    public string? Email { get; set; }
    /// <summary>Obrigatório - CPF, com ou sem máscara. Único na organização.</summary>
    public string? Cpf { get; set; }
    /// <summary>Opcional - Telefone com DDD (10 ou 11 dígitos).</summary>
    public string? Telefone { get; set; }
    /// <summary>Opcional - Organização do usuário. Vazio = a do usuário logado. Só administradores informam outra.</summary>
    public string? IdOrganizacao { get; set; }
    /// <summary>Opcional - Nomes dos perfis de acesso.</summary>
    public IList<string>? PerfisAcesso { get; set; }
    /// <summary>Opcional - Nomes das permissões diretas.</summary>
    public IList<string>? Permissoes { get; set; }
}
```

| DTO | Propriedades |
|---|---|
| `RequestLoginUsuario` | `Email`, `Senha` |
| `RequestLoginSistemaCliente` | `AppId`, `Senha` |
| `RequestRefreshToken` | `RefreshToken` |
| `RequestSolicitarNovaSenha` | `Email` |
| `RequestConsultarToken` | `Token` |
| `RequestRenovarAtivacao` | `IdUsuario` |
| `RequestAtivarUsuario` / `RequestNovaSenha` | `Token`, `Senha` |
| `RequestTrocarSenha` | `SenhaAtual`, `NovaSenha` |
| `RequestAlterarUsuario` | `Nome`, `Email`, `Cpf`, `Telefone`, `Status`, `IdOrganizacao` |
| `RequestAlterarPermissoesUsuario` | `PerfisAcesso`, `Permissoes` |
| `RequestCadastrarOrganizacao` / `RequestAlterarOrganizacao` | `Nome`, `Descricao`, `RemetenteEmail`, `RemetenteNome`, `ModeloEmailAtivacao`, `ModeloEmailNovaSenha` |
| `RequestCadastrarSistemaCliente` | `Nome`, `Descricao` |
| `RequestAlterarSistemaCliente` | `Nome`, `Descricao`, `Status` |
| `RequestAlterarSituacaoJob` | `Ativo` (`bool?`) |
| `ResponseLoginUsuario` | `Id`, `Nome`, `Tokens` (`ResponseTokens`) |
| `ResponseTokenSistemaCliente` | `AccessToken` |
| `ResponseConsultaToken` | `Nome`, `Email`, `ExpiraEmUtc` |
| `ResponseDadosUsuario` | `Id`, `Nome`, `Email`, `Cpf`, `Telefone`, `Status`, `IdOrganizacao`, `OrganizacaoNome`, `PerfisAcesso`, `Permissoes`, `DataCriacaoUtc` |
| `ResponseOrganizacao` | `Id`, `Nome`, `Descricao`, `RemetenteEmail`, `RemetenteNome`, `ModeloEmailAtivacao`, `ModeloEmailNovaSenha`, `DataCriacaoUtc` |
| `ResponseSistemaCliente` | `Id`, `AppId`, `Nome`, `Descricao`, `Status`, `DataCriacaoUtc` |
| `ResponseSistemaClienteCadastrado` | `Id`, `AppId`, `Nome`, `Senha` (só nesta resposta) |
| `ResponseJob` | `Id`, `Descricao`, `Cron`, `FusoHorario`, `Ativo`, `UltimaExecucaoUtc`, `SituacaoUltimaExecucao`, `ProximaExecucaoUtc` |
| `ResponseExecucaoJob` | `IdExecucao` |

`ResponseDadosUsuario.PerfisAcesso`/`Permissoes` são as listas **diretas** (nomes). As permissões efetivas (diretas ∪ perfis) não são expostas: o front que precisar esconder botões pergunta pelo que o usuário pode fazer num endpoint próprio, se e quando necessário.

## Checklist dos fluxos

- [ ] Mesma mensagem para e-mail inexistente, usuário inapto e senha errada; `SimularVerificacao`.
- [ ] Nova senha responde igual exista ou não o e-mail.
- [ ] Tokens de ativação/nova senha só no corpo; link do e-mail com o token no fragmento (`#token=`).
- [ ] Token de fluxo apagado ao ser usado; refresh tokens revogados em nova senha, troca de senha, suspensão e exclusão.
- [ ] Refresh token rotacionado; reuso revoga todos; `ExpiredSessionException` sem `TokenEstaExpirado`.
- [ ] Cadastro/alteração de usuário sem escalada de privilégio e sem trocar de organização (salvo administrador).
- [ ] Senha de sistema cliente mostrada uma vez e gravada só como hash.

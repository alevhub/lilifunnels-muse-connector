# Autenticação

O conector do Lilifunnels usa OAuth 2.1 com código de autorização e PKCE. O Muse entra como um cliente público com ID fixo, sem segredo.

## Resumo

| Item | Valor |
|---|---|
| Endereço do conector | `https://api.lilifunnels.com/mcp/lilifunnels` |
| Transporte | Streamable HTTP (sem sessão) |
| Servidor de autorização (emissor) | `https://api.lilifunnels.com` |
| ID do cliente | `lilifunnels-muse` |
| Segredo do cliente | não existe (cliente público, `token_endpoint_auth_method=none`) |
| Fluxo | `authorization_code` + `refresh_token` |
| PKCE | obrigatório, só `S256` |
| Escopos | `lilifunnels:read`, `lilifunnels:publish`, `lilifunnels:manage` |
| Token de acesso | JWT, vale 1 hora |
| Token de renovação | vale 30 dias, rotativo (cada uso devolve um novo) |
| Envio do token | cabeçalho `Authorization: Bearer <token>` |

## Descoberta

Uma chamada ao conector sem token devolve `401` com o cabeçalho:

```
WWW-Authenticate: Bearer resource_metadata="https://api.lilifunnels.com/.well-known/oauth-protected-resource/mcp/lilifunnels", scope="lilifunnels:read lilifunnels:publish lilifunnels:manage"
```

### Metadados do recurso protegido (RFC 9728)

`GET https://api.lilifunnels.com/.well-known/oauth-protected-resource/mcp/lilifunnels`

```json
{
  "resource": "https://api.lilifunnels.com/mcp/lilifunnels",
  "authorization_servers": ["https://api.lilifunnels.com"],
  "scopes_supported": ["lilifunnels:read", "lilifunnels:publish", "lilifunnels:manage"],
  "bearer_methods_supported": ["header"],
  "resource_name": "LiliFunnels"
}
```

A forma sem o caminho (`/.well-known/oauth-protected-resource`) também responde, com o conector publicado nesse domínio.

### Metadados do servidor de autorização (RFC 8414)

`GET https://api.lilifunnels.com/.well-known/oauth-authorization-server`

Campos que interessam ao cliente:

| Campo | Valor |
|---|---|
| `issuer` | `https://api.lilifunnels.com` |
| `authorization_endpoint` | `https://api.lilifunnels.com/oauth2/authorize` |
| `token_endpoint` | `https://api.lilifunnels.com/oauth2/token` |
| `jwks_uri` | `https://api.lilifunnels.com/oauth2/jwks` |
| `revocation_endpoint` | `https://api.lilifunnels.com/oauth2/revoke` |
| `registration_endpoint` | `https://api.lilifunnels.com/oauth2/register` |
| `response_types_supported` | `code` |
| `grant_types_supported` | `authorization_code`, `refresh_token` |
| `token_endpoint_auth_methods_supported` | `none` |
| `code_challenge_methods_supported` | `S256` |
| `scopes_supported` | `lilifunnels:read`, `lilifunnels:publish`, `lilifunnels:manage` |

O documento lista outros endereços padrão do servidor de autorização (por exemplo, PAR, dispositivo e introspecção). Eles não fazem parte do fluxo do conector: a confirmar se estão ativos.

## Cliente: CIMD, registro dinâmico e cliente fixo

- **CIMD** (documento de metadados do cliente hospedado pelo agente): **não é suportado**. O Muse tenta primeiro esse caminho e, como não funciona, pede o ID do cliente.
- **Cliente fixo:** o usuário digita `lilifunnels-muse` no cofre de credenciais do Muse e deixa o segredo vazio. Na tela de permissão, o cliente aparece como "Muse (Meta)".
- **Registro dinâmico (RFC 7591):** existe em `/oauth2/register`, só para clientes públicos e com endereços de retorno de uma lista liberada. O Muse não precisa dele.

Nunca peça ao usuário para digitar o ID do cliente, senha ou token no chat. O ID vai no campo do cofre; o login é feito na página do Lilifunnels.

## Endereços de retorno

A comparação é exata (esquema, domínio e caminho, sem barra a mais). Estão liberados para o cliente `lilifunnels-muse`:

- `https://muse.ai/api/hatch/oauth/callback`
- `https://platform.muse.ai/oauth/credential-test/callback` (teste de credencial da plataforma)
- `https://agent.meta.ai/api/hatch/oauth/callback`

Um endereço diferente desses faz o `/oauth2/authorize` responder `400`, com `redirect_uri` na descrição do erro.

## Pedido de autorização

`GET https://api.lilifunnels.com/oauth2/authorize` com:

| Parâmetro | Valor |
|---|---|
| `response_type` | `code` |
| `client_id` | `lilifunnels-muse` |
| `redirect_uri` | um dos endereços de retorno acima |
| `scope` | os escopos desejados, separados por espaço |
| `state` | valor aleatório do cliente |
| `code_challenge` | desafio PKCE |
| `code_challenge_method` | `S256` |
| `resource` | `https://api.lilifunnels.com/mcp/lilifunnels` (RFC 8707) |

Sobre o `resource`: se for enviado, precisa ser o endereço do conector e combinar com os escopos pedidos; outro valor é recusado com `invalid_target`. O token sai preso a esse endereço (campo `aud`), e o conector só aceita tokens emitidos para ele.

O que o usuário vê:

1. Sem sessão, o navegador vai para a tela de login do Lilifunnels.
2. O usuário entra e, se tiver mais de uma empresa, escolhe qual conectar.
3. A tela de permissão mostra o cliente e os escopos pedidos. O usuário clica em **Permitir** ou recusa.
4. O navegador volta ao endereço de retorno com o `code`.

A permissão é concedida para todos os escopos pedidos ou para nenhum: a tela não deixa marcar um a um. Para uma conexão mais restrita, o cliente pede menos escopos (veja abaixo).

## Troca do código e renovação

`POST https://api.lilifunnels.com/oauth2/token`, corpo `application/x-www-form-urlencoded`, **sem** autenticação do cliente:

- Código: `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id=lilifunnels-muse`, `code_verifier`.
- Renovação: `grant_type=refresh_token`, `refresh_token`, `client_id=lilifunnels-muse`.

O token de renovação é rotativo: guarde sempre o último recebido.

## Escopos e conexão somente leitura

| Escopo | Tipo | O que libera |
|---|---|---|
| `lilifunnels:read` | leitura | Todas as consultas. É obrigatório: sem ele o conector responde `403`. |
| `lilifunnels:publish` | escrita | Gerar arte, abrir prévia, preparar envio de mídia, publicar e agendar, cancelar agendamento, responder comentários. |
| `lilifunnels:manage` | escrita | Criar e alterar automações, modelos de e-mail e campanhas de e-mail. |

**Somente leitura:** peça apenas `scope=lilifunnels:read`. O token sai sem os escopos de escrita e toda ferramenta de escrita é recusada com uma mensagem de falta de permissão. Nada precisa ser configurado no Lilifunnels.

Como pedir só leitura no Muse: informe o escopo `lilifunnels:read` ao criar o conector (o [README](../README.md) tem o texto pronto). A confirmar: em que tela do Muse o usuário escolhe os escopos.

Os escopos de escrita só podem ser concedidos por um usuário com permissão de escrita na empresa. Quem só tem leitura no painel consegue autorizar apenas `lilifunnels:read`.

Para trocar os escopos de uma conexão existente, refaça a conexão: tokens antigos não ganham permissões novas.

## O que é conferido em cada chamada

- assinatura do token, emissor e destino (`aud` igual ao endereço do conector);
- o escopo `lilifunnels:read`, e o escopo de escrita da ferramenta chamada;
- se a autorização não foi revogada e se o usuário ainda tem acesso à empresa;
- assinatura ativa (ou em teste) do Lilifunnels;
- limite de chamadas por conta.

A empresa vem sempre do token. Nenhuma ferramenta aceita um identificador de empresa como parâmetro.

## Respostas de erro

| Resposta | Quando | O que fazer |
|---|---|---|
| `401` com `WWW-Authenticate` | sem token, token vencido, revogado ou emitido para outro destino | renovar o token; se não der, refazer a conexão |
| `403` com `insufficient_scope` | token sem `lilifunnels:read` | refazer a conexão pedindo o escopo |
| `402` | assinatura do Lilifunnels inativa ou com pagamento pendente | o usuário regulariza no painel |
| erro da ferramenta: "nao tem permissao para esta acao" / "Reconecte o Lilifunnels" | falta `lilifunnels:publish` ou `lilifunnels:manage` | refazer a conexão com o escopo, se o usuário quiser |
| erro da ferramenta: "Limite de consultas por minuto atingido" | limite de chamadas | esperar um minuto |

## Como revogar

**Pelo painel (caminho recomendado):** Lilifunnels → **Configurações → Integração com Claude → Revogar acesso**. A tela lista as conexões ativas da empresa, inclusive as do Muse. Vale em até 1 minuto. Trocar a senha da conta também encerra o acesso.

**Pelo endereço de revogação:** `POST https://api.lilifunnels.com/oauth2/revoke`. A confirmar: os metadados não listam `none` entre os métodos de autenticação desse endereço, então um cliente público como o `lilifunnels-muse` pode não conseguir usá-lo. Até confirmar, use o painel.

Remover o conector no Muse apaga os tokens guardados no Muse, mas não desfaz a permissão no Lilifunnels: para isso, revogue pelo painel.

## Segurança

- Não há segredo de cliente. A proteção do fluxo é o PKCE e a comparação exata do endereço de retorno.
- Tokens, códigos e tickets de login são guardados no servidor só como hash.
- Toda chamada de ferramenta é registrada em auditoria (quem, qual ferramenta, resultado).
- Este repositório não contém, e não deve conter, tokens, segredos ou dados de clientes. O único identificador público é `lilifunnels-muse`.

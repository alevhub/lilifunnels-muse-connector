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

## Cliente: use só o ID fixo

A ordem do que acontece no Muse:

1. **CIMD** (documento de metadados do cliente hospedado pelo agente): o Muse tenta primeiro. **O Lilifunnels não suporta**, então essa tentativa falha. É esperado e não é sinal de problema.
2. **ID do cliente fixo:** depois da falha, o Muse pede o ID do cliente no cofre de credenciais. O usuário digita `lilifunnels-muse` e deixa o segredo vazio. Na tela de permissão, o cliente aparece como "Muse (Meta)".

### Não use registro dinâmico (DCR)

Os metadados do servidor anunciam um `registration_endpoint` (`/oauth2/register`, RFC 7591). **Com o Muse, não use.**

- Não informe `registration_url` ao criar o conector.
- Não rode "teste de registro" nem cole no cofre um ID gerado por ele.
- O único ID válido para o Muse é `lilifunnels-muse`.

Por quê: o registro cria um cliente novo, com um ID aleatório e só com os endereços de retorno enviados naquele pedido. Um cliente registrado e não usado é apagado depois de 1 dia. No login, um ID que já não existe, ou um endereço de retorno diferente do registrado, faz o `/oauth2/authorize` responder `400`. Foi o que aconteceu no teste de 06/12/2026: o registro gerou um ID aleatório e o login com ele deu erro 400.

O registro dinâmico existe para outros clientes, que se registram sozinhos a cada conexão. Não faz parte do caminho do Muse.

### Segredo em branco

O cliente é público: `token_endpoint_auth_method=none`. Não existe segredo.

- No cofre, o campo do segredo fica vazio. Nada de espaço, traço ou texto de preenchimento.
- O formulário do cofre não pode tratar o segredo como obrigatório para este conector.
- O cliente não deve enviar `client_secret` nem cabeçalho `Authorization: Basic` ao `/oauth2/token`. A confirmar: o que o servidor responde se um segredo for enviado mesmo assim; o esperado é a troca do código falhar.

Ponto em aberto: nas duas primeiras tentativas de 06/12/2026, o formulário do cofre do Muse mostrou um erro genérico antes de qualquer digitação. Não foi possível saber se a causa era o segredo vazio. Se acontecer de novo, anote a tela e a mensagem.

Nunca peça ao usuário para digitar o ID do cliente, senha ou token no chat. O ID vai no campo do cofre; o login é feito na página do Lilifunnels.

## Endereços de retorno

Estão liberados para o cliente `lilifunnels-muse`, e só estes:

- `https://agent.meta.ai/api/hatch/oauth/callback`
- `https://muse.ai/api/hatch/oauth/callback`
- `https://platform.muse.ai/oauth/credential-test/callback` (teste de credencial da plataforma)

**A comparação é exata**, caractere por caractere: esquema `https`, domínio, caminho, sem barra no fim, sem parâmetros a mais. `https://muse.ai/api/hatch/oauth/callback/` (com barra) é recusado.

Um endereço diferente desses faz o `/oauth2/authorize` responder `400`, com `redirect_uri` na descrição do erro. Nesse caso o erro aparece na própria página, sem voltar ao Muse, porque o servidor não redireciona para um endereço em que não confia.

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

Sobre o `resource`: **envie sempre, e exatamente `https://api.lilifunnels.com/mcp/lilifunnels`**, igual ao endereço do conector, sem barra no fim. Qualquer outro valor é recusado com `invalid_target`, e o mesmo acontece se os escopos pedidos não forem deste conector. O servidor hoje aceita o pedido sem `resource` (o destino do token sai dos escopos), mas não conte com isso: mande o parâmetro. O token sai preso a esse endereço (campo `aud`), e o conector só aceita tokens emitidos para ele.

Sobre o `scope`: `lilifunnels:read` tem de estar sempre na lista. Sem ele, o login até conclui, mas toda chamada ao conector volta `403`.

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
| `lilifunnels:manage` | escrita | Criar e alterar automações, modelos de e-mail e campanhas de e-mail, e criar listas. |

**Somente leitura:** peça apenas `scope=lilifunnels:read`, e não os três juntos. O token sai sem os escopos de escrita e toda ferramenta de escrita é recusada com uma mensagem de falta de permissão. Nada precisa ser configurado no Lilifunnels.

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

## Assinatura

Depois do token, cada chamada confere a assinatura do Lilifunnels da empresa.

- **Acesso liberado:** assinatura com situação **ativa** ou **em teste grátis**. Vale para leitura e escrita.
- **Acesso bloqueado:** qualquer outra situação (teste encerrado, pagamento pendente, cancelada, sem assinatura). O conector responde `402` em todas as chamadas, **inclusive as de leitura**. Não existe leitura sem assinatura.
- Regularizada a assinatura, o conector volta a responder. Não é preciso refazer a conexão: o token continua valendo.
- A tela de permissão também avisa quando a empresa não tem assinatura do produto.

A confirmar: o que acontece no fim do teste grátis (se a cobrança começa sozinha ou se o acesso para até o pagamento).

### `status_assinatura` e o valor `SEM_ASSINATURA_PAGA`

A ferramenta `status_assinatura` usa um critério mais estreito que o do acesso: ela só mostra assinatura que tenha forma de pagamento cadastrada, porque é daí que vêm o valor e a data da próxima cobrança. Quando não encontra, devolve `status: SEM_ASSINATURA_PAGA` e o `linkAssinatura`.

Por isso é possível, e não é erro, a conexão funcionar e `status_assinatura` responder `SEM_ASSINATURA_PAGA`: a empresa tem acesso liberado, mas sem cobrança cadastrada. Foi o que se viu no teste de 06/12/2026.

Regra prática: **acesso cortado = erro `402`**. `SEM_ASSINATURA_PAGA` sozinho não corta nada.

## Respostas de erro

| Resposta | Quando | O que fazer |
|---|---|---|
| `400` no `/oauth2/authorize`, com `client_id` na descrição | ID de cliente desconhecido (por exemplo, gerado por registro dinâmico e já apagado) | usar `lilifunnels-muse` |
| `400` no `/oauth2/authorize`, com `redirect_uri` na descrição | endereço de retorno diferente dos liberados | usar um dos três endereços, sem barra no fim |
| `invalid_target` | `resource` diferente do endereço do conector | enviar `https://api.lilifunnels.com/mcp/lilifunnels` |
| `401` com `WWW-Authenticate` | sem token, token vencido, revogado ou emitido para outro destino | renovar o token; se não der, refazer a conexão |
| `403` com `insufficient_scope` | token sem `lilifunnels:read` | refazer a conexão pedindo o escopo |
| `402` | assinatura do Lilifunnels fora de "ativa" e "em teste grátis"; atinge leitura e escrita | o usuário regulariza em https://www.lilifunnels.com/assinatura |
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

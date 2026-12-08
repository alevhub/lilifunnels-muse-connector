# Lilifunnels para o Muse

Conecte a sua conta do Lilifunnels ao Muse, o agente da Meta, e peça em conversa o que hoje toma o seu tempo: entender o que funciona no Instagram, criar e agendar posts, responder comentários e transformar comentários em leads.

Este repositório tem duas coisas:

- o passo a passo para ligar o Muse ao Lilifunnels;
- o arquivo [SKILL.md](SKILL.md), que ensina o Muse a usar bem as ferramentas.

## O que você pode pedir

- "Como foi meu Instagram este mês?" — números da conta, melhores e piores posts, público e o que fazer nas próximas semanas.
- "Cria um carrossel sobre..." — texto e arte na identidade da sua marca, com uma prévia do post antes de qualquer publicação.
- "Agenda esse carrossel para sexta 19h" — publica agora ou agenda, inclusive vários posts e Reels de teste.
- "Quem comentar GUIA recebe o PDF" — automação de comentário com resposta pública, mensagem no Direct e captura de e-mail.
- "Quem comentar GUIA no post de sexta recebe o material" — a automação fica pronta antes do post sair e é ligada a ele quando for publicado.
- "Manda um e-mail da promoção para a minha lista" — campanha de e-mail com teste antes, agendamento e resultado.
- "Como estão meus leads?" e "Quanto falta do meu teste grátis?" — leads, listas e assinatura.
- "Como está meu canal do YouTube?" — métricas, retenção, de onde vem a audiência e comentários.

Nada é publicado, respondido, enviado ou automatizado sem o seu "sim" no chat.

## Antes de começar

1. Tenha uma conta no [Lilifunnels](https://www.lilifunnels.com) com assinatura ativa ou em teste grátis. Sem isso, nada funciona, nem as consultas (veja [Assinatura](#assinatura)).
2. Conecte o seu Instagram profissional (Criador ou Empresa) em https://www.lilifunnels.com/settings/integrations.

## Como conectar em 3 passos

### 1. Cole este pedido no Muse

```text
Crie um conector personalizado MCP chamado "Lilifunnels".

- URL: https://api.lilifunnels.com/mcp/lilifunnels
- Transporte: Streamable HTTP
- Autenticação: OAuth 2.1 com PKCE (S256)
- ID do cliente: lilifunnels-muse (fixo; é o único que funciona)
- Segredo do cliente: nenhum. O campo fica em branco (cliente público,
  token_endpoint_auth_method=none)
- Escopos: lilifunnels:read lilifunnels:publish lilifunnels:manage
- resource: https://api.lilifunnels.com/mcp/lilifunnels (igual à URL do conector)

Regras importantes:
- O Lilifunnels não suporta CIMD. Se a tentativa por CIMD falhar, isso é esperado:
  siga para o ID do cliente fixo.
- NÃO use registro dinâmico de cliente (DCR). Não informe registration_url, não
  registre um cliente novo e não use um ID gerado por teste de registro: ele dá
  erro 400 no login. Use só lilifunnels-muse.
- O endereço de retorno tem de ser exatamente um destes, sem barra no fim:
  https://agent.meta.ai/api/hatch/oauth/callback
  https://muse.ai/api/hatch/oauth/callback
  https://platform.muse.ai/oauth/credential-test/callback
- Não me peça senha, token nem credencial aqui no chat. Abra o campo do cofre
  para eu digitar lilifunnels-muse e deixar o segredo em branco. O login eu faço
  na página do Lilifunnels que vai abrir.

Depois que eu fizer o login:
1. Liste as ferramentas do conector e me diga quantas encontrou.
2. Leia o arquivo
   https://raw.githubusercontent.com/alevhouse/lilifunnels-muse-connector/main/SKILL.md
   e salve como skill deste conector, para seguir essas instruções sempre que eu
   pedir algo do Lilifunnels.
3. Chame perfil_instagram e me diga qual conta está conectada.
```

### 2. Digite o ID do cliente

O Muse não vai direto para esta etapa. Primeiro ele tenta se identificar sozinho (um método chamado CIMD), que o Lilifunnels não aceita. **Essa primeira tentativa falha, e é normal.** Só depois ele abre o cofre de credenciais e pede o ID do cliente.

No cofre:

- **ID do cliente:** digite `lilifunnels-muse`, exatamente assim.
- **Segredo:** deixe em branco de verdade. Não digite espaço, traço, "nenhum" nem qualquer outro valor.

Se o formulário não deixar salvar com o segredo vazio, ou mostrar um erro genérico antes mesmo de você digitar, não invente um segredo: feche, peça ao Muse para abrir o cofre de novo e, se continuar, avise o suporte do Lilifunnels dizendo em que tela parou.

**Não use um ID gerado por "teste de registro" ou "registro automático".** Esse caminho cria um ID aleatório que depois dá erro 400 no login. O único ID válido é `lilifunnels-muse`.

### 3. Faça o login e clique em Permitir

Uma página do Lilifunnels abre. Entre com a sua conta, escolha a empresa (se tiver mais de uma) e clique em **Permitir**. Pronto: volte ao Muse e faça o primeiro pedido.

## Se der erro na conexão

| O que aparece | Causa provável | O que fazer |
|---|---|---|
| Falha na primeira tentativa, antes de pedir o ID | O Muse tentou o CIMD, que não é suportado | Nada: é esperado. Siga para o ID do cliente. |
| Erro 400 ao abrir o login, falando em `client_id` | Foi usado um ID que não é `lilifunnels-muse` (em geral, um ID gerado por registro automático) | Apague o conector e refaça só com `lilifunnels-muse`, sem `registration_url`. |
| Erro 400 falando em `redirect_uri` | O endereço de retorno não é idêntico a um dos três liberados (barra a mais, outro domínio) | Confira o endereço em [docs/autenticacao.md](docs/autenticacao.md). Se o Muse passou a usar outro, avise o suporte do Lilifunnels. |
| Erro `invalid_target` | O `resource` não é `https://api.lilifunnels.com/mcp/lilifunnels` | Use o mesmo endereço do conector, sem barra no fim. |
| Erro 403 depois de conectar | A conexão foi feita sem o escopo `lilifunnels:read` | Refaça incluindo `lilifunnels:read`. |
| Erro 402 | Assinatura inativa ou teste grátis encerrado | Regularize em https://www.lilifunnels.com/assinatura. |
| Erro genérico no formulário do cofre | A confirmar. Pode ser o campo do segredo sendo tratado como obrigatório | Veja o passo 2. |

## Conectar só para leitura

Se você quer que o Muse apenas consulte os dados, sem poder publicar, responder ou enviar nada, peça **só** o escopo de leitura. Troque a linha de escopos do pedido por:

```text
- Escopos: lilifunnels:read
```

Não peça os três escopos "para garantir": a tela de permissão do Lilifunnels libera tudo o que foi pedido de uma vez, sem deixar desmarcar um por um.

O escopo `lilifunnels:read` é obrigatório em qualquer conexão. Sem ele, o conector responde com erro 403 em todas as chamadas.

Com esse escopo o Muse vê métricas, posts, comentários, leads, listas, automações e assinatura, mas qualquer ação de escrita é recusada. Para liberar depois, refaça a conexão com os outros escopos.

| Escopo | O que libera |
|---|---|
| `lilifunnels:read` | Consultas. Não muda nada na conta. |
| `lilifunnels:publish` | Criar arte, abrir prévia, publicar e agendar posts e vídeos, responder comentários, cancelar agendamento. |
| `lilifunnels:manage` | Criar e alterar automações, modelos de e-mail e campanhas de e-mail, e criar listas. |

Os escopos de escrita só podem ser liberados por um usuário com permissão de escrita na empresa.

## Assinatura

O conector só funciona enquanto a empresa tem assinatura do Lilifunnels **ativa** ou **em teste grátis**. Isso vale para tudo, inclusive as consultas: não existe modo "só leitura sem assinatura".

| Situação da conta | O que acontece no Muse |
|---|---|
| Em teste grátis | Tudo funciona, leitura e escrita, conforme os escopos da conexão. |
| Assinatura ativa | Idem. |
| Teste encerrado ou assinatura inativa | Todas as ferramentas param, com erro 402 ("Assinatura do LiliFunnels necessaria ou pagamento pendente"). Volta a funcionar quando a assinatura for regularizada, sem precisar conectar de novo. |

**Sobre a resposta `SEM_ASSINATURA_PAGA`:** a ferramenta `status_assinatura` pode devolver esse valor mesmo com tudo funcionando. Ele quer dizer só que não há uma assinatura com forma de pagamento cadastrada para mostrar valores e datas de cobrança (acontece, por exemplo, em contas com acesso liberado sem cobrança). Não significa que o acesso foi cortado. O sinal de acesso cortado é o erro 402.

A confirmar: se o teste grátis vira assinatura paga sozinho no fim do prazo ou se o acesso é interrompido até o pagamento. Em caso de dúvida, veja em https://www.lilifunnels.com/assinatura.

## Desconectar

No painel do Lilifunnels: **Configurações → Integração com Claude → Revogar acesso**. A mesma tela lista as conexões do Muse. O acesso é cortado em até 1 minuto.

## Documentação

| Arquivo | Para quem | O que tem |
|---|---|---|
| [SKILL.md](SKILL.md) | o Muse | Qual ferramenta usar em cada pedido e as regras de uso. |
| [docs/autenticacao.md](docs/autenticacao.md) | quem integra | OAuth, cliente, escopos, tokens e revogação. |
| [docs/ferramentas.md](docs/ferramentas.md) | quem integra e a revisão da Meta | Todas as ferramentas: entradas, saídas, classificação, escopo, efeitos, erros e limites. |
| [docs/submissao-muse.md](docs/submissao-muse.md) | equipe do Lilifunnels | Checklist de envio ao Muse Connector Platform. |

## Seus dados

O conector acessa só os dados da conta Lilifunnels que você autorizar: métricas e posts do Instagram conectado, comentários, leads, listas, automações, mídias e, se conectados, canal do YouTube e conta do TikTok. E-mail e telefone dos leads saem mascarados, e os comentários vêm sem identificar quem comentou. As imagens geradas para posts ficam temporariamente no armazenamento do Lilifunnels para a publicação.

- Política de privacidade: https://www.lilifunnels.com/privacy-policy
- Termos de uso: https://www.lilifunnels.com/term

## Licença

[MIT](LICENSE)

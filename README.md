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

1. Tenha uma conta no [Lilifunnels](https://www.lilifunnels.com) com assinatura ativa ou em teste grátis.
2. Conecte o seu Instagram profissional (Criador ou Empresa) em https://www.lilifunnels.com/settings/integrations.

## Como conectar em 3 passos

### 1. Cole este pedido no Muse

```text
Crie um conector personalizado MCP chamado "Lilifunnels".

- URL: https://api.lilifunnels.com/mcp/lilifunnels
- Transporte: Streamable HTTP
- Autenticação: OAuth 2.1 com PKCE (S256)
- ID do cliente: lilifunnels-muse
- Segredo do cliente: deixe vazio (é um cliente público)
- Escopos: lilifunnels:read lilifunnels:publish lilifunnels:manage

Não me peça senha, token nem credencial aqui no chat: se precisar do ID do cliente,
abra o campo do cofre para eu digitar lilifunnels-muse e deixar o segredo em branco.
O login eu faço na página do Lilifunnels que vai abrir.

Depois que eu fizer o login:
1. Liste as ferramentas do conector e me diga quantas encontrou.
2. Leia o arquivo
   https://raw.githubusercontent.com/alevhouse/lilifunnels-muse-connector/main/SKILL.md
   e salve como skill deste conector, para seguir essas instruções sempre que eu
   pedir algo do Lilifunnels.
3. Chame perfil_instagram e me diga qual conta está conectada.
```

### 2. Digite o ID do cliente

O Muse vai pedir o ID do cliente no cofre de credenciais. Digite `lilifunnels-muse` e deixe o segredo vazio.

### 3. Faça o login e clique em Permitir

Uma página do Lilifunnels abre. Entre com a sua conta, escolha a empresa (se tiver mais de uma) e clique em **Permitir**. Pronto: volte ao Muse e faça o primeiro pedido.

## Conectar só para leitura

Se você quer que o Muse apenas consulte os dados, sem poder publicar, responder ou enviar nada, troque a linha de escopos do pedido por:

```text
- Escopos: lilifunnels:read
```

Com esse escopo o Muse vê métricas, posts, comentários, leads, listas, automações e assinatura, mas qualquer ação de escrita é recusada. Para liberar depois, refaça a conexão com os outros escopos.

| Escopo | O que libera |
|---|---|
| `lilifunnels:read` | Consultas. Não muda nada na conta. |
| `lilifunnels:publish` | Criar arte, abrir prévia, publicar e agendar posts e vídeos, responder comentários, cancelar agendamento. |
| `lilifunnels:manage` | Criar e alterar automações, modelos de e-mail e campanhas de e-mail. |

Os escopos de escrita só podem ser liberados por um usuário com permissão de escrita na empresa.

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

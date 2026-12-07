# Checklist de envio ao Muse Connector Platform

Lista do que é preciso para enviar o conector do Lilifunnels em https://platform.muse.ai/.

Legenda: `[x]` já existe · `[ ]` falta fazer · **a confirmar** = depende de informação que não está no código nem neste repositório.

Os itens seguem os tópicos do formulário de envio. Os nomes exatos dos campos na plataforma devem ser conferidos na hora do envio.

Situação em 07/12/2026: a parte técnica (endereço, OAuth, escopos, documentação das ferramentas) está pronta. Faltam os itens que dependem da empresa: verificação, questionário de dados, conta de teste e ícone.

## 1. Visão geral do conector

- [x] Nome: **Lilifunnels**
- [x] Descrição curta (rascunho): "Conecte o Lilifunnels ao Muse para analisar o Instagram, criar e agendar posts, responder comentários, capturar leads e enviar e-mails, sempre com a sua aprovação."
- [x] Exemplos de pedidos: no [README](../README.md) ("como foi meu Instagram este mês", "agenda esse carrossel para sexta 19h", "quem comentar GUIA recebe o PDF").
- [x] Instruções de uso para o agente: [SKILL.md](../SKILL.md).
- [x] Documentação das ferramentas (o que fazem, entradas, saídas, classificação, escopo, efeitos colaterais, erros e limites, pedidos nas seções 5.4 e 5.6 das diretrizes): [docs/ferramentas.md](ferramentas.md).
- [x] Site do produto: https://www.lilifunnels.com
- [ ] Categoria do conector na plataforma: **a confirmar** (opções do formulário).
- [ ] Descrição longa e textos em inglês, se a plataforma exigir: **a confirmar**.
- [ ] Capturas de tela ou vídeo de demonstração, se a plataforma exigir: **a confirmar**.
- [ ] Contato de suporte (e-mail ou página) para os usuários e para a Meta: **a confirmar** qual endereço usar.
- [ ] Conferir as 14 ferramentas do TikTok: estão no código, mas não apareceram em uma conexão de produção em 07/12/2026. Antes de enviar, decidir se entram na documentação enviada ou se ficam de fora até estarem no ar.

## 2. Verificação da empresa e termos

- [ ] Verificação da empresa na plataforma (dados cadastrais e documentos): **falta fazer**.
- [ ] Verificação do domínio `lilifunnels.com`, se for pedida: **a confirmar**.
- [x] Termos de uso publicados: https://www.lilifunnels.com/term
  - [ ] Conferir o endereço definitivo. O plugin do Claude aponta para `https://www.lilifunnels.com/terms`; os dois endereços respondem hoje. Usar o mesmo em todo lugar.
- [x] Política de privacidade publicada: https://www.lilifunnels.com/privacy-policy
- [ ] Conferir se os termos e a política citam o uso por agentes de IA (Muse e Claude) e o tratamento dos dados do Instagram, YouTube e TikTok: **a confirmar** com quem cuida do jurídico.
- [ ] Aceite dos termos da plataforma do Muse pela empresa: **falta fazer**.

## 3. Questionário de dados

Respostas-base, tiradas do código. Revisar antes de enviar.

- [x] **Que dados o conector acessa:** perfil, posts, métricas, público e comentários do Instagram conectado; leads (nome, e-mail e telefone), listas, automações, modelos e resultados de e-mail; biblioteca de mídia; assinatura; e, se conectados, canal do YouTube e conta do TikTok.
- [x] **Dados pessoais de terceiros:** e-mail e telefone dos leads saem **mascarados**; comentários saem **sem identificar quem comentou**. O @ do Instagram dos leads aparece em `listar_leads`.
- [x] **Separação entre contas:** a empresa vem sempre do token; nenhuma ferramenta aceita o identificador da empresa como parâmetro.
- [x] **Ações de escrita:** todas pedem a confirmação do usuário (`confirmadoPeloUsuario=true`) e escopo próprio (`lilifunnels:publish` ou `lilifunnels:manage`).
- [x] **Registro de uso:** cada chamada de ferramenta é registrada em auditoria (quem, qual ferramenta, resultado).
- [x] **Tokens:** guardados no servidor só como hash; token de acesso de 1 hora; renovação de 30 dias, rotativa.
- [x] **Como o usuário revoga:** painel do Lilifunnels → Configurações → Integração com Claude → Revogar acesso.
- [ ] **Prazo de retenção** dos dados e dos registros de auditoria: **a confirmar** o valor em produção antes de declarar.
- [ ] **Onde os dados ficam** (país e provedor de nuvem) e lista de subprocessadores: **a confirmar** (não publicar detalhes de infraestrutura neste repositório).
- [ ] **Uso dos dados para treinar modelos:** declarar a política da empresa: **a confirmar**.
- [ ] **Exclusão de dados** a pedido do usuário (processo e prazo): **a confirmar**.
- [ ] **Contato do responsável pela proteção de dados (LGPD):** **a confirmar**.
- [ ] Conferir se o uso dos dados do Instagram, YouTube e TikTok por um agente de terceiros está de acordo com os termos de cada plataforma: **a confirmar**.

## 4. Endpoint e credenciais

- [x] Endereço do conector: `https://api.lilifunnels.com/mcp/lilifunnels`
- [x] Transporte: Streamable HTTP.
- [x] Autenticação: OAuth 2.1, código de autorização com PKCE `S256`.
- [x] Descoberta publicada: `/.well-known/oauth-protected-resource/mcp/lilifunnels` e `/.well-known/oauth-authorization-server` (conferidas em 07/12/2026).
- [x] Cliente fixo: `lilifunnels-muse`, público, **sem segredo**.
- [x] Endereços de retorno liberados:
  - `https://muse.ai/api/hatch/oauth/callback`
  - `https://platform.muse.ai/oauth/credential-test/callback`
  - `https://agent.meta.ai/api/hatch/oauth/callback`
- [x] Escopos: `lilifunnels:read`, `lilifunnels:publish`, `lilifunnels:manage`.
- [x] Parâmetro `resource` aceito e token preso ao endereço do conector.
- [x] Marcação de leitura e escrita em cada ferramenta (`readOnlyHint`, `destructiveHint`, `openWorldHint`).
- [x] Documentação: [docs/autenticacao.md](autenticacao.md).
- [ ] No formulário da plataforma, **não preencher** o endereço de registro dinâmico (`registration_url`) e não usar ID gerado por teste de registro. No teste de 06/12/2026 isso gerou um ID aleatório que deu erro 400 no login. Informar só o ID fixo `lilifunnels-muse`.
- [ ] Confirmar que o formulário aceita o segredo do cliente **em branco** (campo não obrigatório). Nas duas primeiras tentativas de 06/12/2026 o formulário do cofre deu erro genérico antes da digitação; causa **a confirmar**.
- [ ] Informar o `resource` exatamente igual ao endereço do conector.
- [ ] Incluir sempre `lilifunnels:read` nos escopos (sem ele o conector responde 403).
- [ ] CIMD (documento de metadados do cliente): **não suportado**. O Muse cai no ID digitado pelo usuário. Avaliar se a plataforma exige CIMD para aprovação: **a confirmar**.
- [ ] Rodar o teste de credencial da plataforma (retorno em `platform.muse.ai/oauth/credential-test/callback`) e guardar o resultado: **falta fazer**.
- [ ] Se a Meta usar outro endereço de retorno, liberar no servidor antes do envio: **a confirmar** depois do teste.
- [ ] Revogação pelo endereço `/oauth2/revoke` com cliente público: **a confirmar** se funciona (hoje a revogação garantida é pelo painel).

## 5. Conta de teste (sem SMS, e-mail ou MFA)

A Meta precisa de uma conta em que o revisor entre só com usuário e senha, sem código por SMS, sem código por e-mail e sem segundo fator.

- [ ] Criar uma empresa de teste no Lilifunnels só para a revisão: **falta fazer**.
- [ ] Conferir que o login dessa conta não pede código por SMS, por e-mail nem segundo fator: **a confirmar** como o login se comporta hoje.
- [ ] Assinatura ativa ou teste grátis que **não vença durante a revisão**. Sem isso o conector responde 402 em tudo, inclusive nas consultas.
- [ ] Avisar o revisor de que `status_assinatura` pode responder `SEM_ASSINATURA_PAGA` numa conta de teste sem cobrança cadastrada, e que isso não é falha.
- [ ] Definir e documentar o que acontece no fim do teste grátis: **a confirmar**.
- [ ] Usuário com permissão de escrita (para poder liberar `lilifunnels:publish` e `lilifunnels:manage`).
- [ ] Instagram profissional de teste conectado, de preferência por Facebook Login (libera concorrentes e hashtags) e com 100 ou mais seguidores (libera público e série de seguidores). Se não tiver 100 seguidores, avisar o revisor de que `publico_conta` volta sem dado.
- [ ] Alguns posts publicados, com comentários, para as consultas terem o que mostrar.
- [ ] Uma lista de testes com contatos fictícios e um domínio de e-mail verificado, para a revisão de e-mail. Sem domínio, avisar o revisor de que o envio de e-mail é bloqueado de propósito.
- [ ] Fotos e um vídeo na biblioteca de mídia, para testar a criação e a publicação.
- [ ] Canal do YouTube de teste conectado, se as ferramentas do YouTube entrarem na revisão.
- [ ] Roteiro de teste para o revisor (5 a 8 pedidos, na ordem, com o resultado esperado): **falta escrever**.
- [ ] Entregar usuário e senha **só pelo campo seguro da plataforma**. Nunca neste repositório, em issue ou em e-mail aberto.

## 6. Opção somente leitura

- [x] Existe um escopo só de leitura: `lilifunnels:read`.
- [x] Com ele, as ferramentas de escrita são recusadas pelo servidor (não depende do agente).
- [x] Documentado para o usuário no [README](../README.md) ("Conectar só para leitura") e em [docs/autenticacao.md](autenticacao.md).
- [x] Lista do que funciona em modo leitura: resumo no fim de [docs/ferramentas.md](ferramentas.md) (42 de leitura, 20 de escrita).
- [ ] Testar no Muse uma conexão pedindo só `lilifunnels:read` e confirmar que as ferramentas de escrita são recusadas: **falta fazer**.
- [ ] Confirmar em que tela do Muse o usuário escolhe os escopos. A tela de permissão do Lilifunnels aprova todos os escopos pedidos de uma vez, sem marcar um a um: **a confirmar** se a Meta aceita assim ou se pede a escolha na tela de permissão.

## 7. Ícone 512×512

- [ ] Ícone quadrado de 512×512 px: **falta fazer** (não existe neste repositório).
- [ ] Formato e fundo exigidos (PNG, fundo transparente ou cheio, margens): **a confirmar** nas regras da plataforma.
- [ ] Legível em tamanho pequeno (testar em 32 px).
- [ ] Quando estiver pronto, salvar em `assets/icone-512.png`.

## Antes de clicar em enviar

- [ ] Repositório público no GitHub (`alevhouse/lilifunnels-muse-connector`), para o endereço do SKILL.md do README funcionar.
- [ ] Testar o pedido pronto do README do começo ao fim, em uma conta nova do Muse.
- [ ] Conferir que nada neste repositório tem segredo, token, dado de cliente ou nome de recurso interno.
- [ ] Revisar [docs/ferramentas.md](ferramentas.md) contra a lista que o conector devolve em produção.

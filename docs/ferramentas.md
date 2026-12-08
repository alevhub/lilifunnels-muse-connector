# Ferramentas do conector Lilifunnels

Referência de todas as ferramentas do conector `https://api.lilifunnels.com/mcp/lilifunnels`: o que cada uma faz, entradas, saídas, classificação, escopo exigido, efeitos colaterais, erros e limites.

Esta página foi escrita a partir do código do servidor (descrições e parâmetros das ferramentas), na versão 1.5.0 do conector, em 07/12/2026. O que não está no código aparece como **a confirmar**. A lista que vale em cada conta é a que o próprio conector devolve ao listar as ferramentas.

São 63 ferramentas no código: 35 de Instagram, leads, listas, automações, e-mail e assinatura, 14 de YouTube e 14 de TikTok.

> **`criar_lista`: a confirmar em produção.** A ferramenta entrou no código em 08/12/2026 e ainda não foi conferida em uma conexão de produção. Se ela não aparecer na lista de ferramentas da conta, a lista é criada pelo painel do Lilifunnels.

> **TikTok: a confirmar em produção.** As 14 ferramentas do TikTok estão no código, mas não apareceram na lista de ferramentas de uma conexão de produção conferida em 07/12/2026. Trate-as como "podem não estar disponíveis" até confirmar.

## Como ler as tabelas

**Entradas:** o asterisco (`*`) marca o que é obrigatório. Datas em `yyyy-MM-dd`; data e hora em `yyyy-MM-ddTHH:mm`, sempre no fuso da conta. Nenhuma ferramenta recebe o identificador da empresa: ele vem do token.

**Classificação:**

| Classe | Significado | Marcação técnica no conector |
|---|---|---|
| **Leitura** | Só consulta. Não muda nada. | `readOnlyHint=true` |
| **Escrita** | Cria ou prepara algo dentro da conta Lilifunnels, sem efeito para terceiros (arte, prévia, modelo de e-mail). | `readOnlyHint=false`, sem efeito externo |
| **Escrita sensível** | Fica visível ao público, envia mensagem a terceiros, ou interrompe e altera algo que já está valendo. | `openWorldHint=true` e/ou `destructiveHint=true` |

Toda ferramenta de **escrita sensível**, e também `criar_template_email` e `criar_lista`, exige `confirmadoPeloUsuario=true`. O agente só pode marcar esse campo depois de um "sim" explícito do usuário, no chat, para aquela ação. Esse campo é informado pelo agente: o servidor recusa a chamada sem ele, mas não tem como verificar por conta própria que o usuário aprovou. Por isso a regra de pedir a aprovação está no [SKILL.md](../SKILL.md).

**Escopo:** `lilifunnels:read` é exigido em todas as chamadas. A coluna mostra o escopo adicional, quando há.

## Erros comuns a todas as ferramentas

| Situação | Como aparece | O que o agente faz |
|---|---|---|
| Sem token, token vencido, revogado ou de outro destino | HTTP `401` com `WWW-Authenticate` | Renova o token ou pede para conectar de novo |
| Token sem `lilifunnels:read` | HTTP `403`, `insufficient_scope` | Pede para conectar de novo |
| Assinatura inativa ou pagamento pendente | HTTP `402` ("Assinatura do LiliFunnels necessaria ou pagamento pendente"), ou erro da ferramenta "Assinatura ativa do LiliFunnels necessaria para usar este conector." | Orienta a regularizar a assinatura no painel. Atinge todas as ferramentas, inclusive as de leitura: o acesso exige assinatura ativa ou em teste grátis. |
| Falta `lilifunnels:publish` | Erro da ferramenta: "Este conector nao tem permissao para esta acao (...). Reconecte o Lilifunnels e autorize a publicacao." | Explica que a conexão não tem essa permissão |
| Falta `lilifunnels:manage` | Erro da ferramenta: "Reconecte o Lilifunnels para autorizar automacoes e e-mails (escopo lilifunnels:manage)." | Idem |
| Sem `confirmadoPeloUsuario=true` | Erro da ferramenta: "Acao nao confirmada: confirmadoPeloUsuario precisa ser true." | Mostra a configuração e pede o "sim" |
| Instagram não conectado | `perfil_instagram` devolve `conectado=false` e `linkConexao`; as outras devolvem erro com o link | Manda para https://www.lilifunnels.com/settings/integrations |
| YouTube ou TikTok não conectado | `perfil_youtube` / `perfil_tiktok` devolvem `conectado=false`; as outras devolvem erro com o link | Manda para o mesmo link |
| Limite de chamadas | Erro da ferramenta: "Limite de consultas por minuto atingido para esta conta. Aguarde um minuto e tente novamente." | Espera um minuto |
| Limite do plano (automações, e-mails, eventos, envios de WhatsApp) | Erro da ferramenta com o limite atingido e "Faca upgrade" (por exemplo, "Limite de automacoes cadastradas atingido. Faca upgrade."), seguido do aviso de que repetir a chamada não muda o resultado | Não tenta de novo; explica o limite e oferece upgrade ou outra saída |
| Entrada inválida | Erro da ferramenta com a explicação (por exemplo, "agendarPara esta no passado.") | Corrige a entrada |
| Falha inesperada | Erro da ferramenta: "Erro interno ao consultar os dados. Tente novamente em instantes." | Tenta de novo; em publicação, antes confere se já saiu |

## Limites de uso

**Do conector**

- 30 chamadas por minuto e 600 por hora, por conta (valores padrão; contados por instância do servidor).
- Renderização de arte: uma por vez por instância. Com o servidor ocupado, a chamada espera até 20 segundos e depois devolve "ocupado".
- Endereço de envio de `preparar_upload_midia`: vale 30 minutos. Até 10 arquivos por chamada.
- Prévias (`previaId`): valem 30 dias.
- Automações de comentário do YouTube e do TikTok: verificação a cada 10 minutos, mais ou menos, e limite diário de respostas por conta (padrão: 50).

**Da Meta e do Instagram**

- Legenda de até 2200 caracteres e no máximo 5 hashtags por post.
- Carrossel de 2 a 10 itens; imagens em JPEG.
- Resposta a comentário: até 2200 caracteres.
- `insights_conta`: no máximo 30 dias por chamada. Alcance não pode ser somado entre janelas.
- Público e série de seguidores: só para contas com 100 ou mais seguidores.
- Hashtags: 30 hashtags diferentes por conta a cada 7 dias.
- Concorrentes, Reels de terceiros e hashtags: exigem que o Instagram esteja conectado por Facebook Login.
- Métricas podem atrasar até 48 horas.
- Limite de publicações por dia imposto pelo Instagram: **a confirmar** (não está no código).

**Do YouTube e do TikTok**

- YouTube: os dados de métricas costumam ter 2 a 3 dias de atraso. Resposta a comentário até 2000 caracteres. Título até 100 caracteres, descrição até 5000, tags até 500 caracteres no total.
- TikTok: métricas limitadas aos últimos 60 dias, com atraso de 24 a 48 horas. Resposta a comentário até 150 caracteres. Vídeo em MP4, MOV ou WebM de até 1 GB.

---

## 1. Instagram: consultas

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `perfil_instagram` | Perfil da conta conectada. | nenhuma | `conectado`, username, nome, bio, seguidores, seguindo, número de posts, site e tipo de login. Sem Instagram: `conectado=false`, `motivo`, `linkConexao`. | Leitura | nenhum | nenhum | O tipo de login `FACEBOOK_LOGIN` libera concorrentes e hashtags. |
| `listar_posts` | Posts da conta no período, do mais recente ao mais antigo. | `dataInicio`, `dataFim`, `limite` (padrão 50, máx. 100) | Por post: id, formato (`IMAGE`, `VIDEO`, `CAROUSEL_ALBUM`), produto (`FEED`, `REELS`, `STORY`), data, legenda (300 primeiros caracteres), link, curtidas, comentários. | Leitura | nenhum | nenhum | Não traz alcance nem salvamentos. Período padrão: 30 dias. |
| `metricas_post` | Métricas privadas de um post. | `mediaId`*, `produto` (`FEED`, `REELS` ou `STORY`) | Feed e carrossel: views, reach, likes, comments, saved, shares, follows, profile_visits, total_interactions. Reels: views, reach, likes, comments, saved, shares, tempo médio e tempo total assistido (milissegundos), taxa de pulo. | Leitura | nenhum | nenhum | Métrica ausente = sem dado, nunca zero. Atraso de até 48 h. |
| `metricas_posts_periodo` | Posts do período já com as métricas de `metricas_post`. | `dataInicio`, `dataFim`, `limite` (padrão 30, máx. 50) | Lista de posts com as métricas. | Leitura | nenhum | nenhum | Até 50 posts por chamada: períodos maiores em janelas. Faz várias consultas à Meta por chamada. |
| `insights_conta` | Totais da conta no período. | `dataInicio`, `dataFim` | reach, views, accounts_engaged, total_interactions, likes, comments, saves, shares, replies, profile_links_taps, follows_and_unfollows e a série diária de seguidores. | Leitura | nenhum | nenhum | Máx. 30 dias por chamada. Série de seguidores só dos últimos 30 dias e para contas com 100+ seguidores. |
| `publico_conta` | Quem segue a conta. | nenhuma | Seguidores por idade, gênero, cidade e país (mês atual) e seguidores online por hora. | Leitura | nenhum | nenhum | Só para contas com 100+ seguidores. |
| `comentarios_post` | Comentários de um post da conta. | `mediaId`*, `limite` (padrão 50, máx. 100) | Por comentário: texto, data, curtidas e respostas. Não identifica quem comentou. | Leitura | nenhum | nenhum | Formato exato do id do comentário: a confirmar. |
| `pesquisar_concorrente` | Dados públicos de outra conta profissional. | `username`*, `limitePosts` (padrão 25, máx. 50) | Bio, seguidores, número de posts e posts recentes com formato, data, legenda, link, curtidas, comentários e visualizações de vídeos. | Leitura | nenhum | Consulta dados públicos de outra conta na Meta. | Exige Facebook Login. Não traz alcance, salvamentos nem texto de comentários. |
| `analisar_reel` | Analisa um Reel ou post de outra conta pelo link. | `link`*, `username`* (autor) | Legenda completa, data, visualizações, curtidas, comentários, link temporário do vídeo e comparação com a mediana dos Reels recentes do autor (multiplicador acima de 2 = fora da curva). | Leitura | nenhum | Consulta dados públicos de outra conta na Meta. | Exige Facebook Login. Precisa do @ do autor. Busca nos últimos 300 posts do autor. |
| `posts_hashtag` | Posts de uma hashtag. | `hashtag`*, `ordem` (`top` padrão ou `recent`), `limite` (padrão 25, máx. 50) | Posts com legenda, link, curtidas e comentários. | Leitura | nenhum | Conta no limite de hashtags da Meta. | Exige Facebook Login. 30 hashtags diferentes a cada 7 dias. |

## 2. Leads, listas e assinatura

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `resumo_leads` | Novos leads do período (primeiro contato). | `dataInicio`, `dataFim` | Total, por dia, por lista de entrada, por nível de pontuação e quantos vieram do Instagram. | Leitura | nenhum | nenhum | Período padrão: 30 dias. |
| `listar_leads` | Leads que entraram no período, do mais recente ao mais antigo. | `dataInicio`, `dataFim`, `listaId`, `limite` (padrão 50, máx. 100) | Primeiro nome, e-mail e telefone **mascarados**, @ do Instagram, listas, pontuação e tags. | Leitura | nenhum | nenhum | Dados pessoais saem mascarados. |
| `contatos_instagram` | Pessoas que interagiram com as automações do Instagram. | `limite` (padrão 50, máx. 200) | Totais por etapa de captura e origem, quantas deixaram e-mail ou telefone, quantas viraram lead e as interações mais recentes. | Leitura | nenhum | nenhum | — |
| `listar_listas` | Listas da conta. | nenhuma | Até 100 listas, com id, nome e tipo (`EXCLUSIVA` ou `LIVRE`). | Leitura | nenhum | nenhum | Máx. 100 listas. |
| `criar_lista` | Cria uma lista de contatos vazia. | `nome`* (até 100 caracteres), `tipo` (`EXCLUSIVA`, o padrão, ou `LIVRE`), `confirmadoPeloUsuario`* | A lista criada, com id, nome e tipo. | **Escrita** | `lilifunnels:manage` | Cria a lista na conta. Não adiciona contatos nem envia nada. | Recusa nome vazio, nome com mais de 100 caracteres, tipo diferente de `EXCLUSIVA` ou `LIVRE` e nome que já existe na conta (a mensagem traz o id da lista existente). O contato fica em uma só lista `EXCLUSIVA` por vez: ao entrar em outra exclusiva, sai da anterior. As listas `LIVRE` se somam. |
| `status_assinatura` | Situação da assinatura. | nenhuma | `status` (`EM_TESTE`, `ATIVO` ou `SEM_ASSINATURA_PAGA`), `emTeste`, `testeTerminaEm`, `diasRestantesTeste`, `proximaCobrancaEm`, `leadsAtivos`, `leadsCobertosPelaFaixa`, `valorProximaCobranca`, `moeda`, `linkAssinatura`. | Leitura | nenhum | nenhum | `SEM_ASSINATURA_PAGA` não quer dizer acesso cortado: só que não há assinatura com forma de pagamento cadastrada para mostrar valores. Com esse status vêm só `status` e `linkAssinatura`. Acesso cortado aparece como erro 402. |

## 3. Instagram: arte, prévia e publicação

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `listar_midias` | Biblioteca de mídia da conta. | `limite` (padrão 50, máx. 200) | Fotos, logos e vídeos enviados pelo painel, com nome, tipo, tamanho, data e `urlPublica`, mais `logoMarca`. | Leitura | nenhum | nenhum | As `urlPublica` servem para `renderizar_arte` (imagens) e `publicar_instagram` (vídeos). |
| `renderizar_arte` | Transforma HTML e CSS em imagens JPEG e registra a prévia do post. | `paginasHtml`* (1 a 10 páginas HTML completas, uma por slide), `formato` (`1080x1350` padrão, `1080x1080`, `1080x1440`, `1080x1920`), `legenda` | `imagens[]` com `urlPublica`, miniatura de cada página, `previaId`, `previa` (`legenda`, `username`, `logoUrl`) e `proximoPasso`. | Escrita | `lilifunnels:publish` | Grava as imagens no armazenamento temporário do Lilifunnels e registra a prévia. **Não publica nada.** | JavaScript desligado. Imagens e fontes só de `urlPublica` de `listar_midias` ou `preparar_upload_midia`, Google Fonts ou data URI pequeno. Pode devolver "ocupado". |
| `previsualizar_post` | Registra a prévia de um post com mídias já prontas. | `tipo`* (`IMAGE`, `CAROUSEL` ou `REELS`), `urls`* (na ordem dos slides), `legenda`, `formato` | `tipo`, `formato`, `imagens[]` (`pagina`, `urlPublica`, `video`), `previaId`, `previa` e `proximoPasso`. | Escrita | `lilifunnels:publish` | Registra a prévia. **Não publica nada.** | Recusa endereço que não seja mídia da própria conta. Mesmas validações de legenda e quantidade de `publicar_instagram`. |
| `preparar_upload_midia` | Prepara o envio de arquivos prontos (JPEG, MP4, MOV). | `arquivos`* (nomes com extensão `.jpg`, `.jpeg`, `.mp4` ou `.mov`, na ordem; até 10) | Por arquivo: `uploadUrl`, os cabeçalhos do envio e a `urlPublica`. | Escrita | `lilifunnels:publish` | Reserva um espaço numa pasta temporária, apagada automaticamente. **Não publica nada.** | O `uploadUrl` vale 30 minutos e aceita o arquivo por HTTP PUT com os cabeçalhos indicados. |
| `publicar_instagram` | Publica ou agenda um post. | `tipo`* (`IMAGE`: 1 imagem; `CAROUSEL`: 2 a 10 itens; `REELS`: 1 vídeo), `urls`*, `legenda`, `agendarPara` (omitir = agora), `confirmadoPeloUsuario`*, `reelDeTeste` (`NAO` padrão, `MANUAL`, `AUTOMATICO`; só `REELS`), `previaId` (obrigatório na prática) | `id`, `tipo`, `status`, `emProcessamento`, `reconciliacao`, `proximaReconciliacaoEm`, `agendadoPara`, `publicadoEm`, `idPostInstagram`, `reelDeTeste`, `itens`, `legenda` (120 caracteres), `ultimoErro`. | **Escrita sensível** | `lilifunnels:publish` | **O post fica visível ao público** no Instagram, agora ou no horário agendado. | Recusada sem prévia, com prévia de outra conta ou vencida, ou com imagens, ordem ou legenda diferentes da prévia. Endereços em `https`. Legenda até 2200 caracteres, máx. 5 hashtags. `agendarPara` no passado é recusado. |
| `listar_publicacoes` | Últimas publicações agendadas ou feitas pelo Lilifunnels. | nenhuma | Até 30 itens com os mesmos campos de `publicar_instagram`. `status`: `SCHEDULED`, `PROCESSING`, `RETRY`, `PUBLISHING`, `PUBLISHED`, `UNKNOWN`, `FAILED`, `CANCELLED`. | Leitura | nenhum | nenhum | `UNKNOWN` e `PUBLISHING` = resultado ainda não confirmado pelo Instagram. **Não publicar de novo.** |
| `cancelar_publicacao` | Cancela uma publicação agendada que ainda não saiu. | `publicacaoId`*, `confirmadoPeloUsuario`* | O resumo da publicação, com `status` `CANCELLED`. | **Escrita sensível** | `lilifunnels:publish` | O post agendado não será publicado. Uma automação ligada a ele fica sem post. | Recusada se a publicação já está em processamento. |
| `responder_comentario` | Responde publicamente a um comentário de um post da conta. | `comentarioId`* (só números), `mensagem`* (até 2200 caracteres), `confirmadoPeloUsuario`* | `id` da resposta. | **Escrita sensível** | `lilifunnels:publish` | **A resposta fica visível no Instagram.** | Erro se a Meta não confirmar a resposta. |

## 4. Automações

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `listar_automacoes` | Automações da conta. | nenhuma | Até 100 automações, com configuração, status e passos. | Leitura | nenhum | nenhum | Máx. 100. |
| `consultar_automacao` | Uma automação pelo id. | `automacaoId`* | Configuração e passos. | Leitura | nenhum | nenhum | Só automações da própria conta. |
| `criar_automacao` | Cria um fluxo ou uma campanha, no mesmo formato do painel. | `configuracao`* (objeto: `nome`, `ativa`, `tipoAutomacao` `FLUXO` ou `CAMPANHA`, `tipoCanal` `EMAIL`, `INSTAGRAM`, `WHATSAPP` ou `SEQUENCIA`, gatilho e `passos`), `confirmadoPeloUsuario`* | A automação criada. | **Escrita sensível** | `lilifunnels:manage` | Com `ativa=true`, **pode começar a enviar** e-mails, respostas públicas e mensagens no Direct. Com `ativa=false`, cria rascunho. | `FLUXO` usa `idListaGatilho`, `idTagGatilho` ou gatilho do Instagram (comentário aceita `mediaIds`, `qualquerPublicacao` ou `publicacoesAgendadas`). `CAMPANHA` exige `dataInicio`; `horaInicio` (`HH:mm`) é no horário de Brasília. Valida passos, modelos, listas, tags e o limite do plano: cada automação criada ocupa uma vaga, e a criação é recusada quando o limite foi atingido. Resposta a comentário só aceita `modo` `PUBLICA` ou `PRIVADA`, e botão só aceita `acao` `ABRIR_URL` ou `POSTBACK`. Direct e e-mail cabem na mesma automação, com `tipoCanal` `SEQUENCIA` e um passo `ACAO` (`idTemplate`) depois da captura do e-mail. O formato completo de `configuracao` e de cada tipo de passo vem do esquema que o conector publica: a confirmar campo a campo. |
| `editar_automacao` | Edita uma automação ou campanha existente. | `automacaoId`*, `alteracoes` (só os campos que mudam: `nome`, `idListaGatilho`, `ativa`, `tipoCanal`, `dataInicio`, `horaInicio`, `dataLead`, `filtroTags`, `idTagGatilho`, `isCupom`, `cupom`), `passos` (lista **completa**, mantendo os ids), `confirmadoPeloUsuario`* | A automação atualizada. | **Escrita sensível** | `lilifunnels:manage` | Altera o que já está valendo. Campanha ativa com data e hora já passadas **dispara no minuto seguinte**. | `tipoAutomacao` não muda. Campanha já disparada não pode ser editada. |
| `alterar_status_automacao` | Ativa ou pausa um fluxo, ou cancela uma campanha antes do disparo. | `automacaoId`*, `ativa`*, `confirmadoPeloUsuario`* | A automação atualizada. | **Escrita sensível** | `lilifunnels:manage` | Ativar **pode iniciar envios**. Pausar interrompe respostas e envios futuros. | Se o disparo já começou, o cancelamento é recusado. Repetir o mesmo status não reenvia. |

O resultado das automações do Instagram (quem interagiu e quantos viraram lead) vem de `contatos_instagram`, na seção 2.

## 5. E-mail

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `status_dominio_email` | Domínios de envio de e-mail da conta. | nenhuma | Por domínio: domínio, remetente, status (`PENDING_DNS`, `VERIFYING`, `READY`, `FAILED`) e se está verificado; `prontoParaEnviar` e `linkConfiguracao`. | Leitura | nenhum | nenhum | `prontoParaEnviar=false`: a conta não pode enviar campanhas. Configuração em https://www.lilifunnels.com/settings/domains. |
| `listar_templates_email` | Modelos de e-mail da conta. | nenhuma | Até 100 modelos, com id, assunto e conteúdo. | Leitura | nenhum | nenhum | Máx. 100. |
| `criar_template_email` | Cria um modelo de e-mail. | `template`* (`titulo`*, `subject`*, `bodyTemplate`*, `html`, `formato` `HTML` ou `TEXT`, `idLista`), `confirmadoPeloUsuario`* | O modelo criado, com o id. | Escrita | `lilifunnels:manage` | Grava o modelo. **Não envia nada.** | — |
| `atualizar_template_email` | Substitui o conteúdo de um modelo, mantendo o id. | `templateId`*, `template`* (completo: `titulo`, `subject`, `bodyTemplate`, `html`, `formato`, `destinationUrlTemplate`, `idLista`), `confirmadoPeloUsuario`* | O modelo atualizado. | **Escrita sensível** | `lilifunnels:manage` | Muda os próximos envios de **todas** as automações e campanhas que usam o modelo. E-mails já enviados não mudam. | Enviar o modelo completo. |
| `agendar_campanha_email` | Agenda o envio de um modelo para uma lista. | `nome`*, `listaId`*, `templateId`*, `agendarPara`* (sempre no futuro), `confirmadoPeloUsuario`* | A automação (campanha) criada. | **Escrita sensível** | `lilifunnels:manage` | **Envia e-mail aos contatos da lista** no horário. E-mails enviados não podem ser recolhidos. | Exige domínio verificado (`status_dominio_email`). Respeita os limites de envio e o descadastro. Pode ser pausada com `alterar_status_automacao` antes do disparo. |
| `metricas_campanhas` | Resultado dos envios. | `dataInicio`, `dataFim`, `campanhaId` | Por canal (`EMAIL`, `WHATSAPP`): enviados, entregues, aberturas e cliques. | Leitura | nenhum | nenhum | Período máx. de 366 dias. Ausência de abertura não prova que não houve leitura. |

## 6. YouTube

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `perfil_youtube` | Canal conectado. | nenhuma | id, título, @, descrição, país, inscritos (se públicos), visualizações totais e número de vídeos. Sem canal: `conectado=false`, `motivo`, `linkConexao`. | Leitura | nenhum | nenhum | — |
| `listar_videos_youtube` | Vídeos mais recentes do canal. | `limite` (padrão 25, máx. 50) | Título, data, duração em segundos, `provavelShort`, privacidade, visualizações, curtidas, comentários, miniatura, link e começo da descrição. | Leitura | nenhum | nenhum | — |
| `metricas_canal_youtube` | Métricas do canal no período. | `dataInicio`, `dataFim` | Visualizações, minutos assistidos, duração e porcentagem média assistida, curtidas, comentários, compartilhamentos, inscritos ganhos e perdidos, adições a playlists; série diária, 10 melhores vídeos e divisão por tipo de conteúdo. | Leitura | nenhum | nenhum | Dados com 2 a 3 dias de atraso. Métrica ausente = sem dado. |
| `metricas_video_youtube` | Métricas de um vídeo no período. | `videoId`*, `dataInicio`, `dataFim` | As do canal, mais a curva de retenção, origens de tráfego e série diária. | Leitura | nenhum | nenhum | — |
| `publico_youtube` | Público do canal no período. | `dataInicio`, `dataFim` | Idade e gênero (porcentagem), países, dispositivos e inscritos × não inscritos. | Leitura | nenhum | nenhum | — |
| `trafego_youtube` | De onde vem a audiência. | `dataInicio`, `dataFim`, `videoId` (omitir = canal todo) | Origens de tráfego, termos de busca, vídeos que indicaram e sites externos. | Leitura | nenhum | nenhum | — |
| `comentarios_youtube` | Comentários principais de um vídeo do canal. | `videoId`*, `limite` (padrão 50, máx. 100) | Texto, curtidas, número de respostas e data. Não identifica quem comentou. | Leitura | nenhum | nenhum | — |
| `pesquisar_canal_youtube` | Dados públicos de outro canal. | `handle`*, `limiteVideos` (padrão 25, máx. 50) | Título, descrição, inscritos (se públicos), visualizações totais, número de vídeos e vídeos recentes com visualizações, curtidas, comentários e duração. | Leitura | nenhum | Consulta dados públicos de outro canal. | — |
| `listar_automacoes_youtube` | Automações de comentário do YouTube. | nenhuma | Palavras, respostas, vídeos, status, quantos comentários já foram respondidos e o último erro. | Leitura | nenhum | nenhum | — |
| `listar_envios_youtube` | Últimos envios de vídeo feitos pelo Lilifunnels. | nenhuma | Status (`PENDING`, `UPLOADING`, `DONE`, `FAILED`), horário agendado, link do vídeo e erro. | Leitura | nenhum | nenhum | — |
| `responder_comentario_youtube` | Responde publicamente a um comentário. | `comentarioId`*, `mensagem`* (até 2000 caracteres), `confirmadoPeloUsuario`* | Resultado da resposta (campos: a confirmar). | **Escrita sensível** | `lilifunnels:publish` | **A resposta fica visível no YouTube.** | Exige a permissão de comentários do YouTube na conexão do canal. |
| `criar_automacao_youtube` | Cria automação: quem comentar a palavra-chave recebe uma resposta pública sorteada. | `nome`, `palavrasChave`*, `respostas`* (1 a 5; 3 evitam repetição), `videoIds`, `todosVideos`, `ativa`, `confirmadoPeloUsuario`* | A automação criada (campos: a confirmar). | **Escrita sensível** | `lilifunnels:manage` | Com `ativa=true`, **passa a responder comentários publicamente**. | O YouTube não tem mensagem privada: o link vai no texto. Vale só para comentários feitos depois da criação. Verificação a cada ~10 min. Limite diário de respostas. |
| `alterar_status_automacao_youtube` | Ativa ou pausa uma automação de comentário. | `automacaoId`*, `ativa`*, `confirmadoPeloUsuario`* | A automação atualizada (campos: a confirmar). | **Escrita sensível** | `lilifunnels:manage` | Ativar retoma as respostas públicas; pausar interrompe. | Comentários feitos durante a pausa não são respondidos depois. |
| `publicar_youtube` | Envia um vídeo ou Short e publica agora ou agenda. | `videoUrl`* (`.mp4` ou `.mov`, no Lilifunnels), `titulo`* (até 100 caracteres, sem `<` ou `>`), `descricao` (até 5000), `tags` (até 500 caracteres no total), `privacidade` (`public` padrão, `unlisted`, `private`), `agendarPara`, `thumbnailUrl` (JPEG ou PNG, 1280x720), `paraCriancas`*, `conteudoSintetico`, `notificarInscritos` (padrão `true`), `categoriaId` (padrão 22), `confirmadoPeloUsuario`* | Resultado do envio (campos: a confirmar); o andamento aparece em `listar_envios_youtube`. | **Escrita sensível** | `lilifunnels:publish` | **O vídeo fica visível ao público** e, por padrão, os inscritos são avisados. | O envio roda em segundo plano. Short = vídeo vertical de até 3 minutos. Miniatura exige canal verificado. Enquanto o aplicativo estiver em auditoria no YouTube, os vídeos ficam privados. Exige a permissão de envio do YouTube. |

## 7. TikTok (a confirmar em produção)

| Ferramenta | O que faz | Entradas | Saídas | Classe | Escopo extra | Efeitos colaterais | Limites e erros próprios |
|---|---|---|---|---|---|---|---|
| `perfil_tiktok` | Conta conectada. | nenhuma | @, nome, bio, foto, selo de verificação, se é conta comercial, seguidores, seguindo, curtidas totais e número de vídeos. Sem conta: `conectado=false`, `motivo`, `linkConexao`. | Leitura | nenhum | nenhum | — |
| `listar_videos_tiktok` | Vídeos mais recentes. | `limite` (padrão 20, máx. 60) | Legenda, data, duração, visualizações, curtidas, comentários, compartilhamentos, salvos, alcance, tempo total e médio assistido, taxa de quem assistiu até o fim, miniatura e link. | Leitura | nenhum | nenhum | Métrica ausente = sem dado ou permissão não concedida. |
| `metricas_conta_tiktok` | Métricas da conta no período. | `dataInicio`, `dataFim` | Visualizações, visitas ao perfil, curtidas, comentários, compartilhamentos, cliques no link da bio, seguidores ganhos e perdidos e a série diária. | Leitura | nenhum | nenhum | Últimos 60 dias. Atraso de 24 a 48 h. |
| `metricas_video_tiktok` | Métricas de um vídeo desde a publicação. | `videoId`* | As de `listar_videos_tiktok`, mais novos seguidores, visitas ao perfil, origens das visualizações, países, gênero e curva de retenção. | Leitura | nenhum | nenhum | — |
| `publico_tiktok` | Público da conta. | `dataInicio`, `dataFim` | Idade, gênero, países e cidades dos seguidores e a média de seguidores ativos por hora (em UTC). | Leitura | nenhum | nenhum | Horas em UTC. |
| `comentarios_tiktok` | Comentários principais de um vídeo. | `videoId`*, `limite` (padrão 30, máx. 90) | Texto, curtidas, número de respostas, data e se é do próprio perfil. Não identifica quem comentou. | Leitura | nenhum | nenhum | — |
| `listar_automacoes_tiktok` | Automações de comentário do TikTok. | nenhuma | Palavras, respostas, vídeos, status, quantos comentários já foram respondidos e o último erro. | Leitura | nenhum | nenhum | — |
| `configuracoes_publicacao_tiktok` | Regras da conta antes de publicar. | nenhuma | Privacidade da conta e duração máxima de vídeo. | Leitura | nenhum | nenhum | — |
| `listar_publicacoes_tiktok` | Últimas tentativas de publicação. | nenhuma | As 30 últimas tentativas (campos: a confirmar). | Leitura | nenhum | nenhum | — |
| `consultar_publicacao_tiktok` | Status de uma publicação. | `requestId`* | Status e `postIds` quando publicado. | Leitura | nenhum | nenhum | Os ids podem levar 3 minutos para aparecer. |
| `responder_comentario_tiktok` | Responde publicamente a um comentário. | `videoId`*, `comentarioId`*, `mensagem`* (até 150 caracteres), `confirmadoPeloUsuario`* | Resultado da resposta (campos: a confirmar). | **Escrita sensível** | `lilifunnels:publish` | **A resposta fica visível no TikTok.** | Exige a permissão de comentários do TikTok. |
| `criar_automacao_tiktok` | Cria automação: quem comentar a palavra-chave recebe uma resposta pública sorteada. | `nome`, `palavrasChave`*, `respostas`* (1 a 5, até 150 caracteres cada), `videoIds` (até 20), `todosVideos`, `ativa`, `confirmadoPeloUsuario`* | A automação criada (campos: a confirmar). | **Escrita sensível** | `lilifunnels:manage` | Com `ativa=true`, **passa a responder comentários publicamente**. | Só resposta pública (sem mensagem privada). Com `todosVideos`, vigia os 10 vídeos mais recentes. Verificação a cada ~10 min. Limite diário de respostas. |
| `alterar_status_automacao_tiktok` | Ativa ou pausa uma automação de comentário. | `automacaoId`*, `ativa`*, `confirmadoPeloUsuario`* | A automação atualizada (campos: a confirmar). | **Escrita sensível** | `lilifunnels:manage` | Ativar retoma as respostas públicas; pausar interrompe. | Comentários feitos durante a pausa não são respondidos depois. |
| `publicar_tiktok` | Publica um vídeo da biblioteca ou envia um rascunho para a caixa de entrada do TikTok. | `pedido`* (`requestId` único, `videoUrl`, `legenda`, `marcaPropria`, `parceriaPaga`, `conteudoIa`, `desativarComentarios`, `desativarDueto`, `desativarStitch`, `rascunho`), `confirmadoPeloUsuario`* | Status do pedido (`SUBMITTED` ainda não é publicado; `UNKNOWN` pede conferência no TikTok). Demais campos: a confirmar. | **Escrita sensível** | `lilifunnels:publish` | **O vídeo fica visível ao público**, ou vai como rascunho para o usuário concluir no app. | Exige aprovação do vídeo, da legenda e das opções de marca própria, parceria paga e conteúdo de IA. O mesmo `requestId` repete o pedido sem duplicar. O endereço do vídeo precisa ser da empresa e de um domínio verificado no TikTok. MP4, MOV ou WebM de até 1 GB. |

## Resumo por classificação

| Classe | Quantidade | Ferramentas |
|---|---|---|
| Leitura | 42 | Todas as de consulta das seções 1, 2, 4, 5, 6 e 7, mais `listar_midias` e `listar_publicacoes`. |
| Escrita | 5 | `renderizar_arte`, `previsualizar_post`, `preparar_upload_midia`, `criar_template_email`, `criar_lista` |
| Escrita sensível | 16 | `publicar_instagram`, `cancelar_publicacao`, `responder_comentario`, `criar_automacao`, `editar_automacao`, `alterar_status_automacao`, `atualizar_template_email`, `agendar_campanha_email`, `responder_comentario_youtube`, `criar_automacao_youtube`, `alterar_status_automacao_youtube`, `publicar_youtube`, `responder_comentario_tiktok`, `criar_automacao_tiktok`, `alterar_status_automacao_tiktok`, `publicar_tiktok` |

Com a conexão **somente leitura** (`lilifunnels:read`), as 42 ferramentas de leitura funcionam e as 21 de escrita são recusadas.

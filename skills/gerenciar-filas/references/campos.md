<!-- GERADO de backend/src/mcp/guides/queueCatalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# O que uma fila tem

Cada seção é um recurso de uma fila de atendimento. “Campo” é o nome usado em `create_queue` e `update_queue`; no resultado de `get_queue`, as filas ligadas e a integração vêm com id e nome. O que o assistente só mostra é alterado no app da Zely ou, no caso dos atendentes, pelas ferramentas de usuários.

## Nome

Campo: `name`. Pelo assistente: altera.

Nome da fila, como aparece para os atendentes e nos relatórios.

**Regra:** Único na empresa. De 2 a 50 caracteres.

## Cor

Campo: `color`. Pelo assistente: altera.

Cor que identifica a fila nas conversas e nos painéis.

**Regra:** Formato #RRGGBB (ex.: #2563EB). Única na empresa: duas filas não podem ter a mesma cor.

**Cuidados:**
- Antes de escolher, veja as cores já usadas em list_queues; uma cor repetida é recusada.

## Horário de atendimento

Campo: `schedules`. Pelo assistente: altera.

Os dias e horários em que a fila atende. Fora deles, a conversa vai para a fila de fora do horário (outOfHoursQueueId), se houver.

**Regra:** Os sete dias (monday a sunday), cada um com open true ou false; um dia aberto tem startTime e endTime em HH:mm. endTime menor que startTime: o horário vira a noite e vale até a manhã seguinte. Para o dia inteiro, use 00:00 a 23:59.

**Cuidados:**
- Nos minutos exatos de abertura e de fechamento a fila conta como fechada: das 08:00 às 18:00 ela atende de 08:01 a 17:59. Por isso duas filas que se revezam (uma até as 18:00, outra a partir das 18:00) deixam esses minutos sem fila, e um dia de 00:00 a 23:59 fica fechado na virada.
- Todos os dias com open false: a fila fica fechada até algum dia voltar a abrir, e o tempo de espera de quem está nela para de contar. Serve para um recesso.
- Enviar schedules troca a semana inteira: leia o horário atual com get_queue e altere só os dias pedidos.
- Uma fila criada sem schedules recebe o horário padrão do app: segunda a sexta das 08:00 às 18:00, sábado das 08:00 às 12:00, domingo fechado.
- Um horário que vira a noite cobre a manhã do dia seguinte mesmo que esse dia esteja fechado, e também a madrugada do próprio dia: com 22:00 às 06:00 na sexta, a fila atende na sexta até as 06:00, fecha, e volta das 22:00 até as 06:00 de sábado.

## Fuso horário

Campo: `timezone`. Pelo assistente: altera.

Fuso em que o horário de atendimento é lido. Sem fuso definido, vale o de Brasília (America/Sao_Paulo).

**Regra:** Um destes: America/Noronha, America/Sao_Paulo, America/Manaus, America/Rio_Branco.

## Fila de fora do horário

Campo: `outOfHoursQueueId`. Pelo assistente: altera.

Outra fila da empresa que recebe a conversa quando esta fila está fechada. Em geral é a fila em que um agente de IA atende à noite e no fim de semana.

**Regra:** ID de uma fila da empresa (os de list_queues), diferente desta e sem formar ciclo.

**Cuidados:**
- A fila de fora do horário também tem horário próprio: se ela estiver fechada no mesmo momento, a conversa fica sem fila. Deixe-a aberta no período em que a fila principal fecha.
- Sem fila de fora do horário, a conversa que chega com a fila fechada fica sem fila.

## Mensagem fora do horário

Campo: `outOfHoursMessage`. Pelo assistente: altera.

Texto enviado ao cliente que espera atendimento com a fila fechada: quando ele escreve, quando o agente de IA passa a conversa para esta fila e quando a fila fecha com ele esperando, se ele escreveu ou chegou à equipe nos últimos 30 minutos antes do fechamento. Vai uma vez por conversa a cada período fechado. {{opensAt}} vira a próxima abertura (por exemplo, “amanhã às 7h”). Só é enviado nas empresas em que a Zely ativou o horário de atendimento nos tempos; nas outras, o texto fica guardado sem efeito.

**Regra:** Vazio: nenhuma mensagem é enviada. No máximo 1000.

**Cuidados:**
- Não vai para grupos, Instagram nem o chat do site, nem para quem já está sendo atendido por uma pessoa desde o fechamento.
- Com todos os dias fechados não há próxima abertura: {{opensAt}} vira “em breve”.
- Não conta como resposta: o cliente continua esperando.

## Tolerância no fechamento

Campo: `closingGraceMinutes`. Pelo assistente: altera.

Minutos depois do fechamento para a equipe terminar o que já estava em atendimento. Durante eles, quem chegou antes do fechamento ainda não recebe a mensagem fora do horário; quem chega depois recebe na hora. Não muda o horário da fila nem a contagem da espera.

**Regra:** Minutos inteiros. 0: sem tolerância. De 0 a 240.

## Novas conversas aguardam a abertura

Campo: `holdNewWhenClosed`. Pelo assistente: altera.

Com true, a conversa que chega às pessoas com a fila fechada fica aguardando a abertura: aparece separada, por ordem de chegada, e os atendentes não conseguem assumir nem responder antes disso. Administradores e supervisores conseguem. O que já estava em atendimento no fechamento não é afetado. Só tem efeito nas empresas em que a Zely ativou o horário de atendimento nos tempos.

**Regra:** true ou false. Sem valor definido, false.

**Cuidados:**
- Mudar a conversa para uma fila aberta libera o atendimento na hora.
- Uma resposta enviada pelo celular não é bloqueada.
- Com todos os dias fechados, a conversa aguarda até alguém abrir um dia: não há próxima abertura.

## Distribuição automática

Campo: `autoAssign`. Pelo assistente: altera.

Com isso ligado, cada conversa da fila em que o cliente espera vai automaticamente para um atendente da fila que esteja online, sem pausa e abaixo do limite. Só em filas sem IA.

**Regra:** true ou false. Sem valor definido, false. Com true, maxOpenPerUser é obrigatório e a fila precisa ter horário de atendimento (schedules).

**Cuidados:**
- Recebe quem tem menos conversas abertas; no empate, quem recebeu há mais tempo.
- Uma fila de fora do horário sem atendentes usada por mais de uma fila fica fora da distribuição: as conversas que chegam nela esperam alguém assumir.
- Com a fila fechada, sem ninguém online ou com todos no limite, a conversa espera na fila, e os atendentes continuam podendo assumi-la (a não ser que a fila use membersSeeOwnOnly).
- Só tem efeito nas empresas em que a Zely ativou a distribuição automática.

## Cada um vê só as próprias conversas

Campo: `membersSeeOwnOnly`. Pelo assistente: altera.

Com true, quem não pode atribuir conversas vê, abre e responde nesta fila apenas as conversas atribuídas a si; as que esperam ficam visíveis só para quem pode atribuir (administradores, supervisores). Vale com ou sem distribuição automática. Só em filas sem IA.

**Regra:** true ou false. Sem valor definido, false.

**Cuidados:**
- Sem distribuição automática, alguém que pode atribuir precisa entregar cada conversa: os atendentes não conseguem assumir.
- Vale também para quem não é da fila e chegaria à conversa pela própria conexão ou por um setor.
- Uma fila de fora do horário sem atendentes, usada por uma só fila, segue a opção dessa fila.
- Conversas sem fila não são afetadas.
- Só pode ser ligada nas empresas em que a Zely ativou a opção.

## Limite de conversas por pessoa

Campo: `maxOpenPerUser`. Pelo assistente: altera.

O máximo de conversas abertas que cada pessoa mantém, contando todas as filas. Obrigatório (1 a 50) quando a distribuição automática está ligada.

**Regra:** Número inteiro. Só vale para a distribuição automática: não impede ninguém de assumir uma conversa. De 1 a 50.

## Mensagem de espera

Campo: `waitingMessage`. Pelo assistente: altera.

Mensagem enviada uma vez ao cliente que entra na fila de espera porque ninguém está disponível. Aceita {{name}}. Vazio: nada é enviado.

**Regra:** Texto. Só é enviada em filas com distribuição automática, abertas. No máximo 1000.

**Cuidados:**
- Vai uma vez por conversa, cerca de um minuto depois de o cliente ficar na fila; quem é atendido antes disso não recebe.
- Não é enviada com a fila fechada: para isso existe a mensagem de fora do horário (outOfHoursMessage).
- Não conta como resposta: o cliente continua aguardando nos painéis e nas métricas.

## Fila de transbordo

Campo: `overflowQueueId`. Pelo assistente: altera.

Outra fila da empresa para onde a conversa vai quando o agente de IA desta fila passa o atendimento para pessoas. É o destino padrão ("atendente"); a integração pode ter outros, como um SAC (set_transfer_destinations).

**Regra:** ID de uma fila da empresa (os de list_queues), diferente desta e sem formar ciclo.

**Cuidados:**
- Só tem efeito em fila com integração (integrationId). Sem fila de transbordo, o agente não tem como devolver a conversa ao atendente: só pode passá-la para os destinos de transferência da integração, se houver.

## Encerramento automático

Campo: `expiresTicket`. Pelo assistente: altera.

Minutos sem nenhuma mensagem até a conversa ser encerrada sozinha. Sem valor definido, vale 12 horas (720). Em conexões com distribuição automática de filas, a conversa em que o cliente espera resposta só é encerrada depois de pelo menos 72 horas.

**Regra:** Número inteiro de minutos. De 1 a 43200.

**Cuidados:**
- Não existe “nunca encerrar”: o maior valor aceito são 30 dias (43200).
- Nas empresas em que a Zely ativou o horário de atendimento nos tempos, os minutos só correm com a fila aberta (720 são 12 horas abertas), e a conversa em que o cliente espera resposta não é encerrada por este limite: ela fecha depois de 5 dias de atendimento sem resposta, ou do número de dias definido nas configurações da empresa. Numa fila com todos os dias fechados, os minutos correm direto e o cliente que espera fica por 30 dias.
- Nessas empresas, uma fila de fora do horário sem atendentes usa o limite e o horário da fila principal dela.

## Limites de espera

Campo: `waitLimits`. Pelo assistente: altera.

Depois de quantos minutos a espera do cliente fica em atenção (warningMinutes) e crítica (criticalMinutes), contando só o tempo com a fila aberta. mode diz de onde vêm os limites: company segue os da empresa, custom usa os desta fila, off não marca nível nenhum nesta fila. Os níveis só aparecem nas empresas em que a Zely ativou o recurso; nas outras, o valor fica guardado sem efeito.

**Regra:** Com mode custom, os dois limites são obrigatórios: minutos inteiros de 1 a 1440, com warningMinutes menor que criticalMinutes. Com company ou off, os minutos desta fila são apagados.

**Cuidados:**
- Se a empresa não tem limites, uma fila em company também não tem: as esperas aparecem sem nível.
- Uma fila de fora do horário sem atendentes conta junto com a fila principal dela: valem os limites da principal, e os dela não têm efeito.

## Saudação da fila

Campo: `greetingMessage`. Pelo assistente: só mostra.

Texto enviado ao cliente quando um chatbot encaminha a conversa para esta fila e o bloco de encaminhamento não tem mensagem própria. Não aparece na tela da fila no app e não é alterado por aqui; vazio na maioria das filas.

## Ordem

Campo: `orderQueue`. Pelo assistente: só mostra.

Posição da fila entre as filas de uma mesma conexão: a de menor número vem primeiro. Não aparece na tela da fila no app e não é alterada por aqui; vazia na maioria das filas.

## Atendentes

Campo: `attendants`. Pelo assistente: só mostra.

Quem atende a fila. É o que decide quais conversas cada pessoa vê. Um usuário desativado continua na lista, com active falso, e não conta como atendente. Colocar ou tirar alguém de uma fila é gestão de usuários: use update_queue_members ou update_user.

## Conexões

Campo: `connections`. Pelo assistente: só mostra.

Os números (conexões) ligados à fila. Ligar ou desligar é feito por update_connection_queues (ou no app, em Conexões): quando nenhum chatbot encaminha a conversa, as conversas novas daquele número entram na primeira fila ligada a ele. A ligação não muda quem enxerga as conversas: os atendentes da fila veem as conversas que estão na fila.

## Integração (agente de IA)

Campo: `integrationId`. Pelo assistente: altera.

A integração que atende as conversas da fila antes das pessoas: em geral um agente de IA, às vezes um robô externo (webhook, n8n, Typebot). list_integrations mostra as da empresa. Quando o agente passa a conversa para pessoas, ela vai para a fila de transbordo (overflowQueueId) ou para um dos destinos de transferência da integração (set_transfer_destinations).

**Regra:** ID de uma integração da empresa que possa ser escolhida (assignable em list_integrations). Em update_queue, null tira a integração da fila.

**Cuidados:**
- Uma integração costuma ser usada por várias filas (uma fila de IA por atendente). Os destinos de transferência são da integração: valem para todas as filas que a usam.
- Alguns agentes de IA foram ligados pela Zely a uma fila específica: esses não podem ser colocados, trocados nem tirados por aqui (assignable falso).
- Uma fila que é destino de transferência de alguma integração não pode receber integração: o agente passaria a conversa para outro agente.
- Fila com integração e sem fila de transbordo: o agente não consegue devolver a conversa ao atendente.

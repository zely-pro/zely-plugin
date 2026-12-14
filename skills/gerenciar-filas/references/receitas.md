# Receitas para filas

Cada receita diz o que ler, o que confirmar e o que chamar. Os nomes dos campos estão em [campos.md](campos.md).

## Criar uma fila com horário e atendentes

Pedido típico: “Crie a fila Financeiro, de segunda a sexta das 8h às 18h, com a Ana e o João.”

1. `list_queues`: confira que o nome não existe e escolha uma cor que nenhuma fila usa.
2. `list_users`: ache os IDs das pessoas. Mais de uma com o mesmo nome: pergunte qual.
3. `create_queue` com `name`, `color` e `schedules` (os sete dias; os que não abrem com `open` falso).
4. `update_queue_members` com `addUserIds`.
5. Se o pedido diz por qual número a fila atende: `update_connection_queues` com `addQueueIds` (receita abaixo).
6. Diga o que criou, a cor escolhida e os `warnings`. Em geral: não há fila de fora do horário.

Sem o horário no pedido, crie sem `schedules`: a fila recebe o horário padrão, e você diz qual é.

## Mudar o horário de uma ou de várias filas

1. `list_queues` e, para cada fila envolvida, `get_queue`.
2. Monte o horário novo a partir do atual, mudando só os dias pedidos.
3. Mostre uma tabela com antes e depois por fila e espere a confirmação. Diga que vale para toda semana, não só para a próxima data.
4. `update_queue` em cada fila, só com `schedules`.
5. Leia os `warnings`: com menos horas abertas, mais conversas caem fora do horário.

## Atendimento fora do horário

O que acontece com a conversa que chega com a fila fechada depende de `outOfHoursQueueId`:

- **Sem fila de fora do horário:** a conversa fica sem fila até alguém tratá-la.
- **Com fila de fora do horário:** a conversa vai para ela. É onde costuma ficar um agente de IA ou o plantão.

Para montar:

1. Crie (ou escolha) a fila que atende fora do horário. Deixe-a aberta no período em que a principal fecha: o mais simples é abrir os sete dias de 00:00 a 23:59, com folga em relação ao horário da principal (os minutos exatos de abertura e de fechamento de uma fila contam como fechados).
2. `update_queue` na fila principal com `outOfHoursQueueId`.
3. Se a fila de fora do horário deve ser atendida por um agente de IA, coloque-o nela (receita “Colocar um agente de IA numa fila”).
4. Confira os `warnings` das duas filas.

## Colocar um agente de IA numa fila

Pedido típico: “Coloque o agente Concierge na fila da Taissa, e quando ele não resolver, volta para ela.”

O jeito comum na Zely é ter duas filas por atendente: a fila de pessoas (“Taissa”) e a fila de IA (“Taissa I.A”), em que o agente atende e a atendente acompanha. A atendente fica nas duas.

1. `list_integrations`: ache o agente. Só os com `assignable` verdadeiro podem ser escolhidos; os outros foram ligados pela Zely e mudam com o suporte.
2. `list_queues`: ache ou crie a fila de pessoas.
3. `create_queue` (ou `update_queue`) na fila de IA com `integrationId` do agente e `overflowQueueId` da fila de pessoas. Sem fila de transbordo, o agente não consegue devolver a conversa.
4. `update_queue_members` para colocar a atendente na fila de IA, se ela ainda não estiver.
5. Ligue a fila de IA ao número dela com `update_connection_queues`, ou confira que um chatbot manda as conversas para lá.
6. Diga o que montou e leia os `warnings`.

Para tirar o agente de uma fila: `update_queue` com `integrationId` null.

## Agente de IA que passa a conversa para mais de uma fila (SAC)

Pedido típico: “Quando o cliente reclamar, o agente manda para o SAC; o resto volta para a atendente.”

O agente sempre tem o destino padrão: a fila de transbordo de cada fila de IA (a atendente do cliente). Os destinos extras, como o SAC, são da integração e valem para todas as filas que a usam.

1. `list_integrations`: veja a integração, as filas que a usam e os destinos atuais.
2. `list_queues`: ache ou crie a fila do SAC. Ela é atendida por pessoas: sem integração, com atendentes e horário.
3. Monte a lista completa: os destinos atuais que ficam, mais o novo. Cada um tem `key` (curta, sem acento, por exemplo sac), `label` (o nome que a equipe vê), `description` (quando o agente deve usar: “reclamações, trocas, devoluções e cancelamentos”) e `queueId`.
4. Mostre a lista como vai ficar e espere a confirmação: muda na hora o que o agente faz em todas as filas dele.
5. `set_transfer_destinations` com a lista inteira. Para mudar quando o agente volta para a atendente, envie também `defaultDescription`.
6. Leia os `warnings`: fila de destino sem atendentes, ou fila de IA sem fila de transbordo.

## Fila que passa a conversa para outra (transbordo)

`overflowQueueId` é para onde vai a conversa quando o agente de IA da fila passa o atendimento para pessoas. Só tem efeito em fila com integração.

1. `get_queue` na fila com o agente: confira `integration`.
2. `update_queue` com `overflowQueueId` da fila de pessoas.
3. Confira que a fila de pessoas tem atendentes e horário.

## Ligar uma fila a um número (conexão)

Pedido típico: “As conversas do número da loja vão para a fila Vendas.”

1. `get_workspace`: ache o ID da conexão (em connections). `list_queues`: ache a fila.
2. Para ver o que já está ligado, `get_queue` mostra as conexões de cada fila.
3. Mostre o que muda (quais filas ficam no número) e espere a confirmação: as conversas novas do número passam a entrar nessas filas na hora (quando nenhum chatbot as encaminha).
4. `update_connection_queues` com `whatsappId` e `addQueueIds` (e `removeQueueIds`, se alguma fila sai).
5. Recusado por falta de saudação: o número ficaria com mais de uma fila, e é a saudação que pede ao cliente para escolher. Ela é configurada no app, em Conexões; ou ligue uma fila só.
6. Recusado por distribuição: o número distribui por setor ou rodízio, e as filas dessa distribuição são escolhidas no app, em Conexões.

## Trocar as pessoas de uma fila

1. `get_queue` para ver quem atende hoje.
2. Mostre quem entra e quem sai e espere a confirmação: quem sai deixa de ver as conversas da fila na hora.
3. `update_queue_members` com `addUserIds` e `removeUserIds`. As outras filas de cada pessoa não mudam.

## O que não dá para fazer por aqui

| Pedido | Onde é feito |
|---|---|
| Mensagem de saudação, distribuição por setor ou rodízio e chatbot de um número | No app, em Conexões |
| Criar ou configurar um agente de IA | Com a Zely (os agentes são preparados por ela) |
| Criar ou configurar uma integração webhook, n8n ou Typebot | No app, em Integrações |
| Excluir uma fila | No app, em Filas |
| Setores (equipes e carteira de contatos) | No app, em Setores |

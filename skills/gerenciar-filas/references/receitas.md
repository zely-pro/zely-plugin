# Receitas para filas

Cada receita diz o que ler, o que confirmar e o que chamar. Os nomes dos campos estão em [campos.md](campos.md).

## Criar uma fila com horário e atendentes

Pedido típico: “Crie a fila Financeiro, de segunda a sexta das 8h às 18h, com a Ana e o João.”

1. `list_queues`: confira que o nome não existe e escolha uma cor que nenhuma fila usa.
2. `list_users`: ache os IDs das pessoas. Mais de uma com o mesmo nome: pergunte qual.
3. `create_queue` com `name`, `color` e `schedules` (os sete dias; os que não abrem com `open` falso).
4. `update_queue_members` com `addUserIds`.
5. Diga o que criou, a cor escolhida e os `warnings`. Em geral: falta ligar a fila a uma conexão (no app, em Conexões) e não há fila de fora do horário.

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
3. Se a fila de fora do horário deve ser atendida por um agente de IA, diga que ele é escolhido no app, na tela da fila.
4. Confira os `warnings` das duas filas.

## Fila que passa a conversa para outra (transbordo)

`overflowQueueId` é para onde vai a conversa quando o agente de IA da fila passa o atendimento para pessoas. Só tem efeito em fila com agente de IA.

1. `get_queue` na fila com o agente: confira `aiAgent`.
2. `update_queue` com `overflowQueueId` da fila de pessoas.
3. Confira que a fila de pessoas tem atendentes e horário.

## Trocar as pessoas de uma fila

1. `get_queue` para ver quem atende hoje.
2. Mostre quem entra e quem sai e espere a confirmação: quem sai deixa de ver as conversas da fila na hora.
3. `update_queue_members` com `addUserIds` e `removeUserIds`. As outras filas de cada pessoa não mudam.

## O que não dá para fazer por aqui

| Pedido | Onde é feito |
|---|---|
| Ligar a fila a um número (conexão) | No app, em Conexões |
| Escolher ou trocar o agente de IA da fila | No app, na tela da fila |
| Excluir uma fila | No app, em Filas |
| Setores (equipes e carteira de contatos) | No app, em Setores |

# Ordem de execução

Cada passo usa os IDs devolvidos pelos anteriores. Leia os `warnings` de cada resultado e guarde-os para o relatório.

## 1. Filas de pessoas

`create_queue` para cada área nova, com `name`, `color` (uma que nenhuma fila use) e `schedules`. Uma fila que já existe e muda: `update_queue` só com os campos que mudam.

## 2. Filas de fora do horário e de IA

Elas apontam para as filas do passo 1, por isso vêm depois.

- Fila de fora do horário: `create_queue` aberta no período em que as outras fecham; depois `update_queue` nas filas de pessoas com `outOfHoursQueueId`.
- Fila de IA: `create_queue` com `integrationId` do agente e `overflowQueueId` da fila de pessoas para onde ele devolve a conversa. No padrão “uma fila de IA por atendente”, uma para cada pessoa.

## 3. Pessoas

- Quem ainda não está na Zely: `invite_user` com `name`, `email`, `profileId` (de `list_profiles`, só com `assignableHere` verdadeiro) e `queueIds`.
- Quem já existe: `update_queue_members` em cada fila, com `addUserIds`. No padrão por atendente, a pessoa entra na fila dela e na fila de IA dela.

## 4. Destinos do agente de IA

Quando o agente passa a conversa para mais de um lugar: `set_transfer_destinations` com `integrationId` e a lista completa em `destinations` (os atuais, de `list_integrations`, mais os novos). A fila de cada destino é de pessoas, sem agente.

## 5. Números

`update_connection_queues` com `whatsappId` (de `get_workspace`) e `addQueueIds`. Um número que fica com mais de uma fila precisa de saudação; recusado por isso, deixe para o app e siga.

## 6. Chatbot (quando a triagem for por chatbot)

Siga a habilidade criar-chatbot: `create_chatbot` e `save_chatbot_graph`, encaminhando para as filas criadas. Publicar e atribuir ao número fica para o app.

## 7. Conferência

`get_queue` em cada fila mexida: horário, atendentes, conexões, integração e transbordo como no plano. `list_integrations` para conferir os destinos.

## Se algo falhar

Pare, leia de novo o que a chamada deveria ter mudado (`get_queue`, `list_users`) e só então decida: corrigir o pedido e repetir, ou seguir e anotar no relatório. Nunca repita uma criação sem conferir antes que ela não aconteceu.

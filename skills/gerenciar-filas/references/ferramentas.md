<!-- GERADO de backend/src/mcp/tools/queues.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Ferramentas de filas

| Ferramenta | Nome | O que faz | Altera dados |
|---|---|---|---|
| `list_queues` | Listar filas | Lista as filas de atendimento da empresa com seus IDs: nome, cor, se está aberta agora (openNow), quantos atendentes ativos e quantas conexões tem. | não |
| `get_queue` | Ver uma fila | Retorna uma fila com tudo o que ela tem: horário de atendimento e fuso, fila de fora do horário, fila de transbordo, encerramento automático, atendentes, conexões e agente de IA. O horário devolvido pode ser alterado e enviado de volta a update_queue. | não |
| `create_queue` | Criar fila | Cria uma fila de atendimento na empresa. Ela passa a valer na hora: não existe rascunho. Sem schedules, recebe o horário padrão (segunda a sexta das 08:00 às 18:00, sábado das 08:00 às 12:00). A fila nasce sem atendentes e sem conexão: os atendentes entram por update_queue_members, e a conexão é ligada no app. O resultado traz em warnings o que funciona mas provavelmente não era a intenção (por exemplo, nenhum atendente ou nenhuma fila para fora do horário). | sim |
| `update_queue` | Alterar fila | Altera uma fila. Só os campos enviados mudam; os outros ficam como estão. A alteração vale na hora para as conversas. schedules substitui a semana inteira (get_queue devolve o horário atual no mesmo formato). Não muda atendentes (update_queue_members) nem conexões (no app). O resultado traz em warnings o que funciona mas provavelmente não era a intenção. | sim |

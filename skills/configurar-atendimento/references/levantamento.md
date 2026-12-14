# O que perguntar

Faça as perguntas de uma vez, numa lista curta, e só as que o pedido e as leituras não respondem. Para o que tiver um padrão razoável, escolha e diga o que escolheu.

## Áreas e filas

- Quais áreas atendem os clientes (por exemplo, Vendas, Suporte, Financeiro)? Cada área vira uma fila.
- Qual o horário de cada uma? Sem resposta, use o horário padrão da Zely (segunda a sexta das 8h às 18h, sábado das 8h às 12h) e diga.
- O que acontece fora do horário: a conversa espera, vai para um plantão ou para um agente de IA?

## Pessoas

- Quem atende cada fila? Para quem ainda não está na Zely: **nome completo, e-mail e perfil de acesso**. Sem os três confirmados, não convide.
- Alguém já cadastrado muda de fila? Confira em `list_users`.

## Números (conexões)

- Por quais números os clientes falam com a empresa, e cada número leva a quais filas?
- O número ainda não aparece em `get_workspace`: ele precisa ser conectado no app antes; a ligação com as filas fica para depois.
- Um número com mais de uma fila precisa de mensagem de saudação (que pede ao cliente para escolher) ou de um chatbot que faça a triagem. Pergunte qual dos dois a empresa prefere.

## Agente de IA (quando houver)

- Qual agente atende? Mostre os de `list_integrations` que podem ser escolhidos (`assignable`). A empresa não tem nenhum: os agentes são preparados pela Zely; siga sem ele e anote no relatório.
- O agente atende por atendente (uma fila de IA para cada pessoa, que devolve a conversa a ela) ou numa fila só?
- Além de devolver ao atendente, para onde mais ele pode passar a conversa, e quando (por exemplo, SAC para reclamações, trocas e cancelamentos)?

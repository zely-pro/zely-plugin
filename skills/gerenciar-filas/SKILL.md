---
name: gerenciar-filas
description: Use quando o usuário quiser criar, alterar, revisar ou entender uma fila de atendimento da Zely (horário de atendimento, fuso, fila de fora do horário, fila de transbordo, encerramento automático, quem atende a fila, agente de IA da fila), ligar uma fila a um número (conexão), colocar um agente de IA numa fila, definir para quais filas o agente de IA pode passar a conversa (por exemplo, um SAC), perguntar o que uma fila tem, como funciona o atendimento fora do horário, ou pedir um "setor" ou "departamento" de atendimento.
---

# Gerenciar filas na Zely

## O que é uma fila

Uma fila organiza o atendimento: cada conversa fica em uma fila, e as pessoas que atendem aquela fila veem e recebem as conversas dela. Uma empresa costuma ter uma fila por área (Vendas, Suporte, Financeiro).

- Uma fila tem: nome, cor, horário de atendimento e fuso, fila de fora do horário, fila de transbordo, encerramento automático, atendentes, conexões e, às vezes, um agente de IA. O que cada um faz, as regras e os cuidados estão em [references/campos.md](references/campos.md).
- **As alterações valem na hora.** Não existe rascunho de fila: o que você salva já muda para onde as conversas vão.
- **Você altera** nome, cor, horário, fuso, fila de fora do horário, fila de transbordo, encerramento automático, a integração (agente de IA) da fila e as conexões (números) ligadas a ela. **Continuam no app**, em **Conexões**: a mensagem de saudação da conexão, a distribuição por setor ou rodízio e o chatbot da conexão.
- **Agentes de IA e outras integrações não são criados por aqui.** `list_integrations` mostra os que a empresa já tem; os agentes de IA são preparados pela Zely, e as outras integrações (webhook, n8n, Typebot) são configuradas no app, em Integrações.
- **Quem atende a fila é gestão de usuários.** Colocar ou tirar atendentes usa `update_queue_members`, que depende de outra permissão (veja abaixo).

### “Setor” pode ser duas coisas

- Quando o usuário fala em setor ou departamento **de atendimento** (o lugar para onde a conversa vai, com horário e atendentes), é uma **fila**. Crie a fila e chame-a de fila na resposta: é em **Filas** que ele vai encontrá-la no app.
- A Zely também tem a tela **Setores**: equipes com seus membros e a carteira de contatos de cada uma. Isso não é fila. Se o pedido falar em carteira, contatos do setor, equipe de vendas ou importar setores, use a habilidade de setores (gerenciar-setores) e pergunte se ele também quer uma fila.
- Se não der para saber qual dos dois, pergunte antes de criar.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível** (`list_queues`, `get_workspace`): o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele da Zely. Sem isso você pode explicar como as filas funcionam, mas não ver nem alterar nada. Não responda como se tivesse consultado a empresa.
- **Faltam `create_queue`, `update_queue`, `set_transfer_destinations` e `update_connection_queues`:** a conexão foi autorizada sem permissão de alterar, ou antes de as filas poderem ser alteradas por aqui. Para resolver: remover a conexão da Zely no assistente, conectar de novo e, na tela de autorização da Zely, marcar **Permitir alterações**. A opção só aparece para quem pode gerenciar filas ou chatbots na Zely.
- **Só falta `update_connection_queues`:** o perfil do usuário na Zely não gerencia conexões. Crie e configure a fila e diga que a ligação com o número é feita no app, em Conexões.
- **Falta `list_integrations`:** o perfil do usuário na Zely não vê integrações. Sem ela você ainda vê a integração de cada fila em `get_queue`.
- **Falta `update_queue_members`:** a conexão não pode mexer em quem atende as filas. É outra opção da mesma tela: **Permitir gerenciar usuários**, que só aparece para quem gerencia usuários na Zely. Enquanto isso, crie ou altere a fila e diga que os atendentes precisam ser colocados no app, em Usuários.
- Em qualquer desses casos, diga com clareza que **nada foi alterado** e não tente outro caminho.

## Método de trabalho

1. **Leia antes.** `list_queues` mostra as filas, as cores já usadas e quem está aberta agora. Para alterar uma fila, leia-a com `get_queue`: o horário devolvido é o ponto de partida.
2. **Pergunte só o que muda o resultado** e o usuário não disse (qual fila, quais dias, quais pessoas). Para o resto, escolha e diga o que escolheu: a cor, o horário padrão, o fuso.
3. **Criar uma fila nova, com o pedido completo:** pode criar direto. Uma fila nova não muda nada do que já funciona.
4. **Alterar uma fila que existe, ou várias de uma vez:** mostre antes o que muda (antes e depois, por fila) e espere a confirmação. A mudança vale na hora para as conversas.
5. **Salve** com `create_queue` ou `update_queue`. Em `update_queue` envie só os campos que mudam. `schedules` vai sempre com os sete dias: copie o horário de `get_queue` e altere só os dias pedidos.
6. **Coloque os atendentes** com `update_queue_members`, pelos IDs de `list_users`. Se houver mais de uma pessoa com o nome citado, pergunte qual.
7. **Agente de IA na fila:** ache a integração em `list_integrations` (só as com `assignable` verdadeiro podem ser escolhidas) e salve `integrationId` na fila. Dê à fila de IA uma fila de transbordo (`overflowQueueId`): é para onde o agente devolve a conversa ao atendente.
8. **Destinos de transferência** (para onde mais o agente pode passar a conversa, como um SAC) são da integração, não da fila: valem para todas as filas que a usam. Leia os atuais em `list_integrations`, monte a lista nova a partir deles e salve com `set_transfer_destinations`.
9. **Ligue a fila ao número** com `update_connection_queues`, pelos IDs de conexão de `get_workspace`. Com mais de uma fila, a conexão precisa de mensagem de saudação (que pede ao cliente para escolher); sem ela, a ligação é recusada e a saudação é configurada no app.
10. **Leia os `warnings` do resultado para o usuário**, em palavras simples, e diga o que falta fazer no app.

Jeitos prontos de fazer os pedidos mais comuns: [references/receitas.md](references/receitas.md).

## Regras de segurança

- **Nunca invente um ID** de fila ou de usuário. Use os de `list_queues` e `list_users`.
- **Nunca tire um atendente que o usuário não pediu para tirar.** `removeUserIds` leva só quem ele citou. Quem sai de uma fila deixa de ver as conversas dela na hora.
- **Horário:** um dia aberto precisa de início e fim diferentes; para o dia inteiro use 00:00 a 23:59. Fim menor que o início vira a noite e vale até a manhã seguinte. Nos minutos exatos de abertura e de fechamento a fila conta como fechada: se uma conversa chegar exatamente às 18:00 em duas filas que se revezam nesse horário, nenhuma das duas está aberta.
- **Fila de fora do horário:** ela também tem horário próprio. Se estiver fechada quando a principal fecha, a conversa fica sem fila. Confira e avise.
- **`set_transfer_destinations` substitui a lista inteira.** Um destino que não for enviado deixa de existir. Envie sempre os atuais junto com o que muda, e mostre antes a lista como vai ficar: ela muda na hora o que o agente faz em todas as filas da integração.
- **Ligar uma fila a um número muda na hora para onde vão as conversas novas dele** (quando nenhum chatbot as encaminha). Não muda quem vê as conversas: os atendentes de uma fila veem as conversas que estão nela. Mostre antes quais filas ficam em cada número e espere a confirmação. Nunca desligue uma fila que o usuário não pediu.
- **A fila de um destino é atendida por pessoas.** Ela não pode ter integração, e uma fila que já é destino não pode receber um agente.
- **Não existe exclusão de fila por aqui.** Se o usuário pedir, diga que é feito no app, em Filas, e que conversas, chatbots e conexões podem apontar para ela.
- **Não diga que algo foi feito sem o resultado da ferramenta.** Se uma chamada for recusada, diga o motivo que veio na mensagem.

## Onde está cada coisa

| Preciso de | Leia |
|---|---|
| O que cada recurso da fila faz, as regras e os cuidados | [references/campos.md](references/campos.md) |
| Como montar um agente de IA com mais de um destino | [references/receitas.md](references/receitas.md) |
| Como fazer os pedidos mais comuns, passo a passo | [references/receitas.md](references/receitas.md) |
| As ferramentas de filas e o que cada uma faz | [references/ferramentas.md](references/ferramentas.md) |

Os arquivos `campos.md` e `ferramentas.md` são gerados a partir do servidor da Zely: o que está neles é o que o servidor aceita.

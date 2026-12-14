---
name: configurar-atendimento
description: Use quando o usuário quiser montar ou reorganizar o atendimento de uma empresa na Zely de uma vez (por exemplo, um cliente novo), juntando filas, horários, atendentes, convites, números (conexões), agente de IA e para onde o agente passa a conversa, ou pedir "configure o atendimento", "monte as filas e a equipe" ou "prepare a empresa para começar a atender".
---

# Configurar o atendimento de uma empresa na Zely

## Para que serve

Montar, em uma conversa, tudo o que uma empresa precisa para começar a atender: as filas com horário, quem atende cada uma, os números (conexões) que levam as conversas a elas e, quando houver, o agente de IA e os destinos para onde ele passa a conversa (por exemplo, um SAC).

Esta habilidade organiza o trabalho e a ordem. O detalhe de cada parte está nas habilidades de cada assunto: filas (gerenciar-filas), usuários (gerenciar-usuarios) e chatbots (criar-chatbot). Siga as regras de segurança delas também.

**Tudo vale na hora.** Não existe rascunho: uma fila criada, um convite enviado ou um número ligado a uma fila já mudam o atendimento. Por isso o plano é mostrado e confirmado antes da primeira alteração.

## O que fica no app da Zely

Diga isso no começo, para o usuário saber o que vai sobrar para ele:

- **Conectar um número** (ler o QR Code, o código de pareamento ou ligar a API oficial da Meta) e criar a conexão. Por aqui você liga filas a conexões que já existem.
- **Mensagem de saudação, distribuição por setor ou rodízio e chatbot de uma conexão.**
- **Publicar um chatbot** e atribuí-lo a uma conexão.
- **Criar ou configurar um agente de IA**: os agentes são preparados pela Zely; por aqui você escolhe um que a empresa já tem e define para onde ele passa a conversa.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível** (`get_workspace`): o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele da Zely. Sem isso, ajude a montar o plano, mas diga que nada foi feito na empresa.
- **Faltam `create_queue`, `update_queue`, `set_transfer_destinations` e `update_connection_queues`:** a conexão foi autorizada sem **Permitir alterações**. Remover a conexão da Zely no assistente, conectar de novo e marcar a opção na tela de autorização.
- **Faltam `invite_user` e `update_queue_members`:** falta **Permitir gerenciar usuários**, outra opção da mesma tela.
- **Só falta `update_connection_queues`:** o perfil do usuário não gerencia conexões. A ligação das filas com os números fica para o app.
- Faltando parte das ferramentas, monte o plano inteiro mesmo assim, faça o que der e deixe claro, no fim, o que ficou para o app e por quê.

## Método de trabalho

1. **Leia o que já existe.** `get_workspace` (conexões, filas, atendentes), `list_queues`, `list_users`, `list_profiles` e, se houver agente de IA no pedido, `list_integrations`. Empresa nova quase nunca está vazia: aproveite o que existe e não crie de novo.
2. **Levante o que falta**, de uma vez, com as perguntas de [references/levantamento.md](references/levantamento.md). Pergunte só o que muda o resultado e o usuário não disse; para o resto, escolha e diga o que escolheu (cores, horário padrão, fuso).
3. **Monte o plano** no formato de [references/plano.md](references/plano.md): filas, horários, quem atende, convites (nome, e-mail e perfil de cada pessoa), números, agente de IA e destinos, e o que fica para o app.
4. **Mostre o plano e espere a confirmação.** Uma confirmação vale para o plano inteiro; se o usuário mudar algo, mostre de novo só o que mudou. Convites precisam de nome, e-mail e perfil confirmados.
5. **Execute na ordem** de [references/ordem.md](references/ordem.md): filas de pessoas, filas de fora do horário e de IA, pessoas, agente de IA e destinos, números, chatbot.
6. **Confira o resultado** com `get_queue` em cada fila e leia os `warnings` de cada chamada.
7. **Feche com o relatório** de [references/plano.md](references/plano.md): o que foi feito, o que ficou para o app (com o caminho na tela) e os avisos que importam.

## Regras de segurança

- **Nada antes da confirmação do plano.** Nem uma fila de teste.
- **Nunca invente um ID.** Use os das leituras e os que cada chamada devolve.
- **Não crie o que já existe.** Antes de criar uma fila ou convidar alguém, confira na leitura; se uma chamada falhar no meio do caminho, leia de novo antes de repetir, para não duplicar.
- **Parou no meio? Diga exatamente o que foi feito e o que não foi**, com os nomes. Não desfaça nada sem o usuário pedir.
- **Ligar um número a uma fila muda na hora para onde vão as conversas novas dele.** Em empresa que já atende, mostre quais filas ficam em cada número antes de mudar, e nunca desligue uma fila que o usuário não pediu.
- **Destinos do agente de IA valem para todas as filas que usam aquele agente**, e `set_transfer_destinations` substitui a lista inteira: envie os atuais junto com os novos.
- **Não diga que algo foi feito sem o resultado da ferramenta.** Se uma chamada for recusada, diga o motivo que veio na mensagem.

## Onde está cada coisa

| Preciso de | Leia |
|---|---|
| O que perguntar ao usuário | [references/levantamento.md](references/levantamento.md) |
| O formato do plano e do relatório final | [references/plano.md](references/plano.md) |
| A ordem das chamadas e o que cada passo usa | [references/ordem.md](references/ordem.md) |
| As ferramentas usadas na configuração | [references/ferramentas.md](references/ferramentas.md) |

O arquivo `ferramentas.md` é gerado a partir do servidor da Zely: o que está nele é o que o servidor aceita.

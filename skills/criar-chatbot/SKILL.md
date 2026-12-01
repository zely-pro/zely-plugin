---
name: criar-chatbot
description: Use quando o usuário quiser criar, alterar, revisar ou entender um chatbot de atendimento da Zely (o fluxo que atende o cliente no WhatsApp antes de um atendente, com menus, perguntas, condições, chamadas de API, formulários e encaminhamento para filas), ou perguntar o que um bloco faz, que opções ele tem ou como combinar blocos.
---

# Criar e editar chatbots na Zely

## O que é um chatbot

Um chatbot da Zely é um fluxo que conversa com o cliente no WhatsApp **antes** de um atendente humano: cumprimenta, pergunta, consulta sistemas e, no fim, encaminha a conversa para uma fila de atendimento.

- O fluxo é feito de **blocos** (cada um faz uma coisa: enviar um texto, mostrar um menu, fazer uma pergunta, decidir um caminho, chamar um sistema, enviar um formulário, encaminhar para uma fila) ligados por **arestas** (para onde a conversa vai depois de cada bloco).
- Fora do fluxo, o chatbot tem configurações: `name`, `greetingMessage` (saudação enviada no início), `maxRetries` (na resposta inválida desse número, em um menu, pergunta ou formulário, a conversa sai do bloco; o padrão é 3, e com 1 não há segunda chance) e `fallbackQueueId` (fila de transbordo: para onde a conversa vai nesse caso, ou quando uma condição, chamada de API ou formulário não tem a saída necessária). Sem fila de transbordo, a conversa sai do chatbot sem fila nenhuma.
- Um chatbot só atende clientes quando está **publicado** e **atribuído a uma conexão** (um número de WhatsApp). As duas coisas são feitas pelo usuário, no app da Zely. Você cria e edita o fluxo; **você não publica nem atribui**.
- Um chatbot criado por aqui nasce como rascunho. É seguro montar e ajustar à vontade.
- Se `get_chatbot` devolver `live: true`, o chatbot já está atendendo clientes: qualquer alteração salva vale na hora.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível** (`list_chatbots`, `get_chatbot_guide`): o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.aws.zely.pro/mcp`, e entrar com o usuário dele da Zely. Sem isso você pode explicar e desenhar um fluxo em texto, mas não ver nem salvar nada. Não responda como se tivesse consultado a empresa.
- **Só ferramentas de leitura** (faltam `create_chatbot`, `update_chatbot`, `save_chatbot_graph`): a conexão foi autorizada sem permissão de alterar. Explique como resolver: remover a conexão da Zely no assistente, conectar de novo e, na tela de autorização da Zely, marcar **Permitir alterações**. Essa opção só aparece para quem pode gerenciar chatbots na Zely; se não aparecer, o usuário precisa pedir essa permissão a um administrador. Enquanto isso, mostre o fluxo proposto em texto e deixe claro que **nada foi criado nem salvo**. Não tente outro caminho para salvar.

## Método de trabalho

1. **Leia o que a empresa tem.** Chame `get_chatbot_guide` com `referencesOnly: true`: devolve as filas, integrações e WhatsApp Flows da empresa, com os IDs. (O texto do guia você já tem nesta habilidade; não peça de novo.) Se um tipo aparecer em `omitted`, ele não está disponível, e o motivo vem em `reason`. Se a empresa não tiver nenhuma fila, não há para onde encaminhar: diga ao usuário para criar as filas no app da Zely antes, e não monte o fluxo com um ID suposto.
2. **Veja o que já existe.** Chame `list_chatbots`. Se já houver um chatbot que faz o que o usuário pediu, diga isso e pergunte se é para alterar esse ou criar outro. Para alterar, leia o fluxo com `get_chatbot`.
3. **Entenda o pedido.** Pergunte só o que muda o fluxo e o usuário não disse, tudo de uma vez e no máximo três perguntas (por exemplo: para qual fila vai cada opção; o que fazer se o cliente desistir). Para o resto (textos, saudação, fila de transbordo), proponha você e diga o que assumiu.
4. **Desenhe o fluxo.** Escolha a combinação em [combinacoes.md](references/combinacoes.md) e confira os campos e limites de cada bloco em [blocos.md](references/blocos.md). Parta de um exemplo de [exemplos.md](references/exemplos.md) quando houver um parecido.
5. **Mostre o roteiro antes de criar.** Em linguagem simples, em tópicos: o que o cliente vê e para onde vai em cada resposta, e o que você assumiu. Espere o usuário concordar.
6. **Crie e salve.** `create_chatbot` (nome, `greetingMessage` e `fallbackQueueId`). Defina sempre o `fallbackQueueId` e diga ao usuário qual fila escolheu. Depois `save_chatbot_graph` com `validateOnly: true`; corrija os erros (a mensagem diz o bloco e a regra) e leia os `warnings`; então salve com `save_chatbot_graph`. O fluxo vai sempre **inteiro**, não só o que mudou. Se a validação obrigar a mudar o roteiro que o usuário aprovou, mostre a mudança antes de salvar.
7. **Diga o que falta.** No app: abrir o chatbot, revisar, clicar em **Publicar** e atribuí-lo a uma conexão em **Conexões**. Até lá ele não atende ninguém.

## Regras de segurança

- **Chatbot com `live: true`:** mostre exatamente o que vai mudar e espere a confirmação antes de salvar. A alteração vale na hora para os clientes.
- **Mantenha os `uuid`** dos blocos e das arestas que `get_chatbot` devolveu. Eles identificam a mídia do bloco e os botões que um cliente pode estar prestes a tocar. Em blocos novos use qualquer identificador único (ex.: `menu-trocas`); em arestas novas, omita o `uuid`.
- **Nunca remova um bloco que o usuário não pediu para remover.** Um bloco existente que não vier no fluxo enviado seria apagado, com a mídia dele. O servidor recusa o salvamento e lista os blocos que sumiriam. Só se o usuário pediu mesmo a remoção, repita a chamada com esses `uuid` em `confirmRemovedNodes`.
- **Devolva em `config` as chaves que você não conhece** exatamente como vieram.
- **Nunca invente um ID** de fila, integração ou flow. Use só os de `references`. Se o que o usuário pediu depende de algo em `omitted`, explique o motivo e ofereça alternativas (o usuário pedir a permissão; um fluxo sem aquele bloco); não monte o bloco com um ID suposto.
- **Excluir:** `delete_chatbot` é recusado para um chatbot atribuído a uma conexão. O usuário remove a atribuição no app antes.
- **Publicar e atribuir são do usuário, no app.** Não diga que o chatbot está no ar depois de salvar um rascunho.

## Onde está cada coisa

| Preciso de | Leia |
|---|---|
| O que cada bloco faz, todos os campos com limites, as saídas e os cuidados | [references/blocos.md](references/blocos.md) |
| Variáveis (`{{firstName}}`, `saveAs`), operadores de condição e limites de menu do WhatsApp | [references/variaveis-e-limites.md](references/variaveis-e-limites.md) |
| Como combinar blocos: triagem, coleta de dados, consulta a outro sistema, menus em níveis, formulário, encerramento, respostas inválidas, edição de um fluxo existente | [references/combinacoes.md](references/combinacoes.md) |
| Fluxos completos prontos para adaptar | [references/exemplos.md](references/exemplos.md) |
| As ferramentas de chatbot e o que cada uma faz | [references/ferramentas.md](references/ferramentas.md) |

Os arquivos `blocos.md`, `variaveis-e-limites.md`, `exemplos.md` e `ferramentas.md` são gerados a partir do servidor da Zely: o que está neles é o que o servidor aceita.

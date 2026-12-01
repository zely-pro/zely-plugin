<!-- GERADO de backend/src/mcp/guides/blockCatalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Os blocos de um chatbot

Um fluxo é um grafo: `nodes` (blocos) e `edges` (arestas, as ligações entre blocos). Cada aresta tem `source` e `target` (os `uuid` dos blocos) e, quando o bloco de origem tem mais de uma saída, `sourceHandle` diz por qual saída ela sai.

## Visão geral

| Tipo | O que faz | Campos | Saídas |
|---|---|---|---|
| `start` | Marca onde a conversa começa. Não envia nada ao cliente. | nenhum | saída única: exatamente uma aresta |
| `message` | Envia um texto ao cliente e segue para o próximo bloco. | `config.message` | saída única: no máximo uma aresta |
| `menu` | Faz uma pergunta e oferece opções. O cliente escolhe uma e a conversa segue pela aresta daquela opção. | `config.prompt` | opções: uma ou mais arestas |
| `input` | Faz uma pergunta aberta, espera a resposta do cliente e guarda o texto em uma variável. | `config.prompt`, `config.saveAs`, `config.validate` (opcional) | saída única: exatamente uma aresta |
| `condition` | Escolhe um caminho conforme o valor de uma variável, sem enviar nada ao cliente. | nenhum | testes: uma ou mais arestas; `else`: exatamente uma aresta |
| `call-api` | Chama uma integração da empresa (um sistema externo) e guarda a resposta em uma variável. | `integrationId`, `config.method`, `config.path`, `config.saveAs`, `config.bodyTemplate` (opcional), `config.timeoutMs` (opcional) | `success`: exatamente uma aresta; `error`: no máximo uma aresta |
| `route-queue` | Encaminha a conversa para uma fila de atendimento e encerra o chatbot. A partir daí, quem responde é um atendente. | `queueId`, `config.message` (opcional) | nenhuma |
| `send-flow` | Envia um formulário do WhatsApp (um Flow) e guarda as respostas em uma variável. | `whatsappFlowId`, `config.body`, `config.cta`, `config.saveAs`, `config.footer` (opcional), `config.reminderMessage` (opcional), `config.initialData` (opcional), `config.screen` (depende) | `completed`: exatamente uma aresta; `abandoned`: no máximo uma aresta; `error`: no máximo uma aresta |

## Início (`start`)

Marca onde a conversa começa. Não envia nada ao cliente.

**Quando usar:** Sempre: todo fluxo tem exatamente um.

Não tem campos.

**Saídas:**
- saída única: exatamente uma aresta. A aresta para o primeiro bloco do fluxo, sem `sourceHandle`.

**Atenção:**
- Não recebe arestas: nenhum bloco pode apontar de volta para o início.
- A saudação do chatbot (`greetingMessage`) é uma configuração do chatbot, não um bloco: é enviada antes do primeiro bloco.

## Mensagem (`message`)

Envia um texto ao cliente e segue para o próximo bloco.

**Quando usar:** Para avisar, explicar ou se despedir, sem esperar resposta. Para perguntar algo, use `menu` (opções) ou `input` (resposta livre).

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `config.message` | sim | até 4096 caracteres | Texto enviado. Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). Dispensado só quando o bloco já tem mídia anexada (`hasMedia: true`). |

**Saídas:**
- saída única: no máximo uma aresta. A aresta para o próximo bloco, sem `sourceHandle`. Sem ela a conversa sai do chatbot ali, sem fila.

**Atenção:**
- Um bloco `message` sem saída tira a conversa do chatbot sem encaminhar para ninguém, e não usa a fila de transbordo. Se o cliente escrever de novo, o chatbot recomeça do início (saudação e primeiro bloco). Só deixe assim de propósito (uma despedida).
- Anexar ou trocar mídia (imagem, áudio, documento) é feito no app, não por aqui.

## Menu (`menu`)

Faz uma pergunta e oferece opções. O cliente escolhe uma e a conversa segue pela aresta daquela opção.

**Quando usar:** Quando as respostas possíveis são poucas e conhecidas: escolher um setor, confirmar sim ou não, escolher um assunto.

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `config.prompt` | sim | até 4096 caracteres | Pergunta do menu. As opções são as arestas que saem do bloco. Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). |

**Saídas:**
- opções: uma ou mais arestas. Uma aresta por opção. `sourceHandle` é a chave da opção, única dentro do menu (ex.: "1"); `label` é o texto que o cliente vê; `order` é a posição.

**Atenção:**
- As opções não ficam no bloco: são as arestas que saem dele. Um menu sem arestas é recusado.
- O bloco `menu` não tem `label`: o título dele no editor é a própria pergunta (`config.prompt`).
- Em conexões da API oficial do WhatsApp (e no chat do site) o número de opções muda como o menu aparece (botões, lista ou texto), e cada formato tem um limite de caracteres por opção (veja os limites de menu). Nas demais conexões o menu vai sempre como texto numerado.
- Resposta fora das opções é inválida e o menu é repetido. Na resposta inválida de número `maxRetries` (padrão 3) a conversa sai do menu e vai para a fila de transbordo; se o chatbot não tiver uma, sai do chatbot sem fila.

## Pergunta (`input`)

Faz uma pergunta aberta, espera a resposta do cliente e guarda o texto em uma variável.

**Quando usar:** Quando você precisa de um dado que o cliente digita: nome, CPF, código do pedido, e-mail.

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `config.prompt` | sim | 1 a 4096 caracteres | Pergunta feita ao cliente. Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). |
| `config.saveAs` | sim | 1 a 255 caracteres | Nome da variável que guarda a resposta. Use um nome simples, sem espaços nem chaves (ex.: `cpf`). |
| `config.validate` | não | até 1000 caracteres | Expressão regular que a resposta deve satisfazer. Se não satisfizer, a pergunta é repetida; na resposta inválida de número `maxRetries` a conversa vai para a fila de transbordo. Expressão regular. Vale se casar com qualquer parte da resposta: use `^` e `$` para exigir a resposta inteira (ex.: `^[0-9]{11}$`). Uma expressão inválida é ignorada (o servidor avisa em `warnings`). |

**Saídas:**
- saída única: exatamente uma aresta. A aresta para o próximo bloco, sem `sourceHandle`.

**Atenção:**
- Diga na própria pergunta o formato esperado (ex.: “somente números”): o cliente não vê a expressão regular.
- A variável só existe para os blocos que vêm depois deste no caminho da conversa.

## Condição (`condition`)

Escolhe um caminho conforme o valor de uma variável, sem enviar nada ao cliente.

**Quando usar:** Depois de um bloco que guardou uma variável (`input`, `call-api`, `send-flow`), para tratar casos diferentes: pedido entregue ou não, cliente encontrado ou não.

Não tem campos.

**Saídas:**
- testes: uma ou mais arestas. Uma aresta por teste, com `condition: { left, op, right }` e um `sourceHandle` próprio, diferente em cada teste do mesmo bloco (se omitir, o servidor cria um; mantenha os que `get_chatbot` devolver).
- `else`: exatamente uma aresta. O caminho seguido quando nenhum teste passa.

**Atenção:**
- `left` é o nome da variável, sem chaves (ex.: `rastreio.status`).
- `right` é o valor comparado. É obrigatório em `equals`, `not-equals` e `contains` (em `contains` não pode ser vazio) e dispensado em `exists` e `not-exists`.
- Os testes são avaliados na ordem de `order`; o primeiro que passar decide o caminho.
- Sem a aresta `else` o fluxo é recusado.

## Chamada de API (`call-api`)

Chama uma integração da empresa (um sistema externo) e guarda a resposta em uma variável.

**Quando usar:** Para consultar ou registrar algo fora da Zely durante a conversa: status de um pedido, cadastro de um cliente, abertura de um chamado.

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `integrationId` | sim | — | ID de uma integração da empresa (os de get_chatbot_guide). Só os IDs devolvidos em `references.integrations`. |
| `config.method` | sim | — | Método HTTP da chamada. Um de: GET, POST, PUT, PATCH, DELETE. |
| `config.path` | sim | até 4096 caracteres | Caminho relativo à URL da integração, começando com "/". Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). Relativo à URL da integração: começa com uma única "/" (ex.: `/pedidos/{{codigo}}`). Uma URL completa é recusada. |
| `config.saveAs` | sim | 1 a 255 caracteres | Nome da variável que guarda a resposta. |
| `config.bodyTemplate` | não | até 20000 caracteres | Corpo JSON da requisição, como texto. Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). O corpo JSON escrito como texto, com variáveis. |
| `config.timeoutMs` | não | — | Tempo máximo de espera pela resposta. Número inteiro positivo, em milissegundos. |

**Saídas:**
- `success`: exatamente uma aresta. O caminho quando a chamada responde com sucesso.
- `error`: no máximo uma aresta. O caminho quando a chamada falha ou demora demais.

**Atenção:**
- Sempre ligue a saída `error`: sem ela, uma falha manda a conversa para a fila de transbordo sem explicação ao cliente.
- Para usar um campo da resposta, escreva o caminho a partir da variável: `{{rastreio.status}}`, `{{pedido.itens.0.descricao}}`.
- Uma integração com `enabled: false` existe mas está desligada: avise o usuário antes de usá-la.

## Encaminhar para fila (`route-queue`)

Encaminha a conversa para uma fila de atendimento e encerra o chatbot. A partir daí, quem responde é um atendente.

**Quando usar:** No fim de cada caminho que deve chegar a uma pessoa. É o encerramento normal de um fluxo.

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `queueId` | sim | — | ID de uma fila da empresa. Só os IDs devolvidos em `references.queues`. |
| `config.message` | não | até 4096 caracteres | Mensagem enviada ao transferir. Aceita variáveis no formato {{variavel}}, ex.: {{firstName}} (primeiro nome do cliente). |

**Saídas:** Não tem saídas.

**Atenção:**
- Não tem saídas: nada acontece depois dele.
- Use `config.message` para dizer ao cliente o que vai acontecer (ex.: “Vou chamar o time de vendas.”).

## WhatsApp Flow (`send-flow`)

Envia um formulário do WhatsApp (um Flow) e guarda as respostas em uma variável.

**Quando usar:** Quando há vários dados a coletar de uma vez (um cadastro, um agendamento) e a empresa tem um Flow publicado para isso.

| Campo | Obrigatório | Limite | O que é |
|---|---|---|---|
| `whatsappFlowId` | sim | — | ID de um WhatsApp Flow publicado (os de get_chatbot_guide). Só os IDs devolvidos em `references.flows`. |
| `config.body` | sim | 1 a 1024 caracteres | Texto da mensagem (1 a 1024 caracteres). |
| `config.cta` | sim | 1 a 30 caracteres | Texto do botão (1 a 30 caracteres). |
| `config.saveAs` | sim | 1 a 255 caracteres | Nome da variável que guarda as respostas. Não pode começar com "_" (nomes reservados). |
| `config.footer` | não | até 60 caracteres | Rodapé da mensagem. |
| `config.reminderMessage` | não | até 1024 caracteres | Lembrete enviado se o cliente escrever em vez de abrir o formulário. |
| `config.initialData` | não | — | Dados que o formulário recebe já preenchidos. Um objeto JSON. |
| `config.screen` | depende | — | Tela inicial; obrigatória em flows sem endpoint. Obrigatório quando o flow tem `screenRequired: true`. Use uma das telas listadas em `references.flows`. |

**Saídas:**
- `completed`: exatamente uma aresta. O caminho quando o cliente envia o formulário.
- `abandoned`: no máximo uma aresta. O caminho quando o cliente escreve em vez de enviar o formulário, `maxRetries` vezes (a cada vez o formulário é reenviado com o lembrete). Um cliente que fecha o formulário e não escreve mais fica parado neste bloco.
- `error`: no máximo uma aresta. O caminho quando o envio do formulário falha.

**Atenção:**
- Só funciona em conexões da API oficial do WhatsApp (Cloud API) e com flows publicados.
- Sem as saídas `abandoned` e `error`, esses casos mandam a conversa para a fila de transbordo.
- Se `flows` aparecer em `omitted`, o recurso não está disponível para a empresa ou para o usuário: não use este bloco.

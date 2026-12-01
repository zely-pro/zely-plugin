# Como combinar os blocos

Cada combinação abaixo diz quando usar, que blocos entram, como se ligam e o erro mais comum. O fluxo completo de cada uma está em [exemplos.md](exemplos.md), pela chave indicada.

## Regras que valem para qualquer fluxo

- Todo fluxo começa em um bloco `start`, com uma única aresta para o primeiro bloco de verdade.
- **Todo caminho precisa terminar.** O fim normal é um `route-queue` (a conversa vai para uma fila e um atendente assume). O único outro fim aceitável é um `message` de despedida sem saída, e só de propósito.
- **Uma coisa por bloco.** Uma pergunta por `input`; um assunto por `menu`. Se o menu mistura assuntos ou passa de 10 opções, divida em dois níveis.
- **Variáveis só andam para a frente.** Um bloco só pode usar uma variável que foi guardada por um bloco anterior no mesmo caminho (ou uma das que já existem em toda conversa).
- **Várias arestas podem chegar ao mesmo bloco.** Se dois caminhos terminam na mesma fila com a mesma mensagem, aponte os dois para o mesmo `route-queue`. Se a mensagem ao cliente muda, use um `route-queue` para cada um.
- **Diga ao cliente o que vai acontecer** antes de encaminhar: use `config.message` do `route-queue`.
- Prefira menus de até 3 opções quando der: em conexões da API oficial do WhatsApp (e no chat do site) viram botões, que o cliente toca com mais facilidade do que uma lista. Nas demais conexões (WhatsApp por QR code, Instagram) todo menu vai como texto numerado, com qualquer número de opções.

## Triagem por menu

**Quando usar:** o cliente precisa escolher um setor ou assunto e cada escolha vai para uma fila. É o chatbot mais comum.

**Blocos:** `start` → `menu` → um `route-queue` por opção.

**Como ligar:** cada opção é uma aresta que sai do `menu`, com `sourceHandle` (a chave, ex.: "1"), `label` (o texto que o cliente vê) e, se quiser fixar a ordem, `order`.

**Erro comum:** colocar as opções dentro do bloco. As opções são as arestas. Outro: textos de opção longos, cortados pelo WhatsApp (veja os limites em [variaveis-e-limites.md](variaveis-e-limites.md)).

**Exemplo:** `triagem-menu`.

## Coletar um dado e encaminhar

**Quando usar:** o atendente precisa de uma informação logo de início (CPF, número do pedido, e-mail) e você quer que ela já chegue anotada.

**Blocos:** `start` → `input` (com `saveAs` e, se o formato importa, `validate`) → `route-queue`.

**Como ligar:** o `input` tem uma única saída. Use a variável na mensagem do `route-queue` para confirmar ao cliente o que foi anotado: `Anotei o CPF {{cpf}}.`

**Erro comum:** validar o formato sem dizer o formato na pergunta. O cliente não vê a expressão regular; escreva “somente os 11 números”. Outro: perguntar vários dados em um só `input`; faça um `input` para cada um, em sequência, ou use um formulário.

**Exemplo:** `coleta-e-encaminha`.

## Consultar outro sistema e decidir

**Quando usar:** a resposta depende de um dado que está fora da Zely (status de um pedido, cadastro de um cliente).

**Blocos:** `input` (o dado da consulta) → `call-api` → `condition` → um `route-queue` (ou outro bloco) para cada resultado.

**Como ligar:**
- Do `call-api` saem `success` (para a `condition`) e `error` (para um caminho que explica a falha e encaminha a uma pessoa).
- Da `condition` sai uma aresta por teste, com `condition: { left, op, right }`, e uma aresta `else` para todo o resto. `left` é o caminho dentro da resposta guardada, sem chaves: se o `call-api` tem `saveAs: "rastreio"`, o status é `rastreio.status`.
- Nos textos, o mesmo valor se escreve com chaves: `{{rastreio.status}}`.

**Erro comum:** não ligar a saída `error`. Sem ela, uma falha da integração manda a conversa para a fila de transbordo sem explicar a falha ao cliente. Outro: esquecer a aresta `else` (o fluxo é recusado).

**Exemplo:** `consulta-api-condicao`.

## Menu em dois níveis

**Quando usar:** há opções demais para um menu só, ou uma opção precisa de um detalhe (“Meu pedido” → rastrear ou trocar).

**Blocos:** `menu` principal → em algumas opções, outro `menu` → `route-queue`.

**Como ligar:** a aresta da opção do primeiro menu aponta para o segundo `menu`, do mesmo jeito que apontaria para um `route-queue`. As chaves das opções (`sourceHandle`) só precisam ser únicas dentro de cada menu.

**Erro comum:** mais de dois níveis. O cliente se perde; se precisar de um terceiro, encaminhe para uma pessoa.

**Exemplo:** `menu-dois-niveis`.

## Formulário (WhatsApp Flow)

**Quando usar:** há vários dados a coletar de uma vez e a empresa tem um flow publicado para isso (aparece em `references.flows`).

**Blocos:** (opcional) `message` de aviso → `send-flow` → um destino para cada desfecho.

**Como ligar:** do `send-flow` saem `completed` (o cliente enviou o formulário), `abandoned` e `error` (o envio falhou). `completed` é obrigatória; ligue também as outras duas. As respostas ficam na variável de `saveAs`.

**O que é `abandoned`:** o cliente escreve em vez de enviar o formulário. A cada vez o formulário é reenviado com um lembrete; na vez de número `maxRetries` a conversa segue por `abandoned`. Um cliente que fecha o formulário e não escreve mais nada fica parado no bloco: `abandoned` não cobre esse caso.

**Erro comum:** usar em uma empresa sem flows (`flows` em `omitted`) ou esquecer `config.screen` quando o flow tem `screenRequired: true`. Lembre o usuário de que formulários só funcionam em conexões da API oficial do WhatsApp.

**Exemplo:** `formulario-flow`.

## Encerrar sem chamar atendente

**Quando usar:** um caminho não precisa de uma pessoa (o cliente disse que não quer mais nada; a informação já foi dada).

**Blocos:** um `message` de despedida sem aresta de saída.

**Como ligar:** nada sai do bloco. O servidor avisa em `warnings` que o bloco fica sem saída; neste caso é de propósito. Diga ao usuário que esse caminho termina sem fila, e que, se o cliente escrever de novo depois da despedida (um “valeu”, por exemplo), o chatbot recomeça do início, com a saudação e o primeiro bloco.

**Erro comum:** deixar um `message` sem saída por esquecimento, no meio do fluxo. A conversa sai do chatbot ali e ninguém atende o cliente.

**Exemplo:** `mensagem-de-encerramento`.

## Respostas inválidas e a fila de transbordo

- Em um `menu`, uma resposta fora das opções é inválida. Em um `input` com `validate`, uma resposta que não satisfaz a expressão é inválida. O chatbot repete a pergunta.
- `maxRetries` (configuração do chatbot, padrão 3) é o número da resposta inválida em que a conversa sai do bloco: com 3, o cliente erra duas vezes e a pergunta é repetida; na terceira, a conversa vai para a fila de transbordo (`fallbackQueueId`). Com 1, não há segunda chance.
- A mesma fila recebe a conversa quando uma `condition`, um `call-api` ou um `send-flow` não tem a saída de que precisa naquele momento (por exemplo, a chamada falhou e não há aresta `error`).
- **Sem fila de transbordo**, nesses casos a conversa sai do chatbot sem fila nenhuma e sem mensagem; se o cliente escrever de novo, o chatbot recomeça do início. Por isso, **defina sempre uma fila de transbordo** ao criar o chatbot, e diga ao usuário qual você escolheu.
- Um `message` sem saída não usa o transbordo: a conversa sai do chatbot ali, sem fila.

## Juntar combinações

As combinações se encaixam uma na outra. Exemplos:

- Triagem + coleta: o `menu` leva a um `input` (o CPF) só na opção “Financeiro”, e daí ao `route-queue`.
- Triagem + consulta: a opção “Meu pedido” leva ao `input` do código, à consulta e à condição; as outras opções vão direto para as filas.
- Coleta + formulário: um `input` para o dado que decide o caminho, uma `condition`, e só um dos caminhos envia o formulário.

Monte primeiro o caminho principal, depois os desvios (falha da API, desistência do formulário), e confira que cada um termina.

## Alterar um fluxo que já existe

1. Leia com `get_chatbot`. Guarde o fluxo inteiro.
2. Faça a alteração **sobre esse fluxo**: mantenha todos os blocos e arestas com os `uuid` que vieram, e devolva em `config` as chaves que você não conhece.
3. Para acrescentar uma opção a um menu: um bloco novo (identificador qualquer) e uma aresta nova saindo do menu, sem `uuid`, com um `sourceHandle` que o menu ainda não usa. Em conexões da API oficial, confira se o número de opções muda o formato do menu (botões, lista ou texto) e avise o usuário.
4. Para trocar o destino de uma opção: mude o `target` da aresta que já existe, mantendo o `uuid` dela.
5. Para remover um bloco: só se o usuário pediu. Tire o bloco e as arestas dele do fluxo e confirme os `uuid` em `confirmRemovedNodes`.
6. Envie o fluxo inteiro com `validateOnly: true`, mostre o que muda e, se o chatbot estiver `live`, espere a confirmação antes de salvar.

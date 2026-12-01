<!-- GERADO de backend/src/mcp/guides/render.ts (variáveis da sessão, operadores e limites de menu do código). Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Variáveis, operadores e limites

## Variáveis

- `input`, `call-api` e `send-flow` guardam o resultado na variável `config.saveAs`.
- Em textos (`message`, `prompt`, `path`, `bodyTemplate`), escreva a variável entre chaves duplas: `{{codigo}}`. Para um campo da resposta de uma API, use o caminho: `{{rastreio.status}}`, `{{pedido.itens.0.descricao}}`.
- Em `condition.left`, escreva só o nome, sem chaves: `rastreio.status`.
- Variáveis que já existem em toda conversa, sem precisar perguntar: `{{name}}`, `{{firstName}}`, `{{contact.number}}` (nome do contato, primeiro nome e telefone). Não existem outras: qualquer outro nome só tem valor depois de um bloco que o guarde em `saveAs`.
- Uma variável sem valor vira texto vazio.

## Operadores de condição

`op` é um de: `equals`, `not-equals`, `exists`, `not-exists`, `contains`. `right` é obrigatório em `equals`, `not-equals` e `contains`, e dispensado em `exists` e `not-exists`.

## Limites do WhatsApp em menus

Em conexões da API oficial do WhatsApp (e no chat do site), o formato do menu depende do número de opções:

- Até 3 opções: vão como botões; o texto de cada opção tem no máximo 20 caracteres.
- De 4 a 10 opções: vão como lista; no máximo 24 caracteres por opção.
- Mais de 10 opções: o menu vai como texto numerado. Prefira dividir em dois menus.

Nas demais conexões (WhatsApp por QR code, Instagram) o menu vai sempre como texto numerado, e esses limites não se aplicam.

O servidor devolve esses casos em `warnings`, sem saber em que conexão o chatbot vai rodar. Avisos não impedem o salvamento, mas leia e corrija ou explique ao usuário.

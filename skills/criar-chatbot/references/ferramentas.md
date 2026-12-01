<!-- GERADO de backend/src/mcp/tools/chatbots.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Ferramentas de chatbot

| Ferramenta | Nome | O que faz | Altera dados |
|---|---|---|---|
| `get_chatbot_guide` | Guia para construir chatbots | Retorna o que é preciso para criar ou editar um chatbot: as referências da empresa que um fluxo pode usar (filas, integrações e WhatsApp Flows publicados, com seus IDs) e o guia de construção (blocos, regras de um fluxo válido e exemplos). Com referencesOnly: true, retorna só as referências, para quem já tem o guia. | não |
| `list_chatbots` | Listar chatbots | Lista os chatbots da empresa: nome, se está publicado (enabled), quantos blocos tem, a quantas conexões está atribuído e se está atendendo clientes (live). | não |
| `get_chatbot` | Ver um chatbot | Retorna as configurações de um chatbot, as conexões a que está atribuído, se está atendendo clientes (live) e o fluxo completo (blocos e arestas). O fluxo vem no formato que save_chatbot_graph aceita. | não |
| `create_chatbot` | Criar chatbot | Cria um chatbot vazio e não publicado; o fluxo é salvo à parte, por save_chatbot_graph. O chatbot só atende clientes depois que o usuário o publica e o atribui a uma conexão, no app. | sim |
| `update_chatbot` | Alterar configurações do chatbot | Altera nome, saudação, número de tentativas ou fila de transbordo de um chatbot. Os campos que não vierem ficam como estão. Não publica nem despublica: isso é feito no app. | sim |
| `save_chatbot_graph` | Salvar o fluxo do chatbot | Substitui o fluxo de um chatbot pelo fluxo enviado. Os blocos existentes são reconhecidos pelo uuid devolvido por get_chatbot; blocos novos vêm com um identificador qualquer, e o servidor devolve os definitivos. Com validateOnly: true, valida sem salvar. Em um chatbot que está atendendo clientes (live: true em get_chatbot), a alteração vale na hora. Um bloco existente que não vier no fluxo seria apagado, com a mídia dele: o salvamento é recusado enquanto esses blocos não estiverem listados em confirmRemovedNodes. | sim |
| `delete_chatbot` | Excluir chatbot | Exclui um chatbot e todo o seu fluxo. A exclusão não pode ser desfeita. Só funciona se o chatbot não estiver atribuído a nenhuma conexão. | sim |

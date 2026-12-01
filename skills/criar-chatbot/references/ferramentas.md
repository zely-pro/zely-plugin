<!-- GERADO de backend/src/mcp/tools/chatbots.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Ferramentas de chatbot

| Ferramenta | Nome | O que faz | Altera dados |
|---|---|---|---|
| `get_chatbot_guide` | Guia para construir chatbots | Chame antes de criar ou editar um chatbot. Retorna as referências da empresa que um fluxo pode usar (filas, integrações e WhatsApp Flows publicados, com seus IDs) e o guia (blocos, regras, método de trabalho, exemplos). Se você já tem o guia (a habilidade criar-chatbot do plugin da Zely traz o mesmo conteúdo), chame com referencesOnly: true para receber só as referências. | não |
| `list_chatbots` | Listar chatbots | Lista os chatbots da empresa: nome, se está publicado (enabled), quantos blocos tem, a quantas conexões está atribuído e se está atendendo clientes (live). | não |
| `get_chatbot` | Ver um chatbot | Retorna as configurações de um chatbot, as conexões a que está atribuído, se está atendendo clientes (live) e o fluxo completo (blocos e arestas). O fluxo devolvido pode ser alterado e enviado de volta a save_chatbot_graph. | não |
| `create_chatbot` | Criar chatbot | Cria um chatbot vazio e não publicado. Depois, envie o fluxo com save_chatbot_graph. O chatbot só atende clientes quando o usuário o publica e o atribui a uma conexão, no app. | sim |
| `update_chatbot` | Alterar configurações do chatbot | Altera nome, saudação, número de tentativas ou fila de transbordo de um chatbot. Não publica nem despublica: isso é feito no app. Envie só os campos que mudam. | sim |
| `save_chatbot_graph` | Salvar o fluxo do chatbot | Substitui o fluxo de um chatbot pelo fluxo enviado. Mantenha os uuid devolvidos por get_chatbot; blocos novos recebem um identificador qualquer e o servidor devolve os definitivos. Use validateOnly: true antes de salvar. Se get_chatbot disser live: true, a alteração vale na hora para os clientes: confirme com o usuário antes. Um bloco existente que não vier no fluxo seria apagado, com a mídia dele: o salvamento é recusado até você listar esses blocos em confirmRemovedNodes, e só faça isso se o usuário pediu a remoção. | sim |
| `delete_chatbot` | Excluir chatbot | Exclui um chatbot e todo o seu fluxo, sem volta. Só funciona se o chatbot não estiver atribuído a nenhuma conexão. Confirme com o usuário antes. | sim |

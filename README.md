# Zely

Plugin da Zely para assistentes de IA. Ele conecta o assistente à sua empresa na Zely e ensina o assistente a:

- **Criar e editar chatbots de atendimento**: o que é um chatbot, cada bloco e as opções de cada um, como combiná-los, com exemplos prontos.
- **Analisar o atendimento**: o que cada métrica mede, que pergunta ela responde e como cruzar métricas com recortes (fila, atendente, horário, motivo, satisfação).
- **Investigar os motivos**: achar os problemas concretos por trás dos motivos de contato e das reclamações, com exemplos, e propor ações.
- **Diagnosticar a equipe**: quem precisa de atenção, por quê, e um plano de orientação por pessoa, separando o que é da pessoa do que é do processo.
- **Gerenciar filas**: horário de atendimento, fila de fora do horário, transbordo, encerramento automático, quem atende cada fila, os números ligados a ela, o agente de IA e para onde ele passa a conversa.
- **Gerenciar usuários**: convidar pessoas, mudar perfil de acesso, filas e conexão, e desativar quem saiu da empresa.
- **Configurar o atendimento**: montar de uma vez o atendimento de uma empresa (filas, horários, equipe, números e agente de IA), com um plano para você aprovar antes.

## O que vem no plugin

- O conector do servidor MCP da Zely: `https://mcp.zely.pro/mcp`.
- Oito habilidades, em `skills/`: `criar-chatbot`, `analisar-atendimento`, `investigar-motivos`, `diagnosticar-equipe`, `gerenciar-filas`, `gerenciar-usuarios`, `gerenciar-setores` e `configurar-atendimento`.

## Exemplos do que pedir

- “Como foi o atendimento no mês passado?”
- “Quais atendentes demoram mais para responder?”
- “Por que os clientes ficaram insatisfeitos este mês? Mostre alguns atendimentos.”
- “Crie um chatbot de triagem com três setores: Vendas, Suporte e Financeiro.”
- “No meu chatbot de triagem, troque a mensagem de boas-vindas.”
- “Crie a fila Financeiro, aberta de segunda a sexta das 8h às 18h, com a Ana e o João.”
- “Convide a Maria (maria@empresa.com.br) como atendente na fila Vendas.”
- “O Pedro saiu da empresa.”
- “Configure o atendimento: Vendas e Suporte no número da loja, de segunda a sexta, com a Ana e o João, e o agente de IA mandando reclamações para o SAC.”

## Acesso

- Ao conectar, você entra com o seu usuário da Zely e escolhe a empresa. O assistente só vê e altera o que o seu usuário pode ver e alterar.
- Para o assistente criar e editar chatbots, filas e setores, marque **Permitir alterações** na tela de autorização. Para convidar pessoas, alterar usuários e mudar a equipe de um setor, marque **Permitir gerenciar usuários**. Sem essas opções ele só consulta.
- Por segurança, o assistente nunca dá a ninguém um perfil que gerencia usuários (como Administrador), não altera o seu próprio acesso e não exclui usuários. Cada convite, mudança de perfil e desativação feitos pelo assistente é avisado a quem gerencia usuários na empresa.
- Conectar um número, publicar um chatbot e atribuí-lo a uma conexão continuam sendo feitos por você, no app da Zely.
- O servidor MCP precisa estar habilitado para a sua empresa. Se a tela de autorização não listar a empresa, fale com o suporte da Zely.

## Dados e privacidade

- O plugin não executa nada no seu computador. Ele só fala com o servidor da Zely, em `https://mcp.zely.pro`, com a autorização que você deu.
- O assistente recebe o que pede às ferramentas: os números do atendimento, registros de atendimentos (que podem trazer o nome e o telefone do contato), a configuração dos seus chatbots e filas e, para quem pode ver usuários, o nome, o e-mail e o perfil de acesso das pessoas da empresa. O texto das conversas só é enviado se a sua empresa tiver liberado esse acesso na Zely.
- Esses dados passam a fazer parte da sua conversa com o assistente e seguem os termos do serviço de IA que você usa.
- A Zely registra cada chamada feita pelo assistente (qual ferramenta, quando e por qual usuário) para auditoria.
- Você pode revogar o acesso a qualquer momento, desconectando o plugin no assistente.
- Política de privacidade da Zely: <https://zely.pro/politicas-de-privacidade/>.

## Suporte

Dúvidas ou problemas: <contato@zely.pro>.

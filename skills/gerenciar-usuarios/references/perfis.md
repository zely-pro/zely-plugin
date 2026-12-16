<!-- GERADO de backend/src/permissions/systemProfiles.ts e backend/src/permissions/catalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Perfis de acesso do sistema

Estes são os perfis que toda empresa tem. A empresa pode ter criado outros: `list_profiles` devolve todos, com o que cada um permite nesta empresa e se pode ser atribuído por aqui (`assignableHere`). Use sempre o resultado de `list_profiles` para decidir; este arquivo serve para explicar os perfis.

## Administrador

Acesso total à conta: gerencia usuários, perfis, conexões, filas, configurações, integrações, automações e consumo, e vê todos os atendimentos, contatos e campanhas.

**Não pode ser atribuído pelo assistente:** permite gerenciar usuários e perfis de acesso. Só no app da Zely, em Usuários.

- **Agendamentos:** Gerenciar agendamentos, Ver agendamentos
- **Assuntos:** Ver assuntos emergentes
- **Atendimentos:** Atribuir atendimentos a outras pessoas, Enviar mensagens (Qualquer conexão), Excluir atendimentos e observações, encerrar em massa, Gerenciar atendimentos, Ver atendimentos (Todos)
- **Automação:** Gerenciar chatbots, Gerenciar integrações, Gerenciar prompts, Gerenciar WhatsApp Flows, Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Configurar disparos, Disparar sem validar opt-in e limite de ciclo, Enviar e cancelar campanhas, Gerenciar campanhas, Gerenciar modelos de mensagem, Ver campanhas (Todas), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Gerenciar conexões, Ver conexões, Ver saúde das conexões
- **Configurações:** Editar marca do app do cliente, Gerenciar configurações
- **Consumo e faturamento:** Comprar pacotes de consumo, Ver consumo e faturas
- **Contatos:** Exportar contatos, Gerenciar contatos, Gerenciar fontes de campos de contato, Gerenciar listas de contatos, Gerenciar segmentos, Gerenciar tipos de evento, Registrar eventos de contato, Ver contatos (Todos), Ver estatísticas de eventos, Ver listas de contatos (Todas), Ver painel de ações de contato, Ver segmentos, Vincular contatos
- **Conteúdo:** Gerenciar biblioteca de mídia, Gerenciar listas de arquivos, Gerenciar respostas rápidas, Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Criar etiquetas, Editar etiquetas, Excluir etiquetas, Ver etiquetas
- **Filas:** Gerenciar filas, Ver filas
- **Grupos:** Gerenciar grupos
- **Integrações MCP:** Gerenciar conexões MCP (Todas), Usar o conector MCP
- **Ligações:** Atender ligações, Fazer ligações, Ouvir gravações e transcrições de ligações
- **Painéis e relatórios:** Receber o relatório semanal por e-mail, Ver painéis e relatórios, Ver relatório de atendimentos
- **Qualidade:** Gerenciar categorias de classificação, Gerenciar critérios de satisfação, Gerenciar padrão de qualidade, Receber alertas de falhas críticas, Revisar avaliações de qualidade, Ver categorias de classificação, Ver critérios de satisfação, Ver qualidade do atendimento
- **Setores:** Gerenciar setores, Ver setores (Todos)
- **Sinais:** Gerenciar sinais, Tratar sinais, Ver sinais
- **Supervisão:** Atuar na supervisão da base, Ver supervisão da base (Todos)
- **Usuários e acesso:** Gerenciar perfis de acesso, Gerenciar usuários, Ver registros de atividade, Ver usuários

## Atendente

Atende os tickets da sua conexão e os não atribuídos, envia mensagens e campanhas, e vê só os contatos da sua força de vendas e as próprias listas e campanhas.

**Pode ser atribuído pelo assistente**, se o seu próprio usuário tiver pelo menos esse acesso.

- **Agendamentos:** Ver agendamentos
- **Atendimentos:** Enviar mensagens (Sua conexão), Gerenciar atendimentos, Ver atendimentos (Sua conexão)
- **Automação:** Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Enviar e cancelar campanhas, Gerenciar campanhas, Ver campanhas (Próprias), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Ver conexões
- **Contatos:** Exportar contatos, Gerenciar contatos, Gerenciar listas de contatos, Registrar eventos de contato, Ver contatos (Seus setores), Ver listas de contatos (Próprias), Vincular contatos
- **Conteúdo:** Gerenciar biblioteca de mídia, Gerenciar respostas rápidas, Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Criar etiquetas, Excluir etiquetas, Ver etiquetas
- **Filas:** Ver filas
- **Integrações MCP:** Gerenciar conexões MCP (Próprias)
- **Ligações:** Atender ligações, Fazer ligações, Ouvir gravações e transcrições de ligações
- **Painéis e relatórios:** Ver relatório de atendimentos
- **Qualidade:** Ver categorias de classificação, Ver critérios de satisfação
- **Setores:** Ver setores (Que participa)
- **Sinais:** Tratar sinais, Ver sinais
- **Supervisão:** Atuar na supervisão da base, Ver supervisão da base (Seus setores)
- **Usuários e acesso:** Ver usuários

## Marketing

Mesmo acesso do Atendente, mais a gestão do Zely App.

**Pode ser atribuído pelo assistente**, se o seu próprio usuário tiver pelo menos esse acesso.

- **Agendamentos:** Ver agendamentos
- **Atendimentos:** Enviar mensagens (Sua conexão), Gerenciar atendimentos, Ver atendimentos (Sua conexão)
- **Automação:** Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Enviar e cancelar campanhas, Gerenciar campanhas, Ver campanhas (Próprias), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Ver conexões
- **Contatos:** Exportar contatos, Gerenciar contatos, Gerenciar listas de contatos, Gerenciar segmentos, Registrar eventos de contato, Ver contatos (Seus setores), Ver estatísticas de eventos, Ver listas de contatos (Próprias), Ver segmentos, Vincular contatos
- **Conteúdo:** Gerenciar biblioteca de mídia, Gerenciar respostas rápidas, Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Criar etiquetas, Excluir etiquetas, Ver etiquetas
- **Filas:** Ver filas
- **Integrações MCP:** Gerenciar conexões MCP (Próprias)
- **Painéis e relatórios:** Ver relatório de atendimentos
- **Qualidade:** Ver categorias de classificação, Ver critérios de satisfação
- **Setores:** Ver setores (Que participa)
- **Sinais:** Tratar sinais, Ver sinais
- **Supervisão:** Atuar na supervisão da base, Ver supervisão da base (Seus setores)
- **Usuários e acesso:** Ver usuários

## Analista

Mesmo acesso do Atendente, mais a visão da rede de franquias.

**Pode ser atribuído pelo assistente**, se o seu próprio usuário tiver pelo menos esse acesso.

Só existe em empresas que são a matriz de uma rede; nelas, vê também os dados da rede.

- **Agendamentos:** Ver agendamentos
- **Atendimentos:** Enviar mensagens (Sua conexão), Gerenciar atendimentos, Ver atendimentos (Sua conexão)
- **Automação:** Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Enviar e cancelar campanhas, Gerenciar campanhas, Ver campanhas (Próprias), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Ver conexões
- **Contatos:** Exportar contatos, Gerenciar contatos, Gerenciar listas de contatos, Gerenciar segmentos, Registrar eventos de contato, Ver contatos (Seus setores), Ver estatísticas de eventos, Ver listas de contatos (Próprias), Ver segmentos, Vincular contatos
- **Conteúdo:** Gerenciar biblioteca de mídia, Gerenciar respostas rápidas, Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Criar etiquetas, Excluir etiquetas, Ver etiquetas
- **Filas:** Ver filas
- **Integrações MCP:** Gerenciar conexões MCP (Próprias)
- **Ligações:** Ouvir gravações e transcrições de ligações
- **Painéis e relatórios:** Ver relatório de atendimentos
- **Qualidade:** Ver categorias de classificação, Ver critérios de satisfação, Ver qualidade do atendimento
- **Setores:** Ver setores (Que participa)
- **Sinais:** Tratar sinais, Ver sinais
- **Supervisão:** Atuar na supervisão da base, Ver supervisão da base (Seus setores)
- **Usuários e acesso:** Ver usuários

## Supervisor

Líder de equipe: vê e atua em todos os atendimentos, contatos e campanhas da conta, gerencia etiquetas, agendamentos e ações de contato, e acompanha a saúde das conexões. Não administra a conta.

**Pode ser atribuído pelo assistente**, se o seu próprio usuário tiver pelo menos esse acesso.

- **Agendamentos:** Gerenciar agendamentos, Ver agendamentos
- **Atendimentos:** Atribuir atendimentos a outras pessoas, Enviar mensagens (Qualquer conexão), Gerenciar atendimentos, Ver atendimentos (Todos)
- **Automação:** Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Enviar e cancelar campanhas, Gerenciar campanhas, Ver campanhas (Todas), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Ver conexões, Ver saúde das conexões
- **Contatos:** Exportar contatos, Gerenciar contatos, Gerenciar listas de contatos, Gerenciar segmentos, Registrar eventos de contato, Ver contatos (Todos), Ver estatísticas de eventos, Ver listas de contatos (Todas), Ver painel de ações de contato, Ver segmentos, Vincular contatos
- **Conteúdo:** Gerenciar biblioteca de mídia, Gerenciar respostas rápidas, Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Criar etiquetas, Editar etiquetas, Excluir etiquetas, Ver etiquetas
- **Filas:** Ver filas
- **Integrações MCP:** Gerenciar conexões MCP (Próprias)
- **Ligações:** Atender ligações, Fazer ligações, Ouvir gravações e transcrições de ligações
- **Painéis e relatórios:** Ver painéis e relatórios, Ver relatório de atendimentos
- **Qualidade:** Revisar avaliações de qualidade, Ver categorias de classificação, Ver critérios de satisfação, Ver qualidade do atendimento
- **Setores:** Ver setores (Todos)
- **Sinais:** Tratar sinais, Ver sinais
- **Supervisão:** Atuar na supervisão da base, Ver supervisão da base (Todos)
- **Usuários e acesso:** Ver usuários

## Gestor

Visão somente leitura de toda a conta, para donos e diretores: atendimentos, contatos, campanhas, painéis, auditoria, consumo e rede. Não atende nem altera configurações.

**Pode ser atribuído pelo assistente**, se o seu próprio usuário tiver pelo menos esse acesso.

- **Agendamentos:** Ver agendamentos
- **Assuntos:** Ver assuntos emergentes
- **Atendimentos:** Ver atendimentos (Todos)
- **Automação:** Ver chatbots, Ver integrações, Ver WhatsApp Flows
- **Campanhas:** Ver campanhas (Todas), Ver modelos de mensagem
- **Chat interno:** Usar o chat interno
- **Conexões:** Ver conexões, Ver saúde das conexões
- **Consumo e faturamento:** Ver consumo e faturas
- **Contatos:** Ver contatos (Todos), Ver estatísticas de eventos, Ver listas de contatos (Todas), Ver painel de ações de contato, Ver segmentos
- **Conteúdo:** Ver biblioteca de mídia, Ver listas de arquivos, Ver respostas rápidas
- **Etiquetas:** Ver etiquetas
- **Filas:** Ver filas
- **Integrações MCP:** Gerenciar conexões MCP (Próprias), Usar o conector MCP
- **Ligações:** Ouvir gravações e transcrições de ligações
- **Painéis e relatórios:** Ver painéis e relatórios, Ver relatório de atendimentos
- **Qualidade:** Ver categorias de classificação, Ver critérios de satisfação, Ver qualidade do atendimento
- **Setores:** Ver setores (Todos)
- **Sinais:** Ver sinais
- **Supervisão:** Ver supervisão da base (Todos)
- **Usuários e acesso:** Ver registros de atividade, Ver usuários

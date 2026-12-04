<!-- GERADO de backend/src/mcp/plugin/shared/acoes.md. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Ações a partir dos achados

Cada achado da análise vira uma ação com dono e lugar. Use a tabela para propor ações concretas; marque em cada uma se dá para fazer **aqui** (com as ferramentas desta conversa), **no app da Zely** ou **na operação** (fora da Zely). Toda ação precisa citar o achado que a justifica (número ou ids de atendimentos).

| Tipo de achado | Ação | Onde |
|---|---|---|
| Pergunta que se repete e tem resposta padrão (horário, prazo, segunda via, status) | Criar ou ajustar um ramo de chatbot que responda sozinho ou colete os dados antes de passar para uma pessoa (siga a skill criar-chatbot; ferramentas `list_chatbots`, `get_chatbot`, `create_chatbot`, `save_chatbot_graph`) | Aqui (rascunho); publicar e ligar à conexão é no app |
| O cliente não sabe de algo que a empresa já sabe (atraso, mudança, regra) | Mensagem proativa ou campanha para quem é afetado, antes de o cliente perguntar | No app (campanhas) |
| Falta de produto, de vaga na agenda, de estoque, ou problema de entrega ou pagamento | Levar ao responsável da operação o problema com o tamanho (quantos atendimentos, quanto da insatisfação) e exemplos | Na operação |
| Um processo obriga o cliente a um passo extra (enviar comprovante, repetir dados) | Propor a mudança do processo ou automatizar o passo; medir de novo depois | Na operação, ou aqui com um chatbot que colete o dado |
| Um atendente demora mais que a equipe ou concentra insatisfação | Conversa de orientação com os exemplos; meta de primeira resposta | No app (Configurações › Meta de 1ª resposta) e com a pessoa |
| Uma fila ou um horário inteiro demora | Redistribuir atendentes entre filas ou turnos; revisar o horário de atendimento | No app (filas e horários) |
| A mesma falha aparece em quase toda a equipe | Tratar como processo ou treinamento coletivo, não como falha de uma pessoa | Na operação |
| O motivo atribuído pela IA não faz sentido para o negócio | Revisar as categorias de motivo e o contexto do negócio | No app (Configurações › Classificação) |
| Nada disso: o problema é pequeno ou a amostra é pouca | Não propor ação; sugerir acompanhar no próximo período com `get_service_changes` | Aqui |

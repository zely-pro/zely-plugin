<!-- GERADO de backend/src/mcp/semantic/catalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Métricas de atendimento

As chaves abaixo são as aceitas em `metrics` por `analyze_service_tickets`. As outras ferramentas usam as mesmas chaves; em `get_agent_performance` algumas são medidas por pessoa (o resultado traz a definição de cada uma em `definitions`). Tempos vêm em segundos; percentuais, de 0 a 100.

| Métrica | Nome | Unidade | O que mede |
|---|---|---|---|
| `count` | Atendimentos | contagem | Atendimentos (um por conversa por dia). |
| `avg_first_response_s` | Tempo até a primeira resposta | segundos | Média do tempo entre a primeira mensagem do cliente e a primeira resposta da empresa. |
| `avg_agent_response_s` | Tempo médio de resposta (TMR) | segundos | Média do tempo que a empresa (atendente ou IA) leva para responder o cliente. |
| `avg_agent_response_business_hours_s` | TMR em horário comercial | segundos | Tempo médio de resposta da empresa considerando apenas 8h–18h (horário de Brasília). |
| `avg_agent_response_excl_pauses_s` | TMR sem pausas | segundos | Tempo médio de resposta em horário comercial, descontando pausas do atendente. |
| `avg_customer_reply_s` | Tempo de resposta do cliente | segundos | Média do tempo que o cliente leva para responder a empresa. |
| `avg_service_time_s` | Duração do atendimento | segundos | Média do tempo entre a primeira e a última mensagem do dia. |
| `messages_sent` | Mensagens enviadas | contagem | Mensagens enviadas pela empresa. |
| `messages_received` | Mensagens recebidas | contagem | Mensagens enviadas pelos clientes. |
| `ai_share_pct` | Participação da IA | percentual | % de atendimentos em que a IA enviou ao menos uma mensagem. |
| `satisfied_pct` | Satisfação | percentual | % de atendimentos avaliados pela IA como Satisfeito ou Muito Satisfeito, entre os classificáveis. |
| `dissatisfied_pct` | Insatisfação | percentual | % de atendimentos avaliados como Insatisfeito ou Muito Insatisfeito, entre os classificáveis. |
| `unclassifiable_pct` | Não classificáveis | percentual | % dos atendimentos analisados em que não foi possível avaliar a satisfação. |
| `classified_count` | Atendimentos avaliados | contagem | Atendimentos com satisfação avaliada pela IA: a base de satisfied_pct e dissatisfied_pct. Com menos de 30, os percentuais não sustentam conclusões. |
| `analyzed_count` | Atendimentos analisados | contagem | Atendimentos que a IA analisou, avaliáveis ou não: a base de unclassifiable_pct. Os demais não foram analisados (em empresas Boticário, só conversas com revendedoras são analisadas). |

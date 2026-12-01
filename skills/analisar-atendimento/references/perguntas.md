# Perguntas comuns e como responder

Para cada pergunta: a ferramenta, o que pedir, como apresentar e o cuidado. As chaves de métricas e recortes estão em [metricas.md](metricas.md) e [recortes-e-filtros.md](recortes-e-filtros.md).

## Qual ferramenta para qual pergunta

| O usuário quer | Ferramenta |
|---|---|
| Uma visão geral de um período, com a comparação com o período anterior | `get_service_summary` |
| Comparar pessoas (quem atende mais, quem demora, quem tem melhor avaliação) | `get_agent_performance` |
| Satisfação: taxa, distribuição, por fila, atendente, motivo ou dia | `get_satisfaction_breakdown` |
| Por que os clientes entram em contato; quais motivos geram insatisfação | `get_reason_breakdown` |
| Qualquer outro cruzamento: por hora, dia da semana, fila, conexão, canal; duas dimensões juntas; uma métrica específica | `analyze_service_tickets` |
| Ver os atendimentos por trás de um número | `list_service_tickets`, depois `get_service_ticket` |
| Achar o ID de uma fila, atendente ou conexão citado pelo nome | `get_workspace` |
| Confirmar as métricas e recortes que existem | `list_metrics` |

Limites que mudam o plano:

- `analyze_service_tickets`: até 92 dias por consulta, até 2 recortes em `group_by`, até 1000 linhas (se `truncated` vier `true`, o resultado está incompleto: reduza o período ou o recorte).
- `list_service_tickets`: até 31 dias por consulta, com paginação (`cursor`).
- `get_reason_breakdown` com `include_samples`: até 31 dias, e precisa de acesso aos registros de atendimento.
- Para um período maior que o limite, faça mais de uma consulta e diga que juntou os resultados.

## “Como foi o atendimento (na semana passada, este mês…)?”

- **Ferramenta:** `get_service_summary` com o período.
- **O que vem:** os indicadores do período (`current`), os do período anterior de mesmo tamanho (`previous`), a variação (`deltaPct`) e quantos tickets estão abertos agora (`openTickets`).
- **Como apresentar:** comece pelo volume, depois os tempos (primeira resposta, tempo médio de resposta, duração), depois satisfação e insatisfação, depois a participação da IA. Diga com o que está comparando (as datas de `previousPeriod`). Destaque o que mais mudou.
- **Cuidado:** `openTickets` é o número de agora, não do período. A comparação é sempre com o período imediatamente anterior de mesmo tamanho, não com “o mesmo período do mês passado”. O resumo traz satisfação e insatisfação, mas não quantos atendimentos ficaram sem classificação: se a satisfação for o ponto, use `get_satisfaction_breakdown`.

## “Compare este mês com o mês passado” (dois períodos escolhidos)

- **Ferramenta:** duas consultas, uma para cada período. Use `get_service_summary` (ou `analyze_service_tickets` com as mesmas métricas) com `preset: "this_month"` e depois `preset: "last_month"`, e compare os dois `current`.
- **Por quê duas:** a comparação embutida do resumo usa os dias imediatamente anteriores ao período, na mesma quantidade. `this_month` vai do dia 1º até hoje; no dia 12, a comparação embutida seria com os 12 dias antes do dia 1º, não com o mês passado do calendário.
- **Como apresentar:** uma tabela com os dois períodos lado a lado. Meses têm tamanhos diferentes e o mês atual pode estar incompleto: para volume, mostre também a média por dia e diga quantos dias cada período tem.

## “Quem demora mais para responder?” (comparar atendentes)

- **Ferramenta:** `get_agent_performance` com o período. Para alguns atendentes, `userIds`.
- **O que olhar:** `avg_first_response_s` e `avg_agent_response_s`, sempre junto com `count` (quantos atendimentos a pessoa fez).
- **Como apresentar:** uma tabela por atendente, do mais lento ao mais rápido, com o volume ao lado. Pessoas com poucos atendimentos ficam fora do ranking, citadas à parte.
- **Cuidado:** a ferramenta também devolve as pausas de cada pessoa (`pauses`, `pausedSeconds`): considere-as antes de concluir. Para o tempo de resposta descontando pausas existe a métrica `avg_agent_response_excl_pauses_s` em `analyze_service_tickets`. Satisfação e participação da IA valem sobre `ledConversations`, não sobre `count`. `unassigned` não é uma pessoa: são atendimentos só de IA ou sem atendente.

## “Por que os clientes estão insatisfeitos?”

- **Ferramenta:** `get_reason_breakdown` com o período. Ele traz, por motivo e submotivo, o volume, a insatisfação e a duração média.
- **O que olhar:** motivos com `dissatisfied_pct` alto **e** volume relevante. Um motivo com 40% de insatisfação e 5 atendimentos pesa menos que um com 25% e 300.
- **Para ir mais fundo:** `include_samples: true` traz até 3 atendimentos recentes dos 5 principais motivos, com a explicação da IA. Ou liste os atendimentos insatisfeitos de um motivo com `list_service_tickets` (filtros `reasons` e `sentiments`) e abra um com `get_service_ticket`.
- **Como apresentar:** diga sobre o que os clientes reclamam mais e onde a insatisfação se concentra. Os dados mostram o assunto, não a causa: para o porquê, é preciso ler as conversas.
- **Cuidado:** “Não classificável” aparece como um motivo na lista, com volume próprio: são os atendimentos em que a IA não identificou o motivo. Já o percentual de insatisfação de cada motivo é calculado só entre os atendimentos cuja satisfação pôde ser avaliada (ficam fora os “Não foi possível classificar” e os ainda não analisados).

## “Quais são os horários de pico?”

- **Ferramenta:** `analyze_service_tickets` com `metrics: ["count"]` e `group_by: ["hour"]`. Para ver o padrão da semana, `["weekday"]`; para os dois juntos, `["weekday", "hour"]`.
- **Como apresentar:** as faixas mais cheias e as mais vazias, não a lista inteira de horas. `hour` é a hora em que o atendimento começou, no fuso da empresa; `weekday` vai de 1 (segunda) a 7 (domingo).
- **Cuidado:** use pelo menos algumas semanas de dados; um dia atípico distorce a hora.

## “Quanto a IA está atendendo?”

- **Ferramenta:** `get_service_summary` para o número geral (`ai_share_pct`); `analyze_service_tickets` com `metrics: ["count", "ai_share_pct"]` e um recorte (`queue`, `day`, `reason`) para ver onde.
- **Comparar com e sem IA:** duas consultas com o filtro `hasAi` (`true` e `false`) e as mesmas métricas (por exemplo `satisfied_pct`, `avg_first_response_s`).
- **Cuidado:** `ai_share_pct` é a parte dos atendimentos em que a IA enviou ao menos uma mensagem, não a parte que ela resolveu sozinha.

## “Como está a satisfação?”

- **Ferramenta:** `get_satisfaction_breakdown` com o período; `group_by` para quebrar por fila, atendente, motivo, dia ou semana.
- **O que vem:** as taxas gerais (`overall`), a distribuição por valor (`distribution`) e, se pedido, a quebra (`byGroup`).
- **Como apresentar:** a taxa de satisfação e a de insatisfação, quantos atendimentos foram classificados, e a distribuição se ajudar.
- **Cuidado:** leia `unclassifiable_pct` e a contagem de “não analisado” primeiro. Com poucos classificados, diga o número absoluto (“1 de 4”) em vez de um percentual.

## “Me mostra os atendimentos por trás desse número”

- **Ferramenta:** `list_service_tickets` com o mesmo período e os mesmos filtros da pergunta anterior; depois `get_service_ticket` com o `id` de um deles. `include_transcript: true` traz as mensagens, se a conexão tiver acesso às conversas.
- **Como apresentar:** uma lista curta (data, cliente, atendente, motivo, satisfação) e ofereça abrir um. Não despeje dezenas de linhas.
- **Cuidado:** são dados de clientes. Mostre o necessário para a pergunta.

## Cruzar métricas e recortes

`analyze_service_tickets` aceita várias métricas e até dois recortes de uma vez. Combinações úteis:

- Tempo de resposta por fila: `metrics: ["count", "avg_first_response_s", "avg_agent_response_s"]`, `group_by: ["queue"]`.
- Evolução diária do volume e da satisfação: `metrics: ["count", "satisfied_pct"]`, `group_by: ["day"]`.
- Receptivo e ativo: `group_by: ["interaction_type"]` (receptivo: o cliente iniciou; ativo: a empresa iniciou).
- Motivo por fila: `group_by: ["queue", "reason"]`, com `metrics: ["count"]`.
- Tempo de resposta só em horário comercial: `avg_agent_response_business_hours_s`; descontando pausas, `avg_agent_response_excl_pauses_s`.

Peça sempre `count` junto com médias e percentuais: é o que diz se o grupo tem atendimentos suficientes para o número valer.

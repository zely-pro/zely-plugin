<!-- GERADO de backend/src/mcp/semantic/catalog.ts e do esquema de analyze_service_tickets. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Recortes, períodos e filtros

## Recortes (`group_by`)

| Recorte | Agrupa por |
|---|---|
| `day` | Dia |
| `week` | Semana (segunda-feira) |
| `hour` | Hora de início |
| `weekday` | Dia da semana (1=segunda) |
| `queue` | Fila/setor |
| `agent` | Atendente (quem atendeu) |
| `connection` | Conexão |
| `channel` | Tipo de canal |
| `reason` | Motivo |
| `sub_reason` | Submotivo |
| `sentiment` | Satisfação |
| `interaction_type` | Tipo (receptivo/ativo) |

## Período (`period`)

- `preset`: um de `today`, `yesterday`, `last_7d`, `last_30d`, `this_month`, `last_month`, `last_90d`.
- ou `start` e `end`: datas no formato `AAAA-MM-DD`, as duas incluídas.
- Período no fuso da empresa. Use preset (today, yesterday, last_7d, last_30d, this_month, last_month, last_90d) ou start e end (YYYY-MM-DD, inclusivos). Padrão: last_30d.

## Filtros (`filters`)

| Filtro | Valores | O que filtra |
|---|---|---|
| `queueIds` | lista de IDs | IDs de filas (get_workspace). |
| `userIds` | lista de IDs | IDs de atendentes (get_workspace): atendimentos que eles atenderam. |
| `whatsappIds` | lista de IDs | IDs de conexões (get_workspace). |
| `interactionType` | `ativo`, `receptivo` | receptivo = cliente iniciou; ativo = empresa iniciou. |
| `sentiments` | lista de: `Muito Satisfeito`, `Satisfeito`, `Neutro`, `Insatisfeito`, `Muito Insatisfeito`, `Não foi possível classificar` | — |
| `reasons` | lista de textos | Motivos exatamente como aparecem em get_reason_breakdown. |
| `hasAi` | `true` ou `false` | true = só atendimentos em que a IA respondeu; false = só sem IA. |

## Valores de satisfação

Avaliados por IA em cada atendimento: `Muito Satisfeito`, `Satisfeito`, `Neutro`, `Insatisfeito`, `Muito Insatisfeito`, `Não foi possível classificar`. Um atendimento ainda não analisado aparece como `Não analisado` no recorte `sentiment`.

---
name: analisar-atendimento
description: Use quando o usuário perguntar sobre os números do atendimento da empresa na Zely (volume, tempo de resposta, satisfação, motivos de contato, desempenho por atendente, fila ou horário, participação da IA), pedir uma comparação entre períodos, quiser saber o que uma métrica significa, ou quiser ver os atendimentos por trás de um número.
---

# Analisar o atendimento na Zely

## O que os números medem

- **Atendimento:** a unidade de tudo. Em geral é uma conversa com um cliente em um dia: a mesma conversa que continua no dia seguinte conta como outro atendimento (algumas empresas contam por sessão de atendimento, não por dia). Não é o mesmo que ticket.
- **Período:** os dias são contados no fuso da empresa. As ferramentas devolvem em `period` as datas que realmente usaram.
- **Tempos:** vêm em **segundos**. Converta antes de mostrar (ex.: 312 s → 5 min 12 s).
- **Satisfação e motivo:** não são respostas de pesquisa. São avaliados por IA em cada atendimento, a partir da conversa. `satisfied_pct` e `dissatisfied_pct` são calculados só entre os atendimentos que a IA conseguiu classificar; `unclassifiable_pct` diz quantos ela não conseguiu.
- **Atendente:** o trabalho (atendimentos, mensagens, tempos) conta para quem atendeu cada parte da conversa; uma transferência credita as duas pessoas. Satisfação e participação da IA contam para quem liderou a conversa. Atendimentos só de IA ou automação aparecem em `unassigned`.

O significado exato de cada métrica está em [references/metricas.md](references/metricas.md). Use essas definições ao explicar um número; não invente outra.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível** (`get_service_summary`, `list_metrics`): o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele da Zely. Sem isso você pode explicar o que cada métrica significa, mas **não tem número nenhum**: não estime, não dê exemplos com valores.
- **Falta `list_service_tickets` ou `get_service_ticket`:** a conexão não tem acesso aos registros de atendimento. Os números agregados continuam disponíveis; diga que não dá para abrir os atendimentos individuais por aqui.
- **Uma ferramenta recusa por permissão:** diga qual dado ficou de fora e que o acesso depende do perfil do usuário na Zely.

## Método de trabalho

1. **Entenda a pergunta e o período.** Se o usuário não disse o período, use os últimos 30 dias (`last_30d`) e diga isso na resposta. “Hoje” (`today`), “ontem” (`yesterday`), “este mês” (`this_month`) e “mês passado” (`last_month`) têm `preset`. Semanas não têm: “semana passada” é a semana de segunda a domingo anterior, e “Esta semana” vai da segunda-feira até hoje; nos dois casos passe `start` e `end`. `last_7d` são os últimos 7 dias corridos, não uma semana do calendário.
2. **Escolha a ferramenta mais direta** pela tabela em [references/perguntas.md](references/perguntas.md). Regra geral: uma visão geral ou comparação com o período anterior é `get_service_summary`; uma pergunta sobre pessoas é `get_agent_performance`; satisfação é `get_satisfaction_breakdown`; motivos é `get_reason_breakdown`; qualquer outro cruzamento é `analyze_service_tickets`.
3. **Se o usuário citou um nome** (uma fila, um atendente, uma conexão), chame `get_workspace` para achar o ID antes de filtrar. Os filtros recebem IDs, não nomes.
4. **Consulte e leia o resultado inteiro**, inclusive `period`, `definitions` e `truncated`.
5. **Responda** seguindo as regras abaixo. Ofereça, no fim, **um** próximo passo útil (ex.: quebrar por atendente ou por motivo).

Se a pergunta for por que algo acontece ou o que fazer, siga a skill investigar-motivos (motivos e reclamações) ou diagnosticar-equipe (atendentes).

Métricas e recortes aceitos por `analyze_service_tickets`: [references/metricas.md](references/metricas.md) e [references/recortes-e-filtros.md](references/recortes-e-filtros.md). `list_metrics` devolve a mesma lista direto do servidor; chame se precisar confirmar.

## Regras para responder

- **Diga sempre o período e a amostra:** as datas que a ferramenta usou e quantos atendimentos entraram na conta.
- **Só números que a ferramenta devolveu.** Se você calcular algo a partir deles (uma média por dia, uma quantidade a partir de um percentual), diga que é uma conta sua e que é aproximada. Nunca preencha um número que falta.
- **Amostra pequena não é conclusão.** Com menos de uns 30 atendimentos em um grupo, mostre o número e avise que é pouco para concluir. Para satisfação, a base é `classified_count` (os atendimentos que a IA avaliou), não `count`. Não faça ranking com grupos assim.
- **Olhe `unclassifiable_pct` antes de falar de satisfação.** Se a maior parte não foi classificada, a satisfação descreve poucos atendimentos: diga quantos. `get_service_summary` não devolve `unclassifiable_pct` nem quantos foram classificados; quando a satisfação for o centro da resposta, chame `get_satisfaction_breakdown`.
- **Variação de percentual se fala em pontos percentuais.** Satisfação de 76,9% para 71,4% caiu 5,5 pontos percentuais. Não use para isso o `deltaPct` do resumo, que é a variação relativa (ali seria -7,2%) e confunde. Para contagens e tempos, a variação relativa serve.
- **Período incompleto:** “este mês” e “hoje” ainda estão em andamento. Diga isso ao comparar com um período fechado, e compare médias por dia quando os períodos têm tamanhos diferentes.
- **Não afirme causa.** Dois números que mudaram juntos (tempo de resposta e satisfação) são uma pista, não uma prova. Diga “acompanha”, não “causou”, e sugira como verificar.
- **Sem dados é uma resposta.** Se o período não tem atendimentos, diga isso e sugira outro período.
- **Dados de clientes:** nome e telefone aparecem nos registros. Mostre só o que a pergunta precisa.

## Onde está cada coisa

| Preciso de | Leia |
|---|---|
| Qual ferramenta, métricas e recorte usar para cada pergunta, e como apresentar | [references/perguntas.md](references/perguntas.md) |
| O que cada métrica mede e a unidade | [references/metricas.md](references/metricas.md) |
| Recortes (`group_by`), períodos e filtros aceitos | [references/recortes-e-filtros.md](references/recortes-e-filtros.md) |
| As ferramentas e o que cada uma devolve | [references/ferramentas.md](references/ferramentas.md) |

Os arquivos `metricas.md`, `recortes-e-filtros.md` e `ferramentas.md` são gerados a partir do servidor da Zely: o que está neles é o que o servidor aceita.

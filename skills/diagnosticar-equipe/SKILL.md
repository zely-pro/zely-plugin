---
name: diagnosticar-equipe
description: Use quando o usuário quiser saber quais atendentes precisam de atenção, por que um atendente vai mal, como melhorar o desempenho da equipe, ou montar um plano de orientação (coaching) por pessoa.
---

# Diagnosticar a equipe

O objetivo é apontar **quem precisa de atenção, por quê e o que fazer**, com evidência, e separar o que é da pessoa do que é do processo. Não é um ranking para premiar ou punir.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível:** o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele. Sem isso não há número nenhum: não estime.
- **Falta `sample_service_explanations`:** a conexão não tem acesso aos registros de atendimento. Dá para comparar os números, mas não explicar o porquê; diga isso.
- **Uma ferramenta recusa por permissão:** diga qual dado ficou de fora e que o acesso depende do perfil do usuário na Zely.

## Método

1. **Contexto.** Chame `get_workspace` para os atendentes e as filas. Se o usuário não disse o período, use os últimos 30 dias e diga isso.
2. **Triagem.** Chame `get_agent_performance` e compare cada pessoa com a equipe: volume, tempo até a primeira resposta, tempo de resposta, insatisfação. A linha `unassigned` não é uma pessoa (são atendimentos só de IA ou automação, ou sem atendente).
3. **Escolha quem olhar.** Só pessoas com pelo menos 30 atendimentos e pior que a equipe em alguma métrica. Diga quantas ficaram de fora por terem poucos atendimentos. Nunca apresente um ranking completo: liste quem precisa de atenção e por quê.
4. **Explique cada pessoa.**
   - `sample_service_explanations` com `filters` `userIds` da pessoa e `sentiments` Insatisfeito e Muito Insatisfeito: agrupe as explicações em 2 ou 3 padrões (demora, falta de retorno, informação errada, tom).
   - `get_service_changes` com o mesmo `userIds` para saber se piorou recentemente e em quê.
5. **Pessoa ou processo.** Se o mesmo sintoma aparece em quase toda a equipe, ou uma fila inteira demora para todos, é um problema de **processo** (fila, horário, volume, regra), não de orientação individual. Diga isso com os números.
6. **Plano.** Use [references/acoes.md](references/acoes.md) para as ações e [references/segmentos.md](references/segmentos.md) para o que costuma importar no tipo de negócio.

As ferramentas e o que cada uma devolve estão em [references/ferramentas.md](references/ferramentas.md).

O checklist de qualidade do atendimento (critérios avaliados pela IA) ainda não está disponível por aqui. Não invente critérios: use só as métricas e as explicações.

## Como responder

Para cada pessoa:

1. **O quê:** a métrica em que está pior, com o número dela e o da equipe.
2. **Evidência:** 1 ou 2 padrões das explicações e 1 ou 2 ids de atendimentos.
3. **Causa provável**, como hipótese (“pode ser…”, “os exemplos sugerem…”).
4. **De 1 a 3 ações de orientação**, específicas.

Depois, as ações de processo que valem para a equipe toda. Termine com **um** próximo passo.

## Regras

- Diga sempre o período e quantos atendimentos entraram na conta de cada pessoa.
- Menos de 30 atendimentos não sustenta conclusão sobre uma pessoa. Na satisfação, conte os avaliados (`classified_count`), não o total.
- Satisfação e motivo são avaliações da IA e podem errar; uma pessoa não é julgada por um atendimento.
- Não afirme causa: “acompanha”, não “causou”.
- Uma recomendação sem evidência não entra.
- Não repita nomes ou telefones de clientes.

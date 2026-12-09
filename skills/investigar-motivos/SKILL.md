---
name: investigar-motivos
description: Use quando o usuário quiser saber do que os clientes reclamam ou por que procuram a empresa, o que está por trás de um motivo de atendimento, o que mudou nos motivos, ou o que fazer para reduzir contatos ou insatisfação.
---

# Investigar os motivos dos atendimentos

O objetivo é sair de “o motivo X cresceu” para “o problema concreto é Y, acontece em tantos atendimentos, e dá para fazer Z”. Os motivos e submotivos são categorias; o problema concreto está nas **explicações** que a IA escreveu para cada atendimento.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível:** o conector não está ligado. Diga ao usuário para adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele. Sem isso não há número nenhum: não estime.
- **Falta `sample_service_explanations`:** a conexão não tem acesso aos registros de atendimento. Dá para mostrar os motivos e o que mudou, mas não o problema por trás deles; diga isso.
- **Uma ferramenta recusa por permissão:** diga qual dado ficou de fora e que o acesso depende do perfil do usuário na Zely.

## Método

1. **Contexto.** Chame `get_workspace`. Leia `company.businessContext` (o negócio descrito pela própria empresa) e as categorias de motivo. Se o usuário não disse o período, use os últimos 30 dias e diga isso.
2. **Priorize.** Chame `get_reason_breakdown` e `get_service_changes` com `dimensions` `reason` e `sub_reason`. Impacto = volume × insatisfação; a tendência desempata. Escolha os 3 a 5 motivos ou submotivos de maior impacto. Se o usuário já apontou um motivo, vá direto para ele.
3. **Abra cada motivo.** Chame `sample_service_explanations` com o recorte (`filters` com `reasons` e `subReasons`; para reclamações, `sentiments` Insatisfeito e Muito Insatisfeito). O limite é de 31 dias por consulta.
   - Leia todas as explicações e agrupe em **problemas concretos que se repetem** (um produto, uma etapa, um prazo, uma regra).
   - Para cada problema, dê a proporção na amostra e diga que é uma **estimativa**: “cerca de 6 em cada 10 das 100 explicações da amostra (de `total` atendimentos no recorte)”.
   - Cite 1 ou 2 explicações curtas como exemplo, sem nome de cliente. Abra um atendimento com `get_service_ticket` só quando mostrar a conversa ajudar.
4. **Problema pequeno escondido.** Um problema raro some numa amostra grande. Antes de pedir mais, estreite o recorte: um submotivo, só insatisfeitos, uma fila, uma conexão.
5. **Dono de cada problema.** Classifique: **atendimento** (como a equipe responde), **automação** (um chatbot ou a IA poderia responder), **operação** (estoque, agenda, entrega, pagamento, sistema) ou **informação** (o cliente não sabe algo que a empresa já sabe).
6. **Ações.** Para cada problema, proponha de 1 a 3 ações a partir de [references/acoes.md](references/acoes.md), dizendo se dá para fazer aqui, no app ou na operação. Para dicas do que olhar conforme o tipo de negócio, veja [references/segmentos.md](references/segmentos.md).

As ferramentas e o que cada uma devolve estão em [references/ferramentas.md](references/ferramentas.md).

## Como responder

Para cada problema, nesta ordem:

1. **O quê:** o problema concreto, em uma frase.
2. **Quanto:** atendimentos no recorte, a estimativa a partir da amostra e, se houver, a variação em relação ao período anterior.
3. **Evidência:** 1 ou 2 explicações ou ids de atendimentos.
4. **Dono** e **ações**.

Termine com **um** próximo passo (ex.: “quer que eu monte o ramo do chatbot para a dúvida de prazo?”).

## Regras

- Diga sempre o período e a amostra. Só números que as ferramentas devolveram; uma conta sua é marcada como aproximada.
- Grupos com menos de 30 atendimentos não sustentam conclusão: mostre e avise. Na insatisfação, a base é `classified_count`.
- Motivo e satisfação são avaliações da IA e podem errar. Se uma explicação não combina com o motivo, diga.
- Não afirme causa: “acompanha”, não “causou”.
- Uma recomendação sem evidência não entra.
- Não repita nomes ou telefones de clientes.

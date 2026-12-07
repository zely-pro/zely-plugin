<!-- GERADO de backend/src/mcp/guides/sectorCatalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# O que um setor tem

Cada seção é um recurso de um setor (a tela Setores do app: uma carteira de contatos com sua equipe). “Campo” é o nome usado nas ferramentas de setores.

## Nome

Campo: `name`. Pelo assistente: altera.

Nome do setor. Na importação, um setor citado pelo nome é procurado entre os setores da empresa sem diferenciar maiúsculas; se não existir, é criado.

**Regra:** Dois setores com o mesmo nome (sem diferenciar maiúsculas) tornam o nome ambíguo: use o sectorId. De 2 a 255 caracteres.

## Quem atualiza o setor

Campo: `managedBy`. Pelo assistente: só mostra.

app: o setor é mantido à mão, no app ou por aqui. api: a integração da empresa também atualiza o setor e a próxima sincronização da lista completa substitui os contatos dele. sync: setor sincronizado (Boticário), que não pode ser alterado por aqui nem no app.

## Contatos (carteira)

Campo: `contacts`. Pelo assistente: altera.

Os clientes do setor. Um contato pode estar em vários setores. Um telefone que não é contato da empresa vira contato novo, com o nome enviado (ou o próprio número).

**Regra:** No máximo 2000 contatos por chamada de import_sectors, somando todos os setores, e 1000 por chamada de move_sector_contacts e remove_sector_contacts.

**Cuidados:**
- No modo replace, quem não está na lista sai do setor (o contato continua na empresa).
- Telefones sem DDI são lidos como do Brasil (55).

## Usuários do setor

Campo: `users`. Pelo assistente: altera.

As pessoas da equipe que fazem parte do setor. Quem está no setor pode ver as conversas dos contatos dele, conforme o perfil de acesso; quem sai deixa de vê-las na hora.

**Regra:** Na importação, os usuários vão por e-mail e só usuários ativos da empresa entram; e-mails desconhecidos são listados em unknownEmails. Alterar usuários pede a permissão de gerenciar usuários.

## Modo da importação

Campo: `mode`. Pelo assistente: altera.

add: coloca os contatos da lista no setor e não tira ninguém. replace: a lista passa a ser a carteira inteira do setor; quem não está nela sai.

## Prévia

Campo: `previewId`. Pelo assistente: altera.

Toda alteração é feita em duas chamadas: sem previewId a ferramenta só mostra o que vai mudar e devolve um previewId; com esse previewId e exatamente os mesmos dados, aplica.

**Regra:** A prévia vale por 15 minutos e uma única vez. Qualquer dado diferente pede uma prévia nova.

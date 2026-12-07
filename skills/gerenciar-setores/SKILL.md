---
name: gerenciar-setores
description: Use quando o usuário quiser criar ou atualizar setores da Zely a partir de uma planilha (em qualquer formato), colocar, tirar ou mover contatos entre setores, ver quais contatos estão em um setor, descobrir em qual setor está um cliente, ou colocar e tirar pessoas da equipe de um setor. Setor aqui é a carteira de contatos com sua equipe (tela Setores do app), não a fila de atendimento.
---

# Gerenciar setores na Zely

## O que é um setor

Um setor é uma carteira de clientes com a equipe que cuida dela: a tela **Setores** do app. Cada setor tem contatos e usuários. Quem está em um setor pode ver as conversas dos contatos dele, conforme o perfil de acesso.

- **Um contato pode estar em vários setores.** Mover um contato de um setor para outro não tira ele dos demais.
- **As alterações valem na hora.** Quem sai de um setor deixa de ver as conversas dos contatos dele.
- **Toda alteração é feita em duas chamadas.** A primeira, sem `previewId`, só mostra o que vai mudar e devolve um `previewId`. A segunda, com esse `previewId` e exatamente os mesmos dados, aplica. A prévia vale por 15 minutos e uma vez só; qualquer dado diferente pede uma prévia nova.
- Cada setor tem `managedBy`:
  - `app`: mantido à mão, no app ou por aqui.
  - `api`: a integração da empresa também atualiza o setor; a próxima sincronização da lista completa substitui os contatos dele. Altere só se o usuário entender isso.
  - `sync`: sincronizado de fora (Boticário). Não muda por aqui nem no app.

### “Setor” pode ser duas coisas

- **Carteira de clientes, equipe de vendas, contatos de cada vendedor, importar uma planilha de setores:** é um setor. Use esta habilidade.
- **Departamento de atendimento** (para onde a conversa vai, com horário e atendentes): é uma **fila**. Use a habilidade de filas.
- Se não der para saber, pergunte antes de alterar qualquer coisa.

## Antes de começar: você tem as ferramentas?

- **Nenhuma ferramenta da Zely disponível** (`list_sectors`, `get_workspace`): o conector não está ligado. Peça para o usuário adicionar o conector da Zely, endereço `https://mcp.zely.pro/mcp`, e entrar com o usuário dele da Zely.
- **Faltam `import_sectors`, `move_sector_contacts` e `remove_sector_contacts`:** a conexão foi autorizada sem permissão de alterar, ou antes de os setores poderem ser alterados por aqui. Para resolver: remover a conexão da Zely no assistente, conectar de novo e marcar **Permitir alterações** na tela de autorização. A opção só aparece para quem gerencia setores na Zely.
- **Falta `update_sector_users`, ou `import_sectors` recusa `users`:** colocar e tirar pessoas de um setor pede **Permitir gerenciar usuários**, outra opção da mesma tela, que só aparece para quem gerencia usuários. Enquanto isso, importe só os contatos e diga que as pessoas da equipe entram pelo app, em Setores.
- Em qualquer desses casos, diga com clareza que **nada foi alterado** e não tente outro caminho.

## Método de trabalho para uma planilha

1. **Leia o arquivo inteiro** e descubra, pelo conteúdo, qual coluna é o setor, o telefone, o nome do contato e o e-mail do responsável. Os detalhes de formatos estranhos estão em [references/planilhas.md](references/planilhas.md).
2. **Diga o que entendeu antes de mexer em qualquer coisa:** quais colunas usou, quantos setores, quantos contatos por setor, e quais linhas ficaram de fora e por quê (telefone ilegível, sem setor). Não invente telefones nem setores.
3. **Leia `list_sectors`** e diga quais setores da planilha já existem (pelo nome) e quais serão criados. Nome parecido mas diferente (“Loja Centro” e “Loja do Centro”) é outro setor: pergunte.
4. **Pergunte `add` ou `replace`** se o usuário não disse. `add` só acrescenta. `replace` faz da planilha a carteira inteira de cada setor citado: quem não está nela sai.
5. **Gere a prévia** com `import_sectors` sem `previewId`. Até 2.000 contatos por chamada: em arquivos maiores, faça várias chamadas, sempre com cada setor inteiro em uma só chamada (nunca divida um setor, principalmente em `replace`).
6. **Mostre a prévia:** setores criados e atualizados, contatos novos, contatos que saem (`removed`), setores pulados e o motivo, `unknownEmails`, telefones inválidos e os `warnings`. Espere o “sim”.
7. **Aplique** chamando de novo com o `previewId` e exatamente os mesmos dados. Com várias chamadas, aplique cada prévia com o seu `previewId`.
8. **Relate o resultado da aplicação** (não o da prévia, que pode ter mudado no meio): o que foi criado, colocado e tirado, e o que ficou para fazer no app.

Jeitos prontos de fazer os pedidos mais comuns: [references/receitas.md](references/receitas.md).

## Regras de segurança

- **Nunca aplique sem mostrar a prévia e receber a confirmação.** O servidor exige a prévia, mas é o usuário que precisa ver o que muda.
- **Nunca invente um ID** de setor, contato ou usuário. Use os de `list_sectors`, `list_sector_contacts`, `find_contact_sectors` e `list_users`.
- **`replace` tira contatos.** Diga quantos saem de cada setor antes de aplicar.
- **Não tire ninguém que o usuário não pediu para tirar,** seja contato ou pessoa da equipe.
- **Telefone sem DDI é lido como do Brasil (55).** Se a planilha tiver números de outro país, avise.
- **Não repita nomes e telefones de clientes sem necessidade.** Para mostrar o que muda, prefira contagens e poucos exemplos.
- **Não existe renomear, desativar nem apagar setor por aqui.** Isso é feito no app, em Setores.
- **Não diga que algo foi feito sem o resultado da ferramenta.** Se uma chamada for recusada, diga o motivo que veio na mensagem.

## Onde está cada coisa

| Preciso de | Leia |
|---|---|
| Como ler planilhas em formatos variados | [references/planilhas.md](references/planilhas.md) |
| Como fazer os pedidos mais comuns, passo a passo | [references/receitas.md](references/receitas.md) |
| O que cada recurso do setor faz e os limites | [references/campos.md](references/campos.md) |
| As ferramentas de setores e o que cada uma faz | [references/ferramentas.md](references/ferramentas.md) |

Os arquivos `campos.md` e `ferramentas.md` são gerados a partir do servidor da Zely: o que está neles é o que o servidor aceita.

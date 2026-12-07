# Como ler planilhas de setores

O usuário manda a planilha que já tem. Ninguém precisa arrumar o arquivo antes: você descobre o que é cada coisa e monta as chamadas de `import_sectors`. Quando não der para saber, pergunte; não adivinhe.

## Encontrar as colunas pelo conteúdo

Os títulos variam (“Vendedor”, “Carteira”, “Consultora”, “Loja”, “Fone”, “Cel.”, “WhatsApp”, “Cliente”, “Responsável”) e às vezes não existem. Olhe os valores:

- **Telefone:** sequências de 8 a 13 dígitos, com ou sem parênteses, traços, espaços ou `+55`.
- **Setor:** poucos valores diferentes que se repetem em muitas linhas (nome de loja, região, vendedora, equipe).
- **Nome do contato:** texto que muda quase a cada linha.
- **Responsável (usuário):** e-mails. Só e-mails viram usuários do setor; um nome de pessoa sem e-mail não serve, e você pergunta o e-mail ou deixa para o app.

Se duas colunas puderem ser o setor (por exemplo “Loja” e “Vendedora”), pergunte qual é a carteira que o usuário quer.

## Formatos comuns

- **Uma aba por setor:** o nome da aba é o nome do setor. Abas de resumo, totais ou instruções ficam de fora; diga quais ignorou.
- **Uma coluna por setor** (setores lado a lado, telefones embaixo de cada um): cada coluna é um setor, o título é o nome.
- **Setor como título de bloco** (uma linha com o nome do setor e, embaixo, os clientes até o próximo título): cada bloco é um setor.
- **Linhas de total, subtotal, cabeçalho repetido ou em branco:** ignore.

## Telefones

- Tire tudo que não é dígito. Mantenha `+` só no começo.
- **Sem DDI**, o servidor lê como do Brasil (55); diga isso ao usuário. Número com outro DDI precisa vir com `+`.
- **Sem DDD** (8 ou 9 dígitos): não dá para saber a cidade. Se a planilha tiver uma coluna de cidade ou DDD, use; senão, pergunte o DDD ou deixe essas linhas de fora e liste-as.
- **Vários telefones na mesma célula** (“11 98888-7777 / 11 3333-4444”): cada um vira um contato da lista; o mesmo nome vale para os dois.
- **O mesmo telefone em linhas diferentes do mesmo setor:** envie uma vez. Em setores diferentes, o contato fica nos dois.
- **Fixo:** pode entrar, mas avise que só recebe mensagens se for um número de WhatsApp.

## Antes de chamar

Diga ao usuário, em poucas linhas:

- as colunas que usou para setor, telefone, nome e responsável;
- quantos setores e quantos contatos por setor;
- as linhas que ficaram de fora, com o motivo (sem telefone, telefone ilegível, sem setor, sem DDD);
- o que assumiu (DDI 55, aba ignorada).

Depois siga o método do SKILL.md: setores que já existem, `add` ou `replace`, prévia, confirmação, aplicação.

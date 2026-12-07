# Receitas para setores

Cada receita diz o que ler, o que confirmar e o que chamar. Os nomes dos campos estão em [campos.md](campos.md).

## Importar uma planilha de setores

Pedido típico: “Segue a planilha das vendedoras com as clientes de cada uma. Cria os setores.”

1. Leia o arquivo como em [planilhas.md](planilhas.md) e diga o que entendeu.
2. `list_sectors`: quais já existem, quais serão criados. Setor `sync` será pulado; setor `api` recebe aviso.
3. Pergunte `add` ou `replace` se o usuário não disse.
4. `import_sectors` sem `previewId`, um setor inteiro por chamada quando passar de 2.000 contatos no total.
5. Mostre os totais, quem sai (`removed`), setores pulados, `unknownEmails`, telefones inválidos e `warnings`. Espere a confirmação.
6. `import_sectors` de novo, com o `previewId` e os mesmos dados.
7. Relate o resultado da aplicação.

Se a planilha tiver e-mails de responsáveis e faltar a permissão de gerenciar usuários, importe sem `users` e diga que as pessoas entram pelo app.

## Mover clientes de uma vendedora para outra

Pedido típico: “A Carla saiu. Passa as clientes dela para a Bruna.”

1. `list_sectors`: ache os IDs dos dois setores.
2. Todos os contatos: `list_sector_contacts` do setor de origem, página por página, juntando os `contactId`. Só alguns: use os telefones que o usuário mandou.
3. `move_sector_contacts` sem `previewId` (até 1.000 contatos por chamada). Mostre `moved`, `alreadyInTarget` e `notInSource`. Espere a confirmação.
4. Aplique com o `previewId`.
5. Se a Carla também deve sair da equipe do setor, isso é `update_sector_users` (com a permissão de gerenciar usuários) ou o app.

## Quem está em um setor

1. `list_sectors` para o ID.
2. `list_sector_contacts`, com `search` se o usuário procura alguém. Para contar, `total` basta: não liste tudo sem necessidade.

## Em qual setor está este cliente

1. `find_contact_sectors` com o telefone (em qualquer formato).
2. `status` igual a “not_found” quer dizer que o número não é contato da empresa, ou não é um contato que o usuário pode ver.

## Colocar ou tirar uma pessoa da equipe do setor

1. `list_users` para o ID da pessoa e `list_sectors` para o do setor.
2. `update_sector_users` sem `previewId`, com `addUserIds` ou `removeUserIds`. Diga que quem sai deixa de ver as conversas dos clientes do setor na hora. Espere a confirmação.
3. Aplique com o `previewId`.

## Tirar clientes de um setor

1. Telefones ou IDs dos contatos.
2. `remove_sector_contacts` sem `previewId`; mostre `removed` e `notInSector`; espere a confirmação; aplique.
3. Os contatos continuam na empresa e nos outros setores deles.

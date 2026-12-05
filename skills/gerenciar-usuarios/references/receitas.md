# Receitas para usuários

Cada receita diz o que ler, o que confirmar e o que chamar. Os nomes dos campos estão em [campos.md](campos.md); os perfis, em [perfis.md](perfis.md).

## Convidar uma pessoa

1. `list_users` com `search`: confira que ela ainda não é usuária. Se já for, diga isso e pergunte o que mudar.
2. `list_profiles`: escolha um perfil com `assignableHere` verdadeiro. Se o usuário não disse o perfil, pergunte; para quem só atende, o perfil é Atendente.
3. Confirme nome completo, e-mail e perfil.
4. `invite_user`, com `queueIds` se ele já disse as filas.
5. Diga que o convite foi enviado, que fica pendente até a pessoa criar a senha e quantos gestores de usuários foram avisados (`managersNotified`).

O e-mail já tem login na Zely: o convite é recusado. Se a pessoa já é desta empresa, aparece em `list_users`; se não, é preciso outro e-mail ou falar com o suporte da Zely.

## Convidar uma equipe a partir de uma lista

1. Monte uma tabela com nome, e-mail, perfil e filas de cada pessoa, a partir do que o usuário mandou. Não complete o que falta: pergunte.
2. `list_users` e `list_profiles` uma vez; marque quem já existe e os perfis que não podem ser atribuídos por aqui.
3. Mostre a tabela final e espere a confirmação da lista inteira.
4. Um `invite_user` por pessoa. Se um for recusado, siga com os outros e, no fim, diga quem entrou e quem não, com o motivo.

O plano da empresa limita o número de usuários: quando o limite é atingido, o convite é recusado com essa explicação.

## Pedido de administrador

O perfil Administrador, e qualquer perfil que gerencie usuários ou perfis de acesso, não é atribuído por aqui. Diga isso e ofereça dois caminhos: o usuário faz o convite no app da Zely, em Usuários; ou você convida agora com um perfil que pode ser atribuído, e um administrador muda o perfil depois, no app.

## Montar a equipe de uma fila

1. `list_queues` e `list_users` para os IDs.
2. `update_queue_members` com `addUserIds`. Quem já estava na fila volta em `ignored`: não é erro.
3. Um usuário inativo não entra em fila: reative-o antes, se for isso que o usuário quer.
4. Para várias filas, faça uma chamada por fila, uma depois da outra.

## Mudar alguém de fila

1. `get_user`: veja as filas atuais.
2. Mostre de onde sai e para onde vai e espere a confirmação.
3. `update_user` com `addQueueIds` e `removeQueueIds`.

## Mudar o perfil de alguém

1. `get_user` e `list_profiles`.
2. Diga, em uma ou duas linhas, o que a pessoa passa a poder e o que deixa de poder, e espere a confirmação.
3. `update_user` com `profileId`.

Não dá para mudar por aqui o perfil de quem gerencia usuários, nem o do próprio usuário da conversa. E a empresa precisa continuar com pelo menos uma pessoa que gerencie usuários e perfis.

## Alguém saiu da empresa

1. `list_users` com `search`: ache a pessoa. Mais de uma: pergunte qual.
2. `get_user`: veja as filas dela.
3. Diga o que vai acontecer (ela não entra mais nem renova a sessão; se estiver com a Zely aberta, ainda consegue usar por até 1 hora; o histórico fica; dá para reativar) e espere a confirmação.
4. `set_user_active` com `active` falso.
5. Ela continua nas filas em que estava, sem contar como atendente. Se atendia filas, diga quais ficaram com menos gente, pergunte se alguém deve entrar no lugar e se é para tirá-la dessas filas (`update_user` com `removeQueueIds`).

## Quem tem acesso a quê

- Pessoas e perfis: `list_users` mostra o perfil de cada um; filtre com `active`.
- O que um perfil permite: `list_profiles` (campo `permissionsByArea`).
- Quem atende uma fila: `get_queue`.
- Convites que ninguém aceitou: `list_users` e veja `invitePending`. O reenvio é no app da Zely, em Usuários.

## O que não dá para fazer por aqui

| Pedido | Onde é feito |
|---|---|
| Dar ou tirar o perfil Administrador | No app da Zely, em Usuários |
| Mudar e-mail ou senha de alguém | No app da Zely, em Usuários |
| Excluir um usuário | No app da Zely, em Usuários (por aqui, desative) |
| Reenviar um convite | No app da Zely, em Usuários |
| Criar ou editar um perfil de acesso | No app da Zely, na tela de perfis de acesso |
| Setores (equipes e carteira de contatos) | No app da Zely, em Setores |

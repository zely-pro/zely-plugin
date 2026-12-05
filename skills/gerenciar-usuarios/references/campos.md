<!-- GERADO de backend/src/mcp/guides/userCatalog.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# O que um usuário tem

Cada seção é um recurso de um usuário. “Campo” é o nome usado nas ferramentas de usuários e no resultado de `get_user`.

## Nome

Campo: `name`. Pelo assistente: altera.

Nome da pessoa, como aparece nas conversas e nos relatórios.

**Regra:** De 2 a 100 caracteres.

## E-mail

Campo: `email`. Pelo assistente: altera.

E-mail com que a pessoa entra na Zely. O convite para criar a senha é enviado para ele.

**Regra:** Definido no convite (invite_user) e não pode ser alterado por aqui. Cada e-mail só pode ter um login na Zely.

**Cuidados:**
- Confira o e-mail com o usuário antes de convidar: o convite sai na hora, e um endereço errado entrega o acesso a outra pessoa.
- Se o e-mail já tem login na Zely (nesta ou em outra empresa), o convite é recusado.

## Perfil de acesso

Campo: `profileId`. Pelo assistente: altera.

O perfil decide o que a pessoa pode ver e fazer na Zely (atender, ver relatórios, gerenciar filas…).

**Regra:** ID de um perfil com assignableHere: true em list_profiles. Um perfil que permite gerenciar usuários ou perfis de acesso (como Administrador), ou que dá mais acesso do que o seu, não pode ser atribuído por aqui.

**Cuidados:**
- Mudar o perfil muda na hora o que a pessoa enxerga.
- O perfil de quem gerencia usuários, e o seu próprio, só mudam no app da Zely.
- A empresa precisa continuar com pelo menos uma pessoa que gerencie usuários e perfis.

## Filas

Campo: `queues`. Pelo assistente: altera.

As filas que a pessoa atende. É o que decide quais conversas ela vê e recebe.

**Regra:** Por listas de inclusão e remoção (addQueueIds e removeQueueIds em update_user; addUserIds e removeUserIds em update_queue_members), com IDs de list_queues. Nunca se envia a lista inteira. Só um usuário ativo pode entrar em uma fila.

**Cuidados:**
- Tirar alguém de uma fila tira dela, na hora, as conversas dessa fila.

## Conexão padrão

Campo: `whatsappId`. Pelo assistente: altera.

O número (conexão) da pessoa: um Atendente vê as conversas da sua conexão. Opcional.

**Regra:** ID de uma conexão da empresa (os de get_workspace). Não pode ser uma conexão de voz.

## Ativo

Campo: `active`. Pelo assistente: altera.

Um usuário inativo não consegue entrar na Zely nem renovar a sessão. Quem estava com a Zely aberta ao ser desativado pode continuar usando por até 1 hora, até a sessão vencer. Os dados e o histórico ficam, e reativar devolve o acesso.

**Regra:** Alterado por set_user_active. Quem gerencia usuários, e o seu próprio usuário, só são desativados no app da Zely.

**Cuidados:**
- Desativar é o caminho para quem saiu da empresa: excluir um usuário não é possível por aqui.
- O corte não é instantâneo para quem está com a Zely aberta: se a saída exigir bloqueio imediato, avise que a sessão aberta ainda vale por até 1 hora.
- Um usuário desativado continua nas filas em que estava, sem contar como atendente. Tire-o das filas se outra pessoa não for assumir o lugar.

## Convite pendente

Campo: `invitePending`. Pelo assistente: só mostra.

true enquanto a pessoa ainda não criou a senha pelo link do convite. O convite é reenviado no app da Zely, em Usuários.

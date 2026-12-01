<!-- GERADO de backend/src/mcp/guides/chatbotExamples.ts. Não edite este arquivo: altere a origem e rode "npm run plugin:generate" em backend/. -->

# Exemplos de fluxo

Cada exemplo é um fluxo completo, no formato que `save_chatbot_graph` recebe em `graph`. Os IDs de fila (`queueId`), de integração (`integrationId`) e de flow (`whatsappFlowId`) são ilustrativos: troque pelos IDs devolvidos em `references`.

## Menu que encaminha para três filas (`triagem-menu`)

Triagem: o cliente escolhe um setor em um menu e a conversa vai para a fila daquele setor.

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "menu",
      "type": "menu",
      "config": {
        "prompt": "Olá! Com qual setor você quer falar?"
      }
    },
    {
      "uuid": "vendas",
      "type": "route-queue",
      "label": "Vendas",
      "queueId": 1,
      "config": {
        "message": "Certo! Vou chamar o time de vendas."
      }
    },
    {
      "uuid": "suporte",
      "type": "route-queue",
      "label": "Suporte",
      "queueId": 2,
      "config": {
        "message": "Certo! Vou chamar o suporte."
      }
    },
    {
      "uuid": "financeiro",
      "type": "route-queue",
      "label": "Financeiro",
      "queueId": 3,
      "config": {
        "message": "Certo! Vou chamar o financeiro."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "menu"
    },
    {
      "source": "menu",
      "target": "vendas",
      "sourceHandle": "1",
      "label": "Vendas"
    },
    {
      "source": "menu",
      "target": "suporte",
      "sourceHandle": "2",
      "label": "Suporte"
    },
    {
      "source": "menu",
      "target": "financeiro",
      "sourceHandle": "3",
      "label": "Financeiro"
    }
  ]
}
```

## Consulta de pedido com pergunta, chamada de API e condição (`consulta-api-condicao`)

Consulta em outro sistema: pergunta um dado, chama uma integração e decide o caminho pelo resultado, tratando a falha da chamada.

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "boas-vindas",
      "type": "message",
      "label": "Boas-vindas",
      "config": {
        "message": "Olá! Eu consulto o seu pedido para você."
      }
    },
    {
      "uuid": "pergunta-codigo",
      "type": "input",
      "label": "Código do pedido",
      "config": {
        "prompt": "Qual é o código do pedido? (somente números)",
        "saveAs": "codigo",
        "validate": "^[0-9]{4,12}$"
      }
    },
    {
      "uuid": "consulta",
      "type": "call-api",
      "label": "Consultar pedido",
      "integrationId": 1,
      "config": {
        "method": "GET",
        "path": "/pedidos/{{codigo}}",
        "saveAs": "rastreio"
      }
    },
    {
      "uuid": "status",
      "type": "condition",
      "label": "Já foi entregue?"
    },
    {
      "uuid": "entregue",
      "type": "route-queue",
      "label": "Pós-venda",
      "queueId": 1,
      "config": {
        "message": "Seu pedido {{codigo}} já foi entregue. Vou te passar para o pós-venda."
      }
    },
    {
      "uuid": "em-andamento",
      "type": "route-queue",
      "label": "Atendimento",
      "queueId": 2,
      "config": {
        "message": "Seu pedido {{codigo}} está com status {{rastreio.status}}. Um atendente continua com você."
      }
    },
    {
      "uuid": "falha",
      "type": "route-queue",
      "label": "Atendimento (consulta falhou)",
      "queueId": 2,
      "config": {
        "message": "Não consegui consultar o pedido agora. Um atendente vai te ajudar."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "boas-vindas"
    },
    {
      "source": "boas-vindas",
      "target": "pergunta-codigo"
    },
    {
      "source": "pergunta-codigo",
      "target": "consulta"
    },
    {
      "source": "consulta",
      "target": "status",
      "sourceHandle": "success"
    },
    {
      "source": "consulta",
      "target": "falha",
      "sourceHandle": "error"
    },
    {
      "source": "status",
      "target": "entregue",
      "sourceHandle": "entregue",
      "label": "Entregue",
      "condition": {
        "left": "rastreio.status",
        "op": "equals",
        "right": "entregue"
      }
    },
    {
      "source": "status",
      "target": "em-andamento",
      "sourceHandle": "else"
    }
  ]
}
```

## Pergunta o CPF e encaminha para o suporte (`coleta-e-encaminha`)

Coleta antes do atendente: pergunta um dado, valida o formato e encaminha para a fila já com a informação anotada.

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "pergunta-cpf",
      "type": "input",
      "label": "CPF",
      "config": {
        "prompt": "Para começar, qual é o seu CPF? (somente os 11 números)",
        "saveAs": "cpf",
        "validate": "^[0-9]{11}$"
      }
    },
    {
      "uuid": "suporte",
      "type": "route-queue",
      "label": "Suporte",
      "queueId": 2,
      "config": {
        "message": "Obrigado, {{firstName}}! Anotei o CPF {{cpf}}. Um atendente do suporte continua com você."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "pergunta-cpf"
    },
    {
      "source": "pergunta-cpf",
      "target": "suporte"
    }
  ]
}
```

## Menu principal com um submenu de pedidos (`menu-dois-niveis`)

Menu em dois níveis: uma opção do primeiro menu abre um segundo menu, para não passar do limite de opções nem misturar assuntos.

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "menu-principal",
      "type": "menu",
      "config": {
        "prompt": "Como podemos ajudar?"
      }
    },
    {
      "uuid": "menu-pedido",
      "type": "menu",
      "config": {
        "prompt": "O que você precisa sobre o seu pedido?"
      }
    },
    {
      "uuid": "vendas",
      "type": "route-queue",
      "label": "Vendas",
      "queueId": 1,
      "config": {
        "message": "Certo! Vou chamar o time de vendas."
      }
    },
    {
      "uuid": "rastreio",
      "type": "route-queue",
      "label": "Suporte (rastreio)",
      "queueId": 2,
      "config": {
        "message": "Certo! O suporte vai localizar o seu pedido."
      }
    },
    {
      "uuid": "troca",
      "type": "route-queue",
      "label": "Suporte (troca)",
      "queueId": 2,
      "config": {
        "message": "Certo! O suporte vai cuidar da troca com você."
      }
    },
    {
      "uuid": "financeiro",
      "type": "route-queue",
      "label": "Financeiro",
      "queueId": 3,
      "config": {
        "message": "Certo! Vou chamar o financeiro."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "menu-principal"
    },
    {
      "source": "menu-principal",
      "target": "vendas",
      "sourceHandle": "1",
      "label": "Comprar"
    },
    {
      "source": "menu-principal",
      "target": "menu-pedido",
      "sourceHandle": "2",
      "label": "Meu pedido"
    },
    {
      "source": "menu-principal",
      "target": "financeiro",
      "sourceHandle": "3",
      "label": "Financeiro"
    },
    {
      "source": "menu-pedido",
      "target": "rastreio",
      "sourceHandle": "1",
      "label": "Rastrear"
    },
    {
      "source": "menu-pedido",
      "target": "troca",
      "sourceHandle": "2",
      "label": "Trocar ou devolver"
    }
  ]
}
```

## Agendamento por formulário (WhatsApp Flow) (`formulario-flow`)

Formulário: envia um WhatsApp Flow para coletar vários dados de uma vez e trata os três desfechos (enviou, desistiu, falhou).

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "aviso",
      "type": "message",
      "label": "Aviso",
      "config": {
        "message": "Para agendar, preciso de alguns dados."
      }
    },
    {
      "uuid": "formulario",
      "type": "send-flow",
      "label": "Formulário de agendamento",
      "whatsappFlowId": 1,
      "config": {
        "body": "Toque no botão para preencher o agendamento.",
        "cta": "Agendar",
        "saveAs": "agendamento",
        "screen": "AGENDAMENTO"
      }
    },
    {
      "uuid": "agendado",
      "type": "route-queue",
      "label": "Vendas (agendado)",
      "queueId": 1,
      "config": {
        "message": "Recebi o seu agendamento, {{firstName}}. Um atendente vai confirmar o horário."
      }
    },
    {
      "uuid": "sem-formulario",
      "type": "route-queue",
      "label": "Atendimento (sem formulário)",
      "queueId": 2,
      "config": {
        "message": "Sem problemas. Um atendente vai agendar com você por aqui."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "aviso"
    },
    {
      "source": "aviso",
      "target": "formulario"
    },
    {
      "source": "formulario",
      "target": "agendado",
      "sourceHandle": "completed"
    },
    {
      "source": "formulario",
      "target": "sem-formulario",
      "sourceHandle": "abandoned"
    },
    {
      "source": "formulario",
      "target": "sem-formulario",
      "sourceHandle": "error"
    }
  ]
}
```

## Pergunta final com despedida (`mensagem-de-encerramento`)

Encerramento sem fila: um caminho termina em uma mensagem de despedida, sem chamar atendente. O servidor avisa que o bloco fica sem saída; aqui é de propósito.

```json
{
  "nodes": [
    {
      "uuid": "inicio",
      "type": "start"
    },
    {
      "uuid": "menu-final",
      "type": "menu",
      "config": {
        "prompt": "Quer falar com um atendente?"
      }
    },
    {
      "uuid": "atendimento",
      "type": "route-queue",
      "label": "Atendimento",
      "queueId": 2,
      "config": {
        "message": "Certo! Um atendente já vai falar com você."
      }
    },
    {
      "uuid": "despedida",
      "type": "message",
      "label": "Despedida",
      "config": {
        "message": "Obrigado pelo contato, {{firstName}}! Até a próxima."
      }
    }
  ],
  "edges": [
    {
      "source": "inicio",
      "target": "menu-final"
    },
    {
      "source": "menu-final",
      "target": "atendimento",
      "sourceHandle": "1",
      "label": "Sim, quero"
    },
    {
      "source": "menu-final",
      "target": "despedida",
      "sourceHandle": "2",
      "label": "Não, obrigado"
    }
  ]
}
```

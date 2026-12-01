# 04 — Dados e integrações

## Pipeline de dados

As entradas são o pedido do operador, as metas de campanha e as tendências públicas coletadas pelo Apify. A cada
heartbeat, os agentes transformam isso em documentos versionados no PostgreSQL, com custo e atividade registrados
por chamada; o que sai do sistema passa antes pela aprovação humana.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph FON["Fontes   "]
        f1["Operador<br/>(tarefas e metas de campanha)"]
        f2["Apify<br/>(posts públicos de hashtags,<br/>25 itens por rede)"]
        f3["Regras de modelo<br/>(papel × ação)"]
    end

    subgraph TRA["Transformação (heartbeat a cada 12 min)   "]
        t1["Planejador de Metas<br/>e Trend Hunter<br/>(propõem tarefas)"]
        t2["Commander grava o pipeline<br/>nos metadados da tarefa"]
        t3["Agentes de produção<br/>via router (Haiku ou Sonnet)"]
        t4["Crítico<br/>(5 critérios, nota mínima 7)"]
    end

    subgraph DES["Destinos   "]
        d1[("documents<br/>(versões draft e approved)")]
        d2[("comments, activity_logs<br/>e token_usage")]
        d3["Slack<br/>(prévia para aprovação)"]
        d4["Redes sociais, webhook<br/>de imagem e n8n"]
    end

    f1 -->|"metas"| t1
    f2 --> t1
    f1 -->|"tarefas liberadas"| t2
    t1 -->|"backlog"| t2
    t2 --> t3
    f3 --> t3
    t3 --> d1
    t3 -.->|"tokens e custo por chamada"| d2
    t3 --> t4
    t4 -.->|"reprova com feedback"| t3
    t4 -->|"parecer"| d2
    t4 -->|"aprova"| d3
    d3 -->|"operador aprova"| d4

    class f1 canal
    class f2,d3,d4 ext
    class f3,d1,d2 dados
    class t1,t3,t4 ia
    class t2 destaque
    style FON fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style TRA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DES fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Modelo de dados (PostgreSQL)

Catorze migrações SQL versionadas: as dez primeiras criam o esquema e semeiam agentes, metas e regras de modelo; as
seguintes acrescentam tipo de meta, os dois agentes autônomos, status por documento e metas de campanha sem agente.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
erDiagram
    AGENTS ||--o{ TASKS : "atribuídas a"
    AGENTS ||--o{ TASKS : "criadas por"
    GOALS ||--o{ TASKS : "orienta"
    AGENTS |o--o{ GOALS : "responsável"
    TASKS ||--o{ COMMENTS : "histórico"
    TASKS ||--o{ DOCUMENTS : "produz"
    AGENTS ||--o{ DOCUMENTS : "autor"
    AGENTS ||--o{ ACTIVITY_LOGS : "registra"
    AGENTS ||--o{ TOKEN_USAGE : "consome"
    TASKS {
        uuid id
        string status
        int priority
        jsonb metadata
    }
    DOCUMENTS {
        uuid id
        string type
        text content
        int version
        string status
    }
    GOALS {
        string title
        string type
        jsonb metrics
        string status
    }
    COMMENTS {
        string type
        text body
    }
```

| Tabela | Uso |
|---|---|
| `agents` | 12 agentes: nome, papel, slug, status (`active`, `inactive`, `error`), hash do SOUL para detectar mudança, último heartbeat |
| `goals` | Metas de agente (operacionais) e de campanha (criadas pelo operador, sem agente obrigatório) |
| `tasks` | Fluxo de 7 estados, prioridade de 1 a 5 e metadados em JSONB |
| `comments` | Tipos `peer_review`, `feedback`, `note`, `approval`, `rejection`; toda movimentação deixa um comentário com o nome do agente |
| `documents` | Saídas versionadas (post, brief de imagem, análise, roteiro, estratégia, relatório, auditoria SEO, storyboard, modelo de resposta) com status `draft` ou `approved` |
| `activity_logs` | Ação e detalhes em JSONB por agente |
| `routing_rules` | Papel × ação → modelo, limite de tokens, temperatura |
| `token_usage` | Tokens e custo em USD por chamada |
| `users` | Operadores: hash bcrypt, flag de autorização, constraint de domínio corporativo |

### Metadados da tarefa

Os metadados carregam o estado do trabalho multiagente:

| Campo | Função |
|---|---|
| redes, formato de texto, imagens, formato visual | Configuração escolhida na criação |
| pipeline | Sequência de agentes definida pelo Commander |
| índice do pipeline | Posição atual; `advancePipeline` incrementa e reatribui |
| tentativa de revisão | Contador do loop do crítico (máximo 2) |
| ação | Para agentes com mais de um modo (por exemplo, plano de engajamento ou modelo de resposta) |

## Regras de modelo

Cerca de 40 regras semeadas, cobrindo todos os agentes. Princípio: **Haiku sempre que possível, Sonnet quando a
qualidade importa**.

| Agente | Haiku (rápido e barato) | Sonnet (qualidade) |
|---|---|---|
| Commander | varrer backlog, atribuir, checar status, promover | resumo diário, decisão estratégica |
| Escritor | edição rápida, formatação | rascunho, brief de imagem, revisão |
| Analista | coletar métricas, número rápido | relatório, tendências |
| Estrategista | ajustar prioridade | plano, calendário, revisão de estratégia |
| Executor | publicar, agendar, confirmar, adaptar formato | — |
| Visual | sugerir paleta | brief, descrição de imagem, revisão visual |
| Crítico | feedback rápido, nota | revisão por pares, checagem de qualidade |
| SEO Master | palavras-chave, meta | estratégia, auditoria de conteúdo |
| Videomaker | esboço | roteiro, storyboard, revisão |
| Community | resposta, sentimento | plano de engajamento, relatório |
| Planejador de Metas | checar histórico | propor tarefas |
| Trend Hunter | resumir dados | analisar tendências e propor tarefas |

Limites de 200 a 3.000 tokens por ação. Sem regra, Haiku por padrão. Mudança na tabela vale no heartbeat seguinte.

## Integrações externas

| Serviço | Uso | Configuração relevante |
|---|---|---|
| Anthropic Messages (SDK) | Todo raciocínio dos agentes | Haiku 4.5 e Sonnet 4.6, IDs por variável de ambiente |
| Slack Web API | Notificações em Block Kit | Só erros e ações humanas |
| Slack Interactivity | Botões de aprovar ou devolver para "a fazer" | Assinatura HMAC verificada com o signing secret |
| Apify | Tendências de Instagram e TikTok | Atores públicos configuráveis por variável, 25 itens por rede, espera máxima de 3 min, execução só 3 vezes por semana |
| Instagram Graph API, X, LinkedIn, TikTok | Publicação pelo Executor | Credenciais por variável; ausência leva a publicação manual |
| Webhook de geração de imagem | Executor envia o brief e recebe a URL da imagem | Opcional |
| Webhook do n8n | Recebe a tarefa aprovada para automações seguintes | Opcional |
| OpenClaw | Workspaces dos agentes e skill de API | Cada skill usa o BFF por REST com JWT; nenhuma credencial de banco no gateway |

## Antes e depois da migração de banco

| Aspecto | Versão inicial | Versão entregue |
|---|---|---|
| Banco | Supabase (Postgres gerenciado) | PostgreSQL gerenciado na AWS (RDS ou Aurora) acessado só pelo backend |
| Acesso do frontend | SDK do Supabase no navegador | Só a API REST do BFF, com JWT |
| Driver do backend | SDK do Supabase | `pg` (node-postgres) com pool e TLS |
| Alertas de custo | Edge Function no Supabase | A mesma função adaptada para conexão direta ao Postgres, mais script de consulta de custos |

## Dados pessoais

O sistema não lê dados de alunos nem de seguidores. As tendências vêm de posts públicos de hashtags e entram só como
contexto resumido para propor pautas. O único dado pessoal armazenado é o cadastro dos operadores.

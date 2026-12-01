# 02 — Arquitetura

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    MKT["Time de marketing"] -->|"painel web (JWT)"| HQ["HQ Agents"]
    MKT -->|"aprova pelo Slack"| SLACK["Slack"]
    HQ -->|"revisão, erros, novas tarefas"| SLACK
    SLACK -->|"callback assinado"| HQ
    HQ -->|"Haiku e Sonnet"| ANT["Anthropic"]
    HQ -->|"tendências"| APIFY["Apify: Instagram e TikTok"]
    HQ -->|"publicação, se configurada"| REDES["APIs de Instagram, X, LinkedIn"]
    HQ -->|"brief de imagem"| IMG["Serviço de geração de imagem (webhook)"]
    HQ -->|"tarefa aprovada"| N8N["Fluxo n8n (webhook)"]
    HQ --> DB[("PostgreSQL")]

    class MKT canal
    class HQ destaque
    class SLACK,APIFY,REDES,IMG,N8N ext
    class ANT ia
    class DB dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Front["Frontend   "]
        UI["Dashboard React + Vite + Tailwind"]
    end
    subgraph BFF["cron-scheduler (Node.js 20): BFF + agendador   "]
        HTTP["Servidor HTTP: /auth, /api, /run, /health, callbacks"]
        CORS["CORS por lista de origens exatas"]
        LOG["Logs JSON (pino)"]
        CRON["node-cron: ciclo a cada 12 min"]
    end
    subgraph Core["Núcleo dos agentes   "]
        HB["heartbeat"]
        RT["router"]
        LLM["llm"]
        DBM["db (pg Pool + TLS)"]
        NT["notifier (Slack)"]
        PUB["publisher (redes sociais)"]
        APF["apify"]
    end
    subgraph Agentes["12 agentes (index + SOUL + PROGRESS)   "]
        CMD["commander"]
        PROD["escritor, visual, videomaker, seo-master"]
        SOLO["analista, estrategista, community"]
        CRI["critico"]
        EXE["executor"]
        AUTO["planejador-metas, trend-hunter"]
    end
    OC["OpenClaw gateway: workspaces e skill de API"]
    PG[("PostgreSQL")]
    UI -->|"REST + JWT"| HTTP
    CRON --> HB
    HTTP --> HB
    HB --> Agentes
    Agentes --> RT --> LLM
    Agentes --> DBM --> PG
    EXE --> PUB
    AUTO --> APF
    HB --> NT
    OC -->|"skill de API: REST com JWT"| HTTP

    class UI,HTTP,CRON,HB,RT,DBM,NT,PUB,APF app
    class CORS seg
    class LOG obs
    class LLM,PROD,SOLO,CRI,EXE,AUTO ia
    class CMD destaque
    class OC ext
    class PG dados
    style Front fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style BFF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style Core fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style Agentes fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Responsabilidade |
|---|---|
| `cron-scheduler` | Processo único que é ao mesmo tempo **BFF** do painel (autenticação e API REST sobre o banco) e **agendador** dos heartbeats; importa os 12 agentes e chama o heartbeat de cada um diretamente |
| `heartbeat` | Ciclo de vida do agente: carrega estado do banco, lê SOUL e PROGRESS, verifica horário operacional, executa, registra atividade, atualiza PROGRESS, notifica erro |
| `router` | Escolhe Haiku ou Sonnet por papel e ação a partir da tabela de regras; registra tokens e custo; fallback para Haiku |
| `llm` | SDK da Anthropic com retry e cálculo de custo |
| `db` | Pool `pg` com TLS configurável; tarefas, comentários, documentos, metas, pipeline (avançar e rebobinar) |
| `notifier` | Mensagens Slack em Block Kit: erro, nova tarefa no backlog, tarefa pronta para revisão com prévia do conteúdo |
| `publisher` | Publicação por rede (Instagram Graph API, X, LinkedIn, TikTok), geração de imagem por webhook e fallback para publicação manual |
| `apify` | Executa atores do Apify com limite de itens e tempo máximo de espera |
| OpenClaw | Gateway de agentes de código aberto: cada agente tem um workspace com SOUL, protocolo e uma skill que fala com o BFF por REST autenticado; usado para acesso manual e por CLI, não para o disparo automático |

## Fluxo principal: da tarefa à aprovação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant H as Operador
    end
    box rgb(220,252,231) Aplicação
        participant P as Painel
    end
    box rgb(243,232,255) Agentes de IA
        participant C as Commander
        participant E as Escritor
        participant V as Visual ou Videomaker
        participant S as SEO Master
        participant K as Crítico
    end
    box rgb(245,245,244) Externo
        participant SL as Slack
    end
    H->>P: cria tarefa (backlog)
    H->>P: libera para a fazer (todo)
    C->>C: escolhe agente inicial e pipeline
    C->>E: atribui (em andamento)
    E->>E: um texto por rede
    E->>V: advancePipeline
    V->>V: brief de imagem ou roteiro
    V->>S: advancePipeline
    S->>S: keywords, hashtags, score SEO
    S->>K: pipeline completo, revisão por pares
    K->>K: nota de 1 a 10 em 5 critérios
    alt média menor que 7 e menos de 2 revisões
        K->>C: reprovado com feedback
        C->>E: rebobina o pipeline (revisão + 1)
    else aprovado
        K->>C: aprovado
        C->>SL: tarefa pronta para revisão, com prévia
        H->>SL: aprova pelo botão ou pelo painel
        SL->>P: callback assinado muda o status
    end
```

Regras do pipeline definidas pelo líder:

| Tipo de tarefa | Pipeline |
|---|---|
| Todas as redes ou com YouTube | escritor → visual → videomaker → seo-master |
| Vídeo curto (TikTok, Reels) | escritor → videomaker → seo-master |
| Post de texto para redes | escritor → visual → seo-master |
| Análise de métricas | analista |
| Planejamento | estrategista |

## Máquina de estados

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
stateDiagram-v2
    [*] --> backlog
    backlog --> todo: operador
    todo --> in_progress: agente atribuído
    in_progress --> peer_review: pipeline completo
    peer_review --> in_progress: crítico reprova (até 2 vezes)
    peer_review --> review: commander, após aprovação do crítico
    review --> approved: operador
    approved --> done: operador
    done --> [*]
```

Três das sete transições são exclusivas de pessoas. A única forma de chegar a `review` é pelo líder, depois do
parecer do crítico. Depois da segunda revisão, o crítico aprova automaticamente para evitar loop infinito, com marca
explícita no parecer.

## Ciclo do agendador

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(226,232,240) Agendamento
        participant CR as node-cron
    end
    box rgb(220,252,231) Aplicação
        participant SC as Scheduler
        participant HB as Heartbeat
    end
    box rgb(254,243,199) Dados
        participant DB as PostgreSQL
    end
    CR->>SC: a cada 12 min
    SC->>SC: pula se já há ciclo rodando ou se está fora do horário (8h às 22h)
    SC->>DB: reativa agentes em erro
    loop 12 agentes, em sequência
        SC->>HB: executeHeartbeat(slug)
        HB-->>SC: completed, skipped ou error
    end
    SC->>SC: resumo do ciclo (ok, erros, duração)
```

Os agentes rodam **em sequência** dentro do ciclo para não estourar limite de taxa da API. Erro de um agente não
interrompe os outros. O botão "Executar agora" força um ciclo fora do horário.

## Implantação em produção (abril de 2026)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CI["GitHub Actions   "]
        PR["PR: testes backend e frontend + build da imagem sem push"]
        STG["Push na branch principal: imagem no ECR, atualização da revisão nos values (GitOps), front no S3"]
        PRD["Tag de versão: mesmo fluxo com ambiente de produção"]
    end
    subgraph AWS["AWS   "]
        ECR["Amazon ECR"]
        S3["S3 privado"]
        CF["CloudFront"]
        subgraph K8S["Cluster Kubernetes da empresa   "]
            ING["Ingress NGINX + TLS (cert-manager), limite de conexões"]
            POD["Deployment do BFF + agendador (porta 3002)"]
            HPA["HPA 1 a 4 réplicas, alvo 80% de CPU e memória"]
            ESO["External Secrets Operator"]
        end
        RDS[("PostgreSQL gerenciado (RDS ou Aurora), TLS com cadeia de CA da AWS")]
    end
    VAULT["Vault: um caminho por projeto"]
    USR["Navegador"] --> CF --> S3
    USR -->|"API"| ING --> POD
    POD --> RDS
    VAULT --> ESO -->|"Secret do Kubernetes"| POD
    STG --> ECR
    STG --> S3
    STG -->|"invalida cache"| CF
    PRD --> ECR
    ECR --> POD
    HPA -.-> POD

    class PR,STG,PRD,ECR,CF,ING,HPA infra
    class S3,RDS dados
    class POD destaque
    class ESO,VAULT seg
    class USR canal
    style CI fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style K8S fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O desenho original do projeto, escrito antes da entrega (EKS com ALB e certificado ACM, Aurora em subnets privadas, Secrets Manager
sincronizado pelo External Secrets Operator, gateway OpenClaw só interno com volume persistente) foi construído e
testado antes da entrega. Sobre essa configuração, dois engenheiros de infraestrutura executaram a esteira de CI/CD, o
endurecimento e o Helm da entrega em produção, no padrão da empresa: chart Helm com values por ambiente, ingress NGINX com cert-manager, segredos
vindos do Vault e GitOps por atualização da revisão da imagem. Detalhes em
[05-infraestrutura-e-deploy.md](05-infraestrutura-e-deploy.md).

## Decisões estruturais

| Decisão | Motivo |
|---|---|
| Heartbeat em vez de eventos | Agentes acordam em intervalo fixo, olham suas tarefas e agem; simples de operar e de depurar, sem fila |
| Pipeline gravado na tarefa | O líder grava a sequência e o índice atual nos metadados; cada agente chama `advancePipeline` e o próximo assume no ciclo seguinte |
| Crítico separado dos produtores | Quem produz não se avalia; o feedback volta para todos os agentes do pipeline |
| Portões humanos no começo e no fim | Nada entra em produção sem uma pessoa liberar e nada sai sem uma pessoa aprovar |
| BFF entre painel e banco | O frontend deixou de falar com o banco e passou a usar só a API autenticada (ver ADR em 09) |
| Agendador em processo único | Ciclos duplicados significariam custo de API duplicado |
| Regras de modelo em tabela | Custo e qualidade ajustáveis por ação, com efeito no heartbeat seguinte |

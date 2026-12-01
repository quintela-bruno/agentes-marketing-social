<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%204-Applied%20AI%20and%20agents-9333EA?style=flat-square" alt="Track 4: Applied AI and agents">
<img src="https://img.shields.io/badge/project-14%20of%2018-64748B?style=flat-square" alt="Project 14 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 📣 HQ Agents

### A marketing team of 12 AI agents with human approval at the end

🇧🇷 Uma equipe de marketing feita de 12 agentes de IA, com aprovação humana no fim

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" height="40" alt="Node.js" title="Node.js">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Anthropic Claude" title="Anthropic Claude">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/vitejs/vitejs-original.svg" height="40" alt="Vite" title="Vite">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" height="40" alt="Docker" title="Docker">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/kubernetes/kubernetes-original.svg" height="40" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/helm/white"><img src="https://cdn.simpleicons.org/helm" height="40" alt="Helm" title="Helm"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/ElasticContainerRegistry.png" height="40" alt="Amazon ECR" title="Amazon ECR">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/NetworkingContentDelivery/CloudFront.png" height="40" alt="Amazon CloudFront" title="Amazon CloudFront">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions" title="GitHub Actions">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/slack/slack-original.svg" height="40" alt="Slack" title="Slack">
</p>

<img src="https://img.shields.io/badge/status-was%20in%20production%20%28Apr%202026%29-64748B?style=for-the-badge" alt="status: was in production (Apr 2026)">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

A multi-agent AI system in which 12 LLM agents operate as a marketing content team: an orchestrator agent plans and
assigns the work, specialist agents write copy per social network, produce image briefs, video scripts and SEO
analysis, a critic agent scores the output, and a human approves everything before publication. Built at
Descomplica, the edtech where I work as Lead AI Engineer.

🇧🇷 Um sistema multiagente de IA em que 12 agentes baseados em LLM operam como um time de conteúdo de marketing: um
agente orquestrador planeja e distribui o trabalho, agentes especialistas escrevem textos por rede social, briefs de
imagem, roteiros de vídeo e análise de SEO, um agente crítico dá nota à saída, e uma pessoa aprova tudo antes da
publicação. Projeto construído na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

Adapting the same idea for Instagram, Facebook, X, LinkedIn, TikTok and YouTube takes hours of repetitive work, and
unreviewed AI-generated content comes out generic or off-brand. The system delivers a complete, pre-reviewed content
package per task and keeps the final decision with people.

🇧🇷 Adaptar a mesma ideia para Instagram, Facebook, X, LinkedIn, TikTok e YouTube toma horas de trabalho repetitivo,
e conteúdo gerado por IA sem revisão sai genérico ou fora do tom da marca. O sistema entrega um pacote de conteúdo
completo e já revisado por tarefa, e deixa a decisão final com as pessoas.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["🙋 Marketing<br/>task"] --> n2["🧭 Orchestrator<br/>agent"]
    n2 --> n3["✍️ Specialists:<br/>copy, image,<br/>video, SEO"]
    n3 --> n4["🔍 Critic agent<br/>scores 1–10"]
    n4 -.->|"below 7"| n3
    n4 --> n5["✅ Human<br/>approval<br/>in Slack"]

    class n1,n5 canal
    class n2,n4 ia
    class n3 destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

A task enters a Kanban board. The orchestrator (Commander) selects which agents take part and in what order, and each
agent builds on the previous one's output. The critic scores the package on five criteria and, below 7, sends it back
to every agent with feedback. The approver receives a preview in Slack and approves with one click. Two autonomous
agents also propose topics on their own, from campaign goals and from Instagram and TikTok trends.

🇧🇷 Uma tarefa entra num quadro Kanban. O orquestrador (Commander) escolhe quais agentes participam e em que ordem, e
cada agente parte da saída do anterior. O crítico avalia o pacote em cinco critérios e, abaixo de 7, devolve para
todos os agentes com feedback. Quem aprova recebe uma prévia no Slack e aprova com um clique. Dois agentes autônomos
também propõem pautas sozinhos, a partir das metas de campanha e das tendências do Instagram e do TikTok.

### Results · Resultados

- 12 AI agents with defined roles, running on 12-minute heartbeat cycles from 8 a.m. to 10 p.m.<br>🇧🇷 12 agentes de IA com papéis definidos, em ciclos de heartbeat de 12 minutos, das 8h às 22h.
- One request becomes a full package: copy per network, image brief, video script and search analysis.<br>🇧🇷 Um pedido vira um pacote completo: texto por rede, brief de imagem, roteiro de vídeo e análise de busca.
- Copy tailored to 6 networks, each with its own character and hashtag limits.<br>🇧🇷 Textos adaptados para 6 redes, cada uma com seu limite de caracteres e de hashtags.
- Automated review with a minimum score of 7/10 and up to 2 revision rounds.<br>🇧🇷 Revisão automática com nota mínima de 7 em 10 e até 2 rodadas de ajuste.
- Topic suggestions 3 times a week from real Instagram and TikTok trends.<br>🇧🇷 Sugestões de pauta 3 vezes por semana a partir de tendências reais do Instagram e do TikTok.
- About 320 automated tests and an in-house security audit scoring 100% before going to production.<br>🇧🇷 Cerca de 320 testes automatizados e uma auditoria de segurança própria com nota 100% antes de ir para produção.
- LLM cost well below the market average for a tool of this kind: each step uses the smallest model that does the job, and the most capable model only creates or judges.<br>🇧🇷 Custo de LLM bem abaixo da média de mercado para uma ferramenta desse tipo: cada etapa usa o menor modelo que resolve, e o mais avançado só cria ou julga.

### My role · Meu papel

I conceived the project and built the entire application end to end: the 12 agents, the model router, the 7-state
workflow with human gates, the React dashboard, the PostgreSQL schema and migrations, about 320 tests and a 7-layer
security audit tool for multi-agent systems, using Claude Code as my development tool. I also designed and tested the
production configuration before handoff: the migration from Supabase to an authenticated BFF on managed PostgreSQL,
the Kubernetes manifests and the full AWS design (EKS, Multi-AZ Aurora PostgreSQL, S3 + CloudFront with Origin
Access Control, External Secrets). Two infrastructure engineers executed the production delivery on top of that configuration: the CI/CD
pipeline, production hardening and the Helm chart.

🇧🇷 Concebi o projeto e construí a aplicação inteira de ponta a ponta: os 12 agentes, o roteador de modelos, o fluxo de
7 estados com portões humanos, o painel React, o esquema e as migrações de PostgreSQL, cerca de 320 testes e uma
ferramenta de auditoria de segurança em 7 camadas para sistemas multiagente, usando o Claude Code como ferramenta de
desenvolvimento. Também desenhei e testei a configuração de produção antes da entrega: a migração de Supabase para um
BFF autenticado sobre PostgreSQL gerenciado, os manifests Kubernetes e o desenho completo de AWS (EKS, Aurora
PostgreSQL Multi-AZ, S3 + CloudFront com Origin Access Control, External Secrets). Dois engenheiros de infraestrutura executaram a entrega em
produção sobre essa configuração: a esteira de CI/CD, o endurecimento de produção e o chart Helm.

### Skills · Habilidades demonstradas

- Generative AI applied to marketing<br>🇧🇷 IA generativa aplicada a marketing
- Multi-agent system architecture and LLM orchestration<br>🇧🇷 Arquitetura de sistemas multiagente e orquestração de LLMs
- Full-stack development (Node.js and React)<br>🇧🇷 Desenvolvimento full stack (Node.js e React)
- Application and AI-agent security<br>🇧🇷 Segurança de aplicações e de agentes de IA
- AWS cloud and containers (Docker, Kubernetes)<br>🇧🇷 Nuvem AWS e contêineres (Docker, Kubernetes)
- Human-in-the-loop process automation<br>🇧🇷 Automação de processos com humano no circuito
- Automated testing and software quality<br>🇧🇷 Testes automatizados e qualidade de software
- LLM cost optimization (model routing)<br>🇧🇷 Otimização de custo de LLM (roteamento de modelos)

### Status · Status

Ran in production in April 2026, on the company's cloud, and is no longer live. Snapshot from November 2026.

🇧🇷 Esteve em produção em abril de 2026, na nuvem da empresa, e não está mais no ar. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Ecosystem of 12 Node.js (ESM) agents triggered by a heartbeat (`node-cron`, every 12 min, 8 a.m.–10 p.m., agents in
sequence) from a single process that is also the dashboard's BFF. Each agent has its own SOUL, PROGRESS and logic;
every LLM call goes through a router that reads from a table the model (Claude Haiku 4.5 or Sonnet 4.6), token limit
and temperature per role × action, with fallback to Haiku and cost recorded per call. Work follows a 7-state machine
with human gates; the Commander writes a pipeline into the task metadata (writer → visual/videomaker → seo-master),
and the Critic scores on 5 criteria and can rewind the pipeline up to twice. Two autonomous agents create tasks from
goals and from trends collected via Apify. The React dashboard talks only to the JWT-authenticated REST API (with
account approval and a restricted domain); the database is PostgreSQL with TLS. Production deployment (April 2026):
image in ECR, Helm chart on Kubernetes with HPA, NGINX ingress with cert-manager, Vault secrets via External Secrets,
frontend on S3 + CloudFront and GitOps by image-revision bump. About 320 Vitest tests with every external API mocked,
plus an in-house 7-layer security audit tool.

🇧🇷 Ecossistema de 12 agentes Node.js (ESM) disparados por heartbeat (`node-cron`, a cada 12 min, 8h–22h, agentes em
sequência) a partir de um processo único que também é o BFF do painel. Cada agente tem SOUL, PROGRESS e lógica
própria; toda chamada de LLM passa por um roteador que lê de uma tabela o modelo (Claude Haiku 4.5 ou Sonnet 4.6), o
limite de tokens e a temperatura por papel × ação, com fallback para Haiku e custo gravado por chamada. O trabalho
segue uma máquina de 7 estados com portões humanos; o Commander grava um pipeline nos metadados da tarefa
(escritor → visual/videomaker → seo-master), e o Crítico avalia em 5 critérios e pode rebobinar o pipeline até 2
vezes. Dois agentes autônomos criam tarefas a partir de metas e de tendências coletadas pelo Apify. O painel React fala
só com a API REST autenticada por JWT (com aprovação de conta e domínio restrito); o banco é PostgreSQL com TLS. Na
implantação em produção (abril de 2026): imagem no ECR, chart Helm em Kubernetes com HPA, ingress NGINX com
cert-manager, segredos do Vault via External Secrets, frontend em S3 + CloudFront e GitOps por atualização da revisão
da imagem. Cerca de 320 testes Vitest com mocks de todas as APIs externas e uma ferramenta própria de auditoria de
segurança em 7 camadas.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CAN["👥 Users and channels   "]
        OP["Marketing operator"]
        SLK["Slack<br/>(review, alerts)"]
    end
    subgraph EDGE["🌐 Edge   "]
        CF["CloudFront + S3<br/>(React dashboard)"]
        ING["NGINX ingress + TLS"]
    end
    subgraph APP["🧩 BFF + scheduler (Node.js 20)   "]
        API["REST API<br/>(auth, tasks, run)"]
        HB["Heartbeat<br/>(node-cron, 12 min)"]
        RT["Model router"]
        PUB["Publisher"]
    end
    subgraph AGT["🤖 12 agents   "]
        CMD["Commander"]
        PRD["Writer, Visual,<br/>Videomaker, SEO Master"]
        CRI["Critic"]
        OTH["Analyst, Strategist,<br/>Community, Executor"]
        AUT["Goal Planner,<br/>Trend Hunter"]
    end
    subgraph DATA["🛢️ Data   "]
        PG[("Managed PostgreSQL<br/>with TLS")]
    end
    subgraph EXT["🔌 External services   "]
        ANT["Anthropic<br/>(Haiku, Sonnet)"]
        APF["Apify<br/>(Instagram, TikTok)"]
        SOC["Social network APIs,<br/>webhooks"]
        OC["OpenClaw gateway"]
    end
    subgraph SECU["🔐 Security   "]
        JWT["JWT + account approval"]
        VAULT["Vault + External Secrets"]
        AUD["7-layer pre-deploy audit"]
    end
    subgraph OBS["📈 Observability   "]
        LOGS["JSON logs (pino)"]
        ACT["Activity and token usage"]
    end
    subgraph PLAT["☸️ Delivery platform   "]
        GHA["GitHub Actions"]
        ECR["ECR"]
        K8S["EKS: Helm, HPA 1–4"]
    end

    CAN -->|"HTTPS, Slack callbacks"| EDGE
    EDGE -->|"REST · JWT"| APP
    APP -->|"heartbeat"| AGT
    AGT -->|"state · pipeline"| DATA
    APP -->|"LLM · trends · publish"| EXT
    SECU -.->|"auth · secrets"| APP
    AGT -.->|"logs · cost"| OBS
    PLAT -->|"deploy"| APP

    class OP,SLK canal
    class CF,ING,GHA,ECR,K8S infra
    class API,HB,RT,PUB app
    class CMD destaque
    class PRD,CRI,OTH,AUT ia
    class PG dados
    class JWT,VAULT,AUD seg
    class LOGS,ACT obs
    class APF,SOC,OC ext
    class ANT ia
    style CAN fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style AGT fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style SECU fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    style PLAT fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

Every task goes through the same state machine: a human releases the input, the agent pipeline written into the task
produces the package, the Critic can send it back up to twice, and only a human approves the output.

🇧🇷 Toda tarefa percorre a mesma máquina de estados: uma pessoa libera a entrada, o pipeline de agentes gravado na
tarefa produz o pacote, o Crítico pode devolver até duas vezes, e só uma pessoa aprova a saída.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph H1["🚪 Human input gate   "]
        s1["Task created<br/>(backlog)"]
        s2["Operator releases<br/>(todo)"]
    end
    subgraph PIPE["🤖 Pipeline in task metadata (in_progress)   "]
        s3["Commander picks<br/>agents and order"]
        s4["Writer<br/>(one copy per network)"]
        s5["Visual and Videomaker<br/>(image brief, script)"]
        s6["SEO Master<br/>(keywords, hashtags, score)"]
    end
    subgraph QA["🔍 Peer review   "]
        s7{"Critic: average ≥ 7<br/>on 5 criteria?"}
    end
    subgraph H2["✅ Human output gate   "]
        s8["Slack preview<br/>(review)"]
        s9["Operator approves<br/>(approved, done)"]
    end
    s10["Executor publishes<br/>(or manual publishing)"]

    s1 --> s2 --> s3 --> s4 --> s5 --> s6 --> s7
    s7 -.->|"rejects: rewind (max. 2)"| s4
    s7 -->|"approves"| s8 --> s9
    s9 -->|"publishing task"| s10

    class s1,s2,s9 canal
    class s3 destaque
    class s4,s5,s6,s10 ia
    class s7 seg
    class s8 ext
    style H1 fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style PIPE fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style QA fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style H2 fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Runtime | Node.js 20 (ESM), native HTTP server, `node-cron` | BFF and scheduler in one process<br>🇧🇷 BFF e agendador num processo |
| AI<br>🇧🇷 IA | Anthropic SDK: Claude Haiku 4.5 and Sonnet 4.6 | Reasoning for every agent, with cost-aware routing<br>🇧🇷 Raciocínio de todos os agentes, com roteamento por custo |
| Agents<br>🇧🇷 Agentes | SOUL.md + PROGRESS.md + one module per agent; OpenClaw | Versioned personas; manual and CLI access<br>🇧🇷 Personalidade versionada; acesso manual e por CLI |
| Data<br>🇧🇷 Dados | PostgreSQL 15 / managed on AWS, `pg`, 14 migrations | Tasks, documents, goals, activity, cost, model rules<br>🇧🇷 Tarefas, documentos, metas, atividade, custo, regras de modelo |
| Frontend | React 18, Vite, Tailwind CSS, nginx | Kanban, document review, goals, activity<br>🇧🇷 Kanban, revisão de documentos, metas, atividade |
| Integrations<br>🇧🇷 Integrações | Slack Web API and Interactivity, Apify, Instagram Graph API, X, LinkedIn and TikTok APIs, webhooks | Notification and approval, trends, publishing, image generation, automations<br>🇧🇷 Notificação e aprovação, tendências, publicação, geração de imagem, automações |
| Security<br>🇧🇷 Segurança | JWT, bcrypt, Slack HMAC, Vault, External Secrets, shell-based audit | Access control, secrets out of code, pre-deploy verification<br>🇧🇷 Acesso, segredos fora do código, verificação pré-deploy |
| Local infra<br>🇧🇷 Infra local | Docker Compose (4 services), read-only, non-root containers | Fully reproducible environment<br>🇧🇷 Ambiente completo reproduzível |
| Production<br>🇧🇷 Produção | ECR, Kubernetes (EKS) with Helm, HPA, NGINX ingress, cert-manager, S3, CloudFront | Delivery of the BFF and the dashboard<br>🇧🇷 Entrega do BFF e do painel |
| CI/CD | GitHub Actions, GitOps by image revision | Tests on PRs, deploy on push and by tag<br>🇧🇷 Testes em PR, deploy em push e por tag |
| Observability<br>🇧🇷 Observabilidade | pino, activity and cost tables, Slack | Structured logs, cost tracking, alerts<br>🇧🇷 Logs estruturados, rastreio de custo, alertas |
| Quality<br>🇧🇷 Qualidade | Vitest, Testing Library, jsdom, pre-commit hook | About 320 tests with no real API calls<br>🇧🇷 Cerca de 320 testes sem chamada real a APIs |

### Engineering highlights · Destaques de engenharia

- **7-state machine with human gates** → brand content cannot ship on AI alone → three transitions are reserved for humans, and only the Commander moves a task to human review.<br>🇧🇷 **Máquina de 7 estados com portões humanos** → conteúdo de marca não pode sair só por IA → três transições são exclusivas de pessoas e só o Commander leva à revisão humana.
- **Pipeline written into task metadata** → multi-agent work must survive restarts → index and sequence live in the database; `advancePipeline` and `rewindPipeline` move the state.<br>🇧🇷 **Pipeline gravado nos metadados da tarefa** → o trabalho multiagente precisa sobreviver a reinício → índice e sequência no banco; `advancePipeline` e `rewindPipeline` movem o estado.
- **Separate critic capped at 2 revisions** → avoid self-assessment and infinite loops → feedback goes back to every agent; on the third version, auto-approval is flagged in the review.<br>🇧🇷 **Crítico separado com limite de 2 revisões** → evitar autoavaliação e loop infinito → feedback volta para todos os agentes; na terceira versão, aprovação automática marcada no parecer.
- **Haiku-first routing from a table** → predictable, low LLM cost → about 40 rules per agent × action, tunable without a deploy; Sonnet only where there is creation or judgment.<br>🇧🇷 **Roteamento Haiku-primeiro em tabela** → custo previsível e baixo → cerca de 40 regras por agente × ação, ajustáveis sem deploy; Sonnet só onde há criação ou julgamento.
- **LLM output validated before acting** → the Commander only applies assignments with IDs that exist → no task assigned to a hallucinated agent.<br>🇧🇷 **Validação da saída do LLM antes de agir** → o Commander só aplica atribuições com IDs que existem → sem tarefa atribuída a agente inventado.
- **From Supabase to a BFF** → the company's production standard keeps the database behind an authenticated backend → frontend talks only to the authenticated API, `pg` with TLS in the backend, OpenClaw skills via REST, a single authorization point.<br>🇧🇷 **De Supabase para BFF** → o padrão de produção da empresa deixa o banco atrás de um backend autenticado → frontend só com API autenticada, `pg` com TLS no backend, skills do OpenClaw via REST, um único ponto de autorização.
- **In-house security audit for multi-agent systems** → "production-ready" has to be verifiable → 7 layers, about 100 finding codes, auto-fix with backup, 90% minimum score and CI output.<br>🇧🇷 **Auditoria de segurança própria para sistemas multiagente** → "pronto para produção" precisa ser verificável → 7 camadas, cerca de 100 códigos de achado, auto-fix com backup, score mínimo de 90% e saída para CI.
- **Hardened containers** → agents must not escape the sandbox → non-root, `read_only`, `tmpfs`, resource limits, `.dockerignore`.<br>🇧🇷 **Contêineres endurecidos** → agentes não podem escapar do sandbox → não root, `read_only`, `tmpfs`, limites de recurso, `.dockerignore`.
- **Fail-fast configuration in production** → never boot with a weak secret → the process refuses to start without a 32+ character JWT secret and tests the database pools at startup.<br>🇧🇷 **Fail-fast de configuração em produção** → evitar subir com segredo fraco → o processo recusa iniciar sem JWT de 32+ caracteres e testa os pools de banco no startup.
- **Errored agents reactivated every cycle** → transient conditions (rate limits, network, malformed JSON) must not take an agent out of rotation → self-healing on every cycle.<br>🇧🇷 **Reativação de agentes em erro a cada ciclo** → condições transitórias (limite de taxa, rede, JSON malformado) não podem tirar um agente de rotação → recuperação automática a cada ciclo.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Agents<br>🇧🇷 Agentes | 12 (1 coordination, 4 production, 1 quality, 3 solo, 1 publishing, 2 autonomous)<br>🇧🇷 12 (1 coordenação, 4 produção, 1 qualidade, 3 solo, 1 publicação, 2 autônomos) |
| Cycle<br>🇧🇷 Ciclo | 12 min, 8 a.m.–10 p.m.; about 70 cycles per day<br>🇧🇷 12 min, das 8h às 22h; cerca de 70 ciclos por dia |
| Networks with their own spec<br>🇧🇷 Redes com especificação própria | 6 |
| Trends<br>🇧🇷 Tendências | Up to 25 items per network, 3 runs per week<br>🇧🇷 Até 25 itens por rede, 3 execuções por semana |
| Schema<br>🇧🇷 Esquema | 9 tables, 14 migrations, about 40 model rules<br>🇧🇷 9 tabelas, 14 migrações, cerca de 40 regras de modelo |
| Tests<br>🇧🇷 Testes | 316 at application delivery; about 320 at snapshot<br>🇧🇷 316 na entrega da aplicação; cerca de 320 no retrato |
| Production<br>🇧🇷 Produção | HPA 1–4 replicas; request 200m CPU / 256 Mi; limit 400m / 512 Mi<br>🇧🇷 HPA de 1 a 4 réplicas; request 200m CPU e 256 Mi; limite 400m e 512 Mi |
| Cost efficiency<br>🇧🇷 Eficiência de custo | Haiku by default, 200–3,000 tokens per action, single scheduler, cycles only in business hours, critic capped at 2 revisions<br>🇧🇷 Haiku por padrão, limite de 200 a 3.000 tokens por ação, agendador único, ciclos só no horário operacional, crítico limitado a 2 revisões |

### Challenges solved · Desafios resolvidos

- **Business hours in a UTC container.** Problem: containers run in UTC, the operating window is defined in Brasília time, and a manual run must be able to bypass it. Solution: explicit timezone and propagation of the `force` flag down to each agent. Result: cycles at the right time and manual runs at any time.<br>🇧🇷 **Horário operacional num contêiner em UTC.** Problema: contêineres rodam em UTC, a janela de operação é definida no horário de Brasília, e o disparo manual precisa poder ignorá-la. Solução: fuso explícito e propagação da flag `force` até cada agente. Resultado: ciclos no horário certo e disparo manual a qualquer hora.
- **Generic AI content.** Problem: first drafts rarely matched the brand voice. Solution: brand guide inside the SOULs, a critic with 5 criteria and pipeline rewind with feedback to every agent. Result: automatic refinement before human review, capped at 2 rounds.<br>🇧🇷 **Conteúdo genérico de IA.** Problema: o primeiro rascunho raramente estava no tom da marca. Solução: guia de marca nos SOULs, crítico com 5 critérios e rebobinagem do pipeline com o feedback para todos os agentes. Resultado: ajustes automáticos antes da revisão humana, com teto de 2 rodadas.
- **Delivery on the company's infrastructure standard.** Problem: the prototype ran on Supabase, and the company's production standard calls for managed PostgreSQL on AWS behind an authenticated service on Kubernetes. Solution: I turned the process into an authenticated BFF with `pg`, wrote the Kubernetes manifests and the AWS guide, and extended the audit to verify that no Supabase leftovers remained. Result: on top of that tested configuration, the infrastructure team moved the service to Helm, Vault and GitOps in a few days.<br>🇧🇷 **Entrega no padrão de infraestrutura da empresa.** Problema: o protótipo rodava sobre Supabase, e o padrão de produção da empresa pede PostgreSQL gerenciado na AWS atrás de um serviço autenticado em Kubernetes. Solução: transformei o processo em BFF autenticado com `pg`, escrevi os manifests Kubernetes e o guia de AWS, e a auditoria passou a verificar que nenhum resquício do Supabase ficou. Resultado: sobre essa configuração testada, o time de infraestrutura levou o serviço para Helm, Vault e GitOps em poucos dias.

## Full documentation · Documentação completa

| File · Arquivo | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, audience, scope and requirements<br>🇧🇷 Contexto, problema, objetivos, público, escopo e requisitos |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, components, task-to-approval sequence, state machine, scheduler cycle and production deployment<br>🇧🇷 Contexto, componentes, sequência da tarefa até a aprovação, máquina de estados, ciclo do agendador e implantação em produção |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Dashboard, BFF API, workflow, autonomous agents, publishing and per-network specs<br>🇧🇷 Painel, API do BFF, fluxo de trabalho, agentes autônomos, publicação e especificações por rede |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Data model, task metadata, model rules, external integrations and the database migration<br>🇧🇷 Modelo de dados, metadados da tarefa, regras de modelo, integrações externas e a migração de banco |
| [05 — Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Local Compose, BFF image, pipeline, Kubernetes values, original AWS design and cost efficiency<br>🇧🇷 Compose local, imagem do BFF, esteira, values do Kubernetes, desenho original de AWS e eficiência de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Threat model for agents, authentication, edge, secrets, containers and the audit tool<br>🇧🇷 Modelo de ameaça para agentes, autenticação, borda, segredos, contêineres e a ferramenta de auditoria |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Signals, alerts, self-recovery, runbook and routine<br>🇧🇷 Sinais, alertas, recuperação automática, runbook e rotina |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Tests by area, gates, process and conventions<br>🇧🇷 Testes por área, gates, processo e convenções |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Timeline, ADRs, engineering problems solved, lessons and next steps<br>🇧🇷 Linha do tempo, ADRs, problemas de engenharia resolvidos, lições e próximos passos |
| [10 — The 12 agents · Os 12 agentes](docs/10-agentes.md) | Role, input, output, rules and model of each agent<br>🇧🇷 Papel, entrada, saída, regras e modelo de cada agente |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/meta-business-agente-operacional">⬅️ 📱 <b>Agente da Meta</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo"><b>Auditoria SEO, GEO e AEO</b> 🔎 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | 📍 **📣 HQ Agents** |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->

# 05 — Infraestrutura e deploy

## Ambientes

| Ambiente | Como roda |
|---|---|
| Local | Docker Compose com 4 serviços e Postgres em contêiner |
| Só BFF | Compose mínimo com o scheduler apontando para um Postgres remoto |
| Produção (abril de 2026; fora do ar no retrato de novembro de 2026) | Frontend estático em S3 + CloudFront; BFF + agendador em Kubernetes (EKS) da empresa; PostgreSQL gerenciado na AWS |

## Local: Docker Compose

| Serviço | Imagem | Hardening e limites |
|---|---|---|
| `postgres` | `postgres:15-alpine` | Migrações aplicadas na primeira subida; healthcheck; 512 MB e 0,5 CPU |
| `openclaw-gateway` | imagem oficial do OpenClaw | `read_only`, `tmpfs`; 2 GB e 1 CPU |
| `cron-scheduler` | Dockerfile próprio (Node 20 alpine) | `read_only`, `tmpfs`, usuário não root; 1 GB e 0,5 CPU; healthcheck |
| `frontend` | build multi-stage, nginx | `read_only`, `tmpfs` para cache e run do nginx, não root; 256 MB e 0,25 CPU |

Um `.dockerignore` impede que arquivos de ambiente, `.git`, chaves `.pem` e `.key` entrem na imagem. Na primeira
execução, um comando registra os 12 agentes no OpenClaw a partir dos workspaces versionados.

## Imagem do BFF

- Base Node 20 alpine, `npm ci --omit=dev`.
- `ca-certificates` e o bundle oficial de CAs do RDS baixado no build, para validar a cadeia do RDS de forma
  consistente, sem depender só do pacote do sistema.
- Usuário de sistema uid 1001.
- `HEALTHCHECK` em `/health` a cada 30 s, 3 tentativas.
- Processo único: API na porta 3002 + agendador.

## Produção

### Esteira (GitHub Actions)

| Workflow | Gatilho | Passos |
|---|---|---|
| PR | pull request | Instala e roda testes do backend e do frontend; build da imagem do BFF sem push e sem credencial da AWS |
| Staging | push na branch principal | Garante o repositório no ECR, build e push da imagem com o SHA, atualiza a revisão da imagem nos values de produção (GitOps), build do Vite, sync para S3 com cache longo nos assets e curto no `index.html`, invalidação do CloudFront |
| Produção | tag de versão | Mesmo fluxo no ambiente de produção, com opção de assumir outro papel IAM para S3 e CloudFront quando ficam em outra conta |

Há também uma política de ciclo de vida do ECR versionada (expira imagens além das 50 mais recentes).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph GAT["Gatilhos   "]
        g1["Pull request"]
        g2["Push na branch principal<br/>(staging)"]
        g3["Tag de versão<br/>(produção)"]
    end

    subgraph PRW["Workflow de PR   "]
        c1["Testes do backend<br/>e do frontend"]
        c2["Build da imagem do BFF<br/>(sem push, sem credencial da AWS)"]
    end

    subgraph DEP["Workflows de entrega   "]
        c3["Build e push da imagem<br/>no ECR (tag = SHA)"]
        c4["Revisão da imagem atualizada<br/>nos values (GitOps)"]
        c5["Build do Vite e sync no S3<br/>(cache longo nos assets,<br/>curto no index.html)"]
        c6["Invalidação do CloudFront"]
    end

    lc["Ciclo de vida do ECR<br/>(50 imagens mais recentes)"]
    k8s["Cluster Kubernetes<br/>(chart Helm na nova revisão)"]

    g1 --> c1 --> c2
    g2 --> c3
    g3 -->|"papel IAM opcional<br/>para S3 e CloudFront"| c3
    c3 --> c4 --> c5 --> c6
    c3 -.- lc
    c4 -.->|"GitOps"| k8s

    class g1,g2,g3 canal
    class c1,c2 app
    class c3,c5,c6 infra
    class c4 destaque
    class lc obs
    class k8s infra
    style GAT fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style PRW fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DEP fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Kubernetes (values do chart Helm)

| Item | Configuração |
|---|---|
| Réplicas | HPA de 1 a 4, alvo de 80% de CPU e de memória |
| Recursos | request de 200m CPU e 256 Mi; limite de 400m e 512 Mi |
| Rollout | RollingUpdate com `maxSurge` 25% e `maxUnavailable` 0 |
| Agendamento | Nós on-demand de capacidade média, com tolerância correspondente |
| Rede | Service ClusterIP na porta 3002; ingress NGINX com TLS emitido pelo cert-manager e limite de 50 conexões |
| Probes | readiness e liveness |
| Configuração | ConfigMap com ambiente, porta, nome e usuário do banco, TLS ligado, intervalo de 12 min, horário 8h–22h, fuso, IDs de modelo, atores do Apify, origens de CORS |
| Segredos | External Secrets Operator lendo do Vault (um caminho por projeto) e gerando o Secret do Kubernetes: banco, JWT, Anthropic, Slack, OpenClaw, redes sociais, Apify, webhooks |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    usr["Navegador"]

    subgraph EDGE["Frontend estático   "]
        cf["CloudFront"]
        s3[("S3 privado<br/>(build do Vite)")]
    end

    subgraph K8S["Cluster Kubernetes (EKS) da empresa   "]
        ing["Ingress NGINX<br/>(TLS do cert-manager,<br/>limite de 50 conexões)"]
        svc["Service ClusterIP<br/>(porta 3002)"]
        pod["Deployment BFF + agendador<br/>(RollingUpdate, maxUnavailable 0,<br/>readiness e liveness)"]
        hpa["HPA 1 a 4 réplicas<br/>(alvo de 80% de CPU e memória)"]
        cm["ConfigMap<br/>(horário, intervalo, modelos, CORS)"]
        eso["External Secrets Operator"]
    end

    vault["Vault<br/>(um caminho por projeto)"]
    rds[("PostgreSQL gerenciado<br/>(TLS com validação da CA)")]
    apis["Anthropic, Slack, Apify<br/>e redes sociais"]

    usr -->|"painel"| cf --> s3
    usr -->|"API"| ing --> svc --> pod
    hpa -.-> pod
    cm --> pod
    vault --> eso -->|"Secret do Kubernetes"| pod
    pod --> rds
    pod --> apis

    class usr canal
    class cf,ing,svc,hpa infra
    class s3,rds dados
    class pod destaque
    class cm app
    class eso,vault seg
    class apis ext
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style K8S fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Banco

- PostgreSQL gerenciado na AWS, com TLS e `rejectUnauthorized` ligado por padrão; caminho alternativo de CA por
  variável; desligar a validação só como diagnóstico.
- No startup, o processo testa os dois pools (núcleo dos agentes e BFF) e registra sucesso ou falha em log
  estruturado.
- Migrações aplicadas por script que habilita `uuid-ossp` e roda os arquivos em ordem.

## Desenho original de produção

Antes da entrega em produção, o projeto trazia um guia completo de AWS e manifests Kubernetes próprios, construídos e
testados no próprio projeto:

| Componente | Proposta |
|---|---|
| Compute | EKS com 2 nós t3.medium |
| Banco | Aurora PostgreSQL 15 (t4g.medium), Multi-AZ, subnets privadas, porta 5432 aberta só para o security group dos nós |
| Frontend | S3 privado com Origin Access Control + CloudFront, fallback de SPA |
| Entrada | AWS Load Balancer Controller (ALB) com certificado ACM, HTTPS com redirect |
| Segredos | AWS Secrets Manager + External Secrets Operator |
| OpenClaw | Deployment de 1 réplica, Service só ClusterIP (sem ingress), volume persistente gp3 de 5 GiB |
| Agendador | 1 réplica obrigatória, para não duplicar heartbeats e gasto de API |
| Rollback | Histórico de rollout do Kubernetes e reversão da imagem |

Sobre essa configuração testada, dois engenheiros de infraestrutura executaram a esteira de CI/CD, o endurecimento e o
Helm da entrega em produção, no padrão da empresa (chart Helm, Vault, ingress NGINX, GitOps).

## Eficiência de custo

O custo estimado no desenho ficou **bem abaixo da média de mercado para uma ferramenta desse tipo**, com técnicas
aplicadas aos dois itens que pesam, a API de IA e a infraestrutura:

| Técnica | Efeito |
|---|---|
| Roteamento Haiku-primeiro em tabela (cerca de 40 regras por agente × ação) | Sonnet só onde há criação ou julgamento; a troca de modelo vale no heartbeat seguinte, sem deploy |
| Limite de 200 a 3.000 tokens por ação | Nenhuma chamada gasta além do que a tarefa pede |
| Agendador único, com trava contra ciclo concorrente | Sem heartbeat duplicado nem chamada de API em dobro |
| Ciclos só no horário operacional (8h–22h) e agentes autônomos com janela própria | Fora da janela, os agentes retornam sem consumir API |
| Crítico com limite de 2 revisões | Melhora a saída sem loop de reescrita |
| Coleta de tendências 3 vezes por semana, até 25 itens por rede | Uso pontual do Apify |
| Tokens e custo gravados por chamada, com alerta diário | Desvio aparece no mesmo dia, por agente e por modelo |
| Frontend estático em S3 + CloudFront e HPA de 1 a 4 réplicas com requests pequenos | Infraestrutura enxuta fora de pico |
| Ambiente local completo em Docker Compose | Desenvolvimento sem custo de nuvem, só o de API |

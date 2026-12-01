# 10 — Os 12 agentes

Cada agente tem `SOUL.md` (identidade, personalidade, regras, especialidades, relações com os outros agentes e
aplicação do guia de marca), `PROGRESS.md` (estado do último heartbeat) e `index.js` (lógica). No OpenClaw, cada um
tem também um workspace com o SOUL, um protocolo comum e uma skill de API para falar com o BFF. Os prompts não são
reproduzidos aqui.

## Visão geral

| # | Agente | Grupo | Entra quando | Produz | Modelo principal |
|---|---|---|---|---|---|
| 1 | Commander | coordenação | todo ciclo | atribuições, pipelines, promoções, resumo diário | Haiku nas rotinas, Sonnet no resumo e em decisões |
| 2 | Escritor | produção | primeiro passo dos pipelines de conteúdo | um post por rede | Sonnet |
| 3 | Visual | produção | após o Escritor | brief de imagem | Sonnet |
| 4 | Videomaker | produção | após o Escritor ou o Visual | roteiro e storyboard de vídeo curto | Sonnet |
| 5 | SEO Master | produção | último passo dos pipelines de conteúdo | auditoria de SEO do pacote | Haiku e Sonnet |
| 6 | Crítico | qualidade | tarefa em revisão por pares | parecer com notas e feedback | Sonnet |
| 7 | Analista | solo | tarefas de métricas | relatório ou métricas | Haiku e Sonnet |
| 8 | Estrategista | solo | tarefas de planejamento | plano de campanha e calendário | Sonnet |
| 9 | Community | solo | tarefas de comunidade | modelos de resposta ou plano de engajamento | Haiku e Sonnet |
| 10 | Executor | publicação | tarefas de publicação | post publicado ou pronto para publicação manual | Haiku |
| 11 | Planejador de Metas | autônomo | segundas às 6h ou sob demanda | até 3 tarefas por meta de campanha | Sonnet |
| 12 | Trend Hunter | autônomo | segundas, quartas e sextas às 6h ou sob demanda | até 3 tarefas a partir de tendências | Sonnet |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph Entrada
        OP["Operador"]
        PM["Planejador de Metas"]
        TH["Trend Hunter"]
    end
    OP --> BL["Backlog"]
    PM --> BL
    TH --> BL
    BL -->|"operador libera"| CMD["Commander"]
    CMD --> ESC["Escritor"]
    ESC --> VIS["Visual"]
    ESC --> VID["Videomaker"]
    VIS --> VID
    VIS --> SEO["SEO Master"]
    VID --> SEO
    SEO --> CRI["Crítico"]
    CRI -->|"reprova"| CMD
    CRI -->|"aprova"| REV["Revisão humana"]
    CMD --> SOLO["Analista, Estrategista, Community"]
    SOLO --> CRI
    REV -->|"tarefa de publicação"| EXE["Executor"]

    class OP,REV canal
    class PM,TH,ESC,VIS,VID,SEO,CRI,SOLO,EXE ia
    class BL dados
    class CMD destaque
    style Entrada fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Coordenação

### Commander
- **Faz, a cada ciclo:** varre o backlog; para tarefas em "a fazer", escolhe o primeiro agente e grava o pipeline
  conforme as redes da tarefa (com validação de que os IDs devolvidos pelo LLM existem); verifica o status dos
  agentes; lê o parecer do crítico e promove para revisão humana ou rebobina o pipeline; reenvia ao Slack tarefas
  esperando aprovação; no fim do expediente, gera o resumo do dia.
- **Regra:** nunca executa o trabalho de outro agente; é o único que move de revisão por pares para revisão humana.

## Produção de conteúdo

### Escritor
- **Entrada:** tarefa com redes, formato de texto e, em revisão, o feedback do crítico.
- **Saída:** um documento `post` por rede, respeitando limite de caracteres, quantidade de hashtags e tom de cada
  rede (Instagram, X, LinkedIn, Facebook, TikTok, YouTube); sem rede definida, gera para todas.

### Visual
- **Entrada:** os textos do Escritor.
- **Saída:** `image_brief` com descrição visual que serve de prompt para IA de imagem ou de briefing para designer,
  título que vai na arte, paleta e dimensões por rede, seguindo a identidade visual da marca.
- **Regra:** não escreve texto de post.

### Videomaker
- **Entrada:** documentos anteriores da tarefa.
- **Saída:** `script` com roteiro de vídeo curto (Reels, TikTok, Shorts), cenas, tempos e indicações visuais.

### SEO Master
- **Entrada:** todos os documentos já produzidos.
- **Saída:** `seo_audit` com palavras-chave e volume estimado, hashtags otimizadas por rede, nota de SEO de 0 a 100
  com justificativa, melhorias, texto alternativo e horários sugeridos.
- **Regra:** não gera conteúdo original; só analisa e sugere.

## Qualidade

### Crítico
- **Entrada:** todas as tarefas em revisão por pares e todos os documentos de cada uma.
- **Avaliação:** nota de 1 a 10 em clareza, criatividade, alinhamento à marca, qualidade técnica (hashtags, chamada
  para ação, formato) e completude.
- **Saída:** parecer em JSON com notas, média e feedback por tipo de documento, gravado como comentário de aprovação
  ou de reprovação.
- **Regras:** média mínima 7; na última tentativa avalia com mais tolerância; depois de 2 revisões aprova
  automaticamente, com a marca no parecer.

## Agentes solo

### Analista
- **Saída:** relatório (análise de dados, tendências) ou coleta de métricas, conforme o tipo da tarefa.

### Estrategista
- **Saída:** `strategy` com plano de campanha e calendário de conteúdo.

### Community
- **Saída:** `response_template` com modelos de resposta alinhados à voz da marca ou plano de engajamento da
  comunidade.

## Publicação

### Executor
- **Entrada:** tarefa de publicação com o texto aprovado e, se houver, o brief de imagem.
- **Faz:** adapta o formato à rede (Haiku), gera a imagem por webhook quando configurado e publica pela API da rede;
  registra o resultado no log de atividade.
- **Sem credencial:** salva o conteúdo para publicação manual e segue o fluxo.

## Autônomos

### Planejador de Metas
- **Entrada:** metas de campanha ativas criadas pelo operador e o histórico de tarefas de cada meta.
- **Saída:** até 3 tarefas novas por meta no backlog, sem repetir o que já foi feito.
- **Agenda:** segundas às 6h, com janela de 30 minutos; sob demanda para uma meta ou para todas.

### Trend Hunter
- **Entrada:** posts e vídeos de hashtags em alta no Instagram e no TikTok, coletados pelo Apify (até 25 itens por
  rede, espera máxima de 3 minutos).
- **Saída:** até 3 tarefas por execução, cada uma com o que está em alta, como adaptar para a marca, redes, formato e
  tom sugeridos e até 3 links de referência.
- **Agenda:** segundas, quartas e sextas às 6h, com janela de 30 minutos; sem token do Apify, cria uma tarefa de
  alerta.

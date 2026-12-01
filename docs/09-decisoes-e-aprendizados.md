# 09 — Decisões e aprendizados

## Linha do tempo (2026)

A aplicação foi construída em seis dias seguidos de trabalho em março de 2026; a preparação e a entrega em produção
aconteceram em abril de 2026.

| Quando | Marco |
|---|---|
| Construção, primeiro dia | Estrutura do ecossistema: 10 agentes, núcleo (heartbeat, roteador, LLM, banco, notificação), esquema, Docker |
| Construção, segundo dia | Guia de marca incorporado aos SOULs; fluxo de publicação real; OpenClaw como gateway dos agentes; painel Kanban em React |
| Construção, terceiro dia | Pipeline multiagente com continuação automática e saída estruturada; comentário em cada movimentação; Slack no lugar do Telegram |
| Construção, quarto dia | Loop de revisão (crítico reprova, agentes refazem com feedback); visões "por etapa" e "por agente" no painel |
| Construção, quinto dia | Login, endurecimento de segurança e documentação de AWS; agentes autônomos Planejador de Metas e Trend Hunter |
| Construção, sexto dia | Suíte de 316 testes e pre-commit hook |
| Abril, preparação | Preparação para produção e ferramenta de auditoria de segurança (score 100%); baseline de produção no repositório da empresa |
| Abril, entrega | Migração de Supabase para PostgreSQL acessado só pelo BFF e manifests Kubernetes, no padrão do time de infraestrutura; em três dias, sobre a configuração construída e testada no projeto, dois engenheiros de infraestrutura executam a esteira de CI/CD, o chart Helm e o endurecimento (segredos no Vault, logs estruturados, TLS do banco); implantação em produção |
| Abril em diante | Em produção na nuvem da empresa; no retrato de novembro de 2026, o serviço não está mais no ar |

## Decisões (ADRs resumidos)

### ADR-1 — Heartbeat em vez de orquestração por eventos

- **Decisão:** cada agente acorda a cada 12 minutos, das 8h às 22h, olha suas tarefas e age.
- **Por quê:** comportamento previsível, fácil de depurar pelo log do ciclo, sem fila nem broker.
- **Trade-off:** latência de até um ciclo entre etapas do pipeline; aceitável para produção de conteúdo, que passa
  por aprovação humana de qualquer forma.

### ADR-2 — Pipeline gravado na própria tarefa

- **Decisão:** o Commander escolhe a sequência de agentes e a grava nos metadados com um índice; cada agente
  termina com `advancePipeline`, e a rebobinagem zera o índice e incrementa a revisão.
- **Efeito:** o estado do trabalho multiagente fica no banco e sobrevive a reinício de processo.

### ADR-3 — Crítico independente, com limite de revisões

- **Decisão:** um agente que não produz avalia tudo em 5 critérios (clareza, criatividade, alinhamento à marca,
  qualidade técnica, completude); média mínima 7; no máximo 2 revisões, depois aprovação automática marcada.
- **Por quê:** quem produz não se avalia; e um limite evita loop infinito e gasto sem fim.
- **Trade-off:** a terceira versão pode subir abaixo da nota; por isso o portão humano seguinte é obrigatório e o
  parecer mostra a aprovação automática.

### ADR-4 — Portões humanos

- **Decisão:** só pessoas movem de backlog para "a fazer", de revisão para aprovado e de aprovado para concluído.
- **Por quê:** a marca não pode depender só de IA para publicar.

### ADR-5 — Haiku primeiro, regras em tabela

- **Decisão:** cada par agente × ação tem modelo, limite de tokens e temperatura numa tabela; Haiku por padrão,
  Sonnet onde há criação ou julgamento.
- **Efeito:** custo de API previsível e ajustável sem deploy: mover uma ação para Haiku ou reduzir o limite de
  tokens vale no heartbeat seguinte.

### ADR-6 — De Supabase para BFF + PostgreSQL

- **Contexto:** a primeira versão usava Supabase, com o painel acessando o banco pelo SDK. Para a produção, o time de
  infraestrutura pediu o padrão da empresa (banco gerenciado na AWS, serviço em Kubernetes).
- **Decisão:** o scheduler virou BFF com rotas `/api` autenticadas; backend com `pg` e TLS; frontend sem credencial
  de banco; skills do OpenClaw trocadas de acesso ao banco para acesso à API.
- **Efeito:** menos superfície de ataque e um único ponto de autorização. A ferramenta de auditoria ganhou checagens
  para garantir que nenhum resquício do Supabase ficou.

### ADR-7 — Disparo direto, OpenClaw ao lado

- **Decisão:** o agendador importa os agentes e chama o heartbeat diretamente; o OpenClaw fica para acesso manual e
  por CLI aos mesmos agentes.
- **Por quê:** o ciclo automático não depende da disponibilidade do gateway.

### ADR-8 — Agentes em sequência dentro do ciclo

- **Decisão:** os 12 agentes rodam um após o outro em cada ciclo.
- **Por quê:** evitar picos de chamada e limite de taxa da API; um agente com erro não interrompe os outros.

## Problemas de engenharia resolvidos

| Problema | Mecanismo envolvido | Solução |
|---|---|---|
| Horário operacional num contêiner em UTC | A janela de Brasília precisa ser avaliada no fuso certo | Fuso explícito de São Paulo no ambiente |
| Disparo manual fora do horário operacional | A flag `force` precisa chegar ao heartbeat de cada agente | Propagação do `force` até o heartbeat de cada agente |
| Resiliência a condições transitórias | Limite de taxa, rede ou JSON malformado não podem tirar um agente de rotação | Reativação dos agentes em erro no início de cada ciclo |
| Volume de notificações no Slack | 12 agentes em ciclos de 12 minutos gerariam ruído | Só erros e ações humanas |
| CORS com credenciais e várias origens | Com credenciais, o navegador exige a origem exata no cabeçalho | Devolver a origem da requisição quando ela está na lista |
| TLS verificado com o banco gerenciado | A imagem alpine não traz a cadeia de CA do RDS | Bundle oficial de CAs dentro da imagem e configuração de TLS centralizada |
| Segredo forte garantido em produção | Configuração de desenvolvimento não pode valer em produção | Recusa de iniciar em produção sem segredo de JWT de 32 ou mais caracteres |
| Upgrade de versão do OpenClaw | O formato de configuração mudou entre versões | Configuração no formato novo e registro dos agentes por comando não interativo |

## Lições

- Em multiagente, o difícil não é gerar texto: é **estado e controle** (quem pode mover o quê, quando para, quanto
  custa). Máquina de estados explícita e portões humanos resolvem mais que prompt.
- Avaliação separada da produção, com limite de tentativas, melhora a saída sem criar loop.
- Uma auditoria de segurança automatizada específica para agentes (sandbox, ferramentas, gateway, nuvem) torna o
  "pronto para produção" verificável.
- Preparar o projeto para o padrão de infraestrutura da empresa desde cedo (BFF, segredos fora do código, contêiner
  endurecido) encurtou a entrega: a adaptação ficou em poucos dias.

## Próximos passos (caso o serviço volte a operar)

1. Separar o agendador do BFF, ou usar uma trava distribuída no banco, para o BFF escalar horizontalmente sem
   duplicar ciclos.
2. Ligar a ferramenta de auditoria de segurança como etapa da esteira de CI.

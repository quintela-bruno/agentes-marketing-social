# 03 — Funcionalidades

O papel de cada agente está em [10-agentes.md](10-agentes.md). Aqui ficam o painel, a API, o fluxo e os módulos.

## Painel (dashboard)

| Área | Função |
|---|---|
| Login e cadastro | Cadastro restrito ao domínio de e-mail corporativo; conta nova fica pendente até um administrador autorizar |
| Barra superior | Um "pill" por agente com cor de status (ativo, heartbeat atrasado, erro), disparo individual e leitura do SOUL; botão "Executar agora"; contagem regressiva até o próximo ciclo |
| Metas (barra lateral esquerda) | Metas de campanha (do operador) e metas de agente; criar e excluir; disparo do Planejador de Metas para uma meta ou para todas |
| Quadro Kanban | 7 colunas (backlog, a fazer, em andamento, revisão por pares, revisão humana, aprovado, concluído); visão por etapa ou por agente; filtro por data de criação e de conclusão; seleção e exclusão em lote |
| Criar tarefa | Título, descrição, agente (ou deixar o líder decidir), prioridade de 1 a 5, meta, redes, formato do texto, quantidade de imagens (nenhuma, uma, carrossel) e formato visual (feed, story, reels) |
| Detalhe da tarefa | Documentos agrupados por tipo (posts por rede, brief de imagem, análise de SEO, roteiro), botão de copiar em cada bloco, histórico de comentários dos agentes, aprovação de documentos individuais ou de tudo |
| Feed de atividade | Ações dos agentes em tempo quase real |

Atualização por polling: atividade a cada 10 s, tarefas a cada 15 s, agentes a cada 30 s, saúde do agendador para a
contagem regressiva.

## API do BFF

Todas as rotas `/api` exigem JWT.

| Grupo | Rotas | Função |
|---|---|---|
| Autenticação | registrar, entrar, quem sou | Cadastro pendente de autorização, login com JWT de 24 h, perfil |
| Tarefas | listar, criar, alterar, excluir uma, excluir em lote | CRUD com dados do agente atribuído |
| Metas | listar, criar, alterar, excluir | Metas de campanha e de agente |
| Documentos | listar por tarefa, aprovar em lote | Conteúdo produzido e status por documento (rascunho ou aprovado) |
| Comentários | listar por tarefa, criar | Histórico de cada movimentação e feedback |
| Atividade | listar | Log de ações dos agentes |
| Agentes | listar | Status e último heartbeat |
| Execução | disparar ciclo completo, disparar um agente | Exigem JWT, porque cada disparo custa chamadas de LLM |
| SOUL | ler a personalidade de um agente | Para o painel |
| Saúde | health | Status, último ciclo, intervalo, horário operacional |
| Integrações | callback de botões do Slack, aviso de nova tarefa | Callback com verificação de assinatura |

## Fluxo de trabalho

| Etapa | Quem | O que acontece |
|---|---|---|
| Criação | Operador, Planejador de Metas ou Trend Hunter | Tarefa entra no backlog; Slack avisa a nova tarefa |
| Liberação | Operador | Backlog → a fazer |
| Atribuição | Commander | Escolhe o primeiro agente e grava o pipeline nos metadados, validando que os IDs devolvidos pelo LLM existem |
| Produção | Agentes do pipeline | Cada um lê os documentos anteriores, produz o seu e chama `advancePipeline` |
| Revisão por pares | Crítico | Lê todos os documentos, dá nota em 5 critérios e emite parecer |
| Retrabalho | Commander | Se reprovado, rebobina o pipeline para o início, incrementa a contagem de revisões e reatribui ao escritor; todos refazem lendo o feedback |
| Revisão humana | Operador | Recebe no Slack a prévia do conteúdo com botões; aprova pelo Slack ou pelo painel |
| Pós-aprovação | Sistema | Dispara um webhook do n8n com a tarefa aprovada, quando configurado |
| Conclusão | Operador | Aprovado → concluído |

O Commander também reenvia ao Slack as tarefas que estão esperando revisão humana sem resposta e gera um resumo
diário no fim do expediente.

## Agentes autônomos

| Agente | Quando | O que faz |
|---|---|---|
| Planejador de Metas | Segundas às 6h (janela de 30 min) ou sob demanda | Para cada meta de campanha ativa, lê o histórico de tarefas da meta e propõe até 3 tarefas novas, sem repetir |
| Trend Hunter | Segundas, quartas e sextas às 6h (janela de 30 min) ou sob demanda | Coleta posts e vídeos de hashtags em alta no Instagram e no TikTok (até 25 itens por rede, espera máxima de 3 min), analisa com LLM e propõe até 3 tarefas com contexto, sugestão de adaptação, configurações sugeridas e links de referência |

Fora da janela, os dois retornam sem consumir API. Sem token do Apify, o Trend Hunter cria uma tarefa de alerta no
backlog.

## Publicação

- O Executor carrega o texto aprovado e o brief de imagem, gera a imagem por webhook quando configurado e publica pela
  API da rede.
- Redes suportadas no módulo: Instagram (Graph API), X, LinkedIn e TikTok.
- Sem credencial da rede, o conteúdo vira um documento de publicação manual, e o fluxo segue.

## Especificações por rede (usadas pelo Escritor)

| Rede | Limite | Hashtags |
|---|---|---|
| Instagram | 2.200 caracteres | 8 a 15 |
| X | 280 caracteres por post, ou fio de 3 a 5 | 2 a 3 |
| LinkedIn | 3.000 caracteres | 3 a 5 |
| Facebook | limite da plataforma | 3 a 5 |
| TikTok | 2.200 caracteres de legenda | 4 a 8 |
| YouTube | 5.000 caracteres de descrição | 5 a 10 |

## Núcleo

| Módulo | Funções |
|---|---|
| `heartbeat` | Registrar agente, executar heartbeat, verificar horário operacional, ler e atualizar SOUL e PROGRESS |
| `router` | Rotear por papel e ação, registrar tokens, fallback para Haiku |
| `llm` | Chamar modelo com retry, calcular custo, expor modelos e preços |
| `db` | Agentes, tarefas, comentários, documentos, metas, atividade, uso de tokens, regras de roteamento; avançar e rebobinar pipeline; reativar agentes em erro; testar conectividade |
| `notifier` | Erro, nova tarefa, tarefa para revisão com prévia, mudança de status, resumo diário, alerta de custo |
| `publisher` | Publicar por rede, gerar imagem por webhook, salvar para publicação manual, listar redes configuradas |
| `apify` | Verificar configuração e rodar ator com limite e timeout |
| `logger` | Logger JSON com módulos filhos |
| `pg-ssl-config` | Opções de TLS do Postgres a partir do ambiente |

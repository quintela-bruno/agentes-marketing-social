# 07 — Observabilidade e operação

## Sinais

| Sinal | Onde | Conteúdo |
|---|---|---|
| Health | `/health` (fora dos logs de request) | Status, último ciclo, ciclo em andamento, intervalo, horário operacional; usado pelo healthcheck do contêiner e pela contagem regressiva do painel |
| Logs de request | stdout em JSON (pino) | Uma linha por request com método, rota, status e tempo de resposta; aviso em tentativas de login recusadas; nível configurável |
| Logs de conectividade | stdout no startup | Resultado do teste de cada pool de banco (núcleo e BFF) |
| Logs do ciclo | stdout | Início do ciclo, cada agente disparado e seu status, resumo com ok, erros e duração |
| Atividade | `activity_logs` e feed do painel | Cada heartbeat, ação e movimentação de tarefa |
| Comentários | `comments` | Toda transição de status deixa comentário com o nome do agente, então o histórico de uma tarefa é legível |
| Custo | `token_usage` | Tokens e custo em USD por agente, modelo e ação; script de consulta por agente e por modelo |
| Estado do agente | `PROGRESS.md` e último heartbeat | Último resumo de cada agente |

## Alertas e notificações

| Evento | Canal | Ação esperada |
|---|---|---|
| Erro de agente | Slack | Investigar; o agente é reativado no ciclo seguinte |
| Nova tarefa no backlog | Slack | Liberar para "a fazer" se fizer sentido |
| Tarefa pronta para revisão humana | Slack em Block Kit com prévia dos documentos e botões | Aprovar ou devolver |
| Tarefa parada em revisão humana | Slack, reenviada pelo Commander | Lembrete |
| Resumo diário | Gerado pelo Commander no fim do expediente | Leitura |
| Custo diário acima do limite | Função de alerta com limite diário configurável | Revisar regras de modelo e volume |

Decisão de projeto: o Slack recebe **só erros e ações que pedem gente**. Heartbeats concluídos não geram mensagem.

## Recuperação automática

- No início de cada ciclo, agentes marcados com erro voltam para ativo: uma condição transitória (limite de taxa,
  rede, JSON malformado) não tira um agente de rotação.
- Erro de um agente é isolado; os demais seguem no ciclo.
- Trava contra ciclos concorrentes.
- Retry com backoff no LLM e fallback de Sonnet para Haiku.
- Loop do crítico limitado a 2 revisões, com aprovação automática marcada para evitar tarefa presa.

## Runbook

| Situação | Ação |
|---|---|
| Pod em CrashLoop com log fatal de JWT | Preencher o segredo no Vault com 32 ou mais caracteres, forçar a sincronização do External Secret e reiniciar o deployment |
| Erro de certificado ao conectar no banco | Confirmar a imagem com o bundle de CAs do RDS ou apontar a variável de caminho da CA |
| Falha de conexão com o banco | Conferir regra de rede entre os nós e o banco, endpoint no Secret e TLS ligado no ConfigMap |
| Painel não carrega dados | Conferir a URL da API embutida no build do frontend, `/health` e a lista de origens de CORS |
| Agente sem produzir | Ver o pill do agente e o feed; disparar o agente manualmente; conferir horário operacional |
| Custo alto | Consultar consumo por agente e modelo; mover ações para Haiku ou reduzir limite de tokens na tabela de regras |
| Ciclos duplicados | Garantir um único processo agendador ativo |

## Rotina

- Diária: revisar a coluna de revisão humana, aprovar ou devolver.
- Semanal: metas de campanha atualizadas na segunda antes das 6h, quando o Planejador de Metas roda.
- Antes de cada deploy: auditoria de segurança com score mínimo de 90%.

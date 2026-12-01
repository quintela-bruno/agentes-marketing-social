# 08 — Qualidade e engenharia

## Testes

Framework **Vitest**, com Testing Library e jsdom no frontend. A suíte entregue pelo autor tinha **316 testes**; no
retrato, com os ajustes de entrega para produção, são cerca de 320.

| Área | Testes (aprox.) | Foco |
|---|---|---|
| `db` | 76 | Cada função: caminho feliz, erro, caso limite; avanço e rebobinagem de pipeline; conectividade |
| `scheduler` | 38 | HTTP, autenticação, CORS, rotas da API |
| `agents` | 36 | Os 12 agentes (heartbeat de cada um) |
| `publisher` | 24 | Publicação por rede, imagem por webhook, publicação manual |
| `notifier` | 22 | Mensagens e degradação do Slack |
| `heartbeat` | 21 | Ciclo do agente, horário, flag `force` |
| `llm` | 20 | Retry, custo, modelos |
| `router` | 7 | Escolha de modelo e fallback |
| `apify` | 6 | Execução de ator, timeout |
| TLS do Postgres | 3 | Opções de SSL a partir do ambiente |
| Frontend | 69 | 11 componentes, 6 hooks, biblioteca de autenticação |

### Regras de mock

Nenhum teste chama serviço real: SDK da Anthropic, `pg`, Slack, Apify, APIs das redes sociais, webhooks de imagem e
do n8n e leitura de arquivos são simulados. Um módulo de helpers concentra os mocks.

## Gates

- **Pre-commit hook:** `npm test` roda antes de cada commit; teste quebrado bloqueia o commit.
- **CI de pull request:** testes de backend e frontend e build da imagem do BFF, sem credencial da AWS.
- **Pré-deploy:** auditoria de segurança em 7 camadas com score mínimo de 90%.

## Processo

- **Especificação de testes antes do código:** um documento de TDD de cerca de 1.900 linhas descreve, por função, os
  cenários esperados. Regra do projeto: toda funcionalidade nova entra com 3 testes (caminho feliz, erro e caso
  limite).
- **Contexto vivo para humanos e IA:** um `CLAUDE.md` com regras rígidas: não alterar fora do escopo, sempre
  atualizar documentação, toda chamada de LLM pelo roteador, rodar os testes antes de commitar e, se falhar, corrigir
  a causa em vez de pular.
- **Desenvolvimento assistido por IA:** partes do código saíram de sessões do Claude Code em branches próprias e
  entraram por pull request revisado e integrado pelo autor do projeto.
- **Documentação por público:** manual do usuário (operação do painel), blueprint dos agentes (papéis, SOULs, esquema),
  roteamento de modelos com justificativa por ação, guia de infraestrutura, documento de segurança e guia de deploy
  na AWS.

## Convenções

- JavaScript com ESM, sem TypeScript; arquivos em kebab-case, funções em camelCase, constantes em UPPER_SNAKE_CASE.
- Comentário obrigatório em toda função: o que faz, como funciona e como dar manutenção, em português.
- Cada agente: `SOUL.md` (identidade, personalidade, regras, especialidades, relações e marca), `PROGRESS.md` e
  `index.js`. O SOUL não muda sem aprovação.
- Toda transição de tarefa com comentário do agente responsável.
- Nenhuma chamada direta à API da Anthropic fora do roteador.

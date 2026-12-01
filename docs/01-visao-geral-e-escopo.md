# 01 — Visão geral e escopo

## Contexto

O time de marketing de uma edtech publica em várias redes ao mesmo tempo (Instagram, X, LinkedIn, TikTok, YouTube,
Facebook). Cada rede tem limite de caracteres, quantidade ideal de hashtags, formato de imagem e de vídeo próprios, e
tudo precisa seguir o guia de marca da empresa (tom de voz, linguagem e identidade visual).

O HQ Agents é um ecossistema de 12 agentes de IA que trabalha como uma equipe de marketing: um líder distribui o
trabalho, especialistas produzem texto, brief de imagem, roteiro de vídeo e otimização de busca, um crítico revisa, e
pessoas do time aprovam antes de qualquer coisa sair.

## Problema

- Adaptar uma mesma ideia para várias redes consome horas de redação repetitiva.
- Sem revisão estruturada, o conteúdo gerado por IA sai genérico ou fora do tom da marca.
- Ideias dependem de alguém lembrar das tendências do momento e das metas da campanha.
- Automatizar publicação sem portão humano é arriscado para a marca.

## Objetivos

1. Transformar uma tarefa ("post sobre abertura de inscrições") em um pacote pronto: textos por rede, brief de
   imagem, roteiro de vídeo curto e análise de SEO.
2. Garantir qualidade com revisão automática por um agente crítico (nota mínima) e com aprovação humana obrigatória.
3. Propor trabalho de forma autônoma a partir de metas de campanha e de tendências reais do Instagram e do TikTok.
4. Dar ao time um painel único para criar, acompanhar, revisar e aprovar.
5. Controlar o custo de IA por ação e por agente.

## Público

| Público | Uso |
|---|---|
| Social media e conteúdo | Cria tarefas, revisa e copia os textos por rede, aprova |
| Coordenação de marketing | Cadastra metas de campanha, acompanha o quadro e a atividade |
| Operador técnico | Dispara ciclos, acompanha saúde, custo e erros |

## Escopo

### Dentro

- 12 agentes com papéis distintos (detalhe em [10-agentes.md](10-agentes.md)).
- Fluxo de 7 estados com portões humanos.
- Pipelines de produção escolhidos pelo líder conforme o tipo de tarefa e as redes.
- Loop de revisão: o crítico reprova e os agentes refazem lendo o feedback, até 2 revisões.
- Painel Kanban com login, metas, atividade e revisão de documentos.
- Notificações no Slack com botões de aprovação.
- Publicação via API das redes quando há credencial; senão, conteúdo salvo para publicação manual.
- Implantação em Kubernetes na AWS, com banco PostgreSQL gerenciado e frontend estático em CDN.

### Fora

- Publicar sem aprovação humana.
- Gerar a imagem final dentro do sistema: o agente visual produz o brief; a geração é delegada a um serviço externo
  por webhook, quando configurado.
- Atendimento a alunos ou leads.
- Coleta de dados pessoais de usuários das redes.

## Requisitos

### Funcionais

- Criar tarefa com título, descrição, prioridade, meta, redes, formato de texto, quantidade de imagens e formato
  visual.
- Atribuição automática do agente inicial e do pipeline pelo líder.
- Um documento por rede, para facilitar copiar e colar.
- Avaliação do crítico em 5 critérios com nota de 1 a 10.
- Aprovação por documento individual ou da tarefa inteira.
- Agentes autônomos que propõem até 3 tarefas por execução.

### Não funcionais

- Heartbeat a cada 12 minutos, das 8h às 22h; agentes autônomos com dia e hora próprios.
- Um único agendador ativo para não duplicar ciclos nem gasto de API.
- Toda chamada de LLM pelo roteador, com custo registrado.
- Frontend sem acesso direto ao banco.
- Contêineres não root, com sistema de arquivos somente leitura e limites de recurso.
- Testes sem chamada real a APIs externas, rodando antes de cada commit.

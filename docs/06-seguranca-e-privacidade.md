# 06 — Segurança e privacidade

## Modelo de ameaça

Um sistema multiagente com LLM tem riscos além dos de uma aplicação web comum. O projeto trata explicitamente:

| Risco | Exemplo | Tratamento |
|---|---|---|
| Agente agindo fora do escopo | Agente navegando por URLs ou chamando APIs não previstas | Agentes só falam com o BFF (skill de API); auditoria verifica sandbox, ferramentas restritas e navegador desligado no OpenClaw |
| Publicação indevida em nome da marca | Conteúdo ruim indo para as redes | Dois portões humanos (liberar e aprovar), revisão do crítico, publicação manual quando não há credencial |
| Acesso cruzado entre projetos na nuvem | Agente lendo recurso de outro sistema na mesma conta | Credenciais próprias do projeto, segredos por caminho de projeto, auditoria de políticas IAM e security groups |
| Chave exposta | Segredo no código, na imagem ou no bundle do frontend | Segredos só por ambiente/Vault, `.dockerignore`, frontend sem credencial de banco |
| Fuga de contêiner | Processo do agente acessando o host | Não root, sistema de arquivos somente leitura, limites de recurso, sem socket do Docker montado |
| Gasto descontrolado | Disparos repetidos de ciclos caros | Rotas de disparo autenticadas, trava contra ciclo concorrente, agendador único, custo por chamada registrado |

## Autenticação e autorização

- Cadastro só com e-mail do domínio corporativo, regra repetida em constraint do banco.
- Conta nova nasce **não autorizada**; login devolve 403 até um administrador liberar.
- Senha com hash bcrypt (custo 10).
- JWT de 24 horas; `/auth/me` revalida no banco se o usuário continua autorizado.
- Todas as rotas `/api` e as rotas de disparo exigem JWT.
- Em produção, o processo **se recusa a iniciar** sem segredo de JWT com pelo menos 32 caracteres, com log fatal
  explicando onde corrigir.

## Rede e borda

- CORS por lista de origens vinda do ambiente; com credenciais, o cabeçalho devolve exatamente a origem da requisição
  quando ela está na lista, e nada quando não está (com log de aviso).
- Preflight com cabeçalhos ecoados e cache de 24 horas.
- Callback do Slack com verificação da assinatura HMAC antes de qualquer ação.
- Ingress com TLS emitido pelo cert-manager e limite de conexões por cliente.
- Gateway do OpenClaw previsto só como serviço interno do cluster, sem ingress.
- Banco sem endpoint público no desenho, acessível só a partir dos nós do cluster.

## Dados e segredos

- Frontend sem acesso ao banco: toda leitura e escrita passa pela API autenticada, e o frontend não carrega nenhuma
  credencial de banco.
- TLS no Postgres com validação de certificado e bundle de CAs da AWS dentro da imagem.
- Usuário de banco da aplicação com permissão só de leitura e escrita de dados, sem DDL (recomendação do checklist de
  deploy).
- Segredos em produção vêm do Vault pelo External Secrets Operator; nada de segredo no repositório nem no ConfigMap.
- Rotação documentada: segredo do JWT e senha do banco a cada 90 dias; chaves de API e tokens quando comprometidos ou
  quando expiram.

## Contêineres

- Usuário não root (uid 1001) em todas as imagens.
- `read_only: true` com `tmpfs` para os diretórios de escrita.
- Limites de memória e CPU em todos os serviços.
- `.dockerignore` contra vazamento de ambiente, `.git` e chaves.
- Dependências travadas por lockfile e instaladas com `npm ci`.

## Frontend

O entrypoint que injeta a configuração de runtime escapa barra invertida, aspas e sinais de menor e maior,
impedindo injeção de script por variável de ambiente.

## Ferramenta de auditoria pré-deploy

Construída dentro do projeto para validar segurança antes de subir um sistema multiagente na nuvem.

| Camada | O que verifica |
|---|---|
| 1. Segredos | Padrões de chaves e tokens no código, `.env` rastreado pelo git, permissões do arquivo de ambiente, `.gitignore` |
| 2. Configuração do OpenClaw | Modo e escopo do sandbox, rede do Docker no sandbox, bind e autenticação do gateway, ferramentas restritas, navegador, workspace somente leitura, contêiner privilegiado, socket do Docker |
| 3. Banco | Driver `pg` no backend, nenhum resquício do SDK do Supabase, nenhuma credencial no frontend, senha só por ambiente, TLS controlado por ambiente e documentado |
| 4. Docker | Usuário não root, `.dockerignore`, versões fixadas, limites, filesystem somente leitura, capacidades e volumes perigosos |
| 5. AWS | Políticas IAM com curinga, security groups abertos, metadata service, bucket público, segredo em IaC |
| 6. Rede | CORS curinga, endpoints de debug, TLS, rate limit, origem de WebSocket, URLs externas inesperadas |
| 7. Cadeia de suprimentos | `npm audit`, lockfile, scripts de pós-instalação suspeitos, versão do OpenClaw com CVE, skills suspeitas |

- Cerca de 100 códigos de achado, com severidade (crítico, alto, médio, baixo, informativo).
- Modos: somente leitura (padrão), auto-fix com backup antes de cada alteração, verboso e só relatório JSON.
- O auto-fix corrige só o que é seguro (por exemplo, `.gitignore`, `.dockerignore`, usuário não root, sandbox do
  OpenClaw); não move segredo, não atualiza dependência, não mexe em IAM nem no banco.
- Score: 90% ou mais libera o deploy; abaixo de 50% bloqueia; achado crítico encerra com código de saída 2, pronto
  para CI.
- O projeto atingiu 100% antes da entrega para produção.

## Endurecimento contínuo

O documento de segurança do repositório mantém uma lista viva de endurecimentos, cada um com gravidade e correção
sugerida. Na entrega para produção entraram o lockfile com `npm ci`, a recusa de iniciar sem segredo de JWT e os logs
estruturados em JSON, somados aos segredos no Vault e ao TLS do banco aplicados pelo time de infraestrutura.

## Privacidade (LGPD)

- Nenhum dado de aluno, lead ou seguidor é armazenado.
- Tendências entram como resumo de posts públicos de hashtags, usado só para sugerir pautas.
- Dado pessoal armazenado: cadastro dos operadores (nome, e-mail corporativo, hash de senha).

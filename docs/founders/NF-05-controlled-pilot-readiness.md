# NF-05 — Controlled Pilot Readiness

**DEPLOY_READY_EXTERNAL_ACTION_REQUIRED**. Código/configuração/procedimentos preparados localmente; não existe evidência de ambiente compartilhado candidato acessível. Não é CONTROLLED_PILOT_READY.

## Baselines e inspeção

Plataforma MVP `4720faf652c75f3066cce2815ad4b978176694ba`; documentação `4cbf4ecc6fded0f4ce27298d8d6f1f555b9d010a`. Ambos partiram de working trees limpas; branches NF-05 `codex/founders-controlled-pilot`, preservando `codex/founders-mvp`. Checkout original da Plataforma permanece preservado.

Evidência: `docs/operations/deployment-guide.md` da Plataforma declara expressamente que nenhum ambiente remoto foi provisionado. `infrastructure.md` descreve topologia/backup desejados, não serviços ativos. Há Dockerfile provider-neutral, compose exclusivamente development, CI e runtime E1. Não foram encontrados destino/credenciais de deploy nas configurações inspecionadas ou variáveis pertinentes da sessão; git remote da Plataforma não está configurado. Não houve acesso a um host candidato. Foi solicitado ao proprietário identificar projeto/host/URL e canal seguro de acesso; nenhuma senha foi solicitada em conversa.

| Componente | Classificação | Evidência / pendência |
|---|---|---|
| Backend E1 | AVAILABLE local | Build Node/NestJS/Fastify; container recipe existente |
| PostgreSQL compartilhado candidato | BLOCKING | Nenhum endpoint/ambiente identificado; cluster loopback é sintético |
| Config/environment | CONFIGURABLE | .env.example e variáveis existentes; identificação real pendente |
| Secrets mechanism candidato | MISSING | Documentado, sem integração remota demonstrada |
| Proxy/TLS | BLOCKING | Nenhuma URL HTTPS/ingress validado; trust corrigido para allowlist |
| Deployment mechanism | CONFIGURABLE | Dockerfile e CI preparados; Docker CLI/host/registry remoto indisponíveis nesta sessão |
| Logs | AVAILABLE local / CONFIGURABLE remoto | Logs estruturados; destino/retenção/acesso remotos não demonstrados |
| Backup | BLOCKING | Sem backup candidato; pg_dump/psql não disponíveis no PATH/local bundle inspecionado |
| Restore | BLOCKING | Sem destino isolado candidato; pg_restore indisponível localmente |

Não se criou cloud provider, microservice, Kubernetes ou banco de piloto. Nenhum banco sintético foi promovido a real. Contagem real no candidato: **não verificável sem acesso**, nunca inferida como zero. Nenhum Founder real criado por esta execução.

## Correções e controles preparados

1. Proxy: removido trustProxy=true. `TRUSTED_PROXY_CIDRS` aceita IP/CIDR explícito, default false; rejeita wildcard/true e prefixo /0. Testes Fastify demonstram que origem não confiável não controla request.ip via X-Forwarded-For. HTTPS/TLS ainda depende do ingress real.
2. Contexto Docker: exclui .env.*, tmp, chaves/dumps para evitar envio acidental de segredos ao builder; helpers de preflight/reconcile incluídos explicitamente na imagem.
3. Outbox: falha de delivery agora gera log `founders.outbox.delivery.failed` com event_id; sem payload/segredo. Regressão validada.
4. Role: `ops/founders-runtime-role.sql` cria capability NOLOGIN, sem owner/superuser/DDL/TRUNCATE; grants por tabela para módulos realmente implementados. Audit SELECT/INSERT, sem UPDATE/DELETE. Nenhum privilégio de outros workloads é revogado automaticamente. Conceder a login runtime distinto pelo mecanismo seguro existente; preflight detecta privilégios herdados indevidos.
5. `scripts/founder-pilot-preflight.mjs`: read-only snapshot; valida roles acessíveis/session user, ownership, privilégios, history/checksums, geração, flags false e zero histórico/holds para candidato. Exige PILOT_ENVIRONMENT_ID e rejeita nf04_test/demo como candidato. Modo explícito NF05_LOCAL_REHEARSAL=true rotula LOCAL_REHEARSAL_NOT_CANDIDATE e não certifica geração real vazia.
6. `scripts/founder-pilot-http-check.mjs`: HTTPS verificado, sem redirect/insegurança TLS, GET health/ready/admin, 401/403 e capacidade íntegra/zero/flags false com sessões próprias do candidato. Tokens exclusivamente no ambiente seguro.
7. `scripts/founder-backup-restore.ps1`: libpq services/pass files privados, archive custom + SHA256/manifest, sem overwrite. Restore exige serviço explicitamente confirmado, database distinto da origem e vazio; não usa --clean. Sintaxe validada; execução real ainda pendente de cliente PostgreSQL/destino. Arquivos backup e manifests ficam fora do Git.
8. CI existente preparado para rodar integridade em nf04_test isolado, porta 55441, com runtime não proprietário; nenhuma execução remota de CI foi alegada sem push.

## Evidência local NF-05

33 PASS / 0 FAIL / 0 SKIP no Vitest: 18 PostgreSQL Founder, 2 contratos, 3 proxy, 10 anteriores. T1–T14 PASS, incluindo auditoria/rollback e última posição. Login de runtime real no PostgreSQL sintético: nf05_test_runtime, não owner/superuser; password efêmera gerada apenas em memória para compatibilidade com SCRAM/CI. Setup/reset usa admin somente em nf04_test guardado por host/porta/nome fixos; core é exercitado pelo login restrito.

A primeira execução encontrou uma expectativa antiga de erro: o teste esperava trigger ao DELETE histórico, mas a role nova nega antes com permission denied. Expectativa corrigida para a negação de privilégio; proteção não foi relaxada. Suite final PASS.

Build, lint, typecheck, security scan e architecture validation PASS. Reconciliação local: 100 memberships sintéticas ↔ 100 números únicos, broken_links=0, holds=0, 100 outbox PENDING/0 DEAD, flags false após suíte. São fixtures de nf04_test, não vagas reais. Dry run local T1/T3/T4: application → eligibility → HOLD → 001 → audit → replay PASS; **dry run no candidato compartilhado BLOCKED**. Os 10 checks HTTP NF-04 são históricos, não foram somados ao NF-05.

## Sequência de deploy externo preparada

Pré-condição: proprietário identifica ambiente compartilhado da Plataforma, URL HTTPS, mecanismo de entrega, acesso seguro e responsável operacional. Não criar um provedor novo por inferência. Não usar compose development como piloto.

1. Transferir/revisar commit NF-05 no host/runner existente sem push não autorizado. Build pelo Dockerfile existente (`docker build -t <registry-plataforma>/nexact-platform:<commit> .`), usando registry já autorizado. A imagem não foi construída localmente por ausência de Docker; build remoto é parte da ação externa.
2. Injetar secrets pelo mecanismo do ambiente, separando DATABASE_URL migration/admin de runtime. Configurar APP_ENV/DATABASE_ENVIRONMENT coerentes, chaves/issuer/sessões reais e TRUSTED_PROXY_CIDRS do ingress. Não usar .env.founder-demo, IDs/tokens sintéticos ou login de teste.
3. Antes de migrations: inventariar history/checksum atual, obter backup identificável e alvo seguro de restore. Executar migration job único `node dist/database/migrate.js` com credencial migration, não no startup runtime. Schema alvo continua 0005; nenhuma migration existente foi alterada neste marco.
4. Aplicar `psql -X -v ON_ERROR_STOP=1 -f ops/founders-runtime-role.sql` via serviço privado admin. Conceder capability a login runtime separado; negar ownership/superuser/CREATE/DDL/TRUNCATE efetivos. Não compartilhar credencial migration com API.
5. Com runtime DATABASE_URL e PILOT_ENVIRONMENT_ID reais, executar `pnpm founders:preflight` e `pnpm founders:reconcile`. Confirmar generation FOUNDING_100, capacity100, numbers/memberships/active_holds0, flags false. Se qualquer dado inesperado existir, parar; nunca truncar a geração candidata para obter zero.
6. No ambiente candidato, executar T1–T14 em fixture/database disposable separado da geração real, com a mesma versão PostgreSQL/política de runtime. O runner atual permite somente loopback:55441/nf04_test: usar job isolado nesse ambiente ou tunnel restrito exclusivamente à fixture identificada; nunca redirecionar esse nome ao banco real. CI preparado repete criação/migration/testes nesse alvo sintético. Reconciliar banco candidato novamente, ainda zero.
7. Demonstrar backup/restore real em alvo novo isolado, registrar evidência; ver próxima seção. Restaurar dados reais exige controle de acesso equivalente e descarte conforme política, nunca dump no Git.
8. Promover artefato ao runtime compartilhado por mecanismo existente; TLS termina no ingress validado, backend não exposto por HTTP público. Aplicar globals/grants com least privilege; flags continuam false.
9. Obter sessões de teste reais do candidato pelo Auth existente (não token demo), fornecer PILOT_REVIEW_TOKEN/PILOT_UNPRIVILEGED_TOKEN pelo canal seguro e rodar `node scripts/founder-pilot-http-check.mjs`. Verificar também forwarded headers/limites, logs, UI admin e second review no isolamento de teste. Não inserir PF real.
10. Preencher checklist com evidências reais; manter ambos os flags false e aguardar autorização humana do primeiro lote/001.

## Backup / restore operacional

Executar com ferramentas PostgreSQL compatíveis no host operacional e libpq services privados. Diretório de archives protegido e fora do repositório; nomes abaixo são placeholders a substituir pelo operador:

```powershell
./scripts/founder-backup-restore.ps1 -Mode Backup -Service <candidate_backup_service> -Archive <private_path>/nf05.dump
./scripts/founder-backup-restore.ps1 -Mode Restore -Service <isolated_restore_service> -ConfirmRestoreService <isolated_restore_service> -Archive <private_path>/nf05.dump
```

Antes de restore, preparar database vazio com nome distinto e credencial restrita ao alvo. Helper não cria database, não sobrescreve candidato e não remove schema saudável. Após restore, reaplicar grants; executar preflight de checksums e reconcile com credencial apropriada. Em restauração de fixture com histórico, usar modo local-rehearsal explicitamente rotulado; ele nunca serve para validar zero da geração real. Testar preservação de CLOSED/RETIRED/idempotência e comparar conjunto de IDs/números reconhecidos antes/depois, não somente contagem. Registrar source/target, UTC, checksum/archive, migration state, identidade do operador, integridade e resultado do restore.

**Evidência nesta execução:** source/target candidato indisponíveis; backup e restore rehearsal **BLOCKED**, sem timestamp/resultado fictício. O helper foi validado sintaticamente, não funcionalmente contra um candidato inexistente.

## STOP ADMISSIONS → RECOVER → RECONCILE → RESUME

Kill switch normal: Owner autenticado POST /v1/admin/founders/configuration, Idempotency-Key nova, body {applications_enabled:false,admissions_enabled:false}. Não apaga membership/number; HOLD mantém relógio original. Se DB indisponível, bloquear tráfego de escrita no ingress e pausar runtime/worker autorizado; não confirmar admissão sem commit verificável.

Snapshot antigo não autoriza reutilizar números reconhecidos externamente. Antes de recovery: isolar todos os writers/outbox; recuperar WAL/PITR/backup até cobrir commits reconhecidos; reconciliar números/memberships/links/HOLD/application/audit/idempotency/outbox e consumidores downstream, sem estes sobrescreverem autoridade. Se não for possível demonstrar ausência de perda, manter pausa e investigar. Resume exige validação e autorização humana explícita; scripts não habilitam flags automaticamente.

## Legal / identidade / comercial

**LEGAL_GATE_BLOCKS_REAL_PERSON**: documentação disponível não demonstra material mínimo aprovado para finalidade/dados mínimos/informação ao participante/aceite aplicável/referência a política/termos/canal de direitos-contato. Não se escreveu parecer/Termos. Responsável deve indicar material aprovado e referências antes de inserir PF.

Allowlist PF continua permitida como adapter temporário, mediante verificação e evidência operacional, person_id opaco, nunca igualdade de email. Reviewer, Operator e Sensitive Reviewer distintos conforme grants; Founder001 recebe two-person operational check antes do commit. Quantidade do very small controlled batch fica humana.

FD35 não ativado. REAL COST MARGIN VALIDATION REQUIRED BEFORE PAID OFFER; PRO 3D readiness separado. Public Applications/Interest List não existem habilitadas. Nenhum deles é autorização de lançamento.

## Pre-pilot checklist do candidato compartilhado

| Item | Status | Evidência / condição |
|---|---|---|
| Database | BLOCKED | Destino não identificado |
| Migrations | BLOCKED | History/checksum remoto não lido; local PASS |
| Runtime role | BLOCKED | SQL/testes locais PASS; aplicação remota pendente |
| TLS | BLOCKED | URL/ingress ausentes |
| Auth | BLOCKED | Sessões reais do candidato não disponíveis |
| RBAC | BLOCKED | Login/grants remotos pendentes; proteção local PASS |
| Identity | BLOCKED | PF/canonical link e evidência do piloto não fornecidos |
| Backup | BLOCKED | Nenhum backup candidato executado |
| Restore | BLOCKED | Nenhum restore candidato executado |
| Reconciliation | BLOCKED | Local PASS não é evidência remota |
| Audit | BLOCKED | Transação/rollback local PASS; candidato pendente |
| Observability | BLOCKED | Logs locais disponíveis; acesso remoto pendente |
| Integrity Tests | BLOCKED | T1–T14 local PASS, não no candidato |
| Kill Switch | BLOCKED | Implementado/testado localmente; remoto pendente |
| Legal Minimum | BLOCKED | Material aprovado ausente |
| Commercial Disabled | PASS | Nenhum motor/oferta FD35 ativado pelo código/execução |
| Public Applications Disabled | PASS | Sem formulário público/Interest List habilitados |

Não há FAIL técnico conhecido após correções; BLOCKED identifica evidência externa ausente. Flags OFF locais não são afirmação de estado de um candidato não acessado.

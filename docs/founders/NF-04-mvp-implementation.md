# NF-04 — MVP Implementation

## Estado e localização

**MVP_OPERATIONAL_READY_FOR_CONTROLLED_PILOT_GATE**. MVP interno implementado, testado com dados sintéticos; não é autorização de deploy ou admissão real. [Homologação NF-03H](NF-03H-architecture-homologation.md) · [Relatório](NF-04-mvp-report.md).

Código no repositório **Plataforma NEXACT**, branch `codex/founders-mvp`, baseado em `4945aa2fe2e1e8b200856bea48ba2886d5b9bc76`. Worktree local: `C:/Users/giova/OneDrive/Documentos/ChatGPT/NEXACT Founders/.worktrees/platform`. O checkout original `C:/Users/giova/OneDrive/Documentos/Plataforma Nexact` foi preservado. Documentação nesta branch homônima parte de NF-03 `10c617bbd7bf10355efb77bb17c7731ea048fd08`.

## Arquitetura implementada

Stack E1 existente: TypeScript, NestJS/Fastify, pg/PostgreSQL, REST/OpenAPI, runner de migrations com checksum, Auth/session/AccessTokenGuard, audit_logs, Helmet, rate limiting. Sem novas dependências. Módulo `src/founders`, registrado no AppModule; frontend mínimo servido pelo mesmo backend.

A inspeção real mostrou AuditService sem port transacional adequado ao Admission Commit. Foi adicionado `recordInTransaction(PoolClient,event)` e mantida a API anterior. Outbox Founder é uma tabela local e dispatcher injetável no processo/worker compartilhado; nenhum transporte de email foi ativado. Não foi fingida a existência de worker cloud em produção.

## Persistência e transação

Migration `db/migrations/0005_founder_mvp.sql`, após 0001–0004; schema esperado atualizado para 0005. Cria generation, applications, capacity_holds, memberships, numbers, identity_links, idempotency_records, pending_actions e outbox. Apenas generation `FOUNDING_100` é seedada: capacidade 100, ordinal 0, flags false; nenhuma membership.

Uniqueness por geração/pessoa e geração/ordinal; ordinais 1–100; FKs compostas para pessoa/geração; vínculo circular membership/number com FK diferida; triggers terminais e de integridade no commit. Writer de core bloqueia a linha de generation. `RETIRED` continua contabilizado; nem CLOSED nem RETIRED podem ser revertidos. MVP especializa Founding 100 na migration: futuras gerações exigem migration/política explícita, não alteração casual de configuração.

Admission Commit: autorização e resolução de identidade → transaction → generation FOR UPDATE → idempotency lookup/fingerprint → revalidação eligibility/HOLD/pessoa/capacidade → ordinal protegido → number + membership ACTIVE + identity link + Founder Since → HOLD CONSUMED + application ADMITTED → audit crítico + outbox + resultado idempotente → commit. Nenhum cliente define ordinal; DTO estrito rejeita campos adicionais com 422. Alocador é validado contra contagem e maior ordinal sob lock; falha antes de commit reverte tudo, sem consumir posição.

Idempotência tem scope generation/operation/actor/key. Mesma intenção retorna resultado persistido; payload diferente gera 409. Autorização permanece necessária no replay. Falha da resposta após commit permite replay; indisponibilidade da autoridade de identidade pode impedir temporariamente o retry de admissão, que continua seguro após recuperação. Registros bem-sucedidos não têm expiração automática. Operações inválidas não produzem resultado de sucesso persistido.

## Identity e acessos

`PersonIdentityPort` isola domínio do adapter `PlatformPersonAdapter`. Adapter temporário consulta usuário ativo da Plataforma e exige UUID em `FOUNDERS_VERIFIED_PERSON_IDS`; lista vazia nega. Retorna personId/subjectId/referência da política de verificação controlada; não compara emails e não copia credenciais. Não equivale a verificação automática de PF: operador deve garantir uma PF por subject autorizado e manter evidência externa auditável antes do piloto. Ainda não há convergência final NEXACT ID; relinking automatizado foi deliberadamente bloqueado no MVP, preservando número/pessoa até procedimento próprio homologado.

Autenticação usa sessões/JWT existentes. Grants seguem configuração server-side existente, com listas distintas e vazias por padrão:

| Variável | Permissão |
|---|---|
| FOUNDERS_REVIEWER_IDS | Listar, capacidade, criar/revisar candidatura |
| FOUNDERS_ADMISSION_IDS | HOLD, extensão/liberação, admission, solicitar lifecycle |
| FOUNDERS_SENSITIVE_IDS | Aprovar ação sensível de outro ator |
| FOUNDERS_OWNER_IDS | Alterar flags |
| FOUNDERS_VERIFIED_PERSON_IDS | Subjects com verificação PF controlada; não concede admin |

Mesmo Owner não recebe todas as permissões implicitamente. PendingAction guarda motivo, requester e versão alvo; outro ator autorizado aprova; backend revalida permissão do requester e estado/versão antes de executar e auditar. Sem bypass de invariantes.

## Fluxo operacional

Candidatura criada pelo admin → revisão ELIGIBLE/NOT_ELIGIBLE/REVIEW_REQUIRED, policy_version, declaração de requisitos e motivo → ready_for_admission_at somente com requisitos satisfeitos → FIFO por timestamp e UUID estável → HOLD → admission. Revisão invalidante cancela HOLDs e readiness atomicamente; histórico de revisão permanece no audit. Checklist mínimo é declaração versionada de requisitos, não formulário detalhado de cada evidência.

HOLD: 48h; uma extensão administrativa positiva até 24h, antes de expirar, nunca além de 72h desde criação. Expiração usa clock do DB, independente de scheduler. Estado persistido pode continuar ACTIVE até materialização; consultas expõem logical_state EXPIRED e capacidade ignora vencidos. Nova alocação materializa vencidos com audit. Não existe ordinal no HOLD. Flags false pausam novos comandos aplicáveis sem invalidar silenciosamente HOLD; relógio continua e extensão não excede regra. Após expirar, novo HOLD passa pelo fluxo/FIFO, sem reutilizar HOLD antigo.

Membership ACTIVE → SUSPENDED → ACTIVE; ACTIVE/SUSPENDED → CLOSED. Fechamento aposenta o número na mesma transação; CLOSED é terminal. Cancelamento de produto não possui ligação que feche membership. Não há payment/entitlement no commit.

## API e interface

Contrato em `specs/openapi.yaml`. Base `/v1`; comandos POST exigem `Idempotency-Key`, JSON estrito, token e grants. Resultados 201 (inclui replay), 401/403 auth, 404 referência ausente, 409 conflito, 422 validação, 503 dependência/verificação indisponível.

| Boundary | Rotas |
|---|---|
| Admin leitura | GET /admin/founders e /admin/founders/capacity |
| Admin comandos | POST /admin/founders/applications, /reviews, /holds, /extensions, /releases, /admissions |
| Governança | POST /admin/founders/transitions, /approvals/{id}, /configuration |
| Próprio usuário | GET /founders/me; POST /founders/admissions com checagem de titularidade |
| Shell admin | GET /founders/admin e /founders/admin.js; shell sem dados, APIs protegidas |

Interface mínima permite selecionar comando, editar JSON, manter chave no retry, consultar candidaturas/fila/HOLDs/memberships/capacidade/audit e aprovar com segundo ator. Token permanece apenas na memória do campo, sem localStorage; botão limpar apaga dados exibidos. UI deliberadamente técnica; não é portal público. Listagens limitadas (200 candidaturas/HOLDs/audits, 100 ações); paginação ampliada fica para crescimento.

**PUBLIC_APPLICATION_PENDING_LEGAL_GATE**. Não há formulário público ou Interest List. Flags applications/admissions não ativam publicação nem produto comercial. Convites dedicados e notificações não são necessários ao fluxo controlado mínimo e ficam no backlog.

## Audit, outbox, observabilidade e reconciliação

Audit crítico usa o mesmo client/transação e gera UUID/correlation ID; proíbe UPDATE/DELETE de eventos founders.* por trigger. Falha de persistência de audit/outbox reverte commit. Email/downstream não são executados no commit. Dispatcher usa lease com token, SKIP LOCKED, retry/backoff e DEAD após limite; consumidor futuro precisa deduplicar event_id e respeitar aggregate_version. Não está agendado nem envia mensagens neste MVP.

Logs estruturados registram admission success/failure, conflitos e códigos HOLD_EXPIRED/INVALID_STATE_TRANSITION, replay e audit failure sem payloads pessoais. HTTP logs/limites/Helmet herdados. Contagem interna compara allocator e histórico. `node scripts/founder-reconcile.mjs` faz snapshot REPEATABLE READ READ ONLY de memberships/numbers/links/HOLDs/audit, retorna PASS/FAIL e número de outbox DEAD; não repara nem expõe PII. Downstream comercial/certificado inexistente não é declarado reconciliado.

## Durabilidade e recuperação antes do piloto

Usar banco compartilhado da Plataforma com role runtime sem DDL/TRUNCATE e role migration separada; restringir UPDATE/DELETE de audit e acesso direto. Superuser/migration owner pode remover proteções: não usar credencial de teste em produção. O DB local usa trust restrito a loopback e existe somente para testes.

Antes de admitir PF real: backup protegido e restauração ensaiada em destino isolado; confirmar alcance de WAL/PITR disponível, RPO/RTO operacional e responsável, integridade do audit/idempotency/outbox e isolamento de instâncias escritoras. Não se homologaram RPO/RTO arbitrários. Em restore: pausar writers/outbox, restabelecer histórico autoritativo completo, executar reconcile e testes, comparar eventos entregues downstream e somente então reabrir. Se perda de commits não puder ser descartada, manter admissions desativadas; nunca calcular novo ordinal sobre snapshot incompleto. Downstream não sobrescreve Founder Number. Reversão de código deve ser compatível com schema; migration destrutiva para voltar 0004 não é rollback aceitável de histórico.

Security gate requer revisar TLS/proxy confiável (runtime herdado usa trustProxy), grants, sessão, limites no gateway, logs/PII e processo de second review. Backup/restore de produção e security review completo não foram executados nesta entrega.

## Executar localmente

No worktree Plataforma, com dependências da stack instaladas:

```powershell
pnpm install --frozen-lockfile
pnpm build
# Configurar DATABASE_URL e variáveis Auth conforme .env.example, em arquivo privado.
pnpm db:migrate
pnpm start:prod
```

A migration deixa aplicações/admissões false. Não usar dados reais sem gates e autorização. Nesta máquina foi criado cluster PostgreSQL isolado em `.local/postgres` do repositório Founders, porta 55441/127.0.0.1, sem alterar bancos existentes. Testes só aceitam database `nf04_test` nessa porta e limpam seu estado sintético de Founder:

```powershell
$env:FOUNDERS_TEST_DATABASE_URL='postgresql://founder_test@127.0.0.1:55441/nf04_test'
$env:DATABASE_URL=$env:FOUNDERS_TEST_DATABASE_URL
pnpm founders:test-db
pnpm db:migrate
pnpm test
node scripts/founder-reconcile.mjs
```

Demo separada (exige PostgreSQL local já iniciado):

```powershell
pnpm build
pnpm founders:demo
node --env-file=.env.founder-demo dist/main.js
```

Abrir `http://127.0.0.1:3044/v1/founders/admin`. Setup gera usuários sintéticos, sessões/chaves efêmeras em arquivos ignorados `.env.founder-demo` e `tmp/founder-demo.json`; não cria membership. Obter token sintético owner nesse arquivo local, sem compartilhá-lo; sessão/token tem expiração da Plataforma. Regenerar setup exige reiniciar servidor com as novas chaves. `pnpm founders:http-smoke` é teste de primeira admissão em demo nova: cria somente o candidato sintético pré-definido, verifica 001/lifecycle e pausa flags; não limpa dados nem deve ser usado em piloto real. Demo desta execução já contém essa membership sintética.

## Admitir 001 em ambiente novo autorizado

1. Gates aprovados; banco novo com generation seed e zero histórico. Configurar sujeitos PF verificados e grants review/admission/owner + segundo reviewer distinto.
2. Autenticar admin da Plataforma, abrir shell; configuration: applications_enabled=true, admissions_enabled=true.
3. applications: subject_id verificado; guardar application_id.
4. reviews: application_id, outcome ELIGIBLE, policy_version aplicável, requirements_satisfied=true, reason, expected_version atual.
5. holds: `{}` aloca primeiro candidato pronto; conferir pessoa/application_id e guardar hold_id. Não existe número ainda.
6. admissions: application_id e hold_id, nova Idempotency-Key. Resposta contém membership_id, Founder Since e `NEXACT FOUNDER · 001/100` se for primeiro commit efetivo.
7. Reenviar mesma chave/dados; mesmo resultado. Consultar membership/capacidade/audit e executar reconcile. Para suspender/restaurar/fechar, solicitar transition e aprovar com outro ator.

Esses passos descrevem teste/piloto autorizado, não autorizam um Founder real nesta entrega. Gate Legal permanece; Universal FD35 condicional e Real Cost Margin Validation antes de oferta não são implementados no Membership.

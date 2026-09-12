# NEXACT Founders — NF-03H/NF-04 MVP Report

## Status

**MVP_OPERATIONAL_READY_FOR_CONTROLLED_PILOT_GATE**. Core + interface mínima operacional no ambiente local sintético. Não equivale a piloto aprovado, deploy ou production ready.

## Architecture Decisions

NF03-OD-01 **APPROVED — PLATFORM NEXACT WITH CONTROLLED CONVERGENCE**; NF03-OD-02 **APPROVED — SHARED PLATFORM INFRASTRUCTURE WITH REINFORCED DURABILITY**. NF-03: **READY_FOR_IMPLEMENTATION**, 2/2 homologadas, 0 pendentes. [Registro humano](NF-03H-architecture-homologation.md). NF-00/01/02 preservados.

## Stack

Plataforma E1 real: TypeScript, NestJS/Fastify, pg/PostgreSQL, migrations checksumadas, REST/OpenAPI, Auth/session e audit existentes. Nenhum framework novo, microservice ou provedor de pagamento.

## Database / Migrations

0005_founder_mvp.sql aplicada com sucesso sobre 0001–0004 em dois bancos locais isolados. Generation com capacidade 100 e flags false; seed não cria membro. Constraints/triggers/locks reais; numeração e membership ligadas por FKs diferidas. Nada foi aplicado em banco de produção.

## Identity

Person Identity Contract e adapter temporário controlado da Plataforma. Sujeito ativo + allowlist explícita de PF previamente verificada. Email nunca serve como chave histórica. Convergência completa de pessoa e recuperação de identity link ainda exigem integração futura controlada.

## Applications

Admin cria/lista candidatura; pessoa única por geração. Candidatura pública não aberta.

## Eligibility

ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED, policy_version, declaração dos requisitos, motivo auditável e expected_version. Invalidar eligibility remove readiness e cancela HOLD na transação.

## FIFO

ready_for_admission_at somente após requisitos; desempate por UUID estável. Interest List não participa. Alocação seleciona primeiro candidato pronto sem HOLD ativo.

## HOLD

48h; uma extensão administrativa até +24h; máximo absoluto 72h. ACTIVE/EXPIRED/CONSUMED/RELEASED/CANCELLED. Expiração lógica independente de scheduler; reserva capacidade, nunca ordinal. Pausa não estende o prazo.

## Admission Commit

Transação única com generation row lock, revalidação, idempotência, allocator, number, membership, link, Founder Since, consumo do HOLD, application admitted, audit crítico e outbox. Replay não duplica. Auditoria indisponível causa rollback.

## Founder Number

001/100–100/100; backend autoritativo, não transferível, não reutilizável. RETIRED terminal conta no histórico. Cliente enviando ordinal recebe 422.

## Membership

ACTIVE/SUSPENDED/CLOSED; suspensão/restauração/fechamento com segundo revisor. CLOSED terminal. Cancelamento de produto não fecha Founder Membership.

## Audit / Outbox

Port transacional adicionado ao audit existente. Eventos Founder protegidos contra alteração/exclusão. Outbox persistido no commit; transporte externo não é chamado. Dispatcher com lease/retry disponível, sem provider/scheduler ativado. Audit e outbox cloud em produção não foram presumidos existentes.

## Admin

Interface mínima em `/v1/founders/admin`, autenticando chamadas às APIs existentes da Plataforma. Comandos JSON, lista/capacidade/audit, chaves de retry e aprovação por segundo ator. Navegador carregou shell e painel autenticado com uma membership sintética, available=99 e integrity=true. Nenhum erro de runtime observado no navegador.

## Public Application

**PUBLIC_APPLICATION_PENDING_LEGAL_GATE**. Admin controlado operacional; nenhum formulário/Interest List publicado.

## Security

JWT/sessões existentes, grants separados, second review, validação estrita, SQL parametrizado, Helmet, rate limit herdado, grants vazios por padrão e segredos fora do Git. Sem bypass administrativo de invariantes. Security review de produção deve verificar role DB não proprietária, proxy/TLS, grants e proteção dos dados.

## Observability

Logs de sucesso/falha/replay/conflito/expiração/transição inválida/audit failure. Capacidade interna exata; script de reconciliação somente leitura cobre número, membership, identity link, HOLD/application, audit e outbox DEAD.

## Tests

**39 PASS / 0 FAIL / 0 SKIP** em verificações automatizadas executadas: 29 testes Vitest (17 PostgreSQL Founder, 2 de contrato, 10 preexistentes) + 10 checks HTTP E2E. Não contar browser/build/lint como testes adicionais desse total.

| Critério | Resultado / evidência |
|---|---|
| T1 primeiro 001 | PASS — PostgreSQL e HTTP |
| T2 segundo 002 | PASS — PostgreSQL |
| T3 retry duplicado | PASS — PostgreSQL e HTTP, mesmo resultado |
| T4 resposta perdida/retry | PASS — resultado após commit descartado e repetido; sem segundo membro |
| T5 última posição | PASS — dois pedidos de HOLD, um vence; duas admissões concorrentes da última posição, uma efetiva |
| T6 HOLD vencido | PASS — rejeição sem consumir número |
| T7 segunda extensão | PASS — rejeição |
| T8 reutilizar RETIRED | PASS — DB impede |
| T9 reativar CLOSED | PASS — rejeição |
| T10 mesma pessoa | PASS — rejeição |
| T11 capacidade não negativa | PASS — 100 committed, 0 available, unicidade preservada |
| T12 101º | PASS — alocação bloqueada após fechamento; ordinal 101 rejeitado no DB |
| T13 falha audit | PASS — injeção de falha no port crítico reverte admission; HOLD preservado |
| T14 ordinal cliente | PASS — contrato e HTTP 422 antes do admission |

Adicionais: fingerprint conflict, titularidade, falha/retry outbox, identity indisponível, pausa, idempotency key obrigatória, 401/403, suspensão/restauração por segundo ator e audit visível.

Também PASS: lint, typecheck, build, validação arquitetural e varredura de segredos do repositório; YAML OpenAPI parseado, operation IDs únicos e referências locais resolvidas. Reconciliação PASS em nf04_test (100 memberships/ordinais, nenhum vínculo quebrado) e nf04_demo (1/1). As migrations rodaram pelo runner real; nenhuma alegação de failover/restore de produção testado.

## Membership Integrity Gate

**PASS no ambiente local sintético**, com T1–T14 executados. O gate técnico não substitui evidência de backup/restore, segurança e autorização operacional do ambiente de piloto.

## Known Limitations

- Adapter PF depende de verificação operacional explícita; não faz deduplicação civil automática nem convergência final NEXACT ID.
- Admin é console mínimo, com listagens limitadas e token temporário; não há SSO visual refinado/paginação ampla.
- Sem integração automática de identity-link recovery, convites dedicados ou downstream comercial/certificado.
- Outbox dispatcher não está agendado/conectado a provider. Expiração de HOLD continua correta sem scheduler.
- Backup/PITR/restore de produção, non-owner runtime grants e security review completo não foram provisionados/testados nesta máquina.

## Remaining Before Controlled Pilot

1. Autorização expressa de piloto/deploy e Legal Gate aplicável à coleta/participação.
2. Ambiente compartilhado seguro, grants e PF verificadas, segundo reviewer distinto; credenciais reais fora do Git.
3. Role runtime restrita, TLS/proxy e controles de abuso revisados; security review.
4. Backup/restore ensaiado, reconciliação e reexecução do Integrity Gate no ambiente candidato, com observabilidade disponível.

Real Cost Margin Validation permanece exigido antes de oferta; PRO 3D mantém readiness próprio. Nenhum deles foi convertido em autorização comercial por este MVP.

## Backlog

Pagamentos/checkout/FD35, badge/certificado finais, community, perfil público opt-in, marketing, analytics avançado, convites/notifications completos e acabamento/paginação admin. Sem microservices ou infraestrutura dedicada.

## Git

- Branch documental: `codex/founders-mvp`, base `10c617bbd7bf10355efb77bb17c7731ea048fd08`.
- Branch Plataforma: `codex/founders-mvp`, base `4945aa2fe2e1e8b200856bea48ba2886d5b9bc76`.
- Commit implementação: `4720faf652c75f3066cce2815ad4b978176694ba`.
- Commit documental: o commit que contém este relatório (`git log -1` no repositório Founders); hash informado na resposta final para evitar autorreferência.
- Working trees versionadas conferidas antes/depois dos commits; runtime, tokens, node_modules e cluster sintético permanecem ignorados. Checkout original Plataforma e branches anteriores preservados.
- Push: **não realizado**. Sem deploy, Founder real, abertura pública ou FD35 ativo.

## Run

No worktree Plataforma: `pnpm build`; `pnpm founders:demo`; `node --env-file=.env.founder-demo dist/main.js`. PostgreSQL isolado precisa estar disponível antes do setup. URL: `http://127.0.0.1:3044/v1/founders/admin`. Setup não cria membership; demo desta execução já possui a única membership sintética criada pelo HTTP smoke e está com flags false.

Detalhes de DB, migration, ambiente privado, teste/reconciliação, expiração de tokens e execução em ambiente novo: [Implementation](NF-04-mvp-implementation.md).

## Admit Founder 001

Em ambiente novo autorizado, com zero histórico: configurar grants/identidade → ativar flags controladas → criar candidatura → revisar ELIGIBLE/requisitos/policy_version → alocar HOLD FIFO → enviar admission com application_id/hold_id e Idempotency-Key → conferir `NEXACT FOUNDER · 001/100`, membership/capacidade/audit → repetir mesma chave e confirmar mesmo resultado. Fechar flags ao terminar teste. Não gerar um novo 001 em banco com histórico.

**PARADA:** MVP entregue. Aguardar autorização humana para Controlled Pilot/deploy. Nenhuma pessoa real foi admitida.

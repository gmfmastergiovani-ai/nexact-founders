# NF-03 — Consolidated Architecture

> NF-03H — decisão humana vigente: NF03-OD-01 e NF03-OD-02 HOMOLOGATED. Plataforma NEXACT é autoridade canônica futura, via Person Identity Contract e convergência controlada; infraestrutura compartilhada com durabilidade reforçada. READY_FOR_IMPLEMENTATION. Análises/alternativas abaixo preservam histórico NF-03; pendências de autoridade/perfil foram resolvidas, não os gates de produção. NF-04 autorizado na mesma execução. [Homologação](NF-03H-architecture-homologation.md).


**ARCHITECTURE_HOMOLOGATED_READY_FOR_IMPLEMENTATION**.
**NF-03 ARCHITECTURE READINESS: READY_FOR_IMPLEMENTATION**.

Arquitetura implementável candidata, documental, em 2026-09-11. Duas decisões HIGH homologadas no NF-03H; gates de produção permanecem. [Registro](NF-03-decision-register.md) · [Pacote humano](NF-03-open-decisions.md) · [Relatório](NF-03-execution-report.md).

## Contexto e evidência

Baseline Founders: NF-00 homologado, NF-01 condicional, NF-02 homologado em 9df4c5721e8c9bb7443943abf5a3908be6851f2a. Documentos consolidados e entry brief integralmente lidos antes de alterar.

Plataforma NEXACT E1 tem ADRs aceitas e runtime local NestJS/Fastify/TypeScript, pg/PostgreSQL e migrations, com Auth/Users/Products/Feedback/Health/Audit. Cloud e serviços compartilhados operacionais ainda são planejados. Website E2 também tem backend/NEXACT ID e mocks/configuração; Connect usa adapter, Partner Hub documenta issuer mock, NMC tem outro runtime Worker/D1. Não são automaticamente um serviço único pronto.

Fonte de classificação/caminhos/revisões/hash: [Technology Matrix](NF-03-technology-decision-matrix.md). UNKNOWN: autoridade de person_id/issuer unificada, infraestrutura provisionada, custos, perfil de recuperação. Código EXISTING não significa produção.

## Boundary, deployment e portabilidade

Founder System como módulo da Plataforma: domínio puro e casos de uso com ports, adapters HTTP/DB/identity/notificações. Owns applications, invitations, eligibility, ready FIFO, capacity/holds, admission, membership/number, audit e contratos de reconhecimento. Não possui senha, assinatura, cobrança, preço, organização ou perfil público.

Recomendar módulo no backend E1 e worker separado, sem microservice prematuro nem acoplamento Website. Banco lógico com ownership exclusivo; nenhum módulo importa repositório/tabela alheia. Containers/configuração de gateway mantêm domínio/paths/frontends substituíveis. Runtime/provider de auth pode mudar sem trocar person_id/membership. Migração de cookies/domínio exige reautenticação, não altera ordinal.

## Fontes autoritativas

| Fato | Fonte |
|---|---|
| Founder Identity reference (PF) | Identity authority via Person Contract, NF03-OD-01 |
| Membership / participação histórica | Founder memberships e audit |
| Founder Number | founder_numbers, exclusivamente |
| Capacity | Number histórico + HOLD vigente; allocator conferível |
| Commercial Entitlement / Subscription | Sistema comercial/licenciamento |
| Organization / seats / pagador | Domínio Organization/comercial |
| Public Profile | Serviço futuro de publicação opt-in |
| Certificate / Badge | Recognition para emissão/status; Founders para fato histórico |

## Identity e RBAC

Person Contract: person_id opaco canônico, identity_status, verified_attributes mínimos/referenciados, identity_revision, created_at, verificação/freshness e auth_subject_ref issuer/sub. Email/conta/provider não são PF por inferência. E1 userId/sessionId não basta para homologar unicidade de pessoa. Sem credenciais no Founders.

Auth antes de casos de uso; nova admissão exige evidência vigente, sem mock fallback; revalidar revisão local sob transação e reconhecer limite de revogação assíncrona. NF03-OD-01 resolve autoridade/continuidade.

Grants server-side: Owner políticas/piloto; Reviewer revisão/hold; Sensitive Reviewer aprovação independente; Support mínimo/read/recovery request; System expiry/outbox/reconcile. Candidato só próprio escopo. PendingAction com payload_hash/target_version/requester e segundo ator; execução atômica revalida tudo e não bypassa invariantes. [Identity/RBAC](NF-03-identity-rbac.md).

## Persistence e integridade

PostgreSQL preferido por requisitos relacionais e compatibilidade com ADR E1-003/008, não escolha automática. pg/SQL parametrizado, migrations checksumadas. MySQL viável, mas exige outra stack; document/KV/D1 requerem outro modelo de controles/integração. Sem novo ORM obrigatório.

Tabelas lógicas founder_programs/generations/person_refs/applications/invitations/eligibility_reviews/requirement_acceptances/capacity_holds/memberships/numbers/identity_links/audit_events/idempotency_records/outbox/pending_actions/approvals/pilot_windows/policies. FK dentro do módulo, referências externas por contrato.

Unique generation+ordinal e generation+person, inclusive CLOSED; range1–100, titular/ordinal imutáveis; deferred FKs Number↔Membership e constraint triggers de reciprocidade/closure/audit; estado terminal protegido. CHECK sozinho não controla tempo/linhas cruzadas. Runtime sem DDL ou delete histórico. I01–I20 NF-02 preservados.

Hybrid capacity: A=ASSIGNED+RETIRED derivados; H=ACTIVE não expirados; free=100−A−H. last_ordinal é allocator transacional conferido A/maxOrdinal. Drift bloqueia, não “corrige” história para baixo. [Schema e transação](NF-03-persistence-transactions.md).

## Admission Commit e concorrência

READ COMMITTED + generation row FOR UPDATE; todos os writers relevantes seguem geração→idempotência→person/application/policy/window→hold→membership/link. Releitura após lock, UTC DB no guard. Row lock é candidato preferido sobre SERIALIZABLE/retry, advisory ou CAS pela simplicidade nesta escala.

Auth/identity preflight → idempotency lookup → BEGIN/lock/replay → revalidar subject/estado/requisitos/hold/capacidade → allocator → Number+Membership+Link+FounderSince → HOLD CONSUMED/application ADMITTED → audit/outbox/result → COMMIT → resposta. Mesmo PoolClient em tudo; AuditService E1 atual não oferece isso diretamente.

Counter cresce só em commit; sequence que queima ordinal em rollback rejeitada. HOLD 48h/+24h uma vez/max72h; segunda extensão inválida, retry não estende. READY FIFO ocorre antes do HOLD, por ready_at/id, sem prioridade Interest ou HTTP. Última capacidade permite só uma nova admissão; A99/H2 nunca válido. Replay/response lost retorna mesmo resultado. Nenhuma chamada externa durante transação.

## APIs e eventos

Base candidata E1 /v1, snake_case, OpenAPI3.1 e problem+json. User applications/me, invitations/acceptances, admissions e founders/me; Admin review/allocate-next/extension/transition/second review/pilot; S2S context de entitlement/recognition. Público recebe só availability status. Paths Website /api/v1 podem ser gateway adapter, sem reinterpretar contratos. Input ordinal/role/person arbitrário rejeitado.

Eventos versionados descrevem fatos; não substituem estado. FounderEntitlementContext informa membership/status/number/since/version e benefit_eligibility=NOT_EVALUATED; sistema comercial decide produto, assento, preço, margem e Best Eligible Price. [API Contracts](NF-03-api-contracts.md).

## Audit, outbox, scheduler e observability

Audit critical no mesmo DB/UoW, append-oriented e mínimo; falha impede commit. Export OTLP/log/pipeline e effects posteriores desacoplados. Outbox junto ao fato, worker lease/retry/DLQ e inbox dedupe; entrega pode repetir sem segundo Founder. Sem Kafka/event sourcing obrigatório.

Scheduler hybrid: query-time expiry + scan; atraso nunca prolonga validade. UTC elapsed hours, clock após esperar lock, não timestamp de início da transação. Public mapping considera CLOSED, pausas/janela/integridade/capacidade, sem threshold final inventado ou contagem pública.

Métricas internas A/H/free, sucesso/conflitos, replay, hold expirado, override/transição inválida, audit failure e outbox backlog; logs/traces redigidos e correlação. Provedor OTLP/email/fila DEFERRED; infraestrutura real UNKNOWN. [Audit/Outbox](NF-03-audit-outbox-observability.md).

## Recognition, Interest e privacidade

Badge/certificate por Recognition após evento; token opaco com lookup mínimo é recomendação sobre token assinado (revogação) ou ID sequencial (enumeração). Certificado não prova desconto ativo e não cria perfil público.

Interest em boundary marketing/CRM; NMC candidato, sem seleção automática. Pode anteceder core após Legal Gate/autorização, sem hold/membership/número/FIFO/capacidade.

Retenção por classe/finalidade e mecanismos de export/correção/unlink/anonymization, sem períodos jurídicos finais. Terms_version/accepted_at como referência, não texto por membership. **LEGAL GATE — PENDING FINAL VALIDATION**.

## Security e recovery

Principais riscos HIGH: duplicação/races, auth coupling, admin abuse, PII/audit loss, restore incompleto e Legal Gate. Controles: constraints/locks/atomicidade, contract identity, least privilege/second review, minimização e audit durável. Rate limits por ação/sujeito/ator/rede sem quotas arbitrárias. [Threat model](NF-03-security-threat-model.md).

DB/Identity indisponíveis bloqueiam novas mutações; email/telemetry failure não desfaz commit; critical audit/outbox insert failure faz rollback. Deployment drain e migrations compatíveis; timeout resolve por key.

Backup/PITR/restauração testados e cópia independente; E1 meta RPO15min não prova ausência de perda de admissão reconhecida. Após restore antigo: fencing/pausa, recuperar WAL/réplica/história durável, verificar todo conjunto e downstream; incompleto → INTEGRITY_UNPROVEN/ADMISSIONS_BLOCKED. Nunca reutilizar ordinal do snapshot antigo. Downstream detecta drift, não vira fonte. [Recovery](NF-03-failure-recovery.md).

## Configuration e versioning

Immutable perfil Founding100:100, range, não reuso/transferência, terminais; não flags. Controlled:48h/72h/uma extensão, policy/terms/config versionadas, governança. Operational: windows/budgets/pause/enabled. Presentation: wording/mapping/origin sem mudar contabilidade.

Flags interest/applications/invitations/admissions/public_applications/certificate não liberam gates. Pausa mantém holds válidos até expirar, sem extensão silenciosa e sem cancelar membros. generation_id prepara evolução, nenhuma geração futura criada. Versionar API/event/schema/policy/terms/config com compatibilidade e migrações expand/contract.

## Implementation sequence e gates

NF-04A Persistence → B Transaction Core (audit/outbox inclusos) → C Identity/RBAC → D Application/Eligibility/HOLD/API → E Worker/Observability → F Admin → G Security/Recovery/Migration → H E2E Integrity Gate.

Safe Admission é prioridade; dashboard/certificado/marketing não substituem prova. Testes unit/integration/concurrency/contract/security/migration/recovery/E2E,18 casos críticos incluindo última posição, duplicate retry, response lost, expired hold, segunda extensão, RETIRED/CLOSED, admin bypass, outbox retry e identity outage. [Roadmap](NF-03-implementation-roadmap.md).

Nenhum Founder real antes do **Membership Integrity Gate**. Somar Security Review, Data Integrity, Observability, Legal, Real Cost antes de oferta e product readiness (PRO3D independente). Arquitetura não ativa FD35 ou produto.

## Open decisions e próximo passo

**NF03-OD-01 HIGH**: autoridade canônica de pessoa/continuidade; recomenda Plataforma com convergência controlada, sem inventar mapping.
**NF03-OD-02 HIGH**: perfil operacional/custo/isolamento e durabilidade histórica; recomenda compartilhado E1 com recuperação reforçada, laboratório sintético se inviável.

Por isso **READY_FOR_IMPLEMENTATION**. Planejamento de contratos/sintéticos possível; implementação real afetada bloqueada até resolução e autorização. Próximo: **NF-03H — Architecture Decisions Homologation**. Nenhuma implementação ou push.

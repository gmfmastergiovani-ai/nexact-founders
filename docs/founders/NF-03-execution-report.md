# NF-03 — Founder System Technical Architecture Report

> NF-03H — decisão humana vigente: NF03-OD-01 e NF03-OD-02 HOMOLOGATED. Plataforma NEXACT é autoridade canônica futura, via Person Identity Contract e convergência controlada; infraestrutura compartilhada com durabilidade reforçada. READY_FOR_IMPLEMENTATION. Análises/alternativas abaixo preservam histórico NF-03; pendências de autoridade/perfil foram resolvidas, não os gates de produção. NF-04 autorizado na mesma execução. [Homologação](NF-03H-architecture-homologation.md).


## Status

**ARCHITECTURE_HOMOLOGATED_READY_FOR_IMPLEMENTATION**.
**NF-03 ARCHITECTURE READINESS: READY_FOR_IMPLEMENTATION**.

Arquitetura homologada no NF-03H, com implementação autorizada e registrada no NF-04. A análise técnica original abaixo permanece como histórico. Não confundir referência implementável com production ready.

## Baseline

Origem codex/nf-02-membership-admission, commit **9df4c5721e8c9bb7443943abf5a3908be6851f2a**, working tree inicial limpa. Branch NF-03 criada desse commit. Consolidados NF-00/01/02 e NF-03-entry-brief lidos integralmente antes de alterações.

## Ecosystem Inspection

Inspecionados Plataforma NEXACT, Website, Connect, Partner Hub, NMC e diretório NEXACT. Fontes/revisões/hash e limitações no [inventário](NF-03-technology-decision-matrix.md). Plataforma E1 tinha checkout limpo; Website/Connect tinham trabalho local preservado e leituras não atribuídas integralmente ao HEAD. Nenhum serviço real, segredo ou banco consultado; código/relatórios não provam deployment atual.

## Existing Infrastructure

ADRs aceitas E1 para monólito modular, REST/OpenAPI, PostgreSQL/outbox, containers e TypeScript/NestJS/Fastify/pg. Runtime local Auth/Users/Products/Feedback/Health/Database/Audit e migrations SQL existem. Website possui código de backend/identidade/Prisma e fallbacks; NMC possui arquitetura implementada/documentada de marketing/outbox/email.

## In Development

Identidade corporativa integrada, RBAC operacional completo, Feedback Center e integração dos consumidores. NEXACT ID aparece em recortes distintos, não fonte única demonstrada. AuditService E1 precisa port transacional para Founders: gravação atual usa pool independente.

## Planned

Cloud/cache/fila/storage/backup/deploy E1; notificações/observabilidade operacionais e domínios completos descritos em catálogo. Não tratar tabelas/diagramas como serviço existente.

## Unknown

Issuer/person_id canônico e continuidade entre contas; ambientes provisionados; custos/owner; recovery sem perda de admissão reconhecida. Fornecedores de email/fila/OTLP não selecionados.

## Recommended System Boundary

Capability modular no backend Plataforma; domínio puro/ports/adapters. Website/frontends consomem APIs, sem ownership de membership. Identity, Organization, Commercial, Subscription, Recognition e Public Profile separados.

## Persistence

PostgreSQL por compatibilidade com E1 ADR-003/008 e requisitos transacionais. SQL parametrizado/pg e migrations checksumadas. Schema lógico, constraints, triggers/FKs diferidas, ownership e hybrid capacity documentados; nenhum DDL criado/executado.

## Admission Transaction

Mesmo UnitOfWork/PoolClient para Number, Membership, Link, HOLD, application, audit, idempotency e outbox. Guards revalidados sob lock; rollback integral; resposta somente após commit. AuditService atual não reutilizado diretamente.

## Concurrency

READ COMMITTED + row lock generation, todos os writers seguem protocolo; allocator transacional conferido com histórico. Última vaga admite uma nova pessoa; dois HOLDs para capacidade única são inválidos. Retry/response lost não duplicam; segunda extensão inválida.

## Identity

Person Identity Contract opaco/versionado, sem senha ou segredo. Mapping PF/issuer pendente NF03-OD-01; não igualdade por email. Outage/freshness inválida bloqueia novas operações.

## APIs

E1 /v1, snake_case, OpenAPI3.1 e problem+json; superfícies user/admin/S2S separadas. Admission com Idempotency-Key, sujeito derivado, ordinal nunca autoritativo no request. Adapter de gateway pode atender convenções Website sem duplicar domínio.

## RBAC

Grants por ação/recurso/sujeito/geração; Owner, Reviewer, Sensitive Reviewer, Support e System. PendingAction+Approval com segundo ator/payload hash/target version e execução única, sem bypass.

## Audit / Outbox

Audit crítico no mesmo DB/tx, export opcional; outbox/inbox versionados e retry/lease/DLQ. Efeitos externos não determinam sucesso da admissão; critical audit failure faz rollback.

## Observability

Métricas/trace/log internos de capacidade, conflitos/replays, holds, override/transições, audit/outbox failures. Público só availability status. Scheduler query-time expiry + scan; UTC elapsed48/72h.

## Security

Threat model com níveis e mitigação para duplicação, abuso de capacidade/convites, escalada, replay/enumeração, PII, audit tampering, acoplamento, lock-in, drift e desastre. Gates de Security/Data Integrity/Observability anteriores ao piloto.

## Deployment

Módulo E1+worker, não microservice inicial. Perfil de operação/isolamento/durabilidade NF03-OD-02; nenhum cloud/provedor provisionado. Portabilidade de domínio/frontend/auth preservada.

## Interest List

Boundary marketing/CRM; NMC candidato, não integração decidida. Pode anteceder core com Legal Gate/autorização, sem hold/membership/number/FIFO/capacidade.

## Commercial Integration

Contexto factual de membership; commercial decide entitlement/preço/margem/Best Eligible Price. FD35 condicional e Real Cost Gate preservados; produto disponível não inferido.

## Recognition

Badge/certificate por boundary próprio; token opaco com lookup mínimo recomendado; originalidade histórica distinta de benefício ativo. Perfil público opt-in futuro, não automático.

## Source of Truth

Identity authority: pessoa; Founders: membership/número/capacidade; Commercial: entitlement/subscription; Organization: equipe/seats/pagador; Recognition: emissão/verificação; Public Profile: publicação opt-in. Downstream nunca sobrescreve fato Founder.

## Architecture Decisions

Cinco ADRs significativas: boundary, persistence, transaction, audit/outbox, identity contract. Registro distingue APPROVED TECHNICAL DIRECTION, RECOMMENDED, PENDING HUMAN DECISION, DEFERRED e UNKNOWN; nenhuma recomendação confundida com homologação humana.

## Human Decisions — homologadas no NF-03H

- **NF03-OD-01 HIGH**: autoridade canônica Identity/continuidade; recomenda Plataforma com convergência controlada.
- **NF03-OD-02 HIGH**: perfil operacional/isolamento/custo/durabilidade; recomenda infraestrutura compartilhada com recuperação reforçada.

[Opções, impactos e gates](NF-03-open-decisions.md). Não há novas ODs NF-00/01/02.

## Architecture Readiness

**READY_FOR_IMPLEMENTATION**. Planejamento de contratos/sintéticos possível; as duas decisões HIGH foram homologadas e a implementação NF-04 foi autorizada. Deploy/piloto real continuam sujeitos aos gates operacionais.

## Implementation Roadmap

NF-04A Persistence; B Transaction Core; C Identity/RBAC; D Applications/Eligibility/HOLD/API; E Worker/Observability; F Admin; G Security/Recovery/Migration; H E2E Membership Integrity Gate. Audit/outbox críticos entram no core, autorização precede exposição de APIs.

## Critical Path

Safe Admission: identidade verificada + checklist/requisitos → ready FIFO → HOLD válido → commit único e auditado → replay seguro. Dezoito testes críticos e categorias unit/integration/concurrency/contract/security/migration/recovery/E2E planejados; nenhum teste de sistema executado neste marco.

## Outstanding Gates

Legal; Real Cost antes de oferta; product readiness inclusive PRO3D; Security Review; Data Integrity; Observability; Membership Integrity Gate. Nenhum Founder real antes do gate técnico.

Backup/PITR/restore: snapshot anterior a admissões não autoriza reutilizar números. Fencing/reconciliação e evidência durável obrigatórios; histórico incompleto bloqueia admissões.

## Files

Criados em docs/founders:
- NF-03-system-architecture.md
- NF-03-persistence-transactions.md
- NF-03-api-contracts.md
- NF-03-identity-rbac.md
- NF-03-audit-outbox-observability.md
- NF-03-security-threat-model.md
- NF-03-failure-recovery.md
- NF-03-technology-decision-matrix.md
- NF-03-implementation-roadmap.md
- NF-03-open-decisions.md
- NF-03-consolidated-architecture.md
- NF-03-decision-register.md
- NF-03-execution-report.md

README atualizado. NF-03-entry-brief permanece histórico sem edição, assim como NF-00/01/02.

## ADRs

Em docs/adr: NF-03-001-modular-boundary.md; NF-03-002-persistence-strategy.md; NF-03-003-admission-transaction.md; NF-03-004-audit-outbox.md; NF-03-005-person-identity-contract.md.

## Validation

Cobertura do pedido:
- Seções1–13/55–60: inspeção, classificação, contexto e matriz.
- 14–20: schema/constraints/capacidade/transaction/concurrency/idempotência.
- 21–27/34–42: APIs, identity/RBAC, comercial/recognition/Interest.
- 28–33/43–54: audit/outbox/observability/time/security/failure.
- 61–74: ADRs/registro/ODs/consolidação/readiness/slices/testes.
- 75–96: gates/backup/disaster/reconciliation/sources/config/generations/versions/rights/risks/custo.
- 97–100: validação, Git, relatório e parada.

Verificação documental de links/IDs/referências/diagramas e preservação de baselines. Mermaid inspecionado estruturalmente, sem engine de renderização. Sem código de produção, banco, endpoint, auth, posição, Founder real, número emitido ou push. Decisões derivam da inspeção; runtime/config observado não convertido em prova de produção.

## Git

Branch **codex/nf-03-system-architecture**. Commit documental próprio: **docs(founders): define NF-03 technical architecture**. Hash real informado no relatório final da conversa/log após commit. Working tree conferida após commit; **nenhum push**. Branches anteriores preservadas.

## Recommended Next Milestone

**NF-03H — Architecture Decisions Homologation**. Após escolhas incorporadas e autorização: **NF-04A — Persistence Foundation**. Parar aqui, sem iniciar implementação.

# NF-03 — Implementation Roadmap & Membership Integrity Gate

Roadmap futuro, nenhum slice iniciado. **READY_AFTER_HUMAN_DECISIONS**: NF03-OD-01/02 precisam resolução antes dos slices reais afetados. Planejamento técnico pode usar contratos/sintéticos; não equivale a autorização de implementação.

## Slices e ordem

| Slice | Entrega autocontida futura | Dependências / gate |
|---|---|---|
| NF-04A — Persistence Foundation | Módulo/ports, migrations checksumadas, schema/constraints e fixtures sintéticas isoladas | Arquitetura incorporada, baseline E1 revalidado; nenhuma geração real sem autorização |
| NF-04B — Admission Transaction Core | UnitOfWork, allocator/capacidade, audit/outbox insert e idempotência; integração DB real sintética | A; incluir audit desde início, não depois de permitir admissão |
| NF-04C — Identity & RBAC Integration | Adapter Person Contract e grants servidor, continuidade/revogação | NF03-OD-01 resolvida; A; antes de expor comandos |
| NF-04D — Applications, Eligibility, HOLD & APIs | Checklist versionada, readiness FIFO, convites e HOLD48/+24/max72, API contract tests | B+C; fila/hold reais do harness, sem tela necessária |
| NF-04E — Outbox, Notifications & Observability | Worker/inbox, retries/DLQ, scheduler query-time+scan, métricas e alertas | B; delivery provider pode ser fake sintético até seleção; não marca real enviado |
| NF-04F — Admin & Second Review | PendingAction/Approval e execução única, pause/resume, lifecycle | C+D, audit B |
| NF-04G — Security, Concurrency, Recovery & Migration Gate | Fault injection, restore/PITR, isolamento/segredos/rate limiting | A–F; NF03-OD-02 resolvida para ambiente operacional |
| NF-04H — End-to-End Membership Integrity Gate | Safe Admission e provas abaixo, readiness e autorização de piloto separadas | G + gates aplicáveis |

APIs depois de autorização, audit/outbox atômicos no núcleo; esta ordem adapta o exemplo do prompt para não expor uma admissão sem controles. Badge, certificado, dashboard e marketing são integrações posteriores, não bloqueiam prova técnica Safe Admission, mas readiness operacional do piloto contempla obrigações NF-00.

## Caminho crítico — SAFE ADMISSION

Person Contract verificado + requisitos/checklist → ready timestamp FIFO → HOLD válido → transação sob lock generation → número/membership/audit/idempotency/outbox duráveis → replay/response lost retorna mesma admissão.

Prova mínima sintética: persistência A → core B com ports fakes explícitos → integração C/D → concorrência/recovery G → E2E H. Fake identity permite testar algoritmo, não prova integração nem permite piloto.

## Estratégia de testes futuros

| Categoria | Prova |
|---|---|
| Unit | Regras de perfil, estados, FIFO, fingerprint e mapping availability |
| Integration | PostgreSQL alvo real isolado, constraints/FKs/deferred triggers e audit na mesma conexão |
| Transactional concurrency | Múltiplas conexões/processos, barreiras controladas, última vaga e extensão dupla |
| Contract | OpenAPI, Person Identity, S2S/context/events, compatibilidade E1/E2 adapter |
| Security | Cross-subject, escalada, replay sem autorização, SECOND REVIEW, bypass SQL runtime negado |
| Migration | Zero→schema, upgrade/downgrade compatível, backfill e checksums, versões mistas |
| Recovery | Crash antes/depois de commit, dispatcher timeout, identity outage e restore anterior |
| E2E | Candidatura→revisão→FIFO→hold→admissão→consulta/retry; produto cancelado separado |

## Critical tests

| ID | Teste | Expected |
|---|---|---|
| T01 | Last position A99/H0, dois candidatos prontos | Um HOLD e uma admissão; outro NO_CAPACITY/CONFLICT, sem A99/H2 |
| T02 | Mesmo key/payload repetido | Mesmo membership/número/Founder Since, um evento admitted |
| T03 | Resposta perdida após commit | Replay recupera sucesso durável |
| T04 | HOLD expirado ou igualdade no guard após lock wait | Rejeição, sem ordinal consumido |
| T05 | Duas extensões concorrentes | Só uma até+24h/teto72; segunda INVALID |
| T06 | Reutilizar RETIRED por API ou runtime SQL | Negado, A preservado |
| T07 | CLOSED→ACTIVE | Negado, número permanece RETIRED |
| T08 | Admin altera capacidade/titular/ordinal ou autoaprova | Negado e auditado |
| T09 | Outbox enviado, ack perdido | Redelivery controlada; efeito consumidor deduplicado |
| T10 | Identity outage/stale evidence | Nova admissão bloqueada, sem mock fallback |
| T11 | Audit insert falha | Rollback membership/number/counter/hold/result/outbox |
| T12 | Mesma key com payload diferente | IDEMPOTENCY_CONFLICT sem mutação |
| T13 | Restore anterior a admissões | Não reabrir writer sem completar/reconciliar história |
| T14 | Produto cancelado/pausa piloto | Membership/número históricos intactos |
| T15 | Dois commits A98/H2/free0 | Ambos válidos, ordinais99/100 distintos |
| T16 | Cross-subject replay / hold alheio | Authorization denied, sem revelar resultado |
| T17 | Interest anterior, ready posterior | Ordem por ready_at/id, não Interest/HTTP |
| T18 | Deploy durante commit / rollback | Resultado completo ou nenhum; consulta resolve incerteza |

Mapeiam C/CAP/NUM/MEM/HOLD/FIFO/OVERRIDE/PILOT do NF-02; não substituem seus30 casos. Os casos aqui são especificados, não executados.

## Gate técnico obrigatório

**Nenhum Founder real deverá ser admitido por uma implementação que ainda não tenha passado o Membership Integrity Gate.**

Antes de Controlled Pilot: capacity integrity, number uniqueness, atomic admission, idempotency, last-position concurrency, hold expiration, CLOSED/RETIRED terminal, audit durability, authorization e lost-response recovery demonstrados. Somar FOUNDER SYSTEM SECURITY REVIEW, FOUNDER DATA INTEGRITY GATE e OBSERVABILITY GATE, além de Legal/product/RealCost quando aplicáveis.

Interest List pode anteceder core após Legal Gate e autorização; não cria hold/membership/number nem altera FIFO/capacidade. Estratégia Interest List→Controlled Pilot→Public Applications preservada; não antecipar público para testar integridade em Founders reais.

## Performance e operação

100 posições não justificam sharding/cache de capacidade/event sourcing/Kafka. Applications/Interest podem crescer: índices de fila/status, cursor, limites de payload/rate e medições. Contenção por geração é intencional; transações curtas. Medir latência/lock wait antes de extrair serviços. Testes de carga com dados sintéticos e metas operacionais definidas por evidência, sem SLA arbitrário.

Próximo marco recomendado: **NF-03H — Architecture Decisions Homologation**, depois **NF-04A — Persistence Foundation**, ambos mediante autorização.

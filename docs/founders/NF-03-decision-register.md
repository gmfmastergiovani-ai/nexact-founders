# NF-03 — Architecture Decision Register

> NF-03H — decisão humana vigente: NF03-OD-01 e NF03-OD-02 HOMOLOGATED. Plataforma NEXACT é autoridade canônica futura, via Person Identity Contract e convergência controlada; infraestrutura compartilhada com durabilidade reforçada. READY_FOR_IMPLEMENTATION. Análises/alternativas abaixo preservam histórico NF-03; pendências de autoridade/perfil foram resolvidas, não os gates de produção. NF-04 autorizado na mesma execução. [Homologação](NF-03H-architecture-homologation.md).


“APPROVED TECHNICAL DIRECTION” identifica escolha técnica derivada de requisitos/ADRs existentes dentro deste marco autorizado. Não equivale à homologação humana das ODs nem a production ready.

| ID | Decision | Status | Evidence | Rationale | Reversibility | ADR |
|---|---|---|---|---|---|---|
| NF03-AD-001 | Founder System Boundary | APPROVED TECHNICAL DIRECTION | E1 ADR-001/002/005 e NF-02 delimitam domínio independente de produto/UI e escrita exclusiva. | Capability modular com domínio puro, ports e adapters; candidato no monólito Plataforma, API/worker separados do frontend. Não microservice inicial nem lógica em página Website. | MODERATE | [NF-03-001](../adr/NF-03-001-modular-boundary.md) |
| NF03-AD-002 | Persistence Strategy | APPROVED TECHNICAL DIRECTION | E1 ADR-003/008 aceitas e driver pg/migrations reais; NF-02 I01–I20. | PostgreSQL com ownership de schema lógico Founders, SQL parametrizado e FKs internas; referências externas por contrato. Capacidade derivada com allocator transacional conferido. | MODERATE | [NF-03-002](../adr/NF-03-002-persistence-strategy.md) |
| NF03-AD-003 | Admission Transaction Strategy | APPROVED TECHNICAL DIRECTION | NF-02 atomicidade/ordem de commit e E1 DBService.transaction com PoolClient. | READ COMMITTED, row lock da geração até commit; revalidação posterior ao lock, contagem histórica e allocator; audit/idempotency/outbox no mesmo UoW. UTC elapsed-time no guard. | MODERATE | [NF-03-003](../adr/NF-03-003-admission-transaction.md) |
| NF03-AD-004 | Audit & Outbox Strategy | APPROVED TECHNICAL DIRECTION | E1 ADR-003 exige outbox; AuditService atual usa pool separado; NF-02 audit atômico. | Auditoria crítica transacional própria + outbox no mesmo DB/cliente, export assíncrono mínimo e consumidores idempotentes. Workers com lease/retry/DLQ. | MODERATE | [NF-03-004](../adr/NF-03-004-audit-outbox.md) |
| NF03-AD-005 | Identity Integration Boundary | APPROVED TECHNICAL DIRECTION | E1/E2/E3/E4 usam contratos/issuers distintos; NF-00 Founder PF. | Person Identity Contract estável; Founders não armazena senha, credencial ou decide pessoa por email. Mapping/continuidade verificada fora do domínio de membership. | DIFFICULT | [NF-03-005](../adr/NF-03-005-person-identity-contract.md) |
| NF03-AD-006 | Scheduler hybrid: query-time validity + scan | APPROVED TECHNICAL DIRECTION | NF-02 expiry e E1 UTC | Atraso de job não prolonga HOLD | EASY | Coberto NF-03-003/004 |
| NF03-AD-007 | Verification token opaco com lookup | RECOMMENDED | NF-00 certificado verificável/privacidade | Menor enumeração, status revogável; não perfil público | MODERATE | Boundary NF-03-001 |
| NF03-AD-008 | Interest List em boundary CRM/marketing | APPROVED TECHNICAL DIRECTION | NF-00 Interest independente; E5 NMC | Sem prioridade/admissão em CRM | MODERATE | Boundary NF-03-001 |
| NF03-AD-009 | Fornecedor email/fila/OTLP | DEFERRED | E1 planned, E2/E5 adapters | Ports permitem seleção antes do efeito real | MODERATE | NF-03-004 |
| NF03-AD-010 | Ambiente/issuer reais atualmente disponíveis | UNKNOWN | Inspeção sem provisionamento/serviços reais | Não tratar código como operação | N/A | — |
| NF03-OD-01 | Autoridade e convergência de pessoa | HOMOLOGATED — NF-03H | E1/E2/E3/E4 | Risco identidade/continuidade e governança | DIFFICULT | NF-03-005 |
| NF03-OD-02 | Perfil operacional e recuperação | HOMOLOGATED — NF-03H | E1 cloud/backup planejados | Custo/isolation e preservação de história | DIFFICULT após membros | NF-03-001/004 |

[Pacote humano](NF-03-open-decisions.md). Sem mudança em decisões homologadas NF-00/01/02.

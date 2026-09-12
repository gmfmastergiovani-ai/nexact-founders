# ADR NF-03-003 — Admission Transaction Strategy

Status: **APPROVED TECHNICAL DIRECTION**. Data: 2026-09-11. Decisão técnica no marco autorizado, não homologação humana nem execução.

## Contexto e evidência

NF-02 atomicidade/ordem de commit e E1 DBService.transaction com PoolClient. [Inventário de fontes](../founders/NF-03-technology-decision-matrix.md).

## Direção

READ COMMITTED, row lock da geração até commit; revalidação posterior ao lock, contagem histórica e allocator; audit/idempotency/outbox no mesmo UoW. UTC elapsed-time no guard.

## Alternativas

SERIALIZABLE/CAS adequados mas mais retries/coordenação; advisory pode ser omitido; sequência não transacional e MAX+1 livre rejeitados.

## Consequências / limites

Todo writer segue ordem de locks e guards; runtime sem DDL, testes concorrentes reais antes de produção. Replay não vira segundo commit lógico. Reversibility: **MODERATE**.

[Arquitetura consolidada](../founders/NF-03-consolidated-architecture.md) e [registro](../founders/NF-03-decision-register.md) controlam estado vigente. Nenhum código/banco/endpoint criado.

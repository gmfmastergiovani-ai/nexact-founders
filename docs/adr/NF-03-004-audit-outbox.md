# ADR NF-03-004 — Audit & Outbox Strategy

Status: **APPROVED TECHNICAL DIRECTION**. Data: 2026-09-11. Decisão técnica no marco autorizado, não homologação humana nem execução.

## Contexto e evidência

E1 ADR-003 exige outbox; AuditService atual usa pool separado; NF-02 audit atômico. [Inventário de fontes](../founders/NF-03-technology-decision-matrix.md).

## Direção

Auditoria crítica transacional própria + outbox no mesmo DB/cliente, export assíncrono mínimo e consumidores idempotentes. Workers com lease/retry/DLQ.

## Alternativas

Pipeline externo exclusivo pode perder atomicidade; state+audit dispensa event sourcing completo; sem broker obrigatório inicial.

## Consequências / limites

AuditService observado precisa adapter transacional, não chamar diretamente. Falha de email não desfaz Founder; desastre requer prova de durabilidade independente conforme NF03-OD-02. Reversibility: **MODERATE**.

[Arquitetura consolidada](../founders/NF-03-consolidated-architecture.md) e [registro](../founders/NF-03-decision-register.md) controlam estado vigente. Nenhum código/banco/endpoint criado.

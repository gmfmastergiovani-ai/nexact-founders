# ADR NF-03-005 — Identity Integration Boundary

Status: **APPROVED TECHNICAL DIRECTION**. Data: 2026-09-11. Decisão técnica no marco autorizado, não homologação humana nem execução.

## Contexto e evidência

E1/E2/E3/E4 usam contratos/issuers distintos; NF-00 Founder PF. [Inventário de fontes](../founders/NF-03-technology-decision-matrix.md).

## Direção

Person Identity Contract estável; Founders não armazena senha, credencial ou decide pessoa por email. Mapping/continuidade verificada fora do domínio de membership.

## Alternativas

UserId de um provider direto acopla histórico; matching por email não prova PF; implementar novo auth em Founders duplica responsabilidade.

## Consequências / limites

Interface aprovada tecnicamente; autoridade/continuidade reais permanecem NF03-OD-01 PENDING HUMAN DECISION. Mock apenas sintético, outage fail-closed. Reversibility: **DIFFICULT**.

[Arquitetura consolidada](../founders/NF-03-consolidated-architecture.md) e [registro](../founders/NF-03-decision-register.md) controlam estado vigente. Nenhum código/banco/endpoint criado.

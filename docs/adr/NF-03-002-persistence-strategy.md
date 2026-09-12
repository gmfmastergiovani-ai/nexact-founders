# ADR NF-03-002 — Persistence Strategy

Status: **APPROVED TECHNICAL DIRECTION**. Data: 2026-09-11. Decisão técnica no marco autorizado, não homologação humana nem execução.

## Contexto e evidência

E1 ADR-003/008 aceitas e driver pg/migrations reais; NF-02 I01–I20. [Inventário de fontes](../founders/NF-03-technology-decision-matrix.md).

## Direção

PostgreSQL com ownership de schema lógico Founders, SQL parametrizado e FKs internas; referências externas por contrato. Capacidade derivada com allocator transacional conferido.

## Alternativas

MySQL apto mas incompatível com stack observada; document/KV exigem mais lógica; counter-only sofre drift; ORM novo não necessário.

## Consequências / limites

Portabilidade via repository/UoW e migrations explícitas. FKs diferidas resolvem referência mútua Number/Membership; triggers e testes complementam CHECK. Hosting não escolhido. Reversibility: **MODERATE**.

[Arquitetura consolidada](../founders/NF-03-consolidated-architecture.md) e [registro](../founders/NF-03-decision-register.md) controlam estado vigente. Nenhum código/banco/endpoint criado.

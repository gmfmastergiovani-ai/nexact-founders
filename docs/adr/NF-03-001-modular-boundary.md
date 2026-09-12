# ADR NF-03-001 — Founder System Boundary

Status: **APPROVED TECHNICAL DIRECTION**. Data: 2026-09-11. Decisão técnica no marco autorizado, não homologação humana nem execução.

## Contexto e evidência

E1 ADR-001/002/005 e NF-02 delimitam domínio independente de produto/UI e escrita exclusiva. [Inventário de fontes](../founders/NF-03-technology-decision-matrix.md).

## Direção

Capability modular com domínio puro, ports e adapters; candidato no monólito Plataforma, API/worker separados do frontend. Não microservice inicial nem lógica em página Website.

## Alternativas

Mesmo deploy Website reduz setup mas aumenta acoplamento; serviço separado adiciona operação sem evidência de escala. Módulo permite extração futura mantendo contratos.

## Consequências / limites

Runtime host segue E1 tecnicamente; perfil operacional/provisionamento depende NF03-OD-02. Nenhuma alteração em repositório externo. Reversibility: **MODERATE**.

[Arquitetura consolidada](../founders/NF-03-consolidated-architecture.md) e [registro](../founders/NF-03-decision-register.md) controlam estado vigente. Nenhum código/banco/endpoint criado.

# NF-03 — Founder System Technical Architecture

**ENTRY BRIEF PREPARED — NOT STARTED**. Entrada: NF-02 **READY_FOR_ARCHITECTURE**, após NF-02H **7/7 HOMOLOGATED — 0 PENDING**. Requer autorização humana separada para executar NF-03.

## Entradas autoritativas

- [NF-02 Consolidated Specification](NF-02-consolidated-specification.md).
- [NF-02 Decision Register](NF-02-decision-register.md).
- [NF-02 Acceptance & Readiness](NF-02-acceptance-readiness.md).
- [NF-00 Consolidated Specification](NF-00-consolidated-specification.md).
- [NF-01 Commercial Model](NF-01-commercial-model-consolidated.md).
- [ADR NF-02-001](../adr/NF-02-001-capacity-hold-atomic-admission.md), realização técnica ainda proposta.

## Objetivo futuro

Inspecionar repositórios e ecossistema NEXACT real para transformar contratos NF-02 em arquitetura concreta. Não presumir tecnologia a partir da documentação comercial.

| Área futura | Resultado esperado para revisão |
|---|---|
| Repository/ecosystem integration | Evidências dos sistemas existentes, integração e ownership |
| Backend boundary | Limites de domínio e responsabilidades |
| Persistence / transactions | Modelo persistente, constraints e unidade atômica verificável |
| Concurrency | Estratégia que preserve A/H/ordinal e FIFO sob concorrência |
| Idempotency | Armazenamento, escopo, replay e tratamento de resultado incerto |
| NEXACT ID / authentication | Referência canônica da mesma PF, integração e recuperação |
| Authorization | RBAC, autorização por sujeito, SECOND REVIEW e fronteira de override |
| APIs | Comandos/consultas, versões, erros e ausência de ordinal autoritativo no cliente |
| Audit persistence / observability | Integridade, correlação, acesso, alertas e minimização |
| Deployment | Fronteiras e dependências operacionais |
| Migration | Importação/verificação sem renumerar ou diminuir histórico |
| Security | Ameaças, testes de isolamento e controles sobre comandos sensíveis |

NF-02H não escolheu banco, ORM, cache, auth provider, cloud, queue ou provedor de pagamento. NF-03 avaliará opções com evidências do ecossistema e autorização do seu próprio marco.

## Contratos a preservar

PF, 100 posições, READY-FOR-ADMISSION FIFO, checklist versionado, HOLD 48h e extensão administrativa única até +24h/teto 72h; nenhum número no HOLD; Admission Commit atômico/idempotente/auditável; não transferência/reuso; CLOSED e RETIRED terminais; piloto definitivo; pausa sem reset; availability status; hard invariants mesmo para administradores. Validar todos os casos de aceite, inclusive response lost e última posição.

## Gates e saída futura

Legal Gate permanece pendente; dados pessoais/coleta/Termos/retensão precisam validação aplicável. Custos reais antes de oferta, product readiness e PRO 3D gate preservados. Arquitetura não ativa entitlements ou transforma compra em pré-condição de identidade.

O próximo marco deverá entregar proposta arquitetural rastreável, riscos/decisões concretas e plano de verificação/migração. Este brief não autoriza implementação, escolher provedores agora, admitir Founder ou lançar piloto. **Aguardar autorização humana.**

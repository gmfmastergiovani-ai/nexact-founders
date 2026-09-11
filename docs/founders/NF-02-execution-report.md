# NF-02 — Membership, Admission & Numbering Report

## Status

**MEMBERSHIP_SYSTEM_READY_FOR_HUMAN_DECISIONS**. Seções 1–74 recebidas e incorporadas; 7 NF02-ODs PENDING, nenhuma homologada automaticamente. **NF-02 IMPLEMENTATION READINESS: READY_AFTER_HUMAN_DECISIONS**.

## Baseline

Origem: **codex/nf-01-commercial-model**, commit **be8dc75dbf82c20af12d9f094ad7bb406405dd93**. Repositório inicialmente limpo, um checkout; branch NF-02 criada desse HEAD sem alterar branch NF-01. Esta continuação parte do commit documental NF-02 **46dc10a50bd0c612b51b3313a00887404f307060**, com árvore limpa, preservando seções 1–55.

Lidos integralmente: NF-00 consolidated specification/decision register; NF-01 commercial model consolidated/decision register; NF-02 entry brief; ADR NF-00-001. Tag nf-00-homologated preservada. Estado comercial condicional não acopla admissão a compra/pagamento.

## Domain Model

FounderProgram organiza generations; Founding100 limita 100 posições históricas; FounderApplication registra origem/review/eligibilidade; FounderInvitation inicia fluxo sem privilégio; FounderCapacity coordena contabilização; FounderCapacityHold reserva capacidade sem ordinal; FounderMembership mantém lifecycle; FounderNumber mantém ordinal/titular histórico; FounderIdentityLink liga a mesma PF à conta; FounderAuditEvent registra transições. Seis auxiliares cobrem pessoa/revisão/requisitos/idempotência/outbox/janela piloto. Modelo conceitual, sem schema escolhido.

## Admission Flow

Interest → Application/Invitation → Review → Eligibility → Capacity Hold → Ready for Admission → Admission Commit → Founder.

Candidatura, convite, elegibilidade e HOLD não criam número. READY é projeção de requisitos/hold, revalidada no commit. Interest List não garante prioridade; piloto cria Founder real.

## Capacity Model

Total 100; A=committed historical positions, incluindo ASSIGNED+RETIRED; H=holds ACTIVE válidos; available=100−A−H. A nunca diminui. HOLD expirado/liberado deixa de reduzir capacidade, sem número/identidade/RETIRED. Materialização/retry não libera duas vezes. A = 100 fecha novas admissões.

## HOLD

ACTIVE/EXPIRED/CONSUMED/RELEASED/CANCELLED. Criação idempotente/concorrência-segura com elegibilidade, seleção e capacidade. Expiração no tempo autoritativo; replay mantém prazo original. Terminais não ressuscitam.

Recomendação de 48h; renovação administrativa única até 24h, teto de 72h desde criação, apenas ainda ACTIVE. **NF02-OD-02/03 PENDING**, nenhum prazo ativo.

## Admission Commit

Pré-condições: pessoa verificada, critérios/requisitos/aceites aplicáveis, fluxo autorizado e HOLD válido. Transação coordena geração, verifica capacidade, determina próximo ordinal confirmado e grava membership ACTIVE, number ASSIGNED, identity link, Founder Since, application ADMITTED, hold CONSUMED, audit/result/outbox. Confirmação externa após commit. Reserva própria pode ser consumida quando available=0. Replay recupera mesma admissão.

## Founder Number Integrity

001/100–100/100; backend authoritative; não escolhível, vendável, transferível ou reutilizável; nunca reservado no HOLD; apenas Admission Commit. 20 invariantes documentados. MAX()+1 só é seguro sob coordenação/transação/histórico íntegro. Unique por pessoa canônica não substitui verificação de aliases humanos.

## Membership Lifecycle

ACTIVE↔SUSPENDED; ACTIVE→CLOSED; SUSPENDED→CLOSED. CLOSED terminal, sem CLOSED→ACTIVE. Suspensão reversível sob revisão; encerramento aposenta número. Cancelamento de produto não fecha membership automaticamente.

## Founder Number Lifecycle

AVAILABLE conceitual (ainda não atribuído) → ASSIGNED → RETIRED terminal. HELD number de documentos históricos reconciliado com OD-20: reserva é de capacidade, sem mudar histórico NF-00. RETIRED não volta ao pool.

## Concurrency

Última posição: no fluxo concorrente somente uma nova admissão pode ser COMMITTED; concorrente perde disputa com NO_CAPACITY/CONFLICT. Não existem dois HOLDs válidos para A = 99. Chamadas diretas sem hold válido conservam INVALID_HOLD e geração encerrada conserva GENERATION_CLOSED conforme taxonomia. Mesma pessoa/hold com retries retorna mesmo sucesso, não outra admissão. Dois holds válidos com A = 98 podem consumir as posições 99 e 100 serialmente.

## Recovery

Retry usa mesma chave/intenção; response failure after successful commit retorna registros duráveis. Expired HOLD rejeita commit sem número; novo hold depende de capacidade/seleção. Duplicate request não renova nem duplica. Partial failure antes do commit faz rollback integral; confirmação perdida depois não apaga posição. Identity-link recovery preserva titular/número/Founder Since.

## Idempotency

Chave por operação/geração/sujeito autorizado, fingerprint canônico e resultado durável. Payload divergente→IDEMPOTENCY_CONFLICT; chave diferente não burla unicidades. Autorizar novamente antes de revelar resultado; operação incerta não equivale a rollback. Constraints históricas continuam impedindo segundo Founder.

## Audit

APPLICATION_CREATED/SUBMITTED, INVITATION_CREATED/ACCEPTED, ELIGIBILITY_APPROVED/REJECTED, HOLD_CREATED/EXPIRED/RELEASED/CONSUMED, ADMISSION_COMMITTED, MEMBERSHIP_SUSPENDED/RESTORED/CLOSED e FOUNDER_NUMBER_RETIRED, além de recuperação/exceções. Event_id, actor, subject, timestamp, correlation_id, reason e metadata mínima. Sucesso auditado na mesma transação; replay não duplica evento de admissão.

## Security

Backend authority, least privilege/RBAC conceitual, constraints, transações, versões/coordenação, idempotência, integridade e rate limiting pertinente sem quotas arbitrárias. Override restrito proposto, auditoria/reason e segunda revisão sensível; nunca permite violar invariantes. Sem auth/banco/framework/cloud/provedor escolhido.

## State Machines

Application; Capacity Hold; Membership; Founder Number. Quatro diagramas Mermaid e guards documentados.

## Sequence Diagrams

Successful Admission; Concurrent Last Position; Retry After Response Failure. Três diagramas Mermaid.

## Privacy / Legal

**LEGAL GATE — PENDING FINAL VALIDATION**. Sem decisão jurídica final de base legal, retenção, Termos, prova de identidade, recursos, exclusão/desvinculação ou sucessão. Metadata minimizada; perfil público não obrigatório; número interno não publica nome. Chargeback não equivale automaticamente a fraude.

## Human Decisions Required

Impactos P/O/S correspondem a Product/Operational/Security; ficha completa no [pacote](NF-02-open-decisions.md).

| ID | Questão / opções | Recomendação | P/O/S | Reversibilidade | Dependências |
|---|---|---|---|---|---|
| NF02-OD-01 | Seleção: FIFO/review/cohort/hybrid | FIFO pós-elegibilidade | MEDIUM/HIGH/MEDIUM | MODERATE | NF02-OD-07 |
| NF02-OD-02 | Prazo HOLD: 24h/48h/72h | 48h | MEDIUM/HIGH/MEDIUM | MODERATE | NF02-OD-01 / NF02-OD-05 |
| NF02-OD-03 | Renovação: nenhuma/limitada/admin aberta | Uma extensão admin até 24h, teto de 72h | MEDIUM/HIGH/HIGH | MODERATE | NF02-OD-02 / NF02-OD-06 |
| NF02-OD-04 | Display: exato/faixa/disponível/oculto | Apenas disponibilidade | MEDIUM/MEDIUM/LOW | EASY | NF02-OD-05 |
| NF02-OD-05 | Piloto: fixo/percentual/capacidade operacional | Capacidade operacional; tamanho TBD | HIGH/HIGH/MEDIUM | MODERATE | NF02-OD-01 / NF02-OD-02 / NF02-OD-07; gates |
| NF02-OD-06 | Override: nenhum/restrito/amplo | Restrito e segundo revisor sensível | MEDIUM/HIGH/HIGH | DIFFICULT | Legal Gate; NF02-OD-03 |
| NF02-OD-07 | Critérios: checklist/score/discricionário | Checklist versionado e verificação mínima | HIGH/HIGH/HIGH | DIFFICULT | Legal Gate |

Todas **PENDING**. IDs substituem rótulos iniciais D01–D07, sem novas escolhas. Recomendações técnicas decorrentes de invariantes não viram ODs.

## Files Created

No NF-02 inicial: membership-domain, admission-flow, numbering-integrity, state-machines, concurrency-recovery, audit-security, open-decisions e execution-report em docs/founders; ADR NF-02-001 em docs/adr.

Nesta continuação: [Acceptance & Readiness](NF-02-acceptance-readiness.md), contendo C1–C6, CAP-01–06, NUM-01–06, MEM-01–06 e princípios de privacidade.

## Files Updated

Nesta continuação: [Open Decisions](NF-02-open-decisions.md), [Membership Domain](NF-02-membership-domain.md), [Admission Flow](NF-02-admission-flow.md), [State Machines](NF-02-state-machines.md), [Concurrency & Recovery](NF-02-concurrency-recovery.md), [Audit & Security](NF-02-audit-security.md), este relatório e [README](../../README.md). Atualizações de IDs não mudam decisões anteriores.

## ADR

[ADR NF-02-001 — Capacity Hold without Number Reservation + Atomic Admission Commit](../adr/NF-02-001-capacity-hold-atomic-admission.md) criado no commit 46dc10a, preservado. Realização técnica proposta das regras homologadas, sem escolha de tecnologia.

## Validation

Links locais/IDs/referências verificados; quatro máquinas e três sequências conferidas estruturalmente e contra transições/invariantes, sem afirmar renderização em engine Mermaid ou execução de backend. Pacote humano com 7 fichas padronizadas PENDING; 24 casos de aceite explícitos e 20 invariantes. Reconciliação C1 impede configuração inválida de dois holds para última capacidade. Análise aritmética anterior de 5.151 estados A/H permanece válida; nenhum número real gerado.

NF-00/NF-01/entry brief e tag intactos; nenhuma tecnologia, banco/backend/Interest List/pagamento implementado. Nenhuma oferta publicada, pessoa admitida, posição consumida ou push.

## Git

Branch **codex/nf-02-membership-admission**. Commit inicial NF-02 **46dc10a50bd0c612b51b3313a00887404f307060**; continuação documental sem amend para preservar rastreabilidade. Mensagem: **docs(founders): finalize NF-02 decisions and acceptance readiness**. Hash real da continuação informado na resposta/log. Working tree verificada após commit; sem push.

## Next Human Action

**Review and homologate NF-02 operational decisions.** Nenhuma OD homologada automaticamente.

## Recommended Next Milestone

**NF-03 — Founder System Technical Architecture**, somente após decisões operacionais incorporadas e autorização humana. Objetivo futuro: inspecionar ecossistema e definir integração backend/persistência/transações/auth/NEXACT ID/APIs/autorização/deployment/observabilidade. **READY_AFTER_HUMAN_DECISIONS**, não READY_FOR_ARCHITECTURE ainda. NF-03 não iniciado.

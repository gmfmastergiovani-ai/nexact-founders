# NF-02H — Operational Decisions Homologation

**NF_02_HOMOLOGATED_READY_FOR_ARCHITECTURE** · **7/7 HOMOLOGATED — 0 PENDING**.

Data: 2026-09-11. Autoridade: instrução humana NF-02H, seções 1–46, recebida integralmente. Baseline verificado: branch codex/nf-02-membership-admission, commit 0b3410c03b078345f3876e883820037b64307ec6, working tree limpa. Nenhuma homologação inferida de recomendação do Codex.

## Decisões humanas

- **NF02-OD-01 — OPTION A+ — HOMOLOGATED**: Ready-for-Admission FIFO. ready_for_admission_at após elegibilidade e requisitos prévios; desempate application_id estável. Não eligible_at/Interest List.
- **NF02-OD-02 — OPTION B — HOMOLOGATED**: 48h HOLD. Prazo desde hold_created_at; retry não reinicia.
- **NF02-OD-03 — OPTION B+ — HOMOLOGATED**: Uma extensão administrativa. Até +24h, máximo 72h da criação original; somente antes de expirar, uma vez, com ator/reason/audit.
- **NF02-OD-04 — OPTION C — HOMOLOGATED**: Availability status. Sem contador ordinal exato inicial; exemplos não são copy final.
- **NF02-OD-05 — OPTION C+ — HOMOLOGATED**: Operational capacity pilot. Dimensionar antes da execução; pequenos batches e pausas; admitidos são Founders definitivos.
- **NF02-OD-06 — OPTION B+ — HOMOLOGATED**: Restricted override with hard invariant boundary. Reason/ator/instante/correlação/audit; SECOND REVIEW sensível; nunca violar invariantes.
- **NF02-OD-07 — OPTION A+ — HOMOLOGATED**: Versioned eligibility checklist. eligibility_policy_version e vigência; ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED; mesma régua por origem.

NF02-OD-07 é predecessora lógica de NF02-OD-01. O refinamento A+ da fila altera a recomendação antiga de eligible_at para ready_for_admission_at. Prontidão antecede HOLD; a verificação final do commit exige HOLD válido. Não há dependência circular ou nova decisão humana necessária.

## Refinamentos preservados

Checklist com versão e vigência, sem score secreto, quotas profissionais, compra ou exposição obrigatória. Critérios de aderência/uso/feedback/técnica/integridade/aceite têm estrutura na [consolidação](NF-02-consolidated-specification.md).

Extensão de HOLD exige ator autorizado, reason e audit, não altera prioridade histórica e nunca revive expirado. Retry não muda prazo. Pilot members são Founders reais; pequenos batches e pausa não apagam posição ou membership. Tamanho do piloto não foi inventado.

Availability status não é copy final nem publicação de capacidade. Contador exato futuro exige avaliação específica. Override não pode alterar titular histórico, transferir/reutilizar/duplicar número, ampliar capacidade, reabrir CLOSED ou dispensar Admission Commit. Atos sensíveis exigem SECOND REVIEW.

## Preservação e gates

Admission Commit atômico, idempotente, backend authoritative e auditável; número somente no commit. Capacidade 100, ASSIGNED+RETIRED históricos, HOLD sem ordinal, CLOSED/RETIRED terminais e separação de produto permanecem.

**LEGAL GATE — PENDING FINAL VALIDATION**.
**Universal FD35 — CONDITIONALLY APPROVED COMMERCIAL DIRECTION**.
**REAL COST MARGIN VALIDATION — REQUIRED BEFORE OFFER**.
Product readiness e preparo operacional permanecem gates aplicáveis. Não bloqueiam arquitetura documental; não autorizam coleta, oferta ou piloto.

## Resultado e rastreabilidade

**MEMBERSHIP_SYSTEM_SPEC_COMPLETE** e **READY_FOR_ARCHITECTURE**. Zero conflito material, zero nova OD. Conteúdo concreto da checklist, responsáveis e orçamento/janela piloto são preparações de execução, não pendências das sete escolhas homologadas.

[Registro com data/rationale/dependências](NF-02-decision-register.md), [alternativas preservadas](NF-02-open-decisions.md), [consolidação vigente](NF-02-consolidated-specification.md), [30 casos de aceite](NF-02-acceptance-readiness.md), [relatório](NF-02-execution-report.md), [NF-03 preparado](NF-03-entry-brief.md).

Nenhum backend/banco/auth/Interest List, Founder, número, publicação, FD35 ativo ou push. NF-03 não iniciado.

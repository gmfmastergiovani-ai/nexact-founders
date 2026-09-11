# NF-02 — Decision Register

**7/7 HOMOLOGATED — 0 PENDING**. Data de registro: **2026-09-11**. Autoridade: instrução humana NF-02H, não recomendação autônoma. Baseline: `0b3410c03b078345f3876e883820037b64307ec6`.

[Homologação](NF-02H-operational-homologation.md) · [Alternativas históricas](NF-02-open-decisions.md) · [Especificação consolidada](NF-02-consolidated-specification.md).

| ID | Option | Decision / refinement | Status | Date | Rationale | Dependencies |
|---|---|---|---|---|---|---|
| NF02-OD-01 | A+ | Ready-for-Admission FIFO. ready_for_admission_at após elegibilidade e requisitos prévios; desempate application_id estável. Não eligible_at/Interest List. | HOMOLOGATED | 2026-09-11 | Ordenação transparente entre candidatos efetivamente aptos. | NF02-OD-07 |
| NF02-OD-02 | B | 48h HOLD. Prazo desde hold_created_at; retry não reinicia. | HOMOLOGATED | 2026-09-11 | Reserva finita com prazo previsível. | NF02-OD-01 / NF02-OD-05 |
| NF02-OD-03 | B+ | Uma extensão administrativa. Até +24h, máximo 72h da criação original; somente antes de expirar, uma vez, com ator/reason/audit. | HOMOLOGATED | 2026-09-11 | Recuperação limitada sem reserva indefinida. | NF02-OD-02 / NF02-OD-06 |
| NF02-OD-04 | C | Availability status. Sem contador ordinal exato inicial; exemplos não são copy final. | HOMOLOGATED | 2026-09-11 | Evitar falsa precisão e promessa de número. | NF02-OD-05 |
| NF02-OD-05 | C+ | Operational capacity pilot. Dimensionar antes da execução; pequenos batches e pausas; admitidos são Founders definitivos. | HOMOLOGATED | 2026-09-11 | Limitar admissão pela capacidade comprovada, sem número arbitrário. | NF02-OD-01 / NF02-OD-02 / NF02-OD-07; gates operacionais |
| NF02-OD-06 | B+ | Restricted override with hard invariant boundary. Reason/ator/instante/correlação/audit; SECOND REVIEW sensível; nunca violar invariantes. | HOMOLOGATED | 2026-09-11 | Recuperação controlada com proteção da história. | NF02-OD-03; Legal Gate |
| NF02-OD-07 | A+ | Versioned eligibility checklist. eligibility_policy_version e vigência; ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED; mesma régua por origem. | HOMOLOGATED | 2026-09-11 | Critérios verificáveis sem score secreto/discricionariedade irrestrita. | Legal Gate |

NF02-OD-07 precede logicamente seleção. FIFO oferece capacidade; ordem de commits atribui números. Legal Gate, dados de custo e product readiness permanecem pendentes para execução aplicável, sem impedir READY_FOR_ARCHITECTURE. Sem novas ODs: nenhum conflito material identificado.

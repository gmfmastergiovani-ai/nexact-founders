# NF-02 — Membership Domain

**DOMAIN SPECIFICATION — HOMOLOGATED BY NF-02H**. Fonte: [NF-00 consolidado](NF-00-consolidated-specification.md), [21 decisões NF-00](NF-00-decision-register.md), [NF-01 consolidado](NF-01-commercial-model-consolidated.md), [registro NF-01](NF-01-decision-register.md), [entry brief](NF-02-entry-brief.md) e [ADR NF-00](../adr/NF-00-001-founders-structural-principles.md). Nomes/campos são contrato de domínio proposto, não schema ou tecnologia escolhida.

## Fronteiras e autoridade

Founder é PF. Conta, organização, pagador, licença e assento são relações distintas. Pessoa candidata só adquire identidade histórica Founder no Admission Commit; uma referência interna de pessoa previamente verificada não é Founder Identity.

Interest List é sinal de interesse, separado de application/membership. INTERESTED e INVITED descrevem origem/experiência, não estados de membership. Application State, Hold State, Membership State e Number State têm ciclos próprios. Elegibilidade pessoal não depende de compra; condição Universal FD35 é comercial condicional, sem entitlement ativo automaticamente por admissão.

Founding100 tem100 posições históricas possíveis, sem obrigação de preenchê-las; geração não reabre após encerramento definitivo. Piloto admite Founders reais e consome a mesma sequência, nunca ordinal de teste.

## Modelo conceitual

| Entidade | Campos mínimos propostos | Chaves / relações / restrições |
|---|---|---|
| FounderProgram | program_id, name, policy_version | Programa permanente; 1:N generations |
| FounderGeneration | generation_id, program_id, name, total_capacity=100, admission_status, policy_version, closed_at, version | OPEN/PAUSED/CLOSED; CLOSED terminal; A=100 fecha automaticamente |
| FounderApplication | application_id, generation_id, person_ref, source, application_type, state, eligibility_status, policy_version, submitted_at, eligible_at, ready_for_admission_at, readiness_version, reviewer_ref, decision_ref, version, timestamps | source PUBLIC_APPLICATION/INVITATION; uma candidatura operacional ativa por pessoa/geração; vínculo histórico após encerramento |
| FounderInvitation | invitation_id, generation_id, target_ref mínimo, created_by, created_at, expires_at, accepted_at, state, application_id | CREATED/ACCEPTED/EXPIRED/REVOKED; token não é identidade; aceite cria/vincula mesma avaliação, não número |
| FounderCapacity | generation_id, accounting_version, reconciliation_at; projeções A/H/free | Agregado de coordenação; números/holds autoritativos, contadores só materialização transacional conferível |
| FounderCapacityHold | hold_id, generation_id, application_id, person_ref, state, hold_created_at, hold_expires_at, renewal_count, policy_version, version | Nenhum ordinal/number_id; no máximo um HOLD válido por pessoa/geração |
| FounderMembership | membership_id, generation_id, person_ref, number_id, application_id, admission_operation_id, founder_since, state, version, timestamps | Um por pessoa/geração, inclusive CLOSED; número obrigatório e único no commit; estado ACTIVE/SUSPENDED/CLOSED |
| FounderNumber | number_id, generation_id, ordinal, membership_id, original_person_ref, committed_at, retired_at, state | Unique(generation,ordinal), range1–100; titular/ordinal não mutáveis; ASSIGNED/RETIRED persistidos |
| FounderIdentityLink | link_id, membership_id, person_ref, account_subject_ref, verification_ref, state, valid_from, valid_to, reason_ref | Histórico de vínculo da mesma PF; ativa somente após verificação; recuperação não transfere pessoa/ordinal |
| FounderAuditEvent | event_id, event_type, actor_ref/type, subject_ref/type, generation_id, timestamp, correlation_id, reason_code, metadata_allowlist, operation_id | IDs internos e payload mínimo; transição crítica + evento atômicos |
| PersonReference | person_ref, verification_state, verification_ref, canonical_status | Sujeito estável interno, não e-mail/nome como chave; resolução de duplicidade anterior à admissão |
| EligibilityReview | review_id, application_id, eligibility_policy_version, effective_from, evidence_refs, reviewer_ref, outcome, reason_codes, decided_at | Checklist versionado homologado; ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED; mesma régua por origem; histórico não sobrescrito |
| AdmissionRequirements | requirement_set_version, application_id, person_verification_ref, acceptance_refs, completed_at | Requisitos de admissão/Termos aplicáveis; não confundir consentimento público |
| OperationRecord | scope, idempotency_key, request_fingerprint, actor_scope, status, result_refs, created_at, completed_at | Unique(scope,key); resultado de admissão persistido junto ao commit; sem token/PII na chave |
| NotificationOutbox | message_id, event_id, destination_ref, template_version, delivery_state, attempts | Efeito pós-commit, falhas não desfazem admissão; sem promessa de envio neste marco |
| PilotWindow | window_id, generation_id, admission_budget, active_hold_budget, opens_at, closes_at, support_capacity_ref, version | Parâmetros TBD; limitador adicional à capacidade global, nunca posições extras |

AVAILABLE é condição conceitual de ordinal ainda não atribuído; não requer100 linhas pré-alocadas. FounderNumber persistido nasce ASSIGNED; nenhum HELD number. Membership só nasce junto ao número e vínculo verificado; não criar membership incompleto para provisionar conta.

## Parâmetros operacionais homologados — NF-02H

EligibilityReview registra eligibility_policy_version e vigência; checklist sem score secreto, com ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED. FounderApplication registra ready_for_admission_at após elegibilidade e requisitos prévios, antes de HOLD; fila por timestamp e application_id estável. Expiração de HOLD não apaga prioridade histórica; prontidão final para commit exige reserva válida e revalidação.

FounderCapacityHold começa com 48h e renewal_count=0. Uma extensão administrativa de até +24h, antes da expiração, eleva renewal_count para 1 e nunca excede 72h desde hold_created_at. Os nomes created_at/expires_at usados nos contratos anteriores correspondem a hold_created_at/hold_expires_at, sem relógios independentes. Extensão exige reason/actor/audit e não muda prioridade ou atribui ordinal.

PilotWindow é dimensionada por capacidade operacional comprovada, com budgets/batches definidos antes de operar; pausa não altera memberships nem posições históricas. Display inicial é availability status; contagem exata permanece interna. Override restrito exige SECOND REVIEW sensível e jamais viola I01–I20. [Registro das sete homologações](NF-02-decision-register.md).

## Identidade e duplicidade real

Constraints garantem unicidade por person_ref canônico, não descobrem automaticamente que duas contas são a mesma PF. Antes de HOLD/admissão, verificar sujeito e resolver suspeita de duplicidade por processo minimizado/auditável (NF02-OD-07). Em ambiguidade, IDENTITY_VERIFICATION_REQUIRED ou IDENTITY_CONFLICT: não admitir preventivamente e depois “fundir números”.

Se duplicidade humana for descoberta depois, revisão sensível com trilha histórica, sem reatribuir/apagar ordinal para liberar capacidade. Não fingir garantia biométrica/documental inexistente; método e evidências dependem de Legal Gate. Migração de conta da mesma pessoa altera vínculo, não Founder Since ou titular.

## Fontes autoritativas

- Posições consumidas A: FounderNumber historicamente atribuído, incluindo RETIRED, vinculado ao membership.
- H: holds ACTIVE cujo expires_at>tempo autoritativo de decisão; expiração materializada no caminho de escrita ou reconciliada sob mesma coordenação.
- free=100−A−H; frontend/caches são projeções, nunca autoridade.
- Próximo ordinal: registro histórico confirmado sob coordenação exclusiva da geração; não frontend, fila, timestamp de formulário ou contador fora da transação.
- Membership/estado: FounderMembership e transições persistidas; application ADMITTED é projeção confirmada na mesma transação.
- Founder Since: instante autoritativo do Admission Commit, não criação da conta ou envio de confirmação.

## Lifecycle separado de produtos

ACTIVE↔SUSPENDED; ACTIVE/SUSPENDED→CLOSED; CLOSED terminal e número RETIRED na mesma transação. Suspeita/chargeback não é fraude automática; investigação e suspensão quando apropriado, encerramento só por processo validado. Motivos jurídicos/prazos/recurso não finalizados.

Cancelar produto/assinatura, falha de pagamento ou recusa de Beta não fecha membership automaticamente. Entitlements são avaliados separadamente; Founder Identity histórica não significa licença ativa.

Exclusão de conta: processo validado de minimização/desvinculação; encerramento quando aplicável leva a RETIRED, não reciclagem. Preservar marcador histórico mínimo somente quando juridicamente cabível; não definir retenção eterna. Morte/sucessão não transfere número; direitos patrimoniais separados. [Privacidade/auditoria](NF-02-audit-security.md).

## Reconciliação de fontes

1. NF-00 Data Model/ADR antigos descreviam HELD number e HOLD como proposta: OD-20 posterior homologou capacidade sem ordinal; prevalece decisão homologada, histórico não editado.
2. “Última vaga, dois commits” do prompt não autoriza dois HOLDs válidos sobre a mesma capacidade; [concorrência](NF-02-concurrency-recovery.md) distingue disputa por HOLD e tentativa de commit sem HOLD.
3. NF-00 guardou percentuais TBD; NF-01F definiu direção35% condicional posteriormente. NF-02 não reabre economia nem cria requisito de pagamento para admissão.
Sem conflito novo que exija desfazer baseline. [Sete decisões operacionais homologadas](NF-02-decision-register.md).

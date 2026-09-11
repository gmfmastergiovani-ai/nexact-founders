# NF-02 — Membership Domain

**DOMAIN SPECIFICATION — READY FOR HUMAN DECISIONS**. Fonte: [NF-00 consolidado](NF-00-consolidated-specification.md), [21 decisões NF-00](NF-00-decision-register.md), [NF-01 consolidado](NF-01-commercial-model-consolidated.md), [registro NF-01](NF-01-decision-register.md), [entry brief](NF-02-entry-brief.md) e [ADR NF-00](../adr/NF-00-001-founders-structural-principles.md). Nomes/campos são contrato de domínio proposto, não schema ou tecnologia escolhida.

## Fronteiras e autoridade

Founder é PF. Conta, organização, pagador, licença e assento são relações distintas. Pessoa candidata só adquire identidade histórica Founder no Admission Commit; uma referência interna de pessoa previamente verificada não é Founder Identity.

Interest List é sinal de interesse, separado de application/membership. INTERESTED e INVITED descrevem origem/experiência, não estados de membership. Application State, Hold State, Membership State e Number State têm ciclos próprios. Elegibilidade pessoal não depende de compra; condição Universal FD35 é comercial condicional, sem entitlement ativo automaticamente por admissão.

Founding100 tem100 posições históricas possíveis, sem obrigação de preenchê-las; geração não reabre após encerramento definitivo. Piloto admite Founders reais e consome a mesma sequência, nunca ordinal de teste.

## Modelo conceitual

| Entidade | Campos mínimos propostos | Chaves / relações / restrições |
|---|---|---|
| FounderProgram | program_id, name, policy_version | Programa permanente; 1:N generations |
| FounderGeneration | generation_id, program_id, name, total_capacity=100, admission_status, policy_version, closed_at, version | OPEN/PAUSED/CLOSED; CLOSED terminal; A=100 fecha automaticamente |
| FounderApplication | application_id, generation_id, person_ref, source, application_type, state, eligibility_status, policy_version, submitted_at, eligible_at, reviewer_ref, decision_ref, version, timestamps | source PUBLIC_APPLICATION/INVITATION; uma candidatura operacional ativa por pessoa/geração; vínculo histórico após encerramento |
| FounderInvitation | invitation_id, generation_id, target_ref mínimo, created_by, created_at, expires_at, accepted_at, state, application_id | CREATED/ACCEPTED/EXPIRED/REVOKED; token não é identidade; aceite cria/vincula mesma avaliação, não número |
| FounderCapacity | generation_id, accounting_version, reconciliation_at; projeções A/H/free | Agregado de coordenação; números/holds autoritativos, contadores só materialização transacional conferível |
| FounderCapacityHold | hold_id, generation_id, application_id, person_ref, state, created_at, expires_at, renewal_count, policy_version, version | Nenhum ordinal/number_id; no máximo um HOLD válido por pessoa/geração |
| FounderMembership | membership_id, generation_id, person_ref, number_id, application_id, admission_operation_id, founder_since, state, version, timestamps | Um por pessoa/geração, inclusive CLOSED; número obrigatório e único no commit; estado ACTIVE/SUSPENDED/CLOSED |
| FounderNumber | number_id, generation_id, ordinal, membership_id, original_person_ref, committed_at, retired_at, state | Unique(generation,ordinal), range1–100; titular/ordinal não mutáveis; ASSIGNED/RETIRED persistidos |
| FounderIdentityLink | link_id, membership_id, person_ref, account_subject_ref, verification_ref, state, valid_from, valid_to, reason_ref | Histórico de vínculo da mesma PF; ativa somente após verificação; recuperação não transfere pessoa/ordinal |
| FounderAuditEvent | event_id, event_type, actor_ref/type, subject_ref/type, generation_id, timestamp, correlation_id, reason_code, metadata_allowlist, operation_id | IDs internos e payload mínimo; transição crítica + evento atômicos |
| PersonReference | person_ref, verification_state, verification_ref, canonical_status | Sujeito estável interno, não e-mail/nome como chave; resolução de duplicidade anterior à admissão |
| EligibilityReview | review_id, application_id, criteria_version, evidence_refs, reviewer_ref, outcome, reason_codes, decided_at | Critérios humanos PENDING; mesma régua para origens; histórico não sobrescrito |
| AdmissionRequirements | requirement_set_version, application_id, person_verification_ref, acceptance_refs, completed_at | Requisitos de admissão/Termos aplicáveis; não confundir consentimento público |
| OperationRecord | scope, idempotency_key, request_fingerprint, actor_scope, status, result_refs, created_at, completed_at | Unique(scope,key); resultado de admissão persistido junto ao commit; sem token/PII na chave |
| NotificationOutbox | message_id, event_id, destination_ref, template_version, delivery_state, attempts | Efeito pós-commit, falhas não desfazem admissão; sem promessa de envio neste marco |
| PilotWindow | window_id, generation_id, admission_budget, active_hold_budget, opens_at, closes_at, support_capacity_ref, version | Parâmetros TBD; limitador adicional à capacidade global, nunca posições extras |

AVAILABLE é condição conceitual de ordinal ainda não atribuído; não requer100 linhas pré-alocadas. FounderNumber persistido nasce ASSIGNED; nenhum HELD number. Membership só nasce junto ao número e vínculo verificado; não criar membership incompleto para provisionar conta.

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
Sem conflito novo que exija desfazer baseline. [Decisões operacionais pendentes](NF-02-open-decisions.md).

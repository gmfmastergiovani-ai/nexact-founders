# NF-00 — Conceptual Data Model

Status: modelo conceitual, sem schema executável, banco, autenticação ou backend. As políticas propostas devem ser homologadas antes da implementação. Identificadores opacos e estáveis; datas de eventos em UTC; apresentação localizada. E-mail, número exibido e nome público não são chaves de identidade.

## 1. Entidades principais

| Entidade | Finalidade e identificador | Relações / atributos mínimos | Estados |
|---|---|---|---|
| FounderProgram | Programa duradouro; program_id | nome, policy_version; possui gerações | DRAFT, ACTIVE, ARCHIVED |
| FounderGeneration | Coorte histórica; generation_id | program_id, code único no programa, capacity=100, opened_at, closed_at, contador histórico | DRAFT, OPEN, PAUSED, CLOSED |
| FounderMembership | Fato de admissão e situação operacional; membership_id | generation_id, subject_id interno, application_id, admitted_at, activated_at, terms_version, closure_reason restrito | PENDING_ACTIVATION, ACTIVE, SUSPENDED, CLOSED |
| FounderNumber | Posição histórica; number_id | generation_id, ordinal 1..100, membership_id após atribuição, assigned_at, retired_at | AVAILABLE, ASSIGNED, RETIRED |
| FounderBenefit | Definição versionada de benefício; benefit_id + version | programa/geração elegível, classe, escopo, condições, duração e mecanismo, approval_ref | DRAFT, APPROVED, WITHDRAWN |
| FounderBenefitEntitlement | Concessão individual independente; entitlement_id | membership_id, benefit_id/version, offer_id, beneficiary_scope, período, condições e motivo de suspensão | PENDING, ACTIVE, SUSPENDED, EXPIRED, REVOKED |
| FounderContribution | Feedback e contribuição; contribution_id | membership_id ou autoria removida conforme política, categoria, produto/versão, conteúdo restrito, duplicate_of, histórico | SUBMITTED, TRIAGED, NEEDS_INFO, UNDER_REVIEW, PLANNED, DECLINED, DUPLICATE, IN_PROGRESS, RELEASED, CLOSED |
| FounderApplication | Candidatura e elegibilidade; application_id | generation_id, applicant_ref, origem convite/candidatura, critérios/versão, resultado, offer_ref | DRAFT, SUBMITTED, UNDER_REVIEW, ELIGIBLE, REJECTED, OFFERED, ACCEPTED, COMPLETED, WITHDRAWN, EXPIRED |
| FounderAuditEvent | Fato auditável; event_id | agregado/id, tipo, ator ou serviço, função, instante, motivo, correlation_id, idempotency_ref, delta mínimo | Evento registrado; correção por novo evento |

A classificação de benefício usa Guaranteed / Conditional / Experimental / Recognition. APPROVED requer campos comerciais resolvidos ou expressamente não aplicáveis. Nenhuma entidade desta especificação corresponde a um benefício ou membro efetivamente criado.

## 2. Conceitos auxiliares necessários

| Conceito | Finalidade / relações | Estados ou invariantes |
|---|---|---|
| FounderSubject | Identidade interna canônica, subject_id; tipo PF recomendado, eventual PJ depende de OD-08 | Dados identificadores segregados; um titular não vira outro por troca de login |
| ExternalIdentityLink | Liga subject_id a futuro NEXACT ID por issuer + external_subject | Vínculo verificado e único; desvincular não apaga atribuição |
| OrganizationAffiliation | Relação sujeito–organização com validade e papel | Vínculo não concede Founder Number à organização |
| FounderOffer / Acceptance | Oferta imutável aceita; offer_id/version e acceptance_id | DRAFT, ISSUED, ACCEPTED, EXPIRED, WITHDRAWN; versão, validade e evidência de aceite |
| AdmissionAttempt | Coordena condições de uma admissão; attempt_id | PENDING, HELD, READY, COMMITTED, FAILED, EXPIRED; chave idempotente; no máximo um commit |
| AdmissionHold | Reserva capacidade sem reservar ordinal; hold_id | HELD, CONSUMED, EXPIRED, RELEASED; generation_id, attempt_id, expires_at; um válido por candidato/geração |
| PaymentReference | Evidência externa quando aplicável; payment_ref_id | PENDING, CONFIRMED, FAILED, REFUNDED, DISPUTED; provider_event_id único, oferta, valor/moeda e reconciliação; sem dados de cartão |
| PublicProfile / ConsentRecord | Projeção pública separada e prova do opt-in | HIDDEN, PUBLISHED; consent_id, finalidade, campos, versão, granted_at/revoked_at; ausente = oculto |
| ContributionVote | Voto opcional de membro em contribuição | Único por membership/item; revogável; tratamento de duplicata sem multiplicar voto |
| ActivationTask / ReconciliationCase | Entrega recuperável após commit e tratamento de divergências | PENDING, RUNNING, SUCCEEDED, FAILED; caso OPEN/RESOLVED; correlação e tentativas auditadas |

Pagamento não aplicável é condição explícita da tentativa, não um PaymentReference fictício. CLOSED do membership e RETIRED do número não se confundem com DISPUTED do financeiro. Histórico de status é auditável por eventos; “estado atual” é uma projeção controlada.

## 3. Cardinalidades

- FounderProgram 1:N FounderGeneration; cada geração pertence a exatamente um programa.
- Founding 100 possui exatamente 100 posições conceituais possíveis, materializáveis no futuro; 0..100 memberships admitidos ao longo de toda a sua história.
- FounderGeneration 1:N FounderApplication e FounderMembership; cada membership corresponde a uma candidatura concluída, incluindo convite registrado como candidatura.
- FounderSubject 1:N memberships entre gerações; no máximo um por geração enquanto houver vínculo identificável e política de retenção aplicável.
- FounderMembership 1:1 FounderNumber atribuído. AVAILABLE não tem membership. RETIRED conserva marcador da atribuição, com dados pessoais elimináveis.
- FounderMembership 1:N entitlements e contribuições; benefício versionado 1:N concessões. Pode haver zero entitlements ativos com identidade histórica válida.
- Application 1:N tentativas; tentativa tem 0..1 HOLD, 0..1 admissão e 0..N eventos financeiros correlacionados. Tentativa nova após falha revalida oferta/capacidade.
- Membership e demais agregados 1:N AuditEvents. Eventos financeiros repetidos não geram múltiplos efeitos.
- Subject 0..N vínculos externos e organizacionais; escopo de entitlement pode apontar à organização aprovada, sem alterar titular do membership.

## 4. Invariantes e comandos

1. `(generation_id, ordinal)` é único; ordinal inteiro entre 1 e 100 para Founding 100. Uma vez ASSIGNED, titular histórico e ordinal não são editáveis por comando comum.
2. Não existe membership pré-admitido sem número: candidatura/tentativa atendem a pré-admissão. PENDING_ACTIVATION nasce no mesmo commit da atribuição.
3. Próximo ordinal = quantidade histórica de atribuições + 1, sob serialização; não usar sequência que consuma ordinais em rollback. Atribuição, contador e fechamento são atômicos.
4. `historical_assigned + valid_holds <= capacity`. RETIRED conta no primeiro termo; expiração usa relógio do servidor. Remover dados pessoais não decrementa contadores.
5. CLOSED de geração por lotação é terminal. RETIRED de número é terminal. Uma nova geração não pode usar o código Founding 100 para contornar o limite.
6. Um comando idempotente mantém mesmo resultado; unicidade de chave deve incluir escopo/operacão, sem aceitar reuso com payload diferente. Fonte financeira externa exige autenticação e deduplicação próprias.
7. Concessão aponta para versão aprovada e aceita quando contratual; sua alteração não muda a identidade ou a oferta original.
8. Perfil só PUBLISHED com autorizações vigentes para todos os campos publicados. Serviços públicos recebem projeção mínima, jamais a linha operacional completa.
9. Mudanças administrativas registram ator, função, motivo, versão anterior/nova e correlação, minimizando dados pessoais. Exclusão de payload pessoal pode ser auditada sem reproduzir o dado excluído.
10. Autoria e dados de candidaturas podem ser eliminados/desvinculados conforme política; números permanecem indisponíveis. Não prometer detecção perfeita de reingresso após anonimização irreversível. Tensão entre prevenção de duplicidade e retenção deve ser resolvida em OD-18, sem guardar identificadores secretos indefinidamente.

Comandos futuros: SubmitApplication, ReviewEligibility, IssueOffer, AcceptOffer, AcquireHold, ExpireHold, RecordFinancialFact, CommitAdmission, ActivateMembership, Grant/Suspend/RevokeEntitlement, CloseMembershipAndRetireNumber, Publish/HideProfile, ProcessPrivacyRequest. Comandos administrativos não incluem “trocar titular”, “reutilizar número” ou “reabrir Founding 100 lotado”.

## 5. Preparação para integrações

NEXACT ID resolve autenticação futura e associa identidade verificada ao subject_id existente. Organizações/equipes recebem escopos de licença separados. Catálogo de produtos fornece referências estáveis, sem importar automaticamente todos os produtos como elegíveis. Feedback Center referencia membership e contribuição conforme permissões. Apps Desktop/Web/Mobile consultam entitlements autorizados; badge ou certificado nunca concede licença.

Eventos conceituais: MembershipAdmitted, MembershipActivated, NumberRetired, EntitlementChanged, ProfileConsentChanged e GenerationClosed. Publicação assíncrona precisa de registro durável no commit, reentrega idempotente e controle de versão; payload mínimo. Nenhum provedor ou protocolo é obrigatório nesta fase.

## 6. Dados e auditabilidade

Separar registro técnico mínimo, identidade pessoal, conteúdo de feedback, prova financeira e projeção pública. Definir matriz de retenção, acessos e descarte antes da coleta. Auditoria resistente a alteração não exige payload pessoal imutável para sempre: eventos podem referenciar evidência segregada que expira. Backups e projeções devem participar do procedimento de exclusão e restauração, evitando republicação acidental.

Aceitação futura: cenários de concorrência, replay, expiração, crash e reconciliação do [ciclo de vida](NF-00-membership-lifecycle.md); mais revogação pública, apagamento/desvinculação, ausência de entitlement após cancelamento e manutenção do contador histórico. NF-00 verifica apenas coerência documental.

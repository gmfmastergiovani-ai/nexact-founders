# NF-02 — Audit & Security

**REQUIREMENTS — NOT IMPLEMENTED**. LEGAL GATE — PENDING FINAL VALIDATION. Nenhum auth provider, banco, cloud ou framework selecionado.

## Eventos

| Evento | Momento / transação |
|---|---|
| APPLICATION_CREATED / APPLICATION_SUBMITTED | Criação/submissão duráveis |
| INVITATION_CREATED / INVITATION_ACCEPTED / INVITATION_REVOKED / INVITATION_EXPIRED | Ciclo de convite, sem número |
| ELIGIBILITY_APPROVED / ELIGIBILITY_REJECTED / ELIGIBILITY_REOPENED | Decisão/versionamento da revisão |
| READINESS_CONFIRMED / READINESS_INVALIDATED | ready_for_admission_at, versão e motivo; FIFO sem backdating |
| PILOT_BATCH_AUTHORIZED / PILOT_PAUSED | Orçamento/janela e pausa sem alterar histórico |
| APPLICATION_WITHDRAWN | Desistência e eventual liberação de hold |
| HOLD_CREATED / HOLD_RENEWED | Reserva/renovação válida sem ordinal |
| HOLD_EXPIRED / HOLD_RELEASED / HOLD_CANCELLED | Terminalização e capacidade correspondente |
| ADMISSION_COMMITTED / HOLD_CONSUMED | Número+membership+link+consumo, mesma transação |
| MEMBERSHIP_SUSPENDED / MEMBERSHIP_RESTORED | Estado operacional revisado |
| MEMBERSHIP_CLOSED / FOUNDER_NUMBER_RETIRED | Encerramento definitivo atômico |
| IDENTITY_LINK_VERIFIED / IDENTITY_LINK_REPLACED / IDENTITY_LINK_REVOKED | Mesma pessoa, evidência e histórico mínimos |
| GENERATION_PAUSED / GENERATION_CLOSED | Bloqueio operacional/terminal; fechamento automático100 |
| ADMIN_EXCEPTION_REQUESTED / APPROVED / REJECTED | Dupla revisão quando exigida, sem burlar invariantes |
| INTEGRITY_CHECK_FAILED / OPERATION_REPLAYED | Diagnóstico/replay, sem novo evento de admissão |

Falha de operação pode gerar evento de tentativa separado, mas nunca ADMISSION_COMMITTED antes de commit real. Replay não duplica evento de sucesso. Diagnostic logs não substituem audit trail.

## FounderAuditEvent

event_id único, event_type, actor_ref/type, subject_ref/type, generation_id, timestamp autoritativo, correlation_id, operation_id, reason_code, metadata allowlist, versões antes/depois e evidence_ref quando necessário. Sem tokens, documentos pessoais, mensagens completas, dados de pagamento ou segredos em metadata.

Reason é obrigatório em decisões/rejeições/override/suspensão/encerramento. Correção de auditoria por evento compensatório referenciado, não reescrever evidência silenciosamente. Acesso restrito, integridade verificável e trilha de acesso; retenção por finalidade sujeita a validação jurídica. Requisitos de integridade não concedem armazenamento perpétuo de PII.

## Autorização proposta — least privilege

| Papel | Pode | Não pode |
|---|---|---|
| Program Owner | Aprovar políticas/janelas/pausa e encaminhar exceções | Escolher ordinal, reciclar número, admitir sem gates |
| Admission Reviewer | Revisar critérios/evidências, registrar decisão, solicitar hold no fluxo autorizado | Mudar capacidade100, preço comercial, identidade histórica |
| Sensitive Exception Reviewer | Segunda revisão independente de encerramento/recuperação/exceção conforme política | Autoaprovar a própria solicitação sensível |
| Support | Consultar mínimo necessário, orientar recuperação, solicitar correção | Admitir, encerrar definitivamente ou alterar número |
| System | Executar comandos autorizados/expiração/commit e outbox sob escopo restrito | Atribuir privilégio humano ou criar bypass |
| Candidato autenticado no próprio escopo | Submeter/desistir/completar requisitos/solicitar commit autorizado | Ler outros candidatos ou definir person_ref/ordinal arbitrário |

Pessoa pode acumular papéis conforme NF-00, mas NF02-OD-06 B+ homologada exige separar solicitante e aprovador para atos sensíveis; se indisponível, aguardar revisão, não bypass silencioso. Mapeamento de identidades reais/RBAC será posterior.

## Manual Override

NF02-OD-06 B+ HOMOLOGATED: comandos restritos de revisão/recuperação, sempre reason, actor, timestamp, correlation ID, audit event e versão. Exceções de elegibilidade, suspensão/closure sensível, recuperação excepcional e alteração administrativa relevante exigem SECOND REVIEW. Detalhamento na arquitetura e Legal Gate. Renovação respeita limites homologados. Nunca existe override para I01–I20: sem duplicar ordinal, reutilizar RETIRED, aumentar100, escolher número ou admitir PF não verificada. Exceção operacional não autoriza furar FIFO nem inventar prioridade; mantém checklist/requisitos homologados. HARD INVARIANTS proíbem duplicar número, reutilizar RETIRED, exceder 100, transferir número/titular, reabrir CLOSED, reservar ordinal em HOLD e criar Founder sem Admission Commit auditável.

## Controles técnicos e operacionais futuros

Backend autoritativo; fronteira transacional local para conjunto de admissão; unique constraints e referências; coordenação da geração; versões para detectar stale review; idempotência; audit e outbox; RBAC com checagem a cada comando/replay; testes de integridade/backup/restauração; rate limiting de candidatura/convite/retry/consulta conforme escopo sem inventar cotas quantitativas. Chave de idempotência não é credencial.

Monitorar inconsistência A/H/ordinal, replay excessivo, tentativa de acesso cruzado, holds expirados não materializados, falha de outbox e erro persistente. Sem monitor/automação criado agora. Contador no frontend não libera escrita.

## Privacidade e conflitos sensíveis

Coletar somente dados relevantes aprovados para candidatura e verificação; separar contato, evidências restritas e trilha operacional. Não presumir CPF/documento/biometria obrigatórios. Critérios de elegibilidade não podem exigir dados excessivos ou score opaco. Perfil/diretório público não integra lançamento inicial; publicação futura opt-in e gate próprio.

Account deletion: verificar escopo do pedido, minimizar/desvincular conforme regras válidas; quando encerrar membership, RETIRED permanece consumido com marcador mínimo cabível, sem inventar prazo/base legal. Se retenção necessária para invariantes conflitar com exigência jurídica, resolver com Legal Gate antes da operação; não reter PII “porque é imutável”.

Fraud/violation: investigação, evidências e suspensão quando apropriado antes de fechamento definitivo; chargeback não significa fraude. Motivos jurídicos/prazos/recurso exigem validação; não escrever Termos finais. Death/succession: sem transferência/herança do número; direitos patrimoniais separados.

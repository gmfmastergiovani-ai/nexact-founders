# NF-03 — Identity & RBAC

[Inspeção E1–E4](NF-03-technology-decision-matrix.md) encontrou autenticação real em código e mocks/adapters distintos, não uma prova de issuer/pessoa canônica unificada. **NF03-OD-01 PENDING HUMAN DECISION**. Não implementar NEXACT ID dentro de Founders.

## Person Identity Contract v1

| Campo | Significado |
|---|---|
| person_id | PF canônica estável, opaca, independente de auth provider |
| identity_status | VERIFIED / REVIEW_REQUIRED / BLOCKED / UNAVAILABLE (mapping explícito) |
| verified_attributes | Allowlist mínima com verification_ref, verified_at e método/versão; não documentos brutos |
| created_at / identity_revision | Instante de identidade e revisão, não Founder Since |
| auth_subject_ref | Par issuer/subject autenticado, distinto de person_id |
| verified_at / valid_until | Freshness de verificação backend para operação |
| correlation_id | Rastreabilidade sem segredo |

Port resolvePerson(authenticated_context) e verifyContinuity(previous_person,new_subject). Provedor inexistente/incompleto retorna UNAVAILABLE, nunca PF sintética em produção. Verificação de email não equivale a unicidade de PF. E1 userId pode ser candidato ao mapping apenas após contrato autorizado; não presumir equivalência com User E2 ou sub E3. Nenhuma fusão por email/nome.

Auth adapter valida assinatura/issuer/audience/expiração e sessão/revogação conforme autoridade definida. Founders recebe contexto autorizado, não senha, JWT secret ou refresh token. Identity grants preflight devem ter revisão e validade limitada; commit revalida projeção/revisão local sob lock. Revogações recebidas serializam a referência; atraso de revogação é risco residual contratual, não transação distribuída. Política operacional de freshness precisa validar requisito de risco antes de piloto; indisponível/freshness vencida → fail closed para novas mutações. Ler resultado prévio exige autenticação vigente.

Conta trocada não troca pessoa/membership/número/Founder Since. Recuperação excepcional exige evidência mínima e SECOND REVIEW; subject externo antigo revogado na mesma atualização local. Morte/organização não transferem pessoa. Organization só associação/pagador/subscription/seats, fora do ownership de número.

## Permissões candidatas

| Papel | Grants | Limites |
|---|---|---|
| Program Owner | founders.policy.manage, pilot.manage, admissions.pause/resume, exceptions.request | Sem bypass, sem atribuir ordinal ou autoaprovar ato sensível |
| Admission Reviewer | applications.read/review, eligibility.decide, holds.allocate/extend se autorizado | Escopo da geração; checklist versionado; sem alterar titular |
| Sensitive Exception Reviewer | sensitive-actions.review | Actor diferente do requester; não editar payload aprovado |
| Support | own-scope support.read, recovery.request | Sem admitir, encerrar ou extrair PII ampla |
| System | holds.expire, outbox.dispatch, reconcile.run | Workload identity escopada; sem decisão humana de elegibilidade |
| Candidato | applications.self.create/read/withdraw, invitations.self.accept, admissions.self.commit, membership.self.read | Subject derivado; não escolher person_id/ordinal/role |

Permissões servidor por action/resource/generation/subject; negar por padrão, reautorizar cada request/replay. JWT role de cliente não é autorização. E1 AuthContext userId/sessionId não implementa esses grants sozinho. UI/Admin chama API, nunca DB. Sem “super-admin” com setState arbitrário.

## SECOND REVIEW técnico

PendingAction guarda action_id, target, target_version, payload_hash, requester, reason, created_at, expiration_control e estado REQUESTED. ApprovalRecord registra second_actor, decisão e timestamp; diferentes atores, ambos autorizados. APPROVED não executa sozinho: comando de execução revalida versão, conteúdo, permissões e hard invariants na transação; marca EXECUTED junto ao efeito/audit. Payload alterado → invalidar aprovação; alvo mudou → nova revisão; retry retorna mesma execução.

Ações sensíveis: exceção de elegibilidade, suspensão/closure sensível, recuperação excepcional e alteração administrativa relevante. Sem aprovação válida, não executar. Aprovação nunca permite reusar RETIRED, reabrir CLOSED, transferir PF, exceder100, furar FIFO por privilégio ou criar Founder sem commit.

## Privacidade

Somente referências de pessoa e evidência mínima; perfil completo fica na autoridade Identity. Busca por person_id em registros/links/audit controla acesso, export, correção, unlink/anonymization conforme validação legal; sem exclusão em cascata de histórico. Terms acceptance contém versão/aceite/referência; nenhum texto completo por membership. Auditoria não guarda senha, token, documento bruto ou alegação desnecessária. Retention capability por classe/finalidade, períodos não definidos aqui.

**LEGAL GATE — PENDING FINAL VALIDATION**; não é satisfeito por arquitetura. **FOUNDER SYSTEM SECURITY REVIEW** exige testar authn/authz, impersonação, cross-subject, grants revogados, recuperação e SECOND REVIEW.

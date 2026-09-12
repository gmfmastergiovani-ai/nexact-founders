# NF-03 — Security Threat Model & Architecture Risk Register

Trust boundaries: browser/ingress → auth adapter → authorized use case → transação DB; worker → providers; operadores → pending action/second review; DBA/backup → recovery. Mocks/headers de desenvolvimento observados em outros projetos não são credenciais de produção Founders.

| Risco | Nível | Mitigação / prova futura |
|---|---|---|
| Duplicate admission / race | HIGH | Unique pessoa/ordinal, geração lock, atomicidade e teste concorrente real |
| Transaction failure / response lost | HIGH | Rollback integral, resultado idempotente durável, teste fault injection |
| Capacity exhaustion / fake applications | HIGH | Auth/verificação antes de hold, FIFO, um ACTIVE/PF, expiração e rate limit |
| Invitation abuse | MEDIUM | Token aleatório com hash, expiração, aceite único, mesmos critérios e nenhuma prioridade |
| Privilege escalation / cross-subject | HIGH | Contexto verificado, grants servidor, scoping geração/sujeito, rejeitar input de role/person |
| Admin override abuse | HIGH | Comandos fechados, reason/audit, SECOND REVIEW, hard DB guards e sem DDL runtime |
| Idempotency abuse / replay | HIGH | Escopo/fingerprint, limites de payload/key, reautorizar replay, não logar key/token |
| Enumeration | MEDIUM | IDs opacos, respostas uniformes, apenas própria membership, rate limit de verify/lookup |
| PII duplication/exposure | HIGH | Person refs, dados mínimos, payload/log allowlist, export restrito, sem perfil automático |
| Audit tampering/loss | HIGH | Critical audit no tx, role append, cópia externa/control plane segregado, restore prova história |
| Auth coupling / issuer divergente | HIGH | Person contract + NF03-OD-01; sem matching por email |
| Provider lock-in | MEDIUM | Ports, pg/SQL/versionedcontracts/container; migration possui custo explícito |
| Scheduler assumptions | HIGH | Query-time expiry; teste job atrasado/igualdade expiry |
| Premature microservices | MEDIUM | Módulo E1, DB transacional único local; extração só com evidência |
| Downstream drift | HIGH | Outbox/inbox, versões, reconciliação; consumidor não escreve fonte |
| Deployment coupling | MEDIUM | Contratos/ports, migrations compatíveis, app/worker versionados; sem UI obrigatória |
| Incomplete Legal Gate | HIGH | Bloquear coleta/operação aplicável, política de retenção não inventada |
| Backup restaurado incompleto / split-brain | HIGH | Fencing, durabilidade comprovada e bloqueio se histórico incompleto; NF03-OD-02 |
| Segredo em cliente / entrada SQL | HIGH | Secrets manager operacional, SQL parametrizado/DTO allowlist, scanners/pen tests |

Níveis são risco arquitetural inerente, não certificação de mitigação executada.

## Abuse boundaries

Applications: IP/rede+sujeito e limites de payload/reenvio. Invitation acceptance: token hash, sujeito, origem confiável e uniformidade. HOLD actions: sujeito/geração/ator, rate limit independente de free capacity; acesso apenas após requisitos. Admin sensitive operations: actor/action/target, second review e alertas. Quotas quantitativas configuradas com operação, não números arbitrários NF-03. Rate limiting distribuído futuro deve corresponder ao número de réplicas; memória local não controle exclusivo.

Token assinado não implica autorização em recurso. Cookie adapter, se adotado, precisa CSRF/SameSite/CORS/origin; bearer usa claims/verificação/session checks. Ingress confiável deve remover headers de identidade do cliente; não confiar em headers demonstrativos E3. Auth outage não permite modo mock.

## Gates antes de Controlled Pilot

**FOUNDER SYSTEM SECURITY REVIEW**: auth, autorização, PII, admin, concorrência, audit, abuse/rate limit, secrets e deployment.

**FOUNDER DATA INTEGRITY GATE**: constraints/migrations verificadas, transações/recovery aprovados, estratégia backup/restore compreendida e exercitada, audit íntegro.

**Membership Integrity Gate**: nenhum Founder real antes de provar unicidade/capacidade/atomicidade/idempotência/última posição/expiry/CLOSED/RETIRED/audit/autorização/response lost.

Observability Gate conforme [contrato](NF-03-audit-outbox-observability.md). Gates Legal, Real Cost e product readiness continuam distintos. Não executar security review contra serviços reais neste marco.

# NF-03 — API Contracts

Contratos documentais, nenhum endpoint criado. Seguem E1: REST/OpenAPI3.1, /v1, JSON snake_case, UTC RFC3339, X-Request-Id/traceparent, Idempotency-Key em mutações repetíveis e application/problem+json. E2 /api/v1 e envelope ok/data são adaptadores legados, não segunda API de domínio. Gateway pode mapear prefixo sem mudar semântica.

## Superfícies mínimas

| Tipo | Método/path candidato | Autorização / contrato |
|---|---|---|
| Público | GET /v1/founders/availability | Apenas availability_status, as_of, policy_version; sem contagem exata ou fila |
| User | POST /v1/founders/applications | PF autenticada; generation_id e dados mínimos permitidos; subject derivado |
| User | GET /v1/founders/applications/me | Própria candidatura, fase, pendências, hold se houver; não candidatos alheios |
| User | POST /v1/founders/applications/{id}/withdrawals | Próprio escopo; libera hold auditavelmente; não fecha membership existente |
| User | POST /v1/founders/invitations/acceptances | Token opaco, contexto verificado e idempotência; mesma checklist |
| User | POST /v1/founders/admissions | application_id, hold_id, expected_version; nunca ordinal/person arbitrário |
| User | GET /v1/founders/me | membership/number/status/Founder Since do próprio sujeito |
| Admin | POST /v1/admin/founders/invitations | Revisor autorizado; expiração/token, sem preferência ordinal |
| Admin | GET /v1/admin/founders/applications | Cursor, filtros allowlist e minimização; review autorizado |
| Admin | POST /v1/admin/founders/applications/{id}/eligibility-reviews | policy_version, outcome, reason, evidence_refs, expected_version |
| Admin/System | POST /v1/admin/founders/holds | allocate-next em FIFO, não número/candidato arbitrário; generation/window |
| Admin | POST /v1/admin/founders/holds/{id}/extensions | Ator/razão; até+24h, uma vez, teto72h e versão |
| Admin | POST /v1/admin/founders/memberships/{id}/transitions | SUSPEND/RESTORE/CLOSE explícitos, expected_version, action approval quando exigido |
| Admin | POST /v1/admin/founders/sensitive-actions/{id}/approvals | Second actor, payload hash/version; não executa mutação arbitrária |
| Admin | POST /v1/admin/founders/sensitive-actions | Solicita comando allowlisted; execução revalida aprovação |
| Admin | POST /v1/admin/founders/pilot-transitions | Pause/resume/budget versionado; sem reset |
| S2S | GET /v1/internal/founders/memberships/{id}/context | Workload grant, propósito e subject scope; contexto comercial factual |
| S2S futuro | GET /v1/internal/founders/memberships/{id}/recognition-context | Dados mínimos para Recognition; sem escrita em Membership |

Review de prontidão é resultado de requisitos e checklist, não endpoint “set ready timestamp”. Endpoints de policies e dados de critérios podem seguir mecanismo versionado da plataforma no slice próprio, sem generic CRUD para tabelas. Recognition verification pertence ao boundary Recognition; Interest ao CRM, sem /holds público anônimo. Nenhum endpoint auth/password no Founders.

## Admission example

Request conceitual autenticado com Idempotency-Key:
```json
{"application_id":"application-ref","hold_id":"hold-ref","expected_version":7}
```
Sucesso 201 após commit:
```json
{"data":{"membership_id":"membership-ref","number":{"ordinal":1,"display":"001/100"},"status":"ACTIVE","founder_since":"2026-09-11T12:00:00Z"}}
```
Exemplo sintético, nenhum número emitido. Replay retorna mesmo resultado lógico/status armazenado, com indicador opcional de replay; não novo201 com segundo membro. Chave/payload divergentes →409 IDEMPOTENCY_CONFLICT. Operation response só após transação durável; timeout após commit pode requerer retry da mesma chave.

## Erros e validação

401 autenticação;403 autorização;404 ausência/ocultação;409 NO_CAPACITY, HOLD_EXPIRED, INVALID_STATE_TRANSITION, ALREADY_ADMITTED, CONFLICT ou IDEMPOTENCY_CONFLICT;422 formato semântico/requisitos;429 orçamento com Retry-After;503 DB/Identity unavailable. Codes preservam taxonomia NF-02. ALREADY_ADMITTED retorna apenas referência própria autorizada; replay reconhecido precede guard de geração fechada.

Autorização antes de consulta de replay, depois estados/versões/hold/requisitos/capacidade sob transação. IDs recebidos jamais substituem subject do contexto. Paginação por cursor, request-size limits, DTO allowlist e rejeição explícita de ordinal/role/client time autoritativo. Não expor SQL, PII alheia, token ou contagem exata em erro público.

## Contratos S2S / notificações

FounderEntitlementContext: membership_id, generation_id, status, founder_since, number_ref, person_ref autorizado, membership_version, benefit_eligibility=NOT_EVALUATED, evaluated_at. Commercial aplica catálogo, produto/seat/gates e Best Eligible Price fora do módulo; false confidence de ACTIVE→FD35 proibida.

NotificationPort.enqueue(event_id, subject_ref, template_key/version, payload_min, locale). Eventos application received, eligibility result, HOLD created/expiring, admission confirmed. Worker resolve endereço por port autorizado; nenhum email enviado pelo commit. Provider sem evidência fica DEFERRED. “HOLD expiring” omitido se já consumido/expirado ao entregar; não altera prazo.

Versionar schemas/envelopes e compatibilidade em CI futuro, incluindo adapter de prefixo E2. Sem OpenAPI executável fictício neste marco.

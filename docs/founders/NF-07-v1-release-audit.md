# NF-07 — NEXACT Founders v1.0 Release Audit

## Resultado

**PASS_WITH_POST_V1_IMPROVEMENTS**

Nenhum gate final recebeu `FAIL`. O ciclo principal definido para a v1.0 está implementado, testado e operacional. As limitações remanescentes são deliberadas, não impedem o Definition of Done e foram transferidas ao backlog pós-v1.

## Baseline auditado

| Componente | Branch | Commit auditado |
| --- | --- | --- |
| Founders docs | `codex/nf-07-v1-release` | baseline NF-06 `5f60d61167e65455fb1d80f0e1e556fe911e21e9`; release no target da tag |
| Platform API | `codex/nf-06-founder-experience` | `72c306ab873c58c3d67001d5006f5dc95430fc08` |
| Website | `codex/nf-06-founder-experience-web` | `56f235d38ac1cd2b41ff5a0c914743faa2ac20d5` |

Foram lidos os artefatos consolidados NF-00–NF-06, o Legal Minimum, o checklist do Founder 001, os contratos OpenAPI, migrations `0001–0006`, código e testes relacionados a Founders. Repositório, produção e documentação foram tratados como fontes distintas e comparados.

## Evidência de produção

- Website e Portal: `https://www.nexact.com.br` e `https://www.nexact.com.br/founders`;
- Founder Dashboard: `https://www.nexact.com.br/founders/me`;
- Platform API: `https://platform-api-pilot.up.railway.app`;
- Railway: projeto `NEXACT Platform`, ambiente `pilot`, Platform API e PostgreSQL online;
- Vercel: deployment `dpl_FDfUWCNP2D6tobdxYHhTxNfS1VE8`, target production, status `READY`;
- Platform: deployment `41b6c1cf-7609-4489-b8c5-4e841777be5e`, status `SUCCESS`;
- readiness da Platform API: HTTP 200;
- HTTPS: confirmado no Portal, Dashboard, Admin e verificação pública.

## Estado real reconciliado

Reconciliação somente leitura executada dentro do serviço Platform API:

| Campo | Valor |
| --- | ---: |
| Capacity | 100 |
| Last ordinal | 1 |
| Committed | 1 |
| Unique ordinals | 1 |
| Maximum ordinal | 1 |
| Active HOLDs | 0 |
| Memberships | 1 |
| Broken links | 0 |
| Dead outbox | 0 |
| Integrity | **PASS** |

As flags `applications_enabled` e `admissions_enabled` estão `false`. Founder 001 permanece `ACTIVE`, número `ASSIGNED`, Founder Since `2026-09-14T18:36:57.363Z`, identity link e audit de admissão presentes. Há uma emissão de badge, uma emissão de certificado e zero feedbacks Founder.

## Definition of Done

O ciclo Pessoa está coberto por Portal → Interest List → seleção/convite → candidatura controlada → elegibilidade → Ready → HOLD → second review → Admission Commit → Founder Number → membership → login → Dashboard → badge → certificado → verificação → estado de benefícios → feedback.

O ciclo NEXACT está coberto por administração da Interest List, archive, proteção de duplicidade, conversão controlada, administração de admissão, lifecycle, audit, reconciliation, recovery e recognition. O Founder 001 e fixtures isoladas comprovam o ciclo sem admitir Founder 002.

## Auditoria de aquisição e admissão

- Portal `/founders`: HTTP 200, formulário de interesse e consentimento obrigatório presentes;
- payload inválido/sem consentimento: HTTP 400 e nenhuma persistência;
- persistência, confirmação, duplicidade, archive, filtro `ARCHIVED`, proteção contra Founder duplicado e autorização Admin: cobertos pela suíte Website;
- `RESEND_API_KEY`, remetente e reply-to existem como variáveis criptografadas de produção; nenhum e-mail de teste foi enviado a pessoa real;
- convite não cria candidatura, HOLD, número ou membership;
- Interest timestamp não define FIFO; `ready_for_admission_at` é a referência;
- HOLD: 48h, uma extensão administrativa, máximo 72h, logical expiry, nenhum ordinal e retry sem reiniciar prazo;
- Admission Commit: transacional, idempotente, com lock da geração, capacidade, allocator, membership, identity link, HOLD consumido, audit e outbox;
- teste PostgreSQL: 27/27 PASS, incluindo rollback de audit, retry, expiração, extensão, última posição e ordinal 101 negado.

## Founder Experience e privacidade

O NF-06 validou o Dashboard autenticado com Giovani Marques no mesmo deployment que permanece em produção. O NF-07 reconfirmou o deployment, o estado autoritativo do banco e o boundary não autenticado. Fixtures atuais cobrem `ACTIVE`, `SUSPENDED`, `CLOSED` e non-Founder.

A verificação pública válida apresenta somente `001/100`, Founding 100 e participação histórica desde 14 de setembro de 2026. Nome, e-mail e UUID interno não são exibidos. Identificador inexistente retorna mensagem genérica sem dados Founder.

## UX, responsive e accessibility

- `/founders`: skip link, um `h1`, labels em todos os campos, alt em imagens, nomes acessíveis em botões e zero overflow a 390 px;
- `/founders/me`: login identificado por labels e senha protegida; Dashboard autenticado desktop/mobile validado no NF-06 no deployment vigente;
- verificação válida e inválida: mobile sem overflow e sem PII;
- `/admin/founders`: `noindex, nofollow`, inputs de token como password, ações protegidas desabilitadas sem token e zero overflow a 390 px;
- certificado: render web/impressão validado no NF-06; PDF dedicado não faz parte da v1.0.

## Segurança final

- autenticação Platform authority e sessões Founder em cookies `HttpOnly`/`SameSite`;
- RBAC deny-by-default, grants owner/admission e review/sensitive separados;
- Distinct Actor Gate coberto por contratos e testes;
- runtime PostgreSQL não é superuser/owner, não possui DDL, `DELETE`, `TRUNCATE` de histórico ou mutação de audit;
- migrations `0001–0006` e checksums: PASS;
- audit crítico append-oriented e outbox atômico;
- trusted proxy, rate limiting, idempotência, SQL parametrizado e secret scans: PASS;
- HTTPS e verificação pública sem PII: PASS;
- Platform production dependencies: nenhuma vulnerabilidade conhecida;
- Website: nenhuma vulnerabilidade crítica. Avisos altos identificados pertencem a Prisma/build/lint/test ou processamento CSS durante build, sem entrada não confiável no runtime publicado. Atualização será tratada por manutenção, sem `--force` incompatível no gate de release.

## Backup, restore e recovery

Em 19 de setembro de 2026 foi produzido `pg_dump` custom atual, sem owner/ACL, diretamente no PostgreSQL existente. SHA-256:

`b81ac1165d3571dd6413a5b5e0e8d85d902e9b9626c3a28f6d2f8876b3ea42db`

O dump foi restaurado em banco temporário separado. Resultado: seis migrations, capacity 100, last ordinal 1, flags OFF, um número, um membership, um recognition record, zero broken links e um audit `founders.admitted`. O banco temporário e o dump foram removidos após o PASS. Nenhuma restauração ocorreu sobre o banco autoritativo.

## Divergências e classificação

| Observação | Impacto v1.0 | Destino |
| --- | --- | --- |
| console Admin usa token manual; shell e métricas estáticas não sensíveis são visíveis, mas PII e ações dependem de API autorizada | não bloqueia; nenhum dado protegido retornado sem token | IMPROVEMENT: sessão Admin integrada |
| variáveis de conexão administrativas do próprio serviço PostgreSQL precisam ser reconciliadas após rotação; runtime da Platform usa credencial mínima válida | não afeta aplicação, integridade ou restore via peer local | OPS |
| avisos high em tooling/build Website, sem vulnerabilidade crítica ou caminho material no runtime | não bloqueia | OPS: patch cycle controlado |
| badge somente SVG e certificado web/imprimível | atende Definition of Done | IMPROVEMENT |
| documentos históricos preservam estados antigos `PENDING` | rastreabilidade histórica, não estado vigente | nenhuma correção retroativa |

## Final Gate

| Gate | Resultado | Evidência principal |
| --- | --- | --- |
| Governance | PASS | NF-00–NF-03 homologados; scope freeze registrado |
| Commercial boundaries | PASS | Membership FREE; FD35 OFF; billing ausente |
| Interest acquisition | PASS_WITH_POST_V1_IMPROVEMENTS | portal, consentimento, persistência/e-mail/duplicidade testados; sem envio real no gate |
| Admission | PASS | 27/27 PostgreSQL e Founder 001 |
| Number integrity | PASS | 1/1 único; T1–T14 e última posição |
| Membership | PASS | lifecycle e terminais cobertos |
| Identity | PASS | Platform authority e identity link real |
| RBAC | PASS | grants mínimos e atores distintos |
| Audit | PASS | admissão/reconhecimento presentes; mutação negada |
| Dashboard | PASS | Founder 001 e fixtures; deployment vigente |
| Recognition | PASS | registro único e auditado |
| Badge | PASS_WITH_POST_V1_IMPROVEMENTS | SVG operacional; PNG pós-v1 |
| Certificate | PASS_WITH_POST_V1_IMPROVEMENTS | web/imprimível operacional; PDF dedicado pós-v1 |
| Verification | PASS | valid/invalid e ausência de PII |
| Benefits | PASS | estados funcionais; FD35 OFF |
| Feedback | PASS | privado, server-derived e auditado |
| Admin | PASS_WITH_POST_V1_IMPROVEMENTS | APIs autorizadas; sessão integrada pós-v1 |
| Database | PASS | migrations/checksums e mínimo privilégio |
| Backup/recovery | PASS | dump/restore atual e cleanup comprovado |
| Security | PASS_WITH_POST_V1_IMPROVEMENTS | nenhum risco material aberto; manutenção de dependências |
| Production | PASS | URLs, deployments, readiness e reconciliação |
| Operations | PASS | runbook e flags seguras |
| Documentation | PASS | audit, freeze, runbook e relatório |

## Decisão de release

**NEXACT_FOUNDERS_V1_RELEASED_DEVELOPMENT_COMPLETE**

Não existe `FAIL`. O desenvolvimento inicial pode ser encerrado e o produto passa para **MAINTENANCE & CONTINUOUS IMPROVEMENT**.

# NF-05 — Controlled Pilot Readiness & Deploy Report

## Status

**DEPLOY_READY_EXTERNAL_ACTION_REQUIRED**.

Preparação local concluída; deploy/validação compartilhada dependem da identificação e acesso ao ambiente existente. Nenhum deploy, backup remoto ou restore foi simulado como concluído. Não é autorização de piloto real.

## Environment

Plataforma E1 existente, Dockerfile/CI/provider-neutral; guia de deploy informa que nenhum ambiente remoto foi provisionado. Destino, DB, secrets, ingress/TLS e responsável operacional não identificados nesta sessão. Cluster local loopback:55441 é exclusivamente sintético, não candidato. [Inventário e classificação](NF-05-controlled-pilot-readiness.md).

## Deploy

**Preparado; não realizado.** Build Node PASS; Docker CLI/registry/host candidatos indisponíveis. Dockerfile/CI e sequência de entrega preparados. Nenhum provider novo ou banco real criado. Build de imagem e execução de CI remota continuam parte da ação externa, sem push nesta execução.

## Database

Banco real candidato não acessado: zero histórico remoto não pode ser certificado. No isolado nf04_test, suite cria até100 registros sintéticos sem afetar geração real. Nenhuma PF real inserida.

## Runtime Role

SQL de capability NOLOGIN e grants mínimos preparado. Testes executados com login PostgreSQL não owner/superuser; DDL/TRUNCATE/DELETE histórico/UPDATE audit negados. Aplicação no candidato e validação de privilégios herdados: BLOCKED.

## Migrations

Schema alvo0005, arquivos anteriores preservados. Preflight local conferiu history/checksums0001–0005. Execução no candidato: BLOCKED até acesso e backup prévio.

## Backup

BLOCKED no candidato. Helper pg_dump/custom archive + SHA256/manifest preparado, com serviços privados libpq; ferramentas/ambiente ainda necessários. Nenhum backup operacional candidato obtido.

## Restore Rehearsal

BLOCKED no candidato. Helper exige alvo vazio/distinto e confirmação explícita, sem --clean/overwrite. Sintaxe PowerShell PASS; não houve restore funcional, portanto não há source/target/timestamp fictício.

## Reconciliation

PASS local:100 números únicos/100 memberships sintéticas, broken_links0, capacity consistente; candidato BLOCKED. Fonte de verdade preservada; snapshot antigo nunca permite reutilizar ordinal reconhecido.

## TLS

BLOCKED remoto. Corrigida confiança irrestrita: default sem proxy trust, allowlist explícita e testes de forwarded headers. Smoke HTTPS preparado exige validação TLS e não segue redirects.

## Auth

Auth/sessões Plataforma preservados. Sessões reais do candidato não disponíveis; tokens demo não foram promovidos a mecanismo de piloto.

## Identity

Adapter PF controlado permanece; confirmação operacional/evidência de PF e vínculo canônico ainda exigidas antes de pessoa real. Sem email como canonical person key.

## RBAC

Review/admission/sensitive separados; second review e privilégios restritos testados localmente. Grants/atores reais do candidato pendentes.

## Admin

Interface NF-04 preservada; sem redesign. Smoke GET de admin/capacidade/401/403 preparado para HTTPS candidato. UI no candidato não foi validada por ausência do ambiente; validação de navegador NF-04 permanece histórica.

## Audit

Audit crítico na mesma UoW; rollback T13 PASS sob runtime restrito. Remoto BLOCKED. Audit UPDATE/DELETE não concedidos.

## Outbox

Persistência/retry local PASS; logging de falha de transporte acrescentado e testado. Backlog local100 PENDING/0 DEAD observável, sem provider externo; não bloqueia admission. Provider permanece desconectado.

## Observability

Logs/capacidade/reconcile/preflight disponíveis localmente. Acesso/retenção de logs remoto deve ser demonstrado antes do piloto.

## Feature Flags

applications_enabled=false/admissions_enabled=false no banco sintético ao final. Defaults de seed permanecem false. Nenhum comando habilitou admissions reais. Candidato ainda não acessado.

## Kill Switch

POST configuration com flags false, Owner autenticado e idempotency key. Pausa preserva memberships/números e prazo dos HOLDs. Teste local PASS; drill no candidato pendente. Procedimento STOP → RECOVER → RECONCILE → RESUME exige autorização para reabrir.

## Membership Integrity Gate

**PASS local — 33 PASS / 0 FAIL / 0 SKIP**, incluindo T1–T14, runtime não proprietário, regressões proxy/outbox. No candidato: **BLOCKED**, não confundir ambientes. Dez checks HTTP NF-04 não foram recontados. Build/lint/typecheck/security scan/architecture check/CI YAML/sintaxe do helper de recovery PASS; imagem Docker e recuperação funcional ainda não testadas.

## Founder 001 Dry Run

PASS local sintético para application → ELIGIBLE → FIFO → HOLD →001 → audit →replay. No ambiente candidato: BLOCKED. Nenhum número da geração real foi criado/apagado; histórico candidato deve ser confirmado vazio antes da admissão humana.

## Legal Minimum

**BLOCKED — LEGAL_GATE_BLOCKS_REAL_PERSON**. Finalidade/dados mínimos/informação/aceite aplicável/política-Terms/canal de direitos precisam de material mínimo aprovado indicado pelo responsável. Não produzido parecer jurídico.

## Commercial

FD35 não ativado. **REAL COST MARGIN VALIDATION REQUIRED BEFORE PAID OFFER**; PRO3D mantém readiness próprio. Membership não calcula preço/cobra.

## Public Applications

Desativadas/sem rota de inscrição pública, Interest List não aberta. Entrada MVP por criação administrativa controlada.

## Pre-Pilot Checklist

| Item no candidato | Status |
|---|---|
| Database | BLOCKED |
| Migrations | BLOCKED |
| Runtime role | BLOCKED |
| TLS | BLOCKED |
| Auth | BLOCKED |
| RBAC | BLOCKED |
| Identity | BLOCKED |
| Backup | BLOCKED |
| Restore | BLOCKED |
| Reconciliation | BLOCKED |
| Audit | BLOCKED |
| Observability | BLOCKED |
| Integrity Tests | BLOCKED |
| Kill Switch | BLOCKED |
| Legal Minimum | BLOCKED |
| Commercial Disabled | PASS — código/execução não ativam oferta |
| Public Applications Disabled | PASS — código/execução não abrem inscrição |

Evidências locais e condições para substituir BLOCKED por PASS estão no [Readiness](NF-05-controlled-pilot-readiness.md). Nenhum PASS local foi usado para certificar infraestrutura remota desconhecida.

## Bugs Found & Fixed

- trustProxy=true permitia confiar indiscriminadamente em forwarding; agora default false/allowlist com regressão real Fastify.
- Docker context não excluía .env.* e tmp; exclusões adicionadas para impedir transferência acidental ao builder.
- Outbox delivery failure não tinha log explícito; evento estruturado testado.
- Ajuste de teste: DELETE agora nega por privilege antes do trigger, esperado sob runtime restrito. Não é relaxamento de invariantes.

## Remaining Before Founder 001

1. Identificar/disponibilizar ambiente compartilhado e canal seguro de deploy/secrets.
2. Executar sequência candidata: backup prévio, migration/grants, isolated integrity/dry run, restore/reconcile, TLS/auth/admin/logs/kill switch; geração real zero e flags OFF.
3. Indicar material Legal Minimum aprovado, PF/atores verificados e autorizar explicitamente primeiro lote/001 com two-person check.

## Founder 001 Runbook

[NF-05-founder-001-runbook.md](NF-05-founder-001-runbook.md). Procedimento preparado, não executado para PF real.

## Git

Ambos os repositórios em `codex/founders-controlled-pilot`; baselines MVP preservados. Commit Plataforma: `29a0dd181daeddeea7034609d15d68f319cefd51`. Commit documental é o que contém este relatório, informado na resposta final. Working trees versionadas verificadas ao concluir; runtime/tokens/dumps fora do Git. Push: **não realizado**. Checkout original Plataforma não alterado.

## Next Human Action

Indicar o ambiente compartilhado da Plataforma e disponibilizar o canal seguro de acesso para executar os gates candidatos, mantendo admissions OFF.

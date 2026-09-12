# NF-03 — Audit, Outbox & Observability

## Audit architecture

Hybrid: auditoria crítica append-oriented no mesmo PostgreSQL/UnitOfWork Founders; exportação opcional para pipeline separado. Pipeline exclusivo não assegura commit conjunto; banco exclusivo sem cópia externa aumenta risco de adulteração/perda em desastre. Estado + audit + outbox, sem event sourcing completo.

E1 AuditService usa DatabaseService.query fora do cliente transacional: não reutilizar diretamente no Admission Commit. Port recordCritical(tx,event) deve receber mesmo cliente; falha impede commit. Telemetria opcional pode falhar sem desfazer estado, mas deve sinalizar degradação.

Envelope alinha E1: id, type, version, occurred_at, producer, correlation_id, subject, data_classification, payload. Acrescentar aggregate_version/operation_id, actor e reason mínimos. Eventos candidatos: founders.application.submitted.v1, eligibility.approved/rejected, readiness.confirmed/invalidated, hold.created/extended/expired/released/consumed, admitted, membership.suspended/restored/closed, number.retired, identity-link.recovered, pilot.paused/resumed, admin-action.requested/approved/executed.

Evento notifica fato; não substitui estado transacional. APIs downstream não escrevem FounderNumber. Correções por evento compensatório referenciado, sem apagar evento original. Role runtime não UPDATE/DELETE audit; lifecycle de retenção e minimização por mecanismo segregado sob Legal Gate.

## Outbox

Persistir evento/outbox junto à mutação. Worker faz claim com lease/fencing/version e SKIP LOCKED para entrega; publica com event_id estável. Acknowledge de entrega separado e idempotente. Crash após entrega antes de ack → possível redelivery, consumidores deduplicam event_id em inbox com efeito transacional local. Exactly-once de admissão não promete exactly-once de email.

Retry com backoff/jitter e dead-letter durável, limites operacionais configurados, reprocessamento controlado. Versão de aggregate impede evento antigo sobrescrever CLOSED por ACTIVE; consumidor detecta gap e busca snapshot autoritativo. Expirar lease não apaga intenção. Timeout externo ambíguo → consultar provider/idempotency antes de repetir quando suportado.

E-mail/badge/certificado/analytics/entitlement são efeitos externos. Falha no envio não desfaz membership. Falha ao inserir outbox obrigatório dentro do Admission Commit faz rollback; falha do dispatcher depois deixa backlog recuperável. Não introduzir Kafka ou broker obrigatório para100 membros; primeiro worker pode drenar DB, com port que permite fila futura.

## Scheduler/time

Comparar query-time expiry (correto mas sem notificações), scheduled scan (boa manutenção mas atraso existe), delayed queue (precisão operacional variável e nova dependência). **Hybrid**: guard de validade em toda mutação + varredura agendada idempotente. Job não prolonga hold; state ACTIVE com expires_at vencido é logicamente expirado.

UTC/timestamptz, elapsed48h e max72h; DB clock depois de adquirir locks. Alertar drift de relógio/latência; interface localiza, não calcula validade. Pausa mantém prazo. Job expire usa protocolo de geração/hold; não disputa consumo fora da coordenação. Configuração do scheduler e fornecedor não selecionados.

## Observability mínima e mapping público

| Sinal | Métricas/log/traces | Reação/gate |
|---|---|---|
| Admissão | success/failure/conflict, latência/lock wait; operation/correlation redigidos | Investigar falhas sustentadas; nunca logar segredo |
| Capacidade | A/H/free internos, reconciliation mismatch | Drift bloqueia novas admissões |
| HOLD | created/expired/expired attempt/extension denial | Scheduler atraso visível; guard continua correto |
| Idempotência | replay/conflict/in_progress | Abuso e retries sem expor keys brutas |
| Estado/admin | invalid transition/override/second review | Alerta de tentativa de invariante ou escalada |
| Outbox | backlog age, retry, DLQ, lease timeout | Recuperar efeitos sem readmitir |
| Auditoria | persist failure/export lag/access | Critical audit failure impede commit |
| Identity | unavailable, stale projection, rejection | Falhar fechado em novas operações |

Logs estruturados redigidos, traces W3C/OTLP e métricas de baixa cardinalidade; person_id/number não labels públicos. Backend OTLP/on-call/provedor, thresholds/SLO e retenção precisam configuração operacional; sem valores inventados.

Public mapping: geração CLOSED → closed; admissions/applications pausadas ou integridade indisponível → temporarily_paused; aberta com capacidade e janela autorizada → available ou limited conforme threshold configurado; free=0 por holds não implica fechamento histórico. As_of/version permitem sinalizar projeção; nenhuma contagem exata, promessa ordinal ou status “aberto” se backend desconhecido.

**OBSERVABILITY GATE** antes de membros reais: detectar falha de admissão/audit/outbox, conflito de capacidade, replay repetido, hold expirado, override e transição inválida, com owner/runbook e alerta exercitado. [Recovery](NF-03-failure-recovery.md).

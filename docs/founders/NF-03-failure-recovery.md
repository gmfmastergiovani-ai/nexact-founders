# NF-03 — Failure, Disaster Recovery & Reconciliation

## Failure modes

| Falha | Comportamento esperado | Recuperação |
|---|---|---|
| Database unavailable | Sem novo hold/commit;503, não fallback memory | Restaurar serviço, consultar mesma key antes de nova tentativa |
| Identity unavailable | Novas operações sem verificação atual falham fechado | Resolver authority; sem user sintético ou email como identidade |
| Notification unavailable | Admissão confirmada permanece | Outbox retry, deduplicar entrega |
| Critical audit failure | Rollback integral | Corrigir persistência; retry mesma intenção |
| Optional telemetry unavailable | Commit pode seguir se auditoria crítica íntegra | Sinalizar degradação e restaurar pipeline |
| Outbox insert failure | Rollback quando no conjunto obrigatório | Reexecutar transação válida |
| Dispatcher/queue failure | Fato durável, backlog pendente | Lease/retry/DLQ, não readmitir |
| Scheduler delayed | Validade lógica respeita expires_at | Scan futuro materializa sem dupla liberação |
| Deployment during admission | Drain curto; commit conclui ou rollback | Versões compatíveis; se resultado incerto consultar key |
| Network timeout after commit | Não declarar fracasso nem consumir novamente | Replay autorizado recupera membership/número |
| Stale admin approval | Versão/hash não correspondem | Invalidar, nova revisão |
| Integrity mismatch | Bloquear escrita da geração | Investigar, não corrigir counter para baixo |

## Backup/restore

Founder membership/número são históricos. Backups criptografados, acesso restrito, PITR/WAL quando disponível, cópia em domínio de falha separado, verificação de checksum e restore ensaiado. Registrar revisão de schema/app, configuração, ponto de recuperação e estado de audit/outbox. Estratégia/método/provedor reais UNKNOWN; NF03-OD-02 cobre aceitação de custo/risco.

A meta geral E1 de RPO≤15min não garante preservação de cada admissão reconhecida. Não assumir que backup periódico + audit no mesmo DB prova zero perda. Recomendação: durabilidade de commits reconhecidos em domínio de falha independente e política de recuperação validada (por exemplo, replicação síncrona apropriada e PITR). Não configurar sync_commit off para esse fluxo. Custos/viabilidade exigem decisão; no cenário de perda não reconstruível, parar, nunca reutilizar aparentemente livre.

## Disaster scenario: restore anterior a admissões

1. Fencing de escritores/worker e pausa global; impedir split-brain e publicação de snapshot antigo.
2. Restaurar em ambiente isolado; não abrir admissões ao finalizar restore automaticamente.
3. Identificar último commit reconhecido usando WAL/réplica/auditoria durável independente e registros verificáveis; reconciliar com ponto restaurado.
4. Recuperar transações ausentes a partir de fonte durável autorizada. Email/certificado/downstream podem denunciar falta, mas não têm autoridade para inventar membership ou ordinal.
5. Conferir pares membership/number, PF/links, estados, A/H/lastOrdinal, consumed holds, audit/idempotency e outbox. Ordinais RETIRED continuam históricos.
6. Se não provar completude, **INTEGRITY_UNPROVEN — ADMISSIONS_BLOCKED**. Não escolher MAX+1 do backup antigo e não afirmar RPO atendido.
7. Reconciliar consumidores por event_id/version e snapshot autorizado; preservar deduplication records. Entregas já feitas não são refeitas cegamente.
8. Restore drill e revisão autorizada liberam writer único. Auditar incidente/correções; não renumerar ou transferir titulares.

RTO/RPO e SLA não são definidos arbitrariamente aqui; método precisa comprovar preservação ou bloqueio seguro, não apenas restore técnico bem-sucedido.

## Reconciliation

| Comparação | Fonte autoritativa | Ação em drift |
|---|---|---|
| Membership ↔ Number | DB Founders confirmado | Bloquear admissão, revisar vínculo/estado |
| Historical A ↔ allocator | Number histórico, inclusive RETIRED | Nunca decrementar allocator para ajustar snapshot incompleto |
| H ↔ logical expiry | Holds+tempo DB | Terminalizar expirados de forma idempotente |
| Identity Link ↔ Identity revision | Identity authority para pessoa; Founders para história | Revalidar mesma PF, revisão excepcional quando necessário |
| Commercial context ↔ downstream entitlement | Founders para membership; Commercial para direito econômico | Reenviar fato/contexto; não sobrescrever preço/margem |
| Recognition/certificate ↔ membership | Founders para admissão, Recognition para emissão | Corrigir projeção versionada sem alterar história |

## Migrations/versioning

Migrações SQL checksumadas de E1, expand/contract, schema version verificada antes de escrita. Nenhuma migration fictícia criada. Backfill deve preservar IDs/pessoa/ordinal/Founder Since/eventos, com dry-run e integridade antes/depois. Não simular legado que não existe.

Rollback de app somente contra schema compatível. Migração destrutiva após admissão não se desfaz por DROP/restore antigo sem reconciliação; preferir forward fix. Testar interrupção de deploy, versões mistas e restauração de audit/idempotência/outbox juntos.

Export/subject rights localizam person_refs, applications, links, audit permitido e recognition por port. Retenção/anonymization/unlinking usam políticas aprovadas; não cascata que libera ordinal. **LEGAL GATE — PENDING FINAL VALIDATION**.

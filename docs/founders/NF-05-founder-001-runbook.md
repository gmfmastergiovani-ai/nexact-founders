# NF-05 — Founder 001 Runbook

**NÃO EXECUTADO PARA PESSOA REAL.** Usar somente após checklist [Readiness](NF-05-controlled-pilot-readiness.md) aprovado no ambiente compartilhado e autorização humana expressa. Legal Gate aplicável obrigatório. Uma pessoa real não é fixture descartável.

1. Identificar ambiente/release e confirmar zero committed/zero numbers/zero memberships reais, capacity100, reconciliation PASS, backup/restore demonstrado e acesso a logs. Se houver histórico, parar: nunca tentar produzir outro 001.
2. Verificar PF e evidência de titularidade/único subject controlado. Referenciar person_id canônico opaco da Plataforma; não inferir pessoa por email. Registrar informação/aceite aplicável e versão da política/Termos aprovados fora do payload livre de auditoria.
3. Criar/linkar identidade pela Plataforma conforme adapter homologado; autorizar UUID verificado no mecanismo controlado. Não reutilizar identities/tokens da demo. Autenticar Reviewer/Operator e segundo conferente distintos com grants mínimos.
4. Obter autorização explícita de abertura operacional mínima. Owner configura applications_enabled/admissions_enabled somente para a operação autorizada; deployment sozinho não autoriza habilitá-los. Registrar request ID/idempotency key e janela operacional.
5. Criar candidatura controlada (POST /v1/admin/founders/applications, subject_id) ou convite quando essa integração existir. Não simular convite ausente; admin creation já é caminho MVP.
6. Reviewer registra ELIGIBLE, policy_version vigente, requisitos satisfeitos, motivo mínimo e expected_version. Confirmar ready_for_admission_at e posição FIFO; Interest List não interfere.
7. Operator aloca HOLD (POST /v1/admin/founders/holds, body {}). Conferir candidato retornado, hold_id, estado ACTIVE, expiração48h, capacidade; nenhum ordinal deve estar reservado. Não escolher candidato fora do FIFO. Extensão somente antes de vencer, uma vez, até72h totais.
8. **Two-person check + confirmação humana imediatamente antes do commit:** PF/subject corretos, eligibility/HOLD válidos, histórico0, ambiente correto, backup/recovery e consentimento/referências aplicáveis. Conferente distinto registra evidência operacional. Este é check recomendado do 001, não uma nova aprovação automática do sistema.
9. Operator envia POST /v1/admin/founders/admissions com application_id/hold_id e chave idempotente exclusiva da intenção. Não enviar Founder Number. Guardar chave e IDs por canal operacional protegido.
10. Confirmar membership ACTIVE, Founder Since, **NEXACT FOUNDER · 001/100**, HOLD CONSUMED, application ADMITTED, evento audit durável; committed1 e available99 se não houver outros HOLDs. Se resposta falhar, NÃO iniciar outra intenção: retry com mesma chave/body após recuperar conexão/identidade.
11. Repetir mesma chave/body uma vez e verificar mesmo membership_id/ordinal; executar reconcile com INTEGRITY TRUE. Verificar backlog outbox sem depender de email.
12. Fechar checklist com operador/conferente/release/UTC/request ID/evidências mínimas. Pausar flags após operação/lote autorizado. Não apagar número ou membership. Se algo divergir: STOP → RECOVER → RECONCILE; nenhuma compensação que reutilize ordinal.

Para suspensão/restauração/fechamento posteriores: pending action + segundo Sensitive Reviewer, versão alvo atual, motivo; CLOSED e RETIRED terminais. Cancelamento de produto não fecha membership. Nenhum checkout/FD35 é parte do procedimento.

**Não habilitar lote, Public Applications ou Interest List por este documento.** Tamanho final e entrada do primeiro Founder continuam decisões humanas separadas.

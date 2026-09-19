# NF-07 — NEXACT Founders v1.0 Operations Runbook

## Estado seguro padrão

- `applications_enabled=false`;
- `admissions_enabled=false`;
- Public Applications OFF;
- FD35 OFF;
- billing inexistente;
- somente operadores com grants explícitos;
- nenhuma ação operacional escolhe Founder Number.

Antes de qualquer janela, confirmar readiness, migrations/checksums, reconciliação, backup recente, responsáveis distintos e autorização humana aplicável.

## Interest List

1. Monitorar `/admin/founders` com credencial operacional autorizada.
2. Usar o filtro operacional padrão; consultar `ARCHIVED` apenas quando necessário.
3. Tratar reenvios do mesmo e-mail como atualização/duplicidade, sem criar filas paralelas.
4. Confirmar que registro de interesse não cria application, HOLD, prioridade, número ou membership.
5. Arquivar de forma idempotente, preservando histórico e audit.
6. Se houver suspeita de Founder existente, resolver pela Platform API e identity link; e-mail não é chave histórica.

## Invite e Convert

1. Selecionar o interessado por critérios operacionais aprovados.
2. Enviar convite transacional sem prometer vaga ou número.
3. Converter de forma controlada para application com origem registrada.
4. Não usar timestamp da Interest List para Ready FIFO.
5. Registrar eligibility e `ready_for_admission_at` somente após requisitos satisfeitos.

## HOLD e Second Review

1. Criar HOLD somente para pessoa elegível e Ready, com capacidade disponível.
2. Duração padrão: 48h.
3. Permitir no máximo uma extensão administrativa, limitada a 72h desde a criação.
4. HOLD expirado é logicamente inválido mesmo se o scheduler atrasar.
5. Retry não renova nem reinicia o prazo.
6. HOLD reserva capacidade, nunca ordinal.
7. Segundo revisor deve ser ator realmente distinto do solicitante/operador.

## Admission Commit

1. Abrir `admissions_enabled` somente durante janela autorizada.
2. Confirmar application Ready, eligibility, HOLD válido, second review, capacidade e identidade canônica.
3. Enviar `Idempotency-Key` estável e não enviar ordinal autoritativo.
4. Confirmar membership, número, identity link, HOLD `CONSUMED`, audit e outbox.
5. Repetir a mesma requisição somente para recuperação de resposta; esperar o mesmo resultado lógico.
6. Fechar `admissions_enabled` e `applications_enabled` imediatamente após a operação.
7. Executar reconciliation. Em divergência, parar admissões e preservar evidências.

## Pause e lifecycle

- Pause operacional impede novas ações sem apagar applications, HOLDs, memberships ou história.
- `ACTIVE → SUSPENDED` e `SUSPENDED → ACTIVE` exigem fluxo autorizado.
- `ACTIVE/SUSPENDED → CLOSED` exige second review sensível.
- `CLOSED → ACTIVE` é inválido.
- fechamento implica número `RETIRED`; nunca reutilizar.
- cancelamento de produto não fecha membership automaticamente.

## Recognition e certificado

- emitir badge/certificado somente a partir do membership autoritativo;
- reemissão é idempotente e preserva o verification ID;
- número nunca vem do navegador;
- validar audit após emissão;
- verificação pública deve expor somente geração, número, Founder Since e validade;
- não publicar nome ou perfil sem opt-in específico.

## Feedback Founder

- exigir Founder autenticado;
- derivar membership, geração e número no servidor;
- manter visibilidade `PRIVATE`;
- não registrar JWT, senha ou segredo no feedback/audit;
- triagem não equivale a obrigação de implementar sugestão.

## Reconciliation

Executar `node scripts/founder-reconcile.mjs` no serviço Platform API por acesso operacional seguro. Resultado esperado atual:

- capacity 100;
- last ordinal/committed/unique/maximum 1;
- memberships 1;
- active HOLDs 0;
- broken links 0;
- dead outbox 0;
- status `PASS`.

Qualquer `FAIL`: pausar admissões, não corrigir manualmente, preservar banco/audit/outbox e iniciar investigação.

## Backup e restore

1. Gerar `pg_dump` custom sem owner/ACL por credencial administrativa segura.
2. Calcular e registrar SHA-256 sem versionar o dump.
3. Restaurar somente em banco vazio e separado.
4. Validar migrations/checksums, geração, flags, números, memberships, links, audit e recognition.
5. Remover banco temporário e dump após evidência suficiente.
6. Nunca restaurar rehearsal sobre o banco autoritativo.
7. Após desastre: STOP ADMISSIONS → restore separado → migrate/checksum → reconcile → downstream reconciliation → autorização humana para retomar.

## Incidentes e recovery

| Evento | Ação |
| --- | --- |
| timeout após Admission Commit | repetir mesma chave/payload; não criar nova operação |
| HOLD expirado | rejeitar; não consumir número |
| audit crítico indisponível | não confirmar admissão |
| outbox failure | preservar state; retry separado; não desfazer membership |
| identidade indisponível | não admitir; retomar após autoridade voltar |
| tentativa de ordinal/reativação/reuso | negar e registrar |
| divergência de capacidade | fechar flags e executar reconciliation/investigação |
| suspeita de secret/token exposto | revogar/rotacionar, revisar audit e sessões |

## Rotina mínima

- confirmar readiness e HTTPS;
- acompanhar admission failures, capacity conflicts, expired HOLD attempts, invalid transitions, overrides, audit/outbox failures;
- executar reconciliation após qualquer operação de admissão/lifecycle sensível;
- revisar dependências e advisories sem atualizações forçadas incompatíveis;
- realizar backup/restore periódico;
- manter evidências sem secrets ou PII desnecessária.

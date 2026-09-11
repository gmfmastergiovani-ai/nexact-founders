# NF-02 — Membership, Admission & Numbering Report

## Status

**MEMBERSHIP_SYSTEM_READY_FOR_HUMAN_DECISIONS**. Escopo documental recebido nas seções1–55 elaborado;7 decisões operacionais PENDING. O anexo termina na seção56 em “Status”; continuação do formato final solicitada, sem inferir instruções adicionais. Não há bloqueio para a especificação já autorizada.

## Baseline / Branch Strategy

Leituras obrigatórias realizadas: NF-00 consolidated specification/decision register; NF-01 commercial model consolidated/decision register; NF-02 entry brief; ADR NF-00-001. Baseline real **be8dc75dbf82c20af12d9f094ad7bb406405dd93**, árvore limpa, um checkout. Criada **codex/nf-02-membership-admission** a partir de HEAD; não houve necessidade de worktree separado para documentação sequencial. Branch NF-01 preservada no mesmo commit; tag NF-00 intacta.

## Membership Domain

PF, organização/pagador/conta/assento separados; Interest List não é application nem membership. Modelo de10 entidades requeridas +6 auxiliares, com chaves/relações/fontes autoritativas e privacidade. Pessoa canônica precisa verificação: constraint não descobre automaticamente múltiplas contas da mesma PF.

## Admission / Eligibility / Pilot

Candidatura+convite sob mesma régua; seleção não define ordinal. Checklist candidato sem quotas/score final. Piloto admite Founders reais e consome a mesma geração. Budget/janela/base operacional TBD, sem número de teste ou promessa de vaga.

## Capacity Hold

Reserva capacidade, nunca ordinal. ACTIVE/EXPIRED/CONSUMED/RELEASED/CANCELLED; criação idempotente/atômica; expiração libera capacidade sem Founder/número/RETIRED. Duração recomendada48h; extensão administrativa única até24h, teto72h, ambas PENDING. Nada desses valores é configuração ativa.

## Admission Commit / Number Integrity

Operação atômica valida gates/hold, consome posição e grava número+membership+identity link+Founder Since+hold+application+audit+resultado.20 invariantes; ordinais1–100, não transferíveis/reutilizáveis, CLOSED→RETIRED, histórico nunca decrementa.

A=count de atribuições históricas incluindo RETIRED; H=holds válidos; free=100−A−H. Consumo de reserva não exige free>0 de novo. Ordinal por commits serializados, não pedido/formulário/compra. MAX()+1 somente sob transação/coordenação; rollback anterior não consome número.

## Concurrency / Recovery

Última posição: duas reservas concorrentes não podem ambas existir; uma vence. Dois commits com mesmo hold/person convergem ao mesmo resultado. Falha anterior ao commit difere de commit confirmado com resposta perdida: replay recupera mesma admissão; nunca compensa apagando número. Outbox não exige transação distribuída com e-mail/NEXACT ID.

## Lifecycle

ACTIVE↔SUSPENDED; ACTIVE/SUSPENDED→CLOSED terminal; RETIRED continua consumindo A. Cancelamento de produto não fecha Founder Identity automaticamente. Exclusão/óbito/fraude/chargeback com minimização, revisão e Legal Gate, sem política jurídica inventada.

## State Machines / Sequences

4 máquinas Mermaid: application, capacity hold, membership, number.3 sequências Mermaid: sucesso, última posição concorrente, retry após perda de resposta. Transições/guards tabulados;16 cenários de aceitação futura, sem afirmar teste de backend.

## Audit / Security / Privacy

Eventos e modelo mínimo, RBAC por papéis, least privilege, idempotência, constraints, checks e controles de rate limit sem quotas escolhidas. Override proposto limitado/second reviewer, nunca viola invariantes. LEGAL GATE — PENDING FINAL VALIDATION; nenhuma coleta/Termos finais/perfil público.

## Human Decisions

D01 seleção; D02 duração HOLD; D03 renovação; D04 display de capacidade; D05 tamanho/janela piloto; D06 override/second reviewer; D07 critérios/verificação de pessoa. Todas PENDING. Ordem D07→D01→D02+D03→D05→D06→D04. Não reabre NF-00/NF-01.

## Conflicts / Reconciliation

HELD number do modelo antigo reconciliado com OD-20: HOLD é capacidade. Disputa por última posição não autoriza dois holds válidos. Percentual comercial NF-01F condicional prevalece sobre estado histórico TBD, sem efeito na gratuidade da admissão. Nenhum conflito novo exige desfazer baseline.

## Files Created

- [Membership Domain](NF-02-membership-domain.md)
- [Admission Flow](NF-02-admission-flow.md)
- [Numbering Integrity](NF-02-numbering-integrity.md)
- [State Machines](NF-02-state-machines.md)
- [Concurrency & Recovery](NF-02-concurrency-recovery.md)
- [Audit & Security](NF-02-audit-security.md)
- [Open Decisions](NF-02-open-decisions.md)
- Este relatório
- [ADR NF-02-001](../adr/NF-02-001-capacity-hold-atomic-admission.md)

README atualizado. Nenhum NF-00/NF-01/entry brief alterado.

## Validation

Verificação documental das transições, invariantes, diagramas/fences e links; análise aritmética dos estados válidos A/H e efeitos de create/consume/expire/close. Não é teste de implementação, simulação de pessoas reais ou emissão de números. Migração/identidade jurídica exigem evidências futuras.

## Git

Branch **codex/nf-02-membership-admission**, commit documental solicitado ao concluir escopo conhecido. Mensagem: **docs(founders): specify NF-02 membership admission and numbering**. Hash real na resposta/log, sem autorreferência. NF-01 preservado em be8dc75; tag nf-00-homologated não movida; sem push.

## Next Human Action

Revisar e homologar D01–D07, mantendo invariantes. Completar instruções truncadas da seção56 caso existam exigências adicionais. Nenhuma recomendação operacional foi homologada automaticamente. Não implementar, selecionar tecnologia, lançar Interest List, admitir pessoa ou atribuir número.

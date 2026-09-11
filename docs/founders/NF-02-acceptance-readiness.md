# NF-02 — Acceptance & Implementation Readiness

**CONCEPTUAL ACCEPTANCE CONTRACT — NOT EXECUTED AGAINST SOFTWARE**. Atualizado por NF-02H: sete decisões HOMOLOGATED, mantendo invariantes. Casos conceituais, sem execução contra backend. [Máquinas](NF-02-state-machines.md), [integridade](NF-02-numbering-integrity.md), [recuperação](NF-02-concurrency-recovery.md).

## Concurrency Acceptance Tests

| ID | Preparação / ação | Expected | Invariantes |
|---|---|---|---|
| C1 — Last Position | A99/H0, dois candidatos no fluxo tentam adquirir/consumir a última capacidade; serializar reserva e commit | Uma admissão COMMITTED; tentativa concorrente perde com NO_CAPACITY/CONFLICT no estágio de disputa. No máximo uma posição nova | I01/I03/I11/I18 |
| C2 — Duplicate Retry | Mesmo sujeito/chave/payload repete Admission Commit | Mesmo resultado lógico; nenhum segundo Founder | I04/I10/I13 |
| C3 — Response Lost | Commit durável, resposta perdida; replay autorizado | Retorna membership/número/Founder Since já criados | I16/I19 |
| C4 — Expired HOLD | expires_at≤tempo autoritativo antes do guard | HOLD_EXPIRED; nenhum número/membership/posição consumidos | I06/I15 |
| C5 — RETIRED Number | Tentar nova atribuição sobre ordinal aposentado | Impossível pelas constraints/invariantes; sem transição ao pool | I03/I05/I12 |
| C6 — Product Cancellation | Cancelar assinatura/entitlement | Membership permanece; sem fechamento automático | I09 |

C1 é disputa pelo fluxo de admissão, não licença para criar A99/H2. Dois HOLDs válidos para a única posição são impossíveis sob I11; o segundo pode perder já na reserva (NO_CAPACITY) ou na revalidação de concorrência (CONFLICT). Chamada direta sem hold válido continua INVALID_HOLD; CLOSED da geração continua GENERATION_CLOSED conforme taxonomia existente, sem mascarar causa. Duas chamadas da mesma pessoa/hold convergem ao mesmo resultado, não são dois candidatos vencedores. “Uma COMMITTED” significa uma admissão nova, não contagem de respostas de replay.

Os16 casos C01–C16 do documento anterior são cenários de recuperação mais amplos, mantidos; os IDs C1–C6 aqui são a matriz exigida na continuação e não substituem seus significados.

## Capacity Acceptance Tests

| ID | Ação/verificação | Expected |
|---|---|---|
| CAP-01 | Ler configuração Founding100 | Total100 posições históricas possíveis, não obrigação de preenchimento |
| CAP-02 | Contabilizar ASSIGNED e RETIRED | Ambos em committed historical positions A |
| CAP-03 | Criar ACTIVE hold válido com free>0 | H+1 e free−1, A/número inalterados |
| CAP-04 | Expirar/liberar hold; repetir materialização | Deixa de reduzir free, sem liberação duplicada |
| CAP-05 | Intercalar reservas/consumos/expirações | A+H≤100 e free≥0 |
| CAP-06 | Commit da centésima posição | CLOSED FOR NEW ADMISSIONS; nenhum reuso/reabertura |

## Number Acceptance Tests

| ID | Ação/verificação | Expected |
|---|---|---|
| NUM-01 | Primeiro Admission Commit válido em geração vazia | 001/100 |
| NUM-02 | Candidatar/convidar/reservar versus commit | Ordinal cresce somente por commit efetivo |
| NUM-03 | Falha/rollback antes de commit | Não cria lacuna obrigatória; nenhum número confirmado |
| NUM-04 | Aposentar número e tentar reatribuir | RETIRED não reutilizado |
| NUM-05 | Cliente informa ordinal | Não é autoritativo; rejeitar escolha, backend determina conforme contrato |
| NUM-06 | Commits concorrentes válidos | Números distintos e serializados; nunca duplicados |

## Membership Acceptance Tests

| ID | Transição/ação | Expected |
|---|---|---|
| MEM-01 | ACTIVE→SUSPENDED com autorização/revisão | Permitida; número ASSIGNED e A preservados |
| MEM-02 | SUSPENDED→ACTIVE após resolução/revisão | Permitida; mesma identidade/número/Founder Since |
| MEM-03 | ACTIVE→CLOSED autorizado | Permitida; RETIRED na mesma transação |
| MEM-04 | SUSPENDED→CLOSED autorizado | Permitida; RETIRED na mesma transação |
| MEM-05 | CLOSED→ACTIVE | INVALID; não existe reativação informal |
| MEM-06 | Cancelamento de produto | Não fecha membership automaticamente |

## NF-02H — Operational Acceptance Tests

| ID | Preparação / ação | Expected |
|---|---|---|
| HOLD-48 | Criar reserva em t0 | hold_expires_at=t0+48h; instante igual ao prazo é expirado; retry mantém t0 |
| HOLD-EXT | Ator autorizado estende ACTIVE antes de expirar, com reason/audit | Uma extensão de até +24h, prazo final ≤t0+72h; prioridade histórica inalterada |
| HOLD-SECOND-EXT | Tentar segunda extensão, inclusive concorrentemente | INVALID; renewal_count e prazo não ganham segundo incremento |
| FIFO-READY | A entrou antes na Interest List, mas B completou requisitos antes | B recebe prioridade pela chave ready_for_admission_at/application_id, sem prioridade por origem |
| OVERRIDE-HARD-INVARIANT | Administrador tenta reutilizar RETIRED | DENIED; número, titular e capacidade histórica intactos |
| PILOT-PAUSE | Pausar novas admissões entre batches | Bloqueia novas admissões; não fecha geração, não altera membros/números; HOLD não ganha prazo |

Complementos de revisão: checklist tem versão/vigência e resultados sem score; empate FIFO determinístico; ordem HTTP não suplanta fila; extensão após expiração rejeitada; dois pedidos simultâneos de extensão só permitem um incremento; SECOND REVIEW sensível não é autoaprovado; piloto não cria número temporário. Capacidade pública permanece status, sem contador exato implementado.

São **30 casos explícitos** nesta matriz, além de C01–C16 históricos adicionais. Verificação documental não equivale à execução de testes de software.

## Privacy Acceptance Principles

- Coleta de candidatura limitada ao necessário aprovado.
- Audit metadata evita PII desnecessária, tokens e documentos brutos.
- Perfil público não é requisito de admissão.
- Número pode existir internamente sem publicação de nome.
- Exclusão/desvinculação tem fronteira própria; marcador histórico mínimo somente se cabível.
- **LEGAL GATE — PENDING FINAL VALIDATION**; desenho não valida base legal, prazo de retenção, Termos, prova de identidade ou regras sucessórias finais.

## NF-02 IMPLEMENTATION READINESS

**READY_FOR_ARCHITECTURE**. Sete [NF02-ODs](NF-02-decision-register.md) HOMOLOGATED; zero PENDING. Status NF-02: **MEMBERSHIP_SYSTEM_SPEC_COMPLETE**. NF-02H: **NF_02_HOMOLOGATED_READY_FOR_ARCHITECTURE**.

Requisitos técnicos derivados (backend authority, transação, unique constraints, idempotência, correlation_id e audit) não exigem novas decisões comerciais. Não foi encontrado ADR homologado que imponha tecnologia concreta; nenhum banco/framework/provedor foi escolhido.

Decisões propagadas sem conflito material. [NF-03 — Founder System Technical Architecture](NF-03-entry-brief.md) preparado, não iniciado. Legal/commercial/product gates não impedem arquitetura, mas continuam obrigatórios para execução aplicável.

## Consistência NF-00 / NF-01

Preservados PF;100 posições; não transferência/reuso; HOLD sem ordinal; número somente Admission Commit; ACTIVE/SUSPENDED/CLOSED; RETIRED terminal; perfil público opt-in futuro; ingresso gratuito; candidatura+convite; Interest List→Controlled Pilot→Public Applications.

Universal FD35 continua CONDITIONALLY APPROVED COMMERCIAL DIRECTION; Admission Commit cria membership, não assinatura/entitlement de produto. Sem pagamento como requisito de ingresso. Custos/gates comerciais seguem separados e pendentes.

Parada: nenhum Founder real, posição consumida, número gerado, tecnologia escolhida, backend/banco/Interest List/pagamento implementado, preços publicados ou NF-03 iniciado.

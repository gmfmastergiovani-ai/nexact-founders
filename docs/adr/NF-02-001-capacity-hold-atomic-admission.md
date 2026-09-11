# ADR NF-02-001 — Capacity Hold without Number Reservation + Atomic Admission Commit

Status: **PROPOSED TECHNICAL REALIZATION OF HOMOLOGATED DOMAIN RULES**. Não homologa parâmetros operacionais nem escolhe tecnologia.

## Contexto

NF-00 OD-11/20 e consolidação posterior ao ADR NF-00 definem HOLD de capacidade, número apenas no Admission Commit, não reuso e recuperação. O [ADR anterior](NF-00-001-founders-structural-principles.md) permanece histórico; seu HELD/propostas cedem às decisões homologadas, sem edição retroativa.

## Decisão de desenho proposta

Separar FounderCapacityHold de FounderNumber; serializar escritas por geração e confirmar posição, ordinal, membership, identidade vinculada, Founder Since, consumo de hold, resultado idempotente e auditoria em transação atômica. Confirmações externas seguem outbox, não condicionam identidade. Não usar compra como requisito.

Posições e holds são fonte contabilizável; contador é projeção transacional conferível. Número avança no commit confirmado, incluindo RETIRED no histórico. Nenhum ordinal durante reserva, frontend ou sequência não transacional que consuma posições em rollback.

## Alternativas

Reservar ordinal no HOLD viola OD-20. MAX()+1 sem coordenação falha em concorrência. Aprovar membership e número em commits separados cria órfãos. Compensar falha pós-commit apagando número viola não reuso. Coordenação otimista com retries pode ser tecnologia futura, desde que ofereça mesmas garantias; preferência documental é serialização pessimista por geração pela simplicidade em100 posições.

## Consequências e verificação

Operações curtas, disponibilidade pode cair durante lock/conflito, mas integridade prevalece. Dependência de pessoa canônica verificada não é resolvida por unique constraint sozinha. Retenção/auditoria sujeitas ao Legal Gate. [Invariantes](../founders/NF-02-numbering-integrity.md), [recuperação](../founders/NF-02-concurrency-recovery.md) e [máquinas](../founders/NF-02-state-machines.md) definem critérios para testes de implementação futura; nenhum backend foi testado/implementado neste marco.

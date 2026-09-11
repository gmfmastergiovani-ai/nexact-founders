# NF-02 — Consolidated Specification

**MEMBERSHIP_SYSTEM_SPEC_COMPLETE** · **NF_02_HOMOLOGATED_READY_FOR_ARCHITECTURE** · **READY_FOR_ARCHITECTURE**.

Referência vigente após NF-02H, em 2026-09-11. Sete decisões operacionais HOMOLOGATED, zero PENDING. Especificação documental independente da leitura cronológica; não autoriza implementação, coleta, lançamento ou admissão. [Registro](NF-02-decision-register.md), [homologação](NF-02H-operational-homologation.md), [alternativas históricas](NF-02-open-decisions.md).

## Baseline e fronteiras

NF-00 define Founder PF, ingresso gratuito, candidatura + convite, exatamente 100 posições históricas possíveis, geração irrepetível e não reaberta após encerramento. Organização, pagador, licença, conta e assento são relações distintas. Founder Identity histórica não equivale a entitlement comercial ativo.

NF-01 preserva **Universal FD35 — CONDITIONALLY APPROVED COMMERCIAL DIRECTION** e **REAL COST MARGIN VALIDATION — REQUIRED BEFORE OFFER**. Admission Commit cria membership, não assinatura. Compra não é requisito de identidade. Produtos futuros, assentos adicionais e serviços não são automaticamente incluídos. PRO 3D readiness permanece pendente.

Fontes preservadas: [NF-00 consolidado](NF-00-consolidated-specification.md), [registro NF-00](NF-00-decision-register.md), [NF-01 consolidado](NF-01-commercial-model-consolidated.md), [registro NF-01](NF-01-decision-register.md).

## Domain

| Entidade | Responsabilidade e relação |
|---|---|
| FounderProgram | Programa com gerações próprias |
| FounderGeneration / Founding 100 | total_capacity=100; OPEN/PAUSED/CLOSED; CLOSED terminal |
| FounderApplication | Origem PUBLIC_APPLICATION/INVITATION, revisão, prontidão e vínculo histórico |
| FounderInvitation | Convite com aceite/expiração/revogação; nunca admissão ou prioridade |
| FounderCapacity | Coordena A/H/disponibilidade; projeção conferível dos registros autoritativos |
| FounderCapacityHold | Reserva temporária para pessoa/application/geração; nenhum ordinal |
| FounderMembership | Participação ACTIVE/SUSPENDED/CLOSED; uma por PF e geração, inclusive CLOSED |
| FounderNumber | Ordinal único 1–100 e titular histórico imutável; ASSIGNED/RETIRED |
| FounderIdentityLink | Vínculo verificável da mesma PF à conta, com histórico e recuperação |
| FounderAuditEvent | Evento mínimo, correlacionado, durável e autorizado |

Auxiliares: PersonReference canônica, EligibilityReview, AdmissionRequirements, OperationRecord, NotificationOutbox e PilotWindow. Campos e referências detalhados no [domínio](NF-02-membership-domain.md). Unique por pessoa canônica não identifica automaticamente aliases humanos; ambiguidade impede admissão até verificação, sem “fundir números” depois.

## Eligibility

**NF02-OD-07 A+ HOMOLOGATED**. Versioned Eligibility Checklist objetiva, documentável, relevante, verificável quando necessário, aplicada igualmente a candidatura e convite, compatível com privacidade.

Cada versão registra eligibility_policy_version e effective_from; cada revisão referencia a versão, resultado, reason codes, revisor, instante e evidência mínima. Resultados: ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED. Esses resultados mapeiam revisão aprovada/rejeitada/pendente, não estados de membership.

| Família de critério | Estrutura para a política operacional |
|---|---|
| Aderência profissional/produto | Condição relevante ao escopo e justificativa verificável |
| Uso real | Possibilidade de utilização, sem exigir compra |
| Feedback | Interesse em contribuir; sem score de popularidade ou trabalho compulsório |
| Requisitos técnicos | Apenas quando necessários ao produto/escopo |
| Integridade | Identidade/verificação proporcional e resolução de duplicidade |
| Aceite | Regras aplicáveis e versão aceita |

Para cada critério registrar criterion_id, descrição objetiva, aplicabilidade, resultado possível, reason code e evidência estritamente necessária. Conteúdo final da versão usada deve estar documentado antes da operação. Sem quotas profissionais, exposição pública obrigatória, compra, score secreto ou discricionariedade irrestrita. Critérios de dados/identidade/comprovação/retenção dependem do Legal Gate.

## Admission e Selection

Interest → Application / Invitation → Review → Eligibility → Ready for Admission → FIFO → Capacity Hold → revalidação para Admission Commit → Founder.

**NF02-OD-01 A+ HOMOLOGATED — READY-FOR-ADMISSION FIFO**. ready_for_admission_at nasce no backend quando elegibilidade e todos os requisitos prévios definidos estão satisfeitos. A fila usa (ready_for_admission_at, application_id técnico estável). HOLD não é requisito desse timestamp: isso evitaria ordenar a própria aquisição da reserva. Commit-ready acrescenta HOLD válido e guards atuais.

Interest List, primeiro acesso, convite, profissão, empresa, compra, plano, capacidade financeira, popularidade e contribuição externa não dão prioridade. eligible_at não substitui o relógio aprovado. Empate é auditável e não usa Founder Number. Requisições concorrentes devem respeitar a fila sob coordenação; chegada HTTP não é prioridade.

Retries e extensão não mudam prioridade histórica. Invalidar requisitos suspende prontidão/seleção; revalidação registra episódio e versão sem backdating ou apagar histórico. Expiração isolada do HOLD não apaga o timestamp histórico; nova reserva requer avaliação operacional e capacidade atuais. FIFO oferece capacidade, mas ordinal segue ordem efetiva dos commits.

## HOLD

**NF02-OD-02 B / NF02-OD-03 B+ HOMOLOGATED**.

- hold_expires_at inicial = hold_created_at + 48h.
- Uma única extensão administrativa de até +24h; teto hold_created_at + 72h.
- Somente ACTIVE e antes de expirar; reason, actor, timestamp, correlation ID e audit obrigatórios.
- renewal_count=0 validado e incrementado na mesma transação; segunda extensão INVALID.
- Não automática, não direito irrestrito, sem mudança de prioridade histórica ou reserva de número.
- Retry não reinicia relógio; pausa operacional não estende prazo.
- Após expiração, não reativar registro: novo HOLD depende de capacidade e avaliação operacional aplicável.

Estados: ACTIVE → EXPIRED / RELEASED / CANCELLED / CONSUMED; terminais não reabrem. Loop ACTIVE → ACTIVE apenas para a extensão única válida. created_at/expires_at históricos são aliases conceituais de hold_created_at/hold_expires_at; não há dois relógios independentes. Expiração usa tempo autoritativo, inclusive igualdade; job atrasado não mantém reserva válida.

## Capacity e display

A = committed_historical_positions = ASSIGNED + RETIRED.
H = active_valid_holds.
**available_capacity = 100 − A − H**, com A + H ≤ 100 e disponibilidade nunca negativa.

| Operação | Delta A | Delta H | Delta disponível |
|---|---:|---:|---:|
| Criar HOLD válido | 0 | +1 | −1 |
| Expirar/liberar/cancelar reserva contabilizada | 0 | −1 | +1 |
| Admission Commit | +1 | −1 | 0 |
| Encerrar membership / RETIRED | 0 | 0 | 0 |
| Replay / extensão válida | 0 | 0 | 0 |

Consumir reserva própria não exige disponibilidade livre adicional. Expiração não libera duas vezes. A nunca diminui; A=100 fecha novas admissões definitivamente. PAUSED é reversível operacionalmente, CLOSED não.

**NF02-OD-04 C HOMOLOGATED**: AVAILABILITY STATUS público inicial, sem contador ordinal exato. Applications available / Limited availability / Applications temporarily paused / Founding 100 closed são exemplos, não copy final. Backend conhece contagem exata. Snapshot não garante vaga ou número. Contador futuro exige avaliação própria, fonte confiável e ausência de promessa ordinal.

## Admission Commit

Comando autenticado e autorizado por application/hold/geração, chave idempotente e versões; cliente não escolhe pessoa arbitrária, ordinal ou Founder Since.

Pré-condições: mesma PF verificada, checklist/requisitos/aceites válidos, seleção e janela autorizadas, geração aberta, HOLD válido e integridade de capacidade. Gates aplicáveis satisfeitos; compra/pagamento não são pré-condições.

Unidade transacional local, coordenada pela geração:
1. Autorizar replay e comparar fingerprint; recuperar resultado prévio quando existente.
2. Coordenar geração/pessoa/application/hold em ordem consistente; ler tempo autoritativo no ponto serializado.
3. Revalidar estados, versões, pessoa, requisitos, HOLD e orçamento piloto.
4. Determinar próximo ordinal confirmado sob mesma coordenação, incluindo RETIRED.
5. Criar membership ACTIVE, número ASSIGNED, Identity Link e Founder Since.
6. Marcar application ADMITTED e HOLD CONSUMED; A+1/H−1; fechar geração se A=100.
7. Persistir audit, resultado idempotente e outbox na mesma unidade.
8. Commit durável; só então retornar sucesso e disparar efeitos externos.

Sem chamada externa/interação humana dentro da transação. Vínculo externo verificado antes; registro local obrigatório falhou → rollback completo. Outbox posterior falhou → recuperar entrega, sem desfazer admissão. Expiração e consumo são serializados: nenhuma reserva pode ser simultaneamente consumida e liberada.

## Numbering e lifecycle

001/100–100/100, backend authoritative; não escolhível, transferível ou reutilizável; nenhum número no HOLD. Próximo ordinal cresce apenas no commit efetivo. Rollback não queima posição; ordinal já confirmado nunca volta ao pool. MAX()+1 só é válido sob coordenação e transação, não leitura livre.

Membership ACTIVE ↔ SUSPENDED; ACTIVE/SUSPENDED → CLOSED terminal. Encerramento grava RETIRED atomicamente, mantendo A. Cancelar produto, falha de pagamento ou recusar Beta não fecha membership automaticamente.

Número AVAILABLE conceitual → ASSIGNED → RETIRED terminal. AVAILABLE não requer pool pré-alocado; HELD antigo foi reconciliado com capacidade sem número conforme NF-00 OD-20. Recuperação de conta preserva pessoa/número/Founder Since.

## Concurrency, idempotência e recovery

Última posição A=99/H=0: somente um HOLD válido e uma nova admissão; disputa concorrente perde NO_CAPACITY/CONFLICT na etapa pertinente. Não fabricar A=99/H=2. Sem HOLD válido: INVALID_HOLD; geração fechada: GENERATION_CLOSED conforme precedência, sem expor dados alheios. Com A=98/H=2, ambas reservas válidas podem ser consumidas serialmente mesmo com disponibilidade livre zero.

Chave scoped por operação/geração/sujeito, fingerprint e resultado durável; mesma intenção retorna mesma admissão. Payload divergente → IDEMPOTENCY_CONFLICT. Outra chave não burla constraints. Resposta perdida após commit → recuperar membership existente. Antes de commit → rollback integral. OUTCOME_UNKNOWN exige consultar resultado, sem inventar fracasso/segunda admissão.

HOLD expirado rejeita sem ordinal. Extensões concorrentes consomem no máximo uma permissão de renovação. Recuperação excepcional de Identity Link verifica mesma PF e exige revisão sensível. Histórico inconsistente → pausar e investigar, sem renumerar/apagar/reutilizar.

## Audit, security e override

Backend authority, least privilege/RBAC conceitual, constraints, transações, idempotência, coordenação, rate limiting pertinente e auditoria. Tecnologia concreta fica para NF-03 autorizado.

Eventos de candidatura, convite, elegibilidade, prontidão, criação/extensão/expiração/consumo de HOLD, admissão, suspensão/restauração/closure, RETIRED, recuperação de link, batches/pausa e exceções. event_id, actor, subject, timestamp, reason, correlation_id, operation_id e metadata mínima. Eventos críticos participam da transação; correção por evento referenciado, sem reescrita silenciosa.

**NF02-OD-06 B+ HOMOLOGATED**: override RESTRICTED, para extensão autorizada, correção operacional, recuperação e revisão não terminal. Sempre reason/actor/timestamp/audit/correlation. SECOND REVIEW para eligibility exception, suspensão/closure sensível, recuperação excepcional ou alteração administrativa relevante; solicitante não autoaprova ato sensível. Sem segundo revisor, aguardar.

HARD INVARIANTS: nenhum administrador pode duplicar número, reutilizar RETIRED, exceder 100, transferir número/titular, reabrir CLOSED, converter HOLD em número reservado ou criar Founder sem Admission Commit auditável. Exceções não autorizam furar FIFO ou criar prioridades ocultas.

## Pilot

**NF02-OD-05 C+ HOMOLOGATED**: tamanho por OPERATIONAL CAPACITY, sem quantidade arbitrária. Antes de operar, registrar janela, orçamento de admissões/HOLDs e evidências de suporte, fluxo, produtos disponíveis, feedback, badge/certificado, observabilidade, atendimento e gates Legal/Real Cost Margin/product readiness.

Pequenos batches conceituais: admitir → observar → corrigir → próximo batch. Cada admissão é definitiva e consome uma das 100 posições, sem Founder beta descartável/reset. PAUSE NEW ADMISSIONS entre batches não encerra geração nem altera membros/números existentes; reservas continuam sujeitas aos prazos. Retomar requer janela/capacidade/guards, sem reabrir CLOSED.

## Privacy e gates de execução

**LEGAL GATE — PENDING FINAL VALIDATION**. Não decididos juridicamente: base legal, documentos comprobatórios, retenção, Termos, recursos, exclusão/desvinculação e sucessão. Minimizar coleta e audit metadata; não exigir perfil público. Número pode existir internamente sem nome publicado. Histórico mínimo somente quando cabível juridicamente; imutabilidade não autoriza retenção perpétua de PII.

Legal Gate não bloqueia READY_FOR_ARCHITECTURE, mas impede coleta/lançamento quando aplicável. Custos reais, readiness dos produtos (inclusive PRO 3D), preparo operacional e autorização de lançamento seguem gates separados. Homologação operacional não ativa FD35.

## Invariantes e acceptance criteria

Os 20 invariantes I01–I20 do [contrato de integridade](NF-02-numbering-integrity.md) permanecem integrais: limites/unicidades, não reuso, HOLD sem ordinal, atomicidade, terminalidade, separação comercial, contabilidade, idempotência, recuperação e auditoria.

[Acceptance & Readiness](NF-02-acceptance-readiness.md) reúne 30 casos conceituais: C1–C6, CAP-01–06, NUM-01–06, MEM-01–06 e HOLD-48 / HOLD-EXT / HOLD-SECOND-EXT / FIFO-READY / OVERRIDE-HARD-INVARIANT / PILOT-PAUSE. C01–C16 adicionais permanecem em [Concurrency & Recovery](NF-02-concurrency-recovery.md).

Critérios de aceite: apenas uma admissão por capacidade/pessoa; replay e resposta perdida não duplicam; expirado não consome; RETIRED não reutiliza; CLOSED não reativa; produto cancelado não fecha membership; HOLD 48h com uma extensão até 72h; FIFO usa prontidão; override não burla invariantes; pausa mantém história.

Quatro [máquinas](NF-02-state-machines.md): application, hold, membership, number. Três sequências: Successful Admission, Concurrent Last Position, Retry After Response Failure. Verificação documental, sem testes de backend.

## Próximo marco e histórico

**READY_FOR_ARCHITECTURE**: sem conflito material ou OD operacional pendente. [NF-03 Entry Brief](NF-03-entry-brief.md) preparado, não executado. Sem escolha de banco/auth/cloud/queue/pagamento, código, Founder real ou push.

[ADR NF-02-001](../adr/NF-02-001-capacity-hold-atomic-admission.md) preserva realização técnica proposta. Alternativas anteriores continuam no pacote histórico; ready_for_admission_at substitui eligible_at como critério vigente, sem alterar NF-00/NF-01.

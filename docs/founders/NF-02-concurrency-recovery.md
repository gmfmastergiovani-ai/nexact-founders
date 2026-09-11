# NF-02 — Concurrency & Recovery

Continuação NF-02: [matrizes normativas C1–C6, CAP, NUM, MEM e Implementation Readiness](NF-02-acceptance-readiness.md). Casos C01–C16 abaixo permanecem preservados como cenários adicionais, sem implementação.

**TECHNICAL DESIGN PROPOSAL**, sem escolher banco/framework. Preferir coordenação pessimista por geração para escritas que afetam A/H/ordinal, devido a limite100 e volume controlado. Controle otimista de versão serve para review/edição; alternativa totalmente otimista requer serialização equivalente, retries limitados e constraints, não leitura MAX()+insert desprotegida.

Ordem global de coordenação: geração → pessoa/application → hold → membership/link/operation, consistente em create/expire/renew/commit/review/close. Reservation de chave idempotente única pode anteceder lock de geração, mas não manter locks em ordem inversa; implementação futura deve validar ausência de deadlock. Cliente não escolhe ordinal nem decide capacidade. Exclusão mútua mantida até commit durável.

## Successful Admission

```mermaid
sequenceDiagram
    participant U as Candidato
    participant B as Backend
    participant T as Transacao de dominio
    participant O as Outbox
    U->>B: admitir(application, hold, key)
    B->>B: autorizar e resolver replay
    B->>T: coordenar geracao e validar guards
    T->>T: numero + membership + link + hold consumed
    T->>T: audit + resultado + outbox
    T-->>B: commit duravel
    B-->>U: identidade e numero confirmados
    O-->>U: confirmacao eventual
```

Outbox não cria segunda admissão. Falha no audit obrigatório impede commit; publicação externa de evento pode ser posterior, com registro local atômico.

## Concurrent Last Position

Caso coerente: A=99,H=0,free=1; dois candidatos prontos tentam obter reserva. A é o primeiro pela chave (ready_for_admission_at, application_id), não pelo tempo de chegada HTTP. Só um hold válido pode existir. Não preparar A99,H2 para “testar dois vencedores”: estado já viola I11.

```mermaid
sequenceDiagram
    participant A as Candidato A
    participant B as Candidato B
    participant S as Backend e coordenacao da geracao
    A->>S: create hold
    B->>S: create hold concorrente
    S->>S: serializar A99 H0 e validar FIFO ready
    S-->>A: hold valido A99 H1 free0
    S-->>B: NO_CAPACITY sem reserva
    A->>S: Admission Commit
    B->>S: Admission Commit sem hold valido
    S-->>B: INVALID_HOLD ou NO_CAPACITY conforme etapa
    S->>S: A100 H0 numero100 geracao CLOSED
    S-->>A: admitido
```

Erro de B é determinístico pelo estágio: create sem capacidade→NO_CAPACITY; commit sem hold seu válido→INVALID_HOLD; geração fechada observada antes dos guards→GENERATION_CLOSED. Precedência detalhada abaixo, sem revelar dados de A. Se A expira antes do guard, B pode depois obter novo hold e vencer legitimamente; não herda ordinal reservado.

Se duas chamadas disputam o mesmo hold da mesma PF, ambas convergem ao mesmo sucesso/referência, nunca dois membros. Com chaves diferentes, segunda retorna ALREADY_ADMITTED + referência permitida. Com hold roubado de outra PF, AUTHORIZATION_DENIED, não replay para atacante.

Se A=98,H=2 e ambos válidos, dois commits podem concluir serialmente como99/100. O segundo ainda pode consumir própria reserva quando free=0; não confundir com última vaga não reservada. Ordinais seguem commit efetivo, não ordem de obtenção de HOLD.

## Retry After Response Failure

```mermaid
sequenceDiagram
    participant U as Candidato
    participant B as Backend
    participant T as Registro duravel
    U->>B: admitir com key K
    B->>T: commit numero membership resultado K
    T-->>B: sucesso
    B--xU: resposta perdida
    U->>B: repetir K e mesmo payload
    B->>B: autenticar e comparar fingerprint
    B->>T: consultar resultado K
    T-->>B: mesma admissao
    B-->>U: mesmo numero e Founder Since
```

## Idempotência e operação incerta

Scope=(operation_type,generation,authorized_subject), key opaca; fingerprint canônico inclui application/hold/versões relevantes e intenção. Mesma chave+payload→mesmo resultado; payload divergente→IDEMPOTENCY_CONFLICT. Revalidar autorização no replay antes de retornar dados. Chaves distintas não burlam unicidade por pessoa/application/hold.

OperationRecord de sucesso e referências de admissão precisam durabilidade compatível com recuperação da admissão; horizonte de retenção legal/técnica será validado, sem prazo arbitrário. Mesmo se chave expirar futuramente, constraints históricas impedem segunda admissão. Resultado pode guardar IDs mínimos, não payload pessoal integral.

PENDING/IN_PROGRESS não significa falha nem capacidade consumida duas vezes. Consultar resultado autoritativo; se transação ainda em curso, OPERATION_IN_PROGRESS/retry instruído. Se destino durável está indisponível, OUTCOME_UNKNOWN: não afirmar fracasso nem gerar nova chave/admissão. Em rollback comprovado, tentativa pode ser retomada revalidando todos os guards; erro pré-condição definitivo exige novo request após correção, nunca converter silenciosamente fingerprint.

## Matriz de recuperação

| Falha | Estado durável | Recuperação |
|---|---|---|
| Application antes de salvar | Nenhuma candidatura confirmada | Retry idempotente, deduplicar source/person |
| Convite aceito mas resposta perdida | Invitation/application vinculados | Retornar mesmos registros, sem fila privilegiada |
| HOLD antes de commit | Nenhuma nova reserva | Retry com revalidação de capacidade |
| HOLD salvo, resposta perdida | Uma reserva, prazo original de 48h | Replay não estende prazo |
| Duas extensões administrativas concorrentes | renewal_count protegido, ACTIVE e não expirado | Apenas uma extensão até +24h, teto 72h; segunda INVALID |
| Pausa entre batches | Histórico/memberships preservados | Bloquear novas admissões; holds continuam expirando, sem extensão implícita |
| Admission antes de commit | A/número/membership inalterados, hold não consumido | Rollback; revalidar expiração antes de retry |
| Admission commit concluído, resposta perdida | Todos os registros duráveis | Resultado por key/subject, sem novo ordinal |
| Vínculo de identidade obrigatório falha na transação | Nenhuma admissão parcial | Rollback; corrigir evidência prévia |
| Atualização de conta externa pós-commit falha | Membership existente, link local histórico | Recuperar mesma PF; não criar novo Founder |
| Confirmação/outbox falha | Admissão íntegra | Retry de entrega com message_id, sem rollback |
| Registro incoerente ou histórico incompleto | Integridade não comprovada | Pausar admissões, investigar; sem apagar/renumerar |

Idempotência não garante entrega exatamente uma vez de e-mail; garante uma admissão lógica. Consumidores precisam deduplicar event_id. Não enviar mensagens neste marco.

## Error Taxonomy / precedência

Primeiro autenticação/autoridade; depois replay/fingerprint; depois geração/estado, pessoa já admitida, hold e requisitos; finalmente capacidade/integridade no ponto serializado. Sucesso idempotente já confirmado pode ser consultado mesmo após fechamento da geração ou expiração original do hold, sujeito à autorização atual.

| Erro | Significado / ação segura |
|---|---|
| AUTHORIZATION_DENIED | Sem permissão; não expor candidato/número alheio |
| IDEMPOTENCY_CONFLICT | Mesma chave/intenção diferente; não executar |
| OPERATION_IN_PROGRESS / OUTCOME_UNKNOWN | Consultar/repetir com mesma chave, sem nova admissão |
| GENERATION_PAUSED / GENERATION_CLOSED | Fluxo bloqueado; CLOSED não reabre |
| ALREADY_ADMITTED | Mesmo titular já tem admissão; recuperar referência autorizada |
| INVALID_HOLD | Ausente, de outro contexto ou terminal incompatível |
| HOLD_EXPIRED | Prazo atingido antes do guard; nova reserva só com capacidade/seleção |
| ELIGIBILITY_REQUIRED | Falta aprovação vigente |
| IDENTITY_VERIFICATION_REQUIRED / IDENTITY_CONFLICT | Resolver sujeito antes de admitir |
| REQUIREMENTS_INCOMPLETE | Requisito/aceite/vínculo pendente |
| NO_CAPACITY / PILOT_LIMIT_REACHED | Não reservar; preservar candidatura |
| CONFLICT | Versão concorrente mudou; reread e retry limitado |
| INVALID_STATE_TRANSITION | Aresta não permitida; sem escrita parcial |
| INTEGRITY_CHECK_FAILED | Pausar escrita; revisão de inconsistência |

## Acceptance Scenarios — especificação, não teste de backend

C01 última vaga99/0: dois createHold→um sucesso, outro NO_CAPACITY; A99/H1.
C02 consumir reserva própria99/1/free0→A100/H0/CLOSED.
C03 duas reservas98/2: commits serializados99/100, A100/H0.
C04 retry mesmo key/payload após perda→mesma referência, A não incrementa.
C05 key diferente mesma PF→ALREADY_ADMITTED, sem novo número.
C06 mesmo key payload diferente→IDEMPOTENCY_CONFLICT.
C07 expiração versus commit→um resultado serializado: EXPIRED sem atribuição ou CONSUMED com uma; nunca ambos.
C08 closure→CLOSED+RETIRED, A inalterado.
C09 cancelamento produto→membership/número inalterados.
C10 rollback do conjunto→nenhum órfão ou incremento persistido.
C11 recuperação de login→mesma pessoa/Founder Since/ordinal.
C12 tentativa de reuso RETIRED/ordinal101→rejeição.
C13 materialização tardia de EXPIRED→sem liberação duplicada.
C14 reavaliação elegibilidade versus commit→serializar; invalidação anterior impede commit.
C15 quota piloto concorrente→uma concessão até limite; nenhuma posição extra.
C16 alias humano ambíguo→verificação pendente, não duas admissões preventivas.

Validar esses contratos com tecnologia futura; não declarar testes de sistema realizados nesta documentação.

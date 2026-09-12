# NF-03 — Persistence & Transactions

Direção: PostgreSQL da Plataforma, pg/SQL parametrizado e migrations checksumadas conforme ADRs E1-003/008. [Inspeção](NF-03-technology-decision-matrix.md). Nenhum schema/migration executável ou banco criado.

## Schema lógico

IDs opacos, timestamps timestamptz UTC, version inteiro para concorrência; geração/pessoa constam nas relações compostas para impedir vínculo cruzado. Schema lógico founder_* pertence apenas ao módulo.

| Relação | Campos centrais | Chaves/restrições |
|---|---|---|
| founder_programs | id, key, name | PK; key unique |
| founder_generations | id, program_id, key, rule_profile, capacity, state, last_ordinal, version | PK/FK program; unique(program,key); perfil Founding100 fixa100; last_ordinal 0..capacity |
| founder_person_refs | person_id, issuer_ref, identity_revision, verification_ref, identity_status | Referência opaca canônica local, não identidade global própria; unique person |
| founder_applications | id, generation_id, person_id, source, state, eligibility_version, ready_for_admission_at, readiness_version | FK internos; unique candidatura operacional via índice parcial de estado; fila índice generation/ready_at/id |
| founder_invitations | id, generation_id, token_hash, target_ref, expires_at, state, application_id | unique token_hash; aceite único/idempotente; nenhum ordinal |
| founder_eligibility_reviews | id, application_id, policy_version, outcome, reason, actor, decided_at | Append; política versionada/vigência; evidência referenciada |
| founder_requirement_acceptances | id, application_id, requirement_version, terms_version, accepted_at | Referências de aceites e verificação, sem texto/credencial |
| founder_capacity_holds | id, application_id, person_id, generation_id, state, created_at, expires_at, renewal_count, version | FK compostas; unique(generation,person) WHERE state=ACTIVE; sem ordinal; renewal_count 0..1 |
| founder_numbers | id, generation_id, ordinal, membership_id, original_person_id, state, committed_at, retired_at | unique(generation,ordinal), unique membership, unique(generation,original_person); ordinal1..100 para Founding100 |
| founder_memberships | id, generation_id, person_id, number_id, application_id, operation_id, state, founder_since, version | unique(generation,person) inclusive CLOSED; unique number/application/operation; FKs compostas |
| founder_identity_links | id, membership_id, person_id, issuer, subject_ref, verification_ref, state, valid_from/to | Apenas mesma PF; histórico; active mapping autorizado, sem e-mail como chave |
| founder_audit_events | id, event_schema_version, aggregate_ref/version, actor_ref, operation_id, correlation_id, reason, occurred_at, payload_min | Append; unique evento/transição; FK operação quando apropriado |
| founder_idempotency_records | operation, subject, generation, key, request_fingerprint, status, result_ref, http_status, created_at/completed_at | PK composta de escopo/key; sem raw token/PII no fingerprint |
| founder_outbox | event_id, aggregate_version, schema_version, payload_min, state, attempt, lease_until, next_attempt_at | FK evento; unique event_id; estado de entrega não muda fato |
| founder_pending_actions / approvals | action_id, payload_hash, target_version, requester, approver, state, reason, timestamps | Diferentes atores; approval vinculado ao payload/versão; execução única |
| founder_pilot_windows / policies | window_id, budgets, enabled, version; policy_id/version/effective_from | Limites adicionais, sem ampliar capacidade; histórico versionado |

FounderNumber e Membership exigem referência mútua: gerar ambos os IDs internamente antes de inserts, FKs DEFERRABLE INITIALLY DEFERRED dentro do módulo; insert Number depois Membership, validar reciprocidade e estado ao final por constraint trigger deferred. Não tornar number_id opcional em membership confirmado. Identity reference externa é contrato, sem FK direto à tabela users de outro módulo. Um stub verificado em founder_person_refs suporta FKs internas; não resolve aliases sozinho.

## DB constraints versus application invariants

| NF-02 | DB enforcement candidato | Serviço / teste |
|---|---|---|
| I01/I02/I17 | CHECK perfil/capacity/range; trigger protege perfil imutável e fechamento quando last=100 | Configuração central e comparação histórico; nunca101 |
| I03/I04 | UNIQUE ordinal e pessoa/geração; trigger protege titular/ordinal contra UPDATE/DELETE | Verificação PF canônica anterior, alias bloqueado |
| I05/I08 | Triggers terminais e constraint trigger deferred CLOSED↔RETIRED | Comando closure atômico com segunda revisão quando sensível |
| I06 | HOLD sem coluna ordinal/number | Rejeitar number input |
| I07/I13/I15 | FKs compostas/deferred, unicidades, transação única | Consumed/admitted implica conjunto completo ao final |
| I09/I19 | Sem cascata/trigger de assinatura sobre Membership; vínculo PF validado | Testes de cancelamento/recuperação |
| I10/I16 | PK idempotência + resultado na mesma transação + uniques históricos | Replay autoriza novamente; resposta perdida |
| I11/I12/I14/I18 | generation row lock obrigatório; unique ACTIVE por PF; counter protegido | Contagem A/H sob lock; ordem de commits; materializar expirados antes de novo hold |
| I20 | Audit critical + outbox na mesma transação; grant append-only | Falha no audit faz rollback; constraint trigger exige evento de transição |

CHECK não garante invariantes entre tabelas nem passagem do tempo. Triggers/constraints complementam aplicação e role SQL de runtime sem DDL/DELETE histórico; administradores de negócio usam API. Superusuário DB ainda pode adulterar: acesso excepcional segregado, trilha externa e recuperação, não alegar impossibilidade física contra DBA. [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html).

## Capacidade: alternativas e escolha

Derived: A/H calculados de fatos, simples e sem drift de contador, exige índices. Counter-only: barato, mas bugs/expiração geram drift. **Hybrid recomendado**: A e H derivados são autoridade; last_ordinal da generation é allocator transacional conferido contra histórico. Não persistir H como única verdade. Com até100 membros e até100 holds ativos, custo baixo; applications podem crescer e usam índices/paginação.

A=count ASSIGNED+RETIRED; H=count ACTIVE com expires_at>decision_time; available=100−A−H. Sob lock, reconciliar terminais expirados e comparar A=maxOrdinal=last_ordinal. Divergência → parar escrita, não ajustar alocador para baixo. Materializar expiração não decrementa duas vezes. Unique ACTIVE estático é seguro após terminalizar expirados sob lock; não índice baseado em now().

## Concorrência

**READ COMMITTED + SELECT generation FOR UPDATE**, em comandos que alteram prontidão/fila/capacidade/ordinal e seus guards. Releitura depois do lock, todos os comandos obedecem protocolo. Row lock sobre registro existente é simples e auditável para uma geração pequena; não lock em memória, Redis ou sessão advisory. SERIALIZABLE também funciona com retry integral, mas complexifica operações sem benefício atual; CAS exige coordenar todas as mutações na versão da geração e é alternativa não preferida. Advisory lock é fácil de omitir e dependente de conexão; não é barreira principal. [PostgreSQL locking](https://www.postgresql.org/docs/current/explicit-locking.html).

Ordem global: generation → idempotency scoped row → person reference → application/policy/window → hold → membership/number/link/action (IDs em ordem estável). Leituras externas de identidade antes; nenhuma espera humana/remota sob lock. Comandos sobre várias gerações ordenam IDs. Timeout/deadlock faz rollback e retry limitado com mesma chave, nunca continuação parcial.

FIFO: criar reserva para primeiro candidato realmente pronto sem hold válido, por ready_at/id, na mesma coordenação usada ao registrar prontidão. Não SKIP LOCKED na fila de candidatos se isso ultrapassar predecessor. Worker outbox pode usar SKIP LOCKED por ser entrega independente.

## Admission Commit — sequência técnica

1. Autenticar/autorizar request e resolver person_id por contrato; exigir verificação fresca e contexto válido. Preflight não grava Founder.
2. Consultar idempotência para replay autorizado; mesma chave com fingerprint diferente →409.
3. BEGIN, lock generation; reclamar/criar idempotency row e reconsultar resultado. Mesmo sucesso retorna existente até se geração já fechou.
4. Lock e revalidar subject reference, policy/requirements/window/application e versões. Geração aberta/admissions_enabled, PF não admitida.
5. Lock HOLD correspondente. Ler decision_time DB depois dos locks; ACTIVE, expires_at>decision_time, mesma PF/application/generation.
6. Contar A/H e verificar last_ordinal, capacidade, orçamento piloto; reserva própria permite available=0.
7. Incrementar allocator transacional para A+1≤100; preparar IDs Number/Membership e atribuir ordinal.
8. Insert Founder Number com membership_id deferred.
9. Insert Membership ACTIVE, Number ASSIGNED com referência recíproca e founder_since autoritativo.
10. Insert Identity Link local da mesma PF.
11. HOLD → CONSUMED; application → ADMITTED; fechar generation se100.
12. Insert audit critical e outbox versionada; idempotency status SUCCEEDED, result_ref e timestamps.
13. Validar constraints deferred/invariantes cruzados; COMMIT durável.
14. Responder referência canônica. Notificações/downstream depois, sem mudar sucesso.

Sem usar AuditService.record atual E1: ele chama pool query independente, não o PoolClient da transação. Criar port transacional de auditoria no módulo/infra compartilhada que aceite UnitOfWork explícita; nada é alterado no E1 neste marco. DBService.transaction E1 oferece PoolClient, base reaproveitável após validação.

Instante de admissão gravado no ponto de decisão da transação bem-sucedida, visível somente após commit; não prometer capturar timestamp físico exato de fsync. Tempo de expiração é clock_timestamp() após espera dos locks, não NOW() fixado ao início. Usar elapsed hours 48/72 e UTC, nunca dias civis/horário local. [PostgreSQL datetime](https://www.postgresql.org/docs/current/functions-datetime.html).

## Ordinal, retries e última posição

Generation counter locked é preferido. Sequence não transacional pode criar lacunas em rollback; MAX()+1 sem lock é proibido. Em rollback, counter/number/audit/result voltam juntos. Ordem serializada só libera geração após commit, logo ordinais seguem commits.

A99/H0: primeiro da fila obtém único HOLD; concorrente sem capacidade NO_CAPACITY/CONFLICT. A99/H1: só titular pode consumir; chamada concorrente sem hold não é segunda reserva válida. Mesma PF/key retorna mesma admissão; outra key retorna referência ALREADY_ADMITTED autorizada. Não iniciar teste com A99/H2 impossível. A98/H2 permite dois commits serializados99/100.

Idempotency fingerprint canônico inclui operação/versão/IDs/expected versions, exclui trace/token/hora de retry. Estados internos IN_PROGRESS/SUCCEEDED/REJECTED quando resultado terminal armazenado. Claim de admissão e sucesso na mesma transação: crash anterior não deixa falso sucesso durável. Erro de precondição com rollback pode ser reavaliado, mas não aceitar payload diferente sob chave já vinculada. Não limpar resultado histórico por TTL genérico E1 0003; retenção minimizada sob Legal Gate e uniques históricos permanentes quando cabíveis. Key length/tamanho sujeitos a limites técnicos, sem logs da chave bruta.

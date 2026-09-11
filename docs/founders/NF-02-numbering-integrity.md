# NF-02 — Numbering Integrity

**PROPOSED TECHNICAL SPECIFICATION**, implementável sem escolher tecnologia. Regras históricas NF-00 preservadas; [ADR](../adr/NF-02-001-capacity-hold-atomic-admission.md) registra refinamento.

## Invariantes

| ID | Invariante | Garantia futura |
|---|---|---|
| I01 | total_capacity=100 e 0≤A≤100 | Configuração protegida, bloqueio de escrita incompatível |
| I02 | Ordinal inteiro ∈[1,100] | Constraint/validação backend |
| I03 | Um ordinal tem no máximo um titular histórico | Unique(generation,ordinal); titular imutável |
| I04 | Uma PF canônica recebe no máximo um número por geração, inclusive CLOSED | Unique(generation,person_ref), verificação prévia e revisão de duplicidade |
| I05 | RETIRED nunca volta a AVAILABLE/ASSIGNED | Máquina terminal, nenhuma operação de reciclagem |
| I06 | HOLD não determina ordinal | Ausência de vínculo ordinal no HOLD e no resultado de criação |
| I07 | Application ADMITTED implica membership+number+identity link | Escrita atômica com referências obrigatórias |
| I08 | Membership CLOSED implica Number RETIRED e vice-versa neste domínio | Encerramento atômico |
| I09 | Cancelamento de produto não implica CLOSED | Fronteiras de domínio, sem trigger comercial destrutivo |
| I10 | Replay de Admission Commit não cria segunda admissão | Idempotência + unicidades de pessoa/application/hold |
| I11 | 0≤H e A+H≤100; free=100−A−H≥0 | Serialização por geração e leitura consistente |
| I12 | A nunca diminui; RETIRED permanece em A | Histórico imutável, sem hard delete que libere posição |
| I13 | Um hold consumido referencia uma única admissão; uma admissão consome um hold | Unicidade e transação |
| I14 | Uma pessoa não mantém dois holds válidos na geração | Verificação atômica de vigência sob mesma coordenação |
| I15 | Falha antes de commit não deixa efeitos parciais | Rollback integral inclusive ordinal/contadores/eventos de sucesso |
| I16 | Falha de resposta depois de commit não desfaz sucesso | Resultado durável consultável, outbox |
| I17 | A=100 implica geração CLOSED, não reversível | Fechamento na centésima transação |
| I18 | Novo número segue ordem efetiva dos commits serializados | Coordenador da geração mantido até commit durável |
| I19 | Founder Since/titular/ordinal não mudam em recuperação de conta | Mutação restrita a link com auditoria |
| I20 | Toda transição crítica bem-sucedida tem evento auditável | Eventos e estado na mesma fronteira durável |

I04 pressupõe resolução correta de identidade humana; constraints sozinhas não reconhecem aliases. Não prometer eliminar fraude de identidade sem processo verificado.

## Accounting

A=count(atribuições históricas confirmadas ASSIGNED ou RETIRED).
H=count(holds válidos ACTIVE no instante autoritativo).
free=100−A−H.

| Operação válida | ΔA | ΔH | Δfree |
|---|---:|---:|---:|
| createCapacityHold | 0 | +1 | −1 |
| Expire/release/cancel hold ativo válido | 0 | −1 | +1 |
| Admission Commit com hold válido | +1 | −1 | 0 |
| Encerramento membership → RETIRED | 0 | 0 | 0 |
| Replay de operação concluída | 0 | 0 | 0 |
| Renovação ativa permitida | 0 | 0 | 0 |

Em commit com hold, free pode ser0: reserva já garante capacidade. Não exigir free>0 novamente; exigir hold válido e A+H≤100, A<100. Expiração já efetiva não decrementa contador duas vezes quando job materializa estado; contadores são recalculados/atualizados sobre mesma definição temporal. Política de reservas não depende da pontualidade de job.

PAUSED bloqueia novos holds/admissões conforme controle de operação; CLOSED definitivo impede ambos. Holds pendentes de geração encerrada devem ser cancelados auditavelmente na transição de fechamento antecipado, sem criar atribuição; centésimo commit normalmente deixa H=0 pela invariante.

## Próximo Founder Number

Candidato: highestCommittedFounderNumber+1, incluindo RETIRED e considerando vazio como0. Seguro somente com:
- leitura e escrita no mesmo limite transacional e coordenador exclusivo da geração;
- unicidade de ordinal/pessoa e intervalo;
- rollback de alocação antes de confirmação;
- histórico completo e validado.

Preferência: agregado da geração serializa confirmação e mantém high_watermark transacional conferível contra registros. Manter bloqueio/ordem até commit durável; não “pré-reservar” número numa transação separada. Constraint unique é defesa adicional, não substitui contabilização.

Não usar sequence não transacional que consuma números em rollback para representar as100 posições históricas: criaria lacunas por tentativas não admitidas. Falha rollback antes de commit não atribuiu número; o próximo sucesso pode usar esse ordinal sem violar não reutilização. Número confirmado nunca reutilizado, mesmo se resposta falhar.

Sob histórico íntegro, ordinais confirmados são1..A, high_watermark=A; RETIRED não abre buraco. Detectar discrepância → INTEGRITY_CHECK_FAILED, bloquear novas admissões e revisar registros; nunca preencher lacuna presumida automaticamente.

## Migração e recuperação de histórico

Antes de importar/admitir após migração: verificar origem e integridade, pessoa canônica, unicidades, intervalo, links, A/H/high_watermark, Founders Since e estado geração. Não renumerar membros nem diminuir A. Dados incompletos/duplicados/lacunas exigem investigação e plano humano antes de escrita; não admitir até reconciliar. Nenhuma migração implementada neste marco.

Representação pública XXX/100 é formatação do ordinal backend; não ID primário, não candidato calculado no cliente. Reserva de capacidade é opaca; nenhum número provisório em UI/log de notificação.

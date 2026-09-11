# NF-02 — State Machines

Estados propostos de domínio, não schema final. Guards em [Admission Flow](NF-02-admission-flow.md), invariantes em [Numbering Integrity](NF-02-numbering-integrity.md). Diagramas não autorizam executar transições sem permissões/requisitos.

## Application State Machine

INTERESTED é registro separado; INVITED é origem/Invitation, não privilégio. HOLD e READY_FOR_ADMISSION são projeções separadas, não enums de membership. READY_FOR_ADMISSION antecede HOLD; commit-ready acrescenta reserva válida.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> SUBMITTED: submissao ou aceite de convite
    SUBMITTED --> UNDER_REVIEW: revisor autorizado
    UNDER_REVIEW --> NEEDS_INFORMATION: evidencia insuficiente
    NEEDS_INFORMATION --> UNDER_REVIEW: complemento recebido
    UNDER_REVIEW --> ELIGIBLE: politica aprovada satisfeita
    UNDER_REVIEW --> REJECTED: motivo registrado
    ELIGIBLE --> UNDER_REVIEW: reavaliacao justificada
    ELIGIBLE --> ADMITTED: Admission Commit atomico
    DRAFT --> WITHDRAWN: desistir
    SUBMITTED --> WITHDRAWN: desistir
    UNDER_REVIEW --> WITHDRAWN: desistir
    NEEDS_INFORMATION --> WITHDRAWN: desistir
    ELIGIBLE --> WITHDRAWN: desistir e liberar hold
    ADMITTED --> [*]
    REJECTED --> [*]
    WITHDRAWN --> [*]
```

Rejeição não fecha membership inexistente. Nova candidatura/recurso, se permitido por política humana, cria revisão/caso vinculado em vez de apagar decisão; sem política final de recurso inventada. Reavaliação ELIGIBLE→UNDER_REVIEW cancela hold ativo e bloqueia commit, atomicamente sob coordenação da geração. Desistência libera hold ativo na mesma unidade. Após ADMITTED, membership tem lifecycle separado e application permanece histórica.

READY_FOR_ADMISSION=ELIGIBLE + requisitos prévios completos; registra ready_for_admission_at para FIFO antes do HOLD. Commit-ready exige também hold válido. Expiração do hold invalida commit-ready, sem apagar prioridade histórica. Reavaliação/requisito invalidado suspende prontidão e seleção até revisão auditada; nenhuma projeção concede número. Terminais de application não reabrem implicitamente; um titular já admitido não recebe nova admissão.

## Capacity Hold State Machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: createCapacityHold com capacidade
    ACTIVE --> ACTIVE: unica extensao admin ate 24h e teto 72h
    ACTIVE --> EXPIRED: expires_at menor ou igual ao tempo de decisao
    ACTIVE --> RELEASED: abandono voluntario
    ACTIVE --> CANCELLED: cancelamento autorizado
    ACTIVE --> CONSUMED: Admission Commit
    EXPIRED --> [*]
    RELEASED --> [*]
    CANCELLED --> [*]
    CONSUMED --> [*]
```

NF02-OD-02/03 HOMOLOGATED: prazo inicial 48h, loop de extensão uma única vez, até +24h e teto 72h desde criação, antes de expirar, com ator/reason/audit. Guard renewal_count=0 sob transação; segunda extensão INVALID. Não refresh por replay. Nenhum terminal retorna ACTIVE. Eventual novo hold é outro registro e depende de capacidade/seleção. CONSUMED só existe com admission/membership/number duráveis.

## Membership State Machine

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Admission Commit
    ACTIVE --> SUSPENDED: revisao administrativa autorizada
    SUSPENDED --> ACTIVE: motivo resolvido e revisao
    ACTIVE --> CLOSED: encerramento definitivo
    SUSPENDED --> CLOSED: encerramento definitivo
    CLOSED --> [*]
```

CLOSED termina membership e torna número RETIRED atomicamente. Suspensão preserva número ASSIGNED e A. Não inventar lista jurídica final de motivos. Cancelamento de produto não é aresta; recuperação de conta não altera estado por si.

## Founder Number State Machine

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: ordinal ainda nao atribuido conceitualmente
    AVAILABLE --> ASSIGNED: somente Admission Commit
    ASSIGNED --> RETIRED: membership encerrado
    RETIRED --> [*]
```

AVAILABLE é ausência de atribuição histórica, não objeto associado ao candidato. HELD do modelo antigo fica reconciliado como capacidade em FounderCapacityHold, nunca estado de número. Não há ASSIGNED→AVAILABLE ou RETIRED→ASSIGNED.

## Guards de transição e consistência

| Transição | Requisitos | Efeito acoplado |
|---|---|---|
| Aprovar elegibilidade | Revisão autorizada e critérios versionados | Evento, sem hold automático |
| ELIGIBLE→ADMITTED | HOLD válido, pessoa verificada, requisitos/fluxo aprovados | Número+membership+link+audit+operation em transação |
| ACTIVE hold→CONSUMED | Mesmo Admission Commit | Sem decremento repetido de capacidade |
| HOLD expire/release/cancel | State/version atuais e tempo autoritativo | Sem número/Founder/RETIRED |
| ACTIVE/SUSPENDED→CLOSED | Processo/revisão aplicáveis | RETIRED, A inalterado |
| SUSPENDED→ACTIVE | Resolvido e aprovado | Mesmo número/Founder Since |
| Corrigir/vincular conta | Mesma PF verificada | Novo histórico de link, não novo Founder |

Chamada em estado incompatível → INVALID_STATE_TRANSITION, sem mutação parcial. Replay reconhecido de sucesso retorna resultado original, não executa aresta novamente.

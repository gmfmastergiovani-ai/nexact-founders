# NF-03 — Open Architecture Decisions

**2 PENDING HUMAN DECISION**. Não reabrem NF-00/01/02; tratam infraestrutura/autoridade operacional ausentes na inspeção. Row lock, SQL e idempotência são decisões técnicas resolvidas. [Evidência](NF-03-technology-decision-matrix.md).

## NF03-OD-01 — Autoridade canônica de pessoa e convergência NEXACT ID

**Question:** qual autoridade operacional manterá person_id estável e continuidade de identidade entre Plataforma, Website e consumidores?

**Evidence:** E1 possui AuthContext userId/sessionId; E2 serviço NEXACT ID/Prisma com outro contrato; E3 usa issuer/sub; E4 documenta issuer não fornecido/mock. Não foi provada identidade corporativa única nem equivalência de PF.

**Option A:** Plataforma NEXACT como autoridade, migrando/vinculando identidades existentes por plano verificado. Vantagem: alinhamento E1 e ownership; custo: reconciliação/migração e governança dos consumidores.

**Option B:** Website NEXACT ID como autoridade inicial através de adapter; Plataforma consome contrato. Vantagem: aproveita recorte de código E2; risco: documentação/mock/configuração e continuidade ainda precisam prova.

**Option C:** Identity facade corporativa com mapping explícito e autoridade única de person_id, convergência gradual de issuers. Vantagem: preserva consumidores; custo: mais operação e reconciliação, nunca duas autoridades de pessoa.

**Recommendation:** A, com adapter/continuidade controlada de C somente se inventário real revelar usuários existentes. Não migrar automaticamente nem tratar email como prova de igualdade.

**Impact:** HIGH — identity/security/governance. **Reversibility:** DIFFICULT após primeiros membros, MODERATE antes de dados reais. **Dependencies:** responsáveis Identity/Website, inventário de contas e issuer, processo mínimo de verificação PF, Legal Gate. Contrato técnico documentado não homologa mapping.

**Human Decision: PENDING.**

**Gate:** bloqueia adapter real e testes integrados de identidade/produção; contratos e harness sintético podem ser planejados, nunca Founders reais. Não aceitar “userId parece estável” como resolução.

## NF03-OD-02 — Perfil operacional, isolamento e durabilidade histórica

**Question:** utilizar a infraestrutura compartilhada candidata da Plataforma ou operação isolada, com qual orçamento/ownership para provar recuperação segura de admissões reconhecidas?

**Evidence:** E1 aceita container/PostgreSQL e planeja cloud/backup/restore; não provisionados segundo README. Meta genérica RPO≤15min não prova ausência de perda de Founder Number.

**Option A:** API Founders como módulo e worker na operação compartilhada da Plataforma, dados com ownership lógico e recuperação reforçada. Vantagem: simplicidade/custo compartilhado e compatibilidade. Risco: dependência de readiness da plataforma e isolamento operacional a comprovar.

**Option B:** mesmos contratos/runtime em deployment e PostgreSQL dedicados. Vantagem: isolamento e ownership de recuperação; custo: operação/infra adicional, sem necessidade comprovada pela escala de100.

**Option C:** apenas laboratório sintético enquanto infraestrutura compartilhada amadurece. Vantagem: sem exposição de histórico real; desvantagem: posterga piloto e não resolve operação final.

**Recommendation:** A, com durabilidade e restore drill capazes de preservar/reconciliar commits reconhecidos; C é adiamento seguro se A ainda inviável. Não escolher serviço gerenciado específico neste marco. Evitar B sem requisito de risco/operação que justifique custo.

**Impact:** HIGH — deployment/data integrity/custo. **Reversibility:** MODERATE antes do piloto; DIFFICULT com dados reais. **Dependencies:** owner operacional, orçamento, ambientes, backup/PITR/réplica e evidência de recuperação, Security/Data Integrity Gates. Sem RPO/RTO novo arbitrário.

**Human Decision: PENDING.**

**Gate:** bloqueia provisionamento/deploy real e aprovação de recovery operacional. Não bloqueia especificar SQL/ports e planejar testes sintéticos; escolha HIGH não pode ser ignorada ao iniciar slice afetado.

## Saída

NF-03 ARCHITECTURE READINESS: **READY_AFTER_HUMAN_DECISIONS**.
Status: **ARCHITECTURE_READY_FOR_HUMAN_DECISIONS**.
Ordem: NF03-OD-01 → NF03-OD-02 (análise operacional pode ocorrer em paralelo). Sem novas perguntas triviais sobre ORM, clock ou lock. Após resposta, incorporar escolhas e autorizar marco NF-04 separadamente.

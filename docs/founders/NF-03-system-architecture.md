# NF-03 — Founder System Architecture

**APPROVED TECHNICAL DIRECTION** para limites derivados do domínio; integração operacional/identidade tem decisões pendentes. “Approved technical” é decisão técnica deste marco autorizado, não homologação humana nem autorização de implantação. [Evidências E1–E7](NF-03-technology-decision-matrix.md).

## Contexto e boundary

Founder System é capability modular: applications, invitations, eligibility, fila ready, capacity, holds, admission, membership, number, auditoria crítica e metadados de reconhecimento/contratos. Camadas domain → application ports ← adapters, sem import de UI, DNS, pagamento ou SDK de auth no domínio.

Candidato: módulo no monólito modular Plataforma NEXACT, não microservice inicial nem lógica de página Website. Compartilhar runtime não permite escrita cruzada em tabelas. Código Founders continuará com ownership e testes arquiteturais próprios; migração futura pode extrair módulo sem alterar contratos.

```mermaid
flowchart LR
    UI["Website ou outro frontend"] --> API["Founder API adapter"]
    ADM["Admin"] --> API
    API --> CORE["Founder application e domain"]
    ID["Person Identity Contract"] --> CORE
    CORE --> DB[("Founder state, audit e outbox")]
    DB --> WORK["Worker"]
    WORK --> NOTIFY["Notification port"]
    WORK --> REC["Recognition"]
    COM["Commercial system"] --> CTX["Founder context API"]
    CTX --> CORE
    CRM["Interest List / Marketing"] -. referencia opcional .-> API
```

## Separação e fontes autoritativas

| Fato | Fonte proposta única | Limite |
|---|---|---|
| Person Identity reference | NEXACT ID/Identity authority via contrato | Convergência NF03-OD-01; Founders não cria senha/pessoa global alternativa |
| Founder Membership e participação histórica | Founder memberships + audit | Não licensing/CRM |
| Founder Number | founder_numbers | Backend, nunca URL/certificado |
| Capacity | números históricos + holds vigentes | generation counter é projeção conferida |
| Commercial Entitlement | sistema comercial/licenciamento | Founders fornece contexto, não preço/elegibilidade final de produto |
| Product Subscription | domínio comercial | Cancelamento não fecha membership |
| Organization/seats/pagador | domínio Organization/comercial | Não possui número |
| Public Profile | futura publicação opt-in | Ausência de perfil não afeta membership |
| Certificate | serviço Recognition para emissão/status/verificação | Fato de admissão continua Founders |
| Badge | projeção Recognition | Sem duplicar autoridade histórica |

NEXACT ID no catálogo E1 agrupa licensing, mas Founders depende de um port de pessoa e outro comercial separados; não depende desse agrupamento interno.

## Interest / commercial / recognition

Interest List: boundary marketing/CRM (NMC é candidato observado, não integração selecionada). Pode preceder core após Legal Gate: não cria hold/membership/número, não mexe em FIFO nem capacidade. referência de campanha só informação, jamais prioridade.

FounderEntitlementContext v1 expõe membership_id, person_id autorizado, generation_id, status, founder_number_ref/ordinal, founder_since, membership_version e avaliação factual de identidade. Campo benefit_eligibility é NOT_EVALUATED no domínio Founder; autorização econômica é do comercial. Não emitir true por membership ACTIVE. NF-01 FD35, Margin Gate e Best Eligible Price ficam fora.

Badge deriva de membership/number/recognition status; certificado guarda certificate_id, membership_ref, issuance_version, issued_at, verification_ref, artifact_ref e status, sem representar licença. Comparação: signed token permite verificação offline mas dificulta revogação/minimização; lookup ID sequencial permite enumeração; token opaco aleatório com lookup e armazenamento de hash reduz enumeração e permite status atual. Recomendar token opaco com resposta mínima, rate limit, rotação/revogação e sem nome público automático. Certificate name exigido pelo NF-00 vem de port autorizado na emissão; não duplicar perfil completo em Membership. Emissão após CLOSED pode demonstrar fato histórico, sem alegar benefício ativo.

## Deploy e portabilidade

API module no container da Plataforma, worker do mesmo artefato/versionamento separado; UI desacoplada. Same deploy Website é alternativa não preferida por convenções/ownership conflitantes; serviço isolado prematuro acrescenta rede, deploy e segurança para 100 Founders. NF03-OD-02 decide perfil operacional/financiamento, não row lock.

Endpoints públicos via configuração de gateway; domínio próprio/frontends novos não alteram IDs. Auth provider swap preserva person_id por mapping verificado. Cookies não migram entre domínios automaticamente: reautenticar/revincular mesma PF. Nenhum Founder Number incorpora hostname.

## Configuração e versões

| Classe | Exemplos | Controle |
|---|---|---|
| Immutable | Founding 100: capacidade 100, ordinal 1–100, não transferência/reuso, terminais | Perfil de geração central, constraints/guards; não feature flag |
| Controlled | HOLD 48h, extensão única até24h/teto72h; política de elegibilidade; aceites | Versão, vigência, reason/audit; mudar exige governança, sem extensão silenciosa de holds existentes |
| Operational | admissions/applications/invitations enabled, batch budget e pause/resume | Backend, owner, audit e revalidação em transação |
| Presentation | availability mapping/wording/origin | Configuração validada, sem contador público exato inicial |

Flags candidatas: interest_list_enabled no boundary CRM; applications_enabled; invitations_enabled; admissions_enabled; public_applications_enabled; certificate_enabled. Default de mutações reais desabilitado até gates. Nenhuma flag ignora invariantes/Legal Gate. Pause bloqueia novos holds/commits, holds atuais expiram normalmente e podem receber apenas extensão autorizada dentro do teto; comunicação clara sem promessa. Resume não reabre CLOSED.

Versionar API, schema, eventos, eligibility_policy_version, config e terms_version/accepted_at quando aplicáveis. Apenas referência de termos, não texto integral por membership. generation_id permite evolução futura sem criar geração fictícia; perfil Founding100 central, com enforcement DB específico e testes contra drift.

[Persistência](NF-03-persistence-transactions.md) · [API](NF-03-api-contracts.md) · [Roadmap](NF-03-implementation-roadmap.md).

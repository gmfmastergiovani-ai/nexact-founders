# NF-03 — Ecosystem Inspection & Technology Decision Matrix

Inspeção local em 2026-09-11, somente leitura. EXISTING significa artefato/código observado, não serviço provisionado ou homologado para produção. IN DEVELOPMENT significa runtime parcial ou integração incompleta; PLANNED é intenção explícita; PROPOSED é desenho NF-03; UNKNOWN significa falta de evidência verificável. Não foram acessados segredos, bancos ou endpoints reais; testes dos outros projetos não foram executados.

## Fontes e revisões

| ID | Repositório / revisão | Escopo observado |
|---|---|---|
| E1 | Plataforma Nexact — 4945aa2fe2e1e8b200856bea48ba2886d5b9bc76, limpo | README; ADRs 001/002/003/005/008/009; overview, API standards, infrastructure, external-dependencies, service-catalog; app.module, database.service, audit.service, auth-context/guard; migrations 0001/0003 |
| E2 | NEXACT Website — HEAD 04a01d269759aa299a10c05f04fc87a535e0af2a, 203 alterações locais | BACKEND-ARCHITECTURE, NEXACT-ID, package.json, src/platform/README, serviço NEXACT ID e relatório BD-WEB-06 |
| E3 | NEXACT Connect — HEAD 39ac1ecfc60f5e5e8f4b78f4a5f92639446cb081, 85 alterações locais | Adaptador NEXACT ID (JWT/JWKS e contextos de desenvolvimento/ingress) |
| E4 | NEXACT Parthner Hub — 93d2632f874ab45247d2535f4d702cab4caf881d, limpo | PH-03: issuer oficial não fornecido, mock tipado; migrations e gateway mock encontrados |
| E5 | NEXACT Marketing Center (NMC) — 58472b4462250bb0a5e540b25f00400e27bf4ea2, limpo | docs/ARCHITECTURE: Worker/Vinext/D1/R2, outbox, EmailGateway/Resend, domínio comercial separado |
| E6 | Diretório NEXACT — sem HEAD válido | README/package de starter Vinext, D1 opcional; não comprova plataforma corporativa implantada |
| E7 | Founders — 9df4c5721e8c9bb7443943abf5a3908be6851f2a, limpo | Consolidados NF-00/01/02 e NF-03 entry brief lidos integralmente |

Projetos localizados pelo catálogo da aplicação e diretórios NEXACT autorizados/acessíveis. Diretório separado denominado “NEXACT Modular Platform” não foi identificado; E1 define expressamente plataforma modular. Isso não prova inexistência fora do escopo inspecionado. NEXACT Admin aparece como capability em E1/E2; implantação própria não validada. NCR e catálogo dos demais produtos não demonstram infraestrutura Founder pronta.

## Descobertas por componente

| Componente | Classificação | Evidência / limite |
|---|---|---|
| ADRs oficiais E1 e contratos REST/OpenAPI | EXISTING | ADRs aceitas: monólito modular, PostgreSQL, outbox, runtime e portabilidade |
| Runtime E1: Auth, Users, Products, Feedback, Health, Database, Audit | EXISTING (código local) | app.module.ts importa esses módulos; sem provar deploy |
| NEXACT ID completo / verificação de PF / RBAC operacional | IN DEVELOPMENT | E1 AuthContext só userId/sessionId; E2 tem outro serviço; E4 mock; contrato canônico não demonstrado |
| Website e adaptadores Prisma/Supabase | EXISTING (código) | Documentação mistura fases e fallbacks; não equivale a banco central real validado |
| Feedback Center completo | IN DEVELOPMENT | E1 tem recorte de feedback; E2 documenta painel; integração operacional não verificada |
| Licenciamento/entitlements, organizações e Admin E1 | PLANNED | Schema/catálogo não equivalem a módulos ativos; README/external-dependencies delimitam pendências |
| Cloud E1, cache/fila/storage, backup/restore, deploy | PLANNED | README afirma não provisionados; fornecedor/ambiente disponível UNKNOWN |
| Observabilidade | EXISTING (artefatos), PLANNED (operação) | Configuração OTLP/alertas documentada; backends/on-call sem evidência |
| NMC marketing/email/outbox | EXISTING (implementação documentada) | Não selecionado automaticamente como CRM/email transacional Founders |
| NEXACT Connect identity adapter | EXISTING (código), IN DEVELOPMENT (convergência) | Não prova issuer corporativo operante |
| Identity issuer, person_id canônico e processo de unicidade PF | UNKNOWN | NF03-OD-01 |
| Hosting contratado, orçamento, recovery sem perda de admissão | UNKNOWN | NF03-OD-02 |
| Founder System/Recognition integration | PROPOSED | Nenhum código de produção neste marco |

E2 diz “implantado” em algumas seções, mas também descreve mock/fallback. Classificação conservadora baseada no código/local e não nessa palavra isolada. A arquitetura mais recente E1 é candidata à integração, sem migrar nem declarar E2 descontinuado.

## Matriz de candidatos após inspeção

| Área | Candidatos / trade-off | Direção |
|---|---|---|
| Persistence | PostgreSQL E1/E2: relações/constraints/transações; MySQL: apto, mas troca stack; document DB: referências/invariantes exigem disciplina extra; KV distribuído: multi-registro/locks dependem fornecedor; D1 E5: integração Worker e outra semântica transacional | PostgreSQL, compatibilidade com ADR-003/008; não conveniência nova |
| Backend runtime | NestJS/Fastify E1 modular; Next route handlers E2 atrelam operação ao Website; Worker E5 impõe outro adapter/dados | TypeScript e módulo no runtime E1; domínio puro, ports sem Nest/pg |
| Auth/Identity | Adapter E1 vs serviço E2 vs convergência gradual | Person Identity Contract; autoridade real NF03-OD-01 |
| Hosting | API/worker container E1 vs deploy Website vs serviço Founders separado | Módulo no backend E1, worker separado; perfil operacional NF03-OD-02 |
| Jobs | DB outbox+poller vs fila gerenciada vs delayed-only | Outbox durável + poller inicial; fornecedor de fila DEFERRED |
| Observability | OTLP E1 vs telemetria local ad hoc | OpenTelemetry e logs redigidos; backend/retention UNKNOWN |
| Email | Interface Notification E1, Resend adapter E2/E5, novo fornecedor | Port de notificações; escolha de fornecedor DEFERRED, sem envio |
| Interest List | Core membership vs CRM/NMC vs boundary | Boundary marketing/CRM com contrato; nenhuma escrita em capacidade |

Relacional é preferência por constraints e transação multi-entidade; PostgreSQL especificamente já é direção aceita em E1 e possui driver/migrations no runtime. MySQL também poderia servir, mas imporia migração sem benefício observado. Document/KV não são declarados incapazes: custo de emular controles e incompatibilidade local tornam-nos não preferidos. Não reutilizar D1 só por existir no NMC.

## Evidências locais consultáveis

- [E1 README](<../../../../Plataforma Nexact/README.md>).
- [E1 ADR-003](<../../../../Plataforma Nexact/docs/architecture/adrs/ADR-003-data-and-async.md>).
- [E1 ADR-008](<../../../../Plataforma Nexact/docs/architecture/adrs/ADR-008-runtime-stack.md>).
- [E1 API standards](<../../../../Plataforma Nexact/docs/api/standards.md>).
- [E1 AuditService](<../../../../Plataforma Nexact/src/audit/audit.service.ts>).
- [E1 dependências](<../../../../Plataforma Nexact/docs/governance/external-dependencies.md>).
- [E2 NEXACT ID](<../../../../NEXACT Website/docs/NEXACT-ID.md>).
- [E3 adapter](<../../../../NEXACT Connect/app/modules/identity/infrastructure/nexact-id-provider.ts>).
- [E4 integração mock](<../../../../NEXACT Parthner Hub/docs/phases/PH-03-integracao-nexact-id.md>).
- [E5 arquitetura](<../../../NEXACT Marketing Center (NMC)/docs/ARCHITECTURE.md>).

Links externos ao repositório são conveniência local; IDs, revisão e escopo acima preservam a rastreabilidade em clone isolado. E2/E3 tinham trabalho não commitado; seus arquivos lidos não devem ser atribuídos integralmente ao HEAD. SHA256 de snapshots relevantes:
- E2 docs/NEXACT-ID.md: 45EF6BC1448B99D806A14633394927A9946ED5CA6310137736A0873440B1BC5C.
- E2 src/server/nexact-id/service.ts: 3211A841BD58057ABFB28D4B86B92069B1B6064057A74F119474E958B9300341.
- E2 docs/BACKEND-ARCHITECTURE.md: 35FA65CA4DDA62E664EEC4C399617F1F6C6163213E1C865EB75228E6806723C5.
- E3 adapter: 121F75DFEAC4887D2DE1A89CB07A0008BB11F44ABEDF49FF9BF88B21FA76BB68.

[Decisões humanas](NF-03-open-decisions.md) · [Registro](NF-03-decision-register.md).

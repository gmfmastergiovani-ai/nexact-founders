# NEXACT Founders v1.0 Scope Freeze

## Estado

**NEXACT FOUNDERS v1.0 SCOPE FREEZE**

- Release: **NEXACT Founders v1.0.0**
- Data: **2026-09-19**
- Decisão: **NEXACT_FOUNDERS_V1_RELEASED_DEVELOPMENT_COMPLETE**

## Capabilities incluídas

- Portal `/founders` e Interest List com consentimento, persistência, confirmação transacional e proteção de duplicidade;
- administração da Interest List, filtros, archive, convite e conversão controlada;
- application, eligibility, Ready-for-Admission, HOLD 48h/72h e second review;
- Admission Commit atômico e idempotente;
- Founder Number `001–100`, autoritativo, não transferível, não reutilizável e RETIRED terminal;
- membership `ACTIVE`, `SUSPENDED` e `CLOSED` terminal;
- vínculo com identidade Platform NEXACT;
- RBAC, audit, outbox, reconciliation e recovery;
- Founder Dashboard autenticado;
- badge SVG;
- certificado web imprimível e verificação pública sem PII;
- estados de benefícios com domínio comercial separado;
- feedback Founder privado e contextualizado;
- Admin Founders para operação controlada;
- migrations `0001–0006`, backup/restore e observabilidade mínima.

## Regras congeladas

- Founding 100 possui capacidade histórica imutável de 100;
- pessoa física é a titular do Founder Number;
- HOLD não reserva ordinal;
- ordem é definida por Admission Commit efetivo após Ready/FIFO e controles aplicáveis;
- número não é escolhido pelo cliente, operador ou Founder;
- `CLOSED` e `RETIRED` são terminais;
- produto cancelado não encerra membership automaticamente;
- Founder Membership é gratuito;
- Public Applications permanecem OFF;
- FD35 permanece OFF e somente condicionalmente homologado como direção comercial;
- billing não pertence à v1.0;
- exposição pública de perfil permanece opt-in futuro.

## Fora da v1.0

- billing, checkout e gateway de pagamento;
- ativação FD35 e Real Cost Margin Gate;
- Public Applications;
- preenchimento das 100 posições;
- perfil público opt-in;
- badge PNG premium e variações;
- PDF dedicado;
- notification center e automações comerciais avançadas;
- analytics avançado;
- community, gamification, social sharing e wallet/pass.

## Known limitations

- Admin Founders usa token operacional manual; PII e mutações permanecem protegidas na API. Sessão administrativa integrada é melhoria pós-v1;
- badge é SVG e certificado usa impressão/salvamento PDF do navegador;
- não houve envio de e-mail de teste a pessoa real no release gate; provider e variáveis estão configurados e templates/fluxos estão testados;
- dependency advisories não críticos ligados ao tooling Website permanecem para patch cycle controlado;
- Legal Gate público/comercial continua pendente;
- ativação de oferta paga exige Real Cost Margin Validation.

## Release notes

NEXACT Founders v1.0.0 fecha o ciclo controlado completo do Founding 100: aquisição por Interest List, admissão segura, identidade histórica, dashboard privado, badge, certificado verificável, benefícios por estado e feedback. A release preserva applications/admissions públicas, FD35 e billing desligados.

## Release manifest

| Item | Valor |
| --- | --- |
| Version | `1.0.0` |
| Date | `2026-09-19` |
| Platform commit | `72c306ab873c58c3d67001d5006f5dc95430fc08` |
| Website commit | `56f235d38ac1cd2b41ff5a0c914743faa2ac20d5` |
| Founders docs commit | target de `nexact-founders-v1.0.0^{}` |
| Migrations | `0001_initial.sql`–`0006_founder_experience.sql` |
| Platform deployment | `41b6c1cf-7609-4489-b8c5-4e841777be5e` |
| Website deployment | `dpl_FDfUWCNP2D6tobdxYHhTxNfS1VE8` |
| Platform URL | `https://platform-api-pilot.up.railway.app` |
| Website URL | `https://www.nexact.com.br` |
| Release tag | `nexact-founders-v1.0.0` no repositório dedicado Founders docs |

Os repositórios Platform e Website compartilham infraestrutura Git com outros produtos; a tag de produto não foi aplicada neles. Seus commits exatos estão fixados neste manifest.

## Regime posterior ao freeze

Todo trabalho novo deverá ser classificado como:

- **BUG** — comportamento incompatível com o contrato v1.0;
- **IMPROVEMENT** — melhoria sem nova capability essencial;
- **FEATURE** — nova capability ou expansão funcional;
- **OPS** — operação, segurança, dependências, infraestrutura e observabilidade;
- **GROWTH** — aquisição, comunicação, campanhas e expansão do programa.

Mudança de regra congelada exige decisão humana explícita e documentação de impacto. Não existe NF-08 como continuação do desenvolvimento inicial.

## Post-v1 backlog

### BUG

Nenhum bug material conhecido no momento da release.

### IMPROVEMENT

- sessão Admin integrada;
- badge PNG/variações;
- PDF dedicado e acabamento premium;
- checks automatizados adicionais de accessibility;
- notificações operacionais e de certificado.

### FEATURE

- billing/checkout quando comercialmente autorizado;
- ativação FD35 após todos os gates;
- perfil público opt-in;
- community, gamification, social sharing e wallet/pass.

### OPS

- patch cycle das dependências de tooling;
- reconciliação das variáveis administrativas do serviço PostgreSQL após rotações;
- rehearsal periódico de backup/restore;
- monitoramento contínuo de audit/outbox, falhas de admissão e segurança.

### GROWTH

- Public Applications após Legal Gate e autorização;
- analytics avançado;
- campanhas, cohorts e automações comerciais futuras.

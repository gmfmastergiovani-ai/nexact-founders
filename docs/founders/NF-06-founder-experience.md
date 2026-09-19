# NF-06 — Founder Experience, Recognition & Benefits

## Estado do marco

**NF_06_HUMAN_ACTION_REQUIRED**

As capabilities do NF-06 foram implementadas, testadas e publicadas nas branches operacionais corretas. O marco ainda não está concluído porque a migração e os deploys de produção dependem de novas sessões interativas no Railway e no Vercel. Sem esses deploys não é possível executar a validação obrigatória com o Founder 001 real.

Este documento distingue deliberadamente implementação validada de operação em produção. Nenhuma evidência local é apresentada como validação de produção.

## Escopo entregue

O NF-06 completa no código o ciclo funcional necessário para:

1. autenticar o Founder pela identidade já existente na Plataforma NEXACT;
2. apresentar sua identidade histórica e seu estado de membership;
3. emitir badge e certificado a partir da fonte autoritativa;
4. verificar publicamente o certificado com exposição mínima;
5. apresentar benefícios por estado, mantendo FD35 desligado;
6. receber feedback privado e contextualizado;
7. permitir consulta operacional pelos papéis administrativos existentes.

Não foram implementados billing, checkout, perfil público, candidaturas públicas, ativação do FD35 ou admissão de outro Founder.

## Fronteiras e fontes autoritativas

| Fato | Fonte autoritativa | Consumidor |
| --- | --- | --- |
| identidade autenticada | Plataforma NEXACT | Website e Founder System |
| membership, estado e Founder Since | Platform API / PostgreSQL privado | Dashboard e Admin |
| Founder Number | Platform API / PostgreSQL privado | Dashboard, badge e certificado |
| badge/certificado e emissão | Platform API / `founder_recognition_records` | Dashboard e Admin |
| verificação pública | Platform API | rota pública do Website |
| contexto Founder do feedback | Platform API, derivado no servidor | Founder e Admin |
| condição comercial | sistema comercial futuro | Dashboard apenas apresenta estado |

O Website não deriva fatos Founder do JWT. Ele autentica pela Plataforma e consulta os contratos da Platform API. O código não cria outro sistema de login.

## Founder Dashboard

Rota de produção prevista após o deploy: `https://nexact.com.br/founders/me`.

O fluxo utiliza `POST /v1/auth/login` da Plataforma por proxy same-origin do Website. Access e refresh tokens ficam em cookies `HttpOnly` e `SameSite`; credenciais não são persistidas pelo Website.

O dashboard apresenta:

- NEXACT Founders e Founding 100;
- nome do próprio Founder no contexto autenticado;
- Founder Number no formato `XXX/100`;
- Founder Since;
- estado `ACTIVE`, `SUSPENDED` ou `CLOSED`;
- estado de reconhecimento;
- estado dos benefícios;
- acesso e histórico privado de feedback.

UUIDs internos não fazem parte do contrato do dashboard. Pessoa autenticada sem membership recebe resposta não autorizadora (`404`) e não obtém informação sobre outro Founder.

### Matriz de experiência

| Membership | Identidade histórica | Badge/certificado | Benefícios ativos | Feedback |
| --- | --- | --- | --- | --- |
| ACTIVE | visível | disponível | somente os explicitamente disponíveis | disponível |
| SUSPENDED | visível | reconhecimento histórico preservado | inativos durante a suspensão | disponível conforme contrato vigente |
| CLOSED | preservada | reconhecimento histórico preservado | inativos | indisponível para novo envio |

`CLOSED → ACTIVE` continua impossível. Cancelamento de produto não encerra membership.

## Badge digital

O badge é um SVG determinístico gerado pela Platform API. Ele contém NEXACT, FOUNDER, FOUNDING 100 e o número histórico, sempre derivado do backend. O cliente não fornece o ordinal.

Contratos:

- `POST /v1/founders/me/badge` — emissão ou reemissão autenticada e idempotente;
- `GET /v1/founders/me/badge.svg` — obtenção autenticada do SVG já emitido.

A emissão e a reemissão usam o mesmo registro histórico e incrementam metadados de emissão; não criam outra identidade. Eventos de emissão/reemissão são auditados. Visualizações comuns não geram ruído de auditoria.

PNG e variações visuais ficam no backlog pós-v1.

## Certificado Founder

O dashboard oferece um certificado web profissional e imprimível, com suporte nativo do navegador para imprimir ou salvar em PDF. Ele apresenta nome no contexto autenticado, Founding 100, Founder Number, Founder Since e link de verificação.

Contrato:

- `POST /v1/founders/me/certificate` — emissão ou reemissão autenticada e idempotente.

Cada membership mantém um único identificador histórico de verificação. Reemissão não muda a identidade do certificado e é auditada separadamente. Um gerador de PDF dedicado foi adiado porque não é necessário para o funcionamento e adicionaria dependência e custo operacional.

## Verificação pública

Contratos:

- `GET /v1/founders/verify/{verificationId}` na Platform API;
- `/founders/verify/{verificationId}` no Website.

O identificador é um UUID opaco e não sequencial. Um resultado válido divulga apenas validade, Founding 100, Founder Number e Founder Since. Nome, e-mail, UUID de membership, audit e metadados internos não são divulgados. Nome público continua condicionado a opt-in futuro.

Token inexistente ou inválido produz resposta genérica de certificado não encontrado, sem enumeração adicional.

## Benefícios

O dashboard trata reconhecimento histórico e benefícios comerciais como fatos diferentes. Ele apresenta estados explícitos como `AVAILABLE`, `COMING_SOON`, `PLANNED` e `INACTIVE`.

- reconhecimento histórico: disponível conforme membership histórico;
- feedback prioritário: disponível para estados permitidos;
- early access: planejado e dependente do produto;
- Founder Discount: em preparação;
- política de gratuidade do piloto até 31/12/2026: `HUMAN_POLICY_INPUT_REQUIRED`, pois não foi promovida a regra de produto neste marco.

Membership Founder continua gratuito. O dashboard não promete preço nominal vitalício, produtos gratuitos, acesso universal, produtos futuros automáticos ou assentos ilimitados.

### FD35

**FD35 permanece OFF.**

A direção comercial condicional de 35% está preservada nos documentos do NF-01, mas não há desconto ativo, preço publicado, cálculo de margem, cobrança ou entitlement comercial executável. O contrato expõe somente o contexto necessário para uma futura integração comercial.

## Feedback Founder

O NF-06 reutiliza a capacidade de feedback da Plataforma e a amplia para o contexto Founder. Não foi criado um sistema público paralelo.

Contratos autenticados:

- `GET /v1/founders/me/feedback` — histórico privado da pessoa autenticada;
- `POST /v1/founders/me/feedback` — envio idempotente.

O formulário recebe categoria, produto/contexto, título e descrição. No servidor, o registro recebe a referência de membership, geração e Founder Number correspondentes à identidade autenticada. O cliente não escolhe essas referências.

Todo feedback Founder nasce com visibilidade `PRIVATE` e estado `RECEIVED`. O envio é auditado. A interface administrativa existente exibe a origem Founder e o contexto necessário para triagem. Nenhum feedback real foi enviado durante a implementação.

## Administração

O painel Founders existente foi ampliado para apresentar:

- estado do membership e dos benefícios;
- confirmação explícita de FD35 desligado;
- emissões de badge e certificado;
- feedback originado de Founder.

As rotas administrativas continuam protegidas pelos contratos de operador e RBAC já existentes. Nenhum novo super-admin foi criado e nenhum invariant de membership pode ser quebrado pelo painel.

## Persistência e migração

A migração `0006_founder_experience.sql`:

- cria `founder_recognition_records` com identificador opaco, contadores e datas de emissão;
- preserva uma identidade de reconhecimento por membership;
- protege fatos históricos por trigger;
- amplia feedback para título, contexto, referência de membership e visibilidade privada;
- permite feedback sem produto catalogado quando o contexto for transversal;
- inclui grants mínimos para o runtime.

A Platform API exige schema version `0006`. A migração passou do zero em PostgreSQL local isolado. Em produção ela deve ser aplicada com credencial de migração antes do deploy do runtime; a role da aplicação permanece sem DDL.

## Segurança e privacidade

- autenticação reutilizada da Plataforma, sem credenciais armazenadas pelo Website;
- sessões web em cookies `HttpOnly` e `SameSite`;
- mutações same-origin e chaves de idempotência;
- Platform API como autoridade, sem confiança em atributos Founder fornecidos pelo navegador;
- badge e certificado impossíveis sem membership histórico correspondente;
- verification ID opaco;
- resposta pública sem PII;
- feedback privado por padrão;
- RBAC existente para administração;
- emissão e feedback auditados;
- nenhum secret ou token versionado.

O Legal Minimum do piloto permanece preservado. Este marco não altera consentimento público nem cria perfil público.

## Validação executada

### Platform API

- lint: PASS;
- typecheck: PASS;
- build: PASS;
- unit/regression: PASS, 24 testes executados e 22 pulados quando dependiam de banco no runner genérico;
- integração PostgreSQL dedicada: PASS, 27/27;
- Founder NF-06: ACTIVE, não-Founder, SUSPENDED, CLOSED, número autoritativo, badge, certificado, idempotência, verificação válida/inválida, ausência de PII, benefícios, FD35 OFF, feedback privado/contextual e auditoria;
- integridade anterior: T1–T14, incluindo corrida pela última posição;
- migrações limpas 0001–0006: PASS;
- validador arquitetural: PASS, 46 artefatos, 46 documentos e 27 tabelas;
- varredura de secrets: PASS, 141 arquivos.

### Website

- lint: PASS;
- typecheck: PASS;
- testes: PASS, 89/89;
- build de produção: PASS, 150 rotas;
- varredura de secrets: PASS, 707 arquivos;
- `npm audit` no threshold crítico: PASS após Next.js 16.3.5;
- assets validation: PASS, zero erro e 26 avisos preexistentes;
- Prisma schema validation: PASS;
- render local desktop e mobile 390×844: PASS, sem overflow evidente.

O `format:check` global encontrou 651 arquivos históricos fora do padrão. Nenhum desses arquivos foi reformatado porque isso seria uma refatoração ampla fora do NF-06. As alterações do marco foram verificadas pelas suites acima.

## Produção e ação humana necessária

Endpoints atualmente operacionais antes do NF-06:

- Website: `https://nexact.com.br`;
- Platform API: `https://platform-api-pilot.up.railway.app`.

As sessões locais dos CLIs expiraram:

- Railway CLI: `Unauthorized`;
- Vercel CLI: `loggedIn:false`, ação de login requerida.

A automação por browser também ficou indisponível por falha do ambiente ao carregar a política de request headers. Não foram solicitados tokens nem credenciais em texto e nenhum bypass inseguro foi usado.

Sequência mínima após autenticação interativa:

1. autenticar o Railway CLI e confirmar projeto/ambiente/serviço existentes;
2. executar a migração `0006` por job ou credencial administrativa temporária, sem conceder DDL à role de runtime;
3. integrar/deployar o commit Platform `72c306ab873c58c3d67001d5006f5dc95430fc08` na branch de produção `codex/npl-deploy-03-free-pilot`;
4. confirmar health/readiness com schema `0006`;
5. autenticar o Vercel CLI e implantar o Website do commit `56f235d38ac1cd2b41ff5a0c914743faa2ac20d5` no projeto existente `nexact-platform-xhz7`;
6. validar com Giovani Marques / `001/100`: login, dashboard, Founder Since, membership, badge, certificado, verificação e acesso ao feedback, sem enviar feedback real;
7. validar Admin e confirmar novamente `100 / 1 / 99 / 1 / 1 / PASS`;
8. manter Public Applications e FD35 desligados.

## Backlog pós-v1

- exportação PNG do badge;
- gerador dedicado e design premium de PDF;
- perfil público opt-in;
- analytics avançado quando houver ferramenta existente adequada;
- notificações e comunicação de certificado;
- social sharing;
- variações de badge;
- wallet/pass;
- comunidade e gamificação;
- billing e ativação comercial, mediante gates próprios.

Esses itens são melhorias. Nenhum deles substitui o gate atual de deploy e validação de produção.

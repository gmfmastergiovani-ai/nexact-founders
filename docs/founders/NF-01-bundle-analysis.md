# NF-01A — Bundle Analysis

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

| Configuração | P mensal | FD20 | FD25 | FD30 | FD35 |
|---|---:|---:|---:|---:|---:|
| Free | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| P2 — PRO 2D | 89,90 | 71,92 | 67,43 | 62,93 | 58,44 |
| P3 — PRO 3D | 119,90 | 95,92 | 89,93 | 83,93 | 77,94 |
| A — Architecture | 39,90 | 31,92 | 29,93 | 27,93 | 25,94 |
| T — Topography | 49,90 | 39,92 | 37,43 | 34,93 | 32,44 |
| V — Vectorizer | 34,90 | 27,92 | 26,18 | 24,43 | 22,69 |
| B1 — P2+A | 129,80 | 103,84 | 97,35 | 90,86 | 84,37 |
| B2 — P3+A | 159,80 | 127,84 | 119,85 | 111,86 | 103,87 |
| B3 — P2+T | 139,80 | 111,84 | 104,85 | 97,86 | 90,87 |
| B4 — P3+T | 169,80 | 135,84 | 127,35 | 118,86 | 110,37 |
| B5 — P2+V | 124,80 | 99,84 | 93,60 | 87,36 | 81,12 |
| B6 — P3+V | 154,80 | 123,84 | 116,10 | 108,36 | 100,62 |
| B7 — P2+A+V | 164,70 | 131,76 | 123,53 | 115,29 | 107,06 |
| B8 — P3+A+V | 194,70 | 155,76 | 146,03 | 136,29 | 126,56 |
| B9 — P2+T+V | 174,70 | 139,76 | 131,03 | 122,29 | 113,56 |
| B10 — P3+T+V | 204,70 | 163,76 | 153,53 | 143,29 | 133,06 |
| B11 — P3+A+T+V | 244,60 | 195,68 | 183,45 | 171,22 | 158,99 |

### Shared Cost Sensitivity — valores atuais
Mesmo α∈[0,1] do NF-01D: Cα=Cshared+α(Cadditive−Cshared); Cshared=Imax+eF+S_unit. Não é economia comprovada. N igual nas visões. A tabela cobre quatro FDs × três cenários; gates shared/médio/aditivo.
| Bundle | FD | S1 | S2 | S3 |
|---|---:|---|---|---|
| B1 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B1 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B1 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B1 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B2 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B2 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B2 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B2 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B3 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B3 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B3 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B3 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B4 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B4 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B4 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/CONDITIONAL |
| B4 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B5 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B5 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B5 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B5 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B6 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B6 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/PASS/CONDITIONAL |
| B6 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B6 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | PASS/CONDITIONAL/FAIL |
| B7 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B7 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B7 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B7 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B8 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B8 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B8 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B8 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B9 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B9 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B9 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B9 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B10 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/CONDITIONAL |
| B10 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B10 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B10 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B11 | 20 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B11 | 25 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/PASS/FAIL |
| B11 | 30 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |
| B11 | 35 | TARGET/TARGET/TARGET | TARGET/TARGET/TARGET | TARGET/CONDITIONAL/FAIL |

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Status: **MODELING ONLY — MODEL_COMPLETE_DATA_REQUIRED**. BRL/mês. Cada bundle soma plano-base e acréscimos humanos; PRO 3D já contém a camada PRO 2D. Nada nesta tabela cria SKU ou elegibilidade final.

| ID | Product / Module / Bundle | Public Modeling Price | FD20 | FD25 | FD30 | FD35 |
|---|---|---:|---:|---:|---:|---:|
| B1 | NexactCAD PRO 2D + Architecture | 129,80 | 103,84 | 97,35 | 90,86 | 84,37 |
| B2 | NexactCAD PRO 3D + Architecture | 159,80 | 127,84 | 119,85 | 111,86 | 103,87 |
| B3 | NexactCAD PRO 2D + Topography | 139,80 | 111,84 | 104,85 | 97,86 | 90,87 |
| B4 | NexactCAD PRO 3D + Topography | 169,80 | 135,84 | 127,35 | 118,86 | 110,37 |
| B5 | NexactCAD PRO 2D + Vectorizer | 109,80 | 87,84 | 82,35 | 76,86 | 71,37 |
| B6 | NexactCAD PRO 3D + Vectorizer | 139,80 | 111,84 | 104,85 | 97,86 | 90,87 |
| B7 | NexactCAD PRO 2D + Architecture + Vectorizer | 149,70 | 119,76 | 112,28 | 104,79 | 97,31 |
| B8 | NexactCAD PRO 3D + Architecture + Vectorizer | 179,70 | 143,76 | 134,78 | 125,79 | 116,81 |
| B9 | NexactCAD PRO 2D + Topography + Vectorizer | 159,70 | 127,76 | 119,78 | 111,79 | 103,81 |
| B10 | NexactCAD PRO 3D + Topography + Vectorizer | 189,70 | 151,76 | 142,28 | 132,79 | 123,31 |
| B11 | NexactCAD PRO 3D + Architecture + Topography + Vectorizer | 229,60 | 183,68 | 172,20 | 160,72 | 149,24 |

## Regras e riscos

Preço público modelado = soma dos componentes sem desconto. Aplicar Founder Discount uma única vez e arredondar no total, conforme [cenários](NF-01-pricing-scenarios.md). **NON-CUMULATIVE by default**: sem bundle discount, volume discount ou Founder sobre bundle previamente descontado.

B1–B10 cobrem os workflows solicitados, não decisão de pré-requisito comercial. B11 é **Full Professional Bundle — somente análise**, não pacote a comercializar automaticamente. Seu teto de benefício modelado FD35 é redução de 80,36: de 229,60 para 149,24/mês. Esse teto vale apenas para B11 com uma unidade comercial modelada; não limita custo de uso, assentos ou programa inteiro.

FD35 dos bundles vai de 71,37 (B5) a 149,24 (B11). Mais módulos elevam economia absoluta e podem elevar suporte/integração; não assumir custo aditivo independente, subsídio cruzado sustentável ou ausência de canibalização.

## Custo composto e Margin Gate

Identificar custos diretos por componente e custos compartilhados únicos (base, infraestrutura, identidade, suporte). Custos compartilhados entram uma vez; add-on pode acrescentar integração/onboarding/cauda de uso. Não multiplicar custo da base porque existem três add-ons. Se cada módulo tiver percentual distinto futuramente, a regra homogênea deste estudo precisará revisão explícita, sem stacking.

Todas as **44 células pagas de cenário bundle** têm preço calculado e Margin Gate **INSUFFICIENT_DATA**: custos, tributos, taxas, uso, assentos e m permanecem desconhecidos. Dependências definitivas OPEN. B2/B4/B6/B8/B10/B11 também dependem do **PRO 3D COMMERCIAL READINESS GATE — PENDING**.

## Recomendação de arquitetura

Usar combinações como comparadores de workflow. Priorizar poucas combinações com dados antes de criar catálogo complexo; não escolher B11 apenas por maior percepção de economia. Base + Topography deve ser comparada à solução topográfica completa concorrente, não comparar apenas o acréscimo de 49,90 a produto completo. Base + Vectorizer exige estudo de produtividade e recursos equivalentes, não equiparação automática a CAD completo.

Standalone Vectorizer, inclusão no PRO 3D, política anual e bundles com preço próprio ficam para homologação futura. Nenhuma mudança em produto, pacote de distribuição ou N3D.

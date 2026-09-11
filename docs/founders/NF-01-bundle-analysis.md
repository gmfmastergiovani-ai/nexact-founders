# NF-01A — Bundle Analysis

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

# NF-01D — Vectorizer Deep Dive

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Vectorizer34,90 FD35=22,69: S1TARGET85,4707%, S2PASS51,3773%, S3FAIL−9,4070%. [12 cálculos completos, delta e tetos atuais](NF-01E-vectorizer-repricing.md). Comparação mensal/bundle atual nos [cenários](NF-01D-cost-scenarios.md); dados de compartilhamento ainda não comprovados.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**ILLUSTRATIVE PLANNING ASSUMPTION**. Input mensal addon19,90 preservado; FD35=12,94. S1 TARGET, S2 FAIL, S3 FAIL → **FD35_FRAGILE**, sempre **REAL_COST_VALIDATION_REQUIRED**.

| Cenário | F | D | N | Infra | Externos | Suporte | Contribution | M | Gate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| S1 | 12,94 | 1,1646 | 11,7754 | 1,0000 | 0,0000 | 2,0000 | 8,7754 | 74,52% | TARGET |
| S2 | 12,94 | 2,4410 | 10,4990 | 3,0000 | 0,6470 | 5,0000 | 1,8520 | 17,64% | FAIL |
| S3 | 12,94 | 3,8468 | 9,0932 | 6,0000 | 1,2940 | 10,0000 | -8,2008 | -90,19% | FAIL |

## Peso do custo e fronteiras

Taxa fixa S2=0,50 (3,86% de F); S3=1 (7,73%). Suporte2/5/10 equivale a15,46%/38,64%/77,28% de F; infra1/3/6 equivale a7,73%/23,18%/46,37%. São pesos sobre receita bruta, não quedas fixas em pontos da margem líquida.

MaximumSupportCostForPASS S1=4,8877, S2=1,6025, S3=-2,7474. S3 negativo: nem suporte zero alcança PASS. Minutos: COST PER MINUTE REQUIRED.

Em S2, remover apenas f=0,50 não resolve: C=8,6470 e N sem f=10,9990, M=21,38% FAIL. Ajustar somente cobrança não basta nessas hipóteses. Infra/processamento/raster/storage e frequência de uso devem ser medidos: não acrescentar novo custo inventado fora do driver infra/externos já modelado.

## Monthly Add-on versus Bundle Inclusion

Abaixo, todos em FD35. Bundles A+V/T+V são **comparações algébricas de módulos**, não ofertas standalone ou confirmação técnica/comercial sem base. B7/B9 fornecem os correspondentes com base2D. Não somar base2D e3D.

Additive: infra soma, suporte por componente; Shared extreme: infra máxima, suporte uma vez. Externos e taxa fixa conforme cenário, esta uma vez por cobrança. Colunas apresentam margem/gate aditivo → compartilhado.

| Conjunto | F | S1 aditivo → shared | S2 aditivo → shared | S3 aditivo → shared |
|---|---:|---|---|---|
| P2+V | 71,37 | 89,22% TARGET → 93,84% TARGET | 64,15% TARGET → 77,45% TARGET | 21,09% FAIL → 50,36% PASS |
| P3+V | 90,87 | 90,33% TARGET → 93,95% TARGET | 68,02% TARGET → 78,44% TARGET | 28,32% FAIL → 51,22% PASS |
| A+V | 38,87 | 83,04% TARGET → 91,52% TARGET | 44,86% CONDITIONAL → 69,44% TARGET | -22,40% FAIL → 32,17% FAIL |
| T+V | 45,37 | 84,26% TARGET → 91,52% TARGET | 49,38% CONDITIONAL → 70,40% TARGET | -12,06% FAIL → 34,46% FAIL |
| P2+A+V | 97,31 | 88,71% TARGET → 95,48% TARGET | 62,46% TARGET → 81,92% TARGET | 17,58% FAIL → 60,31% TARGET |
| P2+T+V | 103,81 | 88,89% TARGET → 95,77% TARGET | 63,31% TARGET → 82,69% TARGET | 19,50% FAIL → 62,01% TARGET |

### Valor incremental de adicionar Vectorizer

Comparar B5−P2 e B6−P3 na mesma transação evita confundir margem total do bundle com economia do addon. ΔF tem arredondamento de bundle (pode ser12,93 em vez de12,94). Additive ΔC=I_V+S_unit+eΔF. Shared ΔC=ΔImax+eΔF, assumindo nenhum suporte adicional — hipótese forte, não fato.

| Comparação | Cenário | ΔN | ΔContribution aditivo | ΔContribution shared |
|---|---|---:|---:|---:|
| B5 − P2 | S1 | 11,7663 | 8,7663 | 11,7663 |
| B5 − P2 | S2 | 10,9905 | 2,3440 | 10,3440 |
| B5 − P2 | S3 | 10,0854 | -7,2076 | 8,7924 |
| B6 − P3 | S1 | 11,7663 | 8,7663 | 11,7663 |
| B6 − P3 | S2 | 10,9905 | 2,3440 | 10,3440 |
| B6 − P3 | S3 | 10,0854 | -7,2076 | 8,7924 |

Bundle pode funcionar como **bundle value enhancer** se compartilhamento e valor de workflow forem demonstrados; resultado agregado sozinho não justifica subsídio oculto. Monthly add-on permanece candidato em S1, frágil em S2/S3. Avaliar custos/arquitetura antes de rejeitar19,90 ou simplesmente elevar preço. Sem preço anual/standalone ou inclusão universal homologada. Não criar créditos/pay-per-use.

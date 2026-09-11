# NF-01B — Long-Term Stress

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

### Stress atual NF-01E

Modelo NF-01D inalterado: P'=HALF_UP(P(1+g),2), F'=HALF_UP(0,65P',2), N'=F'(1−t−q)−f, C'=(I+S+eF')(1+h). Recalculados768 testes FD35,384 afetados por V (V+B5–B11). Nenhuma alíquota, taxa, infra ou suporte reduzido. Todos ILLUSTRATIVE PLANNING ASSUMPTIONS.

| Preço +% | Custo +% | F Vectorizer | S1 margem/gate | S2 margem/gate | S3 margem/gate |
|---|---:|---:|---|---|---|
| 0 | 0 | 22,69 | 85,4707% TARGET | 51,3773% PASS | -9,4070% FAIL |
| 0 | 25 | 22,69 | 81,8383% TARGET | 39,2216% FAIL | -36,7588% FAIL |
| 0 | 50 | 22,69 | 78,2060% TARGET | 27,0660% FAIL | -64,1105% FAIL |
| 0 | 100 | 22,69 | 70,9414% TARGET | 2,7546% FAIL | -118,8140% FAIL |
| 10 | 0 | 24,95 | 86,7868% TARGET | 55,3423% PASS | -0,1842% FAIL |
| 10 | 25 | 24,95 | 83,4835% TARGET | 44,1778% CONDITIONAL | -25,2302% FAIL |
| 10 | 50 | 24,95 | 80,1801% TARGET | 33,0134% FAIL | -50,2763% FAIL |
| 10 | 100 | 24,95 | 73,5735% TARGET | 10,6845% FAIL | -100,3683% FAIL |
| 25 | 0 | 28,36 | 88,3755% TARGET | 60,1034% TARGET | 10,8178% FAIL |
| 25 | 25 | 28,36 | 85,4694% TARGET | 50,1292% PASS | -11,4778% FAIL |
| 25 | 50 | 28,36 | 82,5633% TARGET | 40,1550% CONDITIONAL | -33,7733% FAIL |
| 25 | 100 | 28,36 | 76,7510% TARGET | 20,2067% FAIL | -78,3645% FAIL |
| 50 | 0 | 34,03 | 90,3124% TARGET | 65,8704% TARGET | 24,0391% FAIL |
| 50 | 25 | 34,03 | 87,8905% TARGET | 57,3380% PASS | 5,0489% FAIL |
| 50 | 50 | 34,03 | 85,4685% TARGET | 48,8056% CONDITIONAL | -13,9414% FAIL |
| 50 | 100 | 34,03 | 80,6247% TARGET | 31,7409% FAIL | -51,9218% FAIL |

Bundles afetados: distribuição TARGET/PASS/CONDITIONAL/FAIL entre16 testes por cenário, visão aditiva:
| Bundle | S1 T/P/C/F | S2 T/P/C/F | S3 T/P/C/F |
|---|---|---|---|
| B5 | 16/0/0/0 | 8/5/2/1 | 0/0/2/14 |
| B6 | 16/0/0/0 | 10/4/2/0 | 0/1/1/14 |
| B7 | 16/0/0/0 | 7/4/3/2 | 0/0/1/15 |
| B8 | 16/0/0/0 | 8/5/2/1 | 0/0/2/14 |
| B9 | 16/0/0/0 | 8/4/2/2 | 0/0/1/15 |
| B10 | 16/0/0/0 | 10/3/2/1 | 0/0/2/14 |
| B11 | 16/0/0/0 | 8/4/2/2 | 0/0/1/15 |

S2 Vectorizer com preço constante e C+25% já perde PASS. A tabela pode recuperar margem mantendo percentual, sem garantia de demanda; nominal price lock continua rejeitado. A revisão de erosão usa política NF-01C, sem alteração do benefício.


## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

## Atualização NF-01D — stress numérico FD35

**ILLUSTRATIVE PLANNING ASSUMPTION**. Política líquida NF-01C preservada. 16 configurações ×3 cenários ×4 variações de preço ×4 variações de custo = **768 testes FD35**, incluindo baseline. g=0/10/25/50%; h=0/25/50/100%.

P'=ROUND_HALF_UP(P(1+g),2); F'=ROUND_HALF_UP(P'×0,65,2); N'=F'(1−t−q)−f; C'=[I+S+eF'] × (1+h). Externos acompanham o novo preço por hipótese humana e depois recebem shock h; tributos/cobrança são deduzidos uma vez, não inflados novamente por h. Bundle usa custo aditivo; não presume economia compartilhada.

### Produtos individuais — gates por combinação

| Cenário | Preço +% | Custo +% | PRO2D | PRO3D | Architecture | Topography | Vectorizer |
|---|---:|---:|---|---|---|---|---|
| S1 | 0 | 0 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 0 | 25 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 0 | 50 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 0 | 100 | TARGET | TARGET | TARGET | TARGET | CONDITIONAL |
| S1 | 10 | 0 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 10 | 25 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 10 | 50 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 10 | 100 | TARGET | TARGET | TARGET | TARGET | PASS |
| S1 | 25 | 0 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 25 | 25 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 25 | 50 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 25 | 100 | TARGET | TARGET | TARGET | TARGET | PASS |
| S1 | 50 | 0 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 50 | 25 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 50 | 50 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S1 | 50 | 100 | TARGET | TARGET | TARGET | TARGET | TARGET |
| S2 | 0 | 0 | TARGET | TARGET | PASS | TARGET | FAIL |
| S2 | 0 | 25 | TARGET | TARGET | CONDITIONAL | PASS | FAIL |
| S2 | 0 | 50 | TARGET | TARGET | FAIL | CONDITIONAL | FAIL |
| S2 | 0 | 100 | CONDITIONAL | PASS | FAIL | FAIL | FAIL |
| S2 | 10 | 0 | TARGET | TARGET | TARGET | TARGET | FAIL |
| S2 | 10 | 25 | TARGET | TARGET | PASS | PASS | FAIL |
| S2 | 10 | 50 | TARGET | TARGET | CONDITIONAL | CONDITIONAL | FAIL |
| S2 | 10 | 100 | PASS | PASS | FAIL | FAIL | FAIL |
| S2 | 25 | 0 | TARGET | TARGET | TARGET | TARGET | FAIL |
| S2 | 25 | 25 | TARGET | TARGET | PASS | PASS | FAIL |
| S2 | 25 | 50 | TARGET | TARGET | CONDITIONAL | PASS | FAIL |
| S2 | 25 | 100 | PASS | PASS | FAIL | FAIL | FAIL |
| S2 | 50 | 0 | TARGET | TARGET | TARGET | TARGET | CONDITIONAL |
| S2 | 50 | 25 | TARGET | TARGET | TARGET | TARGET | FAIL |
| S2 | 50 | 50 | TARGET | TARGET | PASS | PASS | FAIL |
| S2 | 50 | 100 | TARGET | TARGET | FAIL | CONDITIONAL | FAIL |
| S3 | 0 | 0 | CONDITIONAL | CONDITIONAL | FAIL | FAIL | FAIL |
| S3 | 0 | 25 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 0 | 50 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 0 | 100 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 10 | 0 | CONDITIONAL | CONDITIONAL | FAIL | FAIL | FAIL |
| S3 | 10 | 25 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 10 | 50 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 10 | 100 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 25 | 0 | PASS | PASS | FAIL | FAIL | FAIL |
| S3 | 25 | 25 | FAIL | CONDITIONAL | FAIL | FAIL | FAIL |
| S3 | 25 | 50 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 25 | 100 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 50 | 0 | PASS | PASS | FAIL | FAIL | FAIL |
| S3 | 50 | 25 | CONDITIONAL | CONDITIONAL | FAIL | FAIL | FAIL |
| S3 | 50 | 50 | FAIL | FAIL | FAIL | FAIL | FAIL |
| S3 | 50 | 100 | FAIL | FAIL | FAIL | FAIL | FAIL |

### Bundles — distribuição dos 16 testes por cenário

| Bundle | Cenário | TARGET | PASS | CONDITIONAL | FAIL | Pior margem |
|---|---|---:|---:|---:|---:|---:|
| B1 | S1 | 16 | 0 | 0 | 0 | 81,77% |
| B1 | S2 | 10 | 3 | 2 | 1 | 37,60% |
| B1 | S3 | 0 | 1 | 1 | 14 | -37,13% |
| B2 | S1 | 16 | 0 | 0 | 0 | 83,07% |
| B2 | S2 | 11 | 3 | 2 | 0 | 42,60% |
| B2 | S3 | 0 | 1 | 3 | 12 | -28,44% |
| B3 | S1 | 16 | 0 | 0 | 0 | 81,86% |
| B3 | S2 | 10 | 3 | 2 | 1 | 38,64% |
| B3 | S3 | 0 | 1 | 1 | 14 | -34,77% |
| B4 | S1 | 16 | 0 | 0 | 0 | 83,07% |
| B4 | S2 | 11 | 3 | 2 | 0 | 43,16% |
| B4 | S3 | 0 | 1 | 3 | 12 | -27,01% |
| B5 | S1 | 16 | 0 | 0 | 0 | 78,44% |
| B5 | S2 | 7 | 4 | 3 | 2 | 28,30% |
| B5 | S3 | 0 | 0 | 1 | 15 | -57,81% |
| B6 | S1 | 16 | 0 | 0 | 0 | 80,65% |
| B6 | S2 | 9 | 4 | 2 | 1 | 36,03% |
| B6 | S3 | 0 | 0 | 2 | 14 | -43,35% |
| B7 | S1 | 16 | 0 | 0 | 0 | 77,41% |
| B7 | S2 | 6 | 4 | 3 | 3 | 24,91% |
| B7 | S3 | 0 | 0 | 1 | 15 | -64,83% |
| B8 | S1 | 16 | 0 | 0 | 0 | 79,30% |
| B8 | S2 | 8 | 4 | 2 | 2 | 31,49% |
| B8 | S3 | 0 | 0 | 1 | 15 | -52,44% |
| B9 | S1 | 16 | 0 | 0 | 0 | 77,77% |
| B9 | S2 | 7 | 3 | 3 | 3 | 26,62% |
| B9 | S3 | 0 | 0 | 1 | 15 | -61,01% |
| B10 | S1 | 16 | 0 | 0 | 0 | 79,50% |
| B10 | S2 | 8 | 4 | 2 | 2 | 32,58% |
| B10 | S3 | 0 | 0 | 1 | 15 | -49,88% |
| B11 | S1 | 16 | 0 | 0 | 0 | 78,65% |
| B11 | S2 | 7 | 4 | 3 | 2 | 29,62% |
| B11 | S3 | 0 | 0 | 1 | 15 | -55,84% |

### Price escalation versus nominal lock — demonstração, não reabertura

PRO2D, S2, custo +50%:
| Preço público | Founder percentual F | M percentual | F hipotético nominal lock | M nominal lock |
|---|---:|---:|---:|---:|
| +0% | 58,44 | 60,58% | 58,44 | 60,58% |
| +10% | 64,28 | 63,39% | 58,44 | 60,58% |
| +25% | 73,05 | 66,75% | 58,44 | 60,58% |
| +50% | 87,65 | 70,85% | 58,44 | 60,58% |

Aumento da tabela eleva Founder Price mantendo percentual, recuperando parte da margem. Lock nominal hipotético mantém receita congelada; comparação ilustra decisão já rejeitada no NF-00, sem reabri-la. Não é autorização de reajuste ou previsão de demanda. Proteção continua sujeita ao processo humano [Margin Erosion / LAST RESORT](NF-01C-margin-policy.md); os cenários não autorizam alterar percentual protegido.

As análises anteriores abaixo são histórico/metodologia complementar.

**STRESS SCENARIOS**, não previsões, reajustes aprovados ou price lock. HUMAN-PROVIDED: preço-base +10/+25/+50%; custo incremental +25/+50/+100%. DERIVED: fatores abaixo. Dados reais continuam UNKNOWN.

## Método e grade executada analiticamente

Para cada uma das 64 combinações da [matriz](NF-01-cost-ceiling-matrix.md): P'=ROUND_HALF_UP(P(1+g),2); F'=ROUND_HALF_UP(P'(1−d),2); C'=C(1+h); D'=T(F')+Fees(F')+O(F'); N'=F'−D'.
Contribution'=N'−C'; grossMargin'=Contribution'/F'; netMargin'=Contribution'/N' quando N'>0. Preço público de bundle é somado antes de aplicar g; política futura de reajuste por componente exige nova simulação.

Grade: g={0,10%,25%,50%}, h={0,25%,50%,100%}. São 16 pares, incluindo baseline, por linha; 1.024 avaliações algébricas, não 1.024 resultados reais medidos. Aplicar três thresholds às duas métricas; custos ainda parametrizados.

Antes de deduções, limite exato do custo incremental ORIGINAL C = F'(1−m)/(1+h). Em relação ao limite baseline e ignorando somente efeito centesimal do preço, o fator é (1+g)/(1+h):

| Preço-base | Custo +0% | +25% | +50% | +100% |
|---|---:|---:|---:|---:|
| +0% | 1,0000 | 0,8000 | 0,6667 | 0,5000 |
| +10% | 1,1000 | 0,8800 | 0,7333 | 0,5500 |
| +25% | 1,2500 | 1,0000 | 0,8333 | 0,6250 |
| +50% | 1,5000 | 1,2000 | 1,0000 | 0,7500 |

Fator <1 reduz tolerância ao custo original. Mesmo preço +50% não compensa custo dobrado: tolerância cai a 75% do baseline idealizado. +25/+25 ou +50/+50 preservam relação apenas com deduções proporcionais estáveis, sem novos degraus.

## Execução numérica FD35: preços sob stress

BRL mensal, arredondamento em duas etapas explicitado acima; são preços derivados para stress.

| Produto | Base atual | F35 atual | F35 preço +10% | F35 +25% | F35 +50% |
|---|---:|---:|---:|---:|---:|
| P2 | 89,90 | 58,44 | 64,28 | 73,05 | 87,65 |
| P3 | 119,90 | 77,94 | 85,73 | 97,42 | 116,90 |
| A | 39,90 | 25,94 | 28,53 | 32,42 | 38,90 |
| T | 49,90 | 32,44 | 35,68 | 40,55 | 48,65 |
| V | 19,90 | 12,94 | 14,23 | 16,17 | 19,40 |
| B1 | 129,80 | 84,37 | 92,81 | 105,46 | 126,56 |
| B2 | 159,80 | 103,87 | 114,26 | 129,84 | 155,81 |
| B3 | 139,80 | 90,87 | 99,96 | 113,59 | 136,31 |
| B4 | 169,80 | 110,37 | 121,41 | 137,96 | 165,56 |
| B5 | 109,80 | 71,37 | 78,51 | 89,21 | 107,06 |
| B6 | 139,80 | 90,87 | 99,96 | 113,59 | 136,31 |
| B7 | 149,70 | 97,31 | 107,04 | 121,63 | 145,96 |
| B8 | 179,70 | 116,81 | 128,49 | 146,01 | 175,21 |
| B9 | 159,70 | 103,81 | 114,19 | 129,76 | 155,71 |
| B10 | 189,70 | 123,31 | 135,64 | 154,13 | 184,96 |
| B11 | 229,60 | 149,24 | 164,16 | 186,55 | 223,86 |

Exemplo auditável: PRO 2D +25% → P'=112,38 e F35'=73,05. Gate50 antes de deduções suporta C'≤36,525; com custo +50%, custo ORIGINAL deve ser ≤24,35. O preço cresce mas o limite original fica abaixo de 29,22 do baseline FD35/gate50. Custos não foram inventados.

Com deduções, teto original bruto = [N'−mF']/(1+h); líquido = N'(1−m)/(1+h). Ajustar taxa/fixo/terceiros separadamente quando evoluírem; não inflar D e C de novo pelo mesmo shock. Stress uniforme de C é agregado analítico, não substitui cenário específico de uso/support HIGH ou degrau de infraestrutura.

## Proteção de longa duração

Percentual sobre tabela vigente adapta receita quando a tabela evolui; não protege margem automaticamente, demanda, retenção ou poder de compra. Reajustes não são garantidos nem autorizados aqui. Preservar benefício homologado e regras de revisão/termos; não usar stress como permissão para remover proteção. Resultado financeiro: INSUFFICIENT_DATA.

## AnnualAtMonthlyRate

Sem política anual homologada: AnnualAtMonthlyRate=MonthlyPrice×12. Não constitui contrato anual, compromisso de preço ou desconto de recorrência.

| Produto | Público ×12 | FD20 ×12 | FD25 ×12 | FD30 ×12 | FD35 ×12 |
|---|---:|---:|---:|---:|---:|
| P2 | 1078,80 | 863,04 | 809,16 | 755,16 | 701,28 |
| P3 | 1438,80 | 1151,04 | 1079,16 | 1007,16 | 935,28 |
| A | 478,80 | 383,04 | 359,16 | 335,16 | 311,28 |
| T | 598,80 | 479,04 | 449,16 | 419,16 | 389,28 |
| V | 238,80 | 191,04 | 179,16 | 167,16 | 155,28 |
| B1 | 1557,60 | 1246,08 | 1168,20 | 1090,32 | 1012,44 |
| B2 | 1917,60 | 1534,08 | 1438,20 | 1342,32 | 1246,44 |
| B3 | 1677,60 | 1342,08 | 1258,20 | 1174,32 | 1090,44 |
| B4 | 2037,60 | 1630,08 | 1528,20 | 1426,32 | 1324,44 |
| B5 | 1317,60 | 1054,08 | 988,20 | 922,32 | 856,44 |
| B6 | 1677,60 | 1342,08 | 1258,20 | 1174,32 | 1090,44 |
| B7 | 1796,40 | 1437,12 | 1347,36 | 1257,48 | 1167,72 |
| B8 | 2156,40 | 1725,12 | 1617,36 | 1509,48 | 1401,72 |
| B9 | 1916,40 | 1533,12 | 1437,36 | 1341,48 | 1245,72 |
| B10 | 2276,40 | 1821,12 | 1707,36 | 1593,48 | 1479,72 |
| B11 | 2755,20 | 2204,16 | 2066,40 | 1928,64 | 1790,88 |

Hipótese futura de desconto anual a permanece UNKNOWN: PublicAnnualCandidate=12P(1−a). Comparar oferta anual elegível com condição Founder anual que venha a ser formalmente definida. Não usar automaticamente 12P(1−a)(1−d); isso acumula descontos. Tributação, reembolso, reconhecimento da receita e cobranças precisam bases próprias; equivalência mensal não resolve caixa ou risco anual.

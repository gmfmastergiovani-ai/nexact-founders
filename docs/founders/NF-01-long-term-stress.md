# NF-01B — Long-Term Stress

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

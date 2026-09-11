# NF-01D — FD35 Validation

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

| Product | Modeling Price | FD35 | Expected | Conservative | Stress | Direction |
|---|---:|---:|---|---|---|---|
| P2 — PRO 2D | 89,90 | 58,44 | TARGET 92,4784% | TARGET 73,7219% | CONDITIONAL 42,0320% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| P3 — PRO 3D | 119,90 | 77,94 | TARGET 92,9503% | TARGET 75,8217% | CONDITIONAL 45,1543% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| A — Architecture | 39,90 | 25,94 | TARGET 87,2910% | PASS 56,8565% | FAIL 3,3234% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| T — Topography | 49,90 | 32,44 | TARGET 88,1438% | TARGET 60,7668% | FAIL 12,5876% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| V — Vectorizer | 34,90 | 22,69 | TARGET 85,4707% | PASS 51,3773% | FAIL -9,4070% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B1 — P2+A | 129,80 | 84,37 | TARGET 90,8827% | TARGET 68,8006% | FAIL 31,4335% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B2 — P3+A | 159,80 | 103,87 | TARGET 91,5363% | TARGET 71,3024% | FAIL 35,7812% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B3 — P2+T | 139,80 | 90,87 | TARGET 90,9302% | TARGET 69,3202% | FAIL 32,6160% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B4 — P3+T | 169,80 | 110,37 | TARGET 91,5370% | TARGET 71,5816% | FAIL 36,4933% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B5 — P2+V | 124,80 | 81,12 | TARGET 90,5174% | TARGET 67,7789% | FAIL 29,1642% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B6 — P3+V | 154,80 | 100,62 | TARGET 91,2630% | TARGET 70,5611% | FAIL 34,0996% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B7 — P2+A+V | 164,70 | 107,06 | TARGET 89,7357% | TARGET 65,3562% | FAIL 23,9990% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B8 — P3+A+V | 194,70 | 126,56 | TARGET 90,4489% | TARGET 67,9405% | FAIL 28,7165% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B9 — P2+T+V | 174,70 | 113,56 | TARGET 89,8393% | TARGET 65,9696% | FAIL 25,3729% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B10 — P3+T+V | 204,70 | 133,06 | TARGET 90,5025% | TARGET 68,3369% | FAIL 29,6544% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B11 — P3+A+T+V | 244,60 | 158,99 | TARGET 89,9779% | TARGET 66,6154% | FAIL 26,1057% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**FD35_SCENARIO_MODEL_READY_FOR_HUMAN_REVIEW**. Gates abaixo são resultados de **ILLUSTRATIVE PLANNING ASSUMPTION**, não aprovação comercial. [Custos completos](NF-01D-cost-scenarios.md), [Reverse Test](NF-01D-reverse-cost-test.md), [Dashboard](NF-01D-decision-dashboard.md).

## Decision Table — custo aditivo

| Product | Expected | Conservative | Stress | Interpretação |
|---|---|---|---|---|
| P2 — PRO 2D | TARGET (92,48%) | TARGET (73,72%) | CONDITIONAL (42,03%) | FD35_STRONG_CANDIDATE |
| P3 — PRO 3D | TARGET (92,95%) | TARGET (75,82%) | CONDITIONAL (45,15%) | FD35_STRONG_CANDIDATE |
| A — Architecture | TARGET (87,29%) | PASS (56,86%) | FAIL (3,32%) | FD35_STRONG_CANDIDATE |
| T — Topography | TARGET (88,14%) | TARGET (60,77%) | FAIL (12,59%) | FD35_STRONG_CANDIDATE |
| V — Vectorizer | TARGET (74,52%) | FAIL (17,64%) | FAIL (-90,19%) | FD35_FRAGILE |
| B1 — P2+A | TARGET (90,88%) | TARGET (68,80%) | FAIL (31,43%) | FD35_STRONG_CANDIDATE |
| B2 — P3+A | TARGET (91,54%) | TARGET (71,30%) | FAIL (35,78%) | FD35_STRONG_CANDIDATE |
| B3 — P2+T | TARGET (90,93%) | TARGET (69,32%) | FAIL (32,62%) | FD35_STRONG_CANDIDATE |
| B4 — P3+T | TARGET (91,54%) | TARGET (71,58%) | FAIL (36,49%) | FD35_STRONG_CANDIDATE |
| B5 — P2+V | TARGET (89,22%) | TARGET (64,15%) | FAIL (21,09%) | FD35_STRONG_CANDIDATE |
| B6 — P3+V | TARGET (90,33%) | TARGET (68,02%) | FAIL (28,32%) | FD35_STRONG_CANDIDATE |
| B7 — P2+A+V | TARGET (88,71%) | TARGET (62,46%) | FAIL (17,58%) | FD35_STRONG_CANDIDATE |
| B8 — P3+A+V | TARGET (89,65%) | TARGET (65,74%) | FAIL (23,78%) | FD35_STRONG_CANDIDATE |
| B9 — P2+T+V | TARGET (88,89%) | TARGET (63,31%) | FAIL (19,50%) | FD35_STRONG_CANDIDATE |
| B10 — P3+T+V | TARGET (89,75%) | TARGET (66,29%) | FAIL (25,06%) | FD35_STRONG_CANDIDATE |
| B11 — P3+A+T+V | TARGET (89,32%) | TARGET (64,81%) | FAIL (22,08%) | FD35_STRONG_CANDIDATE |

Precedência analítica: Strong Candidate quando S1=TARGET e S2≥PASS; senão Viable Candidate quando S1≥PASS e S2≥CONDITIONAL; Fragile quando S1≥PASS e S2=FAIL; Not Supported quando S1<PASS. **REAL_COST_VALIDATION_REQUIRED** acompanha todas as linhas porque hipóteses ainda não foram medidas. Não substituir a classificação condicional do modelo por alegação de custo real.

S3 não integra a definição humana de Strong, mas é risco material: PRO2D/PRO3D ficam CONDITIONAL; Architecture/Topography/Vectorizer e todos os bundles aditivos FAIL. Logo Strong não significa resiliência a todos os cenários. Shared view muda bundles S3 para PASS/TARGET somente sob hipótese de compartilhamento; validar cost_id e suporte antes de usar.

## Universal × Matrix

**MATRIX RECOMMENDED para revisão**, não arquitetura homologada. Quatro dos cinco produtos individuais são fortes em S1/S2; Vectorizer é frágil. Universal35 não é forte em todos, e S3 revela erosão ampla. Priorizar FD35 nos escopos que suportem custo real; tratar baixo ticket e bundles especificamente. Reduzir desconto sozinho pode não resolver: consultar os quatro FDs na matriz, sem presumir FD20 sustentável.

## Assentos

Primary integral; adicional sem FD automático. Hipótese de cobrança agrupada e custos por assento aditivos:
R(k)=F+kP; N(k)=R(k)(1−t−q)−f;
C(k)=(1+k)(I+S)+eR(k), k inteiro ≥0.
M(k)=[N(k)−C(k)]/N(k). Se cobranças separadas, substituir f por (1+k)f. Não presumir compartilhamento de infra/suporte real nem criar desconto adicional.

| Produto | Cenário | M 1 primary | M primary +1 adicional preço padrão | Gate +1 |
|---|---|---:|---:|---|
| P2 | S1 | 92,48% | 94,07% | TARGET |
| P2 | S2 | 73,72% | 78,17% | TARGET |
| P2 | S3 | 42,03% | 52,20% | PASS |
| P3 | S1 | 92,95% | 94,45% | TARGET |
| P3 | S2 | 75,82% | 79,79% | TARGET |
| P3 | S3 | 45,15% | 54,48% | PASS |
| A | S1 | 87,29% | 89,99% | TARGET |
| A | S2 | 56,86% | 65,22% | TARGET |
| A | S3 | 3,32% | 23,38% | FAIL |
| T | S1 | 88,14% | 90,66% | TARGET |
| T | S2 | 60,77% | 68,17% | TARGET |
| T | S3 | 12,59% | 30,04% | FAIL |
| V | S1 | 74,52% | 79,92% | TARGET |
| V | S2 | 17,64% | 35,65% | FAIL |
| V | S3 | -90,19% | -43,34% | FAIL |

k múltiplo permanece paramétrico; volume ilimitado não autorizado. Organization exige regra separada.

## Best Eligible Price

Usar actual eligible selling price como variável do cálculo, não como alegação de preço real coletado. Vencedor elegível F_sale=min(condições finais elegíveis); N_sale=F_sale(1−t−q)−f; C_sale=I+S+eF_sale. Não reaplicar FD.

Exemplo ilustrativo com PRO2D/S2: Founder FD35=58,44; promoção elegível hipotética=55,00; D=8,75; N=46,25; C=12,75; Contribution=33,50; M=72,43% TARGET. Promoção não cria autorização para oferta; ao terminar, proteção Founder permanece. Usar gate do preço vencedor, sem selecionar condição inelegível.

## Limites

LEGAL GATE — PENDING FINAL VALIDATION; PRO3D COMMERCIAL READINESS GATE — PENDING. Nunca MARGIN GATE FINAL CLEARED com cenários. Sem regime/gateway/anual/standalone/percentual adicional/lançamento definido.

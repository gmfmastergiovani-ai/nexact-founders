# NF-01 — Real Cost Validation Pack

**REAL DATA REQUIRED**. Estrutura documental de coleta/recálculo; não software ou automação. Preencher antes de oferta de cada produto/escopo expressamente elegível. Os preços abaixo ainda são inputs humanos de modelagem; confirmar tabela, unidade e elegibilidade da oferta proposta no momento da revisão.

## Identificação da ficha

Produto/plano/versão, plataforma, escopo de uso, assentos, moeda, período, tabela de referência, preço elegível vencedor, dependências, transação/cobrança agrupada, volume/nível de uso, responsável pelo preenchimento e revisor: a preencher. Evidências versionadas, data de coleta e validade obrigatórias; fonte UNKNOWN não é comprovação.

Confiança: HIGH/MEDIUM/LOW conforme qualidade/representatividade da evidência, com justificativa; ausência de evidência=UNKNOWN. Não usar confiança alta como substituto de fonte. Valor zero exige evidência do escopo; cenários S1/S2/S3 continuam ILLUSTRATIVE, não copiar como custo real.

## Fichas mínimas por produto

Tax e percentage fee devem informar base de incidência; taxas fixas, periodicidade/evento e agrupamento. Custos por usuário devem separar compartilhado/fixo de incremental e evitar repetição entre módulos. Unidade final e período precisam corresponder à receita.

### PRO 2D

Referência mensal modelada: P=89,90; FD35=58,44. **REAL COST VALIDATION STATUS: NOT YET ASSIGNED — DATA REQUIRED**.

| Input | Value | Source | Period | Unit | Confidence |
|---|---|---|---|---|---|
| EffectiveTaxRate | UNKNOWN | REQUIRED | REQUIRED | % e base fiscal comprovada | UNKNOWN |
| PaymentPercentageFee | UNKNOWN | REQUIRED | REQUIRED | % e base de cobrança comprovada | UNKNOWN |
| PaymentFixedFee | UNKNOWN | REQUIRED | REQUIRED | BRL/transação ou evento | UNKNOWN |
| InfrastructurePerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e driver | UNKNOWN |
| ExternalServicesPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e uso | UNKNOWN |
| SupportCostPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período | UNKNOWN |

### PRO 3D

Referência mensal modelada: P=119,90; FD35=77,94. **REAL COST VALIDATION STATUS: NOT YET ASSIGNED — DATA REQUIRED**.

| Input | Value | Source | Period | Unit | Confidence |
|---|---|---|---|---|---|
| EffectiveTaxRate | UNKNOWN | REQUIRED | REQUIRED | % e base fiscal comprovada | UNKNOWN |
| PaymentPercentageFee | UNKNOWN | REQUIRED | REQUIRED | % e base de cobrança comprovada | UNKNOWN |
| PaymentFixedFee | UNKNOWN | REQUIRED | REQUIRED | BRL/transação ou evento | UNKNOWN |
| InfrastructurePerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e driver | UNKNOWN |
| ExternalServicesPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e uso | UNKNOWN |
| SupportCostPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período | UNKNOWN |

### Architecture

Referência mensal modelada: P=39,90; FD35=25,94. **REAL COST VALIDATION STATUS: NOT YET ASSIGNED — DATA REQUIRED**.

| Input | Value | Source | Period | Unit | Confidence |
|---|---|---|---|---|---|
| EffectiveTaxRate | UNKNOWN | REQUIRED | REQUIRED | % e base fiscal comprovada | UNKNOWN |
| PaymentPercentageFee | UNKNOWN | REQUIRED | REQUIRED | % e base de cobrança comprovada | UNKNOWN |
| PaymentFixedFee | UNKNOWN | REQUIRED | REQUIRED | BRL/transação ou evento | UNKNOWN |
| InfrastructurePerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e driver | UNKNOWN |
| ExternalServicesPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e uso | UNKNOWN |
| SupportCostPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período | UNKNOWN |

### Topography

Referência mensal modelada: P=49,90; FD35=32,44. **REAL COST VALIDATION STATUS: NOT YET ASSIGNED — DATA REQUIRED**.

| Input | Value | Source | Period | Unit | Confidence |
|---|---|---|---|---|---|
| EffectiveTaxRate | UNKNOWN | REQUIRED | REQUIRED | % e base fiscal comprovada | UNKNOWN |
| PaymentPercentageFee | UNKNOWN | REQUIRED | REQUIRED | % e base de cobrança comprovada | UNKNOWN |
| PaymentFixedFee | UNKNOWN | REQUIRED | REQUIRED | BRL/transação ou evento | UNKNOWN |
| InfrastructurePerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e driver | UNKNOWN |
| ExternalServicesPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e uso | UNKNOWN |
| SupportCostPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período | UNKNOWN |

### Vectorizer

Referência mensal modelada: P=34,90; FD35=22,69. **REAL COST VALIDATION STATUS: NOT YET ASSIGNED — DATA REQUIRED**.

| Input | Value | Source | Period | Unit | Confidence |
|---|---|---|---|---|---|
| EffectiveTaxRate | UNKNOWN | REQUIRED | REQUIRED | % e base fiscal comprovada | UNKNOWN |
| PaymentPercentageFee | UNKNOWN | REQUIRED | REQUIRED | % e base de cobrança comprovada | UNKNOWN |
| PaymentFixedFee | UNKNOWN | REQUIRED | REQUIRED | BRL/transação ou evento | UNKNOWN |
| InfrastructurePerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e driver | UNKNOWN |
| ExternalServicesPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período e uso | UNKNOWN |
| SupportCostPerUser | UNKNOWN | REQUIRED | REQUIRED | BRL/usuário/período | UNKNOWN |


Vectorizer deve ser recalculado prioritariamente quando dados chegarem. Usar controle de compartilhamento/driver nos bundles; uma transação não gera f por componente e novamente no total. Se escopo precisar tarifas de estorno/chargeback/liquidação, não omitir por não haver linha inicial: incluir itens identificados sem dupla contagem. Não estimar zero para dados faltantes.

Free: P=0; FD35 sem significado econômico, margem percentual NOT_APPLICABLE. Avaliar orçamento/custo de servir separadamente. Não preencher TARGET/PASS por divisão por zero.

## Recálculo documental reproduzível

1. Confirmar escopo/eligibilidade, tabela e unidades. FounderPrice=ROUND_HALF_UP(StandardPrice×0,65,2).
2. Aplicar Best Eligible Price: usar preço final legitimamente elegível vencedor como receita F; sem stacking.
3. RevenueDeductions=Taxes+PercentagePaymentFee+FixedPaymentFee+outros itens documentados. Funções reais/bases prevalecem sobre aproximação linear.
4. NetRevenue=F−RevenueDeductions.
5. IncrementalCosts=InfrastructurePerUser+ExternalServicesPerUser+SupportCostPerUser+outros custos incrementais demonstrados, excluídos itens já deduzidos.
6. Contribution=NetRevenue−IncrementalCosts; ContributionMargin=Contribution/NetRevenue somente N>0.
7. Classificar pela margem exata e registrar escopo, evidências, limites, stress e decisão. Sem arredondar para atravessar faixa. Fully Loaded complementar, sem rateio arbitrário.
8. Validar sensibilidade de uso/custo e vigência das fontes antes de ativação; se houver deterioração após validação, rever estado, sem desconto alterado automaticamente.

Sem dados críticos: cálculo real incompleto, DATA REQUIRED. N≤0: margem NOT_APPLICABLE; contribuição negativa implica FAIL, sem aprovação por fórmula inválida. Não transformar resultado simulado em real.

| Output por ficha | Valor inicial |
|---|---|
| Founder Price | Referência-modelo acima; confirmar para oferta |
| Eligible Selling Price | REQUIRED |
| Net Revenue | NOT CALCULATED — REAL DATA REQUIRED |
| Incremental Costs | NOT CALCULATED — REAL DATA REQUIRED |
| Contribution | NOT CALCULATED — REAL DATA REQUIRED |
| Contribution Margin | NOT CALCULATED — REAL DATA REQUIRED |
| Numerical Gate | NOT YET ASSIGNED |
| REAL COST VALIDATION STATUS | NOT YET ASSIGNED |
| Evidence references / reviewer / review date / expiry or next review | REQUIRED |
| Exception decision reference / justification / constraints | REQUIRED quando aplicável |

## Estados antes de ativação

| Resultado numérico real | Registro final de validação | Ação |
|---|---|---|
| ≥60% | TARGET | Avança financeiramente; demais gates pendentes precisam fechar |
| ≥50% e <60% | PASS | Avança financeiramente; demais gates precisam fechar |
| ≥40% e <50%, sem decisão específica | Ainda não liberado; Numerical Gate=CONDITIONAL | Aguardar justificativa e decisão humana |
| ≥40% e <50%, com decisão humana específica documentada | CONDITIONAL_APPROVED | Somente escopo/limites aprovados e demais gates |
| <40% | FAIL | Não oferecer FD35 naquele escopo sem nova decisão |

Não usar CONDITIONAL_APPROVED como sinônimo de dados insuficientes ou direção comercial condicional. Eventual decisão excepcional em FAIL não reclassifica falsamente margem como PASS; registrar separadamente e não ativar automaticamente. Antes de ativação, cada oferta deve ter um estado final documentado e satisfazer as condições correspondentes, além de Legal Gate, prontidão e autorização.

## Vectorizer e exceções

**VECTORIZER FD35 MARGIN WATCH**: referência histórica S2 ilustrativa51,38%, folga0,25875/user/month; não preencher tabela real com esses números. CONDITIONAL: primeiro rever custos, suporte, cobrança, anual, bundle, infraestrutura e escopo. FAIL pode exigir PRODUCT-SPECIFIC EXCEPTION humana; Universal FD35 geral permanece candidato. [Consolidado](NF-01-commercial-model-consolidated.md).

# NF-01 — Founder Benefits & Commercial Model

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Status: **MODEL_COMPLETE_DATA_REQUIRED**. Data: **2026-09-10**. Recomendação comercial não homologada.

## Atualização vigente NF-01A

**HUMAN-PROVIDED PRICING MODELING INPUT**, 2026-09-10: Free 0,00; PRO 2D 89,90; PRO 3D 119,90; Architecture +39,90; Topography +49,90; Vectorizer +19,90, em BRL/mês. Não são tabela aprovada ou oferta. [Inputs e arquitetura](NF-01-pricing-modeling-inputs.md), [preços calculados](NF-01-pricing-scenarios.md), [bundles](NF-01-bundle-analysis.md), [mercado](NF-01-competitive-positioning.md), [funcionalidades](NF-01-feature-price-matrix.md).

Free → PRO 2D → PRO 3D com add-ons é arquitetura candidata adotada para modelagem. Matrix continua mecanismo provisório de avaliação de desconto por escopo; arquitetura de níveis e arquitetura de descontos são decisões diferentes. **PRO 3D COMMERCIAL READINESS GATE — PENDING**. Custos/margem mínima não resolvidos.

## Baseline e autoridade

Commit 62fb438225f44b45bee77288cb00c4f5b75cb09c; tag nf-00-homologated. Leitura integral da [especificação](NF-00-consolidated-specification.md), [registro de 21 decisões](NF-00-decision-register.md) e [entry brief](NF-01-entry-brief.md) realizada antes da modelagem. Branch codex/nf-01-commercial-model. NF-00 preservado; nenhum NF-00 DECISION CONFLICT identificado.

HUMAN DECISION: membership gratuito; Founder PF; percentual sobre tabela vigente elegível; proteção de longa duração da condição percentual, sem preço nominal congelado; catálogo controlado, sem produtos futuros automáticos; NON-CUMULATIVE por padrão. Maior benefício razoavelmente sustentável é o objetivo, não menor desconto possível.

## Classes de evidência

| Classe | Uso neste estudo |
|---|---|
| FACT | Conteúdo verificável de fonte identificada, com limites de data/escopo; evidência técnica não prova prontidão comercial |
| HUMAN DECISION | Direção expressamente homologada no NF-00, não alterada aqui |
| INPUT | FD20/FD25/FD30/FD35, dimensões e preços-modelo humanos NF-01A; nenhum é oferta aprovada |
| ASSUMPTION | Hipótese explicitada com domínio de validade; somente ILLUSTRATIVE ASSUMPTION em testes sintéticos |
| UNKNOWN | Dado não comprovado: UNKNOWN / DATA REQUIRED, nunca zero implícito |

As [fontes e lacunas](NF-01-open-data-requirements.md) distinguem documentação local de aprovação de preços/custos. Não foram encontrados dados suficientes para calcular economia real de nenhum produto/plano candidato. Não se assume receita, CAC, conversão, churn, assentos de equipe ou custo zero por processamento local.

## Unidade econômica e contrato de cálculo

Uma linha representa **produto + plano/versão + plataforma + moeda + jurisdição + período de cobrança + unidade/escopo + cenário de desconto/uso/suporte/custos**. Comparações exigem bases iguais. Não misturar assinatura mensal com anual, licença perpétua com recorrente ou preço por assento com pacote.

P = preço de referência da unidade comercial definida; neste NF-01A, usar o Modeling Price humano, sem chamá-lo de tabela vigente aprovada; d = desconto como fração. P deve ser positivo para margem percentual. Custos e receitas referem-se ao mesmo período/unidade, com tratamento de impostos documentado pelo responsável financeiro. O modelo adota FounderPrice como valor bruto de referência para a razão solicitada; não muda automaticamente denominador para receita líquida. Quando tributos forem cobrados por fora, conciliar preço, recebimento e pass-through separadamente antes de aplicar o modelo.

### Fórmulas canônicas

```text
FounderPrice = StandardPrice × (1 − FounderDiscount)
DiscountGranted = StandardPrice − FounderPrice
GrossRevenuePerUnit = FounderPrice
NetRevenue = FounderPrice − Taxes − PaymentFees − OtherVariableRevenueCosts
IncrementalProductCost = IncrementalInfrastructureCost + OtherIncrementalProductCost
IncrementalCost = IncrementalProductCost + IncrementalSupportCost + OtherIncrementalCosts
Contribution = NetRevenue − IncrementalCost
ContributionMargin = Contribution / FounderPrice
SupportImpactAbsolute = IncrementalSupportCost
SupportImpactMargin = IncrementalSupportCost / FounderPrice
InfrastructureImpactAbsolute = IncrementalInfrastructureCost
InfrastructureImpactMargin = IncrementalInfrastructureCost / FounderPrice
```

Contribution é a margem absoluta de contribuição, não lucro líquido. Custos fixos/investimentos precisam de análise separada. Referência conceitual da distinção entre contribuição e cobertura dos custos fixos: [OpenStax — Contribution Margin](https://openstax.org/books/principles-managerial-accounting/pages/3-1-explain-contribution-margin-and-calculate-contribution-margin-per-unit-contribution-margin-ratio-and-total-contribution-margin). Nenhum dado de exemplo da fonte foi usado como dado NEXACT.

Para conjunto de vendas i, GrossRevenue = Σ FounderPrice_i; TotalDiscount = Σ DiscountGranted_i; TotalNetRevenue = Σ NetRevenue_i; TotalContribution = Σ Contribution_i; margem agregada = TotalContribution / GrossRevenue. **Nunca tirar média simples de margens percentuais.** Só usar Q × valor unitário quando custos/preços forem realmente lineares e Q conhecido. Capacidade de 100 Founders não informa Q, adesão, clientes pagantes ou assentos.

OperationalContribution = TotalContribution − IncrementalProgramFixedCosts, no mesmo horizonte, sem descontar novamente valores já atribuídos às linhas. Inclui custos incrementais compartilhados de operar Founders (reconhecimento, feedback, suporte não alocado), com política de alocação explícita. Não representa lucro contábil total; despesas fixas corporativas, investimentos e custo de oportunidade ainda precisam ser conciliados.

### Regras contra dupla contagem e falsa precisão

- Cada item de custo recebe cost_id, base, período, fonte e um único bucket. Infraestrutura está dentro de IncrementalProductCost; Support separado somente se não incluído nesse custo.
- Desconto já reduz FounderPrice: não subtraí-lo novamente da contribuição.
- Tributos/taxas/custos variáveis de receita entram antes de NetRevenue; não repeti-los em OtherIncrementalCosts.
- Reembolsos/cancelamentos e taxas não devolvidas devem ter convenção explícita: conciliar receita revertida e custos irrecuperáveis uma vez. Não presumir estorno integral de impostos/taxas.
- Custos de terceiros rateados em produto não entram de novo como infraestrutura compartilhada. Custos fixos não são zero por falta de medição.
- NF-01A: preços modelados em BRL usam ROUND_HALF_UP a duas casas; em bundles, somar bruto e arredondar uma vez após desconto. Não somar componentes já arredondados. Política definitiva de faturamento ainda depende de homologação.
- Qualquer campo crítico UNKNOWN propaga UNKNOWN ao resultado dependente. Zero e não aplicável exigem evidência; divisão por zero retorna NOT_APPLICABLE e impede PASS.
- Não aplicar d novamente a preços promocionais/bundles já líquidos; comparar ofertas elegíveis separadas.

## Cenários obrigatórios — análise exata sem preço inventado

| Scenario | INPUT d | FounderPrice | Desconto concedido | Receita líquida | Contribuição |
|---|---:|---|---|---|---|
| FD20 | 20% | 0,80P | 0,20P | 0,80P − T20 − F20 − V20 | Receita líquida − K20 |
| FD25 | 25% | 0,75P | 0,25P | 0,75P − T25 − F25 − V25 | Receita líquida − K25 |
| FD30 | 30% | 0,70P | 0,30P | 0,70P − T30 − F30 − V30 | Receita líquida − K30 |
| FD35 | 35% | 0,65P | 0,35P | 0,65P − T35 − F35 − V35 | Receita líquida − K35 |

T = Taxes; F = PaymentFees; V = OtherVariableRevenueCosts; K = IncrementalCost, todos específicos à linha/cenário. Os coeficientes de P são identidades matemáticas, não preço NEXACT. Suporte e infraestrutura entram explicitamente em K e em seus indicadores separados. NF-01A resolve preço/desconto de modelagem das linhas informadas; NetRevenue, Contribution e custos/impactos permanecem **UNKNOWN / DATA REQUIRED**. Não usar coeficientes não arredondados no lugar dos valores monetários finais.

FD35 concede 15 pontos percentuais a mais que FD20; mantendo P, reduz o preço teórico antes do arredondamento em 18,75% relativamente a FD20. A razão monetária final deve usar os centavos calculados no NF-01A. Isso mede desconto/preço, não aumento de conversão ou lucro. Perdas de contribuição dependem também dos custos proporcionais e de uso.

## Arquiteturas comparadas — recomendação para homologação humana

| Modelo | Vantagens | Riscos / condições |
|---|---|---|
| A — Universal Founder Discount, só no catálogo elegível | Mensagem e implementação simples; identidade econômica forte | Limitado pelo produto/plano/escopo menos sustentável; não significa todo o ecossistema |
| B — Founder Discount Matrix | Permite maior benefício em escopos que suportem; isola custos/licenças diferentes | Mais manutenção, clareza/versionamento por linha e governança; sem dados não selecionar percentuais |
| C — Limited Discount Bands | Poucas faixas podem equilibrar simplicidade e custo | Agrupar exige evidência; nenhum percentual atribuído automaticamente a Band 1/2/3 |

**Recommended Founder Discount Architecture: Matrix (Model B), provisória para análise e revisão humana.** Fundamentação: fontes mostram fronteiras técnicas/comerciais distintas e ausência de catálogo/preço comum; a matriz evita impor margem comum sem prova. **Confidence da arquitetura: LOW.** Não é demonstração de superioridade econômica. Se todas as linhas passarem sob mesmo percentual material e stress relevante, simplificar para A; se aparecerem grupos sustentáveis estáveis, avaliar C. Não inventar faixas para justificar complexidade.

**Recommended Discount: não determinado. Confidence financeira: INSUFFICIENT_DATA. Margin Gate: INSUFFICIENT_DATA.** Propor o maior desconto sustentável entre cenários testados por linha somente depois de thresholds, dados e stress. Se FD35 passar, mantê-lo candidato; se FD35 falhar e FD30 passar, documentar causas; se todos passarem, comparar robustez de longo prazo e custos do programa; se nenhum passar, revisar custos/escopo ou excluir candidato, sem ofertar desconto inviável.

## Percepção de valor — análise qualitativa, não evidência de demanda

| Cenário | Hipótese de percepção | Limite financeiro |
|---|---|---|
| 20% | Pode ser relevante, mas comparação com promoções pode reduzir diferenciação | Não é padrão nem escolha automática de menor custo |
| 25% | Ganho nominal intermediário; compreensão simples como quarto do preço | Atratividade/elasticidade UNKNOWN |
| 30% | Maior economia visível e recompensa potencial | Não comprova margem ou exclusividade |
| 35% | Maior redução entre inputs; candidato forte se sustentável | Não rejeitar só por agressividade; stress e custo total obrigatórios |

As percepções são hipóteses qualitativas, não survey, benchmark ou conversão medida. Exclusividade deriva das posições históricas e do programa, não de prometer preço sempre inferior a qualquer oferta do mercado. Maior percentual não garante maior valor absoluto se base/escopo diferirem.

## Condições e parada

Dados por linha, mínimo de margem humano, política de stress, prontidão comercial, limites pessoais/organizacionais e custos fixos precisam ser fechados. Best Eligible Price é proposta, não alteração automática de OD-21. Legal Gate permanece **PENDING FINAL VALIDATION**; não executar oferta antes dos gates aplicáveis.

Entregas: [Matrix](NF-01-founder-discount-matrix.md), [Margin Gate](NF-01-margin-gate.md), [Sensitivity](NF-01-sensitivity-analysis.md), [Benefit Scope](NF-01-benefit-scope.md), [Data Required](NF-01-open-data-requirements.md), [Execution Report](NF-01-execution-report.md). Nenhuma oferta, catálogo final, preço de produto, código ou lançamento alterado.

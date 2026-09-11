# NF-01 — Sensitivity Analysis & Long-Term Protection

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Status: **MODEL_COMPLETE_DATA_REQUIRED**. Todos os quatro cenários analisados algebricamente; sensibilidade financeira de produtos reais **INSUFFICIENT_DATA**. Não simular valores ausentes.

## Atualização NF-01A

Os preços-modelo humanos substituem qualquer hipótese ilustrativa de preço para produtos. A fixture no fim deste arquivo permanece somente teste aritmético histórico, sem aplicação econômica. Valores em [Pricing Scenarios](NF-01-pricing-scenarios.md) e [Bundles](NF-01-bundle-analysis.md).

Agora Δcusto / FounderPrice pode ser expresso por linha com denominador monetário conhecido: em FD35, cada **R$ 1 adicional hipotético** de custo reduz a margem em aproximadamente 1,71 p.p. no PRO 2D (1/58,44), 1,28 p.p. no PRO 3D (1/77,94), 7,73 p.p. no Vectorizer (1/12,94) e 0,67 p.p. em B11 (1/149,24). O choque de R$1 é **ILLUSTRATIVE ASSUMPTION** de sensibilidade, não custo real medido. O denominador menor torna importante medir suporte por add-on.

Cenários de custo/uso continuam UNKNOWN; não usar preço conhecido como resultado de stress. Para cada configuração nova, mesma grade potencial de 324 combinações, sem declarar execução financeira fictícia. Free tem denominador zero: analisar custo de servir/subsídio separadamente, não margem percentual.

## Dimensões parametrizadas

| Eixo | Níveis obrigatórios | Parâmetro / evidência necessária |
|---|---|---|
| Usage | LOW / TYPICAL / HIGH | uL/uT/uH, unidade de consumo por período, curvas medidas; quantidades UNKNOWN |
| Support | LOW / TYPICAL / HIGH | hL/hT/hH horas/tickets por unidade; tempo por atendimento e custo carregado UNKNOWN |
| Seats | 1 / SMALL TEAM / LARGER TEAM | 1 é cenário pedido, não limite homologado; nSmall/nLarge UNKNOWN, não inventar |
| Cost Evolution | CURRENT / MODERATE INCREASE / HIGH INCREASE | Vetores gCurrent/gModerate/gHigh por bucket, sem percentuais assumidos |
| Discount | FD20 / FD25 / FD30 / FD35 | 20/25/30/35% como INPUT, não oferta |

CURRENT significa valores observados atuais, não custo zero. SMALL TEAM/LARGER TEAM e graus de aumento requerem definição humana/evidência. Não transformar rótulos LOW/HIGH em quantis arbitrários.

## Plano de execução completo

Para cada produto/plano/escopo, cruzar 4 descontos × 3 usos × 3 suportes × 3 tamanhos × 3 evoluções = **324 combinações potenciais**, antes de horizontes e planos adicionais. É contagem matemática, não 324 testes econômicos concluídos. Combinações impossíveis devem ser justificadas e removidas, sem inventar probabilidades nem independência estatística.

Em cada combinação, reavaliar receita/deduções, custo de produto/infraestrutura, suporte, custos adicionais, Contribution, Margin, Headroom e [Gate](NF-01-margin-gate.md). Usar preço da unidade comercial correspondente ao tamanho: não multiplicar por assento um pacote já precificado por organização.

Além do cruzamento, analisar um fator por vez para localizar o determinante; considerar cenários correlacionados (uso alto exige suporte/infra maior). Não somar médias de custos que ocultem cauda de uso. Incluir concentração em um produto caro e volumes menores que o total de posições históricas.

## Relações de sensibilidade já calculáveis

Com FounderPrice fixo F>0, custo adicional ΔK reduz Contribution em ΔK e margem em ΔK/F. Custo máximo adicional antes de violar m é Headroom = Contribution − mF. Sem dados, Headroom UNKNOWN.

No regime linear documentado, M = 1−r−K/[P(1−d)]:

- Aumento de d aumenta desconto e reduz receita; para K>0 reduz M quando demais entradas são fixas.
- Aumento de suporte ΔS reduz margem em ΔS/[P(1−d)].
- Aumento de infraestrutura ΔI reduz margem em ΔI/[P(1−d)].
- Aumento de r em Δr reduz margem em Δr; custos fora dessa base precisam de recálculo.
- Mais assentos não é receita/margem linear sem evidência da licença, suporte compartilhado e custos por equipe.

A mesma elevação absoluta de custo pesa mais em FD35 que em FD20 por reduzir denominador. Isso não é argumento para rejeitar FD35 sem medir a folga real.

## Long-Term Founder Benefit Protection — stress por período

Preservar d homologado para o escopo; variar preço-base e custos, não reduzir silenciosamente o percentual:

```text
P_t = preço-base aprovado/projetado com evidência no período t
F_t = P_t × (1−d)
C_t = F_t − Taxes_t − Fees_t − RevenueCosts_t − ProductCost_t − SupportCost_t − OtherCosts_t
M_t = C_t / F_t
Headroom_t = C_t − m_t × F_t
```

m_t requer política aprovada; não assumir alteração futura conveniente. Agregados de vários períodos exigem horizonte e volumes; não tratar soma nominal como valor presente. Taxa de desconto para eventual VPL, inflação, churn e volumes futuros UNKNOWN, nunca presumidos.

| Stress | Parâmetro | Teste / risco |
|---|---|---|
| Preço-base aumenta | P_t/P_0, regra de reajuste | Proteção percentual continua; preço nominal muda. Não assumir liberdade de elevar preços para compensar qualquer custo |
| Inflação | Índices e exposição por bucket | Não aplicar inflação geral mais reajuste específico ao mesmo custo sem justificativa |
| Infraestrutura | Curvas de uso e tabela/tiers do fornecedor | Custo pode crescer mais que receita; avaliar picos e mínimo contratado |
| Terceiros / câmbio | Moeda, repasse, contratação, volume | Separar exposição de câmbio e preço; não inventar taxa ou fornecedor |
| Suporte | Tempo, incidência, custo carregado e capacidade | Aumento de complexidade pode consumir margem de longo prazo |
| Evolução do produto | Funcionalidades/custos novos e escopo | Upgrade técnico não torna todo módulo futuro automaticamente elegível |
| Upgrade / downgrade | Ofertas e unidades comparáveis | Calcular destino e proporção quando aplicável; não perpetuar desconto sobre SKU inelegível por inferência |
| Arquitetura comercial muda | Assento → consumo/pacote etc. | Reexpressar unidade/custos e submeter transição; preservar valor sem assumir direito universal ou redução retroativa arbitrária |
| Descontinuação | Custos de saída/migração e obrigações | Sem promessa de produto eterno; alternativa/transição exige revisão humana e Legal Gate |

Resultado atual de cada stress: **INSUFFICIENT_DATA**. A proteção percentual não é nominal price lock; sustentabilidade não está demonstrada só porque P pode mudar.

## Critério de escolha entre descontos

Comparar maior d que passe cenários/horizonte homologados, escopo e custo global. Se todos passarem no presente, usar stress futuro e folga, sem baixar benefício por hábito. Se 35 falhar e 30 passar, registrar bucket, valor, threshold e condição responsável. Fórmula de fronteira já demonstrada no Margin Gate; nenhum produto real recebeu essa conclusão.

## Verificação aritmética histórica — substituída como input de preço, mantida apenas como teste

Fixture em **unidades abstratas de teste**, sem moeda/produto: P=100; deduções fixas T=5, Fees=3, RevenueCosts=2; ProductCost=30 (Infrastructure=10 + OtherProduct=20); Support=5; Other=1. Esses números existem somente para testar consistência e ausência de dupla contagem; não são estimativa NEXACT, taxa real ou cenário comercial.

| INPUT | FounderPrice | Discount | NetRevenue | IncrementalCost | Contribution | Margin |
|---|---:|---:|---:|---:|---:|---:|
| FD20 | 80 | 20 | 70 | 36 | 34 | 42,5% |
| FD25 | 75 | 25 | 65 | 36 | 29 | 38,666666…% |
| FD30 | 70 | 30 | 60 | 36 | 24 | 34,285714…% |
| FD35 | 65 | 35 | 55 | 36 | 19 | 29,230769…% |

Teste não escolhe m. Mesmo esses resultados calculáveis permanecem INSUFFICIENT_DATA para gate corporativo se m não existir. Testar também dado nulo, FounderPrice zero, agregação ponderada, aumento de custo e igualdade da fronteira Kmax. A fixture está excluída da matriz de produtos e de toda recomendação financeira.

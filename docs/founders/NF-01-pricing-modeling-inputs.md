# NF-01A — Pricing Modeling Inputs & Modular Commercial Architecture

Status: **HUMAN-PROVIDED PRICING MODELING INPUT**. Data: **2026-09-10**. Fonte: instrução humana NF-01A nesta tarefa. Valores substituem hipóteses ilustrativas de preço para produtos, sem alterar NF-00.

Não são FINAL COMMERCIAL PRICE, PUBLIC OFFER, APPROVED PRICE LIST, LAUNCH PRICE ou CONTRACTUAL COMMITMENT. “Public Modeling Price” significa referência hipotética pública do modelo, não preço publicado. Moeda **BRL**, periodicidade **MONTHLY**. Licença/assentos, impostos inclusos/exclusos e prontidão seguem pendentes.

| Product | Modeling Price BRL/mês | Papel |
|---|---:|---|
| NexactCAD Free | 0,00 | Entry / Free |
| NexactCAD PRO 2D | 89,90 | Professional 2D |
| NexactCAD PRO 3D | 119,90 | Professional 2D + 3D |
| Architecture | +39,90 | Professional Add-on |
| Topography | +49,90 | Professional Add-on |
| Vectorizer | +19,90 | Productivity Add-on |

## Arquitetura candidata — avaliação comercial

**Free → PRO 2D → PRO 3D + add-ons profissionais**, adotada para modelagem, não catálogo técnico/comercial homologado. PRO 3D inclui a camada PRO 2D; não somar 89,90 + 119,90. Diferença nominal modelada: 30,00/mês, sem política de upgrade/proporcionalidade aprovada.

| Critério | Avaliação / recomendação |
|---|---|
| Simplicidade e clareza | Três níveis distinguíveis, desde que cada nível tenha capacidades e direitos explícitos |
| Upsell | Evolução 2D → 3D tem narrativa compreensível; precisa valor funcional demonstrável, não apenas viewport |
| Fragmentação | Add-ons permitem escolher vertical, mas excesso de combinações dificulta compra/suporte |
| Bundle fatigue | Exibir poucos exemplos orientados a workflows; não comercializar automaticamente todos B1–B11 |
| Concorrência | Comparar custo total de base + módulos necessários; concorrente pode incluir recursos no plano |
| Plataforma modular/distribuição | SKU/oferta mapeia capabilities e pacotes compatíveis; núcleo geométrico/documento não recebe preços ou lógica de assinatura |
| Sustentabilidade | Custo/tributos/taxas/suporte/margem UNKNOWN; arquitetura coerente não é margem aprovada |

**Commercial Architecture Assessment: coerente como candidata, com condições; confiança MEDIUM conceitual e INSUFFICIENT_DATA financeira.** Não reabre N3D, NGE, codecs, manifestos, distribuição ou enforcement. Compatibilidade com NEXACT Modular Platform & Distribution é requisito de alinhamento futuro, não certificação de integração. Respeitar fronteiras documentadas de capabilities e módulos; dependências técnicas não equivalem a pré-requisitos comerciais.

**PRO 3D COMMERCIAL READINESS GATE — PENDING.** Exigir maturidade funcional suficiente de modelagem 3D profissional elegível, interoperabilidade, desempenho, suporte e licença, não viewport isolado. A documentação N3D mostra integração parcial e stress ainda não concluído no registro consultado; ver [Feature Matrix](NF-01-feature-price-matrix.md).

## Dependências comerciais candidatas — não definitivas

| Add-on | Candidato para estudo | Não inferir |
|---|---|---|
| Architecture | PRO 2D para workflows 2D; PRO 3D para capacidades espaciais expressamente elegíveis | Que todo uso Architecture exige PRO 3D ou que preço inclui funcionalidades ainda imaturas |
| Topography | Base habilitada às capacidades reais do futuro módulo; testar B3/B4 | Existência comercial atual, COGO/TIN implementado ou obrigação geral de PRO 3D |
| Vectorizer | Add-on de produtividade associado à base compatível; B5/B6 para análise | Que precisa de 3D para conversão 2D ou que só pode existir em PRO |
| Futuros módulos | Inclusão específica, com evidências e oferta | Inclusão automática no programa ou preço herdado |

Compatibilidade com Free continua **OPEN**: não aprovar nem proibir por inferência. Os bundles obrigatórios são combinações para cálculo, não decisão dessas dependências.

## Vectorizer reassessment

A instrução humana rejeita **119,90/mês** como hipótese de preço do Vectorizer e estabelece **19,90/mês como add-on**. Registrar a rejeição sem atribuir falsamente essa hipótese ao commit NF-01: sua matriz anterior continha UNKNOWN, não preço real de Vectorizer. 119,90 permanece input de PRO 3D, nunca de Vectorizer.

Estudar add-on, standalone, bundle e inclusão em plano superior; somente o papel add-on tem valor informado neste marco. Standalone e inclusão em plano superior: **OPEN**, sem preço nem gratuidade presumidos. Uma capability de raster-to-vector em concorrente não cria equivalência integral com CAD completo.

## Arredondamento e evidência

Modelagem: BRL com duas casas, **decimal ROUND_HALF_UP** para valores não negativos (meio centavo arredonda para cima). Cálculo em centavos inteiros, sem preços psicológicos. Fonte e algoritmo reproduzível em [Pricing Scenarios](NF-01-pricing-scenarios.md).

INPUT humano resolve referência de modelagem, moeda, periodicidade, arquitetura candidata e cenários. Custos, taxas, impostos, consumo, assentos, margem e políticas anual/standalone/dependências definitivas permanecem OPEN. Ver [Data Requirements](NF-01-open-data-requirements.md).

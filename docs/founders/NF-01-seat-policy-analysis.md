# NF-01C — Seat Policy Analysis

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**HUMAN COMMERCIAL DIRECTION — APPROVED FOR MODELING**: desconto integral prioritariamente no assento principal. Adicionais: **SEPARATE COMMERCIAL RULE REQUIRED**; não herdam integral automaticamente.

| Modelo adicional | Receita candidata antes de deduções | Consequência |
|---|---|---|
| A — No Founder Discount | F_principal + kP_adicional | Simples; sem desconto herdado; preço comercial definitivo ainda não aprovado |
| B — Reduced Team Discount | F_principal + k×ROUND_HALF_UP(P_adicional(1−d_team),2) | Condição inferior à principal; d_team UNKNOWN, sem percentual homologado |
| C — Organization Offer | F_principal + oferta organizacional para escopo adicional distinto | Precificação própria UNKNOWN; evitar sobreposição/licença duplicada do principal |

Recomendar arquitetura de elegibilidade separada para principal, adicionais e organização: A como referência de comparação; B/C mediante custo e regra própria. Nenhuma escolha final A/B/C ou preço organizacional feita. Quantidade k, módulos, compartilhamento, limites e uso dependem de evidência. Identidade Founder não multiplica 100 posições nem autoriza extensão ilimitada/revenda.

## Histórico NF-01B

A direção principal/adicionais antes candidata foi aprovada para modelagem acima. Extensão integral em todos, abaixo, é alternativa histórica de comparação, não regra vigente.

**PROPOSED FOR HUMAN REVIEW**. Identidade PF histórica e organização associada não mudam. Licença, quantidade máxima e permissões técnicas não são homologadas aqui.

| Escopo | Modelo | Vantagens | Riscos / dados |
|---|---|---|---|
| Personal | 1 Founder, 1 assento principal candidato | Valor claro, custo delimitável | Titular/uso e custo por usuário ainda precisam validação |
| Limited Team | Principal + k adicionais delimitados | Atende escritórios/equipes | k UNKNOWN; consumo, compartilhamento e suporte aumentam |
| Organization | Oferta comercial separada | Permite contrato/volume/serviço específicos | Não herda automaticamente desconto ou identidade Founder |

## Alternativas para assentos adicionais

| Alternativa | Receita mensal antes de deduções | Avaliação |
|---|---|---|
| Integral em todos | F + kF | Benefício elevado; amplia exposição a custo e revenda/uso indevido; exige limites e evidência por assento |
| Parcial | F + k×ROUND_HALF_UP(P(1−d_extra),2) | Flexibilidade; d_extra UNKNOWN, maior complexidade e nova comunicação |
| Regra comercial separada | F + soma(preço adicional aprovado) | Mantém valor principal e impede extensão automática; pode receber regra parcial ou outra oferta após validação |

**Recomendação candidata:** Founder Discount integral no assento principal; adicionais **separate commercial rule**. Confiança conceitual moderada; regra final PENDING, sem homologar preço público obrigatório, desconto parcial ou número de assentos. Não pressupor que NEXACT ID já implementa enforcement.

C_total=C_principal+soma(C_extra)+C_shared_incremental, respeitando degraus e suporte. Contribuição de cada adicional deve ser demonstrada; margem agregada ponderada pela receita não deve esconder prejuízo não autorizado em assentos. Evitar multiplicar f quando uma cobrança cobre a equipe. Não presumir que módulos comprados no principal se estendem a todos.

Para escolher: medir uso/suporte por assento, definir k, usuário principal, vínculo organizacional e elegibilidade de módulos. Organization exige análise separada. As 100 posições não se multiplicam com assentos, nem a licença transfere Founder Number.

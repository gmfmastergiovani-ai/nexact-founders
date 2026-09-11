# NF-01 — Founder Discount Matrix

Status: **MODEL_COMPLETE_DATA_REQUIRED**. Candidatos não são catálogo homologado. **Nenhum COMMERCIAL READY comprovado** no conjunto de evidências consultado. EARLY ACCESS é classificação de evidência Beta/teste, não autorização de convite nem direito de acesso.

## Atualização NF-01A

Os inputs agora distinguem PRO 2D/PRO 3D e add-ons, sem transformar referência mensal em licença/assento homologado. Topography foi explicitamente NOT_PRESENT no inventário N3D consultado; PRO 3D tem readiness comercial PENDING. [Feature Matrix](NF-01-feature-price-matrix.md). Candidatos fora do NF-01A conservam preço UNKNOWN.

## Inventário anterior de candidatos — contexto histórico

Fontes E01–E08 e limitações registradas em [Data Requirements](NF-01-open-data-requirements.md). Classificação conservadora de análise, não auditoria completa de cada produto. Não confundir disponibilidade editorial, capability ou documentação técnica com contrato/preço oficial.

| Product candidate | Classificação | Evidência / limite |
|---|---|---|
| NexactCAD base Desktop | **EARLY ACCESS** | E01/E02: documentação Beta e prontidão comercial incompleta; não comprova distribuição atual nem oferta |
| NexactCAD Architecture | **IN DEVELOPMENT** | E03/E04: capacidades e interoperabilidade implementadas; produto/planos comerciais não aprovados nessa evidência |
| NexactCAD Topography | **INSUFFICIENT EVIDENCE** | Mencionado no NF-00; não localizada evidência específica de prontidão/custo nos documentos consultados |
| NexactCAD Vectorizer | **IN DEVELOPMENT** | E05: pipeline local e fronteiras comerciais documentados; não certifica venda, licença ou custo zero |
| NexactCAD Mobile | **IN DEVELOPMENT** | E02/E08: cliente compartilhado e comunicação de desenvolvimento; prontidão comercial não demonstrada |
| FÁCIL Apps | **EARLY ACCESS** | E06: v1.0 Beta preparada para teste fechado, dados locais; sem oferta comercial comprovada |
| Agenda Fácil | **EARLY ACCESS** | E08: teste fechado; E07 rótulos de catálogo não provam cobrança; relação SKU com FÁCIL Apps a esclarecer |
| Rotina Fácil | **INSUFFICIENT EVIDENCE** | E08 diz disponível, E07 diz planos visuais sem cobrança; não basta para COMMERCIAL READY |
| Checklist Fácil | **INSUFFICIENT EVIDENCE** | E08 diz disponível; sem pacote comercial/custos comprovados nas fontes consultadas |
| Inventário Fácil | **INSUFFICIENT EVIDENCE** | E08 diz Preview; rótulo editorial sozinho não comprova teste operacional |
| Obras Fácil | **IN DEVELOPMENT** | E08: planejado; classificação inclui planejamento, sem afirmar código pronto |
| Financeiro Fácil | **IN DEVELOPMENT** | E08: planejado; sem prontidão ou preços |
| NEXACT FacadeScan | **INSUFFICIENT EVIDENCE** | Contexto NF-00; sem evidência comercial suficiente consultada |
| Beyond Discovery | **INSUFFICIENT EVIDENCE** | Contexto NF-00 e projeto identificado; escopo/custos não comprovados neste estudo |

NexactCAD base, Architecture, Topography e Vectorizer são linhas separadas; mesma marca não implica licença, custo, margem ou desconto iguais. Vectorizer local não recebe custo zero: suporte, distribuição, manutenção e serviços associados exigem dados. Família Fácil é desagregada sem presumir que FÁCIL Apps e apps nominados são SKUs vendáveis distintos; resolver sobreposição antes de somar receitas.

## Matriz vigente de modelagem NF-01A

BRL/mês; P e FounderPrice derivados de HUMAN-PROVIDED PRICING MODELING INPUT, não oferta. U = UNKNOWN / DATA REQUIRED. Unidade de licença/assentos, custos e m permanecem U.

| Product / configuration | Plan / scope | Standard Modeling Price | Founder Discount | Founder Modeling Price | Contribution | Margin | Gate |
|---|---|---:|---:|---:|---|---|---|
| NexactCAD Free | FREE — escopo de licença U | 0,00 | FD20: 20% INPUT | 0,00 | U | NOT_APPLICABLE | **INSUFFICIENT_DATA** |
| NexactCAD Free | FREE — escopo de licença U | 0,00 | FD25: 25% INPUT | 0,00 | U | NOT_APPLICABLE | **INSUFFICIENT_DATA** |
| NexactCAD Free | FREE — escopo de licença U | 0,00 | FD30: 30% INPUT | 0,00 | U | NOT_APPLICABLE | **INSUFFICIENT_DATA** |
| NexactCAD Free | FREE — escopo de licença U | 0,00 | FD35: 35% INPUT | 0,00 | U | NOT_APPLICABLE | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D | P2 — escopo de licença U | 89,90 | FD20: 20% INPUT | 71,92 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D | P2 — escopo de licença U | 89,90 | FD25: 25% INPUT | 67,43 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D | P2 — escopo de licença U | 89,90 | FD30: 30% INPUT | 62,93 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D | P2 — escopo de licença U | 89,90 | FD35: 35% INPUT | 58,44 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D | P3 — escopo de licença U | 119,90 | FD20: 20% INPUT | 95,92 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D | P3 — escopo de licença U | 119,90 | FD25: 25% INPUT | 89,93 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D | P3 — escopo de licença U | 119,90 | FD30: 30% INPUT | 83,93 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D | P3 — escopo de licença U | 119,90 | FD35: 35% INPUT | 77,94 | U | U | **INSUFFICIENT_DATA** |
| Architecture | A — escopo de licença U | 39,90 | FD20: 20% INPUT | 31,92 | U | U | **INSUFFICIENT_DATA** |
| Architecture | A — escopo de licença U | 39,90 | FD25: 25% INPUT | 29,93 | U | U | **INSUFFICIENT_DATA** |
| Architecture | A — escopo de licença U | 39,90 | FD30: 30% INPUT | 27,93 | U | U | **INSUFFICIENT_DATA** |
| Architecture | A — escopo de licença U | 39,90 | FD35: 35% INPUT | 25,94 | U | U | **INSUFFICIENT_DATA** |
| Topography | T — escopo de licença U | 49,90 | FD20: 20% INPUT | 39,92 | U | U | **INSUFFICIENT_DATA** |
| Topography | T — escopo de licença U | 49,90 | FD25: 25% INPUT | 37,43 | U | U | **INSUFFICIENT_DATA** |
| Topography | T — escopo de licença U | 49,90 | FD30: 30% INPUT | 34,93 | U | U | **INSUFFICIENT_DATA** |
| Topography | T — escopo de licença U | 49,90 | FD35: 35% INPUT | 32,44 | U | U | **INSUFFICIENT_DATA** |
| Vectorizer | V — escopo de licença U | 19,90 | FD20: 20% INPUT | 15,92 | U | U | **INSUFFICIENT_DATA** |
| Vectorizer | V — escopo de licença U | 19,90 | FD25: 25% INPUT | 14,93 | U | U | **INSUFFICIENT_DATA** |
| Vectorizer | V — escopo de licença U | 19,90 | FD30: 30% INPUT | 13,93 | U | U | **INSUFFICIENT_DATA** |
| Vectorizer | V — escopo de licença U | 19,90 | FD35: 35% INPUT | 12,94 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture | B1 — escopo de licença U | 129,80 | FD20: 20% INPUT | 103,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture | B1 — escopo de licença U | 129,80 | FD25: 25% INPUT | 97,35 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture | B1 — escopo de licença U | 129,80 | FD30: 30% INPUT | 90,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture | B1 — escopo de licença U | 129,80 | FD35: 35% INPUT | 84,37 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture | B2 — escopo de licença U | 159,80 | FD20: 20% INPUT | 127,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture | B2 — escopo de licença U | 159,80 | FD25: 25% INPUT | 119,85 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture | B2 — escopo de licença U | 159,80 | FD30: 30% INPUT | 111,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture | B2 — escopo de licença U | 159,80 | FD35: 35% INPUT | 103,87 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography | B3 — escopo de licença U | 139,80 | FD20: 20% INPUT | 111,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography | B3 — escopo de licença U | 139,80 | FD25: 25% INPUT | 104,85 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography | B3 — escopo de licença U | 139,80 | FD30: 30% INPUT | 97,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography | B3 — escopo de licença U | 139,80 | FD35: 35% INPUT | 90,87 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography | B4 — escopo de licença U | 169,80 | FD20: 20% INPUT | 135,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography | B4 — escopo de licença U | 169,80 | FD25: 25% INPUT | 127,35 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography | B4 — escopo de licença U | 169,80 | FD30: 30% INPUT | 118,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography | B4 — escopo de licença U | 169,80 | FD35: 35% INPUT | 110,37 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Vectorizer | B5 — escopo de licença U | 109,80 | FD20: 20% INPUT | 87,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Vectorizer | B5 — escopo de licença U | 109,80 | FD25: 25% INPUT | 82,35 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Vectorizer | B5 — escopo de licença U | 109,80 | FD30: 30% INPUT | 76,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Vectorizer | B5 — escopo de licença U | 109,80 | FD35: 35% INPUT | 71,37 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Vectorizer | B6 — escopo de licença U | 139,80 | FD20: 20% INPUT | 111,84 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Vectorizer | B6 — escopo de licença U | 139,80 | FD25: 25% INPUT | 104,85 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Vectorizer | B6 — escopo de licença U | 139,80 | FD30: 30% INPUT | 97,86 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Vectorizer | B6 — escopo de licença U | 139,80 | FD35: 35% INPUT | 90,87 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture + Vectorizer | B7 — escopo de licença U | 149,70 | FD20: 20% INPUT | 119,76 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture + Vectorizer | B7 — escopo de licença U | 149,70 | FD25: 25% INPUT | 112,28 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture + Vectorizer | B7 — escopo de licença U | 149,70 | FD30: 30% INPUT | 104,79 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Architecture + Vectorizer | B7 — escopo de licença U | 149,70 | FD35: 35% INPUT | 97,31 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Vectorizer | B8 — escopo de licença U | 179,70 | FD20: 20% INPUT | 143,76 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Vectorizer | B8 — escopo de licença U | 179,70 | FD25: 25% INPUT | 134,78 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Vectorizer | B8 — escopo de licença U | 179,70 | FD30: 30% INPUT | 125,79 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Vectorizer | B8 — escopo de licença U | 179,70 | FD35: 35% INPUT | 116,81 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography + Vectorizer | B9 — escopo de licença U | 159,70 | FD20: 20% INPUT | 127,76 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography + Vectorizer | B9 — escopo de licença U | 159,70 | FD25: 25% INPUT | 119,78 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography + Vectorizer | B9 — escopo de licença U | 159,70 | FD30: 30% INPUT | 111,79 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 2D + Topography + Vectorizer | B9 — escopo de licença U | 159,70 | FD35: 35% INPUT | 103,81 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography + Vectorizer | B10 — escopo de licença U | 189,70 | FD20: 20% INPUT | 151,76 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography + Vectorizer | B10 — escopo de licença U | 189,70 | FD25: 25% INPUT | 142,28 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography + Vectorizer | B10 — escopo de licença U | 189,70 | FD30: 30% INPUT | 132,79 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Topography + Vectorizer | B10 — escopo de licença U | 189,70 | FD35: 35% INPUT | 123,31 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Topography + Vectorizer | B11 — escopo de licença U | 229,60 | FD20: 20% INPUT | 183,68 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Topography + Vectorizer | B11 — escopo de licença U | 229,60 | FD25: 25% INPUT | 172,20 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Topography + Vectorizer | B11 — escopo de licença U | 229,60 | FD30: 30% INPUT | 160,72 | U | U | **INSUFFICIENT_DATA** |
| NexactCAD PRO 3D + Architecture + Topography + Vectorizer | B11 — escopo de licença U | 229,60 | FD35: 35% INPUT | 149,24 | U | U | **INSUFFICIENT_DATA** |

68 cálculos: 64 pagos e quatro Free. Custos/receitas líquidas e margem não calculáveis; Free não passa gate por ter preço zero. Os 11 bundles não são catálogo comercial; composições em [Bundle Analysis](NF-01-bundle-analysis.md).

A antiga matriz de 56 linhas UNKNOWN está preservada no commit NF-01 c3c3eff98341c28996530d669d7a58969639a27e. Esta revisão substitui a ausência de preço nas configurações informadas, sem inventar preços para Família Fácil, Mobile ou outros candidatos.

**Recommended Discount: não definido.** Estudar FD35 com a mesma exigência de dados/stress dos outros cenários; Matrix continua arquitetura provisória de desconto. Nenhuma inclusão comercial ou desconto final.

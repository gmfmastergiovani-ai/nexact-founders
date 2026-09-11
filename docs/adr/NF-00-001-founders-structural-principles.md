# ADR NF-00-001 — Princípios estruturais do NEXACT Founders

Data: 2026-09-10. Status: requisitos recebidos registrados; pacote aguardando homologação humana. Escopo: documentação NF-00; sem implementação.

## Contexto

O programa precisa reconhecer a primeira geração sem transformar identidade em assinatura, ativo especulativo ou promessa irrestrita. O repositório dedicado ainda não tinha convenção ADR. Adota-se `docs/adr/` por alinhamento à organização documental observada no NEXACT Website, mantendo registro local e independente.

## Decisões estabelecidas pelo pedido

1. **Founding 100 é limitada e irrepetível:** no máximo 100 posições históricas; encerramento definitivo após ocupação total. Gerações posteriores não admitem membros retroativos.
2. **Founder Identity é separada de Commercial Entitlements:** membership e concessões comerciais são conceitos diferentes, com estados próprios.
3. **Founder Numbers exigem integridade transacional:** atribuição, unicidade, capacidade, auditoria e idempotência são responsabilidade do backend, com recuperação de falhas.
4. **Perfil público é opt-in:** registro interno não é autorização para exposição pública; autorização granular, verificável e revogável.
5. **Benefícios futuros não geram direito ilimitado sobre todos os produtos:** cada concessão depende de escopo e condições aprovados.
6. **Identidade Founding 100 não depende exclusivamente de assinatura ativa:** cancelar produto não apaga automaticamente participação histórica.

## Alternativas e consequências

Reciclar números, misturar assinatura e identidade, confiar em alocação no cliente, publicar perfis por padrão e conceder catálogo futuro universal foram rejeitados como bases de arquitetura por conflitarem com os objetivos recebidos. Registro histórico exige cuidado para não ser confundido com armazenamento eterno de dados pessoais.

As consequências são: contadores históricos monotônicos, registros distintos para benefícios, autorização por servidor, projeção pública separada e ofertas versionadas. Provedor de pagamento e banco não compartilham atomicidade; conciliação e compensação serão necessárias se houver pagamento.

## Propostas ainda não homologadas

HOLD de capacidade sem número, sequência por commit de admissão, aposentadoria terminal, identidade PF com organização separada, admissão híbrida e vedação de transferência são recomendações detalhadas em [ciclo de vida](../founders/NF-00-membership-lifecycle.md) e [OPEN DECISIONS](../founders/NF-00-open-decisions.md). Este ADR não as converte em decisões comerciais aprovadas.

## Verificação futura

Exigir testes de última posição concorrente, replay de eventos, pagamento tardio, falha após commit, cancelamento de produto sem perda de identidade, exclusão de dados sem reciclagem de número e revogação de consentimento público. Não executar esses testes sem backend no NF-00; o gate atual é a coerência da especificação.

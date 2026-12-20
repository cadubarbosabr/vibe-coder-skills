---
name: devops-finops
description: Configura deploy reproduzível, variáveis de ambiente, logs estruturados, observabilidade e travas de custo (rate limiting, timeouts e alertas de gasto). Use na preparação para produção e infraestrutura.
---

# DevOps e FinOps

## Objetivo
Levar a aplicação do localhost para produção com observabilidade clara e proteção contra explosão de custos.

## Regras Obrigatórias
1. **Configuração:** Centralize segredos e configurações em variáveis de ambiente com validação na inicialização do app (falhar rápido se faltar variável obrigatória).
2. **Observabilidade:** Configure logs estruturados (JSON) para erros e eventos críticos, garantindo que nenhum dado sensível (PII, senhas, tokens) seja logado.
3. **Travas Financeiras:** Aplique *rate limiting* em todas as rotas públicas e *timeouts* explícitos em todas as chamadas HTTP externas e APIs de IA.
4. **Orçamento:** Documente e valide a configuração de limites de gasto (budgets/alerts) nos provedores de nuvem e de LLM para impedir loops infinitos de cobrança.

## Critério de Saída
Pipeline de deploy reproduzível, endpoint de healthcheck ativo, logs estruturados funcionando e travas de custo aplicadas.

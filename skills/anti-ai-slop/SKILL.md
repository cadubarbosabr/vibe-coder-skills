---
name: anti-ai-slop
description: Audita e limpa código, visual e textos genéricos produzidos por LLMs (AI slop). Use ao final de cada bloco funcional ou PR para remover excessos visuais, comentários óbvios, código morto e abstrações desnecessárias.
---

# Anti AI Slop

## Objetivo
Eliminar qualquer traço de código, design ou texto genérico típico de geração automática por IA.

## Regras Obrigatórias
1. **Visual:** Remova gradientes roxos/azuis genéricos, sombras exageradas, cards aninhados sem função e animações gratuitas que não comunicam estado.
2. **Comentários:** Delete comentários óbvios que apenas repetem o que a linha de código faz. Mantenha comentários apenas para explicar o *porquê* de decisões não óbvias de negócio.
3. **Código:** Remova código morto, imports não utilizados, abstrações criadas para 1 único uso e fallbacks silenciosos (`catch {}` vazios) que mascaram erros reais.
4. **Texto:** Revise qualquer string visível ao usuário eliminando clichês de IA e verbosidade desnecessária.

## Critério de Saída
Entregue um relatório curto de **PASS / FAIL** listando exatamente o que foi removido ou ajustado antes de avançar para QA.

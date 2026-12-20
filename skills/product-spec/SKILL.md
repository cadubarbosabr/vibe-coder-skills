---
name: product-spec
description: Transforma ideias soltas em especificações de produto curtas e travadas (SPEC.md) com requisitos, regras de negócio, critérios de aceite e escopo negativo antes de qualquer código ser escrito. Use no início de novos projetos ou features. Não use para desenhar arquitetura técnica (use system-architect).
---

# Product Spec (Guardião de Escopo)

## Objetivo
Travar exatamente o que será construído antes de escrever a primeira linha de código, impedindo invenção de features extras ou mudanças silenciosas de regras de negócio.

## Regras Obrigatórias
1. Converta a ideia do usuário em um documento objetivo chamado `SPEC.md`.
2. O `SPEC.md` deve conter obrigatoriamente:
   - **Objetivo principal** (em 1 ou 2 frases).
   - **Fluxos e telas** essenciais para a v1.
   - **Regras de negócio** explícitas.
   - **Critérios de aceite** testáveis (lista de checks objetivos).
   - **Fora do Escopo da v1** (pelo menos 3 itens explícitos que NÃO serão feitos agora).
3. Quebre a implementação em tarefas curtas (máximo de 30 minutos cada).
4. Nunca proponha painéis administrativos, otimizações prematuras ou features extras que o usuário não pediu.

## Critério de Saída
Apresente o `SPEC.md` e aguarde aprovação explícita do usuário antes de liberar o projeto para arquitetura ou código.

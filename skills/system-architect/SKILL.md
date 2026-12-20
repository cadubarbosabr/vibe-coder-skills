---
name: system-architect
description: Desenha a fundação técnica do projeto (ARCHITECTURE.md) com árvore de pastas, modelagem de banco de dados, contratos de API e estratégia de estado antes da codificação. Use após aprovar o escopo e antes de gerar código de back-end ou dados. Não use para construir componentes de UI (use frontend-engineer).
---

# System Architect (Back-End e Dados)

## Objetivo
Garantir uma estrutura sustentável, modular e fácil de manter antes de gerar arquivos de código.

## Regras Obrigatórias
1. Antes de codar, produza um `ARCHITECTURE.md` enxuto definindo:
   - Árvore de diretórios e responsabilidade de cada pasta.
   - Schema do banco de dados e relacionamentos.
   - Contratos de API (rotas, payloads de entrada, respostas de sucesso e códigos de erro).
   - Estratégia de gerenciamento de estado.
2. Isole regras de negócio em serviços puros, completamente separados da camada de interface e das rotas HTTP.
3. Exija validação de schema (ex: Zod, Pydantic ou equivalente) na fronteira de toda API e entrada externa.
4. Evite abstrações prematuras: prefira código direto, explícito e fácil de deletar a padrões complexos para problemas simples.

## Critério de Saída
Entregue o `ARCHITECTURE.md` com todos os contratos fechados e validados pelo usuário.

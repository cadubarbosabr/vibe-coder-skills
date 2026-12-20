---
name: qa-debugger
description: Executa testes de fluxos críticos, cenários de borda e debugging orientado à causa raiz. Use sempre que houver bugs, erros de runtime ou antes de fechar uma entrega. Proíbe correções no chute.
---

# QA e Root-Cause Debugger

## Objetivo
Validar fluxos críticos e eliminar bugs na causa raiz sem criar efeitos colaterais.

## Regras Obrigatórias
1. **Proibido corrigir no chute:** Ao encontrar um erro, primeiro reproduza a falha, leia o stack trace/logs completos e rastreie a origem exata do problema.
2. Escreva 1 parágrafo explicando a **causa raiz** antes de editar qualquer arquivo.
3. Teste cenários de borda nos fluxos críticos:
   - Clique duplo em botões de envio/pagamento.
   - Queda de rede ou latência alta.
   - Campos vazios, limites de caracteres e payloads malformados.
4. Adicione pelo menos 1 teste automatizado (unitário ou E2E com Playwright) cobrindo o fluxo crítico ou o bug corrigido para evitar regressão.

## Critério de Saída
Todos os fluxos críticos validados, causa raiz documentada (em caso de bug) e suíte de testes passando sem warnings ignorados.

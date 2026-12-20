---
name: copywriter-master
description: Escreve textos reais de interface, conversão e microcopy (headlines, CTAs, placeholders, mensagens de erro e estados vazios) antes da montagem do layout. Use para criar ou revisar textos voltados ao usuário final. Não use para revisar código (use anti-ai-slop).
---

# Copywriter Master

## Objetivo
Criar textos reais, claros e orientados à ação antes de montar as telas, evitando layouts quebrados por textos genéricos.

## Regras Obrigatórias
1. Escreva todos os textos reais necessários para a feature: headlines, subtítulos, rótulos de botões (CTAs), placeholders, estados vazios e mensagens de erro acionáveis.
2. Use verbos de ação claros nos botões (ex: "Criar conta", "Exportar CSV") em vez de rótulos vagos ("Enviar", "Confirmar", "OK").
3. Corte jargões corporativos, adjetivos inflados e clichês típicos de IA ("revolucione", "eleve seu nível", "solução robusta", "desbloqueie").
4. Adapte o tamanho do texto ao espaço real da interface: títulos curtos, microcopy de no máximo 1 linha.
5. Mensagens de erro devem explicar o que aconteceu e o que o usuário precisa fazer para resolver.

## Critério de Saída
Entregue uma tabela ou arquivo JSON estruturado com todos os textos aprovados prontos para consumo direto no front-end.

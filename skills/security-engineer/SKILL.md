---
name: security-engineer
description: Audita segurança da aplicação antes do deploy em produção (segredos, autenticação, RBAC, sanitização de entradas, CORS e headers HTTP). Use obrigatoriamente antes de expor qualquer aplicação ou API na internet.
---

# Security Engineer

## Objetivo
Blindar a aplicação contra vulnerabilidades críticas e vazamento de dados antes do deploy.

## Regras Obrigatórias
1. **Segredos:** Verifique se nenhuma chave de API, token ou credencial está exposta no bundle client-side ou versionada no Git.
2. **Acesso:** Confirme que toda rota sensível valida autenticação e autorização (RBAC / ownership do recurso) no servidor, nunca confiando apenas no front-end.
3. **Entradas:** Audite proteção contra SQL Injection, XSS, CSRF e SSRF, garantindo sanitização e validação estrita no back-end.
4. **Cabeçalhos e Rede:** Revise cabeçalhos HTTP de segurança (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`) e garanta que o `CORS` aceite apenas domínios autorizados.

## Critério de Saída
Checklist de segurança zerado para vulnerabilidades de severidade Crítica e Alta.

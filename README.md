# vibe-coder-skills

Coleção consultiva de **8 skills reutilizáveis** para o **Google Antigravity** (ou qualquer agente de código compatível com `SKILL.md`). O objetivo é sair do "vibe coding" solto e padronizar o ciclo completo — da especificação à produção — evitando código genérico e falhas básicas antes do deploy.

> Este repositório tem caráter **estritamente consultivo e genérico**: não contém dados pessoais, credenciais, configurações locais nem regras de projetos específicos.

## Fluxo recomendado

```mermaid
flowchart LR
    A[product-spec] --> B[system-architect]
    B --> C[copywriter-master]
    C --> D[frontend-engineer]
    D --> E[anti-ai-slop]
    E --> F[qa-debugger]
    F --> G[security-engineer]
    G --> H[devops-finops]
```

## As 8 skills

| Ordem | Skill | Quando usar | Entregável / critério de saída |
| :---: | --- | --- | --- |
| 1 | [`product-spec`](./skills/product-spec/SKILL.md) | Início de projeto novo ou feature | `SPEC.md` travado, com fora de escopo explícito e aprovado antes do código |
| 2 | [`system-architect`](./skills/system-architect/SKILL.md) | Após aprovar o escopo, antes de codar back-end/dados | `ARCHITECTURE.md` com pastas, schema, contratos de API e estratégia de estado |
| 3 | [`copywriter-master`](./skills/copywriter-master/SKILL.md) | Antes de montar as telas | Tabela ou JSON com textos reais (CTAs, placeholders, estados vazios e erros) |
| 4 | [`frontend-engineer`](./skills/frontend-engineer/SKILL.md) | Construção de interface e componentes | Componentes `< 150` linhas, responsivos, acessíveis e com 4 estados de UI |
| 5 | [`anti-ai-slop`](./skills/anti-ai-slop/SKILL.md) | Fim de cada bloco funcional ou PR | Relatório curto `PASS / FAIL` após limpeza de código, visual e texto |
| 6 | [`qa-debugger`](./skills/qa-debugger/SKILL.md) | Bugs, erros de runtime ou validação final | Causa raiz documentada antes de editar + testes de borda e regressão |
| 7 | [`security-engineer`](./skills/security-engineer/SKILL.md) | Antes de expor app ou API na internet | Checklist zerado para severidade Crítica e Alta |
| 8 | [`devops-finops`](./skills/devops-finops/SKILL.md) | Preparação para produção e infraestrutura | Env validation, logs JSON, rate limit, timeouts e alertas de orçamento |

## Estrutura do repositório

```text
.
├── README.md
└── skills/
    ├── product-spec/SKILL.md
    ├── system-architect/SKILL.md
    ├── copywriter-master/SKILL.md
    ├── frontend-engineer/SKILL.md
    ├── anti-ai-slop/SKILL.md
    ├── qa-debugger/SKILL.md
    ├── security-engineer/SKILL.md
    └── devops-finops/SKILL.md
```

## Como usar

### Opção 1: Uso global (todos os seus projetos na máquina)

Copie as pastas de `skills/` para o diretório global do Antigravity:

- **Linux / macOS:**
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r skills/* ~/.gemini/config/skills/
  ```

- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse -Force ".\skills\*" "$env:USERPROFILE\.gemini\config\skills\"
  ```

### Opção 2: Uso por projeto

Copie apenas as skills desejadas (ou todas) para `.agents/skills/` na raiz do seu projeto.

### Dica: Skills sob demanda vs. regra `always_on`

No Antigravity, **skills** usam *progressive disclosure*: o agente vê sempre o `name` e a `description`, mas carrega o corpo completo do `SKILL.md` sob demanda. Se quiser que o agente consulte o pipeline em **todas** as conversas, crie uma regra própria no seu ambiente (por exemplo, `~/.gemini/config/rules/pipeline.md`) com `trigger: always_on` no frontmatter listando a ordem das etapas.

## Segurança

- Nunca grave chaves de API, tokens, senhas ou dados pessoais dentro de `SKILL.md` ou de arquivos versionados.
- Adapte cada skill ao seu contexto local fora deste repositório consultivo.

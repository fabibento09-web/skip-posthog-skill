# skip-posthog

Skill de Claude/Agent SDK que ensina um agente a consultar os dados de produto do **Skip** (goskip.dev) no **PostHog** — perfil de usuário por email, score de engajamento e métricas agregadas da plataforma.

## O que faz

Carrega o modelo de dados **real** do projeto Skip no PostHog (eventos capturados, propriedades de pessoa, tabelas) e um conjunto de recipes HogQL prontos e validados. Com isso o agente responde rápido e certeiro perguntas como:

- "Pega esse email e me dá o score dessa pessoa + exemplo de uso."
- "Quantos usuários buildaram / publicaram esse mês?"
- "Como está a plataforma?" (panorama semanal, funil, retenção)

## Pré-requisito

O agente que instala esta skill precisa ter o **MCP do PostHog** conectado (com os tools `read-data-schema`, `execute-sql` e `query-*`), apontando pro projeto Skip (`id 190605`). A skill não guarda token — a auth vem da conexão MCP.

## Estrutura

```
skip-posthog/
├── SKILL.md                      # gatilho + regras + fluxo
└── references/
    ├── data-catalog.md           # eventos (com volume), propriedades, tabelas
    └── query-recipes.md          # HogQL pronto: perfil, score, métricas, funil, retenção
```

## Como instalar

Coloque a pasta `skip-posthog/` (contendo `SKILL.md`) no diretório de skills do agente. Em ambientes baseados em Claude Code / Agent SDK, é a pasta `.claude/skills/` do projeto ou o diretório de skills configurado. O agente passa a ver a skill pelo campo `description` do `SKILL.md` e a aciona sozinho quando o pedido bate com o gatilho.

> Ao subir pro GitHub, mantenha `SKILL.md` na raiz da pasta da skill. O conteúdo aqui está sob `skip-posthog-skill/` — renomeie a pasta como preferir no repositório.

## Nota de manutenção

Os volumes e nomes de eventos no `data-catalog.md` são um retrato de julho/2026. O schema do PostHog muda com o tempo; a skill sempre instrui o agente a reconfirmar via `read-data-schema` antes de consultar.

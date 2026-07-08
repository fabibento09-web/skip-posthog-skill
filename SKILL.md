---
name: skip-posthog
description: Consultar e analisar os dados de produto do Skip (goskip.dev) no PostHog. Use SEMPRE que o pedido envolver dados do Skip no PostHog — perfil de um usuário por email, atividade de build, publicações, ativação, planos, MRR, funil, retenção, ou qualquer métrica agregada da plataforma. Também use quando a pessoa disser "pega esse email e me dá o score", "como está a plataforma", "quantos usuários buildaram/publicaram", "puxa os dados do Skip", "métricas do Skip", ou mencionar eventos como build_completed, prompt_submitted, project_published, onboarding_completed. Esta skill carrega o modelo de dados REAL do projeto Skip no PostHog (eventos, propriedades, tabelas) e os recipes de query prontos. NÃO adivinhe nomes de eventos/propriedades — eles estão documentados aqui e devem ser confirmados via read-data-schema.
---

# Skip · PostHog

Modelo de dados e recipes de query do **Skip** (goskip.dev — construtor de apps por IA, "Lovable brasileiro") no PostHog. Serve pra responder rápido e certeiro perguntas sobre os dados: perfil de um usuário por email, score de engajamento, e métricas agregadas da plataforma.

## Projeto

- **Projeto PostHog:** Skip (`id 190605`), org "Curling AI".
- **Timezone do projeto:** America/Sao_Paulo. Use `toStartOfWeek(timestamp, 1)` (segunda) pra semanas.
- **Ferramentas:** este skill assume que o agente tem o **MCP do PostHog** conectado, com os tools `read-data-schema`, `execute-sql` e os `query-*`. NÃO peça token ao usuário — a conexão MCP já resolve auth.

## Regra de ouro (não pule)

1. **Confirme antes de consultar.** Nomes de eventos/propriedades variam por projeto e mudam com o tempo. Antes de qualquer query analítica, confirme o que existe com `read-data-schema` (`kind: events`, `event_properties`, `entity_properties` com `entity: person`). O catálogo em `references/data-catalog.md` é o retrato atual — use como guia, mas valide.
2. **Sempre filtre `events` por `timestamp`.** Toda query e subquery na tabela `events` precisa de janela temporal, senão escaneia tudo. Default: 30–90 dias, ou 180 dias pra perfil individual.
3. **Email é a chave.** O identificador de negócio do usuário é `email` (person property). É por ele que se cruza com Nekt (vendas) e Zendesk (tickets).
4. **Atributo atual vs. atributo no evento.** O projeto usa *person-on-events*: `person.properties.*` lido na tabela `events` reflete o valor **no momento em que o evento foi ingerido**, não o valor atual. Pra estado ATUAL (plano, MRR, nome) consulte a tabela **`persons`**. Pra comportamento (o que a pessoa fez), consulte **`events`**. Ver detalhe em `references/query-recipes.md`.

## Os dois casos de uso principais

### 1. Perfil de um usuário por email
"Pega esse email e me dá o score / o que essa pessoa fez / status dela."
Junta identidade atual (tabela `persons`: plano, MRR, signup) + comportamento (tabela `events`: prompts, builds, publicações) + um **score de engajamento** derivado. Recipe completo em `references/query-recipes.md` → seção "Perfil por email" e "Score de engajamento".

### 2. Métricas agregadas da plataforma
"Como está o Skip / quantos ativaram / buildaram / publicaram esse mês / funil / retenção."
Contagens de usuários únicos por evento-chave, funil de ativação, retenção. Recipes em `references/query-recipes.md` → seção "Métricas agregadas".

## Fluxo recomendado

1. Leia `references/data-catalog.md` pra localizar o evento/propriedade certo (eventos-chave, volumes, props).
2. Leia `references/query-recipes.md` e adapte o recipe mais próximo (troque o email, a janela, os eventos).
3. `read-data-schema` pra confirmar que o campo existe se tiver qualquer dúvida.
4. `execute-sql` (ou o `query-*` correspondente pra funil/retenção/trends) e responda de forma objetiva: contexto curto → número/tabela → leitura final.

## Eventos-chave (decorar estes)

O funil central do produto é: `onboarding_completed` → `prompt_submitted` → `build_started` → `build_completed` (`build_failed` no erro) → `project_published`. `project_created` marca novo projeto; `integration_connected`, `custom_domain_added`, `code_downloaded`, `template_forked` são ações de profundidade; `upgrade_modal_viewed` sinaliza intenção de upgrade. Detalhe, volumes e propriedades de cada um em `references/data-catalog.md`.

## Referências

- `references/data-catalog.md` — catálogo real: eventos capturados (com volume 90d), propriedades de pessoa, propriedades dos eventos-chave, tabelas (`events`, `persons`).
- `references/query-recipes.md` — HogQL pronto: perfil por email, score de engajamento, métricas agregadas, funil de ativação, retenção, quirks do HogQL, e cruzamento por email.

# Catálogo de dados — Skip no PostHog

Retrato do projeto Skip (`id 190605`). Volumes medidos em janela de 90 dias (referência: julho/2026). Sempre reconfirme via `read-data-schema` se algo parecer fora — o schema muda.

## Índice

- [Tabelas](#tabelas)
- [Eventos capturados (com volume)](#eventos-capturados)
- [Propriedades de pessoa](#propriedades-de-pessoa)
- [Propriedades dos eventos-chave](#propriedades-dos-eventos-chave)

## Tabelas

Duas tabelas importam pro dia a dia:

- **`events`** — todo evento capturado pelo SDK. Colunas úteis: `event`, `timestamp`, `person_id` (use pra contar usuários únicos: `uniq(person_id)`), `properties.*`, e `person.properties.*` (valor **no momento do evento** — person-on-events).
- **`persons`** — um registro por pessoa, com o **valor atual** das propriedades. Use pra plano/MRR/nome/signup atuais. Chave de negócio: `properties.email`.

Também existem `sessions`, `groups` (group type: `organization`) e as tabelas `system.*` (insights, dashboards, cohorts, feature_flags, experiments, surveys) pra buscar entidades criadas no PostHog. Descubra colunas com `system.information_schema.columns`.

## Eventos capturados

Custom events do Skip (fora os `$` de sistema), ordenados por volume 90d. `c` = nº de eventos, `users` = pessoas únicas.

| Evento | c (90d) | users | O que significa |
|---|---|---|---|
| `build_started` | 144.627 | 1.998 | Início de um build (geração de código pela IA). |
| `prompt_submitted` | 140.818 | 1.991 | Usuário enviou um prompt pro agente. Props: `message_length`, `is_first_message`, `project_id`. |
| `build_completed` | 119.170 | 1.935 | Build concluído com sucesso. Props: `build_run_id`, `project_id`. |
| `project_published` | 25.076 | 1.148 | App publicado. Props: `is_first_publish`, `project_id`. Marco de valor entregue. |
| `onboarding_completed` | 4.207 | 1.386 | Fim do onboarding. Marco de ativação inicial. |
| `project_created` | 3.522 | 1.510 | Novo projeto criado. Props: `project_id`. |
| `version_restored` | 2.855 | 501 | Restaurou versão anterior do projeto. |
| `version_switched` | 2.268 | 313 | Trocou de versão. |
| `integration_connected` | 2.007 | 1.026 | Conectou integração (ex. backend/serviço). |
| `build_failed` | 1.654 | 321 | Build falhou. Bom pra medir fricção/erro. |
| `upgrade_modal_viewed` | 1.303 | 592 | Viu o modal de upgrade. Sinal de intenção de compra/limite. |
| `code_downloaded` | 1.261 | 257 | Baixou o código gerado. |
| `theme_editor_icon_clicked` | 1.008 | 360 | Abriu o editor de tema. |
| `mcp_tool_called` | 670 | 18 | Chamada de tool via MCP (poucos usuários power). |
| `cademi_courses_clicked` | 615 | 269 | Clicou nos cursos (Cademi/Adapta). |
| `message_feedback_submitted` | 530 | 127 | Deu feedback numa mensagem do agente. |
| `custom_domain_added` | 385 | 189 | Adicionou domínio próprio. Sinal de projeto "pra valer". |
| `mcp_connected` | 315 | 27 | Conectou o MCP. |
| `template_forked` | 287 | 184 | Forkou um template. |
| `org_member_invited` | 272 | 124 | Convidou membro pra org. |
| `org_member_joined` | 196 | 186 | Membro entrou na org. |
| `theme_editor_*` | — | — | Ações do editor de tema (save/cancel/preset/font). |

Eventos de sistema relevantes (prefixo `$`): `$pageview`, `$identify` (marco: pessoa identificada com email), `$ai_generation` / `$ai_trace` (chamadas de LLM), `$exception` (erros), `survey shown/sent/dismissed`.

> Nota: `mcp_tool_called`/`mcp_connected` (sem `$`) são os do Skip. Existem também `$mcp_*` que são telemetria do próprio MCP do PostHog — não confundir.

## Propriedades de pessoa

Lidas da tabela `persons` (valor atual) ou de `person.properties.*` em `events` (valor no evento). As de negócio:

| Propriedade | Tipo | Uso |
|---|---|---|
| `email` | String | **Chave de negócio.** Identifica o usuário; cruza com Nekt/Zendesk. |
| `name` | String | Nome do usuário. |
| `plan_id` | Numeric | Plano atual do usuário. |
| `signup_at` | DateTime | Data de cadastro. |
| `$virt_mrr` | Numeric | MRR atual da pessoa (calculado pelo PostHog). **Hoje vem 0** — revenue tracking não está alimentado no PostHog; a receita real mora na Nekt. Não use como fonte de MRR sem checar. |
| `$virt_revenue` | Numeric | Receita total da pessoa. Mesma ressalva do `$virt_mrr` (0 hoje). |
| `utm_source/medium/campaign/...` | String | Aquisição (última). `$initial_utm_*` = primeira. |
| `$virt_initial_channel_type` | String | Tipo de canal de aquisição inicial. |
| `$geoip_country_name`, `$geoip_city_name` | String | Localização aproximada. |

Padrões dinâmicos (não aparecem na listagem fixa): `$feature/{flag_key}` (valor de feature flag), `$survey_responded/{survey_id}`, `$feature_enrollment/{flag_key}`.

## Propriedades dos eventos-chave

Além das props de sistema ($browser, $os, $current_url, $geoip_*, etc.), os eventos-chave carregam:

- **`prompt_submitted`**: `message_length` (Numeric — tamanho do prompt), `is_first_message` (Boolean — primeiro prompt do projeto?), `project_id` (Numeric).
- **`build_completed`** / **`build_started`** / **`build_failed`**: `build_run_id` (String), `project_id` (Numeric).
- **`project_published`**: `is_first_publish` (Boolean — primeira publicação?), `project_id` (Numeric).
- **`project_created`**: `project_id` (Numeric).

Confirme props de qualquer evento com:
`read-data-schema { "query": { "kind": "event_properties", "event_name": "<evento>" } }`

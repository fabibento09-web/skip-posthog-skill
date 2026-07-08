# Recipes de query — Skip no PostHog

HogQL pronto pra adaptar. Todos rodam via `execute-sql` do MCP do PostHog. Troque o email, a janela e os eventos conforme o pedido. Toda query em `events` **precisa** de filtro de `timestamp`.

## Índice

- [Person-on-events: atual vs. no evento](#person-on-events)
- [Perfil por email](#perfil-por-email)
- [Score de engajamento](#score-de-engajamento)
- [Métricas agregadas](#metricas-agregadas)
- [Funil de ativação](#funil-de-ativacao)
- [Retenção](#retencao)
- [Cruzamento por email (Nekt/Zendesk)](#cruzamento)
- [Quirks do HogQL](#quirks-do-hogql)

## Person-on-events

O projeto usa *person-on-events*: `person.properties.plan_id` lido em `events` é o valor **no momento do evento**. A mesma pessoa pode aparecer com `plan_id` diferente em eventos de datas diferentes (ex.: fez upgrade no meio). Por isso:

- **Estado ATUAL** (plano, MRR, nome, signup) → tabela **`persons`**.
- **Comportamento** (o que fez, quando) → tabela **`events`**, filtrando por `timestamp`.

## Perfil por email

Junta identidade atual + comportamento. Substitua `'EMAIL_AQUI'`.

```sql
-- Parte A: identidade atual (tabela persons)
SELECT
    properties.email        AS email,
    properties.name         AS name,
    properties.plan_id      AS plan_id,
    properties.signup_at    AS signup_at,
    properties.$virt_mrr    AS mrr,
    properties.$virt_revenue AS revenue
FROM persons
WHERE properties.email = 'EMAIL_AQUI'
LIMIT 1
```

```sql
-- Parte B: comportamento nos últimos 180 dias (tabela events)
SELECT
    min(timestamp)                              AS primeiro_evento,
    max(timestamp)                              AS ultimo_evento,
    countIf(event = 'onboarding_completed')     AS onboarded,
    countIf(event = 'prompt_submitted')         AS prompts,
    countIf(event = 'build_completed')          AS builds_ok,
    countIf(event = 'build_failed')             AS builds_fail,
    countIf(event = 'project_published')        AS publicacoes,
    uniqIf(properties.project_id, event = 'project_created') AS projetos_criados,
    countIf(event = 'upgrade_modal_viewed')     AS viu_upgrade
FROM events
WHERE timestamp > now() - INTERVAL 180 DAY
  AND person.properties.email = 'EMAIL_AQUI'
```

Pra localizar o email exato (busca parcial): `SELECT DISTINCT properties.email FROM persons WHERE properties.email ILIKE '%parte_do_email%' LIMIT 20`.

## Score de engajamento

"Pega esse email e me dá um score." Score 0–100 derivado do comportamento em 30 dias, ponderando os marcos de valor. Ajuste os pesos conforme o que importa pro negócio.

```sql
WITH atividade AS (
    SELECT
        countIf(event = 'prompt_submitted')     AS prompts,
        countIf(event = 'build_completed')      AS builds_ok,
        countIf(event = 'project_published')    AS publicacoes,
        uniqIf(properties.project_id, event = 'project_created') AS projetos,
        countIf(event = 'integration_connected') AS integracoes,
        countIf(event = 'custom_domain_added')  AS dominios,
        max(timestamp)                          AS ultimo_evento
    FROM events
    WHERE timestamp > now() - INTERVAL 30 DAY
      AND person.properties.email = 'EMAIL_AQUI'
)
SELECT
    prompts, builds_ok, publicacoes, projetos, integracoes, dominios,
    dateDiff('day', ultimo_evento, now())       AS dias_inativo,
    least(100,
        prompts       * 1
      + builds_ok     * 2
      + publicacoes   * 8
      + projetos      * 5
      + integracoes   * 6
      + dominios      * 10
    )                                            AS score,
    multiIf(
        dateDiff('day', ultimo_evento, now()) > 14, 'inativo',
        publicacoes > 0, 'ativado (publicou)',
        builds_ok > 0,   'engajado (buildou)',
        'explorando'
    )                                            AS status
FROM atividade
```

Leitura: `publicacoes` e `custom_domain_added` são os sinais mais fortes (usuário levou o projeto a sério). `dias_inativo > 14` = risco de churn. Pra "exemplo de uso" concreto do usuário, complemente com a última publicação/projeto:

```sql
SELECT event, properties.project_id AS project_id, timestamp
FROM events
WHERE timestamp > now() - INTERVAL 180 DAY
  AND person.properties.email = 'EMAIL_AQUI'
  AND event IN ('project_published','build_completed','prompt_submitted')
ORDER BY timestamp DESC
LIMIT 10
```

## Métricas agregadas

Panorama semanal da plataforma (usuários únicos por marco):

```sql
SELECT
    toStartOfWeek(timestamp, 1)                     AS semana,
    uniqIf(person_id, event = 'onboarding_completed') AS ativaram,
    uniqIf(person_id, event = 'prompt_submitted')   AS builders,
    uniqIf(person_id, event = 'project_published')  AS publishers,
    countIf(event = 'build_completed')              AS builds_ok,
    countIf(event = 'build_failed')                 AS builds_fail
FROM events
WHERE timestamp > now() - INTERVAL 8 WEEK
GROUP BY semana
ORDER BY semana DESC
```

Total de usuários ativos e taxa de sucesso de build no mês:

```sql
SELECT
    uniq(person_id)                                 AS usuarios_ativos,
    countIf(event = 'build_completed')              AS builds_ok,
    countIf(event = 'build_failed')                 AS builds_fail,
    round(100 * countIf(event = 'build_completed')
        / nullIf(countIf(event IN ('build_completed','build_failed')), 0), 1) AS taxa_sucesso_pct
FROM events
WHERE timestamp > now() - INTERVAL 30 DAY
```

Quebra por plano (estado atual, tabela persons):

```sql
SELECT properties.plan_id AS plan_id, count() AS usuarios, sum(properties.$virt_mrr) AS mrr_total
FROM persons
GROUP BY plan_id
ORDER BY usuarios DESC
```

## Funil de ativação

Pra funis, prefira o tool `query-funnel` (gera insight tipado e salvável). Ordem dos passos: `onboarding_completed` → `prompt_submitted` → `build_completed` → `project_published`. Em SQL, uma aproximação de conversão por coorte:

```sql
SELECT
    uniqIf(person_id, event = 'onboarding_completed') AS passo1_onboarding,
    uniqIf(person_id, event = 'prompt_submitted')     AS passo2_prompt,
    uniqIf(person_id, event = 'build_completed')      AS passo3_build,
    uniqIf(person_id, event = 'project_published')    AS passo4_publish
FROM events
WHERE timestamp > now() - INTERVAL 30 DAY
```

## Retenção

Prefira o tool `query-retention`. Evento de aquisição sugerido: `onboarding_completed` (ou `project_created`); evento de retorno: `prompt_submitted` ou `build_completed`.

## Cruzamento

`email` é a chave pra bater com outras fontes (padrões já usados no ambiente do Fabiano):

- **Nekt (vendas)** → `dim_cliente` tem email; casar PostHog × compras por email.
- **Zendesk (tickets)** → casar por email OU telefone (Zendesk guarda celular no formato antigo, DDD+8 sem o 9). Ver tabela `nekt_zendesk_skip_curado`.

Dentro do PostHog, o cruzamento é sempre `person.properties.email` (events) ou `properties.email` (persons).

## Quirks do HogQL

- Acesso a propriedade: `properties.foo` ou `properties['foo-bar']` (chaves com caractere especial).
- Use `count()` (não `count(*)`), `toFloat()` (não `toFloat64`), `toDate()` (não `toDateOrNull`).
- Nulls antes de array/divisão: `nullIf(x, 0)`, `coalesce(campo, '')`.
- Semana começando na segunda: `toStartOfWeek(timestamp, 1)` (numérico, não string).
- Sem `;` no fim. `WHERE` depois de todos os `JOIN`. Evite `JOIN` cru em `events` — use subquery pré-filtrada.
- Resultado limitado a 100 linhas por padrão; até 500 com `LIMIT`. Pagine com `OFFSET`.
- Nunca faça `SELECT properties` inteiro — escolha as chaves (`properties.project_id`).

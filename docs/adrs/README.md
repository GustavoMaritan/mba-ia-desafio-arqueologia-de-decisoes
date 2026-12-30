# Decisões arquiteturais da Horalis

Registro das decisões que moldaram a Horalis, reconstruído a partir do código, do histórico do git e dos rastros em `contexto/` e `docs/`. Onde as fontes não respondem, a ADR diz `Needs Input`. O período analisado vai de abril de 2019 a novembro de 2025; a última decisão que pediu ADR é de setembro de 2023.

## Linha do tempo

| Nº | Título | Status | Data |
|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 |
| 002 | [Monólito em Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 003 | [Isolamento das clínicas com um schema por clínica](ADR-003-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Lembretes em fila no Redis com worker dedicado](ADR-004-fila-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface CanalLembrete para os canais de envio](ADR-005-interface-canal-lembrete.md) | Accepted | 2020-03-10 |
| 006 | [SMS via Twilio para os lembretes](ADR-006-sms-via-twilio-para-lembretes.md) | Accepted | 2020-03-10 |
| 007 | [API REST do app com versão na URL](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação do app com tokens do Sanctum](ADR-008-autenticacao-do-app-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões do painel no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de CPF e notas clínicas, com hash para busca](ADR-012-criptografia-de-campos-e-hash-do-cpf.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com tenant_id e escopo global](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 014 | [WhatsApp pela Cloud API como canal principal, com fallback para SMS](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md) | Accepted | 2023-09-12 |

## Relações

Uma seta por par. Quando uma ADR depende de outra, a outra aponta de volta com `relates to`, para dar para navegar nos dois sentidos.

```mermaid
flowchart LR
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel + Blade"]
    A003["003 Schema por clínica<br/>(Superseded)"]
    A004["004 Fila Redis + worker"]
    A005["005 Interface CanalLembrete"]
    A006["006 SMS via Twilio"]
    A007["007 API REST /api/v1"]
    A008["008 Sanctum"]
    A009["009 VPS para AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia de campos"]
    A013["013 Schema único + tenant_id"]
    A014["014 WhatsApp + fallback SMS"]

    A013 ==>|supersedes| A003
    A014 -->|amends| A006
    A003 -->|depends on| A001
    A005 -.->|relates to| A004
    A006 -->|depends on| A005
    A014 -->|depends on| A005
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A011 -->|depends on| A009
    A013 -->|depends on| A012
    A008 -.->|relates to| A003
    A008 -.->|relates to| A013
    A004 -.->|relates to| A009
    A004 -.->|relates to| A011
    A010 -.->|relates to| A011

    classDef antiga fill:#eee,stroke:#999,color:#555,stroke-dasharray: 4 3
    class A003 antiga
```

## Avaliados e sem ADR

Critério: a regra dos 3 Es. A decisão precisa ser **estrutural** (muda a forma do sistema), **evidente** (dá para ver no sistema que ela foi tomada e vale) e **estável** (foi feita para durar).

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md`, 2023-05-09 a 2023-06-07 | Não é **estável** nem **evidente**. Nasceu com prazo ("é teste. duas semanas e a gente decide"), foi revertida e não deixou nada no código. A arquitetura não mudou. |
| Lembretes 3h adiantados | `81c9949`; `contexto/slack/geral.md`, 2022-11-08 | Não é **estrutural**. É hotfix: a consulta comparava o horário em UTC. Entra só como consequência na [ADR-013](ADR-013-schema-unico-com-tenant-id.md). |
| Timeout, tentativas e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md`, 2024-03-12 | Não é **estrutural** nem **estável**. É calibragem da fila da [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md), feita depois de um incidente e fácil de mudar de novo. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md`, 2023-01-10 | Não é **estrutural**. Formata o código, sem efeito no sistema em execução. |
| Upgrades de Laravel e PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md`, 2023-07-05 | Não são **estruturais** nem **estáveis**. "Só dependência": a stack da [ADR-002](ADR-002-monolito-laravel-com-blade.md) é a mesma e a versão muda de novo. |
| Versões de Postgres, Redis e imagens do compose | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | Mesmo caso: manutenção, sem mudar o desenho. |
| Remoção do canal de e-mail | `5b4aca3` | Não é **estrutural**. Desde `16d93d2` a fábrica de canais já não criava esse canal; o commit apagou código sem uso. O motivo que falta está na [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md). |
| Evento de mudança de status | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é **estrutural**. Um evento com dois listeners síncronos, no mesmo processo, usando o recurso do framework. Não muda como os componentes se comunicam: tudo segue no mesmo processo e na mesma requisição. As fontes também não registram discussão sobre ele. |
| Serviço de disponibilidade | `e3b2252`, `8cd4f7d` | Não é **estrutural**. Refatoração interna que juntou regra repetida, sem mudar contrato nem componente externo. |
| Sentry | `2bc64ae` | Não é **estrutural**. Um pacote e uma linha no handler de exceções, removíveis sem mexer no resto. Aparece no [HLD](../HLD.md). |
| Clínica da API pelo dono do token | `9356b12` | Não é decisão separada. A ata de 2022-05-20 já previa identificar a clínica pelo token; o commit completa a [ADR-013](ADR-013-schema-unico-com-tenant-id.md). |
| API GraphQL e microsserviço de agenda | `docs/ARQUITETURA.md`, "Próximos passos" | Não são **evidentes**. Foram planos de 2019 que nunca chegaram ao código. |

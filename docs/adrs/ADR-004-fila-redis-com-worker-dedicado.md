# ADR-004: Lembretes em fila no Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - relates to [ADR-009](ADR-009-migracao-da-vps-para-aws.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)
  - relates to [ADR-005](ADR-005-interface-canal-lembrete.md)

## Contexto

O comando `lembretes:enviar` rodava pelo cron a cada 10 minutos e enviava e-mail de forma síncrona, uma conexão SMTP por mensagem. Em 2020-02-10 uma execução levou 14 minutos: a seguinte começou antes de ela acabar, e as duas pegaram os mesmos agendamentos. Pacientes da Clínica Movimento receberam o lembrete duas ou três vezes (`contexto/slack/arquitetura.md`, 2020-02-11).

## Opções consideradas

- **Redis com worker em contêiner separado** (escolhida). "redis eu topo, é leve."
- **Só `withoutOverlapping` no agendamento.** Resolve a duplicação, não o tempo: a execução seguinte pula e os lembretes atrasam. Entrou junto, como complemento.
- **Driver `database`.** Mais fácil, sem serviço novo. Descartado porque o polling e o lock na tabela `jobs` pesariam no Postgres, que já ficava apertado na VPS, e porque não estava claro em qual schema a tabela ficaria.
- **SQS.** Descartado porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

## Decisão

Tirar o envio de dentro do comando. O `lembretes:enfileirar` só seleciona os agendamentos e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` do Redis. Um worker dedicado processa a fila. Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos e as reclamações de duplicidade pararam (`contexto/slack/arquitetura.md`, 2020-02-17 e 2020-02-18).
- No incidente de abril de 2022, os jobs ficaram no Redis e puderam ser reprocessados (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Mais dois processos para operar: Redis e worker, este com supervisor para reiniciar se cair.
- A trava contra despacho repetido, combinada em 2020-02-12, só entrou em `8142e75` (2020-02-27), dez dias depois da fila.
- Os tempos do job e do worker precisam combinar. Em 2024-03-11, com o Twilio lento, o worker matava o job antes do timeout dele e alguns lembretes saíram repetidos; os valores foram ajustados em `83763e2`.

## Evidências

- Commits: `e4cf1d5` (Redis e worker), `2fb26b9` (job), `d79772d` (`lembretes:enfileirar`), `8142e75` (trava contra duplicidade)
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`, `docker-compose.yml`
- Rastros: `contexto/slack/arquitetura.md`, 2020-02-11 a 2020-02-18

**Needs Input:** a empresa foi para a AWS em 2021 e a fila continuou no Redis (ElastiCache). Falta saber se o SQS foi reavaliado, como Rafael havia dito que seria.

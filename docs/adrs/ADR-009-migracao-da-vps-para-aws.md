# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é de Rafael Lima; as fontes não dizem quem decidiu)
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto

Desde o MVP a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`). Havia sinais de aperto: o Postgres "já fica apertado na VPS de tarde" (`contexto/slack/arquitetura.md`, 2020-02-12) e o disco chegou a 85% (2020-05-06).

**Needs Input (motivo):** nenhuma fonte liga esses sinais à mudança. A migração só aparece depois de pronta. Falta saber o que a motivou.

## Opções consideradas

- **AWS com serviços gerenciados** (escolhida).
- **Needs Input:** as fontes não citam alternativas, como outro provedor ou uma VPS maior.

## Decisão

Levar a produção para a AWS, com o banco no RDS, o Redis no ElastiCache e aplicação e worker rodando lá, e desligar a VPS.

**Sobre a data:** 2021-06-07 é a data do primeiro registro explícito: "a migração da VPS pra AWS terminou na sexta" (2021-06-04), com a VPS a desligar no dia 30. A decisão é anterior, e a data exata é **Needs Input**. O preparo já aparece em `69b2887` (2021-05-11), que configura a aplicação para rodar atrás de um balanceador, mas o commit não cita a AWS. No HEAD, a confiança no proxy incluída ali não existe mais: saiu em `40d1dc9`, no upgrade para o Laravel 10. **Needs Input:** falta saber se a retirada foi intencional.

## Consequências

### Positivas

- Banco e Redis passaram a ser gerenciados.
- Com o balanceador, foi possível subir uma segunda instância da aplicação em agosto de 2021 (`contexto/slack/arquitetura.md`, 2021-08-10).

### Negativas

- A segunda instância expôs o que dependia do servidor único: anexos em disco local davam 404 e sessões em arquivo caíam. A correção está na [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e na [ADR-011](ADR-011-sessoes-no-redis.md).
- O limite de conexões do RDS virou preocupação (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Evidências

- Commits: `69b2887` (atrás do balanceador), `cad4e26` (remove o deploy da VPS), `d93c79b` (scheduler em contêiner próprio, no lugar do cron da VPS), `3f8c39d` (health check)
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` (removido em `cad4e26`)
- Rastros: `contexto/slack/arquitetura.md`, 2021-06-07; `docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura"

# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)
  - relates to [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A sessão era gravada em arquivo, em `storage/framework/sessions`. Com duas instâncias, "trocou de instância, perdeu a sessão": usuários eram deslogados do nada (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

- **Redis já existente no ElastiCache** (escolhida).
- **Needs Input:** nenhuma alternativa foi registrada, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Guardar as sessões no Redis "que a gente já tem no ElastiCache", trocando o `SESSION_DRIVER` e reaproveitando a conexão existente. Foi decidido no mesmo momento que os anexos no S3, mas é outra escolha, com outra tecnologia.

## Consequências

### Positivas

- Junto com a [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), permitiu voltar a duas instâncias em 2021-08-18.
- Mudança só de configuração, sem serviço novo.

### Negativas

- O Redis, que já guardava a fila, passou a guardar também as sessões e, no mesmo commit, o cache (`4e96d46`).

## Evidências

- Commits: `4e96d46` (sessão e cache no Redis)
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`
- Rastros: `contexto/slack/arquitetura.md`, 2021-08-10 e 2021-08-18

**Needs Input:** a conversa trata só da sessão. Falta saber por que o cache mudou de arquivo para Redis no mesmo commit.

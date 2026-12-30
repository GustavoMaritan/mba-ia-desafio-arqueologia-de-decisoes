# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima
- **Relações:**
  - relates to [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)

## Contexto

O projeto nasceu em 2019-04-01 já configurado para PostgreSQL: o commit inicial (`c5c258b`) traz `DB_CONNECTION=pgsql` no `.env.example`, `pgsql` como padrão em `config/database.php` e um serviço `postgres:11` no `docker-compose.yml`.

No dia seguinte, a ata do kickoff trata o banco como assunto resolvido: "Banco: Postgres (o Rafael já deixou configurado)". A reunião registrou motivo e alternativa para a stack e para o isolamento das clínicas, mas não para o banco.

## Opções consideradas

- **PostgreSQL** (escolhida).
- **Needs Input:** nenhuma fonte cita outro banco avaliado. Falta saber se houve comparação e com o quê.

## Decisão

Usar PostgreSQL como único banco relacional da Horalis.

**Needs Input (motivo):** as fontes provam a escolha, não o porquê. Falta saber por que Rafael Lima escolheu Postgres antes da reunião. O isolamento por schema foi decidido um dia depois e usa um recurso do Postgres, mas nada nas fontes diz que o banco foi escolhido por causa disso.

## Consequências

### Positivas

- O recurso de schemas do Postgres sustentou o primeiro modelo de isolamento entre clínicas ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
- O banco atravessou a ida para a AWS sem troca de tecnologia: passou a ser RDS (`docs/postmortems/2022-04-12-deploy-travado.md`) e as versões subiram para 13, 15 e 16 (`ea99585`, `3962b4f`, `c83bd4a`).
- Em 2023 a busca por nome continuou nele: "a busca de hoje no banco dá conta" (`contexto/slack/geral.md`, 2023-06-06).

### Negativas

- Em 2020 o Postgres "já fica apertado na VPS de tarde", o que pesou contra usá-lo também como fila (`contexto/slack/arquitetura.md`, 2020-02-12; [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)).
- Em 2022 o limite de conexões do RDS era "uma preocupação" (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Evidências

- Commits: `c5c258b` (projeto inicial, já com Postgres), `ea99585`, `3962b4f`, `c83bd4a` (versões)
- Arquivos: `config/database.php`, `docker-compose.yml`, `.env.example`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2

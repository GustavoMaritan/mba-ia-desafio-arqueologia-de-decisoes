# ADR-003: Isolamento das clínicas com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)
  - relates to [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md)

## Contexto

O sistema guardaria dados de saúde, sensíveis para a LGPD. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

## Opções consideradas

- **Um schema por clínica** (`clinica_<slug>`), com as mesmas tabelas em cada um (escolhida).
- **Banco único com coluna `clinica_id`.** Descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

Um banco por clínica não aparece na ata de 2019; só foi citado em 2022. **Needs Input:** falta saber se chegou a ser cogitado em 2019.

## Decisão

Cada clínica ganha um schema próprio no Postgres. O middleware identifica a clínica pelo usuário logado e troca o `search_path` da conexão. As migrations das tabelas da clínica ficam separadas e rodam em todos os schemas com `tenants:migrate`.

### Divergência entre as fontes

- `docs/ARQUITETURA.md` diz que o isolamento por schema "foi a orientação do advogado da empresa".
- A ata do kickoff diz que o advogado pediu isolamento forte, na medida do viável, e que o schema por clínica foi o que a reunião decidiu.

Adotei a ata: foi escrita no dia da reunião e separa a recomendação da decisão. O documento de arquitetura foi escrito depois (`fd9a487`, 2019-06-14) e resume as duas coisas em uma frase.

## Consequências

### Positivas

- Uma consulta sem filtro não enxergava outra clínica (`docs/ARQUITETURA.md`).
- No incidente de abril de 2022 não houve perda nem vazamento de dados (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Foi preciso criar e manter comandos próprios para migrar todos os schemas e criar clínicas (`797ec44`, `47031f4`).
- O tempo de migration crescia com o número de clínicas. Em 2022-04-12, o `tenants:migrate` passou por 380 schemas em cerca de 5h30.
- Durante o deploy, clínicas já migradas conviviam com outras sem a coluna nova, que recebiam erro 500.

## Evidências

- Commits: `3b304c1`, `7a4da6a` (schema e `search_path`), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção em 2022)
- Arquivos (removidos em `827b1b7`): `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`

O postmortem diz que os schemas eram migrados em ordem alfabética do slug. O código da época percorria `Tenant::orderBy('id')` (`app/Console/Commands/TenantsMigrate.php` em `827eee1`). Isso não muda a decisão, mas o rastro está errado nesse ponto.

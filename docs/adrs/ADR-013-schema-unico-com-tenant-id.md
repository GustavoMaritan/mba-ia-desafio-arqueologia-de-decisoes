# ADR-013: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-012](ADR-012-criptografia-de-campos-e-hash-do-cpf.md)
  - relates to [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md)

## Contexto

Em 2022-04-12, uma migration precisou passar por 380 schemas e levou cerca de 5h30. Nesse intervalo, clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`). A reunião de 2022-05-20 definiu os dois problemas a resolver: o tempo de migration cresce com o número de clínicas, e o deploy passa por um estado misto.

## Opções consideradas

- **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).
- **Manter um schema por clínica e migrar em paralelo.** Cairia para perto de 50 minutos, mas "não muda a natureza do problema".
- **Um banco por clínica.** Pioraria a migração e a gestão de conexões.
- **Schema único com Row Level Security.** Conflita com o pool de conexões, com risco de uma requisição herdar a clínica da anterior, e ninguém do time dominava RLS. Pode ser revisitada.

## Decisão

Todas as tabelas de clínica ficam no schema `public`, com `tenant_id`. A trait `BelongsToTenant` aplica um escopo global que filtra pela clínica e preenche o campo na criação. Um middleware identifica a clínica pelo usuário logado ou pelo dono do token. A mudança só começaria com a criptografia da [ADR-012](ADR-012-criptografia-de-campos-e-hash-do-cpf.md) em produção e os dados existentes convertidos em todos os schemas.

### Divergência entre as fontes

- **Economia:** em 2023-10-17, Helena escreveu que "a unificação do banco foi pra economizar no RDS", e Thiago confirmou que a conta caiu (`contexto/slack/geral.md`).
- **Deploy:** a ata de 2022-05-20 diz que a instância menor é efeito colateral e "**Não foi motivo da escolha**"; Rafael pediu para não vender a mudança como economia, "porque o motivo é o deploy".

Adotei a ata. Ela foi escrita no dia, por quem participou da decisão, e nega a economia de forma explícita. A mensagem de Helena é de 17 meses depois, e ela não estava na reunião. Thiago confirma a queda da conta, não que ela tenha sido o motivo.

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto.
- O `tenants:migrate` deixou de existir.
- O custo de infraestrutura caiu depois da mudança: "a conta caiu bastante depois disso" (Thiago, `contexto/slack/geral.md`, 2023-10-17).

### Negativas

- A separação física acabou. Uma consulta que fuja do escopo global pode trazer dados de outra clínica; a mitigação combinada foi ter testes de isolamento e revisão obrigatória de `withoutGlobalScopes` e `DB::table`.
- Foi preciso copiar os dados de todos os schemas numa janela de sábado, concluída com as contagens batendo (`contexto/slack/arquitetura.md`, 2022-06-27).
- A reescrita do `lembretes:enfileirar` introduziu um erro de fuso, e lembretes saíram 3 horas adiantados até novembro de 2022 (`contexto/slack/geral.md`, 2022-11-08; `81c9949`).

## Evidências

- Commits: `396964c` (escopo global), `e75b0d0` (middleware), `08fab1a` (`tenant_id`), `f60eb60` (cópia dos dados), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica), `9356b12` (clínica pelo dono do token)
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/geral.md`

A ata previa jobs carregando o `tenant_id` no payload. O código implementado leva só o id do agendamento (`app/Jobs/EnviarLembreteAgendamento.php`, desde `827b1b7`). **Needs Input:** falta saber por que mudou.

# ADR-007: API REST do app com versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira
- **Relações:**
  - depends on [ADR-002](ADR-002-monolito-laravel-com-blade.md)
  - relates to [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md)

## Contexto

O escopo do app do paciente foi fechado: ver horários livres, marcar, ver agendamentos e cancelar. O sistema só tinha telas em Blade. App de loja não pode ser forçado a atualizar: "tem paciente que vai ficar meses com a versão velha instalada" (`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

- **REST com a versão na URL, `/api/v1`** (escolhida).
- **Versão no cabeçalho.** Marcos perguntou se não seria mais correto. Descartada porque a URL é "mais fácil de enxergar no log e de rotear" e, no app, é só a URL base.
- **GraphQL.** O `docs/ARQUITETURA.md` de 2019 previa uma API GraphQL para o app. **Needs Input:** a conversa de 2021 não menciona GraphQL; falta saber por que o plano foi abandonado.

## Decisão

Expor uma API REST no próprio monólito, em `routes/api.php`, sob `/api/v1`. O contrato da v1 não quebra: mudança grande vira `/api/v2`, com a v1 viva até os pacientes atualizarem.

## Consequências

### Positivas

- A v1 entrou em produção em 2021-03-24 e continuou valendo no app 3.0: "não precisou de v2" (`contexto/slack/arquitetura.md`, 2023-08-01).
- Funcionalidades novas entraram na v1, como o reagendamento, por um campo opcional (`09c6423`).

### Negativas

- O contrato publicado precisa ser preservado. Se houver v2, as duas versões convivem.
- A API também respondeu erro 500 no deploy de abril de 2022, para as clínicas ainda não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Evidências

- Commits: `c1f87bc`, `5d1b376`, `b267361` (endpoints da v1), `09c6423` (reagendamento)
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`
- Rastros: `contexto/slack/arquitetura.md`, 2021-02-17, 2021-03-24 e 2023-08-01; `docs/ARQUITETURA.md`, "Próximos passos"

# ADR-002: Monólito em Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:**
  - relates to [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto

O MVP tinha três meses de prazo, considerado inegociável, para três clínicas parceiras. O time de desenvolvimento eram duas pessoas. As telas previstas eram formulários e listagens (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2).

## Opções consideradas

- **Monólito PHP/Laravel com telas renderizadas no servidor em Blade** (escolhida).
- **Back-end em Node com SPA em React.** Descartada porque "ninguém do time tem experiência real com essa combinação" e o prazo não comportava a curva de aprendizado. Rafael comentou que poderia fazer sentido rever se houvesse app ou front mais rico.

## Decisão

Construir a Horalis como um monólito Laravel, com telas em Blade e sem front-end separado. Motivos registrados na ata:

- o time dominava PHP e Laravel e já tinha entregado projetos assim;
- o prazo não deixava espaço para aprender stack nova nem manter dois projetos (API e front);
- as telas não pediam interface muito dinâmica.

O repositório começou em Laravel e perdeu o front-end do esqueleto um dia antes da reunião (`c5c258b`, `92b00f0`: "vamos de blade puro"). Esta ADR usa a data da ata, onde a decisão, o motivo e a alternativa estão registrados.

## Consequências

### Positivas

- MVP no ar para as três parceiras em 2019-07-01, dentro do prazo (`contexto/slack/arquitetura.md`).
- Sem build de JavaScript: o visual vem de `public/css/painel.css` (`docs/ARQUITETURA.md`).
- Quando o app do paciente chegou, a API entrou no mesmo monólito ([ADR-007](ADR-007-api-rest-versionada-na-url.md)).

### Negativas

- Como tudo era Blade, em 2021 não havia API pronta para o app: "vou precisar de uma API. hoje tudo é Blade, né?" (`contexto/slack/arquitetura.md`, 2021-02-17).
- **Needs Input:** as fontes não registram outros custos aceitos na época.

## Evidências

- Commits: `c5c258b` (projeto inicial em Laravel 5.8), `92b00f0` (remove o front-end do esqueleto), `5a498bb` (layout base do painel)
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`

O `docs/ARQUITETURA.md` de 2019 previa separar a agenda num microsserviço em 2020. Não há commit nem conversa que mostre isso acontecendo; no HEAD a agenda segue no monólito (`app/Agenda/Disponibilidade.php`).

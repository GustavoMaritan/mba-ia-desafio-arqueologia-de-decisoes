# ADR-008: Autenticação do app com tokens do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-007](ADR-007-api-rest-versionada-na-url.md)
  - relates to [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - relates to [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto

A API precisava autenticar pacientes no celular. Também precisava permitir derrubar o acesso quando o paciente perde o aparelho ou é bloqueado pela clínica (`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

- **Laravel Sanctum, com token opaco guardado no banco** (escolhida).
- **JWT com `tymon/jwt-auth`.** Beatriz já tinha usado. Descartada porque token stateless é difícil de revogar; com blacklist no cache ou token curto com refresh, "a gente reinventa sessão em cima de jwt".

## Decisão

Autenticar o app com Sanctum, um token por dispositivo. Revogar é apagar a linha do token. Pesou também ser "oficial do laravel, menos uma dependência de terceiro".

## Consequências

### Positivas

- Revogação simples, no banco.
- Uma dependência de terceiro a menos.

### Negativas

- O token fica no banco e passou a depender do modelo de tenancy. Em 2021 a tabela ficava no schema da clínica, e o app mandava o slug no login e no cabeçalho `X-Clinica` ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
- Na unificação dos schemas os tokens não foram copiados e os pacientes tiveram de entrar de novo (aviso no comando `app/Console/Commands/UnificarSchemas.php`, `f60eb60`). Depois dela, a clínica passou a sair do dono do token e o cabeçalho deixou de ser usado (`9356b12`, [ADR-013](ADR-013-schema-unico-com-tenant-id.md)).

## Evidências

- Commits: `4381c6b` (instala o Sanctum), `e75f608` (login por token), `9356b12` (clínica pelo dono do token)
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `config/sanctum.php`, `routes/api.php`
- Rastros: `contexto/slack/arquitetura.md`, 2021-02-17 e 2021-02-18

**Needs Input:** os tokens não expiram (`expiration` nulo em `config/sanctum.php`). Falta saber se foi escolha ou se ficou o padrão do pacote.

# HLD da Horalis

Retrato da arquitetura no estado atual do repositório, conferido no código. O que só aparece nos rastros (a infraestrutura de produção, por exemplo) está indicado como tal. O porquê das escolhas está nas [ADRs](adrs/README.md), e os diagramas, em [`docs/c4/`](c4/).

O `docs/ARQUITETURA.md` é de 2019 e descreve um sistema que mudou muito. Serve como história, não como referência do que existe hoje.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. Uma única instalação atende todas as clínicas (900 ativas em fevereiro de 2025, segundo `contexto/slack/geral.md`) e precisa:

- dar à equipe da clínica um painel web para agenda, pacientes, anexos e consulta da lista de espera;
- dar ao app do paciente uma API estável para ver horários, marcar, reagendar e cancelar;
- enviar lembretes de consulta sem travar o resto do sistema;
- manter os dados de cada clínica isolados, com CPF e notas clínicas criptografados.

**Needs Input:** as fontes não trazem metas de latência, disponibilidade ou volume.

## 2. Arquitetura geral

É um monólito Laravel 10 em PHP 8.2 ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)). A mesma imagem roda em três papéis: aplicação web, worker e scheduler. Em volta dele ficam nginx, PostgreSQL, Redis e um armazenamento S3.

```mermaid
flowchart LR
    equipe([Equipe da clínica]) --> nginx
    appmovel([App do paciente]) --> nginx
    nginx --> app[Aplicação<br/>PHP-FPM]
    app --> pg[(PostgreSQL)]
    app --> redis[(Redis)]
    app --> s3[(S3)]
    scheduler[Scheduler] --> pg
    scheduler --> redis
    redis --> worker[Worker]
    worker --> pg
    worker --> wpp[WhatsApp Cloud API]
    worker --> sms[Twilio]
```

| Nível | Diagrama |
|---|---|
| C1, contexto | [`horalis-c1.puml`](c4/horalis-c1.puml) |
| C2, containers | [`horalis-c2.puml`](c4/horalis-c2.puml) |
| C3, componentes da aplicação | [`horalis-c3.puml`](c4/horalis-c3.puml) |

### Onde roda

- **Desenvolvimento:** `docker-compose.yml`, com sete serviços. O S3 é simulado pelo S3Mock e os canais de lembrete usam o driver `log`.
- **Produção:** AWS, com RDS, ElastiCache e S3 ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)). O postmortem de 2022 cita duas instâncias da aplicação atrás de um balanceador e um contêiner de worker. No código do HEAD, a aplicação não confia em nenhum proxy (`app/Http/Middleware/TrustProxies.php`): a configuração feita em `69b2887` saiu em `40d1dc9`.
- **Needs Input:** não há infraestrutura como código nem pipeline de deploy no repositório. Falta confirmar o número atual de instâncias, se o balanceador segue como em 2022 e como o scheduler roda em produção. Por isso o C2 cita o balanceador na relação de entrada, e não como contêiner do repositório.

## 3. Componentes

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| nginx | nginx 1.27 | Serve `public/` e repassa o resto por FastCGI |
| app | PHP-FPM 8.2, Laravel 10 | Painel em Blade e API `/api/v1` |
| worker | `queue:work redis` | Filas `notificacoes` e `default` |
| scheduler | `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição |
| postgres | PostgreSQL 16 | Banco relacional ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)) |
| redis | Redis 7 | Filas ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado.md)), sessões ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)), cache e travas |
| s3 | Amazon S3 | Anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |

### Componentes da aplicação

| Componente | Onde | Papel |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Agenda, agendamentos, pacientes, profissionais, lista de espera e anexos |
| API v1 | `app/Http/Controllers/Api/V1/` | Login, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica e filtra as consultas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados |
| Lembretes | `app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php` | Canais e envio ([ADR-005](adrs/ADR-005-interface-canal-lembrete.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL pré-assinada |
| Criptografia | `app/Criptografia/HashCpf.php` e casts dos modelos | Hash do CPF e campos criptografados ([ADR-012](adrs/ADR-012-criptografia-de-campos-e-hash-do-cpf.md)) |
| Eventos de status | `app/Events/`, `app/Listeners/` | Registra a mudança no log e marca a lista de espera, de forma síncrona |

Integrações externas: WhatsApp Cloud API ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)), Twilio ([ADR-006](adrs/ADR-006-sms-via-twilio-para-lembretes.md)) e Sentry.

## 4. Fluxo de requisição

### Painel

1. O nginx repassa a requisição ao PHP-FPM.
2. O middleware `auth` valida a sessão, guardada no Redis.
3. O middleware `tenant` pega a clínica do usuário e a define no `TenantContext`.
4. O controller usa os modelos. O `TenantScope` acrescenta `tenant_id` a cada consulta.
5. A resposta é HTML renderizado em Blade.

### Marcação pelo app

```mermaid
sequenceDiagram
    participant App as App do paciente
    participant API as API v1
    participant T as IdentificarTenant
    participant D as Disponibilidade
    participant DB as PostgreSQL

    App->>API: POST /api/v1/agendamentos (Bearer token)
    API->>DB: Sanctum valida o token
    API->>T: define a clínica do dono do token
    API->>DB: abre transação e trava o profissional
    API->>D: há conflito?
    alt horário ocupado
        API-->>App: 409
    else fora da agenda
        API-->>App: 422
    else livre
        API->>DB: cria o agendamento e cancela o anterior, se for reagendamento
        API-->>App: 201
    end
```

### Lembrete

1. A cada 10 minutos, o scheduler busca, clínica por clínica e no fuso dela, as consultas agendadas ou confirmadas das próximas 24 horas que ainda não tiveram lembrete.
2. Para cada uma, grava uma trava de uma hora no cache e despacha um job na fila `notificacoes`.
3. O worker monta a mensagem e chama a cadeia de canais: WhatsApp para quem aceitou, SMS se não houver aceite ou se o WhatsApp falhar.
4. Com o envio aceito, grava `lembrete_enviado_em`. Se todos os canais falharem, o job é tentado até três vezes.

### Download de anexo

O painel confere a clínica, gera uma URL do S3 válida por 10 minutos e redireciona. O navegador baixa direto do bucket.

## 5. Modelo de dados

Tudo fica no schema `public`. As tabelas da clínica têm `tenant_id`.

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ pacientes : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    tenants ||--o{ disponibilidades : tem
    tenants ||--o{ bloqueios : tem
    tenants ||--o{ agendamentos : tem
    tenants ||--o{ anexos : tem
    tenants ||--o{ lista_espera : tem
    profissionais ||--o{ disponibilidades : atende_em
    profissionais |o--o{ bloqueios : bloqueia
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : atende
    servicos ||--o{ agendamentos : define
    agendamentos ||--o{ anexos : guarda
    pacientes ||--o{ lista_espera : aguarda
    profissionais |o--o{ lista_espera : desejado
    servicos |o--o{ lista_espera : desejado
    pacientes ||--o{ personal_access_tokens : autentica
```

| Tabela | Pontos importantes |
|---|---|
| `tenants` | Clínica, com `slug` e `timezone` |
| `users` | Equipe da clínica, com `papel` (admin, recepção ou profissional) |
| `pacientes` | `cpf` criptografado, `cpf_hash` indexado, `senha` do app, `aceita_whatsapp`; e-mail único por clínica |
| `agendamentos` | `inicio`, `fim`, `status`, `notas_clinicas` criptografadas, `convenio`, `link_teleconsulta`, `lembrete_enviado_em` |
| `bloqueios` | Sem profissional, vale para a clínica inteira |
| `anexos` | Metadados; o arquivo fica no S3, em `tenants/{clínica}/agendamentos/{id}/` |
| `lista_espera` | Data desejada, profissional e serviço opcionais, `avisado_em` |
| `personal_access_tokens` | Tokens do Sanctum, sem `tenant_id`; a clínica vem do paciente dono |
| `failed_jobs` | Jobs que esgotaram as tentativas |

Os status de um agendamento são agendado, confirmado, cancelado, faltou e realizado. `inicio` e `fim` são gravados no horário local, sem fuso.

## 6. Interfaces públicas

### API do app ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md))

| Método e rota | Uso |
|---|---|
| `POST /api/v1/auth/token` | Login com e-mail, senha e slug da clínica; devolve o token |
| `GET /api/v1/horarios` | Horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Marca ou reagenda, com `reagendar_de` |
| `DELETE /api/v1/agendamentos/{id}` | Cancela |

Com exceção do login, todas exigem o token do Sanctum no cabeçalho `Authorization` ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)).

### Outras

- **Painel:** rotas em `routes/web.php`, com login por sessão.
- **Health check:** `GET /health`, resposta fixa.
- **Linha de comando:** `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar`.

## 7. Escalabilidade

- **Aplicação sem estado local.** Anexos no S3 e sessões no Redis permitem mais de uma instância atrás do balanceador.
- **Envio fora da requisição.** Os lembretes passam pela fila, e o worker pode ser escalado separado da aplicação.
- **Migration única.** Com o schema único, o tempo de migration não cresce mais com o número de clínicas.
- **Limites conhecidos:** Postgres e Redis são compartilhados por todas as clínicas, e a busca de pacientes por nome usa `ilike` com curinga dos dois lados.

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id`, com testes em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` criptografados pela aplicação. A busca por CPF usa HMAC-SHA256 com `CPF_HASH_KEY`.
- **Autenticação:** sessão e proteção CSRF no painel; tokens opacos e revogáveis na API.
- **Anexos:** bucket privado e download só por URL temporária. Upload limitado a 10 MB e aos tipos pdf, jpg, png e txt.
- **Limite de requisições:** 60 por minuto na API, por usuário ou IP (veja o risco do balanceador na seção 10).

## 9. Observabilidade

- **Erros:** exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php`). O rastreamento de desempenho vem desligado no `.env.example`.
- **Logs:** saída padrão do contêiner (`LOG_CHANNEL=stderr`). São registradas as mudanças de status, os avisos da lista de espera e as falhas de canal de lembrete.
- **Jobs:** os que esgotam as tentativas ficam em `failed_jobs`.
- **Saúde:** `/health` confirma que o PHP responde, mas não testa banco nem Redis.
- **Needs Input:** não há métricas no código. Falta saber se existem painéis ou alertas na AWS.

## 10. Riscos

Todos conferidos no código. Nenhum foi corrigido, por estar fora do escopo deste trabalho.

### Isolamento e dados sensíveis

| Risco | Onde | Efeito |
|---|---|---|
| O escopo de clínica só filtra quando há clínica definida | `app/Tenancy/TenantScope.php` | Em jobs, comandos ou rotas sem o middleware `tenant`, a consulta enxerga todas as clínicas. Hoje os comandos de lembrete e de faltas filtram à mão |
| `tenant_id` aceita nulo nas sete tabelas alteradas na unificação | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | O banco não impede um registro sem clínica |
| O papel do usuário não restringe nada | `app/Models/User.php`, `routes/web.php` | Recepção, profissional e admin têm o mesmo acesso |
| Tokens do app não expiram, e não há rota de logout | `config/sanctum.php`, `routes/api.php` | Um token vazado vale até alguém apagá-lo no banco |
| O driver `log` grava telefone e mensagem em texto claro | `app/Lembretes/Canais/LogCanal.php` | Dado pessoal no log, se usado fora do desenvolvimento |

### Lembretes

| Risco | Onde | Efeito |
|---|---|---|
| Sem a variável de driver, os canais usam `log` | `config/lembretes.php` | Uma configuração esquecida em produção marcaria lembretes como enviados sem enviar |
| O envio acontece antes de gravar `lembrete_enviado_em` | `app/Jobs/EnviarLembreteAgendamento.php` | Se o worker cair entre os dois passos, o paciente recebe de novo |
| Paciente sem telefone não tem canal | `app/Lembretes/Canais/` | O job falha até esgotar as tentativas e volta a ser enfileirado |

### Agenda

| Risco | Onde | Efeito |
|---|---|---|
| O painel verifica conflito sem travar o profissional, diferente da API | `app/Http/Controllers/AgendamentoController.php` | Duas marcações simultâneas podem ocupar o mesmo horário |
| Reativar um agendamento cancelado não verifica conflito | `app/Models/Agendamento.php` | Pode sobrepor outro agendamento |
| Os feriados móveis param em 2020 | `config/feriados.php` | Carnaval, Sexta-feira Santa e Corpus Christi não bloqueiam a agenda |
| A lista de espera é marcada como avisada, mas ninguém é avisado | `app/Listeners/AvisarListaEspera.php` | O listener só grava `avisado_em` e um log |
| Não há tela nem rota para entrar na lista de espera | `routes/web.php`, `database/seeders/ClinicaBemEstarSeeder.php` | O painel só lista; no repositório, apenas o seed cria entradas |

### Operação

| Risco | Onde | Efeito |
|---|---|---|
| A aplicação não confia no balanceador | `app/Http/Middleware/TrustProxies.php`, `app/Providers/RouteServiceProvider.php` | Atrás dele, o IP visto pode ser o do proxy: logins do app, ainda sem usuário, dividiriam o mesmo limite de 60 por minuto. O HTTPS informado pelo balanceador também é ignorado |
| Fila, sessão e cache no mesmo Redis | `config/database.php` | Uma queda derruba o painel e os lembretes ao mesmo tempo |
| A tela de novo agendamento carrega todos os pacientes da clínica | `app/Http/Controllers/AgendamentoController.php` | Fica lenta em clínicas grandes; a maior tinha cerca de 30 mil pacientes em 2023 |
| Não há rotina para trocar as chaves de criptografia | `app/Models/Paciente.php`, `app/Criptografia/HashCpf.php` | Trocar `APP_KEY` ou `CPF_HASH_KEY` sem converter os dados impede ler ou buscar CPF |
| `docs/ARQUITETURA.md` descreve o sistema de 2019 | `docs/ARQUITETURA.md` | Pessoas e agentes de IA podem tomar como atual o que já mudou |

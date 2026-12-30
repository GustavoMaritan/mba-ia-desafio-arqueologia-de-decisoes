# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto

Os anexos ficavam no disco local, em `storage/app/anexos`. Com a segunda instância atrás do balanceador, "upload caiu numa instância e o download na outra": exames davam 404 de forma intermitente. A segunda instância foi retirada até resolver (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

- **S3, com download por URL pré-assinada de curta duração** (escolhida).
- **Needs Input:** a conversa vai direto ao S3. Falta saber se disco compartilhado ou outra saída foi avaliada. Voltar a uma instância só foi medida temporária.

## Decisão

Guardar os anexos num bucket S3 privado e entregar o download por `temporaryUrl`, com expiração em poucos minutos: "o arquivo nunca fica público". O bucket tem bloqueio de acesso público e criptografia, e a role da aplicação só faz put e get nele. No código, a URL vale 10 minutos.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador, com upload e download testados alternando entre elas (2021-08-18).
- O arquivo não fica público e o acesso expira.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos e atualizar os caminhos no banco, com um comando próprio (`220dd2e`).
- O ambiente de desenvolvimento ganhou mais um serviço, um S3 local (`72295a3`).

## Evidências

- Commits: `72295a3` (disco S3), `1eec607` (upload e URL temporária), `220dd2e` (cópia dos arquivos), `d7a7363` (remove o comando depois de usado)
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`
- Rastros: `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-19

# ADR-006: SMS via Twilio para os lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte
- **Relações:**
  - amended by [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)
  - depends on [ADR-005](ADR-005-interface-canal-lembrete.md)

## Contexto

Helena conversou com seis clínicas e todas disseram que o paciente não lê e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020 (`contexto/slack/arquitetura.md`, 2020-03-10).

## Opções consideradas

- **SMS por provedor externo, com o Twilio** (escolhida).
- **Continuar no e-mail, melhorando texto e horário** (24h e 2h antes). Descartada: "o paciente não abre o e-mail, não é questão de horário".
- **WhatsApp.** Pedido por muitas clínicas, mas "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido".

**Needs Input:** as fontes não citam outro provedor de SMS. Falta saber se o Twilio foi comparado com algum.

## Decisão

Enviar os lembretes por SMS pelo Twilio, escolhido por ter "API simples" e "número brasileiro". O SMS passou a ser o canal padrão de todas as clínicas (`ecca671`).

Desde 2023-09-12 o SMS deixou de ser o canal principal e ficou como fallback do WhatsApp ([ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)). O Twilio continua em uso, por isso o status segue Accepted.

## Consequências

### Positivas

- Foi rápido: da decisão à produção nas três parceiras, seis dias (`contexto/slack/arquitetura.md`, 2020-03-16).

### Negativas

- Em 2023, Rafael avaliou o SMS como "caro por mensagem" e menos lido que o WhatsApp (`contexto/slack/geral.md`, 2023-09-12).
- A entrega depende da estabilidade do provedor: em 2024-03-11 o Twilio deu timeout e jobs ficaram presos (`contexto/slack/arquitetura.md`, 2024-03-12).

## Evidências

- Commits: `8aad430` (canal de SMS), `ecca671` (SMS como padrão), `13eb367` (telefone sem DDD)
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`
- Rastros: `contexto/slack/arquitetura.md`, 2020-03-10 a 2020-03-16

O canal de e-mail deixou de ser usado e foi apagado em 2023 (`5b4aca3`). **Needs Input:** nenhuma fonte explica por que ele não ficou como alternativa para paciente sem telefone.

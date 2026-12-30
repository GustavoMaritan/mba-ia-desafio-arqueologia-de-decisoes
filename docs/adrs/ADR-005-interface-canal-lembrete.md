# ADR-005: Interface CanalLembrete para os canais de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md)
  - relates to [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto

Os lembretes só saíam por e-mail e as clínicas pediam SMS. Helena avisou que o WhatsApp viria um dia: "deixa preparado" (`contexto/slack/arquitetura.md`, 2020-03-10). O envio era feito dentro do job criado na [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md).

## Opções consideradas

- **Interface `CanalLembrete`, com uma implementação por canal** (escolhida).
- **Job chamando o provedor direto.** Descartada na conversa: "então o job não chama o Twilio direto".

Sobre quem escolhe o canal, Juliana perguntou se seria a clínica, nas configurações. Ficou "por enquanto simples: um canal pra todo mundo, configurado no .env".

## Decisão

O job depende só da interface `CanalLembrete`, que recebe o paciente e a mensagem. E-mail vira uma implementação, SMS outra, e o canal em uso vem de configuração.

A escolha do SMS como canal é outra decisão, registrada na [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md).

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação: "quase não mexemos no job" e "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12).
- A mesma interface acomodou o canal de log para desenvolvimento (`8e6ba6a`) e a cadeia com fallback (`16d93d2`).

### Negativas

- O canal era igual para todas as clínicas; a escolha por clínica ficou de fora.
- A interface precisou crescer em 2023: ganhou o método `aceita`, para a cadeia saber se o canal serve para aquele paciente (`16d93d2`).

## Evidências

- Commits: `850b301` (interface e canal de e-mail), `ecca671` (canal pelo ambiente), `16d93d2` (método `aceita` e fallback)
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`
- Rastros: `contexto/slack/arquitetura.md`, 2020-03-10

# ADR-014: WhatsApp pela Cloud API como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima; Needs Input (as fontes não dizem quem mais decidiu)
- **Relações:**
  - amends [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md)
  - depends on [ADR-005](ADR-005-interface-canal-lembrete.md)

## Contexto

As clínicas pediam WhatsApp desde 2020. Num piloto com 40 clínicas, em julho e agosto de 2023, as faltas caíram de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12).

## Opções consideradas

- **WhatsApp direto na Cloud API da Meta, com SMS de fallback** (escolhida).
- **Continuar só com SMS.** Descartada: "é caro por mensagem e paciente lê muito menos que whatsapp".
- **WhatsApp por um BSP.** Dois foram avaliados. Descartados porque cobram por cima do preço da Meta e seriam "mais um intermediário guardando dado de paciente".

## Decisão

O WhatsApp passa a ser o canal principal dos lembretes em todas as clínicas, com chamada direta à Cloud API da Meta. Só recebe quem tem `aceita_whatsapp` marcado. Sem aceite, ou se o envio falhar, sai SMS pelo Twilio.

Isso emenda a [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md): o SMS deixa de ser o canal principal e continua em uso como fallback.

Canal, provedor e fallback ficam numa ADR só porque foram anunciados juntos, em 2023-09-12, e o `16d93d2` ativa o conjunto de uma vez.

## Consequências

### Positivas

- Queda de faltas medida no piloto, de 18% para 11%.
- Integração simples: template aprovado na Meta e uma chamada HTTP por lembrete.
- Entrou pela interface da [ADR-005](ADR-005-interface-canal-lembrete.md), quase sem mexer no job.

### Negativas

- Depende do aceite do paciente, marcado no cadastro do painel. O aceite pelo app ficou para depois.
- São dois provedores externos para manter, Meta e Twilio.

## Evidências

- Commits: `174d1ba` (canal WhatsApp), `e1dc55f` (aceite do paciente), `16d93d2` (canal principal com fallback), `0e38e8f` (testes)
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`
- Rastros: `contexto/slack/geral.md`, 2023-09-12

**Needs Input:** o piloto é de julho e agosto, mas o primeiro commit do canal é de 2023-09-05. Falta saber com que código o piloto rodou.

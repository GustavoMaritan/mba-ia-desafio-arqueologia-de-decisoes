# ADR-012: Criptografia de CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)
- **Relações:**
  - relates to [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto

A equipe avaliava guardar os dados de todas as clínicas juntos. Consultada, a DPO respondeu em 2022-05-03 que isso não é proibido pela LGPD, mas tira a proteção que a separação dava "de graça" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

- **Criptografia em nível de campo, pela aplicação, com hash do CPF para busca** (escolhida).
- **Só a criptografia em repouso do banco gerenciado**, que já estava ativa. Insuficiente, segundo a DPO: protege contra roubo de disco ou backup, não contra quem tem acesso ao banco nem contra uma consulta mal escrita.
- **Unificar antes e criptografar depois, ou as duas coisas ao mesmo tempo.** Não recomendado pela DPO.

## Decisão

Gravar `cpf` e `notas_clinicas` já criptografados pela aplicação, com o cast `encrypted` do Laravel. Ao lado do CPF, guardar `cpf_hash`, um HMAC-SHA256 com chave própria, para a recepção continuar buscando por CPF. As chaves ficam fora do banco.

Rafael aceitou a orientação em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação".

## Consequências

### Positivas

- Quem consulta a tabela diretamente não lê CPF nem notas clínicas.
- A busca por CPF continuou funcionando, pela comparação do hash.
- Atendeu à parte de código da condição para unificar os schemas ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)). A conversão dos dados está em aberto, ao fim desta ADR.

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente; a busca exige o número completo.
- A aplicação passou a guardar mais uma chave, `CPF_HASH_KEY`.
- Os dados existentes precisaram ser convertidos, com um comando próprio (`1896d92`).

## Evidências

- Commits: `1be1d22` (casts), `98ff77d` (`cpf_hash` e busca), `1896d92` (conversão), `0b019de` (testes)
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`

**Needs Input:** a ata de 2022-05-20 deixou em aberto confirmar que a conversão rodou em todos os schemas, com prazo em 2022-05-27. Nenhuma fonte registra essa confirmação.

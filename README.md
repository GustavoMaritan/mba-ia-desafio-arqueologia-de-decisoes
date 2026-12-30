# Arqueologia de decisões da Horalis

Reconstrução das decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas, a partir do código, do histórico do git e do que sobrou de atas, e-mails e conversas. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

A regra que segui: afirmação sem fonte não entra. Quando a fonte não responde, o texto diz `Needs Input` e o que falta saber.

## Por onde ler

1. [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo, grafo de relações e o que ficou sem ADR.
2. [`docs/adrs/`](docs/adrs/): as 14 ADRs. Se for ler só três, a [003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md), a [012](docs/adrs/ADR-012-criptografia-de-campos-e-hash-do-cpf.md) e a [013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md) contam a maior virada do sistema.
3. [`docs/HLD.md`](docs/HLD.md): a arquitetura de hoje e os riscos que encontrei.
4. [`docs/c4/`](docs/c4/): diagramas [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml), em PlantUML.

O `docs/ARQUITETURA.md` é de 2019. Vale como fonte histórica, não como descrição do sistema atual.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code, sessão principal | Ler as fontes, abrir diffs, escrever ADRs, HLD e diagramas |
| Claude Code, agente de mapeamento | Listar as decisões sem ver a minha lista, para comparar |
| Claude Code, agente de auditoria | Tentar reprovar a entrega, com os critérios de aceite na mão |
| Script em Python | Conferir hashes, caminhos, links, datas, relações e o diagrama do índice |
| PlantUML 1.2026.10, em Docker | Compilar os diagramas com `-checkonly` |

Não usei os plugins do curso. O gerador de ADRs usa um formato diferente do pedido, e preferi escrever direto no formato final.

## Como o trabalho andou

1. **Rastros primeiro.** Comecei pelo `contexto/LEIA-ME.md`, que avisa que o material é incompleto e que as pessoas falam de memória. Depois vieram atas, e-mail, Slack, `docs/ARQUITETURA.md` e postmortem.
2. **Histórico inteiro.** Li o `git log` completo e abri os diffs dos commits candidatos. O histórico deu o quê e o quando; os rastros, o porquê.
3. **Código do HEAD.** Li o código para separar o que ainda vale do que já saiu.
4. **Lista de decisões.** Cruzei a minha lista com a do agente de mapeamento e passei cada candidato pela regra dos 3 Es.
5. **ADRs, índice, C4 e HLD**, nessa ordem. Compilei os diagramas assim que os três níveis ficaram prontos.
6. **Auditoria.** O segundo agente revisou tudo contra as fontes. Conferi os achados, corrigi e rodei as verificações de novo.

O script de conferência também foi testado: numa cópia, plantei hash trocado, caminho inventado, data errada e relação sem volta, e ele acusou todos.

## Prompts

Mapeamento das decisões:

```text
Você é um arqueólogo de decisões. Mapeie as decisões arquiteturais da Horalis de 2019 a 2025
usando só três fontes: o código (HEAD e commits antigos), o git log e os rastros (contexto/,
docs/ARQUITETURA.md, docs/postmortems/). Comece por contexto/LEIA-ME.md.

Para cada decisão candidata devolva:
1. título curto e se ainda vale no HEAD;
2. data da decisão e de qual commit ou rastro (com data) ela saiu;
3. o porquê, com citação literal curta e o arquivo de onde saiu. Se nenhuma fonte disser o porquê
   ou as alternativas, escreva Needs Input e diga o que falta. Não complete com o que parece razoável;
4. hashes que a implementam e, se for o caso, o que a desfez;
5. relação com outras (substitui, emenda, depende);
6. divergência entre fontes sobre motivo, data ou fato, inclusive rastro que contradiz o código.

Depois, uma segunda lista: candidatos que NÃO merecem ADR pela regra dos 3 Es (estrutural,
evidente, estável), com evidência e qual E falha.

Uma decisão por item, nada de juntar duas.
```

Auditoria da entrega (trecho):

```text
Você é o avaliador e quer reprovar esta entrega. As únicas fontes válidas são o código, o histórico
do git e os rastros.

Para cada ADR, para o HLD e para cada diagrama, verifique afirmação por afirmação:
- toda citação entre aspas existe literalmente na fonte indicada?
- todo motivo, alternativa e consequência tem fonte, ou é inferência disfarçada de fato?
- o commit citado faz mesmo o que o texto diz (abra o diff)?
- onde o texto diz Needs Input, a fonte realmente não responde?
- o HLD e o C4 descrevem o HEAD, sem nada removido e sem faltar container?
- alguma ADR junta duas decisões ou não deveria existir pela regra dos 3 Es?

Não elogie. Devolva só problemas, do mais grave ao mais leve, com evidência e correção proposta.
Separe "erro comprovado" de "discutível".
```

## Erros da IA

| O que a IA afirmou | O que denunciou o erro | Correção |
|---|---|---|
| O HLD dizia que a aplicação "confia em qualquer proxy". | No HEAD, `app/Http/Middleware/TrustProxies.php` tem `$proxies` sem valor. O `'*'` entrou em `69b2887` e saiu em `40d1dc9`. A IA descreveu 2021 como se fosse hoje. | Texto corrigido, ressalva na [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-aws.md) e risco novo no HLD. |
| O canal de log dos lembretes teria vindo no commit `7be1f5e`. | O hash existe, então a checagem automática passou. O diff mostra navegação entre dias na agenda. | Trocado por `8e6ba6a`, que cria o `LogCanal`. |
| O teste com Meilisearch deveria virar ADR, como decisão rejeitada. | Em `contexto/slack/geral.md` (2023-05-09), "é teste. duas semanas e a gente decide". Três reverts (`a9de541`, `307e564`, `c99efbb`) apagaram tudo. | Foi para a lista dos avaliados sem ADR: não é estável nem evidente. |
| A criptografia "cumpriu a condição" para unificar os schemas. | A ata de 2022-05-20 também exige converter os dados em todos os schemas, e nenhuma fonte confirma que isso terminou. | A [ADR-012](docs/adrs/ADR-012-criptografia-de-campos-e-hash-do-cpf.md) separa o que foi feito do que é `Needs Input`. |
| No C3, a requisição passava pela identificação da clínica antes da autenticação. | As rotas usam `['auth', 'tenant']`, e o middleware da clínica depende do usuário autenticado (`routes/web.php`). | Diagrama refeito: autenticação, depois clínica. |

O segundo caso foi o que mais me ensinou: um hash válido não prova nada se ninguém abrir o commit.

As fontes também erram. O postmortem diz que os schemas eram migrados em ordem alfabética, e o código da época ordenava por `id`. Não corrigi os rastros; registrei a diferença na [ADR-003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md).

## Conferindo

```bash
# o último commit do base é ancestral da main
git merge-base --is-ancestor 683762f main && echo ok

# nada mudou fora do que o desafio permite (não deve listar nada)
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# os diagramas compilam
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

---
title: "Check point Modernização "
date: 2026-10-28
datetime_madrid: "2026-10-28 13:32"
datetime_brt: "2026-10-28 09:32"
source: notion-meeting-notes
notion_page_id: 407ed3be185b8120a8f6cc5ec1aff8e0
notion_url: "https://app.notion.com/p/407ed3be185b8120a8f6cc5ec1aff8e0"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: false
transcript_words: 0
raw: _raw/reunioes/2026-10-28_check-point-modernizacao/notion-c1aff8e0.md
raw_id: reu-2026-10-28-check-point-modernizacao-3
---

# Check point Modernização 

## Resumo

<p>
### Tarefas

- [ ] Avaliar se vale a pena investigar o comportamento na esteira antiga (até o fallback), considerando que a solução deveria existir no próximo mês

### Progresso

- Discussão sobre agrupamento de informações por grupos (ex: nome completo, data de nascimento, telefone, e-mail) para simplificar o controle de execução
  - A ideia é que qualquer edição dentro de um grupo de interesse dispare a execução, sem necessidade de controlar campo a campo
- Foi levantado que controlar campo a campo pode ser prejudicial ao fluxo
- O dado de placa do carro está fora da entidade <code>person</code> (está em <code>asset</code>); os demais dados estão separados corretamente
- Foi discutido que o estado de segurança da pessoa é uma informação essencial em todos os casos, mesmo que não seja usada na política

### Bloqueios

- O percentual de conversão esperado não está sendo atingido, o que compromete os números
- Dúvida em aberto: vale a pena o esforço de investigação na esteira antiga se o impacto for apenas nela e não nas duas esteiras?
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Mulher.

É, eu ia ser um pouco... eu ia sugerir outra opção, mas ninguém vai gostar desse.

Resolve tudo.

Toda a prioridade, né?

É, porque isso aí compromete o número do percentual, né, ou seja, não chega no percentual de conversão que a gente deveria, né?

Explodi? Explodi. Como assim explodi? Não deveria tá? Explodi. Não, não. É, não pode escolher, essa informação é importante em todos os casos, sabe? Pode não ser usada na política, mas saber o estado de segurança da pessoa é essencial.

A gente pode improvisar pelo grupo, né, aí talvez, né, tipo, assim, nome completo, data de nascimento, telefone, e-mail, poderia ser um grupo, né. Porque é o que toca a análise de informalização, ou seja, ali na primeira etapa, né? E interesse, né? Qualquer informação é interesse. Na verdade, eu não preciso me preocupar se editei o bairro ou não, né? Ou seja, editei qualquer coisa no interesse, executo, né?

Novamente, né? E é assim que a gente vai fazendo. A gente tem grupos de informação de pessoas aí que dá pra seguir nessa linha, né? Mais simples, né? É simples.

Sim, sim, porque se a gente fica controlando campo a campo, eu acho que esse controlar campo a campo pode ser ruim, né?

É, que o único aí que tá fora de person é o placa do carro, né, que tá em asset. O resto é... separado isso.

Isso é o que eu acho, se vale a pena a gente investigar tanto assim na história antiga até o fallback. O negócio deveria existir no próximo mês quase. Então, sei lá, não sei o quanto que vale, eu acho que vale entender o que impacta talvez as duas esteiras, né? Mas se impacta só a antiga, sei lá, não sei se vale a pena o esforço, né? De investigação, robô-chute, de tudo isso.
</p>

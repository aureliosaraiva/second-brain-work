---
title: Eduardo / Aurelio
date: 2026-10-19
datetime_madrid: "2026-10-19 13:28"
datetime_brt: "2026-10-19 08:28"
source: notion-meeting-notes
notion_page_id: 3feed3be185b81c5a23beff734978d7e
notion_url: "https://app.notion.com/p/3feed3be185b81c5a23beff734978d7e"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 1720
raw: _raw/reunioes/2026-10-19_eduardo-aurelio/notion-34978d7e.md
raw_id: reu-2026-10-19-eduardo-aurelio
---

# Eduardo / Aurelio

## Resumo

### Action Items
- [ ] Aurelio conversar com Maria para explicar o ponto do motor de decisão e alinhar a priorização no time de decisão
- [ ] Avaliar o esforço necessário para adicionar uma nova política dentro do motor de decisão
- [ ] Levar as possibilidades de movimentação de time para o Ricardo
- [ ] Aurelio verificar resposta da Maria e avisar José
### Motor de Decisão
- Discussão sobre como implementar uma solução que funcione como uma política do Crivo, mas executada por um agente
- Consenso de que a identificação da decisão deve ser **única e centralizada**, servindo como referência para integrações e consumo pelos times
- Correção de nomenclatura: o que estava sendo chamado de "agente de back-office" é, na verdade, um **motor de decisão** - os dois temas não têm relação
- Ponto crítico é a **camada pública de integração**; a complexidade interna pode ser tratada como débito técnico temporário, servindo de ponte até uma solução definitiva
- Posição firme de que a passagem pelo processo **não é uma opção**, e sim obrigatória; a conversa deve focar em como encurtar o tempo e simplificar o processo
### Prazo e Qualidade de Entrega
- Questionamento sobre a urgência de entrega na semana seguinte: não há justificativa de negócio clara (ex: aumento de 10% em conversão)
- Posição de insistir em **fazer do jeito certo**, já que o time está escalando e não fazendo uma POC
- Crítica ao momento em que foi proposta a criação de uma nova aplicação dentro do contexto existente sem um planejamento adequado
### Calculadora e Renomeação (Price → Offers)
- Dúvida sobre viabilidade de unificar a calculadora dentro do prazo atual; a unificação exige substituição em todas as chamadas de serviços e validação de que nenhum cálculo foi alterado
- Risco de associar a unificação da calculadora com outra iniciativa em paralelo
- Problema de nomenclatura: se a **calculadora de serviços** for levada para dentro do serviço *Price*, o nome *Price* não pode mais ser renomeado para *Offers*, pois a calculadora abrange muito mais do que ofertas (inclui cálculos pós-originação)
- Sugestão de que *Price* deveria centralizar **todos os cálculos matemáticos** (oferta e pós-originação) e ter um nome mais genérico
### Reorganização de Times (discussão informal)
- Proposta ainda não formalizada (Ricardo não foi consultado) de movimentar José para liderar a **modernização de originação**, especialmente home
- Jonathan (atualmente focado em modernização de insurance) poderia migrar para **pós-originação** após concluir a entrega atual, para ampliar o contexto na Creditas
- Aurelio pretende se aprofundar em **pós-originação** (SCD, bank, funding) — área historicamente negligenciada na Creditas
- Com José assumindo mais da originação, Aurelio conseguiria se afastar do dia a dia da área, dado o alinhamento técnico entre os dois

## Transcrição

E aí tá.
Beleza? Tamo junto, tá?
Tá meio baixo o volume. Falou.
Ah, sim. Bom, foi muito bom. Muito, muito bom.
Qual que é a complexidade pra gente passar pelo desisto nesse ponto aí? Tipo, fazer como se fosse uma política da crivo, só que na verdade quem executa é o agente.
Tchau.
É que eu entendo que talvez o... é que o pessoal, por exemplo, na conversa que eu tive com o Malvado ali, eles estavam querendo, por exemplo, identificar do Único, né? Estudou de Bagdado, servindo de Cáfrica para fazer comunicação. E eu entendo que, cara, deveria ser, a identificação da decisão deveria ser única e indecisa, né?
com os dados para ser consultado, e até as integrações para que os times consigam consumir também, e é isso aí. Esse é o maior ponto aí, tem que mexer em...
Um beijo grande e um abraço.
Cara, é assim, a minha... eu tentaria a gente insistir e a gente fazer para o tamanho certo. Sabe, cara, assim, a gente não tem um prazo, cara, pra entregar esse negócio na semana que vem. Cara, não existe isso. Cara... Não faz nenhum sentido o prazo que eles têm.
Tipo, se a desentrega de semana que vem não é uma entrega que vai aumentar 10% a conversão do negócio. Assim, de onde mora para onde fica, não faz sentido. Então eu acho que a gente deveria insistir em... e fazer da maneira certa cara, porque a gente tá escalando, a gente não tá fazendo uma POC
Eu já estava ciente do caos que já estava lá dentro, eu tinha acompanhado lá o área, mas assim, já estava validando, estava testando, experimentando várias coisas, mas aí no momento em que vamos criar uma aplicação nova pra ficar lá pela Twek, opa, agora, pera aí, não é assim.
Não tem nada a ver com o back-office, né, assim, isso é um motor de decisão, né. Então, porque, assim, a gente tava querendo chamar de agente de back-office, cara, isso não é um agente de back-office, é um motor de decisão. no final do dia. Então, a gente teve essa reunião aí pra realinhar, tá? Mas assim, cara, eu insisti nesse ponto aí, tá? E...
Eu vou conversar ali com a Maria para explicar esse ponto aí. O mais importante é a gente ver a questão de priorizar isso no time de decisão. Qual que é o esforço? Sabe que é tão trabalhoso assim pra gente colocar uma nova política lá dentro, uma nova...
É isso, o motor interno é a fórmula daquele que você estava trabalhando, né?
Não, eu acho que esse é o caminho, eu nem consideraria a outra ferramenta para a gente considerar, sabe? O meu maior problema é a camada pública de integração. Como que vai ficar por baixo, você vai ficar meio que com uma maçaroca pra gente entender depois ali, né? Tanto faz, né? Porque a gente substitui isso de forma organizada depois, né?
O maior problema, cara, é quando a gente tem que lidar com os consumidores. Os consumidores é que dão trabalho, né?
Uhum, sim. Eu vou votar sim.
Então, eu acho que vale a pena a decisão de absorver essa complexidade, esse débito técnico. Pelo menos para fazer ele servir de ponte. entre a aplicação e depois a gente conversar, né? Eu tinha até sugerido pro, inclusive, pro...
Ó, vai ficar esse nome aqui de aplicação Porque a gente queria botar o nome de backoffice lá também cara, esse negócio né
É, coisas assim, sabe? Aí, beleza. Eu transformei nesse nome aí, que eu acho que é um pouco mais fácil de estar associado a um domínio do que necessariamente a... Vamos ver se vai melhorar pra costa.
Ali, eu queria ver se começava com ela ou se ela se arremaneu com os meninos ali.
Marido que melhor. Moreira, né?
Mas você acha que a dificuldade está mais em a gente definir a solução técnica ou a gente está muito aberto ao negócio ainda?
Mas assim, independente das regras, o que impede o time de avançar é a sequência todas as regras, se for pensar.
Eu não sei se a gente consegue fazer a unificação da calculadora nesse tempo aí, tá? Eu tenho minhas dúvidas aí de por que... Porque, assim, a gente vai substituir a calculadora, tá? Deveria ser uma iniciativa praticamente única, né? Ou seja, eu vou fazer ela, vou ter que trocar em todas as chamadas de serviços, em outros lugares ali assim, e garantei que nada quebrou, que nada foi... tá com cálculo diferente aí, sabe? Aí uma vez que eu unifiquei, beleza, aí proposto que deveria eu estar utilizando uma só, né?
Mas eu acho que não daria pra gente... Eu acho que seria, não, daria, daria né, mas eu acho que seria arriscado a gente associar a unificação do calculador com a... como projeto ao mesmo tempo, porque isso tem de fazer com que a gente faça a migração do calculador de qualquer jeito, achando que é só uma peça de cálculo.
É, mas é uma noção, se a gente leva a calculadora de surf para dentro de... para dentro de Bryce, Você concorda que... lembra que a gente discutiu um tempo atrás de que Price deveria ser renomeado para Offers, correto?
Sim, se eu levo a calculadora de serviço pra lá, eu já não poderia mais renomear a PRESS pra offers, né? Basicamente, PRESS deveria ser renomeada pra calculadora.
Você entendeu né, porque assim, porque a calculadora de serviços, ela faz muito mais coisas do que, ela não faz coisas para a oferta, né, claro, tem uma parte de oferta lá em revalorização, mas no final do dia, o objetivo principal dela ali é outros cálculos relacionados após originação também.
Aí se a gente unifica, não estou dizendo que a gente não tem que unificar, só gera um ponto de dúvida de quando a gente chamou o que eu sei que esteve de ser offers. E aí ele já não se enquadra mais, ou seja, ele deveria ser algo um pouco mais genérico.
Nunca saíra do papel, né, esse ponto, mas a questão é que isso norteia, por exemplo, as decisões que a gente faz ali de levar as coisas pra dentro, né. É sério isso.
E aí sim, para mim faz sentido o Price centralizar todos os cálculos, os cálculos matemáticos, seja de oferta, seja de pós-ordinação.
Qual que é o horário dessa aí? Me bota no invite aí.
Ah tá, eu tenho uma de Affect nessa hora, mas assim, eu posso parar aqui pra ver como é que tá.
Eu acho que eu entro no outro ponto aqui de eu me aprofundar um pouquinho mais nessa parte de pós-rejuinação.
Bom, a gente... a gente falou mal de você e... na verdade, não. Cara, a gente tava aí meio que tentando olhar algumas questões aí, né, até de foco, né. E um deles, cara, é que eu acho que é unânime que você se diverte mais na originação do que em pós-originação.
Toda aquela manutenção. E no final do dia você está bem envolvido já com as modernizações ali em si, né? E aí a gente, pô, eu acho que talvez seja mais interessante talvez o...
você vir para a parte de originação e liderar a parte de modernização de home. Não só modernização de home, mas toda a parte aqui que toca a originação, mas principalmente no de home também. E aí, a possibilidade de movimentar o Diolanta depois, o Diolanta não sabe disso aqui, o mesmo jeito que a gente ficou falando de você para o Bostes, a gente também está falando e ele também não está muito informado do que a gente está conversando.
mover ele pra lá, porque ele ficou muito tempo, ele tá, eu acredito, focado em insurance, uma vez que ele finaliza uma modernização de insurance, cara, a ideia é que ele comece a pegar um pouco mais o contexto do resto da creditor, né? E não fique muito lá, porque o Jonathan hoje não conhece nada do resto do que acreditas. E tá tudo bem, ele ficou focado em entregar essa modernização.
Talvez ele pule para a parte de pós. Então, essa era a ideia de proposta para movimentar.
Cara, não seria nem por causa do Jonathan, tá? Isso eu já iria fazer agora independente desse ponto. Eu pretendo começar a aprofundar um pouco mais aí na parte de pós-originação, né? Pós-originação, SCD, a parte de bank, a parte de funding, né? Tudo que envolve essa parte aí é porque, cara, essa é uma área de acreditas que ela sempre foi muito abandonada, né? Cara, é mato alto em tudo, praticamente. Existe um monte de coisa, mas assim, a gente nunca olhou ali para a co-parentização de plataforma, basicamente, né?
E a ideia é... eu pretendo me aprofundar um pouco mais nessa parte, porque por mais que eu conheça bastante dessas áreas, cara, eu não conheço a fundo todos os detalhes ali, assim, sabe? Então, a ideia é me aprofundar um pouco mais e começar a desenhar soluções de mais longo prazo ali também, né?
E aí, eu continuo olhando também para a originação, mas como você viria para cá para a originação, cara, eu conseguiria sair um pouco mais do dia-a-dia porque... Eu acho que a gente pensa, a gente tá muito alinhado em termos de como as coisas deveriam funcionar, sabe? Então, você conseguiria tocar e definir várias coisas ali, né? E...
É, a gente tá trocando ideia, a gente nem levou isso pro Ricardo também, essas possibilidades, né? A gente tá só confabulando pelas costas dos outros. Essa é a minha piagem.
E aí eu comecei a encher o saco.
Não, fechou. E aí, cara, eu acho que a gente tem que se posicionar que, cara, não é muito uma opção, sabe? passar ou não passar. É, tem que passar. Agora, como a gente vai fazer essa decisão, a gente pode conversar para tentar encortar o tempo, simplificar o processo, né, para ao menos manter a camada pública lá do processo, né, e aí dentro da aplicação, né, eles seguem...
com um certo nível de autonomia, mas seguindo algumas regras para o desejo.
Vou ver se a Maria me responde, aí eu te aviso.
Fechou, valeu tudo.

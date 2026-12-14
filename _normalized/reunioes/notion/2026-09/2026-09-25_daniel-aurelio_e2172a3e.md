---
title: Daniel / Aurelio
date: 2026-09-25
datetime_madrid: "2026-09-25 18:28"
datetime_brt: "2026-09-25 13:28"
source: notion-meeting-notes
notion_page_id: 3e6ed3be185b81a3be44e6fbe2172a3e
notion_url: "https://app.notion.com/p/3e6ed3be185b81a3be44e6fbe2172a3e"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4082
raw: _raw/reunioes/2026-09-25_daniel-aurelio/notion-e2172a3e.md
raw_id: reu-2026-09-25-daniel-aurelio-2
---

# Daniel / Aurelio

## Resumo

### Tarefas
- [ ] Conversar com Maçã e Nalu sobre feedbacks do Harness e aproximação das lideranças com os times
- [ ] Criar canal ou formato para coleta de feedbacks do Harness onde as pessoas se sintam seguras para reclamar
- [ ] Organizar discussão presencial com Maçã, Nalu e Aleph sobre mudança de paradigma dos desenvolvedores e formação profissional
- [ ] Agendar reunião presencial para daqui duas semanas (dia 5)
- [ ] Instalar o zelador em pelo menos seis repositórios da Creditas
- [ ] Participar do plenum na segunda-feira para discutir melhorias do Harness
### Progresso
- **Feedback sobre o Harness:** Várias pessoas têm reclamado sobre a obrigatoriedade do uso do Harness, mas não estão se sentindo confortáveis para reclamar diretamente às lideranças porque percebem como algo imposto
- **Canais de comunicação:** Apesar de terem sido abertos canais no Slack e agendas hands-on, poucas pessoas estão usando esses canais para tirar dúvidas ou dar feedback
- **Zelador em produção:** O zelador já está funcional e consegue atualizar versões de Java e Kotlin em múltiplos repositórios simultaneamente, além de navegar e verificar ambientes de stage automaticamente
- **Migração de microfrontends:** Projeto Wincar com 40 microfrontends está sendo movido para monorepositório com auxílio de automação
### Bloqueios
- **Percepção dos desenvolvedores:** Desenvolvedores sentem que estão sendo usados como "cobaias" e que o trabalho está se reduzindo a "apertar botões", já que a IA automatiza a parte de código que antes era considerada interessante
- **Mudança de paradigma não preparada:** A automação está invertendo a proporção tempo de código vs planejamento, mas a maioria dos desenvolvedores júnior e pleno não tem maturidade ou habilidades para focar principalmente em planejamento e arquitetura
- **Formação de desenvolvedores com IA:** Não está claro como formar desenvolvedores júnior até sênior quando a IA escreve o código - desenvolvedores não ganham mais conhecimento explorando código e bibliotecas
- **Avaliação de performance:** Hard skills estão muito difíceis de mensurar em performance reviews - só soft skills (como lidar com problemas, incidentes, autonomia) estão claras
- **Gargalo no code review e deploy:** O maior desafio técnico atual é automatizar a aprovação de PR, merge e deploy - este gargalo existe tanto para loops de IA quanto para humanos
- **Necessidade de rollback automático:** Aprovação humana de código revisado por IA agrega pouco valor, mas é necessário ter rollback e observabilidade robustos antes de remover esse gate
- **Impacto psicológico:** Preocupação com o caos psicológico que pode ser gerado quando o Harness rodar online automaticamente, pegando tarefas do Jira sem intervenção humana
- **Formato da DIA:** Reuniões têm muitos temas sendo discutidos simultaneamente, limitando a profundidade das discussões mesmo em tópicos importantes

## Transcrição

E aí, Daniel? Beleza? Beleza!
E aí, como é que foi, Rémi?
Cara, foi... foi meio ruim, na real, porque não... Você foi lá na D.I.A., né? É. Ah, tá. É que eu não consegui participar também, né? É porque essa... não foi com causa da Factory de sorte de verbo nem nada não, mas o formato dela que tá meio ruim, sabe?
Esse foi até um feedback do Sérgio de que é muito tema, tem muita frente sendo discutido ali e acaba que para passar em todas elas... limita a discussão, mesmo nas coisas que a gente quer dar profundidade. Virou o Estado de Repórter, poderia ser uma mensagem no Slack. É. Aí, tipo, a Maria...
que a de back-office ela detalhou sobre o caso dela, só que até o dela foi corrido e não deu para gerar discussão E ainda tem mais uma ainda, deixa eu ver qual que é a próxima.
Ah, não. Já acabou, viu? Nossa, eu participei de quatro aqui e eu tô querendo botar mais, né? É que eu tenho mais algumas outras gramas aqui. Ai, cacete. É, mas as outras teve meia polêmica, sabe? Deu a mesma retortada também na gente. Reduziu o escopo pra discutir uma coisa só, talvez.
Ouve-se. Sim, sim. Não, acaba que ouro discutir, tipo, cara, me mostra aí o estado do negócio e onde eu consigo tomar uma decisão pra vocês. e a gente tá meio que levando, ó, é isso que a gente tá fazendo e um monte de coisinha pringada, né? mas beleza, vamos ver
Cara, o que eu ia dizer é o seguinte, várias pessoas têm puxado aqui assim sobre a questão do rar, tem muita gente que tá comentando. Tem feedback de ruins aí, de tipo, ah, agora tem que usar, ah, a hora é isso, a hora é aquilo, tá? Então, só pra trazer pra você algumas coisas aí. Não vou serjutar nenhum nome, tá? Das pessoas.
Mas as pessoas estão reclamando, tá? E agora tem que estar usando o rádio. Claro, vai ter que usar de um jeito aí do processo, né? Mas eu acho que a gente tem que abrir alguma frente de coleta de feedbacks aí, tá? Ou abrir alguma forma das pessoas realmente se sentirem mais tranquilas de reclamar.
O que dá a impressão de que as pessoas não estão reclamando para os líderes de direto porque está sendo um negócio que é imposto. Então, há pouca gente para reclamar, sabe, desse tipo de cenário, né. Então, não sei, eu acho que eu queria trazer mais esses pontos para você aqui assim, né, para pensar em como é que a gente...
tenta contornar esse processo aí e fazer com que as pessoas recebam feedback, né? Sim. É, eu não sei como é que você tem ligado a isso, mas você tem percebido alguma coisa de parecidas também, né? É, então...
Isso que é curioso, né? Tipo, a gente, quando apresentou ali na quarta-feira, tipo, claro que não foi uma abertura, talvez, da melhor forma, mas, tipo, ah, pode nos procurar, pode... tem um canal ali do Steck e tal. E por hora, o pessoal não, eu até perguntei pro Aleph depois também, porque na quarta-feira no Tech All Hands a gente falou da obrigatoriedade, na quarta-tarde a gente teve uma agenda hands-on também, que é aquela quinzenal.
que aí o Alves trouxe um... como que ele tá evoluindo o Harness, usando o Harness, né, tipo, usando o fluxo líquido. É... e algumas pessoas... questionaram, tiraram dúvidas, perguntaram ali uns pontos, só que aí acabou ali, sabe, o pessoal até perguntei pra ele, ah, alguém te procurou no privado depois?
perguntar, tirar dúvida, reclamar? Não. Tipo, pra mim também não. No canal ali do Q&A que eu assisto também não. Eu acho que tá rolando isso que você falou mesmo. Tipo, às vezes a galera tá com receio de reclamar porque... Ah, é imposto, mas...
Mas, tipo, apesar de ser uma ferramenta obrigatória, nada impede de sugerir melhorias, né? Tipo, propor coisas ali que podem estar incomodando e tal. Mas bom feedback, eu acho que eu vou pensar numa forma disso ficar mais simples, né? Tipo, mais aberto ali pras pessoas também poderem falar.
Eu acho que tem dois grandes grupos de feedback também, tem um que a pessoa vai reclamar por reclamar e tem o que ela vai reclamar com sentido do tipo, ó, esse aqui não tá... legal, não tá funcionando pra mim, ok? Eu acho que esse segundo é o mais importante dele.
conversas com as pessoas, pegando assim na percepção de que a gente está usando os débitos de cobaia usando os dedos de cobaia pra apertar um botão
Mas, assim, no final, quando a gente olha freiamente, no final do dia, a gente tem praticamente isso, né? Então, eu acho que é um ponto aí de atenção também pra gente ver, né? Porque no final do dia... É, eu acho que não é só contigo, tá? Eu vou puxar depois o Maçã e a Nalô pra conversar, né? E aí, como são pessoas do time dele, eu vou passar os nomes das pessoas certinho pra eles ir atrás, fazer com que a liderança se aproxime mais das pessoas, né?
E ver essa percepção, né? Mas eu acho que isso a gente precisa organizar de alguma forma e até passar o... Puta, como é que eu vou passar uma sensação do diálogo que realmente no final do dia é o que tá acontecendo, né? Porque no final do dia o Dead pega um card do Jira, né?
que pega aquele link, coloca no prompt, escreve lá no spool babysit, ou vai lá e faz, pluga o negócio e assim e a única coisa que o dev tem que fazer é, no final do processo, se tudo der certo, aprovar o PR e fazer a média. Aí, se a gente resolve o aprovar PR e fazer Merge, eu já tiro o mano da jogada também aí. Aí eu tenho só a parte de acompanhamento de produção. Se eu tiro a parte de acompanhamento de produção com observabilidade e rollback, também tiro o mano do processo.
No final o Dev, o que ele vai fazer? Ele vai apertar um botão e vai dar o... Esse vai ser o trabalho dele, porque talvez a gente não está explorando como engenharia como um todo qual é o trabalho do Dev antes da abertura do ticket, que é discussão, planejamento, e que na verdade esse é o trabalho, eu diria, é uma percepção minha, da minha carreira,
90% dos devs, eu acredito que todo o trabalho de planejamento, refinamento, planejamento, escrever card, fazer assim, é um tédio do cacete. É um teste, cara, ninguém quer. Primeiro, até então, as pessoas gostavam de escrever código. As pessoas gostavam de subir aplicação, gostavam de... Vou testar a Lib e tal, XPTO lá, porque isso vai ser muito maneiro. E isso aí deve perder. É, e a parte legal saiu, né?
A parte legal saiu. A parte legal saiu, e aí ficou só com a parte chata. Aí agora a parte chata ocupa 90% do tempo deles, enquanto antes eram os 10% do tempo deles sendo ocupados com outras coisas. Não sei, é umas análises assim que eu acho que a gente tem que colocar uma ideia e talvez até com um fórum com Maçã e Anaú, né, pra entender tudo o que a gente, sei lá.
trabalha isso no final do dia. No final do dia, é isso que tá acontecendo. É, esse é um ponto, né? Porque tá mudando esse paradigma mesmo, né? esse lado do... deve vir um arquiteto da solução ali, pensando no planejamento, no que precisa fazer e tal O que é ruim, que de certa forma não dá para explicitar, tipo, é isso que a empresa está indo para esse caminho de AI loops, de soluções autônomas e tal.
Enquanto tem, sei lá, duzentos devs ali, porque não tem essa resposta ainda. Acho que vale uma discussão mesmo. Tipo, de benchmark, do que eu tenho estudado assim, historicamente deve... não acredito que a gente não tenha essa... pesquisa, mas o dev ele gasta de 25 a 30% do tempo dele codando, mesmo antes da IA você automatiza toda essa parte do downstream, então é como se o dev estivesse ganhando
30% do tempo dele, aí ele poderia fazer quais outras coisas né, atacar outras frentes, fazer alguma outra coisa. Então, mas isso depende por sete minoridades, eu acho, tá? Porque a gente tá exigindo que o Jurel seja um dos arquitetos, na ponta, de planejamento e coisa. Mas a maioria não tá preparada pra isso.
Tipo, o DevJordian, ele escreve muito mais código do que ele faz planejamento. O DevPlayer, ele escreve um pouco menos de código, mas ele escreve código pra caramba. Então, conforme você vai subindo, o tempo que você gasta escrevendo código é 1 versus o tempo de planejamento.
E agora a gente meio que tá invertendo isso aí de uma maneira que as pessoas não talvez já tiverem preparado. Psicologicamente, eu diria, porque a parte divertida do código era aquela, então no começo de carreira, e agora não tem mais. E aí a gente sobrecarrega elas com uma série de processos burocráticos de planejamento, que é refinamento, bababá, todo esse processo.
E elas não tem talvez a maturidade para isso. É, tipo, ainda não tem as habilidades necessárias para essas atividades aí, talvez. É igual, por exemplo, cara, eu falei com o Jean, que é um tempo atrás aí, né, que é sobre formação de novos, de novas pessoas, né.
E aí, eu falei pra ele, cara, eu não faço a mínima ideia de como é que eu vou formar um Dev Júnior e um Dev Sênior. Agora é com a IA, não faço nem ideia, porque o Dev Júnior, cara, a gente pegava, abre o código, escreve o teste, você ganhava conhecimento através de mexer em código, abrindo biblioteca, caçando coisas na internet, explorando, quebrando a cabeça, e tudo mais.
Agora, ele escreve com a IA, a IA responde, faz um monte de código que ele não faz a mínima ideia do que significa. E como é que esse cara vira senhor? Ele pode virar um sênior de prompt, pra criar coisas avançadas talvez, mas no final do dia ele não vai saber as consequências de um ecossistema complexo, resiliência, que não deve ser em bateria, não procede. Então eu falei pra ele, cara, não faço nem ideia de como é que eu faço isso.
É, isso aí é um desafio grande mesmo, até porque tá nos casos, né, da gente desabrir novamente algumas vagas porque tá... é começa a faltar algumas pessoas ali para algumas frentes é tipo que tipo de profissional que a gente tá atrás né tipo agora com um cunhado em qualquer assinaturidade o que a pessoa tem que saber chegar na feijeitas e tal
É algo que você tem lido sobre, assim, tipo, é algo que tá no radar, mas ainda não... você falou que ainda não sabe, né, mas é... Tipo, é algo que você tem medo sobre, sim? Que é de... não entendi, de... É, tipo, desses papéis, é...
Eu tô com essa dificuldade também, igual teve essa última avaliação de performance review, quando eu fui avaliar tipo um dev-planner e um dev-senior, tava fácil de avaliar só as soft skills, as hard skills. que foram bem complexas de mensurar alguma coisa disso Então, cara, assim, eu não tenho lido muito sobre isso aí, mas...
Eu tenho perigado a percepção minha, do tipo, cara...
Eu não consigo saber como que eu faço pra evoluir uma pessoa, mas tipo, a única coisa que eu consigo evoluir é ela no soft skill, como que ela lida com os problemas, lida com incidentes de produção, lida com autonomia, né? mas o restante, cara, quebrou o mundo e capotou para a gente sim, eu acho que a gente tem, deixa eu lembrar que dica é essa
Ah, não, ainda demora o touchpoint das lideranças com a Factory, que eu acho que poderia trazer essa discussão, né, da... profissional, mas com essa obrigatoriedade do caso, acho que a gente precisa vim antes. Podia fazer uma conversa, cara, talvez no imprensa, cara, tipo, nós aqui, o Maçã da Lua,
Anu e Alpha. Cara, eu acho uma conversa nesse nível aí pra gente, mas só talvez de debate, pra gente conversar e discutir sobre esse ponto. Independente se a gente vai sair com resultado ou não, sabe? Mas eu acho que vale essa discussão presencial para a gente trabalhar e refletir, né? Sim, pelo menos iniciar o debate, né?
E no final do dia, o que a gente tá fazendo no Harness, eu pego o Harness, que a gente tá usando as máquinas do Swag, tá? Mas, tecnicamente, eu poderia subir uma aplicação no núcleo. Olha o que eu faço. Consegui subir uma aplicação no núcleo conectada com vários webhooks ali. Eu consigo ter o Globocode instalado na máquina.
mesmo sem um usuário, eu posso usar o IPRQ, eu posso usar o Harness ali e eu posso iniciar processos a partir de um webhook de um cardiology, automaticamente. Cara, eu abro 110 nesse caso, imagina. Inclusive... Para perceber, se a gente tira lá, por exemplo, a especificação, o planejamento, o spike, aí a gente está tentando levar isso lá para o...
para o design system, para os produtos. No final, eu vi até produtos e outras pessoas que conseguem virar do fluxo ali em quase um monte de processos, sabe? Então, por isso que eu tenho o agente loop ali no final do zelador, no final do dia a gente tá fazendo mais ou menos isso, né? E eu posso conectar ele com qualquer coisa automática. No final do dia, se o dev for bom de lógica, ele consegue entender esse raciocínio também.
Sim, inclusive essa que é, vou mostrar aqui, essa é a provocação que o Sérgio Forcano vem trazendo pra gente. Factories como um todo, né? Tipo, algo que, tipo, a sua aplicação zeladora dele já faz é uma provocação que eu acho que até você já trouxe aqui pra gente da Factory também e...
outras pessoas, né? Tipo, esses loops, né? Tipo, a gente pega uma sinais ali da da aplicação, tipo, um Xpanion, um Datadog e tal, vê o comportamento... E ter um loop autônomo de correções, de definição do indicador, essas coisas, sabe? É... Era até um ponto que...
Eu queria até debater contigo, porque aqui eu falo do Harness Online, mas não necessariamente precisa ser esse plugin nosso que a gente usa para implementar, nem afins. Mas em algum momento a gente vai precisar de fato colocar essa estrutura online. Se a gente quer que o loop funcione, ele precisa ficar online. E de fato...
isso vai reduzir bastante, talvez, o escopo de engenharia em diversos produtos ou, sei lá, um time que tinha 5, 10 devs vai passar a ter 2, 3 pra manter tudo ali Então, de fato, é um norte, né? Agora, como que a gente tranquiliza as pessoas que estão aqui sobre isso? Realmente é um...
Um desafio, senhor.
Tudo é legal, a gente só faz o estrago. É, eu vou...
Próximo, próximo já é daqui duas semanas, né? Eu vou ver se eu já reservo uma agenda, uma sala lá. É, tá... deixa eu ver.
É na próxima semana, na verdade, já não é? É aqui uma semana só, tá? É, tipo, tem essa, a seguinte e tem a próxima, né? Não, a próxima já é o... já é o...
Não, não é semana que vem, é na outra, certo? Isso, é que essa semana, é segunda-feira agora, essa semana de segunda-feira é a nova que vai entrar aqui. É. Tem essa semana que eu... se é em perso, né, mas no dia 5 já é em perso novamente, né é que pra mim eu conto aqui do tipo, ah, eu tenho mais uma semana aqui na Espanha e depois na próxima eu já tô no Brasil
mas a gente pode falar disso na segunda lá na plenum se eu conseguir participar mas é que o Manu volta de férias na segunda, então vai ter o Manu e o Aleph ali eu acho que tem alguns pontos de melhorias do Var baseados nesses feedbacks eu acho que tem uns pontos que...
que a gente vai ter que aprimorar ali, mas se fosse para sugerir, agora o Xi também ele está em produção, teve diversas melhorias ali. Se fosse uma sugestão, o que você acha que a Factory poderia atacar? Você iria tornar esse development online, digamos assim, para possibilitar esses...
do episódio de alguma forma, ou a gente avançar na esteira e chegar nesse, é, no aprovo do code review, tipo, pra... Pro código chegar mais rápido no prolígio. Cara, eu acho que o que eu mais amo do desafio agora é essa parte final aí, né? Eu acho que é o...
o Approve, fazer o Merge e fazer o Deploy, esse que é o nosso maior desafio, porque independente se é no loop ali ou se é no humano, né? por exemplo, se é auselador ou se é outro, humano, afinal, o gargalo dos dois é o mesmo. Então, mesmo que eu evolua para ele, o Harney, ser online,
Cara, no final eu vou ter o mesmo gagá, ou seja, eu vou tirar dali e aí eu não vou conseguir resolver a outra ponta que é na frente com o Débio. Eu acho que a gente só deve ir para o Harmonys Online quando a gente resolver essa parte do... E aí a gente usa o zelador para gerar mais aprendizado nos outros workflows, por enquanto.
Minha preocupação é, a partir do momento que a gente colocar o Harman para rodar online, pegando uma tarefa do Giro automaticamente, aí eu acho que a gente gera um caos psicológico. E aqui, tipo, esse papo com as lideranças tem que estar bem azeitado pra, tipo, prevenir esse caos. Aí é que talvez as pessoas já tenham preocupação, mas aí elas começam a conectar os pontos.
Eu não sei, talvez seja preciosismo meu aqui, mas eu tenho essa preocupação, sabe? Mas a preocupação é bem válida, que de fato é um ponto que, pelo menos pra mim, não tá claro, sabe? Tipo, beleza, a gente instrumenta tudo isso aqui... um ciclo de desenvolvimento de software a gente, e o que acontece depois, sabe? Então, por exemplo, vou dar um exemplo, eu vou na próxima semana, eu devo instalar o...
eu vou instalar o zelador em pelo menos seis repositórios de acreditas
automático. Eu sozinho, uma única pessoa, consigo mandar um comando via zelador que atualiza a versão do Java, atualiza a versão do Kotlin. para todos os repositórios ao mesmo tempo.
Eu consigo fazer isso da minha máquina, sim, claro. Eu uso o IA para poder acelerar e abrir Ixos em todos eles. que faz com que ele consiga paralisar isso em vários processos. Isso já é factível, eu já fiz isso com o repositório que eu já tenho ali, né? Então...
Esse é o nível de coisas, de problemas que a gente vai cheirar, né?
E aí, a partir do momento que a gente... é que hoje, se eu fizer isso aí, o meu regalo ainda está no Code Review. Ainda está no Code Review e ainda está em fazer merge de tudo isso automático. E a partir do momento que a gente resolve isso aí, independente se é um agente vulcano ou humano, cara, eu passo a ter 100% dessa autologia. Certo.
Aí tem aquele outro gate que é do Hypercare, né, tipo, beleza, subir 100 PRs de 100 aplicações diferentes, como é que eu garanto que nenhuma delas quebrou em torno de... Assim que subiu a... Então, mas aí, tá, cara? Eu tava olhando um post esses dias aí, tá? Do... inclusive do Akita, cara, e ele falou, cara... Isso aí é uma provocação pra gente fazer, tá?
Se a I.A. aprovou o negócio, aprovou o código, revisou, e tudo ali, assim... Cara, que diferença faz o humano revisar?
Nenhuma. Cara, nenhuma. O mano não vai achar um bug ali no meio que a I.A. se tira da unha. Puta, essa unha aqui é essencial e ela vai quebrar a profissão. Talvez uma pessoa muito experiente. conseguem pegar isso aí. Mas, no geral, eu acho que não pegam. A maioria das pessoas acaba só aprovando e seguindo o M9. O gargalo que a gente tem é mais medo do que...
do que revisão de fatos que as pessoas fazem opinião, talvez o ponto maior de crítica talvez seja a parte de interface. navegação. Só que isso aí até ia estar resolvendo pra mim. Por exemplo, eu tô fazendo migração, existe o projeto Wincar e ele tem 40 microfrontiers, que são 40 repositórios separados.
E aí eu tô movendo todo mundo pra um único monorap. Cara, eu tô movendo um por um ali assim. Eu dei acesso a ele ao ambiente de stage. inclusive, do deploy, ele só na aplicação ele navega e verifica se o resultado bate com o resultado anterior.
Eu quero, né? Eu não preciso nem acessar mais o ambiente de privilégio.
Entendi. É, tipo, não precisa nem dessa validação de tela mais, né? Não, não precisa, cara. É esse que eu ponto. Assim, é por mim que eu deixaria aprovar, mergulhar, se... Se existir, aprovou, cara, pode mandar pra frente. Eu não acho que o... que o mundo vai revisar. Eu só não... eu só não... deixei isso tão claro pelo fato de que eu acho que a gente precisa de um... se chama de rollback.
Achei bom que você tivesse chamado de rollback e aplicado. Tira a aprovação humana do processo. Espera aí.
É, faz sentido, porque não é a gente que tá implementando, não é a gente que tá revisando o código, o que o humano vai... conseguir ter um olho biônico ali pra ver se alguma coisa quebrou de fato ou não só se for algo muito explícito, né? Tipo, uma API que não responde, uma tela que quebrou
Outras coisas por baixo ali não vai dar pra saber, né? Exatamente.
Boa! Sobre o feedback do Harness, eu vou pensar...
Se, caso, você tiver uma sugestão também, tipo, de como que a galera pode se sentir mais aberta pra dar esses feedbacks, que aí eu... Acho que tem algumas formas mais automatizadas, que talvez a gente pode pegar métricas de qualidade do HarnessMill.
Só que aí não a gente vai pegar o...
esse processo. E esses formulários não vão pegar. Eu vou puxar o Maçã e o Nalu para comentar, porque eu acho que eles têm que talvez ver isso com as lideranças dos times e tentar descer essa... essa parte de ser... ficar mais próximo das pessoas, né? Ou criar outro tipo de abertura, né, pra questionar. Ou ser mais proativo, né? Questionar realmente, cara, qual que é a sua percepção, como você tá se sentindo, né? Fazer um trabalho aí, talvez, de pipo.
Sim, e talvez o People consiga ajudar também em algumas coisas, né? Se bem que não, acho que nesse caso, talvez, é mais engenharia. A última avaliação que o Pipo fez com algumas pessoas é que as pessoas estavam entusiasmadas, né? Mas, assim, também ninguém vai falar com o Pipo também e vai mandar a real. É.
É aqui que vai falar, não, tô odiando o Zahia. Tipo... E eu, pô, tô nesse próximo performance de revista. É. E tá desmotivado. Sim.
Eu puxei esse papo aí, a Marta vai pegar esse ponto aí, assim. Beleza, obrigado aí pelo papo. Puxei separado aí, que eu acho que tem bastante assunto aí, inclusive, até para o próprio pessoal da área do time. mas obrigado pelo toque vou vou pensar aqui no que que eu consigo ajudar nesse ponto em alguns pontos aí se quando você tiver o papo formação
com o Maçã e a Nalu, se quiserem falar o que vocês alinharam, porque o discurso pode ser o mesmo para outros times ali também, sim. Não, tá bom, pode ir já.
Eu vou, eu tenho uma namorada com o Marçal já na segunda, na terça e eu vou marcar um com a Nalu também. Eu te vejo.
Beleza, eu já deixo de andar desse papo também lá, in person. Fechou então. Valeu. Valeu.

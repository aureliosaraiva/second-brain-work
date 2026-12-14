---
title: <AF-SD> Planning
date: 2026-08-24
datetime_madrid: "2026-08-24 14:59"
datetime_brt: "2026-08-24 09:59"
source: notion-meeting-notes
notion_page_id: 3c6ed3be185b8117851deb9fc1069c3a
notion_url: "https://app.notion.com/p/3c6ed3be185b8117851deb9fc1069c3a"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4717
raw: _raw/reunioes/2026-08-24_af-sd-planning/notion-c1069c3a.md
raw_id: reu-2026-08-24-af-sd-planning
---

# <AF-SD> Planning

## Resumo

### Tarefas
- [ ] Configurar CodeRabbit.yaml específico em cada repositório da POC
- [ ] Configurar Ti nos repositórios da POC
- [ ] Dar treinamento para as pessoas sobre como usar CodeRabbit e Ti
- [ ] Exportar learnings e reviews do CodeRabbit para o Ti (CSV)
- [ ] Evandro: Corrigir bug na PR do Aurélio e testar integração com Jira
- [ ] Evandro: Subir Onushi
- [ ] Implementar trigger do AI loop com comando simplificado
- [ ] Definir estratégia de distribuição: CodeRabbit para Tier 0/1, Ti para Tier 2/3
- [ ] Confirmar com CodeRabbit sobre limite de reviews (se é por seat ou organização)
- [ ] Testar configuração automática de CodeRabbit e Ti nos repositórios sem abrir PR
### Progresso
- **Fluxo autônomo agêntico**: Time conseguiu sair com fluxo autônomo agêntico na semana passada, incluindo redução do número de PRs e Babysit
- **Métricas do CodeRabbit**: Análise dos últimos 30 dias mostra mediana de 2 horas para primeiro review humano e 4 horas para último review humano; tempo de merge tem mediana de 4.5 horas e média de 1.5 dias
- **CodeRabbit não reduziu lead time**: Desde 10 de agosto, simplesmente liberar CodeRabbit não reduziu o lead time para as pessoas na POC
- **Warnings acumulados**: Acumularam 512 warnings até agora (comparado a 300 em julho)
- **Auto-merge funcionando**: Pyerson (tier 1) já tem auto-merge com Merge Queue funcionando
### Bloqueios
- **Múltiplas ferramentas de review rodando em paralelo**: PRs têm até 4 ferramentas de review simultaneamente, confundindo os desenvolvedores que acabam ignorando tudo
- **CodeRabbit não está configurado por repositório**: Atualmente há apenas um arquivo de configuração para toda a organização, prejudicando a POC
- **Falta de treinamento**: Não houve tratativa para ensinar as pessoas a utilizarem as ferramentas
- **Review até merge é gargalo**: Mesmo com review rápido, o dono do PR precisa de disponibilidade para fazer merge e acompanhar deploy
- **GCA ainda ativo**: Precisa confirmar com IAM se GCA foi desativado
- **Pessoas de Alto não deram feedback**: Aguardando notícias do pessoal de Alto sobre o conjunto de features que iriam implementar
- **Qualidade vs. Velocidade**: Debate se devem focar primeiro em métricas de qualidade antes de velocidade
- **Configuração manual necessária**: Não há mecanismo de bloqueio automático para garantir que humanos só revisem depois do CodeRabbit aprovar

## Transcrição

Opa!
E aí, como é que é o volante do Filtro de Sema, lá?
Bom demais, velho! Bom demais!
Muito raro.
Bom, só hoje de madrugada, velho, que a bomba do meu, da minha caixa d'água papocou e aí duas horas da manhã eu tô eu acordando com... Água vazando da caixa d'água, o ladrão pelo ladrão, velho. Ah, porra. Lava aí, eu tenho que fechar geral, subir na caixa d'água agora pela manhã, consertar.
Boa, queria véi, queria. Bom dia, galera. Bom dia. É, houve uma notícia esse fim de semana que a galera inventou um robô que corre mais do que o Bolt. Pô, eu vi isso aí também, cara, que ele ganhou do Bolt, né? É. Daqui a pouco é um robô que conserva a caixa d'água aí, ó.
Pô, cara, quem mora no mato... Eu decidi morar quase no mato. Não estou morando no mato ainda, mas estou a um passo de ir. Mas é isso aí, cara. Aqui, velho, se você perguntar ali pro seuzinho que trabalha ali onde eu fui comprar a boia Pô, como é que você usa o cloud aí?
Ele vai perguntar quem é o Cláudio. O Cláudio não mora aqui não.
Olá, olá, bom dia. Bom dia, bom dia. O botão está vindo agora? Sim. Ah, bom, beleza.
Deixa eu compartilhar aqui.
Carol, não esqueci de te responder, a gente troca ideia aqui sobre aquelas ajudas ali.
Ah, eu vou pegar uns negócios ali para fazer também, Carol, hoje, tudo o que você me pediu para fazer também ali. É, obrigada, gente. agradeço é só recapitulando né acho que se a gente for olhar semana passada a gente eu queria sair né até o fim da semana com um fluxo autônomo agêntico ali e entendo que a gente conseguiu né tanto com redução lá do número de PRs também com o Babysit
Eu ainda não tive muita notícia do pessoal lá de alto, se eles estão rodando ou não rodaram aquele conjunto lá de features lá que eles iam implementar, mas...
eles provavelmente vão dar notícias pra gente essa semana, né, que a gente teve uma reunião com eles na sexta-feira cedo então, provavelmente eles não subiram nada na sexta de tarde e aí eu queria ver com vocês se o caminho que a gente pode é andar nessa semana
olhando para esse fluxo aqui que a gente tem como meta né, do downstream eu entendo que a gente ainda tem algumas... evoluções para serem feitas aqui, não sei se tá muito pequeno, tô de boa de ver que é o fluxo aqui do revisor, né, tipo e... ter ali um autofix e tal até a gente ir para esse aceite técnico né tipo a nível de código para ter uma validação funcional ali né aí pode ser um mano ou agente ou
e afins.
Aí eu queria mais trocar a ideia, tipo, o que a gente ainda talvez precisa azeitar mais pra gente ter esse fluxo de revisão e autofix. mais certo pra gente conseguir talvez atacar essa validação funcional aqui né que é o aí eu devo ele para de ficar Somente...
É, revisando o código de IA, ele vai revisar, na verdade, o que ela implementou, né? Porque eu até tava pegando um comparativo ali... das pessoas que a gente liberou o CodeRabbit, por exemplo, desde o início da POC, que foi dia 10 de agosto. Para essas pessoas, simplesmente liberar essa ferramenta não reduziu o lead time.
É... aí eu acho que dá pra gente entender, né, tipo, ah, talvez a gente não implantou ela corretamente Eu acho que... talvez a gente explorou pouco ainda com o Derebit Mas aí, do jeito que tá a figuração até agora, o CodeRabbit revisava, mas eu ainda dependia do humano já.
dar um aceito ou não, fazer o que ele quisesse conforme a resposta do Code Rabbit.
visar código, a gente passa lá para frente para essa validação funcional aqui né, seja no ambiente preview. Aí eu penso se essa semana a gente poderia ter um pouco desse foco, né? Talvez instrumentar melhor esse fornecedor e afins.
Quando eu falar, aí...
Bom, velho, eu concordo, acho que a gente tem que terminar ali a PokéCon CodeRabbit e na verdade eu acho que a gente tem que ajustar, porque... E eu acho que assim, na verdade tanto a gente precisa ajustar o TI nos repositórios quanto dentro do CodeRabbit.
Nesses, principalmente, que a gente está fazendo a POC, né? Porque ambos, tanto o T quanto o CodeRabbit, eles precisam ser configurados em cada repositório. Não dá para ser uma só configuração para a organização inteira. E eu acho que é assim que tá acontecendo, o CodeRabbit só tem um arquivo configurado para todos os rappers da Org.
E eu acho que isso prejudica, está prejudicando muito a POC. Poderíamos pelo menos configurar o CodeRapt.yaml em cada repo ali que está sendo utilizado. E eu acho que também apresentar para as pessoas o CodeRabbit, o que pode ser feito e o que pode ser solicitado ali. Até eu fui parar para olhar as métricas do CodeRabbit.
E eu tô fazendo um levantamento dela aqui, o Cláudio não vai me deixar olhar. Você, Cláudio, é um banana, é um bananão, desculpa o palavreado, gente. Mas se a gente olhar as métricas, o Accept Race ele tá bem baixo do que ele poderia estar E eu acho que é muito por conta disso Até o Tee ele tá levando vantagem, mas o Tee ele...
não está também muito bem configurado um dos retos, sabe? E é isso, essa é a minha visão.
A gente tem métrica, por exemplo, de quantas vezes o CodeRabbit aprovou um PR e o humano aprovou em seguida sem nenhum tipo de modificação? Sabe? Tem, mano.
eu acho que tem mas não deixa eu pegar para ver aqui é porque esse é o não precisa pegar agora não sabe mas eu acho que é um bom para a gente analisar e né tipo quantas interações a gente tá tendo pós-concept né Porque, no final, eu deveria ter, o humano deveria só ver, ah, Code Rap já aprovou, revisa ali e manda pra lá, né?
Só que aí tem um outro problema que talvez não reduza o lead time, Daniel e Manu, que é a pessoa que revisa, não é a pessoa que faz o merge. quem faz o merge é o dono do PR que tá precisando do review tá e às vezes ele só vai olhar esse PR no final do dia, depois do almoço, depende dele ter tempo para fazer o merge, acompanhar o deploy, então...
Talvez a gente consiga reduzir, nesse caso aqui, o tempo do primeiro review humano, se deveria estar sendo reduzido. mas o problema do review até o merge é outro problema já, já não é um problema de review isso já é um problema de é de implantação, ou seja, eu preciso fazer um merge desse negócio e acompanhar isso em produção
ou o dono do PRT disponibilidade. Claro em projetos menores e alguns projetos a gente tem testado o Merge Keyway com Auto Merge. Que é assim, uma vez que a pessoa aprovou o PR, passou todas as validações, faz um merge automático que o dono do PR nem fica sabendo, né?
Essas são umas opções, mas não dá pra testar em todos os répteres desse tipo de configuração ainda, né? Mas é só pra gente separar aqui, né? Porque do review até o deploy, né? já é outro problema, já não é mais um problema de review, tá? Sim, mas é porque ainda essa etapa do review, ela ainda só aumenta, sabe? A gente ainda não...
não há redução nela mas aqui eu queria eu queria trazer uma ideia para que agora a gente tem que olhar o lead time ou a gente tem que olhar outras métricas Porque a gente estava falando muito na semana passada de métrica de qualidade Então se ele aceitou o CodeRapt, ele realmente fez uma review boa
Porque eu entendo que assim, a gente não fez ainda nenhuma tratativa pra gente... é claro, assim, dentro da POC, né? Nenhuma tratativa de ensinar as pessoas a utilizarem ambas as ferramentas.
Acho que ele travou, né? É, acho que foi uma lua aí.
Tá travado, mano, e não discutamos também.
e o que é que é o que é que eu caí mas não tem né você não viu voltou eu tô brincando na tela Sim.
Então, pegando aqui as métricas de tempo do Code Rabbit, eu peguei aqui dos últimos 30 dias Essa daqui é o tempo para o review do último humano e tem aqui o tempo do primeiro humano review. Então, a gente consegue ver que a mediana dela tá duas horas, pro primeiro mano fazer o review e pro último mando fazer o review tá quatro horas.
Isso em todas as repositórias e aí a gente tem o último comit e o tempo para merge. A gente tem uma mediana de mais ou menos 4.5 e um average day e um average de comit, um average de merge de 1.30 dias. Eu não vou colocar a fala 29, mas é um dia e meio. Isso daqui, e aí o que que eu penso nisso daqui, a gente pode começar, eu não sei se a gente, se vale a pena a gente olhar pra isso daqui agora.
Eu acho que valeria a pena a gente olhar pra isso daqui, pra essas métricas aqui, que são as métricas de aceite do Coach Rabbit, sabe? Então, poxa, o azeite de... o azeite por PRs, eu não sei, eu confesso que eu não faço ideia aqui ainda, como eles classificam isso daqui.
Mas eu acho que valeria a pena a gente começar a tentar entender esse tipo de métrica, sabe? Tipo, olhar primeiro pra qualidade, pra depois a velocidade. Seria isso?
Cara, sim. Eu acho que sim, tá? Porque, na minha visão, se a qualidade tá boa... mas a partir do momento que a gente ensinar as pessoas a usar é como eu falei no começo ali todos os CodeRapt.t não estão ainda especificados para o repositório Então a gente, a partir do momento que a gente dizer que dessa forma já tá, dessa forma tá bom, eu acho que quando a gente configurar o repositório certinho, a gente vai ficar melhor. Vai ficar melhor do que já tá aqui e eu acho que a tendência é o time, o time metric de 2015.
Não, faz sentido, acho que pode ser uma boa estratégia, eu penso também... Eu ainda não conferi ali com o IAM se o GCA ainda tá ativo Eu tinha pedido pra eles desativarem porque eu ainda não consegui acessar aquela parada lá Porque tem isso também né, dependendo da pessoa que tá com a POC do Code Rabbit, no sítio do Code Rabbit, às vezes um PR tem...
quatro ferramentas de review né aí em cada PR eu eu entendo que a gente instrumentou assim para gente tentar fazer uma comparação igual né o mesmo PR para ferramentas diferentes Mas eu acho que isso tá bagunçando, sabe? Eu acho que a gente poderia isolar um pouco mais, assim. Tipo, se a gente vai...
para a gente experimentar o Code Rabbit, a gente fazia em algumas pessoas, repositórios, fluxos específicos ali que aí eu acho que a gente... essas métricas de qualidade, de velocidade, elas... é explicam melhor o que que tá acontecendo sabe porque se tiver outras ferramentas rodando em paralelo para as mesmas coisas eu acho que vai poluir um pouco
a que que a gente quer de fato estudar a liça não sei o que vocês acham a impressão que eu tenho é é que isso tá bagunçando a galera ali
é ignorar tudo. Não vê nada. Essa é a minha primeira reação, tá? E eu tenho certeza que várias pessoas também, sabe? Ninguém tem tempo pra ficar olhando ali, né? é... 30 comentários diferentes e 10 de cada... de cada bote né é... e aí no final é puta, eu vou... eu vou fazer o CodeReview aqui porque...
E gasta menos tempo, é menos linha pra eu revisar Como é que vocês acham que seria melhor? Pode falar, Ivan Não, não, eu só abri pra... porque senão começa a falar depois e eu vou estar mutado mesmo Não tem nada pra falar agora, agora, agora Ah, boa É...
Vocês acham algum critério específico para a gente escolher o CodeRabbit para determinadas pessoas ou repositórios, o XI para determinadas pessoas ou repositórios? Quando vocês acham que seria melhor essa distribuição?
A gente tem a possibilidade, vocês acham, de eleger, sei lá, um, dois, três, pra fazer análise dos dois bots um contra o outro? em algum lugar, em algum serviço, em alguma... porque assim, já percebemos que habilitar isso para todo mundo vai ser péssimo então a gente pode escolher...
uma galera pra fazer a mostragem no XI, uma galera pra fazer a mostragem no CodeRabbit, deixou só esse, um agente, habilitado naqueles caras, e pra um grupo muito menor, tipo um ou dois repositórios ali, um ou dois... A gente conversa com o pessoal, ajuda a gente a comparar a qualidade de saída dos dois, um contra o outro. Aí, nesse caso, vai acontecer como a Laura falou, vai ter dois bots lá postando 10, 15 comentários cada um.
Mas aí é um negócio muito mais controlado, e assim, rodar por um ou dois dias, nada muito mais que isso Só pra gente ter uma noção mesmo Eu acho que se a gente... é porque assim eu acho que a galera não vai querer fazer isso é eu acho que o o ideal para gente a gente tem a mesma base de comparação de quase se a gente vai
analisar o CodeRabbit, tem, sei lá, essas X métricas de qualidade e velocidade. Se a gente for comparar o X, tem que ser as mesmas métricas. O percentual de aprovação, o percentual de... que ignorou e afins, que aí a gente não vai ser o mesmo IPR, mas eu acho que vai ser a forma que a gente vai conseguir comparar melhor.
Eu acho que valeria a pena a gente pegar alguma, algum repositório ali. E comparar alguma lib que a gente usa pra caramba, como o Microsoft Toolkit e o Person, não que o Person seja uma lib, mas... alguma coisa interna sabe e alguma coisa de produto e aí eu acho que vai ser uma uma parada legal se a gente colocar o que o ti num num num reputia sei lá
três, dois, e colocar o Code Rabbit num report no tier um, aí acho que vai ter uma boa separação dessas responsabilidades.
E eu acho que não necessariamente a gente precisa... por isso que eu falei das métricas de qualidade ali, sabe? Eu acho que não necessariamente a gente precisa pedir para os devs a opinião deles Acho que a gente vê ali se o Code Rabbit aprovou, se a quantidade de titlagens que foram postadas
A gente consegue, o Tia aprovou a quantidade de threads que foram postadas ali e foram resolvidas, ou foram comentadas, o tipo de comentário que está naquela thread, e assim por diante. Eu acho que a gente já consegue ter uma visão bem legal do que é pedir para os outros desenvolvedores. E é por isso que eu comentei do QualityMetric.
Tipo, é o ideal e nada impede também, qualitativamente, a gente entrevistar alguém, pessoas ali pra pegar esses inputs, né? Mas... Concordo que a gente deve puxar essas métricas por nossa conta mesmo.
Só fico na dúvida se a gente escolhe o Code Rabbit pra Tier 1 e o XI pra Tier 2 ou 3, por exemplo, aí vão ser naturezas de... aplicações muito diferentes dependendo
É... Então.
A gente estava discutindo um outro fórum sobre review, automatizados.
Um dos pontos que a gente estava discutindo ali é que assim, em termos de qualidade né, por exemplo, She vs. Code Rabbit em termos de qualidade de review, claro, o Code Rabbit... Na minha opinião, até agora, ainda é muito superior ao Sheik, em termos de interação, em termos de tudo mais, né? E aí...
Aí, em alguns casos, a gente tem aplicações que são mais críticas, ou seja, se essas aplicações são mais críticas, tipo o Tier 0, Tier 1... Na minha opinião, elas deveriam estar por hoje com uma ferramenta melhor, mesmo que o custo seja mais elevado, porque eu estou lidando com uma aplicação que pode derrubar a empresa.
Comparado ao CHI, as aplicações poderiam estar trabalhando no TIER 2, TIER 3 ali tranquilamente. Fica uma grande massa também de IPRs. Então assim, eu não vejo problema de a gente deparar o Tier por ferramenta. Claro, se eu rodar o CodeRapt pra 100% das aplicações...
O volume é muito grande, talvez, e talvez aumentaria muito o custo, mas eu poderia delegar o Food Habit para aplicações mais críticas, para fazer o processo de review delas. Então, assim, vamos ver o problema da RFC onde a gente separar, tá? Ah, beleza, é um argumento bom. Tudo bem a gente separar, mas talvez os critérios de qualidade devam ser os mesmos, né?
essas métricas de qualidade, métricas de velocidade, porque senão a gente vai comparar coisas muito distintas, né? É que assim... Naturalmente, independente dos dois ali, a qualidade sempre vai ser diferente, tá? Só tô falando que o CodeRapt, ele tem uma qualidade superior em termos de code review, né?
Tipo, eu acho difícil a gente chegar no mesmo nível no XI, sabe? A gente tá comparando, a gente tá tentando fazer uma solução de Code Rabbit interna. Contra uma empresa que é especializada nisso, que tem um monte de gente trabalhando nesse processo diariamente, revisando e melhorando todos os dias, versus a gente que está nesse momento trabalhando nisso.
mas depois de um tempo a gente não vai trabalhar mais nisso, ou seja, a gente não tá inteirando o tempo inteiro em cima desse negócio pra deixar ele melhor, então assim tentar comparar os dois pra manter a mesma qualidade Eu acho que é inviável pelo tipo do trabalho que a gente faz aqui. Não é corda acreditas, né, sem especializar em code review.
Concordo.
É, acho que dado esse ponto, é mais a gente pensar nessa forma de instrumentar melhor o Code Rabbit, olhando pra... essas aplicações mais críticas eu concordo com o mano também que eu acho que a gente precisa ter dar um banho de loja para galera né tipo como é que usa pelo menos para essas
As pessoas que a gente liberar, né, daqui a pouco ela ainda tá vigente, né. Acho que vale a gente estressar um pouco mais essas licenças que estão liberadas antes da gente pensar em expandir para uma solução enterprise e afins. Tchau, tchau!
eu acho que temos um plano sobre esse ponto aí só pensando né tipo é a gente melhorar essas métricas de qualidade do code rabid Só que mesmo um Rapport R0, um CodeRapt, ele vai ser um copiloto neste ponto, ele vai ser... não copiloto, né, mas... Ele vai revisar, ajudar a revisar, mas vai ter o human in the loop nesse ponto, né? Pra essas aplicações críticas, né? Tipo, não vai ter um auto-aprove.
É do lado do Code Rabbit, né? Penso eu.
Mesmo nessas educações mais críticas? Não, ele vai aprovar, só que... Não vai mexer, né? tipo não vai emergir automaticamente ainda é tipo ele dá uma prova né e ainda precisa de um review humano de um cordial né É um processo, só que o ponto é que a partir do momento que eu abro o PR, deveria reduzir drasticamente... A partir do momento que não, que o CodeRabbit aprova um PR...
O tempo que o humano levaria para realizar deveria ser reduzido ao máximo possível. Poderia ainda ter auto-merge, isso é uma estratégia do repositório. automerge poderia ainda ter, mas não é que o CodeRabbit está fazendo merge sozinho. Isso é uma regra do repositório de merge automaticamente quando todas as...
Os critérios foram aceitos.
Isso já acontece hoje, por exemplo, o Pyerson é um tier 1, sabe? E ele tem auto merge com o Merge Kill, quando eu aceito todos os itens, ele merge automaticamente. Mesmo que o aprove venha de um bote.
Entendi. Então, tipo, acho que tá faltando uma caixinha aqui, talvez, né, antes da validação funcional, porque, tipo, a gente colocar... o humano para validar alguma coisa só depois que a ferramenta de review deu o ok, né? A gente tinha até falado disso na brainstorming, sei lá, no passado.
Aí, é, é uma boa forma de a gente instrumentar assim, né, real.
Vocês acham que daria para a gente configurar o CodeRabbit 1Key direto nos repositórios sem a gente pedir para o pessoal? Fazer isso?
Sim, eu tenho o processo para fazer isso já, lá no repositório do iallup, eu instalo o workflow do... do agente, diretamente no repositório, sem abrir PR. Ele abre um comitê da March e aplica as configurações. E aí ele também adiciona as configurações do CHI para habilitar ele também nos repositórios.
Dá pra replicar isso automaticamente em vários repositórios, se a gente quiser.
Sempre é bom, cara, porque eu acho que se a gente for depender de destruir o pessoal, acho que vai demorar bem mais pra gente restaurar essa POC. O que a gente precisa é ir lá e fazer. Sim, concordo. Eu acho que, como é por síntese... a licença do CodeRabbit, eu não acho que há problema em configurar o repositório para aceitar o review do CodeRabbit, mas...
aí ele só vai trigar se a pessoa que abriu o PR tem o SIT, né? Dã...
Sinceramente, eu não sei se essa limitação vai se aplicar dessa maneira. Vale a pena testar.
Porque tipo, se a pessoa não tem o CIT, mas aquele reputado tem CodeRaptor, eu imagino que ele não entregaria, né? Mas... Pode ser a prova. Posso falar uma ideia que eu acho que não faz sentido, mas pra mim tá fazendo sentido? Por que que a gente não coloca um feat pro Tee e fala pro Tee, naquele PR que foi aberto, ele solicitar o review do Project?
Ou aí a gente... ou aí a gente luta, sabe? É... porque isso vai cair tudo com um único usuário, tá? E aí vai acontecer o que aconteceu com... Ah, o Red Limit, né? É. Eu estourei o limite em uma tarde e eu tô até agora, até hoje ainda, com um rate limit de 1 PR por hora.
Porque assim, ele tá lá ainda, ele tá lá ainda rotando ainda, então enquanto tá abrindo PR ele tá, ele não tá zerando a contagem. Mas tem uma coisa, ele, pelo que eu entendi quando eu falei com a Bávia e o rapaz lá, o gringo Você não tá limitado às 10 dos teus usuários. Em teoria, o seu limite é basicamente o count da organização inteira de seats. Então, você recebe por pessoa 10 reviews por hora.
Você tem 10 licenças, você tem 100 reviews por horas, 1.000, 10.000, e assim por diante Deveria ser isso pelo que eles me falaram, mas eu não posso afirmar categoricamente Talvez isso aí valha a pena... jogar no canalzinho CodeRapt lá e confirmar com eles É, eu não vi isso aí não, tá? Normalmente eu tô com...
Eu não sei se você já desativou, não cheguei a olhar hoje o CodeRabbit, mas a gente pode fazer um teste novamente. Coloco o IA... e a loop pra fazer o processo
e a gente vê ele abrindo várias PRs e solucionando revisão. É que isso daí eles falaram que é configurado por usuário, né? Por site, né? o default eu acho que é isso que o Harold falou e eles falaram que você que a gente pode configurar o sítio daquele usuário para isso daqui que o Evandro falou. Ah tá, beleza, pode ser.
Eu que eu li isso na documentação, né? E eu tô vendo pelo que tá rolando.
Por ser que estamos com o coração parado.
Tá, aí só para a gente ver como é que a gente estrutura esse ponto para a semana. A gente precisa conhecer um pouco mais como que o CodeRabbit a gente configura ali ou a gente já pode entender, ah, vamos colocar o CodeRabbit pra... ativizar tier 0 e 1 ou até 2, dependendo, não sei, só que ainda vai ser limitado às pessoas que abrirem os P.E.R.s
E não PRs para aquele reto, né, no caso. E a gente colocar esse mecanismo, né, tipo o AutoProbe. Falta pro... não, né? Tipo, a gente só liberar pro humano revisar depois que o CodeRapt, de fato, ele deu aceite ali da... é do PR ou alguma coisa acontecendo imagina que deve ter algum circuit breaker alguma coisa de que o autofix do codirection não consegue revisar não consegue
corrigir aquilo que ele apontou, aí vai precisar de um humano a mim para intervir. Esse ponto aí que você comentou, tá, de...
aí aprovou tá esse é um é processo manual tá assim tipo é acordo você tem que entrar em contato com os devs, chamar eles, gente olha só o processo é esse Você só vai revisar depois que o CodeRapt der um ok, ou se talvez teve uma label lá de tipo, esgotou todas as tentativas, né, possível, né. A gente não tem hoje um mecanismo de bloqueio automático.
por dev fazer isso tá então assim se a gente quer fazer validar esse processo né a gente tem que chamar os devs e acordar com eles eu o processo Não dá pra configurar isso, né? Não, não dá pra configurar.
É, mas como são poucas licenças, eu acho que dá para a gente fazer esse acordo com o pessoal ali. O ideal seria... Acho que já tá assim, na real, né? Existem times completos com seats do Code Rabbit, então se tivesse uma pessoa com seat e outros três do mesmo time sem, aí acho que seria...
Problemático, mas... Se a gente coloca a galera do mesmo time ali pra revisar... Pra essa POC, né? Eu imagino que... Não vai ter muito problema.
Oi Evandro, eu acho que eu até peguei um negócio legal pra gente tentar fazer no Ti, velho. Não sei se tu já fez. O que é colocar todos os reviews, todos os learnings do CodeRapt até agora já no Tiver. Ah, boa ideia. Não tinha pensado nisso. É, a gente consegue exportar o CSV, ó.
De repente o Tio fica mais inteligente agora. Até porque, cara, na primeira leva, em julho, A gente tinha acumulado quase 300 warnings, só em 15 dias. É, e aqui agora a gente tem 412... 512!
Eu vou fazer uma ingestão lá, vou converter aqui. Obrigado, Manu. E falando nisso, eu tô terminando de corrigir um probleminha na minha CP aqui pra... subir o Onushi, depois que subir eu devo ter arrumado aquele bug na PR do Aurélio e a gente vai poder testar a integração com o conteúdo do Jira.
Boa!
E a gente tem falado aqui, mas tô na dúvida de como que a gente cria acionáveis aqui para a gente andar com essa... ou como que a gente pode se dividir, até falando também de outros pontos, né? Eu não sei se você já criou cards ali, Aleph. Mas na semana passada a gente tinha falado do trigger do AI loop aqui, né?
tem aquele barra gol barra vai lá e faz o nome do comando a gente pode ver mas é que horas que ele começa aqui né que eu acho que já vai ser um grande ganho ali pra quem está implementando no dia a dia né para reduzir carga cognitivo ali ter que pensar qual comando precisa invocar e afins é eu acho que não sei se é algo que você gastaria semana
para implementar, mas eu acho que poderia ser uma prioridade aqui. O outro ponto da semana seria a gente olhar para ser instrumentação melhor do Code Rabbit. Queria ver o que vocês querem, como é que a gente pode eh.

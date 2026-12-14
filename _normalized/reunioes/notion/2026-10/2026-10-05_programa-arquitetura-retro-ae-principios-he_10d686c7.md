---
title: "Programa Arquitetura: Retro AE & Principios HE"
date: 2026-10-05
datetime_madrid: "2026-10-05 16:03"
datetime_brt: "2026-10-05 11:03"
source: notion-meeting-notes
notion_page_id: 3f0ed3be185b81f7aaddeafd10d686c7
notion_url: "https://app.notion.com/p/3f0ed3be185b81f7aaddeafd10d686c7"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5483
raw: _raw/reunioes/2026-10-05_programa-arquitetura-retro-ae-principios-he/notion-10d686c7.md
raw_id: reu-2026-10-05-programa-arquitetura-retro-ae-principios
---

# Programa Arquitetura: Retro AE & Principios HE

## Resumo

### Tarefas
- [ ] Aprofundar estratégia de entrega para Home Equity (cenário A vs B)
- [ ] Mover Filipe L para a frente de Home Equity
- [ ] Repor Vinícius Sousa e Akira ou trazer novas pessoas
- [ ] Definir estratégia de público para migração de Home Equity
- [ ] Avaliar se começa desde acquisition ou apenas após PQ em Home Equity
### Progresso
**Retrospectiva Auto Equity**
- A métrica de cobertura de público revelou que dentro de cada segmento havia muitas exceções, exigindo tratar casos de borda ao invés de apenas grandes blocos
- Em seguros, praticamente todas as seguradoras já estão suportadas na nova arquitetura
- Autosserviço representa apenas 1-2% da conversão; os 98% dependem de operadores humanos
- Portal de operações em Auto Equity foi priorizado tardiamente, causando problemas de conversão
- A esteira nova trata refluxo na interface e implementou melhorias em relação ao processo atual
**Princípios para Home Equity**
- Nova arquitetura nasce atendendo autosserviço, IA e operação dos consultores simultaneamente
- Portal de operações deve ser construído primeiro, autosserviço assume conforme fica pronto
- Experiência modular: cada cliente vê apenas o que se aplica a ele
- Multicanalidade com status únicos em todos os canais (web, app, WhatsApp)
- Esteira nasce com eventos e dados para acompanhamento desde o início
- Não linearidade garantida pelo orquestrador, independente do canal
**Estratégia de Entrega**
- Duas alternativas em discussão: ponta a ponta simplificado (cenário A) vs início do funil robusto até laudo (cenário B)
- Cenário B evita impactar campanhas de marketing e complexidade jurídica/terceiros do final da esteira
- Home Equity tem muita complexidade com terceiros (PipeFi, ONR, Oxy, assinaturas certificadas)
### Bloqueios
**Aprendizados de Auto Equity**
- Conflito de direções entre priorizar portal de operações vs autosserviço/agentes conversacionais paralisou os times
- Time sentia culpa ao desenvolver portal de operações, como se estivesse errando ou replicando o antigo
- Opiniões divergentes de diferentes lideranças (GT, business owners) criaram dualidade com as direções acordadas
- Tentativa de escalar migração antes de ter funcionalidades prontas
**Lições Aprendidas**
- Taxa de conversão deve ser igual ou maior que arquitetura antiga antes de migrar
- Portal de operações é crítico para fechar gaps de conversão, não pode ser negligenciado
- Poderia ter começado pelo portal de operações ao invés de autosserviço
- "Básico" não significa menos complexo - operação tem processos muito complexos que precisam ser atendidos
- Não investir em discovery longo para estado da arte, fazer o necessário para conversão
- Portal de operações é transitório, mas precisa funcionar bem durante a transição
**Preocupações Home Equity**
- Rebeca preocupada com crescimento em 2027 sem melhorias no portal, operação já está no limite
- Processo manual em Home é mais complexo que Auto
- Risco de impactar capacidade do time de Auto Equity que ainda não finalizou
- Trust precisará trabalhar em validação de composição de renda familiar
**Decisões de Alinhamento**
- Prioridade é não perder capacidade em Auto Equity, mesmo que Home atrase
- Manter comunicação fluida para evitar conflitos e mensagens contraditórias aos times
- Objetivo final é migrar 100% para nova arquitetura e fechar a antiga

## Transcrição

Obrigado pela companhia.
Você tinha montado o material que você queria mostrar no último comitê, né? De repente usar esse como... Olha, eu até caí nele aqui, não sei se de repente... Aqueles slides lá da montagem...
A gente não tem ninguém remoto, né? Então dá pra fazer aqui.
Sim. Junto com o chefe. Ah, você faz escala em Madrid, hein? Faço escala em Madrid, bem.
Para mim é um pouco mais puxado. É? Você está no meio, então. Mas tem voo direto de Valência para o Rio? Não, eu falo de Valência para cá, não tem. Não tem, né? Não tem. A pista é muito pequena para fazer esse tipo de voo de avião.
Então, aqui eu apresentei alguns slides, né? Eu tinha compartilhado com você antes, acho que é uma das primeiras aprendizadas que a gente teve durante o trabalho. É que a gente metrificou o programa olhando a...
da arquitetura, e que a gente ia pegando grandes blocos desse público e atendendo, e a gente ia ter um número menor de exceções para lidar. poderia avançar nesses blocos, os blocos cada vez ficariam menores na medida que a gente ia priorizando os principais, mas o que a gente acabou vendo é que dentro desses próprios blocos, cada segmento de clientes tinha um número.
Quando a gente chegou à conclusão que a gente muito provavelmente teria que olhar quanto da faixa de clientes que a gente tinha dedicado à nova arquitetura. olhar para dentro da... sem tentar tratar essas exceções, ou a maioria delas, né? Acho que foi um aprendizado para... Ele... alguém incluiu um pouco de seguros? Seguros é um pouquinho diferente, porque essa métrica também está muito ligada à quantidade...
de ofertas que a gente pode dar para os clientes, então a gente tem isso muito atrelado às seguradoras que a gente procurava na nova arquitetura.
era responsável por uma fatia grande, e aí a gente ia adicionando novas seguradoras e teoricamente isso seria o suficiente para a gente aumentar esse público. Hoje é um parênteses curto aqui, em seguros a gente praticamente já está suportando todas as seguradoras desde o último.
Mas aí o que a gente acabou chegando de conclusão é que é importante focar na construção de features ainda para os operadores humanos para a gente fechar esses gaps de conversão.
tem muitas exceções a serem tratadas, a gente tem que buscar uma maneira mais genérica de editar os leads ali, de forma que a gente consiga não tratar exceção a exceção, mas tentar ser capaz de ter uma maneira de... É ser genérico o suficiente nessas edições e tratar várias exceções ainda com o apoio de humanos à medida que a conversacional...
enfático em dizer desde o início que a gente tem um por cento, dois por cento de conversão em autosserviço, em autoact. Se a gente não atender os 98% a gente não vai conseguir mudar para uma nova arquitetura. E esses 98% hoje são, coaching, hoje são os operadores humanos que estão fazendo. Aí, assim, eu acho que teve uma...
Um casamento de expectativas à medida do que a gente foi avançando, no que a AI Factories e a gente eram capazes de atender. Sim, eu acho que o conceito é, vamos fazendo uma mudança na arquitetura.
Então esse é o objetivo, desde esse ponto de vista, esse objetivo de desenvolver tudo que precisamos ter para poder fazer isso, em qual é o processo de escalado para migrar o penasado do modelo antigo ao modelo moderno. Mas como premissa de tudo isso é que temos que ter a mesma taça de conversão. Se não atingimos a taça de conversão, não tem nenhum sentido fazer uma mudança de arquitetura, nem de nada.
A arquitetura pode ser muito melhor, mas se não temos a taxa de conversão original, temos um problema maior, que é o problema que queremos resolver com a nova arquitetura. Primeiro de tudo, o mais importante é que a taxa de conversão tem que ser a mesma ou maior que a taxa de conversão que tínhamos no modelo antigo e na arquitetura antiga.
Esse é o ponto de partida. Uma vez que já temos isso, aí já podemos começar a mudar a operação, a escalar, a crescer, extrair todo o benefício da nova arquitetura ser bem importante pela frente, mas o primeiro e mais importante é a taxa de conversão e a taxa de conversão tem muito que ver com o portal de operações, com as capacidades que os consultores têm para resolver esses casos, esses cases, que são menores, mas que são muito importantes para...
Eu tinha uma dúvida também. Além disso, aí eu queria opinião mesmo e provocação. O problema foi que a gente foi indigênua demais ao mapear os casos de uso e não cobriu a operação, achando que a autosserviço ia suprir? Ou foi realmente falta de mapeamento de casos de borda, da gente ter uma fundação mais robusta?
Eu acho que parte do problema foi essas conversas que tivemos há seis meses sobre o portal de operações que, por um lado, estava o Renato insistindo em termos muitos casos, cuidado com isso, etc. Por outro lado, estava eu insistindo, cuidado com fazer um desenvolvimento de um portal de operações enorme, costoso, etc.
Porque estamos automatizando.
Então, no futuro não vamos precisar de um portal de operações, porque não vamos ter consultores atendendo mais que o transbordo dos agentes conversacionais. Então, tínhamos um pouco esse treido entre a necessidade de ter para manter a praça, e a necessidade de mudar toda a praça valêntica e, portanto, cada vez menos relevante o portal de operações.
É, aí isso aí gerou um outro efeito que é os times ficaram congelados, sabe, eles não sabiam em que direção seguir. De um lado vinha o Ricardo e falou, não, a gente precisa insistir na parte ali porque os agentes vão substituir, e de fato vão, né, mas a gente tinha um outro lado que a gente precisava do porta-da-operação, mas aí o time não conseguia priorizar o porta-da-operação porque tava tentando alinhar com o IAFECTO pra fazer, ah não, se o IAFECTO resolveu não precisa fazer.
E aí ficou nesse ponto aí de dualidade.
Não teria sido tão difícil.
essa consciência. Mas é o que você está falando, Aurélio, é que na prática, no dia a dia, isso não... Na prática, no dia a dia, sempre o time estava com um conflito. Porque eu vou te falar agora, seguros. Seguros está super mapeado hoje, os passos que a gente precisa dar no portal de operações.
Mas eu entendo que dá... Tô trazendo um exemplo de seguro de fígito.
Perdeu-se muito tempo, fanalizia. Não sei se é 100% comparável, porque a operação de seguros majoritariamente dependia do AGM.
lá em seguros ou autosserviços, a gente sempre demorou muito tempo a gente fazer o autosserviço vingar e é claro que a gente precisa de um portal de operações. Então eu lembro que em seguros a decisão foi, vamos começar pelo novo AGM, que o Aurélio tenta emplacar há anos e conseguiu, e depois faz o autosserviço.
Então eu não sei se é uma comparação justa, mas sim, eu senti isso, o time ficou paralisado, realmente. Mas ó, seguros também, tá? Seguros também, tá? Também, porque assim, agora a gente tá com problema de conversão em seguros, tá? E aí é, relacionado ao todo, a nova arquitetura, sabe? E aí é, a gente deixou pra priorizar a FIT, que era importante pra operação, agora no final. Não é que... A FIT é importante pra operação no portador de operações. No final, no portador de operações, sabe?
E aí é, que a FIT era importante pra conversão.
E se inseguros é tudo pelo orçamento. É 90% o orçamento. O impacto é menor, mas no final vai continuar. e tal, podíamos ter começado por lá, ao invés de começar pelo autosserviço. Então, um aprendizado é, não temos que começar pelo autosserviço, porque se pensamos no negócio, a taxa de conversado, os volúmenes, autosserviço é menos relevante.
Poderíamos ter começado com portal de operações. E logo o conceito de tratar de escalar a migração antes de ter as funcionalidades listas.
Era formalização. Foi a carterização no Q2 e a formalização no Q4. Isso. Quando entrou a formalização no Q2 eu lembro que crédito e comercial estava para Q3 e para Q4. Mais uma... Outra coisa que eu acho que também gerou uma certa confusão para os times foi...
De um lado, por exemplo, a gente tinha uma direção, ou seja, acho que esse grupo aqui estava... Claro que a gente precisava fazer, mas quando chegava, por exemplo, nas reuniões de sexta-feira que acontecia do GT, né, que envolvia... tinha o Fábio, tinha o Lucas, o Esperandino, por exemplo, aí vinha outras lideranças, ah, não, mas eu acho que isso aqui deveria ser autosserviço, isso aqui deveria ser o agente, e isso gerou uma dualidade com o time, porque, assim, pô, são os business owners da discussão, né, e aí entrava em conflito com o que a gente tinha de direção também, né, e isso também pode acontecer, por exemplo, com a Rebeca, né.
Foi olhando a volumetria, junto com o Lucas, analíticos e todo mundo apertando a mão e falando, não é aqui. Então, mas aí, quando a gente começou a bifurcar opiniões, ficou essa dualidade. Eu senti mesmo isso no time, que o pessoal meio que fez as coisas no portal de operações com muita culpa.
Ah, e precisa fazer o portal de operações, porque parecia que a gente estava errando, sabe? Eu sentia essa dor no time. Não, e até hoje, assim, na última reunião, parece que, não, se a gente está fazendo uma feature no portal de operação, significa que a gente está replicando o antigo.
Na verdade, não. A gente está replicando... inclusive se é só para seis meses, mas precisamos também, porque se não, não temos a taxa de conversão. Se não temos a taxa de conversão, não podemos mudar a operação, a arquitetura, não avançamos. O que não vale a pena é investir em desenhar a melhor solução de operação, ali assim.
É isso que não vale a pena. Fazer um discovery, às vezes, de um mês, para entender como que a operação vai querer trabalhar nisso aqui. Não, não faz. Faz o que é necessário para fazer a conversão.
Na prática, o que é mais importante é como tomarmos as coisas necessárias para mudar.
Portanto, começar com um foco em funcionalidades que precisamos ter, não portando operações e a partir daí, em forma de trabalho plano.
sem perder, que o portanto operasso é transitório, que temos que fazer algo o mais básico possível, porque dentro de um ano, claramente, não vamos estar usando já. Eu acho só importante a gente pontuar que o mais básico não quer dizer menos complexo, porque tem algumas coisas que a operação faz que são muito complexas, e aí às vezes parece que a gente está complicando demais e não fazendo o básico.
Eu acho que a gente precisa acertar essa expectativa, porque uma coisa é uma solução que precisa, né? Eu vejo isso muito porque o time de design faz os mapeamentos de como a operação funciona para traduzir isso em uma solução e como a operação funciona é muito complexo e o nosso trabalho é justamente tirar essa complexidade e aí às vezes
A gente leva e parece muito complexo, pode ficar aí, será que a gente tá indo muito não fazendo o básico? Eu acho que é não buscar o estado da arte, isso eu concordo, realmente não precisa. E aí do ponto de vista de produto de experiência, o Material Y tá lá, não é o design system mais moderno, ele é super fácil de lidar, tá robusto, dá pra fazer bem simples mesmo.
Não desemos esse tipo de conflitos rodando durante semanas.
Então, assim, quando a gente fala que a gente tá criando as coisas no portal, a gente tá fazendo esse exercício pra entender se, de fato, as coisas ainda estão fazendo sentido? Eu acho que não. Porque eu tenho essa sensação de que tem uma complexidade muito grande na operação, porque não tem...
simplificar, entendeu? Sim, eu concordo. Acho que a gente não está olhando dessa maneira crítica, mas dando um exemplo. Em home tem uma etapa da esteira que a gente usa o PipeFi, que é jurídico, para usar o PipeFi, que é uma ferramenta externa. Então um dos trabalhos que a gente deveria fazer é internalizar o PipeFi no portal de operações com uma visão de Kanban, porque o que o PipeFi faz é só uma visão de Kanban para como os contratos estão andando.
E isso é muito complexo, porque eu tenho que entender como é que esse campo funciona, quais são os critérios nesse meio-tempo do que você está propondo, criticar esses critérios e falar se isso ainda faz sentido ou não, e aí traduzir para uma nova solução dentro dos portais de operações.
Então, quando eu quero dizer complexidade, é menos sobre o processo em si e mais a forma como é feita hoje que a gente não pode ignorar. Porque se a gente faz um portal de operações que não atende a forma como é feita hoje, a operação quebra momentaneamente. Momentaneamente ela quebra e a curva de aprendizado é maior. Mas durante o auto-act inteiro, a gente questionou muito como a operação trabalhava, tá?
Ou seja, a gente não necessariamente replicou tudo da mesma forma que a operação. É que eu acho que não foi uma crítica ativa, como a Nalu tá proposta. Foi uma coisa que a gente viu e falou, isso aqui a gente pode tirar, não foi uma coisa de olhar o todo. É, a gente ia etapa por etapa e ia reformulando, tanto é que assim, muito da forma como está o portal da operação, até como a operação trabalha hoje, mudou muito da forma como a operação realmente está no dia a dia, que a gente trouxe um outro conceito de tarefas, tarefas menores, que são assim.
Por mais que a gente está replicando a operação ali, de certa forma, uma parte, ela foi desenhada de uma forma que a gente consiga automatizar aquele pedaço sem grandes impactos. E hoje a gente não tem, pelo menos na operação atual, não está muito claro, porque uma hora ele edita a informação ali, edita lá, edita aquilo ali e tudo isso é uma tarefa.
Ou seja, eu não tenho um início, meio e fim. Não, a gente otimiza e com certeza houve melhoria, houveram melhorias quando a gente passa do que acontece hoje para o portal de operações novo. Isso com certeza, mas acho que não nessa maneira provocativa que a ANALU tá fazendo, de olhar o todo e falar se isso faz sentido ou não. Foi muito no dia-a-dia de falar, até porque a nova esteira, ela trata refluxo, ela é feita pra tratar refluxo na interface, então, teoricamente, algumas tarefas que as pessoas consultoras faziam no MDO não vão fazer mais.
porque isso vai ser feito automaticamente em interface, ou já está feito. Então, melhorias foram implementadas, não é que a gente está colocando as-is, né? Isso, não é mais as-is, né? Então, é isso que tem que ficar tranquilo. E em home a gente vai ter que fazer muito isso, porque home tem muito questionamento sobre a forma como o pessoal trabalha, né?
Sim.
para as operações. A gente fazia parte do fluxo SIS dentro da nova arquitetura. A gente tenta não mudar coisas demais e fazer pensando primeiro nesse cenário, depois a gente pensa em como evoluir o autosserviço. O autosserviço de back-office comercial evolui em paralelo.
A gente segue enxergando o IA como um canal independente e a conversão é a prioridade máxima. Esses foram os princípios que o time levantou ali.
Ah, aqui foi o material que a gente fez o rostrinho com a Rê, né? Então, pra dar contexto, eu juntei todos os...
documentos, as documentações que a gente tinha sobre home equity, tanto o mapeamento exíscuo como o mapeamento futuro, do ponto de vista de blueprint de serviço juntei com transcrições de reuniões que a gente discutiu e a Rê também fez a mesma coisa do lado dela, a gente elaborou premissas e juntou as nossas visões
Aqui são premissas de como a nova jornada tem que se comportar, então ela se adapta ao perfil de cada cliente, resolve a burocracia por ele e mostra o que está sendo feito, com status a qualquer momento, em qualquer canal. Então nasce a arquitetura já atendendo ao autosserviço IA quanto à operação dos consultores.
E a autosserviço ganha espaço à medida que fica pronto. Para o cliente é uma experiência modular, cada pessoa só vê o que se aplica a ela. Então aqui vários casos de uso, tem cônjuge, não tem, vai compor renda, não vai. A gente guia a pessoa até a oferta. Então a experiência ela guia a pessoa até a oferta, mas durante a contratação a gente deixa a pessoa seguir o ritmo próprio, com o status sempre visível.
No sentido de que são documentações complexas para pegar e às vezes a pessoa vai precisar de mais tempo para resolver. A gente mostra a burocracia que a gente está resolvendo para a pessoa. Hoje a gente resolve muita coisa pelas pessoas e a gente não mostra.
Então aqui traz um valor agregado para a experiência, porque a gente seria o único fornecedor do mercado que faz isso, então mostra para a pessoa também a fricção que a gente está tirando dela. E a gente só pergunta o que a gente não sabe e explica sempre o porquê que a gente tá perguntando. A experiência já funciona mais ou menos assim hoje, mas como ela vai só até oferta não é tudo. Pro negócio, então, é uma só esteira para todos os canais.
A gente nasce cobrindo autosserviço e operação, o portal de operações, e o autosserviço assume conforme ele vai ficando pronto. Acho que aqui é muito do que a gente falou. Constrói o portal de operações primeiro, a base, e vai trazendo o autosserviço e então essa camada em cima.
status únicos em todos os canais, então a ideia é a gente trabalhar a multicanalidade, que todos os canais estejam conectados e a gente consiga dar para a pessoa visibilidade em qual parte ela dá da esteira, independente se ela acessa via web, app ou whatsapp, que não existe hoje, mas a ideia é a gente preparar para existir e a esteira nasce com eventos e dados para acompanhamento.
Isso aqui foi um aprendizado de Outliked também, que a gente, ela no primeiro momento nasceu E a gente falou, a gente põe os dados depois e a gente começou a ver que precisava dos dados desde o começo. Então a gente parou e colocou os dados e isso ajudou a gente a tomar várias decisões, não só de experiência, como também de caminho para seguir.
O único conceito de esteira, vamos ter o canal IA, o agente comercial, e o agente comercial realmente já não tem uma esteira. de uma conversa aberta que pode ter diferentes caminhos, como o cliente vai respondendo, como vai captando dados, etc. Essa é uma das flexibilidades que queremos ter na nova arquitetura, essa capacidade de não ter que ser necessariamente sempre o mesmo processo linear, mas avançar, acompanhando com o cliente para maximizar a conversa e criar logo o processo.
Concordo. Eu acredito que a premissa ali, uma experiência modular, né, cada pessoa vê o que se aplica a ela. Eu acho que essa premissa já atende essa não linearidade do WhatsApp, mas a gente pode, de repente, reforçar a experiência modular independente do canal, porque aí fica claro que não é só...
É, assim, no final do dia ainda a gente tem o orquestrador de tanto... Ele que é a esteira, de certa forma. Ele tem o espaço, os macros que precisam ocorrer. Independente do canal.
É o ponto de a gente ter a mesma experiência em todos os canais, no sentido de que essa modularidade é garantida independente do canal.
a arquitetura vem depois da PQ, certo? Aqui, aqui não, em AutoEdit.
depois da PK e pra frente. Faz sentido a gente pensar aqui em pegar desde trás, desde acquisition, porque isso é algo que a gente não, que a gente não fez pra Auto-Equit, certo? Só uma dúvida, se não, beleza. E o outro ponto é... Aí é mais tático, na migração para auto equity, a gente foi quebrando por segmentos. Então tinha o segmento ouro, não ouro, eu acho que isso também tem alguma discussão para a gente fazer aqui, se aquela é a melhor estratégia e no caso de seguros, até pela característica, é aleatório.
A gente abre aleatório e não tem perfil. Eu acho que esses dois pontinhos, a gente pensasse, faria sentido subir upstream aqui, pegar a esteira que ainda existe toda e o segundo ponto quando a gente for decidir estratégia de público. Eu acho que é bem complicado a gente pegar a esteira toda.
Por quê? a gente estaria mudando muita coisa ao mesmo tempo. Se eu pegar o topo do funil, eu vou estar impactando diretamente as campanhas de marketing e ads e tudo mais. Ou seja, qualquer alteração de ordem de campos no funil, no topo do funil, isso já impacta drasticamente a conversão.
Então, eu preciso mudar pelo menos de um ponto em diante sem que eu afete marketing nas campanhas deles nesse momento.
buscando essa manutenção, melhoria da conversar. Então não vai quebrar para o público? Então a gente não quebraria para o público, a gente tentaria ir até para fazer isso caber dentro do Q4. para a gente entregar essa parte inicial da jornada. Então, em vez de fazer um ponta-a-ponta, que sabemos que em Rombie seria impossível a 5% porque temos muita complexidade, sobretudo no final, a gente faria uma entrega mais robusta no início do funil que não tem o que segmentar tanto os públicos.
E a gente já teria uma entrega resolvendo dores significativas de Rombie. Como hoje. Eu falei isso com a Holly na sexta-feira. A gente estava falando se seria possível entregar para 100%. Se a gente não entregar a partir do orquestrador, que hoje dá para mim...
simulação que não existe, o lugar sempre está em malte, eu não consigo avançar com vocês, então qual é a dificuldade de entregar para 5%, que seria a meta, ou se entrega já para 100%? Acho que essa parte não deveria mudar muito. É, a gente vai precisar dar uma aprofundada um pouquinho melhor, mas é uma ideia, né?
Eu acho que agrega mais valor para a família em curto prazo também. proposta que a gente, ao invés de fazer a jornada completa, simplificada, que a gente fosse até o laudo. A partir do laudo é onde vai ser difícil, Romi. Que a gente tem a jurídica, que aqui é onde entra o pipefire. É que a partir do laudo já entra com terceiros, eu acho que aqui a gente vai ter muita dor de cabeça, porque eu entendo que com o auto já está muito automatizado, já estava autotisado.
Aqui não, ainda é muito manual. E vão entrar várias discussões de build or buy, eu continuo pagando esse terceiro ou eu internalizo no meu portal? Mas assim, ONR a gente não vai poder comprar. E aí também a questão de assinaturas, de documentos, que são extremamente complexos. Alto tem a B3, a gente não tem.
A gente também, por exemplo, a única assinatura, o tipo de assinatura que é viável para imóveis é aquele nível certificado e a gente tem que intermediar com o cliente a emissão de um certificado pessoal para ele poder assinar a nossa divulgação. Primeiro meu contrato vai para a Oxy para ser validado por eles para depois devolver.
Então a gente tem muito terceiro que eu entendo que vai ser diferente de alto. Não vai ser possível, mas vai ser mais complexo. Então isso meio que justifica até a gente olhar para a alternativa B. como alternativa viável, porque se a gente tentar fazer uma formulação nova de arquitetura que atenda ponta a ponta, a gente seguramente vai bater aqui.
Porque o tema é que, afinal, o objetivo é, em algum momento, migrar 100% para essa nova arquitetura e fechar a arquitetura antiga, em lugar de ter a dualidade das duas coisas em paralelo. Para atingir isso, precisamos atingir a taxa de conversão e escalar a todos os casos. No final do dia, a pergunta é qual é o melhor caminho?
caminho mais rápido para poder chegar a esses dois objetivos, porque independente do caminho, se temos um 3% de operação que ainda está correndo na arquitetura antiga... Temos o justo, o mantenimento, todos os problemas, então para mim isso é um pouco opunto. Qual é o caminho mais rápido para pedir a taxa de conversado e escalar a todo o público, a 100%?
E essa deveria ser a pergunta.
Se temos certeza sobre isso, que este caminho B nos vai permitir atingir mais rápido esses dois objetivos.
Essa é a ideia ainda, mas a gente precisa se aprofundar ainda, a gente deve colocar mais algumas ideias agora durante a imprensa para ver qual seria a melhor estratégia.
e depois ir avançando, etapa a etapa, desligando elementos da arquitetura antiga. O que a gente não conseguia fazer em Alter Act. Em Alter Act a gente acaba tendo que substituir tudo.
Tipo, representar ele num cartório, representar ele em algumas coisas pra coletar dados, não sei. A gente já faz. Já faz.
um contrato, que significa que se eu for seguir por esse caminho eu vou ter que pegar a procuração de todas as pessoas. Mas é, pode ser que seja, é. Pode ser que dê, é. Mas é bem complexo.
O que envolve herança.
A gente tem um impacto, obviamente, disso por reduzir o capacete.
essa compensação, ao invés de esperar encontrar as pessoas para começar o time.
Mas aí o que eu tô entendendo é que de alguma forma a gente coloca em risco a AutoEquit e a gente não terminou ainda. Eu farei uma estratégia de não mexer em AutoEquit, deixo o time trabalhando... busco os outros times, por mais que a gente atrase o início aqui. Sim, e aí a gente levaria apenas uma única pessoa sênior, sabe, de autoact para home, né, só para poder ter o contexto, como por exemplo o...
Eu acho que a gente precisa, pelo menos, levar uma pessoa, senão a gente sai do zero e aí o time não consegue rampar, você fica dependente do outro time para entender estrutura, entender componentes, né? Eu preciso de, pelo menos, uma pessoa para poder ser...
A gente tem duas pessoas muito sênios ali, que é o Marcelinho e o Filipe L, né? E aí a ideia é a gente mover o Filipe L pra essa frente, né?
é levar alguma pessoa a nova auto-equity, vamos dar pra ser, não é? Perfeito.
Bom, acho que isso está programado para começar hoje, então se a gente mudar a estratégia, falar para eles, esperem ainda, vocês não vão ainda, talvez vocês nem vão, não vai ser um grande problema para a gente.
Sim, mas de novo, em um tema de capacidade, não queremos perder capacidade em autovelo. Não queremos perder, isso está claro. Temos que preservar isso. Outra coisa é que eu posso entender que para poder arrancar hoje, ou dentro de um mês, ou dentro de seis meses, em home equity, temos algum conhecimento, experiência específica em algumas pessoas que precisamos ter. Se resulta que algumas dessas pessoas, eu sei, estão em auto equity, tem a lógica, não é?
Então assim... Mais preço? A outra a gente pode fazer o rollback imediato dela pra garantir que...
É, mas Trust também me preocupa, porque em Roma a gente vai precisar de bastante trabalho de Trust, principalmente com a análise de composição de renda, que a gente vai ter que criar um novo componente aí que a gente não tem, renda familiar, que a gente tem que falar, e é o time que vai ficar responsável por isso, né.
É Trust que vai fazer isso? Deveria ser a responsabilidade deles, toda essa parte de validação de renda.
Aí, assim, de certa forma a gente tá movimentando uma pessoa de trânsito pra dentro do contexto de home equity, então essas coisas... Mas concordo com você, a gente tem que ficar atento com isso aí. É, ficar atento, é. E assim, o fato dela ser de trânsito, estar em Home Eco e precisar de trânsito, pode ser um benefício, pelo contrário.
Sim, são os dois contextos, porque o resto é composição de telas que já existem.
que eu não pedi pra ele ler. Não, eu pedi. Eu pedi pra ele... Resume pra mim esses pontos que ela mandou pra mim. Quando a gente tava falando de banguelas, eu pedi pra ele trazer o compilado lá do que a gente tinha decidido e ele falou, na sua conversa com a Nalu, vocês disseram que isso...
Mas eu não pedi pra você ler a minha conversa com a Nalu. Acontece comigo também, é porque quando você liberou o acesso pelo conector, ele pega com um fonte...
inicialmente, a gente vai rever basicamente o Vinícius Sousa, que é como...
que seria a pessoa que... é, de auto récord o Akira é de Trust a gente pode rever também mas basicamente a ideia seria a gente repor essas duas pessoas aqui ou trazer novas pessoas pra cá ou repor essas duas pessoas de onde elas saíram Esse é o time... Do que eu vejo essa desprestigia, eu acho que para o Tireiro vai ser bem importante. É bom, a gente vai dar uma avaliada... Fechem vocês como vejam, mas a conclusão é que não podemos perder capacidade dentro do time da Liga.
Se temos que arrancar o fome no último mês mais tarde, passemos. Mais tarde não tem problema, mas atrasar o fechamento da migração, durante o último mês, isso sim é um maior problema. E eu acabei dando detalhes demais lá, mas pra se garantir que a gente não tivesse perda de seguros, a gente também teve que fazer uma dança de cadeiras bastante complexa ali, mas aquilo é só.
Só um detalhe para garantir que a gente está coberto em seguros também.
Ok, Rebeca, alguma coisa que preocupe você em particular? Eu não sei se meio que já tirei da cabeça o 5% e pra mim sinceramente não é que vai fazer a diferença no resultado, mas pra 2027 o que eu tô vendo, aqui trazendo um pouco que dá dor né, a gente tá com zero melhorias até do OGBP, agora eu vou botar uma
uma BP senior, que tinha no time série de licença de maternidade, mas eu não fiz nenhuma melhoria nos últimos seis meses e a gente tá conseguindo ainda assim aumentar um pouquinho o meu volume ao longo da esteira, mas vou tomar limitação, não consigo com as pessoas.
Então, pra 2027 isso é importante. Quando a gente vai conseguir fazer o cenário A 100%, não sei se a gente tem uma visão disso. Eu, assim, eu não deixaria de fazer as coisas que você tem que fazer em Roma para poder melhorar, sabe? O ponto é só ele vai escolher só o que...
com algumas melhorias, porque estou consciente, não estou contando com isso para o 2027, para falar a verdade, vou continuar puxando, mas quando a gente puxa as coisas quebram muito mais rápido. Com certeza. Então, eu acho que essa é a visibilidade que a empresa precisa ter, que estamos aumentando o volume, batemos mais.
da esteira, mas a galera tá enforcada, porque é pessoas fazendo, aí não é muito manual.
Não é só visibilidade, estão dando certo? Sim. É a bio que mais precisa crescer em 2027? Acredito que não. Em originação, a gente sabe que também é... A gente precisa de muito investimento de CAC. Mas, estando todo mundo alinhado, estou tranquila. Esse é um ponto, né? É bem mais manual em home e o processo manual é bem mais complexo do que em off.
Vamos garantir que temos uma comunicação fluida neste fórum, para qualquer crítica poder conversar rápido. para evitar essas situações que falamos no auto equity, de conflito, de mensagens aos times que ficam rodando durante semanas e terminam sendo um problema.
Ok.
O que você chama? Pausa pro café. Almoço já. Almoço? Ah, é. Pro seu fuso horário, talvez.
Tudo bom?
E aí, tudo bom? Quero criar uma tarefa de... O nome tem específica pra quem? Só que se a gente faz isso, eu vou criar uma...

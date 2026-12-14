---
title: Agentes de IA para KTLO
date: 2026-08-24
datetime_madrid: "2026-08-24 19:59"
datetime_brt: "2026-08-24 14:59"
source: notion-meeting-notes
notion_page_id: 3c6ed3be185b8136b216d2a9e08f4840
notion_url: "https://app.notion.com/p/3c6ed3be185b8136b216d2a9e08f4840"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 6157
raw: _raw/reunioes/2026-08-24_agentes-de-ia-para-ktlo/notion-e08f4840.md
raw_id: reu-2026-08-24-agentes-de-ia-para-ktlo
---

# Agentes de IA para KTLO

## Resumo

### Tarefas
- [ ] Executar primeira escrita real supervisionada esta semana
- [ ] Resolver autenticação de superfície e contas de serviço
- [ ] Configurar acesso ao banco de produção
- [ ] Preparar material para deploy de produção
- [ ] Configurar fila de entrada (Jira + webhook)
- [ ] Revisão do produto/SRA
- [ ] Trazer outros times para trabalhar em paralelo (primeira semana de setembro)
- [ ] Apresentar solução de self-healing na próxima reunião
- [ ] Verificar se a galera nova está no canal de comunicação assíncrona
### Progresso
**Plataforma Collections - Fase 1**
- Piloto em 95% de conclusão, com data-alvo para dia 28
- 36 de 43 tarefas planejadas concluídas
- Tickets reais resolvidos ponta a ponta com escrita em produção (sempre com aprovação humana)
- 17 nós criados com 7 roteadores
- 2 agentes portados: agente "resolve" (lê e interpreta chamados) e agente "recupera" (executa ações)
**Arquitetura e Documentação**
- Documentação da arquitetura já criada para permitir reuso
- Migração de LandGraph baseado em Domains para Skills
- Estrutura desacoplada: times futuros só precisam criar pasta de domain com endpoints e regras de negócio
- Base de conhecimento salva em S3 a partir dos estados do LandGraph
- Arquivos MD gerados automaticamente para alimentar conhecimento dos agentes
**Contexto Collections**
- 16 agentes especializados ativos
- Volume de mais de 300 tickets por mês
- Fase 1 focada em sincronismo com recupera (maior volume)
- Fase 2 planejada para expandir para outros cenários (boletos, etc.)
**Observabilidade**
- Datadog configurado para observabilidade do serviço
- LangFuse para controle de gastos e métricas
- Rastros salvos com dados mascarados para auditoria
**Self-Healing (Beta)**
- Agente rodando de forma autônoma no GitHub Workflow
- Descobre problemas (SonarQube, Datadog, dependências desatualizadas, falta de testes, bugs)
- Abre issue, faz discovery, cria PR, faz revisão e merge automaticamente em alguns casos
- Rodando em 10-16 repositórios em beta
### Bloqueios
**Técnicos - Fase 1**
- Autenticação de superfície e contas de serviço pendentes (evitar renovação de token a cada 2 horas)
- Acesso ao banco de produção ainda não configurado
- Primeira escrita real supervisionada ainda não executada
**Custos e Infraestrutura**
- Preocupação com custos ao migrar de Cloud Code (local) para plataforma com tokens reais
- Recomendação de testar e lapidar agentes no Cloud Code antes de levar para plataforma
- Modelos Opus e Sonnet têm custos altos via API Anthropic
- Sugestão de avaliar outros modelos (ex: Gemini teve bom custo-benefício em testes anteriores)
**Fragmentação e Duplicação**
- Múltiplas aplicações pequenas sendo criadas por diferentes times
- Configuração duplicada (Slack App, API Key Jira, etc.) para cada aplicação
- Alto custo de manutenção com bibliotecas desatualizadas
- Necessidade de ponto central para que times evoluam apenas agentes/prompts, sem recriar infraestrutura
**Escalabilidade**
- Times pedindo mais tokens e licenças conforme avançam
- Risco de todos os times passarem pelas mesmas dores se não houver estrutura compartilhada

## Transcrição

Põe o relíquio e ei, tranquilo? Opa, e aí, cara?
Tá tarde aí na Espanha, não? Ou tu não tá na Espanha? Não, eu tô no Brasil.
Boa tarde, pessoal. Boa tarde.
Boa tarde. Boa tarde.
Boa tarde. Boa tarde. Boa tarde.
Olá, eu ia falar bom dia, tô atrasada. Boa tarde, tudo bom? Boa tarde.
No México eles falam Buenos Dias o dia inteiro, pô, tá de boa. Segundo a Aurélio, se eu for dentro da região, eu tô errada, porque eu entro pra falar com a Aurélio e falo Buenos Dias, mó empolgada, a Aurélio vira pra mim e fala. Não, acho que é bom dia. Bom dia dá muita emoção, maluco. Tem que ser muita emoção, gente, pra ser bons dias.
ele me controla. É igual você pega um gringo e manda ele aprender português, ele vai aprender o português que no dia a dia ele não vai... Ele não vai conseguir entender nada do que a gente fala.
Porque ninguém fala o português correto no dia-a-dia pra se comunicar, basicamente, né? Em várias expressões. Aí vocês acham que eu obedeço a Aurélio? Continua falando Buenos Dias com ele de manhã. Pode falar
Que tal e como estão? Também tensa. Não sei se na Espanha é diferente.
Quando a gente tinha um time misto, que tinha um pessoal de valência trabalhando no meu time, era cada mico que eu pagava, gente. Era cada citação.
as palavras às vezes a gente busca no Google e vai responder eu falei cara não vou falar isso falar outro dia de gargalo não estava tendo um gargalo coelho da botelha Aí o coelho da botelha é meio...
Eu perguntei se era isso mesmo, mas era isso mesmo, então... Mas também, Aurélio, depende do país, não? Porque eu sou cubano, eu falo espanhol também. E cada país, Venezuela, morei em Venezuela há 15 anos, então, nunca, eu tive que me acostumar, mesmo falando espanhol, tive que me acostumar a entender a fala dos venezuelanos.
O argentino fala diferente e a mesma palavra pode mudar de uma região a outra. No México é a mesma coisa. Você pode falar bom dia no México, mas em Cuba fala buenos dias. E também falava, também. Não dá errar, não. Tá certo? É meu pangue. Muda bastante. Cada país... Argentina, então, nossa, muda muito.
A gente não é tudo tem som de xis, né?
Quando você acha que aprendeu o espanhol porque você fala calle ou cade aí você vai para a Argentina e eles falam cachê. Para mim, todo aprendizado argentino deve entender também como ele fala, porque fica difícil para mim, eu entendo espanhol. Eu, por exemplo, na primária, tive que ir a uma logopedia porque eu não falava R, eu falava E, como se fala aqui no português. Então, eu precisei passar por essa...
esse treinamento. E agora moro no Brasil, estou desaprendendo aquilo que eu pratico. Coitado de você, Armando. Porque aqui no Brasil, para ajudar, são vários, é como se fossem muitos países dentro de um país só. Dependendo de com quem você fala, a pessoa fala de um jeito aqui, né? Sim, sim, tô ligado. Se ela é do Sul, do Nordeste, do Norte, do Nordeste... Boa, gente, mas enquanto isso, foi tanto tempo do pessoal entrar...
A nossa última eu não estava, eu estava de férias, mas fiquei sabendo que foi muito boa, aí não sei o que vocês combinaram para hoje. Teve algum combinado, títulos aí? Bom, na última a gente foi bastante no freestyle ali, né, então eu, a gente, aqui em Collections a gente comentou ali como estava o andamento da plataforma ali, etc, aí o pessoal foi falando de outros cases, assim, mas não teve uma pauta muito definida, né, do nosso lado nós fizemos o update ali do material pra
trazer para vocês a visibilidade da construção e da plataforma que a gente está fazendo, mas aí o restante fica meio que aberto.
a sua sugestão Murilo é começar pelo update ou update vocês passaram na última eu perdi essa parte não entendi a gente passou pelo preço na última né mas aí a gente atualizou o material tivemos mais coisas ali que evoluímos, a gente pode apresentar aqui pra vocês, pra dar visibilidade ali, etc. Ah, e o restante da pauta eu fico...
Com dúvida também.
Beleza, a gente pode ir assim, então compartilha com a gente, Matheus.
Então, desde a última vez que a gente conversou, a gente adunou algumas coisas, a gente conseguiu avançar bastante com a plataforma. Hoje, o nosso piloto já está em 95% A nossa data-alvo é dia 28 aqui, pensando em 6 days Então, hoje a gente já consegue ir rodando local, a gente já conseguiu testar alguns tickets, testar alguns pontos, difícil destravar algumas coisas que estavam travadas do nosso lado.
E aí sim a gente conseguiu pegar o ticket real e resolvido ali de ponta a ponta com a escrita de verdade na produção. E lembrando que a escrita em produção não vai ser de forma autónoma. Então tem sempre uma aprovação em um ano antes. esse ponto ali, fazendo um meio eixo ali. Os 15% que faltam, ou do céu só, é escrita aqui no 15% e de fora da simulação.
Próximo passo que a gente tem, então eu tô pensando aqui em um minuto e dez, pode falar, Will Rapidinho, só comentando, ele peça o que a gente tá chamando de fase 1 ali Então a fase 1 é a gente ter plataformizado o nosso primeiro use case ali que é o mais ofensor ali que é sobre os temas de sincronismo com recupero, então nós vamos iniciar ali a plataforma
atacando aqui esse use case para entender como a plataforma se comporta resolvendo os tickets, etc. E depois, a partir disso, a nossa ideia é desbloquear os outros cenários de tickets, boletos, entre outros. Então por isso que a gente fez essa separação. A gente separou e pegou o principal causa, o maior volume de títulos que chegam pra gente hoje.
são relacionados à recupera, e a gente tem alguns agentes, o nosso agente principal agente chama de recupera, é o que fica responsável por executar esses chamados. Então a gente pegou e priorizou essa plataforma porque é onde a gente tem o maior conhecimento, onde os agentes mais maduros ali são relacionados a recuperar. A gente perdeu já esses que já estão bem maduros, já estão rodando de forma autônoma.
para dentro da plataforma e vamos utilizar ele como piloto, assim como ele falou, para ser o nosso único lugar de teste, a gente vai conseguir testar com ele e comparar. como que tá a atuação na plataforma e como que a atuação no cloud post vai distorcer essa metrificação.
E a fase 2 é expandir isso para os outros cenários de títulos. Então, a gente conseguir expandir isso para os nossos próximos contextos que nós temos. Hoje a gente tem mais ou menos cerca de 16 agentes, então a gente está levando somente um para dentro da plataforma e a nossa ideia, como a população faz, é realmente levar todos esses que estão dentro do cloud host.
da plataforma ali, para o nosso projeto a gente conseguir rodar eles de forma autônoma. E sempre lembrando, o autônomo que a gente fala não é o autônomo 100% que ele vai executar tudo sozinho. Ao autônomo onde ele vai ver o ticket, ele vai esperar um aval humano ali para que seja executado. Ele vai mostrar o que vai ser executado, quais vão ser os pontos que ele vai executar e ele vai executar ali o chamado.
para cada caso de tipo. Então, a fase dois seria isso, fazer essa conexão com os nossos agentes dentro da plataforma. O que destravou essa semana foi a gente não conseguiu preparar a leitura e executar o tic-tac. de forma local. Eu perguntei o que eles tinham de serviço com a configuração de banco na plataforma Então, a gente conseguiu conectar algumas questões de banco locais no nosso tempo de precisão.
o projeto Rodaíte foi conectado a uma plataforma, não tem acesso ao banco de produção, não dava no código, então o que a gente fez foi separar e experimentar. E o que falta pra nós aqui pra realmente finalizar a fase 1 e já começar a atacar a fase 2 é a primeira escrita real supervisionada, então, rodar no ESO e em um ambiente incrível.
A arquitetura e o security que a gente precisa, a maior autenticação da superfície. A gente precisa desses acessos que a gente precisa enviar da informação social. E a revisão do produto, o SRA, a revisão do produto para verificar onde a estatua vai subir. E a fila de entrada, então a nossa fila de entrada ali vai ser onde vão ser feitos os disparos.
dos agentes. A gente vai ter ele configurado com o Lugira e o Lugira disparando webhook chamando o nosso serviço. Onde a fase 1 hoje é rodando 100% na mão, então o operador precisa executar uma chamada de feedback uma chamada de... de Endpoint e ele precisa fazer uma execução e tá esperando o retorno e aí a ideia da próxima fase é realmente não precisar que tenha essa chamada de Endpoint e sim a plataforma própria Giras chamar.
a nossa plataforma. Então, nós já temos pronto que a gente já tem 17 nós, com sete roteadores, já temos os testes feitos. sobre tarefas que a gente planejou para a primeira fase, foram 36 feitas de 43 e dois agentes portados no nosso serviço. A gente tem o agente que é o agente que resolva, que é o agente que lê os chamados, interpreta e o agente recupera o que vai ser feito ali. O desbloqueio do semana e o que falta.
em ordem de dependência. Primeira escrita real está do nosso lado aqui mesmo, como eu falei, está do nosso lado a primeira escrita. Vamos executar isso essa semana. Autenticação de superfície e depósito de produção. A gente tava correndo atrás de conseguir essas contas de serviço aqui, pra gente conseguir fazer a autenticação e ver se o cara utiliza uma conta nossa, se pode utilizar realmente uma conta.
de serviço para que a gente não precise ficar fazendo ali toda vez ali a cada duas horas fazer um novo Tolkien e gastar mais tempo com o serviço.
E depois de produção, a gente já está preparando o material.
O Aurélio, essa questão de autenticação, aquela conversa que a gente tá tendo com o Zanon do ambiente de preview, ajudaria aqui ou não tem nenhuma relação? É... aqui não, aqui a gente tá falando de autenticação...
é de Token, né? Isso. Token da... do Cloud, né? Não. Na real, a autenticação aqui são de Tokens... de execução de endpoints que a gente usa aqui, ou a gente usa algum sequestro de endpoints escreditos, a gente precisa dessa. essa conta de serviço ali, onde a gente está conectado à nossa própria conta, para conseguir fazer os testes, mas a ideia é que a gente precisa realmente dessa conta de serviço para fazer as chamadas do endpoint.
Não, isso eu não resolveria, tá, Analo?
ambiente de preview ali ainda precisa de uma autenticação tá eu preciso da autenticação tanto por preview quanto por um ambiente de stage ou produção e aí é o time de security ali né, o Junico Faldeixo, que cria essa autenticação e disponibiliza no acredita se você injetar na aplicação, né? Então, não resolve, tá?
O Matheus, uma dúvida, vocês estão criando vários agentes aqui que vão, que estão relacionados diretamente ao Ticket, ao Issue Type, né? Tipo, você entrou ali, eles chamam Webhook e trabalha isso, né? Isso, na real a gente tem uns agentes que chamam...
A gente tem um agente que é o orquestrador e ele verifica qual que é o tipo do ticket e aí sim ele chama, ele passa para o próximo anual e referente a gente tem um agente de habilidade. Tá, então tu tem um agente orquestrador. Seria um agente de triagem, vamos dizer assim. Isso, isso. E vocês fizeram ele aonde? Hoje a gente tem dois lugares que estão nos nossos ladinhos.
Na real, são três lugares, mas vamos ficar somente em dois. Hoje, nós temos esse primeiro agente que a gente desenvolveu no Cloudflow, o GDI, que a gente conseguiu identificar e conseguir rotear para os agentes especializados. Então, eu estou reposicionando o nosso Cloud Code no repositório no Git e a gente também está levando isso para dentro do Langfuse para conseguir fazer o versionamento dos pontos e conseguir ter as métricas ali de verificar.
quais foram que se melhoraram, se melhoraram ou se pioraram. Então, a parte de prontos do agente em si, a gente está levando para lá. E a parte lógica que o agente precisa chamar, as tuas que o agente pode consumir. Tá dentro do lang do F aqui, que é a plataforma mesmo, em pódio. Tá, tá. Beleza, beleza.
Para quem, acho que não estava na, não sei se é a última agenda, a primeira que a gente fez, a penúltima, né? Aí, Matheus e Murilo, qualquer besteira que eu fale, vocês entram na frente e me corrijam, mas só para dar uma overview geral para a galera. Basicamente a gente tem algumas etapas. A primeira é essa etapa de triagem aqui em cima do gira.
entende qual que é o problema a ser resolvido né depois a gente tem uma etapa que eu entendi o problema a ser resolvido eu tenho os agentes especialistas Então, ah, eu sei que o problema é um problema de sincronismo com recupera. Os meninos têm um agente dentro de collections específico para resolver problemas de sincronismo com recupera.
E depois a gente tem um output que fala de todos os chamados que lá na triagem eu puxei e tentei resolver com os agentes especializados. São quantos agentes, Matheus, que a gente tem hoje? Você falou? Isso, hoje são os 16 agentes especializados do nosso time Então, em Collections tem 16 agentes especializados Então, tem 16 carinhas que sabem resolver problemas específicos, né?
Depois tem o output disso. Eu peguei um pool de chamadas no Jira, triei, passei pelo agente, o que aconteceu? X foram resolvidos completamente pelo agente, alguns foram parciais, precisa que alguém intervenha, outros ele não consegue interagir. Precisa de uma derivação humana, em linhas gerais é isso. Os meninos estavam rodando, e ainda estão, o time de collections está rodando tudo isso.
nas próprias contas, nas próprias licenças do Cloud Code, e isso está em sustentável até porque a gente tem um volume muito grande de chamadas, a gente tem mais de 300 tickets em collections por mês. E a gente precisa rodar isso aqui para liberar tempo do time para a gente começar a conseguir atuar na causa raiz dessas coisas, né? Como hoje a volumetria é muito grande.
a gente acaba não conseguindo atacar tanto a raiz de tudo que passa por lá e eu acho que um pouco dessa conversa aproveitar esse momento que os meninos estão tirando isso das próprias máquinas para levar para uma plataforma até para que nesse grupo a gente tenha algumas ideias aí vai ser importante aurélio já não aqui talvez
É entender algumas dessas partes, o que que a gente já tá fazendo em collections e a gente vai continuar pelo timing, a gente precisa, não dá pra gente esperar muito todo mundo, fazer alguma coisa, etc. Mas que de repente a gente já consegue fazer de uma forma que depois a gente vai ampliando e fazendo reuso disso por outros times, para não ficar todo mundo partindo do mesmo lugar.
senão o que vai acontecer todo mundo vai fazer as mesmas coisas e a gente vai aproveitar pouco eu acho que parte da conversa que é essa também tá gente a gente entender como a gente expande E, dada a necessidade de collections, como a gente está colocando bastante força nisso, como é que a gente ir lá e fazer alguma coisa que o resto aqui consiga reutilizar? Os agentes especializados não têm jeito, cada área conhece os seus problemas e sabe como resolver.
Mas talvez essas pontas de triagem e resumo de resolução fosse alguma coisa que a gente pudesse pensar junto.
E eu acho que isso vai de encontro a um tema que a gente tava conversando na semana passada e essa semana aí na frente de Affected ali, de Develop, né? onde a gente estava identificando que, assim, a gente tinha várias iniciativas, né, de catleó, né, de agente de triagem, agente que vai lidar com o ticketing, coisas assim.
E isso está fazendo com que a gente tenha que criar várias aplicações. Aí a gente já começa a esbarrar em outro problema, sabe? Várias aplicações muito pequenas. Cada uma com um fragmento de configuração ou, às vezes, configuração duplicada, como, por exemplo, cada uma delas precisa de uma Slack App para poder se integrar, cada uma delas precisa de uma API Key do Jira, cada uma delas precisa...
E assim vai, né? Cada coisa que a gente vai conectando. E isso vai ficando ok. 3, 4 para fazer um teste é ok. Mas depois de um tempo isso começa a ficar insustentável. Então, ter algum ponto central que a gente consiga organizar para que todo mundo evolua.
só o agente que precisa e o prompt, né, em vez de ter que criar a infraestrutura inteira novamente, sabe? Porque eu acho que a gente tá tendo muitos trabalhos duplicados aí. de todo mundo tendo que criar a aplicação, e assim, volta e meia aparece uma aplicação para eu aprovar de novo é muito similar a isso e...
O esforço é sempre o mesmo, um monte de aplicações desatualizadas, bibliotecas desatualizadas, e isso vai gerando um alto custo de manutenção para todo mundo. Então vale a gente tentar ver como é que a gente faz pra convergir aí também, né? O outro ponto que eu ia comentar é que estão tirando, por exemplo, do...
dos agentes do Cloud Code local, ou o co-working local, para usar o Lite LLM ou usar os modelos da Credit. Uma opção aqui é a gente olhar para outros modelos, na hora que a gente estiver colocando em produção, em stage, não necessariamente usar o Opus, não necessariamente usar o Sony.
Porque a gente não tem acesso a esses modelos diretamente via bedrock, os modelos novos. Ou seja, teoricamente, para usar eles tem que usar API key diretamente da Antropic. Claro, via LightLM, né? Funciona. Mas eles são uns custos altíssimos. Via API versus o uso local na máquina, né? E pra muitos casos aqui, né, a gente tem inúmeros outros modelos.
com capacidade tão boas quanto o OPUS e o SONY para várias questões, então vale também analisar outros modelos aí e não se prender somente ao que está rodando hoje OPUS e SONY aí da vida.
E aproveitando já, Aurélio, o que tu comentou, certa feita a gente fez ali um apoque de um projeto de um agente com o Musselin e nós chegamos no Gemini. com o melhor custo que nós tínhamos, um resultado muito bom. Não me lembro qual modelo, tá? Mas foi ali através da API de Gemini que funcionou superlegal.
E um outro ponto que eu queria pegar, pegar um gancho que tu falou, Aurélio, tudo que a gente cria aqui, a gente tem que sustentar, a gente está tendo uma iniciativa. dentro de ITOPS, de criar agentes de supervisão. Então, assim, tem uma base de conhecimento, tem um agente que se liga a essa base de conhecimento para tomar essas decisões, enfim, fazer o que ele precisa fazer.
E tem um outro agente que deixa essa documentação, essa base de conhecimento atualizada. E aí a gente garante que as coisas estão sendo atualizadas constantemente. Então isso é uma ideia que a gente está puxando ali. Porque não tem como, tem que ser. E um outro ponto que eu queria perguntar para o Matheus, aproveitando que eu passei a palavra a ele, a gente tem documentação dessa arquitetura, de como isso está construído e tal, porque é aí que vem o ponto de a gente começar a reutilizar.
Porque eu estou, nesse momento, fazendo um estudo de uma análise, de uma reformulação para o time de CorpTools que está comigo, para 2027, e eu posso usar muito talvez o que eu já tenha criado. Sim, a gente tem essa documentação, a gente está criando isso justamente
Eu vou acabar respondendo duas perguntas ao mesmo tempo, a gente já tem essa documentação feita, a gente está deixando isso muito bem separado para que possa escalar. E aí o Aurélio até levantou um ponto ali de questão de como conectar, como a gente vai conseguir levar isso para outros times. A iniciativa que a gente começou e conforme foi desenvolvendo,
A gente emigrou isso de, antes a gente estava utilizando o LandGraph a partir de Domains e hoje está mais voltado para dentro de... Skills mesmo. Então assim, hoje para um time conectar, futuramente, não hoje, mas futuramente para um time conseguir se conectar ali dentro da plataforma, conseguir ter o agente rodando ali, ter os seus agentes rodando.
dentro da plataforma, você só precisa mexer na parte, criar uma pasta de domain, e ali colocar ali os endpoints que vocês utilizam, algumas regras de negócio e subir ali o seu alíquote. Então, você não vai precisar mexer em nada de configuração de... uma base de conhecimento sendo salva a partir dos agentes, a partir dos chamados que são executados.
Então, a partir de cada chamado que é executado, ao final, o LandGraph, ele gera um, ele tem um estado ali, e conforme ele vai passando pelos nós, ele vai salvando esses estados. E a gente tá salvando isso, então a gente tá deixando isso num S3 salvo ali, que sirva de consulta e também pra utilizar conforme a gente utiliza aqui dentro.
de collections, que é conforme a gente vai salvando, conforme a gente vai executando chamadas, vamos conseguindo fechar chamadas realmente com ele, com o modelo de aliens, com os agentes. e a gente vai salvando ali, ele vai gerando esses arquivos MDs e gerando conhecimento e com base de tempo em tempo a gente repassa os arquivos MDs ali para verificar se os nossos agentes estão com conhecimento, que estão salvos ali.
Porque às vezes corre o risco de a gente pegar um chamado que não tava, que a gente tinha mapeado antes E aí a gente pegar e, como a gente salvou isso antes, a gente salvou isso depois a gente conseguir gerar um novo conhecimento para esse agente e que ele consiga agora ter um próximo conhecimento ali de forma autônoma, conseguir executar o chamado de forma autônoma sem que ele precisa parar igual foi antes.
Então, para isso, a gente está deixando já meio que desacoplado as coisas, para vocês só poderem utilizarem quando forem instalar, quando forem executar o agente, a plataforma, quando for criada a plataforma. Você vai criar uma pasta, vai ser a pasta do domém do seu agente, e ali você descreve a regra de negócio e aí o agente X não tem conhecimento do que o agente Y faz, e quem fica responsável por fazer esse roteamento são os próprios nós do LandGraph.
que vão fazer essa execução ali. Então, a gente tem que tomar esse cuidado e também fazer toda a documentação do gesto responsável também, pra deixar isso salvo, pra que possa ser utilizado isso no futuro também.
Boa, boa tarde pessoal, do que vocês estavam conversando aqui, eu penso que... Me parece que Collections é quem tá mais maduro nesse fluxo de Catellioli, apesar de que existem outras iniciativas, igual a Aurélia comentou e tal. É, me parece que a daqui é a que tá mais perto do gol, imagino, né? É... Posso te falar aqui que tá já...
já tá pra frente da marca do pênalti já, de forma com o Clóvis Gol a gente já consegue executar já de forma autônoma, a gente consegue executar sem precisar... ter uma pessoa ali validando, que a gente já conseguiu validar isso antes com os agentes. É, porque eu tô pensando aqui, a gente não vai conseguir, talvez, afunelar tudo agora.
Tipo, tem um único agente de triagem para acreditas todo, mas eu penso se a gente já poderia pensar qual que é o modelo ideal para essa estrutura de... E a gente fica até de olho, tipo, em algum fórum aqui, né, tava conversando com o Aurélio, com outras pessoas, tava a gente criar uma estrutura de monorreco naqueles...
esse esquema de, depois os especialistas a gente vai adicionando em outra estrutura, eu penso que a gente poderia já nascer do jeito certo, talvez não genérico o suficiente. Mas é mais para a gente já conseguir dar um start nesse ponto de... beleza, quando nascerem outros que são...
pra resolver tickets de forma mais autônoma, assim, tipo, já nascer dentro dessa estrutura, sabe? É, acho que a gente podia tentar aproveitar esse momento, talvez.
Dentro da Factory eu acho que tá difícil da gente conseguir puxar esse ponto hoje, mas talvez a gente consiga puxar um grupo de trabalho pra fazermos juntos, é mais pensando em algo... é mais prático para a gente conseguir sair de algum lugar com isso é um pouco da minha preocupação e por isso a gente começou a puxar essas agendas
um pouco da velocidade também desse tema, tá Dani? Então assim, já que estamos fazendo isso aqui, por quê? Já tá começando a brotar um monte de gente pedindo acesso no 5x porque precisa de mais tokens, porque tá criando seus agentes... e o e a licença que eles têm hoje não atendem então conforme os times avançam é ou a gente começa a direcionar já galera por uma estrutura que vai
funcionar e atendê-los, ou todo mundo vai passar pelo mesmo cenário que o Collections passou. Na hora que começar a bater em volume de uso, todo mundo vai precisar pedir... mais licença, a gente aumenta o custo aqui das licenças, então eu concordo com você e eu acho que o ponto aqui é esse mesmo, acho que o objetivo dessa agenda...
é muito compartilhamento, mas entendendo como é que a gente poderia ir para o mesmo caminho todo mundo, para que não passe todo mundo pelo mesmo lugar, sabe? pelas mesmas dores e acabe deixando mais devagar, né, a frente como um todo. Só um ponto que a gente tem...
que é uma preocupação já um pouco minha e não relacionada ao time, mas assim, hoje pra gente conseguir chegar no ponto que chegamos com os agentes e a gente já ter já uma...
Uma métrica palpável ali, a gente conseguiu executar, a gente teve que testar bastante antes no CodeCode pra conseguir levar a história na plataforma. Visto que dentro da plataforma a gente não usa uma... uma conta cloud, a gente usa realmente tokens de verdade, tokens reais que são dinheiro de verdade. Então, assim, um ponto que eu tenho é...
antes do Claudio verificar se aquele agente que vocês desenvolveram faz sentido, se ele executa aquilo da maneira correta, se está realmente fechando o fluxo correto. E aí sim o negócio é abrir tudo na plataforma, não testar talvez já de cara dentro da plataforma que isso pode dar algumas questões de...
Dinheiro mesmo, dinheiro. Posto ali pra dentro da Creditas e a gente testar ali dentro. Sim, eu concordo totalmente com o que ela falou ali. Já está levando isso talvez para dentro da plataforma, já está levando isso, mas pelo menos lapidar eles ali antes, um code ali, para que eles consigam ter maior efetividade quando estiver dentro da plataforma.
Uma dúvida, qual que é a expectativa de a gente colocar em produção aí? A nossa aqui, a expectativa... a gente coloca de produção toda, e aí dia 30, final do mês que vem, final do próximo mês, dia 30 do mês. Tá, final do mês que vem.
Não sei, a gente pode dar uma olhada também aí, entender como é que tá o projeto, tá? para a gente trazer outros times aí para trabalhar em paralelo. Eu acho que assim, não atrapalha, não deveria impactar no roadmap de vocês, tá? Deveria seguir do jeito que vocês estão seguindo aí, né? E colocar em produção.
Mas, talvez a gente já devesse pensar ali, mais ou menos no meados de setembro, como que outro time poderia criar outra estrutura de triagem e fazer alguns testes por conta própria. E ver o que é que a gente precisa modificar no projeto também.
para a gente já dar um direcionamento de evolução para os demais, né? Minha preocupação é ainda... Ok, tem várias pessoas que estão testando ainda no Cloud Code aí, né, ou no próprio Cork. Só que aqui também estão surgindo várias aplicações também. E cada uma está saindo com um monte de formato diferente e que vai dar bastante manutenção.
Então, a gente precisa ver alguma forma de acelerar isso para os próximos meses, né? Mas eu acho que a gente pode puxar isso ali a partir de setembro, tá? Na primeira semana de setembro, a gente puxa isso. É... Puxa as pessoas que estão envolvidas aí nesse projeto, né?
Para a gente entender o que a gente precisa para trazer outros times. pelo menos para ir testando, né? Tem total, faz total sentido Aurélio, é...
Ah, é assim, enquanto a gente não tem definido ali, etc, acho que no Cloud Code ali, tipo, dá pra gente ir testando bastante coisa, né, até porque, assim, a estrutura pra você rodar no Cloud Code... Ela é bem diferente do que algo ali que vai para a plataforma que a gente está construindo, né, porque ali a gente abstrai muita coisa ali, usando o Node ali, com o framework do Languagraph e etc. Então ali muda bastante coisa.
Então já é legal vocês já entendendo ali o que seria necessário pra fazer essa... pra gente conseguir fazer o depar ali. Então eu acho que é bacana de pegar os times que estão mais avançados e a gente já iniciando isso até porque vai trazer mais insumo para a gente entender
materiais e pontos de apoio ali para construir para os demais ali quando forem nascendo ali na plataforma terem menos dificuldades também.
Acho que de plataforma era isso, pessoal.
Eu vi que tinha um dos tópicos ali que estava descrito observabilidade Você pode pontuar um especialmente do que se trata, se tem relação com o Datadog ou se alguma outra ferramenta de observabilidade que a gente tem aqui? Isso, a gente vai estar utilizando o Datadog ali para questões do serviço que a gente vai estar chamando, então a gente vai estar fazendo a observabilidade ali, juntamente com o Langfuse também, para ter um controle de gastos ali, de tudo que a gente está...
que a gente está utilizando. Então, a gente tem esses dois pontos, tanto a DOD, quanto a End-Fuse, como o ponto central de observabilidade. da nossa plataforma aqui. E aí a gente deixa um rastro ali, né? Do título que você liu. Do título que você liu. Mas já deixa tudo mascarado ali com...
Dados pessoais, questões de contrato e afina só pra gente conseguir ter uma métrica mesmo e se tem algum problema no chamado X, a gente conseguir rastrear isso de forma mais fácil de entender. ou porque que deu problema, se foi uma chamada de algum responde, se foi no serviço ou se foi do nosso lado conseguir fazer esse mantenhamento ali. Legal, valeu pela informação.
Então você fez essa pergunta, não sei se passou pela cabeça de outras pessoas outro ponto que quando lê Deitadório pode pensar? Mas como acho que a gente fez a primeira apresentação faz um tempo, onde a gente passou por algumas coisas, acho que tem esse ponto do Matheus, nesse momento que o time está desenvolvendo, está muito em cima do Giro.
Mas quando a gente pega esse self-healing, a gente não pode pensar só no giro, né? O giro é... alguém já sentiu alguma coisa, já deu um problema, deu ruim. Então, o ponto de entrada, ele... mais para frente deveria ser n pontos inclusive a gente já falou que um dos pontos em casa deveria ser o deitador né é em algum momento a gente precisa ir avançando para que
através do Datadog, e a gente pega proativamente uma anomalia, a gente até pode automaticamente registrar um GIR, um BOP, pra fim de auditoria, pra trilha ali, tudo de forma automatizada, e resolver por um agente. é por onde a gente quer chegar, a gente também tem uma frente que talvez a Aurélia não sei se faz sentido, até trazer para o pessoal que tá comendo né, não sei se você trouxe na última também, se vai ser repetitivo.
Então tem uma questão que é reativa, né, então alguém já sentiu através do Gira, tem uma mais proativa através do Datadog. da gente ir sabendo, vendo as anomalias que estão acontecendo nas aplicações, etc. E já ir fazendo isso automaticamente. E também tem um agente...
tem um nome curioso aí recém apelidado que o Aurélio pode explicar mais que é uma gente de self healing que de fato vai varrendo a aplicação procurando abrangência de testes que está faltando, issues de segurança, bugs e afins. Então, o termo é que o Igor está de férias, tá gente? Por isso que ele não está na agenda aqui hoje.
Mas quando o Igor vem para esse time, para os times que estão cuidando da operação do cataleóide, fala self-healing, onde a gente quer chegar é com a combinação disso tudo, tá? a gente ainda está nesse pedaço, nessa frente que o Matheus está falando, em cima do giro.
mas basicamente a gente tem um agente que está rodando aí de forma autônoma no próprio Zorf Flow do GitHub, que ele descobre o problema Por exemplo, problema no sengrepe, que está registrado, que ninguém priorizou. Problema no datadog, erro de log, erro de requisição.
problema na aplicação mesmo, dependência desatualizada, falta de comentário de teste, bugs e o sistema abre o seu próprio issue, abre o seu próprio discovery faz o seu próprio discovery, refinamento Cria o PR e faz a revisão e basicamente, em alguns casos, faz o merge automaticamente, tá?
Então, a gente tem um processo aí, a ideia, eu trago um pouco mais dessa solução na próxima, do Cateriol, né? A ideia é a gente tentar conectar também com essa parte de gira também, né? como é que a gente pega os impulsos dessa frente e coloca pra gente resolver o bug na raiz, e não só de forma pontual.
Boa! Isso daí já tá em PROD ou ainda tá em desenvolvimento? Eu diria que tá em BETA, PROD se eu tivesse respondido pra vários. times aí, mas a gente tem mais ou menos uns 10 a 16, não lembro agora de cabeça, 10 a 16 repositórios testando, tá? Se alguém quiser repositório para testar aí, me manda a mensagem e a gente habilita aí para vocês fazerem o teste.
A Aurélia não perde a oportunidade, tá vendo? Oi? Você não perde a oportunidade, hein, Daileee? Ah, se você quiser testar a gente tá aqui, eu tô precisando de pessoas pra testar. Bora testando aí Ah, vou puxar aqui então, galera Peraí aqui, até cheguei até a clonar o repositório aqui, pra eu ver aqui Não tô tentando, tô clonando aqui, mas não consigo rodar
Eu vou terminar a frase do primeiro Mas então deixa para a próxima pauta então Aí eu começo já A reunião já falando sobre sobrou a gente, tá?
Alguém tem mais algum ponto que algum time tá avançando que acha legal trazer aqui ou tem dúvida só para relembrar tá também como mudou um pouco forma tem mais pessoas participando A ideia aqui não é necessariamente ser só um fórum explicativo, a ideia é ser uma agenda colaborativa, onde vocês compartilham dores, o que de repente algum time tá tentando fazer, não tá conseguindo evoluir.
ver se algum time está mais evoluído nessa frente, um fórum de um grupo de trabalho mesmo tá. A gente também criou um canal, que a ideia era funcionar um pouco no Async, mas precisa ver se a galera nova que entrou aí na agenda tá nesse canal também tá
Boa tarde, gente. Qual que é o nome do canal? Só para eu ver aqui. Ai, você me pegou, hein? Peguei, né? Tranquilo. A gente já ia dar uma olhada. Mas obrigada, Nalu, por compartilhar. Bom, gente, então, segunda semana aqui, eu tenho olhado também com bastante passimônio nesse contexto de saúde.

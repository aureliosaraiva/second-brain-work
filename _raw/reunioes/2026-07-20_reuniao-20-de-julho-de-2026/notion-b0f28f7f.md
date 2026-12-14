Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3a3ed3be185b805c9770dd86b0f28f7f as of 2026-07-20T12:46:18.419Z:
<page url="https://app.notion.com/p/3a3ed3be185b805c9770dd86b0f28f7f">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3a3ed3be185b806c8d66e0f2c0418360" title="Migração de métricas para Mixpanel e biometria mobile — 20/07/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Reunião 20 de julho de 2026** <mention-date start=\"2026-07-20\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Conversar com time de data para estruturar analítico de métricas do produto (Kafka, Segment, Mixpanel) [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b801eb49af7774b38f3c7][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80ac8917c5403ad0f049]
	- [ ] Finalizar análise do documento de métricas do Mixpanel criado pela IA [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b802cab21c3598d56c35f]
	- [ ] Verificar se métrica de Step Created existe no Mixpanel para migrar painel do Renato [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b804b95d8ed0dfb4182c9]
	- [ ] Focar na resolução do problema de biometria no app nativo (bundle não carrega) [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8030b99bf3135166a2c1]
	- [ ] Verificar se GZip está habilitado no Cloudflare Worker para compactação de bundle [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b806ca24cdefca44ec92b][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80e5aa56d8ab796f8f64]
	- [ ] Trabalhar em ambiente local que reproduz instabilidade de rede para debugging [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80478eceddee1c66db96][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8011bc7aeb08206d6ca2]
	### Progresso
	- **Migração de métricas para Mixpanel**: Discussão iniciada sobre migrar de Datadog para Mixpanel, alinhada com recomendação do time de Dataproduct no All Hands [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b803695d5fc3e3e70ccfc][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8037bf2dec73dea0c1d0][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b801eb49af7774b38f3c7]
		- Mixpanel tem licença mais barata que Datadog [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b802b93d8f5f62e25a3b4]
		- Conta criada e integração com Notion AI (MCP) disponível [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b807bae73f3bb0c7ab536]
		- IA já gerou documento explicando métricas disponíveis no Mixpanel [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b802cab21c3598d56c35f]
	- **Política de contrato**: Time identificou necessidade de quebrar mais o domínio das políticas, mas há preocupação sobre timing devido à necessidade de aumentar originação [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80f4b4e7f2c6903db5ac][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b804a989dd9abfea44f4a][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80348f4de00257671c65]
		- Política de contrato atual é grande e sem domínio claro [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b800999c3df728c9df178]
		- Quebrar muito pode devolver trabalho de orquestração para o time [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b808ca194fe30c9a4223a]
		- Decisão de escolher batalhas estratégicas com time de motores [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8044b038ea89b738a189]
	- **Orquestração com Temporal**: Discussão sobre pausar fluxo do cliente e executar políticas em paralelo [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b806fb25ac1350542d7c4][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8053b870dbdc453b3362]
	### Bloqueios
	- **Problema crítico de biometria no app nativo**: Widget não carrega intermitentemente no aplicativo [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b803eb799e72b9fdf672b][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80029f1ad7d1a00e84a9]
		- Bundle de biometria é ordem de grandeza maior que outros bundles [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b805189c9cba9fccda06c]
		- Teoria: flutuação de rede impede carregamento completo do bundle, não lança exceção e load fica infinito [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80029f1ad7d1a00e84a9]
		- Problema também aparece ocasionalmente no browser, não é exclusivo de mobile [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80188038e7bbf08bb0fa]
		- Preload já implementado mas não foi suficiente [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b801baf4ac88eab14a3ed][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8030b99bf3135166a2c1]
		- PR aberto para tratamento de erro de prefetch [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80c2b6a6d8bd62f0c0b1]
		- Possível problema em nível TCP, não apenas throttling [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8049bda6d3957693ca79]
		- Variação de protocolos HTTP (1, 2, 3) e versões de WebView podem impactar [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80b08a26dc63b21f0285]
	- **Métricas fracas**: Time sente dificuldade em acompanhar métricas de produto, necessidade de drilldown mais assertivo e visão de funil melhorada [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b803695d5fc3e3e70ccfc][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b8037bf2dec73dea0c1d0]
		- Datadog não deveria ter métrica de negócio, apenas observabilidade de sistema [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b801eb49af7774b38f3c7][^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80fbb75ddded97dccbaa]
		- Uso de Datadog para métricas de negócio pode causar problemas quando cota de logs acaba [^https://www.notion.so/3a3ed3be185b806c8d66e0f2c0418360#3a3ed3be185b80d4ba0cc2aaee75e069]
<empty-block/>
	<empty-block/>
<empty-block/>
	Mas aí seria uma coisa nova, né?
	O que vocês acham desse ponto?
	Eu acho que funciona, eu só não sei o quão se pausaria o fluxo atual, ou seja, o cliente... Deixaria de continuar a jornada dele até onde ele consegue, sabe? Talvez ande em paralelo. Isso, aí é modelagem. O que eu falo em parar, na verdade, é assim, não pode rodar política de contrato ainda porque não faz sentido, de repente.
	Porque eu preciso reexecutar algumas coisas antes, porque teve essa tendência aqui no meio. O legal do temporal é isso, ele é um código, né? Então, como ele é código, é fácil fazer essas intervenções aí, abre tudo em paralelo, aí espera acontecer tal coisa.
	Bom, acho que é um caminho sim.
	Aí você comentou uma coisa que me chamou a atenção pra outra thread, que é o a política de contrato. Eu acho que a gente precisa quebrar mais o domínio das políticas, cara, e
	Não sei o timing que a gente tá hoje, se a gente conseguiria de alguma forma entender ou abrir mais esse ponto, sabe? Porque hoje tá parando muito ali na política de contrato, ela faz muitas coisas que a gente nem sabe o que faz, porque também é executada na história antiga. E...
	O time de motores não tem a visão, assim, como eu posso dizer, não estão dentro do processo, né, então acho que a gente tá... Aí até uma dor que eu tô sentindo, a gente tá deixando de fato de originar por conta dessa complicação aí de não saber de fato que tá sendo executada um pletinho de contrato e ela ser grande.
	Ela é star grande hoje sem um domínio claro.
	que faz sentido para esse momento e que é negociado, tá? Como, por exemplo, a gente já tinha discutido ali sobre...
	bater o tiro de motores pra quebrar isso demais porque se eles quebram isso demais isso também devolve pra gente aqui a gente tem que orquestrar mais mais políticas tem que colocar no orquestrador tem que modificar o orquestrador tem uma bateria de teste novamente então
	Não é tão simples, é um negócio que se brigar vai voltar pra gente, tá? E aí a gente tem que ver o que faz sentido e o que não faz sentido pra gente nesse momento, tá? própria da estrutura, mas assim, as regras são as mesmas que tem hoje ali, tá? Então não necessariamente a gente tá deixando de originar mais, né, por causa que a política tá parrando. A gente tá deixando de originar mais ali porque a gente tá tomando visibilidade dado o processo que o rolado que a gente tem, mas talvez seja uma otimização no funil que não vale a pena nesse momento.
	A gente vai estar brigando por uma política de formalização que já roda hoje com uma série de regras. Então eu escolheria as batalhas aí com relação aos motores, tá? Eles estão comprados já que tem que quebrar, então assim, se a gente fala pra ele, cara, tem que quebrar, tem que quebrar, mas aí é, isso vai atrasar outras coisas também.
	É, eu acho perigoso agora, nessa etapa que a gente tá, que a gente tem que aumentar a reginação, né?
	Acho que a gente tem que ir pelo caminho de analisar uma coisa assim, uma dor que eu tô tendo, tá? Eu não sei, eu não tô conseguindo acompanhar muito as métricas, eu tô sentindo que a gente tá meio fraco ainda nas métricas. Eu não sei se eu tô com essa leitura certa, inclusive o que eu tava pensando, eu tava aqui com a Iaqui mastigando algumas coisas pra estudar Mixpanel, eu vi que tem até conector de Mixpanel aqui.
	Eu não sei se o evento de Step Creators, eles já estão conectados lá, mas talvez a gente inserir alguns mais de back-end ali e a gente começar a pilotar a regra, sair do Datadog e ir para o Mixpanel. que dá pra fazer muito mais coisa ali da gente elaborar as métricas que aí a gente vai conseguir fazer um drilldown acho que mais assertivo ó, o problema tá aqui, nessa métrica aqui que tá dando drop, sabe, uma visão de funil melhorada
	É, eu não sei se você participou do Toll Hall, não, do All Hands, o time de Dataproduct de fato falou exatamente o que você estava comentando, o Datadog não deveria ter métrica de negócio. Excel foi muito por uma ferramenta, talvez a gente precise de fato começar a conversar com o time de data para estruturar um analítico de métricas do nosso produto, que basicamente ou vai ser eventos ali do...
	de Kafka, pode ser segment, mixpanel, pode ser um mix, mas estaria centralizado em uma solução exatamente que é pra isso, né?
	É, não, nasceu desse negócio aí mesmo. Foi daí que eu pensei, tá? Inclusive, pelo que eu tinha entendido, eles até tinham sugerido usar o Mixpanel, que é mais barato. Foi essa mensagem que eles colocaram. A licença é muito mais barata do que o DeltaDog, por exemplo.
	Realmente, deitar log não é pra isso, é pra ser uma mobilidade de sistema, né, pra coisa.
	Por causa do Datadog. Caraca! Porque eles tinham um métrica lá, construindo acima de logs, e aí acabou a cota de logs e o dashboard do negócio parou de funcionar. Tipo, não, a galera ignorou o Pop, né, na verdade, o problema é da pessoa que construiu o Medic aí, né, em cima ali, sabe, mas...
	Esse é o tipo de coisa que a gente vai enfrentar aí se usar o Datadog, né? Exato. Aí o time vai começar a ter que, em vez de mandar evento do segment, no segment I.O.L. pra poder gerar médica, o time vai ter que começar a mandar custom médica do Datadog.
	Ou seja, é cara, manda certo já, manda pro segment. E pelo que eu entendi o Mixpanel ele é uma ferramenta ali meio que de BI, que vai ali na ponta, né?
	É, então tá caminhando pra isso, né? Mas eu acho que vale esse ponto mesmo, né? Pra gente conversar com ele lá, cara. Mas eu acho que tá caminhando pra essa questão do Mixpanel e é legal que ele integra com... o Cloud aqui, cara. Então já dá uma mega ajuda. Eu criei a conta lá e tem o MCP, né Marcelinho? MCP. Que dá pra...
	Ele já fez análise, eu pedi lá, porque assim, eu tava de férias, né, aí eu fiquei com um monte de Tolkien, né, uma reserva de Tolkien, aí, cara, abri meu IP aqui, fazendo tudo que a gente precisava fazer do Backlog. E aí um deles fez um documento lá explicando o que a gente tem de métrica no Mixpanel lá e o que dá pra gente fazer
	Só que aí acabou, aí topou, foi até o limite e aí só preciso perguntar um finalzinho aí pra agora pra ver se a gente tem uma métrica de... Se tiver aquela métrica de Step Created, a gente consegue migrar aquele painel lá, Renato, que você fez. Ficou muito bom a visão lá, como ele viu.
	É, ali é uma forma que não é a correta, não é o que a gente tem, né? É interessante a gente colocar numa visão, de fato, de métricas mesmo, de produto. Cara, acho que é isso. Não sei, Mati, você tem algum ponto para... Para trazer dessa semana alguma questão que você acha que valha em alinhamento ou... Eu acho que tá muito... é...
	Tá muito recente ainda né Marcelino, o problema da cesta lá, o pessoal de reestruturação na parte de biometria, um problema cabuloso Que as nossas soluções de micro front-end ali acabou que... No app nativo, ele é intermitente, às vezes ele não carrega o widget de biometria, às vezes carrega. Aí a gente tava numa thread ali estressando, né Marcelinho? Tá um problema cabuloso, cara.
	Você falou uns conceitos ali que eu nem sabia que existia, cara. Então... Coisas novas aí da nossa nova...
	O WebView também? Ele abriu um browser, eu acho, viu, Aurélio? Não, ele tá dentro mesmo. O WebView também? Não, não, ele era CTP... Ah, tá, hoje ele tá dentro, né? O fluxo EF é dentro... Não, é verdade, tinha um fluxo dentro também, EF.
	também, né? Exato. Por que que lá não tá dando problema? É, bom ponto, cara. É, o ponto que chegou, assim, a principal investigação, é, análise que foi feita ali, é que o bundle só de biometria, ele é ordem de grandeza maior que os outros bundles, né?
	Então, já começa daí, primeira linha de investigação. E aí a teoria é que tem alguma flutuação ali de rede, alguma coisa que ele não consegue carregar o bando completo e ele simplesmente deixa de lado e não lança exception. Aí o load fica infinito. Acho que a gente não consegue fazer preload disso aí, ou...?
	Conseguimos! Já tem, né? Ah não, desculpa, falei por favor. Não, já tem, mas aí eu acho que o problema é maior. Eu acho que... do pessoal lá fazer esse pré-bando, sabe? Ou saber exatamente qual é o asset desses lá das SDKs, que são, eu acho que é o único, o Serasa, né?
	são algumas, e externalizar isso, e aí o problema é que o CJWeb teria que fornecer, sabe?
	o seu próprio bundle, certo? Sim, isso mesmo. Ele tá até isolado, né? Mas assim, eu não podia fazer o preload do bundle inteiro de biometria? Por que que eu preciso separar? Boa, a gente já faz um pré-bando sim, quando ele tá na tapa anterior, a gente já cacheia isso, quer dizer, fala pro browser baixar
	Aprendimento, mesmo assim, não foi suficiente aí, né, por conta desse bug aí. Mas, cara, é muito recente ainda, acho que a gente finalizou sexta-noite, assim, a análise e a gente vai focar, não sei o que, essa semana pra ver. Qual o problema maior?
	que a gente tá usando, né? Não, a gente tá usando o Cloud, desculpa, o o Cloud Fireworker, isso mesmo. Tá.
	Uma coisa é minificação, outra coisa é compactação, então faz isso aqui, eu acho que sim, mas só pra... Porque geralmente o GZip tem que reduzir praticamente o tamanho dos botos Nossa, verdade, bom ponto, acho que faltou o GZip, acho que ele só minifica, cara
	Eu não sei se... é que geralmente isso é do próprio servidor, tá? Então eu não sei se a gente tem que habilitar alguma configuração, não sei se ele tá configurado com padrão, né? Eu acho que é só pra verificar. O Netflix Fly eu acho que é configurado com padrão já, tá?
	É uma boa dar uma pesquisada mesmo, cara. Beleza. Nesse momento eles não poderiam seguir para um navegador externo? Não é o ideal, mas pelo menos destravariam ele enquanto a gente em conjunto analisa a causa-raiz. É que eu acho que não, cara, porque ia complicar muito, pelo que eu entendi, eles estão alterando em Topap que já existe hoje.
	Já é um sistema de top-up que existe hoje lá no web com WebView, sabe? Tá. Vai impactar muito o time ali de restructuring pra refazer tudo isso daí, né?
	Acabei de ver aqui. Pode vir com eles, mas eu acho que vai aumentar muito, né? É, no meu ponto de vista seria tipo Open New Window. Seria só isso, mas tecnicamente eu não sei. Tem que ser lá no app mesmo. Tem que ser lá no app mesmo, Renato. A minha ideia era mais de estravar eles, não é o ideal, mas pelo menos entendo que funcionaria no navegador externo.
	Porque é hoje como tá o First Loan, sabe? Sim. Mas, é... Assim, tá intermitente esse negócio, tá? Não é que resolveu. O Felipe conseguiu pegar falhas até no browser. Então, não é exclusivo de mobile isso aí, eventualmente dá uma falha, eu acho que até muito relacionado com, não sei, talvez perda de pacote, coisa assim.
	Assim, teve um PR já que tá aberto aqui, que a gente colocou ali, eu coloquei pro Claudio ali processar e tal, aproveitando o finalzinho do Fable lá, e ele encontrou... que a gente não tava fazendo um tratamento lá de do prefete quando dá algum erro, né? Então, esse PR já adiciona isso. Então, quando tiver algum erro, ele lança o erro pra trás, porque senão a promise se
	simplesmente para de rodar silenciosamente. Então essa é uma melhoria, só que isso aí não resolveu tudo, é difícil falar se melhorou ou não porque... difícil comparar um com o outro, né? Eu não consegui ainda, mas enfim, aí também abrimos um outro ambiente aqui, aproveitei também os tokens lá ainda de sexta e eu queria um ambiente que teoricamente dá pra gente reproduzir local.
	ele faz umas configurações lá muito doidas lá que cria essa instabilidade e tenta reproduzir local em web então a gente vai trabalhar em cima disso
	Então, a gente tentou fazer isso, só que lá ele simula só o trator. Então, por exemplo, A3G, mas eu acho que ele não coloca perda de pacote, mais nível TCP, sabe? Isso aí é algum problema nível TCP mesmo, pelo que foi levantado ali com hipótese. É surreal cara, que isso Mais baixo nível
	Http 3, já tem uma 2 e 3 já. Não, mas a teoria é que tem isso também, tem variação. Se ele estiver usando Http 1, tem uma limitação, 2 é outra... Nossa, caralho, varia do browser que ele tá ali também, né? É, também varia. Quer dizer, se bem que ele vai estar no WebView, né? E a versão da WebView, né?
</content>
</page>
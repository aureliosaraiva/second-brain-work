Here is the result of "fetch" for the Page with URL https://app.notion.com/p/384ed3be185b804e8961dd5624494ee6 as of 2026-06-19T12:01:57.053Z:
<page url="https://app.notion.com/p/384ed3be185b804e8961dd5624494ee6">
<ancestor-path>
<parent-page url="https://app.notion.com/p/384ed3be185b808d8057cece97a31281" title="Alinhamento sobre Inner Source e PI Planning — 19/06/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Alinhamento sobre Inner Source e PI Planning** <mention-date start=\"2026-06-19\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Carol avaliar se dá para implementar Inner Source na próxima PI Planning (dia 25) ou se será na seguinte [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b800ba480e602f692a561]
	- [ ] Incluir checklist de Inner Source no processo de PI Planning para avaliar cada dependência [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b8002a888d076d920d40f]
	- [ ] Na apresentação de dependências, questionar se realmente precisa ser dependência ou se pode ser Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80aa8838f42763e93a19]
	- [ ] Times que precisam de mudanças devem conversar com o time owner da estrutura para decidir se fazem via Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80aa8838f42763e93a19]
	### Progresso
	- Inner Source é praticado na Creditas há cerca de 5 anos para reduzir dependências entre times [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80be92f7f5b6a8837064]
	- Desenvolvedores já fazem Inner Source, mas a prática não está institucionalizada nas camadas de produto e planejamento [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80c996e5f297285a3bd0]
	- Na última PI Planning, ficou claro que squads querem trabalhar mais com Inner Source após mudança das tribos [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80dbbbd9f2cdabb945f7]
	- Métricas no GitHub já permitem acompanhar a evolução do Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b803b9464e533d9109a29]
	### Bloqueios
	- **Preparação desigual dos times**: Nem todos os squads estão igualmente preparados para receber Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b803db33fdd2ddcc3c49a]
		- Mobile é mais complexo para Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b8010a7c2fe8aaf4ae481]
		- Autenticação usa stack Ruby (não padrão da Creditas), dificultando contribuições [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b8010a7c2fe8aaf4ae481]
		- Comunicação é complexa devido a múltiplas stacks e provedores, exigindo pessoas mais sêniores [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b806d85b4d3711e4e766f]
		- Dados é o ambiente mais hostil para Inner Source [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b800b98c7f50cca6ff705]
	- **Curva de aprendizado**: Squads mencionam que Inner Source leva mais tempo devido à curva de aprendizado [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80dbbbd9f2cdabb945f7]
	- **Avaliação caso a caso necessária**: Nem todas as demandas são elegíveis para Inner Source (ex: novos modelos de cálculo de precificação exigem expertise específica do time) [^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80f18b35cabb8d804e2f][^https://www.notion.so/384ed3be185b808d8057cece97a31281#384ed3be185b80048262f0ae5e4194d6]
<empty-block/>
	<empty-block/>
<empty-block/>
	Oi Carolina, tudo bom? Ta wilża
	Fala aí, Aurélio. Nós temos 12 minutos aqui, né? Manda ver Aurélio, não vou nem falar nada. Explique a história para a Carol aí. Em essência é uma tecnologia que a gente usa no mercado de tecnologia para contribuição em projetos que são de outros times de uso interno na Creditas.
	Então a gente tem o conceito de open source, que é o desenvolvedor evoluir um projeto da comunidade que é livre. O conceito de Innersource tem a mesma filosofia, só que para projetos internos da Creditas. O time A abre uma solicitação de demanda. Uma alteração no projeto B, do time B, sabe?
	Hoje o principal problema que a gente tem é dependências entre times. Então a gente vai em um projeto interno e esse projeto toca três, quatro times diferentes de vários sistemas. Então eu tenho que fazer vários pequenos ajustes em vários locais, né? E a pessoa que é dona daquele projeto tem que criar um mega roadmap complexo?
	casar a ordem de entrega ali, uma entrega que eu deveria entregar em duas semanas, um squad vai fazer na metade, o outro vai fazer no final. E aí o squad principal que precisa realmente entregar o recurso, ele só consegue começar quando os três squads terminarem de fazer a parte deles, então ele vai fazer lá no final do quarto.
	Sim, sim, dá pra pegar. E aí faz algum tempo, acredita? Cinco anos tá? A gente usa a injeção de acentos para reduzir o nível de dependência entre os times, ou seja, quem precisa vai lá e faz. É como se o outro time fosse um open source. O time que é dono daquele sistema, daquela parte, ainda é responsável pela aplicação e é ele que aprova as solicitações.
	Só que quem executa é o time que necessita. A gente faz bastante isso dentro da Creditas há muito tempo já. Só que a gente faz isso, digamos assim, muito mal. A gente incentiva todo o processo, mas a gente não tem essa mesma visão quando a gente tá falando de nível de dependências, a nível de produto, a nível de programas.
	A gente não estimula as pessoas a fazerem inersão. A gente sempre olha que, vou falar com o squad A para fazer minha parte, vou falar com o squad B para fazer minha parte e vou tentar coordenar aqui. Então a ideia talvez, você me corrija aqui, mas é, como é que a gente institucionaliza esse modelo de trabalho e incentiva de uma maneira mais forte, né?
	Diretamente na camada de produto e na camada de planejamento. depender menos de ter que coordenar squads para entregar a sua demanda. Aureliano, uma dúvida: todas as squads estão preparadas para receber o inner sourcing? A gente quer, tá? A gente quer em todos.
	Eu diria que a gente tem alguns pontos que são mais complexos. para fazer funcionar o ambiente de mobile. A autenticação usa uma stack que não é padrão para a da Creditas, que é Ruby. e dá ao time um pouco mais de dificuldade de criar um novo recurso lá dentro do projeto. E aí a gente também tem comunicação.
	Comunicação também é um pouco mais complexa para o time conseguir fazer o airsoft, porque é muito stack também, são muitos provedores, é complexo entender a dinâmica de como é que as coisas funcionam ali dentro. Precisa de uma pessoa muito mais sênior para conseguir atuar no dia a dia.
	E aí a gente tem o ambiente de dados, tá? Dados hoje é o ambiente mais hostil para a Unisys. Geral, comunicação e dados. Como é que a gente pode usar os nossos rituais de planejamento? Então como a gente consegue colocar esse tema dentro da PI Planning?
	E aí cada time vai ter acho que o seu jeito. E tem a parte nossa de como a gente consegue colocar isso mais dentro da cabeça do time de produto e também usar API planning para colocar essa prática. E dentro do processo de organização, A gente fomentar isso. E aí a gente poderia tentar fazer já nessa próxima PI Planning, vai ser no dia 25. E aí, Carol, você avalia se dá para fazer nessa ou a gente faz na próxima, se dá para fazer um pilotinho nessa, enfim. Nós vamos vendo aí o que é o melhor.
	Só para compartilhar com vocês um pouco do que eu vi na última PI Planning. Eu acho que isso, principalmente quando teve a mudança das tribos, ficou bem claro para as squads que agora elas queriam trabalhar mais esse modelo Inner Source. Mas o que elas levantam muito?
	Por exemplo, teve um caso de benefício na... Ele tinha uma dependência com o Risk Bank. A gente vai levar muito mais tempo porque tem a curva de aprendizado. A nossa ideia é implementar essa cultura de tentem mesmo fazer inner source. É que eu acho que a gente tem que avaliar caso a caso aí, tá? Por exemplo, existe recurso, vamos desenvolver um novo modelo de cálculo, lá no time da mídia que trabalha com isso também, um novo modelo de cálculo para precificação. Cara, dificilmente alguém vai conseguir criar um VIAN em excesso, um novo modelo de cálculo.
	Por quê? Porque existe toda uma expertise que o time tem ali para gerenciar isso, otimização, cálculo, como é que funcionam as operações aritméticas, não é uma operação simples. mas em outros projetos como, por exemplo, preciso lá no Leadform criar um novo campo integrado. Factível. Preciso criar uma nova API, uma nova integração no Serviço X lá.
	A gente tem que analisar caso a caso aqui, tá? O que pode e o que não pode, tá? Então isso eu acho que no VR planning a gente deveria conseguir determinar, olha, esse tipo de demanda aqui eu consigo fazer reanexões e esse aqui eu não consigo fazer reanexões, tá?
	E aí eu acho que o time que tá precisando, ele tem que trocar uma ideia com o time que é owner dessa estrutura. essa mudança aqui é melhor que a gente faça porque vai ser mais rápido. Então acho que já dá para jogar nessa PI Planning mesmo. O que dá para gente fazer é em cima de cada dependência na hora que for ter apresentação,
	Essa realmente precisa ser uma dependência que outro time tem que atuar ou dá para trabalhar na model in our service? Então acho que dá para a gente aplicar isso em todas, deixar essa provocação, a gente falar na introdução. É como se fosse um checklist, imagino que você passa pelo seu framework, seus formulários, ali entre aspas, vai ter um checklist. Isso aqui tem uma dependência, sim ou não? Dá para fazer interface? Sim.
	É elegível para render service? Sim. A minha primeira opção é fazer in-house, é não depender de ninguém. Eu deveria ter autonomia para fazer isso. Aí o que acontece? Eu vou explorar, eu como PM e a liderança técnica do time, eu vou explorar. Às vezes, tá? Chega em passo em que eu não consigo resolver sozinho.
	Dá para a gente trabalhar em cima dessa. A provas de appendix que realmente não dá para ser. A gente tem métricas ali no GitHub que a gente consegue acompanhar a evolução. Legal, fechado gente. Para essa próxima a gente fica.
</content>
</page>
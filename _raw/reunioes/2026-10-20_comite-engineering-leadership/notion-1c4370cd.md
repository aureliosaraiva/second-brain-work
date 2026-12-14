Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3ffed3be185b818f9b25fe701c4370cd as of 2026-10-20T18:10:47.591Z:
<page url="https://app.notion.com/p/3ffed3be185b818f9b25fe701c4370cd">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0" title="Comitê Engineering Leadership ‣"/>
</ancestor-path>
<properties>
{"title":"Comitê Engineering Leadership"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Agendar fórum dedicado sobre proposta de nova estrutura (Universal) com Ricardo, Massouk e outros participantes [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80adb016f9d3d0d1c357][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b803abbe2d0f36beeee3c]
	- [ ] Preparar e apresentar proposta de nova estrutura na próxima reunião [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b803abbe2d0f36beeee3c]
	- [ ] Enviar documento para Thiago mapeando aplicações que devem permanecer na SCD e as que podem ser removidas [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b8077af57fb5bb4cd54d0]
	- [ ] Analisar quais aplicações realmente precisam consumir dados do SCD [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b808d8f81ca1c3dabe65f][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80408262e3a8697505be]
	### Progresso
	- **Levantamento de aplicações SCD**: Documento em andamento identificando dependências (SR, RTM, requisitos regulatórios) para determinar o que fica e o que pode sair da SCD [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b8077af57fb5bb4cd54d0][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80c8b5abc76d54cb6fc2]
	- **Redução potencial**: Aproximadamente 10 aplicações poderiam ser removidas da SCD, mas muitas dependências ainda impedem maior redução [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80c8b5abc76d54cb6fc2]
	- **Lista de projetos**: Lista de projetos para o próximo ano já disponível [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b8038a778e6520fd43141]
	### Bloqueios
	- **Falta de planejamento estruturado**: Discussão sobre necessidade de planejar inovação adequadamente, não confundir desorganização com inovação [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b802d872ce04f1c4a40f2]
	- **Gargalo de performance**: Análise do crivo representa 3 segundos no processo, sendo o maior gargalo atual [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80ec9c8ee10d375309e6][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b800390dccb94a5fec098]
	- **Ownership de aplicações**: Estrutura atual inviável - 5 pessoas não conseguem gerenciar adequadamente 500 aplicações (updates, monitoramento, etc.) [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b801f9598d296e433366d][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b801f8619c3dace4ead4c]
	- **Falta de clareza sobre nova estrutura**: Incerteza sobre como a reorganização afetará ownership e gestão do ecossistema [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b801f9598d296e433366d][^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b801f8619c3dace4ead4c]
	- **Unificação SCD e EndBank**: Discussão sobre possível desligamento da SCD e migração completa para EndBank, considerando que SCD existe apenas porque não havia banco no passado e atualmente duplica esforços [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80b0ae3df3b917c045c9]
	- **Dependências técnicas**: Aplicações com dependências de BTG, ARP, SR e RTM não podem ser facilmente removidas [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b8030a9facc029ceb200c]
	- **Duas frentes paralelas**: Necessidade de separar continuidade da frente "filme" (não clara) e resolução do problema de tempo de resposta do crivo [^https://app.notion.com/p/3ffed3be185b818ba1ace7cc946198f0#3ffed3be185b80318e07caef21511f40]
<empty-block/>
	<empty-block/>
<empty-block/>
	Com certeza, fio!
	Eu participo de algumas discussões aqui, o Ricardo, que o pessoal, por exemplo, diz assim Ah, não, mas o Sérgio e o Ricardo falaram que a gente tem que inovar. Mas, e aí, ok. Tem que inovar, você tem que se planejar para fazer algumas coisas. Você não pode, aleatoriamente, achar que falta de planejamento é uma inovação. Pense na solução, não na desorganização. Então, eu trouxe a minha frase do dia para a gente trazer como reflexão, porque...
	É, não, eu quero esse ponto, que é... não seriamente a gente precisa refazer a arquitetura, tá? A gente precisa refazer alguns ajustes aí, tá? E hoje o maior gargalo tá na análise do crivo ainda, né? Tipo, que são 3 segundos ali nesse processo. Não sei se...
	Não tenho certeza se entra essa parte do prefilter nesse momento, né? Mas, assim, só o crivo é 3 segundos. Então, assim, eu só tenho um elemento que eu deveria estar focando em resolver, né? Pelo menos nesse momento.
	Eu acho que a gente pode separar isso em duas frentes, uma é a continuidade nessa frente do filme, porque aí não está claro e precisa ser resolvido. E o outro é, talvez, atacar o problema de latência, latência não, de tempo de resposta da crivo mesmo, né? Porque me parece que são dois problemas diferentes, né?
	Talvez valha a pena a gente puxar uma reunião do Universal, um fórum dedicado a essa proposta de nova estrutura, porque eu acho que a gente entra numa reunião para discutir isso aí, olha, vamos discutir a nova proposta. Aí a gente traz o Ricardo, traz o Massouk, traz um monte de gente.
	E aí a gente acaba não fluindo, né? Então eu acho que a gente pode fazer um dever de casa nossa aqui de propor, a gente já tinha feito essa reunião junto com o Igor, né, no imprensa, eu acho que a gente já marcaria uma pauta para o próximo, já trazer uma proposta.
	Eu tenho a lista de projetos do ano que vem também.
	Ele tinha, ele tinha, ele tinha enviado ele tinha enviado ele pra mim porque eu tinha eu tinha pedido por uma soca e levantei essa lixa lá no caderno.
	O que eu me preocupo mais, com a questão das estruturas, que a gente não tem claro o que vai acontecer, para mim é a ownership das aplicações. Dizer que a gente vai ter, cá até ali, o dono das aplicações, eu estou falando que eu vou ter 5 pessoas, eu estou dando um exemplo, 5 pessoas, praticamente dono de 500 aplicações, que eu tenho que fazer update, tenho que fazer muita coisa, tenho que fazer monitoramento, não tem como essa galera ter esse alvo disso aí.
	é inviável, então a estrutura não só vai afetar como a gente trabalha, como vai afetar como a gente vai gerenciar todo o ecossistema. Por mais que a gente tenha redução, ainda é muita coisa.
	Até porque o nível de instituição do Andrew Bank, o nível de inscrição deles é muito mais alto do que o nosso da SCD, unificar meio que trazia um sete problemas pra gente. E o que eu tenho também ouvido bastante de unificação é da gente usar a... a EndBank como SCD, ou seja, existe uma possibilidade de a gente desligar a SCD e passar a fazer todo o processo via EndBank, porque de certa forma eu estou duplicando o esforço aqui. A gente só tem SCD por causa de que a gente não tinha um banco no passado.
	Bom, você sabe o que eu ia comentar, que assim, eu tô lá fazendo o levantamento das aplicações, até mandei um documento ali pro Thiago já, de tudo que a gente tem que deixar na SCD e tudo que a gente pode tirar, tá? Então tô meio que tentando mapear ali o que tem dependência com o SR, de fato, dependência com o RTM, coisas assim.
	que são regulatórios e, de certa forma, eu tenho que manter lá e versus o que eu deveria estar mantendo para fora, tá? E aí isso vai gerar um documento, vai gerar insumo para a gente analisar, tá? O que fica, o que sai, tá? Mas a princípio umas 10 aplicações só sairia de lá, tá? Parece que daria para reduzir mais, mas tem bastante dependência ainda.
	Tem BTG, BTG é parte do ARP, tem muita coisa relacionada à rede ARP, então eu estive mareado aí que essas aplicações não dá pra sair, não dá.
	Eu acho que tem que olhar também, dentro dessas aplicações, o que hoje existe demanda de dados. Porque, assim, eu tenho umas aplicações, por exemplo, uma aplicação que é só de transação, o débito das transações. A gente faz alguma coisa com isso? Beleza, eu tenho um relatório lá, mas talvez eu não precise consumir essa informação.
	Isso é uma informação criacional. Então, tem que ver, de fato, o que realmente são informações do ICD que a gente deveria estar consumindo, sabe? E, às vezes, a gente está... somos duas ou três aplicações só.
</content>
</page>
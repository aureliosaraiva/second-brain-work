Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3a6ed3be185b801b820ddf5a0015db9b as of 2026-07-23T12:21:14.935Z:
<page url="https://app.notion.com/p/3a6ed3be185b801b820ddf5a0015db9b">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3a6ed3be185b8033ae66c6014ae69753" title="AI Loops e Automação de PRs — 23/07/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Alinhamento sobre AI Loops e Automação de PRs** <mention-date start=\"2026-07-23\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Apresentar workflow e progresso do bot de automação para o time de Faldeixo [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8055b667e799254b35a8]
	- [ ] Aguardar retorno do Infosec sobre documentação de diligence enviada para Code Rabbit [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b809794e2e789d482b8a8]
	- [ ] Marcar reunião após férias para conectar frentes do projeto e discutir integrações [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8089a009ea294985deed][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80d38034f3b51cf68829]
	- [ ] Corrigir nomenclatura do bot (AI Agent vs IA Agent) [^https://www.notion.so/3a6ed3be185b8027a41fe555413a75b0#3a6ed3be185b80f392aef73913849615]
	- [ ] Testar agente em projeto Node (já testado em Python e Kotlin) [^https://www.notion.so/3a6ed3be185b8027a41fe555413a75b0#3a6ed3be185b80f392aef73913849615]
	### Progresso
	- **Bot de automação GitHub:** Em 3 dias, o bot mergeou aproximadamente 50 PRs de forma autônoma, incluindo soluções de falhas de segurança, refatoração, cobertura de testes e remoção de dados sensíveis em logs [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80f392aef73913849615][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80d2afe1dde4e7d054fb]
	- **Workflow autônomo:** Implementado fluxo que cria backlog próprio, refina tarefas, cria PRs, revisa código e aprova automaticamente [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b800daedac96db4dc6fcb][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80129bebd20a06550eb4]
	- **Ferramentas de code review:** Times com licenças do Gemini e Copilot estão aprovando PRs mais rapidamente devido à revisão automática [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80398e87c2803e86e4d3]
	- **Testes com modelos:** Testando Gemini e GitHub Copilot como alternativas ao Code Rabbit; versão Sony 3 disponível na AWS apresentou bons resultados [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8077ae8ed09f9c62eaaa][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8074ba12ebf1d294d69f]
	- **Documentação:** Documento enviado com overview do projeto para contexto não-técnico [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8055b667e799254b35a8]
	### Bloqueios
	- **POC do Code Rabbit:** Processo burocrático em andamento - Infosec enviou documentação de diligence e aguarda retorno [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b809794e2e789d482b8a8]
	- **Limitação do GitHub:** Bots não podem ser adicionados como Code Owners (apenas usuários humanos), impedindo aprovação 100% autônoma e merge sem intervenção humana [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80ee981ce6d1519b3abe][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b806695c1d7205952eed9][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8060afb9e1de287d96ca]
	- **Aprovação humana necessária:** Apesar do workflow autônomo, ainda é necessária aprovação humana final para liberar o merge, mantendo um gargalo no processo [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b800daedac96db4dc6fcb][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80129bebd20a06550eb4]
	- **Limitações do Gemini:** Diferente do Code Rabbit, o Gemini não aprova PRs automaticamente - apenas revisa para humanos revisarem novamente [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b8088aa32d3e2b3f23e5a][^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b802bac8ad4d7daf2313e]
	- **Escopo de aplicação:** Processo atual funciona bem para tarefas simples (refatoração, investigação de bugs), mas não para features complexas ou interfaces gráficas [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80dbb52aefa1b2bed0da]
	- **Licenças limitadas:** Licença do Gemini Assistant está limitada a aproximadamente 20 usuários; Code Rabbit também será controlado [^https://www.notion.so/3a6ed3be185b8033ae66c6014ae69753#3a6ed3be185b80f9b243e2f1f7b3eb82]
<empty-block/>
	<empty-block/>
<empty-block/>
	E aí, legal? Beleza?
	É quantas horas daí? É quatro?
	eu tava na dúvida qual horário que servia, porque eu tava marcando o horário de almoço daqui, né, esse aí é um problema.
	É que assim, duas horas é o horário de almoço, que é o horário agora aqui, só que o almoço é o horário do Brasil, o horário do meio-dia. O horário, o horário do outra tarde. Ai, que medo.
	Mas, eu acho que aqui é rápido também, que tem aquele ponto lá dos AI loops, que é algo que... O Forcano vem pedindo ali pra Factory e tal, a gente tá começando a rodar algumas coisas A POC do Code Rabbit tá... uma burocracia danada para sair, é porque foi um bate e volta e agora a Infosec enviou a documentação para eles lá do diligence.
	aí eles precisam retornar, aí a gente tá esperando, mas a gente já tá testando algumas coisas com o Gemini e provavelmente a gente vai testar também com... o GitHub Copilot também, só que o Gemini a gente tá na dúvida, parece que ele, diferente do Code Rabbit, ele não...
	Aprova PRs automaticamente, ou pelo menos a gente não se preocupa.
	É, tipo, ele revisa para o humano revisar de novo, né? Então, ainda depende desse esteto humano. Acho que o GitHub Copilot, acho que ele já tem alguma coisa. é mas a gente ainda não sabe o que que rola de fazer é então a gente vai ter que partir para algumas outras ferramentas aí para
	conseguir fazer o AI funcionar. E no seu projeto, como é que você tinha pensado em... ou está pensando em reportar isso de alguma forma, né? Tipo, eu vi aquela apresentação ali, você pensou em apresentar em algum lugar, alguma coisinha?
	E aí eu fiz aquele documento e mandei pra eles pra eles entenderem um pouco mais do contexto, né? Sem falar tanto técnico que fez, né? E mandar uma mensagem de like explicando tudo, né? E aí aproveito e já mandei pra você, pra você ter um contexto do âmbito do Overview também ali, né? Pra ver como tá, mas a princípio eu não tenho, cara, eu não apresentei pra ninguém não, tá? Eu devo apresentar daqui a pouco, cara, daqui a 5 minutos, o time de Faldeixo, né?
	Que eles vão querer colocar dentro do... eles querem colocar dentro do... de uns testes no workflow lá pra fazer uns experimentos ali, né? Entendi.
	Garantir que as coisas sejam escritas corretamente, em termos de processo. Principalmente envolvendo quatro, né?
	o sony 4.5 e nem o optimus né, porque eu terei que contratar a parte lá, é uma puta burocracia com a AWS, aí eu to testando com os modelos que estão disponíveis na AWS e uma versão do sony 3, e o resultado foi muito bom com a versão sony 3.
	Não, pois é, tipo, a revisão de código, é claro que se for uma PR muito grande, acho que dependendo do modelo ele vai patinar, mas... Teoricamente a revisão de código ela é só daquele trecho mesmo, o modelo não vai ter que vasculhar o repositório inteiro, né?
	não sei se é configuração do CodeRabbit, mas no geral acabou sendo muito do código que foi escrito ali. Então tu quer que eu tenho... Eu estou usando duas revisões nesses projetos, uma é do Compilator e outra é do Proporeflow, aí eu mesmo crio a revisão e passo a registrar também.
	E a do Copilot, você conseguiu fazer ali? Aprovou o automático? O compadre em si não aprovou o automático.
	É, usando o Open Hands lá de... Aí eu consigo aprovar o API. Só que, assim, o que eu expliquei também para o PoemFano, tá? Nenhum usuário do tipo bot consegue aprovar um PR e liberar e ir para o Mestre, nenhum. Por que? As nossas configurações da org não permitem isso, não tem opção de liberar bots...
	O ponto é que, assim, todo repositório só que pode aprovar o Code Almanac, tá? E o Code Almanac, obrigatoriamente, no GitHub, no geral, precisa ser um usuário humano.
	Então assim, a aprovação do bot, pouco importa no processo, porque no final ele não serve pra destravar o pé, ele não vai servir pra destravar o pé. É, tipo, só vai mudar de lugar o gargalo, né? Tipo, vai ter um mano pra provar, mas a gente, esse mano não vai, provavelmente não vai simplesmente confiar no que o bot fez, né, vai ter que conferir o que foi implementado.
	assim, isso é uma limitação que eu encontrei no meu projeto aqui, tá?
	A única forma de eu liberar para que um bot consiga aprovar e liberar o merge automático é se eu tirar as cravas dos repositórios. Ou seja, aí qualquer um, inclusive um humano, consegue vir e fazer um merge. E aí você botei a não mas é assim eu entendo que o forcando ali o pessoal que é
	um loop 100% autônomo, mas eu acho que... pravar no merge eu acho que tá ok, sabe? É... Eu acho que a gente vai pro estágio, né? Porque...
	décima etapa. Chegamos no gargalo ali do processo.
	ainda. O meu fluxo aqui, ele está no fluxo autônomo praticamente no final da esteira. Ele cria seu próprio backlog, ele mesmo refina, ele mesmo cria o PR, revisa e ele aprova. Só que ainda precisa de um humano que vá lá pelo menos e diga assim... Tá ok, pode aprovar aqui, pode eliminar já, eu ainda esbarro nesse ponto aqui, tá? O que que acontece, nos exemplos que eu tenho feito aqui, cara, normalmente, como são pernas muito pequenas...
	Praticamente eu estou confiando no spot, eu só dando no approve, como eu já habilitei o automerge, eu dou o approve e quando todos os checks passam ele já merge sozinho. Então, assim, eu não eliminei completamente o gargalo humano ainda, mas eu eliminei todo gargalo humano de ter que fazer descoberto, fazer spec, abrir PR.
	né, o mano só tem que revisar a terra, que tecnicamente também não precisa revisar, porque eu tenho um revisor, que tem um check dizendo que está revisado e eu poderia só aprovar e confiar no check. Sim. É, até nesse ponto, né, o Code Review, porque a licença do...
	do Gemini, por exemplo, de Assistent, ela tá limitada, né? Acho que a gente tem só 20 sites. Pro CodeRapt, também, a gente vai fazer... controlado e tal. Só que eu já tenho visto, tipo, ainda não é um aprovo automático, mas os times que a gente liberou licença, mesmo que seja do Gemini ou da System
	Eles estão conseguindo aprovar PRs mais rápido, porque existe a revisão automática, assim que eu abro o PR o Gemini já... já faz um check ali e não sei, tipo, só aprimorou. A gente tem um ferramental a mais pra CodeReview, mas ainda depende do humano, sabe?
	Só que ele não deu o que o Manteric vê é o veredito do Copalis, né? Sim.
	trabalhando ali, mostrar o Workflow, algumas coisas assim, bem alto nível, só se você quiser reportar alguma coisa. Fica à vontade, tá? Depois eu complemento, mas também se não quiser, tudo bem, na próxima a gente reporta também, tá? Só pra você ter uma ideia de números aí, tá?
	em 3 dias que eu tive o bot rodando, ele mergeou pelo menos uns 50 PRs tá? ele conseguiu mergear uns 50 PRs onde tinha que cair solução de falha de segurança, refecto, cobertura do teste, tem vários tipos de solução. coisa de segurança também, remoção de dados sensíveis em logs, ele vai fazer várias melhorias aí assim, pelo menos quando... e isso não estava por request online por causa daquele bug que eu comentei contigo ali, a partir de ontem que começou a registrar...
	registrar novos usuários ali, tá. Mas assim, pelo menos os 50, pelo menos os 50 packs já foram regiados basicamente automaticamente, tá. Ah, bom demais. Eu vou adicionar tipo um bullet point só. É, porque o foco dessa nota vai ser back-office e collections. O software developer vai ter, tipo, 5 minutos. É mais pra mostrar que a gente tá alinhado também, sabe?
	sobre as frentes legal é cara se quiser a gente pode marcar uma depois
	monta de férias e a gente pode ver como que a gente conecta algumas coisas do gira
	Eu não acho que o processo aqui funcione bem para tarefas complexas, tipo uma tarefa que tem que criar interface gráfica, um botão na tela, criar features complexos, mas se o time tiver tarefas de efeito no backlog... investigação de bugs e coisas assim, e isso funcionaria bem, tá? Para esse tipo de coisa funcionaria bem, tá? Eu acho que para a gente ter features e coisas de interfaces assim, a gente precisa de um pouco mais de evolução aqui ainda, tá? Ah, beleza.
	Aí a gente usa recursos da Factory para evoluir esses pontos aí também.
</content>
</page>
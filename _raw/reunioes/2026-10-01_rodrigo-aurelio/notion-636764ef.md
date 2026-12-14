Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3eced3be185b816c8f14f481636764ef as of 2026-10-01T13:48:16.229Z:
<page url="https://app.notion.com/p/3eced3be185b816c8f14f481636764ef">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1" title="Rodrigo / Aurelio ‣"/>
</ancestor-path>
<properties>
{"title":"Rodrigo / Aurelio"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Mapear quem precisa da imagem Docker e abrir PRs para migração do Langfuse [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b8078a179c25a4fef176a]
	- [ ] Organizar calls com times não-técnicos para apoiar a migração do Langfuse [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e58680d93ed7c50e83]
	- [ ] Fazer comunicação obrigatória sobre a Lib para os times (time do Hideki e outros times identificados) [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b805986dbf6fc5dcc6582]
	- [ ] Falar com Hideki para oficializar o mapeamento do catálogo no Backstage [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80d589bec1cc65465707]
	- [ ] Adaptar o Langflow para que o nome do flow bata com o nome do agente no catálogo [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b8000a215fb5ab5f259ce]
	- [ ] Resolver ID do flow para nome no Langflow [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80be82c7e7f949779267]
	- [ ] Explorar possibilidade de bloquear requisições no LiteLLM sem tags em conformidade após adoção completa [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b808cbd3ef599536a79c0]
	- [ ] Consultar API do Backstage via MCP para cruzar agentes e gerar relatório do que está faltando [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80688eabc88436645dbe]
	### Progresso
	- A imagem do Langfuse está sendo atualizada com duas versões major acima da atual [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e58680d93ed7c50e83]
	- Nova classificação criada no Backstage em colaboração com Rafa Leão para catalogar todas as aplicações e agentes da empresa [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80c793dbe8e1b6621dcb][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80f79e69ef78b778d133]
	- Sistema de catálogo permite visualizar sub-agentes, descrição, lifecycle e URLs de cada agente [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80f79e69ef78b778d133][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b801c9d7fd83bbd6cd35c]
	- Catálogo suporta repositórios com múltiplos agentes, cada um tratado como entidade separada [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b807580dfd4d27ade0d8b][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e6a7bbf352b22aa8f6]
	- Agents são categorizados por especialidade (discovery, investigação, refinamento, execução, fix de PR) [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e6a7bbf352b22aa8f6]
	- Página de relatório de custo publicada com gráficos de custo por tag [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80b48714fec16f6a204c]
	- Tags implementadas para Langflow Lab e outros projetos, incluindo agent ID e SDK client [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80fa948dde1ddffb4f60][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b8002a515dbb68cb057c7]
	- Comunicação sobre a Lib já foi feita no canal [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e8b177f8de32ff4d88]
	### Bloqueios
	- Poucos repositórios estão usando a Lib atualmente, ainda em processo de mapeamento [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e8b177f8de32ff4d88][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b805986dbf6fc5dcc6582]
	- Manutenção do catálogo pode ser desafiadora para projetos via Langfuse, onde equipes usam interface e não código [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80e4b3cff1af5e8ff44b][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80d4a7defa749909c56e]
	- Falta normalização no catálogo para indicar onde o agente está executando (Bedrock, LiteLLM) e qual hardware está sendo usado [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b80289e4de3d70b77dea0][^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b8044aafddc3ec844a2f5]
	- Necessidade de definir se agentes que rodam na máquina de cada pessoa devem ser catalogados [^https://app.notion.com/p/3eced3be185b813d9375ea7f7843f7b1#3eced3be185b809abdc3d7a90a2550eb]
<empty-block/>
	<empty-block/>
<empty-block/>
	Oi, Aurélio. Oi, Aurélio. Tudo bom? Tudo bem, e você? Tudo ótimo.
	E cara, eu queria ver pra gente ver a questão do...
	fazer o roll out ali, né? Eu acho que o que acontece, né? Tem que ver, se a gente puder mapear quem que precisa da imagem, né? Quem precisar de código docking para a gente acionar, talvez até abrir o PRGAR para as pessoas. Se não for um grande problema, poderia ser feito isso.
	É, eu acho que essa imagem que a gente tá subindo, ela sobe, acho que duas versões major do Langfuse, porque a gente tá com o Saz agora Acho que aí eu tinha que organizar e fazer calls com os outros times, principalmente os não-técnicos, para apoiar a migração.
	Mas, teoricamente, não tinha ninguém, nenhum técnico usando.
	Alguém técnico tem que ser responsável pela aplicação, então, assim... Beleza, então eu acho que eu vou seguir nessa linha, então. Abri o PR e pedi que eu não tinha que usar.
	E aí a gente tem a questão da Lib, né?
	É isso. A Lib tem poucos repositórios, e aí ontem eu tava trocando uma ideia com o Daniel, acho que vai ser mais fácil pedir pra eles usarem. Eu fiz a comunicação no canal. A gente só tem o... O que que a gente tem ali usando? É só o...
	Só tem um time usando, ou a Libya? Acho que... não, é... A Libya ainda nenhum, né, mas que poderiam usar, acho que dois times. O time do Hideki e... Algum time do seu, de seus, se eu não me engano. Eu ainda tô mapeando, assim, essa relação. Mas eu vou mandar como obrigatório pra eles.
	Ok, e aí, um outro detalhe, tá?
	Onde eu tava fechando isso aqui com o Rafa, tá? Em alguns pontos. Rafa Leão? É o Rafa Leão, sim. E a gente criou uma nova classificação lá dentro do...
	dentro do Backstage, para a gente começar a catalogar todas as aplicações da Linsy, todos os targetes. Então, por exemplo, aqui é um exemplo só do... do agente de codificação do zelador, então assim, ele tem vários sub-agentes, né, e aí ele tem a descrição do que ele faz, né, o life cycle dele e essas informações, né.
	E aí a gente consegue ver os aules dessa aplicação, né? Ah, isso é bom. Desse agente, tá? E aí, como que isso aqui funciona, tá? Deixa eu abrir aqui. E aí, gente? Saber o repositor?
	E isso é tudo baseado no cataloguinho e aqueles casos não sei se vai chegar nisso eu tô adiantando Mais aqueles casos de um repositório ter mais de um agente. É isso, eu vou voltar aqui.
	O que acontece aqui num catálogo íntimo?
	A gente tem o primeiro aqui, a informação, se é sobre o repositório em si, do ecossistema. E aí, né, a gente tem outras annotations aqui embaixo, tá? Que elas são referentes a cada agente que esse repositório tem. Entendi. Tá. A ideia é ter uma entidade dessa aqui para cada agente, tá? Então mesmo que o repositório, por exemplo, vamos supor, eu tenho esse caso aqui que é um agente de desenvolvimento, que é um Ialupe, tá?
	ele tem um monte de processo dentro dele ali, só que no final do dia, a gente separa em vários... a gente considera que a gente tem vários agentes ali dentro, não somente um único agente que faz tudo, ou seja, eu tenho um agente especializado que faz o discovery, outro que faz a investigação e refinamento, outro que faz a execução, outro que faz fixe de PR, né?
	Então, assim, eu tenho várias especialidades diferentes, então pra cada um deles eu categorizei eles como se fosse um agente separado. por mais que eles sejam parte do mesmo projeto. Até quem diria, a gente contabiliza, teoricamente deveria contabilizar custo separado deles.
	Tem, é sentido Até porque quanto que custa o discovery versus o desenvolvimento, sabe? Sim, mas nesse caso ainda continua aquela lógica de uma chave LightLLM por repositório Isso, nesse caso aqui a gente usou LightLLM, nesse caso aqui a gente usou via Bedrock
	Mas eu acho que, assim, a questão do catálogo, a gente deveria normalizar ele para independente da onde que ele está executando, né? Inclusive, eu deveria ter uma notícia aqui, talvez falte uma notícia, para a gente colocar onde que ele está executando, né?
	Se ele está executando via BadRock, LightLLM, e até trazer mais algumas outras informações, qual que é o hardware que ele está usando, sabe? é o Harness que eu estou usando, mas quando a gente fala das aplicações que usam o Lengraphy, Lengraphy é o Harness.
	E aí que tá, por exemplo, aí tem outro caso, por exemplo, o LinkFuse, cara, o LinkFuse é o harness do negócio, sabe, qual que é a tecnologia que eu tô usando por baixo pra executar, sabe? Entendi. Então, talvez a gente possa aumentar os catálogos, né, e começar a ter essas informações, tá?
	E aí o que eu quero ver lá depois é a hora que a gente vai ter que pedir pras pessoas começarem a cadastrar isso aqui, tá? Eu acho que... pode falar. Eu tô aqui pensando em... Essa tag aí você aproveitou um pouco do que eu fiz, né? Eu vou fazer alguma modificação, acho, no Langflow Lá ele tá considerando o Flow como o agente E aí, fazendo um Injection
	do nome do flow, eu vou ter que adaptar algumas coisas.
	O nome do agente, o Flo, não sei, deveria bater com esse nome aqui sempre. Deveria sempre bater o questão. Por quê? Porque isso ajuda a gente a gerar um relatório. Gente, olha só, o que está entrando dentro, talvez, do Lite LLM que não está no catalogado?
	Isso aí a gente corre atrás, por exemplo, das pessoas para manter atualizado. Por quê? Porque... Criar isso aqui atualizado, quando o projeto, por exemplo, o Lagging Graph ou o Patch Hockey aqui é um pouco mais fácil porque o time cadastra isso aqui durante o código, né? Sim. Só que outros projetos não é tão simples assim, por exemplo, Via Linfuse.
	Cara, a galera queria ver a interface. Como é que ela vai criar isso aqui, né? Então alguém vai ter que entrar, de vez em quando, em algum tipo de processo, vai ter que entrar no lang FUSE lá, no repositório daquela aplicação e mapear ali, por exemplo, quais são os agentes que esse negócio está produzindo aqui Pode ter uma rotina também, né?
	É vai estar perfeito? 100% atualizado? Não, vai estar melhor, mas pelo menos a gente tem uma visão do que tá rolando aí e aí a gente consegue, lá no backstage e tal, depois, a gente gerar uma página dedicada só aos agentes o que é agente de cliente, agente de desenvolvimento, agente de...
	aí a gente meio que categoriza lá e consegue ter uma visão clara da empresa e isso olha só o que passa via Light LLM e via Bedrock não é posterando aqui os agentes que rodam na máquina de cada pessoa que eu acho que esse daí eu acho que a gente não deveria catalogar é, é, isso é uma questão, mas é bom isso, né, até pra...
	Tipo, medir se a gente tá usando cache ou não, e aí forçar, tipo, estratégia de redução de custo, né, coisas assim. Não sei.
	Sim, sim. Não só é recorrer ao curso, mas é otimização, né. E a galera saber que existe um agente que faz tal coisa também, né. Porque, às vezes, o pessoal adora fazer coisas duplicadas, né. Sim. Eu publiquei os... a página de relatório de custo já com o custo os gráficos de custo por tag não sei se você vai usar isso e eu também não sei se esse é o melhor lugar pra estudar
	Era uma iniciativa que eles tinham e eu usei ela mesmo.
	Para esses agentes, esse tipo de local que roda, tem a intenção, vai ser a última obra lá.
	Aí o que tá feito por enquanto em GenoTags é o LinkFlow Lab, que é nosso mesmo, mas tem alguns stakeholders que usam. Aí alguns textos. Soltar uma audiência...
	isso o agente aqui esse agente aqui ele é ele é uma tag que a gente manda também não é a gente manda como o e o ID do flow do link flow eu tô tentando resolver se o ID para o nome e ficaria melhor tá é se a gente conseguir resolver para nome ele é automático melhor
	De qualquer jeito, teoricamente, os outros projetos vão vir com o nome que está lá no processo. Sim, isso. Cliente, isso aqui é nosso, né? É uma tag de fone de SDK que o LiteLNM recebe quando a chamada é enviada. Aí pode ser esses aí ó, top 5 clientes, que na verdade é o SDK. Pode ser a SYNC, OpenAI ou Language Chain.
	Na onde? Tem gente que chama até com HTTPX ali, vai saber. Ah, tá, entendi.
	É, talvez esse cliente, que tag é essa? É, do próprio Nightly Game, ele é sério, tipo... Dependendo de como a aplicação construiu o client, isso é enviado. Então esse método assim que é o OpenAI, a web tá usando esse método pra chamar o client ali. Talvez a gente possa usar esse, então, pra mandar o RAR.
	Tipo, no final do dia, no final do dia, a gente tá falando do Ragnos aqui também igual, né? Tipo, vou mandar, tipo, se eu estivesse rodando via Operandis, né? Seria o Operandis, né? Poderia usar a mesma estrutura já, nem precisaria criar uma nova, né? Isso. Por enquanto é isso, mas eu vou...
	Tá, legal. É, e aí eu acho que depois a gente consegue...
	cruzar, por exemplo, os agentes que estão aqui, né, e garantir que eles estão todos no backstage, né, aí dá pra consultar a API do backstage, via MCP, né. E meio que cruzar e fazer o relatório, cara, o que tá faltando aqui dentro do processo, tá? O MCT backstage é aquele do Developer Hubs, acho que é. É o Developer Hubs, sim.
	É. Tá, beleza. Change games. É isso. Acho que vou falar com o Fidek então, pra gente colocar, e a gente vai ver de oficializar aqui esse mapeamento do... do catálogo ali, né, pra ficar suave, tá? Tá ótimo. É, bom, isso. Eu tava sentindo falta de... mais uma dúvida. Você pode ter de... ou acha que faz sentido...
	gravar as ficções que o Light LN recebe sem tags, tipo, ele bloqueia, se não tiver as tags em conformidade a gente bloqueia, em algum momento ou não. Se tiver opção de a gente bloquear e definir um e-frozen no TLE, né?
	É a melhor coisa que a gente deveria fazer é bloquear, sabe? Pra gente evitar que a gente tenha que ficar fazendo de reversa e de um monte de coisa, né? Tá bom. Depois desse todo mundo adotar, eu vou explorar essa possibilidade, parece que tem como sim. Fechou.
	Eu acho que com isso aí a gente consegue mapear já bastante coisa Tá bom, mais alguma coisa ou é isso? Não, não, é isso Obrigado, Aurelio. Qualquer coisa você pode chamar Tchau.
</content>
</page>

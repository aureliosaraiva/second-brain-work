Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3ebed3be185b81d7b945df6ec648c5fd as of 2026-09-30T12:01:26.501Z:
<page url="https://app.notion.com/p/3ebed3be185b81d7b945df6ec648c5fd">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3ebed3be185b811d95fbc51e82629413" title="Aurelio / Renato ‣"/>
</ancestor-path>
<properties>
{"title":"Aurelio / Renato"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Alterar nome da aplicação no PR do novo repositório e enviar para revisão [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8059a983c03f2ea5630c][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80f495f9cc9d29d6634e][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8080b262d51ddc6fd122]
	- [ ] Enviar DR de Flagsmith para o grupo de especialistas no canal para revisão [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b804c9c84c31a342e4c51][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b806ea5c7c5210d55cd22]
	- [ ] Adicionar seção sobre uso de caching na DR de Flagsmith [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80bb886ccefa9a25d463]
	- [ ] Adicionar seção sobre cenários onde não usar Flagsmith na DR [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80ed85dbfcdb05cc4340]
	- [ ] Aguardar aplicação estar estável antes de subir para produção (não habilitar deploy ainda) [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80cd9208c81d8dd64dea][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80e8a728fd200660c91d][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8052b476d784b8f3e5e8]
	- [ ] Pensar em solução para remover dependência de BSP Contract no fluxo de Credit Home [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b802ca138d3c34ad8d9c1][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b802da86dc018e9e57baf]
	### Progresso
	**Novo Repositório: Loan Products**
	- Decisão de criar novo repositório chamado "Loan Products" (ou "Loan Application Products") para unificar backend de todos os produtos [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8059a983c03f2ea5630c][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80f495f9cc9d29d6634e]
	- Começará com Home e depois trará AutoEquity e Benefícios [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80fda354dead096a6ed0]
	- Nome final definido como "Loan Application Products" (pode ser renomeado futuramente quando incluir seguros e rentals) [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8006a306c666e59a6cdf][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8080b262d51ddc6fd122][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80108df1faec4c2f6636]
	**Arquitetura da Aplicação**
	- Entry points Kafka serão multiproduto, mas SQS e Workers serão dedicados por produto [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80e38766d7416e3de914][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b808eba38d09647a71093]
	- Separação de filas SQS por produto para isolar responsabilidades e evitar que ajustes em um produto quebrem outro [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b804dabdec716f4cca08f][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80eaa414c7f737e8d8c9]
	- Codebase e pod serão os mesmos, apenas infraestrutura SQS será segregada [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80e4bad8d20631f0f29d]
	**Criação de LAP**
	- Home nascerá direto na LAP (Loan Application Platform) [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80a98df8db6be5f5125e]
	- Criação de LAP com base em Acquisition, mas tecnicamente é possível criar LAP a partir de person ID, ACID ou PRICE sem acquisition [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80199752ebc9e270e2dd][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8087b4deed8391bfae47]
	**Decision Record de Flagsmith**
	- DR retroativa criada para documentar uso de Flagsmith e cenários de aplicação [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80ca9785d214f6f75d9f][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b804c9c84c31a342e4c51]
	- Necessário incluir: documentação sobre caching habilitado e bibliotecas Kotlin/oficiais [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80bb886ccefa9a25d463]
	- Necessário incluir: orientações sobre quando não usar Flagsmith [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80ed85dbfcdb05cc4340]
	**Experimento com IA**
	- Unificação completa do Gwyncare (mais de 10 repositórios de microfrontend) em projeto único usando Claude Opus [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8045b1aae90f28d5cf8c][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80cba599dd3adcf3a16a]
	- Trabalho contínuo de 70 horas de IA em um mês, 100% já em produção [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80cba599dd3adcf3a16a][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8025b38fd1b2dfdef1bb]
	- Uso de IA Memory do Akita para manter contexto entre sessões [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80798aa2fb26e3b76fa5][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8016b5ddd0ad50cfa8f1]
	### Bloqueios
	**Credit Home - Dependência de BSP Contract**
	- Muitas pendências para Credit Home funcionar em produção [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8004b97ee460d3064b8f]
	- Dependência crítica de BSP Contract para finalizar jornada está criando fricção [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b802ca138d3c34ad8d9c1]
	- Fluxo de contratos envolve muita complexidade: minuta, fark, formalização, desembolso, assinatura, certificado digital, troca de empresa de assinatura [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8064b7a3e60c65fb8be7]
	- Proposta: focar originação até política de formalização, e dali em diante seguir com geração de contrato normalmente [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80779529f025cfceda2b]
	- Não deveria depender de BSP Contract para colocar primeiro contrato em produção [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b802da86dc018e9e57baf]
	**Processo de Deploy**
	- Aplicação não deve ir para produção antes de estar estável em staging [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80cd9208c81d8dd64dea][^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b80e8a728fd200660c91d]
	- Padrão de revisão: não aprovar aplicações vazias sem código funcional para avaliar [^https://app.notion.com/p/3ebed3be185b80dba631fc532fa9830f#3ebed3be185b8052b476d784b8f3e5e8]
<empty-block/>
	<empty-block/>
<empty-block/>
	E aí, me escuta? Sim. Aí, fechou. E aí? Tudo bom? Beleza, e você? O que você faz nessa... Amanhã é chuvosa, ou fria, ou quente. Tá calor aqui cara, tá abafado. Manhã de sol aí, que deveria estar lá praia.
	Praia é semana que vem. Por que? Tá de férias? Ou vai pra... vai... Vou pegar férias só uma semaninha. Ah, tá suave então. Sim. E por aí? Mais dois dias você tá sofrendo já. É, sim.
	E aí, é calor ou é frio? Aqui, cara, ainda tá quente ainda. Mas tá...
	Tá ok até. Não tá tão ruim assim, já teve dias piores. Boa.
	Bom, queria trocar uma ideia com você sobre... Você obviamente tá sabendo, né? Da squad ali de home. É... E a gente trocou uma ideia sobre a aplicação Backend ser unificada para conter todos os produtos, né? AutoEquity, enfim, outras. E eu tava conversando com o Marcelinho e a gente chegou numa conclusão que talvez seria interessante a gente criar um novo repositório.
	que comece a ter essa característica de trazer todos os produtos. Então, seria o Auto Act Loan, só que o nome que a gente deu, eu não achei bonito, mas é Loan Application Products.
	Ou long product? Pode ser. Pode ser long product. E aí, qual que é a ideia dele? É a gente começar com o home e depois trazer auto-act e benefícios quando vier também. Cara, eu acho que, na minha visão, acho que não é...
	É... não deveria ter sido tão complexo assim.
	código-fonte, subir uma nova aplicação inteira com o mesmo código-fonte ali e apontar os endpoints que existem hoje, que teoricamente... É uma regra no DNS do Cong, tá?
	para menos do que a Endpoint, né, e aí a parte mais, talvez um pouco mais trabalhosa aqui é a Kafka.
	É, permissão, eu não ia explicar. Cara, não é complexo, de fato, mas o time não vai conseguir puxar, sabe? Acho que a preocupação é justamente essa. E eu não conseguiria puxar até sexta-feira, por exemplo. Entendo que não daria tempo de a gente migrar.
	Pode ser, tá? Não vejo problema de a gente seguir com a estratégia, tá? É muito mais, cara, acho que não pode demorar tanto pra gente desligar o Auto Action On. Porque vai começar a divergir, tá? Vai divergir e precisa acelerar pra... A questão é que daqui a pouco vai ser um esforço grande só para poder convergir e sair de volta, né? Sim. Ficou pequeno aqui, mas o que eu ia trazer...
	Acho que o Marcelinho entrou sendo uma PR, aí qual que é a ideia, qual que seria essa aplicação Lua no Products, por exemplo? Ela conseguiria, os entry points Kafka seriam multiproduto, né? Mas os XQS e os Workers seriam por produto, que nem a gente está desenhando no orquestrador. Então vamos dizer assim, a gente vai implementar o novo produto...
	A gente separaria a infra dedicada desse produto novo, faz sentido?
	É mais para quando algum produto a gente subir alguma feature e não quebrar o outro. Acho que é mais essa a estratégia. Tá, peraí. Eu entendi. Tá. O pod é o mesmo, de Codebase, de API, o que muda é as filas SQS, eu vou ter fila SQS dedicada para cada produto.
	E eu vou ter tópico Kafka dedicado para cada produto? Não, tópico não. A gente emite algum Kafka do serviço? Não, a gente só consome. Só consome? Ah tá, medo de mal, então a gente só usa o SQS só pra controlar o throughput do Kafka, né? Perfeito. Então, o entry point aqui de entrada do Kafka ele segregaria por produto, né? Então, autoecot, homeecot...
	consignado, enfim, a gente só criaria essa estrutura de SQS nomeado por produto para separar as responsabilidades. Tá aí. Tá.
	faz sentido a gente separar isso nesse momento? qual que é a probabilidade de a gente quebrar os dois produtos, se ele ficar uma fila esquece, porque o carro fica o mesmo o codebase é o mesmo ainda. E se a gente for pensar que uma única vez eu vou escrever o lista do Kafka pra ficar... o lista não, o consumer e o list, né?
	roteando de produtos, teoricamente eu tô roteando pra use case, ou seja, na verdade tanto o lista quanto o consumo, eles são efêmeros, efêmeros não, são quase que agnósticos, só roteadores, né? Qual que é a probabilidade de ele te quebrar? Eu só vejo talvez uma ponta que seria o...
	a questão da volumetria, esse é o que eu veria, mas por quebrada, acho que é difícil, tá? É, mas assim, vamos dizer, a Beaud, a AutoEcho, te fez algum ajuste, algum Z-Case específico dela? ela não vai impactar o AutoEco, eu falei acho que os dois, né? Mas em produtos diferentes, entendeu? É mais nesse pensamento, porque a gente ainda tá mexendo, cara, não tá estável assim o AutoEco, por exemplo.
	Então é mais para a gente ter esse guarda-reio, essa garantia, sabe? Não, não, tranquilo. Só estou fazendo o testamento mesmo aí. Pode seguir assim, tá? É...
	E é um ponto importante também a criação do da lápide hoje a gente auto é que está dentro de auto é que te o First Law, reestruturação está direto na LAP, a ideia de home é a gente nascer na LAP também. A criação da LAP. Criação da LAP com base em acquisition.
	Mas não é o único caminho, né? Tipo, eu posso ainda criar outro queixo pra fora.
	Porque pensa o seguinte, é só pra gente ficar no radar que acquisition não deveria ser uma restrição de criação de lápis, tá? Tipo, aquisition não é a única porta de entrada, não. É, hoje tá sendo, tá? Hoje tá sendo, mas não deveria, sabe? Eu deveria ser capaz de pegar uma person...
	um ACID, um PRICE e iniciar uma LAB. A gente só não tem a capacidade técnica pra isso, não tem use case desenvolvido, mas seria possível. É, não tem use case, mas... Mas a ideia seria pensar que eu não precisaria de uma acquisition, né? Sim, daria para criar a LAP com base em outras, sem problemas, não tem...
	Nenhuma restrição quanto a isso.
	Lua. Não, beleza. Segue, segue o barco ali, tá? Tá, então Lua em produtos. É isso aí, pessoal.
	É, eu acho que é long prod, eu acho que não precisa botar a long application não. A gente tá botando long application e um monte de coisa e não tá fazendo muito sentido.
	Beleza. Tipo, o orquestrador faz sentido, mas o propósito, a gente colocou, por que que tava todo mundo na dúvida? Qual que foi o nome? Gente, então define esse nome aí e vamos parar de... vamos focar em escrever código do que pensar no nome. Mas não vale, já que tá errado a gente seguir errado, por aí todo mundo fica errado igual.
	Dessa forma, sim. Vamos seguir logo o Application Product, então, minha sugestão. Quem não difere dos outros.
	Uhum.
	Fechou. Fora que o application a gente vai renomear, tá? A gente vai ter que renomear em algum momento. Vai ter que se chamar só application. A gente vai ter que tirar isso longe aí, porque ele tem seguros, né, e tem outras coisas Rentals também, que a gente vai colocar lá dentro. Boa. Fechou. Tá, só pra ficar no radar.
	Tá bom. Cara, da parte da PPR ali, né, do novo repositório, é isso? Eu só vou alterar o nome da aplicação e eu mando pra revisão? Aí como que tá funcionando a revisão de novas aplicações? É você direto ou tem um comitê? E eu queria falar também de uma DR que eu puxei, que é mais retroativa, de Flagsmith.
	Volta aqui. O cara foi embora já. Arrumou? Arrumou. Eu sou a gelar esse negócio do meu olho. É isso que importa. Boa. Eu tava comentando sobre uma DR que eu abri de flagship, cara. A gente não tem hoje um...
	Uma DR no time teve uma conversa, ah, você usa flagship ou não? Eu fiquei questionando, cara, não é porque não tem a DR que a gente não segue, é um padrão que já existe há um tempo, né? E eu só quis criar de uma forma retroativa para a gente indicar que eu trouxe alguns cenários de como a gente aplica.
	o que que deve ficar ou não, depois eu te mando a PR ali pra você dar uma analisada mas eu queria ver com você se faz sentido a gente ter essa DR, se a gente consegue... Você precisa de avaliação de mais alguém também? Não, não, eu acho que eu não verifiquei aí, tá? Mas a... não vi ainda.
	Mas eu acho que faz sentido sim, tá? Cara, eu acho que você pode mandar, se você quiser, mandar lá no grupo de especialistas lá, pra galera dar uma lida também, sabe? Marcar o... dar um channel lá no canal, né? E marcar o pessoal. Mas assim, eu acho que não tem muito questionamento aqui não, tá?
	Eu acho que... eu não li, tá? Mas eu acho que tem dois pontos que é importante talvez ter na DR, tá? Um é sobre o uso do caching. está habilitado, e volta e meia a gente tem que ficar comunicando isso, né, e isso poderia ser parte de uma DR também, né, tipo, olha, a gente usa, essa é a biblioteca do Kotlin, essa é a biblioteca dos oficiais, né, e elas têm esses recursos aqui de teste, então por padrão a gente deveria estar usando ela a nível de back-end, tá?
	E o outro é de, cara, a gente deveria ter uma sessão do que, quais situações a gente não deveria usar o FlagSmith. sabe, tipo, trazendo alguns exemplos que... Tipo, URL de ligação. Tipo, um true e um false para ligar coisas, sabe? Cara, tem várias coisas que fazem, às vezes é muito mais tranquilo eu colocar isso numa config de ambiente ou uma config do próprio projeto, né, do que colocar uma flag para ficar controlando se eu liga, desliga de alguma coisa. Tem que trazer exemplo de conflito, alguma coisa cair.
	é alguma coisa mais para não sei tá tem que pensar é um exemplo que a gente teve recente de ligar e desligar o cartão de crédito mas o problema que a gente fez isso umas 20 vezes Aí ficou 20 PR, só pra ficar ligando e desligando. Eu acho que faz sentido se for um ligar, desligar, sem possibilidade de ficar ligando e desligando.
	isso não precisaria estar no flagship, mas se for um cenário onde a gente está experimentando entendo eu que deveria estar no flagship, que é mais fácil a gestão é mais fácil de ligar e desligar, sim, concordo Ah, é que é difícil, é tudo relativo, cara, então esquece essa parte, tá? Depois a gente faz um adendo, tá? Mas eu acho que a parte do caixa é importante, tá? Tá bom.
	Fechou, cara, da minha parte é isso.
	Você tem algum recado para os próximos quárteres aí? Spoilers? Cara, não spoiler em si, mas é só acho que Roma, né cara? Acho que Roma você vai saber que vai ficar bem caótico aí nos próximos dias. os próximos meses, mas eu acho que dá pra, cara, dá pra gente acelerar bastante coisa, tem muita coisa pronta aí, vai dar pra entregar alguma coisa pra produção? Cara, não vai dar, não tem como.
	Tem muita coisa pendente aí pra fazer o credit home funcionar. E aí o ponto que eu só queria ver ali é a parte de contract. Eu acho que a gente tem que dar um jeito de usar o aumentador. Eu acho que não vale a pena a gente depender de BST contract e assumir o fluxo no final da jornada.
	Então, eu queria pensar uma forma de... como é que a gente tira essa fricção alucinante. Nem que tudo ali em diante seja uma única tarefa manual. Um proxy? Como que funciona isso? Geral, sem proxy, sem contra, sabe? Poderia chamar uma tutela direta, qualquer coisa assim, sabe? O que funcionar, sabe?
	Porque eu acho que tem muita regra no estudo do Kiko Minuta, do Fark, do Fuxo, oficinação, desembolso, assinatura, certificado digital, troca da empresa de assinatura, tem tanta coisa ali que esse negócio é um buraco que ninguém entendeu o tamanho direito.
	Então, eu acho que a gente tem que ver alguma forma, beleza, como é que eu faço a originação, até, digamos assim, o que vai ser final ali, no caso, a política de formalização, e dali em diante, a gente seguir com a geração do contrato normalmente. Acabou.
	Enquanto a gente tá trabalhando na parte do cartão, dos contratos, tá? Acho que não é que a gente deveria deixar pra olhar depois, né? Mas eu não deveria depender de BSP Contra conseguir avançar com tudo isso pra gente colocar o primeiro contrato em produção.
	Entendi. Eu acho que o buraco é mais... o buraco é bem mais embaixo aí. Beleza. É... acho que é isso. E a... Os negócios vêm para a produção ali, tá? Eu esperaria para mandar isso para a produção depois que a aplicação estiver pronta para ir para a produção, tá? Eu seguraria a gente mandar para a produção antes de a gente ter alguma coisa estável em estejo, tá?
	Tá, entendi. Desabilitar o deploy. Isso, desabilitar o deploy, tá? Isso tem acontecido com quase todas as revisões que tem chegado a vir, tá? E aí eu não queria abrir uma exceção aqui, mesmo sabendo que a aplicação, de certa forma, funciona estável, sabe?
	Que é do tipo, cara, a gente chega a aplicação que é on-demand space com quatro Spring Boot vazio. só que aí eu não consigo nem avaliar se o que a aplicação faz, tipo, a aplicação faz, faz sentido, não faz, o domínio, o que você colocou de código-ponte ali, realmente faz sentido, não tem outra aplicação que faz a mesma coisa, então, por mais que eu sei o que está rolando ali, mas só pra gente fazer um bypass no processo, tá?
	Uhum. Então, quando a gente achar que tá estável o suficiente pra ir pra pródia, temos planejamento, olha, daqui a duas semanas vamos colocar em pródia já, né, pra testar. Aí a gente sobe o aumento de pródia inteira, né. Beleza. Fechou? Fechou? Bom. E... Cara, e aí? Copa mais rápido do mundo aí?
	Cara, fiz um teste muito louco aqui pra você saber alguma coisa que dá pra fazer, tá? Você lembra do Gwyncare? Sim. O Gunker, ele é formado por mais de 10 repositórios de microfone Tune e mais um repositório de BFF a parte. Cara, estou há um mês, numa sessão, trabalhando nele.
	unificando todo o projeto no Projector. Me encanta. Peguei todo o repositório e comecei a unificar, não só copiando, mas reescrevendo as features para poder trabalhar como se fosse um monohack de front-end. Tá em produção. Já subiu? Já, a parte que não tivesse sim. Tá toda em produção já. 100% já unificado, um único deploy, um único bundle JS. Falta agora o BFF que tá subindo.
	Mas, cara, só pra você ter uma ideia aí do quanto de coisa dá pra gente fazer em alguns pontos aí, tá? Trabalhou ele desde repositório pelo mesmo tempo, tá? Uhum. O Claudinho ali, né? Então, você chegou a usar... foi o cloud de fato? Sei, o Opus. Com o Opus eu já vi de várias horas trabalhando.
	Segundo ele, eu gastei alguns bilhões de tokens, fiz uma estimativa ali, e... Se eu tivesse usando o API, né, e não a subscription, né, do cloud, eu teria gastado 8 mil dólares nessa migração.
	Interessante. Dinheiro pra caramba. É, dinheiro pra caramba. Mas ainda são várias pra pensar. 8 mil dólares pra onde fica um monte de aplicação? Uhum. uma equipe inteira de desenvolvedores, se eu posso pedir isso à ONU Anacrática, eu ia falar que ia levar, no mínimo, um quarto dia pra fazer isso.
	ia gastar mais, ia gastar bem mais, e tempo né, tempo, ia gastar o tempo do pessoal, revisa, prova, refinamento dele, vai para o produto, volta... Mas como que ficou a sua interação com essa sessão? Ele, de fato, ficou bastante tempo trabalhando sozinho ou você precisou, de alguma forma, interar quando tinha dúvidas?
	etapa, valida, e assim vai fora o tempo que eu tenho fazendo várias outras coisas aí também. Então, mas assim, em um mês, uma sessão ali trabalhando, 70 horas basicamente de trabalho contínuo, ou seja, da I.A. realmente processando coisas. E conseguiu fazer a migração inteira, o que foi bem satisfatório.
	Tudo bom?
	É, a parte técnica é o que tá em código, ele se vira bem, né? Acho que tá evoluindo a parte de... onde a gente dá mais contexto de negócio também isso, acho que um tempo atrás que a gente conversou, não lembro quando, mas já evoluiu bastante. É, eu vou dizer que é quase tudo que, cara, em várias coisas que eu tô fazendo, tá, eu tenho que dar praticamente quase nada de contexto, tá?
	Eu falo para o Cloud, uma intenção, ele cria o plano e executa, e eu não estou usando nem o Harness aqui, o próprio, o Harness não é verdade, isso é outra nomenclatura errada que a gente usa inteiramente, o Harness a gente usa que é o Cloud Code, o plugin teoricamente não é o Harness, o próprio Harness do Cloud Code já é teoricamente
	Cara, ele faz tudo, isso é verdade.
	faz tudo, eu faço uma intenção e ele resolve todo o problema sozinho, cara isso, cara, tá surreal esse negócio
	Bom, e você usa o desktop ou não? O cloud desktop ou o terminal? O terminal. Você está escalando para algum orquestrador de agentes ou está usando direto o cloud? uma sessão ali aberta, e aí a questão de memória, eu tô usando o IA Memory do Akita, ele permite que eu consiga compactar uma sessão sem perder o contexto.
	E aí, por exemplo, o meu Cláudio, ele guarda uma sessão quase que persistente entre sessões. Quer dizer, ele guarda toda a memória entre sessões. Tudo que ele aprendeu sobre aquele repositório. Então, não importa quantas vezes eu interro, quantas vezes eu abro uma sessão, quantas vezes eu faço compact, ele não perde contexto.
	Dá uma olhada aí, depois eu olhava e... Já anotei aqui. É fantástico de usar.
	Fechou? Fechou então. Valeu. Vamos tomar um café.
</content>
</page>

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/381ed3be185b8113b004e37d4f15210e as of 2026-06-16T13:32:32.808Z:
<page url="https://app.notion.com/p/381ed3be185b8113b004e37d4f15210e">
<ancestor-path>
<parent-page url="https://app.notion.com/p/381ed3be185b81d19833cb90ba64cd6a" title="[Orchestrator/Arq. AE/HE] Daily ‣"/>
</ancestor-path>
<properties>
{"title":"\\[Orchestrator/Arq. AE/HE\\] Daily"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Agendar reunião separada com Lucas para revisar detalhes da tela de decisão assistida (Gustavo mencionado) [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80c08a9df0c4807ddab8][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80e8a913d630c6bf440f]
	- [ ] Participar da reunião sobre notas amanhã cedo com Renan (Tati, Erika e Lucas devem participar) [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b804abd5aff7e88c871dd]
	- [ ] Alinhar com Renato sobre criação do atributo de top-up no [Customer.io](http://Customer.io) [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80a99268e970e602cc24]
	- [ ] Passar nomes específicos dos eventos de analytics configurados na Hub [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8039a4d0f811d6043a4f]
	- [ ] Alterações no Spectrum para visualização de vistoria no back-office [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80b89e77f5f986b1fea2]
	- [ ] Aguardar resposta da AutoVista sobre URL do iFrame em produção [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80519500d7200bd588cc]
	### Progresso
	**Intenção de Renda e Residência** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8005b5cfe317803b5fbf][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80818f7ec4599aeec6db]
	- Spike em andamento para estruturar intenção de renda e residência (similar a documentos)
	- Vai gerar um DOI (documento) independente da finalidade
	- Configuração de número de retentativas será do lado da equipe
	**Hub - Encode Review** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80ac8620d25d5fc2b9cb][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8039a4d0f811d6043a4f]
	- Subido em stage ontem, testes em andamento com Mari
	- Eventos de analytics adicionados: Page View, cliques no botão principal e na setinha do banner
	**Monitoramento de Redirecionamento** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b809c9cdfeca96d72af71][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b801fb576f4b97f4ce267]
	- Identificado problema de redirecionamento infinito ao criar lead (end-to-end)
	- Log adicionado no BFF e dashboard no Datadog
	- Filtro configurado para clientes aguardando mais de 1 minuto
	- Casos identificados com até meia hora de espera
	**Razões da Loan Application** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b808885c1e3ab7ca088ee]
	- Spike em andamento para estruturar recurso de razões
	- Aguardando definições a nível de produto
	**Fluxo de Decisão Assistida** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8047bbbde07457290c7a][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80efa136fcc330c8200d]
	- Fluxo ajustado: LAP vai criar tarefa de análise e repercutir no STEP automaticamente sem envolvimento do B.O.
	- Tela e botões desenvolvidos, mas bloqueados por indecisões sobre botão de pendenciar e questão de notas
	**iFrame de Vistoria** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80fcb82af390b3951d9e][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b801fae4dc3e912816ed4][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80b89e77f5f986b1fea2]
	- Quase finalizado, ajustes antes de abrir PR
	- Fallback temporário subido em staging para autenticação com AutoVista
	- Fecha o componente quando concluído
	- Próximo passo: alterações no Spectrum para back-office
	**Workflow de Vistoria** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8041ae69cf11fba99f48][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b806c96d0f41d51c8dbfe]
	- Integração completa do lado da equipe
	- Aguardando ativação de flag para ligar funcionalidade
	- Quando ativado: rejeição na inserção triga task de coleta, e conclusão cria task de back-office
	- Tela já renderizada e com preview disponível
	[**Customer.io**](http://Customer.io)** - Integração de Atributos** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b805087a9f9c9d5ba2c25][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b805298f8f2c797acabf5][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80d290b3c8ecd4da1931][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80438e67ffccfd50b7bc]
	- Discussão sobre como passar valor de proposta para comunicações
	- Problema identificado: Condition Net Values e Condition Total Values vazios no evento Loan Application Updated
	- Decisão: criar atributo de top-up no contato para facilitar uso em todas as campanhas
	- Necessário remapear campos no contact-update dentro da loan-application
	### Bloqueios
	**Definições Pendentes de Produto** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80efa136fcc330c8200d][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b804abd5aff7e88c871dd]
	- Indecisão sobre botão de pendenciar na tela de decisão assistida
	- Questão de notas precisa ser definida (reunião agendada com Renan para amanhã)
	- Lucas precisa passar visão sobre peninsular para Tati
	**AutoVista** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80519500d7200bd588cc]
	- Pendente resposta sobre URL do iFrame (se será devolvida na chamada ou precisa adaptar)
	- Não informaram como ficará em produção
	**Política de Isenção de Vistoria** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8082a3bedf0e62580f7e][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80a3aa2dfe127dff62ea]
	- Ainda blocante para ver oferta
	- Só deixará de ser blocante quando implementado fallback de submissão de arquivos comprobatórios pelo usuário
	[**Customer.io**](http://Customer.io)** - Limitações da Ferramenta** [^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b80ce94edfe759efdcd23][^https://www.notion.so/381ed3be185b81d19833cb90ba64cd6a#381ed3be185b8061b5d9c0ff277d6512]
	- Cada LAP gera contato novo, informação de propostas anteriores fica desatualizada
	- Arquitetura diferente do Segment/Braze (será resolvida quando migrar para Braze)
	- [Customer.io](http://Customer.io) é solução paliativa temporária
<empty-block/>
	<empty-block/>
<empty-block/>
	abrindo agora, peraí, peraí. Não, depois cê me fala, depois cê me manda pro Zé. Vamos puxar daí daqui. Tudo bem? Acho que falta Madri, né? tava falando com a Mari e basicamente ela... a internet caiu então vamos começando
	Quem puxa o borde aí? Posso puxar aqui.
	Boa. Vou começar por mim. É, tô trabalhando nessa spike aqui pra gente estruturar como vai ficar a intenção. de a intenção para renda e residência assim como a gente tem para documentos copia inclusive a mesma coisa tá essa intenção de renda e residência ela vai gerar um dói
	porque, no fim, acabou que dói um documento, né, independente do pra que ele serve. Então, esse spike aqui é só pra complementar as tarefas que já foram criadas. para também acomodar a intenção, tá? Antes a intenção ela acontecia dentro do componente, por baixo dos panos mas a gente prefere fazer a intenção porque assim a gente configura o número de retentativas
	Então isso fica do nosso lado, beleza?
	Tá, Marcelinho tá de volta, tá off hoje pela manhã, né? Mare também, então vamos passar para o Mate. Boa, aqui o... Encode Review é da Hub, eu tô em conversa com a Mari, eu subi em stage ontem e a gente tá começando a testar, ver se tá tudo certo, e aí na Hub, pessoal, eu já adicionei os eventos de Analytics, de Page View, e também o
	eu coloquei cliques no evento de clique no botão principal ali do banner e na setinha também, tá bom? Preenche mensurado aí, beleza? Aí eu passo o os nomes especificos que eu coloquei ali só to aguardando pra gente fechar isso logo já testar mesmo e boa
	E aí, a task que eu puxei ali, que até está incodível agora, é mais uma questão ontem que eu vi, né. Eu fui executar um end-to-end ontem pra criar um lead. E ele ficou na tela redirecionamento infinito, assim, tipo, não respondia Eu falei, pô, aqui tem uma oportunidade pra gente melhorar e pra gente alogs e tal
	E... eu já acabei de colocar um log ali no BFF e também na dashboard do Tata Dog Eu coloquei lá... um filtro, né, clientes que estão aguardando acima de um minuto nessa tela, tá? E tem alguns casos já, tá, pessoal? Tem casos até de meia hora aqui.
	Muito estranho
	Bom, boa análise mesmo.
	Boa, tô com a spike de estruturar o recurso ali de razões, né, da Lua Application. A gente está em algumas discussões a nível de um pouco mais de produto, eu não consegui avançar numa estrutura final ainda.
	Boa, fechou. Esse aqui do board é isso, vou passar para o user asset, tá?
	Go Boa S&Code Review é o fluxo que eu tinha desenhado lá e não conseguimos falar ontem Mas é basicamente pra confirmar ali quais vão ser as integrações ali Eu ajustei de acordo com a visão que vocês trouxeram ontem, do tipo ALAP, já vai... se encarregar de, uma vez que tem um STEP ali, ela vai criar a tarefa de análise e uma vez que atualizada a análise, ele também repercute ali no STEP, não tendo envolvimento da B.O. por tanto
	Mas eu acho que seria legal mostrar no pós dele, por exemplo, para ver os detalhes da tela de decisão assistida Porque tem alguns outros pontos ali E a gente precisa ter um entendimento ali, todo mundo ficando na mesma página Aí, vocês, assim, se vocês preferirem eu posso mostrar no pós dele agora ou se não eu marco um horário à parte pra gente...
	discutir sobre. A de tela e botões já consegui desenvolver, mas aí tem os bloques ali porque tem muitas indecisões ainda, né, de vai ter o botão ou não de pendenciar e... A questão de notas lá também, enfim, tem coisas ainda a serem definidas Então, eu tô com o código aqui, mas eu entendo que é difícil
	Decidi isso primeiro.
	Boa, beleza. A gente pode discutir também, tá? Num horário aparte. O Notas... O Renan já puxou um Macau pra amanhã cedo, né? Acho que a Tati aceitou, você e a Erika é bem importante estar lá também, tá? Depois vamos reforçar com a Erika também pra gente bater o martelo logo em relação a isso. E o Lucas também, acho que é interessante ele trazer a visão dele, né? Porque ele que tinha trazido essa questão de ter o peninsular ali e tudo mais, acho que é interessante ele passar pra Tati também essa questão.
	tal. Deixa eu até botar aqui que eu acho que ele nem tá no invite. É, acho que até mais que a Érica, porque a Érica ela tá mais envolvida ali com o design dos botões e tal, entendeu?
	O que que tá pegando? A do Notas, pra gente bater o martelo. Então, acabei de colocar o Lucas aqui.
	Boa. Pra fechar, Kido? Oh, só uma dúvida. A gente precisa envolver esse JTools? Porque acho que o Notas é um meio que genérico, né? Não, eu acho que você vai ter que iniciar uma nova application, tá? Pra dúvidas, acho que não precisa, né? Beleza.
	Esse do Iframe eu tô quase fechando ele já, tô fazendo alguns ajustes ali antes de abrir o PR. Ontem eu tive alguns probleminhas por conta daquela questão lá da autenticação que eu comentei Que a autoavist mudou e tudo mais, aí eu acabei tendo que subir um...
	um fallback temporário ali em staging pra conseguir criar e consultar as vistorias na Alphavist, mas já tô terminando ele É... um ponto que eu esqueci de comentar ontem, que eu dei o contexto pra vocês, mas eu não falei o que que faltava pra gente fechar essa questão da vistoria, né?
	Então, além dessa tela de iFrame que fecha o componente, tem essa de decisões assistidas que o Gustavo tá tocando, mas também pro... Para a visualização lá no back-office também tem uma parte do lado que a gente vai ter que fazer algumas alterações lá em Spectrum. Então, assim que eu fechar essa parte aí do iframe, eu começo a olhar para essa...
	Tinha essa parte do laudo, beleza.
	Boa, fechou. Uma dúvida de componente que essas duas tarefas aí já fecham o que é componente? Na verdade é uma só, é que uma é a... Uma subtarefa... Ah, boa, boa. ...do iFrame. Essa daí a gente meio que já fecha o componente. A única coisa que acaba ficando pendente é a questão do link, que a AutoVista ainda não respondeu pra gente.
	Eles liberaram a questão do iframe, mas aquele... A URL meio que muda, então eles não falaram pra gente se eles vão começar a devolver isso no... Na responsa que a gente faz a chamada pra ele, se a gente vai ter que, de repente, adaptar do nosso lado Também não falaram como é que vai ficar em produção também, então isso meio que tá pendente Ok, é o link do Lauda ou o link do Iframe?
	do iFrame. Ah, tá. Boa. Aí uma dúvida técnica só, rapidão, o front que bate direto no spectrum ali pra pegar essa informação ou vocês têm um... a gente foi feito com uma camada... Ele patinou o BFF O BFF vai direto pro Inspection Vai pra Inspection e o Inspection se integra com o fornecedor, não é isso, Kidney?
	Isso, exatamente, boa, beleza. Boa, aproveitando o assunto de vistoria, acho que com a última tese que eu subi, que foi o ajuste lá no workflow... é a gente fechou do nosso lado tá então tem uma tese que tem uma tese que ele quer só para ativar essa funcionalidade nosso workflow né porque ficou com o último flag
	Então, quando ela for ativa, já vai estar tudo integrado, tá? Se o usuário for rejeitado na inserção de vistoria, ele triga a task de coleta de vistoria, a task de coleta. E na sequência, quando ela é completa, ele cria a task de back-up. Então, a tela já tá sendo renderizada, né, porque o pessoal ali já tem um preview da tela, do componente.
	E agora, pra ligar, é só ativar, tá? Uma dúvida, a política de isenção de vistoria, ela tá blocante pra gente ver a oferta ainda? tá blocante ela é tá blocante porque ainda faz sentido né porque a gente é só só só não faz sentido ser blocante a partir do momento
	em que a gente adotar esse fallback aí do usuário submeter os arquivos comprobatórios, né? Tá.
	Acho que esse era um... que eu tô botando umas boas fichas aqui de que vai mudar bastante o jogo, por isso que eu questionei um pouco mais aí, tá? Sim, sim, com certeza.
	Boa, deixa eu só responder aqui rapidinho, Tati, a sua dúvida do Customer.io e acho que até preciso falar isso para todo mundo. Lua Application Updated, a gente tem o Condition Net Values e Condition Total Values. Eu não sei porquê uma pessoa que... Em teoria, recebeu a comunicação ali, o evento de updated dela, o último evento que veio de updated dela, ainda estava com essa informação vazia.
	Então, eu não sei se...
	que pode ter rolado, em teoria ele chegou no Proposal Choice, só que esse valor ainda estava vazio aqui, tá, no evento, mas mesmo se ele tivesse preenchido, eu acho que não funcionaria, tá, porque... O Customer.io está olhando para o Step, ele consegue olhar para o evento de Step e para o evento de Atributos. Como esse é um evento diferente, eu não tenho visibilidade dele na hora de configurar a campanha.
	Então, ou teria que estar setado como um atributo no contato, ou teria que estar no evento de step, o valor, tá? Acho que foi esse até o ponto principal que a gente escolheu. Começa sem o valor, mas pensando em ter a regra de comunicação na Braze, daí acho que é um ponto importante para a gente avaliar como que a gente consegue ter.
	o dado do valor para as comunicações se farem melhores Isso vale para a nossa de First Loan também, tá vendo que tá sem valor Isso, tá bom Beleza, então só preciso pedir para criar o atributo de top-up, né? Isso, acho que esse... deixa eu só garantir que não tá mapeado, mas eu acho que não tá não, tá? Não, a gente tá mandando... É, a gente tá mandando com...
	Ah, tem o max, é a prueba de total value, que também tá vazio, não foi isso que resolveu. Person ID, a version da person, product type e updated at. É isso que a gente tá mandando no evento de Lua Application Updated. Vou pedir para criar o atributo.
	Tá bom, muito obrigada. Mas, desculpa, criar atributo do que? De top-up. Atributo de operation type, é isso? Não sei o nome. É, acho que a gente precisa alinhar certinho. Ah, tá bom. Tem que criar de um lado pro outro. Não, mas quem vai criar... Não é criar na lápis, Renato.
	Não, eu entendi. Eu passo para ele te procurar, Renato. Pode ser? Sugestão para funcionar melhor no Customer.io, talvez seja melhor criar no contato. Por que senão a gente tem que ficar propagando essa informação em todos os eventos. É, isso que eu ia perguntar, você falou que tem um evento de... com sua identificação, que só manda atributos?
	Peraí ó, deixa eu mostrar pra vocês. No próximo, né? É... Tela inteira... Ai, não aprendi como é que eu configuro a tela inteira aqui, peraí. janela... também não deixa então pera ai acho que é esse
	O que que acontece, a gente tem dois eventos que a LAP está emitindo para o Customer.io, um é o DSTEP tá, que ele tem esses dados aqui, vou puxar vocês mais para o canto, então ele basicamente tem data de criação, a LAP, a person. o produto, o step name e o status e é isso que está sendo filtrado lá na campanha para fazer o disparo, a campanha está sendo feita em cima do step, tá? Então, a de crédito aprovado, né? A de
	para engajar o cliente tratando de propostas, ele vê o Product Type AutoEdit com status Pending com Step Name Proposal Choice. tá? E aí ele vê como critério de saída, se eu não me engano, o o Step Completed, tá? Se eu não me engano, acho que é isso que tá configurado lá.
	Existe um outro evento que a gente também está mandando para o customer, que é o Lua Application Updated, que é toda vez que a LAP é atualizada. Aí o que eu falei que o último caso, aqui em cima ele é do mais recente para o mais antigo. Então...
	O evento mais recente que eu tenho de lua application update foi esse aqui para esse cliente. E ele recebeu lá a comunicação do Proposal Choice. E aí eu tenho esses dados aqui dentro. O problema é que na interface do Customer IO, na hora de configurar a campanha, eu configuro a campanha baseada em um evento e aí eu tenho acesso ao atributo desse evento específico.
	e eu consigo pegar os dados do contato, tá? Eu vou trocar de guia que aí fica mais fácil, fica mais tangível aqui de mostrar, peraí.
	Mas esse dado do contato que você tá falando, tipo, é um outro endpoint lá que eu tenho que bater no customer pra atualizar o contato? É, pode ser na atualização ou pode ser na criação do contato. Mas o contato, Ronaldo, ele é atualizado com os dados impressos, né?
	Ele vai direto pra contact, né? E não para um evento, ele vai para um evento especificamente contra que o update. Isso, só que o Airbus atualiza aqui, então se a gente atualiza lá, atualiza aqui. Isso, e se a gente atualiza em Personal, ele vai replicar para Loan Application essa informação e em seguida vai replicar para Customer.io, né?
	Porque aqui... Vocês estão vendo outra guia agora, né? Tá, o Workflow. É... O que que acontece? Aqui a gente tá filtrando pelo evento... Step Created, certo? Esse vídeo tá pequenininho pra vocês. Lá tem os filtros aqui, que foi o que eu comentei, né? Aqui ele tem a parte que ele faz o disparo.
	Quando eu vou configurar o disparo, quais variáveis que eu tenho acesso aqui na interface do Customer? Eu tenho as informações do evento que eu tô sendo trigado, que nesse caso... é o Step Created, tá? E aí ele me mostra até o Preview, então eu tenho acesso às variáveis, estou no Step Created, tá? E eu tenho acesso aos atributos desse contato.
	Por isso que eu falei no contato, porque senão a gente teria que mandar todo o evento que viesse de StepCreator e ia ter que falar se é top up ou não, sabe? Ou até em algum update também. Aqui, se a gente coloca aqui, firma a informação que é geral do cadastro da pessoa.
	O nosso já tem data de nascimento, tem o primeiro nome, já tem umas informações aqui que são comuns em todas as mensagens e que não tendem a ter mudança. Então, a pessoa não vai, muito provavelmente, mudar de nome, é mais estático esse tipo de coisa, além de data de nascimento, tá? Aí o produto e tudo mais. Então, isso aqui é quando a gente cria o contato.
	da pessoa no Hermes, ele propaga para cá essa informação com essas variáveis, tá? Se a gente pegar os produtos da esteira antiga, eles têm mais variáveis até. Tá, e você tá querendo usar que valor aí? Aqui falacetopap, porque aqui a gente passa uma única vez e eu consigo enxergar em qualquer campanha.
	Esse é o ponto. Tá, entendi. Você quer passar a Tupac, talvez o valor da proposta... O valor da proposta não, né? A proposta não. A proposta não dá pra ser aqui, que é muda, né? Agora, o Tupac é sempre Tupac, né? Não vai deixar de ser Tupac, provavelmente.
	Bom, ele vai mudar. Pode mudar, sim. Agora é tio, né? É.
	É, mas é assim, a probabilidade de mudar é baixa, mas é sim. Aquele ponto, o que acontece, a gente manda o evento de OneApplicationUpdated em várias propriedades. e manda o evento, não o evento, eles chamam de ponte, é de contractual pedido, lá do Hermes. O contractual pedido do Hermes é o que vai o e-mail, o nome, o telefone...
	data de nascimento e todas as informações sobre a pessoa, tá? Pra gente receber informações do Topap ou outras informações que são da LAP, tá? a gente deveria, então, replicar essa informação para o contact-update. Tá? Ou seja, eu tenho que replicar lá. Então, lá dentro da lua-application a gente...
	Basicamente é só remapear os campos que a gente precisa adicionar, tá? Não precisa... não precisa de alteração de esquema, nada do gênero, tá? Apenas adicionando quantos campos a gente quiser lá, tá? Então assim, deveria ser um ajuste simples aí, tá? Ele não foi feito porque o segment funcionou diferente, tá? Então o objetivo foi feito pro segment e depois que ele trocou o chimereon que...
	E era para ser temporário, não era para a gente ir pelo segment, pelo customer, desculpa, era para ser pela Braze Sim, porque o segment ia pegar a informação do usuário A cada Loan Application Update, ele irá atualizando automaticamente os dados do usuário para a proposta. Então nunca precisa acessar o evento Loan Application Update. Ele acessa a propriedade dentro de uma instância global.
	E aí a única coisa que seria pontual seria para os eventos da DSTEP, mas aí no Customer Ion a gente funciona diferente, né? Então tem que mandar isso lá. Ó, eu peguei até o de autoact da esteira antiga, eles mandam um low amount aqui, mas aqui eu acho que essa é uma informação que muda muito, eu não seguiria esse mesmo formato, tá?
	Mas tem mais informações aqui ó, é parecido com o de home até, então fala se pode mandar SMS, acho que isso aqui foi verdade em algum momento, a gente hoje acho que nem liga tanto pra isso Elegível a FDIC, não sei o que representa, sede de criados, os nomes, né, primeiro e último nome, se foi PQ, se foi aprovado na PQ, Lua Malti...
	produto, origem, se é um usuário passwordless, não sei o que isso é relevante, e até o source, o que vem, né? Só que geralmente o pessoal usa o source pra suprimir comunicação. Porque tem parceiro que a gente não pode mandar mensagem, geralmente a gente acaba olhando acho que pra isso, eu acredito Uma dúvida, se o cliente entrar de novo na jornada, nova proposta, é sobre escritas, informações ou é um ID novo no Customer Management?
	uma nova entidade.
	Excelente pergunta, não tenho ideia. Eu acho que ele gera um pouco, não tenho certeza. Porque assim, primeiro o First Law funciona, mas dependendo de como funciona essa arquitetura a gente precisa diferenciar a proposta. Peraí, vamos ver então. se eu me encontro aqui. Será que era na aba atividades do próprio usuário que você estava ali, Rolando? Eu acho que ele cria...
	Usuários novos, peraí Eu vou filtrar pelo meu e-mail e a gente vê quantos me encontram
	Ah, eu não tô no campo de e-mail, peraí.
	Muito obrigado.
	Fora que vocês vão ver que é super despadronizado, porque tem celfone maiúsculo e celfone minúsculo. Isso é o Fone Benefícios, ai putz Caraca, colocaram o Benefício Eu acho que ele vai gerando novos, tá? Tá Porque eu tenho vários Porque, assim não, pra cada lápis é um contato, claro. É, ah, então o Orlando já sabia, mas... Ah, desculpa, eu tava fazendo outra coisa aqui e não respondi.
	Cada lápis é um diferente, tá? Eu não tinha certeza. Uma vez que a informação ele é... A lápis, por exemplo, é encerrada e queria outro, aquela informação do contato sempre vai ficar desatualizada pra sempre. Bom, é de fato a proposta que ele tá, é com base na lápis que respondeu. É. Não, fechou. Meio ruim isso, né?
	Não necessariamente, porque muda o produto né, e o contato está associado ao produto de certa forma. Mas é o mesmo cliente. Eu concordo, mas traz complexidade usar o mesmo porque se ele rodar duas produtos ao mesmo tempo fica confuso É, mas cadê o MDM?
	É, mas isso se resolve no Cygmulti Final Brazier, tá gente? Isso é uma limitação do Customer.io, tá? Ah, tá. Tá, no Cygmulti funciona diferente, tá? É, a gente não precisa perder tempo com o Customer.io, é... Customer.io tá sendo paliativo aqui. A gente tá fazendo só para cobrir um buraco ali. Então só explicando as características da ferramenta é isso tá gente por isso que...
	é sugestão talvez do de tá no atributo tá eu peço eu pedi para procurar um de vocês aí para saber que a gente vai criar certinho
	Valeu, gente. Bom dia. Acho que tinha outro post dele aí, né? A gente fechou o horário. Gustavo, acho que vale puxar um à parte mesmo, cara, pra... Uma agenda à parte daí, tá? É, e também, vou vir na uma parte, acho que é interessante o Lucas falar com você, tá? Pra ele te passar a visão do que foi estruturado aqui, tá? Tá bom. Você já abriu uma thread, Gustavo?
	Põe o Lucas, me coloca, aí. Puxa, eu acho melhor fazer um sync primeiro. Tá bom, demorou. Como achar melhor. Eu já volto pro parque dele, tá, Renata? Tá bom.
</content>
</page>
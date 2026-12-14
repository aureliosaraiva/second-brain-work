Here is the result of "fetch" for the Page with URL https://app.notion.com/p/401ed3be185b815e94aff2933a36d34f as of 2026-10-22T13:22:40.257Z:
<page url="https://app.notion.com/p/401ed3be185b815e94aff2933a36d34f">
<ancestor-path></ancestor-path>
<properties>
{"title":"Bench AI Creditas \\<> Cloud Humans"}
</properties>
<content>
<p>
### Tarefas

- [ ] Enviar link do repositório da ferramenta XI de code review [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80bfbbbde5fda6e433da][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b804c84cbd6d11818b60f]
- [ ] Agendar conversa sobre como liberar o time de operações para criar PRs [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80ffb078f6c5b14bda44][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8025ba5ce842dc64c2e6]
- [ ] Resolver camada de autorização para propagação de permissões de agentes no ecossistema [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80a9823cdf05f826a8af][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80069771fadcc25fdfde]
- [ ] Implementar processo automatizado de rollback com observabilidade [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80ab89c1c29ef6f8cd78][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80a5bc7eed7d503d1dab]

### Progresso

<b>Adoção de IA na Creditas</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80dd9cc0e94a04428c23][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803eb271f6c5ff74048b][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803780c0f36537b4ed71]

- Dezembro foi o marco de transformação com a chegada do Claude e outros modelos avançados
- Time passou de 15% para 85% de código escrito com IA em junho [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803780c0f36537b4ed71][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80c7876dc39abc2386b7]
- Aproximadamente 200 engenheiros na empresa [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8089883bfa5258aab224]
- Adoção foi top-down: Cloud Code liberado para todo time de engenharia em fevereiro/março [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803780c0f36537b4ed71]

<b>Métricas e Governança</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b801cb417c202687065d2][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803fac5bed064419b075][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b6923bf97645ca63ab]

- Sistema de monitoramento analisa todos os mil repositórios da Creditas
- Todos os commits devem ser assinados com autor + co-autor Cloud Code [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b801cb417c202687065d2]
- Sistema gera métricas e governança sobre estrutura mínima de PRs
- Três anos de métricas acumuladas [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b6923bf97645ca63ab]
- PRs classificados por percentual de código escrito com IA (até 100%) [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8048a22bd2bca4b76806]

<b>Agente Autônomo Zelador</b> [^https://app.notion.com/p/401ed3be185b80639b55fb77cdca37a7#401ed3be185b8050a20bf437a28d77f2][^https://app.notion.com/p/401ed3be185b80639b55fb77cdca37a7#401ed3be185b80ada4fdcb2a79e9eb15][^https://app.notion.com/p/401ed3be185b80639b55fb77cdca37a7#401ed3be185b80be9878de98df408bb8]

- Roda em 68 repositórios atualmente [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80df8711ef8cda76b979]
- Funciona de forma autônoma com LLM própria e estrutura de prompts
- Busca falhas de segurança, código duplicado, refactors e melhorias
- Acessa Datadog para logs de erros e traces
- Acessa banco de dados de dependências para vulnerabilidades críticas
- Gera e prioriza backlog automaticamente
- Pode receber issues delegadas por devs via label no GitHub [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b804a94aeefced60b61b5]
- Limitado a um único repositório por vez (não resolve dependências entre múltiplos repos) [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80d4a5effbc4fdb6fbca][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b801bbd33c3fc6a1d05f6]
- Budget de 20 dólares por tarefa para evitar custos excessivos [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80e7a474f59764f84419]

<b>Code Review</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80419703e30d457f1228][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80bfbbbde5fda6e433da][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80df8711ef8cda76b979]

- Testaram CodeRabbit: qualidade excelente mas limitações de rate limit por usuário [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80419703e30d457f1228][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b1a916ca1fe4c0b00d]
- Implementando XI: revisor open source em Go que roda na infraestrutura interna [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80bfbbbde5fda6e433da]
- XI se conecta ao Bedrock e outros modelos
- XI revisa PR com contexto da tarefa do Jira, não apenas o código [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8065acaaff6c99813856]
- XI em 50 projetos atualmente, expandindo [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80df8711ef8cda76b979]
- Projetos tier 3 (baixo impacto): XI aprova e faz merge/deploy automaticamente [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b5adddcea13f63176d]
- Projetos tier 0, 1, 2: requerem review humano [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b5adddcea13f63176d]

<b>Automação de Merge</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b804c84cbd6d11818b60f][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b804cbf7bc7af303cbf2d]

- Merge Queue habilitada em todos repositórios
- Automerge configurado para eliminar necessidade de merge manual
- Merge Queue enfileira PRs e atualiza branches automaticamente [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8083a3cefd81295df95d]

<b>Observabilidade</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80bbb694fadeea554c8f][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b804ba586d85428344be8]

- Datadog Trajectory monitora 100% das sessões de agentes
- Captura todos prompts, tools, entradas e saídas
- Dashboard customizado para acompanhar métricas de IA

<b>Estrutura da Equipe</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80178b69d40dc55aaadd][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b808ca4fad68ef4725a09][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80c68240db9a436f3673]

- Dois Distinguished Engineers na Creditas trabalhando em áreas distintas
- Renato focado em infraestrutura, infosec e núcleo [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80c68240db9a436f3673]
- Outra pessoa focada em produto, esteiras de contratação, pós-originação e banking [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80c68240db9a436f3673]
- Trabalho sem backlog fixo ou time direto [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b808ca4fad68ef4725a09]

### Bloqueios

<b>Autorização de Agentes</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80a9823cdf05f826a8af][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b98499d9811fa4071f][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80069771fadcc25fdfde]

- Problema não resolvido de propagação de permissões quando agentes fazem chamadas no ecossistema
- Com 400-500 aplicações interligadas, falta de controle pode gerar impacto financeiro
- Risco de agentes alucinarem e fazerem escritas indevidas

<b>Rollback Automático</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80ab89c1c29ef6f8cd78][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80a5bc7eed7d503d1dab][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80f9a26cc2d105197d6a]

- Principal gargalo identificado não é code review, mas rollback automatizado
- Necessário sistema que detecte side effects em produção e faça rollback automático
- Crítico para aumentar vazão de PRs com segurança [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8037a440c31e7d550ab0]

<b>Escalabilidade do Code Review</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b803c8ad5ccb87ba253f8][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b802daa0bdaf3dede3e61][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80ad943bc9f1a9e086aa]

- Agente autônomo pode gerar 2000 PRs por dia (200 repos x 10 PRs/dia)
- Limitações de rate limit do CodeRabbit inviabilizam esse volume [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80b1a916ca1fe4c0b00d]

<b>Adoção por Juniores</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b80a6bf24e6d1d4471526]

- Time júnior teve mais dificuldade na adoção de IA
- Desenvolvedores menos experientes ficaram perdidos sobre o que fazer no dia a dia

<b>Poluição de Issues</b> [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8039b511c29cc4d50669][^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b8020a59ec07220754a08]

- Zelador gera 10-15 issues de discovery por semana por repositório
- Com 200-300 repositórios, levaria informação excessiva para o Jira
- Solução atual: manter issues apenas no GitHub [^https://app.notion.com/p/401ed3be185b81718738f3a12914824d#401ed3be185b800cacabed04265e058a]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

E aí, como é que você ficou?

Todo ósseo aí, e esse coração no peito aí.

A vida espanhola, cara, é isso aí, ó. A vida espanhola, vida de europeu, bem parada, não faz muita coisa.

É, tava melhor quando eu vim morar aqui. Agora que eu tô morando, o meu escolher piorou.

É, mais ou menos, né, porque eu tô com uma filha, né, então no primeiro ano foi legal, mas depois, vai fazer dois anos agora.

Valeu. Aí, assim, já não é mais tão simples viajar dentro da Europa, né? Cara, é fácil ainda viver já, mas a questão com o bebê é complicada. Você já tem limitação de conexão de hotéis, de Airbnb, o que você faz de turismo na cidade, você tem que viajar com locais que tem coisas pra criança fazer.

Então, dificulta um pouco aí o dia a dia.

Não, aqui não tá tendo não. Mas tendo mais é Madrid, Barcelona, Paris, na França inteira tá gerando, mas aqui tá de boa, né? Aqui não rolou nada.

Cara, sei lá, a galera sabe como é que é, né? O pessoal adora inventar uns nomes novos aí, assim, né, pra... Pra inflar a carga no mercado, né?

O Renato tá aqui, então eu e ele como distinto.

Tem eu e ele assim A gente tinha aquela posição de felon antes, lembra? Acho que você não pegou essa posição, né? Tinha posição de felon antes, né? A gente teve dois felons aqui, né? Em si Só que, cara Ele queria usar essa posição Aí na época eu falei, cara

colocar de felo, cara, eu nem sou um distinguish que vocês não acham, eu nem me considero distinguish pra começar, porque quando eu comparo a posição de distinguish e a posição de felo no mercado... Cara, é muito discrepante a minha experiência comparada com as pessoas que estão no mercado. Então eu falei, cara, eu não quero uma posição de fellow agora não, porque seria ruim pra minha carreira, por exemplo, ir pra posição de fellow, sendo que eu não exerceria a posição de fellow que o mercado exige.

Então a posição de fellow é VP de Engenharia, é um VP de Arquitetura. O Distinguished, cara, é uma pessoa que tá lá, tipo, cuidado de um país inteiro, dentro de umas multinacionais, né? Então, existe uma discrepância com o mercado, né? Então, assim, eu diria que eu sou um príncipe com mais poderes do que tu acreditas.

Cara, eu não tenho backlog, eu não tenho time, eu não tenho drible, eu meio que fico solto na Creditas, trabalhando nos projetos, buscando fazer com que as coisas aconteçam e garantir que a arquitetura da Creditas siga um norte aí. que faça sentido e meio que sustentável, né? Então... Eu não tenho time, e assim, não tenho necessariamente um backlog, meio que eu tô solto, né? Tem eu e os alunos, mas aí a gente acaba se dividindo em dois grupos de necessidade de acredita, né?

O Zalão fica focado muito mais com faldeixo, infraestrutura, infosec, o próprio núcleo ali e tudo que gira em torno disso. E eu acabo olhando para a parte que envolve produto, ou seja, as esteiras de contratação, pós-originação. arte de banking, tudo que o cliente toca que está comigo, tudo que o cliente não vê que funciona não está com ela não.

A gente meio que está se dividindo nessa forma aí, sabe?

Mas eu achei difícil conseguir proteger.

Aham.

E como é que tá o desafio aí?

Não, impactou, assim, o mundo, eu costumo dizer que o mundo capotou em dezembro. Cara, em dezembro o mundo capotou, dezembro passado, né? Porque até então eu, assim, cara, eu tava usando o Ligado ali, assim, pra fazer tarefinhas repetitivas, né, tipo, construir o DTO inteiro, né, construir vários testes, pegava um código, copiava no chars.gpt, depois de ter pulado muito tempo assim, né, e escrevia um monte de switch de testes já automático pra mim.

Cara, eu fazia isso pra uma tarefa repetitiva chata, quer dizer... Cara, aí de repente...

É cara, você ainda abriu PR e tudo mais, mas aí depois veio o Cláudio Corgi, o próprio Cláudio, e veio todos os hardwares em si, deram um buzz aí. Cara, a partir desse momento o mundo capotou, porque a partir dali, cara, eu estou há 10 meses... Você escreveu uma linha de código. Cara, uma linha de código. Eu não abro nem PR mais.

E é isso, eu abro o PR, eu digo que eu não me preocupo nem, mas abri o PR e faço o processo.

Cara, acho que tem uns duzentos engenheiros ainda. Sim, valeu.

Cara, foi top-down. A gente fez top-down. No ano passado, a gente tinha, todo mundo tinha compilers, tá, a gente rep compilers, só que a adoção tava meio que, mais ou menos, a galera usando como assistente, algumas pessoas usando, outras não usando, meio que tava opcional, né.

Eu diria que a gente tinha uns 15% só das pessoas utilizando o IEA, né? E aí, em dezembro, cara, a gente mudou o mindset completamente, né? E começamos a ir junto, porque muitos porcentuais também pelo SESC, né? E veio o top-down de que a gente deveria usar IA no dia-a-dia. E aí, a partir desse momento, foi em fevereiro ou março, mais ou menos, a gente liberou o Cloud Code para todo o time de engenharia.

Todo time de engenharia passou a usar o CloudForge, e aí a partir desse momento a gente começou a incentivar cada vez mais o uso e o acompanhamento de IA da Kitakreditor, ou seja, PRs escrito com A, IA versus não escrito com IA.

E já tínhamos muitas remédicas antes, então a gente usou outras remédicas para determinar como é que arriscava a nossa evolução. E aí meio que... Cara, em setembro, lamento, em junho, em junho a gente já estava com 85% de todo o código sendo feito com o IAP.

Primeiro assim, todo mundo usa cloud code, então a nível de organização a gente estabelece lá uma regra que, a nível internacional, que todo o comitê precisa ser assinado com com o Cloud, tá? Todo o commit em si tem que ser assinado com o autor, né, do PR, né, no caso o Dev, mais o co-autor de Cloud Code, tá? E aí a gente tem uma outra aplicação, eu tô pra escrever um artigo sobre isso, né, sobre uma aplicação que a gente fez aqui, acho que você não teve na época.

Ele monitora tudo o que está acontecendo nos PFs da Creditas. Monitora todos os mil repositórios e gera métrica. E não só gera métrica, mas também ele gera governança sobre qual que é o mínimo de estrutura que um PF deve ter para poder ser aprovado. Então a gente usa para várias outras regras de governança, inclusive para determinar padronizações dentro de repositório.

Pra não deixar muito aberto com o time, né? Então, assim, o próprio PR bloqueia se o repositório tá fora do compliance. Não só o código, inclusive o repositório, a gente está bloqueando, a reforça meio que eu tinha. Então a gente meio que cataloga tudo isso aí já há algum tempo, temos quase três anos de métrica.

E aí a gente tem um processo lá dentro que também é determinístico, que analisa os commits do PR e verifica se ele foi assinado com o IA, se ele foi assinado com o IA a gente destabelece algumas labels ali no PR que são usadas para fazer classificação também.

Aí a gente tem os percentuais que a gente classifica, por exemplo, se o PER foi escrito até 90% dos comítios com o IA, e os outros 10% com o MANA, significa que a IA, o PER não foi escrito 100% com o IA. Porque ainda tem o percentual humano, mas quando atinge 100%, a gente fala que o PR é 100% fiel. Então a gente meio que consegue calcular aí, tem uma regra aí pra gente determinar isso.

Falou!

É, é mais fácil, você reúne todo mundo numa sala, que nem na época lá, cara, no começo você não acredita. Reunia todo mundo numa salinha, no banco fácil lá e falava, olha só, vamos organizar e decidir isso. E saía com a decisão.

Cara, as pessoas mais difíceis foram o time júnior, tá? Porque a galera tá meio perdida, não sabe o que faz no dia a dia.

Valeu.

Uhum.

Esse aí eu queria um modo de conversa, a gente pode puxar um modo de conversa aí de como é que vocês colocaram a operação para a Bribé, a gente queria fazer isso aí em algum momento aqui, mas o nosso cenário é um pouco mais complexo ainda.

Esse cara é barato, cara. Tinha um sistema aqui esses dias, ontem, cara, que o time de AIR estava reclamando. Eu não consigo trocar a role de um usuário aqui, então eu tenho que criar um usuário novo com ele no e-mail, poder cadastrar e criar um usuário novo, porque eu não consigo trocar a role dele.

Cara, tá muito rápido esse negócio!

Malda, malda, malda

Ah, que saudade de Floripa.

Começa a ficar barato, não importa, daqui a dois meses eu vou jogar fora e criar outra coisa. Ficou barato criar recursos.

A gente ainda tem um problema que a gente precisa resolver de autenticação interna nossa, que é a propagação de qual é o nível de permissão que o agente vai ter à medida que ele está propagando as chamadas para dentro do ecosystem, como é que eu herdo a permissão que o usuário na ponta tem ou que um funcionário tem.

Ok, assim, agora quando eu tenho um ecossistema com 400, 500 aplicações interligadas aqui, cara, é um caos. Se eu não tiver um sistema de autenticação, a gente perde o controle, porque é muito fácil um loop com a gente de alucinar, dependendo da operação que ele está trabalhando, fazer um processo de escrita...

que pode gerar um impacto, principalmente um impacto financeiro em uma conversão. Então a gente quer fazer esse processo, ainda não está, a gente tem várias aplicações como você tem, mas pontuais ainda. A gente tá tentando resolver a camada da autenticação aqui. Não autenticação, autorização.

Não?

Sim.

Tá, legal. Cara, a parte de review aqui é falar mais ou menos o que a gente tá usando aqui, tá? A gente até fez alguns testes aqui com o CodeHabit, tá? Bastante, cara, a qualidade de Gold Habit e as interações dele é fantástica, sensacional assim, sabe? Tem aprovação, tem tudo, né? Problema, funciona bem para pernas humanos, tá?

mas não funciona muito bem quando eu tenho um throughput alto de um usuário, tá? Porque o modelo de cobrança dele é por usuário, e o rate limit é por usuário, não é pela conta. Ou seja, você não contrata ali, olha, eu tenho disponível 20 mil reviews aqui, né?

para mim é uma org, né? Não, eu tenho um rate limit que é para o usuário definido, e isso mesmo na enterprise, tá? Apagando ali o absurdo, ainda tem um rate limit, e a cada push... A cada push é um podreview, ou seja, se eu faço 5 pushes, eu disparo 5 itens para matar o rate limit. Funciona muito bem para usuários humanos, porque o throughput geralmente é baixo, mesmo usando IA, então são raros os casos que a pessoa alcança o rate limit.

Então a gente tem bastante problema com isso aí. E a gente tem uma outra que a gente está testando, o software interno aqui, que é o XI. É um revisor de código personal chinês, escrito em Gol. roda dentro da nossa infraestrutura, aí se conecta a BadRock, os outros modelos, e aí sim, esse modelo, a gente consegue ter o throughput que a gente quiser de code review, regras e otimizações. A gente tem muito mais liberdade para configurar prompt, regras, pegar a descrição do card e do Jira, para complementar, por exemplo, como é que o agente deveria revisar aquele PR, né?

Ou seja, ele não revisa o PR somente com a informação do PR, ele revisa o PR com a informação da tarefa que originou aquele PR para trazer contexto.

Porque revisar por código, só pelo PR, é uma revisão mecânica, ou seja, a descrição do PR, se ela está sendo escrita por uma IA, o código faz exatamente a mesma coisa. Então, assim, no final do dia, ela vai concordar com ela mesma, fácil, né? Tá? Então a gente meio que tá usando esse x aí, né?

internamente. E aí o nosso limite é budget, que é o limite que a gente define, quanto que a gente quer botar de dinheiro no processo.

É, não tá usando pra todo mundo ainda, a gente tá só em 50 projetos, a gente tá expandindo ainda, junto com o zelador também, que a gente não tá em todos os projetos, a gente tá em 68 projetos agora, repositórios, atuando e vendo como é que tá o acompanhamento.

E aí eu tenho o XI também pra fazer a revisão, tá? Tô trazendo o negócio do CodeRapt ali, porque a gente não foi pro CodeRapt e avançando pro agente autônomo, né? Cara, é... Se eu pegar um cenário da Creditas aqui, o agente autônomo, se eu colocar ele em 200 repositórios que a gente tem, eu estou falando que eu vou ter pelo menos um PR por dia.

Eu tenho 200 PR abertos pelo mesmo usuário, ou seja, eu extrapolei todos os limites de Code Rabbit possíveis. Só que 1 PR por dia é pouco ainda, a gente quer que, por exemplo, o agente autônomo abra 10 PR por dia, aí isso aqui é falando por ver repositório.

E aí eu... Quanto que isso vai dar, cara? 200 aí vezes 10 vai dar... 200 vezes 10? Mil? Não. Dois mil. da abertura do perno, e aí isso reflete em cor de revir, ou seja, imagina só, por dia eu posso abrir mil pernas, se eu quiser.

Ele não intercede, é ele que está, a gente não controla, ele roda sozinho, ele tem uma própria LLV com os prompt dele entre estruturas, e ele busca falha de segurança no próprio código, ele procura códigos duplicados, refactores, que possam ser melhorados.

ele acessa o DB da bot para acessar bibliotecas atualizadas e outras vulnerabilidades críticas, acessa a Datadog para atrás de log de erros ou traces com erros e tudo mais, e tudo isso gera um backlog e ele tem um modelo de priorização e ele vai priorizando isso aí conforme ele vai achando.

Então, assim, teoricamente a gente não toca no backlog do selador, ele mesmo... atua para trabalhar. O DEV tem autonomia, ele consegue pegar alguma isco e entregar para o zelador e ele vai executar também, tá? Só que a gente não está trabalhando nesse modelo de ele fazer feature, né? Mas se o DEV encontrou um bug, eu posso delegar isso para o zelador e o zelador vai lá e vai corrigir o problema, tá?

Então, meio que eu deixo com automaticamente.

Vier isso no GitHub, marque uma label e o Zelladon, ele é iniciado na sequência. Basicamente, é isso.

Cara, é muita poluição, tá? Eu acho que muita poluição da tecnologia, eu acho que levaria muita informação lá pra dentro. E o segundo é que, cara, tudo dentro do ecossistema do GitHub é muito mais fácil de controlar, sabe? É muito mais fácil de gerenciar, tá?

A questão da poluição é o seguinte cara, o zelador ele faz um processo de discovery semanalmente. Ou seja, ele abre lá 10 a 15 ishos que ele encontrou de máxima prioridade nessa classificação dele e ele abre isso aí. Agora imagina se eu tenho 300 repositórios rodando, 200 repositórios, vezes 15 ishos que ele achou de discovery.

Cara, eu vou jogar muita informação para o Gera. Cara, muita informação, sabe? Quando eu tenho 20 de repositório, funciona bem. Quando eu começo a levar isso aí para uma estrutura tipo Jira, eu começo a inchar demais as informações. Fora que, assim, para onde que eu mando? Para o borde do IC, para o selador, para o borde do time que é dono daquela aplicação?

Como que isso impacta a geométrica do Jira no dia a dia, né? para o Jira, né? Fica só dentro do próprio repositório mesmo.

Só SQL REP. A gente não está atacando nenhum problema que impacte, que tenha uma dependência de múltiplos repositórios. Aí isso meio que vira tarefa para o dev fazer. a gente não conseguiu resolver. Por quê? O zelador ele roda no GitRevex, ou seja, ele é um processo, um workflow compartilhado, ele tem uns containers ali específicos para rodar e usar LLM, só que é...

o workflow está limitado ao próprio repositório, não está expandido ali para fazer check-out de outros repositórios dentro daquele processo. É possível? É possível. Só que eu vou fazer uma maracutaia ali para poder fazer esse negócio funcionar. E eu não sei se vai valer tanto a pena assim o esforço, né, de...

que tem múltiplos repositórios nesse momento.

Depende, a gente tem projetos que tem classificação de tiers aqui, então eu tenho tier 0, 1, 2 e 3. De acordo com o projeto eu tenho restrições, maiores ou menores, então meu projeto é tier 3, que são de baixo impacto. O XI faz a revisão, ele mesma aprova, e automaticamente é feito o merge e o deploy daquela aplicação, tá? Projeto TI-012 ainda depende de um review humano, porque a gente tem bloqueio de code outer no repositório para obrigar o time a revisar.

Uma coisa que a gente usou aqui, tá? É...

Cara, eu vou te mandar depois, cara, porque o pessoal chama de Xi, mas o nome dele do repositório que te deu é outro e eu vou te passar já, tá? É... Olha o nome bem estranho. Xi. Uma coisa que a gente fez aqui foi habilitar Merge Keyword e automerge em todos os repositórios que o usuário está trabalhando, porque isso permite que a gente abra o PR automaticamente com o Merge Keyword, então quando o XIA já revisa o PR, o PR automerge automaticamente.

Quando eu tenho um Code Review, ele merge automaticamente com o processo.

Quando eu tiver tier 3 não, quando é uma aplicação de baixo risco não, quando é uma aplicação de tier 2, 0 ou 2, eu preciso de aprovação humana, só que aí eu elimino uma outra necessidade que é tipo, o cara aprovou mas esqueceu de fazer um merge, então assim, quando o time já aprovou, o merge já alta, mas acho que vai desmergir.

Ou seja, todos os checks que ele passou, ele merge automaticamente. E aí a gente usa o Merge Keyword para não entrar na fila de merge. Porque isso evita concorrer com o merge de outro time e ter que ter a bridge atualizada antes de fazer o merge. Existe um problema bem clássico, ou seja, você tem que manter a bridge atualizada para conseguir fazer o merge de pé.

Então o MexicU resolve isso pra você, ele enfileira vários PR e ele mesmo vai atualizando a cada vez que for justificar o inverso.

Eu acho que ela está habilitada no Enterprise agora.

Dá uma olhada, se não me engano acho que está disponível para enterprise só, mas... Mas dá uma olhada, geralmente está lá na configuração do Rollset do repositório, tá? Você abre letra na Rollset.

É, cara, hoje centralizado eu não tenho nada não, tá? Eu tenho o meu co-org aqui do cloud, que ele coleta as métricas, né, e aí eu tenho o meu dashboard que eu uso para acompanhar o... e a cor que coleta a geométrica. Agora, sobre o funcionamento do agente, todos os detalhes do agente vão para o Datadog. A gente usa uma feature do Datadog chamado Trajectory. É uma feature nova que eles lançaram há algum tempo. Ele meio que intercepta tudo o que acontece no agente, independente se é Cloud Code, Open Code ou Open Hintz.

Ele monitora 100% de tudo o que acontece na sessão. É isso. todos os prompts, todas as tools que rodou, qual a saída, qual a entrada, tudo isso vai para o Datadog. Então lá no Datadog eu consigo saber exatamente o que aconteceu naquela sessão do agente, com precisão.

Ah, não, a rede está nos milhões, aí. A rede está... É, mas o nosso maior consumo é log, né? Log é o que mais gera problemas pra gente, tanto é que a gente tem que cortar os logs indexados aqui depois de um XT, porque senão os custos vão só subir.

A nossa WS é a que mais custa né?

Ah, tem muito lixo lá rodando, né? Estão até eu matando ali, todo mundo... Não, cara, o tempo inteiro eu estou derrubando a aplicação aqui só pra ver se rola algum incidente. Chamei o horicídio direitinho da letra.

Valeu!

Cara, eu não usei nada pronto, só que eu usei o... como harness, eu usei o Upper Handles SDK. Então, o OpenRendez, eu te mando o link depois ali, é um projeto OpenCensus, e ele permite porque eu me conecte a... a bedrock, ou uma conta da cloud, VPI, coisas assim, e basicamente ele cria um container que roda no GitHub Action, que ele tem autonomia para rodar e executar o processo. Uma coisa que eu fiz aqui para o processo é garantir que cada tarefa tivesse um budget também de execução.

Esse é um ponto importante. a hora que vai trabalhar com agente autônomo. Qual que é o budget por tarefa? No meu caso aqui, o meu budget é 20 dólares. Não passa de 20 dólares tentando executar uma tarefa, senão ele fica lá eternamente e vem uma fatura gigante por causa de uma única tarefa que ele ficou infinitamente tentando resolver e não resolveu.

Então, o Open RAN permite definir algumas regras em conjunto com o Bedrock para rodar o projeto. Claro, e aí eu tenho um monte de script de Python que roda no próprio flow, que faz o processo determinístico do flow inteiro.

Cara, não, uma vez por semana eu rodo o próprio cloud ali assim, ele analisa todos os projetos que estão rodando no Zelato, analisa todos os PRs e busca a melhoria do que eu deveria estar aplicando no dia a dia. Então, assim, eu acabo usando o próprio agente para analisar o que ele fez nos últimos... não o que ele fez, porque é outro agente, né, como é que eu posso melhorar o processo com ele, tá? Porque, assim, com pouco projeto é tranquilo, mas, cara, não tem como eu monitorar 50 projetos para saber como é que ele escreve o código, né?

O time tem autonomia, o time que é o aluno daquela aplicação, ele consegue fazer file timing do prompt, eu vou ajustar alguma coisa que é muito específica daquele projeto ali. Então o time consegue ir ajustando no dia a dia o que o zoologista deveria fazer de discovery e o que deveria trabalhar.

Só um ponto sobre a questão de review, a gente tem o primeiro plano de review aqui. Mas, eu vou te dizer que o problema não é Code Review o cargado, tá? E eu acho que a maioria das empresas não deveria se preocupar com Code Review. Na maior parte de casos, à medida que você aumenta o propósito de IPRs, tá? Cara, qualquer desenvolvedor, ele vai fazer uma revisão superficial.

Cara, eu tenho abrido um monte de PR, ele não vai mais ler, ele não vai mais ler o request gigante de instrução que a IA fez do próprio Córdoba desse dia.

Isso, então, no final, cara, não tem mais, então confiar num agente de IA para fazer revisão e ele aprovar, é ok. O gargalo que eu vejo, que as empresas estão esbarrando e a gente também, é rollback automático. Como é que eu deixo o fluxo fazendo o deploy automaticamente? Com segurança que ele vai fazer o rollback se algo for errado. E aí sim eu delego para o humano, tá? Então o ponto principal para destravar o code review, destravar o fluxo de PR, não é revisão de PR, tá?

Na minha opinião, é um processo automatizado com observabilidade e de rollback automaticamente à medida que eu detectei que aquele IPR gerou algum side effect em produção. Tá?

Então, assim, eu estou trabalhando para resolver esse ponto aqui, tá, e não somente só o Code Review, tá? O Code Review, ele, beleza, é uma camada ali, cara, mas o meu problema é... é impromissão.

Uhum.

Sim, cara, eu acho que o ponto principal para aumentar a vazão, cara, é monitoramento e introdução, é a observabilidade, é isso que vai fazer a diferença. Porque assim, a quantidade de PR cada vez vai aumentar, cara, assim, não vai baixar, vai aumentar a quantidade de PR. E qualquer revisão de PR humana, ela sempre vai ser superficial. E eu diria que assim, o agente de ar faz uma revisão melhor do que a gente muitas vezes.

e escreve código melhor do que a gente também, na maioria das vezes. Então, assim, o que eu vou fazer de diferença ali, revisando manualmente linha a linha do que o código que eu estou escrevendo.

Claro, claro, vamos falar assim, eu quero falar sobre essa parte aí de liberar a operação, o time de operações fazer pé, isso aí me interessa bastante.

Fechou então.

Valeu pessoal, qualquer dúvida manda uma mensagem aí, tá?

É isso é o que lhe falo a frente das costas.

Olá, gente! Tchau, tchau!
</p>
</content>
</page>
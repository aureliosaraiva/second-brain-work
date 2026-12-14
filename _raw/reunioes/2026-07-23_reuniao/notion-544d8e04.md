Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3a6ed3be185b80f3a4c2d6c2544d8e04 as of 2026-07-23T12:50:59.971Z:
<page url="https://app.notion.com/p/3a6ed3be185b80f3a4c2d6c2544d8e04">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3a6ed3be185b8036ba83d55a20dff5e9" title="Agente autônomo de manutenção de repositórios — 23/07/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"Reunião <mention-date start=\"2026-07-23\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Enviar configurações do repositório para habilitar o agente nos repositórios da equipe [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80f6a99ac2de0541b2e6][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80baba4ed2d61983a1c7]
	- [ ] Implementar integração com Datadog para capturar erros de logs e CPF vazado [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80aab1d4ca8fa7a57305][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80fc942ad365915c9532][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80baba4ed2d61983a1c7]
	- [ ] Avaliar implementação no núcleo e nos apps da STD [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80fc942ad365915c9532][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80089713c07f48307972]
	- [ ] Fornecer API do GitHub em nível de org para habilitar MCP [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806cb3afed599774bee5]
	- [ ] Criar scan de comentários TODO no código para gerar tarefas automaticamente [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80da81e2fcff4133d178][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b8090b795c827cb53d916]
	### Progresso
	**Agente Autônomo em Operação** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80ffb072c7e3c6f071fc][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b8028923dd266e0a3dfaa][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80598974f95fed4972ee]
	- Agente rodando atualmente em 2 repositórios (um com 4, um com 5) [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80d9ba17e7f8126f99b9]
	- Funciona 100% integrado com GitHub, sem dependência do Jira
	- Cria backlog próprio investigando problemas de segurança, ausência de testes, dependências desatualizadas e refactoring
	- Fluxo completo: descobre issues, refina, cria plano de execução, abre PR, faz review, conserta CI
	**Funcionalidades Implementadas** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80e297cec20aaa1d8f1a][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80dbb07fd353b4964f29][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b801cafcfd6ac91804300]
	- Orquestrador roda a cada 12 horas (configurável para 30 minutos ou 1 hora)
	- Funciona como team leader: gerencia backlog, prioriza issues de segurança crítica
	- Auto-merge habilitado: se passar nos checks e for aprovado, faz merge automaticamente
	- Estratégia de review: estática (roda testes) e LLM (valida critérios de aceite)
	**Detecção de Vulnerabilidades** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80f3ba10f96f729eb706][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80b68f78f292e56c151d]
	- Analisa logs em busca de vazamento de dados PII
	- Abre PR automaticamente removendo dados sensíveis
	- Requer calibração: inicialmente identificou ID de person como PII incorretamente
	**Integração Dependabot** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80c09446f33fb0fe5f26][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80848240e41f66cc6f62][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80899395f9b324801fd3]
	- Workflow analisa alertas do Dependabot, cria issues automaticamente com detalhes
	- Agente de refinamento entende como executar correções corretamente
	- Resolve problema de PRs do Dependabot serem arquivados sem merge
	**Configuração e Workflows** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b8072b8a9f739a44f9924][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b8065b0e9d502a35f93ac][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806c9d9ec179fedc8f94]
	- Workflows reutilizáveis centralizados, sem regras de negócio nos arquivos
	- Configurações por repositório: linguagem, prompts customizados, limites de IP, budget máximo por tarefa (\$20)
	- Tipos de tarefa priorizáveis via tags nas issues do GitHub [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80b1b258fddd48217ac9][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806586f2f5c46ec4703c]
	- Paths proibidos configuráveis (workflow, code owner, arquivos de ambiente) [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80e69999cbd5b5eb5d6a]
	**Suporte Multi-linguagem** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b801a8318db82a8b558ad][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b809ab0c7d332dc9bfd49]
	- Imagens Docker customizadas com dependências para Go, Kotlin, TypeScript
	- Permite rodar testes das aplicações corretamente
	**Customização de Prompts** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80498493e5d66e53736d]
	- Prompts básicos podem ser substituídos no repositório específico
	- Permite criar prompts customizados para análise de PII sem afetar aplicação central
	**Rastreabilidade** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806bb86fec2372fba992]
	- Commits incluem metadados do modelo LLM usado (OpenAI) para rastreamento futuro
	**Integrações Futuras Planejadas** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80f5a4e4dafc96fb51b1][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80aab1d4ca8fa7a57305]
	- Integração com Semigrep para análise de segurança
	- Integração com Datadog via MCP para consumir logs e investigar erros automaticamente
	### Bloqueios
	**Limitação do GitHub para Auto-merge** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80598974f95fed4972ee][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80029a53f2ead8367492]
	- GitHub não permite usuários tipo bot/aplicação como code owner
	- Ainda depende de aprovação humana para fazer merge devido às regras de code owner da org
	- Não há bypass possível com bot no code owner
	**Escalabilidade** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b8038875af9ff81d51b61]
	- Implementar o workflow em quase 300 aplicações seria inviável
	- Mascaramento ainda será necessário em muitos casos
	- Foco inicial em reduzir origem dos problemas, principalmente apps da STD
	**Pendências Técnicas** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b803483a5f7cd8a9e2418][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806cb3afed599774bee5]
	- Necessário MCP e chave para conectar no Datadog
	- API do GitHub em nível de org ainda precisa ser disponibilizada
	**Discussão sobre Abordagem** [^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80b68947c93c18e1694f][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b806c9791ca198f877583][^https://www.notion.so/3a6ed3be185b8036ba83d55a20dff5e9#3a6ed3be185b80a396f6c53e018779b1]
	- Debate entre mascarar CPF via regex vs corrigir na origem (aplicação)
	- Equipe decidiu seguir com Linter, mas interessada em saber que agente está disponível
	- Rafa havia sugerido abordagem que foi substituída por Linter
<empty-block/>
	<empty-block/>
<empty-block/>
	é cara eu tô com problema de tá com com outro e daí o Rafa comentou sobre o sobre o que você construiu do Hintz Free que acho que ele tá pegando apps deprecadas né. E daí eu precisava... de algo que rodasse periodicamente pra pegar CPF e daí criar rejex ali pra mascarar.
	E a Gi, eu não lembro o caso, Gi. Ah, não é um caso específico ainda, é só para eu entender mais como o Redsphere funciona, para ver se eu consigo aplicar em alguma das ideias de automação que eu tive para o PSD.
	E é Firefox, há muito tempo que eu não uso Firefox, e aí eu tô me apanhando e compartilhando tudo com a tela.
	Deixa ver que era possível.
	Tá mais de boda pra...
	Agora a gente tá vendo a tela do Mitch.
	Realmente.
	é o que dá, então. Só para explicar, o que eu fiz aqui com o projeto, tá?
	A ideia dele é ser um agente autônomo que roda dentro de um repositório de forma autônoma e o objetivo dele é basicamente ele criar seu próprio backlog. Ele criou seu próprio backlog investigando problemas de segurança, ausência de testes, dependência desatualizada e refactoring das aplicações. Nesse momento, ele não foi feito para criar features.
	que eu acho que é um pouco mais complexo e precisa de um pouco mais de atenção para isso. Mas são coisas que a gente precisa da manutenção no dia-a-dia aqui, que a gente acaba nunca conseguindo, tá? Então, basicamente, em cima, ele funciona 100% com GitHub, não tem independência com Gira, nada do gente. Então ele mesmo descobre o que ele precisa fazer e aí ele cria iscos com tudo que ele descobriu. Ele refina cada uma dessas iscos, ou seja, vai lá e investiga e traça um plano de execução.
	registra na issue também, executa e abre o PR, e ele também faz o review, conserta o CI e faz outros pontos que precisam aí no processo, tá? Ele só não consegue fazer o merge automático por conta do nosso enrolo estético da org, que elas obrigam o codeowner a aprovar os PRs, tá? Então ainda depende de alguém fazer a aprovação do PR pra poder ir pra lá, tá? E infelizmente eu não consegui. Existe uma limitação técnica no GitHub que eu não consigo colocar um usuário do tipo bot, do tipo aplicação.
	para ser call de alma, ele não deixa, então não tem como um bot a gente colocar no call de alma para dar um bypass. Tô tentando resolver esses pontos ainda, mas daqui a pouco eu penso numa gambinha errada.
	Então, assim, basicamente eu tenho Guiche Rebecto, tenho Warped Hands aqui, basicamente BadRock como ele é leigo. Eu tenho... um zilhão de script bytes ali, e os OrcFlows são reutilizáveis, ou seja, eu replico ele para o repositório e ele está centralizado no .1, então repositório .1 em todo o projeto.
	Então, aqui é só mais ou menos o step que ele faz, o descobre, refinamento, né, até ele estar concluído. Mesma coisa ali, só o Workflow, tem um orquestrador, esse orquestrador ele roda de X tempos aqui, por padrão ele está a 12 horas, mas dá pra botar a cada 30 minutos, a cada 1 hora.
	E ele funciona como um team leader dentro de um time, tá? Ele sabe qual que é o IP, qual que é o limite, o que que precisa ser descoberto, ou seja, se o backlog tá baixo, ele vai lá e... ele cria mais backlog, se tem item que precisa de refinamento ele refina, se precisar ser executado ele executa, então ele meio que coordena esse processo aqui tá, garante ele que a gente tá priorizando as iscas, e aí ele analisa algumas iscas que tem mais prioridades ou não, né, como por exemplo uma isca de segurança de alta prioridade de vulnerabilidade ele prioriza na frente de outras, né.
	que são mais críticas, né?
	algumas fontes de dados aqui. Ele usa o próprio código da aplicação para encontrar análise de segurança, testes, ausência de testes, refactoring e dependências também. E aí eu coleto algumas outras informações aqui, tá? Esses dois aqui não existem ainda, tá? Eu tô pra fazer.
	Esqueci de marcar aqui que está em futuro. Mas o DP da bot, por exemplo, o T-Workflow, ele analisa o DP da bot da aplicação, pega as análises críticas, cria uma issue automaticamente, com os detalhes, e o outro agente de refinamento vem e entende como executar o DP da bot corretamente.
	O que acaba resolvendo uma parte do problema que hoje depende da boateada de um monte de pé e no final do dia ninguém mergea nada porque, primeiro, que não tem template, que não tem marcação, não roda o teste direito. Ele não sabe se autorresolver, ele simplesmente faz um DIF lá, faz uma mudança no comitê lá e torce para que dá certo. No final do dia, todo mundo pega todos os DPs da BOT e arquiva.
	não serviu pra nada. Aqui eu estou tentando pegar os alertas da EPDABOT, jogar pra isso e fazer com que eles entrem em um pipeline de refinamento e de processo de desenvolvimento também. Pretendo fazer uma integração aí também com o semigreco, para pegar as informações, tá? Talvez eu desligue até o tp-nabol, tp-nabol foi o mais fácil de fazer isso.
	E eu pretendo colocar o Datadog para consumir aquele repositório também, tá? Então, vou colocar o MCP ali, para que a gente consiga consumir logs de alguma aplicação, entender erros, né? Log de erro, e esses erros aí viram a evidência que entra para o agente e ele começa a investigar como resolver aqueles erros dentro do log automaticamente, tá?
	Eu acho que entra um ponto que vocês comentaram, que o Rafa tinha comentado com o Bixo, sobre uma fenômena de tranquilidade, né? É, é isso que eu ia falar. Pegar isso antes né e pegar isso na verdade dentro do Datadog e corrigir na app direto em vez de mascarar.
	Seria um ponto legal de implementar também.
	Isso aqui já é pego pelo próprio processo aqui de segurança, né? Hum, legal. Esse skill aqui, eles analisam o login, tá? Em busca de vulnerabilidade. E a vulnerabilidade também é classificada, por exemplo, vazamento de dados PII no login. Eu tenho uma descrição lá.
	Qualquer vazamento da PII no log deve ser tratado como falha de segurança. Aí ele abre o PR removendo aquele dado PII do log, né? Também tá. Tem vários PRs disso, assim, de impersonal. removendo datos que não precisariam estar. Precisou de alguma calibração aqui, do tipo, ele entendeu que o ID de person era um dado PII, mas na verdade não era, e ele falou, beleza, posso publicar. Mas, no geral, ele funcionou bem, tá?
	Legal. Acho que é melhor do que ficar correndo atrás do próprio rabo, assim, porque o pessoal, tipo... A gente mascara um jeito ali de CPF, um padrão, e daí o pessoal vai lá e descobre outro padrão e logo é de outro jeito, sabe? Acho que era isso que a gente tava tentando...
	resolver de primeira assim mas acho que pegar assim já pegar na própria aplicação acho que ficaria bem legal
	Porque eu teria que colocar esse orfão em quase 300 aplicações aqui, né? Pra resolver 100% ali, né? E... O que às vezes é um pouco inviável, né? Então ainda vai ter que ter o mascaramento em maiores casos ainda. mas a gente já poderia reduzir a origem dos problemas. Principalmente pelas apps da STD.
	Acho que é o principal problema, assim, BSP, acho que tem bastante coisa ali. Seria legal de testar nessas apps.
	Eu me lembro de falar. Vai. E... Ah, e aí eu...
	Então, erros em endpoints, com uma certa frequência, eu posso pegar isso e converter isso em uma isca. e investigar uma resolução nisso também, tá? Mas isso aqui ainda não tem, tá? Eu ainda preciso de um MCP aqui pra... pra conectar no BitHub, uma chave lá pra...
	para liberar no agente. Ele conseguiu fazer isso, até a sangue greve também.
	E aí, só dando continuidade aqui, beleza? Um pouco mais de medo.
	Ah, um detalhe só, os commits vão todos com essas desmarcações aqui, eles não vão com o co-autor, como acontece, mas eu coloquei todas essas informações aqui pra saber qual foi o modelo usado. naquele comitê, que é o OPENS, se a gente quiser rastrear isso no futuro de alguma forma.
	Ah, acho que é isso, gente. Deixa eu abrir o projeto pra ele.
	Atualmente você está rodando em quantos reps? Tá em dois, um em 4 e um em 5.
	Eu tenho esse projeto aqui, o catálogo do review.
	O agente, ele é configurado aqui, tá? Basicamente, eu tenho esses overflow, tá? Só que esses overflow aqui, eles são só chamadas, tá? Então, não tem regra nenhuma aqui. Os ork-flor, basicamente, eles não tem regra nenhuma de negócio, tá? Então, tudo que eu faço ali, igual pinco nos ork-flor, cai.
	E aí as configurações vêm desse arquivo aqui, tá? Enchente, não, esse aqui, tá?
	Aqui eu determino qual é a linguagem, qual é o prompt extra que eu vou colocar referente àquela aplicação. Ele lê o Cloud e o AMD também, mas se eu quiser, isso aqui é opcional, se eu quiser colocar algumas instruções adicionais de como é que ele deve descobrir e agir, dá
	O IP Limit, o Data Initial Limit, o número de backlog, o número de interações, qual que é o número de interações da LME para ela não entrar em UPI, o que ela aceita para esse tipo de repositório, qual que é o budget máximo por tarefa. Então aqui eu coloquei 20 dólares para ele não te morar e ficar ali consumindo 200 dólares numa tarefa inútil.
	O tipo de tarefa que eu quero priorizar, que ele vai executar, que eu estou pegando todas, mas algumas delas ele pode... eu posso fazer discovery, eu posso refinar, mas a execução delas eu gostaria de priorizar, por exemplo. Então eu vou lá e eu priorizo ela na isha do GitHub, né? Auto-merge pra habilitar, então a gente já vai habilitar o auto-merge, então se o passador do check alguém aprovar, ele mergeu sozinho, né?
	A estratégia de review aqui tá, eu tenho estática e usando LLM, tá? a estática rota testes e outros processos, a LDM rota um próprio, um outro agente que analisa o código que foi editado, bate com a ISHO e verifica se todos os critérios de aceite foram atendidos.
	Bem-vindo ao teu vídeo, Adele Portet.
	path proibido, aqui eu coloco o path proibido porque eu não quero que o agente mexa, por exemplo, no workflow, eu não quero que ele mexa no code out, ou se tiver algum arquivo de configuração de environment, coisa assim, às vezes eu não quero que ele mexa, então eu coloco aqui o que eu não quero que ele trabalhe, tá?
	que é o que ele vai descobrir aqui, escanear, aqui eu estou escaneando isso aqui, mas se a prioridade de vocês é só segurança, vocês poderiam botar só segurança, ignorar o teste e refleta. Ele vai rodar uma verificação de teste antes de abrir o pack. E o máximo de tentativas, antes de delegar para um humano resolver. E aqui ele vai habilitar a réplica que é o gcode review. O que significa isso? Se o Compalite estiver habilitado para fazer review automático do PR, o Compalite vai abrir um monte de comentário com sugestão de correção e tudo mais.
	E se tiver habilitado isso ou tem um outro bot, um outro Workflow, que ele reage aos comentários do GitHub Propagator, tá? e ele vai verificar se é pertinente ou não, ele vai pegar as opções e aplicar no repositório e responder, existe também. É isso. Tem mais um monte de configuração, tá? Tá no repositório principal lá, né? Uhum. Essa parte de tasks que são...
	permitidas aí, é uma tag que você coloca na ish ou como funciona? ou ele que decidiu o que que é?
	Tem um tag na ish? Uhum
	Então, tem vários EIS que estão classificados.
	Legal.
	E...
	Aí ele abre o pé, tudo correto que já tá.
	Fugir é a linha que está sendo substituído pelo Github, pelo MyInch, a Julia tá aí, caiu. Eu tô. Não, a internet tá ruim, só desliguei a câmera por causa disso.
	aceitar isso, em vez do gira link, para usuário do tipo bot, porque ele não vai ter gira do link, e aí eu precisava classificar, nesse caso aqui não, mas eu precisava classificar com tarefa planejada. na planejada precisava de uma proporção de liderança, e aí era muita complexidade.
	Esse é o repositório do projeto, tá? O que dizia a Unity. O repositório tá com... Eu vou renomear ele que tá errado até apontar, mas...
	Aí que tem todas as descrições e aqui é que eu tenho todo o código do projeto, tá? Tem todos os script bytes que ele executa aqui, né? as funções de operandos, ele tem os testes também rodando.
	Tem um milhão de testes aqui sobre os processos que ele roda internamente mesmo, tá?
	Isso é meio que global para todos os repositórios, as configurações ali tem um monte de disponível, tá? Pega a mão.
	Tem um monte de configuração aqui, dá pra escolher o modelo da LLM, inclusive, se vocês não querem usar, por exemplo, o Cloud quer usar um outro, testar diferente, você pode testar um modelo diferente aqui.
	Outras coisas interessantes aqui, se você for rodar aqui dentro do projeto Go, se você tiver alguém para o Go, às vezes vai precisar rodar testes da aplicação, coisas assim, precisa de autonomia. O que eu recomendo é criar uma imagem docker, onde a base aqui é o operandes, e aí eu instalo as dependências do Go aqui, se vocês precisarem.
	Se o agente precisar executar, tá? Então, aí ele consulta alguma unha pra rodar testes, né? Rodar algumas outras coisas. Eu tenho imagem daqui do Kotlin, do TypeScript, pra ele conseguir rodar os testes corretamente das aplicações, tá? Uhum. Aqui está todos os Prompts, Prompts de Scanner, o que ele vai fazer em cada cenário. Esses aqui são Prompts básicos, vocês conseguem substituir esse Prompt no repositório de vocês.
	Então, assim, se vocês têm lá o prompt de vocês que analisar dados PII, tá? E aí, é... Ele está analisando alguma coisa no agente e está deixando passar algumas coisas, ou está tendo muito falso-positivo. Vocês conseguem criar um prompt de análise do log, customizado exclusivamente para o cenário de vocês, sem afetar a aplicação aqui, vocês colocam no próprio repositório mesmo de vocês.
	Não é? Foi? Não vou. É só pra ver.
	caralho legal não muito legal que Primeiramente, parabéns. Acho que isso não é fácil, né? Não deve ter sido fácil criar. Acho que... Volta pro lado pra trabalhar.
	Pô, mas daí você tem que ficar de babalho também. Sim, com certeza. É. Acho que pro meu caso seria... Muito, muito bom. Principalmente depois que colocar o Deltadog ali também. Acho que daria pra gente colocar o projeto... Acho que não precisaria nem ser nos próprios repositórios do pessoal mas se a gente conseguisse colocar no núcleon e daí ele conseguisse pegar no Datadog os casos de...
	de CPF logando e ele mesmo abrir isso ali para depois aplicar um rejeito talvez seria legal.
	Não sei se para agir algum caso assim que seria. Eu não tenho nenhum em mente agora porque o que o Rafa tinha sugerido. de ver... a gente decidiu seguir com o Linter, então eu tô estudando para montar esse Linter mas é interessante saber que tem, porque daí se surgir um caso que aplica, já pega e faz, então...
	É bem bom.
	Como não é medido automático, ele consegue avaliar como é que está o desempenho e ir calibrando o que ele... o que ele encontra, tá? E outra coisa que eu tinha falado com o Rafa um tempo atrás era criar um tipo de... de scan ali que varre o código buscando o comentário de tudo, tem vários projetos assim sabe, eu preciso refatorar esse item aqui, preciso transportar esse negócio aqui atual, preciso rever esse log, eu coloco várias coisas assim.
	ou do código, então dá pra ter um scan que varre esses pontos aqui e isso vire tarefa também pra ele revisar, sabe? Assim, dá pra... tem várias ideias aqui, tá? Dá pra explorar bastante também. Uhum, legal. A gente poderia ver de colocar no núcleo, seria interessante. Eu vou liberar daqui a pouco.
	dos offloads de forma mais fácil. No próprio repositório, eu vou ter uma lista de repositórios que eu quero que o agente trabalhe. E aí eu vou rodar um workflow do GitHub automaticamente, e ele vai fazer um commit no repositório automaticamente, né? Legal. Compilando os arquivos da gente lá, para todos os lugares.
	Porque senão todo mundo tem que fazer esse ponto aí, e às vezes eu preciso mudar a nomenclatura de alguma coisa e aí eu tenho cinco locais diferentes fazendo cinco repositórios. E agora eu preciso de alguma forma de sincronizar isso aí. Ou seja, a configuração eu mantei separada, porque não faz parte, mas os callers ali eu consegui sobrescrever de forma dinâmica.
	Então, eu mando depois pra vocês aqui, aí vocês podem botar o nome do repositório lá, ele vai fazer um commit direto na master, tá? Então, não se assustem. Tá. Não, boa. Daí eu fico acompanhando também se precisar de alguma ajuda pra... implementar o DataDog também acho que depois disso a gente pode conversar mais sobre como vai funcionar se a gente pode colocar
	no CEPS lá da STD.
	você vê que eu saí de férias, mas é uma semana só, e na semana seguinte eu devo voltar, e aí eu quero ver essa parte do deitatômico.
	Eu chamo vocês aí porque eu vou precisar de uma API aqui pra... Não sei se a gente tem alguma API aqui a nível de GitHub, já da org, já, né? que foi utilizada pra poder o MCP habilitar, né? Sim. Não. Fechou. Tá bom. Mas aí eu te olho depois que eu vou voltar.
	Belezinha. Fechou. Muito obrigada, Aurélia. Obrigada mesmo. Valeu.
	É o escopo do Peros assistidos.
</content>
</page>
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/400ed3be185b8183a013e02eeb19748a as of 2026-10-21T16:51:32.906Z:
<page url="https://app.notion.com/p/400ed3be185b8183a013e02eeb19748a">
<ancestor-path></ancestor-path>
<properties>
{"title":"Refinar fluxo de Preview"}
</properties>
<content>
<p>
### Tarefas

- [ ] Remover os pontos cláudios do GEP [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80e292eef06a2927d042]
- [ ] Criar e rodar script no ambiente apropriado [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80acb812e0cbab23f6a8]
- [ ] Mapear todos os cenários relacionados ao ambiente de Preview [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8010b2d8ca37b7138803]
- [ ] Criar comando automatizado para takeover de Stage que notifique quando estiver pronto para teste [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80a28a83ccabc9b816ef]

### Bloqueios

- <b>Limitações do ambiente Preview</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80428cc0f3b06137100e][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b804f9617c65e21ed8317]
  - Preview funciona de forma isolada e parcial
  - Não é possível testar alterações de Kafka, SQS, CronJobs em Preview
  - Algumas aplicações só sobem pod de web, não sobem workers
- <b>Migrations são problemáticas</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8010b2d8ca37b7138803]
  - Migrations com breaking changes (ex: colunas not null) não têm rollback fácil
  - Única forma de reverter é criar nova migration para remover a coluna
- <b>Testes de aplicações com dependências</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8006a634d9a8d9a8ace6][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80faa8b7c7d347623afd]
  - Necessário obter IDs de outras plataformas para testar endpoints
  - PRs que dependem de múltiplos PRs em serviços diferentes não podem ser coordenados em Preview
  - Ambientes Preview não se comunicam entre si
- <b>Aplicações frontend são difíceis de testar</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8073b985d53055aeb111][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8054bbacf077ac8be7bb]
  - Customer Journey Web e Widgets precisam de instruções manuais para cada componente
  - Hardware não consegue navegar automaticamente pelo fluxo (leadform, OTP, biometria, documentos)
- <b>Ausência de ambiente sandbox completo</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8002b68ce5c21551939b][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80efa0b1ef8850f1577c]
  - Não existe ambiente 100% autônomo para testes
  - Aplicações têm dependências entre si (Kafka, chamadas para outros serviços)
- <b>Limitações de infraestrutura</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80aa860eecff64e83108]
  - Subir banco de dados completo leva 1h30
  - Fluxo completo com Redis, banco de dados, SQS e S3 pode levar até 4 horas

### Progresso

- <b>Definição do papel do Preview</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80bc9d60e0afba5e89c1][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b800cb073ce688f0cdbfc]
  - Preview está mais relacionado a smoke-test do que validação completa
  - Objetivo é garantir que a aplicação não quebrou, não validar funcionalidade completa
  - Desenvolvedores não podem confiar 100% no Preview devido às limitações
- <b>Teste de preview focado em consumidores</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b808cb554c532084d8f68][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80e78924ebba74adb48c]
  - O mais importante é garantir que contratos de saída não quebraram
  - Alterações podem passar nos testes mas quebrar em produção (ex: autenticação, camadas Kong/API)
- <b>Estratégia de abordagem incremental</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80638f14e7b281efa3d9][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8077845de9b58f917c65]
  - Não atacar Preview como um todo, mas escolher pedaços específicos
  - Possíveis focos: teste de API, uso de widgets
  - Cada contexto tem soluções diferentes
- <b>Alternativas para testes mais robustos</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80918fa7f1c455ab73f9][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b804591e4d5165f6c8c8b][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80c1992fcfb0577810c4]
  - Rodar aplicação localmente com Docker Compose é mais eficaz para testes ponta a ponta
  - Evoluir camada de testes de caixa preta (exemplo: aplicação Persons)
  - 90% dos problemas podem ser detectados com testes adequados [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b806e8173e4f5cc809f3a]
- <b>Melhorias no processo de teste integrado</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b804e9098d7e1495cf7f9][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80e49cfef8b61d718ebf][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b807ba463cf3cd3ae19dc]
  - Fortalecer camada de testes de integração em ambiente distante
  - Testar jornada completa (bid, processo, contrato, aprovação)
  - Testes de ecossistema dão mais confiança que testes de aplicação isolada
- <b>Projeto Smoke Test</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80e79277dd9594cab4a6][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80e2872ecca090d9f918][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80848d76f07f651d7c82]
  - Testa bateria de múltiplos serviços simultaneamente no ambiente Stage
  - Usa arquivos escritos com chamadas e contratos (teste de contrato)
  - Determinístico, não necessita Datadog - só consulta Datadog pontualmente quando identifica erro
- <b>Automação com agente</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b80a28a83ccabc9b816ef][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8076a89fff17fa89cf32]
  - Agente pode automatizar processo de takeover de Stage
  - Pode investigar causas de falha automaticamente
  - Economiza tempo do desenvolvedor
- <b>Plano futuro para restrição de Stage</b> [^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b804e89e9f36d136ee00e][^https://app.notion.com/p/400ed3be185b81f48c85c79082c736c7#400ed3be185b8056a659d279da25c4c8]
  - Stage deve se tornar cópia estável de produção
  - Acesso a takeover será restrito, requerendo aprovação de liderança
  - Desenvolvedores serão forçados a usar Preview quando problema for resolvido
  - Ainda não há data definida para implementação
</p>

<p>
<p />

<p />
</p>

<p>
<p />

E aí, Mata? Bem-vindo ao time mais insano que acreditas.

E aí?

Bom, eu vou remover os pontos cláudios lá do GEP, tá?

Não, beleza, eu vou fazer o script e vou rodar no chapéu.

O negócio tá, no geral, num problema. Um monte de coisas replicadas, repousadas de frente.

Eu acho que tem uma mudança no nome ali, mas a marca é a mesma.

É isso aí, né?

Aí você vai ver quem é o dono, aí você vai ver quem é o dono é o chinês.

Porque tem um lugar aqui do lado, que se chama Amazônia, né, aqui perto. Cara, o cara faz uma tapioca, faz pastel, faz açaí, sensacional, vem pão de queijo, uma coisa. O proprietário, chinês, aleatório, assim, o cara nem fala espanhol direito.

Não, não tem.

Tipo, a gente tem Stage, a gente tem Preview, ou seja, Stage é o que funciona integrado e Preview é o que funciona isolado, mas o isolado é parcial, né? Porque, a gente tá falando aqui, banco de dados, outras coisas aqui, eles têm... Eles não usam uma descompartilhada de Stage, né? Não só isso, né? Mas eu tenho coisas que eu não consigo testar em Stage. Mesmo no Average Preview, tá? Eu estou fazendo a alteração de Kafka. Cara, vou testar no Average Preview? Não, não vou testar. Não vai funcionar.

Por quê? Há várias aplicações, eu só configuro pod de web para... para o preview, não sobe nem o work. Isso não é uma regra também. Então isso é importante ficar no radar. Por exemplo, se tiver uma alteração de SQS, um Kafka da vida, um Cronjob, a probabilidade disso rolar numa base preview é baixa.

Outras limitações aqui, é migration, cara, migration é um problema drástico, porque assim, essa migration causa uma break change num banco de dados do tipo, ó, criou uma coluna not null, né? Esta coluna não tem reverte, não tem rollback, a única forma de fazer rollback é abrir o PR para fazer uma migration para remover a coluna. Então é importante ter essas limitações aqui no radar na hora que a gente está fazendo a ficha. Nós temos que mapear todos os cenários em volta do que significa preview.

Aí eu tenho um cenário que eu preciso fazer testes, ou seja, se eu não mexer só na API de aplicação, ok, eu consigo fazer um teste de JBG preview ali para bater no endpoint e simular se está rolando alguma coisa ou não, tá? Só que várias aplicações também têm dependências, ou seja, significa que, para evolucionar o Edge Point, talvez eu tenha que pegar um ID de outra plataforma, por exemplo, né?

Eu tenho que pegar, às vezes, um added document lá, por exemplo, eu tenho que fazer um payload em document para fazer a chamada da API do serviço xpto, ou seja, aumenta a complexidade. Como é que vocês vão analisar esses pontos aqui, tá? Tem outro cenário, como por exemplo, PRs que dependem de três PRs diferentes em serviços diferentes, ou seja, como que coordena o event preview, o event preview não se comunica,

a ponte e a porteira, tipo o Batch Preview, ele vai rodar na máquina da pessoa, ou no caso no Batch Preview em si, só que as rotas internas que a aplicação bate para as dependências dela, é tudo a Batching Stage. Ou seja, se eu tiver dois PR que alteram duas aplicações, e eu preciso testar, por exemplo, um Side Effect,

Eu não consigo testar, hoje, no modelo que a gente existe, tá? Aplicações é front-end, tá? Tem mais limitações aí dentro do processo, né? Se eu tô falando de Customer Journey Web, Customer Journey Widgets ali, que é os que a gente mais tá usando agora, ultimamente ali, né?

Os widgets são difíceis de ser testados, né? em Ability Preview. Ele sobe o Ability Preview? Sobe, sobe tranquilamente. O hardware sozinho consegue fazer isso? Não. O hardware não consegue fazer isso sozinho. Provavelmente, o Dev vai ter que deixar algum tipo de instrução para cada componente de preview, para cada componente de widget, de como é que eu deveria testar aquela aplicação, sabe?

Assim como, por exemplo, o Customer.Web. Como que eu testo o Customer.Web? Se eu tiver uma etapa lá que eu estou editando, por exemplo, um PR, uma etapa de documento... document, como que o hardware vai saber, como que ele chega até a etapa de document, do tipo, como é que ele navega, por exemplo, do leadform desde o começo do OTP, escolhe a proposta, escolhe a biometria, até ele chegar no document. Estou trazendo só os cenários aqui, o quão complexo é essa questão de learning preview, que é importante mapear todos esses cenários para a gente ver qual seria a melhor estratégia para a gente atacar.

Tudo tem solução, sabe? Mas é importante olhar o panorama disso aqui e escolher dentro desses pedacinhos, olha, qual desses pedacinhos pequenininhos agora do preview eu vou atacar nesse momento, e não atacar o preview como um todo. Olha, eu vou atacar o preview relacionado a teste de API.

Eu vou atacar o preview relacionado a usar widgets. E isso vai definir um pouco o escopo aqui de como trabalhar, porque cada coisa vai ter solução diferente. Então, eu só queria trazer um panorama aqui, são coisas difíceis de explicar na trédia, são muitas variantes, e não está claro para todo mundo no dia a dia, porque cada um, às vezes, trabalha com o seu contexto, e o seu contexto funciona, mas quando a gente olha para um contexto crita como um todo, a possibilidade aqui aumenta drasticamente.

Assim, eu não acho, tá? Hoje há uma limitação, inclusive, do próprio time dev, tá? O time de desenvolvedores não consegue usar o ambiente de preview, tá? Mesmo que a gente resolva todos os problemas lá que a gente tem de autenticação, tá? O ambiente de preview, ele não funciona completamente para a gente conseguir validar uma funcionalidade.

Como, por exemplo, o troço. Kafka não consegue testar, CronJob tem algumas coisas aqui, porque ele tem concorrência com estrutura de stages. Então assim, quando que o Dev acaba tendo que usar o Ability Preview, ou vai ter que começar a usar o Ability Preview, é muito mais testar se a aplicação ainda está respondendo, basicamente.

Fiz uma alteração, um XPTO lá, cara, às vezes em uma configuração do OpenAI. Cara, mudou do OpenAion, né? Mudou dos controllers ali do Sping, né? Cara, colocou o formato de responsa, cara. A aplicação sobe, todos os testes passam, mas assim, quando ele vai ver o contrato de saída quebrou e vai quebrar os consumidores.

Então, assim, o teste de preview está muito mais relacionado à quebra dos consumidores, ou seja, garantir que a aplicação está funcionando, porque às vezes ela vai passar o teste corretamente, só que quando eu colocar ela no ambiente de produção ela vai quebrar, porque o mais importante é o teste do consumidor.

Por exemplo, eu consigo subir um pé, passar todos os testes e não pedir autenticação. ou eu vou passar a pedir a autenticação e nada vai quebrar, mas quando eu colocar no bench de produção, cara, lá que vai quebrar. Por quê? Porque lá passa pela camada do cong, passa pela camada do API, ou seja, não é um teste rodando internamente de aplicação.

Então isso acaba funcionando. Então assim, o Bench Repreview, na minha visão, pelo menos com as limitações que a gente tem atualmente, Ele está muito mais relacionado com um smoke-test, como o próprio Mateus trouxe ali nos desenhos dele, do que uma validação completa que a flicha está funcionando. Assim, eu só garantir que a prensa não quebrou.

De certa forma, sabe? Então, é importante ter essas limitações, porque até na hora e depois que a gente comunicar que fizemos uma feature nova ou tudo mais, cara, o Dev pode confiar completamente? Não. Cara, não dá pra confiar completamente, tá? Até porque tem regras que são complexas até de, do próprio hardware, testar, né?

Uma chamada de ID pode.

Delegou pra mim, valeu.

A gente não tem realmente um ambiente de sandbox, nem mesmo um ambiente de stage daria para considerar como um ambiente de sandbox. Hoje a gente basicamente não tem capacidade de subir uma aplicação e dizer que ela é 100% autônoma para você conseguir fazer os testes.

Hoje em nenhuma aplicação acredita isso. Muito também pela natureza, porque muitas aplicações, ou seja, existe um nível de dependência entre elas. Então dizer que uma aplicação é totalmente dependente é quase que mentira, não acredita? Porque eu tenho TopCafkas, eu tenho o serviço Fado Chamadas e P&A para outros serviços.

E quando eu subo ele... o ambiente, ele não funciona 100% por causa dessas limitações aí, o outro é, tipo, a gente não consegue, supondo que a gente resolvesse essa limitação aí, né? a gente não sobe banco de dados e outras configurações e SQS e tudo para aquele ambiente, ou seja, aquele ambiente é sempre completo.

O ambiente de preview é o mais próximo que a gente tem. Só que ele tem alimentação do banco de dados, porque, cara, subir um banco de dados leva uma hora e meia, sabe? Uma nova extensão. Mesmo que a gente criasse um processo de reciclagem, o processo leva uma hora e meia, né? Aí, quando eu tô falando de Redis, né, que é a aplicação para inserir de Redis, banco de dados, mais um SQS, mais um S3, cara, vai botar aí quatro horas aí para terminar de rodar o fluxo inteiro, né?

E isso pra um que é perto. E aí, cara, nem sei como funcionaria isso no dia-a-dia, fica complexo. Isso é mais difícil, só que... e aí ao mesmo tempo que você falou do aumento de leitura, né, só que, se você sai de perto e está testando só o aumento de leitura, não serve nada, né? Mas o TTV é escrita também, né? Eu sei, eu tenho que conseguir deixar 100% de tudo, né?

Hoje é mais fácil para você testar todo esse fluxo de ponta a ponta da aplicação, é a própria aplicação, é rodar o local na máquina do teto. A gente sobe o docker, o docker compose, geralmente sobe todas as dependências, tipo stack da AWS, Kafka e... e normalmente a própria aplicação ela já tem os testes e aí basicamente eu estou fazendo um teste integrado, eu faço um teste integrado da aplicação, só que a gente tem um problema que a gente de compreensão de teste integrado a gente acredita, tem um monte de locais que a gente tá...

fazendo chamada postgre, por exemplo, no container do teste da aplicação e acho que isso aí é teste integrado, ou seja, eu só adicionei uma camada extra de complexidade no teste. O teste integrado, que as aplicações que fazem bem feito, é chamado de IPI, teste de caixa preta. Ou seja, eu faço o chamado de IPI e testo o resultado.

Uma aplicação que tem feito e faz isso muito bem é a aplicação de Persons, sabe? Onde que eu... que deveria também... se a gente for querer ter uma vez de preview, de tradebox, seria talvez evoluir essa camada de testes, né? Teste caixa preta, né? Do...

coisa. E aí sim, esse, o Carhargues tem autonomia pra fazer. E esse hardware tem autonomia para rodar na máquina do usuário e fazer todos os processos necessários. Vale 100%? Não, porque entra naquele ponto que eu comentei lá antes. Eu posso ainda fazer uma mudança na configuração do PR e ela só descobrir isso em produção.

Mas eu diria que a chance disso aparecer é baixa, eu diria que 90% encaixaria nesse processo.

Mas o outline não necessariamente significa que eu tenho que testar no núcleo, tá? Por exemplo, em questão do deploy, o zelador tem uma limitação em alguns repositórios que ele não consegue concluir os testes. Não consegue ver o colisão mídia, porque o próprio repositório, a própria aplicação do repositório não está preparada para conseguir testar, certo?

Só que uma vez que a gente resolve isso, ou seja, se o próprio zelador consegue executar o teste de ponta a ponta na aplicação, seja ele imunitário, seja ele integrado, significa que aquele processo inteiro, aquela aplicação, conseguiu andar online de forma automatizada fora da máquina do Dev.

Então, assim, só para fazer um paralelo aqui, do quão longe a gente estaria, por exemplo, de deixar de executar alguma coisa local. ver se eu executar no servidor. Ou seja, se o zelador consegue executar de ponto a ponto os testes, independente do ambiente que ele previa ou do ambiente que ele esteja, significa que todo aquele processo de desenvolvimento eu consigo delegar para uma máquina em cloud.

é no cloud no vim, né, no cloud vim, e aí tá, isso eu já conseguiria resolver uma boa parte do problema, tá, e na maioria do problema isso tá na aplicação, é uma deficiência da aplicação, a aplicação tá mal configurada para rodar, e não necessariamente o Zambid, tá? E aí eu acho que depois a gente tem outro cenário que é fazer um teste mais integrado. Aí esse teste mais integrado, né?

até ter arquivado agora, que eu arquivei faz um tempo, eu tinha... quando eu estou trabalhando em alguns projetos mais complexos, eu acabo desarquivando esse projeto novamente e atualizando ele que é o Projeto de Molto Teste, porque às vezes eu preciso fazer... Cara, eu tô enviando um PR atrás do outro, de vários serviços, certo? E às vezes eu mando um monte de PR, que assim, que eu não passo por revisão humana, muitas vezes eu dou o bypass nos serviços, porque eu tô trabalhando fora do outro horário da credibilidade aqui, né?

E eu preciso aumentar o meu nível de confiança pra garantir que nada quebrou. Certo? Porque eu não tenho review. E aí eu tenho um processo aqui que é esse Smoke Test. Cara, ele faz o teste de uma bateria e um monte de serviços ao mesmo tempo. Pô, eu estou testando uma única aplicação.

Mas eu rodo os mock-tests, por exemplo, de 5 ou 6 aplicações aqui que uma se relaciona com a outra no ambiente do stage e garanto que elas estão se comunicando, né? Então, eu vejo que um segundo nível, talvez, antes de a gente chegar no Ambiente Preview, seja a gente conseguir ter uma camada de teste de integração a nível de ambiente distante mais forte.

Que aí sim, eu subo um PR por meio de um stage, disparo algum outro processo que está fora da aplicação, e ele basicamente vai testar a jornada inteira. Ou seja, ele vai fazer um bid, vai fazer o processo, vai querer o contrato, vai fazer o negócio, vai aprovar, vai parar lá em service.

Ou seja, como é que eu testo o fluxo inteiro de ponta a ponta, né? E aí, isso sim poderia ser delegado pelo agente, né? Em vez de se preocupar com a aplicação, ele vai testar o ecossistema. Aí dá pra delimitar. O que eu quero testar? Eu quero testar a originação, eu quero testar a pós-originação, depende do contexto de onde a aplicação está inserida. Esse tipo de coisa, em termos de abertura de preview, dá muito mais confiança do que testar uma aplicação isolada.

Falei um monte aqui, mas... Tchau, tchau, tchau, tchau, tchau, tchau.

Eu tenho dúvida se a gente precisa de Datadog pra isso, porque assim, a gente consegue ser bem determinístico com isso, eu consigo, cara, o smoke test aqui nada mais é que arquivo já escrito fazendo teste. Ele tá fazendo uma chamada post e tem o resultado, tem o contrato. É quase um teste de contrato. Então, se eu consigo saber exatamente onde quebrou o problema...

E aí sim, a partir do momento que eu sei onde quebrou, aí eu posso coletar o erro de que a aplicação devolveu no Datadog. Mas, ou seja, eu vou no Datadog de forma pontual, dado o resultado do teste integrado.

É, eu seguiria com o Stage também, o Stage já vai trazer uma boa, é um comando que vai trazer uma boa produtividade para o Dev, olha só como funciona o Stage, ele tem que fazer takeover de Stage, tá? Só que se a branch dele estiver desatualizada, ele vai ter que atualizar a branch, aí ele vai atualizar a branch e vai fazer outra coisa, aí depois ele volta lá e verifica, ah, beleza, terminou de rodar o build, agora eu posso fazer takeover, porque não é instantâneo.

Aí tem que fazer o takeover, ele tem que ficar esperando... o processo, até que a hora em que o beat de stage está disponível, está pronto. Então eu tenho que ficar monitorando, ou às vezes quebra. dependendo do que ele fez na aplicação, pode quebrar, tá? Então, o próprio agente faz. Então, se eu tenho um comando já que faz esse processo automatizado, isso é óbvio, é... faz o takeover de stage e me avise quando estiver pronto para eu testar.

Isso aí já resolve o problema. E não só isso. O próprio agente sabe que se quebrar o processo de QT-COVID, ele já sabe que ele tem que investigar a causa da falha do problema. E aqui, eu não estou nem falando de a gente usar o processo para o agente, o Harney, para testar o ambiente de stage. Eu estou só garantindo que a aplicação foi até o final no ambiente de stage. E isso aí já toma um bom tempo o desenvolvedor.

É, isso aí pra mim é quicuinha, não é uma tarefa tão grande também. É tipo, eu vou botar um comando extra lá que vai ajudar o dev no dia a dia. Pode ser que daqui a 4 meses, inútil, talvez a gente precise remover ele porque ficou obsoleto, mas só o tempo que tá lá já resolve pra gente, né.

É... mas assim, o metade de stage, né, ele... ele... tende, a gente tende a restringir o acesso ao takeover no futuro. Isso tá na IDE lá. A gente não quer que as pessoas, a stage deveria ser uma cópia do ambiente de produção, tá? de forma estável, ou seja, exatamente como é no Código. E é por isso que vai ter o aprovo de liderança. Quanto a uma necessidade muito específica, a gente precisa fazer um teste integrado.

Só que a gente não aplicou essa regra ainda, por causa que a gente não resolveu o problema do AbastePreview ainda. Mas quando a gente resolver, ou seja, o AbasteDirectState vai estar reescrito e os DEVs vão ser obrigatoriamente forçados a usar preview.

Mas sim, isso por enquanto não tem data ainda, então daria para ser custejo tranquilamente.
</p>
</content>
</page>
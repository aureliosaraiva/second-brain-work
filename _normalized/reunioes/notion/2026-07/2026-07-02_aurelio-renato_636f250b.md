---
title: Aurelio / Renato
date: 2026-07-02
datetime_madrid: "2026-07-02 13:28"
datetime_brt: "2026-07-02 08:28"
source: notion-meeting-notes
notion_page_id: 391ed3be185b81abb64bd3fd636f250b
notion_url: "https://app.notion.com/p/391ed3be185b81abb64bd3fd636f250b"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4606
raw: _raw/reunioes/2026-07-02_aurelio-renato/notion-636f250b.md
raw_id: reu-2026-07-02-aurelio-renato
---

# Aurelio / Renato

## Resumo

### Tarefas
- [ ] Usar Cursor para criar diagramas de sequência e fluxos técnicos dos repositórios, vinculando a pasta Architecture Visualization
- [ ] Atualizar ADR de microservices com informações sobre autorização por endpoint e uso do Toolkit
- [ ] Marcar conversa com Edu (quando voltar de férias) e Marcelo para alinhar estratégia entre ENR e Forchilom
- [ ] Definir padrão de CI/CD workflow (criado por Edu) para todas as aplicações
- [ ] Resolver autenticação em ambiente de preview para permitir testes isolados
### Progresso
**Documentação de Arquitetura**
- Existe documento C4 da nova arquitetura com componentes macro
- Próximo passo é descer nível técnico com diagramas de sequência de todos os fluxos
- Sugestão de usar Cursor (não Claude) para gerar PlantUML, C4, HTML automaticamente a partir do repositório Architecture Visualization
**ADRs em Andamento**
- ADR de microservices complementada: nem todas funcionalidades serão usadas por todas BUs (ex: merge de person é exclusivo para BSP)
- Controle de acesso será feito por autorização no serviço, não por disponibilidade no Toolkit
- Modelo de autorização por endpoint está sendo desenhado - usuários tomarão "deny" e abrirão ticket para solicitar permissão
- ADR de Platform ID criada: replicação de dados só é válida para otimização de performance (ex: Fand)
**Eventos Kafka**
- Problema identificado: eventos Kafka anêmicos (só com ID) forçam chamadas constantes aos endpoints
- Eventos devem trafegar payload completo para evitar acoplamento com banco de dados pelo ambiente analítico
- Exemplo: Person envia payload completo no evento "person update" para permitir construção de tabelas analíticas
**Estruturação e Reestruturação (ENR)**
- Fluxo definido: vai rodar política, chamar Asset para popular dívidas, e replicar de Asset para Loan Application
- LAP terá dados consolidados com valores macro para referência
- Possível otimização futura: Asset popular Loan Application automaticamente
**Contratos e Home**
- Assinatura: contas ClickSign diferentes por produto, mas mesmo provedor e serviço SGM
- BSP Connect usa DocSign - necessário considerar múltiplos provedores no futuro
- Desembolso Home: via CHP (outro fornecedor), não via Banquinho
- Gravame Home: processo manual de cartório, diferente do fluxo atual
- Não há uso de SCD para pagamentos - integração direta com Itaú via API
**CI/CD e Ambientes**
- Workflow de CI criado por Edu será padrão obrigatório para todas as aplicações
- Padronização de pipeline: testes antes de Stage, deploy Stage seguido de Prod
- Preview environment será habilitado com autenticação resolvida
- Stage será estabilizado: deploys controlados apenas por lideranças, não mais feature branches livres
**Toolkit**
- Descobertos toolkits paralelos: FinOps, Communication, SPS
- Decisão: melhor centralizar no Toolkit oficial mesmo com controle imperfeito do que ter clients descentralizados sem visibilidade
- Estrutura criada para autonomia de aprovação de endpoints pelos times das BUs
### Bloqueios
**Alinhamento entre Frentes de Modernização**
- ENR (Estruturação/Reestruturação) e Forchilom estão com definições arquiteturais divergentes
- Times separados gerando ideias diferentes sobre orquestrador e nova arquitetura
- Risco de arquitetura não linear entre os dois produtos
- Edu está de férias - aguardar retorno para alinhar com Marcelo
**Pós-Contrato e Home**
- Falta visão clara de ponta a ponta de como funcionará estruturação/reestruturação
- Dúvidas sobre fluxo de Home: fornecedores, contas, processos de gravame e desembolso
- Discovery de Home nem começou - planejado para Q4 com 1%
- Risco de impactar originação, reestruturação e modernização se mexer em pós-contrato agora
- Estratégia: fazer pequenos ajustes sem reformulação grande em Q3/Q4
**Estabilidade de Stage**
- Ambiente Stage instável: todos fazendo deploy de branches, sobrescrevendo trabalho uns dos outros
- Impossível fazer testes de integração complexos - precisa coordenar 20 aplicações para parar deploys
- Testes de rollout exigem alinhamento manual de múltiplos componentes (Person, Asset, Proposal, Loan Application, Orquestrador, Document, Trust)
**Eventos Kafka Despadronizados**
- Falta de padrão: alguns baseados em ação, outros em update, outros em create, outros apenas analíticos
- Ainda não há solução definida para padronização
**Controle de Acesso**
- Difícil controlar quem acessa Toolkit quando aprovação é distribuída para BUs
- Decisão muito fina para controlar via ADR

## Transcrição

Hello! Beleza, e você? Tudo ótimo!
Não tem deck até hoje? Eu tô... não, meus pais. Tô em Guarulhos.
Aí eu tô com essa vista aqui, é difícil de se acostumar com a luz, cara. É difícil, né? Depois de ficar muito tempo, né?
É. É, eu sei como é que é. Vou dar uma pra Joana que eu não consigo trabalhar as vezes.
Pois é, o brigadão aqui fica no... Nossa, não tem rapazes que ficam de boi na minha cara, não é? Ninguém que estiver longe do computador.
É na cara. E aí tá calorzão, né? Tá aqui. Calor, né? Tá derretendo, né? É verdade, eu vi umas notícias por cima que... Acho que mais na França, não sei. Na Alemanha. Na Alemanha? Que tá de fato derretendo o assalto. que loucura hein boa ah vamos lá dizer cara é eu to precisando eu to com uma dificuldade de entender bom
A gente tem mais ou menos o C4 da nova arquitetura que a gente está criando, aquele documento que você propôs ali, né, com os... componentes macro, eu tava querendo de alguma forma começar a descer um pouco o nível, um pouco mais técnico, do que de fato um diagrama de sequência mais ou menos, sabe? De todos os fluxos que a gente tá construindo.
para deixar uma visão mais clara para quem for pegar ou quem for entender. Aí eu queria ver com você o que você sugere, se faz sentido ou não. A gente tinha aquele repositório de Architecture... Visualization, né? Cara, a princípio, o meu foco seria tentar montar os fluxos, lógico, IA, né? O Cloud fazendo tudo isso.
montar os fluxos de cada repositório, cada um na sua caixinha, né, e depois expandir numa visão um pouco mais de processo, tipo, pra assinar o contrato tudo que envolve, né, vai mexer em VSP Contra, se vai passar por Templater, vai passar por SGM, enfim.
Eu sinto falta disso e acho que vai ajudar outras pessoas também, o que você vê disso que eu trouxe pra você? Não, eu acho que pode ter que ir lutar.
onde que entra o template, onde que entra o SGM, onde que entra a cristal depois do SGM, então tem uma refluxo aí, em que momento dentro do processo... é feito o desembolso, é feito o rolo, porque ele está trabalhado, né? Então, assim, talvez tenha que fazer um desenho do ISIS hoje, né? Sim. E aí, trabalhar no Tubi, né?
Sim. Bom, e você... É, aí a gente vai precisar entender e começar a tentar extrair os domínios ali, né, pra ficar mais claro. Mas você vê alguma forma hoje de facilitar isso, além do cloud? Eu lembro que você compartilhou em algum repositório de arquitetura, eu não sei se você já precisou fazer algo parecido.
E se tem alguma sugestão de alguma skill, alguma coisa? Cara, não, não tem, tá?
coisas muito pontuais, muito pontuais, mas sem repositório, sem analisar repositório. Tipo, eu tenho um projeto que eu coloco aqui olhando para a modernização. Então, o que dá pra fazer, cara? Você pode tentar trabalhar no Cork, sabe? Não no Club Coach, tá? Tá. E aí, lá no Cork, você pode criar um projeto, tá? Vamos por BSP, né? BSP Contract.
Aí você pode vincular a pasta do Arquitecto Visualization, e aí você vai carregando o contexto dentro do co-work, pedindo pra ele construir a... os artefatos pra você, tá?
E aí ele constrói ali, tá? Eu sei porque eu tô fazendo uns testes também aí, né? Ele constrói lá o planto, o ML, a gente constrói o C4, a gente constrói o HTML, ele constrói tudo, tá? Inclusive, dentro do próprio corpo ele já vai dando a visualização para você de como está ficando. Você não precisa nem sair dele para ver como é que ficou o planto.
Boa. Não, fechou, acho que já é uma boa dica. Eu acabei pegando o plano mais, menos ilimitado, né? Porque eu tava acabando meus tokens em menos de duas horas, na verdade. Aí o Poblito lá pra gente pedir, né? Aí agora, cara, parece... É tipo quando troca a bateria de celular, sabe? Dá uma vida a mais em tudo, né? Parece que tem muita coisa por trás. Raramente acaba o toque. Você já conseguiu a cabada? Não sei o que falar.
Uma vez eu acabei com o toque aí da semana, do semanal. Ah, tá. É que do semanal, se você usa, tipo, duas, três vezes no dia, durante a semana, ele vai acabar na quinta-feira, três dias antes, né? Não, cara, eu uso o MyViewDash que não...
Quanta seção você abre, né? E eu abro muita seção.
Boa. Cara, bom, beleza. Eu abri ali duas ADRs, uma complementando do microservice que você até comentou ali. Só trazendo o contexto que eu quis dizer, quis deixar um pouco mais claro lá, é que nem todas as funcionalidades vão... vão poder ser usadas pelas BUs. Um exemplo que a gente tem é aquele recurso de merge de person, que é justamente para ser executado em BSP para um cenário único, né? Em teoria, mais ninguém precisaria usar.
Eu entendo que isso é um contexto mais de autorização e não de uso de fato, mas acho que o microservices, se a gente disponibilizar ali, como que eu vejo mais complicação de tipo o pessoal vai começar a desenvolver e vai em produção começar a tomar denaio.
É ruim dessa forma também, sabe?
Não, eu ia implementar e o Edu falou, não faz isso. Eu ia usar, tipo, minha ideia era usar na esteira, a gente já teve conversas disso e... E não precisou. Mas o que a gente tá pra criar ali, na verdade, é o lapianálises, por conta do orquestrador.
pouquinho e eu acho que são raríssimos os casos sabe e eu acho muito difícil a gente chegar num cenário que ele consegue acontecer de ponte pode e se depois não pode é muito mesmo né E ainda mais ali, depois que eu abri o WordPR, não sei se no Tukit, não sei se você viu ali, que eu criei uma estrutura ali já para dar autonomia de aprovação para os audios dos clientes.
Tipo, teoricamente, hoje toda aprovação acaba passando por mim, por o leitor ali, né, não sei. Mas a ideia é, cara, a gente tira essa carga da gente e distribua pra B1. Então, assim, fica um pouco mais difícil controlar quem é de point, né, entra no kit e quem não entra, sabe?
Que eu acho que é um controle de decisão muito fino, muito pequeno. Essa é a minha preocupação, sabe? Então, a gente pode criar uma DR, mas essa DR não vai ser eficiente Não, perfeito, faz total sentido Imagina esse ponto aí, né? E é assim, e aí aquele, tem aquele, é assim, quem deveria estar controlando isso aí, o próprio serviço, né? Deveria ter o controle ali de quem pode executar esse endpoint, se ele é um endpoint de troubleshoot, se é um endpoint de resolver um pastel, coisas assim, né?
Não se põe, né? Tipo, criamos o endpoint do pastel, jogamos no toolkit, né? Poder? Posso. Tudo depende de onde vai ser utilizado esse negócio. Mas quem deveria estar controlando os acessos é o Auler com autorização. E assim, e tá tudo bem, né? Tomar um denário, né? Por quê? Porque, naturalmente, tá? Os alunos estão desenhando um modelo de autorização pra colocar numa camada de...
de serviços, onde a gente vai fazer a autorização por endpoint, tá? Então, esse comportamento que você está imaginando que poderia ocorrer no passado, no futuro, né? Que, ah, vou usar o endpoint e vou tomar um denial em produção? Isso já vai acontecer.
Já é um caminho esperado, né? de deny mesmo, sabe? Por quê? Porque a pessoa vai tentar, se for fazer um patch em person, e ela vai tomar um deny dizendo que ela não tem permissão. Por quê? Porque ela vai ter que abrir um tíqueto pra ir aí pra pedir autorização pra aquele endpoint, seja pra aquela aplicação ou seja pra um token de consultor.
Então, até aí meu beijo. E aí eu acho que para mim gera um outro problema, que é se eu também não disponibilizo no Tukit, né, significa que as pessoas vão criar um caminho alternativo, de qualquer jeito. E a ideia do Tukish é não fazer isso. É, e se eu... E é caramba, o pessoal vai criar... Vai ser criativo. Ele vai criar um client na sua aplicação que eu não vou ter controle, não vou ter visibilidade também.
Então é melhor que eu tenha centralizado ali, mesmo que de forma estranha, do que de forma descentralizada. A gente já tem, inclusive, alguns casos aqui... Descobri, tava fazendo mapeamento de catálogos aqui das aplicações né, descobri que existe um outro Toolkit, olha só que legal. De Fingops, né? É esse ou não?
Não de FIOPS, né? Tem um de FIOPS, eu já sabia, mas tem um de COMMUNICATION. Ah, é? Sim, tem um específico lá pra COMMUNICATION. Inclusive, tem um outro kit de SPS, também para paralisar a infra de SPS. Muito bom! Também em Communication. Né? Ou seja, tem uns tuquitos aí pra matar. Boa. Não, fechou. Faz sentido. Eu vou atualizar lá a DR com essa informação e eu vou fechar.
É, boa. Aí eu criei uma do PlataformAid. PlataformAid. PlataformAid é mais pra gente, não sei se o TVT tem podido dar uma olhada, né, mas é... Cara...
algumas coisas, tá? Por exemplo, eu não deveria estar replicando dados no meu contexto, né? Exceto, tá? Se... Exceto se eu estiver falando de performance, tá? Então se eu tiver problema de performance, eu tenho que persistir os dados do meu contexto para poder otimizar o processo, tá?
Um exemplo disso aí é lá em Fand, tá? Lá em Fand, cara, eu tenho os dados de Persol 100% replicados dentro do serviço. Por quê? Porque é feita uma query monstruosa pra poder gerar um arquivo otimizado. Então, não dá pra ter o plataforma Edge de Persol e ter que bater no API pra construir essa memória, né?
E fazer uma requisição toda vez, tá? Então, esse é um exemplo, tá? Então, acho que tem que trazer exemplos desses pontos aí, o que é válido e o que não é válido, tá? Outro exemplo, né? É... Eventos, é... eventos cáfricas anêmicos, tá? O que eu quero dizer com isso? É muito ruim eu mandar um evento cáfrica só com a Idice.
Sabe? No final do dia eu vou ter sempre bater no endpoint para construir alguma coisa ou tomar uma decisão. Sabe? Então, é importante que eu trafegue todos os dados no Kafka. Tipo, tem lugares que a gente está acostumado a ver o Kafka baseado em uma ação, quando uma ação ocorreu dentro do sistema, outros toda vez que dá um update, outros toda vez que dá um create, sabe? Então, tem momentos diferentes e formas diferentes de mandar eventos de Kafka, tá?
Outros são enviados somente para fins analíticos, né? Então, tem uma despadronização nos eventos cálculos que a gente precisava organizar aí, né? Mas essa eu ainda não sei o que eu vou fazer, tá? Mas eu acho que, assim, desde esse ponto de plataforma de dia...
Tal como a informação ali, tá? Não, perfeito, acho que... Isso geraria problema, inclusive, para o ambiente analítico. Sim. Acho que eu dei um exemplo ali da LAP, que não adianta a gente passar só a plataforma Edit, tem que passar o Product Type, Subproduto, algumas informações mais macro, não o Detail.
justamente para ter essa capacidade, de quem for consumindo precisar bater toda hora, tem que ter algumas informações, se não é de fato não somente chocolate ou parmigiana.
Eu vou dar um exemplo aqui, tá? Perso, tá? Perso...
tem um evento lá que é o preço update, assim, que a gente sempre manda o payload inteiro, tá? Tudo que tem o date de preço a gente manda, tá? O que que isso acontece? Isso é consumido pelo ambiente analítico e isso aí é transformado em tabela. Isso é inserido automaticamente como se fosse uma tabela e sobrescrevendo registros que são atualização, tá?
Ou seja, o objeto analítico não se conecta ao banco de dados diretamente. Eles apenas consomem a vindicata e ele vai construir uma tabela baseada nos eventos em si. Isso acontece por várias aplicações que a gente tem dentro da Creditas, a gente tem inúmeras aplicações, então, quanto menos informações eu coloco ali, isso faz com que o ambiente analítico, a gente não consiga consumir ou usar o Event Cafka e faz com que o time de dados tenha que criar uma réplica direto com o banco de dados, fazendo um daemon.
Aí, toda vez que eu quero fazer uma mudança no banco de dados, eu não consigo porque eu quebro o ambiente analítico. Então, é um problema aqui. Só para trazer esse cenário também para você, tá? Do quão ruim, às vezes, é a gente passar pouca informação nos eventos. Por quê? Porque força. Faz com que o evento seja inútil para o ambiente analítico e pode ser útil para outra aplicação, para comunicação entre aplicações.
mas ele acaba sendo inútil para o ambiente analítico e aí o analítico vai ter que fazer o que? Se pulgar diretamente as tabelas do banco de dados, e aí ocorre o risco de criar o acoplamento.
Boa.
Beleza?
Cara, acho que é isso. Aí falando de Core Components, eu não sei se... eu vi que você já interagiu ali com a Tati no ENR. Putz, qual que é o nome? Estruturação e Reestruturação? É, acho que esse é um dos pedaços ali, tá, não sei se... o que eu quero dizer assim, eu tô com muita dúvida de ponta a ponta como tá funcionando...
Como vai funcionar a estruturação e reestruturação, tá? Acho que o Edu tava mais perto, ele tá de férias, aí a Tati trocou a minha depo com ela essa semana, ela falou que ia pedir uma ajuda sua, talvez de entender a nível mais macro. tá tudo fazendo sentido não para a nova arquitetura
Não, é outro jornal, não. É outro jornal da vida aí. Tava passando fogo ali e pra mim faz sentido, sabe? Vai rodar política, né? Depois a gente vai chamar a Asset para popular, chamar um endpoint lá que vai registrar as dívidas diretamente no Asset. e vai ter que ter algum processo que replica a dívida de asset para dentro de lua application.
E aí eu até deixei na thread lá, eu vou achar a thread e depois te mando ali, tá? Não, eu vi, eu vi. Ah, você viu? Ah, tá. Que a gente pode otimizar esse processo em algum momento, sabe? Que a Asset populando o... o uppercase diretamente, de forma automática, só tem um vínculo. Só que eu acho que a gente precisa amadurecer um pouquinho mais, a gente tem que ir um pouquinho mais. Acho que está muito sério para a gente criar essa amarração de automatação.
Então é melhor que a gente coloque ali no AutoActLog, né? E ele faça esse processo, né? Basicamente lá em Asset, atualiza, depois de atualizar, atualiza lá também, né? E aí a LAP não precisa ter todos os dados, a LAP tem um console dado, tem os valores macros, só para poder isso ser de referência para a Context.
Sim. Boa. Falando de contratos, a gente chegou a trocar uma ideia na sexta sobre... limites de contratos, de banking, de laço, eu acho que esse assunto a gente precisa de alguma forma tentar... e já começar porque quando a gente for falar de home eu não tenho a visão de fato do que que aonde vai encaixar por exemplo pós-contrato
um contrato de home, se a gente vai usar o fluxo que tem hoje, que eu não sei como funciona, ou se a gente vai criar uma nova estrutura com um novo fornecedor, sabe? O que que você tem de... Quando chegar em volta é uma outra estrutura com outro planejador.
Talvez exista uma diferença ali da conta da Kickstart ser diferente, tá? Então, eu não sei se é BSP Contract ou se vai ser o... SGM. Isso já está no SGM. Que aí lá vai ter que despecificar qual que é a conta que você vai utilizar. Mas por que outra conta?
Eu não tenho certeza se é outra conta, eu tenho quase certeza que é, separada, mas eu acho que é importante ter essa capacidade, contas de click side diferentes para produtos diferentes. Então, eu acho que é. A gente vai ter essa bifurcação, mas o serviço é o mesmo, o provedor é o mesmo. Existem outros cenários, mas é que os cenários menos prováveis acontecem no curto prazo, no médio prazo.
que mexe com se conectar a BSP BSP Connect Por quê? Porque lá eles usam o LockSign Então, em algum momento a gente vai passar via vspcontro, então a gente vai ter que ter o docsign aí como opção também do provider. Mas só pra dizer assim, tá? Não precisa pensar nada nisso aí, só pra falar que a gente pode ter outros provedores de assinatura, não só a ClickSign, tá? Então, mas também não precisa pensar numa mega-registração pra ser agnóstico com a fornecedor, tá?
Desembolso, tá? Desembolso não acontece via banquinho, tá? E não acontece pela mesma conta de desembolso que acontece hoje ali. Isso vai ser via CHP, é um outro fornecedor. Só que eu tenho um serviço ali que tem que centralizar o desembolso. Sabe? E esse serviço, ele tem que saber se, se eu estou falando com o home, que eu vou por esse provedor, se eu estou falando com o home, eu vou por esse provedor aqui pra fazer o desembolso.
Vou ter que conhecer ali, o amborje, não é só mesmo?
O board é o mesmo. O gravame é que muda um pouco. Home é um processo de cartório que eu preciso ir lá, dar baixa e fazer os processos ali. Então, talvez seja um processo manual, não sei como é que é, e se não é automático. Então só para trazer uma visão assim, no final o fluxo segue pelas mesmas plataformas, só que dentro delas a gente tem distinção de caminho a seguir.
Boa, beleza, e isso tá muito linkado também a, de fato, banking, né, acho que... A gente fala de Contracts, BSP Contracts, mas a gente vai ter que ter a atuação do pessoal também de LASN, né? Nessa parte de...
Cara, eu vejo... Se a parte de desembolso tá aí gravando, realmente é binki, tá, ainda.
Tampoco é...
Cara, a gente não usa nada da SCD, a gente não faz pagamento via SCD, a gente tem um contrato lá, vamos supor, com o Itaú, chama o IPI do Itaú e faz a transferência. A CHP é a mesma coisa, eu to chamando o fornecedor específico pra fazer a transferência lá, não tá fazendo via SCD nada. A única coisa que talvez a gente tenha um vínculo direto com a SCD é o gravando.
Porque o gravame está lá, que quem é dono do veículo acredita CD, e não acredita Spintech. Mas... Então, eu tenho dúvida, tem que reorganizar aí, tem que pensar um pouquinho.
Boa, mas isso de fato ainda tá em discovery... produto também, ou nem começou Cara, nem começou ainda
É, tamo no Q3, né? A ideia é Q4 ter 1%, então eu já falei pro Gui.
Porque basicamente a gente vai seguir a loja que está, e vai fazer pequenos ajustes. A gente não vai reformular nada muito grande em termos desse contexto, agora em Q3 e em Q4. Então, se eu começar... se a gente nem começou a mexer nessa fronteira pós-contrato assim... Claro, a gente conseguiu fazer algumas otimizações ali, né? Mas a gente não entrou a fundo para entrever as aplicações, entrever o domingo, separar alguns contextos, né?
Porque a hora que a gente entrar ali... a gente provavelmente vai entrar em conflito com a originação, processos, não a originação em si, mas com as integrações, influxos, e pode ser que se eu mexer nesse cenário eu impacte a virada de modernização e impacto também em reestruturação também.
Então talvez a gente tenha que tomar um pouquinho de cuidado para não abrir tanta frente de modernização ao mesmo tempo. Algumas coisas a gente sempre meia que, cara, deixa lá do jeito que tá, porque não vale a pena, né? Não vale a pena, senão a gente não sai do lugar, e assim, não tem Tolkien que salve a gente.
Boa. Cara, acho que faz total sentido, pensando em pequenos passos, não tinha uma forma centralizada de chegar em SCD. A gente começou a centralizar no contract, não é a melhor forma, mas pelo menos está todo mundo ali. Quando a gente for pensar em quebrar domínios, fica mais fácil de quebrar domínios porque está todo mundo ali.
Então é aos poucos, né?
ações, sem que eu gere impacto em quem está integrando.
Fechou. Você falou de várias frentes de modernização, um dos pontos que eu vejo que tá dando bastante fricção e deu meio que uma desvirtuada assim foi... ENR, que é Estruturação e Reestruturação, e Forchilom, cara, tinha que ser mais ou menos o mesmo time, porque como tava em definição de arquitetura, muitas coisas...
Não saiu da plataforma de orquestrador, não saiu da plataforma da nova arquitetura, mas um tem outra ideia e outro tem outra, então... Não sei como vai ficar no final, acho que a gente de fato vai conseguir entregar, mas não sei o quão linear vai estar a arquitetura pensando nesses dois...
nesses dois tipos de produtos, sabe? Talvez se fosse o mesmo time rodando, a gente teria menos velocidade, mas mais qualidade, pensando assim, sabe?
Tem muitos sub-cenários, né?
Mas é... Cara, vamos tentar marcar uma conversa. Quem tá à frente é o... Cara, mas Duva vai voltar semana que vem de férias. Eu vou esperar ele voltar e aí a gente faz um papo aí, o que é que tá à frente lá de Steph? É o Marcelinho? Marcelo. Marcelo, né? É, eu já troquei o nome do Marcelo para Marcelinho também.
É, eu acho que a gente pode fazer um papo aí, tá?
férias, né? Só pra gente ver se a gente tá alinhado em alguma estratégia, ver o que que a gente precisa fazer aí, tá? Beleza Orega, da minha parte era tudo isso. Se você tiver alguma coisa, acho que eu roubei todo o tempo né, mas enfim, pode me empenhar.
ou só compartilhando um ponto ali, ou...
Não sei se você viu aquele workflow que o Edu criou, né? O DiveXperience.
Não. Qual? O workflow de CI? CI, aham. Sim. Ah, tá. Ontem a gente fez uma reunião e a gente vai definir como padrão para todas as aplicações E aí a gente meio que vai paralisar toda a estrutura de pipeline de desenvolvimento, de todas as aplicações, então a gente não vai dar margem.
para um time trabalhar de forma diferente, tipo abrir o PR, ele vai para a estêgia ou vai para o agente de perfil, sabe? Roda o teste antes de mandar para o Stage, ou manda direto para o Stage sem rodar os testes. Tipo, quando fazer um merge, faz primeiro deploy em Stage e depois faz deploy em Prod, ou faz deploy em os dois ao mesmo tempo, ou faz deploy só em Prod. Então, a gente meio que vai paralelizar todo esse processo aí.
tá? só pra comentar com você assim, tá? e aqui vai forçar um padrão pra todo mundo aí, né? sim, velho, dá bastante porque a gente tem muita divergência aí de... projetos dentro da mesma drive estão com pipelines diferentes, acaba gerando problemas aí. E aí um ponto também que a gente vai resolver também ali, cara, é o ambiente de preview.
O ambiente de preview hoje, a nossa limitação hoje no ambiente de preview é a autenticação. Então o dev não consegue mandar um ambiente de preview, por exemplo, de person. fazer uma chamada de Antscom Media Preview para testar se o endpoint retorna a variável nova ou não. O que ele tem que fazer? Ele tem que fazer o deploy state para passar pelo conq, porque a aplicação exige que tenha...
que tem autenticação. Perfeito. Então a gente vai resolver esse ponto aí. E meio que a gente vai forçar com que o ambiente de stage fique estável. Ou seja, a gente não vai permitir deploy em ambiente de stage. Claro, tem as exceções, então vai ser especificado algumas exceções para detesto de integração, mas a gente quer tirar essa...
Esse comportamento de processo que eu tive, eu levo como padrão, sabe? Eu faço... Tudo que eu faço no IPR, isso manda pra esteja e aí fica aquela briga lá, um sobrescrevendo o IPR do outro, né? tendo que garantir a comunicação, às vezes só para testar se o edgepoint funciona. A gente quer estabilizar o edge porque está muito instável, a gente não está conseguindo fazer testes de integração complexos.
Porque está todo mundo subindo coisinhas em stage, só que o time também não tem alternativa, ou seja, é o que tem hoje. Só que aí se a gente resolve o Bid Preview, a gente resolve esse ponto aí de o time conseguir fazer os testes pelo menos individualmente. Bom, aí você teria uma branch de staging? A ideia é essa?
Não, não. Seria o mesmo processo que a gente tem hoje, né? Eu queria que ele ia provar o celular com a pruva lá, sabe? De mandar pra estética.
Mas ainda acaba sendo Future Branch Sim, ainda acaba sendo Future Branch, mas o ponto é que essa aprovação não ficaria liberada para todo mundo Ficaria especificamente só para algumas lideranças autorizar o deploy da branch e ambiente do stage para fazer o teste. Boa. Porque aí fica mais fácil, por exemplo, vamos supor que a gente precisa fazer um teste, um teste, por exemplo, para rolar hoje, né?
não sei se é em PROD, é em STAGE né, que vai rolar os testes STAGE integrado, é em STAGE né aí, cara, tem um monte de componente, ó tem PERCEL, tem ACID, tem PROPOSAL, tem AULO APPLICATION, tem ORQUESTRADOR, tem DOCUMENT, tem TRUST Pera, eu tenho que falar pra todo mundo, a gente ó, eu preciso que 20 times parem de trabalhar aqui, 20 aplicações parem de trabalhar, parem de fazer deploy pra estabilizar e garanta que tá todo mundo na master atualizada pra conseguir ter um teste estável no ambiente de stage.
Caralho, é um caos. Ontem a gente começou a fazer para o MSPContra, tinha alguma feature flag diferente, precisou fazer do zero. Mas é... Feature flag não vai resolver. É o que eu tento trazer pro time é sempre, como são novas features, cara, fez uma validação inicial, já manda pra Master, não fica represando o PR.
com cuidado de não quebrar outras coisas, mas como são novas features de decisão assistida que a gente está fazendo, eu tentei minimizar dessa forma com o pessoal, mas não é todo mundo que compra essa briga não. O pessoal gosta de fazer TRs, TRs, TRs e juntando em uma branch tudo e depois faz uma TRzona, sabe? Aí eu começo a me dar uns nervosos.
Tá muito grande. Ninguém revisa. É. Tem que provar. É isso. Fechou agora. Fechou. Vou lá pra hora. Valeu. Valeu aí. Valeu.

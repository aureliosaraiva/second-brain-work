---
title: Reunião de Alinhamento - 3 de junho de 2026 ‣
date: 2026-06-03
datetime_madrid: "2026-06-03 15:06"
datetime_brt: "2026-06-03 10:06"
source: notion-meeting-notes
notion_page_id: 374ed3be185b807a9445d2b4c86f4396
notion_url: "https://app.notion.com/p/374ed3be185b807a9445d2b4c86f4396"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [Nova esteira, Orquestração, InfoSec, Contratos]
people: [Renato]
has_summary: true
has_transcript: true
transcript_words: 4823
raw: _raw/reunioes/2026-06-03_reuniao-de-alinhamento-3-de-junho-de-2026/notion-c86f4396.md
raw_id: reu-2026-06-03-reuniao-de-alinhamento-3-de-junho-de-202
---

# Reunião de Alinhamento - 3 de junho de 2026 ‣

## Resumo

### Tarefas
- [ ] Vini: Puxar testes de fontes referentes à HUB
- [ ] Marcelinho: Finalizar spikes e listagem de tags necessárias
- [ ] Mari: Documentar refinamento da HUB no Confluence (similar ao do Segment)
- [ ] Mari: Validar evidência de teste do Refresh após revisão
- [ ] Matheus: Criar módulo da HUB pela manhã para destravar outras tasks
- [ ] Matheus: Verificar user agent dos erros 403 para isolar crawlers
- [ ] Equipe: Implementar validação de segurança para verificar se LAP pertence ao usuário logado (usar endpoint do Aurélio no BFF)
- [ ] Renato: Seguir com aprovação de acesso ao Segment para validar eventos em produção
- [ ] Renato: Confirmar com Nathan sobre descontinuação do step "Formalization Analysis" no BSP
- [ ] Equipe: Renomear "Formalization Analysis" para "Formalization Validation" para evitar colisão de nomes
- [ ] Equipe: Criar task no Backlog sobre padronização de nomenclatura de steps
### Progresso
- **HUB**: Refinamento finalizado ontem com Vini, Mate e Mari - histórias quebradas e prontas para desenvolvimento
- **Monitores do Orquestrador**: Marcelinho configurou permissões e ajustou tags/documentação para CRDs
- **Mapeamento de Steps**: Vini finalizou planilha com novos steps
- **Segment**: Já está em produção, aguardando aprovação de acesso para validação
- **Contract ID**: Renato iniciou criação do novo campo da plataforma BSP Contracts
- **Integração BSP Contracts**: Alinhado que reestruturação usará mesma versão atual, migração para nova versão será planejada após entrega deles
### Bloqueios
- **Segurança da HUB**: Endpoints expostos não validam se LAP pertence ao usuário autenticado - risco de manipulação de dados se malap for conhecido
- **Erros 403**: Volume alto de 403 na rota de redirecionamento - pode ser crawlers ou problema real
- **Política de Contratos**: Volume maior de leads chegando sem alertas configurados - necessário análise para identificar possíveis regras problemáticas
- **Step "Formalization Analysis"**: BSP lança step com mesmo nome que o utilizado pela equipe, causando execução duplicada da política de contratos
- **Padronização de nomenclatura**: Inconsistência nos nomes dos steps (Identity, Document Upload, Bank Data, etc.) pode gerar problemas conforme sistema cresce
### Decisões importantes
- **Arquitetura de eventos**: BSP emitirá eventos próprios via Kafka, e a BU atualizará steps e reagirá - inversão da lógica anterior para permitir customização
- **Fluxo HUB**: Seta de navegação apontará sempre para o próximo step pendente (controle de fluxo permanece no orquestrador)
- **Nomenclatura de steps automáticos vs back-office**: Steps automáticos não precisam mencionar "automático" no nome; apenas steps de back-office devem incluir "back-office"

## Transcrição

Ah, eu consigo ver aí funcionando normalmente, mas pra entrar minha internet não tá funcionando pra entrar na chamada, tá muito zoada, vou ter que ir, é loucura, tem alguma? Algum DNS específico ali que tá sendo barrado, só pode.
boa mas vamos lá então consegue ver a tela aí né boa fechou por comigo ainda não tem nada porque ontem no fim da Na tarde ali, eu, o Mate e o Mari fizemos a quebra das histórias, então o objetivo agora é puxar testes de fontes ali referentes à HUB. E eu devo fazer isso agora, já na sequência. Marcelinho? É... Eu tava... eu tô tocando...
só esse eu percebi lá que a monitor lá de não tá atribuído o tribe os monitores né nossos monitores de do orquestrador. Aí eu tive só um contratempo hoje de manhã, que quando eu fui usar eu percebi que o ifredo desconfigura algumas coisas, que é diferente, né, que funciona. Eu precisei configurar algumas permissões, né, que tem que adicionar o gtk. Esqueci, maluco.
Enfim, pra dar aula, porque ele não tá conseguindo comentar e tal, e aí consegui resolver isso e aí eu mandei esse PR, acabei de mandar lá no componente de review, esse daí já tá pra review, tá? Mas é basicamente colocando as tags e colocando na doc que a gente tem aqueles CRDs pra quando a gente precisar mexer em algum monitor, tem que mexer no código então aí ela já vai saber mexer melhor nisso que ela até identificou só por causa da tag Kubernetes, interessante isso
Ele identificou o created by kubernetes e ele falou, ah, então isso aqui não pode ser mexido manualmente. Ele foi lá e achou o arquivo. Aí eu pedi pra ele atualizar a doc também, porque não tava consultando na doc, tá? Isso aí foi um ajuste rápido e eu tô voltando para aquelas lá, Vini, aquelas, as spikes, tá?
Aí eu vi que você já terminou a parte lá do mapeamento, na planilha dos novos steps. Isso. Eu vou só pegar e continuar ali o que precisa ser feito. Olha, eu vou refinar com o Retroalimentando. Perfeito. Fechou. E acho que hoje aí já termina aí, tá? As spikes, né? Isso, pelo menos a listagem, tipo, o que a gente precisa fazer, todas as tags ali, sabe, elaboradas, porque acho que esse daí, porque de spike mesmo a outra acho que é mais branda, né?
Mas eu acho que pelo menos a maioria já destrala. Boa, maravilha.
Mari
Bom dia, conforme o Vini falou, a gente finalizou ontem a parte do refinamento ali, que está em desenvolvimento da HUB. Eu só não movi ainda para concluído, porque acho que é interessante colocar lá no confluence também. que nem a do segment que o Matheus fez. Aí eu vou fazer isso agora pela manhã, terminar, né? E aí sobre essa questão em code review, acho que a de baixo, a segunda ali eu já posso finalizar também, que eu já fiz o merge pra master, que era só subir o design doc que a gente criou ontem.
E a do Refresh, eu respondi o seu comentário lá, Matheus, eu deixei a evidência do teste e depois você vê se puder validar, se tá ok, se atende ao que você propôs lá. Beleza? Fechado? Mas tá em aprovação daí? É isso? Tá. Beleza. É aquele primeiro PR lá que ele foi dividido.
Tá, você manda lá no CodeReview, depois... E depois iniciar as tasks do Hub mesmo, no desenvolvimento em si. Boa!
Gente, só para me atualizar rapidinho, como que a gente vai seguir com a HUB? Vai ter a setinha para o Uno, vamos colocar setinha só para eu alinhar depois com o Uno. Com a Rafa e com o Raul. É, vamos seguir sim com a seta, Renato. Tá, mas vai ter a seta só no próximo. É, só no que ele precisa ir, né?
Isso até foi uma questão, né, a gente tava até conversando ali, tipo, a gente vai passar o current step atual E quem sabe Curd Step é sempre quem implementa o controle de fluxo, né? A gente não trouxe isso pra Hub, né? Essa inteligência, né?
Então vai ser sempre o primeiro... Primeiro não, né? Mas o próximo mesmo, mais perto do orquestrador, né? Dos steps. É, o que tá... Exato, o que o quintstep retorna lá, tá? Basicamente isso. e a setinha vai tá só nele. Isso, isso mesmo. Isso, é porque que vai continuar travado, né? A gente não evoluiu essa trava, né? É, a gente vai direcionar pro, sempre pro primeiro, né? Da experiência, né?
Primeiro pendente, né? Isso. Das minhas tasks ali então, pessoal, eu tô com duas em paralelo, que é basicamente uma ad-hoc do segment. O segment já foi para a Prod, eu mandei lá no Nova e Dados lá para o pessoal ver, depois, Ronaldo, o pedido de aprovação para mim criar a conta no segment...
Foi para o Renan, acho que por isso que não foi adiante, daí se eu puder entrar lá e ver se tá chegando evento, normal mesmo Você consegue, eu posso dar uma olhadinha, mas você consegue compartilhar comigo o ticket? Ah, consigo! Eu vou deixar no comentário e aí o pessoal...
Provo pra você. Ah, beleza. Vou fazer isso. Uma coisa que eu estranhei é que eu tenho notado muito 403 assim que ele entra na rota redirecionamento. Aí eu falei, ué, mas será que tem alguma falha aí em minha, de tipo, beleza, o Kong tá barrando ali, tá certo, barrar né, alguma coisa aconteceu, mas na redirecionamento, que é a porta de entrada do nosso fluxo, eu achei estranho, tá pessoal?
Mas, a princípio, tem clientes que seguiram aqui, pelo que eu pude ver no Datadog em PgView, sabe? Mas, é isso. E aí eu peguei essa tarefa do Hub, que é criar o módulo mesmo da Hub e para destravar as outras tasks também, tipo vir e entrar e eu também continuar o trabalho.
Boa. É daí tu acha que já consegue dar vazão nessa aqui ainda pela manhã, Mati? Sim, sim. Já tá criando aqui rapidão. Ah, legal. Matheus, do 403, dá uma olhada no user agent, eu lembro quando a gente colocou no ar, não sei como, mas alguns crawlers tinham descoberto as rotas e estavam batendo com os user agents meio doidos. Ah, eu lembro disso, verdade.
Vamos checar pra gente isolar quando esse efeito. Sobre isso aí eu anotei algumas coisas aqui, galera, a questão de segurança mesmo, né? Com a Hub a gente talvez esteja ainda mais exposto, tá? Porque a gente vai mostrar os steps, tudo ali na cara do gol pra ele Ele tem um endpoint de complete step que... Enfim, em resumo né, a gente não tá validando se a LAP...
É do cliente mesmo, logado ali, sabe? A gente precisa ver logo isso. Se não, pode ter uma automação ali que completa os steps à vontade, assim ó, tipo, no fluxo inteiro.
Tipo, ele só vai completar o step, ele vai ir até o final e tá tudo bem, tipo, ele não viu nenhuma informação. Mas descarta o lead. É, mas descarta o lead. Fica zoando, sabe, a nossa esteira, tipo, sabendo o Malap, né? Ele teria que saber o Malap pra isso.
Mas a gente no refinamento ontem notou isso, tá? Mas pra acessar essa rota ele tem que estar autenticado. Sim. Sim, é um... É isso, né? É isso. Sim. Eu não tenho cheque se a lápis, se eu tô logado e manipulando uma lápis que é minha. Acho que esse é o ponto. Exato. Ele tem que...
e se ele souber o efeito do Mobile, ele pode manipular os dados e consultar dados de qualquer outro cliente, se ele souber o agente passivo.
Aí ferrou. Aí o buraco é mais embaixo. É, o buraco é complicado. Não significa que a gente tem que virar aqui, tá? Eu acho que vale a pena. É, sim. É, é isso que eu ia falar. O que eu pensei é usar o endpoint que o Aurélio fez, né? Ele é um guarda sempre no BFF, né?
Com o usuário logado, ele pega a LAP, aí ele compara com a que ele tá verificando e se não for, retorna... Enfim, é só um ponto que a gente notou, tá galera?
muito. Então, Renato? Bom, eu tô puxando a criação do campo Contract ID, é um novo ID da plataforma de BSP Contracts.
A gente não vai usar, né? Mas enfim, é bom deixar criado já e eu mandei pra... Eu vou usar logo, porque a gente vai ter que migrar, não é? quando que a gente vai migrar? É, então só recapitulando o que a gente conversou ontem, o pessoal de estruturação e reestruturação vão usar a mesma versão que a gente tá usando, então vai continuar.
na versão de BSP Contras, que a gente está chamando hoje. E a gente vai planejar a migração como um todo depois da entrega deles. para não impactar o prazo. Ah, entendi. Mas eu achei que tinha a ver com cartões também, com a CCB mãe, mas na verdade por causa de reestruturação, né?
É, porque eles começaram a criar essa jornada e o time de BSP Contracts já sugeriu deles usarem um novo componente, só que ele não tá pronto ainda, tá com previsão no meio dessa semana, no meio desse mês, perdão. E pra não cavalar ou ter algum atraso, a gente vai fazer de como tá no First Low, que é usando a versão no meio do caminho de BCB Contra, que depois a gente planeja se a gente toca junto com...
com a ajuda deles, essa migração para a nova versão de BSP Contra. Ah, ótimo. E vai ter impacto aqui para a gente também, se o nosso planejamento também for melhor. um ponto ontem depois daquela conversa eu ainda tive outra com o Felipe e o Natan já estava marcada a gente decidiu seguir
E aí eles comentaram que, aí Marcelinho e Renato, que a proposta que vocês sugeriram ali é de BSP passar a emitir eventos próprios e não mais usar a Step, né? para notificar atualizações. Os dois. Então, aí fica o ponto interessante. É... Eu comentei com ele, né, que tipo, para notificações de atualização de status, onde a gente não precisa ter ali no...
informações, não tem informações relevantes para o consumidor, só a Steps já é suficiente. A gente continuar usando o canal de Steps como canal de notificar atualizações. é mas aí daí ele ficou um pouco confuso se era pra só usar só usar tópicos exclusivos só pra usar estepe usar os dois então daí
Ele disse que vai procurar vocês novamente para confirmar essas informações, tá? Bom, eu acho que o Natami falou disso ontem e eu ia confirmar com ele. Na nova estrutura de BSP Contra, se eles precisam emitir o evento para a BU responsável em gerenciar os steps do orquestrador conseguir finalizar...
as etapas. Então, na nova estrutura vai ter o evento Kafka, e eles vão manter a atualização na LAPIS só à medida de compatibilidade com as esteiras antigas. Então, quando a gente implementar essa nova integração, a gente vai precisar mudar o nome do nosso lado do orquestrador, dos steps, né? E eles continuam trabalhando da forma como eles trabalham hoje.
Então, beleza. Então, a visão no futuro, então, é que eles sejam totalmente orquestrados. Eles emitem eventos específicos e nós, BU, atualizamos a estepe. Isso, atualiza e reage, né? O orquestrador vai falar, agora você vai lá e faz o desembolso Aí a B.U. reage, escuta e aciona o pedido de desembolso Tá, boa Os eventos que eles emitem, né?
Seria eventos de status, assim como acontece em biometria. Biometria recebe um evento de biometria finalizada. Mas ela não tem relação com o orquestrador. Eu só preciso saber que ela foi finalizada. Assim, eu posso emitir um evento ali. Contrato assinado.
Mas ele não tem relação com o orquestrador. Ele tem relação com o domínio de contrato. Então, é, então a gente mudou um pouco a rota, né, porque acho que um tempo atrás a gente, nossa expectativa é que fosse o contrário, né, de que as, os trusts, os serviços que geralmente tem provisão de algum recurso pra gente.
escrevesse na Step para notificar atualizações e a gente só reagisse, né? Então a gente meio que inverteu um pouco a lógica, né? Só para entender. Porque tinha uma limitação. você não consegue customizar. Se você faz o componente React direto ao Step, você não consegue intermediar com alguma regra. Então, o que a gente, invertendo...
O produto participa, se ele quiser mexer de alguma outra forma, ele reconfigura do jeito que ele quer, nessa chamada de endpoint, aí nesse acionamento. Aí o que eu imagino que no futuro a gente possa fazer, algum tipo de microservice toolkit, por exemplo, específico de originação.
Que aí engloba todas essas coisas, então não tem que criar cáfica, não sei o que, porque o coisa é o mesmo, né? Você só vai filtrar a BU, mas o tópico de leitura do cáfica, qual endpoint chamar, então você poderia ter algo assim, tipo, ah, você não quer customizar, então usa esse padrão aqui, ó, ele já tem tudo pra você.
Você só configura qual que é o teu BU e ativa tudo, por exemplo. Muito legal. Beleza, dúvida tirada então. Só fiquei confuso quanto a... A gente tava numa pegada bem plataformizada, né? Todo mundo ia usar Steps como um canal de comunicação. Ah, mas ótimo. Ficou claro. É, o ruim dessa abordagem é que é um alto acoplamento, né? Um acoplamento altíssimo, né? Boa.
Boa! É, aprendendo, né? Fechou o borde, mas que de borde é isso, né, gente? Tivemos algum pós-daily?
Ah, pelo jeito não tem, hein? Cê escutou? É, só pra aproveitar. A gente tá tendo um volume mar de leads chegando lá na política de contratos. Está sendo mais recorrente agora, depois que a gente usou a comunicação. A gente não tem nenhum alerta, mas a gente combinou, você está no começo de ter algum alerta, alguma coisa? Quem chegou a fazer isso?
Acho que não, né? Pois é bom só a gente deixar ter um volume ali e dar uma analisada. Não preciso parar o que vocês estão fazendo, tá? Mas só pra gente ver se não tem algum... Como essa política foi menos estressada, como um todo. Se não tem nenhuma regra doida, alguma coisa do tipo, nenhum cliente passou ali, foi tudo greyzone ou negado, tá? Greyzone eu acho, a sua grande maioria, mas só pra gente ter isso no radar também, que vai ter alguma coisa ali que a gente possa ajustar ou questionar alguma regra, entendeu?
Eu vou tentar dar uma olhada aqui, mas se vocês puderem, também pode ser que vocês vejam algo que me escape, entendeu? Boa. Agora que tem esse volume maior, então aumenta a preocupação que eu levantei para o Nathan. Aparentemente, do lado de BSP, também há uma STEP chamada Formalization Analysis. É uma STEP que não tem utilidade alguma, mas ainda é...
é lançada como Pending, e aí o que acontece? A gente também espera esse step do nosso lado para executar a política de contrato. Então a gente reage executando a política de contrato. A gente só não percebeu isso antes porque tivemos apenas um, dois leads que chegaram a executar essa política, né?
Então daí, o Nathan disse que ia ver se conseguia descontinuar esse step do lado deles, pra não ter impacto aqui, mas vale o double check, sabe? Porque senão a gente executaria a política duas vezes, então... Corre risco até de dar algum erro, né? E a gente mandaria esse erro pro Orquestra 2 Sei lá, potencialmente poderia até descartar o Lydie Enfim... O Lydie que foi gerado o contrato, aconteceu isso?
Cara, eu acho que eu posso resgatar a lápide e confirmar, mas é bem provável que sim, tá? Eu confirmei que em staging sempre acontece, sempre que você vai até o fim, assina o contrato... Aí o BSP lança esse step de formalização análise, e quem reage somos nós. Hoje, só a nossa esteira de auto que escuta os steps, a de auto-refin, auto-act?
Esses steps da BSP? Eu acho que é step sim. Erro consignado tem, mas é evento. Será que não é melhor a gente renomear pra Underline Old? Bota lá Underline Old, a gente altera lá pra colocar um Org lá nas duas esteiras antigas, Underline Old, e a gente para com esse negócio de conflito de nome.
desses steps lá e a gente segura a onda quem não dá mais conflito mas assim mas esses steps aí
Mas é que vai ter colisão de nome, né? A gente vai ter que fazer alguma gambiarra para não colidir o nome, porque acho que os nomes já são bons. Aí a gente vai ter esse receio de renomear, sabe? Como que a gente teria colisão de nome? Porque, ainda assim, eu tenho o prototype, né, vinculado, né?
Não consigo ainda filtrar pelo prototype, cada um tá usando o próprio prototype A gente poderia ignorar os que vierem com esse nome, mas escolher os prototypes mas aí seria lá dentro deles, né? É que assim, independente do Product Type, o nome é global, né? Então, por exemplo, eles fazem essa daqui, ó, Contract Generation, Sign-Off, Payment, Disbursement...
E esse Formalization Analysis que a gente não tinha mapeado aqui, né, Vinho? Esse já é um conflito de nome, é o Formalization Analysis. É o mesmo nome que a gente usa aqui. Então, na hora que o BSP roda lá dentro, eu entendi que ele também vai mandar o Formalization Analysis.
né, aqui no meio desses geridos por ele, aqui dentro ele também tem um processo lá de formalization analysis na etapa interna de contract, e aí ele vai mexer e acaba rodando de novo nossa política aqui, que é o problema que a gente encontrou. Se a gente chegasse lá dentro e falar, não, ó, galera, BSP, agora vamos renomear isso daí? Antes disso, né? A gente coloca um or pra aceitar esse daí, o underline, né?
old, por exemplo. A gente vem na nossa histeira antiga e nova e coloca pra ele aceitar old ou sem old, só pra manter. Aí fala, time, vamos lá, BSP Contracts, agora troca todo mundo pra old. Então, a gente não impacta nem umas duas esteiras, ela continua entendendo. E aí a gente consegue fazer, tirar isso do caminho crítico aqui. E a gente consegue modelar do jeito que a gente quiser na nomenclatura nova, que não vai ter mais colisão de nome, que nem já está tendo esse formalization analysis.
Porque hoje a gente já declarou que formalização análise é a política de contrato, uma automação mesmo, senão a gente ia ter que inventar outro nome. Aí a gente, sabe, fica meio desconectado da realidade só por causa de compatibilidade com a antiga.
O que vocês acham?
Eu acho que tá mais fácil mudar do nosso lado. É, eu só não sei se eu... Que nome que poderia ser que não formalizei sua análise? Análise de contrato, né? Política, análise de contrato. É que não é exatamente a análise... Essa é o problema ali. A política, ela nasceu com uma análise de contrato...
mas não é só contrato, né? Ela valida dados, políticas, tipo, ela roda políticas, né? Se eu posso ou não, né? Seria tipo uma automação de formalização, né?
A gente usa o termo validation também em alguns pontos, né? Então, ao invés de a gente substituir análises por validation...
É, isso é verdade. Sematicamente, há pouco. E é uma mudança mais isolada, porque é só do nosso lado. Sem risco de ter outros side effects.
Identity, Document, Upload, aí depois Bank Data ou Secretariat de Usuário, então a gente tá meio inconsistente nesses nomes aí também. Não é uma dor agora, mas se a gente fosse pensar em conforme esse negócio vai crescendo, a falta de paralisação vai gerar problemas no futuro.
Até para identificar, bater o olho e ver o que significa.
Sim, inclusive a gente tá até em dúvida nisso, né? A gente tem um aqui que é o pilode, ó, tipo, é que nem o Vini falou, né? O pilode parece uma coisa bem micro, né? Tipo, o jeito de como fazer essa validação de identidade, mas não necessariamente precisaria ser um payload. É tanto que a gente lá embaixo, né, deu a sugestão de colocar o submission, né, quando é uma ação do cliente.
Então, Proof, Submission... A gente não fala o modo como ele provou, né? Só fala que é o usuário submetendo alguma coisa. Desassocia, Deep Load, qualquer coisa do tipo. Pode ser Collection também. No final do dia eu tô coletando, né? Collection, né? Pode ser collection. Boa. Sim. Collecting aqui, né? Biometrics Collecting, né? Uma provocação. Acho que no início a gente tava tentando pensar em nomes genéricos porque era uma padronização geral, né?
justamente porque não seria um step usado só pela gente, seria usado era uma polarização a nível creditas. Ainda é. Então, aí tem um detalhe, né? Agora, essas, agora somos nós, essas steps são usadas para orquestrar os nossos fluxos? Não sou. A ideia é ser genérico o suficiente para qualquer fluxo, né? Tá, mas ainda assim, quem conhece essas steps é o orquestrador. Não tem outro componente, não tem outro serviço que conheceria essas steps.
a lápide e um cadastro na lua no final no final no final quem só quem conhece ela ela e o como ordem. Mas a LAPA ela suporta todos os produtos, então dentro dela eu teria o workflow de todos os produtos. Então se eu tiver out, home e consignado utilizando uma etapa de documentoscopia e uma etapa de biometria, a nomenclatura da STEP é a mesma em todos os três produtos, inclusive no orquestrator.
O nome da pecinha de Lego é o mesmo, agora a forma de como a gente vai chamar aí realmente, né? Cada um um desenho. Eu só ia finalizar a provocação dizendo que se não fosse, não precisaria ser tão genérico para todos os produtos. Aí a gente podia adotar prefixo, coisa do tipo, mas a ideia é se manter ainda, né? Reaproveitar o máximo de steps, o máximo possível entre as BUs, né?
Entre os produtos, não, fechou? Porque assim, lembrando que...
Nosso objetivo, de médio a longo prazo, é que a gente unifique as esteiras de auto-home consignada. Hoje a gente tem aquele Customer Journey Web, lá com uma pastinha chamada Auto-Act. mas eu poderia ter um único workflow dos 3 produtos ao mesmo tempo que as steps que eu estou apresentando são de acordo com o que o orquestrador está me dizendo então por isso que garantir a consistência aqui é o que vai talvez levar a gente para esse cenário no futuro
Não é algo que a gente vai fazer agora, mas é algo que é importante que tem em mente, né? Que a gente quer unificar os três formulários também. Boa, entendi. Inclusive, uma coisa que a gente estava comentando aqui, Aurélio, é a parte de o type. A gente pode ter alguns cenários que a gente tem que tomar cuidado na nomenclatura para distinguir.
Porque às vezes rola uma análise, né? O que a gente percebeu são três tipos diferentes, né? Uma que é para verificar se eu pulo ou não o documento, ela é do tipo automática. Aí se ele fala, não, olha, não pode, ele vai precisar, ele vai dar rejected, ele vai falar, olha, precisa, não pode pular esse documento. Aí ele vai criar um Income Skip.
de usuário e depois que ele criar o alias o o encâmbio de usuário né e isso que tá com o nome de upload hoje né que inclusive acho que você já trocou, né, que é o Income Proof Submission, né, ou Collecting, enfim. Tendo esse daqui, depois vai ter uma validação dele, né.
que eu encame manual análise, por exemplo, mas eu poderia ter uma análise automática ou manual, aí vai depender da modelagem, vai depender da maturidade. do processamento ali daquele produto. Pode ser uma análise automática ou manual, e aí a gente teria que carregar no nome para distinguir quando que é back-office e quando que é automática.
É, porque a gente não tem só...
E até no futuro, em teoria, vai virar automático, é que a gente só tá manual hoje porque a gente não tem OCR, não tem essas coisas, né? E no futuro a gente vai trocar, e a gente vai trocar o STEP pra reagir em outro componente,
É, eu troquei o manual ali pro... pro Pecowski, tá? Pecowski, né? É, coisas assim, né? Porque... não necessariamente tem manual, tá? Eu posso ter um agente fazendo essa análise, tá? O ponto é para onde que a gente dá a derivada, se é uma tarefa 100% automatizada, se é uma tarefa de decisão.
é que talvez eu tenho que delegar para o back-office, né? É, faz sentido a gente deixar assim, então, quando for automática não precisa mencionar, fica subentendido, então... Assim, todo mundo é automático, toda tarefa por padrão é automática. As que não puderem ser automáticas, por exemplo, são de back-office, a gente coloca o nome de back-office. Então, tipo, inspection, back-office, análise.
Mas aí quando surgir esse agente, aí não seria um step específico para esse agente? Porque ainda são vários cenários, né? A gente pode ter uma análise automática desses documentos, pode ter um agente analisando e, no último caso, pode ter uma pessoa fazendo essa análise.
que é um analista na qual ele atribuiu essa tarefa, daí são tarefas distintas, né? Não tem como ter uma task única para cobrir tudo isso. Assim, do ponto de vista do orquestrador, é uma única tese que ele vai...
aquela tarefa dele. Se ela não resolver, ela faz um processo de escala, eu vou escalar isso para o humano, sabe? Então, não necessariamente o orquestrador precisa gerenciar o que acontece depois com a gente que decide, se aprova ou rejeita, se ele vai mandar para o back office, não precisa ter esse nível de...
detalhe no orquestrador. Isso vai estar no contexto da tarefa. A tarefa vai ter o seu próprio processo fiscalício. Assim como, futuramente, em algumas situações como mesa de crédito, a gente também tem o que a gente chama de comitê. Ou seja, eu posso ter, nesse caso, eu posso ter três níveis ainda, né? Eu posso ter o agente até avaliar a mesa de crédito, se ele não conseguir, eu mando para um analista de crédito, se ele tiver o...
Se ele não tiver alçado o suficiente, ele vai ter que fazer o escalation para a liderança dele aprovar aquele crédito, só que está dentro do scope catarefe, isso o orchestrador não precisa saber. Como seria? Se o orquestrador editaria, como ele quer que a análise seja feita? Ah, eu quero análise só manual. Aí tem uma tese que deriva só para o analista analisar manualmente.
Ah, não, agora tem um processo automático, aí o orquestrador decide usar esse recurso. Mas a ideia não, né, é que seja transparente, tipo, a gente manda analisar, e aí do lado de quem implementa aquela análise, aí pode ter vários níveis ali de decisão, né?
Mas a tese que é uma só. Mas eu acho que isso se aplica só para a back-office, porque o agente é como se fosse uma pessoa, entendeu? Isso, do lado back-office, do lado... Não, perfeito, exato. sobre o time back-office, porque, por exemplo, pode ter um que é automatic e back-office. Então, por exemplo, eu fiz uma análise, deu grey zone, eu vou jogar para back-office, aí eu orquestral unitar.
né? Perfeito. Show de bola. Eh aí faz sentido essa nomenclatura a gente deixar por exemplo automático a gente deixa sem automático então tudo que não tiver nada escrito aqui é automático E o que tiver é Backoffice e Backoffice. Faz sentido a gente seguir nessa mesma linha e colocar Customer?
ou o collecting fica subentendido, por exemplo, a gente define collecting
mas já tem várias estruturas diferentes para coletar dados talvez o que tem mais problema de geração aí é só as tarefas de custom elas que estão mais divergidas
É, não tem nenhum sufixo, né, especificando aqui, deixando claro.
Beleza, pois é bom, eu vou abrir mais um vídeo. crítico pra resolver.
É como base para as planilhas, né? É, por isso que assim, da hora a gente faz isso quanto antes também pra evitar mais coisa, né? Colocando, beleza. Mas eu vou criar no Backlog só para a gente não perder, então.
Boa É isso gente Bom trabalho. Valeu pessoal, falou fala.

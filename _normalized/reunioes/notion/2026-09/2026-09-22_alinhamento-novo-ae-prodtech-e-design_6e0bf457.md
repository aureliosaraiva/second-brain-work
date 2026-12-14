---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-09-22
datetime_madrid: "2026-09-22 15:44"
datetime_brt: "2026-09-22 10:44"
source: notion-meeting-notes
notion_page_id: 3e3ed3be185b81f29debf8756e0bf457
notion_url: "https://app.notion.com/p/3e3ed3be185b81f29debf8756e0bf457"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 3038
raw: _raw/reunioes/2026-09-22_alinhamento-novo-ae-prodtech-e-design/notion-6e0bf457.md
raw_id: reu-2026-09-22-alinhamento-novo-ae-prodtech-e-design-2
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

### Tarefas
- [ ] Criar slide com base na retrospectiva para apresentar a Sérgio e Furkan
- [ ] Elencar tópicos e atualizar cronograma para checkpoint da apresentação no final da tarde
- [ ] Incluir blocos de Tuechts, Homeechts e Seguros conforme pedido por Ricardo
- [ ] Rediscutir qual perfil será o primeiro para Home Equity (Premium ou Top-up)
- [ ] Verificar com Fernando se mudança entrou na semana passada
### Progresso
**Aprendizados da Migração de Auto Equity**
- Identificado problema principal: tentativa de mudar muitas coisas simultaneamente (produto, tecnologia, arquitetura, forma de trabalho com IA)
- Falta de planejamento para caminho de migração do sistema antigo para o novo gerou correria atual
- IA foi amarrada à mudança de arquitetura quando deveria ter sido tratada como canal paralelo
- Foco inicial em expandir público ao invés de priorizar conversão credit-to-end foi um erro
- Autosserviço também foi amarrado à estratégia quando poderia ter sido paralelizado
**Estratégia Definida para Home Equity**
- Focar em arquitetura modernizada adaptada de Auto Equity
- Priorizar fluxo agente (IA) e humano em paralelo, com autosserviço secundário
- Conversão credit-to-end como objetivo principal, não apenas percentual de migração
- Não amarrar estratégias de IA e migração de arquitetura
- Para Q4: foco em colocar de pé o primeiro perfil
**Complexidades de Home Equity**
- Home é o processo mais manual da Creditas devido à complexidade de lidar com cartórios
- Automatizar autosserviço em Home levou mais de um ano em experiência anterior
- Etapa de jurídico é extremamente complexa e não tem mecânica atual para automatização
- Todo perfil precisará passar pela etapa de jurídico (exceto possivelmente Top-up)
### Bloqueios
**Decisões Pendentes**
- Definição do perfil inicial para Home Equity: Premium vs Top-up ainda em discussão
- Agente para Home não está tão maduro quanto agente para Auto
- Time ficou tempo indefinido sobre investir ou não em back-office
**Soluções Alternativas Consideradas**
- Migração parcial: levar jornada na esteira nova até determinado ponto e derivar para esteira antiga (exemplo: até etapa de jurídico)
- Entregar topo de jornada (preenchimento de dados, visualização de ofertas, envio de documentos) na estrutura nova já traria ganhos
- Fallback contínuo para estrutura antiga gera prejuízo e mata conversão

## Transcrição

a gente tem que fazer uma coisa nova. Ah não, a gente não pode se amarrar ao passado, vocês estão olhando para o que existe, olhe para o futuro, para o que a gente quer que seja. E é legal, a gente estava fazendo isso, mas eu acho que a gente devia ter dado mais ênfase para o... Mas se a gente não fizer um caminho para o que o Exis continue funcionando até que ele deixe de existir por conta das transformações de A...
Pois, a gente chegou exatamente no ponto que a gente está agora, correndo para fazer isso. A gente podia ter feito de uma maneira mais planejada, estruturada. Eu acho que esse é um... Querer fazer coisas demais ao mesmo tempo, mudar coisas demais ao mesmo tempo. Vamos mudar o produto, vamos mudar a tecnologia, vamos mudar a arquitetura, vamos mudar o jeito de trabalhar com o IAV, vamos...
Eu acho que entrou muito no nosso caminho.
Boa, acho que esse ponto mesmo, eu ia falar da IA especificamente, porque lá no início a gente talvez não olhou tanto o comercial, porque a gente tinha essa aposta da IA como substituta Só que ela foi validada na Estrela Antiga, porque a gente não tinha como criar ela já pra Estrela Nova naquela época E ela teve o resultado que já era esperado, demorou um pouquinho, mas conseguiu, na Estrela Antiga, chegar próximo do que o Universal faria
E talvez a gente demorou também pra começar a integrar a IA pra cá Justamente pra começar pela estrela antiga, né? Porque ela tem um potencial de ganho grande pra gente aqui Paralelo ao comercial, que a gente tem no comercial, ainda acho que não substitui 100%, a gente precisa ter as features e tudo mais Mas eu concordo que a...
Eu acho que a IA poderia ter se beneficiado disso antes, mas sobre essa questão de fazer muitas coisas ao mesmo tempo... Eu acho que a gente também demorou um pouco para olhar para esse credit range, porque no início a gente não estava olhando muito para isso, principalmente nos dois primeiros milestones nossos, a gente estava muito focado no autosserviço, nos componentes, em ter as features e fazer sentido ali.
não dava por olhar muito para a conversão sem saber o que inteira se tivesse prontas, né? Mas acho que essa questão da conversão talvez a gente tinha que ter pensado lá no início, pô, será que o autosserviço ou o autosserviço mais I.A.? de aprendizado pra Rômulo, né? A gente vai conversar isso desde o início, assim, pra entender qual que é o ponto de conversão deles, entender como que a gente é... consegue manter, talvez, essa conversão, ou se não for manter, mas conscientemente saber, tipo, a determinada feature que eu consigo fazer, não vai ter conversão, mas quando eu fizer tal coisa...
A conversão se acelera, acho que foi lá desde o início, né? Essa conversão da ABB também.
Quando a gente fez o planejamento, a gente não estava olhando para a IA, o planejamento não incluía. Envolvia repensar a forma de trabalhar do consultor, mas no começo a gente não estava eliminando o consultor. A gente sabia que a gente queria eliminar o consultor e fazer o processo automatizado, mas não era o foco.
O ponto foi amarrar uma coisa na outra, ou seja, eu vou fazer a mudança aqui de arquitetura e quero colocar a IA substituindo o consultor ao mesmo tempo. Enquanto na verdade a gente deveria ter seguido na estratégia de migração para a nova arquitetura, otimizando o máximo possível o fluxo do consultor e a IA nada mais era que um canal.
assim como o PECOFS, sabe? E a gente meio que amarrou uma coisa, vamos fazer essa tela aqui porque essa tela vai ser substituída pela IA. Mesmo se a gente tivesse começado em janeiro, começar esse processo aí, a gente chegaria no final do ano 100% da operação usando IA.
Porque, assim, a gente tá falando de quase 10 anos de vários processinhos ali dentro de... que o comercial faz, né, tanto telefone, por whatsapp, outras coisas assim, que, cara, a gente não consegue fazer uma I.A. fazer isso, mesmo que se tivesse começado em janeiro, gente, a gente não teria conseguido.
Então, eu queria trazer esse ponto aqui, que pra mim foi querer amarrar uma solução na outra. Porque até um certo ponto a gente estava confortável que a gente ia seguir com a estratégia e a IA ia ser apenas mais um canal. Aí, de repente, a gente começou a segurar as alterações, segurar o planejamento da execução das coisas.
na promessa que a IA resolvesse o nosso problema de não ter que fazer matéria no becosso. Então, acho que o problema da minha visão foi em volta desse vai e volta da informação aí. É, acho que nem só da IA, mas do autosserviço também, né, Aurélia? Tipo, ah, vamos criar refluxo ali no autosserviço. Tudo bem, é uma coisa que a gente quer, mas a gente amarrou, né?
tipo, vamos criar só o refluxo, não vamos criar o refluxo no portal de operações, né, tipo, para o comercial, eu digo, né. Então, por exemplo, hoje o refluxo a gente nem priorizou para ter refluxo de biometria e documentoscopia. é só das etapas dos não isentos lá né mas enfim eu concordo eu acho que só resumindo um pouquinho do que a gente falou aqui eu gostei bastante do que o que o Renan trouxe
Essa questão dos agentes, eu acho que a gente poderia ter paralelizado desde o começo, porque realmente, assim, ele tá se saindo super bem, então acho que pra home eu já... Começaria, desde o começo falando que é quando você consegue priorizar teu agente para a home, porque daí a gente consegue não, acho que, não ir na estratégia de...
autosserviço, agente e humano. É um pouquinho do que o Esperanzini tá até provocando Vamos no agente e humano O autosserviço a gente vai disponibilizar? Vai, é o que já tem na experiência lá, os componentes Mas o que a gente vai focar mais é em agente e humano. Então nós aqui focamos mais nesse fluxo de humano, que é o exício que eu falei. O Decker foca ali na parte do agente.
em paralelo depois a gente vai evoluindo no autosserviço, e aí outro ponto que o Renan falou que achei bem legal também, a questão de olhar credit to end, acho que o objetivo tem que estar mais claro desde o começo, então para a Home Equity, qual que é o nosso objetivo?
É credit to end? Então beleza, não é a questão da migração X% estar migrado, é importante também ter esse objetivo. Mas tá mais claro que esse objetivo de conversão é o principal, eu não posso migrar uma arquitetura enquanto eu não tiver conversão boa, senão eu vou impactar a originação.
E aí, então, assim, para finalizar a minha fala aqui, acho que é importante a gente pensar para a Home Ecote, focar na arquitetura, então, assim, a modernização de Home Ecote é uma arquitetura modernizada, que é o que a gente já tem e vai adaptar ali para a home, no que precisar.
E esse foco no agente e no humano também seria isso.
É, esse é o contexto ponto do J-ROM.
Assim, foco no humano, tá? Não na gente. Assim, a gente ainda não enrolotou alto em si. Tem trabalho pra caramba a fazer pra enrolotar 100% uma estrutura de alto. E home é o processo mais manual que existe hoje dentro da Creditas, porque é extremamente complexo lidar com todos os cartórios, sabe? E assim, eu acho que esse é o ponto, a gente precisa saber que essa é uma batalha complexa, sabe? Ou seja, eu vou focar no comercial, sabe?
Eu vou focar em criar ferramentas. Claro, eu não vou replicar o que existe hoje, vou pensar em outras formas de estruturar. Mas se a gente for olhar e querer olhar IA ao mesmo tempo, ah, só vamos lançar se tiver Só vamos lançar esse aqui, se a IAT vai convertir aqui, também o Cintual, a gente vai cair no mesmo problema em home, a gente não vai ser em outro lugar, sabe? E aí home é mais complexo ainda, tá? Então, eu acho que a gente não pode amarrar as duas estratégias, quer seguir com a IAI, cara, segue por conta própria.
Eu vou seguir minha estratégia aqui de migrar processos. se você alcançar a gente, beleza, se não, eu vou seguir minha estratégia aqui, tá? Então, só pra esse ponto de discurso aqui, né? E... E o outro ali sobre migração, na verdade, sempre foi o foco de garantir que a esteira tivesse no mínimo a mesma conversão, isso nunca foi migrar por migrar, sempre foi, tem que ter um mínimo de conversão.
e parado com a esteira antiga, tá? Então isso não é uma novidade, tá? A gente nunca deveria ter baixado a conversão em si, tá? Então isso já era para a requisita de começo. Eu concordo com o Aurélio no ponto da IA, até porque o agente para home, até onde eu sei, ele não está tão maduro quanto está o agente para alto.
Então, acho que o que a gente pode aproveitar aqui de aprendizado é que a gente ficou um tempo nessa indefinição de investe ou não em decófice. Tem várias reuniões, talvez vocês não estavam, Tati e Renan, em CJ2, mas a gente ficou um bom tempo em CJ2 discutindo se ia ter tela de back-office, se não ia, porque o agente não precisa de tela.
A gente passou um bom tempo nessas discussões que hoje já é uma página virada A gente já entendeu o que precisamos Então eu vou nessa linha da Aurélia, eu acho que o agente, talvez, para a Romy não vai estar pronto acho que ele pode iniciar o quanto antes, avançar, isso ia alcançar beleza, mas eu não tiraria o foco do...
de fazer o back-office avançar para atender. Enquanto a questão da credit-to-end... Acho que um aprendizado, talvez minha opinião aqui, tá? Eu acho que vale mais a gente priorizar uma credit to end do que talvez expandir público. A gente focou muito em expandir público no início e se preocupou menos com a credit to end. Ela tava lá, a gente olhava pra ela, mas não olhava com esse foco. O nosso ponteiro que a gente tava perseguindo alucinadamente...
Era expandir público, era ganhar share Só que agora a gente viu que não adianta eu ter, sei lá, capacidade de atender 100% Se eu converto mal Então é algo que tem que... ter um olhar mais constante para a conversão obviamente a gente não pode tirar a abertura de novos públicos mas tem que ser uma atenção um pouco mais dividida e com foco talvez um pouco maior até no ganho de conversão
Boa, concordo, acho que é inverter a ordem, né? Então a gente estava com o objetivo principal de ter novos perfis lá, de ter todo mundo e a Crédit Choeng estava muito secundária, acho que é inverter, a Crédit Choeng é prioritária. e a migração de superfície secundária, né? É, só que eu acho que tem que tratar com duas coisas em paralelo, que, assim, eu acho que nenhuma nem outra é mais...
Vamos garantir que aquela fitting nova que a gente fez, com o vertical igual ali, a gente vai ficar nela dois meses e não vai expandir o uso público. Ou seja, nós vamos continuar fazendo fallback, e esse fallback na estrutura antiga gera mais prejuízo para a gente do que benefício.
Então, às vezes, assim, a gente precisa, ok, garantir um capacete específico para a otimização da conversão, mas a gente precisa ter pessoas na frente construindo o esperfício. Porque se eu não tiver 100% do esperfício, eu não consigo ligar a esteira da...
é, testar. Vou ficar sempre fazendo fallback. E esse fallback mata a gente. Esse fallback mata a conversão, gente. Foi o que a gente veio fazendo agora, né? Então, segundo não, a gente tem parte do time olhando pra I.Q. e parte do time trabalhando nos incrementos de conversão O caminho que a gente está fazendo agora, acho que esse só foi o aprendizado para a gente aplicar em home
Bom, mas pensando em Q4, né, pra home, o foco não vai ser nem credit to end, nem perfil, vai ser colocar de pé o primeiro perfil, acho que vai ser isso. Aí, pensando para ano que vem, aí sim a gente definir essas metas aí de conversão, de perfis, né? Mas acho que tem esse ponto importante que o Aurélio falou, que é vamos ter que romper manualzão, assim, porque...
Vai ser um desafio a gente automatizar tudo, estimular o autosserviço. O Ronaldo estava comigo lá em home, a gente viu o quanto foi difícil a gente... alavancar o autosserviço, a gente cons...
processamento automático, no topo de funil, mas foi um trabalho de mais de um ano, acho, né, Rô? Foi demorado. E tem processos que... que são internos, que não tem como ser um autosserviço Eu comentei com o Maçã ali que eu tenho uma preocupação com a etapa de jurídico que é uma etapa bem complexa Você pegou um pedaço de jurídico aí, não é, Tati? Sim, de Tirar do Pai que Faz, você está falando?
Isso extremamente complexo, é um checklist de documentos, e valida, e pede exceção, e é um processo puramente interno A gente não tem hoje nenhuma mecânica que consegue automatizar isso sem depender de pessoas. E todo perfil, o mais simples possível, vai precisar passar para a CETAP. É, acho que o único que não passaria era o TOPAP, que ele reaproveita, ele esquiva. Ah, tá. Mas todos os outros passam.
É, entrando no top-up agora a gente pode rediscutir, o Marcelo até tinha falado, não vamos bater no martelo que o perfil que a gente vai pegar é o perfil premium, que a gente alinhou isso no inforçam, tá, Rô? Então, vamos voltar pra ver se é esse Premium ou se vai ser o Topápia. Porque eu não queria que fosse o Topápia porque a gente ainda tá nos 500 enroscos aqui, entendeu? Tá subindo. Topápia tem suas complicações. Acho que um outro caminho que dá pra fazer...
Eu tava me levantando aqui com uma seta. Tem como a gente, sei lá, olhar a history inteira e encontrar esse perfil. mais simples, ou, diferente do que a gente fez em alto, a gente leva na esteira nova até certo ponto e deriva para a esteira antiga. Então, sei lá...
Pode ser que a gente encontre um caminho para resolver jurídico aqui, sem morrer maluco Mas vamos dizer que a gente não consiga, a gente passa todas as etapas, chegou na etapa de jurídico, a gente deriva pra esteira antiga E o dito segue por lá. A gente migra parcialmente a esteira, mas já tem clientes passando por uma jornada nova, já traz ganhos, então a Biu estava super interessada em reduzir o tempo para o cliente ver uma proposta.
Acho que se a gente conseguir, talvez, entregar esse topo de jornada Que é onde o cliente preenche mais dados, vê ofertas, depois envia documento A gente conseguir colocar numa estrutura nova, talvez já fosse um entregável interessante Boa! Fechado, gente. Obrigada. Acho que foi suficiente o tempo aqui e aí...
Eu vou gerar um slide aqui com base nessa conversa e aí a gente discute ali o que vai levar para o Sérgio e para o Furkan. A agenda de crédito risco ali tá ativa, você tem pauta pra levar? Tá até anotado lá, eu vi que a Vilca colocou 500 pautas. Eu coloquei uma de top-up, porque eu preciso fechar lá uns pontos de aprovação automática Fechou, só pra saber se mantinha uma hora Pode manter
Eu não lembro, o Fernando falou que entrou, entrou, não entrou? Entrou na semana passada, ali... Acho que foi no final da semana, dá para perguntar para o Fernando para confirmar. Legal, a gente acompanha-se... mudou alguma coisa. É, deveria melhorar. Mas a gente pegou bastante coisa em vistoria, tá, Hulk? O Sniper tá até focado nisso.
Bom, e aí hoje a tarde, no final da tarde, a gente tem a primeira checkpoint da apresentação, né? É, só tá montando aqui ainda. É, acho que a gente tem que elencar esses tópicos, fazer uma atualização do cronograma. e aí para hoje pelo menos a gente consegue ter uma visão do que a gente vai eu também vou colocar aqueles grandes blocos que o que o
o Ricardo pediu, que é basicamente a Tuechts, Homeechts, Seguros, né? Tá, e eu vou criar um slide aqui dessa retrozinha que a gente fez, tá? Perfeito, acho que dá pra pegar uma discussão bem rica aqui do resulto da... É, vou pedir, vou ver o que o Claudio vai gerar aqui, vou usar essa transcrição. Eu acabei de fazer isso de uma outra de insurance que a gente teve ontem, acho que foi bom, tá bom isso.
Hoje você tem algum horário pra gente, pra você me ajudar no material? A reunião com o Mazu que é, deixa eu ver que horas que ele colocou. A gente tem uma agenda, a gente tem uma agenda as duas de refim, desse jeito uso, que talvez não role, tá? Se vocês quiserem olhar isso aí. Ah, pode ser pra mim. Não tem assunto, eu acho, pra refinar ali com esses... Ou se você puder falar agora, eu posso também, eu pulo...
É, agora eu tenho uma outra com maçã ali. 11h30 você pode? Não, vai até meio-dia. Eu consigo no horário do refinamento. De ser jeitoso ali. Eu vou te mandar um, tá bom, vou mandar. Eu vou manter a agenda lá, mas pode ir ignorada então. Tá, eu vou colocar você opcional, Renan, tá? Mas se você quiser, super bem. É, eu vou ver, se eles tiverem alguma dúvida, alguma coisa lá da implementação que a gente tem, eu quero aproveitar aquela agenda ali.
Fechou. Beleza, obrigada, gente. Tchau. Tchau.

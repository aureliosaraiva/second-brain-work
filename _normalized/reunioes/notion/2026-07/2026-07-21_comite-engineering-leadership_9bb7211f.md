---
title: Comitê Engineering Leadership
date: 2026-07-21
datetime_madrid: "2026-07-21 19:02"
datetime_brt: "2026-07-21 14:02"
source: notion-meeting-notes
notion_page_id: 3a4ed3be185b81c3839ac73d9bb7211f
notion_url: "https://app.notion.com/p/3a4ed3be185b81c3839ac73d9bb7211f"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 6264
raw: _raw/reunioes/2026-07-21_comite-engineering-leadership/notion-9bb7211f.md
raw_id: reu-2026-07-21-comite-engineering-leadership
---

# Comitê Engineering Leadership

## Resumo

### Tarefas
- [ ] Todos os times devem migrar para o novo pipeline de CI/CD até 1º de setembro
- [ ] Zanon deve finalizar a autenticação do ambiente de preview após retorno das férias (em aproximadamente 2 semanas)
- [ ] Finalizar trabalho atual da equipe de Loan Funding até final de julho
- [ ] Realizar discovery do projeto Canastra nas próximas duas semanas para definir escopo e estimativas
- [ ] Lideranças de Loan Funding devem estruturar lista de tarefas e ordem de execução até final de julho
- [ ] Margulis alinhará com Érica as questões de data e expectativas do projeto Canastra
- [ ] Trocar ideias com Nubia sobre dinamização da guilda de observabilidade
- [ ] Realizar diagnóstico completo de ferramentas corporativas e contratos (25 ferramentas, 80% do custo)
- [ ] Criar critérios e fluxo de aprovação para contratação de novas ferramentas tecnológicas
- [ ] Estabelecer acordo com Nubia e time de compras para visibilidade de todas as contratações
- [ ] Realizar transição de conhecimento das ferramentas de CorpTools para reduzir dependência de uma única pessoa
- [ ] Coordenar com Igor e Masuki sobre as três frentes de trabalho de IA (agentes autônomos, self-healing, AI loop)
- [ ] Revisar projeto de self-healing com time de produtos na semana seguinte
### Progresso
#### Ambiente de Testes
- Novo pipeline de CI/CD já tem mais de 10 projetos utilizando
- Data de enforcement definida para 1º de setembro - qualquer projeto sem o novo pipeline será bloqueado
- Mudanças já postadas no canal de Prod Technology
- Times de Benefícios e Cartão de Crédito atuando como cobaias do processo
- Plugin de criptografia atualizado em ambiente de stage
- Ambiente de preview ainda pendente de autenticação para estabilização
#### Projeto Canastra
- Várias reuniões realizadas: operacional na quarta-feira, com Érica e Neto (fundador da Canastra) na sexta-feira
- Prazo inicial de final de agosto foi considerado ousado e será renegociado
- Objetivo é trabalhar ainda este ano nas melhorias com Canastra
- Descoberta de problemas estruturais e de processo além da troca de tecnologia
- Canastra (Neto) mencionou expectativa de atraso de apenas 1-2 semanas, mas time acredita que será maior
- Agenda operacional de quarta-feira será pulada para permitir discovery interno
#### Guilda de Observabilidade
- Lançada oficialmente hoje como comunidade/chapter
- 7 pessoas voluntárias já cadastradas, incluindo representantes de Nalu, Core Components e LAS
- Guia de Boas Práticas já publicado
- Canal da guilda criado
- Objetivo: detecção proativa de incidentes, SLOs garantidos, observabilidade como código
- Duas pessoas do time de Foundation (squad de observabilidade) coordenarão encontros recorrentes
#### Gestão de Contratos e Fornecedores
- Diagnóstico iniciado com Nubia e Igor sobre ferramentas corporativas
- Identificados problemas: conhecimento centralizado em uma pessoa, falta de SLAs, licenças não utilizadas
- 25 ferramentas corporativas representam o segundo maior custo (80% do custo nessa categoria)
- Squad de Support Tooling será envolvida para automações
- Exemplo discutido: contratação de CARBICdata por 8 milhões sem avaliação técnica adequada
#### Handover para N1/N2
- 45% do escopo de handover concluído (de 29 processos)
- Aproximadamente 500 horas de trabalho das engenharias já investidas
- Previsão de conclusão até novembro
- Foco em revisar processos e buscar automação
#### Agentes de IA
- Agente autônomo em operação 24/7 criando próprio backlog: resolve problemas de segurança, falhas em log, refactoring, cobertura de testes
- Ainda em fase alfa, rodando em repositórios selecionados
- Orquestrador prioriza automaticamente por criticidade
- Conversa com time de Foundation planejada para otimizar e expandir testes
### Bloqueios
#### Ambiente de Preview
- Falta de autenticação no ambiente de preview impede estabilização da stage
- Desenvolvedores não conseguem usar preview para testes, forçando uso de stage
- Dependente do retorno de Zanon das férias
#### Projeto Canastra
- Expectativas desalinhadas sobre prazos entre Canastra (1-2 semanas de atraso) e Creditas (atraso maior esperado)
- Necessidade de focar no trabalho e recursos necessários, não apenas em datas
- Dependências mútuas entre Canastra e Creditas
- Necessidade de planejamento conjunto com time da Canastra ainda não consolidado
#### Migração de Pipeline
- Alguns times com pushback sobre prazo de 1º de setembro, especialmente com headcount reduzido
- Impacto nos testes do time de nova arquitetura
#### Gestão de Fornecedores
- Conhecimento sobre ferramentas corporativas muito centralizado em uma pessoa
- Falta de SLAs contratuais com fornecedores críticos
- Processos de aquisição acontecem sem revisão de engenharia/arquitetura
- Resistência histórica à criação de fluxo de aprovação (autonomia das áreas)
- Risco de virar gargalo se todas as contratações precisarem passar por revisão detalhada
#### Self-Healing e IA
- Três frentes de trabalho em paralelo (Aurélio, Igor, Masuki) precisam ser coordenadas
- Necessidade de organizar visão unificada do que está sendo desenvolvido
- Trabalho em collections precisa ser compartilhado com outras iniciativas

## Transcrição

O que? Muito provavelmente ele vai me dar uma canetinha para espetar na barriga. Ué, mas por quê? Porque eu tô no grupo de... em que é recomendável, eu tô com sobrepeso, tenho apneia do sono, pressão alta. Aí, isso, o protocolo atual diz isso. esses três fatores igual a canetilha, agora qual ele vai ter que me dizer, mas ele mesmo adiantou que muito provavelmente eu vou ter que ir.
fazer um controle de peso mais agressivo.
Então a gente só vai te convidar para almoçar em lugar FIT. Se isso acontecer realmente, se for assim, provavelmente vocês vão ter só que... lidar com a minha falta de desejo de almoçar, aquilo que eu vim falar. A gente faz dieta junto. Boa tarde. Boa tarde, Ricardo. E aí, Ricardo, tá feliz essa semana?
Estamos felizes, estamos felizes aqui, ainda com as celebrações, mas já tivemos ontem a celebração. Aqui no Sul, a torcida pela Espanha era absurda. Cada vez, cada vez que tinha uma chance ali, porque a gente não é muito com os argentinos, né? Tem uma bicha, uma bicha antiga. Eu ainda não encontrei...
Ninguém que estivesse torcendo pela Argentina, apesar dos argentinos. Também por ter formado o jogo deles, que foi tremendo. Não teve jogo da Argentina, mas enfim... Jogaram a uma coisa diferente do futebol, a outra coisa. Mas já se acabou, se acabou o Mundial.
É, a vida segue.
O Rodrigo, meu noivo, estava falando desde antes de começar a Copa que a Espanha ia ganhar, mas alguma coisa que ele segue aí, que na probabilidade de quem estava jogando melhor, a Espanha ia ganhar. Só que eu achava que ele estava enviesado, porque ele é filho de espanhol, né? Inclusive, ele comprou todo o uniforme da Adidas Espanha para se preparar para os Jogos da Espanha, né? Eu falei enviesado, essa tua visão aí. Não sei se vai ganhar, não.
Valeu, vai ter que comprar outro com mais uma estrelinha. Vai ter que comprar outro, é. Valeu, valeu.
Eu acho que a mais favorita era a França. Mas a Espanha estava entre os 3 ou 4 favoritos para ganhar. Mas eu pensava que ia ganhar a França. Porque os primeiros jogos de Espanha foram um pouco piores, mas fui melhorando jogo após jogo. Vamos a por ele, vamos fazer um comitê mais rápido, temos Tiago, Sanon...
Estão de férias, mas vamos com a renda, o primeiro ponto era o ambiente de testes.
Era só para trazer atualizações, eu, Aurélio, Zanon e Rafael, a gente trocou algumas ideias sobre o tema. os meninos que acabaram andando mais com essa frente. Aí, Aurélio, não sei se você quer trazer atualizações. A Aurélio já fez algumas mudanças, já postou ali no canal de Prod Tecnology pra galera começar...
a se adaptar a uma alteração da esteira de CACD como um primeiro passo, aí meu objetivo de trazer aqui era até reforçar com os demais, reforçar a mensagem com o time de vocês também. sobre isso e qual que é o direcionamento e aí também falei para o Zaca que é o manager de benefícios e cartão de crédito
conectar com os meninos, para ir trazendo feedback sobre o que eles trouxeram de sugestão da implementação. Então, no dia a dia, tá funcionando, não tá? A gente ser um pouco cobaia ali, porque tanto Benefícios quanto Cartão de Crédito usam muitas plataformas, são times bastante impactados por essa questão de concorrência de ambiente.
Mas deixa a Aurélia explicar um pouquinho aí também o que ele tocou.
do dia 1º de setembro a gente vai bloquear qualquer projeto que não tiver utilizando o novo pipeline, isso vai garantir que todos os times trabalhem da mesma forma, isso não só melhora a parte do ambiente de teste, como melhora o... o processo de inerção também, porque o time todo mundo sabe exatamente qual que é o pipeline, qual que é o CS de padrão em qualquer projeto, então não tem que reaprender a cada novo projeto, isso já está aplicando, a gente já tem um pouco mais de 10 projetos utilizando o meu pipeline.
E agora os times estão fazendo a migração e já tem data de import. O segundo ponto é o ambiente de preview, que a gente precisa ajustar ainda a parte de autenticação, porque hoje a gente não tem autenticação no ambiente de preview, e isso impede a gente de estabilizar a stage, porque o desenvolvedor não consegue utilizar o ambiente de preview para testar.
Logo, a única alternativa é a Station, então hoje eu não consigo bloquear o time e dizer assim, olha, os testes dos pernas de vocês é exclusivamente em ambiente de previsão. Não consigo fazer isso hoje porque eu geriria um problema aí para a Foundation, né, porque não funciona a infraestrutura ainda, tá?
Esse ponto específico tá com o Xanon, tá? E ele, assim que ele voltar de férias, né, que é daqui a umas duas semanas aí, não sei menos, ele deve finalizar essa parte da autenticação do Bench Preview e a gente consegue descravar essa outra parte, tá? Aí sim a gente começa a entrar numa terceira fase, que aí é conscientização, treinamento do time de engenharia, né, pra estabilizar o Bench do Stage.
ok ok duas perguntinhas tem alguma mudança tem alguma ver com essa que o pessoal hoje pegou lá em stage e estava tentando contornar Essa lei é parte, porque envolve a gente atualizar o plugin criptografia do WP com uma nova versão, e ter que atualizar o conv também, então a gente teve que criar uma nova versão do plugin, colocamos ela em ambiente de stage,
é porque a gente precisa voltar esse processo e esse mesmo plugin que vai ser utilizado também no ambiente de preview. Então assim, se os times não resolveram o ambiente de testes o ambiente de preview tampouco vai funcionar. O pessoal estava correndo ali para...
para se adequar às mudanças lá, parece que teve algum impacto ali para os testes do time da nova arquitetura. Aliás, até comentar né, a data do enforcement gerou ali um pouco de... pushback do meu time, eu estou negociando com eles, mas não, a gente tem que ir nessa direção, vamos planejar direito, vamos tentar distribuir o esforço até o final de agosto, se não me engano.
Esse ou setembro? Início de setembro, primeiro de setembro Exato, mas o pessoal estava questionando um pouco a data, se a gente não foi apertado demais para os times se adequarem Especialmente aqueles que estão com o headcount reduzido.
dificuldade aí, tá? A gente pode passar uma lista dos repositórios aqui, eu coloco a IA e ela vai abrir o PR automaticamente em todos os projetos por aí, tá? Eu só não coloco isso aí porque...
senão a gente vai abrir... eu vou abrir 100 PRs, né, e aí é um pouco complexo pra gerenciar, mas assim, se tiver alguns projetos mais críticos ali, a gente consegue abrir e forçar tudo, tá? Não, e eu falei pra eles a importância disso, a gente tava reforçando a importância da gente se planejar e fazer isso de uma maneira diluída nesse tempo que a gente tem, não deixar pra última hora e...
Mas só pra compartilhar aqui o feedback que eu recebi desse insta.
Ok, perfeito. Então, o objetivo é impulsar a todos os times nas próximas semanas para estar listos para começo de setembro. todos os squads fazendo uso do pipeline dessa maneira, não é? Ok, ok, perfeito, não é?
Ok, Canastra, falamos de fazer um update esta semana, um pouco sobre a conversa que já tivemos na semana passada.
Primeiro a gente teve uma conversa, bom, tem duas agendas com a Canastra acontecendo, deixa eu voltar, tem uma agenda mais operacional fantástica e tem uma agenda de semanal sexta-feira com a Érica, que ela organiza para repassar o que está acontecendo com ela.
Rolou uma agenda operacional na quarta-feira, eu entrei perdida, saí mais perdida do que eu entrei, aí chamei a Aurélia, o Mário Lulis e as lideranças do time e falei, gente, vamos tentar entender alguma coisa aqui do que tá acontecendo. E aí a gente repassou todo o plano que a gente tinha falado. Foi importante sinalizar para o Margulhos que a gente vai fazer o maior dos nossos esforços, mas a gente tem uma preocupação.
de correr muito para fazer uma troca de tecnologia e não resolver problemas estruturais e de processo também que também depende dele, a estruturação desses processos, de entender o as-is e como é que funciona esse to-be nessa mudança O Margolis estruturou essa visão do to be, a gente alinhou com ele a questão de data, né, de tipo, Margolis, final de agosto, a gente tá começando a entender a demanda agora.
final de agosto é ousado para não dizer o mínimo, né? O que ele trouxe é que essa data estava vindo da Érica, que ele ia alinhar com a Érica isso e que ele não via problema da gente ter uma outra data desde que a gente trabalha este ano para fazer as melhorias com a canasta, tá? Então o que que a gente ficou de Itiúdu?
O time que a gente vai reorganizar para rever o Roadmap e acabar absorvendo isso tem um trabalho importante e que também o Marcos e a Erika estão dependendo disso. precisa ser finalizada até o final desse mês. Então, a gente falou, o time finaliza o que está fazendo até o final do mês, não dá pra gente parar abruptamente ali. Enquanto isso, a gente anda com o nosso Discovery.
que é essa semana aqui e mais a próxima, entende o escopo, a ordem das coisas, dá a estimativa, começo de agosto o time começa a entrar no formato de trabalho. Até perguntei para o Marguilis se ele queria que eu ajudasse na conversa com a Erika para alinhar essas questões e ele falou que não precisava, que ele mesmo conversaria. Ok, o único que temos que alinhar também com o time da própria canastra.
o esforço de trabalho que fazer, as pessoas que precisamos de parte deles participando no projeto e ter um planejamento conjunto. A gente falou na reunião de sexta-feira com a Erick e com a Canastra, estava o Neto, que é um dos fundadores lá também, pelo que eu entendi.
E aí a gente até falou que essa semana agora que a gente tá, a gente vai pular a agenda operacional de quarta, não faz sentido essa agenda porque a gente tá trabalhando em... entender algumas coisas do nosso lado, para a gente revisitar esse road map. O ponto do Neto foi que ele não está tão preocupado em atrasar algumas coisas.
Porque ele entende que o que eles estão fazendo lá é algo estrutural, não só pra acreditas e que é importante pra eles. O que eu senti que a gente ainda precisa melhorar nessa questão da comunicação é que na conversa com o Margulis, eu vou conversar com a Erick e etc e tal.
Na conversa com a Canastro, o Neto falou Ah, coisa de uma semana, duas de atraso E eu pensando assim, nossa, vai ser bem mais Só que como eu não tenho informação do que mais a gente tá falando de atraso Eu falei, não vou trazer essa polêmica agora deixa eu ter mais certeza do esforço, aí eu abro a polêmica quando for o momento, tá? E o Aurélio apoiou aí em todas as conversas, não sei se você quer complementar, Aurélio.
A expectativa deles é de, ah não, atrasar uma semana, né? De eles, quem são eles? O Akalasta, né? Akalasta. Akalasta, acho que a gente vai atrasar. O problema é sempre focar na data, a data é o resultado final, temos que focar no trabalho que temos que fazer.
e os recursos que precisamos estar trabalhando, do lado nosso, do lado deles. Vindo tudo isso junto, dá uma data e um output. Então, para gerenciar isso, eu evitaria de começar a falar com nada, deixar isso para o final. Vamos falar do trabalho que temos que fazer.
Qual é o esforço conjunto, qual é o time que precisamos ter envolvido, quantas semanas de trabalho isso vai tomar, se já está em outubro ou novembro. Tendrá que ser, ou podemos tratar de acelerar, podemos falar de ter mais recursos dedicados ou trabalho que temos que fazer.
Sim, e é isso que a gente está direcionando, até o final desse mês as lideranças daquela frente lá de Loan Funding estão entendendo a demanda para a gente estruturar né, PM, o Rodrigo que é o Manager e etc. E a gente tem uma noção de lista de tarefas, uma ordem que elas precisam acontecer, e aí um pouco do esforço de cada coisa.
Ok, perfeito. Vamos continuar. Podemos ver um update em duas semanas ou assim para ver um pouco quando vocês forem ter esse planejamento, para... Tenho um pouco de visibilidade sobre isso. Perfeito. Lançamento, guilda observabilidade. Que guilda? Eu não conheço essa palavra, desculpem.
na realidade é como se fosse uma comunidade, então assim, a gente lançou hoje oficialmente uma guilda, então assim Na prática, duas pessoas do time de foundation, que são da squad de observabilidade, eles passam ali a fazer esse modelo de encontros recorrentes, engajando ali alguns representantes das engenharias.
para compartilhar conhecimento, entender quais os pontos que a gente efetivamente precisa apoiar. A gente tem um ponto importante que o tempo de detecção de incidentes, né, ele está muito alto ainda. A gente ainda depende de usuários, dos tripulantes reportando o problema, a gente não tem padronização, tem bastante dificuldade de trabalhar os dados ali.
Então, a Guilda ela vem pra gente conseguir escalar esse conhecimento, mentorar ali, né, e fazer com que as engenharias se apropriem disso pra gente conseguir trabalhar nesse padrão. A gente já fez um Guia de Boas Práticas, já publicou, o canal da Guilda tá no ar. A gente já tem sete pessoas voluntárias ali.
E, Nalu, Core Components e LAS tem dois representantes, tá? Teve mais uma pessoa de um dos teus times que se colocou disponível também. E a gente vai ter encontros recorrentes para conseguir direcionar, fazer esse trabalho aqui de mentoria e eles escalarem isso dentro dos times, tá?
Então, o objetivo ali é conseguir ter uma detecção proativa dos incidentes, os STLOs garantidos ali nas aplicações críticas, transformar a observabilidade como código, tendo algo padronizado, versionável ali. Então, foi lançado hoje. E agora a gente vai fazer um acompanhamento. Então um dos times da ANALU ali, duas pessoas e mais uma no lançamento pediu para participar, tá? Ok, perfeito. É o conceito de chapter, em outros casos, falando de chapter.
Exato, mas é um tema que a gente tem uma ferramenta extremamente potente, a gente hoje não usa a ferramenta da melhor maneira que a gente poderia explorar, a gente está falando de capacitar N1, N2 para que a gente consiga absorver todo esse conhecimento das engenharias, mas a gente tem que pensar nos incidentes, a resolução dos problemas e observabilidade à base.
Então, hoje a gente precisa fazer esse trabalho de disseminar ali. Então, já iniciou, foi lançado hoje, tá? Ok, perfeito. Esse é um ponto. O outro assunto... E aí, esse conceito de chapter... Eu acho que vocês sabem que no mundo de Business Process, Analytics, lançamos o chapter com Nubia dois meses atrás.
Eu tive bastantes conversas com Nubia sobre a definição do chapter, tipo de iniciativas para engajar os tripulantes, etc. Não sei se em algum momento... Ele quer falar um pouco com o Núbia para compartilhar ideias. É sempre o desafio mesmo, como dinamizar a comunidade a partir de se passar ou para que esteja viva e realmente a coisa funcionar.
Isso é um incentivo aqui, porque hoje se a gente olhar, todas as aplicações estão no Datadog, mas não tem monitoria, ou a monitoria não é tão assertiva, então tem um trabalho que a gente precisa conseguir escalar. mas precisa partir de um ponto, né? Mas eu vou trocar com ela sim. Falando em Nubia, o segundo assunto é, eu chamei a Nubia e o Igor ali para a gente conversar sobre alguns temas que a gente tem muita oportunidade, então falando aqui especificamente do processo de contratos, né, fornecedores ali.
A gente teve dois casos na semana passada, onde ferramentas ali pararam, uma delas foi o GESPLAN, e a gente foi contatar, né, o primeiro ponto é, a gente tem uma pessoa dentro do time de Corpus Clus, que é só essa pessoa que conhece determinadas ferramentas, então o conhecimento tá muito centralizado.
É um estefe que faz um trabalho de sustentação ali num escopo relativamente grande, mas só ele conhece. Então a gente começou uma transição de conhecimento para tirar essa dependência. Esse é o primeiro ponto. O segundo ponto é, de todas essas ferramentas corporativas que a gente tem, a gente tá explorando elas da melhor maneira? A gente precisa ter todas elas? Será que os problemas que a gente precisa resolver, a gente não poderia ter outros caminhos aqui?
Da maioria delas a gente tem contratos, mas a gente não tem SLA, a gente não tem ali às vezes uma otimização inclusive ali de custos, tem pessoas com licenças que não estão usando, então assim, tem uma oportunidade aqui de a gente conseguir se aprofundar
e fazer um trabalho aqui, primeiro um diagnóstico e aí fazer o plano de ação. Aqui, a Squad de Support Tooling, que está dentro do time de operações, ela tem uma missão de automatizar essas coisas, de entender os problemas e prover essa solução. Então, acho que o trabalho aqui combinado é fazer esse diagnóstico, ter esse mapa, olhando ferramentas corporativas, que é o nosso segundo maior custo, né, então ali tem 25 ferramentas e 80% do custo tá ali.
E aí a gente conseguir fazer uma gestão, uma governança em cima disso e usar o time de suport tooling para conseguir fazer essas automações. Pelo que a gente está se aprofundando em CorpTools, tem muito espaço ali para a gente mudar a forma que a gente trabalha.
Porque hoje eu tenho as pessoas ali com uma demanda altíssima em mais de 26 aplicações e cada vez, gente, se descobre uma coisa. Ontem de noite, ah, mas tem uma automaçãozinha aqui que parou que a gente precisa para o processo financeiro. Então essas coisas, elas estão de conhecimento de algumas pessoas, não tem um fluxo caro e talvez a gente esteja, por não parar para olhar isso e buscar um outro caminho, a gente tem pessoas que tem que ficar sustentando ali, detém conhecimento, gera relação de dependência e custo.
Então, o combinado ali na prática é um diagnóstico, a gente vai levantar essas informações, vai ver as possibilidades ali e vai remodelar esse fluxo de ponto a ponto. Uma coisa que a Nubia trouxe, tá, que culturalmente no passado... tentou-se implementar esse fluxo com direcionamentos mesmo, do tipo, ó, se você vai adquirir um software a gente precisa entender pra quê, a gente precisa fazer uma avaliação, e isso precisa passar aqui pelo time
e tinha uma resistência, muito por conta de que se queria ter uma autonomia ali das áreas para fazer aquisição. Só que, como eu falei com a Nubia, a gente precisa primeiro alinhar isso, trazer uma visão do problema, de como que a gente quer resolver, do benefício que é isso.
E aí, parti para escalar isso entre os times, né? Então, eu queria compartilhar um pouquinho com vocês das conversas que a gente tem tido e do que a gente vai fazer agora aqui de ações.
que está sendo contratado, ele vai integrar com as nossas plataformas, o nosso ecossistema no mercado internacional, tinha uma revisão mínima dos anões, para olhar em termos da arquitetura, para saber se aquela ferramenta faz sentido dentro do nosso ecossistema ou se não tem outra solução interna para dela.
Só que entra nesse mesmo ponto que você comentou, teve muita resistência pelo processo, querendo testar rápido e contrata rápido e coloca em produção. Depois a gente vê se faz sentido. E a gente tem um efeito disso que a gente acaba... Oh, não. Desculpa. Pode ficar aqui. Não, não.
Sim, primeiro o Nalu, você estava primeiro.
Não, e eu só ia trazer um exemplo, que a gente tava falando hoje, e que eu ainda não sei também como resolver, mas pra compartilhar. não é nem só fornecedor de tecnologia. Hoje eu estava falando para o Aurélio e para os meus diretos sobre a questão de um fornecedor que é um birô.
que é a CARBICdata. Resumindo, produto novo de top-up com novo formato de CCB mãe, a gente não pode cobrar uma tarifa chamada tarifa de cadastro. A tarifa de cadastro é uma receita importante para o produto do lado da BU, então as pessoas avaliaram que a gente tinha que cobrar uma outra tarifa que regularmente a gente...
ponto de vista legal a gente pudesse cobrar, vamos cobrar a tal da TAG, Tarifa de Avaliação de Garantia. E aí o pessoal definiu, vamos contratar a... Carbig data pra isso, eles têm uma base etc e tal. E aí eu tava falando, acho que foram 8 milhões nessa negociação aí, dessa base, pra comprar uma base full.
E aí eu tava conversando com a Aurélia e com os meninos do meu time hoje sobre isso, só dando um spoiler pra eles que a gente vai ter que ser envolvido na solução e tal. E eles assim, pô, mas será que é mais barato a base full? ou a gente plugar na API, porque ficar mantendo base full também tem seu custo, tem o lado de dados, etc. Então tem várias coisas que no final tem um impacto por não passar por uma visão de tecnologia.
Mas que, ao mesmo tempo, assim, nós não somos muitos pra dar vazão a todos os pedidos Então a gente acaba virando um gargalo se tudo tem que passar por nós E aí é uma conta que eu não sei como é que fecha também. É que vocês podem discriminar o que revisam e o que não revisam, né? Em milho e briso, se a demanda de revisar é muito grande, vocês não têm pessoas suficientes para revisar em profundidade, etc.
Mas você pode fazer um primeiro triagem de o que pode ser realmente relevante para garantir que todas as coisas relevantes são revisadas. Talvez a mitade das coisas não são revisadas, talvez mais. Ou pior, quando você não sabe o que não está revisando, porque nunca chegou. Isso é o que temos que tratar de evitar. E isso vai afetar o meu comentário. Eu acho que temos dois mundos, um mundo que falou Aurelio, que são...
ferramentas que conectam com os nossos sistemas operacionais. Nesse caso, para mim, como o Aurélio falou, é um tema crítico de arquitetura de sistemas. Não é um tema de se o fornecedor é certo. ou não, contrato, custo, não, não, é um tema de arquitetura mesma, então sempre desde engenharia deveríamos revisar isso.
E, sim, isso pode fazer devagar um pouco as coisas, mas eu acho que é um pouco inevitável, não? Outra coisa, outro mundo diferente é... ferramentas corporativas que não conectam com o nosso sistema operacional. Aí podemos ser um pouco mais laxos, mas eu trataria sempre de poder fazer um contraste rápido.
Como mínimo de ter a informação, de novo, igual tem coisas que não temos tempo de revisar ou que não tenham relevância, mas ter a informação de que isso está acontecendo, ter o canal. E depois temos que ter a capacidade de não ficar o gargalo em nós mesmos, fazendo essa discriminação de algumas coisas que vamos deixar passar.
É o comentário que eu ia fazer quando eu me conheci, atravessando a Nalu, é que essa pressa de fechar o contrato acaba tendo alguns outros efeitos. Tem muitos desses fornecedores que são importantes. o nosso sistema operacional, que a gente não tem um SLO previsto em contrato, nem algum tipo de compensação quando essa falha, esse SLO...
falha sabe então acho que é esse é um outro ponto importante para a gente revisar até no nosso negociação compras e legal ali pra gente tentar pelo menos quando a gente identificar um fornecedor que entra no nosso caminho crítico, tá próximo dele, que a gente tenha um pouco mais de recursos, né, no contrato ali a nosso favor.
Acho que respondendo a tua pergunta, Nalu, foi uma das primeiras preocupações, porque não adianta a gente remodelar um fluxo que engargalha indecisão de pessoas. E não dá pra gente tratar tudo da mesma forma. Eu tenho que entender o que é crítico, que fornecedores já podem ser...
pré-aprovados, digamos assim, algumas características, então isso a gente precisa definir. Eu acho que o ponto que o Aurélio trouxe, essa questão da arquitetura, Aurélio, a gente também mapeou. porque a área não tem conhecimento nenhum do que aquilo impacta, não impacta e a gente só fica sabendo depois de que já foi adquirido não tem SLO, não tem SLA e inclusive muitas vezes é ah, você pode sustentar, você pode nos ajudar num problema que nem tem conhecimento da ferramenta.
E aí o que a gente quer é criar critérios, olhar para o fluxo ali, como que a gente pode realmente otimizar e desvincular isso de ter tanta dependência das pessoas. Vai pra Analu só aquilo que já foi muito bem filtrado. Porque são muitas etapas e muitas áreas. Não adianta agora a gente fazer o fluxo e acabar centralizando muito em algumas pessoas só. É tirar o máximo que a gente pode ali.
de filtro e vai mesmo para tomada de decisão aquilo que realmente é bem crítico né aí último ponto a Nubia falou muito de poxa naquele momento né a gente teve resistência O que eu falei para ela é, eu entendo que agora a gente está no momento, a gente está olhando para a eficiência, a gente está olhando para transformar a forma que a gente trabalha, o processo. Então, agora é o time para a gente conseguir fazer isso mesmo, tá?
não interessa, isso eu preciso investigar o que está acontecendo, porque hoje, muitas vezes, a gente é pego de surpresa. Mas se eu tivesse pegando no canal, com o que tá ali, e eu pudesse dar uma olhada de vez em quando, eu coloco até o próprio Cloud pra me avisar, né? Olha, me chama e me avisa se tiver alguma coisa estranha aqui, tá? Isso já resolveria uma parte do problema, tá?
E sobre... softwares de fornecedores conectando ao nosso ecossistema, eu não vejo que é um problema só de de compras, tá? Pra mim eu vejo uma falha do processo na engenharia, né? Porque a gente muitas vezes não é avisado. O time que vai integrar aquela ferramenta, eles não comunicam às vezes.
Tipo, não passa por um processo. Eles já estão criando uma nova aplicação, já estão plugando, já estão fazendo... Então, assim, já tem falha no próprio processo da engenharia, também. O que poderia estar sendo alertado antes. Sim, para mim, em resumo, o objetivo é ganhar visibilidade.
Ter visibilidade de todas as contratações de ferramentas tecnológicas, já sejam corporativas, já sejam dentro da arquitetura, ter essa visibilidade. Isso é mais importante, porque depois, como falou o Aurélio, podemos olhar ou não, profundizar ou não, mas se já temos essa visibilidade de tudo o que está acontecendo, já é um primeiro passo importante.
E para atingir isso, a melhor ferramenta é ultimado compras, porque tudo acaba em compras. e ninguém vai contratar por sua conta, vamos, isso seria já mais problemático. Então, temos que combinar um acordo com Nubia e com Enrique, com o time de compras, para garantir que por qualquer canal...
que vocês possam definir, o que me imagino é podermos ter visibilidade dessas compras. Já me imagino, sim, isso sempre temos que falar. Eu tinha o meu cartão lá, eu tinha o cartão da Acreditas e isso aí é quanto a mim.
Não posso reclamar muito, não posso julgar muito, mas o fato gente é compartilhar com vocês contar com apoio porque aí a gente vai ter que ir conversando ali engajando mesmo fazendo um combinado antes e garantir que as lideranças também passe para os demais líderes e para time para a gente blindar no início.
e colocar isso aí nos trilhos, tá? podem definir se é uma compra que te impacta no mundo de engenharia ou não, se é o caso que te impacte no mundo de engenharia, ter um canal para dar visibilidade disso, simplesmente. E a partir daí, dependendo do âmbito, cada um de vocês pode revisar, ou não, ou aprofundizar, ou não aprofundizar.
Então, com relação a isso, pode contar que estamos alinhados, beleza? Compartilhar aqui um pouquinho. E contratos, né, Nalu? A gente sabe da dor que é para conseguir ter visão de contrato, inclusive o contrato físico, para poder revisar. Então, para a gente conseguir ali ter esses contatos centralizados, a gente ter visão do todo, né?
Uma época que tinha uma pessoa de compras, que os contratos todos da Acreditas ficavam no Google Drive dela. Aí a pessoa saiu da creditas, ninguém encontrava metade dos contratos da empresa, foi uma loucura. Sim, o tema dos contratos agora com as ferramentas da IA é muito melhor, não?
facilmente revisar o cumprimento, incumplimento, se TSLA ou TSLA, vamos automatizar muito todo esse trabalho, então deveríamos aproveitar isso. Boa, beleza, é isso que pensamos por hoje, algum outro tema?
Milhares, mas não que a gente vai compartilhar todos aqui.
Milhares, milhares de temas, mas daqui o que faz mais sentido é mais importante agora esses aqui.
ele cria seu próprio backlog, então ele resolve problemas de segurança, falha em log, refactor na aplicação, melhoria na cobertura de testes, está funcionando, ele mesmo cria o backlog, ele mesmo executa, ele mesmo revisa... Está correndo 24 por 70, então.
24 por 7, só 24 por 7 porque precisa da aprovação nossa ainda pra fazer o match, porque eu ainda tô revisando, tô validando, por exemplo, qual que é o output desses agentes, mas... O resultado tem sido surpreendente aí, tá? Muito legais. E essa semana tem uma conversa com o time de Foundation, inclusive, para a gente otimizar algumas outras frentes aí, expandir um pouquinho mais os testes, né? Que é consumir log, por exemplo, do Datadog automaticamente sobre problema de falha de segurança, abrir uma isha automaticamente e tentar resolver automaticamente esse processo.
Então só compartilhando algumas iniciativas. Não foi feito para feature, foi feito para manutenção da aplicação. Está trabalhando sobre todos os repos? Não, tem alguns repositórios ainda que estão selecionados no projeto. porque se não abre um monte de PR e eu não consigo visualizar o outro. Porque tá em alfa ainda, né? Não dá pra escalar ainda. Mas já é promissor, já é. E como priorizar...
um tema de segurança versus um tema de um teste que não foi feito porque temos coisas de diferente natureza, não?
um orquestrador, né? E ele analisa as iscas que estão abertas, a criticidade dentro delas. Então, se ela for um item de alta prioridade de segurança, ela passa na frente de refactor ou de cobertura de teste. Tem uma ordem já de priorização. Ok, ok. Interessante.
Eu acho, Aurélio, que desconecta com a frente do Igor ali, que ele tá puxando de self-healing também. Certo, sim. Era isso que você falava, mas você me derriou aqui. E aí o que eu tenho conversado com o Igor, é que assim, a gente estruturou algumas coisas em collections, Data tá avançando com algumas coisas, aí parece que recentemente ele pegou mais algum time que tá avançando com algumas coisas.
E eu acho que isso é até bom, porque a gente não faz sequencialmente as coisas que vão acabar nos levando a muito tempo de fazer uma coisa porque a gente tá... Tocando em um time para ser cobaia de fazer tudo, né? Mas, por outro lado, acho que é legal a gente organizar uma visão de tudo isso que está andando em paralelo.
e a gente plugando coisas que um time tá avançando no outro. Então, hoje eu tenho revisão interior sobre o que a gente tá fazendo em collections pra puxar algumas pessoas do time do Maçã, da Fá, você Aurélio e etc. Provavelmente no final dessa semana, semana que vem.
justamente pra gente mostrar o que a gente tá fazendo em collections e tentar começar a ajudar o Igor a puxar isso. Na semana que vem a gente tem essa agenda aqui com o time de produtos também, talvez fosse uma pauta. A gente, na semana que vem, trazer um pouco dessa visão do self-healing e a gente se apoiar em organizar, né?
Eu acho que o processo dele... Mas é uma progressão. Deveria, deveria. Aqui o self-healing... O que a gente estava falando? Desculpa a hora. Eu estava falando para o Igor, o que a gente está fazendo não é self-healing ainda, nos times. Mas a gente tem que ter em mente que até o final do ano a gente precisa fazer self-healing. Então, tem entradas, tem bases de conhecimento e tem outputs.
Uma entrada são cards do Gira, outra entrada vai ser análise em cima do que está acontecendo no DataDog, outra análise... Então, várias coisas vão ser input para a gente descobrir que tem problemas. Cada tipo de problema, etc, vai ter suas bases de conhecimento para tentar resolver. E cada uma dessas coisas vai ter o seu output. Então, a gente falar de self-healing só em cima do que o Igor está tratando hoje com o time...
Vai deixar muito superficial a conversa. A gente tem que pegar isso que você tá fazendo e trazer. Porque você já tá mais avançado do que a gente tá nas conversas com os times, entendeu? Mas é importante. porque assim seu projeto não iria rolar.
está acontecendo, eu consigo pegar isso e fazer com que o meu agente execute e faça o processo de revisão e execução automaticamente. Realmente, né? É um input do processo, né? ter um ponto sobre isso. Temos três trabalhos um pouco em paralelo, o trabalho que o Aurélio comentou, o trabalho de Igor com essa ideia de self-healing, embora ainda não estão aí, mas já se avisou.
E logo esse conceito de AI loop, estávamos começando a aviar, a fazer algum teste em um programa de modernização de arquitetura, estava Masuki. vendo onde poderia ser um bom caso para ter agentes trabalhando de forma recursiva É um caso diferente, mas, no final do dia, os três...
que vão ao mesmo conceito, que é ter agentes operando 24 por 7, resolvendo vagas ou desenvolvendo futures, etc. em termos aprendizados comuns, então, se podemos, não sei, talvez Aurélio pode coordenar com Igor e com Masuki, e ter um pouco avisado dos seus três frentes de trabalho.
Frente de você ou frente de Igor, de Seu Filho, que está olhando Masuki como caso de teste para AI Loop, podemos ter uma conversa sobre os três casos e ver um pouco como coordenarem.
Eu ia comentar que eu tive essa conversa com o Igor também, porque eu acho que tanto o loop quanto o conceito de self-healing são duas coisas muito próximas e muito aplicáveis dentro do... Especialmente quando a gente pluga isso, e eu já vi algumas outras empresas no mercado fazendo experimentos e tendo bons resultados, plugando isso no Datadog, para mostrar análise.
por amostragem do Datadog, identificação até de situações que ainda não são um problema mas, sei lá, de repente é uma análise que... identificou uma progressiva degradação em um serviço, e isso já se é sinalizado antes de se tornar uma quebra. E aí, realmente, o Igor, ele estava muito mais voltado no Vamos pegar os tickets que estão abertos pra N1
E vamos tentar fazer a automação a partir desses tickets, eu acho que é bastante válido também como ponto de partida Mas deveria ser uma coisa muito rápida e superficial e a gente deveria perseguir essa coisa um pouco mais envolvida na automação É, eu tô na etapa final, né? Então, assim...
acho que a gente precisa jogar lá. Exato.
Boa, um último comentário que eu esqueci de falar, para compartilhar aqui, dentro do escopo que foi definido de handover das engenharias ali para N1 e N2, a gente conseguiu chegar em 45% do escopo do handover ali dos processos, tá? Então, a gente revisitou o que precisa fazer ali dentro dos 29 processos que tem
e a gente conseguiu chegar em 45% e agora a gente viu uma previsão ali para a gente até novembro conseguir fechar esse escopo de handover, tá? Desse trabalho realizado até agora, uma estimativa foi de aproximadamente 500 horas de trabalho das engenharias, então...
Vou compartilhar ali no nosso canal do Comitê mais informações, tá? Mas acredito que agora a gente conseguiu engrenar no processo de fazer, né? A gente pegou alguns processos mais complexos, outros são um pouco mais simples. mas o que tá buscando se fazer já é revisar o processo e buscar automação em cima disso até para também não gerar dependência de pessoas e operações para isso então assim só para trazer um pouquinho de números aqui do que já foi feito, tá?
Perfeito, perfeito. Pesamos aqui então.
Boa semana. Obrigada, pessoal. Boa semana. Tchau, tchau.
Peraí, deixa eu ver...

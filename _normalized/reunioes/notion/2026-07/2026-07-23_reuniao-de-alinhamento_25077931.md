---
title: Reunião de Alinhamento ‣
date: 2026-07-23
datetime_madrid: "2026-07-23 16:46"
datetime_brt: "2026-07-23 11:46"
source: notion-meeting-notes
notion_page_id: 3a6ed3be185b802fa8a7fe0725077931
notion_url: "https://app.notion.com/p/3a6ed3be185b802fa8a7fe0725077931"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [Débitos veiculares, IA & Agentes, MCP]
people: []
has_summary: true
has_transcript: true
transcript_words: 3319
raw: _raw/reunioes/2026-07-23_reuniao-de-alinhamento/notion-25077931.md
raw_id: reu-2026-07-23-reuniao-de-alinhamento
---

# Reunião de Alinhamento ‣

## Resumo

### Tarefas
- [ ] Reunião com André Paliello e Vícius na semana que vem para alinhar sobre débitos veiculares e propor inner sourcing no Crivo
- [ ] Conversa com Zanon (após retorno de férias) sobre infraestrutura para POCs e experimentação mais estruturada
- [ ] Abrir documento da apresentação do monstro de arquitetura
- [ ] Combinar material com Gabi sobre aceleração rumo a mais elegibilidade
- [ ] Marcar conversa com Igor sobre self-healing e integração com Datadog
### Progresso
- **Agilidade em decisões**: Discussão sobre necessidade de ser mais ágil nas decisões, estabelecer time boxes, chegar com propostas prontas e tomar decisões com informação parcial
- **Débitos veiculares**: Decisão de implementar solução temporária por fora do Crivo, mesmo com custo extra, e depois migrar para dentro da política quando viável
- **Agente de consideração (POC)**: Desenvolvimento de protótipo de agente com memória, dois MCPs (cálculo de parcela e FIPE via DuckDB/parquet), com front-end React e back-end Python/FastAPI
- **KTLEO e self-healing**: Conversa com "mocelinho" sobre iniciativa de automação com Igor, proposta de integrar com Datadog para monitoramento de logs e resolução automática de bugs
- **Move Brasil**: Participação no projeto que o Toca está começando a tocar, ainda patinando no papel
- **Calibrações**: Momento de calibrações está tomando tempo, impactando preparação para reuniões
### Bloqueios
- **Gargalo com Políticas**: Time de Políticas mencionado como gargalo, gerando frustração
- **Complexidade do Crivo**: Ferramenta é arcaica e difícil de modificar, requer treinamento específico e pessoas com experiência de banco
- **Inner sourcing no Crivo**: Proposta tem baixa probabilidade de sucesso devido à complexidade da ferramenta ("chances de bola de neve no inferno")
- **Prioridades conflitantes**: Menção a "nós temos outras prioridades" como bloqueio
- **Modernização de collections**: Segundo Lua, sincronização de dados é mais cabeluda do que parecia à primeira vista
- **Infraestrutura para POCs**: Falta de maneira estruturada para fazer deploy de experimentações em ambiente interno

## Transcrição

Ele comentou que ele puxou você para bater o voto de Minerva. em usar decisões assistidas para o comercial ali, temporariamente e tal. Falei, cara, pra mim esse é o caminho mesmo. Tipo, a gente tem uma solução rápida que a gente já consiga colocar as pessoas em contato com o problema.
E, eventualmente, adiantar o nosso lado e, eventualmente, antecipar discussões para a solução definitiva, isso vai fazer diferença. tempo. Então, eu tava forçando muito a mão ali pra gente ser mais ágil em decisões, né? E eu tava falando pra ele, pô, a gente tem que...
Botar time box nas nossas discussões, chegar, eu acho que a ideia é quando a gente tiver outras pessoas envolvidas e a gente chegar na discussão com uma proposta e discutir a proposta. Olha, a proposta que viabiliza o nosso negócio é a gente fazer de tal maneira. E aí é discutir a proposta, não discutir... A menos que a pessoa chegue com um bloco e a gente avalie que realmente é um bloco...
para o caminho que a gente está propondo, a gente redescute uma solução diferente. Se não, vamos debater a solução, o que a gente precisa para viabilizar aquela solução e vamos em frente, a gente tem que se acostumar. a tomar decisões com informação parcial hoje em dia, ainda mais no ritmo que a gente está querendo colocar E aí ele estava falando ali da...
da conversa que você teve com ele, e eu falei, olha, e assim, e na ausência do Aurélio, se ele estiver num período de férias... Já aconteceu no passado, ele chegou e perguntou o que aconteceu enquanto eu estive fora. Eu comentei, a gente tomou uma decisão aqui que eu pedi para todo mundo reforçar a ideia dos domínios.
Você vai ter que fazer um negócio dentro da edição da LAP, vai ser na edição da LAP, não vai ser dentro da edição assistida. Depois alinhei com você, naquele tópico a gente... bateu ali estava coerente eu a visão dos dois se não tivesse depois a gente ajustava mas assim não vamos esperando as coisas e vamos fazer
Eu marquei uma reunião com o André Paliello Vícius na semana que vem E eu tava vendo ali... Primeiro que eu ia alinhar com ele essa questão da... do que a gente já fez ali com os débitos veiculares, né? Mas, cara, beleza que o CRIVU consulta os débitos veiculares, talvez o CRIVU seja, pode até ser que seja a melhor solução fazer isso por dentro da política.
Mas, por enquanto, a gente vai fazer por fora e depois a gente vê como é que a gente coloca no lugar certo. Mesmo que isso dê um custo extra pra gente temporário, né? E aí eu puxei ele pra falar um pouco, eu falei, olha André, eu tô sendo mais duro, eu tô fazendo uma série de coisas nessa direção.
E até uma coisa que a gente estava debatendo ali, porque a senhora falou que em alguma reunião ela falou que ela tinha um gargalo com a Políticas e ele ficou revoltado. Não, nós não somos gargalos, não sei o que dizer.
Tive que participar também daquela do Move Brasil, que o Toca tá começando a tocar, com perdão do trocadilho não intencional. Mas ele ainda tá meio que patinando ali no papel, né? Ele tá novo no papel, então tô tendo que participar pra dar umas coisas pra ele.
e aí eu tive que sair no meio, mas é essa do... eu ouvi essa do... nós temos outras prioridades e aí um dos pontos que eu tava debatendo ali com o Ronaldo, que a gente já tinha levantado e eu vou puxar com o André É, da gente fazer, da possibilidade da gente fazer, é, abrir aspas, inner sourcing, fecha aspas no Clio.
ver qual que é a receptividade deles e que condições a gente poderia destacar alguém para prender ali as políticas e fazer as propostas para serem validadas pelo time deles. É, esse aí é jogar água fria, tá, mas esse difícil, tá, pra você ter uma ideia
Eu fiz treinamento da Crivo, tá? Desculpa. Eu fiz treinamento da Crivo, tá? Eu tive que ir até a empresa da Crivo em São Paulo para fazer o treinamento. mas não é uma tarefa tão simples mexer. As pessoas que a gente contratou para mexer em política vieram, contrataram de banco, que já trabalharam com um crivo para poder entender como é que mexe na ferramenta. Caramba! Não, a ferramenta é bem arcaica, tá?
pense em uma função mais arcaica do que a própria função Podemos tentar, mas assim, eu acho que a recebidade vai ser ruim, e a capacidade de alguém modificar alguma política lá, eu acho que é baixíssimo. Bom, de qualquer forma, no mínimo, isso vai servir para indicar ali a nossa...
A nossa percepção ali de que a gente tem um... da importância disso ao ponto de dizer que eu estou disposto a alocar esforço para ajudar ele a destravar a agenda dele, né? Ele, no mínimo, assim, se não servir como uma coisa que a gente realmente possa fazer, como caminho tecnicamente viável, serve como uma indicação ali de uma forma velada de pressão também.
Eu vou continuar fazendo esse papo no nosso... Não, eu acho que vale para fazer uma pressão ali, mas só para...
É igual, tem uma linguagem de programação que eu acho, eu não tenho certeza absoluta mas eu acho que é uma dessas linguagens que se chama de mock language, né? Tipo whitespace, você já viu whitespace? Não, eu não vi essa não É uma linguagem de programação que você usa só tabs e espaços Você abre o arquivo e nada Mas assim, com tabs e espaços você consegue...
O Hello World, tem um Hello World feito e interpretado e executado, tinha uma que chamava assim. Já ouvi falar assim, mas não sabia o nome da linguagem. É uma white space. E tem uma que chama Snowball, que eles falam que a chance da linguagem sobreviver era igual a de uma bola de neve no inferno.
Igual a Jason Nobol, ele deve ter alguma zoeira com o Cobol provavelmente, é antigo. E aí eu lembrei disso que você falou que é pra baixar as expectativas, que as chances disso dar certo são as mesmas da bolinha de neve lá no... Ah, mesmo na bola de neve no inferno O pessoal aqui, eu tava vendo no Instagram lá, o pessoal de Nápoles, um chefe de cozinha quebrou um ovo numa pedra lá e...
E ele depois voltou e falou, vamos ver quanto tempo ele demora pra cozinhar, sensação de 50 graus, né? Aí o ovo não só tava cozinhando, como ele tava fazendo bolinha, assim, sabe? Em cima de uma pedra ao ar livre. Estou vendo você aí com o problema no ar-condicionado e o ventiladorzinho ligado no fundo. Está ali na mesma atitude.
Não resolveu. Não resolveu. A sorte é que segunda-feira eu vou para o Brasil.
Pois é, né? Eu vou pro Brasil e vou me salvar aí por 40 dias, porque a única alternativa é trocar o ar-condicionado.
E o problema é que é uma constelada central No alto do prédio e quero ver como é que tu vai fazer isso Caramba, então assim, é um problema do condomínio, não é só seu Não, não, não, não é que eu queria dizer
Parece que sou só eu e eu tenho que brigar com o proprietário pra ele trocar essa porra do negócio aqui. Porque parece que pode sair uns 3 mil euros de troca. 3.000 euros é uma grana. É muito dinheiro. Pera que eu entendi. Vai ter que pegar autorização da prefeitura.
Vou mandar o engenheiro verificar aqui, pegar a autorização para trocar, porque a tubulação mudou, então tem que refazer a tubulação, desagostinar tudo novo com isso daqui. É... pela altura onde tá, talvez tem que chamar o Vintaste pra poder suspender o negócio. Caramba! Então, é...
E aí e é bom pelo menos assim deu ruim numa época
Boa, boa entre aspas, porque você vai passar 40 dias sem resolver isso, tudo bem que você vai passar 40 dias longe desse calor extrema, mas... Sim, mas provavelmente eu vou passar 40 dias...
Você viu... eu mandei lá o... você chegou a ver a brincadeirinha que eu tava fazendo lá do agente de... de consideração? do... eu não consegui ir pra ele, cara eu taquei ele pra... meu tio do lixo pra ver, tá? Depois de dar uma olhadinha, eu peguei o mesmo design do Mazuki, mas eu fiz uma implementação de agente um pouquinho mais sofisticada, com memória, com...
não tem skills e sub-agentes, é só um system prompt lá eu comecei a colocar algumas coisinhas e fiz dois MCPs nele, um de... besta de cálculo ali de parcela para poder ter uma brincadeira um pouquinho mais parecida com a realidade. Aí assim, uma das coisas que ele leva em conta no cálculo da parcela é o seu primeiro nome, né?
É 1% mais 0,1 vezes o ordinal da primeira letra do nome Então você tem 1,1% de juros, eu tenho 1,6%
O meu começa com 9, inclusive, então eu tô bom na sua regra, e aí eu fiz uma, eu implementei um MCP da FIP também. Então, eu achei um cara lá no Hugging Face que fez uma exportação de toda a base da Fipe em parquet. E eu bati, eu fiz uma... bati lá com alguma amostragem e tava certo, né? Aí eu peguei e carreguei esse parquê...
É, botei o DuckDB lá como biblioteca lá no Python lá que faz a query direto no parquet expus com o MCP e ele já estava fazendo lá, tipo, se você falar um... Ah, eu tenho um... O Onix 2020, ele pega por similaridade, ele faz fuzz pra tentar encontrar o carro, e já... Aí eu botei uma regra meio besta, é 20% da renda que a pessoa declara como...
prestação máxima, e 80% do valor do bem declarado lá como teto de empréstimo, né? E comecei a fazer umas perguntas, coloquei lá uns direcionamentos pra ele sugerir, compor renda... se a pessoa reclamar, se ele tentar ajustar prazo, rudimentarzinho até funciona, por uma coisa que foi feita ali...
E sei lá, em duas horas diluídas ao longo do dia, ficou bem bacana. Botei até um WebSocket ali mandando eventos de debugging pra... pra tela pra você ver o que que ele tá salvando na memória só que óbvio que sim é nada disso está persistido né tudo em memória mas já ficou o cara me divertir horrores fazendo isso eu acho que
Assim, como eu separei o front-end dele, que é uma aplicação React, do back-end que eu fiz usando Python, né, usando Fast.js e... e outras coisas, até daria para ir plugando em coisas de verdade ali e evoluir a partir dessa arquitetura, mas eu não vou fazer uma...
Uma afirmação tão ousada assim.
Meu é o máximo, eu vou talisar um pouco pra eu dar uma olhada ali, vou dar uma olhada com o carro.
depois sim seria uma coisa que eu acho que a gente deveria tentar resolver de uma maneira mais oficial esse tipo de de prova de conceito, de lab, será que a gente teria uma maneira simplificada de fazer um deploy numa máquina interna, um Spot Instance que, sabe, alguma coisa bem barata para a gente poder...
de uma maneira mais estruturada e terá em cima dessas coisas, sem... Eu copiei o código para o meu circuitãozinho que está lá na Digital Ocean, como não usava nada da Creditas mesmo. E tá rodando lá, mas seria legal fazer esse tipo de coisa num ambiente interno nosso, né? No GitHub daqui
eu vou puxar o próximo dia porque hoje hoje dá para criar repositório né e aí sobe da possível esteja e sair com o documento É relaxamento de proteção, né? Eu vou dar uma cutucada no Zanon assim que ele voltar de férias, que ele tá semana fora. Semana que vem vou...
Perguntar como é que a gente poderia fazer e, de repente, estabelecer um padrão. E se ninguém acessar durante tanto tempo o negócio cai, sabe? Deixar um negócio, assim, bem temporário mesmo e barato. para esse tipo de experimentação mais estruturada.
É isso cara, hoje eu não consegui me preparar muito pra trazer coisas aqui pra gente debater por conta do momento ali de calibrações, tá tomando um tempo lascado.
para viajar. Eu vou abrir hoje o documento da apresentação do monstro de arquitetura. que é também por conta desse monte de agenda de people eu não consegui começar antes mas eu já dei um toque na lua ela disse que tinha algumas coisas a reportar parece que a
A modernização de collections e a sincronização de dados lá, que era um problema, parece que é mais, segundo ela, é mais cabeluda do que parecia à primeira vista. É bom, acho que é um bom tema para trazer e aqui do nosso lado o plano e como a gente está executando essa...
Essa aceleração rumo a mais elegibilidade e mais gente caindo na nova esteira. Então acho que eu vou trazer um material e combinar com a Gabi. sobre isso, que eu acho que é o ponto de Doura que a gente ainda não conseguiu começar a escalar e aí deixar outra outra ponta ali para Analu.
É isso, só pra você saber também.
boa é outra coisa que eu queria falar com você tava deixando escapar é eu também tinha desde que o mocelinho saiu da minha da minha asa aqui, eu tinha mantido com ele uma recorrência mensal ali, meio de remorso, né? Eu tava tendo um acompanhamento próximo, não sei o que, e tal...
Vamos deixar uma coisa mais espaçada, mas fazia tempo que a gente não tinha uma conversa, ontem a gente conversou e eu falei, o que você tá fazendo e tal? Ele estava falando da iniciativa que ele estava ajudando a puxar sobre KTLEO, junto do Igor. Eu já tinha puxado com o Igor, que eu acho que essas automações, elas seriam muito úteis ali em KTLEO.
A gente deveria plugar de alguma maneira no Datadog ou em outras fontes mais automáticas, que você até comentou que seria uma nova entrada de dados dentro do agente que você está fazendo. Por isso até que depois eu mandei numa thread lá, respondendo naquela thread que o Ricardo perguntou o que a gente precisava para expandir.
a gente não deveria escolher alguma dentro de home ou alto e tivesse num time de KTLO pra gente unir essas duas pontas, sabe? Tentar provocar um pouco mais nessa direção.
E aí já marca uma conversa com o Igor né, porque eu preciso entender o que que eles estão fazendo lá, o self-healing que eles estão fazendo e tudo mais né, porque é... Eu acho que o modelo não está eficaz o suficiente para pegar coisas mágicas do Gira e resolver, sabe por quê? Porque o agente precisa saber exatamente qual é o repositório e os impulsos dos problemas.
executar, porque ele roda em repositório. Então, eu preciso olhar ali, tá? O que tá rolando, né? Eu crio um modelo também aqui de distribuição do agente, eu consigo replicar ele em vários repositórios, tipo, a partir de um clique, né? Ah, que legal! Como é que você fez o integrado com o GitHub, com os hooks, alguma coisa assim?
Dentro do repositório do projeto eu tenho um workflow que dispara manualmente Lá eu tenho uma lista de repositório que ele sincroniza Então ele pega todo o template e vai comitando todos os repositórios e replicando o workflow Eu tenho que copiar os arquivos base em todos os repositórios. Saquei. E aí, entendo que o seu agente tem um propósito muito claro, que seria, imagino, observabilidade, documentação, é o tipo de coisa que ele pode fazer, segurança, né?
que ele pode fazer com um contexto suficiente do próprio projeto Isso, ele pega do próprio projeto, o que ele faz? Ele analisa...
A cobertura de teste é refactor, ou seja, código duplicado ou melhoria no código.
dependência desatualizada. Tá, então ele é pra 4. Aí uma quinta que eu vou colocar é analisar... Quando eu voltar de férias, eu vou conectar com o Datadog e aí a ideia é monitorar os logs do Datadog em busca de erros e isso sem push de entrada para resolver bug.
Então, era esse o ponto que eu tava querendo propor pra ele, justamente isso, porque assim, eu vi numa conferência, num evento que eu fui Eu vi uma empresa, não me lembro se foi a Cicobi, falando que eles estavam fazendo exatamente isso e eles estavam tendo resultados legais O que eles estavam fazendo? Eles estavam pegando amostragens do Datadog
e olhando naquelas amostras, procurando erros, time-outs e coisas assim, então assim, e aí das duas uma, ou eles já automatizavam, iam fazer uma análise para ver o... Se de repente era um serviço, o lance era mais devops deles, né? Se tinha um serviço e precisava, por exemplo, reiniciar um serviço, aí o Treco já reiniciava.
e monitorava eventuais degradações, então eu tinha uma certa memória do tipo ah, eu tô vendo que esse serviço aqui tá respondendo 20% mais lento do que na semana passada Ele tinha algumas inteligenciazinhas a mais que ele ia pegando pela amostragem e eles estavam evoluindo isso, né? Foi, pô, é uma coisa que a gente deveria perseguir.
Então, eu acho que no self-healing, esse talvez fosse o ponto de mais convergência porque o que o Igor tá desenhando, eu acho que é importante também, mas eu acho que é... É um pouco mais complexo de ser escalável e útil é pegar o ticket do N1 e tentar resolver.
ele não resolve bug, tipo, o que que ele faz? ele faz o pastel que era o termo que eu dava ontem, assim, tipo, ele pega um ticket e faz o pastel ele chama de depois, faz o que tem que fazer, verificar ali mas assim, ele não resolve bug, ele não vai lá e cria uma feature que tá faltando porque aquilo gerou um ticket, né?
é um pouco diferente, né? eu tenho que pegar aquilo ali e transformar aquilo ali numa ideia de beleza, como é que agora eu evito que isso volte a acontecer sei E para você ver os momentos de sorte, hoje eu tenho um evento externo que eu vou participar à noite lá de IA, o AGI Club do EFURG.
E tinha um pessoal querendo, que o Manoel Lemos lá do nosso board empurrou para a gente conhecer, que é de águia de voz. E aí eu chamei os Andoná, eu não estou tão envolvido diretamente nisso, eu chamei umas pessoas e calhou de ser hoje a reunião. Tinha marcado o almoço também, que os caras queriam um contato físico, né? Marcar o almoço. Aí ontem eu vi uma notícia lá, hoje a rede do escritório tá em manutenção.
Puts, que merda, não vai dar pra ser, não vai dar pra trabalhar no escritório hoje e ir direto pro evento que geralmente é mais perto, né? Quer dizer, o iFood faz em diferentes lugares, assim, uma vez já foi no Acreditas... Outra vez foi no Google e tal. Aí eu não tinha olhado até agora há pouco onde que é o evento hoje. Aí eu olhei lá no Rocha Verá, do lado da Acreditas.
Vai ter que ter duas horas de trem pra ir até lá, só porque hoje eu poderia ter otimizado meu dia, mas justo hoje teve uma manutenção na rede de escritório até as 18 horas. ai ai merda cara eu vou precisar sei lá resolver com a criança bora vai lá Vamos lá, tchau, tchau.
Eu tô pronto.

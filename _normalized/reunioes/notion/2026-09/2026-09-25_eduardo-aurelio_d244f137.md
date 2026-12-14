---
title: Eduardo / Aurélio
date: 2026-09-25
datetime_madrid: "2026-09-25 13:30"
datetime_brt: "2026-09-25 08:30"
source: notion-meeting-notes
notion_page_id: 3e6ed3be185b8191be60fe2bd244f137
notion_url: "https://app.notion.com/p/3e6ed3be185b8191be60fe2bd244f137"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5157
raw: _raw/reunioes/2026-09-25_eduardo-aurelio/notion-d244f137.md
raw_id: reu-2026-09-25-eduardo-aurelio
---

# Eduardo / Aurélio

## Resumo

### Tarefas
- [ ] Dar feedback estruturado para Daniel sobre os problemas do Harness, incluindo evidências e exemplos concretos
- [ ] Montar desenho de arquitetura para solução de gestão de portfólio com componentes internos da Creditas (não genérico)
- [ ] Preparar material para agenda com Sérgio e Ricardo sobre gestão de portfólio (dia 6)
### Progresso
#### Bug no Kubernetes resolvido com ajuda de agente IA
- Descoberto typo no manifesto Kubernetes que impedia pod de longa duração (3 horas) de completar
- Problema afetava catálogo overview há um mês
- Agente IA ajudou a investigar e identificar o problema, que seria difícil de diagnosticar manualmente
#### Discussão sobre Harness (ferramenta de desenvolvimento)
- Harness está enfrentando resistência: demora muito para executar tarefas (15 minutos para abrir PR vs 3 minutos com skills próprias)
- Gasta muitos tokens e tem consenso de problemas de performance
- Limitações técnicas: não funciona com múltiplos repositórios simultâneos, bloqueia commits não feitos pelo próprio Harness
- Artigo do Akita sugere que excesso de otimização com frameworks (GraphLoop, Harness) pode estar prejudicando ao invés de ajudar - modelos avançados como Opus podem não precisar dessas estruturas
#### Projeto de gestão de portfólio centralizada
- Analu pediu alinhamento sobre iniciativa para criar processo centralizado de gestão de ativos
- Agenda prevista para dia 6 com Sérgio e possivelmente Ricardo
- Objetivo: analisar base inteira de contratos e ativos diariamente, respondendo perguntas sobre propensão a pagamento, elegibilidade para reestruturação, processos de retomada, etc.
- Solução precisará de camada de inteligência com modelos de data science, motor de decisão, e ferramentas como Databricks
### Bloqueios
#### Acesso a dados
- Dificuldade crônica de acessar dados na Creditas - não existe catálogo centralizado onde times de DS possam consultar informações
- Problema relacionado à necessidade de melhorar semântica dos dados
- Fragmentação de dados dificulta análises (dados duplicados, locais diversos, Data Lake)
#### Definições técnicas para portfólio
- Dúvida se toda lógica será baseada em modelos de DS ou se haverá motor de regras misto
- Preocupação que depender só de modelos pode criar gargalo pior que motor atual (modelos demandam treino, configuração, rollout vs motor que é mais ágil)
- Falta definir onde centralizar resultados das análises para consumo tanto analítico quanto transacional
- Necessidade de processos batch diários e também capacidade de reanálise incremental/real-time
#### Questões organizacionais
- Falta de responsável único por gestão de portfólio cross-build, tanto em negócio quanto em engenharia
- Sérgio quer solução específica para Creditas, não desenhos genéricos
- Ranço da liderança com palavra "motor" devido a problemas históricos

## Transcrição

E aí, tudo bem?
Encontrei um bug no playset aqui, estava...
eu não resolvi aquilo. Tem um typo no manifesto que o Cleiton Itagera, que até então nunca precisou ser verificado. Existe uma propriedade lá dentro do manifesto que ele diz assim que o pode não pode ser interrompido arbitrariamente pelo tempo que ele está executando.
como, por exemplo, pod de cron e de walker, né? E aí tá com o typo lá, e a propriedade não é lida, de certa forma. Aí um dos pods aqui do catálogo overview, que ele demora três horas para varrer todo o repositório e coletar as informações. E aí ele estava morrendo, simplesmente interrompido no meio do processo.
E aí, cara, eu não teria descoberto esse negócio aqui se não fosse o agente investigando porque que o negócio tá quebrando. Muito bom. É aquele problema que vai demorar semanas pra descobrir. Não, você manda pra descobrir, porque você tem que pegar o log dos eventos do POD pra entender o que aconteceu, e aí depois você tem que inferir que o POD não poderia ser derrubado.
ser interrompido arbitrariamente, aí até você lembrar, não, existe uma propriedade que deveria controlar esse negócio, cara, você conseguir fazer esse nível de correlação é absurdamente complexo, principalmente se você não está no dia a dia do desenvolvimento do cobernete.
Mas vamos lá, quando ele aplicar o fixe aqui, vamos ver se ele vai resolver. Na verdade dois fixes, um fixe pontual e um fixe impedindo que ele encontre o bug no clicker.
Acho que não deve ter tido um caso que um pode de processo assim, né, rodasse por tanto tempo. É, então, é... Enquanto não rolar o problema, pode até ter tido, mas deve ter rolado tão pontualmente alguns casos que meio que passou batido em investigar a causa raiz, é mais fácil mandá-la executar novamente. O ponto é que eu estou há um mês já com um pódio do catálogo de revista com problema.
Parado já, né? Então assim, começou a somar dor pra mim, né? E eu tava achando que o problema era, tipo, o meu agente fazendo alteração ali, né? E ele quebrou o pote, né? Quebrou a minha aplicação, né?
E aí? Falei demais de bom dia, hein?
Ontem no fim da tarde eu tava lendo lá o artigo que você mandou sobre o Harness lá do Akita É muito bom, cara, e faz bicicleta, eu não sei pra mim, é... Cara, eu não gostei de nada disso. Não, eu tenho usado praticamente quase nada, tem disque, estrutura de loupe, cara, o Opus por si só tá criando todo o plano e garante que o negócio vai até o final com...
com perfeição. Esses modelos mais avançados eles conseguem trabalhar bem sem tanta organização assim. Não sei se pode ser um problema se daqui a um tempo a gente for imitado em relação a modelos melhores, mas normalmente quando eu testo, usar um framework pronto,
Os resultados não mudam muito e demora bem mais, assim, o processo como um todo, né?
eles vão ficar mais baratos ainda, né? E aí o que acontece? Os modelos que são top de linha agora, que é o Opus, né? Cara, eles vão ser o modelo barato da manhã. Então vai vir outro modelo mais caro, mais potente, no caso o Fable, né, e vai baratear o Opus. E a gente vai usar o Opus no dia a dia como se fosse o Sony, sabe? E o Sony vai virar tipo um Haiku daqui a algum tempo.
Então é meio que natural o processo de evolução, de não ter que fazer um downgrade de modelo, sabe? Na minha visão. Eu acho que a gente só vai subir a capacidade de modelo.
É, e já tinha um pessoal meio assim, com essa ferramenta do Harness, e agora tem um pessoal que tá querendo mais ranço por meio que... está sendo obrigada a usar, sabe? Tem gente reclamando. Esse urso já pegou? Sim. O pessoal mais reclama é que demora demais as atividades.
E gasta muito toque. É meio que consenso, assim.
não posso, não posso negar. Tipo, eu tava, resolvi, faz tempo que eu não uso o Harness, né? E aí, desde a semana passada, eu comecei a, é, eu não usei o Harness em si, tá? Eu usei só a etapa final, que é a Brick Pack. Ou seja, eu fiz toda a alteração sem o Harnes, e na hora que mandaram abrir o PR, eu pedi pra ele abrir o PR. Mas demorava muito pra fazer, 15 minutos pra abrir o PR.
Isso, até mais, tipo, eu também, eu tô tentando usar pelo menos pra abrir o pé, porque aí fica as marcações ali, mas claramente uma coisa que, do jeito que eu rodava aqui com as minhas skills... E abrir em 3 minutos? Demora 10, 12, 15... Tipo, não faz sentido. Não, cara, é muito grande. E aí, cara, eu encontrei outro problema ali. Pelo menos, tipo, no meu caso de uso, sabe? Às vezes eu tô numa sessão, né?
E essa sessão, ela está trabalhando em 10 repositórios ao mesmo tempo, tá? Então, assim, eu tenho, cara, eu tenho 10 projetos clonados, né? E ele vai mudando de workspace, né, automaticamente, né? Só que aí o hardware não sabe lidar com isso. Tipo, o PRD só sabe abrir para o único projeto que ele abriu de repositório, sabe? Aí ele não consegue abrir o PRD de mais.
Aí força o modelo a abrir o PR por fora, fora do pano. Enquanto a minha skill de abrir PR, ela consegue abrir o PR em qualquer repositório. Mesmo trabalhando com dez repositórios ao mesmo tempo. Tem dois agentes separados lá, um agente é só pra escrever a descrição do TR, e aí um outro agente acho que é pra, sei lá, pra...
lidar com as tags, sei lá, um negócio assim tem várias coisas ali, cara tem verificação se tem IA ou não Aí, a abertura do PR bloqueia, por exemplo, se o commit não foi comitado pelo hardness. Se o commit não foi comitado pelo hardness, ele tenta fazer um force push na bridge. E aí ele é barrado. Volta e me acontece comigo o tempo todo aqui. Porque é o mesmo processo, ele vai lá, ele vai comitando, né?
E aí eu abro só o PR no final, né? E aí ele diz que... ele tem que fazer um amende nos commits e por causa que não tem a marcação do Harness então ele não consegue abrir o PR porque os commits não foram feitos pelo Harness. O que eu acho bem, eu achei bem bosta esse paracetamide. É, se eles quiserem impor a marcação que fique registrado que os comics não forem gerados, tudo bem, mas impedir assim eu acho ruim.
Porque aí o que que acontece? Aí eu preferi voltar a usar a minha skill e parar de usar o harden deles.
Eu vou conversar com o Daniel sobre isso mais que nunca Mas eu sei que o feedback tem que ser mais estruturado, né? Então, esses casos do tipo, algo está demorando muito, né? Acho que tem que compartilhar já com alguma evidência, um exemplo e tal. Pra não ficar só essa coisa do pessoal tá usando, não tá gostando, mas a gente não tá melhorando também.
isso, por isso que o time ali do Daniel tem que ter muito cuidado na forma que ele vai receber esse feedback porque o pessoal já tá um pouco com esse com essa visão, e aí se eles forem, sabe, não forem tão acolhedores e a gente fala, ah não, se tá usando a sensação certa, será que é muito bom
porque o pessoal já não tá sentindo a vontade de dar feedback eu tô tentando incentivar assim ou talvez a gente tenha que começar a dar o feedback ali né meio que pra dar um exemplo Então, eu vou, na verdade, eu vou fazer isso, né, eu vou dar um feedback aqui, né, pro Daniel, né.
e que eu vou pegando e coletando as informações do PopEg de vários locais, mas o ideal é que as pessoas mandem feedback, porque se não vai ficar só o negócio, parece que eu que só aqui tô... que tô... não sei o que é, achando problema, né? E eu participei das memórias deles ali, né? E aí, inclusive, eu mandei o artigo do Akita... Assim, eu não mandei o artigo do Akita, tá? Mas eu trouxe uma reflexão pra ele no seguinte, que é aquela só...
Tem várias pessoas na comunidade, desenvolvimento cênico, que estão chegando com a conclusão de que o excesso de otimização com GraphLoop, GraphUnit.li, Harnum.li, qualquer coisa do gênero ali. SpecDriveDesign, qualquer coisa assim, isso aí está inchando o processo e fazendo com que o...
se tornando desnecessário, que assim, que os modelos mais novos que a gente tem em fronteira, cara, faz todo o trabalho que essas ferramentas fazem aí sem precisar de uma única skill adicional. Eu sei, eu falei pra ele, cara, dá uma pesquisada, se aprofunda esse ponto aí, pra gente ver se a gente não tá fazendo excesso de otimização no harness, né, e piorando as coisas, porque assim, às vezes, cara, o harness não tá ruim, tá bom, sabe?
Só que eu acho que tentar injetar um monte de controle dentro dele, a gente vai piorar, sabe? Porque eu vou querer fazer o excesso de otimização.
Beleza, mas vamos lá, vamos falar do outro ali, porque o tempo é curto e vocês sabem que sai de férias hoje. Bom, mas você não... só pra fechar, você não acha que tem uma teoria conspiratória de que o... Valeu, valeu.
Aí é de boa instalar, igual na França, que você é socialmente criticado por estar matando o meio ambiente instalando ar-condicionado. O Gui me criticou por isso aí, me criticou por eu ter cobrado o ar-condicionado pra trocar a proprietária. Mas... porque dá trabalho pra caramba, os caras já estão aqui em casa há dois dias, e vai vim segunda-feira eu terminar o negócio, porque é o ar-condicionado central, tem que mudar a situação, porque tá lá no alto do prédio...
terraça, né? E aí tem que, enfim, cara, dá trabalho. Então, só pra fechar o Harnes ali, você não acha que tem uma teoria, pode ter uma teoria conspiratória? que um dos desejos de ter um Harness bem implementado é justamente para facilitar o ciclo de desenvolvimento 100 pessoas totalmente, sabe, uma vez que ele esteja validado
Ah, não, isso é certeza, tá? Isso não é uma teoria, tá? Isso não é uma teoria, mas é assim E eu já falei, cara, o Harness não funciona pro Agente Loop Tipo o zelador lá, ele poderia ter querido que eu injetasse o hardware dentro do zelador, não funciona lá dentro, é outra arquitetura, o hardware tá assim, ele foi feito por cloud, cloud code.
né, e ali eu tô usando o open hands e a magic rock, eu vou tá chutando, não funciona, né, e só que por si só, né, o próprio... Mesmo que a gente não dê pra usar o Harleys dentro do zelador, que um dia vai ser promovido a engenheiro, tá? Todo o aprendizado de skills, de coisas, eu consigo portar depois para o zelador. Não é plug-and-play, como a gente faz na instalação do plug-in. Mas, teoricamente, todo o processo dá para ser feito ali.
Cara, o potencial é altíssimo, eu vou planejando agora instalar um zelador em pelo menos 100 repositórios principais de agredidos. E, claro, você manda abrir uma issue automaticamente para fazer upgrade da versão do Java em todos os projetos. e todos eles vão trabalhar de forma independente, abrindo processo até a abertura do PL. E alguns projetos, dependendo dele, ele vai fazer o merge, revisar e fazer o deploy automático.
Uma única pessoa. Olha o potencial, sabe? E eu não tô falando nesse momento só ainda de manutenção, né? e de fazer algumas conexões. Mas a partir do momento que a gente ganha maturidade no processo do vinho, tranquilamente o processo consegue criar físicos.
Então, só pra fechar esse ponto aqui, mas assim, não é uma teoria não, tá? Assim, claro, ninguém tá falando que a gente vai sair, não vai querer ter dois devs aqui, sabe? Mas a questão é que talvez eu não precise de uma equipe de...
A gente vai precisar de pessoas sérias pra poder fechar esse negócio. Pessoas que consigam tomar decisões, sem depender de negócios, sem depender de engenharia. Esse é o ponto-chave.
Bom, sobre o assunto lá de portfólio, a Analu pediu só para te alinhar e te introduzir no tema. Mas acho que é um assunto antigo, sobre a gente de fato criar algum processo para fazer a gestão dos nossos ativos de uma forma centralizada, hoje a gente não tem isso.
E aí tá tendo umas conversas com os Andoná, com o Lucas também ali apresentando a parte de alto. E, pelo que entendi, na semana que vem a gente vai ter alguma agenda com o Sérgio, talvez com o Ricardo, para falar de novo sobre esse assunto e talvez compartilhar ali alguma visão.
de solução a alto nível, o pessoal é sempre muito ansioso por ter algum desenho de arquitetura a alto nível, né, tipo, é... Antes de qualquer coisa, antes de responder as dúvidas, os pessoal já quer ver o desenho Aí tem esse documento que tá lá no canal Temporário, que acho que ele fala um pouco sobre...
é o que o pessoal tá esperando é legal aqui essa parte aqui ó dos cadê os modelos porque aqui mais ou menos dá para você pensar em os casos de uso né Então, de alguma forma, a gente teria que ter um processo estruturado, sei lá, talvez diário, alguma coisa assim, né, que a gente tem que analisar a nossa base inteira e aí, para todos os nossos contratos e ativos, a gente tem que saber responder várias perguntas, como qual que é a propensão desse cliente pagar o contrato, estima de cliência
os processos de reestruturação, o que é elegível ou não, a parte de processos de retomada e recuperação e tudo mais. documento é bom, acho que ele dá uma visão alto nível e ontem também o Caio aqui nesse canal ele compartilhou esse desenho e talvez o que vai precisar levar e conversar nessa agenda é alguma coisa alto nível tipo isso aqui sabe do tipo
Aqui em cima a gente tem um monte de dados, aqui na Creditas, e o que vai ter que ser construído é justamente essa camada de inteligência, né, e aí vai ter modelos de data science no meio, vai ter algum motor de decisão, vai ter... Sei lá, vai usar o Databricks, vai usar alguma coisa assim pra gente conseguir popularizar isso. E é isso, acho que no fim, fazer essa gestão de forma unificada, acho que depois isso tem que ficar disponível em um mesmo lugar, eu entendo, né?
para depois, de fato, tomar as decisões, né, que acho que é o que ele apresentou como a camada 3 aqui uma vez que eu já fiz essa análise e tenho as respostas do que a gente vai fazer, com qual ferramenta e tudo mais Mas é isso assim, tá bem no começo as discussões, mas a Nalu tá bem preocupada pra evoluir esse assunto, pra levar algum desenho, alguma coisa assim pra...
para essa agenda dia 6, acho que não é nem nessa semana, é na outra, né? É, eu acho que é no dia que passa, né? É.
Mas elas são tão tigras...
Falta desenho? O que está perdendo que a gente não precisa fazer de fato assim? Bom, a ideia era que a gente fizesse um desenho de arquitetura a alto nível de como funcionaria essa solução, né? Aquele desenho que o Caio compartilhou, ele é bem abstrato assim, ele não tá ligado muito a componentes, ele tá só separando entre dados, inteligência e depois a comunicação.
Mas assim, eu também não sei ainda algumas respostas, né, porque hoje quando a gente fala de processos de análise em lote, a gente é muito unha que não acreditas pra isso, né. Então, recentemente, a gente precisava evoluir ali o fluxo de pré-aprovado de top-up, que a versão da esteira legada, de alto, era uma query no rebash.
que tinha uma aplicação que manda um software e faz um cache. Na época, foram feitas várias conversas com a Deita para a Deita construir uma solução. para fazer processamentos de base em lote e aí eles passaram, na época, uma estimativa gigante de tipo dois quartos e aí foi rejeitado.
E aí lá pro começo do ano foi construído um fluxo novo que usa uma ferramenta da Amazon, que é o SageMaker Basicamente ali você consegue rodar um Jupyter Notebook, né, então você... Roda um monte de queries ali e você consegue integrar com outros componentes da AWS, né? Você pode gerar um evento, event build, depois jogar numa S3, numa SQS...
Então eu tenho que foi construído ali um processo que roda as queries, depois tem um processo que o componente de pricing ele pega a lista que foi já selecionada, ele calcula é uma simulação para todo mundo, devolve para esse fluxo e ele termina de filtrar. E aí lá no final isso fica disponível como uma base de pré-aprovado.
Mas esse negócio nasceu e hoje já é um legado O próprio time de data entende que não foi uma decisão boa usar essa ferramenta do SageMaker da Amazon Então já meio que já tá legado E eu sei que é a próxima aposta pra resolver esse outro compreendidado É E aí tem a expectativa de...
usar o Databricks para resolver problemas como esse, né, então tem isso que tipo hoje pelo menos eu não conheço assim uma forma padronizada e robusta que a gente pode Por exemplo, diariamente analisar a base inteira e estartar vários processos de análise É, então, eu acho que o Beta Break vai ser essa ferramenta aí
Tipo, a gente funciona do ponto de vista institucional, processo, gerar relatórios, né? Agora só tem que fazer uma base da vida inteira, diariamente, procurando padrões e criando sinais. É... Talvez, claro, vamos provar mesmo que a Brick não é a solução pra isso. É, porque...
Ah, e no meio disso também, hoje muitas vezes, qual que é a dificuldade de a gente rodar algumas análises assim, né? A gente poderia, de fato, construir vários modelos de data science lá pro time do Caio Mas hoje a gente tem um problema muito crônico assim de acesso a dados, né? Hoje é difícil para área ali de DS ou outras acessarem os dados, porque...
Por exemplo, eles querem acessar, sei lá, o histórico de pagamento de um cliente Não é simples isso, sabe? Não tem um lugar centralizado que você vai lá e consulta um catálogo e ele te responde Essa informação está aqui E aí eu acho que isso tem relação com conversas que você já deve ter participado sobre melhorar a semântica dos dados, não acredita-se, né, meio que construiu alguma camada ali.
Então, acho que tá relacionado a esse projeto também, porque a gente vai ter que resolver isso. Porque se a gente quer ter um processo único, que a gente valida esse monte de coisa... Tem que ser mais fácil acessar essas informações, porque senão sempre vai ficar dependendo que o time de engenharia ajude a responder onde que tá determinado dado e tudo mais.
Então, é que eu acho que parte disso a gente meio que tá andando já, eu acho que é o nível...
Porque o que dificulta bastante esse problema é a fragmentação, né? A gente põe duplicada o mulher no local, tudo isso vai para o data lake, e tem que ficar identificando o que é informação, de onde vem e porquê que tá vindo.
tipo o person sendo centralizado já, o asset também, dados de propósito para fazer funil, tá aí no application, aí a gente precisa resolver a parte de portfólio. que é onde que tá a fonte da verdade sobre um contrato, um contrato inteiro, né? Tudo que foi pago ou não foi pago, ou foi cedido ou não foi cedido, uma argumentação, né? Se teve cobrança judicial ou não teve. Então, tem que arrumar essa parte aí agora de portfólio, que a gente não fez nada nesse ano, né?
A gente não olhou pra isso, né? A gente olhou só pra originação. Eu acho que, uma vez centralizado isso, a gente consegue simplificar. Mesmo que a gente não crie, nesse momento ainda, uma camada semântica para identificar os dados. Porque, se eu estou num ponto único, uma conversa com a engenharia resolve.
porque os dados mudam um pouco, a gente não tem tantas alterações de ALTER TABLE com frequência na creditor.
Aí existem dúvidas também se a gente numa solução como essa precisaria ter algum motor de regras aonde, sei lá, no meio disso... Eu quero calcular... É que assim, tem muita coisa que seria modelo lá com o time do Card DS, tipo, a probabilidade de inadimplência.
Uma vez que ele tem acesso aos dados, ele consegue calcular isso e dar um retorno para algumas coisas. Mas eu não sei se tudo seria um modelo, se seria algo meio que misto, sabe? O próprio fluxo de elegibilidade de uma reestruturação, de dizer se é hipótese ou não top-up, eu não preciso de um modelo. As regras são bem claras assim, tipo, é meio que...
Eu coleto um monte de dados, meio que rodo no árvore de decisão e aí ele vai responder. Não sei, tem que pensar isso também. Tudo se resolve com o modelo ou se vai ter alguma reação, algum motor rodando... e para qualquer coisa que eu precisar, vai ser pior do que o time de motores que a gente tem hoje, sabe por quê? O motor, pelo menos, vai lá e coloca um parâmetro e aperta o botão find deploy, tá? O time de modelo não, o time de modelo recebe a aquisição, pega a marca de dados, tem que treinar o modelo, tem que configurar, manual de entrar, manual de abertura, configurar o rollout, é bem mais complicado.
subir uma alteração do modelo, subir uma alteração de uma regra do motor.
Então, tem que poderá-lo, porque senão a gente vai criar uma área pior do que a que existe hoje no motor.
E eu não sei se eu vou usar a palavra motor, eu vou destacar agora com essa pira que, cara, não podemos usar a palavra motor, modelo, né? Ou, sei lá, árvore dessas, alguma coisa do gênero, né? Ele tá com o Hansel de palavra motor de decisão, assim como ele teve no passado sobre plataforma. Bom, louco, então. Não é forte. É?
roubou um negócio forte sim, roubou um negócio forte mas assim, depois de alguns anos ele voltou a aceitar a palavra plataforma Mas você acha que esse ranço dele é porque ele tem visto que a forma como a gente tá construindo as coisas, dependendo de motores, é...
dificultando o crescimento ou porque ele tá estudando muita coisa de mercado e o pessoal tá dizendo já que isso é uma coisa ultrapassada? Cara, os dois. Eles estão estudando muita coisa no mercado que é ultrapassada.
para tomar decisão, inclusive ele trouxe hoje um fórum ali para a gente estudar sobre o JET e IA. que está sendo usada para tomar decisões em fluxos transnacionais, né? Eu vou te mandar, mas está bloqueado na nossa máquina, o nosso CloudFlight está bloqueado.
Então, tem muita coisa que ele tá estudando, que ele tá trazendo, que tá ultrapassado, e ele tem muita coisa interna sobre motores também que a gente tá trazendo, cara. O gargalo vai ser no motor, o problema é motor, esse aí não é um problema de engenharia, é um problema de motor, como por exemplo, várias vezes, ah, por que eu preciso de 15 campos diferentes no litform para poder fazer a proposta? Cara, por causa de motores, isso não é uma limitação de engenharia, se o time de negócio falar que é dois campos para fazer a proposta, dois campos a gente vai pedir no litform.
Eu não preciso de 15 campos. Então, a gente reforçou muito esse problema de motores e as limitações que a gente tem. Ah, por que a gente não consegue limitar, não reduzir de forma? Claro, porque o time de motores não modelou uma política de aceitamento de campo.
A limitação não é aqui, é lá. Então, eu acho que isso, ele tá batendo na... Ele tá batendo na trava e ele tá fazendo efeito. Batendo na...
Então, até mesmo nesse desenho de solução, acho que se tudo não estiver em modelos internos e tiver alguma outra coisa a fazer na gestão... Que não seja o motor, né? A própria Nalu... É, a gente pode utilizar o motor, mas a gente pode botar outro nome Assim como a gente fez aqui em plataforma, cara A gente chamou de componente depois de um tempo Chamamos de várias coisas aí
No final, a gente vai ter motor, sabe? Não tem como. O modelo vai dar uma análise de propensão daquele cliente, pagar ou não pagar. Só que a tomada de decisão, se eu vou negativar esse cliente ou não, ele vai vir de olhar os cortes, retorno outro. De tanto pra cima eu aprovo esse cliente, de tanto pra baixo eu rejeito esse cliente.
Alguém tem que tomar a decisão e a decisão tem que ser determinística. E aí uma coisa que eu tava pensando, beleza, digamos que a gente construa um processo que eu consiga analisar minha base, eu rodo modelos e regras para... chegar a conclusões, onde que a gente deixaria o resultado dessas análises de uma forma centralizada e que todo mundo...
consuma a partir de lá, tanto pensando na parte analítica quanto transacional, sabe, porque, por exemplo, hoje a gente construiu um fluxo de... Eligibilidade a top-up, que é o pré-aprovado. Eu entendo que esse fluxo do pré-aprovado de top-up vai ser migrado para essa solução de gestão de portfólio, porque um dos resultados vai ser isso.
Então a gente vai ter fluxos transacionais dos sistemas que também vão precisar acessar isso. E aí acho que hoje é um problema, a gente não tem componentes assim que eles têm essa visão portfólio-creditas. Mas, sei lá, o Loha ele faz a gestão dos contratos, mas isso ele fica limitado, ele não tem conceito de retomada, de collections.
Aí tipo, processo de cobrança, a de influência que já é o outro. A gente não tem algo que agregue tudo isso, sabe? Portfólio como um todo.
Um problema de não ter sistema e organizacional, organizacional tanto de engenharia quanto até de negócios, porque hoje eu não vejo alguém que é responsável pela gestão de portfólio, acreditas, de negócio. de todas as builds, assim, parece que cada build olha, ah, não tem nada meio cross, e de sistemas também. Não é à toa que quando a gente foi criar lá a CCB mãe até hoje dá um monte de discussão porque ninguém quer ser dono disso porque não é parte do escopo dele.
Eu acho que tá ligado um pouco, porque eu só não participava...
Não, com certeza, mas já tem discussão sobre isso, sobre unificar e resolver o problema do portfólio. para ser um almoço para isso. É, e talvez essa iniciativa vai ser algo que talvez a gente vai começar, né? de fato ter algum time, algum sistema, algum fluxo que centralize isso.
Mas assim, é isso, tipo, acho que o objetivo é bem claro e os ganhos também, né, de a gente ter essa gestãoificada, mas... Tem muita dúvida de como que a gente vai fazer isso, de que forma, sei lá, eu acho assim, a gente tem que ter a capacidade de conseguir analisar a base inteira todos os dias, né?
um processo em batch, assim, desses inputs diários, e até incrementais. Se no meio do dia eu quiser reanalisar um caso específico, eu deveria conseguir também. Então, eu poderia ver alguma coisa em quase que real-time, a estrutura de eventos. À medida que eu recebo o dado, eu reprocesso e atualizo o resultado dos modelos.
É muito recente, teve uma agenda muito mais profissional senão a passada, teve uma nessa. E assim, eu não comecei a rascunhar nada, assim. Sim, eu lembro que a Lula comentou que ela quer ver alguma coisa do desenho da arquitetura, né? Com os nossos componentes internos, né? Começar a dar nome...
dar o nome aos bois ali, né? O pessoal adora! O desenho de arquitetura. O Sérgio não quer ver algo genérico, né? Ele quer... Ele já tá vendo que o negócio de fazer colhado todo mundo quer um monte de coisa genérica, né? Ele quer alguma coisa que... faça sentido.
é eu acho que eu acho que a dificuldade aí para esse desenho é justamente levar essa solução Como se encaixa na Acreditas, né, porque o que o Caio pôs ali no canal temporário é justamente essa solução genérica que ele não vai gostar. Falar tá, mas além de quem tratar o coiso aí, não sei o que, como é que funciona, né? Então...
Beleza. Não, eu vou pegar tudo que eu puder de compilado aí do lado do canal, da conversa aqui, da conversa do canal lá também. É... vou tentar dar uns inputs aí do ecossistema também. que a gente tem em volta para o colégio. Vou tentar montar alguma coisa com o Claudinho aí para começar a modelagem.
coisa que não seja genérica, né?
Boa. Ah, eu vi aqui que você mandou gem e AI.
Tá bloqueado, pô. É, eu não sei porque ele tá bloqueado. Tem que falar com a Alphad depois.
Problemático, né? É.
Mas é isso, você tá nesse canal já, né? Deixa eu ver, tempo e nova gestão. Tá. O Analu também escreveu mais um documento.
É, é que ela tá fazendo uns estudos de casa de mercado.
Sim, ela fez algumas análises ali, que tipo, comparado a alguns outros segmentos aí, tipo... Cara, eles tem modelo pra caramba rodando, e a gente é bem fraco pra isso.
Né?
Cara, eu vou precisar ir pra outra linha, tá? Beleza. Eu vou... Você vai entrar nessa no final do dia? Ainda? Final do dia. Pra mim é final do dia, né? É, hoje é o meu último dia das férias. Não, tem uma às... sei lá, três da tarde, eu acho que é isso, não sei.
Quatro, quatro tá? Dez e quinze
Tá 3 e 15 Estão... Beleza, eu vou entrar nessa aí também Ah, beleza, a gente se fala lá então Falou. Valeu.

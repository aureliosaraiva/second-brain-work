---
title: SOZO - Estratégia AI
date: 2026-08-27
datetime_madrid: "2026-08-27 16:05"
datetime_brt: "2026-08-27 11:05"
source: notion-meeting-notes
notion_page_id: 3c9ed3be185b8156a1f0c553bcc40202
notion_url: "https://app.notion.com/p/3c9ed3be185b8156a1f0c553bcc40202"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2934
raw: _raw/reunioes/2026-08-27_sozo-estrategia-ai/notion-bcc40202.md
raw_id: reu-2026-08-27-sozo-estrategia-ai
---

# SOZO - Estratégia AI

## Resumo

### Tarefas
- [ ] Tiago preparar apresentação sobre AI Platform (15 minutos, 3-5 slides) cobrindo o que foi construído, processo de criação dos componentes, uso atual e próximos passos (memória, LLM Router, voz)
- [ ] André preparar apresentação sobre Collections (15 minutos, 3-5 slides) com histórico desde janeiro, desafios resolvidos (transbordo, escalado, arquitetura), métricas atuais, escopo atual vs pendente
- [ ] Renato apresentar oralmente (5 minutos, sem slides) avanços em Sales e complementar sobre Collections
- [ ] Aurelio apresentar oralmente (5 minutos, sem slides) sobre desenvolvimento de software, trabalho desde fevereiro com Squad C2C, Harness, escalado para todos os times em maio/junho
- [ ] Carol apresentar oralmente após Aurelio sobre design, produtos e orquestração com engenharia
- [ ] Tiago coordenar com Michele para apresentação oral (3-4 minutos) sobre iniciativas em seguros
- [ ] Tiago coordenar com Vini para apresentação oral sobre iniciativas de marketing com LLMs e posicionamento em OpenAI
- [ ] Tiago coordenar com Erika para definir pessoa do time que apresentará casos de uso em finance ou capital markets
- [ ] Preparar slide de métricas de custos e performance com 6-7 casos principais (collections, sales, CX, back office, software development, seguros) mostrando escopo atual e métricas de performance (transbordo, conversão, CSAT)
- [ ] Criar slides de fundo com títulos para apresentações orais
- [ ] Tiago e equipe consolidar material com padronização visual
- [ ] Tiago criar conversa ou usar canal existente de off-site para compartilhar versão inicial dos slides e coordenação
### Progresso
- **Estrutura da apresentação definida:**
	- Introdução por Ricardo (5 minutos)
	- AI Platform por Tiago (15 minutos)
	- Collections por André (15 minutos) 
	- AI Factory e outras frentes por Renato e Aurelio (apresentações orais)
	- Iniciativas descentralizadas: Carol (design), Michele (seguros), Vini (marketing), time da Erika (finance/capital markets)
	- Métricas de custos e performance no final
- **Escopo de collections identificado:** Auto-equity, texto, WhatsApp (1-30 dias 100%, 31-60 dias com cobertura parcial)
- **Escopo de sales identificado:** Auto-equity texto, etapa de aprovação até pasta
- **Iniciativas descentralizadas mapeadas:** Seguros (Michele), design system/handoff (Carol), marketing com LLMs (Vini), agente B2B, agente de enablement, portal
- **Componentes de AI Platform em uso:** Criação de agentes, roteamento de LLM, integração com LangGraph e outras ferramentas
### Bloqueios
- **Restrição de tempo:** Necessidade de compactar muito conteúdo em sessões curtas (15 minutos com 3-5 slides máximo), exigindo storytelling sintético e controle rigoroso de tempo
- **Debate sobre ordem da apresentação:** Discussão sobre apresentar AI Platform primeiro (para contexto técnico) versus casos de negócio primeiro, resolvido mantendo plataforma no início seguida de casos e métricas no final
- **Voz ainda não é prioridade:** Tema de voz mencionado como próximo passo futuro, não foco principal desta apresentação pois ainda precisa ser trabalhado

## Transcrição

etc. Depois disso, o Tiago vai fazer uma apresentação sobre a construção de AI Platform. Vocês já conhecem, mas provavelmente algumas pessoas não conhecem tanto a ideia da Tiago de fazer algo fácil de entender. que possa apresentar o que já construímos até agora, um pouco o processo de como hemos ido criando os diferentes componentes de AI Platform.
que estamos fazendo uso deles agora para criação de alientes, roteamento de LLM, etc. Mas também o que queda pendente pela frente, um pouco avisado. de próximos passos, tema de memória compartilhada, memória extendida, etc. as novas features, por exemplo, que foram se integrando ali com os aprendizados da IA Factor, como o LandGraph e a PIMS, outras ferramentas, e aí os próximos passos, que para mim seria a questão...
de memória, o LLM Router, a parte de voz também, que a gente está discutindo bem forte. Então, pensei em encerrar com esses próximos passos de visão de futuro. Perfeito, o único que você tem são 15 minutos, então temos que ser bem sintéticos, talvez 5 slides que você possa apresentar em 15 minutos.
Esse é um pouco o primeiro ponto, porque é a base de tudo o que estamos fazendo desde o ponto de vista da engenharia. Logo, para falar sobre a EI Factory, eu pensei que... em lugar de revisar cada uma das frentes, uma a uma, etc., que é um pouco longo, pesado, etc., tomar primeiro o exemplo de coleções, que é o exemplo que mais tempo llevamos trabalhando, mais...
Progresso, Fissemos, etc., estava aí a ideia, André, que você fosse compartilhar. Estava um pouco histórico, como começamos o mês de janeiro, os primeiros passos, o primeiro aliente. como resolvemos os desafios que surgiram durante o processo, com o transbordo, com o parado escalado, com temas de arquitetura, etc.
ver um pouco as métricas e onde estamos hoje. É importante dar o escopo de o que estamos já transformando, que é como sempre auto-equity, texto, etc. e o escopo de o que queda pendente pela frente. A ideia é a mesma, 15 minutos, 5 slides mais ou menos, bem sintético para poder compartilhar com todos os outros.
E isso seria um pouco um exemplo também da forma de trabalhar de I-Factory, como estamos avançando nas diferentes redes, etc. E, logo, para dar um pouco de visibilidade do resto da frente, a minha ideia, Renato e Aurelio, era sem slides, simplesmente dar a palavra a vocês.
para que, na verdade, o José possa comentar sobre a parte de... o que pode complementar sobre a parte de collections, por suposto, mas, sobretudo, dar também avisar do que estamos fazendo em sales. De novo, de palavra, sem slides, mas ilustrar um pouco os avanços nessa frente. E o mesmo Aurelio, para dar um pouco de visibilidade dos avanços na parte de desenvolvimento de software.
de como venimos trabalhando desde fevereiro com o Squad, o C2C, os aprendizados, o Harness, como fizemos o escalado para todos os times no mês de maio, junho. e um pouco também as métricas, algo sencilho de palavra, etc. Isso seria um pouco de iFactory. E logo, a ideia era dar também um avisado dos restos de iniciativas descentralizadas que estamos trabalhando.
Como podem ser muitas, e não vamos repassar uma a uma, a ideia era ter três, quatro pessoas que também podiam comentar de palavra. A ideia era, talvez, Michele, na parte de seguros, que é uma frente importante, que de fato já estamos integrando em AI Factory, mas realmente foi uma iniciativa descentralizada até agora.
comentar um pouco sobre os nossos inseguros, então aí, Thiago, se você pode coordenar com o Michel. De novo, sem slides, simplesmente preparar-se para comentar 3 minutos, 4 minutos, um pouco o trabalho na frente de seguros. Logo, Carol, o mesmo, o que estamos trabalhando na parte de desenho, porque venimos falando muito da parte de software.
Mas também para dar um pouco de visibilidade de que estamos também mais além do software, também trabalhando na parte de desenho, produtos, avanços nas últimas semanas, a orquestra saudita com engenharia, etc. Então, esses são os dois casos, e depois poderíamos pensar um ou duas pessoas mais para comentar casos adicionais. Estava pensando, talvez, Fainas, mas podemos comentar agora.
Oi, cara, deixa eu só fazer um comentário rápido aqui, eu tava, e aí a Carol também viu o que ela acha, e o Aurélio, os três. Eu pensei que talvez a parte da Carol possa fluir já no final da fala do Aurélio, porque como o Aurélio vai falar de software development no geral,
O que a gente tá fazendo ali, que parte do design system vai do handoff de design e depois faz o deploy de um componente, ele pode ser uma continuação disso, no fundo, né? Sim, perfeito. Então, pode ser o primeiro caso. De novo, estamos falando de iniciativa descentralizada porque, de fato, foi assim. O José tomou a iniciativa de começar com o desenho quando ainda estávamos...
com um foco mais na parte de software. Então, podemos considerar como uma iniciativa descentralizada, mas talvez possa ser a primeira depois da fala de Aurélio. Concordo. É porque eu ia dar um exemplo, parecia... Desculpa, André, vai lá, desculpa. Eu não vi que você já levantou a mão, fui mal.
Imagina, só tentando ajudar aqui, porque é bastante tema para pouco tempo, né? Eu pensei o Ti, ele vai falar de métricas de curtos e performance depois. Será que não faz sentido puxar isso junto com a construção de AI Platform? Porque daí ele já fica com a fala e fala sobre os dois temas sem ter a interrupção de um tema para o outro e a gente perder esse tempo.
você ganha tempo dessa forma, sabe? Poderia ser, poderia ser, mas... Eu pensei na mesma coisa, tá, Ricardo? Até lá no deckzinho de slides que eu compartilhei com vocês, eu tinha colocado um na sequência do outro, porque eu acho que tem bastante relação, não precisa voltar.
O único que, conceitualmente, tem mais sentido dar um pouco avisado e integral das métricas depois de falar dos casos que estivemos trabalhando. porque as métricas de performance tem que ver com collections, com sales, com software development. Então, dar métricas sem haver contado primeiro o que estamos fazendo.
e um pouco mais difícil, não? Isso a gente inverte então, porque a gente pode falar de plataforma depois como a base de onde tudo isso está sendo construído. Então a gente dá os casos de negócio e como as coisas estão acontecendo e aí depois a gente pensa onde a gente está construindo e como a gente vai avançar.
para que também o Zandonado dê os próximos passos em voz e afins, quais são os desafios envolvidos para a gente dar os próximos passos. É, eu já posso puxar o gancho para você, né, eu termino a minha fala com próximos cases e próximos cases entra, por exemplo, voz.
Mas as vozes eu vou deixar para o Tiago falar, que ele vai falar um pouco agora da arquitetura e tudo mais. Daí você entra e manda ver. Eu estava pensando em colocar por último mesmo. Eu acho que está ótimo. Até porque voz... não é uma realidade. A gente está se preparando para lá. Isso está mais a ver, para mim, com os próximos passos, né? Próximos passos, sim. De qualquer forma, o tema de voz, para mim, não é tão importante para esta sessão. É um tema completamente novo, que ainda temos que trabalhar.
Eu acho que o mais importante é contar tudo o que aconteceu durante este ano até agora. Mas realmente podemos fazer de qualquer forma. pensando que poderia ser útil falar primeiro da plataforma para ter certa compreensão de o que significa criar um agente. Porque logo começamos a falar de agente de colégio, agente de... Agente, as pessoas de acréditos.
que não tenham conhecimento de que um agente, talvez começar com a parte de engenharia, plataforma, pode ser útil. Vocês dizem isso simplesmente por transição de uma pessoa a outra ou por algum outro motivo? Eu trouxe mais pela transição, porque quando eu olho assim, honestamente, me dá a impressão que vai atrasar. Quinze minutos, quinze minutos, dez minutos.
15 minutos é um, dois slides, três no máximo, então eu tô tentando achar formas de a gente passar por tudo isso. mas de uma forma mais eficaz. Entendo, concordo com o ponto de compressão de temas. Eu seria partidário, seria manter a estrutura de começar com plataforma, engenharia, para ter um certo entendimento de que uma gente, como estamos criando...
antes de entrar nos casos concretos, de novo, dessas métricas de performance para o final. Mas, tomando o seu ponto, Sandorake, bom... Temos que ser bem estrictos, não sei se é a palavra certa no português, com o uso do tempo, particularmente vocês dois, que vão fazer uso dos slides. Porque as pessoas que vão falar de palavra, é mais fácil controlar o tempo.
mas com as slides sempre o risco de estender-se é mais grande. Então, assegurem aí vocês que são 15 minutos, não mais. Talvez, como você disse, são três slides, já está. São um, dois slides, um de linha do tempo passado. presente, futuro e próximos desafios ou alguma coisa assim. Eu acho que tipicamente uma slide, você toma 3, 4 minutos para contar uma slide, normalmente.
Temos 15 minutos, eu diria 3 slides, 4 máximo, poderia ser ótimo, mas sempre controlando o tempo. muito bom storytelling. Também acho que o Quadro tem que ser plataforma antes de métrica, sabe? Acho que a métrica tem que ser depois de transcriber os use cases e, cara, eu acho que é só treinar ali os slides, eu acho que 15 minutos.
para o grupo não é tão pouco tempo, não dá para querer dissertar tudo, você vai ter que escolher exatamente o que é importante para poder falar, você e o Tiago tem mais texto ali. Mas falando aqui do que você está propondo para mim, Ricardo, eu vou trazer então, como o tema AI Factory, só para eu deixar, tirar a dúvida aqui, eu vou trazer um resumo bem rápido ali oral do de sales e o de CX.
que são a AI Factory, mas no mesmo exemplo ali do que o Mazuki deu, ele falou da transição do Aurélio para Carol na sequência para outros exemplos. Eu que também consigo contribuir com exemplos descentralizados da própria VP na fala, só não faço isso se vocês acharem que não faz sentido, tá? Porque é isso, vendo que o portal também está descentralizado, tem agente B2B sendo criado, tem agente de enablement, então eu acho que vale a pena.
Tudo bem? Então tá bom. Sim, sim, perfeito, perfeito. Pode comentar também sobre isso, sem problema. Sim, sim. Deixou, eu sei que a gente... O único, de novo, seriam como 5 minutos você, 5 minutos Aurelio, mais ou menos. Eu sei que a gente tá tirando o assunto e não colocando, mas eu tô sentindo falta aqui das iniciativas de marketing, o que o time do Vini tá fazendo lá pra posicionar acreditas em OpenAI, então eu acho que a gente precisa bater um papo com ele aqui e ver onde que a gente encaixa ele.
Não, poderia encaixar dentro das iniciativas descentralizadas, mas não. A primeira vai ser Carol conectando com a fala de Aurelio sobre o desenvolvimento. Estamos estendendo a todo o ciclo end-to-end, também desenho, produção. Depois poderia falar Miss L, que tem um caso bem interessante para contar de todo o trabalho que estamos fazendo em seguros, seguros novos, renovação, etc. Terceiro poderia ser Vini, falando que estamos fazendo em marketing com os LLMs.
etc., e talvez o quarto poderia ser alguma função corporativa, estava pensando talvez finance ou capital markets, algo assim. Não sei como vemos isso, se tem alguém aí. Alguém do time da Erika, de repente, Ricardo. Sim, sim. Ok. Sim, perfeito. Sim, porque temos a tendência de falar mais de finance e menos de capital markets, concordo, sim. Então, para essa parte, Tiago, como você coordena um pouco o conjunto, não?
Nos casos de fala oral, talvez podemos ter uma slide simplesmente com o título. O primeiro é, introdução, Ricardo Forgão, falo cinco minutos. logo capítulo aí de Platform, capítulo de Collections, logo, título, e aí Factory e outras frentes de trabalho, que falam Renato, Aurílio. Então, nesta frente de iniciativas centralizadas...
poderia ser, primeiro, Carol, segundo, Michele, terceiro, Vini e quarto, para falar com Erika, que pessoa poderia ser do time de Erika falando disso. Talvez você possa se coordenar com eles. Michelle, entendo que ela conhece o Carlos também, sobretudo com o Vini e com a Erika. Explicando bem que são cinco minutos de fala, sem slides.
para ilustrar algum caso de uso de IA na sua área. Ô, Ricardo, só aproveitando aqui pra tirar uma dúvida sobre custos e performance ali. Quando você fala custos beleza, esse daqui já tá até já bem endereçado lá. Performance, você quer que traga algum slide falando da performance de cada AI Factor? Porque na dúvida se era só a parte de custos mesmo, eficiência em custo, ou era a performance dos use cases?
Sim, é uma boa pergunta, custos está claro, é o que prepararam para a modlireview, etc, uma slide... Todo isso como muito. Performance, o ideal, porque a pergunta final é fantástica. Ela e Platform, ela e Factory, iniciativas centralizadas. No final do dia, qual é o impacto disso? Essa é a pergunta. Então, seria interessante...
Talvez ter, podemos, estou pensando em alto, talvez podemos escolher os seis casos. mais relevantes do impacto, que sem dúvida seria collections, sales, talvez CX também. back office, software development, seguros, algum outro, seis, sete casos, e ter uma slide com, para cada um desses seis, sete casos, dois colunas.
Uma primeira coluna com o escopo atual, qual é o escopo que estamos atacando? Por exemplo, colegios, qual é o escopo? em Auto Equity e WhatsApp, um a 30 dias 100%, 31 a 60 dias 20% ou o que seja. Essa seria a primeira coluna. Ou em Sales. auto-equity texto também, a etapa de aprovação até pasta. Já estamos avançando até pasta.
Explicar um pouco qual é a volumetria, isso seria uma coluna, entender um pouco o escopo para ilustrar que temos muitas coisas que estão fora do escopo ainda de produtos. E na segunda coluna, talvez, dois métricas de performance, que podem ser por centavos de transbordo.
Tasa de conversão, como é a tasa de conversão comparada com a conversão tradicional, porcentagem de transbordo ou CESAT do cliente, alguma coisa desse tipo. Para tratar de ter em uma única slide um pouco de serre, antes do meu cerro final, avisar de todo o impacto que estamos tendo com as principais iniciativas que estão correndo.
E aí eu mando para você dar uma validada na visão. Sim, podemos coordenar assim, para arrematar um pouco. Combinado. O meu ponto é, bem perfumaria sim, mas nos slides, quando chegar nas etapas que são orais, colocar um... um slide mesmo sobre isso, sabe? Então deixar um slide para ficar no fundo ali, senão a gente vai estar falando em cima de um slide ou passado ou próximo. Então deixar uma capa assim, a Iniciativas Decentralizadas e o nome das pessoas que vão falar.
Sim, exato. Comentei isso, não sei se me entendi antes. Comentei isso de quando as pessoas estão falando, eu te dou uma slide de fundo com os títulos. título do tema e já está.
É, perfumaria também, mas acho que vale, não sei se você que vai consolidar o material, mas vale todo mundo, então, mandar para você e a gente roda uma skill no cloud, alguma coisa assim, para padronizar todo o material, senão fica um slide de uma cor, outro de outra cor e tal.
Eu acho que é legal a gente... ter tudo bem organizado, até para mostrar esse alinhamento aqui que a gente fez, né? Perfeito, feedbacks da Monfli, né? Vamos fechar a conversa aí. Feedbacks para mim também, inclusive. Para o meu também. Mas combinado, eu compartilhei um deck com vocês, tá com todo mundo aqui, mas aí, Zé Dona, acho que eu e você que vamos criar os slides mesmo.
Aí cara, eu vou pedir pra você só dar um help também artístico ali, que você é muito boa nisso, pra gente ver os pontos, mas a gente tenta manter o nosso padrão. Fica roto, tu falou que tem um canal, cara, eu não tô nesse canal, e tudo bem? já falamos não precisa tá né mais um canal né não não simplesmente foi para acordar esta agenda não tem mais
Perfeito, então vamos avançar com isso e já comentamos a SYNC. A mim, não temos um canal específico para esta sessão. Se você, Thiago, quer criar, quando você puder ter. uma primeira versão, pode criar e comentamos aí e já está, não é? Tá bom, pode ser. Eu acho que eu crio uma conversa, na verdade, acho que não precisa ser um canal ali e aí a gente compartilha para vocês darem a visão.
Ou se não, a conversa que temos dentro do canal geral de off-site, também podemos incluir. Pode ser, aí só adiciono o Renato lá, que acho que o Renato é o que não está naquele canal que o Sérgio criou. mais fáceis assim. Perfeito. Beleza. Combinado, pessoal. Obrigado. Tchau. Tchau, gente.
Imagina que a pessoa vem aqui, olha o barulho, olha o barulho, olha o barulho, olha o barulho, olha o barulho. 재즈 때로

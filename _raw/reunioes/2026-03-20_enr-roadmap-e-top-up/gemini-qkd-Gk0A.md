# ð Observações  

 20 de mar. de 2026

## EnR-Roadmap e top up

Convidados [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [EnR-Roadmap e top up](https://www.google.com/calendar/event?eid=MTg5ZjRrbHRjM3A4azdsNHFvMmlmdHJ1OXYgYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ) [Modernização Arquitetura | Monthly Review | Abril](https://docs.google.com/presentation/d/1ee8ThWZlD7U6988DXoNelFIvIedyFWhRmwKmrW5hUtw/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.9ujg4dborpkb) 

  

### Resumo

Reunião de alinhamento focada na modernização das *collections* e na discussão da granularidade de um roadmap preliminar, debatendo a inclusão da experiência *omnichannel* do WhatsApp e os desafios técnicos associados.  
  
**Escopo Multicanal e WhatsApp**  
A nova arquitetura *omnichannel* para autosserviço no WhatsApp foi discutida como um esforço significativo, diferindo dos canais *web* e *app* que já possuem componentes de plataforma prontos. A experiência no WhatsApp exige a construção de uma jornada inteiramente nova, levantando a questão de se criar um BFF único ou segregado para canais.  
  
**Regras de Reestruturação e CCB**  
A equipe analisou a proposta inicial do roadmap, destacando que o novo mecanismo de pré-aprovação (*yellow box*) atenderá apenas a regra existente para *Top Up* e reestruturação, excluindo o modelo de aditivo. Foi debatido que a conversão de todos os *Top Ups* em reestruturação sob o modelo de CCB Mãe é uma decisão estratégica com implicações no caixa da SCD.  
  
**Priorização de Canais e LAP**  
Foi identificado que a priorização do canal *mobile* é crucial para as reestruturações que envolvem clientes já existentes, com restrições de tempo no Q2. O avanço na atualização dos *steps* da LAP depende da definição de padrões de *workflow* pela equipe de *Core Company* para evitar fluxos desorganizados.

### Detalhes

  - **Discussão Inicial e Contexto do Roadmap**: A reunião, que começou com Amanda Martins Castanheira, Eduardo Costa, e Rodrigo Silva De Carvalho, com a posterior entrada de André Paz e Marcelo Lucio Onofre Nogueira, focou na criação de um roadmap, especialmente para a modernização de \*collections\*. O objetivo era refinar a visão do roadmap para ser apresentada na próxima semana, com ênfase na granularidade da visualização, discutindo se deveria ser por trimestre, mês ou semanas ([00:00:00](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.t7l2fxadnqvk)).
  - **Escopo Multicanal e a Jornada do WhatsApp**: Foi levantada a discussão sobre a nova arquitetura ser \*omnichannel\* e a capacidade de suportar o autosserviço no WhatsApp para fluxos de reestruturação. Embora a ideia original sempre tenha incluído canais como WhatsApp, \*app\* e portal ([00:02:22](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.r3g6r7r67auj)), Eduardo Costa expressou preocupação de que a entrega da experiência de autosserviço ponta a ponta no WhatsApp seria um esforço considerável e novo para a Creditas, requerendo a adaptação de processos como biometria e documentoscopia ([00:04:00](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.phn0hg7tgd3b)).
  - **Desafios na Implementação do WhatsApp e BFFs**: A experiência no WhatsApp exige a construção de uma nova jornada, o que não existe atualmente na Creditas. Isso difere dos canais \*web\* e \*app\*, onde muitos componentes de plataforma (como biometria e coleta de dados) já estão prontos ([00:05:48](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.h81btxx72q7k)). Surgiu a dúvida se seria necessário criar um BFF único ou um BFF por jornada/canal, sendo que entregar a experiência no WhatsApp seria uma etapa separada da entrega para \*app\* e \*web\* para permitir um lançamento faseado ([00:08:32](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.1m7y11wbhcvd)).
  - **Análise da Proposta Inicial de Roadmap**: Amanda Martins Castanheira apresentou um rascunho do roadmap que incluía a criação do BFF, a personalização de componentes, e o novo RDA (não sendo responsabilidade da equipe), além da criação de \*steps\* da LAP e integrações ([00:09:51](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.2vhyyd8qdeck)). Eduardo Costa destacou que o novo mecanismo de pré-aprovação (\*yellow box\*) entregará apenas a regra existente para \*Top Up\* e reestruturação, excluindo o modelo de aditivo, o que exigiria um esforço adicional da equipe para incorporar as regras desse modelo ([00:11:10](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.86qz5przqc1f)).
  - **Implicações da CCB Mãe e Reestruturação**: Foi debatido se todos os \*Top Ups\* virariam reestruturação sob o modelo de CCB Mãe ([00:12:38](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.d3dtqq7lytjv)). André Paz observou que fazer de todo contrato uma reestruturação pode pressionar o caixa da SCD e que essa é uma decisão estratégica, não apenas de risco ([00:14:04](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.3yvy0dam41jt)). Se o modelo de aditivo for mantido, haverá um esforço adicional para atualizar a pré-aprovação e a forma de calcular a oferta, afetando vários fluxos específicos ([00:15:33](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.qn7m4m5lwja8)).
  - **Definição de Steps e Granularidade do Roadmap**: A definição dos \*steps\* da LAP foi discutida como o desenho do \*workflow\* completo para a nova esteira ([00:17:12](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.kswic0ea7zz9)). Rodrigo Silva De Carvalho questionou a necessidade de incluir essa granularidade no roadmap executivo, defendendo que o objetivo principal do Q2 é entregar a jornada de \*Top Up\* para \*app\*, \*web\*, e operação ([00:18:41](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.i3c7vok989q6)).
  - **Priorização de Canais e Desafios de Prazo**: Eduardo Costa reiterou a preocupação com o autosserviço no WhatsApp devido ao esforço considerável ([00:20:17](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.9ynfobjscpi1)). Embora a captação comece por \*lead form\* e \*app\*, a web é o canal mais usado para novos contratos, enquanto o \*app\* tem maior adesão para gestão de contratos ativos ([00:21:36](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.ce0m3u75b97i)). A equipe deve decidir o primeiro canal a priorizar (com a sugestão de priorizar o \*mobile\* para reestruturações, que envolvem clientes já existentes) e ter clareza sobre o que será entregue em cada canal ([00:22:56](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.lifmgp7oxrdy)) ([00:26:32](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.770jws1mltj4)). Fatores como feriados e o tempo de trabalho disponível no Q2 foram notados como restrições de tempo ([00:25:26](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.r19vkdoipvb4)).
  - **Padrões da LAP e Próximos Passos**: Marcelo Lucio Onofre Nogueira destacou a importância de aguardar o time de \*Core Company\* definir os padrões para o uso do \*Temporal\* (mecanismo de \*workflow\*) antes que a equipe possa avançar na atualização dos \*steps\* da LAP, a fim de evitar \*workflows\* desorganizados. Foi acordado que Amanda Martins Castanheira revisará o roadmap, incorporando as variáveis dos canais e compartilhando a nova versão para conversas futuras ([00:27:55](https://docs.google.com/document/d/1YODZg8zLg_e_F5GACUco1Q5ceMbIb8jpb8eqkd-Gk0A/edit?ouid=108913238464406425154#heading=h.urbb7ed6c417)).

### Próximas etapas sugeridas

  - Amanda Martins Castanheira analisará qual será o primeiro canal a ser priorizado para entrega no roadmap e perguntará se a jornada no WhatsApp será 100% de ponta a ponta ou se pode direcionar para a web.
  - Amanda Martins Castanheira marcará uma nova conversa para continuar a discussão do roadmap e criará uma nova versão do documento, compartilhando-a com o grupo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=z9saIUCtBp8q_qgX_jA_DxIQOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de mar. de 2026

## EnR-Roadmap e top up - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** Oi,  
**Eduardo Costa:** Olá,  
**Amanda Martins Castanheira:** Vamos lá. Deixa eu ver se tem. Acho que somos nós quatro. O qu e Aurélio tinha colocado mais casas quisessem participar. Eh, acho que a ideia é a gente falar de roadmap. A gente tem um material, compartilhar a tela aqui, tá? que a compartilha conosco. Elas eles vão apresentar semana que vem. Aí, Rodrigo, é isso, né? Tem mais algum contexto? Material de mamãe, né?  
**Rodrigo Silva De Carvalho:** Угуm.  
**Amanda Martins Castanheira:** Perguntação be. Certo. Peguei outro mais os  
**Rodrigo Silva De Carvalho:** É aquele roadmap ali, ele tá em semanas, né?  
**Amanda Martins Castanheira:** updates.  
**Rodrigo Silva De Carvalho:** Eh, eu não sei se a Lúcia precisa de uma visão igual a gente passou por quarter ou um detalhamento do mês ou dos próximos meses.  
**Amanda Martins Castanheira:** Então eu aqui tá em modernização de collections, o deles tá por mês. E tenho essa outra visão aqui que eu peguei que tava por semana. A gente pode ver se coloca mês aqui.  
   
 

### 00:02:22

   
**Amanda Martins Castanheira:** Eu pensei que eu peguei parecido com o de alta. Acho que vocês já devem ter visto,  
**Rodrigo Silva De Carvalho:** Угуm.  
**Amanda Martins Castanheira:** como base só referência mesmo. E tava fazendo um rascunho aqui, mas assim, não sei quanto vai ser isso mesmo, tá?  
**Eduardo Costa:** Tem, acho que tem um assunto que foi discutido pelo time nesses refinamentos da semana. O Marcelo me trouxe esse ponto e não sei se tava como um dos objetivos, né, para esse projeto, etc., que era junto com a nova arquitetura possibilitar que ele fosse o mini channel, né, não tivesse tanta dependência do canal. E e aí o pessoal começou a discutir muito sobre experiência no WhatsApp.  
**Amanda Martins Castanheira:** M.  
**Eduardo Costa:** Experência no sentido que se ele quisesse fazer um fluxo de reestruturação, ele conseguisse fazer tudo via WhatsApp, mas também seria como autoserviço. Isso, quanto isso foi discutido e o quanto isso tá dentro da expectativa assim que a gente tem como entrega, você sabe dizer, man.  
**Amanda Martins Castanheira:** É, a gente falou bastante essa semana, acho de que a ideia sempre foi, viu, do canal. A gente tem falado bastante da jornada do app, mas ter essa arquitetura que atenda WhatsApp, até o portal, a gente também colocou portal ali e mais operação, WhatsApp, app, a gente até colocava no fluxo.  
   
 

### 00:04:00

   
**Amanda Martins Castanheira:** No fluxo também tá.  
**Eduardo Costa:** M.  
**Amanda Martins Castanheira:** parceiros  
**Rodrigo Silva De Carvalho:** parceiros não teria experiência, né?  
**Amanda Martins Castanheira:** jogaria para nós, né? Mas acho que isso já tava essa ideia.  
**Eduardo Costa:** Então, por exemplo,  
**Amanda Martins Castanheira:** E  
**Eduardo Costa:** quando a gente fala de entregar top em Q2,  
**Amanda Martins Castanheira:** aí,  
**Eduardo Costa:** começando só por aumento de valor, a gente tá considerando entregar já em todos esses canais, inclusive WhatsApp.  
**Amanda Martins Castanheira:** entendo que sim, mas varia muito se for por canal diferente, porque a  
**Eduardo Costa:** Eh, pro WhatsApp principalmente. Sim. Eh, porque assim, a gente pode fazer algo que funciona na web, no app, tá? Claro que não vai ser a melhor experiência no app, mas se a gente fizer desenvolvimento nativo no app, é um esforço a mais também. Então, é até uma decisão que a gente tem que tomar se a gente usa a experiência da web no app ou se a gente desenvolve algo nativo mesmo pro app. Mas quando a gente fala de WhatsApp é diferente assim,  
**Amanda Martins Castanheira:** M.  
**Eduardo Costa:** é construir uma jornada eh nova e hoje não existe na Creditas nenhuma jornada de autoserviço de ponta a ponta no WhatsApp. A única coisa que tem são pequenos fluxos. Então tem um fluxo lá que é só para cadastrar o lead, que é é só o pedacinho que ali é 5% do começo, mas não existe uma jornada que a pessoa entre e ela consiga fazer tudo, ela consiga eh saber o que ela pode fazer,  
   
 

### 00:05:48

   
**Eduardo Costa:** escolher, trocar. Aí na hora de fazer formalização, a gente teria que adaptar tudo isso. Por exemplo, como que é uma biometria no WhatsApp? Ah, a gente vai ter que mandar um link, documentoscopia vai mandar um link, vai acompanhar o contrato. Então,  
**Rodrigo Silva De Carvalho:** A  
**Eduardo Costa:** a experiência muda e é uma jornada ponta a ponta. É, é uma coisa nova assim que não tem na Creditas. Então, com certeza dá mais trabalho comparado aos demais. Eh, mas a gente tem os exemplos, só que são sempre específicos, né? A gente não tem essa experiência ponta a ponta, por isso que é mais trabalhoso assim. E, por exemplo, quando a gente vai entregar na web ou no app, né, eh, tem um monte de componente que é de plataforma que já vai tá pronto. Então, eu quero fazer a biometria, a gente não vai ter que desenvolver nada, isso já tá pronto, já funciona na web e no app. Ah, vai ter que coletar dados adicionais, isso vai tá pronto, o contrato vai tá pronto. Agora, se eu quiser fazer todas essas operações no WhatsApp, não existe, não tem nenhuma jornada que a pessoa consiga eh conversando ali no no WhatsApp e fazer uma biometria, por exemplo. Então, teria que ser adaptado eh e construído.  
   
 

### 00:07:07

   
**Amanda Martins Castanheira:** Entendi. A gente pode levar levantar esse ponto também. A gente pode talvez começar com a parte captação em lead, como já tem hoje,  
**Eduardo Costa:** Что?  
**Amanda Martins Castanheira:** e o quanto a gente cria o resto da jornada em WhatsApp ou não. Mas o que eu lembro é a gente ter multicanais e um integrados, principalmente IBF e isso depois no resto do fluxo, né, que foi como a gente apresentou lá. Mas a gente pode perguntar assim se vai ser tudo 100% e começar o fim ou se pode ser também um canal que jogue pra web, fazer algum formato assim, porque eu não tô deixando de ser autoserviço, eu só tô direcionando para outro lugar, né?  
**Eduardo Costa:** Uhum. Porque na acreditas existe meio que um padrão que é seguido por várias estruturas que os BFS eles são construídos muito na visão de da experiência ali. Então, eh, inclusive a gente tem BFSs específicos paraa app, porque a experiência do app não é a mesma do da web sempre. E aí até se a gente fosse ter essa jornada ponta a ponta do WhatsApp, o fluxo muda muito, assim, a forma de você fazer biometria no WhatsApp, né, é muito diferente de fazer na web. Então, na teoria,  
   
 

### 00:08:32

   
**Amanda Martins Castanheira:** Угу.  
**Eduardo Costa:** a gente teria um BFF, um componente que ele faria orquestração no WhatsApp. A a gente não tá dizendo que a pessoa não poderia começar na web, depois ir pro WhatsApp e no app terminar, porque os componentes ali que tão processando por debaixo são os mesmos, mas esses componentes de cima, né, que que eles controlam a experiência aí aí tem essas diferenças. Eh, mas acho que pelo menos quando a gente for,  
**Amanda Martins Castanheira:** Так.  
**Eduardo Costa:** tava pensando, né, definir as entregas, eh, acho que é bom separar, sabe? Entregar a app e web é uma coisa, entregar no WhatsApp é outra, porque assim a gente consegue entregar faseado, é algo pra gente pensar.  
**Amanda Martins Castanheira:** Tá, é isso. A dúvida surgiu bastante agora essa semana sobre os canais. A Rafa, inclusive foi atrás do pessoal para entender no WhatsApp como seria o BFF. A gente ficou em dúvida se tem que criar um BFF único ou se tem que ser por jornada. Marcelo até comentou isso. Talvez tenha que ser por canal, né? cada BFF um canal. Como que a gente prioriza talvez em entre  
**Eduardo Costa:** É,  
**Amanda Martins Castanheira:** eles?  
   
 

### 00:09:51

   
**Eduardo Costa:** e a maioria desses BFFs já existe ou vai existir, mas esse detalhe a gente fala no na play que a gente vai ter agora.  
**Amanda Martins Castanheira:** Tá bom. Eh, oi, P.  
**André Paz:** E aí, pessoal? Atrasei um pouquinho e tava levando minha filha na escola,  
**Amanda Martins Castanheira:** Estamos  
**André Paz:** peguei engarrafamento, foi  
**Amanda Martins Castanheira:** tranquilo.  
**André Paz:** mal.  
**Amanda Martins Castanheira:** A gente tá tentando fazer uma versão aqui de roadmap para ter na MFLE. Eu te coloquei caso você quisesse participar também. Não entramos ainda aqui no roadmap.  
**André Paz:** Uhum.  
**Amanda Martins Castanheira:** A gente tava falando no tema de BFF. Eh, eu vou falar o que eu coloquei assim, tá muito da minha cabeça, tá? E aí por isso que pode ser que a gente mude tudo. Mas eu tinha colocado a criação do BFF, inclusive aqui e aí tá duas quatro semanas. E aí vai depender se é esse BFF único ou se são BFF separados. Personalização dos componentes com BFF. dando continuação nisso. Tem o novo RDA pré PQ aí não somos nós que estamos fazendo. É lá o time de program.  
   
 

### 00:11:10

   
**Amanda Martins Castanheira:** Não sei se faz sentido eu também estar aqui, mas foi o que eu pensei que que tá relacionado. Definição de steps da Lap e adequar a LAP. Criação de loss para autoecut. Esse aqui, enfim, com dúvidas. Criação das etapas de ofertas ali em proposa. Integração com orquestrador em paralelo. Parametrização de componentes com orquestrador. Criação da jornada tá aqui. Tap. Adequar pricing offers, integração compat e as melhorias ali na etapa de contrato  
**Eduardo Costa:** Aí  
**Amanda Martins Castanheira:** assinatura. O que que faz sentido aqui? que tá muito fora. Olha,  
**Eduardo Costa:** Então, o amarelinho ali, de fato, vai existir o novo mecanismo, né, de pré-aprovação que a gente vai usar. Só que o que o pessoal vai entregar é o mecanismo novo e a regra esis, que é o que tem hoje de pré-aprovação top e que considera só cenário de eh refinanciamento, quitação na reestruturação, né? Então, se o nosso objetivo também é ofertar o modelo de aditivo, é que esse negócio de CCB mãe vai mudar muito esses padrões de top, né?  
   
 

### 00:12:38

   
**Eduardo Costa:** Vai ser tudo um aditivo praticando. Na verdade, vai ser outro contrato, mas sem enfim, se a gente quiser oferecer o aditivo, a gente vai ter que estudar, eh, entender se a gente vai precisar colocar mais regras nesse pré-aprovação para colocar lá. Então, o que vai chegar pronto pra gente é uma pré-aprovação só se for ofertar top e reestruturação. Se for ofertar top e reestruturação e aditivo, não vai ter. Isso é algo que a gente tem que puxar, conversar com a área de negócio, levantar as regras e depois se for o caso alterar nesse sistema de para aprovação. Então, eh, eu imagino que vai precisar ter um esforço nosso também.  
**Amanda Martins Castanheira:** Se for tudo CCB mãe, aí não precisaria, né? Porque vai tudo virar reestruturação. Certo?  
**Eduardo Costa:** Então, mas a gente vai converter aí, então a gente vai precisar converter os contratos antigos em CCB manha.  
**Amanda Martins Castanheira:** É,  
**Eduardo Costa:** a gente  
**Amanda Martins Castanheira:** tô pensando. Se for esse o caso aí já estaria pronto,  
**Eduardo Costa:** é  
**Amanda Martins Castanheira:** certo?  
**Eduardo Costa:** até simplificaria, não precisa, a gente meio que deixaria de ofertar os modelos de aditivo como é hoje, mas eu só não sei se tem algum caso que ah, não, porque todo mundo que pode fazer o top editivo, ele pode fazer o topup reestruturação.  
   
 

### 00:14:04

   
**Eduardo Costa:** Isso só não faz porque tem a questão de documento, tem a questão de taxa, etc. Mas, mas pode ser um caminho mesmo a gente não ter essas regras adicionais, mas aí tem que ter a premissa que todo contrato que chegar a gente vai ter que converter ele nessa estrutura da para CCB mãe, né?  
**Amanda Martins Castanheira:** Pass. Yes.  
**André Paz:** Eh, o lance de todo contrato chegar a converter na estrutura da CCB mãe, acho que para TopAP é um negócio OK. a gente passar a burocracia toda pro cliente, por exemplo, só porque ele solicitou uma alteração de vencimento, me parece um overkill, talvez do problema ali, poderia trazer algumas dores. Mas o que eu ia comentar é só porque assim, um uma consequência da gente, na verdade modelar que tudo vai ser reestruturação é a questão do aumento do uso do caixa da SCD, certo? Eh, do que eu tinha entendido daquela conversa com risco, na verdade, a única coisa que eles avaliam é se pode fazer um top ou não. E para eles tanto faz o o como. E aí a decisão do como é um problema secundário que já não tá envolvendo mais risco, é mais uma questão nossa de estratégia, de experiência do cliente, tem outros fatores envolvidos ali. E aí dentro do estratégico, eu acho que esse é um ponto que a gente não pode perder do radar.  
   
 

### 00:15:33

   
**André Paz:** Reestruturação põe pressão no caixa da SCD. Ele tá condicionado a ter disponibilidade de caixa, ao fluxo de sessão todo. Então pra gente colocar isso como estratégia de F, eventualmente pode vir a ser criticado depois pela dificuldade com que causa no caixa da SCD.  
**Amanda Martins Castanheira:** Sim, a gente não definiu ainda. O Margulhes levantou esse ponto também que a gente tava com a Camila de todo o tap virar reestruturação, mas a gente não bateu martelo, tá? Aí tem que avisar ali também de otimização de caixa se isso acontecer. Mas eu só tá realmente pensando, se for o caso, aí usaria o a versão que tá sendo criada lá. Vou deixar aqui então que se não for a gente vai ter que mexer,  
**Eduardo Costa:** É porque,  
**Amanda Martins Castanheira:** certo?  
**Eduardo Costa:** por exemplo, em home equity só existe top em um único modelo, né, que é esse equitativo. Então, se a gente simplificasse em alto, aí viraria meio que um padrão. Top é um único modelo, tá? Sempre cria ali uma CCB nova e tem um requisito de est com a CCB mãe, etc. Mas é isso, se a gente ainda quiser ter essa opção do aditivo, né, até para não correr o risco que o pais falou, a gente tem um esforço a mais, que é trazer essas regras de aditivo, garantir que esse modelo continue funcionando.  
   
 

### 00:17:12

   
**Eduardo Costa:** Aí isso afeta alguns fluxos, afeta a pré-aprovação, afeta a forma de calcular a oferta. Eh, aí a gente tem regra específica de de modelo aditivo, né? tem específica de fundo, específica de não sei o quê. Então é como se fosse um produtinho novo ali, né? Se a gente for trabalhar com ele, uma mais. Fora aquela inteligência, né, que a pessoa poderia ser aprovada em mais de um modelo e aí a gente vai ter que ter inteligência de escolher qual deles usar, né? Isso talvez teria que tá encapsulado em alguma política, alguma coisa assim.  
**Amanda Martins Castanheira:** Sim, eu vou deixar aqui então que aí é melhor deixar com mais esforço e depois se não precisar a gente retira, tá bom? e criação BFF, parametriização, definição do steps da LAP que eu aqui essa definição do steps da lap, tá certo? Faz é uma definição ou é uma adequação?  
**Eduardo Costa:** Então isso é basicamente como se fosse o desenho do workflow, né? Então esses steps são as tarefas de um workflow completo. Na nova esteira de auto equity, que é a primeira originação, eles têm até uma planilha, né, que a Valéria compartilhou ali no canal, que tem, sei lá, 20 etapas, né?  
   
 

### 00:18:41

   
**Eduardo Costa:** Só que essas 20 etapas é um fluxo de primeira originação, num fluxo de reestruturação, especificamente se fosse só top desse tipo, o fluxo vai vai talvez seja um pouco diferente. Então é é mais a gente estudar o fluxo e entender como que vai ser. Então faz sentido, tá?  
**Rodrigo Silva De Carvalho:** Eu fico me perguntando só, Amanda, se como é um report mais extivo se a gente precisa entrar nessa granularidade de detalhes no ro que até o dos itens que estão aqui, a gente ainda entra no consenso de que tem coisa que precisa ser discutida, né? se eventualmente vai entrar agora, se não vai, se vai ser feito aqui, se vai ofender o trabalho que vai ser feito lá em otimização de caixa e assim por diante. É, o que se espera no final do Q2 é a gente ter a jornada de top, app, web, e aí a gente falou aqui de WhatsApp, mas ainda tá meio numa zona cinzenta, mas é ter jornada de top no app, no web e na operação, assim de de grande entrega, de grandes marcos. É isso que a gente teria no final de Q2.  
**Amanda Martins Castanheira:** Isso aí. Eh, eu  
**Rodrigo Silva De Carvalho:** E mas a gente acredita que consegue fazer isso até o final de  
**Amanda Martins Castanheira:** é  
   
 

### 00:20:17

   
**Rodrigo Silva De Carvalho:** Q2.  
**Marcelo Lucio Onofre Nogueira:** nosas próprias referências  
**Amanda Martins Castanheira:** espero que  
**Rodrigo Silva De Carvalho:** Uma coisa, uma coisa é o desejo, né?  
**Amanda Martins Castanheira:** sim.  
**Rodrigo Silva De Carvalho:** Outra coisa é de fato que a gente vai conseguir tracionar e alcançar.  
**Marcelo Lucio Onofre Nogueira:** Prontinho.  
**Eduardo Costa:** É o o que eu tava dizendo,  
**Amanda Martins Castanheira:** Sim. M.  
**Eduardo Costa:** o que me deixa mais recioso é ter experiência no WhatsApp de alto serviço. Eu acho que é um esforço bem considerável assim, porque o que eu falei, a gente vai precisar definir alguns padrões até meio que para acreditas em relação a isso, porque não tem essa experiência. Acho que isso é o que me deixa mais preocupado assim de 5, a gente considerar todos os canais já entregues. Eh, não que na web não tenha seu desafio, mas eu acho que paraa web, no app é algo comprável ainda.  
**Amanda Martins Castanheira:** Mas  
**Marcelo Lucio Onofre Nogueira:** Ah, mas pro com app com viw, né? ou nativa que aí também é mais é mais um desenvolvimento apartado  
**Eduardo Costa:** Eh,  
**Marcelo Lucio Onofre Nogueira:** aí  
**Eduardo Costa:** Sì.  
**Rodrigo Silva De Carvalho:** Qual é o canal que a gente teria maior número de, vou chamar de, não é conversão, mas de conversões de entrantes ali para fazer top ou qualquer outro tipo de reestruturação.  
   
 

### 00:21:36

   
**Amanda Martins Castanheira:** É difícil comparar hoje porque não não tem todo o fluxo 100%, mas eles começam por lead form e app. Tem as duas entradas.  
**Rodrigo Silva De Carvalho:** Qual é o canal que é mais usado hoje da  
**Amanda Martins Castanheira:** Eu acho que é o é eu acho que  
**Rodrigo Silva De Carvalho:** Acredita?  
**Eduardo Costa:** é web de longe assim,  
**Amanda Martins Castanheira:** é o L de  
**Eduardo Costa:** eh,  
**Amanda Martins Castanheira:** F.  
**Eduardo Costa:** é o novo contrato na web, mas uma vez que a pessoa tem um contrato, ela tem uma adesão bem maior a app, porque ela já acessa o app para acessar boleto, fazer gestão ali do contrato dela. Por isso que quando a gente tem essas iniciativas de gestão de contrato tende a priorizar uma experiência na web. Não que de fato é um o pessoal vai usar mais, mas é algo que para onde a gente quer ir, por exemplo.  
**Rodrigo Silva De Carvalho:** É, eu acho que assim é essa é uma boa pergunta a ser respondida, Nanda, porque fazer todos os canais até o final de Q2 me parece eh desafiador demais com tudo que a gente tem com o time que tem. Eh, e aí o primeiro canal a entrar deveria ser uma avaliação mais estratégica ali, que a gente deve ter diferentes perfis, né? O o lead pra gente, qual é o canal que ele mais usa?  
   
 

### 00:22:56

   
**Rodrigo Silva De Carvalho:** É web ou app? Já para um cliente consolidado, qual é o canal? Ele é um nosso cliente é um perfil mobile force, de fato, ele sempre vai estar no app e eventualmente ele vai usar web.  
**Amanda Martins Castanheira:** Eu deixei aqui um asterisco pra  
**Rodrigo Silva De Carvalho:** Então, Ah.  
**Amanda Martins Castanheira:** gente analisar qual o primeiro canal,  
**Eduardo Costa:** Hoje tem muita experiência de gestão de contrato ativo que só tem no app,  
**Amanda Martins Castanheira:** mas  
**Eduardo Costa:** tipo, sei lá, pegar o boleto,  
**Amanda Martins Castanheira:** é  
**Eduardo Costa:** acho que não tem na web ele saber dados contrato, tal. Eh,  
**Amanda Martins Castanheira:** segunda via antecipação,  
**Eduardo Costa:** é,  
**Amanda Martins Castanheira:** é tudo  
**Eduardo Costa:** e é o inverso de quando a pessoa contrata. Contratar contratando a primeira vez tem quase nada no app, tipo, praticamente não tem tudo na web para todos os produtos.  
**Rodrigo Silva De Carvalho:** Pois é, isso ajuda a responder algumas perguntas. Quando a gente tá falando de estruturação e reestruturação, é cliente que já tá aqui dentro, aliás, reestruturação, né? Lento que já tá aqui. Esse cara vem pelo canal do do Mobo. Em teoria, deveríamos priorizar a entrega no Mobel.  
   
 

### 00:24:13

   
**Rodrigo Silva De Carvalho:** Mesmo que por trás, e a gente sabe disso, né? mesmo que por trás a gente comece a projetar as soluções BFF, entre outras coisas, olhando para todos os canais, mas como entregável de fato, o primeiro canal seria o mobile. E aí as próximas evoluções para cada um dos canais, web, mobile e assim por diante. Para parcerias, eu posso estar, pode ser falta de conhecimento mesmo, mas para parcerias não tem jornada, certo? O que a gente vai entregar aqui é um canal de entrada via PI e o cara vai submeter pra gente. É isso, assim como é hoje. Então, dependendo do volume e do quanto vai ter de de retorno com relação a isso, pode ser um canal ser colocado no meio do caminho aí se já estiver pronto.  
**Eduardo Costa:** É, hoje não tem nada de experiência top assim, canal, nada customizado para parceiro, né? Вот.  
**Amanda Martins Castanheira:** Não, eu ia ia falar só lembrando que pode ser que entre primeiro um canal, depois outro, mas a gente vai ter que de alguma forma construir que atenda tudo, sabe?  
**Rodrigo Silva De Carvalho:** Sì.  
**Amanda Martins Castanheira:** mesmo que seja aula depois a outra ter toda essa arquitetura que um dia vai ter o WhatsApp inteiro, um dia vai ter app, um dia vai ter web.  
   
 

### 00:25:26

   
**Amanda Martins Castanheira:** Nesse  
**Rodrigo Silva De Carvalho:** É, tem outro ponto que a gente tem que levar em consideração, né? Q2 a gente tá falando de abril,  
**Amanda Martins Castanheira:** sentido.  
**Rodrigo Silva De Carvalho:** mai, junho, que já tá na cara do gol praticamente. Tem vários feriados prolongados em abril, maio tem também. Então, essas coisas vão só comendo tempo de trabalho assim, sabe?  
**Marcelo Lucio Onofre Nogueira:** Tem tem a copa aí.  
**Amanda Martins Castanheira:** Ixe,  
**Rodrigo Silva De Carvalho:** É,  
**Eduardo Costa:** Ma copo jog à noite,  
**Amanda Martins Castanheira:** já.  
**Rodrigo Silva De Carvalho:** é que é que eu acho que os jogos vão eh vão ser todos fora do horário, na verdade.  
**Eduardo Costa:** né?  
**Amanda Martins Castanheira:** Ah,  
**Marcelo Lucio Onofre Nogueira:** Mas tem um esquente.  
**Amanda Martins Castanheira:** que bom.  
**Marcelo Lucio Onofre Nogueira:** Eu esquente antes ainda.  
**Amanda Martins Castanheira:** Tem o pré e tem o póscopa, né? Eh, eu acho que a gente vai ter que marcar mais uma conversa que tem a planinha. Agora posso ver uma de segunda? Eu sei que é ruim. Ou vocês querem fazer assíncrono, a gente vai conversando.  
**Eduardo Costa:** É, eu eu acho que é importante nessa definição de entregáveis e o que a gente vai fazer, a gente adicionar essa variável dos canais, porque senão fica intrínseco que vai funcionar para tudo, vai funcionar no WhatsApp, vai funcionar fluxo de parceria,  
   
 

### 00:26:32

   
**Eduardo Costa:** etc. Então, eh, acho que vale só confirmar mesmo aonde traria mais valor, que é a provocação que o Rodrigo trouxe. Se de fato é no app, que tudo que é conversado, experiência e tudo mais desenho, a gente sempre tá falando só de app, né? se de fato éonde a gente deveria mirar e priorizar e ter isso cl pra gente conseguir fechar essa versão assim. Eh, por exemplo, se a gente foca no app, aí eu acho que a gente tem que pôr ali no roadmap dizendo, a gente vai entregar primeiro no app e sei lá se se tem valor ali, ter experiência no WhatsApp, a gente vai fazer em seguida, vai fazer depois. O que que melhor? Entregar todos os as renegociações no mesmo canal ou eu entregar  
**Rodrigo Silva De Carvalho:** Ja.  
**Eduardo Costa:** uma renegociação em todos os canais, né? Acho que isso vai ajudar a gente a definir a prioridade.  
**Rodrigo Silva De Carvalho:** E aí eu junto com isso, acho que dá para enxugar na visão do roadmap, mano, tentar ser mais primeiro mais conservador nos prasmos de acordo com a estratégia que a gente adotar. E honestamente não sei se a gente precisa entrar em tanto detalhe nessa visão mais executiva aqui. Acho que para dentro de casa isso é muito importante, mas nesse material eu acho que não.  
   
 

### 00:27:55

   
**Marcelo Lucio Onofre Nogueira:** Só um ponto aqui também que a questão da da adequação definição da dos steps na Lap. O o time de Core Company est trabalhando no tempo por ali, mas acho que eles precisam definir algum padrão de como é que a gente vai usar, de como é que vai ser o que que eles estão pensando para para uso, ou senão vai nascer fluxos e workflows ali totalmente distintos e e e bagunçados ali, né? ah, o que que o que que é que precisa ter no Tempora, o que é que vai ter, quais são as aplicações que pode chamar, ter responsabilidades, eh, sei lá, qual é o STK que a gente tem que usar em cada uma delas? Enfim, eu acho que esses patrõezinhos aí precisa estar definido, né? ou é uma atividade do nosso time. Acho que a atividade do nosso time seria verificar o fluxo, né, como é que é o top e de fato cadastrar na ferramenta, né, fazer o a configuração na ferramenta dos steps. Mas assim, depende do padrão que tá que vai ser utilizado, né?  
**Eduardo Costa:** Sim. Não, é isso mesmo. A ideia é que eles definam os padrões e a gente discuta com eles para seguir baseado no nas sugestões deles.  
**Marcelo Lucio Onofre Nogueira:** Boa, porque a gente nem consegue avançar para essas essas atualizações ali da Lápis se não tivesse definido, né? Que eu acho que tem um time tá trabalhando com isso,  
**Eduardo Costa:** Sim,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Eduardo Costa:** acho que a gente tá num momento que é pouco produtivo a gente começar a mexer nisso  
**Marcelo Lucio Onofre Nogueira:** Ah,  
**Eduardo Costa:** agora.  
**Marcelo Lucio Onofre Nogueira:** então porque não ele não não fica ali em paralelo, sabe? poderia ficar mais na frente ali arrastar essas essas barrazinhas ali mais paraa frente.  
**Amanda Martins Castanheira:** Eu vou mexer aqui e crio uma versão. Aí eu compartilho com vocês. Partiu. Obrigada.  
   
 

### A transcrição foi encerrada após 00:30:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
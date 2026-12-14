# ð Anotações  

 6 de out. de 2025

## Auto Equity - Foundation, Backlog

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Daniela Borges~~](mailto:daniela.borges@creditas.com)

Anexos [Auto Equity - Foundation, Backlog](https://www.google.com/calendar/event?eid=NTIzZzYyNnBwZmdlYW8zN2lrNW1rMW45OHIgam9zZS5jb3N0YUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.g3ergl8ewxl8) 

  

### Resumo

Ronaldo Dias resumiu que a equipe de fundação decidiu priorizar a unificação dos orquestradores em vez de focar no Camunda, buscando um novo padrão para ganho em Dev Experience. Eduardo Costa e Aurelio Saraiva discutiram a complexidade de usar componentes de plataforma como fonte primária de dados, propondo uma abordagem gradual para a migração e escrita de dados no core, além de lidar com a ausência de dados históricos completos na plataforma. Os principais pontos discutidos foram a unificação dos orquestradores, a utilização de componentes de plataforma como fonte de dados, os desafios da migração de dados no core e a necessidade de uma data de corte para dados antigos.

### Detalhes

  - **Orquestradores e Camunda** Ronaldo Dias resumiu que a equipe de fundação discutiu caminhos para os dois orquestradores atuais, controlando o fluxo de alto, e a questão do Camunda. Foi concluído que focar no Camunda não faria sentido no momento, pois ele está associado à distribuição de leads e haveria retrabalho com o CJ Tools. A unificação dos orquestradores foi a prioridade, com o objetivo de criar um novo padrão e adaptar os sistemas a ele, buscando ganho em Dev Experience.
  - **Utilização de Componentes de Plataforma como Fonte Primária de Dados** Eduardo Costa levantou a questão de usar componentes de plataforma como fonte primária de dados, como os dados de "download application", "persons", "asset" e "aquisição". Eles explicaram que esses dados estão presentes, mas não em 100% do tempo, pois são replicados e não cobrem a totalidade dos dados ([00:01:27](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.4uvsxgvacou8)). Aurelio Saraiva e Eduardo Costa concordaram que definir a ordem de utilização desses componentes seria um backlog contínuo para a equipe.
  - **Impacto nos Orquestradores e Estratégias de Migração de Dados** Ronaldo Dias questionou se haveria interseção entre a orquestração e os componentes de plataforma, visando evitar retrabalho ([00:03:03](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.ycnirm30cb36)). Eduardo Costa explicou que os orquestradores já trabalham com o Application ID da plataforma e utilizam um "gateway" (o auto refin) para acessar dados da plataforma e do core, sem integração direta com este último ([00:06:28](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.btqnb7vjfmmr)). Isso permite que evoluções nos dados não impactem os sistemas externos ([00:07:59](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.85eu4m2qn63v)). Para a migração, uma estratégia proposta é, ao invés de reescrever o core, fazer com que as entidades de domínio, ao invés de buscarem dados do banco, façam um "get" em APIs externas para dados de plataforma ([00:09:29](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.n20lfmhanhk8)).
  - **Desafios da Migração de Dados no Core** Eduardo Costa detalhou que a estrutura do core é complexa, com dados de participantes e veículos espalhados por diversas tabelas, usadas em diferentes etapas do fluxo ([00:10:44](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.eau200lammhe)). Isso significa que a migração de dados de, por exemplo, veículos, exigiria trabalhar em múltiplas tabelas. Aurelio Saraiva pontuou que essas tabelas contêm informações inerentes à etapa e não podem ser simplesmente eliminadas ([00:11:56](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.9hdz803q7g3e)). Eles também discutiram a necessidade de uma abordagem gradual para a escrita de dados, escrevendo tanto na plataforma quanto na tabela local inicialmente para manter a retrocompatibilidade.
  - **Versionamento e Dados Históricos** Ronaldo Dias perguntou sobre a versão de "person" e se a migração para a V2 seria viável; Aurelio Saraiva indicou que a V2 traria complexidade devido às restrições de escrita ([00:14:05](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.3eaohc2tdimu)). Uma preocupação principal é a ausência de dados históricos completos na plataforma, com dados mais concretos a partir de 2021 ([00:15:17](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.eusppv5jwxt0)). Eles reconheceram o desafio de lidar com dados antigos, que não foram migrados retroativamente, e a necessidade de uma estratégia para o passado, seja repopulando-o ou mantendo a compatibilidade.
  - **Proposta de Data de Corte e Próximos Passos** Aurelio Saraiva sugeriu a implementação de uma data de corte, a partir da qual dados mais antigos não seriam mais acessíveis via MDO, evitando um esforço massivo de migração retroativa ([00:16:44](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.yqv8hopkit5p)). Essa abordagem simplificaria o processo e reduziria a complexidade para a equipe, alinhando com os stakeholders sobre o acesso a dados antigos e novos ([00:18:51](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.75az03jbo306)). Ronaldo Dias propôs um próximo encontro para aprofundar a discussão sobre documentos e a estratégia da data de corte, além de focar na arquitetura de unificação dos orquestradores, possivelmente com um "spike" para estruturação inicial ([00:19:42](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.ysb1g266j2yq)). Eles concordaram em unificar os orquestradores copiando o código, o que evitaria o risco de não lançar uma solução completamente nova e atrasar ganhos ([00:22:12](https://docs.google.com/document/d/1YXm8eECqgyNEHv0-41KiI_GDGmsG_WawEbd4tllKrP4/edit?ouid=108913238464406425154#heading=h.oe8oruuq2lxa)).

### Próximas etapas sugeridas

  - Aurelio Saraiva vai alinhar com os stakeholders para estabelecer uma data de corte para acesso via MDO e evitar a retrocompatibilidade.
  - Eduardo Costa vai compartilhar links com Ronaldo Dias.
  - Aurelio Saraiva, Eduardo Costa e Ronaldo Dias vão se reunir às 13h para definir a estratégia para os componentes da plataforma antes de levar para o time.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pXRMEIVPftoaboUvy10nDxIWOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 6 de out. de 2025

## Auto Equity - Foundation, Backlog - Transcrição

### 00:00:00

   
**Eduardo Maçan:** ligar porque pelo menos o restinho a gente  
**Ronaldo Dias:** boa. Então, mas vou tentar resumir um pouco do que a gente falou, tá? Até legal porque aí o aí haja a captura, né? A gente discutiu entre os caminhos, principalmente pro time de foundation, né? Eh, que teria a parte dos dois orquestradores, né? Que hoje controlam ali o o fluxo de alto, né? Eh, e trouxe também a questão do Camunda, né? Porque atacar os dois orquestradores não muda em nada eh o uso do Camunda, né? Porém, olhar pro Camunda tá muito associado hoje à distribuição de leads, a carterização surprise, porque eu é uma das features que ele tem lá dentro dele, né? E hoje não faria sentido a gente olhar para isso, porque em CJ Tools a gente vai eh já ter um trabalho de criar uma estrutura eh cross creditas ali, né, para para os diferentes produtos com esse intuito. Então, fazer qualquer coisa agora, a gente estaria tendo um retrabalho depois eh para se adaptar. Então, está fazendo mais sentido a gente não focar no Camunda nesse primeiro momento e focar eh na parte dos orquestradores em si. Tá, a gente falou de unificar eles, mas não de unificar eles porque acho que hoje eles têm alguns problemas que eles não estão muito padronizados, tem uma algumas dificuldades ali.  
   
 

### 00:01:27

   
**Ronaldo Dias:** E o ganho real de de Dev Experience viria da gente criar um modelo mais facilitado, né, pro resolvedor eh e acrescentar funcionalidades ali usando essa estrutura, tá? Então o resumão da ópera que eu capturei foi isso, né? Talvez o foco, nosso foco em Q4C a unificação dos dos orquestradores de não ser uma orquestração, não ser uma migração da gente criar um padrão novo e adaptar esses esses sistemas eh nesse padrão novo. E é isso. Alguém tem lembra de algum ponto relevante que falamos ou discorda de algo do que eu comentei?  
**Aurelio Saraiva:** Tá resume bem.  
**Ronaldo Dias:** Ou então acho que a IA pegou. Então pode falar  
**Eduardo Costa:** A gente tá pensando muito sobre iniciativas do time de de ainda eu tô meio confuso, né, de fundação. Eh, a gente tinha concordado que uma tarefa assim que com certeza é é bastante importante é sobre utilizar os componentes de plataforma como a fonte primária dos dados. Então, a gente tá falando de download application, de persons, de asset, eh, até mesmo a entidade de aquisição, que tem os dados do lead que hoje o cor aplica e até o contexto de documento, por exemplo. Eh, lembrando que hoje esses dados estão lá, né, só que eles não estão em 100% do tempo, né, eles são replicados e não é 100% dos dados.  
   
 

### 00:03:03

   
**Eduardo Costa:** Eh, então quando a gente fala dessas iniciativas, né, de usar esses componentes como fonte primária na divisão de times, a gente entende que isso ficaria qual dos dois contextos ali?  
**Aurelio Saraiva:** Conte qual a utilização dos componentes.  
**Eduardo Costa:** E e dá para dizer que esse é um backlog de todo quarter aí, certo? Para esse time, tá?  
**Aurelio Saraiva:** Sim, isso é definir a ordem ali, né?  
**Ronaldo Dias:** Sim. Eh, o Vocês  
**Eduardo Costa:** Então, para esse time tá mais fácil definir os objetivos, né? Talvez a a adução seja muito mais a estratégia e a prioridade, a ordem, né?  
**Aurelio Saraiva:** a gente tinha falado de documento porque o modelo mais fácil pro time engajar, entender e começar a entender a suação, apesar que não vai trazer um ganho tão fenomenal de cara, né, em termos de redução de complexo alc, mas ajuda o time a se ambientar, né? Aí o ponto é eh asson e low application, né?  
**Ronaldo Dias:** vem? tem alguma intersecção muito grande dentro de orquestração com essa parte de de componente de plataforma. Hoje a gente transita nesses eventos, eu não sei como é que tá os orquestradores hoje, tá? A gente transita dados ou tá acoplado com com algum já tá usando alguma referência de de ids de plataforma, como que tá isso?  
   
 

### 00:04:37

   
**Ronaldo Dias:** Porque acho que isso é legal também pra gente não querer, não pensar um pouco para tá já construir talvez, sei lá, um evento que hoje transita eh um core person, sei lá, será que ele não deveria estar transitando  
**Aurelio Saraiva:** Так.  
**Ronaldo Dias:** um person e a gente já fazer essa transição pensando no person ID, porque senão a gente vai reestruturar de um lado e o tipo de core vai ter que depois mudar em cima do código que a gente acabou  
**Eduardo Costa:** Eu vou compartilhar o material e explicar para vocês.  
**Ronaldo Dias:** de reescrever, sabe?  
**Eduardo Costa:** Calma aí. Putz, é computador novo. Vou compartilhar a tela. Vou precisar da permissão e eu acho que eu vou ter que sair e entrar aqui. Pera aí, deixa eu ver.  
**Ronaldo Dias:** Beleza.  
**Eduardo Costa:** Ah, vamos lá. Estão vendo a tela?  
**Aurelio Saraiva:** Eh, sì.  
**Ronaldo Dias:** Sì. M.  
**Eduardo Costa:** Beleza. Aqui até falando dos dois arquitadores, né? São esses dois sistemas aqui, ó. Chama long simulation auto refim, long formalization. E na época que foi feita essa divisão, foi muito pensado nas etapas da esteira, né?  
**Aurelio Saraiva:** M.  
**Eduardo Costa:** Então aqui a entrada do lead até de fato a proposta que é análise de crédito, né?  
   
 

### 00:06:28

   
**Eduardo Costa:** Enquanto que de formalização é tudo pós formalização aí que tem dados todo um contexto de historia, contrato, etc. Eh, beleza. Tá tá tá tá aí sobre a pergunta do do Ronaldo, né? Hoje esses orquestradores eles eh eles trabalham com dois IDs. Eles trabalham com o ID novo de plataforma, que é o Application ID, só que tem alguns eventos que ele recebe o application id. Mas isso não necessariamente é um problema, tá? Porque assim, hoje eh existe esse sistema aqui que tá em verde, que é o auto refin. Eh, um dos um dos objetivos desse serviço do DFNPI é ele ser um como se fosse um gateway, né? Então, hoje ele ele sabe responder os dados de low application, de application a partir do edu e do antigo. Então você pode pedir os dados pela Low Application ou pela application, tá? E hoje ele, primariamente, ele pega os dados de plataforma, então ele constrói uma entidade bem grande que tem todos os dados ali e os dados que são muito específicos do core ele também acessa. Ou seja, é todos os novos sistemas, incluindo os orquestradores, eles não sabem, eles não se integram no core, eles não conhecem o core e eles não se integram com plataforma, ele não faz um get verso, ele não faz  
**Aurelio Saraiva:** Não.  
   
 

### 00:07:59

   
**Eduardo Costa:** um get no application, ele sempre passa por esse gate, digamos assim, que ele agrega os dados. Então isso é bom porque eh qualquer evolução que a gente faça em relação a esses dados, a gente tem os sistemas muito baseados em um contrato nosso de alto e não contrato do core ou contrato de plataforma. Então eh de migrar os dados do core, ele não gera nenhum impacto para esse sistema de fora, porque hoje eles eles já estão passando por um gate e e ele vai resolver assim, então não gera esse tipo de problema.  
**Ronaldo Dias:** Não, então show que isso faz é que são só os novos, né, os sistemas antigos, tá?  
**Eduardo Costa:** É.  
**Ronaldo Dias:** Então, mas já é um bom caminho, porque querendo estratégia simplifica bastante o que a gente quer fazer ali no estrangulamento dos dados, né, do do levar para plataforma, né?  
**Aurelio Saraiva:** อ  
**Eduardo Costa:** É, aí assim, uma uma das ideias que a gente tinha pensado sobre a a melhor forma de deixar de salvar dados no core e em plataforma eh seria não quebrar os contratos e as implementações no core, porque isso seria um trabalho muito grande. Então, eh, tem um desenvolvimento que já foi feito no core, que é assim, quando ele vai pegar os dados de asset, eh, isso, só que é feito só em uma parte do fluxo no core, não todas, ele não vai mais nas tabelas do core, eh, ele ele faz um get para uma PI externa.  
   
 

### 00:09:29

   
**Eduardo Costa:** Isso é meio transparente em nível de código. Você chama ali uma entidade de domínio e ao invés de ela fazer um select do banco, ela vai numa PI externa. Se a gente conseguisse fazer isso pros demais dados, eh, a gente conseguiria usar dados fora do core sem necessariamente reescrever ele, digamos assim, né? O core ele é muito orientado a entidades de domínio, né? Então, eh, e elas são usadas em vários e vários lugares do código. Então, se a gente conseguisse, tipo, toda vez que alguém pega lá a entidade application e pega um dado de pessoa, ao invés de ele fazer um select, na verdade ele tá fazendo um get ali para uma outra PI, pode ser uma estratégia de não ser um um esforço tão grande assim de refazer o cor inteiro e a gente já tirar os dados de lá.  
**Ronaldo Dias:** У  
**Eduardo Costa:** M.  
**Aurelio Saraiva:** e dizer que eu gosto, eu gosto de da gente tentar fazer isso aí, né? Eu acho que a gente só teria problema nos casos que a gente tá fazendo agregação, né, como se fosse tabelas, né? Mas eu não sei o quanto que a gente usa isso, mas deve ser pontual. Eh, o que eu ia comentar, a gente consegue também nessa mesma estrutura de domínios, né, do fazer a escrita, né, a escrita, como é que tá funcionando?  
   
 

### 00:10:44

   
**Aurelio Saraiva:** Ou escrever, por exemplo, você falou do deit ali, né? Beleza, eu faço um get e no caso de um pet ou um outro tipo de estrutura, como é que a gente tá? A gente chegou a fazer alguma coisa ou não chegamos a fazer nada?  
**Eduardo Costa:** Não, também dá. Tipo, ele passaria meio que por uma adapter, digamos assim, né?  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Eh, e são vários dados. Só que aí tem um problema, né? Eu vou compartilhar de novo aqui o outro documento. Eh, uma coisa que dificulta muito o core, que talvez até em home é parecido como foi feito, né? Esse esse material aqui, eu comecei a fazer ele acho que o mês passado para dar uma visão inicial pro time de dados sobre eh os dados que hoje tem no core e que eles deixariam de existir. Qual que é o problema do core? Quando a gente fala de dados de participantes, eles não estão em uma tabela. Eles estão em várias.  
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Quando eu falo de dados de veículo, eles não estão em uma tabela de veículo, eles estão em várias. Então, por exemplo, essas tabelas aqui, elas são usadas quando a a proposta tá na etapa de crédito.  
   
 

### 00:11:56

   
**Eduardo Costa:** Aí essas tabelas aqui, essa tabela é usada quando tá na etapa de contrato. Essa daqui é numa etapa pós contrato, no fim do fluxo. Aí essa etapa aqui é um é um fluxo paralelo lá de probabilidade de atendimento e assim vai. Então o mesmo vale paraa simulação de empréstimo, tá? espalhado em várias tabelas, as pessoas em várias tabelas, até os documentos tem mais de uma. Então, acho que isso que é uma das dificuldades do core. Você não tem o dado em uma única tabela. Então, conforme vai avançando na esteira, ele vai salvando dados em outro lugar e aí esse dado é o mais confiável. Então, se a gente fala de, por exemplo, eu não quero mais ter dado de veículo no core, a gente teria que trabalhar em cima de todas essas tabelas, porque vão ser usadas ao longo do fluxo. Isso se a gente não remover algum algum fluxo do core que usa essas tabelas, né?  
**Aurelio Saraiva:** Tá. Eh, o ponto que essas tabelas não guardam só dados de veículo, né? Eles guardam outras informações que são inerentes do da etapa que tá, né?  
**Eduardo Costa:** Eh, por exemplo, ó, essa tabela de Isso, por exemplo, a tabela de applications, ela tem dados de veículo, mas ela tem dados da application também.  
   
 

### 00:12:57

   
**Aurelio Saraiva:** Aí não dá para matar, aí não dá para matar a tabela, por exemplo.  
**Eduardo Costa:** Então, tipo assim, se eu quero migrar long, eu vou mexer nessa tabela e eu eh que tem d e que tem dados de veículo ali.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Então, o mesmo vale para outras também.  
**Aurelio Saraiva:** É, é, tô pensando se talvez a gente, talvez a estratégia de só modificar no domínio não seja mais adequada nesse caso aí, né?  
**Eduardo Costa:** Tipo, a tabela de CCB é um agregado de tudo, assim, eh, na raiz você tem uma foto de tudo que foi salvo, então tem dados misturados.  
**Ronaldo Dias:** Ja.  
**Aurelio Saraiva:** Talvez a gente tenha que ir direto no use case das dessas aplicações, né? e consultar os dados na diretamente nas plataformas, né? Consultar os dados da tabela e devolver os valores e agregar, né? Por mais que tá retornando, por exemplo, o nome do veículo na tabela, né? Só que eu vou sobreescrever pelo dado que eu tô batendo na IPI de assets, né? Por exemplo, eh, não sei, pensar em algumas estratégia aí, porque a gente tem que pensar também na parte de escrita, né?  
**Eduardo Costa:** Eh Ja.  
**Aurelio Saraiva:** A hora de eu escrever os dados, né?  
   
 

### 00:14:05

   
**Aurelio Saraiva:** Eu preciso escrever tanto em plataforma quanto na tabela local inicialmente, né? Tipo, não dá pra gente simplesmente substituir a escrit 100% plataforma e não usar mais a tabela de de uma hora para outra. Não precisa fazer  
**Ronaldo Dias:** É, muito provavelmente é um movimento gradual, né? mantendo retrocompatibilidade. Eh, umas dúvidas, gente. Primeiro, só por garantia, qual versão de person? Eh, se a gente não tiver na última versão, seria um bom momento para migrarmos ou a gente estaria complicando demais a coisa aqui?  
**Aurelio Saraiva:** a gente até discutiu isso aí no time da USA, né? Mas e assim, o melhor é usar V1, tá? Aliar V2.  
**Ronaldo Dias:** Tá.  
**Aurelio Saraiva:** V2. Aí vai trazer um complexidade que eh a as próprias restrições que tem na person na Pon V2 ali eh não permitiria que o C escrevesse no universo diretamente dia que tá hoje.  
**Ronaldo Dias:** Boa. Não, bel. Então, já vou até colocar uma premissa aqui. Premissa person. Eh, outra dúvida, eh, se em alto rolou um movimento de levar o passado todo paraa plataforma, porque isso muda também um pouco da da estratégia de implementação, tá?  
   
 

### 00:15:17

   
**Aurelio Saraiva:** É.  
**Ronaldo Dias:** Eh, uma coisa, sei lá, o LD que acabou de entrar, a gente vai lá e sincroniza com plataforma, lei de plataforma e tudo mais. Mas o lead de 2000 e eu não sei quando começou a 2017, sei lá, um lead mais antigo, eu não sei exatamente quando o primeiro contrato de autoecut. Eh, beleza, Aurélio, a gente tem esse esse cliente em plataforma também ou não? Ou esse é um dos casos que você falou do que talvez não tenham todos?  
**Eduardo Costa:** Não tem. Acho que a gente só começou a ter dados mais concretos em 2021, assim. Então, às vezes tem uns casos malucos de, tipo, o pessoal tentar reaproveitar um lead muito antigo e aí ele até quebra o fluxo porque ele não tem uma uma ID de plataforma e aí dá dá problema. Então, e e fora que foi gradual, né? em 2021 ele era sincronizado em menos lugares do que é hoje. Então, eh, não foi feito assim um trabalho todo retroativo. E aí essa é uma preocupação, porque se a gente em migra o core para só lei de plataforma, eh, isso pode funcionar bem pro novo, mas pro recente talvez ainda funcione, mas tem que pensar no passado também, né?  
   
 

### 00:16:44

   
**Ronaldo Dias:** Exato. Porque aí ou a gente faz um trabalho de repopular o passado, que nunca é fácil, ou de manter um olho nos dois pontos para garantir que eu que eu tô pegando dado quando eu preciso. Mas aí não mata 100% o outro lado. Então tem sempre aquele esse tipo de tradeoff nesse nessas abordagens, né? Eu falo isso porque em home a gente tem esses break changes, assim, home tem contrato desde, sei lá, 2000 16, 17, alguma coisa do tipo, e os sistemas foram mudando. Eu já tive que pegar endereço de um contrato de, sei lá, 2016, 2017 e ele não existia nas bases do homecore, não tinha referência, não nas tabelas que a gente usa atualmente. Então, partimos do pressuposto que se estava em service e a gente não tinha aqui, é porque foi usado algum outro sistema na época que não foi esse, tá? Ou alguma outra estrutura que não foi migrado de dados. Então aí fica esse esse tipo de desafio para pra gente lidar.  
**Aurelio Saraiva:** Eh, eu acho que a gente podia simplificar isso aí, tá? a gente é, a gente alinha algumas pessoas, estabelece uma base, uma data de corte, tá gente?  
   
 

### 00:17:52

   
**Aurelio Saraiva:** A partir dessa data de corte não é mais acessível via MDO. Se quiser a gente faz troput na base de dados para fazer alguma coisa, né?  
**Ronaldo Dias:** Boa.  
**Aurelio Saraiva:** Eh, até para que a gente não manter essa r compatibilidade, tá? Então, no caso do MDO aí, né, por exemplo, a gente estabelece ali, ó, todos os lead com mais de 6 meses, tá? Todo estutando uma data aqui, tá? Eh, tipo, a gente nem retorna mais no MDO, a gente vai lá e retorna uma mensagem dizendo que eh dados, sei lá, antigo, eu não eu não faria um esforço da gente levar migrar os dados do de do de alto para dentro de plataforma, tá? Eu acho que a gente vai entrar num buraco que a gente não vai sair, tá? Eh, olha só, só a quantidade de tabelas ali assim e a gente tem dados aí muito antigos, né?  
**Ronaldo Dias:** não voltar estruturados, não tem validação igual.  
**Aurelio Saraiva:** Eu acho que a gente tem que estabelecer eh não tem validação, não tem muita coisa, né?  
**Ronaldo Dias:** É, é dor de cabeça.  
**Aurelio Saraiva:** E eu acho que assim, a gente eh alinha com com os stakeholders, olha só, estabelece uma data de cor, alinha principalmente com o tipo de datas.  
   
 

### 00:18:51

   
**Aurelio Saraiva:** Olha só, a partir de tal data você consegue pegar no cor, a partir de tal data você não pega mais no cor, né? Até inclusive é pra gente eh limitar os copo deles na hora de resolver a estrutura de dados, né? Por exemplo, refazer funil, refazer outras, né? Gente, olha só, eh, a partir de tal data você pode pegar um coro, mas a partir de tal data você pega da plataforma. Isso reduz a complexidade, inclusive no antigo didático, né, de ter que reorganizar tudo, né, a gente alinha, fecha o acordo e a gente trabalha assim, tá?  
**Ronaldo Dias:** Boa, gente. Deixa eu só voltar aqui rapidinho. Talvez seria muito bom se eu tivesse um outro papo desse, tá? Eh, não sei se vocês vão ter disponibilidade aí até se a gente falar na da quarta-feira, mas boa.  
**Aurelio Saraiva:** Eu tenho a partir das 11, tá? Depois se quiser aí a partir das 11 tá tá livre, tá?  
**Ronaldo Dias:** Eu eu tô prioridade nesse tema aqui pra gente garantir quarta-feira rodando bem. Se foi do puder também.  
**Aurelio Saraiva:** Tá. Eh, é que eh eu tenho uma um papo agora só sobre carterização, inclusive com com coisa, então por isso que eu não consigo ficar mais tempo, né?  
   
 

### 00:19:42

   
**Ronaldo Dias:** Acho que boa.  
**Aurelio Saraiva:** Mas vai lá, termina aí, Ronaldo.  
**Ronaldo Dias:** Mas só para fechar a ideia aqui, tá?  
**Aurelio Saraiva:** Desculpa.  
**Ronaldo Dias:** Eu tô indo então eh documents.  
**Aurelio Saraiva:** M. M.  
**Ronaldo Dias:** Acho que a gente ainda tem que aprofundar um pouco mais. a gente falou bastante nesse papo aqui de de da parte foundation ali do orquestrador e começou mais pro final agora a falar de da parte de do core, né, do estrangulamento do do para levar pra plataforma. Eh, começamos por documents, né? Eu acho que aqui não tem muito conflito de versão, não tem problema. Então, acho que aqui tô tô mais tranquilo nesse aspecto, né? Mas tem vários outros pontos pra gente discutir na sequência, né? E talvez esse essa data de corte também, porque talvez a adoção de documents seja, imagino e mais recente do que até person asset low application. Então a esse esse ponto da data de corte acho que é relevante, tá? Do orquestrador. Eh, me parece um bom primeiro ponto de partida a gente ter uma uma história com time pra gente desenhar o que seria a arquitetura. eh, dessa unificação dos orquestradores, porque não vai ser um esis, então tem um trabalho de definição de como vai ser esse essa nova estrutura, tá?  
   
 

### 00:21:06

   
**Ronaldo Dias:** E aí entra algumas definições, a gente escolhe um desses orquestradores e modifica ele, cria um sistema novo. Aí acho que entra alguns pontos, mas eu acho que já tá mais no da coisa. Mas eu pensei para levar pro time a gente brifar o máximo possível de contexto, até com base nessas conversas que a gente tá tendo aqui. E um desafio de foundation inicial ser justamente um spike, alguma coisa pra gente poder estruturar essa arquitetura, porque não tem como escrever código no momento que a gente tá agora. Não parece ter nada zone que venha antes do que essa definição de solução ou vocês vem algo diferente.  
**Eduardo Maçan:** Então, mas eh pelo que eu entendi do começo da discussão, a gente tinha, tipo, não seria tanto trabalho só juntar tudo num projeto só, né? Eh, a gente precisaria, claro, eh juntar tudo num projeto só e depois otimizar o que o que a gente tem para uma nova, sei lá, para rever esse monte de fila, esse monte de coisa ali, essa os fluxos que acontecem orquestrados lá dentro.  
**Ronaldo Dias:** Mas faz sentido.  
**Eduardo Maçan:** Eh, mas vocês vem a gente fazendo um completamente do zero em paralelo a esse, depois trocando?  
**Ronaldo Dias:** Será que não tem um risco de um retrabalho muito grande? Porque a gente tá tirando esforço para levar de um lado pro outro e depois para reescrever.  
   
 

### 00:22:12

   
**Ronaldo Dias:** Pode ser uma forma de antecipar ganho de valor, né, de de juntar tudo num só.  
**Eduardo Maçan:** Não sei.  
**Ronaldo Dias:** Eu não sei que que vocês acham. É mais arriscado, é mais trabalho.  
**Aurelio Saraiva:** É, eu também, eu também não imaginava isso não, tá? Mar, eu imaginava a gente, eh, inicialmente copiar o código de um projeto no outro, tá? Unificar, mesmo que tenha o trabalho, tá? Eu acho que esse assim, vai ter um trabalho que a gente vai ter que refazer, tá? Mas eu acho que depois o time trabalhando o mesmo code de base para otimização de fluxo vai ficar um pouco mais fácil para fazer ref, tá?  
**Eduardo Maçan:** Так.  
**Ronaldo Dias:** Pode ser.  
**Aurelio Saraiva:** Eu acho que tenta escrever do zero, eu acho que aí eh a gente pode pensar e sei lá eh fugir muito.  
**Eduardo Maçan:** Eu eu acho que assim, o risco é a gente a gente chegar a 80%, acabar nossa janela de oportunidade e a gente não ter colocado esse novo em produção.  
**Ronaldo Dias:** Exato. A gente não foi pro ar. Boa.  
**Aurelio Saraiva:** Так.  
**Ronaldo Dias:** Concordo aí, gente. Concordo. Então, acho que de premissas iniciais aqui do de Foundation e de Documents, acho que estamos legal. Eh, depois se você puder compartilhar esse conflit que você mostrou, eu vi que você mandou um, eu coloquei aqui, mas acho que é diferente desse outro. Eu tenho aqui dados do core ser migrado plataforma, mas acho que você mostrou um outro que é da plataforma atual.  
**Eduardo Costa:** Tá, tá, eu vou compartilhar alguns links para você e vou precisar sair, mas vamos falando.  
**Ronaldo Dias:** Se eu puder compartilhar também para eu dando uma fuçada, beleza?  
**Aurelio Saraiva:** Tá, tá. A gente a gente consegue falar às 11 ou como é que tá o tempo de vocês? Me dou almoço.  
**Eduardo Costa:** Não, só depois do almoço.  
**Aurelio Saraiva:** Que horas? Uma ou duas?  
**Eduardo Costa:** Pode ser uma hora. Você vai falar uma hora?  
**Aurelio Saraiva:** Uma hora. Pode ser. Vamos voltar uma hora então aí só pra gente aí a gente avança um pouquinho mais nessa parte dos componentes plataformas. Eu acho que é importante a gente definir essa essas estratégias antes de levar pro time, tá? Eu acho que assim, a gente deveria, o time deveria focar no refinamento de execução, tá?  
   
 

### A transcrição foi encerrada após 00:24:35

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
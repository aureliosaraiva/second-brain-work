# ð Anotações  

 24 de jun. de 2025

## Home Foundation

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Victor Benjamin](mailto:victor.benjamin@creditas.com) [Leandro Oliveira Gomes Corral](mailto:leandro.corral@creditas.com)

Anexos [Home Foundation](https://www.google.com/calendar/event?eid=MmFhZDd2NHI3NTI2bzFkNm1pMGtrZHFxdTggdmljdG9yLmJlbmphbWluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.vcr345c8omgn) 

  

### Resumo

Victor Benjamin descreveu a fragmentação dos dados de pedidos de empréstimo entre Homecore e Low Application, propondo o Home Lead Service para unificar a escrita e sincronizar os sistemas. Aurelio Saraiva levantou preocupações sobre a complexidade da Anti-Corruption Layer e sugeriu alternativas, enquanto ambos discutiram a estratégia e os riscos da migração do Camunda, enfatizando a necessidade de um escopo menor e entregas de valor. Os participantes Victor Benjamin e Aurelio Saraiva também debateram sobre a nomenclatura dos sistemas e agendaram uma conversa futura com Maçã para definir a estratégia do projeto.

### Detalhes

  - **Discussão sobre a Fragmentação do Sistema Atual** Victor Benjamin iniciou a reunião descrevendo o cenário atual dos sistemas de home equity, onde os dados de pedidos de empréstimo estão fragmentados entre o Homecore e o Low Application. Ele ressaltou que diversos serviços consultam e escrevem nesses dois sistemas, levantando a questão sobre a replicação completa dos dados em cada um deles ([00:00:00](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.pxlnlec5btml)). Ficou claro que o Low Application não possui todos os dados do Homecore, e haverá um esforço para migrar o máximo possível de dados para o Low Application, exceto aqueles que realmente não se encaixam ([00:01:40](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.fmc5mrepbhmg)).
  - **Proposta do Home Lead Service** Victor Benjamin apresentou a proposta de criação de um novo sistema chamado Home Lead Service, que atuaria como ponto central para toda a escrita de dados, inicialmente replicando as informações tanto no Low Application quanto no Homecore. O objetivo é sincronizar os dados entre os sistemas e evitar que os sistemas que ainda consultam o Homecore quebrem. Em um primeiro momento, as leituras poderiam ocorrer tanto no Homecore quanto no Low Application, mas a escrita seria unificada no novo serviço ([00:03:21](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.5d5qpvrt155y)).
  - **Debate sobre a Anti-Corruption Layer (ACL)** Aurelio Saraiva levantou preocupações sobre a criação de uma Anti-Corruption Layer (ACL) para o MDO, questionando o esforço necessário para manter essa camada sincronizada com as mudanças no Home Lead Service e no Homecore ([00:05:18](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.7zx9to4agrh)). Aurelio Saraiva expressou que replicar a estrutura de dados do Homecore para a ACL e manter essa sincronia durante a migração seria um trabalho muito grande e complexo, levantando dúvidas sobre o benefício em relação ao esforço ([00:06:57](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.1sx4jbr4r8hd)). Victor Benjamin esclareceu que a ACL seria implementada como um mapper dentro do próprio Home Lead Service, buscando diminuir a complexidade, mas reconheceu a complexidade da sincronização ([00:08:08](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.742qwjxf72ce)).
  - **Alternativas à ACL e ao Home Lead Service como Gateway** Aurelio Saraiva sugeriu uma alternativa em que o Homecore se tornaria um gateway para outros componentes, mantendo-o inicialmente como um proxy para o Low Application e outras camadas, operando de forma síncrona ([00:10:47](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.ecdckhotf6xq)). Segundo Aurelio Saraiva, essa abordagem poderia ser menos trabalhosa, evitando a necessidade de mexer no MDO ou criar a ACL, focando na migração dos dados para os novos serviços ([00:12:08](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.emozfiwpbxft)). Victor Benjamin discordou dessa abordagem, pois um dos intuitos do projeto era justamente tirar responsabilidades do Homecore e eventualmente abstraí-lo completamente ([00:13:06](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.17goo6t2kq4r)).
  - **Discussão sobre a Migração do Camunda** A conversa se voltou para a estratégia de migração do Camunda para a nova estrutura ([00:40:17](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.m2hl2mt01bjb)). Victor Benjamin explicou que, inicialmente, o foco seria em unificar a escrita de dados no Home Lead Service, garantindo a sincronia entre o Low Application e o Homecore. Posteriormente, a migração dos fluxos do Camunda seria iniciada gradualmente, começando pelas etapas iniciais do processo, antes da aprovação da PQ ([00:41:49](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.sagka0chzhx4)). Aurelio Saraiva questionou a estimativa de tempo para essa migração completa, expressando preocupações sobre a magnitude do projeto e os riscos de descontinuidade ([00:45:51](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.r97hnv8fjcxt)).
  - **Preocupações com o Escopo e a Sustentabilidade do Projeto** Aurelio Saraiva manifestou um grande receio de que o projeto se tornasse muito grande e extenso, correndo o risco de ser interrompido ou despriorizado, deixando um ecossistema ainda mais fragmentado com serviços incompletos ([00:47:12](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.9w1w86szmd0n)). Aurelio Saraiva defendeu uma abordagem de fatiamento do projeto em entregas de valor completas, como migrar todos os dados do Homecore para o Low Application antes de abordar a migração do Camunda ([00:48:28](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.88fstulb6g3m)). Victor Benjamin reconheceu a validade dessa alternativa, explicando que a priorização da migração do Camunda inicialmente era uma estratégia para demonstrar progresso mais rapidamente para o negócio ([00:49:33](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.6yc2wwyz632g)).
  - **Lições de Projetos Anteriores e Riscos de Despriorização** Aurelio Saraiva compartilhou experiências negativas com projetos de migração anteriores na Creditas, como o Tiger Team, onde o objetivo de eliminar componentes legados não foi totalmente alcançado, resultando em sistemas duplicados e aumento da complexidade ([00:56:34](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.em9osz9dsqd5)). Aurelio Saraiva enfatizou que a estratégia atual parecia repetir os mesmos erros do passado, com alto risco de despriorização e criação de soluções incompletas e trabalhosas de manter ([00:55:18](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.7r3xfdy6l0ak)) ([00:58:09](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.qginuxs6qx6s)). Victor Benjamin reconheceu os riscos apontados por Aurelio Saraiva e a experiência dos projetos anteriores ([00:56:34](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.em9osz9dsqd5)) ([00:59:03](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.1u1179fyoogr)).
  - **Próximos Passos e Continuidade da Discussão** Victor Benjamin mencionou um compromisso posterior e sugeriu encerrar a discussão principal, abrindo espaço para quem quisesse continuar conversando. Aurelio Saraiva concordou em se atualizar posteriormente sobre os pontos pendentes. Ficou implícito que a discussão sobre a melhor estratégia de migração e as alternativas apresentadas continuaria em outros momentos ([00:54:01](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.8jhwgn28zbrd)).
  - **Discussão sobre a Migração do Home Core** Victor Benjamin iniciou a discussão mencionando um projeto anterior bem-sucedido como exemplo. No entanto, Aurelio Saraiva discordou que a separação de "home in", "home out" e "home core" fosse um projeto de migração, descrevendo-o como uma duplicação de sistemas. Victor Benjamin esclareceu que o Romicor envolveu uma migração de banco de dados complexa e demorada, com um resultado positivo alcançado por uma equipe experiente ([00:59:03](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.1u1179fyoogr)). Ele expressou preocupação com o atual projeto, dada a menor senioridade e tamanho da equipe, concordando com a preocupação de Aurelio Saraiva, embora reconhecendo a importância do projeto para escalabilidade e redução da complexidade ([01:00:10](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.lgwjnfa77sdt)).
  - **Estratégias de Execução e Escopo** Aurelio Saraiva concordou com a justificativa do projeto, mas questionou a estratégia para alcançar os objetivos, sugerindo a criação de entregas menores e concluíveis que aproximassem a equipe da meta de sair do Camunda e reduzir a complexidade ([01:01:59](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.5zy73og3apg7)). Ele enfatizou a importância de focar em escopos bem delimitados e finalizá-los antes de avançar para outros, como a CL ou a Long application. Victor Benjamin explicou que a CL é um meio para a Long application e não um sistema completo, concordando com a necessidade de um escopo reduzido que agregue valor, como fazer com que todos os sistemas conheçam apenas o Home Lead Service como fonte de verdade ([01:03:11](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.edw6roxi3ei4)). Aurelio Saraiva levantou a preocupação de adicionar mais uma aplicação ao ecossistema se a migração para o Home Lead Service levasse muito tempo, mesmo reconhecendo que isso poderia reduzir a quantidade de sistemas que acessam o Home Core e o Low Application ([01:08:35](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.eds94evc2yxr)).
  - **Nomenclatura do Sistema** Aurelio Saraiva solicitou a remoção da palavra "lead" de todos os sistemas de Home, pois considera o termo pertencente ao contexto de "acquisition" e sugere o uso de "proposta" ou "application" no contexto de Home ([01:11:01](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.669fcwh4493s)). Victor Benjamin explicou que o nome "Home Lead Service" surgiu porque "lead" é o termo usado em toda a operação para se referir ao pedido de empréstimo ([01:11:53](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.88xho134vzoj)). Aurelio Saraiva manteve seu ponto, argumentando que a manutenção da palavra "lead" no contexto de Home pode gerar confusão com as definições de arquitetura, como "lead", "applicant" e "cliente", defendendo a separação dos contextos técnicos de "acquisition" e "home" ([01:13:02](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.h256ftyshmmn)).
  - **Próximos Passos** Victor Benjamin concordou em marcar outra conversa com Maçã para definir a estratégia em relação ao projeto, considerando as discussões sobre o escopo e a nomenclatura ([01:13:02](https://docs.google.com/document/d/1-OyRsTIq7K19NVbJ_ZISXmhWpDIvKv_5Hqb8ZOS-0uk/edit?ouid=108913238464406425154#heading=h.h256ftyshmmn)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_19QquNEGlIrVl6il9ZkDxIWOAIIigIgABgDCA)

# ð Transcrição  

 24 de jun. de 2025

## Home Foundation - Transcrição

### 00:00:00

   
**Victor Benjamin:** Eh, então vamos lá. Deixa eu fechar isso daqui, tá? Assim, eu vou eu vou fazer uma apresentação bem rápida, tá? mostrar uns desenhos aqui. Acho que vou levar 5, 10 minutos, mas para dar espaço pra gente debater. E aí deu, eu combinei com o Leandro de posteriormente eu combinar o papo com ele para mostrar todo o histórico, desenho, apresentação e tal, mas eu acho que vai ser o suficiente para eh para entender eh o objetivo do projeto aqui, as motivações, enfim. Eh, hoje em home, em home equity, a gente a gente tem uma eh um lead, né, um pedido de empréstimo fragmentado, né? E os dois principais sistemas que têm informações desse pedido de empréstimo é o home core e o próprio low application, OK? Então aqui nesse desenho, eh, a gente tem, eh, tem, eh, tem mais serviços de do que isso, né, que consultam, escrevem no homecore, eh, e que consultam, escrevem na low application. Tenho uma dúvida já. Diz aí. Eh, os dados são replicados, ou seja, você consegue apresentar solicitação de empréstimo por completo só com Homecore e talvez com application, acho que não, né? Ou homece não consegue apresentar ela inteira.  
   
 

### 00:01:40

   
**Victor Benjamin:** Ela tem que pegar uma parte dos dados no application, tá? Eh, tudo que é escrito no Homecore assincronamente é sincronizado com o application. Isso é um ponto. Não, low application não tem todos os dados igualzinho a é ele não não tem não tem todos os dados e e a gente vai fazer o máximo de esforço sim de tudo quanto é dado eh do homecore que não está no application. A gente vai tentar putz realmente não se encaixa em um application. Ceira, a gente vai fazer a tentativa o máximo de passar tudo para pelo application, eh, se possível. Bom, eh, então assim, a gente tem vários vários sistemas aqui. Chamei de serviço um, serviço dois e especificamente aqui mais concreto vou ter um MDO, eh, que é um cara legado também, mas o nosso objetivo aqui não não é tão importante. Eh, e aí acontece esse cenário aqui, né? assim, tem serviços eh como o MDO aqui, por exemplo, que eh escrevem, consultam do Homecore. Tem aqui esse serviço um aqui que eh não só faz a chamada pro Comic, mas também para low application, ou seja, meio esquizofrênico, como sabe, né, dependendo do caso de uso.  
**Aurelio Saraiva:** Mas é só a leitura, né? Serviço um faz para um aplication, né?  
   
 

### 00:03:21

   
**Victor Benjamin:** É sua leitura. Eh, não necessariamente, não necessariamente. Eu não, eu não tenho esse, esse esse mapeamento claro, eh, de, de quais serviços fazem escritas, quais serviços fazem leituras. E assim, eu tô  
**Aurelio Saraiva:** M.  
**Victor Benjamin:** assumindo que tem a alguns, eu acho que provavelmente a a o sistema de crédito que a gente chama de HAG, ele ele faz ele faz esclitation, mas também consulta o home core, então assim é meio bagunçado mesmo, tá?  
**Aurelio Saraiva:** M.  
**Victor Benjamin:** Então a inserção de dados no homecore e no application não é centralizada, pode ter mais um sistema que faz isso. Sim. Eh, e aí a gente tem esse cenário um pouco caótico, né? E aí o qual qual é a intenção aqui? Eh, a gente a gente criar esse novo, eh sistema aqui que a gente chama de Homelad Service, tá? e que e toda eh no primeiro momento, toda a escrita, né, vai ser feita nele e e nenhuma, mas diretamente em low application. Eh, e ele também nesse primeiro momento ele também vai tanto eh escrever em low application quanto no home core. Para quê? para que os sistemas ainda que consultam o Homecore eh, né, não quebre, esteja sincronizado, né, os dados de low application e home core e esse home lead service que vai ser o responsável por manter essas duas esses dois sistemas atualizados e sincronizados.  
   
 

### 00:05:18

   
**Victor Benjamin:** E aí os outros sistemas que que consultam do home ou do de low application ainda, né, no no primeiro momento, eh vão estar com esses dados eh sincronizados, tá? Eh, a gente criou esse, botou nesse desenho aqui, essa a série, né, esse anti corruption layer, é pro MTO, seria como vai mudar esse contrato aqui do do Home Lead Service, né, em relação ao homecore, pelo menos. Eh, a gente, o MDO seria, como ele tá em Amber, galera, não tem muita familiaridade, é um cara legado, a gente ia criar uma anticorruption layer, mas depois a gente decidiu que essa ACL vai ficar dentro de um package, um package dentro do home service mesmo. É, eh, eu acho que foi até um dos pontos que a gente conversou uma vez, né, porque quando a gente quer deixar de usar o o core, né, hoje tem uma dependência muito forte do MDO com ele. Isso. E então, e mudar todas as rotas do MDO para um serviço novo seria um trabalho é bem grande assim. Ah, então essa ideia da CL seria só para alguém conseguir manter os contratos e e conversar com o sistema internamente que é, né?  
**Aurelio Saraiva:** Eh, eu ia comentar na mesma linha do do Edor, né, assim, eh, me preocupa a série ali, eh, com o contrato doer, porque o contrato do ber, tá, eh, eu até esqueci o nome do formato lá de documentação,  
   
 

### 00:06:57

   
**Victor Benjamin:** Rede oeste,  
**Aurelio Saraiva:** né?  
**Victor Benjamin:** né, de Westf.  
**Aurelio Saraiva:** É,  
**Victor Benjamin:** Ele faz navegação de links.  
**Aurelio Saraiva:** é,  
**Victor Benjamin:** Не.  
**Aurelio Saraiva:** é, tem navegação do Hiperlink ali, cara. É, é, cara, é, é uma é uma estrutura bem avançada, tá? Se bem utilizada, tá? Eh, e replicar ela, né, para uma CB, eh, e manter isso sincronizado durante todo o ciclo de vida de imigração, eh, me parece um esforço altíssimo, tá, de para manter sincronizada e funcionando sem quebrar, tá? para também eh a outra preocupação é coordenação com com deploys aí, né? Que assim, modificações no home lead service que impactam a CL, que impacta o home call, né? E aí se pretente vior ainda. Eh, não sei. Eh, eu sei, eu tenho só essa esse questionamento, né?  
**Victor Benjamin:** Não, desculpa. Eh, eu achei que você no início tava dizendo que concordava com essa eh com essa camada anticorrupção, independente de como a gente vai implementar pra gente mexer o mínimo possível no MDO, mas não entendi o seu seu questionamento.  
   
 

### 00:08:08

   
**Aurelio Saraiva:** É, o meu questionamento é é se a gente realmente precisa da CL, tá? Eh, por causa que eu acho que o o a quantidade de trabalho que ela vai dar para vocês manter sincronizado, atualizado. E não só isso, né? Vai ter que modificar o MVA também, tá? Eh, o expulso vai ser vai ser altíssimo manter esse os esquemas e e todos os dados da eh atualizado ali, né? Então, eu me questiono o quanto que o trabalho que ela vai dar versus o benefício que ela vai trazer.  
**Victor Benjamin:** É, eu eu como como eu disse, essa AC, na verdade que eu que eu tenho est pensando é fazer fazer um mapper dentro do próprio service. Então vai ser um projeto à parte, isso diminui um pouco a complexidade, mas ainda tem um eh tem um mapper, né? E como o Edu falou, eh, né, seria bem complexo, seria, eu acho que um esforço muito maior a gente tentar mudar o MDO para um novo contrato do Home Lead Service, entendeu? Aí assim  
**Aurelio Saraiva:** Não. Sim, sim. Não concordo, né? Mudar o MDO para novo formato é, cara, é quase impossível. Ali você vai ter que reescrever a a camada de de dados do ber, tá?  
   
 

### 00:09:32

   
**Aurelio Saraiva:** Isso vai dar trabalho para caramba. Eh, mas a eu vejo que criar o MPER ali do que o Home Call hoje entrega pro Mdula vai dar vai dar tanto trabalho quanto também, tá? Eh, é isso que me preocupa também, tá?  
**Victor Benjamin:** Ja.  
**Aurelio Saraiva:** Você tá replicando, você tá replicando um comportamento do dos esquimas do Eber, né, do Homec para uma outra estrutura, né, que o Homecore já tá maduro, né,  
**Victor Benjamin:** Ah.  
**Aurelio Saraiva:** então eh já tá maduro em termos de do que que ele deveria retornar, né? Então, eh, a chance de ter várias falhas, de gastar um bom tempo aí é altíssima, né?  
**Victor Benjamin:** É porque  
**Aurelio Saraiva:** E dá ele não vai entregar o valor, sabe? no final não vai acabar entregando muito valor.  
**Victor Benjamin:** é porque acho que a ideia era a gente tentar reduzir o escopo, né? Porque seria um trabalho mais de back end, mas acho que pelo que entendi, a gente não queria nesse momento em home. Tem que mudar também a parte de backoffice, né? Os dois trabalhos são bem grandes, tanto a série quanto mudar o eh as coisas que tem ali no no MDO das telas, porque acho que tem três opções.  
   
 

### 00:10:47

   
**Victor Benjamin:** Ou teria que eh não tem algumas opções, né? Ou no MDO você muda para ele usar rotas diferentes. É um trabalho muito grande. Você tem que reescrever as telas do MDO. E aí já entra num cenário de talvez ter que reescrever em outra estrutura. E aí se não usar essa a CL, só se o mudasse um pouco o desenho no sentido de o MDO continuaria batendo no home core, só que não sei, o homecore ele teria que bater em outro serviço para, sei lá, para acessar os dados, saber ele deixaria de ser o dono das informações e talvez bater em outro. faz um inverte ali, né? Pelo contrário. Acho que essas são as opções. Todas são um pouco complicadas, mas só pra gente discutir as possibilidades, né?  
**Aurelio Saraiva:** Uhum. é eh a opção, tá do minha minha percepção aqui, tá, transformar o home core num num gator para outros componentes, né? Eh, e continuar mantendo ele, eh, me parece menos trabalhoso do que as alternativas anteriores aí, tá, né? Ou seja, eu continuo usando homecore, tá? Inicialmente, enquanto eu tô fazendo a migração pros serviços, eu tô tirando responsabilidade dele, né?  
   
 

### 00:12:08

   
**Aurelio Saraiva:** E o homec ele tá ali servindo de proxy, né? Um dia um gat para para para lication e outras camadas, né? Trabalhando de forma síncrona, né, com esses serviços, né, e não de forma síncrona para gente manter essa economização de dados, né? Porque aí eh eu não preciso mexer em nada na camadura do MDO, não preciso eh gastar tempo com escrever MP do ACL, né? E eu foco no principal, né, que é levar os dados, né, para tirar os dados dizer pro homecore e passar paraos serviços, né, em algum momento, eh, em algum momento o o Homecore não vai ter mais a estrutura de dados, eu poderia bater diretamente no serviço para consumir isso, né? A gente descontinuaria muita coisa, né, né?  
**Victor Benjamin:** É,  
**Aurelio Saraiva:** Eu não sei como é que tá, faz tempo que não mexo no cor, né, mas eu não sei como é que tá hoje  
**Victor Benjamin:** sim.  
**Aurelio Saraiva:** o trabalho de fazer isso, né? Eu lembro que Aers foi feito isso lá em alto, né? Acho que o comentou comigo.  
**Victor Benjamin:** É, eu eu discordo completamente dessa abordagem.  
   
 

### 00:13:06

   
**Victor Benjamin:** Eh, mas assim, eu acho que a gente não precisa, a gente pode,  
**Aurelio Saraiva:** Uhum.  
**Victor Benjamin:** eu acho que em outro momento discutir mais isso, porque na verdade um do dos intuitos para mim desse projeto eh, era eh tirar responsabilidades do do Homic, entendeu? e e inclusive abstrair ele, né, nesse nesse momento de transição para depois aqui, como tá aqui nesse desenho, inclusive ele com esses dados do lead, ele nem fazer mais parte dessa dessa brincadeira, entendeu? Então, a ideia era ser tradução mesmo, sabe? Acho que o que ele tá trazendo é tentar deixar e tirando inverter esse negócio, deixar o cor tirando coisa dele até ele realmente ficar meio inútil, sabe? No ponto que ele virar só um gameplay, ele pode ser removido mais. É que eu acho que o ponto dele nessa abordagem, enquanto não reescrevesse o MDO, o core o o core ainda iria existir. É, não vai, ele iria virar um BFF. E é só trazendo um paralelo em Auto Fim, tem uma aplicação lá em em que chama Autofim Backend. eh que antes ela era o monolito, não sei se é principal, ao longo do tempo o pessoal foi extraindo coisas. Hoje ela virou mais um BFF, então ela ainda recebe as requisições fronte e passa por ele.  
   
 

### 00:14:27

   
**Victor Benjamin:** Só que lá é um cenário diferente porque essa aplicação em rub ela é muito menor. Ela ela usa rails, não usa vanami, ela tá atualizada, não é um problema, ela é toda certinha. Então, tipo, hoje inclusive eles não olham que é um grande problema ela. Então, é um cenário um pouco diferente se a gente pensar é no médio prazo, continuar tendo o core, porque o core ainda é um problema, né? A gente não consegue atualizar, tem problemas de segurança. Então, a outra abordagem é boa de não precisar reescrever os contratos, só que aí enquanto não mudar o MDO, o cor vai continuar existindo. Teria esse teria esse ponto. Sim. Enfim, tem esses problemas que você falou também que é uma versão antiga, enfim, eu não gostaria, mas depois a gente pode debater melhor nisso. Enquanto isso, eu vou pensar em outras abordagens se a gente pode, por exemplo, eh, por causa do MDO, fazer uma coisa específica para ele, para manter ele ele ali no homec, mas não consigo ver também eh sem fazer um mapeamento dentro do homecore disso, né? E, por exemplo, a equipe e não gosta muito de mexer no homec, então, se eu puder fazer esse mapeamento dentro de um projeto Cotlin, para mim melhor do que fazer um mapeamento dentro do do do home,  
   
 

### 00:15:47

   
**Aurelio Saraiva:** Угу.  
**Victor Benjamin:** esse mapeamento que eu teria que fazer para sincronizar um com outros, entendeu? Então, eh, mas a gente pode depois voltar nesse ponto. É, e assim, essa conversa é legal porque exatamente a mesma coisa seria em Auto então teria o serviço que faria abstração do core, tal, etc., que seria o novo sistema que olharia só paraa LW application. E a gente teria o mesmo problema que o MDO é até pior, né? Porque o nosso o nosso defice é full MDO e  
**Aurelio Saraiva:** F.  
**Victor Benjamin:** o e o de home tem lá uns microfrontend tem. Então é a mesma coisa. Então tipo, acho que conforme a gente conversar, evoluir nessa conversa, a gente pode eh vai seguir a mesma abordagem em auto ou coletar os mesmos aprendizados. eu acho que vale a gente pensar em alternativas para isso. Eh, e aí até, né, fiz um desenho aqui com seria o novo MDO, né, a gente reescrevendo no MDO e sumeria essa essa ACL, que no caso, como eu tinha pensado, essa ACL dentro do home lead service ia pagar o package que faz essa essa esse mapeamento, né, no final seria seria isso isso daqui. eh um desenho de outra perspectiva, né? Eh, seria esse daqui, eh, né?  
   
 

### 00:17:22

   
**Victor Benjamin:** Tem tem três três camadas aqui da plataforma Creditas, eh, da plataforma de Home equity, não é? E e os domínios de home equity, né? Então assim, sendo bem eh eh bem objetivo, o que que esse Home Lead Service é, né? Ele é tipo uma extensão de low application, né? No qual ele eventualmente pode ter dados que low Application não eh não comporta e ele também tem regras de transição de estado, né? Então é isso que esse home lead lead service é do frid dos ovos. Eu lembro que uma vez quando você apresentou sobre arquitetura e tem esses cinco grandes domínios em home, né? A ideia é que tivesse um componente para meio que orquestrar cada um desses cursos e a ideia seria ainda ter isso, componente para orquestrar, tipo jurídico, mobiliário. Não, não, vamos entrar nisso depois. É que isso não é nem afeta tanto plataforma, é mais  
**Aurelio Saraiva:** Eh, eu lembro dessa dessa discussão que lá atrás, né, assim, cada contexto autossuficiente com sua própria orquestração, né?  
**Victor Benjamin:** é o que o que eh eu vou vou falar um pouco disso depois que eu apresentar os outros desenhos. Acho que vai ficar mais claro. Eh, aqui, eh, só passando bem rapidamente aqui, até para pro Leandro ficar na mesma página também, né?  
   
 

### 00:19:07

   
**Victor Benjamin:** Eh, no Camunda hoje a gente tem eh eh tem dois tipos de tesque principais, né? a a user testk, eu acabei botando human aqui, mas é user testk que chama eh esse esse esse user test eh geralmente é uma geralmente não é uma tarefa humana que alguém chega lá numa tela, né, do tarifitas, tem um front endfitas que ele vê ali a lista de tarefas, clica e tem um formulário para ele preencher. Esse formulário muda de acordo com a tarefa que ele tem que fazer, tá? Então, e tem as external test, que são as tarefas, eh, as testes sistêmicas, que é um sistema, chega lá, executa aquela tarefa e conclue. Então, basicamente funciona assim. Tem uma uma tarefa, uma user test que quando chega na caixinha do user test lá no Cama, ele publica um evento no CFCA, o Tarefitas, né, que é o sistema responsável por essas tarefas humanas. eh por essas tarefas humanas, eh ele consome esse esse evento, eh aí o ser humano chega lá, preenche e aí quando aperta o botão lá de submite, ele vai dar o complete test lá, um end pointcono lá comunda complete testk e se seguir o fluxo, se for para uma caixinha de um external test, ele publica um evento, o contexto, o sistema do contexto X, consome esse evento, vai lá, executa que tem que executar, falo concl.  
   
 

### 00:20:49

   
**Victor Benjamin:** E aí, como é que nessa nova estrutura a gente eliminaria o Camunda, né? Eh, iniciando aqui, né, o contexto A, né, que pode ser um sistema do contexto comercial, crédito, formalização, enfim, ele ele chega ele chega nesse sistema. Esse sistema, vamos dizer que ele nesse momento ele entende que tem que, opa, chegou nessa etapa aqui, eu tenho que eh preciso de uma talhafumana. Ele vai no tarefitas, ele vai criar essa tesque, né, de forma síncrona, ele vai criar essa tesque e aí vai aparecer pro consultor lá na fila de de coisas que ele tem que fazer. Aí o consultor vai chegar lá e e vai e vai preencher o formulado e vai apertar lá o botão submit. E aí e o tarefitas vai ter um callback, né? Eh, tanto eh com dois objetivos, um para criar um desacoplamento, ele não conhece o contexto, ele simplesmente vai pegar um RL, vai chamar e o tarefit não vai, ele não vai ter regras de negócio nele. Esse cara que vai validar os dados que o cara tem estilo lá, fazer regras de negócio, enfim, vai ver se tá tudo certo. E aí vamos supor que ele responde uma http 200 aqui. Eh, o tarefitas vai completar essa tarefa e vai emitir um evento e vai omitir o evento.  
   
 

### 00:22:28

   
**Victor Benjamin:** Ó, completei, completei a tarefa com sucesso. Como esse contexto A aqui foi o cara que eh foi o cara que criou a a tarefa do tarefitas, ele que vai consumir esse evento aqui. Ele vai ver. Opa, ele ele ele ele consumiu aqui o o  
**Aurelio Saraiva:** เ  
**Victor Benjamin:** a ele executou a tarefa lá, o a tarefa humana. Aí ele eh ele vai fazer as coisas que ele tem que fazer aqui. Aí eu acho que entra na no no debate que a gente teve ontem. Cara, se eu tô dentro desse contexto aqui, eu posso eu posso fazer outras coisas aqui, ó. eu tenho que fazer várias tarefas, sejam humanas ou sejas sistêmicas, dentro desse mesmo contexto. Eh, então eu posso eu posso resolver as coisas aqui dentro com qual o intuito eh de que as coisas com granularidade menor eles fiquem dentro desse contexto para que não precise no pedido de empréstimo ele gerenciar microestado eh estados, né, para não ter uma dependência tanto de qualquer coisa. que eu tenho que mexer num contexto, eu vou mudar dentro do contexto, eu tenho que mexer no sistema de pedido de empréstimo, então para criar um desacoplamento, né? Então ele acabou de fazer as coisas todas que ele tem que fazer ali, que são do sistema, são do contexto comercial, por exemplo.  
   
 

### 00:23:57

   
**Victor Benjamin:** Aí ele vai dar um change status aqui. Mas só deixando claro, esse change de status aqui, esse pedido de emprest não é um prude. Provavelmente nesse change de status aqui, ele vai mandar dados adicionais, eh, ele vai validar se ele tá passando transição de um estado válido pro outro e pode ser que ele consulte outros sistemas para para validar que tá tudo OK e aí sim ele eh ele vai mudar mudar o status, tá? Mudando o status aqui no pedido de empréstimo, ele vai publicar um evento status changes. E aí vamos supor que nesse momento é um outro contexto, vamos dizer, de crédito, contexto B aqui, ele vai eh vai consumir esse evento e ele vai iniciar todo esse processo de novo, que é a partir do um aqui no start. E aí sucessivamente ele vai decidir se ele vai ter que fazer uma uma tarefa sistêmica ou uma uma humana, né? Vai chamar o tarefit se necessário, enfim. Eh, e é esse e é esse o fluxo. Então, tentando eh voltar ao assunto, eh, é isso. Eh, eu queria deixar a minha intenção eh dentro de dos contextos, a a orquestração ali dentro dos contextos ficar dentro do próprio contexto e ficar mais coeso e menos dependente do pedido de empréstimo e vamos dizer assim, macrestatus, eh, o status de granularidade menor, eh, maior, eh, aí atualiza o pedido de empréstimo para seguir seguir Eh, é isso por enquanto.  
   
 

### 00:25:44

   
**Victor Benjamin:** É isso. Queria quero ler vocês agora é sobre esquema de tarefas, né? Então lá em Auto a gente tem lá o tarefador dentro do MDO, que é é uma ideia parecida, né? Conforme o pedido de empréstimo vai evoluindo, eh, tarefas são criadas e elas precisam ser completadas para seguir adiante. Uhum. Eh, hoje lá não é uma tarefa depois da outra, então tem cenários que paralelizem. Então, chegou um momento que tem cinco tarefas em aberto assim tem que ser completas. E parte dessas tarefas é de fato o manual que o consultor tem que licar e parte delas o próprio sistema eh ele vai lá e completa. Tem cenários inclusive que o sistema completa uma tarefa que era inicialmente do consultor, sei lá, um cenário de isenção. Uhum. Eh, e aí essa estrutura de tarefas em autoequity é dentro do core, né? Lá no core tem lá uma estrutura de tabelas, etc., que chama de pipelines. Eh, então, por exemplo, em home, eu não sei se lá no passado o pessoal usava a mesma estrutura do core e aí foi criada esse tarefitas para tirar também. Não sei. É, mas por exemplo, essa ideia aí de um gerenciador de de tarefas é interessante porque hoje Autoequity precisa disso e a solução que tem é no core assim, né, que eh não tem funciona bem assim, mas acho que seria algo que a gente precisaria evoluir.  
   
 

### 00:27:13

   
**Victor Benjamin:** Então, eh é interessante pensar se esse componente ele fosse genérico, né, a ponto de conseguir usar em outros contextos e outros produtos, né? O tarefitas, ele ele hoje, né, ele tem, né, ele tem bastante comunicação com com o camunda. Além disso, ele tem ele tem alguns triggers dentro dele que ele faz comunicação com outros sistemas. Então, que ele pode ele pode executar regras antes ou depois de completar uma tesque. E isso eu quero eh eu quero tirar dele as coisas que tiverem, né, para usar esse sistema que eu mostrei aí do callback. Em qualquer regra, eh, quem quem deve executar, eh, deveria ser o próprio contexto. Então, deixar ele mais ocupo, provavelmente mais reutilizado também. Hari  
**Aurelio Saraiva:** Eh, eu acho que vale também comentar, né, que assim, na acho que eu envolvi todo mundo naquele daquele documento lá de sobre CRM, né, eh, um dos pontos lá que dentro do CRM é toda essa parte de gestão e distribuição de tarefas também, né? Então, eh, uma análise, a gente precisa, a gente precisa fazer uma análise se isso a gente usaria essa parte de tarefa, para fita ou outra solução, né? Ou a gente utilizaria próprias soluções de CRMs também que já tem a distribuição de tarefas automaticamente lá, né?  
   
 

### 00:28:56

   
**Aurelio Saraiva:** Então, a temporada da visibilidade e acompanhamento em termos de métricas de de tudo isso, né? Eh, só a ponto de pra gente pensar aqui, tá?  
**Victor Benjamin:** Boa. Acho que faz sentido, né? Eh, e assim, eh, eu não sei se, eh, a gente tem que ver qual ser qual seria a solução de distribuição de, de tarefas, embora o tarefitas hoje, eh, da forma como ele funciona, ele não ele não tem essa responsabilidade de distribuir tarefas, né? Eh, mas ele é mais um eh um front end. Ele é mais um front end. eh e guarda também o histórico dessas eh dessas informações imputadas ali, né? Eh, eh, então ele não tem essa questão de distribuição, mas eu acho que eh se a gente conseguir botar um outro sistema ali e mantendo esse conceito, eh, não vejo nenhum nenhum problema da  
**Aurelio Saraiva:** É,  
**Victor Benjamin:** gente,  
**Aurelio Saraiva:** precisa ser feito o poque ainda, tá? Eu só levantei com uma uma possibilidade também ali, né?  
**Victor Benjamin:** tá bom?  
**Aurelio Saraiva:** Analizar  
**Victor Benjamin:** É, é,  
**Aurelio Saraiva:** também.  
**Victor Benjamin:** é que hoje eu acho que isso tá mais próximo ao que seria tipo um workflow, sabe?  
   
 

### 00:30:19

   
**Victor Benjamin:** Não tá próximo às tarefas de atendimento e aí não sei o quanto elas deveriam ser próximas. Por exemplo, lá no produto de consignado, eh, eles precisaram criar um workflow simplificado, né, que passei por essa etapa, agora a próxima essa e tudo mais. E eles usaram o eles gravaram os dados nos steps de low application, só que eles tiveram que construir uma inteligência do lado deles, né? Porque o steps de low application é só um repositório de dados. Então, e aí acho que todo produto vai ter isso, né? Porque assim, quando a gente pensa na esteira, eh, conforme vai progredindo, você tem tarefas que precisam ser feitas, né? Então, ah, eu preciso coletar um documento, preciso fazer uma análise, preciso aprovar em crédito, tudo mais. Eh, e às vezes isso tá diretamente ligado a um contexto de atendimento, às vezes não, né? Porque às vezes uma dessas tarefas é um processo todo automatizado que o sistema que tem que fazer. Então, mas assim, só que só trazendo que no geral os produtos sempre vão ter alguma coisa assim, algum workflow ali que eles precisam eh gerenciar para saber em que estado ele tá, o que já foi feito, quais são as tarefas. Então, eh, e hoje na acreditas cada um acaba fazendo o seu, né?  
   
 

### 00:31:39

   
**Victor Benjamin:** a gente não tem também um uma solução. Eh, é difícil ter uma solução genérica que funcione para todo mundo, mas às vezes uma solução que tenha um básico e depois você possa eh trabalhar em cima disso, a gente também não tem, né? Cuidado para não ter constituir um K1. É exato. Exato. Não dá para ser algo genérico,  
**Aurelio Saraiva:** É, então, eh, esse que é o ponto, né? Eh, que eu acho que vale a gente fazer uns estudos aí com eh com as ferramentas de de CRM, né? Porque a as tarefas, né, eh, elas estão amarradas ao workflow, né, eh, muitas vezes, né, e eu tenho outras tarefas que às vezes não necessariamente workflow, né, assim, eh, lembrar contactar o cliente, ó, fala com o cliente daqui a 5 horas, manda mensagem com o cliente, cobra o cliente documentação. Eu tenho várias outras tarefas que o próprio pessoa do atendimento, ela pode poder estar sendo criadas, né, que é independente do workflow, né, ou como lembrete dela de beleza, o que que eu tenho que fazer em seguida, né, e como que eu faço priorização disso aí, o que que é mais crítico, o que que tá mais velho ali na lista, né?  
   
 

### 00:32:48

   
**Aurelio Saraiva:** Então, eh, meu medo é a gente recriar alguma coisa que, eh, ferramentas de mercado já fazem muito bem isso, tá? Não é o camunda, né? né? O camunda, camunda, a gente estaria criando tudo manualmente ali e tem que construir interface para tudo, né?  
**Victor Benjamin:** Não,  
**Aurelio Saraiva:** Mas ver eh pra gente fazer um estudo para saber se isso se resolveria também, né?  
**Victor Benjamin:** é esse workflow é máquina de estado, né? É o que todo produto tem que ter. Tem que ter alguma solução de máquina de estável. Uma pergunta conta essa essa tarefita que você mostrou hoje botou aí que gera uma tarefa. O que aparece o cara resolver é uma tela customizada dado a tarefa. Vou te mostrar aqui para ficar mais tangível. Precisa de VPN.  
**Aurelio Saraiva:** Угу.  
**Victor Benjamin:** Se pensar hoje no corarefador lá, era só é uma tarefa que o cara tem que fazer, mas ele não tem uma tela daquela tarefa. Isso só que tem que fazer e usa o MDO e se vira. É tipo, tudo isso é uma estrutura no core, tem as tabelas e aí o core devolve isso, aí o MD mo front, tal. Bom, a solução é um backend, aí toda a parte visual que tem é o MDO que tá aqui, ó, tem um MDO de home.  
   
 

### 00:34:20

   
**Victor Benjamin:** Eh,  
**Aurelio Saraiva:** Ó, compartilha comigo aí, ô, ô, Vitor,  
**Victor Benjamin:** oi.  
**Aurelio Saraiva:** me  
**Victor Benjamin:** Não  
**Aurelio Saraiva:** deixa  
**Victor Benjamin:** tá,  
**Aurelio Saraiva:** de fora,  
**Victor Benjamin:** não tá  
**Aurelio Saraiva:** né?  
**Victor Benjamin:** aparecendo ele tirou. É,  
**Aurelio Saraiva:** É, me deixa fora aí.  
**Victor Benjamin:** p\*\*\*\*, eu falei para você vir para cá, cara. essa essa história aí, o presencial rebot, é  
**Aurelio Saraiva:** Ah, cara,  
**Victor Benjamin:** esse esse  
**Aurelio Saraiva:** próxima  
**Victor Benjamin:** híbrido  
**Aurelio Saraiva:** vez eu tô aí.  
**Victor Benjamin:** a parada mais complicada da da história do do universo. Eh, é, não sei aqui no no de no de stage não apareceu a mesma coisa. É, deixa eu tirar, deixa tirar o responsável. Ah, apareceu depois, mas enfim. É na visão do consultor, então não é na visão do empréstimo. Isso é na na visão. Não, aqui o cara consegue consegue ver todas as tarefas, mas eu posso botar o responsável aqui, pode já tá atribuído a a um responsável, tá? Aí, por exemplo, aqui tem uma uma tarefa pré-laudo, responsável Marcílio Santos e tal.  
   
 

### 00:35:31

   
**Victor Benjamin:** Eu posso apertar aqui, inclusive, ó, tem eh pode paralelizar aqui também, tá? Eh, como você deu o exemplo. E aqui essa tarefa, eh, tá, tem aqui todo todo um formulário aqui para ela, né? Esse aqui tá bem grande, às vezes é só checkbox, tá? Mas falar, tem uma tela específica daquela tarefa. Tem a tela específica daquela tarefa, né? É, é, geralmente, por exemplo, ah, precisa criar uma tarefa nova, a gente precisa mexer no back, mexer no front, mas assim, tem todo já um frameworkzinho bem bem simples para criar essas tarefas  
**Aurelio Saraiva:** Угу.  
**Victor Benjamin:** novas. Então, assim, é bem é bem bem básico, bem rápido de fazer, tá? É porque o que acontece em alto, a tarefa lá é só um lugar onde ele clica e diz terminei. Todo o processo acontece por fora assim. É, tem tem tarefas aqui assim também só, né? Eh, tem tarefas aqui que é só também aqui. Eh, aqui, por exemplo, esse aqui é um pouco menor. Eh, tem um pouco um pouco menor, menos informações. Enfim, você consegue ter uma visão de todas as tarefas de uma suestação de empréstimo? Tudo que já passou o que tá perend a Eu acho que sim.  
   
 

### 00:36:59

   
**Victor Benjamin:** Eh, vou vou pegar aqui, ó, esse cara aqui, eh, aí vou pegar o o ID do pedido de empréstimo dele e aí eu vou volar aqui imóvel. Tem um outro ID. Esse a gente tem a gente tem um monte de ID, cara. Todo mundo todo, todo  
**Aurelio Saraiva:** Eh  
**Victor Benjamin:** leque de ids aqui se você quiser que vocês t até um escolhe aí que você quer diferente. Aí entrei aqui. Aí se eu botar aqui, ó, tarefas por cliente, tá? Aí ele vai me aparecer tudo que não, que só tá aparecendo para jurídico. É só onde a tarefa talvez atual, né? pendente. Eh, agora achava aqui. Eu já vi mais coisas. É, voltar lá. Vamos ver se tem ficha, sei lá. Aqui stage, né, cara? Deixa eu deixa eu pegar um caso aqui. Autorientado a proposta proposta. Cara, mas para entender se o tarefitas ele ele tá ele ele foi criado pensando em tarefas de consultor ou em tarefas de uma proposta. É,  
**Aurelio Saraiva:** É,  
**Victor Benjamin:** tem aquela  
**Aurelio Saraiva:** mas  
**Victor Benjamin:** tela.  
**Aurelio Saraiva:** poderia ser os dois, né? Assim, você pode pensar, né?  
   
 

### 00:38:28

   
**Aurelio Saraiva:** para consultor sempre tá atrelado uma proposta, né? Eh,  
**Victor Benjamin:** É,  
**Aurelio Saraiva:** Eh  
**Victor Benjamin:** vou pegar, é, vou pegar um caso de um um exemplo de produção aqui para ver, porque eu eu lembro já ter visto, você vê todas as etapas e a eh todas as etapas eh macroetapas, né? E aí você clica na guia de de cada marca uma etapa dessa e tem todas as tarefas mesmo as concluídas. Deu ruim, pô. Às vezes acontece isso aí, né? MD, acho que é por causa do login aí. Abre uma outra aba aí, sei lá. Fecha essas aqui. Vocês trava para mim também. Aí falei,  
**Aurelio Saraiva:** Ei, gente, tem que me graar pro backof resolver isso aí.  
**Victor Benjamin:** eh, quando ele perde a sessão, acho que ele trava aí, sei lá. Eh, deixa eu ir em tarefas aqui para pegar um um vídeo qualquer. Felizmente não tem tarefa para mim. Eh, é tudo mais bonitinho. Me deu deles, né? É, o o o Aurélio falou falou isso também. Agora é o acho que o do alto é o mesmo há 8 anos assim visualmente é pegar um aqui que tem ó já apareceu ó tá vendo etapa de prestamento todas as tarefas crédit legal né  
   
 

### 00:40:17

   
**Aurelio Saraiva:** Eh,  
**Victor Benjamin:** per  
**Aurelio Saraiva:** que as tarefas aí são etapas, né, da do fluxo, né, parece, né?  
**Victor Benjamin:** então exat Sim.  
**Aurelio Saraiva:** Ah, e ainda tem ativar a notificação dos like, viu? Ed,  
**Victor Benjamin:** Oi.  
**Aurelio Saraiva:** ativar a notificação  
**Victor Benjamin:** Ainda tem  
**Aurelio Saraiva:** dos  
**Victor Benjamin:** aação  
**Aurelio Saraiva:** like.  
**Victor Benjamin:** de SL. Todo esse contexto de tarefas, notificação de slack, todas as coisas bem alto é que precisa porque a gente fala de coisas parecidas, né, que hoje a gente não tá compartilhando.  
**Aurelio Saraiva:** Tá legal. Eh, será que a gente pode voltar lá pro pro ponto do começo lá pra gente avançar mais ali?  
**Victor Benjamin:** Tá aqui.  
**Aurelio Saraiva:** Porque eh porque eu ainda tô na dúvida que assim eh se a migração para Lap ali, né, ela ela vai englobar inclusive o Camta ao mesmo tempo, né, e todo o processo envolvendo aí, né?  
**Victor Benjamin:** Ah, boa, boa. Eh, o que aí a gente entra um pouco na estratégia de como eh de como a gente faz isso, né? Eh, primeiro, eh, a minha a minha ideia eh seria fazer todo todos os apontamentos de eh de escrita, né?  
   
 

### 00:41:49

   
**Victor Benjamin:** Eh, mais ou menos dessa forma aqui, todos os apontamentos de escrita. Aí nesse aí a gente sabe que os dados tão tão iguais, tanto no application quanto em homecore. E então os apontamentos de leitura tanto faz nesse primeiro momento eh da onde a gente tá consultando, mas escrita sempre eh no  
**Aurelio Saraiva:** อ  
**Victor Benjamin:** único ponto. Eh, posteriormente a isso, a gente começa, começaria a migrar os fluxos. Primeiro,  
**Aurelio Saraiva:** Passou  
**Victor Benjamin:** lembrando que eh não é todo o processo que passa pelo camunda. Eh, o camunda entra só após a PQ. Quando a PQ é aprovada, ele entra no camumba. Então tem uma parte no início ali do estudo quase. Não, mas aí não é eh  
**Aurelio Saraiva:** pr tudo, né?  
**Victor Benjamin:** não, mas depois do depois ainda no final do processo formalização e tal, eh também tá fora do camunda, tá? Um pedaço do final também fora do camundo, tá? Eh, então a gente aí já tem até um desenho aqui também que eu não sei se se vale se vale entrar no detalhe agora. Eh, eu acho que v vai vale entrar um pouco que que aqui é o seguinte, aqui é aquele desenho abstrato lá com tarefitas agora mais concreto e no processo précamda.  
   
 

### 00:43:29

   
**Victor Benjamin:** Então, o que que a gente vai eh pensa em fazer aí depois que tá tudo apontado para esse Home Service? Eh, aí a gente começa a migrar do início da esteira até o final, a gente começa a migrar para  
**Aurelio Saraiva:** Угуm.  
**Victor Benjamin:** essa nova estrutura. Então aqui tá mais tá um exemplo de como seria esse essa sendo mais concreto em relação a ao que vem préacamunda. Eh, aí aqui, ó, o HCS, que é um sistema de comercial, que ele recebe os leads de Acquisition, né? ele mandaria um create lead aqui por esse home lead service. Eh, ele publicaria um um evento eh Lead created. Eh, o comercial aqui ele recebe para eh eh recebe esse evento aqui, mas talvez não seja nem nem necessário. Eh, a Hag, que é o nosso sistema de crédito, eh ele recebe e roda a APQ aqui em Credit Experience. A partir daí, opa, rodei a PQ, a PQ tá aprovada e ou rejeitada. Ele atualiza o status no Homelad Service. Home Lead Service publica um evento status changed. E um outro sistema do comercial responsável pela pelo processamento automático, eh ele recebe o resultado dessa PQ, recebe o status change, eh, e aí ele ele verifica se tá todos os critérios de processamento automático e mais uma vez faz um update eh no Homead Service, que por sua vez também faz o o status chang, eh logo eh logo depois eh esse desse status change aí eh como já aqui rodou a PQ, a o essa PA aí aqui aqui seria eh logo após seria a criação lá do do processo no camí a gente migraria eh o início do processo do Camunda iria por partes migrando o o os processos do Camundo para essa  
   
 

### 00:45:51

   
**Victor Benjamin:** nova estrutura. Diz aí, Or.  
**Aurelio Saraiva:** Eh, eh, a gente, eh, você chegaram a fazer um mapeamento de estimativa, eh, eh, por exemplo, aí da, dessa de todas as etapas, é que, eh, aí eu volto naquele ponto que eu comecei, conversei contigo anteriormente, né, Me parece muito grande, né? Me parece  
**Victor Benjamin:** Ah,  
**Aurelio Saraiva:** que me parece que a gente não consegue acabar em eh em um intervalo de se meses isso aí, né?  
**Victor Benjamin:** essa parte não. Essa parte eu acho que você falou a estimativa do dessa parte ou do todo.  
**Aurelio Saraiva:** Não, de de tudo. Por exemplo, a migrar, fazer fazer a a CL, apontamentos, migrar no application, né? E fazer essas partes de de Cunda aqui, né? Eh,  
**Victor Benjamin:** Não, não,  
**Aurelio Saraiva:** eh, em, em seis, em seis meses, sabe?  
**Victor Benjamin:** não. Bem, se tivesse uma equipe de cinco pessoas, eu não acredito que seja possível, muito  
**Aurelio Saraiva:** Tá.  
**Victor Benjamin:** menos com  
**Aurelio Saraiva:** Eh,  
**Victor Benjamin:** uma com um pleno que acabou de acabou de entrar vindo de do mercado.  
**Aurelio Saraiva:** é, eu acho que e esse é o o meu meu maior receio, né, da gente, porque que aí volta lá pro desenho lá de do inicial, né?  
   
 

### 00:47:12

   
**Victor Benjamin:** Esse  
**Aurelio Saraiva:** Eh,  
**Victor Benjamin:** aqui  
**Aurelio Saraiva:** isso aí, porque assim, a gente vai criar, abre esse esse R1 aí com a série de  
**Victor Benjamin:** é  
**Aurelio Saraiva:** baixo,  
**Victor Benjamin:** o  
**Aurelio Saraiva:** de  
**Victor Benjamin:** aí.  
**Aurelio Saraiva:** baixo. Eh, o o que o que que eu tenho medo, tá, ô Víor, eh, o projeto se tornar grande demais, tá? Eu comecei a fazer uma AC, tá? E ela não terminou porque eu tenho o objetivo de matar o home, o homec. Eh, eu comecei um serviço de home lead service, né, para fazer essa sincronização e ao mesmo tempo eu tô saindo docam, tá? Eh, qual que é o risco, né? Se em 6 meses em seis meses muita coisa na acredita muda, muita coisa no mercado muda e dinheiro assinamento estratégico muda, né? Eh, existe um alto risco, tá, dessa ACL, eh, do projeto às vezes ser posado por mais se meses, um ano, porque a gente vai priorizar outras coisas, ou seja, eu vou tirar o capacity das pessoas que tô alocadas para resolver essa frente, né? E no final, né, eu criei mais de dois serviços, né, que eles não estão resolvendo 100% do problema, né, e o problema principal que é o Romc continua, né, e o Camta continua, né, eh, e aí, ou seja,  
   
 

### 00:48:28

   
**Aurelio Saraiva:** né, em vez de eu resolver o problema, eu aumentei o problema dentro da do ecossistema, né, por causa que o projeto acaba se estendendo muito e existe uma grande chance de ser despriorizado, né, isso, isso para qualquer estratégia, tá, gente? Eh,  
**Victor Benjamin:** Sim. É, eu concordo com você, Aurélio, mas eu não consigo pensar em alternativa, não. Deixo para vocês.  
**Aurelio Saraiva:** é que eu pensando que a gente talvez devia fatiar, né, eh, Víor, talvez, sabe,  
**Victor Benjamin:** Não tem,  
**Aurelio Saraiva:** eh,  
**Victor Benjamin:** tem umamento.  
**Aurelio Saraiva:** é, não, mas, mas assim, só que eu acho que fatiar é pedaços completos, né, eh, e não etapas da esteira, sabe? Então, por exemplo, se eu tenho que eh vamos supor, tem a Lopí, né? Eh, seria seria mais fácil eu criar uma estratégia inicial. Vamos sair tudo, tirar tudo do home coin paraa low application sem envolver o Camunda nesse momento e assim simplesmente vai lá. Ou seja, se o projeto morrer no caminho, eu já entreguei uma entrega de valor pro ecossistema da de home.  
   
 

### 00:49:33

   
**Victor Benjamin:** Boa,  
**Aurelio Saraiva:** Não ficou pela  
**Victor Benjamin:** boa.  
**Aurelio Saraiva:** metade, né? Eh, e assim por diante. Beleza. Agora que eu tenho tudo na quest, talvez eu consiga agora, né, olhar  
**Victor Benjamin:** Entendi.  
**Aurelio Saraiva:** para etapas do Camunda, né, com um pouco mais de tranquilidade, né?  
**Victor Benjamin:** É, eu eu eu tinha, Aurélio, eh pensado, não, nem inicialmente a a estratégia era mais parecida com essa que você propôs. Por que que eu mudei? Eu mudei para que eh o mais breve possível eh fosse iniciado o processo de migração do Cam eh com o intuito estratégico de que para negócio isso parecer parecer, opa, caramba, tá tá tá saindo com mundo de verdade, né? Então eu pensei o planejamento para que o início do processo de imigração do Camunda terminasse começasse a Zap, entendeu? Eh, mais fácil de vender, você disse. É mais fácil de vender. Então, foi isso. Mas eh tem essa opção aí que você falou também. Eh,  
**Aurelio Saraiva:** É, é que mesmo mesmo o ponto de vender, né, inicialmente, né, vender, a gente vende muito bem no começo, beleza?  
   
 

### 00:50:53

   
**Aurelio Saraiva:** tá entregando resultado, né? Só que o projeto é tão longo às vezes, sabe, que chega depois de seis meses eh no terceiro, quarto, mais ou menos, cara, a  
**Victor Benjamin:** Ah.  
**Aurelio Saraiva:** prioridade da BU muda, veio alguma diretriz de mercado que muda completamente e a gente precisa mudar todo o esforço da BU por uma outra direção, né?  
**Victor Benjamin:** Aha.  
**Aurelio Saraiva:** Eh, e aí a gente ficou com uma meia saída, né? E  
**Victor Benjamin:** Sì.  
**Aurelio Saraiva:** assim, eu eu aumentei a quantidade de aplicações que eu tenho que dar manutenção, né? e sincronização interna. Então assim, eh esse esse que é o maior maior o maior risco que eu vejo, tá?  
**Victor Benjamin:** É, é riscos.  
**Aurelio Saraiva:** É, e e ser disponibilorizado é um risco até frequente, tá? Eh, não por nossa mudança estratégica, né? Produto muda muito,  
**Victor Benjamin:** É,  
**Aurelio Saraiva:** né? Negócio,  
**Victor Benjamin:** eh,  
**Aurelio Saraiva:** né?  
**Victor Benjamin:** eu, eu, eu entendo seu ponto. Eh, mas assim, eh, eh, realmente é é grande até até mesmo, embora tem uma tem uma chance maior da gente terminar em se meses, né, eh, seguindo só de fazer isso daí, né, acho que apontar tudo pro home de service, enfim, e e realmente eh desidratar o homecore, né, inclusive apagar códigos de desnecessários lá, tabelas, enfim.  
   
 

### 00:52:21

   
**Victor Benjamin:** Eh, e a gente focar o o projeto, o projeto nisso, né? Inclusive, mais uma vez era essa esse intuito, eh, esse intuito na eh inicial. Eh, e inclusive eu falo, eu eu já repeti vári várias vezes as pessoas diferentes que o intuito inicial meu nesse nesse projeto não era não era nem para tirar o camundo início não estavam nem falando eh em muito nessa parte de tirar o camunda, mas eu eu enxerguei que isso ia ser um enabler para tirar o camund e Eu aí eu falei: "p\*\*\*\*, se isso aqui tá, então eu acho que tô no caminho certo, porque p\*\*\*\*, se isso aqui que eu nem tinha pensado com objetivo de tirar o camunda, eh, diminui a necessidade dele, aí eu eu fiquei mais seguro do do caminho que a gente tá seguindo e também achei que isso seria mais vendável eh do ponto de vista de negócio para pra gente tirar o camunda, sendo que é 90% do custo da nossa infraestrutura de home. Eh, tem esses problemas de licença, tem um problema de de uma uma falta de flexibilidade da da ferramenta pra gente implementar coisas novas. Então, eu achei, mas eu eu acho eu acho vocês uma estratégia válida também. Sóério,  
**Aurelio Saraiva:** Vai  
**Victor Benjamin:** a  
**Aurelio Saraiva:** lá,  
   
 

### 00:54:01

   
**Victor Benjamin:** gente  
**Aurelio Saraiva:** vai  
**Victor Benjamin:** tem  
**Aurelio Saraiva:** lá.  
**Victor Benjamin:** point agora.  
**Aurelio Saraiva:** Ah, verdade.  
**Victor Benjamin:** Eh, não sei, acho que é como eu tenho uma outra com Sérgio lá às 11:30, acho que vou vou pular lá pro pro checkpoint. Sei se vocês quiserem continuar falando um pouco mais aqui. Não sei, Or se você  
**Aurelio Saraiva:** Ah, se o pessoal puder, eu depois eu me atualizo depois com você, com checkpint.  
**Victor Benjamin:** tá bom. Então eu vou, eu até tinha sugerido de repente se a gente continuar usando essa sala aqui, fazer se a gente já tivesse terminado, mas acho que vale continuar um pouquinho essa discussão aqui, já que tá todo mundo Sim.  
**Aurelio Saraiva:** Uhum.  
**Victor Benjamin:** Beleza. Valeu.  
**Aurelio Saraiva:** Valeu,  
**Victor Benjamin:** Valeu.  
**Aurelio Saraiva:** Marcelo. Eh, é, eu eu entendo o ponto eh assim, a questão de vend, sabe? Eh, mas eu acho que você tá comprando risco muito alto aqui, ô Víor, sabe?  
**Victor Benjamin:** M.  
**Aurelio Saraiva:** Eh, assim, eu concordo assim, você é é que uma questão de de narrativa, né? Eh, não envolveu nada no Camuda nesse momento e focar numa parte mais menor que eu consigo entregar eh valor é o enable também pro Cama, tá?  
   
 

### 00:55:18

   
**Aurelio Saraiva:** Sem necessariamente eu mexer no Camuda nesse momento, tá? eh para conseguir eh fechar fechar alguma coisa aqui, né, e não fazer, né, eh um pedaço um pedaço de cada coisa pela pelo um ponto da esteira, né, pelo ponto da esteira e ficar pela metade, né? Eh, então esse que é o montro, por quê? Tá, eh, cara, isso a gente fez na acredit inúmeras vezes, sabe? Então, assim, o nosso ecossistema, ele tá extremamente fragmentado, cheio de aplicações no ecossistema, tá? eh, justamente por eh por projetos que são muito longos, né, que são altamente superiorizados e eles estão lá agora eh pela metade, né, e a gente não consegue matar eles, né, e eles conseguem, continuam gerando problemas, sabe?  
**Victor Benjamin:** M.  
**Aurelio Saraiva:** Eh, seguir essa estratégia é repetir a mesma coisa que a gente repetiu em todas as vezes que a gente já fez acredit uma com uma migração, sabe? Então, eh, eu vejo um, eu não vejo que a gente consegue, tá? Eh, eu não vejo o que a gente tá fazendo de diferente do que a gente tá fazendo anteriormente, nas outras vezes que deu errado, sabe?  
   
 

### 00:56:34

   
**Victor Benjamin:** É, é assim, eu eh  
**Aurelio Saraiva:** Угуm.  
**Victor Benjamin:** eu tenho eu tenho duas experiências eh na acreditas eh que uma delas você participou também, que foi o Tiger Team, né, da da migração lá do dos contratos lá para pra plataforma. E e também a gente teve um time de modernization e application, eh, modernization application que a gente teve em home, que foi o que segregou o core, o home core do core, né? E inclusive botou as duas aplicações eh no no núcleo, né? Eh, no caso desse desse projeto de home técnica de engenharia, né, exclusivamente. E no caso do Tiger Team, você fez parte, eh, também já um pouco diferente que tinha coisas de de negócio ali, né? parte de eh  
**Aurelio Saraiva:** Então,  
**Victor Benjamin:** de contato.  
**Aurelio Saraiva:** mas ô, mas ô Víor, eh, o Tagetin e eh repetiu o mesmo problema que a gente tá fazendo aqui, sabe? Eh, Tagetin não deu certo, sabe? ele deu certo com problema, ele foi lá e migrou uma parte, mas o objetivo dele era tirar um monte de coisa dentro do do Dexter, sabe? E e no final continuou a mesma coisa, sabe? A gente criou lá a aplicação para sincronizar com Finops, né?  
   
 

### 00:58:09

   
**Aurelio Saraiva:** E o Dexter  
**Victor Benjamin:** Ah,  
**Aurelio Saraiva:** continuou com mesmo funções iguais com ali, sabe? Ou seja, né? Eh, a gente não conseguiu concluir o projeto, né?  
**Victor Benjamin:** é, eu  
**Aurelio Saraiva:** Eh,  
**Victor Benjamin:** ia te  
**Aurelio Saraiva:** o  
**Victor Benjamin:** perguntar,  
**Aurelio Saraiva:** projeto ficou o projeto ficou lá eh fazendo uma sincronização que gerou mais uma carga de trabalho pro time para manutenção. E o  
**Victor Benjamin:** ó.  
**Aurelio Saraiva:** projeto original, né, o monolito, continuou lá até hoje, né, e tendo que fazer a as sincronizações, tá? Por quê, né? Porque o projeto é é longo demais, tá? Então, por isso que eu a gente tem várias experiências, inclusive várias experiências que eu tive aí assim de projetos muito longo, né, que foram disperiorizados e ficou mais um pedaço da aplicação com sincronização pela  
**Victor Benjamin:** Hã,  
**Aurelio Saraiva:** metade, né? E assim, eh,  
**Victor Benjamin:** sim,  
**Aurelio Saraiva:** e esse é um é é um caso assim, na verdade não deu certo, sabe?  
**Victor Benjamin:** sim. Eh, entendo esse ponto. Eu ia até perguntar o que que aconteceu depois da minha saída, né, que eu fiquei só três meses.  
   
 

### 00:59:03

   
**Victor Benjamin:** Eh, mas o o outro projeto que eu dei de exemplo aqui deu deu muito certo. Mas assim,  
**Aurelio Saraiva:** Mas  
**Victor Benjamin:** eh,  
**Aurelio Saraiva:** o mas isso aí, cara, o o separar o home em home out e home core, cara, não é um projeto de migração, cara. Cara, é assim, eu peguei duas call base e dupliquei ele e subi numa infraestrutura e eu apontei eles. Cara, eu não, eu não fiz migração de nada aí, sabe? Eu só dupliquei  
**Victor Benjamin:** eh,  
**Aurelio Saraiva:** o  
**Victor Benjamin:** não,  
**Aurelio Saraiva:** projeto.  
**Victor Benjamin:** não,  
**Aurelio Saraiva:** Para mim  
**Victor Benjamin:** não,  
**Aurelio Saraiva:** não é uma  
**Victor Benjamin:** não,  
**Aurelio Saraiva:** referência.  
**Victor Benjamin:** eh, Aurélio, eh, assim, deixa eu eu concluir concluir aqui. É o seguinte, eh, o Romicor, nesse caso, eh, teve uma migração de banco, foi uma parada super complexa, teve mexida no MDO, eh, eu acho que durou uns seis meses o projeto, eh, eh, foi bem complexo, mas assim, a diferença, a qual a diferença e a gente a gente entendeu que deu super certo. a gente não conseguiu, acho que a gente conseguiu concluir o assim, tipo, era visto como quase impossível migrar o corpo por núcleo, onde a gente conseguiu, enfim.  
   
 

### 01:00:10

   
**Victor Benjamin:** Eh, então deu super certo, só que era um time de alta senioridade, assim, tinha um principal e três specs, entendeu? Eh, o time também do, embora, né, segundo a sua variação, não tenha dado completamente certo também. O outro time, o time do Tiger era um time de alta senioridade também, né? E e assim, os dois times tinham quatro, cinco pessoas. Esse time que a gente tá estruturando agora, ele pequeno e não é de alta senorialidade, entendeu? Eh, então assim, tá tá em condições piores pegando esses dois exemplos. Um exemplo que não deu certo e outro exemplo que eh eu entendo que eh que deu certo. Então, eh o que eu tô querendo é corroborar a sua eh a sua preocupação, tá? Eh, eu acho que é que é legítima. Eh, enfim, eu eu acho esse esse projeto, né, ele ele super importante pra gente escalar nossa operação, nosso o nosso produto, enfim, diminuir a complexidade na nossa arquitetura e pro nosso produto crescer como um todo. Mas eh é uma parada difícil de vender, né? Eh, embora tenha já, né? botado uma listinha aqui, né, para isso aqui foi, né, foi um dos slides que eu apresentei para negócio, eh, né,  
   
 

### 01:01:59

   
**Aurelio Saraiva:** Eu  
**Victor Benjamin:** e ainda assim é difícil assim, eu eh Eh, eh.  
**Aurelio Saraiva:** eu acho que essa lista eu acho que a a lista de de justificativa tá tá tá boa, tá? E e ela funciona. E eu acho que esse o caminho, tá? Agora, eh, como a gente faz para chegar até onde a gente vendeu, tá? Eh,  
**Victor Benjamin:** Aham.  
**Aurelio Saraiva:** é que a gente pode mudar, a gente pode mudar a estratégia, sabe? Porque  
**Victor Benjamin:** Sim.  
**Aurelio Saraiva:** assim, eh, eu posso criar coisas, né, que podem que eu consiga concluir, tá? Eh, e que habilita me deixar mais próximo da estratégia que é sair do camunda ou e reduzir a complexidade do ecossistema, né? Eh, é uma questão só da gente pensar na na no que em como a gente vai executar, tá? Assim,  
**Victor Benjamin:** Ага.  
**Aurelio Saraiva:** vou voltando, voltando a ponto, tá? Eh, eu não vejo problema na na assim, eu eu a estratégia de sair de sincronização com com application ali, cara, isso faz todo sentido, tá? O ponto é é a gente pensar em escopos menores, né, do do que que precisa ser feito por etapa, né?  
   
 

### 01:03:11

   
**Aurelio Saraiva:** Eh, é só é só isso, sabe? Pra gente não, por exemplo, se se a gente vai fazer a CL, faça a CL inteira, né? Se a gente vai fazer a long, faça a long inteira primeiro, né? Eh,  
**Victor Benjamin:** Ага.  
**Aurelio Saraiva:** para só depois eu ir pro Camunda ou depois paraets ou depois para Verson, né? Eh, pegar contextos bem delimitados e finalizar eles, né? Em vez de meu medo é vamos migrar um pouco da L application, um pouco da AC e um pouco do Camundo ao mesmo tempo, tá? Então é é só esse essa essa essa questão  
**Victor Benjamin:** É  
**Aurelio Saraiva:** assim, sabe?  
**Victor Benjamin:** a a CL, a CL é um meio para lic depois discutir a questão da C.  
**Aurelio Saraiva:** M.  
**Victor Benjamin:** Ele não não é não é um sistema, ele é só uma eh um adapter ali para, entendeu? Então ele ele faz parte, ele é um meio para chegar um fim que é a low application,  
**Aurelio Saraiva:** Угуm.  
**Victor Benjamin:** não é nem pro camunda, tá? Então assim, esse isso isso não é um ACL não é um sistema completo, inclusive eh tá ali no desenho desatualizado que ele vai ficar eh ficaria dentro esse mapeamento é um mapper eh dentro do do do.  
   
 

### 01:04:18

   
**Victor Benjamin:** Então ele não não é um sistema, ele não tem, ele só tem um objetivo de eh eh de enquanto a gente não substitui o MDO para uma coisa mais moderna, ele ele facilitar ali a migração. Então assim, ele é só um meio e que a gente pode discutir a forma, a melhor forma de fazer fazer isso. Mas eu acho que o o objetivo, eu concordo com você, que eh um eh um escopo reduzido que poderia agregar valor, que que tem maior chance, né, de caber nos seis meses, é tipo, cara, olha só, agora nenhum sistema vai conhecer o home core e nem o o e nem o low application. Todos eles vão conhecer só o H service como fonte da verdade da Ptina, né? Então esse poderia ser seu escopo,  
**Aurelio Saraiva:** Não tá.  
**Victor Benjamin:** eh, o escopo principal, né? Eh, que aí a gente conclui e nenhum sistema vai, nenhum sistema de home vai precisar para dados da ficha, nem conhecer o low application, nem conhecer eh o homec, vai ser uma única fonte da verdade do da ficha da do livro.  
**Aurelio Saraiva:** Eh, não sei. Vocês não querem falar também não, gente. que  
**Victor Benjamin:** Não, o que  
**Aurelio Saraiva:** eu  
**Victor Benjamin:** que  
**Aurelio Saraiva:** fal  
   
 

### 01:05:49

   
**Victor Benjamin:** você não sabe? O que que não ficou claro? Você eu tentei eu tentei descrever da forma como você tinha sugerido o que que não tá claro? Que que você você não enxerga o que que tá diferente da forma como você tinha pensado? Угу.  
**Aurelio Saraiva:** vamos vamos supor o seguinte, tá? Você levou lá eh se meses para migrar todo mundo pro pro home service, tá? Eh, para eles conhecerem só home e a Ligation, tá? Sem nenhum ponto. Eh, depois de um tempo, o projeto ele foi cancelado, né, pelo solo priorizar, né? Eh, beleza, tudo passa pelo homes, mas no final eu tenho ainda dados sendo escrito em home core e e longation ao mesmo tempo, né? ou às vezes de sincronizado, tem que fazer sincronização, né? Então  
**Victor Benjamin:** No.  
**Aurelio Saraiva:** aí no final aí no final, né? Aí agora, além de eu de eu dar manutenção no home core para salvar dados da proposta na longe para manterizada, agora eu tenho o home lead service como uma camada adicional de de serviço.  
**Victor Benjamin:** Calma aí. Ô, ô, ô, Aurélio, eh, vamos lá.  
   
 

### 01:07:11

   
**Victor Benjamin:** Eu tinha entendido que você tinha concordado com com o objetivo desse Home Lead Service, tá? Eh, e a partir do momento que tá tudo migrado para ele, eh, e ele, como eu disse, ele não tem eh, ele só vai ter os dados adicionais que os dados adicionais que não não o low application não comporta. E a partir do momento que eu tenho tudo migrado para ele,  
**Aurelio Saraiva:** M.  
**Victor Benjamin:** eh, e tudo apontado para ele, né, leitura escrita, eu não preciso mais do homecore, assim, vou vai matar o homece porque o homece tem outras funcionalidades. Mas do ponto de vista do lead, concluindo isso, eu eu separei eh não não tem mais a necessidade de Riccore nesse desenho. seria seria eh isso, isso, isso tá aqui, entendeu? Search ee eh ee escreve num application e isso deixa eh enler para posteriormente eu acrescentar regra de negócio, transição de  
**Aurelio Saraiva:** Uhum.  
**Victor Benjamin:** estado aqui e o que vai me habilitar para para migrar os fluxos docamundo. Eu não não tô entendendo a sua.  
**Aurelio Saraiva:** Não, não, não. Tô só, tô só questionando, tá? Vou ter alguns pontos, tá?  
**Victor Benjamin:** Tá  
**Aurelio Saraiva:** Fica tranquilo aí.  
   
 

### 01:08:35

   
**Aurelio Saraiva:** Tô só  
**Victor Benjamin:** não, tô  
**Aurelio Saraiva:** questionando aí.  
**Victor Benjamin:** não. Or, desculpa. Tá tranquilo, fica tranquilo que eu tô tranquilo. Eu só que só não quero sair da nossa da dessa reunião.  
**Aurelio Saraiva:** Угу.  
**Victor Benjamin:** F com a gente eh desalinhado. Não no sentido, a gente pode discordar, não tem nenhum problema. Mas eu só tô querendo que eh que a gente tentar entender exatamente o que que você tá falando, o que que eu tô falando e se a gente discorda, tá tudo bem também. Mas se tá claro, é porque antes eu tinha entendido que você tinha concordado com eh com o problema que a gente tava resolvendo e tal, mas eh o escopo do projeto poderia tá mais focado. Então, mas o projeto continua sendo o mesmo, né? Aí eu depois eu acabei entendendo que você eh eh não talvez não tava claro qual seria esse escopo, né, mais reduzido.  
**Aurelio Saraiva:** É, não, eu acho que eu eu só levantei o ponto ali que é que você trouxe, por exemplo, ah, vamos levar seis meses para migrar pro home eh lip service, sabe? Eh, aí eu fiquei assim, pô, mas se você levar seis meses para me guerra por home servec e no final eu vou ter mais uma aplicação no ecossistema só servindo de próx, né?  
   
 

### 01:09:45

   
**Aurelio Saraiva:** Eh,  
**Victor Benjamin:** Ah.  
**Aurelio Saraiva:** dentro do ecrema. Então, assim, eh, eh, mas eu sei, na verdade, dá para fazer isso menos tempo, tá?  
**Victor Benjamin:** Dá para fazer isso  
**Aurelio Saraiva:** Não é  
**Victor Benjamin:** o quê?  
**Aurelio Saraiva:** não é um negócio hãudo  
**Victor Benjamin:** Dá para fazer is?  
**Aurelio Saraiva:** pro R service, né?  
**Victor Benjamin:** É, sim, sim. É sim. É mais um sistema, eu concordo com você, mas eh ele assim a agrega agrega um valor pro contexto de o home core, né? né? De home core, não, de home equity. Eh, eh, na verdade ele ele ele é um sistema, todos aqueles contextos aqui, na verdade, ele ele reduziu a quantidade de sistemas, né? antes, eh, e esse, todos esses contextos de baixo cinza aqui, eles enxergavam dois sistema, low application e home core. Eles só vão enxergar um sistema, é o home lead service. Então, desse ponto de vista, é menos um sistema, eram dois, então diminui a complexidade. É, é um só que eles vão enxergar, entendeu?  
**Aurelio Saraiva:** Não, legal, cara. Eu vou sair para outra ali, mas cara, a gente tá tá certo aí, tá?  
   
 

### 01:11:01

   
**Aurelio Saraiva:** Eu só tô questionando ali, tá? Aí a gente vê como a gente pode quebrar isso mais, né? Eh,  
**Victor Benjamin:** Boa.  
**Aurelio Saraiva:** eu só tenho, eu só tenho uma um, uma observação aí. Essa eu não vou dar muita margem de, de opção, tá? Eh, cara, eu vou pedir para você tirar a palavra lead de todo o sistema do de ROM, tá? Porque lead é uma palavra do contexto de acquisition, tá? E eu acho que se a gente for criar alguma coisa nova aqui, tá? Eu acho que a gente deveria tirar a palavra lead dos nossos ecossistemas aqui, tá? Quando a gente tá lidando com a esteira de home, tá? A gente tá lidando com a proposta, tá? E aí eh a gente pode chamar de application, pode chamar de oportunidade, né? O que for, tá? Eh, só ia pedir para você tirar a palavra lead dos ecossistemas aqui, tá? A medida que possível, claro, eh, tem coisa que tá lá muita entranhada, tá? Porque pra gente não confundir, tá?  
   
 

### 01:11:53

   
**Aurelio Saraiva:** A gente tem muito problema de interpretação de palavras aqui, tá?  
**Victor Benjamin:** Boa.  
**Aurelio Saraiva:** E lead tá no contexto de aquisition, tá?  
**Victor Benjamin:** Bom, vou te dizer como a gente chegou nesse nome. A, eu, na verdade, a minha proposta inicial seria home low application. Não lembro exatamente os problemas que o Ronaldo apontou. Acabei concordando com com os problemas, mas e aí uma pessoa deu uma ideia que na nossa operação inteira, nossa comunicação, a gente chama de lead. Então, na na operação inteira, não é só nos não é nos sistemas, é todo mundo quando se comunica com essa proposta, com esse pedido de empréstimo, eh, chamam de lead. Então,  
**Aurelio Saraiva:** É,  
**Victor Benjamin:** foi por isso.  
**Aurelio Saraiva:** cara, a criite inteira cara a cri inteira. Vai pegar lá consignado, novo consignado, ele chama de lead também. Que vai chegar lá em home também chama de elite, tá? Eh, só que eu acho que a gente não pode levar, eu acho que essa, por mais que tenha questão de eh eh vou esquecer o nome lá da nomenclaturasíquas, né? esqueci o nome. Eh, eh, se a gente levar essa complicidade aqui, a gente vai confundir o ecossistemas, tá?  
   
 

### 01:13:02

   
**Aurelio Saraiva:** A gente a gente já tem essas esses problemas de definições quando a gente tá falando de arquitetura, tá? Eh, o que que é um lead, o que que é um aplicate, o que que é um cliente, tá? E eu acho que a gente precisa resolver isso do nosso ponto de vista técnico aqui, tá? Assim, lead, cara, lead é uma palavra do do em termos técnicos do contexto de aquision, tá? Eh, como a operação vai chamar, se vai chamar lá no MDO de lead, cara, lá segue do jeito que eles querem, tá? Mas eu acho que internamente aqui a gente não pode eh a gente precisa separar isso, tá? Isso tá  
**Victor Benjamin:** Tá  
**Aurelio Saraiva:** no contexto  
**Victor Benjamin:** bom.  
**Aurelio Saraiva:** de application ou a gente vai chamar de application ou de long, tá? Eh, para não gerar confusão ali com outro contexto de aquis.  
**Victor Benjamin:** Tá bom. Eh, beleza, fechamos aqui. Eh, eu acho que vale eh, vale a gente marcar um outro um outro papo eh junto com maçã, inclusive, da gente eh bater o martelo em relação a essa essas duas possíveis estratégias,  
**Aurelio Saraiva:** Mhm.  
**Victor Benjamin:** né?  
   
 

### A transcrição foi encerrada após 01:14:35

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
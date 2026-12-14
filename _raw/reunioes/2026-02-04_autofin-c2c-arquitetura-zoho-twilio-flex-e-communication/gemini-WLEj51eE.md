# ð Observações  

 4 de fev. de 2026

## Autofin C2C: Arquitetura - Zoho, Twilio Flex e Communication

Convidados [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Vanderson Wilson Da Rosa Nunes](mailto:vanderson.nunes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Sone](mailto:fabio.sonehara@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [Autofin C2C: Arquitetura - Zoho, Twilio Flex e Communication](https://www.google.com/calendar/event?eid=MDg5N3Voc21iMjNyMjVjMnZnaXJ1bDVjMXUgdmFuZGVyc29uLm51bmVzQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.pslgdnkh54mm) 

  

### Resumo

Sone apresentou os desafios do CRM Bitrix para a integração com plataformas da Acreditas e o uso de IA, propondo a desidratação das funções do Bitrix para migração, começando por Contact Center e Carterização. A pessoa que falou em seguida argumentou que a migração da parte transacional deve ser priorizada, pois é essencial para relatórios, carterização e engajamento, permitindo que a equipe de dados trabalhe em relatórios. A carterização e o Contact Center seriam migrados para o Zorro e Flex, sendo que as regras de distribuição no Zorro precisariam ser comunicadas ao time de CJ Tools. Sone concordou que o transacional é a base e que é preciso mapear o que os times Comercial e Formalização preenchem no Bitrix para definir o mínimo necessário para o transacional e criar as telas de *backoffice*. Além disso, é necessário entender o fluxo de IA com o Brain.

### Detalhes

  - **Desafios com o CRM Bitrix e Arquitetura Ideal** Sone introduziu o objetivo de discutir a arquitetura ideal e a jornada do cliente para o produto Cíclo C, atualmente uma vertical de alto valor que realiza financiamento entre pessoas físicas. O Bitrix é o CRM que concentra todas as funcionalidades principais do negócio (CRM, Contact Center, régua de comunicação e engajamento, transacional), mas é um ofensor para a integração com as plataformas da Acreditas, limitando o uso de IA ([00:00:00](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.lyc7e9cnumqd)). A ideia é desidratar as funções do Bitrix para migrar para o Brain, começando pelo Contact Center e Carterização ([00:01:26](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.14zfot88bcg)).
  - **Estratégia de Desidratação do Bitrix** A Sone confirmou a intenção de descontinuar o Bitrix e substituir seus componentes por outros componentes da plataforma Acreditas, começando pela carterização e Contact Center. O objetivo de remover o Bitrix está fortemente ligado à necessidade de usar a IA, que exige estar plugado no Brain. Para conseguir usar a IA, a pessoa precisa remover a parte de engajamento e o Contact Center simultaneamente, o que, por sua vez, exige a remoção da carterização, pois ela não pode ser reaproveitada em outra ferramenta como o Flex ([00:03:50](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.4g02nsnvyfdq)).
  - **Priorização da Migração Transacional** A pessoa que falou em seguida argumentou que a parte transacional deve ser a primeira a ser migrada, antes da carterização. Isso se deve ao fato de que relatórios, carterização e engajamento dependem do transacional para se conectar aos componentes da Acreditas, e migrar sem o transacional resultaria em soluções paliativas ([00:04:56](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.s1ct5xmfgg3t)). Uma vez que o transacional esteja funcionando, o time de dados poderá trabalhar em relatórios, permitindo o desligamento dessa parte do Bitrix ([00:06:05](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.lbrltbpoojs0)).
  - **Carterização e Integração com Plataformas** Foi discutido que o Bitrix lida com carterização e Contact Center, sendo a ideia migrar para o Zorro e Flex ([00:01:26](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.14zfot88bcg)). A solução de carterização usaria o Zorro, onde a regra de distribuição é configurada, pois a dinâmica de Cíclo C envolve consultores atendendo múltiplos *leads* de uma vez, diferente de outras verticais ([00:06:05](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.lbrltbpoojs0)). A pessoa afirmou que, caso a carterização seja priorizada, é necessário comunicar ao time de CJ Tools, pois não há previsão no *roadmap* ([00:09:53](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.41dbdctwf655)).
  - **Regras de Distribuição e Configuração de Contact Center** O Sone ressaltou que a regra de distribuição é o que muda de um produto para outro no Zorro ([00:07:17](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.5adjmt8pcd6y)). Sobre o Contact Center, a pessoa descreveu que o COD (sistema de Contact Center) tem dois modelos (Auto e Benefícios), e para o Comercial é sempre empurrado ([00:16:18](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.ykp532y5c7w2)). Para a carterização no Contact Center, foi sugerido usar o microsserviço *Origination B* para indicar o consultor responsável pelo cliente, mesmo que o fluxo ideal em plataforma seja não conhecer quem está carterizado, a solução em Benefícios usa o CRM para verificar a carterização ([00:17:48](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.c5zf47cnxhu1)).
  - **Engajamento e Comunicação do Cliente** O Sone explicou que o engajamento com o cliente (envio de comunicações, canais) é feito pelo Bitrix ([00:02:38](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.6i5lco4n466i)). A parte de gerenciamento de campanha e contato pode ser feita via Braze, que seria a ferramenta ideal ([00:12:12](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.t51kyhrdz3aj)). A Braze interage com plataformas de comunicação como WhatsApp e *push*. Para a Braze funcionar, os dados de contato do cliente já devem estar no CDP, o que já está configurado para os *leads* de Cíclo C, faltando apenas a classificação de *cluster* ([00:13:30](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.hoz6anyd8ifu)).
  - **Desafio com o Fluxo de Comunicação e Limitações Técnicas** O Sone descreveu um problema com o fluxo de comunicação do Bitrix, onde um *plugin* externo é usado para disparar mensagens do WhatsApp, e os *webhooks* caem para a API desse fornecedor. Isso impede a desidratação gradual de funcionalidades, como o envio e recebimento de mensagens, pois todo o redirecionamento para o Contact Center é feito por esse *plugin* ([00:20:26](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.asdkjwltokiw)). Além disso, o Bitrix possui limitações de taxa de requisições por segundo (até 5 por segundo no plano mais alto), o que impede a escalabilidade da plataforma ([00:27:34](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.jycne5sisreq)).
  - **Prioridades e Próximos Passos (Transacional e Brain)** O Sone concordou que o transacional é a base, e o mínimo necessário para a migração seria levar o fluxo até a carterização ([00:21:50](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.rcewumyfawpz)). Uma dúvida crucial é onde o analista passará a preencher os dados do cliente após a migração, sendo o ideal que o fluxo comece na nova plataforma de operações e sincronize com o Bitrix, mas nunca o contrário, para evitar restrições de plataforma ([00:23:17](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.5stqxdybzka7)). Os próximos passos definidos incluem mapear o que os times Comercial e Formalização preenchem no Bitrix para entender o mínimo necessário para o transacional e criar as telas de *backoffice*. Em paralelo, é preciso entender o fluxo de IA com o Brain ([00:35:51](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.t6ux7gkkfvkt)).
  - **IA, Bots e Arquitetura Ideal vs. Solução Rápida** Foi discutido que o fluxo de IA incluirá agentes para qualificação, negociação e coleta de informações. O Sone sugeriu que a Braze cuide do engajamento (lado direito do fluxo), e o Flex, que tem ferramentas como o Twilio Studio, cuide da conversa com o bot (lado esquerdo) ([00:38:47](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.rnhoprlnq8gs)). Uma alternativa mais rápida seria desenvolver um bot via API do Bitrix para lidar com a IA, permitindo uma transição mais suave antes de implementar a arquitetura ideal ([00:44:16](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.cayfw8anfsdb)). No entanto, o Sone expressou preocupação em como justificar ao Sérgio (chefe) a necessidade de migrar para o ideal, dadas as limitações do Bitrix ([00:42:35](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.xfutr3c4cq8i)).
  - **Simulação e Captura de Proposta** O Sone destacou que a simulação e captura de proposta são essenciais e precisam estar integradas à plataforma ideal ([00:48:15](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.doqnvc10hykw)). A captura de proposta no fluxo ideal exige o uso das conexões da plataforma para garantir que os dados e documentos do cliente estejam no lugar correto, além de possibilitar a jornada de simulação e captura de proposta no WhatsApp ([00:49:29](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.d3eq1wn8xs2v)). Foi decidido focar no desenho da arquitetura ideal, linkando as funcionalidades às ferramentas da plataforma (Contact Center, Braze, etc.) e considerando que a solução rápida resolve apenas o momento, mas não os problemas futuros de simulação e captura de proposta ([00:52:04](https://docs.google.com/document/d/1qZTgEAINuiMzO_K_N0Dr09UTNu7i4ms1iG0WLEj51eE/edit?ouid=108913238464406425154#heading=h.m361nflgp6z9)).

### Próximas etapas sugeridas

*Não foram encontradas próximas etapas sugeridas para esta reunião.*

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KS6TyizmcRVUi5T65w-DDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de fev. de 2026

## Autofin C2C: Arquitetura - Zoho, Twilio Flex e Communication - Transcrição

### 00:00:00

   
**Sone:** tô transcrevendo aqui, tá? Ah, fazer uma introdução e depois começar nosso problema aqui. Mas bom, obrigado todo mundo ter participado aí. Eh, na queria trocar uma ideia com todos vocês sobre sítio C. E a ideia da gente tá querendo montar aqui o que seria uma, além da jornada ideal, que seria a jornada do cliente, a visão de arquitetura ideal de Coc e hoje é uma vertical ali de altofim, onde a gente faz o financiamento entre duas pessoas físicas, né? E é um projeto que saiu bem outsider, assim, saiu lá com um time de pH, então usando muita ferramenta low coding, ã, usando até fornecedores externos para fazer coisas que a gente tinha dentro de casa. E a gente tá nesse momento plotoformizando ali todo o produto. E a gente tem uma grande questão aí que é o nosso CRM, que é o Bitrix, que é esse carinha aqui, que é um CRM que ele basicamente tem todas as funcionalidades, todo o core do negócio tá nele, né? Então ele é SRM, ele é contact center, ele tem régua de comunicação ali ou régua de engajamento com o cliente. H tudo é feito nele e ele hoje acaba sendo um ofensor até pra gente conseguir plugar nas coisas de plataforma da acreditas, em produtos de acreditas. Ã, tem rolado uma uma pressão ali, uma vontade muito forte da gente conseguir usar IA em Coc.  
   
 

### 00:01:26

   
**Sone:** Então a ideia é que a gente fosse pro Brain, mas tipo para isso a gente tem que desidratar coisas aqui do CRM. Então, a ideia é a gente entender assim com vocês eh visão de quais componentes ou o que que a gente precisa fazer para sair aqui de cada coisa do que o nosso CRM faz, né? E principalmente quando a gente começa a falar de cartização, de zorro, questão de contact center também, onde a gente pluga com communication para conseguir fazer essas funções e também entender o que que a gente tem pronto, pronto, pelo menos assim, cara, pluga nesse componente, mas beleza, você tem que orquestrar aqui a a comunicação com esse componente ou o que que a gente teria que desenvolver do zero, né? E basicamente assim que a gente conseguiu fazer aqui. Depois até posso abrir aqui o Brix para vocês para mostrar todas as funcionalidades, mas eh o que a gente viu assim que que a gente separou, né? Ele tem toda uma parte gerencial ali, tá? O tipo de relatório, então eu consigo ver todo o relatório do funil, quem tá atendendo o quê, ou seos de também, então o tempo que o cliente fica em cada etaba, o tempo que eu demoro para atender o cliente, tem toda a parte transacional também. Então da todas as informações que o pessoal imputa do cliente eh para calização do cliente estão no Bírix também.  
   
 

### 00:02:38

   
**Sone:** Carterização também é feita ali, então eu tenho todos os meus meus analistas eh tão atendendo lá e também o Brix faz toda a função de carterização. Essa parte aqui também é a parte de engajamento com o cliente. Então o como que eu envio o primeiro contato para ele, o cliente não me respondeu, depois de quanto tempo eu vou enviar de novo, quais comunicações, qual canal, é tudo feito no no Bitrix também. E toda a parte de contact center também, que é no momento que o cliente respondeu, toda a conversa acaba ocorrendo no Brix. Deixa eu ver se mais alguma coisa aqui também. E aqui uma coisa nova que o pessoal tá botando lá também, seria aí que a gente fala mais de a que a gente tá ã via Bitrix mesmo fazendo uma implementação ali de uma solução com com o IA para ter um chatbotzinho ali para falar com com o cliente, né? E aí na visão ideal ali que a gente tem de de arquitetura, a gente começou a a dividir essas coisas para entender, tipo, quais seriam os componentes que creditas aqui ou componentes que a gente tem que um fazer cada função. Mas eu acho que a ideia hoje, principalmente é entender principalmente como que a gente conseguiria fazer essa parte de caracterização e contact center com o cliente, tipo pra gente entender porque nós o que a gente tá entendendo aqui é que a gente não vai conseguir sair do Bitrix, se vingar para uma plataforma nova, então a gente quer ir desidratando as funções.  
   
 

### 00:03:50

   
**Sone:** Então, tipo, tá, daqui a pouco eu tiro a caracterização dele, tiro essa parte de engajamento com o cliente, vou tirando essas funções e plugando na plataforma como um todo, né? Esse backoffice ele é o de operações, isso aí. Então, seria é o que a gente imagina que a gente vai ter que construir alguma coisa ali paraa operação acompanhar os esse tipo de coisa, né? Uhum. Ã, tá. Eh, só para ver se eu captei a ideia. Eh, então a gente tá, a ideia seria fazer uma descontinuação do do Bitrix mesmo aí e substituindo todo todos os componentes, tá? Nossos componentes. Exatamente. Iniciado por caterização e conta que acontece. É, é o E assim até por que isso? Porque existe uma vantagem muito forte da gente conseguir usar IA. Então a gente entende que pra gente conseguir fazer isso, a gente tem que minimamente estar plugado da tá conseguindo usar o brain certinho para validar e para eu tirar a E é esse o ponto, né? Eu não consigo no Bitrix tirar só a parte de engajamento, por exemplo, que é o de enviar o primeiro HSM pro cliente e depois redirecionar ele pro contacto próprio Brix. Pelo que a gente tá entendendo, eu tenho que tirar as duas coisas juntos.  
   
 

### 00:04:56

   
**Sone:** E aí se eu tiro, eu tiro o contact center, eu tenho que tirar a carterização também, porque eu não consigo reaproveitar a caracterização do bitx para reaproveitar lá no flex, então acaba tendo que tirando esses componentes, tá? Mas ah, assim, olhando todas as diferências que tem aí, tá? Eh, a parte principal para sair é o transacional primeiro, sabe? Não é carterização. Por quê? Porque a carterização vai precisar do transacional, tá? Para você fazer o relatório, você vai precisar do transacional. Uhum. Para você fazer o engajamento com a ilha, você vai precisar do transacional. Porque assim, tudo vai tá eh conectado com os componentes acredit. Então, se você não levar o transacional, você não conecta, não consegue levar o restante, sabe? Então, eh, beleza. Talvez eu consiga usar o contacto pro center ali, consegue usar outras coisas, mas assim, vai ser sempre um puxadinho. Uhum. Sabe? Ou seja, você sempre vai ter que voltar lá e refazer aquilo que você acabou fazendo. Então, assim, o ideal é que você migre ou faça o transacional primeiro funcionar, sabe? A carterização continua rodando no Bitrex ali, só que toda vez que ele tiver que fazer alguma operação, alguma coisa assim, no transacional do, né?  
   
 

### 00:06:05

   
**Sone:** Uhum. Eh, que inicialmente, por exemplo, alteração de status ainda ocorra, por exemplo, manualmente. Se não tiver uma IPI às vezes, sabe, para fazer isso via Pitex, né? Beleza, ocorre internacional e aí a pessoa vai lá num num coisa e, sei lá, muda o status do que precisa lá, sabe? Uhum. Mas você trouxe pro transacional. Uma vez que você tem o transacional, o time dado já consegue trabalhar, por exemplo, em relatórios. Agora eles conseguem trabalhar relatório. Aí eles vão criar paralelamente o relatório e aí você desliga essa parte. Então, entendeu? Tudo tá conectado a àracional aqui. Ultraal. Beleza. E aí o ponto importante, pensando em tradicional, você entende que a a até tem uma questão de zorra aqui, mas o transacional eu acho que seria realmente basicamente backofice ali plataforma no application, asset e person também, né? Tem, bom, personal docum sem, mas plataforma mais cor ali de dadositos a carterização, a solução talvez pudesse utilizar igual o preciso do que a gente fez para outra filma. Sim, ou não? Hum, entendo que não porque a dinâmica é um pouco diferente. A gente tá falando de um comercial, então ele pode atender um lead mais de eh mais de uma mais de um lead de uma vez assim, entendeu?  
   
 

### 00:07:17

   
**Sone:** Então a ideia é tentar discutir com vocês uma forma de que não seja puxada e aleatório e sim realmente direciona questão de não é um surprise, né? Eu tenho ali um uma quantidade de de consultores que são ativos e distribuídos esse trabalho paralelmente. Mas a a a solução é a mesma ainda, tá? Assim, a interface ali que vai o consultor vai acessar para ver o botão é a mesma. a integração casual é a mesma. O ponto é que lá dentro da assim a conexão com a carteiração é a long, então da longer jeito. Eh, e aí lá dentro da da sorra é que a gente vai configurar, por exemplo, eh, especificiado, olha só, o produto de sítio C, né? A regra de distribuição é essa aqui, é diferente ao fim. Então o que muda, né, de um produto para outro é a regra de distribuição. Então ali eu posso definir que é, sei lá, empurrada, eh, distribuída ou pode ter no máximo um, no máximo 10, né? Essas regras tá lá. Então isso é o que a aí depende da da web pick, né? Eh, que aí ajuda a parametrizar essas coisas assim. Então, eh, fica parametrizado lá, entende? É porque nós estamos falando de carterização, mas pelo que eu tô entendendo aqui, eh, primeiro tríc tradicional, mas antes é porque tem comunication, como eu tô no chapéu de CJ Tools e de Comunication ao mesmo tempo aqui.  
   
 

### 00:08:44

   
**Sone:** Mas falando de carterização, eh, tá previsto para isso aí acontecer, tipo, ainda nesse quarter, como é que tá o tempo? Falando de carterização ou não? Você não sabe ainda? Tá, é um papo inicial aqui. Aqui a ideia de conseguir desenhar jorn arquitetura ideal para começar a entender o nível de complexidade, esforço, pra gente mostrar pro Sérgio para ver se vai para ver se ele se porque hoje a gente tem um roadmap fechado em CC brincando até o Q3, brincando. Mas aí a ideia, mas mostrando essa arquitetura, talvez a gente consiga mais eh pessoas para nos ajudar e conseguir tocar especificamente arquitetura ideal. já adiantando isso. É realmente entender ali quais são os pré-requisitos que a gente precisa no final assim, tipo que ele gostaria muito de ver, cara, eu quero ver e rodando aí, atendendo os clientes e aquela coisa toda. Mas cara, para fazer isso da forma correta, a gente precisa disso, disso, disso, disso, disso. O porque aí, por exemplo, para rodar I aí, cara, vou precisar tamb transnacional, sabe? Senão eu vou ter que conectar a IA com com isso aí. Puxadinho, puxadinho, puxadinho, né? O pedido, o pedido que eu faço aqui, né?  
   
 

### 00:09:53

   
**Sone:** É assim, uma vez que caso a gente chegue, né, você consigam desenhar etc, as discussões rolarem e for falar com sé, realmente is for priorizado, aí me fala, porque não tá previsto nada no roadmap de CJ, nem a web pique nem nada com relação à caracterização de CC. Caso seja, não tem problema, é só me avisar que aí a gente vê que que como que a gente encaixa e tal, cara. Tem bastante coisa interracional para fazer aí. Então ultracional um bom bom espaço aí. E é só mostrando aqui para vocês basicamente a área de negócio mesmo ali. Cío se tem um BDEV que é o siloma. Então ele basicamente é o gestor aqui de todo de todo vírão ele configura tudo. E criei aqui um funil ã basicão. Aqui é onde também a vi, né? Vai alimentando os cards aqui, fazendo algumas movimentações quando precisa, umas das áreas de sítio assim que a gente tem. E o time comercial chega e cara, mexe aqui. É tudo jogado, todo mundo vê tudo. Se eu quiser aqui, sei lá, do Diego aqui falar com o link dele, pegar venda para mim, eu posso fazer, né? É uma coisa assim, o bom é que a operação é pequena, então a gente tem um controle maior, né?  
   
 

### 00:10:55

   
**Sone:** Se as operações calarem, a gente perde tá o controle, né? Principal é isso. E aí tem algumas coisas aqui misturadas, né? Então, toda essa parte de câ todo mundo tem acesso, todo mundo pode mexer. Tem toda a parte de automação que aí mistura uma série de de coisas também. Então, todo o envio de ã, tipo, o cai na coluna. Opa, bonito. Então, tem uma série de de automações aqui para cada coluna do Bits, né? Então leit cai aqui, os caras mesmos fazem as automações, tratamento de dados, algumas regras e no meio do caminho tem tipo isso daqui, cara, uma pausa. Aí eles ficam ali distante de tanto tempo esperando alguma coisa acontecer, eles criam uma automação. Aí beleza, aí sei lá, chega um momento aqui que tem um envio de mensagem de WhatsApp do cliente. Aí se o cliente não responder vai acontecer uma automação que vai levar esse link para uma coluna tal. E nessa coluna tal começa a ter algumas pausas também, tipo aqui envio de WhatsApp, envio de e-mail, algumas pausas que todo a parte de e até toda a parte de automação tá misturada. É tipo o que que tem que acontecer no CRM e automações que enviam pro cliente de comunicação mesmo, né?  
   
 

### 00:12:12

   
**Sone:** Então aí um outro exemplo aqui que tem, sei lá, dependendo do que acontece nessa coluna, esse cliente não não responde, vai para uma outra decadência e lá tem uma série de automações falando, opa, falando de aqui. Então aqui fica, cara, vamos 21 faz coisa pro cliente. Pesso não respondeu no outro dia as ones, faz outra coisa. A gente não respondeu, faz outra coisa. Aqui é uma série de coisinhas que vão acontecendo, que isso daqui é 100% engajamento. Então é, cara, quando a gente não respondeu, o que que eu faço? Qu gente não responder, o que que eu faço? Esse tipo de coisa, talvez até não seja forma que mais, tipo, a gente tem alguma ferramenta que que faria isso aqui ou a gente teria que desenvolver essa parte? Pelo que eu tô entendendo, entendo que seja braz que vai passar a fazer, mas ainda não sei se a ideia é essa mesmo. É esse essa parte de gerenciamento de campanha e contato dá para fazer todas via mais seria o seria o real. Uhum. Aí e dá para você utilizando ferrament segmentação e tiver com transacional todo completo, aí dá para passar todas as informações de contato para pra BRZ. Aí lá você consegue criar segmentações de de campanha e conforme vai evoluindo, ele vai passando por esses fons.  
   
 

### 00:13:30

   
**Sone:** Não, perfeito, perfeito. Pra gente poder anotar aqui o grande questão aqui de si é isso, tipo, tá tudo aqui e eu não consigo muitas vezes isolar uma coisa só. começar a tirar tudo para para conseguir fazer. Ã, uma dúvida, a Braz hoje ela tem interação com alguma plataforma de comunication para eles ou alguma coisa assim? Sim. Eh, todo esses pares de comunicação só só no p, né? WhatsApp e push. WhatsApp e push tá aparecendo. Eh, a gente web hook faz a integração com com a nossa plataforma. Então, tipo, caiu na na camada de vi essa dúvida, tipo, ah, um lead que eu iniciei engajamento com braze, ele respondeu, já cai direto ali, toda comunication conseguir botar ele num num específico ali fazer caracterização, tudo mais, p\*\*\*\*. Só que aí o é porque a Blaze puxa eh dados ali de CDP, né, da seguinte, essa parte transacional já tem que tá funcionando para Não. Sim, sim. Hoje o pelo menos isso, né? Ger for padrão lá, então lead de sítio assim, pelo menos todos os dados de contato eu já tenho no no CDP lá certinho, tem os IDs tudo. Tem mais um dado só. Tava conversando com o Max Max Barroso que a gente precisaria ter que a classificação do cluster, mas é tranquilo também da gente alimentar, não teria nenhum problema.  
   
 

### 00:14:51

   
**Sone:** Mas pelo que eu tô vendo também essa parte aqui vai demorar um pouquinho pra gente chegar lá. Mas boa, boa. É mais entender o que a gente montou aqui. Tava certo pensando em em ferramentas. Trabalha com uns dois anos aí. Que nada até o final do quarto terminar. Só vou precisar dar uma saidinha porque minha filha tá na tá no filmeado. Ah, só faz esse desenho aqui para falar assim desenvolve. Não, isso aí é road map para mínimo. Depende do tamanho do time, né? Exato. Tiver umas 40 pessoas, dá para fazer em 1:30, se meses. Não, mas só para entender, no final das contas, eu acho que assim, carterização, eh, nós como se nos podemos apoiar ali. Acho que a parte de complication é a parte do contact center ali embaixo, talvez é de engajamento ali, né? Se eu não entendi errado. É, ojamento tá pronto, entre aspas, né? Porque eh vocês já tem um número, né, de WhatsApp. É, seria mais um trabalho realmente de parametrizar o fluxo, né? Mas eu acho que integrações assim não teria muito além de fazer o disparo realmente para braz essa campanha os dados já estão no CDP, vai ter a personando que a gente tá que a gente trabalhou transacional.  
   
 

### 00:16:18

   
**Sone:** É, seria mais progressão mesmo ali. Basicamente é o siroma trabalhar na jornada de comunicação ali com como com com o time mesmo. seria mais assim a gente seria mais a configuração do COD para ele. É configuração configuração do curso de atendimento assim, né? As fas eh é fos eh regra de de envio, qual fila vai vir uma configuração um pouco beleza. Mas essa essa parte também é uma coisa que eu fiquei na na dúvida assim, ó, porque a tua também tem uma parte de de caracterização ali, né? Então, tipo, a ideia é que sempre saia da Zorro Proflex, né? E a nossa ferramenta fazendo ali. É, tipo, o COD tem dois modelos, né? Auto e de uma forma e benefícios de outra. Uhum. Eh, porque como é que funciona? Eh, o Contact center da eh teoricamente ela é sempre empurrada. Uhum. Então, eh, o entendimento só é iniciado se o cliente mandar uma mensagem c na fila. consor entender. Negociação, por exemplo, não tem carização, então é uma fila físico mesmo, né? O primeiro que chegar é atendido pelo primeiro disponível. Só que aí para comercial, eh, tanto que é OP quanto tem o mecanismo de carterização.  
   
 

### 00:17:48

   
**Sone:** Aí uma forma, uma solução que a gente perguntou que eu acho que é ideal de vocês usarem também, a gente tem um um microsserviço que chama Origination B, que aí por ele vocês vão indicar pra gente, ó, esse cliente ele tá caracterizado é para esse consultor. Então a gente sempre verifica, quando a pessoa cai na fila de atendimento, a gente consegue direcionar para qual consultor de fato ele vai ser atendido. Só que para benefícios, eh, eles usavam seus forces e agora estão usando o CRM para carerização por conta de prazo lá e tal. A gente que tá consultando os CRM para ver quem tá caracterizado. Entendi. Idealmente como plataforma a gente não deveria conhecer. O fluxo deveria ser o mesmo que a autoe tá fazendo vocês mandarem pra gente, certo? Não, beleza? Ã, aí uma coisa que a gente tava pensando também no sítio si a gente tem uma questão ali do do lead que é que a gente fala da urgência de compra, né? Então são poucos leads que eu quero falar com ele. Ã, na verdade eu quero falar com todos os leads, mas tem um lead específico que eu quero mandar ele direto pro consultor. Então realmente, cara, recebi esse cara, validee, tem crédito, eu carteirizo e mando pro consultor e muitos leaders, o resto eu vou ter tratar ele provavelmente com bote, porque ah, eu vou ter que validar mais informações, entender como é o Sim. Então tem que ter um momento realmente, né?  
   
 

### 00:19:07

   
**Sone:** Eu tenho que tá falando com um cara que quer comprar de uma pessoa física e já sabe quem é essa pessoa física. Claro, começa a fazer algumas perguntas para Nutrias para ver se ele tá nesse momento. Então, sei lá, 80% dos leaders de sítio assim e o primeiro passar por um bote. Ã, aí mais para entender, tipo, esse bote seria o quê? Seria mais um uma pessoa na fila, tipo, como que a plataforma vê isso? É isso. Ainda não tá, a gente não tem um caso desse ainda, mas o que a gente tem conversado com os beb Auto tem que fazer também testes e tal, eh, a gente se basear no mesmo mecanismo de carterização, vocês vão enviar pra gente, ó, esse lead, ele vai conversar com o bote. Carteriza pro bote. É, aí a gente vai tratar dentro do nosso fluxo ali como se o bote fosse uma feira específica, né? Ou um consultor específico aí que aí ele dá um bypes, ele vai direto para uma automação ali e aí você tratam, né? Tipo, ah, se cai pro bote, aí faz o transbordo, vai pro entendimento humano, não sei se vai chegar, não seria, não seria, seria realmente essa essa ideia. Assim, vai ficar aí com o bote e o bote vai meio que reclassificar e aí fazer um transbordo, só que aí tem que pegar esse resultado e entender também aí muda a prioridade do L assim algo nesse sentido.  
   
 

### 00:20:26

   
**Sone:** Mas acho que é mais entender ali realmente euia considerar o mod daização também ou não. É, idealmente sim. Aí aqui a gente tem um desenho dos negócios que a gente tava pensando que é legal de mostrar o problema do do Bitrix, né? Quando a gente fala de de comunicação, a gente basicamente tem isso aqui, tem o card lá, aí tem aquela aquele fluxo que eu mostrei que são as regras de automação. E quando eu tenho que enviar uma mensagem tem um plugin de um fornecedor aleatório que a galera achou lá que o Bitx tem uma tipo confluence assim, uma marketplace de plugin que a galera comprou esse plugin lá da BR24 que esse plugin faz o disparo do WhatsApp pro cliente, né? Então eu acabo seando nesse fluxo aqui, né? Aí beleza, 24 vai usar os nossos AP do Twin para falar com o cliente e o web hook da Twin acaba caindo para essa p dos caras, né? Então todo esse nosso problema é por causa disso aqui. Tipo, eu não consigo do Bitrix direto disparar uma mensagem para para Twitter ou para alguma API quando a gente tá falando de WhatsApp, né? Que não seja da da BR24. Então eu não consigo tirar, tipo, putz, só essa parte de envio e recebimento de mensagem, né?  
   
 

### 00:21:50

   
**Sone:** Esse é o grande o grande problema que a gente tem. E aí esse plugin mesmo ali que já faz todo o redirecionamento de quando o cliente responde, joga pro contact center ali pro pro analista trabalhar, né? Acho que esse é o grande o grande problema nosso aqui de não conseguir eh desidratar aos poucos as coisas, mas eu acho, cara. Não sei se alguém tem alguma dúvida só para que para mim o buraco é um pouco mais embaixo, mas acho que é um caminho mais claro. Sim. É o uma vez que a gente tem ali pelo menos a a base do ultracional, tá? O ultracional não é muito assim, não significa que eu tenho que fazer 100% todo ultracional, sabe? Sim, mas eu acho que assim, a gente pode estruturar eh eh qual que é o mínimo pra gente levar o projeto nacional, qual que é o mínimo pra gente começar a habilitar outras frentes ali para ser desatórias. É, eu acredito que seria até a de fato até a caracterização, porque pensando em proposta, ela passa por algumas etapas e quando ela tá numa etapa específica é que eu tenho que carterizar. Então acho que pelo menos isso eu tenho que levar pro tradicional. O mínimo assim é essa essa esse tipo de de coisa de fluxo, né? E aí a gente pode manter um tempo também, tipo, o que eu penso muito é aonde que eu boto, né, quando eu levo pro transacional, essa essa essa é uma dúvida, né?  
   
 

### 00:23:17

   
**Sone:** E aonde que eu boto o analista que tá aqui preenchendo dados? Se eu levo ele pro portal de operações aqui uma tela para ele começar a preencher esses dados da proposta lá ou se eu deixo ele ainda mexendo aqui e fico sincronizando. O Bitrix ele tem ele tem mecanismo de web hook também. Então, tipo, ah, sempre com card atualizado, mando web hook e aí eu jogo esses dados application lá, por exemplo. Esse é um ponto que eu tenho dúvida, porque se eu fizer isso, tem um ponto que depois nunca mais não querei que a gente saia do Bitx também, né? Então, tem que ser, tem que ser ao contrário, tem que ser partir de de lá, né? E aí, e o que tá lá pode sincronizar aqui, tá? Talvez, sabe? Mas ao contrário não deveria ocorrer, tá? Tá. Eh, até porque a gente começa a colocar um monte de restrições na plataforma, tá? Por exemplo, pessoa precisa estar autenticada, precisa ter registro de acesso assim, eu vou simplesmente lá salvar informação e beleza. Sim, sim, sim. Quem quem é essa pessoa que que registrou sabe? É, não é o Bitrix. Nossa, esse funcionário é bom, hein? É o edito aqui.  
   
 

### 00:24:19

   
**Sone:** É um ponto que talvez a gente possa levar como como ganho também para para criar isso é a questão de gestão de acesso, né? O cara tá acessando o sol que tá aterrizado para ele. É porque esse negócio até é uma do você falou que todo mundo acessa tudo a todo momento, né? Se eu quiser vender aqui e botar para mim, eu ganho comissão do falado do mesa. Pois é, isso é muito ruim. É muito ruim. Sério mesmo. É muito complicado. O beleza, cara. Tem acho que cinco, seis consist muito simples de diferentar o número aí, ferrou, né? Pede pede o controle. O que mais acontece é consultor novo, tipo, pegar de alguém que entrou, sabe? De não ver ali que você mexe alguma coisa. Qual coisa que você mexe, ele já atribui aquele 20%, ele recebe recebe a comissão. Ah, o pessoal cuida bem, mas o pessoal cuida bem ali, mas tem todo um trabalho que eles têm que estar fazendo para garantir isso, né? Então acho que só essa questão da sanção de acesso ali de informação, porque também tem isso, né? Ã, acho qual de livre que a gente recebe aqui hoje no começo 60.000 por aí.  
   
 

### 00:25:18

   
**Sone:** É, acho que são, não, acho que é menos. Acho que é menos, acho que é menos. É uns 20.000 1000 leads, mas eu acho que a gente vai trabalhar mesmo, acho que uns 20% disso. Un 20%. E quantos por cento a gente realmente paga? Aí é bem menor. A gente tá com 06 07% de eficiência. Uhum. Sobra os 20 ou sobra os 60.000? Fica em torno de 1000 lit pagos. Não, não, não é menos. É menos. A gente paga uns 50, 60 contrá mesmo. É menos. na média assim pegar a média do ano. Teve meses 80, depois caiu, mas tá nessa média. É um volume aí relativamente baixo ainda perto de outros, mas até eu queria comentar dificuldade de de mexer sem, mas a própria fila de de formalização, ela é aqui também. Acho que agora o pessoal tá tá fazendo refletir no outro pipe, mas tipo o car entra em formalização aqui, formalização preenche e sei lá consultor pode botar em formalização, aprovar aprovar.  
   
 

### 00:26:23

   
**Sone:** É, então então esse esse que foi o ponto, tá? Porque quando a gente tá falando de carterização, a gente tá falando de todas as áreas, tá? Inclusive formalização. Então a gente precisa pensar que não é só comercial, tá? Que carteriza, tá? Em todas as áreas aí, tá? Eh, claro, talvez dá para pensar em, vamos levar fluxo específico primeiro, talvez informalização, talvez depois de carterização, né? Mas tem que estruturar aí, tá? E outra coisa aqui é todo o fluxo de comunicação aí dentro, tá? tá amarrado as estruturas de camb, pelo que eu entendi, né? Sim. Então, ter que desenhar com cuidado, né? O que que a gente vai levar para fora, né? Talvez eu não tenha os estatus que precisa ou eu vou acabar tendo que ter uma dependência muito alta com bicep ainda para testar comunicação, mesmo migrando transnacional. Não, hoje a gente tem hoje a gente tem por causa da da poque com a Gênesis lá, a gente tem bem desenhado o que é estritamente régua de comunicação e quando que tem que acontecer do que é coisas de validação que acontecem aqui de automação. Então a gente tem bem certinho ali o que que é o fluxo de comunicação que a gente espera mesmo.  
   
 

### 00:27:34

   
**Sone:** Essa parte tá tá bem desacopulada já. Tem quanto que a gente pag quando começa a trabalhar? R$ 500. Hã R$ 500? Não temos data ainda. A ideia é apresentar que arquitetura só para melhorar o sistema quando tipo na época saiu da seus foram vai ficar mais daqui a três semanas é evolução a gente não consegue a evolução de de o Zim realmente plataformas acreditas é segmentado, então eu não consigo reaproveitar a formalização. Cara tem que ter internalização de ferramenta paraa evolução da nossa arquitetura. No caso aqui a gente vai aumentar o custo, diferentemente do que a gente fez para seus forces, que diminuiu o custo e tem um tem porque é só que é muito parado 500. Acho que sim, mas aí a ferramenta não suporta, né? Problema de de rate limite lá, de concorrência. Tem um ponto bem específico que os caras suportam, acho que é cinco requests por segundo quando eu tô falando de API, né, para eu conseguir. Então não é um mesmo. A gente acabou criando um mid para enfader, mas mesmo assim, tipo, tem um volume ali de levas que eu consigo trabalhar para conseguir atender todo mundo certo, senão começa a estourar isso, começa. Por que que a Bita que ser ela mesma lá não evoluiu?  
   
 

### 00:28:53

   
**Sone:** p\*\*\*\*, velho, aumenta o t consegue pagar mais para ver para aumentar aqui. É isso que eu então esse de cinco. A até voltando, tipo, o plano que a gente tá hoje acho que é três por por segundo, uma coisa assim, e o próximo plano é 5 por segundo. E é isso, tipo, não tem mais. Ele não tem mais, não tem. Acho que só se ligar realmente pros caras e ver alguma coisa, mas o plano que eles tm ali de prateleira para contratar é um a mais. Pronto. OK. Tá no OK. No Isso tem que tá bem claro que no monográfico, tá? Uhum. Assim, cara, essa é a limitação, assim, o fornecionador não permite mais a gente, esse é o limite que tá. Que a gente não consegue escalar aqui dentro, porque o ponto é migrar só por migrar, né? Eh, o Sérgio pode chegar e questionar, beleza, é um produtor adjacente, eu não vou investir muita coisa nesse ponto ainda, mas eu não consigo ir um pouco mais eh se o problema eh é calará, porque beleza, bota mais dinheiro na bif lá e resolve. É assim, mas só que botar minha lá não tá me resolvendo, eu já tô chegando no limite, tá?  
   
 

### 00:29:55

   
**Sone:** Então esses pontos tem que tá muito bem claro, né? Na hora que porque a gente já tá tá precisando reescrever, tá? Uhum. Beleza, fechou? Achei fechou, né? Beleza? A partir do momento que vocês tiverem definições aí vão chamando a gente pra gente colocar o plano aqui. Tanto comunication quanto show? O eh quando tiver o monográfico puderem me botar aí eu vou entro junto. Bom, você fica aí rapidinho. Valeu, galera. Valeu, gente. Obrigado. Chegou um time incrível. Era o que você esperava? Eu só esperava conseguir fazer outras coisas. É, é isso aí. Me pega um pouco e Ah, beleza. Tem que fazer. Não, não é por isso. Eu não preciso levar todos os dados. Eu posso levar dados bem específicos ali. Tomar pensado, tendo que eu que siga ali o ideal, mas a gente pode levar pro cara. Eu vou levar isso. Mas é cara é grande, é reconstruir uma esteira, né? Se tiver que levar as coisas dessa forma. Quais são os nossos próximos passos, nossa visão que a gente tem que fazer agora?  
   
 

### 00:31:45

   
**Sone:** Porque assim, eh, a gente até conversou, né, com a com a Eri, da gente começar a detalhar coisas eh cenários específicos, né, de comunicação, regras, mas eu não sei se esse realmente é o próximo passo. Tudo bem que assim, a ideia, eu tô falando isso também, mas assim, a ideia é que assim, o Raul não vai ter muito o que fazer para me ajudar, na minha visão, ainda nas outras eu uso. Eu acho que ele vai conseguir ajudar bem mais em sítio, sim. Então acho que vale, tipo, ele consegue nos ajudar a ficar mais do que eu realmente conseguir ficar full, que eu não vou conseguir para esse primeiro momento. Se não bo sabe que eu acho que a gente poderia pensar e aí voltando aqui muito pro que a gente fala do transacional, é entender o que que a gente precisaria pro analista do sítio assim, né? Em vez de tá aqui na no Bitrix fazendo coisa, preenchendo esse monte de campo, esse isso daqui, o que que a gente precisaria criar de tela no portão de operações para conseguir trabalhar? Acho para entender esse fluxo, o que que eles fazem aqui, o que que eles preenchem, em que momento eles preenchem essas coisas, se tem tipo observações aqui, comentários, tipo, tipo, o que que o cara faz no dia a dia aqui no Bit, sabe?  
   
 

### 00:32:56

   
**Sone:** Tá, eu acho que esse ponto ser importante porque daí a gente pode saber qual é o tamanho do desafio de criança transacional, porque pode ser que não seja tão tão difícil assim. E aí você quer você quer esse mapeamento de ponto a ponto ou de um bagulho específico de do leite até, sei lá, acho que até formalização, talvez. É que eu acho que não deve de ser muitas coisas, tá? Mas acho que também a gente tem que fazer isso, porque o que que o comercial trabalha no leíd depois o que que o formalização trabalha no leíd. Acho que a gente tem que ter esses dois esses dois pontos. E o IA como é que fica? Que aqui a gente não tá falando de A, né? Aqui a gente não de Vamos lá. Primeiro ponto que Daniel acabou de dizer, cai não tem na plataforma correta ainda. Não, isso aqui não existe, não. Tem que desenvolver. Então, acho que é um outro é um outro ponto assim bem bem complexo aí da gente conseguir fazer, cara. O ideal hoje, sendo bem sincero, seria que aquele negócio da BR24 lá pro de respirar e fazer a coisa certa. Não, mas eh não, mas assim eh a gente não vai fazer isso agora, tipo, a gente vai manter a arquitetura ideal é essa. O ponto é que eles não estão não não vão fazer agora.  
   
 

### 00:34:28

   
**Sone:** Só isso. Sim. Mas aí eu tem que ajudar a entender, tipo, termos dessa dependência e qualquer complexidade disso. O que que eu tava pensando em fazer agora, que a gente já tem o norte, é pegar alguém do brain para nos explicar. Tipo, cara, o que que é o fluxo? O que que eu tenho que fazer para subir um um bote aqui? Que que eu preciso? Talvez paraa gente conseguir entender o que que a gente vai ter que subir lá. Porque pelo que eu entendi, esse communication brain ainda não está 100%. Mas a gente não tem que dar um passo atrás e olhar primeiro paraa íris? Você tem todo o contexto da Iris? Ã, não, mas eu digo isso junto com communication, tá? pegar communication e brincar. Olha, a gente quer fazer isso daqui que é communication é communication. Que que eu preciso para essa para isso aqui funcionar? E o braze tá mais tranquilo por aqui. Eu tô falando com o Max Barroso e pelo que o pessoal falou é bem tranquilo. A diferença é que a gente migra essas duas coisas juntos, tá? A gente vira esses esses esses dois caras juntos aqui, mas o Braz é o que tá mais tranquilo, porque basicamente a gente orquestra as campanhas lá de comunicação com o cliente com base nos dados que estão na no CDP lá no da plataforma lá.  
   
 

### 00:35:51

   
**Sone:** E hoje a gente tem tudo, são os atos que for, a gente só não tem a classificação do lead. E aí o que eu vi ali, o Marcos até passou eh por eventos, então a gente teria que só organizar a seleção do evento. assim, eu não sei exatamente assim no no no papel aqui o que a gente teria que fazer, mas parece ser a parte mais simples do que a gente precisa, pelo que ele já me passou aqui. Então, só para ver se tá claro para mim, próximos passos a gente tem que olhar, fazer uma um lado a lado com formalização, com com time comercial, entender o que diz preenche no Bitrix. Uhum. Eh, para entender o mínimo que a gente precisa para se integrar com transacional e criar as telas pro office. Fazer de tela. E em paralelo a gente precisa levantar o que a gente faz via AI, tipo higienes de comunicação para trazer aqui isso pro pro pra conversa para BR. Isso. Sim. Mas o que a gente faz na EAI hoje, qual que vai ser o o a base assim? Você vai falar o que a gente faz na na Gênesis ou o que a gente vai fazer na BR24? Acho que é o o que a gente tem de fluxo, eu acho que de fluxo ideal aqui. Deixa eu ver se eu ver aqui aqui de novo.  
   
 

### 00:37:35

   
**Sone:** Eu tenho um problema que eu tenho duas coisas, tá? Isso aqui foi foi para gêneros. Mas só explicando aqui, quando eu tô na esquerda, é basicamente o fluxo que eu teria com o bot, o que eu teria com a agente habitual na direita é engajamento, é comunicação, que é quando o cliente não me respondeu o que que eu tenho que fazer. Então o que que eu imagino? Esse iniciozinho aqui é graz essa parte aqui o cliente respondeu e e isso aqui é o que o é o que o que o bot teria pensando no fluxo hoje, né? No fluxo hoje seria isso aqui. Putz, a gente vai ter ã documentos. Documentos seria, aliás, a gente vai ter depois esse esse fluxo aqui seria um fluxo inicial de qualificação do leit. Depois a gente vai ter a seleção de proposta, ter um fluxo de conversa com bode de seleção de proposta e assim a gente subindo que eu não sei se a gente precisa desenhar todos esses fluxos já para você pelo menos entender, tipo assim, ah, eu vou ter um agente, né, dação do bote, eu vou ter um bote que faz isso, aí eu vou ter um bote que faz isso, vou ter um bote que faz isso para saber quais as etapas o bote vai estar trabalhando. Acho que isso é importante, mas acho que entrar no detalhe disso talvez agora a gente não não precisa.  
   
 

### 00:38:47

   
**Sone:** Mas basicamente é um bote que qualifica o cliente, um bote que faz a negociação com o cliente e aí um bote que coleta. E aí eu digo assim, agente, né? Eh, pelo que o pessoal tem feito, o pessoal tem criado agentes bem específicos, né? Então, um agente para planificar, um agente para fazer negociação e um agente para coletar as informações, que aí seria coletar documentos, essas coisas. Mas acho que seram essas três etapas que eu ten Mas deixa eu ver se eu porque assim uma coisa é a gente que é só aquela caixinha e essas regras aqui ficam aonde? No braz. Ã, o que eu imagino, tá? Da direita é braze, da esquerda porque eu tenho o contexto da conversa e o cliente ainda, é, eu tenho o contexto da conversa, então ele foi lá perto, ele foi pro flex. Eu imagino que essas regras são feitas flex. no Flex. É porque no Flex eu também tenho lá o T Studio onde eu consigo desenhar um fluxo de conversa mesmo. Então, por exemplo, ã, eu enviei uma mensagem pro cliente e o cliente ainda não e eu vou ter que eu vou ter gravado na, por exemplo, né? E no flexí lá no flex a mensagem foi enviada. Se o cliente não responder tanto tempo que eu lembre do T Stúio, pelo menos eu tenho lá um passe, se não responder faço tal coisa.  
   
 

### 00:40:02

   
**Sone:** Então é uma de decisão lá. seria mais ou menos isso. E aí como eu responde volta para mim, mas isso daqui em tese ele é mais padrão do que a gente imagina assim das ferramentas, né? Dá um pouco mais para lá. Aí um exemplo, não tem isso, tá? Um exemplo, não tem isso, a gente tem que fazer essa do nosso líder. Então o Vidor recebe ali que a gente enviou uma mensagem aí não recebeu nada significa que a gente não respondeu. Aí o Vidor decide de aproximação, mas por padrão isso aqui é pro pra gente ter na na Twil, tá? Aí twi, né? ecossistema Twitter com todas as ferramentas que eles oferecem pra gente. Bom, a minha visão sobre esse negócio da gente ir atrás do de como funciona, qual que é o menino transacional, é o que eu falei para ti, mano. A gente vai ter que olhar o todo. Se tentar olhar o todo assim, nesse descob geral. Uhum. Se der, aí a gente tenta quebrar com o mínimo. Uhum. Mas tipo, não, para mim tem se considerar levar todo transacional. Não, não. Beleza. Não, eu acho que assim, eu acho que o discover ele tem que ser do to implementação quebrada.  
   
 

### 00:41:19

   
**Sone:** Acho que tem que ser esse, tem que ser isso. A gente já tem um material, eu acho que assim, o que você tá mostrando já dá para puxar uma conversa com esse time do BR. Bom, sim. Hum. Já tem um um mínimo assim do fluxo que a gente precisa. Não, isso aqui sim, até para entender com eles, cara, o que que é responsabilidade exatamente do brain? Isso daqui vocês vão fazer isso aqui, vocês não vão. Acho que dá. Se não ficou muito claro é o que ele comentou sobre complexidade na tu, tipo, é um pouco complexo, tá? Não entendi. É bom, tem que tem que ver. Mas eu acho que era a questão da da das filas ao contrário ali, né? Aliás, de botar o bote lá também. Esse é um ponto que assim, cara, estão olhando pra gente como pronto. Mas se não mergula para lá, talvez o que a gente possa fazer ter uma conversa com seja para entender o que eles fizeram, porque eles já estão na plataforma de comunicação nova. Então é tipo, tá, cara, o que que vocês fizeram, o que que funcionou, o que que não funcionou, vez tem esse fluxo aqui. Pode ser. Quem é o a pessoa que você sabe o nome?  
   
 

### 00:42:35

   
**Sone:** Nossa, tem que falar com Abel. Daí eu não sei se talvez o Renan, Renan tá aí inclusive, mas se não foi o Renan é o Marcelinho pensando nos nos steps ali, né? Beleza. Eu tô pensando, a gente tem os próximos casos, mas eu tô pensando como a gente vai traduzir isso pro pros nossos chefes e pro Sérgio, que mano não é fácil traduzir isso, é bizarro. Não, não é. E cara, a gente vai entrar de novo, a gente tá de novo no ponto assim, cara. Se minha coisa é só fistante agora realmente falando se ganhar para fazer muito bem e tenho o card do coisa, tem aqui a parte deook que eu crio um bote e eu faço essa conversa aqui não tem nada de plataforma aqui, só isso aqui provavelmente depois Pois eu não consiga reaproveitar 100%. Quem vai defender isso aqui? É esse o problema, tá ligado? Porque aí a gente vai chegar num ponto que vaiificar para o L que eu vou fazer isso aqui e não vou fazer o resto. Alguém tem que comprar essa ideia, não sei. Nossa. Aproveitando, eh, eu acho que vale antes ou eh, eu não sei se já teve a conversa com a Bel, mas é marcar uma meinha para você apresentar tudo isso aí, velho.  
   
 

### 00:44:16

   
**Sone:** Uhum. Não tem que ser, aliás, até fo, né? Essa daqui é uma é a parte complexidade média, a complexidade baixa essa e essa daqui que era isso aqui que eu tava falando, ó. Esse aqui é o pulso como funciona. Uhum. E talvez a alternativa mais rápida, mais fácil seria essa de baixo, tá? que é o o Bitrix, ele tem uma funcionalidade lá dele, uma API que você desenvolve um bote. Então, seria simplesmente eu deixo todo o fluxo aqui como tá e aí na hora de eu transferir ã por contact center aqui que eu mando para um analista, eu mando para um bote que a gente desenvolveu. E aí esse bote eu pegaria ali as conversas com o Mor e viria pro Brain. Tipo, mas assim, cara, gosto da ideia. Tô chutando que o brain vai ser fácil e eu tenho que validar. Os caras deixam criar tal documentação. Dá para fazer. O que eu sei, o que eu não sei é complexidade. Não consegui olhar toda a documentação, mas é uma funcionalidade padrão do B C, ó. Usa essas APIs, você vai criar um bote, você vai responder as mensagens, você define a resposta e aí depois você pode carterizar, tipo, outra na lista.  
   
 

### 00:45:28

   
**Sone:** Esse daqui seria o mais simples de todos, né? Seria tipo realmente para botar IA e a gente dá uma respirada para ó, vou botar aqui, vou botar o brain, nós vão botar o fluxo. Beleza, agora a gente vai fazer a parada da forma que tem que fazer. É, eu gosto desse daí. O brain é via prompt a configuração? Não, cara, eu não tenho aqui, mas ele é todo visual, na verdade, cara. Ele usa flow, não tem acesso, mas funciona é assim, ó. Ele usa o back flow por baixo. Odeio quando acontece isso. Nossa. Mas é basicamente, cara, eu crio um fluxo assim, aí eu crio os agentes, aí eu digo aqui, por exemplo, aqui eu vou plugar com uma API específica aqui, ó, openi, ó. Eu vou plugar com a PD Penhar e vou dizer: "Você é uma pessoa que tá um agente que tá fazendo, vou dar todo prompt aqui e vou dizer: se precisar buscar tal coisa, acessa PI. Se precisar de tal coisa, acessa CPI. Se o cliente falar tal coisa, você acessa API. E ele me dá uma API, né? Eu consigo fazer o teste aqui mesmo. Eu clico nesse playground, ele sobe um chat onde eu começo a testar e aí ele tem as APIs onde eu consigo acessar esse fluxo.  
   
 

### 00:46:59

   
**Sone:** E aí para cada cliente aqui entrar, ele cria uma sessão sempre desse fluxo, né? E aí só flow por si só. A diferença que é com o brain que tá integrado aí que tá enviando as mensagens ele tem toda uma parte dessas fic armazenadas a gente consegue validar. A gente tem já o talbote que a gente cria aqui, né? O processo tbot colocou tantos clientes. Tá aqui as respostas. Esse flow é configurado na plataforma deles ou uma coisa nossa? Uma coisa nossa é um seente tem uma versão nossa hospedada aqui e aí a gente cria esses botes por ali. Então o brain make me esse conjunto de coisas, né? é o leg flow, é a parte de comunicação, integração com de comunicação com a tem lá da Amazon também, tipo o porn é meio que esse conjunto de ferramentas, né? Mas o cor é isso aqui, né? Falou, a gente desenha assim, dá uns prompts ali e testa aqui e acessou. Aí, outra coisa assim, eh, o Aurel tem uma questão muito mais técnica, né, de limitações do que a gente tem que migrar, mas cara, visão negócio, você tá claro que é tipo, nós não temos eficiência eh na na conversão dos clientes que estão prontos, por isso que a gente quer usar IA.  
   
 

### 00:48:15

   
**Sone:** E o outro tem a simulação e captura de proposta. paraa captura de proposta, o que realmente eu eu ainda não consegui fazer esse link, por isso que eu tô perguntando para você, pra gente ter a captura de proposta, o que a gente realmente necessariamente precisa dessa arquitetura que a gente desenhou? Não tá descrito aí, eu não consigo fazer esse link. Eu acho que é importante a gente ter isso, claro, porque faz parte. Vamos lá. Eh, bom ponto. Qual é a questão? O ideal seria a captura de proposta sair lugar na plataforma para eu botar os dados onde eles têm que tá os documentos do cliente tá ligado? Perfeito. Eu posso fazer não celular, eu posso simplesmente fazer a captura de proposta criando as regras, criando os APIs e continuar enviando esses documentos políticos. É, eu acho que é esse o ponto que, cara, não é o ideal, mas resolve rápido. Não, mas o capital de proposta a gente tá basicamente assim, eh, é só, não, isso, isso é é exato. Ã, mas aí, mas aí é que a gente não chegou a desenhar isso, né? Especial. Isso aí eu acho que a gente agora acho que a gente conseguiria desenhar ali certinho o que que precisa, mas é cara, é basicamente isso.  
   
 

### 00:49:29

   
**Sone:** Eu vou pegar aqueles dados todos lá, jogar pra LAN e atualizar o Vitrix também. Por trás vai rodando o motor. É, acho que nem tem motor, né? Pr se tudo por fora, tá? Mas não, mas a gente precisa tá motor dos bancos, você diz. Sim, sim. É tipo Sim, vai rodar o motor de crédito dos bancos, sabe? Fez 100%. Mas isso não é plataforma. Então o motor do crédito é a nossa C4PI que manda rodar. Daí ela obtém resposta e atualiza load. É basicamente isso. É a plataforma ali. É basicamente isso. Eu não preciso tá e a eh, desculpa de interromper, mas a gente tá falando também que a gente no desenho da Jaltura de proposta no WhatsApp e também quando o cliente responder ali, a gente conseguir ter engaadeo, a gente continuar a jornada no WhatsApp de simulação e captura de proposta também. para fazer isso nessa na plataforma WhatsApp, que que muda de dessa dessa arquitetura que você tá desenhando? Aí eu tenho que ter aí depende. Esse é um ponto importante que se eu tô falando da arquitetura ideal, aí eu tenho que tá na plataforma porque daí eu tenho que usar todas as as conexões da plataforma.  
   
 

### 00:50:41

   
**Sone:** Senão por esse bote aqui, aí a ter um ponto importante, eu não sei qual seria a complexidade de eu resolver a captura de proposta nesse fluxo aqui. Talvez seja mais difícil do que no fluxo ideal. Esse é um ponto importante, porque naturalmente a gente queria usar para tudo, né? Até para para simular, para captar de proposta. Então aí no final tá tudo conectado com isso aqui que você já desenhou, né? É, só que aí, tipo, é a é realmente um um um um um mais tem que tá plugado na plataforma para as coisas acontecerem até até vou dar uma estressada melhor aqui com com cap. É porque a gente acabou focando muito, parece que tirar do Bitrix, mas entendo que o foco é sair do Bitrix, mas eu acho que a gente tem que lembrar quais são os dois problemas principais que a gente levou. E aí com base nisso porque a gente precisa ligar para essas plataformas, entendeu? Uhum. Eu acho que a gente acabou ficando muito no Bitrix e não acho que não deveria ser necessariamente isso. Tem tem essas coisas também para conseguir fazer a a captura de a captura de proposta. Eu acho que a gente teria que estar na na plataforma mesmo, porque cara, qual é o ideal da captura? Eu consigo capturar que eu rode que eu faça, eu tenho que estar na lugar da plataforma ideal de proposta.  
   
 

### 00:52:04

   
**Sone:** Então, por isso o ponto que, beleza, acho que esse é um ponto interessante, né, cara? Isso aqui resolve uma coisa muito momentânea. Eu te entrego rápido uma coisa porque a gente tem hoje, o próximo passo eu já tenho problema. E tipo, eu não sei se vale a pena a gente ficar sempre fazendo isso, tipo, sempre aquela parada de jogando acho que não, mas acho que o B, graças a Deus, o BF24 tá aí já. Então assim, temos tempo. Eu nem, eu sinceramente eu gosto de mas eu nem apresentaria. tem que ir pr para ideal e realmente falando disso, falando das limitações que a gente tem com que limitação mesmo de requisito e do que a gente quer fazer de poder ter a simulação, poder ter a capta de proposta, poder ter o CR, poder ter políticas rodando ali. Eu tenho que tá por você fazer isso, tá? Eu só eh tipo, mano, o o que você fez tá muito bom, mas eu tô preocupado em como a gente consegue traduzir a jornada ideal que a gente desenhou. com essa arquitetura. É, eu acho que agora a gente, cara, eu acho que agora a gente poderia voltar para cá e lincando com com as ferramentas desenhora tipo tem uma noção de car eu vou fazer tal coisa. Bom, isso daqui eu vou eu vou ativar o contact center.  
   
 

### 00:53:16

   
**Sone:** Ah, beleza. Contact center é essa, essa essa e essa ferramenta. Uhum. Eu acho que daí fica um pouco mais claro. Tá bom. a gente volta para esse desenho, então. Uhum. E aí, cara, é um ponto importante assim, eu não sei. Bom, acho que acho que é isso, vamos voltar pro desenho, mas eu acho que vai ter muita coisa assim que vai chegar na cara. É lá o como não sabemos ainda. A gente vai ter que ver com o time. Tipo assim, nos orientaram a fazer isso, mas qual é o problema de plataforma? não é especialista, a gente não detém o domínio de nada disso daqui, tipo, é os caras falando. É, é só uma, esse é um ponto, tipo que a gente precisa tá conversando bastante, porque eu ainda não tá claro para mim até que ponto deveremos ir no detalhe, entendeu? Pois é, não tá claro, tipo, a gente acabou de falar assim, ah, não, vamos olhar, vamos falar com time comercial para entender o que eles preenchem no no BX. Conversando agora com você, eu acho que não faz sentido fazer isso agora, tipo, vou olhar, a gente já sabe que tem que migrar tudo. Por que eu vou ficar fazendo essa perder entre aspas, perdi meu tempo fazendo reuniões de horas com um cara para entender diferente. Faz quando faço quando for realmente fazer, né? Porque vai ter vai ter que tirar, vamosar que faz tudo. O que que qual que é o clássico mais importante? Agora vamos entender a a brain. Uhum. Que é o principal aqui do que a gente conversou. E aí, com base nisso, aí sim a gente consegue voltar para esse desenho para entender a dimensão. Aí com base nesse desenho, a gente já sabe, vai entender que se falta algum tipo de escopa ou não. Sim. Sim. E aí a gente precisa construir uma narrativa que eu acho que a gente já tá pelo menos preparado pro macro. Sim. É difícil. E tentar envolver a Bel quanto antes disso aí para ela nos ajudar, velho. Uhum.  
   
 

### A transcrição foi encerrada após 00:55:14

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
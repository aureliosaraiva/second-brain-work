# ð Anotações  

 17 de jul. de 2025

## Renato / Aurelio

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br)

Anexos [Renato / Aurelio](https://www.google.com/calendar/event?eid=N2kxdmtibWRvZWtudjFmb3MxNG50ZjViNWIgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.7huccs9smm1o) [Gravação](https://drive.google.com/file/d/1E-oZPZ2Xr5utSOuKpBXV-z5fAFCHy7Ph/view?usp=drive_web) 

  

### Resumo

Aurelio Saraiva explicou a proposta de reestruturação de dívidas e empréstimos, que visa criar um componente independente para solicitações de reestruturação de empréstimos e renegociação de dívidas, conectando-se a um motor de elegibilidade e utilizando o "BSP Contract" para emissão de contratos. Renato Zannon levantou preocupações sobre a complexidade do novo componente e o processo de decisão de risco, enquanto Aurelio Saraiva justificou que a proposta visa evitar que o componente se torne um monolito e descentralizar os serviços. Os principais pontos discutidos foram a reestruturação de dívidas e empréstimos, a integração com o motor de elegibilidade e esteiras de processo, o uso do BSP Contract, melhorias no fluxo de top-up, a eliminação do "Long Restructuring", a descentralização de componentes e preocupações com a revisão de código.

### Detalhes

  - **Reestruturação de Dívidas e Empréstimos** Aurelio Saraiva explicou a proposta de criar um componente para renegociação de dívidas e empréstimos, que não seria parte do "Platform Collection" nem estaria totalmente atrelado ao Finops. Ele mencionou que o objetivo é que esse componente receba qualquer tipo de solicitação de reestruturação de empréstimo, como troca de dívida ou alteração de vencimento ([00:01:08](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.tfwsi0nz7dhw)). Renato Zannon perguntou sobre a mecânica exata da comunicação e como as BUs reagiriam a essa criação, com Aurelio Saraiva confirmando que a BU reagiria à criação da "L application" ([00:06:41](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.qxyj4gqclr6p)).
  - **Integração com o Motor de Elegibilidade e Processos de Esteira** Aurelio Saraiva indicou que o novo componente de renegociação se conectará a um motor de elegibilidade para decisões de política, seja ele interno (NAC) ou de um fornecedor externo. Ele também detalhou que o fluxo se bifurcaria em dois cenários: um para a mesma CCB, seguindo o processo existente, e outro para nova CCB ou aditivo, que iniciaria uma nova "L application" carregando informações do contrato anterior ([00:02:14](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.b1dmw3c8rfz8)). Renato Zannon levantou a questão se a decisão de risco seria tomada na "L application" ou na esteira do produto, e Aurelio Saraiva esclareceu que a decisão de risco seria delegada à esteira do produto, que é especializada e responsável por essa contabilidade ([00:11:08](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.wcbnwu404sdc)).
  - **Uso do BSP Contract e Centralização de Informações** Aurelio Saraiva ressaltou que as esteiras precisarão usar o "PSP contract" para emissão de contratos, que já carregaria informações do IK, realizando automaticamente a baixa do contrato anterior e o onboarding do novo ([00:08:49](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.e9ne9fcm6fjs)). Ele enfatizou que essa abordagem evita que as BUs se comuniquem diretamente com o Finops para reestruturação, delegando essa responsabilidade ao BSP ([00:09:58](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.9978b47ewao5)) ([00:25:57](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.xnusr5ikqow)). Isso também aborda problemas de inconsistência de dados que ocorriam quando o processo de onboarding não era automático ([00:26:57](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.x3uqpc1m6vi6)).
  - **Melhorias no Fluxo de Top-up e Redução de Etapas** Aurelio Saraiva explicou que a intenção é criar um caminho alternativo para solicitações de top-up via mobile, sem a necessidade de retornar ao início do fluxo "leit", que é um problema atual devido à esteira linear ([00:03:37](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.nybvpnwj3r8u)). Ele esclareceu que, embora um top-up hoje gere uma nova "L application" sem associação direta com o contrato antigo, a nova proposta carregará detalhes do contrato anterior para iniciar a nova "L application" ([00:04:35](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.b3pzmc3ay88j)).
  - **Eliminação do "Long Restructuring" e Nova Nomenclatura** Aurelio Saraiva propôs que o serviço "long restructuring" seja descontinuado, e que as funcionalidades sejam centralizadas em "OL" (Operational Lending), para unificar os serviços e acabar com a confusão conceitual existente ([00:15:01](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.5bp5yg7rr9ri)). Ele sugeriu usar a nomenclatura "pós-originação" para abranger tudo o que acontece após a assinatura do contrato, para evitar confusão com termos como "collection" e "Finops" ([00:13:45](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.n1h4qgw425ru)). Renato Zannon expressou preocupação com a inversão do processo da BU e a complexidade do novo componente de reestruturação, temendo que ele se torne um monolito, mas Aurelio Saraiva justificou que a proposta é evitar que o "long" acumule responsabilidades excessivas ([00:07:49](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.7or6r31mjlnp)) ([00:19:47](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.e15whze77mc2)).
  - **Descentralização e Consistência dos Componentes** Aurelio Saraiva argumentou que manter o "Platform Collection" conectado aos canais gera inconsistências, pois diferentes partes do serviço podem ter manutenções distintas ou serem gerenciadas por equipes diferentes ([00:16:15](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.3k19rbprhh44)). Ele defendeu a criação de BFFs (Backend for Frontend) por canais para orquestrar as necessidades de reestruturação de empréstimos, independentemente do contexto de adimplência ou inadimplência, permitindo que a mesma plataforma gerencie tanto top-ups quanto renegociações de dívida. Renato Zannon concordou que os BFFs fariam sentido, dada a fragmentação atual dos componentes de Finops e collections, o que dificulta o trabalho das equipes de comunicação ([00:17:27](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.rwcw8b3d08fs)).
  - **Preocupações com Revisão de Código e Qualidade** Aurelio Saraiva desabafou sobre a frustração com aprovações de Pull Requests (PRs) por "head managers" que, segundo ele, aprovam o código rapidamente sem uma revisão adequada, resultando em testes falhando e código com problemas. Ele questionou a cobrança por qualidade quando as próprias aprovações não seguem um rigoroso processo de revisão ([00:30:47](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.yzj1gur1q87o)). Renato Zannon concordou, mencionando que muitas vezes não se sente em condições de aprovar PRs por não conhecer o contexto ([00:30:47](https://docs.google.com/document/d/1zIAH9dMMR2up9A9DqJgzz4gFMtHpCYZUsf9dgDyR_Jc/edit?ouid=108913238464406425154#heading=h.yzj1gur1q87o)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=N0EWxceuzGXS5f_WANHYDxISOAIIigIgABgDCA)

# ð Transcrição  

 17 de jul. de 2025

## Renato / Aurelio - Transcrição

### 00:00:00

   
**Renato Zannon:** Ой.  
**Aurelio Saraiva:** Acho vou abrir aqui. Cara, eu tive umas conversas com o pai depois ali, né? Apesar que é também, cara, um pou um pouco difícil assim porque, cara, o pais não consegue desenhar, tá desenhando ali, tá? Então, eh, tive que ir desenhando junto com ele assim, tá? Mas ah, ó, o que a gente ficou, deixa eu mostrar esse aqui melhor. Eh, que que a gente separou aqui, tá? Deixa eu pegar isso aqui que é mais simples. Agora eh, cara, a primeira primeira coisa que a gente fez aqui, a gente foi a gente tirou tudo de dentro do plataforma Collection, tá? Que é o que tinha lá, né? saindo com aquela ideia de Platform Collection seria  
**Apresentação de Aurelio Saraiva:** Tur  
**Aurelio Saraiva:** faria várias coisas, tá? Eh,  
**Renato Zannon:** Так.  
**Aurelio Saraiva:** e ele era responsável por qualquer tipo de cobrança, tá? Eu validei isso com a Anal com outra outras pessoas. Cara, Collection só  
**Apresentação de Aurelio Saraiva:** Er  
**Aurelio Saraiva:** cuida de inadiplente, cara.  
   
 

### 00:01:08

   
**Aurelio Saraiva:** Não tem essa de adiplente lá dentro lá do Colé. Isso é responsabilidade de Finops, né? Que quem atende é o time de CX, não é nem o time ali, tá? E na na visão do stakehold isso não vai mudar, tá? Eh, só que ao mesmo tempo dá uma bagunça em si aqui, tá? De entendimento, porque o time técnico tá eh acha que eh faz todo, mas o time de negócio é é só energ, né? Eh, então, basicamente, a ideia aqui ficou a gente de criar algum componente que ele não ficasse nem dentro de collection. e nem 100% amarrado a Finops, tá? Por quê? Porque a gente não tem clareza de de da da de onde tá de responsabilidade, tá? Então, esse componente renegociação de dívidas aqui, né, ou renegociação de empréstimo, tá? Como tá lá no outro desenho, eh, a ideia é que ele recebesse qualquer tipo de solicitação de de estruturação de algum empréstimo, tá? Seja uma troca de dívida, seja um top que veio através de algum canal, né?  
   
 

### 00:02:14

   
**Aurelio Saraiva:** seja alteração de vencimento, quebra de parcela, pula parcela, qualquer coisa do gênero, tá? Eh, esse componente aqui, eh, a gente vai conectar ele com de engine, tá? Então, a a decisão ali assim de elegibilidade dele vai ficar lá com como política, eh, seja ela nacrivo ou outro fornecedor que eles forem utilizar, né? Mas a gente vai delegar essa responsabilidade para lá. Eh, e a única coisa que eh além de orquestação aqui, né, a gente vai befurcar esse fluxo aqui para dois cenários, né? Um, eh, se dado as alterações e a elegibilidade ali, assim, a gente entender que é a mesma CCB, cara, isso segue igual como existe hoje já que o componente já faz isso, tá? Ele vai lá, consegue editar, faz a comunicação com fundo e reflete as alterações, né? caso eh tenha uma CCB, algum aditivo, porque tem desembolso ou novo empréstimo, tá? Ah, a ideia é que esse processo iniciasse uma uma long, tá? Do tipo com se fosse um IQ, sabe?  
**Renato Zannon:** Так.  
**Aurelio Saraiva:** Uma IK da vida, pode ser algum tipo top, mas assim, el a ideia é que ele carregue as informações que aquele eh solicitação de empréstimo, né?  
   
 

### 00:03:37

   
**Aurelio Saraiva:** Porque eu já tenho a peça, eu já tenho a garantia, já tenho todos os datos, não preciso passar para um lead forte, tá? Para iniciar e cair numa numa operação de auto ou de ROM, por exemplo, né? Eh, então, com base nisso aqui, a gente cria a L application, tá? Eh, e carrega informações do contrato anterior, como se fosse um metadados de IQ, tá? De qualquer operação que ocorre hoje lá em eh em alto também, certo? Então, assim, eu vou receber um contrato, né? Então operação, a única diferença é que esse Q é interno, né, e não é não é externo, né?  
**Renato Zannon:** Hoje o top faz um faz um processo parecido,  
**Aurelio Saraiva:** Não, hoje o top sempre vai pro começo do fluxo na no leit,  
**Renato Zannon:** tá?  
**Aurelio Saraiva:** sempre volta pro lit, tá? E aí esse é um dos problemas que que vem se falando  
**Renato Zannon:** Угуm.  
**Aurelio Saraiva:** bastante, né? Porque a gente a nossa esteira é muito linear, a gente sempre manda o cara de volta pro fluxo, pro começo do fluxo, né? Para fazer o top também, né?  
   
 

### 00:04:35

   
**Aurelio Saraiva:** Então, a ideia é a gente tentar eh já criar um outro meio do caminho, tá? para que eu consiga solicitar esse stopup eh via mobile, né, alguma coisa do gênero, e a gente só simplesmente estarte o processo, né, sem o leit da vida, né,  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** claro  
**Renato Zannon:** Mas assim,  
**Aurelio Saraiva:** não se  
**Renato Zannon:** minha pergunta assim, o na prática o topup ele vai eventualmente gerar outra LAN application hoje também?  
**Aurelio Saraiva:** Ah, já sim, sempre que existe pap existe uma nova volum application, tá?  
**Renato Zannon:** Uhum. Mas  
**Aurelio Saraiva:** E  
**Renato Zannon:** ele fica associado à antiga. Já tem esse mecanismo de de metado. Você mencionou?  
**Aurelio Saraiva:** não,  
**Renato Zannon:** Não.  
**Aurelio Saraiva:** não tem, tá? O a única coisa que tem lá dentro da application a marcação que é topup, né? E geralmente quem faz essa marcação tá dentro das estruturas de auto ou de r, tá? Eles têm que identificar qual é que é o qual é o contrato anterior que eu acho que eles fazem isso via CPF da pessoa,  
**Renato Zannon:** M.  
**Aurelio Saraiva:** tá? Então, só que aqui a gente deve ir um pouco mais além, que  
   
 

### 00:05:40

   
**Renato Zannon:** Угу.  
**Aurelio Saraiva:** é eh já iniciar a Long application carregando detalhes do metadados, né, do contrato, como por exemplo, qual que é o número de contrato, saldo devedor, se tá eh inadiplente naquele contrato em si, né? Eh, e isso cair na esteira, tá? Então aí beleza, aí eu tenho as esteiras de cada produto, cada um deles são seria responsável em escutar esses eventos e iniciar o fluxo, né, fazendo o processo. Aí cabe a responsabilidade de cada de cada esteira aqui, né, se eles têm que pedir eh documento adicional, se eles têm que alterar informação, se eles têm que pedir biometria pro cliente, né? é responsabilidade da unidade de negócio, né, orquestrar essa situação, né, de dados complementares ou não, né, ou é simplesmente que com tudo que chegou aqui, passou na análise de crédito, posso mandar direto paraa assinatura de para assinatura do contrato, né? Cabe a a esteira em si, tá? Então a  
**Renato Zannon:** Tem  
**Aurelio Saraiva:** ideia  
**Renato Zannon:** tem muitas  
**Aurelio Saraiva:** dear  
**Renato Zannon:** perguntas aí.  
**Aurelio Saraiva:** esse contexto.  
**Renato Zannon:** Eh,  
**Aurelio Saraiva:** Oi,  
   
 

### 00:06:41

   
**Renato Zannon:** tem muitas perguntas aí. Eh, só para pegar o nível de detalhe que vocês já conversaram. Eh, você mencionou aí que tem uma eh uma coreografia, né, que o application vai ter um evento que é ter um novo top aqui, enfim, uma nova longe produto, sei lá, de auto vai reagir a esse evento e com isso ele que vai decidir que processo da esteira que vai se passar a partir da linha. Vocês já discutiram, tipo, a mecânica exata disso? do tipo, cara, eu vou ter, por exemplo, low application eh, padronizando como que esse segmento da esteira vai ser ou se, enfim, se se na ponta a gente ainda vai continuar com código específico pro produto. Tipo, para mim ficou um pouco vago essa parte aqui ainda,  
**Aurelio Saraiva:** Eh, não, aqui a gente não discutiu muito muito ponta não, tá? A gente não entrou muito  
**Renato Zannon:** tá?  
**Aurelio Saraiva:** nesse nesse  
**Renato Zannon:** Угу.  
**Aurelio Saraiva:** detalhe, tá? Ah, a gente só meio que tava desenhando que eh a comunicação a de FOPS e toda essa e essa parte, a entrada dela é via L application e não via estrutura de cada de cada PU, tá?  
   
 

### 00:07:49

   
**Aurelio Saraiva:** Então a ideia é que essa estrutura aqui ela não conhecesse nada com relação a a como que auto home ou benefício operam, beleza? Eh, eles vão criar uma L application como se fosse qualquer associação de de empréstimo, carregando uma carregando os dados, né? E aqui a gente tem que explorar mais com as BOS ainda como que funcionaria, tá? Mas aqui a gente estaria delegando realmente para BU, tá? Aí cabe ela depois a gente tem que desenhar o que que o que como que ela vai fazer isso ainda, né?  
**Renato Zannon:** Pô, não interessa. É, é porque essa parte aí me parece meio tricky, porque a gente tá invertendo um processo da BU, né, que hoje a BU cria no application.  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** Aqui a gente tá falando que a notification vai nascer antes e a BU vai reagir essa criação,  
**Aurelio Saraiva:** Eh, é isso aí. A B  
**Renato Zannon:** tá?  
**Aurelio Saraiva:** reagiria essa criação, tá?  
**Renato Zannon:** Tá. Na prática, a gente tá batendo lead aqui nesse caso, pelo menos como como ponto de entrada.  
**Aurelio Saraiva:** É, a gente tá matando o aquisisto, tá?  
   
 

### 00:08:49

   
**Aurelio Saraiva:** No conceito de de home, tá? Principalmente  
**Renato Zannon:** Угу.  
**Aurelio Saraiva:** home equity e autoecity, tá? A gente tá matando o conceito de acquisition, tá? lá no começo do curso. Eh, no caso de alto fim e benefício, isso já eh já nem existe, né? Então aqui já é normal. Se eu criar hoje uma LAN application lá eh dedicada lá com consignado, né? Eh, precisa de alguns ajustes ainda, né, no fluxo, mas eh eu já conseguiria iniciar um processo automaticamente quase, tá? Eh, mas tem que conversar um pouco mais com eles aqui, tá? Eu eu não consegui conversar com ninguém de esteira sobre isso aqui ainda, tá? Tá. Eh, um ponto aqui que, beleza, ao final do processo, né, uma coisa que a gente vai precisar ajustar a esteira é as esteiras começarem a utilizar o PSP contract, né? Então, assim, quem usa hoje é benefício, né, só. Eh, mas a ideia é fazer com que os outros produtos também façam a emissão do contrato via BSP também, né?  
   
 

### 00:09:58

   
**Aurelio Saraiva:** Por quê? Porque a emissão do contrato ele já vai carregando também, ele deveria carregar já a informação eh do IK, né? Por quê? Porque o próprio serviço de BSP já faz a baixa do contrato anterior e já faz o onboard automaticamente lá na estatura de de long, né? Ou seja, eh, eu não preciso que Autoecity vá lá em Finopes, né, e faça o processo. Não, agora você precisa reestruturar esse contrato aqui ou agora você precisa dar baixa nesse contrato ou não, tá? Meio que a gente delega isso para pra BSP, né? E a prova BSP a a partir do momento que o contrato já foi desembolsado, né, ou já foi assinado, ela mesmo já carrega essas informações e  
**Renato Zannon:** Eu  
**Aurelio Saraiva:** reflita essas alterações lá na LOM mesmo, né? E e aí, beleza, seja dando baixa no contrato anterior, né, eh, e criando o novo, né, então a gente meio que delega para lá essa essa responsabilidade, tá? Eh, Eh, Eh Eh  
**Renato Zannon:** fiquei, antes de você avançar, eu fiquei com uma dúvida  
**Aurelio Saraiva:** He.  
   
 

### 00:11:08

   
**Renato Zannon:** na parte de decisão aí, eh, que é assim, a gente tem múltiplos cenários, né, diferentes desse desse fluxo. A gente pode ter eh caso do top, a gente pode ter o caso de uma de uma dívida de fato que a pessoa tá renegociando, precisa de uma nova, etc. Eh, você mencionou ali que teria decisões nesse processo eh um pouco naquela linha do que a N mencionando, talvez, né, de da gente poder criar uma política de aceitabilidade dessa mudança até para poder decidir ali se vira uma nova CCB ou se manter na mesa CCB. Mas assim, dado que passou nas regras, né, a gente vai ter dentro da esteira do produto eh uma nova chamada de política de crédito também para aquilo ou a gente tá considerando que a partir do momento que foi criada essa low application, eh, a parte de tomada de decisão de risco já foi tomada e aqui é mais formalização que  
**Aurelio Saraiva:** M.  
**Renato Zannon:** vai ficar no produto.  
**Aurelio Saraiva:** Eh, não, não foi tomada não, tá? Isso por a gente tá delegando assim, a gente tem o a deciso aind ali analisando a elegibilidade, se a viabilidade, né, mas não a tomada de decisão se deveria ou não fazer um  
**Renato Zannon:** Так.  
**Aurelio Saraiva:** topo.  
   
 

### 00:12:35

   
**Aurelio Saraiva:** A gente tá delegando isso pra esteira de do produto. Ela que é responsável em tomar essa decisão aí, né, porque ela é especializada, porque esse número vai contabilizar no no balanço dela, não é o balanço  
**Renato Zannon:** Perfeito.  
**Aurelio Saraiva:** do final para Então a ideia é  
**Renato Zannon:** Bom,  
**Aurelio Saraiva:** delegar isso  
**Renato Zannon:** ali  
**Aurelio Saraiva:** para lá,  
**Renato Zannon:** seria  
**Aurelio Saraiva:** tá?  
**Renato Zannon:** eh uso da decision aí seria quase uma analogia da, talvez uma analogia da PQ mesmo, né? Do tipo  
**Aurelio Saraiva:** Poderia ser, poderia ser a poderia ser a a PQ de eh de  
**Renato Zannon:** Aham.  
**Aurelio Saraiva:** data que eles fizeram, por exemplo. Não precisaria ser decisõ, né? poderia ser qualquer pequeno.  
**Renato Zannon:** Fechou.  
**Aurelio Saraiva:** A ideia é só tirar esses controol aqui da do código, né, e entregar isso na mão do time de risco para eles bloquear e tirar pessoas, né, eh, dessas opções  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** aí com facilidade, né,  
**Renato Zannon:** Tranquilo,  
**Aurelio Saraiva:** que seria perito.  
**Renato Zannon:** usando e calhando de usar a decision por pra cidade e não porque vai tirar algo que hoje tá no produto e trazer para  
   
 

### 00:13:45

   
**Aurelio Saraiva:** É, é isso. tá ali muito mais pô ferramenta de parametrização. Poderia ser o flagsmit.  
**Renato Zannon:** ou a gente ensina a galera de de  
**Aurelio Saraiva:** Eh,  
**Renato Zannon:** formalização, price, etc. resolve o problema. P.  
**Aurelio Saraiva:** também pode ser também simplificaria no mínimo, no mínimo codar um yemo, cara, deveria conseguir. Ai eh, mas beleza. Isso aqui eu mudei um pouco, tá? A gente mudou algumas nomenclaturas aqui. Eu apresentei isso aqui para Anal sentido também, né? Aí eu só separei aqui mais os contextos aqui de originação, né? Isso aqui é tudo originação, que BSP também é originação. Eh, a coloquei um aplication de volta, né? Que é o contexto aqui de Fops e Collection. a gente resolveu ou não entrar no mérito de collectionops. A gente entende que a gente deveria lidar com essa estrutura aqui como pós originação, uma pós-venda e não collectops. Até porque como eu expliquei para ela, olha, eh, já foi servicing, já foi relax, agora tem collection, tem FOPS.  
   
 

### 00:15:01

   
**Aurelio Saraiva:** É assim, amanhã pode ser outra coisa, né? E a gente tá dividindo o nomenclatura aqui assim e tá gerando confusão na hora de a gente separar contexto  
**Renato Zannon:** Угу.  
**Aurelio Saraiva:** e dando nomenclatura frequente. Então vamos lidar tudo como pós originação porque eh é é tudo pós uma vez que assinou, né, eu posso fazer algumas operações, seja ele adiplente ou inadiplente, né, ele tem operações que ele pode fazer aí a gente eh na Lu concordou e vai levar nessa nesse nível estrutura também, né, separar, né, não entrar no detalhe do que que é collection, eh porque tá dando muita confusão, tá? Eh, desenho não é muito diferente daquilo ali, né? A gente só deixei aqui mais eh exemplificado aqui que o decision com RDA, né? E aí o cri e outra ferramenta só para conversa a estrutura de decisão aqui da nova CCB, né? Ou não, né? E aí uma coisa que a gente vai levar aqui, tá? Já a ideia é que longe morre, tá? Então assim, por mais que ele existe hoje, ele tá a regra, mas a ideia é que a gente unifique esses dois serviços aqui  
   
 

### 00:16:15

   
**Renato Zannon:** M.  
**Aurelio Saraiva:** e passa a ser uma coisa só, né? Até para acabar com essa essa confusão que tá tendo, ah, long é um débito técnico de algo que ficou pela metade do contexto de long, né? E tá sempre essa confusão no nos fóruns aí, né? Então a gente já vai levar que beleza, long restruct deve morrer, né? E a gente deve centralizar tudo isso em OL mesmo. Eh, a gente deve ter um backofice aqui, né, para conseguir operar também o o as reestruturações, tá? Eh, de po de originação para conseguir fazer isso manualmente, recupera. E aí não tenho mais o platform collection conectado aos canais e sim os canais conectam diretamente a reestruturação de empréstimo, tá? Porque aí a gente tira a plataforma collection porque é aquele negócio, né? Se o cliente chegar com inadiplente e ele tá beleza, tá dentro collecte for, por que que eu tô passando por dentro de collect,  
**Renato Zannon:** M. Aí você tem uma bifurcação  
**Aurelio Saraiva:** né?  
**Renato Zannon:** que não precisa  
**Aurelio Saraiva:** E aí  
**Renato Zannon:** existir,  
**Aurelio Saraiva:** fica aqui,  
   
 

### 00:17:27

   
**Renato Zannon:** né?  
**Aurelio Saraiva:** beleza? Então uma bifurcação que não não precisa existir. E aí se se eu manter tudo isso dentro do portão colégio, eu tô criando um serviço com uma inconsistência, sabe? É que é beleza, uma parte do serviço quem dá manutenção é um time, outra parte do serviço quem dá manutenção é outro. Ou ou é o mesmo time que vai dar manutenção dos dois, não sabemos, né? Virou uma fica meio que uma uma bagunça ali, né? Então a ideia é que tivesse BFF por canais, né, orquestrando a necessidade de de reestruturação de prést independente do contexto se adiplente ou inadiplente. Por quê? Porque eu posso iniciar no WhatsApp aqui um top e posso iniciar também um uma renegociação de dívida.  
**Renato Zannon:** Sim.  
**Aurelio Saraiva:** Todo mesmo fluxo.  
**Renato Zannon:** E pode pedir assim, esse esses componentes de BFF fazem sentido e hoje fazem falta porque tem a parte de FOPS hoje e collections é muito fragmentada, tem muito componente. Então eu vejo a galera hoje de communication apoiando um pouco isso, tipo, cara, vou fazer um fluxo ali no WhatsApp e eu não sei nem com qual componente eu falo direito.  
   
 

### 00:18:46

   
**Renato Zannon:** ficar perguntando pra galera porque não tem uma pay meio consistente, não tem um um lugar, sei lá, segunda via de boleto, foi um caos que ah porque tem a PI antiga, mas a PI antiga não faz  
**Aurelio Saraiva:** อือ  
**Renato Zannon:** isso.  
**Aurelio Saraiva:** M.  
**Renato Zannon:** Aí tem que esperar a PI nova e não sei o quê. Tem, sabe, acho que tem um pouco de pensar nisso como uma plataforma e qual que é API que a gente vai querer dar também eh desse aspecto mais técnico, sabe? E talvez você pensar os componentes ajuda nisso. O que eu fiquei eh pensando agora é que assim, você falou que o long restructuring tá deixando de existir e o restituração de empréstimo vai existir, que é long restructuring em português. Eh, a gente vai ter que pensar bem nesses conceitos e nomenclaturas aí, né?  
**Aurelio Saraiva:** Ah, não. Esse aqui a gente não, a gente  
**Renato Zannon:** Aham.  
**Aurelio Saraiva:** não sabe como vai chamar esse aqui ainda, tá? A gente a gente chamou, a gente chamou esse aqui, mas é porque esse aqui ele só faz modificação  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** no  
**Renato Zannon:** Não, não,  
**Aurelio Saraiva:** contrato  
**Renato Zannon:** eu entendi.  
   
 

### 00:19:47

   
**Aurelio Saraiva:** sem CCB  
**Renato Zannon:** Eu entendi.  
**Aurelio Saraiva:** e tudo mais.  
**Renato Zannon:** É, é.  
**Aurelio Saraiva:** E ali foi feito.  
**Renato Zannon:** Aí, eh, só uma provocação, essa parte de reestruturação do empréstimo, ela não caberia no próprio?  
**Aurelio Saraiva:** O  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** da reestruturação de empréstimo. É, o problema é que aí a gente começa a aumentar muito mais a responsabilidade aqui, Lão né? vai ter que começar com decis e í e vai ter que começar a iniciar fluxo a partir pro para um application também. Eh, eu aumentaria muito a responsabilidade do do serviço de long, né, que ele já eh ele deveria est gerenciando os empréstimos, contratos, né, eh situação deles, informações de detalhe qual quais são os fundos e fluxo de  
**Renato Zannon:** Entendi.  
**Aurelio Saraiva:** plano de parcelas também, né? Aí a gente colocaria muito mais responsabilidade nele, né? e viraria  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** o monolito de contrato. Ja.  
**Renato Zannon:** É porque eu fiquei pensando que a interação desses caras el vai acabar sendo um pouco intensa, né?  
   
 

### 00:20:53

   
**Renato Zannon:** Eh, do tipo,  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** você vai ter que permitir que L restriction faça operações no low, que só tô chamando de low restriction, o novo componente, eh, possa fazer operações no empréstimo que outros componentes não deveriam poder fazer. Eh, e aí tudo bem, a gente pode resolver isso com regra, autorização, etc. Mas talvez um smell para mim que, pô, será que isso aí não seria uma coisa só mais coisa, né? Mas enfim, eh, entendi seu ponto sobre o tamanho do lumo  
**Aurelio Saraiva:** É, é mais mais disso, né? Senão daria para centralizar tudo lá dentro também.  
**Renato Zannon:** bem. Acho que é, tem que conhecer muito melhor Luan, na verdade, eu tem que conhecer Luan muito melhor para poder opinar isso daí.  
**Aurelio Saraiva:** É, ele ele já tá com ausência de coisas hoje aí, porque assim, tem parte do eh tem parte do contexto dele que ainda tá  
**Renato Zannon:** M.  
**Aurelio Saraiva:** tá dentro de service ainda, né? é todo o plano, o plano de parcela que ainda hoje ele tem um reflexo, né, do que tá em service, né, mas a ideia é que fosse migrar todo o plano de parcelas para dentro do longo também, né, 100%.  
   
 

### 00:22:22

   
**Aurelio Saraiva:** Ou seja, tem muita coisa dentro de que tá fora dele ainda também. Ele tende a crescer.  
**Renato Zannon:** É, acho que é só pensar com carinho nessas direção das setas de pretendência, sabe? Eh, porque por outro lado tem o risco do, sei lá, dele ficar não anêmico porque ele já vai ter bastante regra, mas dele ter que ser aberto demais. Isso é meu ponto assim, tipo, ele ter que permitir operações demais via API, coisas que poderiam ser operações de negócio mais coesas, fechadinhas, sabe? É É,  
**Aurelio Saraiva:** você tá falando do long, então, mas as alterações, né, porque assim, vai ter o a as regras de lucru vão vão a  
**Renato Zannon:** tá.  
**Aurelio Saraiva:** gente vai mover para dentro de longo, né? Então vai ter eh aqui dentro a gente já tem todas as regras de amarrações para manter as coisas coesas, né? A gente não suporta edições entrária, né? ela eh a gente só vai mover a asagens daqui  
**Renato Zannon:** Tá.  
**Aurelio Saraiva:** para cá, né, que vai se comunicar localmente. Então essa camada aqui ela já faz todo esse controle já, porque na explicação que eu peguei do pais, né, o long restruct ele é é basicamente foi criado só como se fosse uma camada de pollice de escrita.  
   
 

### 00:23:56

   
**Aurelio Saraiva:** Ele tem todas as regras, né, de como que eu deveria modificar  
**Renato Zannon:** Tá,  
**Aurelio Saraiva:** um  
**Renato Zannon:** mas  
**Aurelio Saraiva:** contrato.  
**Renato Zannon:** fazendo isso, que exatamente ficaria nesse componente novo aí de situação É.  
**Aurelio Saraiva:** Esse aqui eh, tomar a decisão se ele a gente vai seguir com uma nova CCB, né? eh, dado um conjunto de de regras que chegou, né? Eh, e seja refletindo lá, se não for CCB refletindo no longo, senão expencial fluxo, né? Além disso, eu entendo que esse componente aqui ele deve eh ter algum tipo, algum tipo de estrutura, né, para manter as propostas deles aqui, por exemplo, eh disponível, né, para comunicar status, né, para essas para esses canais que tá consumindo, né? Por exemplo, se eu inicio um topup, por exemplo, como é que eu sei que o topup tá andando e que em fase tá e como é que eu comunico isso? Como é que o está ele? Ele  
**Renato Zannon:** Tá,  
**Aurelio Saraiva:** vai acabar tendo esse questionão, serviço dele, eh, a responsabilidade dele acaba  
**Renato Zannon:** tá,  
**Aurelio Saraiva:** vai ficar um pouco limitada.  
   
 

### 00:25:08

   
**Aurelio Saraiva:** Ele é um serviço  
**Renato Zannon:** tá  
**Aurelio Saraiva:** um pouco  
**Renato Zannon:** mais  
**Aurelio Saraiva:** mais  
**Renato Zannon:** alto nível, né?  
**Aurelio Saraiva:** enxuto mesmo, né?  
**Renato Zannon:** Eh, deixa, deixa eu tirar uma outra dúvida. Nesse caso  
**Aurelio Saraiva:** Mais alto  
**Renato Zannon:** de  
**Aurelio Saraiva:** nível.  
**Renato Zannon:** a gente precisar de uma nova CCB, a gente tem também outro lado, do, tipo assim, eu  
**Aurelio Saraiva:** Como assim?  
**Renato Zannon:** tô fazendo uma reestruturação que vai precisar de uma, vou precisar de uma nova CCB por conta das regras. Eh, eu vou iniciar aquele processo que você mencionou do do long e tal, aí no fim eu vou ter um outro gol, certo?  
**Aurelio Saraiva:** No fim vai ter outro longe.  
**Renato Zannon:** Tá, o  
**Aurelio Saraiva:** Um  
**Renato Zannon:** antigo  
**Aurelio Saraiva:** vai ser  
**Renato Zannon:** vai dar  
**Aurelio Saraiva:** baixa.  
**Renato Zannon:** baixa, o novo não tem relação com antigo, não direta, pelo menos  
**Aurelio Saraiva:** Não, não direto também. Hoje não tem, tá? O que a gente quer fazer é a gente começa, a gente vai levar essa informação pra  
**Renato Zannon:** do  
**Aurelio Saraiva:** gente  
   
 

### 00:25:57

   
**Renato Zannon:** do long.  
**Aurelio Saraiva:** long hoje, né, como se fosse o IQ do longe. A gente vai levar, por exemplo, um application que é o contrato anterior, né, para que isso aqui fosse corretamente propagada paraa BSP, é, né, que é ela sim que é responsável em fazer baixa do contrato anterior, né, e fazer um bord do novo  
**Renato Zannon:** Tá  
**Aurelio Saraiva:** contrato.  
**Renato Zannon:** beleza? E lá no final surge um novo LAN que pode até ter algum metadado relacionado ao anterior, mas ele tem uma vida independente,  
**Aurelio Saraiva:** É, hoje já  
**Renato Zannon:** tá?  
**Aurelio Saraiva:** acontece esse processo aí, tá? O ponto é que chega lá na BSP e o pessoal meio que faz manualmente essa essas baixas aí lá em longo, né? Eh, e depois faz avisa a BU e a BU é que comunica, por exemplo, Auto é que se comunica diretamente com  
**Renato Zannon:** Tá,  
**Aurelio Saraiva:** Lom  
**Renato Zannon:** entendi.  
**Aurelio Saraiva:** e fala: "Ó, o contrato tá aqui". Eh, o que a gente tá tendo que fazer é, gente, eu não quero mais que auto e home se comunique diretamente  
**Renato Zannon:** Não faz sentido  
**Aurelio Saraiva:** com  
   
 

### 00:26:57

   
**Renato Zannon:** a  
**Aurelio Saraiva:** combord.  
**Renato Zannon:** BU orquestrar  
**Aurelio Saraiva:** Por quê?  
**Renato Zannon:** DSP  
**Aurelio Saraiva:** Porque eu posso mandar  
**Renato Zannon:** e Finops, né?  
**Aurelio Saraiva:** é primeiro que não não não faz muito cit ele tem um risco no caminho do tipo, eh, o que eu assino, né, de contrato, não necessariamente  
**Renato Zannon:** Ja.  
**Aurelio Saraiva:** é o que eu faço de onbard, isso já teve vários problemas, né, de inconsistência de dados, por a informação que eu mandei pro contrato é uma e aí na hora que eu for extrair os dados para mandar para para fazer um onboarding é outro. A gente teve vários casos desse aí que eu peguei com p numa outra frente lá que eu tava discutindo sobre a uso do person V2 lá na Finops, né, que ele tava explicando que eh as informações vem divergente porque o onboard não é automático. Sei. Essa é a  
**Renato Zannon:** M.  
**Aurelio Saraiva:** primeira a primeira primeira rascunha, tá? você tiver outras ideias aí também fica à vontade. Eh, que a gente conseguiu pensar assim esses dias aí que tava  
**Renato Zannon:** Você fica até quando?  
**Aurelio Saraiva:** até final do mês, eh, parece que tem eh tem monográfico disso aí, acho que dia 25  
   
 

### 00:28:32

   
**Renato Zannon:** É,  
**Aurelio Saraiva:** ou  
**Renato Zannon:** tô  
**Aurelio Saraiva:** dia 28.  
**Renato Zannon:** lembrando de algo no final do mês, né?  
**Aurelio Saraiva:** Como se chama que vem  
**Renato Zannon:** Dia 25. É sexta que vem.  
**Aurelio Saraiva:** 25. É, então tem uma semana para Anal fechar o entendimento de todo e  
**Renato Zannon:** Tá  
**Aurelio Saraiva:** apresentar  
**Renato Zannon:** fácil.  
**Aurelio Saraiva:** no monográfico.  
**Renato Zannon:** Beleza. Eh, vou tentar mastigar isso aqui um pouco e aí a gente troca mais ideia. Só é isso que  
**Aurelio Saraiva:** Beleza. Te mandar aí mandar no like. Ah, fechou. Não, mas tudo bem. É,  
**Renato Zannon:** foi tudo  
**Aurelio Saraiva:** foi  
**Renato Zannon:** bom.  
**Aurelio Saraiva:** p de  
**Renato Zannon:** Foi  
**Aurelio Saraiva:** fecha.  
**Renato Zannon:** tudo bom. Foi tudo bom. Agora é me chado Slack, né? que já é um caos normalmente agora, então fodeu. Eh,  
**Aurelio Saraiva:** É, é que foi, é que foi, foi  
**Renato Zannon:** 15 dias  
**Aurelio Saraiva:** quantos dias?  
   
 

### 00:29:53

   
**Aurelio Saraiva:** Foi duas semanas, não dias, né? Eh, 15 dias. Eh, ainda dá ainda dá para ler um pouco de mensagem, né? Agora quando eu fico mailer assim, eu vou lá no ali e arquivar todas  
**Renato Zannon:** marcar  
**Aurelio Saraiva:** as  
**Renato Zannon:** tudo  
**Aurelio Saraiva:** mensagens  
**Renato Zannon:** comolido.  
**Aurelio Saraiva:** ali,  
**Renato Zannon:** É isso.  
**Aurelio Saraiva:** marcar tudo  
**Renato Zannon:** Senão  
**Aurelio Saraiva:** como  
**Renato Zannon:** você  
**Aurelio Saraiva:** líder.  
**Renato Zannon:** vai ficar uma semana.  
**Aurelio Saraiva:** Se for importante, se for  
**Renato Zannon:** Exato.  
**Aurelio Saraiva:** importante, volta.  
**Renato Zannon:** Exato. É, eu vou ver aqui dos principais canais e tal e o resto eu vou abrir mão. Senão vou ficar uma semana lá de só e gerando teclog. Tem isso, né? Raramente é só ler. Geralmente tem alguma  
**Aurelio Saraiva:** É,  
**Renato Zannon:** coisa para fazer sobre.  
**Aurelio Saraiva:** é geralmente é. Aí você vai achar umas mensagens minhas aí, eh, reclamando, falando mal. Ai, eu peguei, eu peguei um esses dias aí, assim, algumas pessoas ficaram  
   
 

### 00:30:47

   
**Renato Zannon:** de você  
**Aurelio Saraiva:** chateadas,  
**Renato Zannon:** reclamar  
**Aurelio Saraiva:** né,  
**Renato Zannon:** de coisas.  
**Aurelio Saraiva:** do tipo, eu reclamei, reclamei de head manager e eles aprovando PR, eh, aprovando PR para andar rápido, né? Eh, só que cara, eles vão lá e aprova o negócio com teste quebrando, eh, com falha totalmente no código, cara. Assim, aí eu vejo o pessoal, ah, vamos cobrar qualidade, gente, parabéns. Assim, vocês estão querendo cobrar a qualidade, mas na hora de aprovar vocês nem nem vocês fazem review direito  
**Renato Zannon:** R  
**Aurelio Saraiva:** do negócio.  
**Renato Zannon:** ab aprovando BR. Você  
**Aurelio Saraiva:** Já, já, já teve ré. É, nesse caso não é Andaluta, tá? No caso o Pedro, porque só tem dois, né? Mas a teve teve casos aí de só chorar aqui, eh, de réo PR, cara. p\*\*\*\*, aí eu falei, gente, se você não coda, se você acorda, você  
**Renato Zannon:** não  
**Aurelio Saraiva:** não  
**Renato Zannon:** tem condição  
**Aurelio Saraiva:** você não  
**Renato Zannon:** de  
**Aurelio Saraiva:** propia,  
**Renato Zannon:** revisar, né?  
**Aurelio Saraiva:** cara.  
**Renato Zannon:** É, você tá fazendo só by test do processo.  
**Aurelio Saraiva:** É, cara, é, você pode, você pode revisar o PR, você pode comentar, questionar, beleza, tá livre, pode fazer o que quiser.  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** Agora  
**Renato Zannon:** Tem tanta  
**Aurelio Saraiva:** não  
**Renato Zannon:** PR  
**Aurelio Saraiva:** prova  
**Renato Zannon:** que eu falo que eu não tenho condição de aprovar porque eu não conheço contexto.  
**Aurelio Saraiva:** não. Sim, cara, eu também tô na mesma situação. Tem várias per aí que é aí imagine  
**Renato Zannon:** Pois  
**Aurelio Saraiva:** quem não  
**Renato Zannon:** é.  
**Aurelio Saraiva:** tá codando no dia Mas beleza. Vou lá vou deixar você se aventurar no leque aí. Ah, tem sim. Ó, ela tá aqui animada. É, ó, ela tá um tempão aqui. Ficou uns 40 minutos até.  
   
 

### A transcrição foi encerrada após 00:32:52

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
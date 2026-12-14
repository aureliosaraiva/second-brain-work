# ð Anotações  

 15 de jul. de 2025

## \[BiWeekly\] Checkpoint liderança User Account

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Pedro Freitas~~](mailto:pedro.freitas@creditas.com.br)

Anexos [\[BiWeekly\] Checkpoint liderança User Account](https://www.google.com/calendar/event?eid=NWlnaTg2MWJnY2U5ZnNvdnZ2amh1M3FyNHNfMjAyNTA3MTVUMTIwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.q9y21kfg77ma) 

  

### Resumo

Daniely Luz Santos iniciou a reunião abordando os desafios do ambiente de cadastro, como múltiplas versões de dados e a criação de cadastros sem qualidade. A discussão se concentrou na coexistência de Person V1 e V2, onde Rodolfo Borges Oliveira e Pedro Correia detalharam a estratégia para garantir a qualidade da V2, enquanto a V1 será usada para dados não confiáveis que serão atualizados. Pedro Correia também informou que a equipe já iniciou conversas com o time de Collection para um "deep dive" e sobre as vagas, indicou que uma pessoa sênior pode se juntar à equipe, mas é preciso contratar um substituto, e uma vaga de pleno está com a mesma prioridade de reposição.

### Detalhes

  - **Contexto e Desafios Atuais** Daniely Luz Santos iniciou a reunião apresentando um documento que aborda os desafios do ambiente de cadastro, focando na existência de múltiplas versões da mesma pessoa e na dificuldade de identificar essas visões. Ela destacou a possibilidade de alterações massivas nos dados e a criação de cadastros sem qualidade, resultando em falta de confiabilidade, o que leva as áreas a criarem "silos" de dados, como o service.authentication, que replica dados para ter sua própria versão confiável ([00:01:28](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.bfrnfzd6qad7)). Pedro Correia observou que a replicação de dados por service.authentication foi uma decisão histórica, não uma ação recente motivada pela falta de confiança ([00:03:03](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.9391pfmasqa9)).
  - **Coexistência de Person V1 e V2** A discussão sobre a coexistência de Person V1 e V2 abordou a estratégia de manter a V1 para garantir a qualidade da V2, uma vez que a V1 lida com casos iniciais da jornada do cliente sem validação, enquanto a V2 exige autenticação para dados mais confiáveis ([00:08:25](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.dgnhz0o0nbbf)). Rodolfo Borges Oliveira enfatizou que a coexistência não significa falta de mudança, mas sim que o consumo da V1 será mantido, enquanto os dados PII não serão mais persistidos localmente, indicando uma evolução no uso da V1 como fonte de dados ([00:11:39](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.enef3o6qxhc4)). Pedro Correia explicou que a V1 se tornará um local para dados não confiáveis, que serão atualizados na V1 automaticamente quando dados confiáveis forem gerados na V2, garantindo que os dados sejam equiparados ([00:16:57](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.tzcjpnc762j7)).
  - **Definição de Termos e Jornada de Dados** Pedro Correia esclareceu que a migração para a V2 se dará apenas com dados de clientes, definidos como aqueles que já passaram por um processo de sessão, enquanto prospects e leads com informações não confirmadas não serão migrados ([00:12:52](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.7am7gmkfx671)). Daniely Luz Santos sugeriu que o monográfico deveria cobrir a jornada completa dos dados de pessoas na Creditas, desde o primeiro contato, incluindo "mediator" e "segment", para evitar questionamentos sobre etapas anteriores ao corte V1/V2 ([00:27:54](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.x5pniqt0ofsr)). Aurelio Saraiva concordou que focar na jornada dos dados de pessoas, em vez da migração V1/V2, faz mais sentido, pois a migração técnica é inviável e a discussão sobre a versão a ser migrada pode ser complexa ([00:30:24](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.vohfblvchuow)).
  - **Alinhamento com Stakeholders e Comunicação** Ana Lucia levantou a importância de alinhar as definições de "prospect", "lead" e "cliente" com os stakeholders para garantir um vocabulário comum e evitar divergências de entendimento durante as apresentações do monográfico ([00:31:31](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.8n1d1jkv68d1)). Daniely Luz Santos propôs criar uma seção de definições no monográfico e agendar uma reunião prévia com os stakeholders para obter feedback e realizar ajustes, assegurando que todos estejam na mesma página antes da divulgação completa do documento ([00:34:33](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.mw5ayst30pcp)). Aurelio Saraiva adicionou que, após o alinhamento com as lideranças, seria crucial envolver a equipe de comunicação interna da Creditas para propagar os termos corretos e reeducar a empresa sobre o significado de cada etapa da jornada ([00:33:10](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.si5bkxqdggl)).
  - **Progresso e Estrutura da Equipe** Pedro Correia informou que a equipe já iniciou conversas com o time de Collection para um "deep dive" nos próximos meses, a fim de desdobrar os serviços que precisarão de ajustes. Ele também mencionou discussões com áreas de negociação e cobrança para entender suas dores, o que gerou várias discussões sobre dados. Sobre as vagas, ele indicou que uma pessoa sênior pode se juntar à equipe, mas é preciso contratar um substituto, e uma vaga de pleno está com a mesma prioridade de reposição, com a meta de preenchê-las até o final do mês ([00:36:31](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.3zhx5ykzg6o2)).
  - **Roadmap e Preparação da Equipe** Daniely Luz Santos e Rodolfo Borges Oliveira confirmaram que estão trabalhando no roadmap e na preparação para a chegada dos novos membros da equipe. Daniely está elaborando documentos de requisitos para que o pessoal tenha clareza sobre as expectativas, enquanto Rodolfo terá uma reunião para mapear pontos de contato de "Collection" com "Person" e estruturar o backlog ([00:37:55](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.8usbpedziauo)). Aurelio Saraiva destacou a migração de "Collection" para "Person V2" como uma vitória significativa, ressaltando que, embora o monográfico se concentre na migração V1/V2, há um grande potencial no backoffice de Person que também precisa ser comunicado ([00:39:25](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.h9iiie4o026l)).
  - **Feedback do Backoffice de Person e Marketing Interno** Ana Lucia sugeriu coletar feedback das lideranças das áreas que já utilizam o backoffice de Person para incluir no material, destacando os benefícios percebidos ([00:40:33](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.99y9o9u2hbkj)). Pedro Correia compartilhou que já obteve feedback, e embora houvesse melhorias em termos de otimização, ganhos claros de produtividade ou dados unificados ainda não foram relatados, indicando que mais ações são necessárias para alcançar esses benefícios. Ana Lucia ressaltou que, para produtos internos, a própria equipe deve atuar como o time de marketing para promover suas realizações e mostrar o roadmap de evolução, já que ninguém fará essa propaganda por eles ([00:41:53](https://docs.google.com/document/d/1X3kEg3mtjKhv0MUN8CUhwG2GdVWKkg-Y_6fKPyPtrgs/edit?ouid=108913238464406425154#heading=h.m4qqg8c1x4zq)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=f56H8X1MESmV_GFMd5zRDxIUOAIIigIgABgFCA)

# ð Transcrição  

 15 de jul. de 2025

## \[BiWeekly\] Checkpoint liderança User Account - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** E aí eu acho que é importante entender com vocês se esse caminho tá fazendo sentido também. Aí eu vou mandar lá no grupo, tá? Meu lado é isso.  
**Pedro Correia:** É, eu achei que tu ia compartilhar aqui, Daniel,  
**Daniely Luz Santos:** Vocês  
**Pedro Correia:** documento.  
**Daniely Luz Santos:** querem ver agora? Sim, pode  
**Pedro Correia:** Acho que  
**Daniely Luz Santos:** ser  
**Pedro Correia:** vale.  
**Daniely Luz Santos:** também. Deixa eu, deixa só, eu tava chaando aqui o documento em si. Deixa eu pegar aqui. Bom, eh, o que que eu tentei trazer aqui é um pouco do que do contexto de, né, a gente ter desafios hoje quando a gente fala de ambiente de cadastro. E aí eu fui trazendo cada desafio eh sobre a questão da gente ter eh várias versões da mesma pessoa. Uma versão da pessoa que o e-mail dela foi validado, outra versão dela que a é a versão do contrato. A gente tem uma riqueza muito grande de dados, mas que eles se perdem e é difícil identificar essas visões.  
   
 

### 00:01:28

   
**Daniely Luz Santos:** Além de trazer um pouco sobre a questão de que as pessoas hoje é possível fazer alteração massiva no dado, né? Então, criar várias versões eh de forma massiva. Além disso, construir dados sem qualidade, como eh cadastros sem o nome ou sem as validações mínimas dos dados, né, que hoje a Porção V2 já faz. Eh, e aí um pouco a ideia aqui nesses dois, nesses três primeiros parágrafos, é explicar um pouquinho sobre a falta de confiabilidade do do dado em si. E aí amarra aqui embaixo no último que é essa falta de confiabilidade faz com que as áreas criem seus puxadin de dados que eu tô chamando de silos aqui mais bonito do que o meu puxadinho. Que é basicamente que aí eu até trago que que a service. Autentication hoje eles salvam eh os dados, réplicas dos dados dentro do ambiente deles porque eles querem ter uma versão que eles confiam. Então, cada um foi fazendo seu seu puxadinho. E aí eu trago também um amarrado aqui. Quando o dado hoje é atualizado, essas áreas acabam não escutando essa esse essa atualização e perde um pouco eh perde toda a informação, a riqueza, né? Então a gente meio que além deles não estarem confiando, eles fizeram uma solução que hoje eles acabam perdendo se esse dado for algo que que faz sentido ser atualizado.  
   
 

### 00:03:03

   
**Daniely Luz Santos:** E aí?  
**Pedro Correia:** Eu  
**Daniely Luz Santos:** Aí outra.  
**Pedro Correia:** eu só vou eu vou fazer não é uma correção aqui, mas é só uma uma observação. Na verdade, é, não é que eles foram fazendo isso por conta da deles quererem ter esse dado mais próximo deles. Isso daí foi uma é uma decisão, não é uma decisão, é uma eh eu vou colocar como decisão, depois eu tento procurar uma melhor palavra, tá? Mas é uma decisão histórica, ou seja, já nasceu dessa forma. Então não é porque eles querem por conta do tá próximo deles. Beleza? Eu não achei uma melhor palavra paraa decisão aqui.  
**Daniely Luz Santos:** Não é,  
**Ana Lucia:** Вот.  
**Daniely Luz Santos:** é que eu eu peguei muito do que Past trou aquele dia que era tipo, eu construí uma bolha que eu confio no dado porque  
**Ana Lucia:** M.  
**Daniely Luz Santos:** tipo ele trouxe  
**Pedro Correia:** É porque  
**Daniely Luz Santos:** como se  
**Pedro Correia:** é  
**Daniely Luz Santos:** fosse  
**Pedro Correia:** uma falta, existe uma falta de confiabilidade dos dados. Então por isso que eles acabaram construindo isso, não é? Não quer dizer, e daí sim tem você tem  
**Apresentação de Daniely Luz Santos:** Tur  
**Pedro Correia:** razão.  
**Ana Lucia:** Mas eu acho que tem um pouquinho dos dois, né? Porque assim, quando a gente fala do core, por exemplo, o core tinha muito essa dinâmica desde o começo, quando ele foi construído, de tudo que ele consome e sendo salvo do lado, né, da aplicação.  
   
 

### 00:04:27

   
**Ana Lucia:** já serve assim, como tem uma necessidade de ter o dado exato do momento do fechamento do contrato, aí pelo menos o que o time me trouxe também é isso aí que como eles precisam saber no dia que o contrato foi fechado, quais eram os dados, né, e tem essa questão toda com person, eles resolveram criar essa própria base do lado deles para garantir que aquele é o dado do dia que fechou o contrato. Yeah.  
**Pedro Correia:** Isso. E daí, só para corroborar essa essa frase, é assim, ó. O core ele existe antes de person, tá? Então é um é um um serviço  
**Daniely Luz Santos:** M.  
**Pedro Correia:** que foi antes. Já o o que foi feito lá dentro de eh de service lá veio depois. Daí sim essa essa parte de confiabilidade. Tá bom. Mas o cor veio antes. Aí só um.  
**Daniely Luz Santos:** As estruturas não mudaram, né? Tipo, elas  
**Pedro Correia:** Isso.  
**Daniely Luz Santos:** começaram  
**Pedro Correia:** Exato.  
**Daniely Luz Santos:** e elas também tiveram da mesma forma. Elas só começaram a bater na em person, né? Seria  
**Pedro Correia:** É  
**Daniely Luz Santos:** isso.  
**Pedro Correia:** o que tu pode colocar ali dentro do eh Dexter também é um serviço que veio antes do do Person.  
   
 

### 00:05:36

   
**Pedro Correia:** Só umístico muito claro aqui. Sei lá, se um dia vocês verem o Home Core, ele veio depois de persa, mas ele é um adjacente ou corta. Então não quer dizer que ele  
**Ana Lucia:** Não veio depois, não veio antes o homecore.  
**Pedro Correia:** não foi eu construiu o o o homecore que não acreditas.  
**Ana Lucia:** Então com o Janderson, não foi que foi o split do core?  
**Pedro Correia:** É, ele veio depois do de Person.  
**Ana Lucia:** Person já existia. Person  
**Pedro Correia:** Então,  
**Ana Lucia:** existe desde 2019.  
**Pedro Correia:** mas é isso que eu tô falando, não é? Não é isso que eu tô falando.  
**Ana Lucia:** Ah, tá.  
**Pedro Correia:** Então, só uma dedo aqui que o Homecore ele veio depois, então não é não entraria nessa carga história, esse processo histórico aí. Yeah.  
**Ana Lucia:** É, é verdade.  
**Daniely Luz Santos:** Tá, eu vou tentar escrever aqui um pouco, trazer eh um pouco daqui, Mas aí, ah, deixa eu só aumentar aqui só para não perder a ideia. Acho que é assim, a gente trazer um pouco dos problemas que tem hoje na porção V1, eh, a consequência dessa baixa baixa confiabilidade, mas uma visão histórica. Então, para explicar as duplicações de dados. Então, porque basicamente isso aqui tudo é meio que tudo que a gente tá temos de problemas hoje de pessoas, eh, a amarração de problemas de dados de pessoas hoje aqui sobre a nuplicação da pessoa, né?  
   
 

### 00:07:02

   
**Daniely Luz Santos:** E aí aqui eu trago um pouco do nesse contexto nasce a porção V2. Eh, na lua a gente tá tentando melhorar os nomes de porção V1 e porção V2 porque é muito ruim. Inclusive, gente, vocês puderem criticar o que eu mandei de sugestão ali, que eh mandei ontem no grupo uma sugestão usando o que se usa de mercado, né? Também tentar inventar a roda, mas depois vocês me ajudam aí. Eh, aí aqui a gente explica um pouco sobre a porção V2 e aí eu trago meio que amarrando todos esses problemas que foram falados aqui em cima. Então, o fato da gente não saber quem alterou o dado, o fato de não ter qualidade, isso já amarrando a estrutura que existe e já trazendo o que vem pro futuro, já declarando como algo que vem pro futuro também. Então isso aqui já tá resolvido. A gente ainda tem que resolver essa parte aqui. Eh, e aí aqui eu comecei, eu ainda não melhorei esse parágrafo, mas eu queria explicar um pouquinho que é aqui eu quero tentar trazer uma visão aí já começar a amarrar algumas ideias que é gerar pulga nas pessoas para elas ficarem um pouco começarem a tentar a a ler o documento com o olhar de tentar entender porque isso.  
   
 

### 00:08:25

   
**Daniely Luz Santos:** Eh, aqui eu queria trazer um pouco da estratégia de manter a porção V1. Aí eu não sei se é na luta nessa página, eh, a coexistência  
**Ana Lucia:** No.  
**Daniely Luz Santos:** das duas. Então vamos discutir isso aqui que aí eu acho que é até bom porque a gente vai falando e vai até estruturando o que escreveria aqui. O que a gente começou a discutir é que hoje eh não necessariamente a a porção V2 ela é um ambiente seguro. E aí até um pouco do da do motivo que a gente acha que deve mudar o o nome, porque se a gente não vai matar V1, a gente não pode chamar uma de V1 e V2 no não conta a história direito, né? Mas basicamente a ideia aí, Pedro, Henrique, Rodolfo, fiquem super à vontade para me ajudar aqui, mas o que a gente começou a discutir foi eh a person V1, ela é importante para a gente conseguir manter a qualidade da V2. Isso quer dizer que se eu eu teria que abrir mão de coisas que hoje são core dentro da V2, eh, para conseguir abarcar tudo que a V1 hoje faz. Um exemplo, a gente tem os casos que a haver um hoje no início da jornada a gente não tem nenhum tipo de validação.  
   
 

### 00:10:01

   
**Daniely Luz Santos:** Eh, a pessoa simplesmente jogou lá o dado, a gente não sabe se a pessoa tá verificada ou não. Ela vai criando novas versões dela ali dentro da V1. Eh, e aí acho que o documento do Pedro, que ajudou a gente até discutir um pouco sobre isso, que é a partir do momento que a gente começa a que ela tá autenticada, a gente fala que ela tá indo na LV2, até ela tá autenticada, a gente não levaria ela para para V1. Pode ser que algum momento para ver dois, pode ser que algum momento a gente tenha todas as as jornadas sendo basicamente criada dentro da autenticação, né, como hoje é dentro de novo consignado, mas a gente ou abre mão da autenticação e e aí a gente vai ter que analisar os as consequências disso ou a gente quando a pessoa não tiver autenticada, ela vai para V2, V1, assim que ela for para for autenticada, ela iria para V2. Eh, isso também eh tem algumas ligações com a visão de que a gente não muda não muda a esteira das pessoas já nesse primeiro momento. As pessoas começam a usar e a gente não gera tanto impacto nas pessoas. Então aí o Aurélio até fez um um documento explicando um pouquinho dessa jornada.  
   
 

### 00:11:39

   
**Daniely Luz Santos:** Pode falar, Rodolfo.  
**Rudolfo Borges Oliveira:** Ô Dani, só colocaria uma um uma observação nesse ponto de coexistência da V1 com a V2 para não acharem que a gente não tá mudando nada. Na verdade, a gente passa a consumir o V1, deixa de ter dados PII na na fonte, né, local. Eh, mas aí iria coexistir, como você como você falou, para não parecer que não tá mudando nada, né? Continua persistindo dados PI na base local, mas na verdade a gente tá continua usando a V1 como fonte de dados também, né?  
**Daniely Luz Santos:** Isso, isso. Eh, e até foi por esse motivo que eu comecei a escrever ontem animadamente o monográfico, que é para conseguir ver se eu consigo firmar a ideia na minha cabeça, porque mudou muito do que eu tava pensando. Acho que é de todos os monográficos que a gente escreveu. Então, comecei a escrever um pouco aqui para ver se escrever ajuda para mim, tá gente? Então vocês vão aguentar eu escrevendo aqui esse monográfico filosofando e acho que a gente vai discutindo e vai melhorando.  
**Ana Lucia:** Eh, primeiro vejam se eu entendi, tá? Se eu entendi alguma coisa errada, por favor, vocês vão me falando aí.  
   
 

### 00:12:52

   
**Ana Lucia:** Eh, eu tava até vendo em algum canal que tem um outro material que até vocês estavam abordando ali o lance do lead, usuário, cliente ativo e etc. Eh, eu tô entendendo aqui que o que a gente diz que não migra para V2 é basicamente eh prospect. Угу.  
**Pedro Correia:** Na verdade não, eh, a gente não vai migrar para V2 tudo que, eh, é que daí tem só só de prospect, tá? Só só uma definição. Prospect, no caso, a gente não temia nem como identificar o o a o cliente. Então, só para ver se tá claro para você também. Então, sei lá, a gente não teria nem e-mail, nem é só um anônimous div. Eh, isso daí a gente nem pensaria,  
**Ana Lucia:** Угу.  
**Pedro Correia:** mas  
**Ana Lucia:** Угуm.  
**Pedro Correia:** o que que a gente vai migrar são só dados que nós temos de clientes mesmo. E o que que é cliente? É posteriormente a gente fazer a sessão desse cliente, tá? Então isso que entraria na V2 pensando aqui numa cronologia entre prospectad aí usuário, que ele daí já tem OTP. Aí aqui a gente teria a sessão.  
**Ana Lucia:** Угу.  
**Pedro Correia:** Quando a gente teria a sessão, ou seja, hoje quando a gente tem sessão, a gente faz algumas regras e para validar que a pessoa tem aqueles dados e eh pertencem a aqueles dados.  
   
 

### 00:14:17

   
**Pedro Correia:** Ah, e aí sim a gente conseguiria fazer essa migração. Então, quer dizer que a gente tem a maior confiança dentro desses dados na Credit em Person V1.  
**Ana Lucia:** E aí, pens vocês estão fazendo esse material para fazer um monográfico com o Sérgio. É isso. Eh, a minha sugestão, eu acho que fica melhor na conversa, ao invés de falar vamos conviver a V1 e a V2, etc. Isso vai gerar de novo uma polêmica, uma discussão, etc. A gente colocar que dados de cliente serão migrados para V2. O que não migra para V2 são leads, própects que não tiveram as informações eh confirmadas. Porque eu acho que a grande preocupação lá na outra conversa que a gente teve com ele é assim: "Pô, mas aí eh tudo isso que a gente tá falando, por exemplo, um cliente entrar em contato com a gente para deletar um dado, eh, ou a pessoa tá fazendo uma troca de nome ou a gente recebe uma ação judicial e etc. Se não tiver migrado para V2, todo esse benefício que a gente tá falando de ter a chave única para eu fazer, eu não vou conseguir fazer com esses clientes que já passaram. E o que vocês estão falando é que não, esses clientes eles estarão na V2 e a gente vai conseguir fazer isso.  
   
 

### 00:15:40

   
**Ana Lucia:** Então, talvez levar esse discurso de que dados de cliente e aí primeiro ter aquela explicação o que que é prospect, que é lead, o que que é usuário e etc. Então, a partir desse ponto, todo mundo vai estar na V2. Isso aqui pra gente não migra porque o dado não foi confirmado. Eu acho que já reduz um pouco a discussão, tá?  
**Pedro Correia:** Boa. Daí só eu só vou retomar ali um um entendimento sobre porque que a gente vai andando manter V1. Eh, tem desde entendimentos atuais, assim, não quer dizer que a gente não vai deixar de ter V1, tá? Mas nesse momento, olhando o a nível de complexidade, não faz sentido a gente falar assim: "Olha, vamos querer matar também a V1 e colocar tudo na V2". a quebra de paradigma que a gente possui entre a V1, que são dados N. Aqui não tem nem validações, basicamente para V2, que tem muitas validações desde estáticas até futuras, como validações eh como eh jurídicas ou até validações eh dentro do crio ali, o nível de de quebra aqui é muito grande para talvez unidades de negócios que nem tenham nada. Então, só por isso que a gente vai ter é um como se fosse uma escadinha aqui nesse nesse momento, tá? Eh, e o que vai se tornar V1?  
   
 

### 00:16:57

   
**Pedro Correia:** A gente vai se tornar um como se fosse um um local, uma entidade ali com dados não confiáveis. No momento que a gente for utilizar V2, digamos que a gente tá falando de eh sei lá, putz, alto já usa V1, mas no momento que a gente for começar a usar V2, não quer dizer que a gente vai deixar de utilizar V1, mas ali vão ser os dados não confiáveis. E no momento que a gente teve esses dados confiáveis na V2, automaticamente a gente também atualiza V1 para que a gente possa ter os dados equiparados.  
**Ana Lucia:** É, de novo, eu acho que os nomes são importantes aqui. Eu acho que falar que a gente vai ter separado dados de prospect de lead, eu não sei se é de lead que vocês estão chamando ali, precisa, acho que a definição dessas coisas é importante para falar o que vai estar aonde e aí eu acho que minimiza o as discussões e os impactos também. Eh, e aí eu tenho uma dúvida aqui, Pedro, não sei se foi efeito férias, tá? Perdão aí que o cérebro, eh, tô entendendo que a gente vai manter persones que eu trabalhei, a gente chamava de base de prospect, né? Ia subindo as coisas lá, não necessariamente era confiável e tal, etc. Eh, mas tem uma base também acquisition com essa finalidade ou eu tô enganada.  
   
 

### 00:18:24

   
**Ana Lucia:** E como e como é que essas coisas vão eh conviver uma coisa substituir a outra? M.  
**Pedro Correia:** Boa. Eh, tem uma base em existe que se chama, Ai, putz, eu sempre esqueço, é, não é moderator, mediator. É, é um serviço intermediário ali que nós utilizamos no começo, onde queremos ainda não criar o lead em si. Eh, isso é só utilizado para B2C, tá? Não é para B2B. Eh, eh, se eu não me engano. Então, tem muitas vertentes ainda que a gente precisa dar uma estudada. Eu eu confesso que aqui eu não me aprofundei muito bem, tá? Eh, mas ali ainda vai continuar da mesma forma. A gente não vai precisar salvar esses dados diretamente na person V1. Personal V1 vai ser aquele meio de tabela eh entre o cliente estar ter criado lead até a gente ter o dado via OTP, tá? Então, no momento que a gente tiver o ATP, aí sim a gente já vai conseguir salvar em person. Eu também não  
**Daniely Luz Santos:** Ja.  
**Pedro Correia:** vou entrar muito em detalhes aqui porque daí tem muitos detalhes de cada uma, cada jornada e eu acho que daí é muito pra gente explorar agora. Yeah.  
**Daniely Luz Santos:** É o ontem eu e Henrique a gente tava conversando de tarde e a gente chegou à conclusão que a gente vai ter que tentar e desenhar também um pouco da jornada entre por V1 e V2.  
   
 

### 00:19:47

   
**Daniely Luz Santos:** Eh, tipo, eh, até mesmo como que fica a experiência das pessoas que vão consumir, né? olhando nessa visão de tá, ela tem, ela vai salvar lá uma versão da pessoa que ela criou na porção V1 e um ID. Eh, depois ela migra para V2 e aí essa informação de ID não faz mais sentido. Eu acho que aqui ainda falta a gente discutir e refinar, eh, até mesmo pra gente ter um uma, algumas definições sobre esse esse andar, qual o momento que ela entra na V1, qual o momento que ela sai da V2, acho que isso tá bem claro, mas a gente conseguir deixar isso bem estruturadinho e desenhar toda essa jornada. paraa visão da da aplicação. Acho que até poderia est ali naquele guia do do Aurélio, talvez eh incluir isso.  
**Pedro Correia:** Eu eu concordo. Eh, eu acho que assim, o nosso talvez Golden Pat, a gente poderia começar a pensar ali em benefícios. Aquele documento que eu fiz de benefícios, que mandei há pouco semana passada, eh, ele tem que ser meio que o nosso nosso North Star. O problema é que assim, cada uma das unidades de negócio tem suas particularidades. Um exemplo ali mais claro, auto e home em B2C, eh, eles têm a autenticação, o ATP já no início, só que não, a gente não garante muito bem isso.  
   
 

### 00:21:22

   
**Pedro Correia:** Então, são coisas muito muito específicas. Bitb também tem especificidade, então só tomaria um pouco de cuidado pra gente querer generalizar muito nesse momento, eh, perdão, especificar muito nesse momento, eh, porque vai ser muito específico esses fluxos aí. Eu não acho que a gente deveria nos importar agora. Você poderia olhar ali para collection, olhar para benefícios como se fosse o nosso objetivo aqui de de criação de das nossas unidades aqui, do nosso fluxo principal. E daí depois a gente pode explorar a eh a auto e home. E só um ponto também que eu aproveitei já fazer ontem, a gente tava conversando, você não tava, você acabou saindo um pouquinho antes, Tâny. Eh, o Aurélio fez uma um eh uma biblioteca de validações estáticas para V2. E em Aquisition a gente já usa, mas é uma proprietária. Eu pedi pra gente alterar pra gente começar a utilizar de persing. O objetivo disso é que a gente não espere até a gente chegar no momento de acquisition pra gente ter os dados já eh utilizando o a estrutura do V2. Então, digamos que a gente vai fazer isso daqui a se meses, um ano, então a gente já teria pelo menos um ano de dados eh já adaptados AV2. a gente não precisa esperar tanto tempo e a gente perder perdesse, entre aspas, uma qualidade grande de dados, tá?  
   
 

### 00:22:47

   
**Daniely Luz Santos:** Perfeito. Eu só queria acrescentar aqui, talvez, Pedro, a gente nessa visão de não ser tão específico e ser mais acho que acho que a person ela é para acreditas, não para um produto específico, né? Então, a gente sempre tem que pensar do que é mais importante. Acho que até a gente declarar o que quer dizer ATP pra gente. Então, tipo, a ATP tem que ter o resultado, ela tem que efetivamente ter recebido um SMS e ter validado no celular dela. Então, acho que fazer essas declarações do que é pra gente, o que é na visão da porção isso, a pessoa pode ter o ATP, mas se não for nesse padrão não é considerado, sabe? Tipo, aí quando ela tiver isso, aí sim pode salvar na porção V2.  
**Ana Lucia:** Vou trazer um ponto aqui mais de provocação. Não precisamos discutir, é só para, né? Às vezes eu me pergunto se faz sentido essa confusão de dado de lead prospectar na mesma tabela que dado de cliente. Dúvida mesmo. Outros lugares que eu trabalhei era sempre separado. A gente não misturava, inclusive, sabe? tipo dado de cliente validado e etc. É uma base de user, client, sei lá o que outra coisa.  
   
 

### 00:24:08

   
**Ana Lucia:** E a gente tem acquisition mais ou menos isso. E eu vejo as coisas meio que se sobrepondo e a gente olhando muito para as coisas emado e não se provocando muito sobre a sobreposição dessas coisas e poderiam ser diferentes. Não estou não estou dizendo que deveriam ser diferentes, tá? Mas é uma provocação, se não valeria a gente pensar um pouquinho melhor sobre esse ponto.  
**Pedro Correia:** Eu  
**Daniely Luz Santos:** Até porque  
**Pedro Correia:** concordo  
**Daniely Luz Santos:** a gente  
**Pedro Correia:** com essa visão. Desculpa, Dan, por favor.  
**Daniely Luz Santos:** não é, acho que essa até porque quando a gente consegue separar, você vai ter o rigor de cada etapa, né? Eh, tipo, sei lá, lá em Acquisition, se a pessoa escrever apenas simulando no nome, eu não vou barrá-la. O, tá tudo bem. Ela, pelo menos, ela tá botando um o CPF dela válido, sabe? pode ter rigores distintos aqui. Eh, e eu acho que isso ajuda muito a gente realmente construir uma versão de pessoa única, eh, quando você vai e talvez ter nessa visão da Lu, trazer um ID único para tudo, onde esse ID vai evoluindo, sabe? Talvez, ou ele vai se agregando no final da quando eu vira cliente, algo assim.  
   
 

### 00:25:23

   
**Ana Lucia:** Mas de novo, não, a minha, meu objetivo aqui não é mudar o caminho de vocês, é mais trazer a provocação, tá?  
**Pedro Correia:** Bom, eu e eu concordo com todos os pontos que vocês comentaram. Eh, por baixo dos panos, a gente já tem isso meio que definido, tá? Tipo, a gente tem isso, mas não talvez não seja tão claro. Então, prospectoria ele tá dentro de uma base que é dentro do da amplitude aí. Segment, é, desculpa, segment. Eh, depois a gente tem os dados de lead ali que estão dentro do eh dentro de pô, acabei de falar isso. Requis existe lá, esqueci qual que é o serviço.  
**Ana Lucia:** Eu  
**Daniely Luz Santos:** Mediator. Ja.  
**Pedro Correia:** Mediator. Eu ia falar moderator.  
**Rudolfo Borges Oliveira:** Yeah.  
**Ana Lucia:** fiquei com  
**Pedro Correia:** Isso  
**Ana Lucia:** middle. Não, não é midle.  
**Pedro Correia:** é, mas é um midware ali mesmo. Eh, depois a gente teria os dados que eles são do, digamos, o dado do cliente ali. como p\*\*\* aqui não tem uma definição muito clara para isso porque não é nem leid, tá? Daí seria um person V1 e posteriormente são dados de clientes mesmos que daí person. Então a gente tem segmentação, mas não tá muito claro e eu concordo com vocês que não tá claro e a gente poderia poderia pensar para melhorar isso porque  
   
 

### 00:26:43

   
**Daniely Luz Santos:** Talvez.  
**Pedro Correia:** eles são meio parad  
**Daniely Luz Santos:** Desculpa.  
**Pedro Correia:** espalhados assim, sabe? M.  
**Ana Lucia:** É  
**Daniely Luz Santos:** Ô, Pedro.  
**Ana Lucia:** porque se a gente vai por esse caminho, eu fico na dúvida do que que a gente não vai migrar. Você entendeu quando a gente fala de V1 e V2? Porque se eu falo assim, ó, dado de prospect tá no segment, dado de leading completo, que ainda não fez OTP, tá no mediator aí de acquisition. E eu falo que eu não vou migrar dados de prospect de lead da V1 para V2, a conta não fecha, entendeu? Porque em teoria esses dados já estão em outro lugar. Acho que para depois desenhar direitinho essas coisas para entender o existe to be para também a gente sentir segurança da estratégia aí, né? M.  
**Pedro Correia:** Sim, eu acho que só para falar, a gente não eh migraria atados que tão na pers V1 por si só. A gente migraria os que estão em Lon, tá? Quando realmente foi gerado o contrato, aí fica aí é um pouco mais coerente de se dizer, tá  
**Daniely Luz Santos:** Ah.  
**Pedro Correia:** bom?  
**Ana Lucia:** Não, eu entendi essa parte. Eh, é a a parte contrária que na minha cabeça não encaixa.  
   
 

### 00:27:54

   
**Ana Lucia:** A gente quando a gente fala assim, ó, eu não vou migrar tudo que tá na V1 para V2, entendeu? Essa parte quando a gente fala: "Ah, mas e o que vamos migrar?" Dado de cliente. Tá bom? Então, vamos migrar dado de cliente. O que que não é cliente? É prospectad completo. Só que dado de prospect tá no segment. Dado de lead incom incompleto  
**Daniely Luz Santos:** Olhe  
**Ana Lucia:** tá no mediator. Então o que que eu não migro? Tem uma conta que ainda não fecha.  
**Daniely Luz Santos:** de completo. Só uma coisa que eu fiquei pensando agora aqui é que eu volto naquela ideia que acho que aula também teve antes de mim, não fui a pioneira, que é talvez a gente fazer esse monográfico numa visão de dados de pessoas credidas, porque aí a gente vai completando a jornada, sabe? tipo trazer toda a visão desde que a pessoa começa a integrar que na acreditas, porque eu acho que eu acredito muito que o meu novo gráfico ajuda a gente a fechar todos os ponteiros se a gente for discutindo ele conforme for fazendo, né? Então eu acho que talvez trazer uma visão de dados de pessoas creditas, a gente traria para dentro desse monográfico também a mediator como o os primeiros dados a seguente.  
   
 

### 00:29:13

   
**Daniely Luz Santos:** E eu acho que até ajuda a desenhar a estratégia desses dados, porque se a gente fizer só o corte para V1 para V2, vai ter sempre a visão antes. Eu acho que depois tá fechado na V2, encerra ali, mas sempre tem aquela visão antes que gera questionamento.  
**Aurelio Saraiva:** Oi, gente, cheguei na metade aí, tá?  
**Daniely Luz Santos:** Você tá bem, Aurélio?  
**Aurelio Saraiva:** Lá tava na emergência no hospital tentando conseguir um um antibiótico  
**Daniely Luz Santos:** Meu Deus.  
**Aurelio Saraiva:** eh  
**Ana Lucia:** He.  
**Aurelio Saraiva:** eh sem virose, virose beber em casa, né? Aí todo mundo já vai pegando já, né? Todo mundo pega junto. Eh, eu acho que faz sentido aí, tá? A gente olhar para questão deidad dados. Eu acho que assim, se a gente se apegata a migração de de dados da PSV1 para PSV2, tá, ele é ele é irrelevante. Isso é um detalhe técnico nosso aqui da do momento que a gente tá fazendo imigração. A gente sabe que a gente não vai migrar eh P V tecnicamente é inviável, né? E não faz sentido, tá?  
   
 

### 00:30:24

   
**Aurelio Saraiva:** Eh, mas se a gente continuar tocando talvez no ponto de migração de PSV1 para V2, dá problema em si, tá? Eh, por quê? Porque a gente vai querer migrar ponto de virgente de negócio dados de cliente, né? Dados de cliente, dados do dados da pessoa, né? Que faça sentido, né? Então, talvez focar nessa ponta de do jornada dos dados faz mais sentido, né? Do que a gente focar o monográfico é eh migrar os peça V1 para V2, porque é tecnicamente inviável, sabe? Eu tenho várias versões da mesma pessoa. Qual versão eu vou migrar, né? Eh, a gente se vai se perder nessa nessa nessa nesse ponto. E é difícil até ter a gente explicar isso no monográfico para outras pessoas para fora.  
**Daniely Luz Santos:** E aí eles sempre focam no que tá faltando, né? Na etapa que tá faltando, porque a gente não gerou a completude, né? Bom que o Pedro, bom que o Pedro fez eu apresentar aqui um monográfico porque eu vou acabar com quase tudo que eu escrevi e reescrever aqui, mas eu acho que até ajuda a gente porque aqui embaixo eu tava querendo colocar tipo a visão da pessoa única acreditas.  
   
 

### 00:31:31

   
**Daniely Luz Santos:** Então acho que é legal começar a trazer o contexto, explicar aí. Acho que aqui eu traria antes a jornada do contexto, depois a jornada dos dados e aí a visão da pessoa única que tinha pensado trazer o use case do novo consignado. E aqui uma visão do, acho que essas coisas aqui eu não mataria, só vou agregando mais visões, mas a visão do plano de unificação do consumo de dados de pessoas, que é basicamente garantir que todo mundo consuma dentro da porção e não crie versões que são salvas, né, que a tá amarrando lá na visão só da parte de consumo. Eu vou compartilhar e aí vocês fiquem à vontade de colocar aqui, mas saibam que eu vou mudar tudo e isso é muito bom. Tô animada. Acho que do meu lado é isso.  
**Ana Lucia:** Uma outra dúvida só de quem não acompanha aí nos últimos tempos, mas eh se se as discussões elas estão avançando também com os stakeholders sobre essas coisas, sabe? Essas definições de prospectad cliente, acho que a gente tem que ter um vocabulário comum, né? né? Acho que a gente só tem que tomar um cuidado pra gente não criar uma definição aqui em tec, Prodtec, né, como um todo, eh, descasado da visão de negócio, sabe?  
   
 

### 00:33:10

   
**Ana Lucia:** Então, a moça nova de compliance que chegou, esqueci o nome dela, ela chegou um pouquinho antes de eu entrar de férias, o André e quem mais? Pera, tô pegando no tranco.  
**Pedro Correia:** É vivo.  
**Ana Lucia:** Hã,  
**Pedro Correia:** A virgem, talvez.  
**Ana Lucia:** não, o Goromar. Acho que são três pessoas que a gente tem que bater bem essas definições, sabe? do que que é prospect, o que que é lead, o que que é cliente. A gente tá, esse ATP que a gente tá falando aqui, transforma cliente, cliente ativo, até para no momento do monográfico a gente não ter a divergência de entendimento e gerar muita discussão ali sobre esses pontos, sabe? M.  
**Aurelio Saraiva:** É, eu acho que eu vou pô até um pouco mais além, tá? Eh, uma vez que a gente pegou o Bain, alinhou com o do Hí, né? Eu acho que a gente tinha que depois alinhar com o time de comunicação interna da Credit, né, pra gente começar a propagar, né, os termos, corretos para as coisas, né, pra gente tentar começar a mudar, né, porque não adianta a gente definir os termos aqui, né, e todo mundo continuar usando os termos errados no dia a dia, né, então a gente tem que reeducar, né, talvez a empresa sobre o significado de cada um em cada momento da jornada.  
   
 

### 00:34:33

   
**Aurelio Saraiva:** E aí é o apoio da dos stakehold é extremamente importante nesse ponto aí.  
**Daniely Luz Santos:** talvez eh colocar esse pedaço no monográfico, já criar esse pedaço das definições e chamar para uma reunião, porque daí na hora que eles chegarem no monográfico não vai ser uma novidade e a gente já vai ter feito algum ajuste que eles pediram e tal. Que que vocês acham? Então eu posso focar nesse pedaço primeiro, trago para eles, a gente escute. Fechou, segue o barco para porque daí eu vou usar, né? Nós vamos usar esses termos para referenciar durante todo o monográfico, né? Então acho que até mesmo usando essa visão de deixando todo mundo na mesma página, né? Beleza, vou fazer essa parte, aí eu compartilho com vocês, todo mundo dando OK, eu puxo a reunião pra gente ter o check do pessoal.  
**Pedro Correia:** Aí, só para me alinhar que a gente tá fazendo, nós fizemos nas últimas semanas, nós já começamos alguns papos com o time de collection pra gente começar a fazer um deep dive aí nesses próximos meses. Eh, pedir pro Rodolfo bater um papo com o especialista ou sor lá do time deles para que a gente possa começar realmente desdobrar quais são os serviços que a gente vai começar a mexer, até pra gente começar a colocar um pouco mais no papel o que a gente vai precisar fazer.  
   
 

### 00:36:31

   
**Pedro Correia:** Eh, em paralelo também comecei a ter algumas discussões com com algumas pessoas ali de collections, principalmente de negociação e cobrança, eh para entender um pouco mais eh algumas dores que eles possuem. Isso daí acabou gerando n discussões, tá? Então, desde os dados atuais que a gente possui, dados de Person também dados de birôs, isso daqui eu vou precisar tratar em outro fórum aqui, tá? Então, não é esse fórum, mas só para dar visibilidade para vocês. Eh, e é isso. Falando de vagas, então nós temos já uma pessoa que em teoria um sênior que pode vir para esse time. Eh, só que a gente precisa contratar uma pessoa pro lugar dele, tá? que é isso que o Henrique tá fazendo atualmente. E a outra posição que seria de pleno, ela ela estaria meio que no mesma nível de prioridade com do dessa dessa de reposição, beleza? Só só para dar um pouco de visibilidade para vocês de como nós estamos. Eu gostaria muito da  
**Ana Lucia:** Yeah.  
**Pedro Correia:** gente começar eh ter fechado essas vagas até o final desse mês, tá? Então, mais duas semanas aí pra gente fechar essas vagas.  
**Ana Lucia:** Talvez vocês já tenham essa visão. Eh, mas a gente tá falando, né, vai eh, a gente tem expectativa de chegar essas duas pessoas, etc.  
   
 

### 00:37:55

   
**Ana Lucia:** A gente já tem estruturado o roadmap inicial aí, tanto que o Rodolfo já de repente começou a trabalhar, vai trabalhar essa galera meio que pensando em deixar as coisas preparadas para as pessoas chegarem e terem imbatividades para puxar, etc. É dúvida. Não sei se a gente já  
**Rudolfo Borges Oliveira:** Eu  
**Daniely Luz Santos:** Eh, sim. E eu tô começando com Henrique mais assistir entender o que que tem exige um refinamento. Eh, tô começando a fazer alguns documentos de requisitos para pessoal chegar e já ter não só estruturado, mas o que que é esperado e tal.  
**Rudolfo Borges Oliveira:** tenho uma conversa também agora depois dessa reunião com o Reginaldo lá de collection para começar a mamar ali os pontos de contato de collection com person ali uma estrutura que é necessário, né, para map e backlog.  
**Pedro Correia:** Ah, ô Dani, eu tinha falado nossa mas algumas pessoas já estão puxando, me puxando para falar sobre roadmap e também novas atividades. Eu vou sempre te colocar nesse nesse look pra gente ter sincronizado, tá bom?  
**Daniely Luz Santos:** por favor.  
**Pedro Correia:** Так.  
**Ana Lucia:** É tetra, gente, tá saindo do papel. Vamos comemorar.  
**Pedro Correia:** Tá ótimo.  
**Aurelio Saraiva:** Nossa gente, se a gente fizer a migração de collect para peça V2, já é uma vitória.  
   
 

### 00:39:25

   
**Aurelio Saraiva:** Tipo fí já foi uma vitória.  
**Daniely Luz Santos:** E já tá legal de escrever. É engraçado porque a gente escreve o monográfico como se fosse algo que tá nascendo, mas ele já tem cases de sucesso, já tem evoluções e dados que fazem sentido. Então, muito legal  
**Aurelio Saraiva:** Sim.  
**Daniely Luz Santos:** assim.  
**Aurelio Saraiva:** E eu acho que  
**Daniely Luz Santos:** M.  
**Aurelio Saraiva:** tem um outro ponto que é eu acho que a gente também não tá trazendo as discussões monográficos também. Eh, não é só perso, né? A gente tem um precoce de person ali assim, muita coisa saindo, tá? Muita coisa, por exemplo, que o time de Fo risk tá evoluindo lá de biometria, tem outras coisas do time de plataforma de sequir também com relação a outra indicação tá sendo colocado lá, né? Então tem muita coisa surgindo ali, né? E muita gente fizando, tá? e pedindo coisa. E eu acho que a gente tá dando tanto foco também na na migração de PA V1 para V2, o que é certo, é o que é o nosso foco principal, né? Mas a gente também tá esquecendo de de trazer que a gente também tem um precofice de pressão com muito potencial aí também, né?  
   
 

### 00:40:33

   
**Ana Lucia:** tá adorando, né, de  
**Daniely Luz Santos:** e que resolve grandes problemas, né, que a gente não tinha um ambiente para alteração e consulta dos dados em si, né, tão bom assim. E já até coloquei aqui, Auréli, vai tá no monográfico, sim, até porque como essa visão de pessoa, esse backofice, ele é um uma das ferramentas mais essenciais, né? Yeah.  
**Ana Lucia:** Eh, e eu acho que talvez valha uma sugestão também que eu dou conversar com as lideranças das áreas que já estão usando o backofice de persons e coletar esse feedback para trazer no material, né? Por que que para ele está melhor? O que, né? De novo, não é? Uma pessoa que eu sei que é bem importante a gente conversar é a Stephanie Fawkin, né? A área dela tá usando bem, ela e o Nati lá, o time deles, mas tem outras áreas também, né? Tem pessoal de CX e etc. E aí acho que pegar esse feedback deles de como era antes e como é que tá agora, o que que tá melhorando, é legal trazer pro material. M.  
**Pedro Correia:** Eu vou vou jogar uma, eu vou jogar água no shop de vocês, tá? Eu já bati esse papo com o Nati e com a com a Estan e eles não falaram ainda sobre ganhos muito claros, tá?  
   
 

### 00:41:53

   
**Pedro Correia:** Eles falaram assim: "Ah, melhorou porque temizou". Mas eles falam que assim, para melhorar ainda existem algumas outras coisas que a gente precisa fazer, tá? Nossa, não, eu já fiz esse esse trabalho assim, por isso que eu não acabei colocando pra frente, porque ia ser meio meio chato assim, a gente levar coisas que talvez não falaram como ganhos ainda, como produtividade ou dados unificados, tá? Yeah. Mas eu eu tenho listinha aqui da também te passo.  
**Ana Lucia:** Да travou.  
**Pedro Correia:** Vixe, eu acho que ela e o Henrique tava  
**Aurelio Saraiva:** Parece que sim.  
**Henrique Luiz Sousa:** É,  
**Ana Lucia:** Então,  
**Henrique Luiz Sousa:** a minha a minha internet falhou aqui.  
**Ana Lucia:** Bom, mas eu eu entendi, mas eu acho que um tem um ponto importante, gente, quando a gente faz produtos internos, que é a gente é o nosso próprio time de marketing. Quando a gente faz produto pro cliente final, existe uma área de marketing que faz a propaganda e n quando a gente faz produto interno, seja plataforma ou não, a gente é o nosso time de marketing. Então, se a gente não fizer a propaganda do que a gente tá fazendo, ninguém fará por nós. Então, é importante também a gente dar essa pegada. Eu acho que dá para misturar, sabe, Pedro, o que já fizemos até agora, mesmo sem ter o time. E aí todo o mérito aqui do Aurélio que se debruçou para fazer isso sair do papel. Eh, o que que nessa versão a gente já entrega de diferente do que os MDOs e etc tavam entregando? Mas mostrar que tem um holdo de evolução pela frente, é por isso que a gente tem um time sendo montado também, né? No final das das contas é isso. O Aurélio sozinho não ia conseguir fazer um produto perfeito  
**Aurelio Saraiva:** Não tem como.  
**Ana Lucia:** final ali, né? É. Então,  
**Daniely Luz Santos:** Acho que eu consegui pegar exatamente o que eu tava tentando dizer, falou que é tipo mostrar, falar mais sobre o caminho que a gente vai avançar e dos impactos esperados. M.  
   
 

### A transcrição foi encerrada após 00:45:10

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
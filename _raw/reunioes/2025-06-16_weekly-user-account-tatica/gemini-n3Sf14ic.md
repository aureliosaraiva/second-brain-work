# ð Anotações  

 16 de jun. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Henrique Luiz De Carvalho Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Zangali](mailto:guilherme.zangali@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA2MTZUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.imt40b6sqvdj) 

  

### Resumo

Pedro Correia, Henrique Luiz De Carvalho Sousa, Eduardo Costa e Guilherme Zangali discutiram a atualização do Confluence com os objetivos do time e roadmap, o rollout do backoffice de Person para CX e formalização, e o avanço da edição de dados no app com a integração ao Recupera, abordando a validação de dados, a questão dos dados de lead returning e a necessidade de definir "lead" e "cliente". Foi agendada uma reunião sobre o uso do MDM para Collection e outra interna em Conversion para tratar dos dados de lead returning, com o objetivo de clarificar problemas e discutir soluções. Pedro Correia também solicitou que Henrique Luiz De Carvalho Sousa acompanhe a atualização do Confluence por Aurélio.

### Detalhes

  - **Promoção e BPM** Pedro Correia mencionou uma promoção de aniversário que ocorreu no final do BPM, lamentando que quem saiu antes, como Eduardo Costa e Guilherme Zangali, perdeu a oportunidade. Guilherme Zangali saiu quando começaram a falar de tributação ([00:00:00](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.xws3r6k2lcgc)). Pedro Correia mencionou também a discussão sobre banco de horas que ocorreu anteriormente ([00:03:50](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.j8ns3abmrjaq)).
  - **Confluence e Objetivos do Time** Pedro Correia questionou sobre o progresso em adicionar informações ao Confluence, especialmente o roadmap e as atividades. Henrique Luiz De Carvalho Sousa informou que a parte de backlog do roadmap ainda não foi atualizada, mas começou a desenhar a página de boas-vindas ([00:04:42](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.f9xwwapt7u75)). Pedro Correia enfatizou a importância de definir claramente o objetivo do time no Confluence e sugeriu um code review do que Henrique Luiz De Carvalho Sousa escrever. Henrique Luiz De Carvalho Sousa se comprometeu a trabalhar nisso e compartilhar com o time ([00:06:04](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.h95hkbbh94c9)).
  - **Rollout do Backoffice de Person para CX e Formalização** Guilherme Zangali atualizou sobre o plano de Q3 para que os times de CX e formalização utilizem o backoffice de Person para edição de dados, mencionando que faltava permissionamento e gestão de acesso ([00:06:04](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.h95hkbbh94c9)). Guilherme Zangali solicitou os casos de uso aos líderes desses times e já recebeu a lista de necessidades, estando agora a organizar um documento para identificar o que já existe e o que precisa ser adicionado ao backlog. O objetivo é habilitar esses times a usar Person para o acompanhamento dos dados cadastrais. Pedro Correia questionou sobre a thread aberta com Nati ou Stephanie sobre isso ([00:07:55](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.puzm22wxtfyq)). Guilherme Zangali confirmou e mencionou casos de uso como alteração de e-mail e telefone, que atualmente são feitos de forma complexa via Jzon no Alf. Guilherme Zangali destacou o problema de não replicação dos dados ajustados para outros locais ([00:09:10](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.pcyzj76r20jz)).
  - **Edição de Dados no App e Integração com Recupera** Guilherme Zangali informou que a edição de dados no app está avançando, com o time trabalhando nisso nas próximas semanas. Para quem usa Red Shift e MDM, e para crédito, está tudo OK. Guilherme Zangali levantou a questão de como levar os dados atualizados no Persons V2 para o Recupera, que usa a V1 ([00:10:23](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.1ii3ymk582t3)). Henrique Luiz De Carvalho Sousa explicou que a estrutura da V2 é a mesma da V1 e que a atualização na V2 emitiria um evento que refletiria na V1. Eduardo Costa ponderou que, como atualmente quem usa V1 não tem certeza da última versão correta, eles podem estar fixando uma versão específica, necessitando reagir às atualizações da V2 ([00:11:46](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.gglocza2qkpa)). Discutiram a necessidade de diferenciar eventos da Person V1 e V2 para facilitar o consumo de dados ([00:13:08](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.qd2trxujab39)).
  - **Validação de Dados e MDM** Discutiram sobre onde as regras de validação deveriam residir, se em Person ou no MDM. Eduardo Costa argumentou que Person também precisa de inteligência para validações, especialmente em originação, que não usa MDM ([00:20:01](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.xh1n1x8j7bi7)). Sugeriram chamar Dani Luz para discutir o caso específico de Collection e MDM. Guilherme Zangali mencionou que Dani Luz concorda que o caso de Collection deveria passar pelo MDM por ter fontes de Person enriquecidas. Pedro Correia levantou dúvidas sobre o processo de ingestão de dados no MDM ([00:21:18](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.5rdbrg1jmj72)). Guilherme Zangali informou que existe um broker dentro do Recupera para atualização e gestão, mas o ponto em comum é que o caso de uso de Collection deve passar pelo MDM ([00:22:19](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.oajx30a9e7x1)). Uma reunião para discutir o enriquecimento e uso de dados para Collection usando o MDM foi agendada para quarta-feira, com Henrique Luiz De Carvalho Sousa e Pedro Correia, e Eduardo Costa também participará ([00:17:36](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.ua1u9kz85mwo)) ([00:23:24](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.fhlkklar6ggi)).
  - **Dados de Lead Returning** Guilherme Zangali trouxe à tona novamente o problema dos dados de lead returning serem diferentes dos dados dos leads atuais, causando travamentos no processo do cliente, com novos problemas surgindo no portal do parceiro. Apontou dois impactos: descarte por dados inválidos (menor) e descarte por contato sem sucesso (maior), afetando também o portal do parceiro ([00:23:24](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.fhlkklar6ggi)). Estão tentando priorizar um "quick win" com as BUUS auto e home para passar o dado mais atual da pessoa, independentemente da antiguidade do lead. Pedro Correia informou que esse assunto ainda não chegou em Conversion. Eduardo Costa mencionou que Malvar do time de BC estava analisando, mas ainda não há solução definida ([00:24:47](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.8kjbdqnka70)). Concordaram em agendar uma conversa interna em Conversion para clarificar o problema e discutir possíveis soluções ([00:26:20](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.og1k7710ttc1)).
  - **Definição de Lead e Cliente** Pedro Correia expressou a necessidade de definir claramente o que é lead e o que é cliente para o time, devido às recorrentes discussões sobre o assunto em todas as reuniões. Guilherme Zangali mencionou que verificaria a questão monográfica da semana seguinte para encaixar essa discussão ([00:26:20](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.og1k7710ttc1)). Pedro Correia insistiu em agendar uma hora para discutir o tema, pois considera crucial para o time ter essa definição para auxiliar em várias conversas e decisões ([00:27:31](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.vfdfwl11gl3k)). Eduardo Costa concordou com a importância de ter um consenso sobre esses termos. Sugeriram limitar o número de participantes nessa reunião por ser um tema complexo ([00:28:27](https://docs.google.com/document/d/1gPHu9pfP92Wpwb2dshAbncxjJQNN_NTznGsn3Sf14ic/edit?ouid=108913238464406425154#heading=h.38iend7t2u7p)). Pedro Correia informou que tentaria agendar essa reunião .
  - **Próximos Passos e Acompanhamento** Pedro Correia informou que iria passar pela agenda dos outros . Solicitou a Henrique Luiz De Carvalho Sousa para cobrar Aurélio sobre o Confluence e avisá-lo caso não haja resposta .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AbncEC5Sh3NT3CAVvqhrDxIYOAIIigIgABgFCA)

# ð Transcrição  

 16 de jun. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Pedro Correia:** E aí, pessoal,  
**Eduardo Costa:** E aí, tudo bem?  
**Pedro Correia:** tudo bem?  
**Henrique Luiz De Carvalho Sousa:** Bom dia. Tudo bom?  
**Pedro Correia:** Eu não participa  
**Eduardo Costa:** Eu tava, mas eu saí faz uns 2, 3 minutos. Já tava no finalzinho.  
**Pedro Correia:** falaram que ia falaram que ia ter promoção para todo mundo, cara.  
**Eduardo Costa:** É só quem saiu não vai ter, né?  
**Pedro Correia:** Perdeu, hein, cara. E era só para quem tava lá.  
**Eduardo Costa:** Putz, perdi, hein? teve um sorteio de promoção. No.  
**Pedro Correia:** Cara,  
**Henrique Luiz De Carvalho Sousa:** chateado por não tá nessa, hein?  
**Pedro Correia:** é, cara, infelizmente foi foi promoção, foi basicamente foi promoção de aniversário, de aniversário de de mercado. Gui, você ficou até o final do BPM, né?  
**Guilherme Zangali:** Ah, eu saí quando ficou falando de tributação, eu saí.  
**Eduardo Costa:** Aí perdeu  
**Pedro Correia:** Ah, não  
**Eduardo Costa:** também,  
**Pedro Correia:** é,  
**Eduardo Costa:** tá vendo?  
**Pedro Correia:** você perdeu também, cara.  
**Guilherme Zangali:** Que que foi?  
**Pedro Correia:** Eles falaram justamente na parte do que no finalzinho deles eu da promoção para todo mundo, cara.  
**Guilherme Zangali:** Coisa boa.  
**Pedro Correia:** É,  
**Eduardo Costa:** Aí eu saí antes, aí o Pedro falou que eu perdi, entendeu?  
   
 

### 00:03:50

   
**Pedro Correia:** pois é. E era só quem tava lá, cara.  
**Guilherme Zangali:** 20% a mais de bônus.  
**Pedro Correia:** A gente apresenta mais, cara. Mas era quem tava lá. na real  
**Guilherme Zangali:** Ah,  
**Pedro Correia:** que vai  
**Guilherme Zangali:** na última  
**Pedro Correia:** pro  
**Guilherme Zangali:** parte eu confesso que fiquei entrou na parte tributação, mudança, não sei do que lá disso. Ah, tá bom. Obrigado.  
**Pedro Correia:** pô a mais importante, cara. É o que eu mais gosto.  
**Eduardo Costa:** a parte do banco  
**Pedro Correia:** O  
**Eduardo Costa:** de horas ali, eu já desvuei também aqui.  
**Pedro Correia:** é  
**Guilherme Zangali:** Exatamente. Reunião super cara falando de banco de horas por uma hora a mais. Enfim.  
**Pedro Correia:** pô  
**Guilherme Zangali:** M.  
**Pedro Correia:** sacanagem. Os caram começar em 8 amanhã ou tá  
**Guilherme Zangali:** Bom pro Pedro que treina de manhã, ruim pro Guilherme que funciona mais tarde.  
**Pedro Correia:** eu vou pegar de covo vindo na academia cara que vai vai ser fogo sair da chega mais cedo para treinar cara  
**Guilherme Zangali:** Ah, então tá.  
**Pedro Correia:** para  
**Guilherme Zangali:** Eu vou  
**Pedro Correia:** ir  
**Guilherme Zangali:** ouvir,  
**Pedro Correia:** no  
**Guilherme Zangali:** vou  
**Pedro Correia:** mão.  
   
 

### 00:04:42

   
**Guilherme Zangali:** vir no trem. Vou amigavelmente ouvir durante o trem.  
**Pedro Correia:** É, o pessoal, eu acho que o que queria comentar aqui, eh, pautas de hoje, eh, primeiro conseguimos puxar as coisas lá para pro confluência, como que tão?  
**Henrique Luiz De Carvalho Sousa:** Não entendi, Pedro.  
**Pedro Correia:** Conseguimos adicionar as coisas dentro do confluência  
**Henrique Luiz De Carvalho Sousa:** Eh, a parte de a de backlog lá de de roadmap ainda não, cara. Eu tô  
**Pedro Correia:** e  
**Henrique Luiz De Carvalho Sousa:** começando a desenhar aqui a a página de boas-vindas, onboarding aqui para para já ir adicionando ali, né, sobre os processos do time também que que a gente vai adicionar depois.  
**Pedro Correia:** eu acho que o mais importante ali é o roadmap, eh, roadmap  
**Henrique Luiz De Carvalho Sousa:** Então  
**Pedro Correia:** e as atividades e isso não rolou,  
**Henrique Luiz De Carvalho Sousa:** não, da parte que tava com Aurélio aí ainda não não teve nada não.  
**Pedro Correia:** tá? Cobrar oré.  
**Eduardo Costa:** Você sabe se e o a pessoa de user account entrou? É hoje, é hoje que começa, né?  
**Pedro Correia:** É, ele entrou hoje.  
**Eduardo Costa:** Boa. Qual que é o nome  
**Henrique Luiz De Carvalho Sousa:** Um  
**Eduardo Costa:** dele  
**Henrique Luiz De Carvalho Sousa:** board,  
**Eduardo Costa:** mesmo?  
   
 

### 00:06:04

   
**Henrique Luiz De Carvalho Sousa:** né?  
**Eduardo Costa:** Nem lembro.  
**Pedro Correia:** Rodolfo  
**Eduardo Costa:** Aolf. Boa.  
**Pedro Correia:** é com o Rudolfo.  
**Eduardo Costa:** Aí acho que são três dias de umbarding, né?  
**Pedro Correia:** Eu  
**Eduardo Costa:** Ле.  
**Pedro Correia:** acho que isso daí tinha eu eu queria eu tava com a expectativa da gente conversar sobre essas atividades hoje, mas tudo bem. Eh, o outro ponto que eu ia comentar daí, Gu, não sei se você eu posso deixa puxar, eh, Henrique, eu uma um pedido também que eu faço para você ali, é, a gente tá muito perdido na questão do qual que é o qual que é o objetivo desse desse time. Não deixar claro ali no confluência vai pelo menos começar a guiar um pouco esse essas discussões, tá? Eh, minha sugestão é não esperar nenhum nenhum de nós aqui fazer essa esse trabalho, mas seria legal pelo menos a gente fazer um code review ali do que você for escrever ali, tá?  
**Henrique Luiz De Carvalho Sousa:** Legal. Eu vou vou trabalhar nisso hoje e eu mando para vocês.  
**Guilherme Zangali:** puxamos aqui. Então, eh, são quatro, mas são coisas bem táticas pra gente estar alinhado. Eh, a primeira, eu puxei na semana passada, na nos últimos papos que a gente teve, o Aurélio e a gente comentou no nosso plano de Q3, que era fazer o rollout para que time de CX e formalização usassem paraa edição de dados o backoffice de person.  
   
 

### 00:07:55

   
**Guilherme Zangali:** E aí para isso faltava permissionamento, gestão de acesso e tal. Semana passada pedi pros dois times, pras duas lideranças desses times passarem pra gente os casos de uso que eles pretendem já começar a usar e o que eles precisam para eles me mandaram toda a lista do que eles precisam já. Acho que aí agora o trabalho é a gente fazer o depara. Aí eu tô organizando aqui um doc, um depara se tudo que eles pediram para precisam a gente já tem, eh, ou se isso deveria entrar como um backlog já pro pro time. Inclusive, eu vou organizar aqui, aí eu compartilho no nosso no nosso grupo. Eh, como já tá pronto algumas coisas, já dá para fazer um catchup do que já dá para ir usando e já gerar backlog para construir o que falta. pensando aqui no, o objetivo é habilitar que os times de CX e formalização usem personição barra eh acompanhamento dos dados cadastrais, tá? Eu mando para vocês essa semana.  
**Pedro Correia:** Ô  
**Guilherme Zangali:** É  
**Pedro Correia:** Gu, é aquele aquela trad que você abriu com o com o Nati ou com a Stephanie?  
**Guilherme Zangali:** isso. Cuidandoonar.  
**Pedro Correia:** Ô, legal. E daí a ideia é a gente já pensar em colocar isso para rodar num desses times.  
   
 

### 00:09:10

   
**Guilherme Zangali:** É, ele já tem alguns casos de uso, tipo, é alteração de dado de e-mail.  
**Pedro Correia:** Uhum.  
**Guilherme Zangali:** Se a gente colocar o permissão e-mail/elefones, bem um ano a quando o cliente liga, lá deveria ser o local que eles já fazem. E por hoje rola várias trades que eu sou marcado e eu e o Zanon já, ah, estamos com problema numa edição de dados que a pessoa hoje faz via Jzon, que altera no Alf. Cara, é bizarro assim o processo. Eh, é uma tentativa de já colocar de pé o nosso plano de de times de operação usarem em persons. Eh, já tem alguns que abeleres prontos e a ideia é justamente  
**Pedro Correia:** Eu  
**Guilherme Zangali:** juntar e ver o que falta. Eh, vou fazer esse catchup aqui e a gente fala com base no doc.  
**Pedro Correia:** acho que o o principal problema que a gente tem ali é não replicar os dados para pros outros locais, assim, porque assim, o o analista ele vai até conseguir ajustar ali, só que acho que a expectativa que ele possui é que esse dado seja replicável nos outros serviços. Então,  
**Guilherme Zangali:** também é em se for em Alf já resolve um um problema que  
**Pedro Correia:** อึ  
   
 

### 00:10:23

   
**Guilherme Zangali:** já já altera ALF. Eh, esse outro problema nem o formato atual resolve. Então, estamos estamos mais tentando dar um passo de juntar a galera num lugar só para depois já coletar as evoluções automaticamente.  
**Pedro Correia:** Ah.  
**Guilherme Zangali:** Beleza? Eh, ponto dois aí, aquela tradu alguma forma de resolver. Basicamente é com a edição de dados no  
**Pedro Correia:** Так.  
**Guilherme Zangali:** app avançando, time tá trabalhando nisso esses essas próximas duas, três semanas. Para quem usa o Red Shift e MDM tá OK,  
**Pedro Correia:** Угу.  
**Guilherme Zangali:** para crédito tá OK. Eu tô tentando fechar se a gente consegue já gerar algum ganho automático para times de cobrança.  
**Eduardo Costa:** e  
**Guilherme Zangali:** Eh, aqui seria o caso de levar esse dado atualizado pro recupera, esse dado de contato, por exemplo. Porém, eles usam person. Aí eu queria só estressar o assunto se tem como a gente, um dado que foi atualizado em Persons V2, a gente gerar algum version atualizar o recupera que usa a V1 ou como é que seria, se tem alguma possibilidade aqui nesse fluxo. Что?  
**Henrique Luiz De Carvalho Sousa:** Eh, aí pelo que eu entendi junto com o Aurélio, quando a gente atualiza um dado na Persons V2, eh, ela ela tem a mesma estrutura da V1, né?  
   
 

### 00:11:46

   
**Henrique Luiz De Carvalho Sousa:** Então, o que entra na V2 também é válido no padrão ali da V1. E aí a gente emite o evento de de de persons. Então, no meu entendimento, sim, essa atualização refletiria para todo mundo que consome da V1.  
**Guilherme Zangali:** Mas não tem tem algum tipo de versionamento ou que que o time de collection que cuida da integração do recupera com personaria fazer para pegar esse dado atualizado? Claro, que a gente acabou de coletar.  
**Henrique Luiz De Carvalho Sousa:** Eles estão na mesma estrutura, né? Eles têm eh serviços de atualização diferentes, mas no final alião estão salvo na mesma  
**Guilherme Zangali:** Угу.  
**Henrique Luiz De Carvalho Sousa:** estrutura, né?  
**Eduardo Costa:** É, o contrato em si, ele é o mesmo, né? Muda só a versão. O que pode acontecer assim, como hoje todo mundo que usa Personal V1 não dá para ter a confiança que a última versão é o dado mais correto, tem vários sistemas na Creditas que eles armazenam a versão exata de person que ele possui. Então, eu vou exibir a versão 15 ou a 16 ou a 17. Aí a gente tem que confirmar lá com collections como eles estão fazendo, porque assim, ou eles estão sempre exibindo a última versão, a mais atual, com isso eles estão correndo o risco de alguém atualizar um dado e aparecer algo errado, ou eles estão cravando a versão.  
   
 

### 00:13:08

   
**Eduardo Costa:** Então o que eles estão exibindo é a 15, porque eles têm confiança que tá certo. Se for isso aí, eles vão precisar reagir a essa atualização que vai ser feita a partir da V2, porque sei lá, se hoje eles estão só exibindo a versão 15, agora eles vão ter que entender que tem uma nova que é, sei lá, é 18 e eles vão ter que exibir isso. Então, acho que a gente precisa só confirmar com eles como que tá desenvolvido do lado deles.  
**Pedro Correia:** E cai na no que hoje em  
**Henrique Luiz De Carvalho Sousa:** É  
**Pedro Correia:** alto  
**Henrique Luiz De Carvalho Sousa:** isso.  
**Pedro Correia:** e home. M.  
**Eduardo Costa:** É, acho que a maioria dos produtos usa dessa forma, né? Sempre a gente crava uma versão  
**Henrique Luiz De Carvalho Sousa:** Aí entra.  
**Eduardo Costa:** para  
**Guilherme Zangali:** Mas  
**Eduardo Costa:** exibir.  
**Guilherme Zangali:** aí,  
**Eduardo Costa:** A gente  
**Guilherme Zangali:** por  
**Eduardo Costa:** nunca  
**Guilherme Zangali:** exemplo,  
**Eduardo Costa:** exibe a última.  
**Guilherme Zangali:** existe uma Qual organizar a pergunta? A V1 é só alimentada pelo que tem na V2 nova ou pode ser alimentada por outras coisas?  
**Eduardo Costa:** É, ela  
**Pedro Correia:** Ficha.  
**Eduardo Costa:** é ela é aberta.  
**Henrique Luiz De Carvalho Sousa:** Aí entra um ponto ali que o Aurélio tinha comentado da gente diferenciar o evento da de Person, né?  
   
 

### 00:14:10

   
**Henrique Luiz De Carvalho Sousa:** Então,  
**Pedro Correia:** Так.  
**Henrique Luiz De Carvalho Sousa:** eh, de repente adicionar alguma alguma forma de identificar essa personada pela V2 ou ela  
**Guilherme Zangali:** É,  
**Henrique Luiz De Carvalho Sousa:** foi atualizada pela V1. Hoje não tem essa diferenciação e aí até dificulta para pro pessoal lá de data consumir,  
**Guilherme Zangali:** é que tô  
**Henrique Luiz De Carvalho Sousa:** né,  
**Guilherme Zangali:** pensando,  
**Henrique Luiz De Carvalho Sousa:** e  
**Guilherme Zangali:** tipo,  
**Henrique Luiz De Carvalho Sousa:** diferenciar  
**Guilherme Zangali:** eles  
**Henrique Luiz De Carvalho Sousa:** também.  
**Guilherme Zangali:** eles chumbaram a 15, a gente coletou o dado na 18 e alguma coisa gerou a 19.  
**Henrique Luiz De Carvalho Sousa:** Угуm.  
**Guilherme Zangali:** Eh, eles precisam coletar a 18, que seria o dado mais recente, validado, e a 19 é só o input de um de forma daquele CPF. What? Uma coisa assim.  
**Eduardo Costa:** Isso é  
**Guilherme Zangali:** É,  
**Eduardo Costa:** esse exemplo que eu ia falar que o perigoso hoje de você  
**Henrique Luiz De Carvalho Sousa:** Ah.  
**Eduardo Costa:** exibir sempre a última, o melhor caso é isso. Imagina que a gente tá num cenário de portfólio e alguém cria um lead para esse mesmo CPF, vai gerar uma versão nova com dados assim e  
   
 

### 00:14:59

   
**Guilherme Zangali:** aí  
**Eduardo Costa:** não validados.  
**Guilherme Zangali:** ele vai fazer um get novo e vai pegar o dado que é menos interessante do que o anterior.  
**Eduardo Costa:** É  
**Pedro Correia:** É  
**Eduardo Costa:** por  
**Pedro Correia:** por  
**Eduardo Costa:** isso  
**Pedro Correia:** isso  
**Eduardo Costa:** que realmente a gente precisa diferenciar assim, eh, os os sistemas eles precisam saber quando uma nova versão é gerada se ela veio da V1 ou da V2, porque se ela veio da V2 ele pode assumir. Você V o da V1, ele vai descartar inicialmente.  
**Guilherme Zangali:** E e a gente consegue criar algum label, por exemplo, a 18 tem um dado hot que é validado, vamos dizer que tem um nível de hierarquia forte, uma coisa assim. a gente consegue categorizar esse essa versão ou esse dado para essa versão e passar paraa frente essa informação, porque a gente alinha com eles, tipo, olha, se você pegar a próxima versão e ela não tiver esse label X, você considera a última que tem esse label X. A gente só para um bandade para eles conseguirem usar o dado que a gente vai coletar no app.  
**Pedro Correia:** assim, consegue de uma forma ruim, que é não colocando isso em pers colocando isso dentro de collection e collection sabendo qual que é a versão é validada. ou a versão correta, tipo, sei lá, lá em collection, eles definirem que a 18 é a correta ou é se validada e a partir dali é 19.  
   
 

### 00:16:17

   
**Guilherme Zangali:** Mas do lado deles e não do nosso.  
**Pedro Correia:** É. Aham. Então do nosso lado, acho que esse daí não seria assim, teria que ficar mexendo na V1, né? Então, não sei o quanto isso seja interessante. Eh, o só voltar meio passo ali, eu acho que vale a pena discutir qual que é o caso de USG, porque na minha interpretação os dados de collection deveriam estar dentro do MDM, tá? e não dele de person que o MDM ele são dados que a gente vai utilizar para n coisas, eh, tanto para eh recuperação e assim por diante.  
**Guilherme Zangali:** Uhum.  
**Pedro Correia:** O dado de person é o dado que o cliente vai informar e ele vai querer não interagir com esses dados. Eu penso que é uma é um customer facing  
**Guilherme Zangali:** Sim.  
**Pedro Correia:** dados ali.  
**Guilherme Zangali:** A gente falou com a Vivian, que é o terceiro, que é um dos pontos que eu tinha também, que eu já conecto. Eh, a gente conversou com a Vivian na sexta-feira para entender aquele fluxo de dados enriquecidos. Conclusão da história é exatamente esse ponto, Pedro. Eh, hoje Collections não usa o MDM para nada. eh, e deveria passar a usar o MDM como esse birô de consulta, que dentro do MDM  
   
 

### 00:17:36

   
**Pedro Correia:** M.  
**Guilherme Zangali:** teria um dado que seria o dado de person. Eh, então acho que amarrando as duas coisas, essa semana a gente tem um papo, eu já te coloquei nele na quarta-feira para falar sobre esses  
**Pedro Correia:** E  
**Guilherme Zangali:** esse enriquecimento e uso de dados com para collection usando o MDM, que ali a gente poderia colocar esse ponto. Já usando o MDM, a gente já coloca pra frente o dado coletado no app de uma forma transparente para que ou o MDM faça o tratamento, envie ou Collection cria as regras dentro deles para consumir dentro do MDM, não em person.  
**Pedro Correia:** eu acho que daí vale vale até pensar se não existe uma uma oportunidade a gente colocar dentro de um backofice de person coletando os dados de do MDM, entendi? Ter um de alguma forma o backof de de collections ser alimentado pelo MDM.  
**Guilherme Zangali:** É isso aí. É isso aí. Esse seria a fonte. É o birô interno. Consulta  
**Pedro Correia:** É.  
**Guilherme Zangali:** tudo aqui que aí tem tudo lá dentro. Persons, enriquecimento, dados de cadastros antigos, eh, para tirar essa inteligência do nosso lado, que aí já habilita tanto que os dados coletados no app nessa versão estejam lá dentro.  
   
 

### 00:18:47

   
**Guilherme Zangali:** Mesmo que na V1 eles conseguiriam coletar por alguma regra que a gente poderia criar junto com eles e habilita sair de uma frente de consumir direto de person. Então habilita tudo  
**Pedro Correia:** Sim,  
**Guilherme Zangali:** isso.  
**Pedro Correia:** só tem um ponto que eu acho que é válido saber. Eu acho que o o MDM é D mais um, tá? Então, teria que conversar um pouco com Data para entender como melhorar essa esse tempo de ingestão de dados.  
**Guilherme Zangali:** Sim, acho que por arquitetura é o que a gente tem falado, né? deveria não consumir de persons e consumir direto de uma fonte que já vai tratar e agregar esses dados, inclusive os de person.  
**Pedro Correia:** É porque assim, ó, vamos trazer um exemplo claro aqui. Então, a lá no Recupera, a Viven comprou uma base cobrança X e validou que é e ele possui o em vez de eh Henrique Luiz, o nome dele é Henrique Luiz de Carvalho Souza.  
**Guilherme Zangali:** Опа.  
**Pedro Correia:** Só que o Henrique não colocou os dois sobrenomes. Quando a gente for conversar com a pessoa, a gente conversaria com a pessoa o nome que ele foi recuperado ali por uma dessas bases. Eh, percebe que aqui já existe uma forma da gente um problema, a gente não pode utilizar o nome que o que o esse essa base trouxe pra gente.  
   
 

### 00:20:01

   
**Pedro Correia:** Tem que usar a  
**Guilherme Zangali:** Sim,  
**Pedro Correia:** o nome que o Henrique nos trouxe.  
**Guilherme Zangali:** sim. É isso aí. Acho que aí fica alguns pontos claros, outros não. Primeiro, eh, a nessas versões de person,  
**Pedro Correia:** Ja.  
**Guilherme Zangali:** acho que esse é um ponto que tá mais claro agora. O que me soa ainda pra gente discutir depois é as regras de validação, quantas delas ficam em person, quantas delas deveriam ficar no MDM, porque exatamente na senra aquele que você falou de chavear diferentes dados, como é que a gente vai hierarquizar e concatenar ele, se a gente vai fazer aqui ou se o MDM vai fazer essa inteligência já limpando dados eh errados e tal.  
**Pedro Correia:** O MDM já tem isso, tá?  
**Guilherme Zangali:** Então, mas a gente deveria fazer antes de passar para eles algum dado? A pessoa em si, eu  
**Pedro Correia:** Uhum.  
**Guilherme Zangali:** concateno aqui, passo paraa frente ou eles vão fazer tudo lá?  
**Pedro Correia:** Aí já não não sei se  
**Guilherme Zangali:** Acho que esse  
**Eduardo Costa:** É,  
**Guilherme Zangali:** é  
**Eduardo Costa:** eu  
**Guilherme Zangali:** um  
**Eduardo Costa:** acho que eu acho que Persons tem que ter inteligência também, porque não é sempre que a gente vai poder usar o MDM, porque eh quando a gente tiver falando de originação, né, e não portfólio, a gente não vai usar o MDM, vai ser uma base transacional.  
   
 

### 00:21:18

   
**Eduardo Costa:** E  
**Pedro Correia:** Sì.  
**Eduardo Costa:** e aí a ideia é que Person, ele eh  
**Guilherme Zangali:** a  
**Eduardo Costa:** tem  
**Guilherme Zangali:** coleta,  
**Eduardo Costa:** as validações,  
**Guilherme Zangali:** né?  
**Eduardo Costa:** eh, ele ele consiga eh de fato só ter dados consistentes e tudo mais. Então, talvez vai precisar ter uma certa redundância de validações, só que é importante, pelo menos isso tá alinhado, né? Eu sei que tem documentação lá do MDM sobre como eles validam os dados, como eles formatam, etc. E seria bom o person, o componente, ele também seguir o mesmo padrão, né? Acho que eh acho que vai precisar ter uns dois lados, sim.  
**Pedro Correia:** Aqui eu acho que vale até perguntar, chamar a Dani Luz. para discutir como esse caso  
**Guilherme Zangali:** Ela  
**Pedro Correia:** específico, se a gente for colocar no MDM. Por quê? Porque a injeção  
**Guilherme Zangali:** tava lá,  
**Pedro Correia:** de  
**Guilherme Zangali:** tá? Ela  
**Pedro Correia:** acabou.  
**Guilherme Zangali:** concorda com exatamente nisso que a gente concluiu na reunião. Deveria, esse caso de collection deveria passar pelo MDM porque eu tenho fontes de person enriquecidas.  
**Pedro Correia:** Bom, então é só um ponto, é que hoje eu não sei como que funciona em ingestão de dados dentro do MDM,  
   
 

### 00:22:19

   
**Guilherme Zangali:** Угуm.  
**Pedro Correia:** porque assim como se funciona assim, eles pegam, coletam tudo que é nome na Acreditas, nome, name assim por diante, full name, eh, mapeiam tudo e colocam do do campo name. Eh, só que ele fica olhando quais são os a base de dados. No caso recupera aí, que é o caso da da Vivian, eles compram uma base. Eh, lá eu não sei como que eles estão fazendo, se a gente tivesse uma base, onde que a gente poderia armazenar para que o MDM pudesse ler dessa base. Então, e esse daqui é,  
**Guilherme Zangali:** É  
**Pedro Correia:** acho que um ponto de discussão que eu não sei como faria.  
**Guilherme Zangali:** sim, a gente falou um pouco disso lá. Ele é um broker dentro do recupera, que atualiza o recupera só e fica fazendo gestão dentro da própria plataforma.  
**Eduardo Costa:** Oké,  
**Guilherme Zangali:** Aí falou um pouco ali ideia, falou um pouco de como deveria ser. Mas acho que tem, chegamos num ponto em comum que é o caso de uso de collection, passar pelo MDM. Isso já fala com esse questão de enriquecimento e fala com a questão de dados do app que a gente vai coletar. Aí quarta-feira vai ter um papo desse.  
   
 

### 00:23:24

   
**Guilherme Zangali:** Eh, coloquei aqui o Henrique e o Pedro Edu, se quiser participar, eu te coloco também.  
**Eduardo Costa:** Pode me colocar assim, por favor.  
**Guilherme Zangali:** Beleza. Só só para correndo aqui com o tempo. Tem um mais um que tá rolando umas trades já h um tempo. Eh, aquela velha questão dos dados de do lead returning, que são diferentes das duas dos dois leads e a gente acaba travando parte do processo do cliente. Eh, surgiram mais problemas desse no portal do parceiro semana passada. mesmo caso, clientes até um pouco mais bizarros, com nomes eh com CPFs diferentes pros mesmos dados de contato, que aí travou também. Eh, eu levantei esse ponto já umas duas semanas que a gente fez, eu, Edu, time de home, malvar, um monte de gente participou da trad. O que tá claro é que a gente tem dois impactos. Um é que é bem pequeno, que é descarte por dados inválidos, menor, mas o maior dele é é o descart por contato sem sucesso, que obviamente alguns dos dados passei paraa frente, o e-mail ele é válido, telefone ele é válido, mas não é mais do Guilherme. E isso tá impactando agora também o portual do parceiro, o que não era muito claro lá atrás, mas é mesma causa raiz.  
   
 

### 00:24:47

   
**Guilherme Zangali:** aqui é mais para trazer essa visibilidade. Eh, e aí nas conversas com as BUUS, a gente tá tentando priorizar esse quickin dos dois lados, tanto das BUUS, auto e home, quanto talvez tenha um ajuste e a não ser o tamanho disso em acquisition. Eh, não ireia por uma refação porque me parece um tema grande de dissociar lead de conta, a gente já tem falado. Eh, mas vale a gente avaliar o e tentar ver se vale a pena algum esforço quick win, só para resolver no sentido de ter os dados mais atualizados da pessoa chegando na BU, independente se o lead é de um ano atrás ou não, passar o dado mais atual. Eu não sei se isso já tá sendo discutido em conversion de alguma forma ou se estamos só em discovery e side job ainda. M.  
**Pedro Correia:** nem chegou lá em conversion sobre isso. Não, eu acho que não era uma dor tão tão grande assim.  
**Eduardo Costa:** É, eu acho que o que teve são as conversas, o canal ali que você abriu, etc. Eh, o Malvar ele parou, né, que ele é ali do time de BC para analisar, mas a gente ainda não tem uma solução, assim, a gente sabe do problema. Acho que poderia ter algumas ações assim um pouco tortas do tipo exibir contatos de duas fontes, etc., Mas a gente precisa ainda conversar para definir mesmo o que seria uma solução, até para ter uma ideia de esforço, né?  
   
 

### 00:26:20

   
**Eduardo Costa:** Porque eh acho que hoje o problema tá claro, mas a gente ainda não sabe exatamente como resolver, qual que seria a abordagem.  
**Guilherme Zangali:** Boa. Acho que vale a gente puxar um papo essa semana ou semana que vem, só para discutir dentro de casa ainda em conversion, eh, clarificar, acho que o problema para todo mundo, talvez ali discutir algumas possíveis soluções sem pensar  
**Pedro Correia:** Sim.  
**Guilherme Zangali:** em priorização ainda, só paraa gente não deixar o problema passar, porque Ver ele tá aparecendo nas sortinas de métricas e de alguma forma, por mais que não é domínio de user account ali, né, eh, de alguma forma é parte do contexto que a gente quer resolver, que Já tá, já tá mais claro aqui acontecendo.  
**Pedro Correia:** Eh, ô Gu, vamos puxar também uma conversa semana que vem eh sobre o que que é lead, que é cliente, essas coisas, pra gente passar a régua de uma vez por isso daí, cara, porque não aguento mais a gente ir voltar na mesma nesse mesmo assunto, cara.  
**Guilherme Zangali:** É, eu queria ver amanhã com a galera como é que vai ser a questão monográfica da semana que vem, que é se a gente vai fazer e tal ou se não,  
**Pedro Correia:** Cara,  
**Guilherme Zangali:** que  
**Pedro Correia:** vou  
**Guilherme Zangali:** para  
**Pedro Correia:** dar  
**Guilherme Zangali:** mim  
   
 

### 00:27:31

   
**Pedro Correia:** uma cobrada  
**Guilherme Zangali:** é um ponto,  
**Pedro Correia:** no Pedro lá, porque ele puxou isso daí, não trouxe ainda. E a gente tem três dias essa semana, cara, para resolver isso.  
**Guilherme Zangali:** é esse que acho que esse é o ponto principal paraa semana que vem, porque alinhando isso, esse monográfico com o Sérgio e tal, o próximo passo, depois a gente vai abrir várias conversas para refinar esses esses pontos chaves que a gente já tá discutindo de tipo esse.  
**Pedro Correia:** Tá, de todo modo, eu vou tentar uma agenda nossa ali de uma hora pra gente falar sobre e o que que é lead, o que que é e o que que é cliente, porque eu não aguento mais, cara,  
**Guilherme Zangali:** Vamos  
**Pedro Correia:** de  
**Guilherme Zangali:** usar,  
**Pedro Correia:** verdade.  
**Guilherme Zangali:** vamos  
**Pedro Correia:** Toda  
**Guilherme Zangali:** usar o  
**Pedro Correia:** reunião. Oi.  
**Guilherme Zangali:** Vamos usar o imperson na semana que vem para isso.  
**Pedro Correia:** É,  
**Guilherme Zangali:** separar  
**Pedro Correia:** não, mas  
**Guilherme Zangali:** uma aula.  
**Pedro Correia:** não aguento mais. Toda reunião a gente tem que voltar nesse assunto falar que que é cliente e cara, certo?  
**Eduardo Costa:** E eu acho que para esse time, esse contexto, é muito importante a gente ter isso definido, né? Porque vai ajudar em várias conversas e decisões.  
   
 

### 00:28:27

   
**Eduardo Costa:** Então,  
**Guilherme Zangali:** Sim.  
**Eduardo Costa:** talvez seja uma das coisas mais importantes assim, ter eh a visão objetiva do time, igual o Pedro falou, e ser esse time que vai determinar assim e levar essa bandeira sobre esses termos, o que é lead quando é cliente. Eh, realmente não tem o consenso assim. Acho que cada pessoa, cada área fala de um jeito e aí é difícil entender às vezes.  
**Guilherme Zangali:** Bom, só tentaria  
**Pedro Correia:** Eh,  
**Guilherme Zangali:** limitar bem a quantidade de pessoas dessa reunião, porque é um tema complexo, quanto mais gente, mais vai demorar para resolver.  
**Pedro Correia:** cara, o feedback que eu preciso dar para todo mundo. Dizer aí, cara, não aguento mais chegar numa reunião e ter pessoas que não estão por dentro do assunto ou p\*\*\*\*, cada vez pessoas novas assim, de verdade.  
**Guilherme Zangali:** É,  
**Pedro Correia:** Daí eu acho que a gente tem que começar a limitar um pouco,  
**Guilherme Zangali:** é isso aí. Senão a gente vai igual da da última vez acho que ajudou para clarificar, mas assim a gente gastou uma hora também se chegar no no ponto final.  
**Pedro Correia:** tá? Eu vou puxar uma agenda aqui, cara. Eu vou passar pela pela agenda de vocês, tá? Então, se ficar ruim vocês avisem, tá bom?  
   
 

### A transcrição foi encerrada após 00:30:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
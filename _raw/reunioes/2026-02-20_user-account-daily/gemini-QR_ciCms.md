# ð Observações  

 20 de fev. de 2026

## \[User Account\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://www.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjAyMjBUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit) 

Registros da reunião [Transcrição](?tab=t.8o7z0duc5q4u) 

  

### Resumo

Samuel Cezar Da Silva Chagas, Rudolfo Borges Oliveira e Thiago Kido discutiram atualizações de tarefas e revisões de código, incluindo a tarefa user 221 de Samuel Cezar Da Silva Chagas, a PR de Rudolfo Borges Oliveira em rascunho, e a tarefa 204 de Thiago Kido sobre o *endpoint* de recuperação de conta, que foi dada como obsoleta, sendo a tarefa 205 a ser continuada. A equipe debateu a nomenclatura do parâmetro *product* na chamada Trust, com Samuel Cezar Da Silva Chagas e Rudolfo Borges Oliveira sugerindo utilizar o *product app* existente em conjunto com o *channel web* para evitar a criação de um novo produto, ponto que Rudolfo Borges Oliveira se comprometeu a discutir com a equipe. Além disso, Rudolfo Borges Oliveira agendou uma reunião para readaptar a estrutura de trabalho e a esteira, e junto com Lucas Souza, discutiu a nova estrutura de *boards* e *daily* para User de ASS após as transições de tribos.

### Detalhes

  - **Atualizações de Tarefas e Revisões de Código (PRs)**: Samuel Cezar Da Silva Chagas informou que a tarefa user 221, que envolve a criação de estrutura de BFF para o *endpoint* de *trust* a fim de obter o *bio ID* para o componente de *front end*, foi enviada para Doni. Rudolfo Borges Oliveira mencionou que sua própria PR foi enviada para Mateus para revisão e está em rascunho (*draft*), e observou que a adaptação do repositório já foi concluída, embora a PR contenha muitos arquivos devido à consolidação de trabalhos anteriores ([00:00:00](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.owss9vujmo3n)). Thiago Kido mencionou que uma das suas tarefas em revisão, a 204, é referente ao *endpoint* de recuperação de conta, que chama o *trust* para obter dados biométricos e registra a tentativa de biometria ([00:01:27](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.qixtzcoarbv3)).
  - **Discussão sobre o Parâmetro 'Product' na Chamada Trust**: Samuel Cezar Da Silva Chagas levantou uma preocupação sobre o parâmetro *product* necessário na chamada para o Trust, que inicialmente seria chamado de *account recovery*, mas que a equipe de Trust precisa adicionar como um novo produto. Após conversar com Gabriel, eles concluíram que o *product* deve espelhar uma BU (Unidade de Negócio), sugerindo que *account recovery* fosse usado no parâmetro *workflow* e que o *product* talvez devesse ser renomeado para algo como *user account* ([00:02:14](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.rnteosuhuciz)). Rudolfo Borges Oliveira sugeriu usar o *product app* existente, que representa a BU do aplicativo, e alterar o *channel* para *web* ([00:03:26](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.bnk34btlkt68)).
  - **Definição da Nomenclatura Product/Channel**: Rudolfo Borges Oliveira confirmou que o *channel web* já existe e que usar o *product app* em conjunto com o *channel web* poderia identificar o fluxo da equipe, o que evitaria a necessidade de criar um novo *product* ([00:04:34](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.sspebbu9g3l9)). Rudolfo Borges Oliveira se comprometeu a discutir o ponto com a equipe e reforçar o acordo feito anteriormente com Michael, garantindo que o uso do *product app* é aceitável, apesar da mudança de pessoal ([00:06:01](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.mt5dlhmvnlkz)).
  - **Status da Tarefa 204 e 205**: Thiago Kido confirmou que a tarefa 204, que envolvia *web socket*, está obsoleta e será cancelada ([00:06:01](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.mt5dlhmvnlkz)). A tarefa 205, que envolve um carregamento (*loading*) que por trás envia os dados e fará chamadas para Deci e Crivo, é a que será continuada. Samuel Cezar Da Silva Chagas notou que a tarefa 205 inclui a nova tela com a barrinha decrescente, semelhante ao que é usado em benefício ([00:06:58](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.6w67cwojkrs0)).
  - **Readequação da Estrutura de Desenvolvimento e Nova Esteira**: Rudolfo Borges Oliveira mencionou que conversou com David sobre a estrutura de projetos e os *time-offs* e agendou uma reunião para segunda-feira para discutir e readaptar a melhor forma de trabalho, focada em *board*, desenvolvimento, e PRs. Rudolfo Borges Oliveira também informou que tem acompanhado as discussões sobre a nova esteira e marcará uma reunião na próxima semana para atualizar a equipe sobre a estrutura e o que caberá à equipe de User de ASS ([00:08:00](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.tw9il6n5ivqj)).
  - **Nova Estrutura de Boards e Daily**: Lucas Souza perguntou se haverá um novo *board* para User de ASS após as transições e unificações de tribos, como Auto e Home. Rudolfo Borges Oliveira esclareceu que haverá um *board* macro para representar as atividades da nova esteira, que será desdobrado nos *boards* dos times, e que eles provavelmente manterão o *board* atual para suas atividades ([00:09:09](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.qgcugo8erew9)). Lucas Souza notou que o *board* em questão é o de *core components*, que servirá como macro, com os *boards* individuais vinculados a eles, e que provavelmente haverá uma *daily* baseada neste *board* macro ([00:10:22](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.skqpnjlduoeu)).
  - **Agendas Futuras e Participação**: Lucas Souza e Erika Miwa Takahama notaram que há agendas importantes, como um alinhamento de *core components* na parte da tarde e o *kickoff* da nova esteira de Auto na segunda-feira. Lucas Souza mencionou que adicionaria Erika Miwa Takahama e Rudolfo Borges Oliveira como opcionais no alinhamento de *core components*. Eles concordaram em se encontrar mais tarde na agenda com Edu ([00:11:13](https://docs.google.com/document/d/1EJATIYHBA6tXWxIoCbL6_ou6irvPDlCQiAqQR_ciCms/edit?ouid=108913238464406425154#heading=h.m7mstn26gnua)).

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira discutirá com a equipe a criação de um novo produto ou a manutenção do uso de "app" na chamada para Trust, e trará o feedback para o grupo.
  - Thiago Kido cancelará a tarefa 204 e puxará a tarefa 205 (nova de loading) para trabalho.
  - Rudolfo Borges Oliveira marcará uma call na próxima semana para repassar as informações sobre a nova esteira para a equipe.
  - Lucas Souza colocará Erika Miwa Takahama e Rudolfo Borges Oliveira como opcionais na agenda de "Alinhamento core components".

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gnLWPWjzko75L7XsX1qDDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de fev. de 2026

## \[User Account\] Daily - Transcrição

### 00:00:00

   
**Samuel Cezar Da Silva Chagas:** Primeira que eu mandei paraa Doni ontem a essa tarefa user 221, que é criação ali da estrutura e para bater no end point ali, a estrutura de BFF para bater no end point de trust para obter o bio ID ali que a gente vai precisar na pro componente de front end. Temos duas também em code review, né, que foram recentemente atualizadas.  
**Rudolfo Borges Oliveira:** Bom,  
**Samuel Cezar Da Silva Chagas:** Rodolfo.  
**Rudolfo Borges Oliveira:** a minha, a minha eu mandei hoje ali pro Mateus, agora de manhã já peguei até, eu fiz um um ontem ali, vi que a tua já tava lá da parte de geometria, já peguei também, já mandei pro componente novo. Aí eu mandei ali para ele para ele dar uma olhada, né?  
**Samuel Cezar Da Silva Chagas:** M.  
**Rudolfo Borges Oliveira:** né? Tá como draft ainda lá lá no repositório, mas assim que ele dá um um OK ali, acho que só para não contar tempo e a PR tá bastante tempo aberto, eu coloquei como draft, mas a partir que ele quando ele finalizar ali a per a gente já manda tudo para para review. Acho que a adaptação de repo já foi toda já.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
   
 

### 00:01:27

   
**Rudolfo Borges Oliveira:** Se tiver algum ponto ali adicionar aquele acabar adicionando ali na nos comentários. Mas fora isso já foi tudo já.  
**Samuel Cezar Da Silva Chagas:** OK. Deve ter ficado gigante essa perra,  
**Rudolfo Borges Oliveira:** Acho que é a última vez que eu vi.  
**Samuel Cezar Da Silva Chagas:** hein?  
**Rudolfo Borges Oliveira:** Tem 64, 68 arquivos, cara, porque eu peguei tudo que vocês fizeram e fui jogando,  
**Thiago Kido:** Ah,  
**Rudolfo Borges Oliveira:** né?  
**Thiago Kido:** pouquinho, pouquinho.  
**Rudolfo Borges Oliveira:** Exato.  
**Samuel Cezar Da Silva Chagas:** Ah.  
**Rudolfo Borges Oliveira:** É todo mérito de vocês ali. Eu só fui só jogando, tive que adaptar t script, eh, adaptar a parte do do Vit também para poder buildar dentro do mundo rep, mas fora isso foi só que vocês fizeram. Fui levando, não adaptei nada do de código que foi feito. Como é que tá só f levando?  
**Samuel Cezar Da Silva Chagas:** Hum, tem uma do Kid ali também que acho que você jogou ali agora,  
**Thiago Kido:** Ah, é verdade. Tem a minha. Essa daí é aquele é o end point que vai fazer a recuperação de conta,  
**Samuel Cezar Da Silva Chagas:** né?  
   
 

### 00:02:14

   
**Thiago Kido:** né? Então é aquele que vai chamar trust para pegar os dados da biometria,  
**Rudolfo Borges Oliveira:** Вот.  
**Thiago Kido:** vai fazer um registro de tentativa de biometria lá no count recovery e vai mandar os dados para fazer a recuperação de conta.  
**Samuel Cezar Da Silva Chagas:** Beleza. Bom, antes de tirar o filtro aqui, eu queria até comentar, Rodolfo, com com você. Eu se o Henrique tivesse entrado também. Essa tarefa minha que eu movi para don, eh, na chamada que a gente faz para Trust ali para trazer o Bid, eh, a gente precisa passar como um dos parâmetros, um parâmetro chamado product, que a gente tá passando como a gente tinha, na verdade, inicialmente, né, planejado de passar como account recovery. Aí o Kid trouxe ontem para mim que Trust precisa acrescentar esse product novo lá do lado deles. eles não têm esse prod lá. Então,  
**Thiago Kido:** M.  
**Samuel Cezar Da Silva Chagas:** ah, eu conversei com o Gabriel ontem e aí comentando com ele ali,  
**Thiago Kido:** Não.  
**Samuel Cezar Da Silva Chagas:** eh, eu e ele chegamos à conclusão de que esse producte meio que espelharia, ele é usado lá para espelhar uma BU.  
   
 

### 00:03:26

   
**Samuel Cezar Da Silva Chagas:** Então, a gente achou meio estranho o product ficar com o nome de Account recover.  
**Rudolfo Borges Oliveira:** S  
**Samuel Cezar Da Silva Chagas:** chegamos à conclusão de que seria melhor bolarmos um outro nome, talvez, e account recovery ficar no parâmetro workflow ali, sabe? E aí, eh, enfim, eh, ficou pré-definido. Minha PR foi com product eh, com o nome com o nome de user account. Não sei se ficou o melhor ali, então eu queria até trazer isso para vocês, porque se a gente precisar de um outro nome aí nas próximas PRs a gente só ajusta essa nomenclatura ali, sabe? O Kido trouxe um ponto ali ontem também bem válido, que a gente passando esse product, isso reflete o nome da nossa squad e esses nomes mudam constantemente, né? Pode ser que daqui um tempo nem se chame mais user account e esse nome fique meio perdido ali no fluxo,  
**Rudolfo Borges Oliveira:** É, sim, eu coloquei aqui no no chat o que como está hoje no app,  
**Samuel Cezar Da Silva Chagas:** né?  
**Rudolfo Borges Oliveira:** né? lá no app chama o o product app, que acho que representa de fato a BU ali de app, né?  
   
 

### 00:04:34

   
**Samuel Cezar Da Silva Chagas:** Mhm.  
**Rudolfo Borges Oliveira:** Eh, sei, talvez a gente faz sentido a gente reaproveitar esse essa  
**Samuel Cezar Da Silva Chagas:** Угу.  
**Rudolfo Borges Oliveira:** configuração da forma como ela tá, porque daí a gente só muda o channel, né? seria web até a gente entender ali com o pessoal se faz sentido criar de fato uma outra ou não, porque o app eu entendo que é o aplicativo,  
**Samuel Cezar Da Silva Chagas:** Так.  
**Rudolfo Borges Oliveira:** mas não deixa de ter o o o app web também não deixa de ser um app, né? Eh,  
**Samuel Cezar Da Silva Chagas:** Угу.  
**Rudolfo Borges Oliveira:** o front web front web não deixa de ser um app dá. Eu eu vou eu vou entrar na dele daqui a pouco. Eu levo esse ponto ali para discutir se faz sentido criar um outro. A gente mantém usando ali o app mesmo. Mas hoje tá assim lá em no  
**Samuel Cezar Da Silva Chagas:** Beleza. É porque às vezes a gente realmente poderia continuar usando o app e mudando o channel para pra web ali.  
**Rudolfo Borges Oliveira:** mob.  
**Samuel Cezar Da Silva Chagas:** Eu não sei se eles já t esse channel web cadastrado lá dentro.  
**Rudolfo Borges Oliveira:** Tem tem web já.  
   
 

### 00:05:31

   
**Samuel Cezar Da Silva Chagas:** Tem. Ah,  
**Rudolfo Borges Oliveira:** Isso.  
**Samuel Cezar Da Silva Chagas:** beleza. É,  
**Rudolfo Borges Oliveira:** Aí é só mudar o gên.  
**Samuel Cezar Da Silva Chagas:** seria boa, boa,  
**Thiago Kido:** Não, mas mas você já tá mandando o channel como web,  
**Samuel Cezar Da Silva Chagas:** boa.  
**Rudolfo Borges Oliveira:** Isso  
**Thiago Kido:** né,  
**Samuel Cezar Da Silva Chagas:** Já estamos,  
**Thiago Kido:** Samuel?  
**Samuel Cezar Da Silva Chagas:** mas não cheguei a conferir se de fato eles já tinham isso lá dentro,  
**Thiago Kido:** Eu acho que tem o o He.  
**Samuel Cezar Da Silva Chagas:** tá? Mas eu já tenho,  
**Rudolfo Borges Oliveira:** tem que  
**Samuel Cezar Da Silva Chagas:** né? Beleza.  
**Rudolfo Borges Oliveira:** tem.  
**Samuel Cezar Da Silva Chagas:** É, seria uma uma boa, porque se a gente precisar criar de fato um producto, aí o Gabriel falou que provavelmente a gente precisaria abrir um card para eles lá e tal,  
**Rudolfo Borges Oliveira:** Eu vejo,  
**Samuel Cezar Da Silva Chagas:** levar. Aí você puder ver isso lá. Mas acho que acho que o app product app container web já dá para identificar que é um  
   
 

### 00:06:01

   
**Rudolfo Borges Oliveira:** eu faço essa ponte.  
**Samuel Cezar Da Silva Chagas:** fluxo nosso, né? Para mim já fica parece fica bom.  
**Rudolfo Borges Oliveira:** É, esse acordo eu tinha feito com o Michael no passado, foi ele que me passou inclusive esse esse payload ali.  
**Samuel Cezar Da Silva Chagas:** Uhum.  
**Rudolfo Borges Oliveira:** E e ele tinha definido ali o uso do app, mas como o Michael saiu, eu vou reforçar esse ponto lá e aí trago para vocês. Mas eu não vejo problema,  
**Samuel Cezar Da Silva Chagas:** Tranquilo.  
**Rudolfo Borges Oliveira:** não vejo o problema. seguir usando, mas só pra gente para tomar pego mesmo.  
**Samuel Cezar Da Silva Chagas:** Beleza. Era só isso que eu queria.  
**Rudolfo Borges Oliveira:** Eu vou te mandar aqui no no slack para não  
**Samuel Cezar Da Silva Chagas:** Eh, tá.  
**Rudolfo Borges Oliveira:** perder.  
**Samuel Cezar Da Silva Chagas:** Ah, deixa eu tirar os filtros aqui. Bom, acho que era isso de atualizações recentes,  
**Thiago Kido:** Deixa perguntar uma coisa para vocês.  
**Samuel Cezar Da Silva Chagas:** não sei.  
**Thiago Kido:** Eh, essa minha que tá flegada ali, a 204, ela é aquela que a gente tinha previsto para ter o web socket, mas essa aí ela em tese morreu, né, no último refinamento que a gente conversou.  
   
 

### 00:06:58

   
**Thiago Kido:** Eu vou cancelar ela. E aquela nova de loading, ela seria a 205 que tá ali, né? Porque ela é um load, mas por trás ela tá mandando o envio lá dos dados, né? Eu tô viajando. É isso, né?  
**Rudolfo Borges Oliveira:** É isso mesmo.  
**Thiago Kido:** Tá.  
**Rudolfo Borges Oliveira:** É isso mesmo.  
**Thiago Kido:** Eu vou puxar a 205 ali, então, e cancelar essa 204.  
**Rudolfo Borges Oliveira:** Ela que vai chamar a Deci, né? E e o crivo, etc., né?  
**Thiago Kido:** Isso  
**Rudolfo Borges Oliveira:** Beleza.  
**Samuel Cezar Da Silva Chagas:** E é ela que tem aquela telinha nova que a Érica trouxe, né, com aquele decrescente, aquela barrinha decrescente ali, né?  
**Thiago Kido:** é lá mesmo.  
**Rudolfo Borges Oliveira:** Semelhante a benefício. Beleza.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Rudolfo Borges Oliveira:** Bom, eh, tem uns pontos. Sei se tem mais algum card, alguma coisa de card.  
**Samuel Cezar Da Silva Chagas:** Minha parte não  
**Rudolfo Borges Oliveira:** Eu tenho um, eu tenho um ponto.  
**Samuel Cezar Da Silva Chagas:** S.  
**Rudolfo Borges Oliveira:** Ontem eu tava conversando com David sobre a estrutura aqui, sobre os time de projetos que nós fizemos a Link P4, etc.  
   
 

### 00:08:00

   
**Rudolfo Borges Oliveira:** Aí ele trouxe ali umas umas ideias de como ele os faz o dia a dia ali mesmo do outro time dele e tal, foi isso que ele fazia por lá, etc. Aí eu marquei uma call na segunda-feira pra gente conversar ali e de compartilhar as experiências. Aí Kid também já compartilhou algumas coisas também. a gente readaptar agora, né, que tá mudando toda a estrutura, a gente readaptar agora e eh pra gente seguir a melhor forma de trabalho. Aí eu marquei só para dev, mas seria mais ali board, desenvolvimento, perra, essas coisas. Eu coloquei o Samuel, não coloquei o opcional, não sei se se quiser entrar, fica à vontade.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Rudolfo Borges Oliveira:** E eu conversei ontem com o Henrique também, eu tenho ficado um pouco ausente aí, eu tenho acompanhado as agendas ali de da Nova Esteira, muita discussão acontecendo por lá. E aí eu vou marcar na semana que vem um call pra gente passar para vocês ali o que tá acontecendo, tá sendo discutido, estrutura que tá sendo montada, o o que é que o que é que vai acabar caindo aqui pra gente em user de ASS. Aí semana que vou segunda-feira tá bem puxado, só encontrei essa agenda ali de 12 até 12:30, mas terça-feira eu consigo um espaço maior e a gente marca para poder apresentar vocês.  
   
 

### 00:09:09

   
**Rudolfo Borges Oliveira:** Aí o David também sugeriu colocar vocês nessa agenda. Agenda não é minimha, agenda quem tá puxando a agenda é o Renan, mas o momento ele vai colocar todo mundo ali. Acho que é mais para poder definir arquiteturas pelos primeiros passos. Depois que tiver todo meio que definido, eles eles que vai colocar todo mundo nessa agenda. É, mas tem acontecido diariamente para tipo todo dia ou 10:30 ou 2 horas tá acontecendo na agenda ali para discutir essa nova arquitetura. Então, acho que depois que tiver tudo fechado, eles vão adicionar todo mundo. Так.  
**Lucas Souza:** Ô, ô, Rodolfo,  
**Samuel Cezar Da Silva Chagas:** ب  
**Lucas Souza:** você sabe se a gente vai ter um um novo board? Eu vi que a teve algumas transições, unificou tribo de alto, unificou tribo de home. Eh, aqui pra gente de de Zeness vai ter board novo  
**Rudolfo Borges Oliveira:** Cara,  
**Lucas Souza:** também.  
**Rudolfo Borges Oliveira:** o board não, ele vai ter um board para poder representar as atividades de da nova esteira, né? Mapear as atividades da nova esteira, eu acho que de forma macro, que é isso vai depois acabar eh desdobrado ali dentro dos bordes dos times, né?  
   
 

### 00:10:22

   
**Rudolfo Borges Oliveira:** Eh, vai ter daily também. Então, esse grupo que tá rolando ali, acho que vai ter uma daily para poder meio que atualizar todo mundo com relação aos andamentos, atividades dentro de cada time. Mas eu não sei se a gente vai, acho que a gente mantém o mesmo gold, acho que a gente não vai ter nenhum tipo de alteração,  
**Lucas Souza:** Hum. Na verdade,  
**Rudolfo Borges Oliveira:** não.  
**Lucas Souza:** eu acho que a gente agora, eu abri uma apresentação aqui, eu acho que a gente vai usar o o board de core components, né?  
**Rudolfo Borges Oliveira:** Ah, acho que esse board é o macro, pelo que eu entendi.  
**Lucas Souza:** É o macro.  
**Rudolfo Borges Oliveira:** Isso é exato.  
**Lucas Souza:** Ah, entendi.  
**Rudolfo Borges Oliveira:** Eu tinha entendido isso.  
**Lucas Souza:** Aí vai tá vinculado cada um dos bords.  
**Rudolfo Borges Oliveira:** Exatamente. Exatamente. Então eu tinha entendido dessa forma.  
**Lucas Souza:** Entendi.  
**Rudolfo Borges Oliveira:** A gente teria o nosso bol aqui com as nossas atividades, teria esse bold macro ali para poder representar ali as atividades do da nova esteira. E acho que a daily que vai acontecer ali vai ser em cima desse board ali de  
**Lucas Souza:** Boa.  
**Rudolfo Borges Oliveira:** corons. Aí eu não sei quem é que vai participar também dessa daily.  
   
 

### 00:11:13

   
**Lucas Souza:** Beleza.  
**Rudolfo Borges Oliveira:** Eh, comentaram isso ontem, mas tá tudo muito aberto ainda, tá?  
**Lucas Souza:** É, eu vi.  
**Rudolfo Borges Oliveira:** muita discussão acontecendo.  
**Lucas Souza:** Vai, vai rolar uma vai rolar uma agenda hoje à tarde, se eu não me engano, de auto, né? De kickof. É hoje não. Alinhamento core components. Agora tarde. E segunda que cof é segunda-feira que cof de nova esteira de alta.  
**Rudolfo Borges Oliveira:** Exato.  
**Erika Miwa Takahama:** Alinamento de core components, ele é só de produto ou é todo mundo?  
**Lucas Souza:** Deixa eu ver aqui quem é que tá.  
**Rudolfo Borges Oliveira:** Esse eu não tô não. Acho que é só produto.  
**Erika Miwa Takahama:** É, eu também não tô. Ah, tá beleza.  
**Lucas Souza:** É, acho que é parece. Ã, é, se bem que o Raul tá aqui, tem engenharia também. Gente, eu vou colocar vocês dois como opcional aqui.  
**Erika Miwa Takahama:** Beleza.  
**Lucas Souza:** Acho que é importante.  
**Rudolfo Borges Oliveira:** também partiu.  
**Lucas Souza:** Beleza, então a gente se encontra mais tarde, né, no na agenda de assets no Edu. Uhum.  
**Thiago Kido:** Eu ô David, fica  
**David Alves Pereira:** Opa, beleza.  
**Thiago Kido:** aí.  
**David Alves Pereira:** Tá, tá transcrevendo aqui. Você quer parar?  
**Thiago Kido:** Ah, é, acho que a gente pode  
**David Alves Pereira:** Vamos lá.  
   
 

### A transcrição foi encerrada após 00:12:50

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
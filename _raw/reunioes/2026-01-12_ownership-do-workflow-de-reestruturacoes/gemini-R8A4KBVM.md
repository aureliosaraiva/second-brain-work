# ð Observações  

 12 de jan. de 2026

## Ownership do Workflow de Reestruturações

Convidados [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Ownership do Workflow de Reestruturações](https://www.google.com/calendar/event?eid=NnBwNHM3NHY4NGdpZ3JzdmpkM2k4aTViMW8gYW5kcmUucGF6QGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.or6mfzwfh5kr) 

  

### Resumo

André Paz, Alexandre Santos, Douglas Oliveira Apolinario, e Manoel Jose De Freitas Neto discutiram o desenho do workflow de reestruturações, concordando que o componente de reestruturação deve residir em Collections, orquestrando as regras, políticas e cálculos, enquanto a aplicação da reestruturação se daria em LOAN, com a premissa de que a unificação para a Plataforma Central (CP) seja concluída. Também foi discutida a necessidade de um design mais seguro para evitar alterações não autorizadas em APIs de LOAN e a delimitação do escopo das tribes, levantando o questionamento se uma tribe deve focar apenas em clientes inadimplentes. Alexandre Santos informou sobre a mudança da posição de especialista em configuração do "recupera" para o time de Collections, visando mais governança e clareza nos processos.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Desenho do Workflow de Reestruturações** André Paz iniciou a discussão sobre o workflow de reestruturações e o dilema sobre a posse desse domínio, sugerindo que o componente de reestruturações seja separado do domínio de empréstimos (LOAN). Ele apresentou dois possíveis desenhos: o primeiro colocaria o workflow sob o escopo de Collections, considerando que este é o principal usuário, mas sendo um componente *cross* com integração com outras Bius, e o segundo o colocaria no escopo de LOAN como parte da plataforma, sendo Collections um consumidor do serviço, como as outras Bius. Alexandre Santos concordou com a ideia de unificar a plataforma de cobrança e que faria sentido seguir o primeiro caminho, onde o componente de reestruturação ficaria sob a responsabilidade de Collections, enquanto a aplicação da reestruturação seria em LOAN ([00:03:00](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.mst7ytegy5zc)).
  - **Segurança e Delimitação de Escopo de Tribes** O grupo concordou sobre a necessidade de um design mais seguro para evitar que qualquer pessoa possa atualizar uma API de LOAN e alterar a estrutura de um contrato. André Paz levantou a questão da delimitação do escopo das tribes, mencionando que a divisão de Collections para atender inadimplentes criou um problema de engenharia, pois *features* e ajustes precisam ser disponibilizados tanto para clientes adimplentes quanto para inadimplentes, o que impacta dois *fronts* diferentes ([00:04:17](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.6wf68yoyaqa1)). Ele questionou se faria sentido uma *tribe* com ferramentas dedicadas apenas para inadimplentes ou se ela deveria ter uma visão mais ampla de atendimento ao cliente. Manoel Jose De Freitas Neto destacou a dor anterior da falta de controle sobre o *recupera* e a dicotomia de não poder evoluir o *green care* por causa da necessidade de manter as coisas equiparadas ([00:06:58](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.pputjcdio59p)).
  - **Experiência com Atendimento a Clientes Inadimplentes e Governança do Recupera** Alexandre Santos expressou que, devido ao seu foco atual em clientes inadimplentes, não sente a dor de ter dois *fronts*, mas concorda que não faz sentido ter duas formas diferentes de fazer as coisas dependendo do status do cliente ([00:08:17](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.bf6kkezad2is)). Alexandre Santos compartilhou uma decisão recente de negócio que moveu a posição de especialista em configuração do *recupera* (que era ocupada pelo Zapata) para o time de Collections, visando mais governança e clareza sobre o que acontece na plataforma, incluindo a necessidade de um processo com *ticket* para mudanças de configuração ([00:09:45](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.439jmmbunlbt)). Manoel Jose De Freitas Neto e André Paz viram essa mudança como positiva para acabar com a "guerra" entre engenharia e a pessoa que configurava, embora isso traga um *overhead* de gestão ([00:10:51](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.3j1qs7bt894h)).
  - **Unificação para CP e Priorização de Reestruturação** Douglas Oliveira Apolinario expressou preocupação sobre múltiplos serviços para fazer a mesma integração com o *recupera* caso a reestruturação ficasse com Collections, mas Alexandre Santos afirmou que a premissa da iniciativa é unificar tudo na Plataforma Central (CP) ([00:13:12](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.6h45dhrs35z5)). No entanto, Douglas Oliveira Apolinario e Alexandre Santos notaram que o tema de reestruturação ainda não tem priorização, embora haja priorização para a unificação das coisas para o CP. André Paz informou que a reestruturação está no campo da aprovação e a ideia é pacificar os pontos não resolvidos para apresentar ao Sérgio no próximo *in-person*, com o objetivo de tocar essas iniciativas de fevereiro em diante, escalando para o Q2 ([00:14:21](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.otyz4txmw1iu)).
  - **Situação Atual da Plataforma Central (CP) e Orquestração do Workflow** Manoel Jose De Freitas Neto perguntou sobre o que já está na CP, e Alexandre Santos respondeu que atualmente estão apenas os produtos consignado e auto, com o consignado legado ainda no NPI, e outros produtos espalhados, mostrando a dificuldade em unificar as plataformas ([00:16:46](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.m0ws00gvpw04)). André Paz enfatizou que o problema é que, mesmo com um plano de engenharia, o Produto exige implementações urgentes que acabam indo para o lugar errado ([00:17:49](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.iwmzd0d6tmge)). Sobre o *workflow* de reestruturação, André Paz esclareceu que o desenho propõe eliminar o Loan Restructuring, abrindo um *update* direto em LOAN e movendo a orquestração do *workflow* de reestruturação para o componente de Collections ([00:18:48](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.reul0usvp9se)).
  - **Decisão e Orquestração de Regras de Reestruturação** Alexandre Santos detalhou que o componente de reestruturação em Collections orquestraria as regras e políticas (como o que pode ou não reestruturar) e o cálculo (indo para *pricing*), e então aplicaria a proposta via *endpoint* em LOAN ([00:19:59](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.iv8wgpawwjaf)). André Paz adicionou que o *workflow* deve decidir se a renegociação ocorre no mesmo contrato ou se cria um contrato novo, o que requer bater em "Funding Eligibility" para tomar a decisão final ([00:21:15](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.axphex8lkyzs)). André Paz expressou sua preocupação com a tendência de misturar políticas de fundo e de crédito, que são distintas e deveriam residir em locais separados. Por fim, Alexandre Santos sugeriu fechar com a decisão de que o componente de reestruturação ficará em Collections, com a premissa de que a migração para o CP será concluída, e André Paz se comprometeu a preparar desenhos para a próxima reunião para uma discussão mais direcionada ([00:22:38](https://docs.google.com/document/d/1g7O9aN_1GL07pC5bKvUX-Fw6N2kwDPMGbLAR8A4KBVM/edit?ouid=108913238464406425154#heading=h.bjcn3nf5zcic)).

### Próximas etapas sugeridas

  - Alexandre Santos irá fechar o plano e colocar em prática a aceleração do tema de unificar as coisas na CP para que a galera comece a puxar e centralizar.
  - André Paz irá marcar uma reunião na quarta-feira no mesmo horário para continuar a discussão sobre a delimitação do escopo das tribes.
  - André Paz irá gerar desenhos da discussão para apresentar a Aurélio e Nalu até a próxima reunião de quarta-feira, visando uma solução mais direcionada.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=h25PtgxkVwiBPItd7dJODxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 12 de jan. de 2026

## Ownership do Workflow de Reestruturações - Transcrição

### 00:00:00

   
**André Paz:** Boa, esqueci de de ligar o coisa. Eh, e aí o que que acontece? O, hoje a gente já tem isso desenhado, mas com certas peculiaridades ali, certas nuances, a gente tem o workflow para fazer a mudança de contrato separado do do domínio de de LOAN, de gestão do empréstimo. Teoricamente deveria existir, mas não é tão simples e tão fácil assim por questões ali de de como a a engenharia da coisa foi montada,  
**Manoel Jose De Freitas Neto:** Não.  
**André Paz:** mas a gente tem, eu vejo dois cenários e eu de fato não sei qual dos dois é o é o é o correto. Eu acho que o mais importante, na verdade, é a gente pacificar a discussão sobre quem quem é dono do quê, certo? Porque assim, a gente tem dois possíveis desenhos. O desenho um é, a gente já tem o workflow separado. A gente pode entender que o workflow de reestruturações como uma questão mais ampla tá dentro do escopo de collections por uma questão de que collections provavelmente é o hard user, o maior usuário desse contexto. Aí a gente tem na verdade um componente ali que ele acaba sendo cross porque a gente desenhou de uma forma que as BIOS vão ter que se integrar com ele também, mas a gente olharia para isso como o workflow das reestruturações, ele é principalmente seja do da tribe que cuida da inadimplência ou seja da tribe que cuida do atendimento do cliente.  
   
 

### 00:01:39

   
**Alexandre Santos:** M.  
**André Paz:** Eu entendo que essa seria a visão pra gente mandar o componente para ficar no escopo de collections, certo? E aí o desenho é muito simples, eh, a gente tem um workflow todo controlado que eventualmente tga um update no LOAN. E aí a gente só precisa arrumar isso porque na API de Loan hoje não existe essa essa abertura direta de você dar o update no no longe. dá uma mascarada ali em como é que essa coisa funciona por fins ali, né, proteção ali e tal do do dos dados, mas aí a gente ajeita isso e entende que a gestão do empréstimo ela fica num nível um pouco mais low ou workflow de regras para se vai ter um update no empréstimo ou se, por exemplo, a gente vai criar um empréstimo novo, fica uma coisa do escopo do componente de restiturações que pode ficar com collections, eu não vejo grandes problemas. nisso, certo? Na outra visão, a gente olharia para o workflow de alteração, reestruturação e modificação das dívidas como parte da plataforma como um todo. E aí a gente colocaria isso no escopo de LAN mesmo, como tá hoje. Só que hoje tá só o de alterações contratuais. E aí a gente vai ter que trazer isso para uma uma visão mais ampla em que a gente engloba alteração contratual.  
   
 

### 00:03:00

   
**André Paz:** reestruturação, top pá p pa pá, a coisa toda ali como parte da plataforma e collections como consumidora do serviço,  
**Manoel Jose De Freitas Neto:** M.  
**André Paz:** assim como as outras bius. Eu acho que os dois desenhos funcionam, certo? Eh, aí o que que é que que é o ponto? a gente precisa realmente entender como é que a gente conversa e pacifica a discussão sobre a delimitação do escopo das tribes.  
**Alexandre Santos:** Eu tô pensando em como falar o que tá,  
**André Paz:** Que que vocês acham?  
**Alexandre Santos:** eu tô pensando em como falar o que tá na minha cabeça, mas eu concordo. E aí até em algumas conversas já ouvi essa essa questão do de escope da gente trazer os adimplentes para collections em algum momento. Eu acho que isso faz parte ali da unificação da plataforma de cobrança. E aí eu acho que faria sentido ir pelo primeiro caminho ali, que é o componente de o componente que faz a mecânica de de reestruturação ali ser de responsabilidade de collections e a aplicação da reestruturação ser em low. A gente pode até usar um pouco do que a gente usou ali em no consignado com BSP, que é tipo pra gente reestruturar, a gente vai ter que rodar políticas lá. E aí na hora de efetuar a estruturação,  
**André Paz:** M.  
   
 

### 00:04:17

   
**Alexandre Santos:** que é chamar Luan para falar executa, talvez a gente ter que passar qual que foi a política que aprovou toda aquela mudança e tal. para ter um uma questão de segurança ali. Eh, Eh,  
**André Paz:** É, eu entendo também. A gente precisa de um design mais seguro do que simplesmente qualquer um pode vir aqui e mandar um update numa API e trocar uma estrutura de um contrato.  
**Alexandre Santos:** Exato.  
**André Paz:** Eh, e precisaria, mas é exatamente assim. Eu acho que essa separação ela é totalmente viável e ela nem chega a ser muito complexa, certo? Eh, não, não acho que vai tá aí o problema.  
**Alexandre Santos:** Ja.  
**André Paz:** E o lance da do escopo da tribe também tem um pouco ali de cutucão meu nessa história. Eu tenho, eu lembro porque do desenho dá para dá pra gente falar rapidamente sobre ele. O que que é o grande problema? Quando a gente dividiu e colocou collections como uma tribe para atendimento dos nin plantes, a gente não olhou tanto assim pro ponto de vista de engenharia. Essa é uma visão que ela ela faz mais sentido quando a gente olha pros esforços e pros movimentos que a gente tem que fazer em engenharia do que especificamente no negócio. Eu acho que por isso, inclusive que tem conflito e você conversa com um, com o outro, cada um tem uma visão diferente, certo?  
   
 

### 00:05:28

   
**André Paz:** Porque do ponto de vista de engenharia, o que que acontece? tudo que a gente desenvolve em FINOPS, né, nossa plataforma, então ali hoje de de gestão dos empréstimos ali, de features ali, de alterações, tudo que a gente mexe nesse workflow de reestruturações, eh, dentre outras coisas, ele tem um problema que é o seguinte: tudo aquilo acaba tendo que ser disponibilizado tanto para clientes adimplentes quanto inadimplentes. Existem algumas separações, existe um conjunto de regras e que que diverge para adimplentes e para inadimplentes, mas a bem da verdade as coisas elas são usadas tanto para quem tá atrasado quanto para quem tá adimplente. A questão é algumas delas às vezes elas elas elas recebem regras especiais. Na maior parte das vezes, inclusive eu entendo que as regras para inadimplentes são mais elaboradas do que as para adimplentes, certo? Mas para todos os efeitos, o conjunto de regras de utilização das fits são diferentes. E aí, como a gente tem um fronte dedicado só para inadentes, a gente fica com problema que é o seguinte, toda vez que nasce uma feature nova, que a gente vai fazer um ajuste numa feature, a gente tem que impactar dois front. a gente precisa de uma iniciativa para impactar o fronte que vai estar disponível para atender aos inadines e uma outra iniciativa para impactar o fonte que vai estar disponível para atender os inadins.  
   
 

### 00:06:58

   
**André Paz:** E a gente ainda tem um grande dilema que é o seguinte, a maioria das vezes a operação de inadins, quando não tem a feature vai lá no front de adines e faz o trabalho lá sem as devidas restrições muitas vezes e causando inclusive outros problemas. O fato de terem dois front esse controle de permissão bem centralizado ainda provoca esse outro efeito, certo? Então, daí que nasce a discussão sobre se faz sentido existir uma tribe com ferramentas e e suporte dedicado só para inplantes ou se ela não deveria trabalhar uma visão mais ampla que ela lida com o atendimento ao cliente.  
**Manoel Jose De Freitas Neto:** Pô, eu ia comentar isso que você falou, pai, porque hoje eu recupera, pelo menos na época que eu tava, né? Não sei hoje, mas era a principal dor era que, tipo, o a gente a gente não tem controle sobre recupera. O o que o recupera faz, o que deixou de fazer, a gente não sabe. Não sei se hoje isso mudou, mas na minha época, na minha época de coletivas, não, a gente não sabia. Tinha coisas lá acontecendo que a gente contratos que eram reestruturados que a gente nem imaginava que tava sendo reestruturado ali. Fora que sempre tem esse dilema, né?  
   
 

### 00:08:17

   
**Manoel Jose De Freitas Neto:** A gente não pode evoluir o green care porque as coisas tem que equipa e a gente não pode. E aí acaba tendo essa dicotomia aí de tipo não vamos não vamos fazer melhorias paraa operação de de de reestruturação, né, de porque a gente tem que pensar em cobrança, mas aí o o recupera vai tá vai trabalhar o suficiente, vai ter funcionalidade suficiente pra gente fazer o que a gente quer lá. sempre sempre foi essa eh eh essa preocupação, sabe?  
**André Paz:** Perfeito.  
**Alexandre Santos:** É Moisés  
**André Paz:** Então,  
**Alexandre Santos:** complicado.  
**André Paz:** vocês que chegaram lá mais novos que eu e o o Manuel, a gente passou esse perrengue há mais tempo. Vocês têm a mesma impressão já? Vocês têm alguma visão diferente? Acho que vale a gentear.  
**Alexandre Santos:** Eu é, eu acho que o contexto de vocês é bem mais amplo que o nosso, porque, por exemplo, aí não sei tudo, mas eu não percebo tanto esses problemas. Porque eu cheguei tipo e já era focada atender inadimplentes e meio que eu tô olhando mais pros problemas dos inadimplantes, não olha pros problemas dos adimplentes. Então eu não sinto essa dor porque de fato é um um contexto que eu não tô olhando ali.  
   
 

### 00:09:45

   
**Alexandre Santos:** Eh, mas eu sei que existe essa discussão e para mim faz sentido a discussão, não faz sentido a gente ter duas duas formas diferentes de fazer as coisas dependendo do status do cliente, né, se ele tá em dia ou não. A gente tem regras diferentes dependendo do status, mas deveria ter o mesmo tratamento. Eh,  
**André Paz:** Mhm.  
**Alexandre Santos:** sobre o que recupera faz, pelo menos eu não senti essa dor aqui da gente não saber alguma coisa. Uma coisa até trazendo contexto para vocês, que não que eu concorde com a decisão, mas foi uma decisão recente tomada. Eh, o Zapata saiu, não sei se vocês conheciam ele, porque ele era novo e tal, vocês interagiam,  
**André Paz:** Eu  
**Alexandre Santos:** mas era mais ou menos o que o novato fazia ali, que é o cara que configura ou recupera e tal, tal, tal.  
**André Paz:** ia perguntar isso,  
**Alexandre Santos:** E aí iniciou-se uma discussão.  
**André Paz:** novo novato.  
**Alexandre Santos:** Exato. Novo novato. E e aí a discussão do novo Zapata,  
**André Paz:** Uhum.  
**Alexandre Santos:** eh, a galera de negócio falou: "Isso não é uma posição que é de negócio. Eh, cara configur não deveria ficar aqui em negócio." E aí conversa vai, conversa vem. O final da discussão é essa é uma posição que vai ficar lá no time de collections.  
   
 

### 00:10:51

   
**Alexandre Santos:** Então a gente vai ter uma pessoa eh aqui especialista em recupera, para fazer configuração de ah configura campanha, melhora desconto e XPTO bolinha que o Zapata fazia, que eu nem sei o que mais ele fazia lá e essa pessoa vai ficar aqui. Então acho que até coisas que talvez aconteçam, não recupera, que a gente não tem conhecimento, a gente vai começar a ter isso mais claro no nosso dia a dia, porque a gente vai ter que inclusive desenhar um processo que nem antes mudava a faixa de desconto. Ah, pega da faixa de zer a 30 e dá 10% de desconto. A pata ia lá e fazia isso, a gente nem ficava sabendo. Agora a gente vai ter que criar um processo para ter um ticket de mudança de configuração para que vai cair aqui no time, nessa pessoa e vai lá no recupera e ajusta a configuração. a gente vai ter um pouco mais de governança do do que que acontece ali do lado do recupero e o overhead de trabalho que a gente não tinha de fazer gestão de tudo isso, né?  
**Manoel Jose De Freitas Neto:** Mas isso daí,  
**Alexandre Santos:** Acho que vai ser tenso.  
**Manoel Jose De Freitas Neto:** Al, isso daí é a melhor coisa que vai que que é feita,  
**André Paz:** M.  
**Manoel Jose De Freitas Neto:** cara. Por quê? O, eu lembro que o o novato ele tinha uma, ele tinha uma uns alinhamentos com não sei quem e ele fazia sozinho, sabe?  
   
 

### 00:12:01

   
**Manoel Jose De Freitas Neto:** Da época da da época do sinal doendre. Então, mano, era é exatamente sobre isso, saca? Que que que eu falo que a gente não tem não tinha visão alguma do que aconteceu no recupera?  
**André Paz:** Mas é isso daí. Eu ia falar nesses em termos diferentes, mas é mais ou menos a mesma coisa. Nesse tempo do novato era meio que uma guerra entre engenharia e e ele lá especificamente e ficava um um uma questão de um tendo que fiscalizar o outro e tal. Era uma era uma uma um esquema muito chato esse modelo. Nesse ponto eu acho que ele vai ser melhor mesmo,  
**Alexandre Santos:** É, acho que é,  
**André Paz:** por mais que ele traga  
**Alexandre Santos:** acho que é isso. É, vai ter só um overhead de de gestão ali, mas é isso, a gente vai eh trazer para cá.  
**André Paz:** mais.  
**Alexandre Santos:** A NaLAU até fez uma analogia, no fim do dia, a gente deveria ter uma área para fazer isso. Eh, que eu acho que tem mistura um pouco, né? Tem as duas coisas, tem a gestão da governança ali da configuração da plataforma, mas tem coisas que o Zapata fazia que eu não sei se faz muito sentido tá em TEC, por exemplo, ele ia lá e fazia uma campanha de boletagem, cara, selecionar um público e falar: "Gera boleto para esses caras".  
   
 

### 00:13:12

   
**Alexandre Santos:** Não deveria ser um chamado para tec fazer isso. De fato, eles deveriam, essa ponta, eles deveriam ter autonomia para fazer. Eh, então a analogia Canalu trouxe é com time de motores.  
**André Paz:** Ja.  
**Alexandre Santos:** Tipo, no fim do dia a gente deveria ter um time que não é nem tec nem negócio, é um time à parte que faz a governança de configurações, campanhas e essas paradas. Mas a gente, né, todo mundo sabe nossa situação de budget. A gente perde uma pessoa, a gente não tá repondo por milagre a gente vai conseguir trazer o alguém pro lugar do Zapata aqui. E aí, eh, vai, vamos, vamos testar o modelo, né? Acho que vamos ver. Mas concordam.  
**André Paz:** Uhum. Zero. Да.  
**Douglas Oliveira Apolinario:** É, esse negócio de da reestruturação que me preocupa um pouco, eh, se for ficar aqui do lado de de collection, é a questão dos serviços, múltiplos serviços para fazer a mesma integração com recupera, né? Eu acho que  
**Alexandre Santos:** É premissa, é premissa da da iniciativa, mano. A gente ficar na CP.  
**Douglas Oliveira Apolinario:** juntar tudo, né, no CP. É, então o o beleza, a premissa é essa,  
   
 

### 00:14:21

   
**Alexandre Santos:** É,  
**Douglas Oliveira Apolinario:** mas o problema é que a gente não tem ainda uma priorização desse tema, né?  
**Alexandre Santos:** eh, eu acho que na verdade a gente ainda não destrinchou, mas já temos a priorização. A gente deveria destrinchar e começar a rodar, só que a gente ainda não fechou os itens que era para ter fechado no ano passado.  
**Douglas Oliveira Apolinario:** Não,  
**Alexandre Santos:** Carreg Ah,  
**Douglas Oliveira Apolinario:** eu digo o tema de reestruturação já já tem.  
**Alexandre Santos:** não, reestruturação não. A gente tem a unificação da das coisas para CP que a gente tem.  
**Douglas Oliveira Apolinario:** É, é, não é o tema de reestruturação.  
**Alexandre Santos:** Find  
**Douglas Oliveira Apolinario:** O problema se tiver no meio desse rolê de unificar as coisas, o pessoal fala: "Não, a reestruturação agora é prioridade para tudo tá fazendo e faz aí".  
**André Paz:** É porque assim, reestruturação ainda tá no campo da, vamos chamar da aprovação, né? Era para ter tido um monográfico lá com Sérgio no no final do ano passado ali, mas justamente como a gente tem pontos não pacificados, o pessoal escolheu não levar isso pra discussão, sabendo que se levasse do jeito que tava ia levar umas porradas do Sérgio lá e ainda assim não ia não ia sair com com o resultado e com a decisão tomada.  
   
 

### 00:15:28

   
**André Paz:** A ideia, pelo que eu entendi, é fazer isso no próximo inerson, então daqui para começo ali de fevereiro,  
**Alexandre Santos:** Vir  
**André Paz:** a ideia é que a gente tenha terminado, tenha pacificado esses assuntos, apresente pro Sérgio ali e tal, pegue o gol, não gol, apostando que vai ser gol e aí tente tocar essas coisas. Imagino que de fevereiro para frente, na minha cabeça, a gente já tá falando em escalar para Q2, né? Mas pode ser que a gente tente já fazer um prework disso tudo antes.  
**Alexandre Santos:** É, e de novo, que nem eu falei, pra gente é premissa tudo estar na CP, então em que um a gente tem que acelerar esse tema de unificar as coisas na CP pra gente tá mais preparado, para não gerar um bloque aqui nessa iniciativa. Imagina, a gente prioriza isso para T2 e a gente ainda tem que finalizar a migração.  
**Douglas Oliveira Apolinario:** É unificar tudo na CP. Você diz o NPI, o recupera Gator, né? Não, todas as aplicações.  
**Alexandre Santos:** Isso, isso. P recuperate, porque é isso, esse componente que nem se ele ficar do nosso lado, a gente não vai falar com três plataformas, né? A gente vai ir para CP, vai falar com uma e fazer bem estruturado.  
   
 

### 00:16:46

   
**Alexandre Santos:** Eh, acho que a gente nem deveria.  
**Manoel Jose De Freitas Neto:** O CP ainda tá só benefícios.  
**Alexandre Santos:** Opa, vai lá.  
**Manoel Jose De Freitas Neto:** O CP ainda tá só  
**Alexandre Santos:** Só só e consignado,  
**Manoel Jose De Freitas Neto:** benefícios.  
**Alexandre Santos:** né? Pior que não é nem só benefício, é só ir consignado. Consignado legado ainda tá no NPI.  
**Manoel Jose De Freitas Neto:** Caraca, velho, que  
**Alexandre Santos:** É, é dolorido,  
**Manoel Jose De Freitas Neto:** tristeza.  
**Alexandre Santos:** velho. É não. E o pior que eu depois eu descobri que a mesma divisão de produto que a gente tem eh de atendimento por produto que a gente tem nessas plataformas, né? Então, auto e home tá no recupera gateway, eh, benefícios legado tá no NPI, é consignado, tá na CP. A gente tem a mesma divisão no app. A gente tem lá o mobile, mobile sei lá o que que é auto e home, mobile atw que é só benefícios legados e o share flow que é só e  
**Manoel Jose De Freitas Neto:** E o e o CP foi criado pra ideia,  
**Alexandre Santos:** consignado.  
**Manoel Jose De Freitas Neto:** exatamente de vamos matar o o Recuperage. Aí enquanto o CP tava sendo criado, o Rome entrou no recuperar Gate.  
   
 

### 00:17:49

   
**Alexandre Santos:** É,  
**Manoel Jose De Freitas Neto:** M.  
**Alexandre Santos:** é isso. Esse é o  
**André Paz:** Essa é a dificuldade, né? A gente faz o plano de engenharia,  
**Alexandre Santos:** ponto.  
**André Paz:** aí vem produto e não, mas tem que ser agora. Aí bota tudo no lugar errado de novo.  
**Alexandre Santos:** É isso aí. A gente tá, a gente fez tá fazendo isso para eles estão com iniciativa de ir a lá em communication, porque depois que o consultor fala com o cliente, o consultor tem que tabular o que aconteceu ali no recuperando, ir lá e falar: "Ó, falei com o cliente, aconteceu isso aqui". Aí eles querem fazer isso com IA para tirar esse tempo do do consultor fazer esse resumo lá. E aí eles pediram para abrir uma API para registrar no recupera eh essa tabulação. Só que aí a gente tem para auto para benefícios.  
**André Paz:** Угуm.  
**Alexandre Santos:** Então tem que abrir uma PI em cada plataforma. Falei: "Cara, não vamos fazer isso não. Tipo, a gente abre o end point no CP e se internamente a gente tiver que chamar as outras, a gente chama. Mas para comunication a gente fala: "Ó, bate nessa PI aqui, senão vira uma salada.  
**Manoel Jose De Freitas Neto:** É, a ideia foi, a ideia sempre foi essa.  
   
 

### 00:18:48

   
**Alexandre Santos:** É, senão vai vai ficar bagunçado. Mas é isso. Acho que dessa frente de CP do nosso lado, Dog, a gente precisa acelerar eh de fechar o plano e botar botar em prática e criar card pra galera, né? Acho que o plano a gente tem ele bem definido. Acho que é botar no no chão para pra galera puxar e a gente começar a centralizar.  
**Manoel Jose De Freitas Neto:** Mas aí eu tenho uma dúvida, saca? Eh, como é que Collections vai tomar conta de de restrup? Não, na verdade não vai, não é Collections vai tomar conta, né? Eh, Collections vai tomar conta de como as reestruturações vão ser e restrict vai aplicar as reestruturações,  
**André Paz:** Não,  
**Manoel Jose De Freitas Neto:** né?  
**André Paz:** a gente vai eliminar Long Restructory nesse desenho, Manuel. Eh, a gente vai abrir em Loan o update direto paraa Loan reestruturação de empréstimos, né, daquela coisa toda lá.  
**Manoel Jose De Freitas Neto:** อือ  
**André Paz:** trigar o update em Lula.  
**Manoel Jose De Freitas Neto:** M.  
**André Paz:** E aí o que a gente precisa fazer é aquela orquestração que hoje acontece no final do workflow de Renegan Restructuring vai lá e faz com fala com servicing, fala com LAN e faz as coisas todas, né, se alinharem de novo.  
   
 

### 00:19:59

   
**André Paz:** A gente precisa mover isso para dentro de L no update. E aí o update com servicing e faz a coisa tudo funcionar. E aí o workflow passa para, né, o o componente então de reestruturação de empréstimo, que poderia sim tá rodando em collections nesse cenário. E aí quando a reestruturação tiver aplicada, tiver, né, concluída, fechada, eles trigam um update em loan e a gente orquestra do nosso lado aqui o o  
**Manoel Jose De Freitas Neto:** Угуm.  
**André Paz:** fluxo. seria assim, a gente nesse caso,  
**Alexandre Santos:** É esse componente.  
**André Paz:** faria um randover de lan restructuring ali, tipo aquela lógica que a gente desenvolveu,  
**Alexandre Santos:** É.  
**André Paz:** ela fica aproveitável pro pro desenho de reestruturações, entendeu?  
**Alexandre Santos:** E aí a orquestração de de regras e tal de reestruturação vai entrar meio que no mesmo modelo de originação. Então, o que que pode não pode reestruturar para esse cliente nesse assim? Vai tudo para políticas. Eh, o cálculo da reestruturação vai para pring, então meio que o componente vai orquestrar eh essas coisas para poder chegar numa proposta e o cliente topando a gente aplica essa proposta desse point que o pai tá falando, que é falei,  
**Douglas Oliveira Apolinario:** M.  
**Alexandre Santos:** ele deveria ter uma dupla validação para garantir que passou pelas políticas e tudo certinho.  
   
 

### 00:21:15

   
**André Paz:** Então, e aí esse workflow, ele teria a decisão sobre renegocia no mesmo contrato ou faz contrato novo. E aí esse cara, na verdade, ele ele ele vai carregar a decisão de bate direto em LOA ou bate lá no BSP Contrax pedindo uma batex,  
**Manoel Jose De Freitas Neto:** Mas  
**André Paz:** não, bate na lap,  
**Manoel Jose De Freitas Neto:** aí,  
**André Paz:** né, no desenho original que a gente falou, bate na lap e e direciona para para gerar uma CB.  
**Manoel Jose De Freitas Neto:** tranquilo. Mas aí esse esse vai ser esse comportamento que vai pra colet.  
**André Paz:** Isso é o workflow, entendeu? É essa parte toda esse de workflow ali, então de faz a análise de crédito, decide o que fazer ali, simula com o cliente, vai volta, o cliente fez a escolha dele, tal, decide se é por alteração contratual ou se é por novo CCB e encaminha. seria essa esse o escopo do componente e junto com isso tem o fronte.  
**Alexandre Santos:** Mas essa parada de ser nova CCB ou não, isso é uma decisão da política. Da política. Você acha que fica?  
**André Paz:** Então ela não é uma decisão só da política, tá? Eh, a gente pode modelar assim, a gente pode tentar fazer assim, mas talvez não dê o desenho mais adequado possível.  
   
 

### 00:22:38

   
**André Paz:** eh para fins ali de simplificar e e centralizar. Pode ser que a gente opte por isso, mas é porque a decisão sobre se a gente vai renegociar ou se a gente vai pra nova CCB, ela tem um ponto ali com qual é o credor atual do contrato. E aí, na verdade, só a política ela ela ela assim, a gente vai ter que ficar escrevendo política de esse tipo de política para cada credor ali. a gente vai ter que migrar as regras que hoje estão em fing eligibility, basicamente para estarem dentro do motor. E aí eu tenho um receio em relação a isso, eu já tô, isso já levantei isso para Anal algumas vezes, eh, da galera misturar política de fundo com política de crédito, porque são coisas separadas e elas vivem separados e elas deveriam estar residindo em locais separados. Então eu fiz, é um, é um dos pontos que eu pelo menos, eu, eu, eu tenho insistido em defender. Eh, eu não acho que as regras de fundo deveriam tá vindo do mesmo lugar que as regras de política de crédito, porque vai existir uma tendência da galera misturar as coisas se a gente jogar tudo no mesmo bolo, se for tudo para decision engine  
**Alexandre Santos:** Boa,  
**André Paz:** lá.  
**Alexandre Santos:** boa. Perfeito. Aí o componente seria que além da política ali da orquestração bater provavelmente em funding para pegar a elegibilidade e tomar uma decisão, construir alguma coisa  
**André Paz:** Tipo, tipo isso,  
**Alexandre Santos:** Sim.  
**André Paz:** ele precisaria para tomar a decisão final ali se é nova CCB ou alteração contratual para ele decidir se é um update ou um um lead na LAP, ele precisaria bater em F eligibility.  
**Alexandre Santos:** Perfeito. Tranquilo.  
**André Paz:** Bom,  
**Alexandre Santos:** Acho que podemos fechar nessa sugestão. Então, eh, até nem abrir tanta discussão. Vocês acham? sugestão ao componente ficar em collections com a premissa de que a gente vai migrar as coisas para CP até lá, senão a gente cria uma complexidade a mais. Eh, e aí a gente evolui nessa nessa discussão de de contextos de muitos.  
**André Paz:** Boa. Eu vou fazer o seguinte, eh, eu vou marcar então nesse horário que eu falei na quarta pra gente continuar.  
**Alexandre Santos:** Так.  
**André Paz:** Eu vou ver se eu consigo até lá gerar uns desenhos disso daí pra gente trazer e mostrar pro Aurélio e para Nalu para ver se se a gente não fica só no campo das ideias de novo, ver se a gente já consegue sair com uma coisa mais direcionada lá.  
**Alexandre Santos:** Бу. Бо.  
**André Paz:** Beleza?  
   
 

### A transcrição foi encerrada após 00:25:37

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
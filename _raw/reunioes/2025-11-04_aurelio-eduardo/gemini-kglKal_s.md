# ð Anotações  

 4 de nov. de 2025

## Aurelio / Eduardo

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://www.google.com/calendar/event?eid=Zml2OGIxNWxjcDNiNDNmNG8xYjYya2w2MzJfMjAyNTExMDRUMTQwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.k6l177he8g39) 

  

### Resumo

Eduardo Maçan e Aurelio Saraiva discutiram desafios pendentes, como a verificação com Mocelin sobre a desativação da Sales Force e a gestão do problema de compartilhamento de senha do Bradesco. A análise da mensagem de Thiago revelou o desconforto de Eduardo Maçan com a ideia de recomeçar o projeto e a preocupação de Aurelio Saraiva sobre a dependência da área de dados para a entrega de valor até o final do ano, destacando que a replicação de dados é necessária até que a área de dados resolva seus problemas. Os participantes debateram os desafios da migração de *queries*, com Eduardo Maçan sugerindo o uso de IA e Aurelio Saraiva apontando a falta de visibilidade sobre a localização das *queries* como o maior obstáculo, levando ambos a concordarem na necessidade de repensar a estratégia, e Aurelio Saraiva sugeriu "pivotar a estratégia" para criar uma nova esteira 100% *self-service* com um novo time, apesar das preocupações de Eduardo Maçan sobre a viabilidade de grandes investimentos estruturais.

### Detalhes

  - **Preocupações com a Desligada da Sales Force e o Compartilhamento de Senha** Eduardo Maçan mencionou várias tarefas pendentes, incluindo verificar com Mocelin o andamento das discussões sobre a desligada da Sales Force e lidar com o problema recorrente do compartilhamento de senha do Bradesco em seguros. Aurelio Saraiva observou que este último problema de compartilhamento existe há cerca de 5 anos e é um problema do lado da prestadora, não do lado deles ([00:00:00](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.b8irw1f1pc1q)).
  - **Análise da Mensagem de Thiago e Preocupações com a Migração de Dados** Eduardo Maçan e Aurelio Saraiva discutiram a mensagem de Thiago sobre o projeto, com Maçan expressando desconforto em reabrir a discussão para refazer o projeto do zero, temendo uma reação negativa do produto ([00:01:22](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.t06nag9p69or)). Aurelio Saraiva concordou com as preocupações de Thiago, especialmente sobre a probabilidade de entregar valor até o final do ano se não houver alinhamento com a área de dados, que é altamente dependente para recursos analíticos ([00:02:42](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.gjtqnh52y1zw)). Eles discutiram que a replicação de dados precisaria ser mantida até que a área de dados resolvesse seus problemas, o que pode levar meses ([00:04:04](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.1bshztzdq2it)).
  - **Desafios da Migração de Queries e Visibilidade** Eduardo Maçan sugeriu que a Inteligência Artificial (IA) poderia ajudar mais na migração de consultas (queries) do que no código, dada a definição clara dos esquemas de dados ([00:04:04](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.1bshztzdq2it)). No entanto, Aurelio Saraiva argumentou que o maior problema não são as queries simples, mas a falta de visibilidade sobre onde essas queries estão localizadas (Redshift, Redis, Dags, composições) ([00:05:17](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.vuuyaoacnz2l)). Aurelio Saraiva expressou preocupação geral, concordando com Eduardo Maçan e Thiago sobre a necessidade de talvez repensar a estratégia, sentindo-se desacreditado de que o time possa entregar algo de valor até o final do ano ([00:06:29](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.1r1izzu0z8tr)).
  - **Estratégia de Migração e Negociação de Prazos** Eduardo Maçan planeja discutir a abordagem do problema com Emma após uma conversa com Ronaldo ([00:06:29](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.1r1izzu0z8tr)). Ele sugeriu que, se a estratégia de migração (dos decorators) for validada e ganhar tração, a equipe teria menos desconhecidos a tratar. Maçan acredita que poderiam negociar uma extensão do prazo de entrega além do final do ano, demonstrando um caminho a seguir, o que também daria clareza sobre a complexidade e o que ainda precisaria ser feito ([00:08:09](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.cy1hlzk633os)).
  - **Entrega de Valor sem o Time de Dados e Complexidades de Low Application** Aurelio Saraiva enfatizou que não haverá entrega de valor sem a migração de dados. Ele destacou que a migração de um "low application" por si só exige no mínimo um trimestre e muito estudo, incluindo o *discovery* e a análise campo a campo, o que não pode ser feito durante o desenvolvimento ([00:09:39](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.c91dbfqsmh1z)). Ele alertou que, se os dados não fizerem a migração, o time de desenvolvimento terá sua complexidade aumentada, e a migração parcial de queries arriscaria divergência de dados ([00:12:14](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.lgc44i8a3kux)).
  - **Sugestão de Criação de uma Nova Esteira Self-Service** Aurelio Saraiva propôs uma alternativa estratégica de "pivotar a estratégia" e criar uma nova esteira 100% self-service com um novo time, incluindo uma pessoa de Produto e uma de Design, em vez de tentar adaptar a estrutura existente ([00:12:14](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.lgc44i8a3kux)) ([00:18:48](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.3dlri47hwbud)). Maçan notou que isso é o que está sendo planejado para seguros, mas em Auto, não haveria o privilégio de reduzir a equipe e parar de criar novos produtos. Aurelio Saraiva argumentou que esta nova abordagem é factível para Auto, permitindo manter o time atual para "run business" enquanto outro time cria um novo produto, focando em self-service sem operação ([00:13:50](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.xg56kqcjq9nx)) ([00:17:39](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.ygft0lzbw2pk)).
  - **Benefícios de uma Nova Esteira e Argumentos para Mudança** Aurelio Saraiva explicou que, ao criar uma esteira nova, poderiam fazer um redirecionamento de tráfego, enviando, por exemplo, 90% para a antiga e 10% para a nova, e aumentar esse percentual gradualmente ([00:16:29](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.7uaw52a2rnd2)). Essa abordagem desliga o legado de dados, pois a nova estrutura criaria um novo funil a partir dos dados da plataforma, não do *corner* ([00:18:48](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.3dlri47hwbud)). Aurelio Saraiva sugeriu que os argumentos de risco e complexidade trazidos por Thiago, combinados com o sucesso visto em Consignado, seriam ótimos para justificar a mudança de estratégia ([00:20:08](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.wst9grkewcac)).
  - **Dúvidas sobre o Futuro e Investimento em Estruturantes** Eduardo Maçan questionou se a empresa realmente embarcará em um projeto estruturado como o sugerido ou se simplesmente continuarão da mesma maneira. Ele expressou a preocupação de que, com a avaliação de performance e demissões esperadas, a empresa pode não ter o ânimo para investir em coisas estruturantes. Aurelio Saraiva, no entanto, reforçou que manter o time fazendo o que faz agora também não entregará valor, pois o projeto será descontinuado ([00:21:52](https://docs.google.com/document/d/1iu4V1WJMH5piEo_vKw0kEPo_p9okixatNGbkglKal_s/edit?ouid=108913238464406425154#heading=h.927veq6ir323)).

### Próximas etapas sugeridas

  - Eduardo Maçan irá verificar com o Mocelin o andamento das discussões sobre o desligamento da SES Force.
  - Eduardo Maçan irá conversar com a Enma, após o bate-papo com o Ronaldo, sobre o problema de migração e a abordagem a ser tomada.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I11NsSRgToA-ELik_8z_DxIXOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 4 de nov. de 2025

## Aurelio / Eduardo - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Beleza, beleza.  
**Eduardo Maçan:** Tá. Eh, bastante coisa acontecendo. Eh, correr corrida para todo lado. Hoje eu tenho que pegar um eh ver com o Mocelin como é que estão andando as discussões lá da desligada da SES Force. H, daqui a pouco na na sequência do nosso papo aqui tem um um com o com o então já emendei aqui com você porque aí a gente já fica no tópico e vai para lá.  
**Aurelio Saraiva:** No.  
**Eduardo Maçan:** Aí depois eh o zumbi que nunca morre lá da da da compartilhamento de senha do Bradesco lá em seguros voltou mais uma vez.  
**Aurelio Saraiva:** Essas coisas aí sempre vai e volta, né?  
**Eduardo Maçan:** Aquela coisa, pô, negócio tá lá com tecnologia, eles não resolvem. Fal, cara, como é que eu vou resolver o site do Bradesco, meu amigo? O pessoal esquece e volta ao assunto.  
**Aurelio Saraiva:** É, não tá mais 5 anos assim já com esse compartilhamento que já esse problema porque o problema não é não é lado de car problema lado prestes não não v problema faz tempo  
**Eduardo Maçan:** É, então, mas então é mais antigo porque o que eu sabia era de dois anos, sei lá.  
   
 

### 00:01:22

   
**Eduardo Maçan:** Enfim, eh, acho que o fato novo aqui, você chegou a ver a Eu vi agora que eu entrei aqui na a mensagem que o Thiago mandou ontem à noite.  
**Aurelio Saraiva:** É, eu acabei de de ler ela. Tava finalizando ela aqui ainda.  
**Eduardo Maçan:** Ele falou comigo, eu falei: "Thao, eh, o barco já zerarpou. a gente eh assim, ou a gente entrega ou a gente entrega pela metade, mas chegar agora, voltar atrás e falar, vamos repensar, eu acho complicado. Eh, eu entendo a preocupação, eu também tô preocupado com isso. a gente, né, sabe que a gente vai se a vamos partir do pressuposto que a gente entregue tudo que a gente tá dizendo, emigre o corpo. Eh, a situação da gente ter ele gravando no banco e gravando na na no plataforma não é sustentável a por muito tempo. Eles coloca uma pressão neles em migrar dados, né? E então entendo toda a preocupação, eu também tô preocupado com isso, mas sei lá, eu eu não me sinto confortável em abrir essa discussão e chegar, ó, pessoal, o dados tá dizendo que vai ser que é melhor a  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** gente jogar fora e fazer do zero.  
   
 

### 00:02:42

   
**Eduardo Maçan:** Eh, acho que a gente vai tomar uma pancada muito bem forte de produto. Deixa eu só encostar a porta aqui. Pronto.  
**Aurelio Saraiva:** É o integrante novo aí.  
**Eduardo Maçan:** É, tava. Eu fui fechar a porta, aproveitei e peguei aqui para  
**Aurelio Saraiva:** Então, cara, eu eu dei uma eu dei uma lei de mensagem ali, tá? E e assim, eh, eu já tenho falado com com contigo alguma algumas vezes também das minhas preocupações também. Assim, no geral, eu tento a concordar com com o Thiago, tá? Assim, cara, eu acho que a probabilidade de a gente entregar alguma coisa de valor, né, até o final do ano, porque assim, se a gente não conseguir amarrar essas coisas com dados, cara, não vai entregar valor nenhum, cara. A gente só vai eh gerar mais problema na engenharia e e dados, né? Porque as coisas precisam tá amarrada, né? não dá para eh trabalhar numa migração se não tiver muito bem ajeitado com com o time de dados, né? Eh, a quantidade de recursos analíticos é muito alta, né? Tipo, é uma área de altíssima dependência que a gente tem, né?  
   
 

### 00:04:04

   
**Aurelio Saraiva:** Claro, isso é decorrente de legado e de replicações e de cara ânos de como é que as coisas foram feitas, né? Mas infelizmente é o nosso cenário, sabe? E e tipo, a gente não vai e assim, a gente não vai conseguir terminar o cor, sabe? Tá falando, cara, nem metade dele tá falando eh, na minha visão, eu chutaria que o time consiga terminar person, cara. É aí que tá. Eu não consigo só que aí que tá, só que aí a gente vai migar, só que aí eu não vou ter do outro lado a parte de dados, né?  
**Eduardo Maçan:** K.  
**Aurelio Saraiva:** Ou seja, né? Eu vou manter o processo de replicação, né, até que dados resolva, né? E aí, até que dados resolva pode levar eh meses, né? Talvez muito mais, né? Então, teve a preocupação com isso, né?  
**Eduardo Maçan:** E assim, emigrar query, emigrar esse tipo de coisa. É, é o que eu acho que o, uma vez que a gente tem os, os, os dois esquemas bem definidos, é onde eu acho que eu, na verdade, a IA nos ajudaria muito mais do que no código, né?  
   
 

### 00:05:17

   
**Eduardo Maçan:** Porque aí, tipo, tem um um esquema definido aqui, tem um esquema definido lá, tem as equivalentes de de fontes de dados. Daí eu acho que é é muito mais eh apto para um para um devem da vida fazer essa migração de consultas do que eu não sei.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Claro, eles falam pensando só nas queries, né? Eh, não sei.  
**Aurelio Saraiva:** É, é que eu é que eu eh eu nunca usei a para fazer, beleza, fazer substituição de maquete simples é uma uma coisa, né?  
**Eduardo Maçan:** É, pois é.  
**Aurelio Saraiva:** Eh, acho que o maior problema tá que não é nem a quer simples, né? O problema é onde que tá essas qu e a gente não sabe onde tá essas queres, né?  
**Eduardo Maçan:** Uhum. É, pois é.  
**Aurelio Saraiva:** Tem queres que tá no headshift, tem queres que tá no redes, tem queres que tá em dags, tem composição query da query que usa a outra query como base, sabe? São várias composições. Eh, então, eh, essa falta de visibilidade é o que mata mata a gente, né? Engando a execução.  
   
 

### 00:06:29

   
**Aurelio Saraiva:** Não sei, eu tô eu tô preocupado também. Talvez a gente tenha que, eu concordo com os pontos de Maçã, tá? Maçã do do Thaago, talvez eh tentar aproveitar o momento e e dar um stepback aí, né? E e se a gente consegue outra estratégia, né? Porque eh eu tô também um pouco desacreditado que a gente consiga fazer uma coisa de valor ao final do ano.  
**Eduardo Maçan:** Pera aí, agora tenho que abrir a porta. M. É, uma hora o gato quer entrar, outra hora o gato quer sair.  
**Aurelio Saraiva:** Eu sei como é que é meu gato também tá assim às vezes ele tá aqui meando. Aí eu abro a porta para entrar. Depois ele começa a encher o saco para sair. Так.  
**Eduardo Maçan:** Eu não sei, cara. Realmente realmente tem tem que pensar como é que a gente aborda o problema. Não sei se eu vou ter o meu ano ano com a com a Enma na sequência aqui que acho que ela tava num num curso com o Mazuk fora, mas ela não cancelou, pelo menos. Eu vou eu vou conversar com ela também depois da da gente bater o papo com o Ronaldo aqui.  
   
 

### 00:08:09

   
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Sei, porque realmente eu acho que assim, se eh do ponto de vista da migração, eu acho que se a gente conseguir validar essa a estratégia e começar a ganhar atração na na migração, a gente pelo menos tem menos desconhecidos desconhecidos. Talvez a gente tenha alguns eh desconhecidos conhecidos para para tratar ali na frente, tá? Ag, agora tô ouvindo daqui. Ela tá muito, muito estragada essa gata. Ela pediu para sair, agora ela foi pra porta do apartamento e tá miando como se tivesse apanhando. Se ter que achar um psicólogo de gato. Aí eu de repente ver se eu treino ela de alguma maneira para Mas enfim. Eh, então eu eu acho que assim, a gente ainda a gente tem muito pouco tempo e a gente tá no no começo da validação da estratégia de de migração, né, do dos decorators, de aquilo tudo.  
**Aurelio Saraiva:** M. Угуm.  
**Eduardo Maçan:** E eu tendo a achar que a gente conseguiria negociar um uma extensão do desse prazo para tipo não literalmente até 31 de dezembro, mas se a gente conseguir fazer aqui uma e demonstrar um caminho, eu acho que a gente conseguiria defender isso.  
   
 

### 00:09:39

   
**Eduardo Maçan:** E aí, até mesmo dentro da daquele time que fica do Tiger Team, né, que era uma coisa que que foi apresentada para eles lá. E aí o Lucas e o pessoal eles não curtiram a ideia, mas porque fala: "Não, isso tem que resolver agora". Mas resolver agora tem um tamanho que a realidade, né? Chega e bate na na nossa cara ali com os fatos, né? E e pelo menos a gente teria um pouco mais de clareza para dizer: "Olha, a complexidade é essa, a gente conseguiu ir até aqui e a gente precisa mais isso para fazer essas duas partes que faltam.  
**Aurelio Saraiva:** É, mas eu mas eu eu mas assim eh sem d cara a gente não vai entregar valor, sabe? Esse que é o ponto, né? Se eu se o universo de dados ficou complexo demais para migrar, né? Eu não consigo sair do lugar aqui, né? E aí e não só isso, né? Quando a gente tá falando, por exemplo, de migração, cara, a gente tá falando que tem ainda low application, tá? Só l application no mínimo um quarteiro, aí sabe, cara, não dá fazer menos application menos de quatro, cara.  
   
 

### 00:10:54

   
**Aurelio Saraiva:** Não dá. Se assim, se fosse eh se fosse tão rápido assim, né, a gente já a gente já teria feito isso em outro momento da da CR, porque assim, daria para eh parar parar vários times para fazer isso em quarto, a gente já nunca foi um problema, né? O problema é que as estratégias levam muito mais tempo que um partner e isso aqui é mais difícil de de sustentar, né? Então assim, eh cara, um aplication não dá para migrar, precisa de todo estudo, a gente precisa fazer discovery desse aí a gente não tem descovery desse aí.  
**Eduardo Maçan:** Угу.  
**Aurelio Saraiva:** Tem que analisar campo a campo dentro do corpo. Analisar campo a campo. Não dá para fazer isso em durante o desenvolvimento. A gente precisa de um tempo para estruturar aí uma uma forma de de migrar, né? Então, quando a gente esbarrar nesse ponto aí, né? Eh, eh, eu acho difícil a gente conseguir eh avançar, né? Só que aí, aí beleza, aí no final disso aí é o que que a gente vai oferecer para negócio como entrega de valor nesse processo? Sabe se dados não fizer a migração, se dados não fizer, ó, se dados não fizer a migração, sabe?  
   
 

### 00:12:14

   
**Aurelio Saraiva:** Não conseguir fazer fazer priorização, a gente não vai conseguir entregar valor ali nesse ponto. Pro time dev ficar mais fácil, pelo contrário, vai aumentar complexidade do time de desenvolvimento, tá? Eh, e aí, e se eu migrar parte das queres e parte das queres eu não migrar, né, eu cor o risco de ter divergência de dados, né? Então, assim, eh, é que uma coisa para mim não não anda não anda sem a outra, né? Tem as duas coisas do mundo estão muito muito amarradas.  
**Eduardo Maçan:** É, tô pensando aqui, tipo, eh, o que que a gente, no final das contas, o que a gente seria capaz de de oferecer para eles nesse esforço da da do Tiger Team, um planejamento aí também não faz sentido ver o Tiger M.  
**Aurelio Saraiva:** Não é? Aí é, é tipo, aí seria seria talvez mais fácil, talvez mais fácil não, né? Eh, talvez um caminho mais, eh, fatível, talvez a gente pegar todo mundo que tá aí nesse nesse stack de team, tá? Eh, pegar mais uma pessoa de produto, né? pegar mais uma pessoa de produto e assim vamos criar uma esteira self nova do de auto 100% novo.  
   
 

### 00:13:50

   
**Eduardo Maçan:** Es é o que a gente tá é o que a gente tá planejando para seguros, só que em seguros a deve ter uma redução de de equipe e o ano inteiro sem compromisso de gerar de criar novos produtos para poder fazer isso.  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** alto, a gente não vai ter esse privilégio.  
**Aurelio Saraiva:** Não, não tem assim, mas eh eu acho que assim, talvez dê para manter uma um time evoluindo auto ainda, não é necessário uma velocidade menor, não só eh manter run business, tá? Eh, enquanto time tá criando uma esteira nova, tá criando um produto novo, sabe? Porque assim, o outro time assim que tá mantendo lá a estrutura atual, cara, eles não vão criar uma fit tão disruptiva a ponto de de não conseguir migrar isso para para estal não tem tempo, sabe? Eles não vão implementar já na, por exemplo, na na na esteira ali assim, né? Em um quarter, dois quarters, né? Para fazer um monte de coisa, cara. Não vai assim, a gente não vai, eles não vão criar fit tão disruptiva, eles vão criar pequenas melhorias que vão ser fatíveis de serem migradas para uma estrutura nova, mesmo que paralelo, tá?  
   
 

### 00:15:06

   
**Aurelio Saraiva:** E e siga um pouco divergente ainda, tá?  
**Eduardo Maçan:** Como é que a gente faria uma, como é que a gente conciliaria a criação de uma estrutura nova com a manutenção da existente?  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Aqui a gente porque a gente tá falando de experiência, a gente tá falando de esteiras, de não, a gente não tá falando de de backoffice, né? a gente tá falando do usuário interagindo com o nosso produto. Eh, porque para para pensar, os pontos de interação com o usuário são aquelas coisas que estão por fora da orquestração. a gente eh a gente teria que fazerô tentando equacionar aqui na minha cabeça o que seria essa construção da da coisa nova, porque assim o o que eles querem fazer é  
**Aurelio Saraiva:** Ah.  
**Eduardo Maçan:** é revisitar e reduzir esses pontos de fricção e e mexer nas nesses pontos externos da orquestração, principalmente e aí ter uma orquestração são com regras que que sei lá que vão simplificando isso, que vão tornando a maior parte  
**Aurelio Saraiva:** Так.  
**Eduardo Maçan:** dos passos opcionais para quem é elegível para ser opcional ali.  
**Aurelio Saraiva:** É, não, mas eu acho que na verdade a gente minha visão é é um é um é um passo antes ainda, tá?  
   
 

### 00:16:29

   
**Eduardo Maçan:** Gente aqui nesse  
**Aurelio Saraiva:** Que assim, não é pegar a esteira atual e transformar ela numa esteira nova. assim é BG este atual e e construir uma nova eh uma nova não necessariamente mex etapas sim qual que qual que é a a esteira que a gente gostaria de ter para auto pegar o time de uma pessoa de design e construir assim assim como foi feito para para benefícios e benefícios a gente não copiou a esteira do do antigo e vamos ver fazer não, a gente foi por etapa, blocos, né? Eh, e construiu novo, né? pegando o que o que tem hoje, né? Ou seja, então eu não vou olhar para as ficções, eu vou olhar, beleza, como que eu isso tal, a gente vai fazer a mesma coisa com, a gente poderia fazer a mesma coisa com auto, certo?  
**Eduardo Maçan:** Só que teve, só que teve uma substituição, né? Porque a esteira nova em um, a esteira antiga em um determinado momento de virada, ela ficou completamente inválida, porque a gente não originaria mais.  
**Aurelio Saraiva:** Eh, não necessariamente eu preciso tombar completamente, mas eh lá na na no leitad formá no ponto de entrada, né, eu consigo fazer um redciamento de tráfico, né?  
   
 

### 00:17:39

   
**Aurelio Saraiva:** Então assim, ó, 90% do tráfego para eu vou mandar pra estrutura antiga, 10% eu vou mandar pra estrutura nova. Cada um vai seguir sua linha com outra experiência completamente diferente e produto diferente, assim como eh foi a mesma coisa que eu sugeri lá em seguro, sabe? Não é adaptar a a esteira que a gente tem lá para ficar indo e voltando de lugar para outro, não. É criar duas e lá na frente a gente bforcar lá com percentual de tráfego, né? A medida que a gente for melhor avançando, a gente vai aumentando o percentual, né? Mas aí a gente faria uma esteira assim com uma premissa que fosse 100% self service sem operação, o que é o que é totalmente factível dentro do nosso estrutura de auto, certo? A gente não precisa de de pessoas para fazer a para fazer a esteira, tá? Fazer 100% centro. Claro, tem perfil cliente que não funciona, mas aí é é uma decisão pra gente mandar para outro para outro para outro caminho.  
**Eduardo Maçan:** É bom. Isso aí é um é um projeto que é produto, né?  
**Aurelio Saraiva:** Então é é bem maior assim.  
   
 

### 00:18:48

   
**Eduardo Maçan:** Eh, pois é. a gente não não é uma coisa que a gente resolve com olhar só de engenharia também.  
**Aurelio Saraiva:** Não, não. Por isso que eu comentei, né? Entrando uma pessoa de produto, uma aí uma pessoa de design, né? E cri uma frente nova. É mais fácil sustentar um time desse aí por se meses, eh, se meses recriando uma experiência nova, né? Porque existe visibilidade em termos de de experiência, né? experiência em valor para negócio, né, do que um item somente a nível de de técnico, né, de engenharia, né, porque aí também a gente quer uma estrutura nova, a estrutura de dados não precisa replicar nada da estrutura de alta. Na verdade, eles vão criar uma uma funil nova a partir dos dados da plataforma, né, e não a partir do dos dados do corner, porque é muito mais fácil. Ou seja, todo legado a gente meio que desliga, né, com o tempo, né, porque a gente vai befocando. Assim, no geral, eh, eu acho que me parece sustentável até e e factível, porque todo mundo viu o os benefícios que trouxe ali para consignar, sabe, no em termos de tecnologia, em termos de experiência, né?  
   
 

### 00:20:08

   
**Aurelio Saraiva:** Então, todo mundo tem um assim uma um pouquinho de inveja, né? p\*\*\* que o negócio tá funcionando muito self lá.  
**Eduardo Maçan:** É, agora tô pensando aqui o que que Vamos, vamos ver o que o Ronaldo vai dizer também, que a gente conversa, a gente continua o a conversa com ele ali.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Mas eu tô pensando aqui agora como é que a gente formularia isso para numa em termos de de descoberta, constatação e e eu traria talvez o o Thago para para colocar essas essas questões assim, porque eu acho  
**Aurelio Saraiva:** É, então é eh eu acho que é assim os pontos que o Thiago trouxe ali, né, de complexidade envolvendo dados, né, de risco, né, são ótimos argumentos, né, pra gente para pra gente pivotar essa essa essa frente, sabe? Sabe os argumentos que do Thiago são muito bom nesse sentido, né? A gente tem todos os os benefícios que rolou em consignado para trazer como ponto positivo também, né? Então assim, tem bastante coisa aí que a gente pode juntar tudo, né? Para fazer esse RBEC, né? e e pivotar pivotar a estratégia, porque ó só a gente tem a gente tem os melhores dev nessa nessas nessas duas frentes ali de alto, os melhores dev estão ali.  
   
 

### 00:21:52

   
**Eduardo Maçan:** Uhum. É, eu só não sei se a gente eh eh a minha dúvida aqui é se a gente realmente vai vai se a gente vai realmente embarcar num num num projeto estruturado desses ou a gente vai simplesmente ficar onde  
**Aurelio Saraiva:** Так.  
**Eduardo Maçan:** a gente tava e continuar da mesma maneira, sabe? ainda mais com essa, sei lá, que movimento que a gente vai fazer, a gente não sabe quanto a gente vai reduzir de de gente. E e o que eu tô o que eu tô sentindo a respeito disso é a gente vai terminar agora essa esse momento de avaliação de performance, vai demitir um monte de gente, vai dizer que foi performance e vai  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** ter uma meta para continuar demitindo no ano que vem. Então assim, a gente vai ter uma, pelo menos, essa é a minha, meu feeling, tá? Se isso acontecer, eh, muito provavelmente a gente não vai não vai ter ânimo ali e para investir em coisas estruturantes.  
**Aurelio Saraiva:** Uhum. É, então, mas aí entra no mesmo ponto, né? Manter o time fazendo o que eles estão fazendo agora, né? Ele também não vai entregar valor, né? E porque a gente vai descontinuar.  
**Eduardo Maçan:** Oi.  
   
 

### A transcrição foi encerrada após 00:27:54

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
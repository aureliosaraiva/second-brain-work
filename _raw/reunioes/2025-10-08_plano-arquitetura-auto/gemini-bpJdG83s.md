# ð Anotações  

 8 de out. de 2025

## Plano Arquitetura Auto

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Plano Arquitetura Auto](https://www.google.com/calendar/event?eid=MGduanBuaGZjbHJlMzE1MjBoaHRkaWNlb2ogcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.2xna624k3xn0) 

  

### Resumo

Aurelio Saraiva e Eduardo Costa levantaram a questão do excesso de requisições no *core* da aplicação e discutiram a implementação de uma camada de *cache* para otimizar a performance. Eduardo Maçan sugeriu adicionar performance com mais recursos, e Ronaldo Dias esclareceu a limitação de requisições de saída, enquanto Eduardo Costa observou que o erro de requisição ainda ocorre, mas em menor número com 20 *pods*. Eduardo Costa, Aurelio Saraiva e Eduardo Maçan debateram por onde começar a migração de domínios, com Ronaldo Dias expressando preferência por "person" devido ao maior valor agregado. A equipe decidiu focar em "person" por ser mais estratégico e alinhado com a estratégia global da empresa, com Ronaldo Dias informando que faria refinamentos com as equipes e Aurelio Saraiva sugerindo que o domínio de "document" poderia ser cuidado pelo time de "Foundation".

### Detalhes

  - **Gerenciamento de Requisições e Cache** Aurelio Saraiva levantou a questão do excesso de requisições no *core* da aplicação, observando que o problema não parece ser da linguagem Ruby, mas sim da forma de uso ou de alguma configuração ([00:01:12](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.nycdnwczlavx)). Eduardo Costa complementou que o sistema consultava os mesmos dados 15 vezes para uma única requisição de API, e o pessoal implementou um cache por sessão para mitigar isso ([00:02:26](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.71mvydcyo8x5)). Eles discutiram a implementação de uma camada de *cache* para evitar bater sempre na API, visando otimizar a performance e reduzir custos com múltiplos *pods*.
  - **Estratégia de Escala e Otimização** Eduardo Maçan sugeriu adicionar performance com dinheiro, se necessário, em vez de focar em muitas melhorias no *core* agora, já que a situação seria temporária ([00:01:12](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.nycdnwczlavx)) ([00:03:50](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.l1fy0l2gijg9)). Ronaldo Dias esclareceu que a limitação de requisições era de saída, ou seja, do sistema fazendo chamadas HTTP para outros serviços ([00:04:55](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.ysfu8h71eedp)). Eduardo Maçan e Ronaldo Dias também discutiram a possibilidade de limitações do sistema operacional para requisições, como "open files", mas observaram que esses limites geralmente são parametrizáveis e altos ([00:05:57](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.w763iubff48a)).
  - **Identificação de Problemas no** ***Core*** Eduardo Costa compartilhou que a equipe investigou os problemas de requisição, mas não houve conclusões definitivas ([00:07:08](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.t6af58i390u2)). Ele mencionou que o erro de requisição ainda ocorre, mas em um número muito baixo atualmente, pois o *core* está rodando com 20 *pods* web para processamento ([00:08:10](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.5nq3371cwmiz)). Eles observaram que, se aumentarem o número de *pods*, podem contornar o problema, mas a intenção é ter um sistema mais eficiente em vez de apenas escalar ([00:07:08](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.t6af58i390u2)).
  - **Definição do Próximo Passo na Migração** Eduardo Costa, Aurelio Saraiva e Eduardo Maçan debateram sobre por onde começar a migração de domínios, considerando "document" ou "person" ([00:09:41](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.rc6rbzm83scb)). Eduardo Maçan defendeu a ideia de começar com "document" para ter um "quick win" e dar confiança ao time, mesmo que não gere muito aprendizado para migrações mais complexas . Ronaldo Dias, no entanto, expressou preferência por iniciar com "person" devido ao maior valor agregado, apesar da potencial complexidade.
  - **Complexidade da Migração de Documentos** Ronaldo Dias levantou a questão da complexidade da migração de documentos, especialmente o histórico de anos, que está em uma conta separada da Amazon S3 ([00:12:04](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.jdrlerlezp5c)). Aurelio Saraiva sugeriu criar um *script* para migrar dados de documentos, mas enfatizou que é necessário passar pela API de *document* para garantir que os metadados sejam transferidos corretamente, não apenas os arquivos S3 ([00:16:25](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.oolyhzr9dexq)). Eles também discutiram a possibilidade de uma migração sob demanda para ganhar tempo.
  - **Estratégias de Migração de Dados** Eduardo Costa mencionou que existe uma coluna na tabela de documentos que relaciona o documento do *core* com o da plataforma, o que pode facilitar a sincronização ([00:17:24](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.j85kkrgx2w5i)). Eduardo Maçan compartilhou uma experiência anterior onde a migração de um grande volume de arquivos entre *buckets* se tornou proibitiva devido aos custos e optaram por uma conversão sob demanda, deixando a estratégia de "deixar morrer" o histórico antigo ([00:18:52](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.ad671i7rkge8)). Ronaldo Dias e Eduardo Costa discutiram fluxos existentes de documentos que já são replicados para a plataforma, como os de identidade, renda e residência, e como isso pode ser removido ao padronizar o uso da plataforma ([00:20:17](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.sg20ku3zrwte)).
  - **Planejamento para Domínios Futuros** Ronaldo Dias questionou se "LAAP" ou "asset" poderiam ser opções intermediárias, mas Eduardo Costa indicou que "LAAP" seria mais fácil que "person", e "application" seria o mais difícil devido à pulverização de dados de crédito ([00:24:21](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.jowas9bbyptw)). Aurelio Saraiva propôs migrar "LAAP" por etapas, focando em blocos de contexto específicos ([00:25:47](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.ykdm23wwlinn)). A equipe decidiu focar em "person" por ser mais estratégico e alinhado com a estratégia global da empresa, e por ter um maior potencial de valor ([00:26:54](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.t4hgqaqx1nxr)).
  - **Reuniões de Refinamento e Engajamento da Equipe** Ronaldo Dias informou que faria refinamentos com as equipes e que as discussões iniciais poderiam ser direcionadas para "person" para garantir uma entrega ao final do período ([00:32:16](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.f9qta6xqbze5)). Ele questionou a disponibilidade dos participantes para as reuniões de refinamento, com Aurelio Saraiva e Eduardo Costa confirmando presença, com ressalvas de horários de outras reuniões ([00:33:33](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.1ezqbrofief1)). A equipe reforçou a importância do engajamento de todos, especialmente em um time pequeno, para o sucesso da migração ([00:12:04](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.jdrlerlezp5c)).
  - **Divisão de Responsabilidades e Times** Ronaldo Dias informou sobre a estrutura dos times e a reação inicial das pessoas, que foi positiva, mas com preocupações sobre o tempo para o desafio da migração ([00:39:59](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.q9vi5xwwypio)). Aurelio Saraiva sugeriu que o domínio de "document" poderia ser cuidado pelo time de "Foundation" no próximo trimestre, enquanto o time de migração se focaria em "person" ([00:29:52](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.8zq63i69sw7i)). A equipe concordou em focar totalmente em "person" para garantir o principal ganho ([00:32:16](https://docs.google.com/document/d/1MyzadWHKGqND8VkGY4VxwlqOhFBpYkYX3PYbpJdG83s/edit?ouid=108913238464406425154#heading=h.f9qta6xqbze5)).

### Próximas etapas sugeridas

  - Ronaldo Dias irá puxar reuniões de refinamento com os times amanhã e tentará correr pelas beiradas e pedir ajuda se não conseguir prioridade, cobrando a galera porque os boards não ficaram prontos.
  - Eduardo Maçan irá puxar reuniões com o pessoal do Devin e envolver os outros participantes nas conversas, especialmente para ver se eles conseguem ter um grupo de sucesso do cliente para acompanhar e ajudar a usar a ferramenta deles.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2Ej-VRJHvkkt9uTBKFWWDxIWOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 8 de out. de 2025

## Plano Arquitetura Auto - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** eh algum update e assim por diante, que são os padrões, tá?  
**Ronaldo Dias:** que o F de Baiadi e esse tipo de coisa, ele já faz pro padrão.  
**Aurelio Saraiva:** É, deve ter os métricos padrões, né? Tem que dar uma olhada aqui na classe para ver o que que tem como padrão.  
**Eduardo Costa:** M.  
**Aurelio Saraiva:** E a gente, isso é eh a gente eh modifica ele, né?  
**Ronaldo Dias:** О.  
**Aurelio Saraiva:** Perdo.  
**Eduardo Costa:** E aí? É, então sobre isso, é igual eu tinha comentado, eu acho que funciona como se fosse um estrutura lá de JPA repository, né, que ele já implementa as operações básicas. Então, dá para sobrescrever sim, tipo, se você quer sobrescrever o create, alguma coisa assim.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Se eu não me não lembro se já tinha um exemplo isolado, mas acho que a ideia seria isso.  
**Aurelio Saraiva:** É. Então, aí, cara, aí o o a gente baixa e faz a sobrescrita do dos dados que a gente precisa aqui, né? E e aí, cara, aí onde tava conversando com com maçã sobre isso, né? Que a gente tem um problema lá dentro ainda do eh do excesso de requests no corpo, né?  
   
 

### 00:01:12

   
**Aurelio Saraiva:** E aí, cara, eu tava lembrando, cara, que não faz muito sentido esse negócio de request, essa limitação de request, tá? essa mesma versão aqui do do Ruby, tá? Eh, na época, cara, Spotify, Shopify, que era tudo escrito em Ruby, cara, suportava milhões de request por minuto, né? Então, assim, eh, não me parece um problema da linguagem, talvez algum problema que a gente tenha, alguma forma de uso aqui que a gente tá tá utilizando, tá? Mas aí para contornar isso aí, né, eu acho que a gente pode fazer melhor o uso de uma camada de cas, né? Então a gente cria uma camada ali de eh de requisição na IPI, né? Mas a gente queria alguma estrutura de cash ali assim, né? Para não ter que bater sempre na na IPI, né?  
**Eduardo Costa:** Sim. Eh, uma coisa que o pessoal viu também é que quando eles começaram a fazer requisição API ao invés do banco, às vezes o que que acontecia?  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Para uma mesma request de API, ele consultava o mesmo dado 15 vezes. Então, antigamente ele fazia select 15 vezes no banco.  
   
 

### 00:02:26

   
**Eduardo Costa:** Aí agora ele começou a fazer 15 requisições externas. Aí era um problema. Aí o que o pessoal até implementou para um caso de uso, eh, é tipo um cash por sessão, assim, dentro dessa requisição HTTP, esse ciclo, eh, tem lá um uso de um cash que aí garante que você eh faça a consulta uma única vez. Eh, não sei por, é porque na estrutura que é o core hoje, que você vai sempre acessando os dados dentro da entidade de domínio, talvez faça com que ele consulte várias vezes. Então, isso ajuda também. Eh, eu também acho que não é limitação assim da linguagem, deve ser ou da biblioteca HTTP que a gente usa, eh, ou é alguma configuração, etc. Eh, também não acho que é um cenário que a gente precisa, putz, o Core não vai conseguir atender um número maior, assim, hoje ele ele vai ter problemas, mas a gente só tem que entender o que que tá faltando ali em termos de configuração para que ele conseguir escalar. Inclusive hoje o que tá sendo feito no core é até uma frase que o Leandro dizia muito, né? O antigo principal e a gente colocou dinheiro no problema. Então, ao invés de resolver aí e deixar o core mais eficiente, hoje o core tá rodando com 15 pods, 20 pods, tipo, com certeza é muito mais do que deveria ser.  
   
 

### 00:03:50

   
**Eduardo Costa:** Então, a gente tá gastando dinheiro até a gente resolver e deixar ele mais eficiente mesmo.  
**Aurelio Saraiva:** Uhum. É, é bem isso, né? A gente escala escala verticalmente, né?  
**Eduardo Maçan:** E eu não descarto essa, eu não descarto essa estratégia pra gente acelerar a nossa, nossa migração, tá?  
**Aurelio Saraiva:** também a gente falou verticalmente.  
**Eduardo Maçan:** Eh, assim, se a gente tiver que falar assim, por isso que eu tava exagerando um pouco com Aurélio, falar, vamos botar esse banco todo em memória, tipo, vamos tacar um cash monstro lá com uma ã um cash em  
**Ronaldo Dias:** C  
**Eduardo Maçan:** proativo e um e de repente ali uma estratégia inteligente de eviction do cash, sei lá. Mas assim, se a gente precisar de de se a gente precisar de performance, eu não focaria em fazer muita melhoria no core agora, só pra gente ter a performance necessária para matar. Eu adicionaria essa performance com dinheiro, já que é temporária, né?  
**Apresentação de Aurelio Saraiva:** Tout  
**Ronaldo Dias:** Eu acho acho que o único desafio de depois  
**Eduardo Maçan:** Esperamos.  
**Eduardo Costa:** Угу. Sim.  
**Aurelio Saraiva:** É temporário. Temporário é bem uma palavra difícil.  
   
 

### 00:04:55

   
**Aurelio Saraiva:** É uma palavra difícil, né? Mas dá assim, dá pra gente contornar aqui assim, né? Por mais que a gente possa botar dinheiro no problema aqui, tá? Dá pra gente, eu não preciso de um cash de 30 dias do dado, sabe? Tipo, a operação de alta, ela tem um sím de venda curto, sabe? Então, eh, o que pode esperar em alguns dias, então assim, não necessaramente eu vou precisar colocar um banco de dados inteiro de memória, sabe? Eu vou colocar o que tá o que tá ativo, né? O que tá ativo lá o banco de dados inteiro, né?  
**Ronaldo Dias:** Ja. E só para entender um ponto, gente, que eu tinha bastante comentado essa questão de limitação de request, eu achei que era request de entrada no na aplicação. É request de saída. É isso. É a gente fazendo HTP para outros serviços.  
**Eduardo Costa:** É, é, ele começa, chega um momento que ele começa retornar um erro meio que genérico, assim, status COD zero, ele começa a meio que desprezar toda a requisição que ele faria externamente.  
**Ronaldo Dias:** Caramba, que curioso. Será que são requests que demoram muito?  
   
 

### 00:05:57

   
**Ronaldo Dias:** Porque deve ter um número de, sei lá, todo sistema operacional tem um limite de requisições que faz realmente, né? Não sei se vocês já fizeram teste de carga, eh, sei lá, se eu pegar um blaze meter, um Jmer Meeter, descer na minha máquina aqui e tentar derrubar o Acreditas, a minha máquina vai tentar abrir um número de trades absurdo e inúmeras requisições do HTP, mas vai chegar uma hora que o meu sistema operacional vai me limitar. Não é nem a minha máquina, nem acredita. Acreditas provavelmente não vai cair. Minha máquina vai ter capacidade talvez de abrir mais, só que vai limitar pelo número pelo sistema operacional. Então, por isso que sei lá, quando você precisa ter fazer teste de carga numa estrutura muito grande, usam aquele blazer, por exemplo, se vocês já usaram soluções do tipo que ele abre meio que um cluster de máquinas para ficar fazendo ddos quase na na aplicação. Aí contorna um pouco essa restrição. Eu não sei se é parametrizável isso, tá? Quando eu fiz, eu usava essa estrutura.  
**Eduardo Maçan:** Mas geralmente isso é open files, né? Porque se você tem um um ali, não falando tanto de Windows, mas falando de Linux, né? Que você tem cada conexão é um é um fugir o nome aqui do é é um arquivo aberto, né?  
   
 

### 00:07:08

   
**Eduardo Maçan:** Em, mas isso é parametrizável e a gente tá falando de 65.000 1000 por defô, se eu não me engano.  
**Ronaldo Dias:** É, será que tem uma canira?  
**Eduardo Maçan:** Então é um número, acho que bem grande. Isso derruba menos a derrubaria o corta.  
**Ronaldo Dias:** É, então talvez o seja, não sei qual que é o padrão. Eu sei que dá um teste de carga desse problema.  
**Eduardo Costa:** É, depois vocês podem dar uma olhada no documento que eu mandei aqui no chat, que foi quando o pessoal investigou um pouco sobre esse problema. Aí tem algumas hipóteses, né? Eh, nenhuma delas foi conclusiva, mas enfim. Eh, assim, e o bom também é que tem uma pessoa que vai tá no Tigetin, que ela tem bastante contexto sobre esse problema, que ela participou dessa investigação, que é o Vinícius. Eh, então, quando a gente começar a mexer e e ver a necessidade do tipo, talvez dedicar algum tempo para isso ou não, a gente não vai sair do zero, sabe? Tem algum material já? Tem alguma pessoa com algum contexto? Então, exato.  
**Ronaldo Dias:** Boa. Isso é por pod, né? É meio que se a gente aumenta o número de podes, a gente contorna de certa forma esse efeito, tá?  
   
 

### 00:08:10

   
**Ronaldo Dias:** Só para saber o quanto estamos no limear do do máximo que ele consegue, é algo que fica algo que vocês têm recorrentemente no homecore ali acontecendo ou é algo que já aconteceu no passado e parou de ocorrer? Porque a gente vai adicionar mais chamada HTP aqui de um jeito ou de outro, por mais que o cash  
**Eduardo Costa:** Olha, dá o o erro ele é bem característico assim, né? Ele ele ele ele gera aquele Acho que a gente pode ver se ainda tá acontecendo, mas é, parece que tá, tô tentando ver nos logs aqui. Ainda acontece, mas um número muito baixo assim. Então, antigamente era bastante assim. Mas hoje praticamente não acontece aqui olhando. Então, até porque tá rodando com quer ver? Tem, acho que nossa, tem muitos pods aqui. Eh, é, tá rodando com uns 20 pods web, assim, é, além dos que são separados para processamento assíncrono, né, do CAFC, do S kick, mas eh tem quatro agora.  
**Ronaldo Dias:** Caraca, o Fobos e o Sid Kick, né?  
**Aurelio Saraiva:** Так.  
**Ronaldo Dias:** Vocês t os três profiles também? Eu nem não sei se isso aí já tinha antes.  
**Eduardo Costa:** O pessoal dividiu a parte web em dois. Ele tem um point que é mais crítico que eles preferiram dedicar pod só para atender uma única requisição.  
   
 

### 00:09:41

   
**Eduardo Costa:** Então tem tem esses quatro perfis, dois tipo web, um do Cafka, né, que é o Fobos e o Sid Kick.  
**Ronaldo Dias:** Boa, né? É parecido com HCOR.  
**Eduardo Costa:** Bom, mas isso que a gente estava falando aí dos repositories e sobre por onde começar. A gente tinha falado de document que seria algo simples, mas person que provavelmente entregaria um valor maior. Vocês acham? Se a gente chegou a comentar mais sobre isso?  
**Aurelio Saraiva:** A gente não conversou mais sobre isso depois ali, não, tá? Mas eh é, mas eu acho que talvez dá para começar com pro Person, tá? Eh, eu tenho uma dúvida, por exemplo, document ali é que documentão, é tão simples que assim, eu não preciso nem criar o repositor aqui, tipo, eu vou lá e simplesmente substituo as chamadas inteiras, né, e passo a usar 100% document, né, tipo, e e até é relativamente simples, né, pegar o que tá no corro, né, e fazer um script e migrar pro migrar pr para document, né?  
**Eduardo Costa:** Sim.  
**Eduardo Maçan:** Mas anyway, isso é uma coisa que a gente vai ter que fazer em algum momento. momento, né? Tudo bem que não vai gerar muito aprendizado para paraa migração mais complexa, mas eh eu eu ainda gosto muito do da gente ter um quick win para pro time ganhar confiança tendo entregue alguma coisa, mesmo que seja simples.  
   
 

### 00:11:13

   
**Eduardo Maçan:** Eu pelo menos talvez paralelizar uma uma ter alguém olhando para isso e e a gente e fazendo mais complexo ali em paralelo pudesse ajudar na moral geral assim, sabe?  
**Aurelio Saraiva:** Uhum.  
**Apresentação de Aurelio Saraiva:** Er  
**Aurelio Saraiva:** Não pode ser. Não vejo problema, tá? Começar pro document, tá? É só essa questão de entrega de valor mesmo, tá?  
**Eduardo Maçan:** É, não, eu eu não colocaria 100% de esforço em documentos de cara, mas assim, a gente fala, ó, tenho aqui uma coisa, porque a gente pode começar olhando aqui, a gente pode pôr alguém ali para fazer isso e  
**Aurelio Saraiva:** Mas eh mais facilito, tá? Eu acho que eh  
**Eduardo Maçan:** e compartilhar com o o restante do time, o que tá acontecendo e vendo o que que o time tá decidindo. Eu acho que é é uma seria uma boa estratégia. Hã, sim.  
**Aurelio Saraiva:** é eu eu não dividiria, tá? Eu colocaria o time inteiro paraar, tá?  
**Eduardo Maçan:** Ah, é, é seria uma pessoa.  
**Ronaldo Dias:** É porque o time é pequeno também, né?  
**Aurelio Saraiva:** É, é pequeno.  
   
 

### 00:12:04

   
**Ronaldo Dias:** Porque são três pessoas. Se eu colocar é, é ruim.  
**Aurelio Saraiva:** É, então e mas é importante que o time é se eu for e eu vou botar um kicinho para uma pessoa se sentir confiante, não time, né?  
**Ronaldo Dias:** Putz, a pessoa sozinha é ruim.  
**Eduardo Maçan:** É, mas aí a gente tem que ter uma uma janela bem curta, né?  
**Ronaldo Dias:** Eu tô preferindo ir para direto para pra Person, talvez.  
**Eduardo Maçan:** A gente não pode, a gente tem que resolver documento em, sei lá, uma semana  
**Aurelio Saraiva:** Uhum. Sim.  
**Ronaldo Dias:** Vai que a gente patina um pouquinho em documents e a gente descobre que não é tão simples quanto a gente pensou e a gente já começa com aquele gostinho talvez ruim de pô gente, talvez passou do time box  
**Eduardo Costa:** Так.  
**Ronaldo Dias:** que a gente gostaria. Melhor a gente botar energia onde onde o valor tá maior, sabe?  
**Aurelio Saraiva:** Faço opinião?  
**Ronaldo Dias:** Sei que vocês acham.  
**Eduardo Costa:** É, o que pode deixar mais complexo é, por exemplo, a gente migraria o histórico, todo passado ele iria pra plataforma também.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Isso muda muito no esforço, né?  
**Ronaldo Dias:** Eh  
**Eduardo Costa:** Porque hoje a estrutura que que o Core usa para guardar os documentos, inclusive tá em uma outra conta da Amazon, né?  
   
 

### 00:13:19

   
**Eduardo Costa:** Não é a mesma conta, acredita, é uma conta bem fácil, antiga, etc. Eh, aí é um histórico de vários anos, né? Então, teria que ver essa estratégia de mover esses arquivos, né? Como seria. Então, se se limitar somente o que é novo for para lá, acho que diminui bastante esse escopo.  
**Aurelio Saraiva:** O os documents Estão tudo dentro de atestment aqui. Onde que tá o mesmo? Lembra?  
**Eduardo Costa:** M. É, procura aí a a a attachment  
**Aurelio Saraiva:** Tá centralizado, não tá? Ah, dois,  
**Ronaldo Dias:** no homealizado de attachment  
**Eduardo Costa:** attachment service. Tá em boundaries boundaries case e documents. É, acho que a parte mais simples é isso, né? Onde ele coleta a URL pública ou ele faz o upload ali no S3.  
**Aurelio Saraiva:** M.  
**Ronaldo Dias:** Tem metadados. do de documents também em alto no de home a gente tem alguns betadados que a gente inclui no documento.  
**Eduardo Costa:** Hum. É, eu não não me recordo não. E assim, hoje já tem algum tempo, até anos, que uma parte dos documentos já vai pra plataforma, né?  
**Ronaldo Dias:** Ora  
**Eduardo Costa:** Só que não são todos. Então são só os documentos de documentos de identidade, de renda, de residência, né?  
   
 

### 00:15:21

   
**Eduardo Costa:** S3. Hoje ele replica, o core manda pro S3 e também o Core repassa pra plataforma que manda para outra S3.  
**Aurelio Saraiva:** Ага.  
**Eduardo Costa:** Só que quando a gente fala de os documentos de uma application, os documentos que sobem ali no MDO, tem vários outros, né? Tem documento de laudo de veículo, documentos de formalização, documentos de crédito, boletos.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** Aí todos esses outros ele não tá replicando pra plataforma. Então, uma parte já está e outra parte não. Então, inclusive já tem aí algum fluxo, alguma integração para enviar paraa plataforma. Só que assim, apesar de ele enviar aqueles três, na hora de ler o core, ele leu o dele, né? Então, eh, ele e essa parte não foi modificada também.  
**Ronaldo Dias:** É porque eu acho que aqui caminhos possíveis ou a gente migra o histórico, porque não dá para ficar sem com um período tão recente de de documento, né?  
**Eduardo Costa:** Ah.  
**Ronaldo Dias:** Diferente dos outros de person asset que a gente tem um período de salá de anos aí, né? Se a gente mudar agora para para começar a escrever e mudar a leitura, a gente vai ter, sei lá, semanas.  
**Aurelio Saraiva:** É, não, mas me parece um pouco a assim, tá?  
   
 

### 00:16:25

   
**Ronaldo Dias:** Pass muito Ja.  
**Aurelio Saraiva:** Me parece um pouco mais simples, né, assim, colocar todo mundo para escrever em document, tá? e depois passar a consumir tudo de document, né? Eh, migrando tudo, né? Porque a gente vai lá assim de certa de certa forma docum é muito mais limitado. A gente vai lá cria um script, né, que pega tudo do que tá no muito fácil e move ele para pra outra estrutura, tá? Eh, isso vou ter que ser via script padrão, né? Por quê? Porque eu tenho que passar pelo IPI de document, né? Não adianta eu mover de uma S3 para outra S3. Por quê? Porque do tem registro no bucket de dados, então não é só o registro na S3, né? Se fosse só registro na S3, eu movia o bucket inteiro e resolveria, né? Só que eu preciso dos metadatados, né? Então para isso eu preciso passar pela pela estrutura de API. Então assim, ele vai lá cria um script, migra, não precisa migrar todo, tá?  
**Eduardo Maçan:** Seria Yeah.  
   
 

### 00:17:24

   
**Aurelio Saraiva:** E vai lá migra de um ano, gente. Vai lá, pega tudo de um ano para trás e migra, tá? Só para não aumentar o volume, tá? E agir assim tem contrato ali só do assinado.  
**Ronaldo Dias:** Será que a gente não precisa ter o contrato? Eu não sei se tem uma questão regulatória.  
**Eduardo Maçan:** Seria, não seria de repente uma alternativa a gente fazer essa essa migração sob demanda, tipo, pediu alguma coisa que não tá lá, a gente faz a requisição pro antigo e atualiza.  
**Eduardo Costa:** ficar salvo. Sim.  
**Eduardo Maçan:** Pelo menos para pelo menos para pra gente ganhar tempo e fazer uma migração em lote depois.  
**Ronaldo Dias:** Pode ser.  
**Eduardo Maçan:** Yeah.  
**Aurelio Saraiva:** Que você acha aqui?  
**Apresentação de Aurelio Saraiva:** Er  
**Eduardo Costa:** É, pode ser uma boa, sim. É porque hoje, inclusive, hoje nas tabelas do de documento, tem lá uma coluna que relaciona o documento do core com o documento de plataforma, né, que acho que no passado o pessoal já criou pensando nessa migração. Então, eh, então assim, dá para saber se esse documento ele foi eh sincronizado em plataforma ou não. E aí poderia ser uma estratégia como essa, sabe? Se documento ainda não foi, eu faço o processo e aí eu já talvez já passo a retornar de outro.  
   
 

### 00:18:52

   
**Eduardo Costa:** Dá para fazer sim. Até porque se a gente for transferir tudo, tem custo, né? transferência de arquivo n S3, não sei se seria algo tão alto, mas seria um processo bem extenso também com custo.  
**Eduardo Maçan:** A gente lá no OLX, a gente teve um uma dessas que era quando a gente resolveu trocar o formato padrão de imagem de JPEG para eh fugiu agora o o novo formato que a gente usou da WebP. a gente mudou para, tinha um outro lá que era até comprimia até mais, mas a gente acabou achando que era o custo era a benefício era melhor comp. E aí a gente tinha, sei lá, gigas e gigas de imagens que a gente teria que reprocessar e migrar. Eh, o custo assim eh eh era proibitivo, pelo menos no ano que a gente tava querendo economizar, né, a gente não ia conseguir fazer porque o o custo ia ficar no ano que a gente precisava economizar e o benefício ia ficar no ano seguinte. Aí a gente acabou colocando inspiração no automática, no bucket e falar, vamos deixar esse negócio ir acabando sozinho ao longo do tempo. E aí essa estratégia da gente fazer a conversão da imagem na hora que precisava dela foi o que a gente usou para balancear, né?  
   
 

### 00:20:17

   
**Eduardo Maçan:** Então acho que é, pelo que eu me lembro da minha experiência, migrar de um bucket para outro e fazer essa num volume muito grande, dependendo do volume de arquivos, não compensava.  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** E aí acaba sendo melhor fazer uma coisa automática e deixar morrer ou chegar num momento e falar: "Olha, a gente já não tá mais processando essa histórico, a gente não tá mais consultando o histórico." Eh, então agora é um momento de cortar e e falar: "Ó, daqui para trás a gente nem precisa mais". M.  
**Ronaldo Dias:** Boa. E uma dúvida, galera, eu lembro de ter visto uma vez em documents, tem um fluxo, quando você manda para documents, ele vê que é um documento de alto, ele devolve pro core. Esse fluxo funciona só para esses documentos que você listou aí, Edu, ou é para qualquer um? Ou isso não funciona?  
**Eduardo Costa:** não funciona. Eh, hoje tem alguns fluxos. Eh, por exemplo, se o documento ele é enviado a partir da web, que é experiência do cliente self servicing, primeiro ele é inserido em plataforma. Aí a partir de plataforma que existe um fluxo para replicar pro core. É algo, por exemplo, que se a gente já fizer a leitura, né, sempre em plataforma pode remover.  
   
 

### 00:21:43

   
**Eduardo Costa:** O mesmo vale em B2B, né? Quando tem um fluxo de parceiros, que aí os documentos podem ser inseridos via API, a estrutura de B2B, ela salva direto em plataforma e aí também tem esse processo que replica pro core. E aí por fim tem o outro fluxo que é pelo WhatsApp, né, que é a camada ali do do Hermes, etc., que é a mesma coisa. Eh, primeiro o quando o cliente manda ali um documento via WhatsApp, ele é propagado paraa plataforma e depois vai pro core. Inclusive, esse ponto é algo que o pessoal tá conversando para mudar agora, porque por causa da migração do íris, então poderia já aproveitar para já deixar parte do fluxo novo já. Então, existe isso e e se a gente de fato padronizar uso só em plataforma, são coisas que a gente poderia remover, sabe? essa replicação inversa, né, que é de plataforma pro  
**Ronaldo Dias:** Boa. Porque eu tô pensando que acho que isso pode ser um problema, principalmente se a gente for migrar pra gente não cair numa referência cíclica, né? Eu crio lá e ele devolve para mim. Eu crio lá, ele devolve para mim. Poderia ser o efeito que a gente encontraria.  
**Eduardo Costa:** É, é, aí tem que ter aquele controle, né? Se um é que é que assim, o o registro na tabela do core, eu acho que ele vai continuar existindo, né?  
   
 

### 00:23:08

   
**Eduardo Costa:** Ele só não vai, ele só não vai, o core só não vai ser responsável por fazer o upload no S3, digamos assim. Então, esse registro na tabela só tem que garantir ali que ele tá referenciando corretamente o o ID de plataforma.  
**Ronaldo Dias:** Tá bom. Bom, acho que deu para pegar uma ideia do que a gente, de como seria o caminho em documents.  
**Eduardo Costa:** M.  
**Ronaldo Dias:** Só tô com um pouco de receio. Não sei se é uma semana, gente.  
**Aurelio Saraiva:** É, não, uma semana não.  
**Ronaldo Dias:** É, não é, acho que é um pouco mais. E aí?  
**Eduardo Maçan:** Não, mas é legal a gente a gente ter ali um overview do que a gente precisa fazer em cada um desses domínios, né?  
**Ronaldo Dias:** Ali bo  
**Eduardo Maçan:** Anyway, eu acho que isso aqui é a gente tem que fazer uma desenhar uma estratégia inicial para cada um deles e depois a gente vai validando também com o time, né, e priorizando. Mas eu eu concordo que parece que o é mais simples porque tem menos dependências, mas a hora que a gente olha um pouquinho mais ali tem um trabalhinho também. Yeah.  
**Ronaldo Dias:** tem detalhes ali, né? Só botando talvez um, não sei se facilitaria algo. A gente tava falando, a gente olhou para documents e olhou para person, né?  
   
 

### 00:24:21

   
**Ronaldo Dias:** Eh, a LAAP e o asset, será que seria um intermediário com maior valor, um desafio menor? Ou será que tá tudo muito misturado assim como person nas entidades ali?  
**Eduardo Costa:** Eu acho que a pode ser algo mais fácil do que persons, mas para mim a application vai ser o mais difícil de todos. E se for escolher em complexidade eu deixaria para depois.  
**Ronaldo Dias:** Tá.  
**Eduardo Costa:** M. Porque assim, o application é onde a gente mais vai ter que fazer um estudo do tipo, será que eu preciso desse dado mesmo?  
**Ronaldo Dias:** É que eu pensei nela por menos campos, mas talvez são os campos que estão mais pulverizados, né?  
**Eduardo Costa:** Por exemplo, hoje o core ele salva um monte de dados de crédito.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Talvez não precisa. A grande maioria desses dados já dá para pegar de crédito fin risk plataforma. As simulações de price também dá para pegar de lá. Então, e e é onde tá mais pulverizado mesmo. Se a gente pensar no domínio ali da application, é onde tá mais espalhado em tabelas. Então, eh, acho que vai ser um trabalho maior, assim. Seria bom a gente fazer application depois já ter a experiência de ter migrado um deles, seja a pessoa ou seja o deet, por exemplo.  
**Ronaldo Dias:** О.  
**Aurelio Saraiva:** É, e eu acho que, e aí pegando o gancho da da da Lap, né?  
   
 

### 00:25:47

   
**Aurelio Saraiva:** Eh, eu acho que a gente vai por etapa sem migrar a Láp completamente, tá? Que eu quero dizer comó, a gente tem blocos dentro da de contexto dentro da Láp, né? Por exemplo, a LAP, eu posso salvar todos os dados da proposta que PR retornou, sabe? Então, beleza. Eu vou focar, por exemplo, no cor em como transferir aí lá para LAP, mas o restante dos dados ainda tá no corpo, beleza? Mesmo que a lap fique incompleta, né? Eu vou consultar lá como se fosse só um banco de dados, eh, dados de dados bancários, né? Eu vou transferir isso paraa LP, né? Vou tirar tudo cor, né? E assim a gente vai por etapa, né? Então eu acho que a LAP vai ter que fazear bastante, né?  
**Ronaldo Dias:** Boa. Então temos talvez o asset como algo mais simples, mas eu acho que será que é o mais simples que justifica a gente talvez não ir para É, K,  
**Aurelio Saraiva:** É, a gente tem que ver que assim, ó, em três meses a gente vai ser bem puxado, tá? A gente vai conseguir escolher como mais um, tá gente?  
   
 

### 00:26:54

   
**Aurelio Saraiva:** É bem real assim. É, então a gente tem que escolher ou a gente vai para asset ou a gente vai para pers, né? Olha que e olha se se escolher pers no limear, né, do do tempo, né, que ele é um pouco mais denso, né, de contexto.  
**Ronaldo Dias:** eu acho que nesse cenário é melhor acabar o quarter com do que com a, né?  
**Eduardo Costa:** Угу.  
**Aurelio Saraiva:** Sim, sim. Até porque Persona, tem uma estratégia global, acreditas, que era o de user account, então tá mais alinhado. Quando a gente olha só para é como a gente olha só para ele não tá tão eh alinhado em termos de estratégia.  
**Ronaldo Dias:** Tem mais reúzinho aqui. Вот.  
**Aurelio Saraiva:** Beleza, sabemos que é eh temos, claro, que temos que centralizar, mas no momento a gente não tem nenhuma estratégia para fazer isso, né? Quanto peça, a gente já tá mais já tem uma uma frente nisso, né? mais fácil de justificar, né? Por que que a gente foi por ali?  
**Eduardo Maçan:** Dá para rodar esse o core localmente.  
**Eduardo Costa:** Eh, dá sim. Não sei se o tempo evoluiu e muitas coisas quebraram, mas sim, dá sim.  
   
 

### 00:28:27

   
**Aurelio Saraiva:** É, talvez 100% uma palavra difícil. Dá fazer uma request ou outra talvez ali.  
**Ronaldo Dias:** Acho que geralmente o problema costuma ser o que bate no Cafkaa, né?  
**Aurelio Saraiva:** Não diria sempre.  
**Ronaldo Dias:** que vai pro cáfico costuma dar problema, mas pelo menos o homecore, mas o homecore roda local, roda em docker também dá para rodar local em ou em Docker.  
**Eduardo Maçan:** Eu gosto coisas locais em Docker.  
**Ronaldo Dias:** Então é é mais prático. Então, gente, só para ver se a gente bate o martelo aqui, eh, documents e person depois, ou será que só person? Eu tô muito mais no feeling de vocês aqui do tamanho de person, tá? Porque eu vou ter que começar a me debruçar ali com a galera para entender um pouco mais a fundo.  
**Aurelio Saraiva:** Угу.  
**Ronaldo Dias:** Então, tô bem vendido aqui de dimensionamento. Documents talvez ficou um pouco mais claro ali, até porque é bem mais simples, né? Vocês acham muito arriscado a gente não caber person período?  
**Eduardo Maçan:** Eu tô achando que como o Person maior, a gente deveria começar o quanto antes. Eh, agora pensando aqui, né, comparando o que a gente tá falando de documents e de persons, documents parece que tem um caminho mais fácil de de desenrolar.  
   
 

### 00:29:52

   
**Eduardo Maçan:** Eh, me preocupa um pouco assim, a gente eh será que a gente tem todo o conhecimento, toda a clareza que a gente precisa ter nesses outros domínios? Se a gente não tem, a gente deveria investir no entendimento deles o quanto antes pra gente poder ter um pouco mais de de mencionamento, de, né, de estimativa do que vai ter que fazer e do tempo que a  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** gente tem, né? Então eu eh eu tô alternando entre documents primeiro e persir nesse momento agora eu tô em pers primeiro.  
**Ronaldo Dias:** O sea,  
**Aurelio Saraiva:** Tá. É porque assim, eh, Docim não é uma algo tão assim, eu acho, eu diria que ele é trabalhoso, mas não complexo, tá?  
**Eduardo Maçan:** Ó, e não traz  
**Aurelio Saraiva:** Eh, e eu acho que ele pode, ele pode ser tocado pelo time de Foundation ali, o Call Foundation, né? eh, na continuação dele, sabe, como um dos itens que esse time tocaria, sabe? Porque assim, eh, eu não não faz sentido o Corf deixo cuidar só de workflow, né? Senão seria cor workflow, né?  
**Eduardo Maçan:** Ne.  
**Aurelio Saraiva:** Eh, e eu acho que ele vai cuidar de mais coisa, né?  
   
 

### 00:30:53

   
**Ronaldo Dias:** Eh  
**Aurelio Saraiva:** Então, assim, o time my tá vindo para poder ajudar a a acelerar o uso de plataforma ali, né? Mas depois quem vai cuidar da fundação vai ser o confundation, que aí ele vai pegar esses itens que estão inacabados aí, né? e vai finalizar, né? Então eu deixaria para esse outro time de Fationo, né, pro quarto que vem, né? Eh, e aí o motivo de migration aqui a gente foca na inversa.  
**Ronaldo Dias:** Eh  
**Eduardo Maçan:** É, eu tô vendo que provavelmente o ano que vem vai ser o ano em que a gente em que faz sentido a gente falar de um de um time que olha pra pra fundação de auto, não só de autoecity. Então, eventualmente eh esse time a gente aporta algumas pessoas de de alto fim também e faz um grande time de evolução do nosso, entre aspas core. Mas enfim, e eu acho que assim tem e esse time como ele vai ter um papel consultivo e parcialmente assumindo algumas coisas ali para evoluir o que é necessário paraa entrega dos times customer facing, eh, digamos que se seja 25% do do tempo deles, né? O restante vai ser a evolução dessa plataforma.  
   
 

### 00:32:16

   
**Eduardo Maçan:** Acho que cabe a continuidade do projeto, mas aí é uma coisa que a gente tem que também negociar, deixar claro que é a estratégia que a gente vai seguir ali para todo mundo depois. Concordo.  
**Ronaldo Dias:** Então, boa, gente. Eu também tô preferindo focar um pássaro na mão aí em personando. Todo mundo confortável da gente iniciar então com person. Foco total no principal ganho.  
**Eduardo Costa:** Угуm.  
**Aurelio Saraiva:** M.  
**Ronaldo Dias:** Acho que é mais seguro.  
**Eduardo Costa:** Sim. Uh.  
**Ronaldo Dias:** Perfeito.  
**Eduardo Maçan:** E e eu tô puxando reuniões também com o pessoal lá do do Devin lá. Eh, eu vou envolver vocês no para ver se que a gente consegue de repente e eles dizem que assim, o diferencial deles com os demais é que eles têm ali um grupo de eh sucesso, né, de de do do cliente lá, que ficaria do nosso lado acompanhando, sugerindo e ajudando a gente usar melhor a ferramenta deles pro nosso propósito. Então, de repente vale a gente experimentar. Eu vou envolver vocês nessas conversas. Eles perguntaram se a gente teria um tempo amanhã, mas eu ainda não olhei minha agenda.  
**Ronaldo Dias:** Boa, show de bola.  
**Eduardo Maçan:** Vou responder agora.  
   
 

### 00:33:33

   
**Ronaldo Dias:** E pessoal, eu vou puxar refinamentos com os times amanhã, tá? Hoje à tarde eu coloquei um bloco grande pra gente firmar combinados, se estruturar, se organizar em processo, como que a gente vai trabalhar, né? Eh, e pretendia já colocar um um refinamento pra gente começar a escrever backlog amanhã.  
**Aurelio Saraiva:** الله  
**Ronaldo Dias:** Vocês querem estar envolvidos? Não, posso colocar de opcional se vocês quiserem ou se vocês quiserem fizerem questão de tal, eu procuro até um espaço que funcione para vocês, como vocês querem aí tentar tocar.  
**Aurelio Saraiva:** Eh, eu acho que nesse primeiro momento eu acho que é importante, tá? Pelo menos no começo aí, tá? Assim que o time engajar aí acho que eu e aí não se vocês aí mais e tanto no diariamente, né?  
**Ronaldo Dias:** deixar mais solto, né? p\*\*\*\*. Eh, então amanhã, no período da manhã, eh, tem algum horário que vocês, provavelmente agenda de vocês estão tomadas, eh, algum horário que eu possa atropelar, que não dá para que não é manobrável ou que é manobrável, no caso.  
**Eduardo Maçan:** Para mim, das 8 às 10 tá tá mega tranquilo.  
**Aurelio Saraiva:** para  
**Eduardo Costa:** Eh, eu e eu e o Aurélio a gente tem uma entrevistas nove.  
   
 

### 00:34:51

   
**Eduardo Costa:** Eh, é, depois eu tenho algumas agendas. Eu não sei como que tá Aurélio, né?  
**Aurelio Saraiva:** É, eu tô olhando aqui. Eh, eh, eu acho que assim, eu só não posso nesse horário aqui do do que eu do comentou, tá? Das 9 e às 10, tá?  
**Eduardo Maçan:** Aliás, eu acho que eu vou eu vou bloquear o seu horário das 10 às 11 também. Orélio que tem aquela ten retorno pro Sérgio da discussão de arquitetura de seguros. Eu acho importante você tá com a gente lá amanhã às 10. É tanto que eu tanto que eu tenho, na verdade, o material que eles estavam preparando tava bem cru.  
**Aurelio Saraiva:** Quando que vai ser?  
**Eduardo Maçan:** Eu tenho que arranjar um tempo para olhar isso com eles hoje. Inclusive, a gente a gente vai ter uma reunião no final do dia para ver o material. Eu tenho que antes disso, sei lá, almoçar esse material, alguma coisa assim.  
**Aurelio Saraiva:** Que que horas que esse retorno aí? Você falou?  
**Eduardo Maçan:** Amanhã às 10 da manhã, horário de Brasília. Eu vou vou vou colocar você no invite.  
   
 

### 00:35:56

   
**Aurelio Saraiva:** Ah, tá.  
**Eduardo Maçan:** Tá seguros arquitetura, nome você não tá na reunião ainda? adicionando isso.  
**Aurelio Saraiva:** Ah, tá. O de seguros, né? Tá, tá. Não, beleza. Eu tô É que tem tanta tanta eh reunião de arquitetura.  
**Eduardo Maçan:** Não, a gente tá discutindo tanta arquitetura aqui que fica até difícil, né? Eu adicionei lá do tempo.  
**Ronaldo Dias:** Tá, gente, eu não sei que horário que o time começa, então eu não sei se eu colocar muito cedo, se eu se eu tenho alguma restrição de horário, é o ponto que eu vou descobrir hoje no team build com eles.  
**Aurelio Saraiva:** O mais legal é o time começar 6 da manhã, tá? Eu queria dizer isso.  
**Ronaldo Dias:** Quem começa às 6 da manhã?  
**Aurelio Saraiva:** O mais legal seria que o time começasse 6 de amanhã.  
**Eduardo Costa:** O o Aurélio começa 6 da manhã.  
**Ronaldo Dias:** Ah, tá. Ah, não. Aí não tem como. Aí não tem como não. Aí eu vou ficar de aí já pegou.  
**Aurelio Saraiva:** Começou desmotivado esse aqui.  
   
 

### 00:36:43

   
**Ronaldo Dias:** Porque aí eu eu sou noturno. É mais fácil você falar para eu ficar acordado até às 6 da manhã do que eu acordar às 6 da manhã.  
**Eduardo Maçan:** Put, eu tô eu tô mais pro pro matutino. Eh, só que ultimamente eu agora tô tentando recuperar a minha forma física das 6:30, 6 da manhã até hoje eu comecei às 6:30, cheguei em casa às 7, fiz tudo correndo, entrei aqui com vocês às 8, né?  
**Ronaldo Dias:** Eu não, eu eu não vou falar que eu sou porque eu tô parado, mas eu era um corredor noturno.  
**Eduardo Maçan:** Mas tô lá firme. Vou voltei agora para valer.  
**Ronaldo Dias:** Eu sempre corri à noite.  
**Eduardo Maçan:** Nossa.  
**Ronaldo Dias:** Boa noite.  
**Aurelio Saraiva:** É, eu também, eu também corria.  
**Ronaldo Dias:** Eu tenho muita disposição.  
**Eduardo Maçan:** Eu eu tentei, mas eu eu tentei várias vezes, mas eu sempre tinha performava muito pior à noite do que de manhã.  
**Aurelio Saraiva:** corri à noite também de manhã  
**Ronaldo Dias:** É, às vezes tem o efeito do cansaço do dia, né? O dia muito puxado, você chega no fim do dia, você não tá na mesmo no mesmo pique ali, né?  
**Eduardo Maçan:** Exato.  
   
 

### 00:37:35

   
**Ronaldo Dias:** Mas eh é o horário que eu tô mais disposto para fazer as coisas. Mas bom, gente. Então, só para pensar aqui em blocos, tá? Eh, Aurélio, eu consigo sua disponibilidade ali das 11 ao meio-dia, pode ser?  
**Aurelio Saraiva:** Sì.  
**Ronaldo Dias:** E aí o Edu, que aí acho que não vai dar para, talvez, não sei se eu conseguir esse bloco todo com você e até porque eu preciso ver como é que eu vou me dividir com os dois times também, tá? Eh, um bloco do das 10 ao meio-dia. Aí se você quiser alternar com Aurélio ou se você quiser fic puder ficar nos dois, seria muito bom. Que aí talvez o que eu vou fazer, tá? Eh, vai ser meio difícil a gente deixar as coisas rodando porque são dois times ao mesmo tempo e eu não vou fazer tudo junto. É, são blocos separados, são temas bem diferentes. Então eu pensei em fazer primeiro um bloco, talvez onde tem menos discussão aqui, que é da parte de orquestração, que a gente no primeiro momento vai juntar as coisas. Eh, e aí qualquer coisa, se puder rolar, vocês acharem que faz sentido, eu faço das 10 às 11, por exemplo, com o time de foundation e a gente deixa uma hora e eu posso deixar eles rodando, continuando discutindo o caso e a gente pula para uma outra call do Cor Migration, que aí onde eu acho que a discussão é maior.  
   
 

### 00:38:51

   
**Ronaldo Dias:** Eh, e aí poderia estar vocês dois, faz sentido? Das 11 ao meio-dia.  
**Aurelio Saraiva:** Ah, beleza. Eh, eu assim, você pode me priorizar só nessa do de Pers, tá? Acho que o do do ali, eh, acho que tá mais tranquilo ali.  
**Ronaldo Dias:** Tá beleza.  
**Aurelio Saraiva:** Essa parte o Edu manja bem para quem também.  
**Ronaldo Dias:** Então pode ser do eu te coloco das 10 às 11 no como da parte de orquestração ali com com Core Foundation e aí você fica a seu critério barra possibilidade participar da outra das 11 ao meio-dia.  
**Eduardo Costa:** Tá bom. Tudo bem. Uhum. M.  
**Ronaldo Dias:** E aí, maçã? Não sei se você vai conseguir, vou te botar de opcional. Aí você entra, entra conforme aí a demanda aí.  
**Eduardo Maçan:** Vai colocando, vai colocando.  
**Ronaldo Dias:** Tá belê. Então, boa. Eu tô no desafio ainda, preciso cobrar a galera porque os birds não ficaram prontos. Eu f dois boards pro pessoal de eh PVM, eles estão priorizando lá. Mas eu descobri que PPMA consegue criar também. Então, talvez eu tenta tento correr pelas beiradas e peço um help ali se a gente não conseguir prioridade, tá?  
   
 

### 00:39:59

   
**Eduardo Maçan:** Fica à vontade, cara. Eh, e usa também, a gente tem uma, essa proximidade que a gente ganhou ali usa influência Так.  
**Ronaldo Dias:** Contato, né? Não, perfeito. Mas a gente se organiza.  
**Eduardo Costa:** Ô, Ronaldo, o pessoal anunciou ontem pro pras pessoas, né, essa estrutura de times e como que foi a reação inicial das pessoas assim, deu para ter algum feeling?  
**Ronaldo Dias:** Oi. Acho que receberam bem, tá? Acho que não senti aquela a síndrome dos que foram, a síndrome dos que ficaram, tá? Eh, parece que eh receberam bem, questionaram bastante. Rolou um ponto de preocupação com relação, principalmente o pessoal eh do Core Migration em relação ao tempo, né? enxergaram o tempo como algo curto para pro desafio, mas a gente já tentei dar uma tranquilizada ali, gente, a gente vai fazer um recorte de valor ali, priorizar o que é mais relevante. Muito provavelmente a gente vai olhar eh já chegamos a discutir talvez de direcionar todos os esforços em person. Eu adiantei um pouco disso, né? tem a possibilidade de olhar para outras coisas, mas talvez seja persona gente tentar focar em um assunto e garantir que a gente tem uma entrega no fim do período. Então, acho que esse foi o maior ponto assim que gerou um pouco de eh de preocupação, mas de resto a percepção foi positiva ali. Eu não conheço muito a galera, então eu não sei muito dizer eh com o meu perfil de cada um ali, né? Mas no geral, pelo que eu capturei, foi tranquilo na conversa, tá?  
   
 

### A transcrição foi encerrada após 00:41:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
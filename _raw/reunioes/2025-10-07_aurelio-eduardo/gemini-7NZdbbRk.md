# ð Anotações  

 7 de out. de 2025

## Aurelio / Eduardo

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://www.google.com/calendar/event?eid=Zml2OGIxNWxjcDNiNDNmNG8xYjYya2w2MzJfMjAyNTEwMDdUMTQwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.7ybmih2wrep0) 

  

### Resumo

Eduardo Maçan e Aurelio Saraiva discutiram a alocação de tempo de Aurelio Saraiva e os desafios do projeto de alta, incluindo a fragmentação de dados e a sobrecarga do core. Eles exploraram estratégias de cache proativo e de migração para o domínio core, com Aurelio Saraiva explicando o conceito de repositório e suas limitações. Eduardo Maçan mencionou o uso de ferramentas de IA para migração e forneceu uma atualização sobre a busca por um talento para a vaga de Principal de Auto.

### Detalhes

  - **Alocação de Tempo do Aurelio Saraiva** Eduardo Maçan perguntou a Aurelio Saraiva sobre a descrição de sua alocação de tempo nos últimos meses, para fins de rateio em diferentes "beus". Aurelio Saraiva estimou sua alocação em 30% em user account, 40% em CDJ tools, e cerca de 10% no projeto de alta, com o restante distribuído de forma variada devido a reuniões diversas ([00:00:00](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.wic3fakyztdt)).
  - **Desafios do Projeto de Alta** Aurelio Saraiva e Eduardo Maçan discutiram o projeto de alta, com Aurelio Saraiva descrevendo-o como uma "encruzilhada" devido à fragmentação dos dados em múltiplas tabelas, com informações duplicadas em vários locais ([00:03:02](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.jwva3hkvtvt0)). Aurelio Saraiva mencionou que uma estratégia de requisitar o repositório para escrever no banco de dados e na API poderia derrubar o core, que está em Ruby em uma versão antiga e já apresenta problemas de excesso de requisições HTTP ([00:04:28](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.cq1hte4lqc9p)).
  - **Estratégias de Cache Proativo** Eduardo Maçan sugeriu uma estratégia de cache proativo para reduzir a necessidade de requisições durante a migração, onde as estruturas de dados mais importantes seriam mantidas em memória e atualizadas proativamente a cada mudança ([00:05:36](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.ul20or5jg2mc)). Aurelio Saraiva concordou que essa é uma alternativa viável, onde, ao fazer uma escrita, os dados poderiam ser gravados no cache ([00:06:55](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.z9spgu7u8itn)). Eduardo Maçan comparou essa estratégia ao funcionamento da Editora Abril, que utilizava um cache proativo quase infinito para gerenciar conteúdos de alta demanda ([00:07:41](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.ndr7u7dyqhlw)).
  - **Estratégias de Migração para o Domínio Core** Aurelio Saraiva e Eduardo Maçan exploraram alternativas para a migração. Aurelio Saraiva indicou que a alternativa provável será usar requisições com cache, apesar de tentarem evitar esse caminho inicialmente. Eduardo Maçan expressou preocupação em como a estratégia de migração para o domínio core será implementada tecnicamente, especialmente com a composição de dados de diferentes fontes ([00:10:08](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.24qstisgrflz)).
  - **Composição de Dados e Desempenho do Core** Aurelio Saraiva explicou que, ao consultar dados no repositório, serão necessárias três requisições em cascata para compor as informações, o que pode sobrecarregar o core, que não é "multitread" para lidar com essa escala ([00:11:16](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.sqq1xb8jdhsz)). Aurelio Saraiva também mencionou que a sincronização atual com a plataforma não é bidirecional ([00:12:18](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.rbccbc3snu8b)).
  - **Riscos da Sincronização e Fonte da Verdade** Eduardo Maçan questionou o risco de ler da plataforma enquanto o core continua escrevendo, visando uma sincronização com o menor atraso possível ([00:12:18](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.rbccbc3snu8b)). Aurelio Saraiva explicou que manter uma cópia dos dados no core sem transferir a responsabilidade para a plataforma como fonte da verdade pode levar a divergências de informações e que o core é seu maior consumidor interno ([00:13:30](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.xw32hw4m61xn)).
  - **Estratégia de Desligamento Progressivo** Eduardo Maçan propôs que, se a leitura for feita da plataforma e a escrita pelo core inicialmente, o core poderia, em um segundo momento, passar a escrever diretamente na plataforma, transferindo gradualmente a fonte da verdade ([00:14:32](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.mjuy1asm72na)). Aurelio Saraiva confirmou que a estratégia inicial envolve o uso de um repositório dentro do core para acessar e escrever dados, fazendo chamadas HTTP para o serviço de assets e combinando os dados para o MDO, com o uso de cache proativo para evitar bater constantemente na API ([00:15:59](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.2f339ucbk79)). Essa abordagem permitirá desligar gradualmente a sincronização por tabela, evitando duplicação de processos ([00:17:59](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.v0go8rcyyhpk)).
  - **Conceito de Repositório** Aurelio Saraiva explicou que "repositório" é um conceito de DDD e arquitetura hexagonal, onde uma classe é responsável por acessar e escrever dados, independentemente da fonte, isolando a aplicação de detalhes de SQL ([00:18:51](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.si3lg269jw9d)). Eduardo Maçan compreendeu que o repositório é um padrão de abstração que usa ORM internamente, mas também pode fazer chamadas HTTP ([00:20:03](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.jaspz329zkzd)).
  - **Limitações do Core e Potencial de Otimização** Aurelio Saraiva sugeriu que, apesar do core estar em Ruby em uma versão antiga, o problema de desempenho pode ser devido a uma configuração inadequada, visto que grandes empresas como Spotify e Shopify usam Ruby com alta performance. Aurelio Saraiva mencionou a possibilidade de investigar as configurações para otimização ([00:21:02](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.ykp0f4usthi5)). Eduardo Maçan relembrou o uso de ferramentas como Unicorn para gerenciar processos e paralelizar requisições no passado, e sugeriu estudar novamente essas abordagens ([00:22:14](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.6b3nze5wmhnf)).
  - **Uso de Ferramentas de IA para Migração** Eduardo Maçan mencionou a possibilidade de usar ferramentas de IA, como ChatGPT ou as ferramentas do Devin, para identificar e replicar padrões de migração, acelerando o processo ([00:22:14](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.6b3nze5wmhnf)). Ele acredita que, apesar da complexidade, o core possui uma "bagunça organizada" que pode ser desvendada com essas ferramentas ([00:23:28](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.35oyn7pg5orb)).
  - **Busca por Talento para Vaga de Principal de Auto** Eduardo Maçan compartilhou que a vaga de principal de auto ainda está aberta e lamentou a dificuldade de atrair um ex-colega da Globo devido aos custos de rescisão e bônus ([00:24:36](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.u87d1p1v0737)). Ele expressou otimismo em relação a um candidato, Felipe Sapateiro, que entrevistou e que possui experiência em migrações de mainframe para microsserviços no Itaú e conhecimento em DDD e C4 ([00:25:55](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.ncnq3slbcuy9)). Ele também mencionou outro candidato da OLX que será entrevistado ([00:26:54](https://docs.google.com/document/d/1UQwp1rGIZ7bRtanfUKliDDelhJquxnnJpwA7NZdbbRk/edit?ouid=108913238464406425154#heading=h.ubq70ctujdxu)).
  - **Próximos Passos e Reunião de Alinhamento** Eduardo Maçan e Aurelio Saraiva finalizaram a reunião com planos para o próximo encontro e o comunicado da Dani sobre o início das atividades de alinhamento . Eles esperam começar a reunir as pessoas no dia seguinte, com a ressalva de que Ronaldo estará indisponível pela manhã, mas poderia participar à tarde .

### Próximas etapas sugeridas

  - Aurelio Saraiva vai levantar o tamanho da informação armazenada e realizar testes para entender o limite do core e a questão do cache proativo.
  - Aurelio Saraiva vai manter Eduardo Maçan atualizado sobre a conversa com Edu.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DiePGIk2x7r4cIhp7oSFDxIXOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 7 de out. de 2025

## Aurelio / Eduardo - Transcrição

### 00:00:00

   
**Eduardo Maçan:** E aí, fala rapidinho uma uma coisinha aqui só.  
**Aurelio Saraiva:** E aí, Marcelo? Tudo bom?  
**Eduardo Maçan:** Eh, como é que tá a sua, como é que você descreve sua locação nesses últimos meses? O pessoal tá tá pedindo para eu quebrar você em diferentes beus aqui.  
**Aurelio Saraiva:** Já tô quebrando. Nossa, eu já tô quebrado. Já separar para para fazer rateio do do negócio coa pergunta.  
**Eduardo Maçan:** Então já tá quebrado. Eles estão pedindo para eu separar. Não, para é rateio. Pro rateio. Exato.  
**Aurelio Saraiva:** Eh, olha, eu acredito que eu devo estar aí uns, acho que uns 30% de user account, tá?  
**Eduardo Maçan:** Mhm.  
**Aurelio Saraiva:** Eh, 30% de user account, uns 40% ah em CDJ tools, né? E o restante tá aleatório, aí tá muito pingado, né?  
**Eduardo Maçan:** Tá, vou ver como é que eu traduzo esse restante aqui.  
**Aurelio Saraiva:** É que é que é que é bem difícil, né? Porque, por exemplo, por exemplo, sou uma reunião lá de infetura, surge uma reunião lá de sur hoje de uma reunião lá de fin, né?  
   
 

### 00:03:02

   
**Aurelio Saraiva:** E aí eu tô acabo entrando em vários em vários contextos aí, né? É, dá para botar também aí o do, eu diria que por enquanto eu tô uns 10% aí no naquela naquele projeto de alta, né?  
**Eduardo Maçan:** Sì. Tá, eu vou eu vou eu vou tentar ver esses esse colocar esses principais aqui, né? Autos de user accounts e os 20% ver como é que a gente aloca lá no múltiplo multiple builds, sei lá.  
**Aurelio Saraiva:** É, tem que ter alguma coisa assim, sabe? Porque tem tantas coisas ali rolando que é meio meio complicado, né? Começar a segregar esse beleza. Os máquinas dá para segregar assim mais ou menos, mas surge tantas coisas aí.  
**Eduardo Maçan:** Sim. Eh, e aí a gente avançou um pouquinho mais ali no no na discussão ali depois ou que que são as suas conclusões até agora desse primeiro sprint ali de mergulho  
**Aurelio Saraiva:** Ah, cara do, tá falando do alto, de alto, né?  
**Eduardo Maçan:** de alta?  
**Aurelio Saraiva:** Tá, cara, de alto, eu diria que tá, a gente tá se metendo numa encruzilhada ali. A gente, eu e a gente não conseguiu achar um o meio caminho ali que seja factivo ainda, né?  
   
 

### 00:04:28

   
**Aurelio Saraiva:** Vai ter que fazer algumas escolhas ali complicadas, né?  
**Eduardo Maçan:** O que que você acha que que tá mais complexo agora? Eu eu tava meio que eu tava meio que multitread no no momento que a gente tava discutindo ali, então eu não ouvi todas as os argumentos.  
**Aurelio Saraiva:** Uhum. É, o ponto ali é que a gente foi começar olhar, por exemplo, os dados de alto, né? E assim, ele tá muito, tá muito fragmentado, né?  
**Eduardo Maçan:** Eh  
**Aurelio Saraiva:** Em múltiplas tabelas diferentes, né? Eu ten eu tenho a mesma informação duplicada em vários locais diferentes, né? Em várias tabelas, né? E aí, beleza? A primeira outra opção é vamos colocar eh para fazer requisição no repositório, né, para escrever no banco de dados e também na API, né? Só que eh existe um risco de estratégia aí que dependendo do volume a gente pode derrubar o core, né? O cor tá em rub na versão antiga, né? ele já tá com os problemas lá de excesso de requisições HTP e isso tem chegado no limite dele, né?  
   
 

### 00:05:36

   
**Aurelio Saraiva:** E aí essa é a primeira estratégia, né? Porque, por exemplo, se eu tenho minha informação duplicada em quatro locais diferentes, né? Eh, eu tenho três, sei lá, quatro, cinco locais aí fazendo requisição, né? Mesmo que eu coloque uma camada de cash aí, né? Ainda ainda eh eu tenho uma volume alto, né?  
**Eduardo Maçan:** A gente não poderia, cara. Eh, quanto que ele tem hoje de de informação ali na armazenada? Vocês tá faz ideia do tamanho mais ou menos da É.  
**Aurelio Saraiva:** Tá muito bem, cara. Não posso, posso levantar, mas a gente tá falando de um bocad de 10 anos, né? Угуm.  
**Eduardo Maçan:** Pois é, mas de repente numa dessas a gente eh se a gente tiver uma ideia da volumetria dessa, a gente pode fazer uma estratégia de cash proativo, né? Tipo, você a cada mudança a gente já escrever isso no cash e ter assim essa a as estruturas de dados mais importantes todas em memória. E aí a gente reduziria drasticamente a necessidade de de pelo menos durante o tempo da migração, né?  
**Aurelio Saraiva:** Sim, sim.  
   
 

### 00:06:55

   
**Aurelio Saraiva:** Não, essa foi uma uma das ideias ali, né, que a gente levantou, né, eh, ainda a requisição, né, a gente colocava uma camada de cash, n, uma estrutura compartilhada, né? Então, assim, é uma é uma alternativa aí, tá?  
**Eduardo Maçan:** Só que, só que aí assim, não cas do tipo, você faz uma requisição e ela fica, né? Você, tipo, você jogar tudo paraa memória e toda vez que houver uma invalidação do cash porque alguma estrutura de dados foi atualizada, aí você já proativamente deixar no cash. É, é, é mais pull do que push, aliás, você é push do que pull.  
**Aurelio Saraiva:** Ah, não. Sim, sim, sim. É, se com certeza. Mas tem o tem o tem o cash, né? Por exemplo, se o cash tá, se não existe cash, a gente tem que fazer um cash, né? Mas toda vez que eu faço uma escrita, eu já posso praticamente escrever no cash, né?  
**Eduardo Maçan:** Tash. Exatamente, porque aí a gente desperdiça a memória, obviamente, porque você pode estar fazendo coisas que não vão ser consultadas depois ou erol, né, se você pré-aquecer o cash.  
   
 

### 00:07:41

   
**Aurelio Saraiva:** Não, não. Sim. Aham.  
**Eduardo Maçan:** Mas pelo menos a a gente tem um guard rail ali para pra questão de escala do putz, a abril, cara, abril só funcionava.  
**Aurelio Saraiva:** Uhum. Угуm.  
**Eduardo Maçan:** Ela foi toda feita com Ross e na época a plataforma, ela foi toda feita em Railos e e com microsserviços numa época que você não tinha muito muita biblioteca para se apoiar nisso, para paralelizar a requisição. Então, tipo, para renderizar uma home da exame, eram 30 segundos às vezes de um monte de requisição esperando chegar em série até montar toda tá home, porque tem uma uma votação que vem do serviço tal, tem um não  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** sei o que que vem do outro serviço. Aí lá o negócio só parava em pé porque por causa da Camai. E a Camai, eu lembro que tinha, eu até fui tentar usar isso na LX, mas o custo de invalidação de cash para você fazer essa gestão proativa no na WS era proibitivo. A Camai não, a Camai você conseguia tipo invalidar uma eh falar, mudou essa matéria aqui, invalida só essa matéria no cash.  
   
 

### 00:09:05

   
**Eduardo Maçan:** E e era por conta disso que a abril funcionava, porque tinha uma gestão proativa do do Crash e o Cash era meio que infinito, sabe?  
**Aurelio Saraiva:** Aham.  
**Eduardo Maçan:** não tinha inspiração nem nada assim. Tá lá no cash, tá lá no cash e você vai pegar de lá.  
**Aurelio Saraiva:** Aí é aí é bom, né?  
**Eduardo Maçan:** Aí aí assim, tipo, talvez a gente para poder contornar essas limitações, a gente tenha que usar alguma estratégia dessas. a gente otimiza no lado da requisição e desperdiça recurso. Tem que ver o quanto, claro, em memória, para armazenar tudo isso. Eu falo porque a Globo, cara, também tinha 100 milhões de contas, mas cada conta, cara, era um Jasonzinho ali, a estrutura básica dela de cabia muito em memória. Dava, teve uma época que a gente tava usando redis persistido. Eu quase falei assim: "Cara, vamos jogar fora o mongo e vou fazer tudo no redis persistido, que tá sendo melhor fazer direto."  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Eu tinha que achear tanto mesmo.  
**Aurelio Saraiva:** É, então não é essa alternativa, né? A gente tá colocando ali como opção, né?  
   
 

### 00:10:08

   
**Aurelio Saraiva:** A gente tava explorando outras, né? Que era algum tipo de reflexor para deixar de utilizar, centralizar em alguma tabela, né? Alguma coisa do do gênero, né?  
**Eduardo Maçan:** Aí assim, duas coisas.  
**Aurelio Saraiva:** Mas eh eu acho que a alternativa vai ser a gente usar usar requisição mesmo com com question. A gente tava tentando evitar esse esse caminho, né, né, porque eu impactaria maior ainda.  
**Eduardo Maçan:** É, mas o o que me preocupa mais, eu acho, nisso daqui, é entender como é que a gente vai fazer a a estratégia de migração pro pro coreo, a domínio, né?  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** Tipo, tecnicamente, como é que a gente vai de repente dizer que Persons agora vem do da plataforma e assets, entre aspas, agora vem do ainda vem do core, sendo que o core ele precisa de de compor essas duas fontes para para trabalhar, né?  
**Aurelio Saraiva:** É, então aí o repositório, né, que é o que vai acessar os dados. Tem uma tabela lá com tudo isso, tá? Tem uma tabela com dados de application, dados de persono mesmo tempo, tá? que que vai acontecer nesse cenário aí, tá?  
   
 

### 00:11:16

   
**Aurelio Saraiva:** Eh, quando eu bater nesse repositório para consultar os dados, né, eu vou ter que fazer três requisições, né, pegar o dado que eu quero e substituir o nome da o a coluna, né, na hora do retorno, né, do objeto pelo valor que eu quer. Então, tem que meio que fazer essas composições aí, né? São três requisições, né, em cascata, né?  
**Eduardo Maçan:** Tá. Aí, aí agora eu entendo por que a gente pode dar um uma treta no core, porque ele não é o cara mais multitread do mundo também para poder atuar dessa maneira com escala.  
**Aurelio Saraiva:** Não é, é, é que tá e funciona. Eita\! Não significa que a gente vai fazer tudo tudo ao mesmo tempo, tá? Tipo, a gente vai fazer o de o de asex ali, né? E podemos usar o cash tranquilamente, né? Uma vez que a gente transferiu tudo pro eh pro transferdo para lá, né?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** A gente pode pensar em outra estratégia de como é que eu descontinuo essa estrutura, né? E aí eu passo pro próximo componente.  
   
 

### 00:12:18

   
**Eduardo Maçan:** É, eu acho que assim, eu tava pensando muito sobre isso, né? Me parece que assim, a gente a gente já tem sincronização com a plataforma, né? Só que nem todos os dados estão lá.  
**Aurelio Saraiva:** Eh, isso a sincronização eh eh não é bidirecional, tá? Só vai, né?  
**Eduardo Maçan:** Então, mas qual o risco da gente tentar fazer alguma coisa, tipo passar a ler da plataforma e garantir a sincronização eh com o menor delay possível, sabe? Tipo, você escreve no no core e lê da plataforma no primeiro momento e depois a gente ir fazendo a porque era um pouco do que o refinim API fazia, não era?  
**Aurelio Saraiva:** Eh, sim. Eh, é um pouco o que ele faz, né? Eh, o ponto é que é assim, a gente já tem o negócio sincronizado lá, tá? Então, eh, a gente não vai estar de certa forma desretando o cor, né? A gente tá criando uma camada abstrata em cima dele e mantendo os dados dentro dele ainda. Ou seja, não é a fonte da verdade, né? Aí quando ocorre um processo, p\*\*\*, quebrou sincronização, quebrou um erro de validação, coisas assim, né?  
   
 

### 00:13:30

   
**Aurelio Saraiva:** Aquele processo meio que se perde, não existe recraite. Por quê? porque ele já foi persistido no CO e aí o fluxo construou, né? Eu não tenho uma camada de que me garante que que a informação ela foi escrita, né? Eh, e aí a gente acaba tendo muita divergência no na nas informações. Fora que eu eu mantenho os dados no core, né? Se eu se eu tô mantendo uma cópia no core ainda, né? Eh, eu não transferi o a resposta da plataforma, eu apenas usei a plataforma de réplica, né? Então, esse é o maior maior risco, né?  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** Porque assim, porque quem maior consome o cor é ele mesmo, não é nem coisas externas, né? É, é ele mesmo consumindo ele mesmo. Aí assim, se eu colocar lá para consumir de plataforma, por exemplo, se eu tivesse três, quatro serviços externos, né, do ecossistema que usam, por exemplo, a componente de de vistoria de veículo, tá? ele poderia tá consumindo os dados de veículo de ASEC diretamente e não do corpo, tá?  
   
 

### 00:14:32

   
**Aurelio Saraiva:** Esse é um exemplo aí que poderia poderia estar consumindo lá tranquilamente, tá? Não precisa mais consumir o corpo porque a gente tá lá, tem consistência teitual, mas a gente pode arcar com esse com esse problema, mas o maior função tá dentro do cor, né? A  
**Eduardo Maçan:** É que eu tava pensando assim, se porque se a gente o de raciocínio é, se a gente tá lendo tudo da plataforma e escrevendo tudo pelo core num primeiro momento, eh, me parece que assim, passar, deixar de escrever o core nele mesmo e fazer o core passar a escrever diretamente na plataforma seria o caminho para pra gente ir desligando e transferindo a fonte da verdade, porque assim, o consumo já estaria na plataforma, a escrita ainda não,  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Mas aí a gente moveria, trabalharia em mover a escrita do core direto pra plataforma, domínio domínio, se a gente conseguisse ter esse tipo de caminho, entendeu? Eu entendo que assim, a gente não estaria transferindo no primeiro momento, mas a gente estaria meio que pavimentando a estrada para depois a gente vir atrás, né? Quer dizer, eh, na verdade, a gente tá eh aplainando a estrada para depois a gente vir pavimentando, né?  
   
 

### 00:15:59

   
**Aurelio Saraiva:** Eh, eh, sim. Eh, eh, o maior do aí é a gente tentar rever isso aí, né? Eh, que assim, o ponto é que a gente não quer mexer no MDO, sabe? Esse é o maior dor. A gente não quer mexer no MDO. E aí o MDO ele v totalmente amarrado ao cor, né? Então eh eh logicamente eu vou ter que fazer o cover vir a próxima pro.  
**Eduardo Maçan:** Sì. Então, mas Sim.  
**Aurelio Saraiva:** Então isso isso é que a gente isso que a gente tem já já quer fazer de cara já. Então essa essa é a nossa primeira estratégia, é usar o repositório, né? Uma classe lá dentro do cor, né? Que ela acessa o banco de dados, né? Eh, e a gente vai usar ela agora também, além de acessar o banco de dados, ela vai fazer uma chamada no assets, né, para consultar os dados, né, e aí a gente vai fazer o me dos dados, né, do onde a gente precisar e devolver isso pro MDO, no end point onde tá sendo utilizado.  
   
 

### 00:16:55

   
**Aurelio Saraiva:** Então isso é que a gente vai fazer já aí nessa camada de requisição aí, vai ter que precisar do cash aí para poder evitar, ter que bater no na IPA o tempo todo, né? Tem um cash proativo aí, né? Eh, e aí quando rolar, por exemplo, uma escrita, né, eu também uso repositório, né, se eu faço update, eu faço create, né, parte dos dados eu vou salvar na tabela, parte dos dados eu vou salvar viapi, né? E aí assim, aí não tem como muito eu fugir da do processo de escrita. Escrita eu vou ter que mesmo fazer um pet, né?  
**Eduardo Maçan:** Então, e aí?  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Aí acho que a gente vai ter um um a gente tem um processo de de replicação acontecendo que ouve o core e leva pra plataforma. E aí a gente vai fazer essa essa migração que pararia a gente gravaria ao mesmo tempo no core e atualizaria na plataforma. a gente, como é que a gente resolve essa questão da sincronização? Porque para evitar a duplicidade da  
**Aurelio Saraiva:** É. Ah, é que tá no não vi entre duas publicidades, tá?  
   
 

### 00:17:59

   
**Aurelio Saraiva:** Por exemplo, se eu salvar lá, por exemplo, que o carro é é um Monza, né? Eh, então via cor, né, diretamente quando rolar a escrita na tabela lá, ele vai mandar o evento, né, e vai cair lá num serviço de sincronização. Ele vai salvar a Monza novamente, sabe? Na verdade é o serviço duplicado que o cor poderia desligar de certa forma isso.  
**Eduardo Maçan:** pois é, teoricamente é é impotente. a escrita, né? Porque ele  
**Aurelio Saraiva:** Mas como como é por tabela, tá? como a gente escuta evento por tabela lá na no versículo né? Então quando eu mudar o repositório, por exemplo, de uma tabela, porque assim eu tenho um repositório por tabela, tá? Quando eu mudar o repositório uma tabela, eu vou lá no CCação e posso desligar a a leitura daquela tabela, né? Ou seja, ele não tá mais sincronizado pro lado porque ele tá ele tá sincronizado agora em real time, né? De forma síncrona dentro do corpo, né? Então a gente vai meio que desligando aos poucos, né?  
   
 

### 00:18:51

   
**Aurelio Saraiva:** poderia fazer isso para não ficar duas dois processos fazer a mesma coisa.  
**Eduardo Maçan:** É, então assim, me parece que o caminho é realmente através dessa eh dessa tabela do como é que você chamou, do repositório.  
**Aurelio Saraiva:** Repositório, não.  
**Eduardo Maçan:** É, é uma classe do do próprio eh Hanami lá Oh.  
**Aurelio Saraiva:** Eh, repositório é um conceito que a gente usa dentro do DDD, né? dentro da de DD, não, de é DDD com um pouco de arquitetura exagonal, né, onde eu tenho uma classe, né, eh ali que ela é responsável em acessar e escrever nos dados, né, independente da fonte, né? Então, dentro dela eu faço, beleza, se eu tiver que fazer um insert no ban dados, eu vou fazer um insert, eu vou ter um método abstrato, por exemplo, create lá, e ele vai fazer o insert, né?  
**Eduardo Maçan:** Ah, legal.  
**Aurelio Saraiva:** Então, eh, se eu quiser substituir esse o banco de dados, por exemplo, ah, não quero mais que salva no banco de dados, quero que salva um arquivo, é dentro do repositório, ou seja, ele meio que eu evito vazastic pura de SQL para dentro da minha das minhas aplicações, né, e trato como se fosse só objeto mesmo, né?  
   
 

### 00:20:03

   
**Aurelio Saraiva:** Então eu possigo dentro dela, né, fazer as duas coisas, né, salvar tanto no Block dados como fazer uma requisição HTP.  
**Eduardo Maçan:** Tá, não é, não é um ORM burro, tem uma camada de abstração ali que é o Paterna que você tá falando.  
**Aurelio Saraiva:** Isso, isso. Tem um, tem uma camada ainda, tá? Assim, eu tenho um repositório, tá? O repositório usa o ORM, tá? internamente. Eh, só que aí, ó, eu vou usar o ORM e eu vou fazer uma chamada HTP ao mesmo tempo.  
**Eduardo Maçan:** Entendi. Não é que quando falava o repositório, eu tava um pouco confuso eh se era o que se era uma alguma sei lá, alguma estrutura nossa ou se era pelo que você tá dizendo, é o pattern que foi usado  
**Aurelio Saraiva:** É um padrão que a gente usa acreditas em algumas coisas aqui, né?  
**Eduardo Maçan:** ali de isolamento, né, da da Ah, legal, irmão, isso dá uma dá uma esperança de  
**Aurelio Saraiva:** A gente não acessa o banco de dados diretamente, né? E a gente meio que tem um reposite para poder acessar os dados, né, independente da fonte, né?  
   
 

### 00:21:02

   
**Eduardo Maçan:** de possibilidade de migração ali.  
**Aurelio Saraiva:** É, sim, a gente tem que fazer alguns testes agora aí, né, e ver essa questão do do cash, né, e entender o limite do cor, né, onde é que vai e tudo mais. Eu, para mim, eu acho que isso aí é ajustável, tá? Porque para mim não faz muito sentido, porque cara a Spotify inteira foi construir cima de Hook, sabe?  
**Eduardo Maçan:** Ah,  
**Aurelio Saraiva:** O Spotify inteiro foi construído, a Shopify também foi construído, cara. são aplicações gigantescas aí no ambiente de Rub que assim de altíssima performance e milhares de aquisições. Então assim, tem alguma configuração errada de nossa estrutura ou a eh que a gente tá fazendo que tá fazendo com que role esse problema aí, tá? Então é algo que a gente possa não possa investigar também, tá? Eh e assim pela versão do Ruby, mesmo ele sendo antigo, né? tá falando aqui eh a mesma versão do Hobby atual na na época já suportava milhões de requisições na na Spotify também. Então assim, não é um problema de biblioteca está desatualizada, né? A versão no R. Ah, sim.  
   
 

### 00:22:14

   
**Eduardo Maçan:** Ah, eu lembro vagamente dessa época que acho que foi coisas tipo unicorn e e outras coisas pro Python também, né? Eu tinha a Globo usava G Unicorn lá.  
**Aurelio Saraiva:** Nossa, usava muito esse no pé.  
**Eduardo Maçan:** Então assim, tinha outros também, eu nem lembro se a gente migrou do unicorn para algum outro na época, mas é muito mais o como você instancia vários e e gerencia um pool de conexões e de processos já abertos, né? Aí você botava um carinha na frente que gerenciava esse pool, deixava um monte de processinhos já abertos ali, eh, que esses unicorn, essas coisas cuidavam e aí paralelizavam mais as requisições, né? Mas enfim, eh, isso é é o tipo de coisa que a gente vai acabar tendo que estudar de novo, mesmo que esteja eh desatualizado. E é, pois é.  
**Aurelio Saraiva:** Sim, com certeza. Char GPT tá aí para já. Não falta é conteúdo na internet para ele aprender sobre os erros de dessas coisas.  
**Eduardo Maçan:** Eu tô, eu vou puxar ali o pessoal do do Devin para para ver da gente usar também eh as ferramentas deles e do Eles dizem que são tão boas.  
   
 

### 00:23:28

   
**Eduardo Maçan:** falar, vamos ver o que a gente consegue. Se a gente identificar padrões e especificar padrões de de migração, que me parece que a gente tem um caminho desse tipo, é provável que ele consiga replicar o que a gente fez manualmente, aprender e e acelerar a gente na na Ah, vamos passar agora dessa eh desse desse lugar onde a gente mexeu para esse novo lugar onde a gente ainda vai mexer. Talvez ele ajude a gente.  
**Aurelio Saraiva:** Pode ser. Tá, o o colo, apesar dele ser ligado tudo mais assim, apesar de tá uma bagunça lá dentro, né? Eh, ele é uma bagunça organizada até.  
**Eduardo Maçan:** Muito bom.  
**Aurelio Saraiva:** Ele é uma bagunça organizada, não é um negócio totalmente eh fora de um uma ordem.  
**Eduardo Maçan:** Tem um cara lá na Globo que eu tem dois caras lá na Globo que eu adoraria de de levar comigo para onde quer que eu fosse, né? Então, todas as vezes que surgiram oportunidades na OLX, eu comentei com eles. Todas as vezes que apareciam oportunidades aqui, eu comentava também. Um deles chegou a fazer a primeira entrevista com a Joane e desistiu por causa do Imperson, eh, que ele achou que no momento da vida dele não ia permitir.  
   
 

### 00:24:36

   
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** O outro já tem plaquinha de patrimônio da Globo, tem mais de 20 anos trabalhando lá.  
**Aurelio Saraiva:** Aha.  
**Eduardo Maçan:** E e o e agora ele ele tá assim, tipo, ele é um um cara altamente especializado, né? É um um especialista mesmo desenvolvimento. Só que como a Globo não tem umas faixas, o Y é meio curto na carreira técnica lá, eh melhoraram um pouquinho, criaram, né, o Stephen Engineer, criaram alguns níveis mais pro especialista, só que agora eles estão num momento de aperto também. E a e o cara, tipo, foi meio que forçado, entre aspas, a migrar paraa gestão, porque o salário dele já não tava mais sendo justificável dentro do do da realidade atual da Globo, né?  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Eh, assim, a questão é que esse cara se o tanto que ele que que viria de multa e FGTS para ele, se ele fosse demitido de lá, não não teria um hing bônus que cobria, entendeu, para para atrair esse cara para um outro lugar. Mas uma pena. A gente fez essas migrações todas lá do que eu tava comentando ali no do Globo ID.  
   
 

### 00:25:55

   
**Eduardo Maçan:** Ele era um cara que tava do meu lado. Adoraria de de ter ele com a gente aqui, já que a justamente a vaga de principal de auto tá aberta agora, mas só se acontecer alguma coisa do tipo a Globo quebrar daqui duas.  
**Aurelio Saraiva:** А  
**Eduardo Maçan:** Quebrar sim, né? eh quebrar o ela não quebra, mas a Globo chegar assim, vamos fazer um corte daqui duas semanas a gente conseguiria pegar ele ainda. Mas o hoje eu conversei com um cara que pareceu bom. Eh, eu acho que vai ser vou encaminhar para para você ou pro Zenon entrevistarem ali. Acho que você e o Edu, a Joane já marcou?  
**Aurelio Saraiva:** Ah, não é o que Jon acho que é o Rodrigo. Não é Rodrigo.  
**Eduardo Maçan:** Não, hoje foi um, cadê?  
**Aurelio Saraiva:** Principal não é príncipal, né?  
**Eduardo Maçan:** Deixa eu ver aqui no GUP. Felipe, vai chegar um Felipe Sapateiro ali.  
**Aurelio Saraiva:** Ah, tá. Não, Felipe não chegou pra gente ainda. Угу.  
**Eduardo Maçan:** Eu acho que ele, esse esse é o sobrenome dele.  
   
 

### 00:26:54

   
**Eduardo Maçan:** Eh, eu gostei do do da maneira como ele falava. Ele trabalhou emigrando coisas no Itaú lá. é é um pouco menos startupico do que eu gostaria dos perfis que eu procuro, mas ele falou sobre coisas importantes ali, falou de DDD, falou de C4, é alguém que tá antenado nas na nas coisas e falou um  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** pouco da dos desafios ali de migrar do mainframe pro pro eh enfim, para para microsserviços ali, alguma coisa mais moderna, porque o Itaú queria competir ficou no bem, que ainda tava muito travadão. Ele as caixinhas do do Itaú, ele trabalhou ali como consultor pela IBM, né, como terceirizado.  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** Ele ele falou algumas coisas interessantes. Vamos ver se ele tem profundidade técnica mesmo. E de repente é uma Ah, tem outro também que a na Lu vai entrevistar, que eu porque eu já conheço, então acho que seria meio envezado, que vem da OLX também que tava a fim de de olhar outros. Vamos ver que de repente a gente consegue alguma alguma ajuda durante esse esses dois meses aí extra.  
**Aurelio Saraiva:** Ah, fechou. Boa.  
**Eduardo Maçan:** Olha isso.  
**Aurelio Saraiva:** Eh, acho que é isso também.  
**Eduardo Maçan:** Tem alguma coisa aqui?  
**Aurelio Saraiva:** Eu vou, eu vou indo ali já porque tem que ali eh levar a criança para dar uma volta e voltar aqui depois.  
**Eduardo Maçan:** Vai lá. E e se tiver alguma novidade aí na conversa com Edu, né? Vai me avisando.  
**Aurelio Saraiva:** Tá bom. Não, eu vou a gente vai marcar o papo, eu te atualizo aqui que que rolou ali, tá?  
**Eduardo Maçan:** E aí eu vou ver com a Dani se ela fez o comunicado lá que eu não pude fazer, mas a ideia é a gente já começar a juntar as pessoas amanhã se se rolar.  
   
 

### A transcrição foi encerrada após 00:29:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Anotações  

 18 de jun. de 2025

## Decisioning - 2025

Convidados [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com.br) [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Victor Benjamin](mailto:victor.benjamin@creditas.com) [Leandro Oliveira Gomes Corral](mailto:leandro.corral@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [~~Alexandre Santos~~](mailto:alexandre.santos1@creditas.com) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com)

Anexos [Decisioning - 2025](https://www.google.com/calendar/event?eid=NHFldTFmanN2bXUzbnUyamZkcGRxZW05cWMgcGVkcm8uY29ycmVpYUBjcmVkaXRhcy5jb20) [Decisioning](https://docs.google.com/document/d/1kt6YMjyEwjbzSPPLwNLv6xViaAHRiXX90asLiSLUg1s/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.jq4s502qp2c8) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1vpH-yh39XQtuV58v3XerGIskWr8ZbiF5ZavisICwjek/edit?usp=meet_tnfm_email) 

  

### Resumo

Os participantes, incluindo Pedro Correia, Victor Benjamin, Sergio Orugian Scudelari Telles, Valdeli Moscatelli, Daniela Borges, Eduardo Costa e Leandro Oliveira Gomes Corral, discutiram duas iniciativas principais: a migração do Credence para o Decis e a implementação do RDA para consolidar consultas externas. O roadmap prioriza a migração de políticas de decisão, começando por Autofim no Q3, seguido por Auto Equity e Consignado, e Home Equity no Q4, com retrocompatibilidade para o BSP durante a transição e simplificação do contrato das políticas; a nova estrutura visa mitigar impactos, oferecer maior flexibilidade na gestão de filas e resiliência, com a plataforma preferindo comunicações assíncronas e oferecendo um "Golden Path" para novas aplicações.

### Detalhes

  - **Acesso ao Documento e Primeiras Impressões** Pedro Correia verificou se os participantes tinham acesso ao documento. Victor Benjamin e Sergio Orugian Scudelari Telles confirmaram o acesso. Valdeli Moscatelli mencionou a centralização das informações e questionou sobre a quantidade de chamadas e a reutilização de dados, especialmente para as "squares" ([00:00:00](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.4xe31619frfq)).
  - **Iniciativas Principais: Credence para Decis e RDA** Pedro Correia explicou que existem duas grandes iniciativas. A primeira é a migração do Credence para o Decis, visando consolidar as decisões em uma nova estrutura. A segunda é a iniciativa do RDA (Regulatory Data Adapter), que consolidará diversas consultas externas em um único serviço, tornando-o mais ativo ([00:13:11](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.3f31rrxi34q0)).
  - **Roadmap e Priorização de Políticas** Pedro Correia informou que o roadmap prioriza a migração de políticas de decisão ([00:14:20](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.6af7uuqgqrd)). Inicialmente, o foco será em Autofim, com apoio para validações pontuais. Há planos de testar uma política em shadow mode para entender o funcionamento na nova estrutura ([00:15:59](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.5as44pqtnr05)).
  - **Preocupações Operacionais e Migração de Políticas** Daniela Borges mencionou preocupações com erros e mudanças de política, solicitando comunicação clara sobre as mudanças. Pedro Correia esclareceu que o objetivo primário é migrar as políticas existentes para o Decision Service. Mudanças nas próprias políticas estão previstas pelo time de motores ([00:17:30](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.r7i8ec2gf4sd)).
  - **Cronograma para Q3 e Q4** Pedro Correia apresentou o cronograma, indicando que após Autofim, o foco será em Auto Equity e Consignado no Q3. Para o Q4, o trabalho será em Home Equity, em colaboração com o time responsável. Eduardo Costa ressaltou a importância do alinhamento com as evoluções de arquitetura em Home Equity ([00:18:48](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.rvsz5vufv1ef)).
  - **Impacto no BSP e Consulta de Rating** Valdeli Moscatelli apontou um grande impacto para o BSP em relação à consulta de rating, que atualmente é feita via Credence. Pedro Correia explicou a intenção de substituir o CR Reference Key pelo External ID, utilizando o ID gerado pela própria BU ([00:20:18](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.1saebqkdhf55)). Eduardo Costa sugeriu padronizar os IDs utilizados pelas BUs para facilitar a rastreabilidade. Valdeli Moscatelli lembrou das dificuldades passadas em identificar o rating correto para clientes no BSP ([00:22:20](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.tc562c2f1qyt)).
  - **Outros Impactos no BSP e Retrocompatibilidade** Valdeli Moscatelli mencionou outros impactos no BSP, como a consulta do Pix e as políticas do novo consignado ([00:23:49](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.bq2b8rk8ts1k)). Pedro Correia assegurou cautela na migração, especialmente em Autofim e Auto Equity. Ele informou que haverá retrocompatibilidade para que o BSP consiga coletar dados com o ID antigo momentaneamente ([00:24:58](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.xul7kv699eu)).
  - **Simplificação de Contrato e Quebras de Compatibilidade** Pedro Correia explicou que o contrato das políticas será simplificado, enviando apenas as informações necessárias. Daniela Borges questionou se essa complexidade estaria no motor e não no crio. Pedro Correia esclareceu que a quebra será maior na reconsulta de dados específicos. Victor Benjamin mencionou a intenção de migrar a política de PQ para assíncrona antes do roadmap ([00:25:55](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.3qln74y6wvvg)).
  - **Benefícios da Nova Estrutura: Mitigação de Impactos e RDA** Pedro Correia destacou os ganhos da nova estrutura, como a mitigação de impactos generalizados como o de Enfoque. O RDA permitirá coletar dados com parâmetros de atualização, mantendo a lógica do Alexandria ([00:27:31](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.aqy5elw7yt4w)). Eduardo Costa detalhou as opções de cacheamento de dados já existentes no Alexandria ([00:29:12](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.uj2rryacdsgt)).
  - **Contexto de Dados em Home Equity e Observações Finais** Pedro Correia mencionou diferentes necessidades de atualização de dados em Home Equity. Valdeli Moscatelli questionou a presença de Ronaldo na reunião. Pedro Correia confirmou a ausência de Ronaldo devido a férias ([00:30:33](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.qjwd4ayc3sh9)).
  - **Mapeamento de Produtos e Custos** Pedro Correia explicou o mapeamento de "surce" e "produto" para identificar a fonte das consultas e ratear custos entre as unidades de negócio. O "produto" está ligado ao centro de custo ([00:32:08](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.itdhi25ewun)).
  - **Priorização de Políticas e Gestão de Filas** Pedro Correia afirmou que a decisão sobre a priorização inicial das políticas será responsabilidade da equipe. Eduardo Costa detalhou as discussões sobre a divisão do processamento das políticas para evitar a concorrência e lentidão ([00:33:28](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.5cdfa8kex3ij)). A nova arquitetura permitirá maior flexibilidade na gestão de filas e prioridades ([00:35:02](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.3l5axl28n04h)).
  - **Resiliência e Retentativas na Nova Estrutura** Eduardo Costa explicou que a nova estrutura trará mais flexibilidade na gestão de retentativas e no conceito de DLQ para as políticas assíncronas ([00:35:02](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.3l5axl28n04h)). Atualmente, existem limitações que levam algumas BU a utilizarem o modelo síncrono com retentativas próprias ([00:36:27](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.287udqn80ljs)). No novo modelo, as BU poderão configurar o número de tentativas e o tempo limite por política ([00:37:57](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.gtxs6hnf0tko)).
  - **Responsabilidade pela Resiliência: Plataforma vs. BU** Leandro Oliveira Gomes Corral expressou a opinião de que a plataforma deveria garantir a resiliência, não delegando a configuração às BU ([00:37:57](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.gtxs6hnf0tko)). Eduardo Costa esclareceu que haverá um padrão de resiliência, mas a flexibilidade será oferecida para casos específicos. Pedro Correia complementou que o comportamento esperado para cada política é mais responsabilidade da BU ([00:39:10](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.xbgoiql0v9w2)).
  - **Conceito de "Golden Path" e Necessidades Específicas** Eduardo Costa introduziu o conceito de "Golden Path", uma configuração básica para novas aplicações, que já incluirá resiliência ([00:39:10](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.xbgoiql0v9w2)). No entanto, devido às diferentes características das políticas, a configuração básica pode não atender a todas as necessidades. Pedro Correia exemplificou com a análise de crédito em Home Equity, onde um tempo de retentativa muito longo não faria sentido ([00:40:31](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.tpr7054hac7)).
  - **Experiência Síncrona e Dúvidas sobre a Interface** Victor Benjamin mencionou o caso da análise de crédito em Home Equity, que, apesar de ser síncrona inicialmente por questões de timeout, busca-se diminuir o tempo para melhorar a experiência do cliente ([00:40:31](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.tpr7054hac7)). Leandro Oliveira Gomes Corral questionou se a interface com as BU sofreria grande interferência com as reestruturações internas ([00:41:52](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.i0go9povrwg9)).
  - **Retrocompatibilidade Específica e Mudanças nas Rotas** Pedro Correia reforçou que haverá retrocompatibilidade, principalmente para o BSP ([00:41:52](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.i0go9povrwg9)). Ele informou que o número de rotas de comunicação será reduzido para consulta e execução de políticas. Eduardo Costa confirmou que haverá mudanças no serviço, endpoints e contratos ([00:43:39](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.f0eo7xgygwdr)).
  - **Suporte à Migração e Minimizar Esforços de Adoção** Eduardo Costa mencionou o tempo dedicado pelo time de plataforma para auxiliar na migração e no "inercerse". Leandro Oliveira Gomes Corral expressou a preocupação em minimizar os esforços de adoção para evitar problemas crônicos com múltiplas versões de API ([00:44:57](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.c857yx8l3ihz)).
  - **Necessidade de Procedimentos Síncronos** Leandro Oliveira Gomes Corral questionou a necessidade de procedimentos síncronos, defendendo o uso do assíncrono para maior resiliência ([00:44:57](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.c857yx8l3ihz)). Eduardo Costa concordou com a priorização do assíncrono, mas reconheceu que sistemas específicos podem ter dificuldades na implementação. Durante a migração, execuções síncronas devem ser questionadas ([00:46:18](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.x9vktrgdssye)).
  - **Casos Específicos de Síncrono e Visão do BSP** Victor Benjamin citou a política de limite em Home Equity como um caso síncrono, mas que, em sua opinião, não deveria estar no crio ([00:47:48](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.iy71hvdzx7tf)). Valdeli Moscatelli trouxe as políticas de BSP, como consultas para consignado e decisões de ajuizamento, como casos onde a resposta síncrona parece necessária ([00:49:12](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.98cdl6iz7u9g)).
  - **Contexto Histórico e Preferência por Assíncrono** Pedro Correia adicionou que o contexto histórico e a simplicidade de implementação levaram ao uso de síncrono em alguns casos, como em eventos. Ele mencionou que mesmo respostas imediatas podem ser tratadas de forma assíncrona. A replicação de modelos síncronos antigos pelas BU também contribuiu para o cenário atual. A preferência da plataforma é por todas as comunicações serem assíncronas ([00:50:27](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.fw8u0s69lnsl)).
  - **Assíncrono Não é Sinônimo de Lento e Mudança de Paradigma** Leandro Oliveira Gomes Corral enfatizou que assíncrono não significa lento, mas sim um paradigma diferente. A dificuldade maior reside na mudança de mentalidade e na necessidade de tratar retornos não imediatos ([00:51:58](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.gxhbt22t2ec6)).
  - **Próximos Passos e Agradecimentos** Sergio Orugian Scudelari Telles mencionou outros pontos para discutir em detalhe posteriormente ([00:53:02](https://docs.google.com/document/d/1UJbYZV7Jq4bb4hGbvKDybdkJas4BF_DCKE72CVlEUdc/edit?ouid=108913238464406425154#heading=h.wg6ztkyrnhf)). Pedro Correia informou que enviará informações sobre as quebras de compatibilidade e agendará uma conversa com Valdeli Moscatelli, Paz e Eduardo Costa sobre o BSP . Ele agradeceu a participação de todos . Eduardo Costa mencionou a finalização de estruturas da nova aplicação no Q2 e o início da adoção pelas BU .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=WHghwZjpwPZwOkWWvqaDDxIROAIIigIgABgFCA)

# ð Transcrição  

 18 de jun. de 2025

## Decisioning - 2025 - Transcrição

### 00:00:00

   
**Pedro Correia:** Bom, vocês conseguem ver se tem acesso aqui o documento?  
**Victor Benjamin:** Sim, consegui abrir aqui.  
**Sergio Orugian Scudelari Telles:** Sim.  
**Pedro Correia:** Boa. Vou dar uns 5 minutinhos aí para vocês verem tranquilo. Depois se vocês quiserem anotar alguma algumas alguns comentários ali ou a gente pode fazer ao vivo aqui. E aí, pessoal?  
**Sergio Orugian Scudelari Telles:** lido. Legal a iniciativa.  
**Pedro Correia:** Vittor. Ja.  
**Victor Benjamin:** Lo.  
**Valdeli Moscatelli:** Entendi que vai mudar tudo aqui, vai centralizar. E aí eu tava olhando a quantidade de chamadas, que tem uma parte que você fala, né? Quantidade de de chamadas que foram feitas externata, tal, enfocar. E aí eu tava olhando quais eram essas consultas que são utilizadas aqui, tanto em BSP quanto em gestão de retomadas e garantias. E e tem um ponto que você comenta que as informações devem ser reutilizadas. E aí eu pensando aqui no no caso do da das squares, as informações elas  
**Pedro Correia:** Угуm.  
**Valdeli Moscatelli:** têm que ser informações quentes, porque é onde eu vou est fazendo a retomada. Eh, então a informação eu vou precisar olhar naquele momento mesmo, né?  
   
 

### 00:13:11

   
**Valdeli Moscatelli:** E depois ela pode ficar como uma consulta pros demais e BSP também. Então, era isso  
**Pedro Correia:** Boa.  
**Valdeli Moscatelli:** que eu tava olhando aqui, a quantidade e eu não vou afirmar exatamente quais são as políticas, né? Eu posso eh agora entrar em detalhes aqui, mas eu fiquei bem curiosa aqui pela quantidade mesmo.  
**Pedro Correia:** Boa.  
**Valdeli Moscatelli:** em roadmap  
**Pedro Correia:** Legal.  
**Valdeli Moscatelli:** eu não cheguei a ver aqui porque tem muitos links aqui que eu tenho que ficar abrindo e eu não cheguei no roadmap ainda. M.  
**Pedro Correia:** Não se preocupa. O roap tá aqui. Tá. Eh, s, é que na verdade são são eu acabei colocando bastante coisa aqui para vocês terem uma ideia, eh, e são duas duas grandes iniciativas que a gente possui, tá? A primeira eh a parte de credence, movendo para decis. Então, ali ficou claro que é é o atual problema que a gente tá resolvendo, tá? Então, a gente tá tentando consolidar todas as decisões dentro dessa nova estrutura. Perfeito, perfeito. O segundo, eh, a segunda grande iniciativa que a gente possui é a iniciativa de do RDA, que é o que a Val tá comentando. Hoje a gente tem  
**Valdeli Moscatelli:** Ча.  
   
 

### 00:14:20

   
**Pedro Correia:** nãos que fazem consulta de basicamente serviços externos. Então eu até comentei, a gente possui o Alexandria, external data, F C, o CP API, eu não vou lembrar o nome certinho, eh, e temos outros, tá? Então, a ideia é considerar toda essa esses essas consultas em apenas um único em um único serviço que é o RDA, que hoje basicamente ele é um serviço passivo. Ele basicamente recebe dados de credence e a a ideia é que ele seja um serviço mais ativo. Claro, tem algumas exceções aqui com BEN e tudo mais, tá? Mas vamos considerar com isso. Relação ao roadmap, eu acho que o mais claro que a gente possui é esse roap aqui. Deixa mostrar aqui para vocês. Ele é um dos é um dos primeiros links que tem estão dentro do documento. A ideia é a gente migrar política por política e principalmente as políticas de decisões, tá bom? O que que eu quero dizer com isso? dentro do Alexandria e até CRAD Experience, nós temos algumas políticas que são usadas para coleta de dados e não faz tanto sentido eh utilizar essa esse modelo, por quê? Basicamente a gente tá gastando um um em custo com o crio. Nessa consulta a gente tá a gente tem uma dependência muito grande do crio para se adaptar ao fornecedor, para fod para a gente reutilizar esses dados.  
   
 

### 00:15:59

   
**Pedro Correia:** Então, essas políticas aqui a gente não vai atacar nesse primeiro momento, tá bom? A gente vai atacar principalmente as políticas que tomam decisões, belê? Eh, quais, qual que é o nosso planejamento aqui? Então, a primeira parte a gente vai começar a atuar em alto fim. Então, nós temos a o Edu aqui, que já fez um um grande mapeamento ali de como funciona Autofim. E aí, Leandro, você e a Dani tem bastante contexto, tem bastante contato aqui. Eh, vamos acabar fazendo um, basicamente um inercerse, mas é importante dizer que a gente vai ter um vai precisar de um apoio para fazer algumas validações, que vão ser pontuais nessas políticas, tá bom? Eh, o que que a gente tava discutindo, eu tava discutindo ontem com Zaca sobre isso, é a possibilidade da gente já colocar uma dessas políticas, talvez a a PQ, eu não, a gente não sabe ainda, eh em um momento muito próximo, talvez na próxima semana ou na outra em shadow mode para, sei lá, 5%, 2% dos desse volume para que a gente possa entender como vai funcionar nessa nova estrutura. Tá? A ideia é realmente a gente tentar aprender um pouquinho. Temos mais coisas para fazer, mas a ideia é tentar entender um pouquinho como vai funcionar as decisões, se elas estão coerentes e daí sim a gente começar a expandir isso paraas outras políticas, tá?  
   
 

### 00:17:30

   
**Pedro Correia:** A gente vai ter todo esse processo de shadow mode. Eh, ô Dani, o que que você comentou aqui? Eu não é totalmente transparente,  
**Daniela Borges:** já  
**Pedro Correia:** tá?  
**Daniela Borges:** respondeu. É,  
**Pedro Correia:** Eh,  
**Daniela Borges:** e só trazendo por conta de uma preocupação que eh, principalmente o Lucas em alto equity, mas alto fim, acho que se aplica a mesma coisa. Eh, a gente vem tendo alguns problemas na operação por conta de erros e mudança de política. Então, os líderes de comunidade quer ter uma governança bem bem mais em cima assim dessas mudanças de de política, de motor. Mas aqui eu acho que o risco é menor. Mesmo assim, a gente comunica bem o negócio ali, tem que planejar uma semana mais tranquila no mês para mitigar impacto aí na operação.  
**Pedro Correia:** Boa. Eh, de todo modo, Dani, a gente, assim, o nosso objetivo primário aqui é fazer uma migração das, tá? Então, da mesma política que acontecendo aqui, a gente vai mover paraa política eh dentro de decision service. Eh, mas muito provavelmente o time de motores eh tá prevendo algumas mudanças nas políticas, tá? Então aí já é um outro outro momento que tá dentro do roadmap do time deiros lá, tá bom? Eh, então, posteriormente ao fim a gente vai olhar para auto equity.  
   
 

### 00:18:48

   
**Pedro Correia:** E aqui a gente tem uma dúvida aqui, tá? Se a gente vai olhar para eh, quer dizer, dúvida não, na verdade a gente vai olhar para para e consignado, tá bom? Então, esse aqui é a nossa cronograma de Q3, mais ou menos. Beleza? Eh, Vittor, para Q4, nós temos uma nós temos o trabalho de auto de home equity aqui, beleza? Eh, isso já tem mapeado dentro do  
**Victor Benjamin:** Okej.  
**Pedro Correia:** time de home esse esforço também. Então aqui a gente não já não vai trabalhar um fazer um trabalho muito eh de vai ser um trabalho um pouco mais conjunto aqui, tá bom?  
**Eduardo Costa:** É sobre homequity, eh tem tem algumas iniciativas em homequity de evolução da arquitetura e dos sistemas, né? Então existe um plano ali de descontinuar alguns serviços, substituir por outros, etc. Então, quando a gente chegar nesse momento, é bom a gente ter um alinhamento sobre que fase nós estamos em relação a essa evolução de arquitetura, eh, para talvez ou juntar as iniciativas, ou seja, ah, já vamos descontinuar Fred Experience, implementar a integração com novo serviço de decisão eh no novo sistema da arquitetura ou se dependendo do momento, ainda não tiver nessa fase, né, essa parte que executa as políticas de crédito e outras eh ainda não não estarão no momento de migrar e a gente acaba eh mantendo da forma como tá hoje.  
   
 

### 00:20:18

   
**Eduardo Costa:** Mas eh enfim, quando a gente chegar lá em Q4, a gente avalia isso junto com o time de Roma. Yeah.  
**Victor Benjamin:** Eh, sim, mas eh a princípio eu não vejo que que a gente tem muita muita mudança no que a gente já tem planejado, que a maioria dessas políticas aí ou todas elas elas são elas são do contexto de crédito e a gente a princípio pretende manter essa essa comunicação eh com decisioning eh através dos contextos de crédito mesmo que hoje já existe. Mas sim, a gente vai precisar avaliar se vai ser por esse caminho. vai vai continuar daqui a 3s meses se vai ser vai se vai se manter essa decisão.  
**Pedro Correia:** Bom, aí, Vitor, também você tá no contexto de Rentals e Rentals já tá já está saindo com nesse nova estrutura, tá bom? Ela não tá saindo em CR Experience.  
**Victor Benjamin:** Boa.  
**Pedro Correia:** Eh, Val, eu acho que tem um impacto grande paraa BSP aqui, eh, que é basicamente que é basicamente o a consulta do rating, tá? Porque como que funciona? Hoje o vocês coletam esse rating através de credits, beleza? através de um h crédit ref. Eh, nós viemos discutindo como a gente pode evitar ao máximo ter essa essa quebra de compatibilidade, tá? Então, a ideia é a gente só deixar de utilizar CR Reference Key, que foi ali no meio do texto que a gente tava comentando, para começar a utilizar esse externo ID.  
   
 

### 00:22:20

   
**Pedro Correia:** Basicamente a gente deixa de criar o ID interno e a gente passa a utilizar o ID que a própria BU gera. Então Home utiliza, eu acho que é a LAAP, se não me engano, né? Autofim também utiliza LAP, benefícios e o BPM e auto equity. Eu esqueci qualquer. Deve ser a Lap também.  
**Eduardo Costa:** É,  
**Valdeli Moscatelli:** Eh,  
**Eduardo Costa:** eu não sei se acontec em outros produtos, mas a Toc tem um problema que dependendo da política é usado um identificador diferente. Então, eh, como a ideia é deixar de ter um identificador que crédito gera para trelar as análises e usar o identificador único das BUUS, se alguma, algum produto BU eh, acaba usando IDs diferentes entre políticas e consultas, é bom estabelecer um padrão, porque aí tende a funcionar melhor nesse fluxo de atrelar as análises, as consultas e depois vai ser mais fácil para que BSP, Price e outras estruturas consigam resgatar dados que foram foram coletados nas políticas.  
**Valdeli Moscatelli:** Eh, esse esse eu tô lembrando quais foram os problemas que a gente enfrentou, porque enquanto tá na BU pode ter várias consultas, simulações, né? Só que a hora que vai paraa BSP, essa informação de rating, ela é extremamente necessária para fazer as sessões. E aí a gente tem que saber exatamente qual foi o rating da do momento que o cliente se transformou num cliente, né?  
   
 

### 00:23:49

   
**Valdeli Moscatelli:** ele era um lead, se transformou num cliente. E eu lembro que a gente teve essa dificuldade porque a hora que a gente ia consultar podia ter várias informações lá e a gente não vai saber qual. Então eu tô lembrando que no passado a nossa dificuldade foi eh qual é exatamente o ID que vai me dar um retorno e não lista de retornos.  
**Pedro Correia:** Boa.  
**Valdeli Moscatelli:** Amen.  
**Pedro Correia:** a gente veio vem discutindo, eu acho que BSP, sendo muito sincero, é o ponto mais crítica que a gente tá colocando aqui, tá? Por quê? Que se você for ver aqui, você vai você precisa recuperar o rate em auto fim, se eu não me engano, é auto equity e home equity, se não me engano, eu não lembro se  
**Valdeli Moscatelli:** Home, home a gente não tem ainda, então assim,  
**Pedro Correia:** Ah, tá.  
**Valdeli Moscatelli:** ao fim, é alto, a gente tem que buscar o rating por conta da das sessões, né? Eh, e aí eu tô vendo vários impactos, né? Um é esse rating que você comentou, que eu não tinha visto aqui, a história do Pix, que a gente faz a consulta também. Tô vendo que isso vai ser alterado. Eh, não sei se Ah, e tem as políticas do novo consignado.  
   
 

### 00:24:58

   
**Pedro Correia:** Sim, a as políticas são aqui, tá? Eu coloquei, é que eu não, nós que somos cross, a gente não a gente não tem muita eh  
**Valdeli Moscatelli:** É, eu  
**Pedro Correia:** muita  
**Valdeli Moscatelli:** tô  
**Pedro Correia:** relevância,  
**Valdeli Moscatelli:** em tudo, né?  
**Pedro Correia:** tá bom? A gente tá em tudo muitas vezes.  
**Valdeli Moscatelli:** Sim.  
**Pedro Correia:** Eh,  
**Valdeli Moscatelli:** E  
**Pedro Correia:** então tá no  
**Valdeli Moscatelli:** aí,  
**Pedro Correia:** meio aqui, tá, Val?  
**Valdeli Moscatelli:** tá? E tô vendo aí zapei, eh, parte de débitos veiculares aí é FOPS. Eu  
**Pedro Correia:** Sim.  
**Valdeli Moscatelli:** não.  
**Pedro Correia:** Perfeito. Eh, Val, todos esses pontos a gente, só para vocês terem uma ideia, a gente tá sendo bem cauteluloso, principalmente em autofim, autoe equity, porque quer ou não, são cinco políticas que a gente possui ali em autofim. E em Auto Equ tem um um é é muito mais ali. Bem que elas são até duplicadas em alguns momentos, tá? Eh, a gente vai ter uma retrocompatibilidade onde se vocês acessarem Decision de service, mesmo com o ID antigo, a gente vai conseguir coletar isso aí em credit experience momentaneamente, tá?  
   
 

### 00:25:55

   
**Pedro Correia:** para que a gente não tenha impacto para vocês. O o dado vai continuar existindo. Dani, eu te falei um negócio que eu preciso me corrigir. Eh, as políticas vão se as mesmas, o contrato vai vai mudar, tá bom? Eh, o contrato vai ser simplificado, porque hoje o caso lá da Val, hoje quando ela recebe o o rating, ela a gente manda, sei lá, uma folha de de dados para ela, só que ela só precisa de rating. Eh, então a gente vai simplificar e a gente vai começar a utilizar o rating, eh, só enviar o rating para ela da mesma forma isso para outros momentos, tá bom?  
**Daniela Borges:** Tá, mas aí é uma complexidade que tá no motor, né, não no crio, né, de decidir o que manda para quem pediu o qu, né?  
**Pedro Correia:** Isso. Eh, nas políticas em si, nas respostas políticas, a a quebra é pequena. a quebra vai ser um pouco maior quando a gente vai precisar for precisar reconsultar esses dados, que é o caso da Vallei, que é em rate. A por a decisão já foi tomada, só que ela vai querer um dado específico. Então, aí sim a gente vai ter uma quebra um pouco maior.  
**Victor Benjamin:** Eh, Pedro, eh, tem um ponto aqui no caso de da política que a gente roda em PQ, que é uma coisa que já tá já tá planejado nessa reestruturação, inclusive, eh, essa é uma política executada de forma síncrona e a gente quer mudar para síncrona.  
   
 

### 00:27:31

   
**Victor Benjamin:** Se a gente conseguir chegar nessa etapa antes do do desse roadmap, a gente já eu conseguiria fazer essa migração para essa nova arquitetura, eh, e mudando essa essa esse tipo de comunicação, em vez de ser sint.  
**Pedro Correia:** Ô, eu acho que seria o o melhor dos mundos se vocês já começassem a pensar dessa forma para vocês utilizarem a a PI nova, tá  
**Victor Benjamin:** Boa. Tá bom.  
**Pedro Correia:** boa? Então assim, nós temos o nosso map ali. Hã, essa é uma visão de credit experience, indo para decis service. Nós temos também alguns ganhos, tá? Eh, eu coloquei alguns ganhos ali, principalmente impactos generalizados. Teve o caso ali de do de enfocar que acabou impactando todos os buos. Ato foi uma das principais, mas querendo não, a gente teve vários impactos dentro da das outras estruturas e a gente vai mitigar esse esse problema com essa nova estrutura que a gente tá criando. Eh, e vem o próprio RDA, tá? Então, eh, hoje, tá, obrigado, que depois eu adiciono, tá? Eh, hoje nós temos o o riscata análise, que como falei para vocês, ele é só uma consulta, um armazenamento de dados e é um armazenamento de dados muito pequeno. Ele não são todos os dados armazenados. Aí, Val, você comentou eh eh como vocês vão conseguir coletar o dado eh sem ser reaproveitado, tá?  
   
 

### 00:29:12

   
**Pedro Correia:** Se você só for pegar a lógica do Alexandria, ele já meio que possui essa lógica ali por debaixo dos panos. Então vocês conseguem coletar esse dado e vocês conseguem colocar alguns parâmetros. Se vocês têm, vocês podem ter esse dado atualizado ou esse dado ele pode ser com queado com os últimos 30 dias, 60 dias e assim por diante, tá? a gente vai ter, a gente vai manter a mesma a mesma ideia aqui. Então, digamos que para vocês, o dado queixado não faz sentido. Então, vocês simplesmente vão ser responsáveis por dentro da coleta avisar, olha, precisamos dos dados mais atualizados, beleza? A a estrutura do Alexandre vai se manter ali, só que a gente vai utilizar isso apenas um RDA.  
**Eduardo Costa:** É, e aí só para alinhar, como que tem hoje no Alexandria, né, que é um sistema até mais antigo que o Credit Experience, tem essa opção que o Pedro falou, né, você pode, se você não informar nada customizado, ele vai sempre tentar usar um cash. E aí o problema é que muitas vezes esse cash ele não tem inspiração, então você pode acessar um dado muito antigo, tá? Isso é um um ponto que já existe hoje. Você pode deixar explícito, né, para sempre quero um dado quente. E você pode inclusive falar assim: "Eu quero um dado cacheado desde que ele tenha sido criado até tantos dias".  
   
 

### 00:30:33

   
**Eduardo Costa:** Então, às vezes, dependendo do contexto, por exemplo, ah, é que eu acho que no caso de retomada realmente precisa ser quente, mas às vezes tem algum contexto que se um dado tiver sido gerado até 7 dias, ele ainda possa ser válido. Então, é uma funcionalidade bem interessante que eh quando a gente tá pensando em descontinuar serviços antigos, a ideia é manter algumas funcionalidades que são bastante úteis, como essa do controle de cash aí na coleta de dados. M.  
**Pedro Correia:** Tem tem um exemplo, tá? Em home a gente utiliza, tem alguns dos documentos que a gente pode ter cas de 60 a 90 dias de 30, 60 dias. dados, documentos como de formalização ali, eles não são super necessários para a gente ter esse dado atualizado. Boa. Eh, deixa eu ver se tem mais algum comentário aqui. Não.  
**Valdeli Moscatelli:** Você tá falando de home? O, acho que o Ronaldo não deveria estar aqui nessa reunião.  
**Victor Benjamin:** Ronaldo tá de férias, começando hoje, volta dia 30.  
**Valdeli Moscatelli:** Ah, entendi.  
**Pedro Correia:** Bom, eh, só deixa eu dar uma lida aqui, Lendro. Deixa eu dar uma lida aqui no acabando no teu documento aqui, tá? Ah, boa.  
   
 

### 00:32:08

   
**Pedro Correia:** Eh, Leandro, a gente tem esse mapeamento, tá? Nós sabemos qual que é o surce, qual que é o o produto, nós utilizamos o conceito de produto aqui para saber qual que é a fonte daquela consulta. Então, temos temos algumas formas, sabe? Então, eh, workflow, workflow basicamente é a política, é em si. Então, sei lá, eh, política de alto PQ, eh, essa é uma das formas. Eh, e ela tá associada sempre a uma unidade de negócio, mais ou menos, tá? Porque tem algumas políticas que são reutilizadas, eh, é isso que acaba quebrando. Da mesma forma, nós temos o produto. Deixa eu ver se eu consigo mostrar aqui para você lá no finalzinho. Eu acho que tava aqui, aqui, ó, que basicamente é o centro de custo, tá? Eh, esse produto ele é bem importante porque a gente é a forma com que a gente rateia o custo entre as unidades de negócio. Então, digamos que auto utilize muito crio, auto paga o custo ateado desse desse do crio ali, tá bom? As consultas e assim por diante. Então, dessa forma com que a gente eh faz o tracing da do produto. Ainda não li teu outro comentário, ali, desculpa.  
**Leandro Oliveira Gomes Corral:** A outra era sobre essa, é essa parteização.  
   
 

### 00:33:28

   
**Pedro Correia:** Ah, boa. Essa parte de priorização aqui, né?  
**Leandro Oliveira Gomes Corral:** Yes.  
**Pedro Correia:** Sendo muito sincero, eu não eh eh quem quem ficou a cargo essa a nossa discussão de quem ficaria a cargo essa decisão eh seria nós, tá? Que a gente consegue saber como a gente poderia remanejar eh políticas muito complexas e políticas pouco complexas. Por quê? Eh, esse foi um porquinho importante que a gente acabou discutindo. Muit muito provavelmente a BU foi colocar tudo em P1. Então, no começo a gente vai adicionar, a gente vai ter esse essa responsabilidade e depois a gente vai reavariar, tá bom?  
**Eduardo Costa:** É, a gente teve bastante discussão sobre o modelo que a gente iria implementar inicialmente para dividir o processamento das políticas, porque hoje é um problema. Se todas as políticas de todas as BU entrarem numa mesma fila, tem essa concorrência, né? Isso porque algumas BU para algumas políticas pode ter uma demanda muito maior e ela acabar impactando outras. Algumas políticas demoram mais tempo para serem processadas. E aí hoje dentro da arquitetura ela internamente isso afeta também. Então a gente já teve casos eh até recentes de que devido a uma política específica de um produto, isso tá gerando uma lentidão na execução de outras políticas. Então, eh, a gente teve algumas ideias de, talvez, internamente dividir filas de processamento por BU, por prioridade.  
   
 

### 00:35:02

   
**Eduardo Costa:** Eh, mas isso é toda uma gestão interna, né, desse time de decisão para garantir a execução, né, do das políticas. a gente vai começar nesse modelo de dividir as prioridades, então a gente vai ser responsável fazer essa divisão e tudo mais, mas a gente vai acompanhar, né? Se daqui algum tempo, conforme a gente começar a implementar dentro desse novo sistema, a gente vê a necessidade de ter uma quebra maior de prioridade ou ter filas e algum slot dedicado a uma política específica, a um uma ABU específica. Tudo isso é uma gestão que o time vai fazer e esse sistema novo de decisão, ele vai permitir ter essa flexibilidade, né? Então, eh, vai ser um habilitador para que seja mais fácil a gente conseguir escalar a execução da das políticas dentro da Creditas e não gerar impacto eh para algum time, alguma ABU específico. Então, e vai ter algumas funcionalidades adicionais ali, né, como a gente comentou na parte de resiliência. Então a BU ela vai poder escolher, né, quando ela executa as políticas do modelo assíncrono, se ela quer que tenha retentativas, com qual número, com qual tempo, se ela quer usar um conceito de DLQ ou se chegar o número X de tentativas, ela só quer receber um evento final dizendo que não foi possível. Então hoje a gente é bem limitado em relação à gestão desse fluxo de retentativas, de conceito de DLQ.  
   
 

### 00:36:27

   
**Eduardo Costa:** Então vai trazer bastante flexibilidade assim. Inclusive, hoje tem alguns cenários que eh os times acabam usando um processo síncrono de execução de política devido às limitações, né? Porque hoje no sistema atual, quando uma política executada no no modelo assíncrono, para alguns cenários de erro, a gente não retorna um resultado, um evento aonde o sistema que demandou ali a execução, ele consiga reagir, tomar uma decisão. Então são são várias vários benefícios que a gente vai ter nessa parte de resiliência ao adotar esse novo sistema. M.  
**Pedro Correia:** Eh, e o pior, na verdade, eh, a gente acabou vendo algum um movimento de algumas BU para utilizar o modelo síncrono com retentativa do lado da BU, que é o objetivo é totalmente o contrário. Nós eh conseguimos fazer esse processo de resiliência. Eu acho que foi o caso de autoequity ou autofim, desculpa, não me lembro exatamente qual dos dois ali que tavam tava pretendendo fazer essa migração.  
**Eduardo Costa:** É, foi aut mesmo a política recente de veículos, porque pessoal queria executar síncrono, mas ele queria saber se deu erro para ele tomar a decisão. E até um cenário que se depois de x tempo não conseguir executar, pode desistir, porque aí não faz mais sentido. Eh, e hoje a gente sempre tem um modelo do tipo, vamos retentar quase que infinito, depois joga para um ADL e aí aciona o time.  
   
 

### 00:37:57

   
**Eduardo Costa:** Então, eh, acho que nesse modelo novo AB vai configurar, então vai ter end points por política que você consegue definir número de tentativas, o tempo que vai demorar, eh, se usa um conceito de DLQ ou não. Então, eh, vai ser bem mais interessante para fazer essa gestão.  
**Leandro Oliveira Gomes Corral:** É, eu sinceramente eu ainda acho assim, por plataforma, plataforma deveria garantir isso, não delegar as BUUS elas configurarem a resiliência da plataforma, sabe? Eh, eu vou botar assim utilidade que eu trabalhei assim, o máximo que a gente fazia realmente é, olha o o deadline que eu tenho para isso, porque sei lá, vai vir internamente e isso pode vir muito mais, né, até antes do sistema cliento, né, até quando faz sentido você processar, né? Então, sei lá, se em 2 minutos não deu, simplesmente me retorna um timeout, uma coisa assim, né? No caso aí uma mensagem gel, né? Eh,  
**Eduardo Costa:** He.  
**Leandro Oliveira Gomes Corral:** pensando assim, a, eu acho que a plataforma deveria garantir essa resiliência, se vai fazer tentativa e tal, acho que é mais por conta dela, né? Iao.  
**Eduardo Costa:** É, a ideia é que por padrão existe um um a garantia da da resiliência.  
   
 

### 00:39:10

   
**Eduardo Costa:** Então, o padrão é ter x retentativas com x tempo e quando terminar as retentativas vai ser emitido lá um evento dizendo que aconteceu algo, etc. Eh, quando a gente fala dessa flexibilidade, é para tratar esses corner cases, porque pra maioria das execuções hoje o que a gente faz atende. Tanto é que a gente não tem tantas demandas assim de a as be falando: "Eu precisava mudar o comportamento de retentativa de várias políticas". Só que tem para alguns cenários que o pessoal quer ter um um fluxo diferente e aí a ideia é possibilitar essa customização. Mas eu concordo assim, eh se a BU não quiser se preocupar, já vai ter um cenário coberto de um número de tentativas, uma forma de reprocessar e tudo mais.  
**Pedro Correia:** Mas de uma forma genérica, tá? a gente o o por até porque a gente não consegue saber como qual que é o comportamento esperado para cada uma das políticas. Isso daí que não é muito mais responsabilidade da BU. Então, digamos que existe Aleluia.  
**Eduardo Costa:** É, é, é, é o termo que às vezes a gente usa aqui na Creditas, que seria o Golden Ph, vai. Então, quando você configura uma aplicação nova com Creditas, né, o novo serviço, você pode não customizar nada, ele vai usar o Golden Pf, ele vai atribuir, sei lá, eh, dois pods, não vai ter outro scale, etc, etc.  
   
 

### 00:40:31

   
**Eduardo Costa:** Então ele ele vai assim ter um cenário assim básico, né? Mas você consegue estender. Claro que o nosso cenário básico já vai ter uma resiliência, mas é o que o Pedro falou, como o a gente tem muitas políticas diferentes, com tempo e características diferentes, às vezes o o básico não vai atender todo mundo, né? Às vezes um tempo X de retentativa pode não fazer sentido, mas alguma implementação padrão já vai existir.  
**Pedro Correia:** É que é o exemplo, eu vou dar mais uma vez o exemplo de home lá em home equity, se você faz eh política de crédito, se eu não me engano, acho que análise de crédito, depois de 30 minutos já não faz efeito, porque um analista de crédito demora menos que menos que 30 minutos para fazer essa essa análise de crédito. Então, só que isso a gente não consegue saber. Vitor, é análise de crédito, né? Eu não me lembro se era análise de crédito ou ou era outra análise.  
**Victor Benjamin:** É, é a, é análise de crédito, sim, mas esses 30 minutos não é não é porque o analista de crédito consegue resolver, até porque ele tem uma fila para resolver. Na verdade, a gente tinha um timeout lá no Camunda que se não resolvesse em 30 minutos ele jogava pra mesa e a gente já revisitou.  
   
 

### 00:41:52

   
**Victor Benjamin:** Não tá mais assim. Mas ainda assim, eh, é importante a gente diminuir esse tempo até para ter uma uma experiência  
**Pedro Correia:** Так,  
**Victor Benjamin:** mais síncrona, né? Porque essa análise de crédito ela é possível e um percentual eh da nossa experiência, o cliente eh pelo site no final ele consegue ver a proposta eh a proposta de de crédito gerada por por essa por essa política, a partir dessa política, gerada uma proposta a partir dessa política. Então, quanto menor o tempo, melhor.  
**Pedro Correia:** Boa. Legal, pessoal. Alguém tem mais alguma dúvida?  
**Leandro Oliveira Gomes Corral:** Eh, eu tenho uma sobre a questão que você falou, ah, de partir ali para Autofim e ter um winerce e tal. Eh, uma coisa que não ficou claro para mim é todo esse documento parece que final das contas são muitas reestruturações internas em si de como funciona a a plataforma, como vocês querem que funcione, mas a a interface que as BU falam hoje, vocês acham que vai ter grande interferência ou vocês pensam em fazer alguma retocpatibilidade, alguma coisa assim?  
**Pedro Correia:** Existe momentos específicos de retrocompatibilidade, principalmente pré BSP ali, que que é o nosso principal eh dificuldade ali, porque quera não, ele tem contato com muitas BU e quera não a gente vai ter momentos diferentes de adaptação de cada uma das Buds, tá?  
   
 

### 00:43:39

   
**Pedro Correia:** Então esse é o a principal recor compatibilidade que a gente vai ter ali. Eh, depois eu posso te passar, Leandro, qual que vai ser a quebra na de contrato que a gente vai ter entre um serviço e outro, tá bom? Eu acho que isso vai ficar um pouco mais claro para vocês ali. Eh, tem um outro documento onde ele fala exatamente o quais vão ser as mudanças. Então, hoje a gente tem diversas rotas ali, acho que são cinco ou seis e a gente vai ter apenas duas rotas, tá? Então, uma rota para consulta e outro para rodar política e outro para consulta. Basicamente são essas duas rotas que a gente vai ter. Eh, eu vou eu vou depois pegar todos esses documentos aqui, que eu não tenho muitos links. Eh, e eu mando para você para ficar um pouco mais claro quais são essas mudanças.  
**Sergio Orugian Scudelari Telles:** Ah.  
**Pedro Correia:** Pode ser?  
**Eduardo Costa:** Mas assim, vai ter mudança, tá? Tanto vai ser um serviço novo, eh, sei lá, o end point paraa execução vai ter mudança de contrato  
**Sergio Orugian Scudelari Telles:** Bra.  
**Eduardo Costa:** e, por exemplo, lá hoje o resultado no modelo assíncrono é um evento, o evento vai ser um novo evento. Como vai ter essas quebras de compatibilidade não vai ser necessariamente existo, né?  
   
 

### 00:44:57

   
**Eduardo Costa:** Eh, esse é um dos motivos de a gente dedicar um tempo do time de plataforma para ajudar na migração e no inerce, então pelo menos nas políticas principais, etc. Eh, para compensar eh esse esforço que é necessário para aderir ao ao novo sistema. M.  
**Leandro Oliveira Gomes Corral:** Não, beleza. É, não, minha preocupação era para is porque assim, qualquer migração que eu fiz assim de plataforma, o primeira coisa que você tentava fazer, ver se cara, será que a gente consegue ser retrocompatível? Porque, cara, pode ser uma mudança muito grande, de adoção e tal. Uma coisa que eu já vi um pouco aqui na, acredito que ser um problema meio crônico de adoção, né? Você tem várias versões de API, bota aí low V1, V0, person e fica tudo pela metade, sabe? Então, como isso aqui é ainda mais crítico, né? se conseguir se  
**Sergio Orugian Scudelari Telles:** Ah.  
**Leandro Oliveira Gomes Corral:** minimizar esses esforços ser melhor, mas beleza.  
**Pedro Correia:** É isso, pessoal. Mais alguma dúvida?  
**Leandro Oliveira Gomes Corral:** Última última dúvida. Então, eh, tem um ponto, vocês falam de assincronia e tinha até um comentário do Aurélio ali e tal.  
   
 

### 00:46:18

   
**Leandro Oliveira Gomes Corral:** Hoje vocês enxergam, e aí pode ser falta de conhecimento meu, assim, eh, vocês enxergam que tem necessidade de ter um procedimento síncrono para alguma regra assim? Porque eu eu sinceramente tomei sua opinião que cara eh use a síncrono a menos que você sei lá tem que botar minha cola no pescoço, tentar me matar, uma coisa assim. Eu falei síncrono, ah, que dá muito mais liberdade pra gente ser mais resiliente e tal, né? É só pensar, tem alguma coisa que vocês acham que, cara, não tem como, eu vou ter que sim dar suporte, né? M.  
**Pedro Correia:** Eh, cara, fala  
**Eduardo Costa:** É,  
**Pedro Correia:** aí, Fred.  
**Eduardo Costa:** eu eu concordo que eh a gente tem que priorizar o máximo assíncrono. Eu também acho que não deveria ter um motivo assim eh para usar síncrono, mas um problema que a gente pode ter são sistemas específicos que eh podem ter alguma dificuldade em implementar esse modelo, né? seja consumir eventos de cafa, de saída e tudo mais, porque é algo que não é feito hoje. E aí isso poderia dificultar um pouco a migração, né, para mudar o paradigma. Mas eu concordo de durante essa migração, eh, a gente, eh, priorizar e, e incentivar e questionar, assim, priorizar o máximo adotar o Assin, e questionar e entender por que ainda faz sentido ter algum  
   
 

### 00:47:48

   
**Pedro Correia:** Per  
**Eduardo Costa:** modelo simples, porque eh eu também gostaria que todas as execuções fossem assíncronas. Aí eu não sei se tem algum cenário muito específico. Eu sinceramente no sei lá, nos produtos que eu passei aqui, eu não cheguei a ver algum caso assim, a não ser que tem um sistema muito simples que não tem uma estrutura ali de eventos pronta para trabalhar dessa forma. Então acho que conforme for rolando a migração, sempre que a gente identificar uma execução síncrona, acho que vale ter esse questionamento do tipo, realmente precisa, mas eu não sei aí se vocês t algum caso assim, vocês podem compartilhar que tipo, pô, se esse caso realmente precisa pro esse esse motivo. M.  
**Victor Benjamin:** É, a gente tem um caso em home equity que é a política de limite roda no crio e ela é síncrona. Ela precisa ser síncrona, mas na minha opinião ela nem deveria ser uma política no crivo.  
**Pedro Correia:** О.  
**Victor Benjamin:** Eu acho que foi uma decisão errada e eu acabei sendo voto vencido na época. Então é é um bom questionamento nesse caso dessa política que eu tenho caso do PQ a gente tem intenção de passar para síncrono e tenho esse caso da política de limites que para mim ela nem deveria estar no crio. Então é um ponto importante.  
   
 

### 00:49:12

   
**Valdeli Moscatelli:** Eu posso trazer aqui as políticas de BSP, né? A gente tá na esteira e a gente tem que ir o mais rápido possível. Eh, eu tenho que consultar informação, vai ou não vai com esse cliente aqui de e consignado. Então, eu também vejo que esse é um ponto. E pensando em enfim, ops, a gente tem eh a gente táava desenvolvendo agora um motor de decisão de ajuizamento e tem uns cálculos. Então, de acordo com as informações que tem lá de débitos veiculares, a gente tem que decidir na hora se ele vai para um ajuizamento ou não, se ele vai para uma entrega amigável ou não. H, e na hora também de outro momento de consultas veiculares, é que tá lá no sistema externo da PRJURIS e tem alguém solicitando as informações de débitos veiculares para passar pro juiz. Então, se ele tá lá clicando um botão, ele quer a resposta na hora. Esse até poderia ser a, né? Eh, mas na no momento da decisão e lá e novo consignado, eu vejo que deveria ser mesmo.  
**Pedro Correia:** É,  
**Valdeli Moscatelli:** Tá sem,  
**Pedro Correia:** é assim,  
**Valdeli Moscatelli:** né?  
   
 

### 00:50:27

   
**Pedro Correia:** só só  
**Leandro Oliveira Gomes Corral:** Ja.  
**Pedro Correia:** adicionando aqui também, existe um contexto histórico e também uma em alguns locais e é mais simples adicionar o o síncrono. Eu acho que ventos tá assim, tá tá todas estão síncronas, se se eu não me engano, todas estão síncron lá. Eh, o que Falco comentou ali, quer ou não, a gente consegue fazer no assíncrono, né? eh, a gente consegue fazer essa resposta na hora e simplesmente se a gente não conseguir responder eh eh a gente mata a resposta, a gente não precisa ter tentativas ali. Eh, então assim, existe mais um outro ponto também com relação a esse contexto histórico, é algumas vezes quando forem foram fazer essa migração para no caso antigo ali quando eram para se adaptar ao modelo ao modelo de credence vocês faziam eh essa essa decisão dentro da BU, elas já faziam esse modelo síncrono, eh, e tinha o conceito de ser mais rápido. Então, só houve a replicação desse dessa dessa forma com que elas faziam, tá? Ah, depois a gente viu  
**Leandro Oliveira Gomes Corral:** Tam.  
**Pedro Correia:** que é bem mais bem não existe essa velocidade e até para nós é muito melhor que seja todas as síncronas, tá? Pra plataforma. Yeah.  
**Leandro Oliveira Gomes Corral:** É só só um ponto para para trazer.  
   
 

### 00:51:58

   
**Leandro Oliveira Gomes Corral:** Sei que a gente já acabou o tempo aí, mas assim, eh, quando foi entrar nessa discussão de 5,5 discussão 1 milhão de vezes em outros lugares também, a gente não associar algo assíncrono com algo lento. Ele não é lento, ele só não é síncrono. São dois paradigmas diferentes. Você consegue fazer rápido da mesma forma. É, claro, tem alguns, né, hops a mais ali, mas traz traz benefício assim. Eh, só trazendo um exemplo, e aí não é daqui, eu coloco da onde estava trabalhando lá no BS, tipo, o Pix em si que passa um milhão de camadas, ele é totalmente assíncrono, totalmente assíncro. E eu acho que ninguém deve achar lento quando você faz uma transferência por lá. Eh, só pra gente entender assim que no final porque é assim quando vai demorar alguma coisa assim. Mas eu acho que o maior problema é que o Edu trouxe assim, é uma mudança de paradigma assim, sabe? É mais fácil chamar um request HTP. Deixa eu ter que mudar um pouco forma de trabalhar porque agora você faz uma chamada e ela vai retornar um dia.  
   
 

### 00:53:02

   
**Leandro Oliveira Gomes Corral:** Você tem que tratar isso, né? Tem tem outros problemas  
**Sergio Orugian Scudelari Telles:** Eu  
**Leandro Oliveira Gomes Corral:** inerentes aí que a gente vai ter que incorporar no dia a dia, né? No contexto de programação em si, né? M.  
**Pedro Correia:** Eu concordo. Eh, fala  
**Sergio Orugian Scudelari Telles:** eu  
**Pedro Correia:** aí,  
**Sergio Orugian Scudelari Telles:** acho que  
**Pedro Correia:** S.  
**Sergio Orugian Scudelari Telles:** tem até outros, não ia falar que pro Leandro, eu acho que tem até outros pontos que eu queria depois entrar um dia que a gente for conversar mais detalhado nisso.  
**Pedro Correia:** Excelente, pessoal. Eh, dado tempo também, eh, eu mando para vocês, eu já mandei para vocês o documento, depois eu mando para vocês também quais são as quebras ali, principalmente que o Leandro acabou perguntando. Eh, vai ter bastante impacto em todos os deus. Ah, e Val, acho que nós vamos precisar talvez de uma outra conversa, eu, você, o Paz e o Edu, pra gente falar como a gente vai organizar ali o dia a dia também com o BSP. Tá? Eh, de todo modo, putz, eu queria agradecer o tempo de vocês aqui. Se vocês tiverem qualquer dúvidas ah com relação ao que que a gente tá fazendo aqui, uma estratégia bem grande eh dentro da nossa estrutura. Ah, eu, quer cumprimentar alguma coisa?  
**Leandro Oliveira Gomes Corral:** Ob.  
   
 

### A transcrição foi encerrada após 00:54:47

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
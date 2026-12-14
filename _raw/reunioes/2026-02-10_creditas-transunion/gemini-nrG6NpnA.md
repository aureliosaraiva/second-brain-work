# ð Observações  

 10 de fev. de 2026

## Creditas \<\> TransUnion

Convidados [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Mariana Marcela Mercier De Oliveira](mailto:mariana.mercier@creditas.com) [](mailto:bruna.miarelli@transunion.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Tinem, Fernando](mailto:fernando.tinem@transunion.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Creditas \<\> TransUnion](https://www.google.com/calendar/event?eid=MjQ5ZGQyZ21oNnE5b3ZtZmhxcGV1c29mdjcgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.7iqsz7pym8uv) 

  

### Resumo

Bruna, com o apoio de Gabriel, apresentou o Crivo, um monolito .NET da Transunion com arquitetura para alto volume transacional, ressaltando que o *auto scaling* requer carregamento antecipado de *cache* (warm-up) das políticas da aplicação, um processo que Renato Zannon, Marcelo Lucio Onofre Nogueira e Rafael Leonardo detalharam. Os participantes discutiram opções de banco de dados, com Bruna esclarecendo que a migração para Aurora (Postgres), motivada pela redução de custos segundo Mariana Marcela Mercier De Oliveira, implicaria em começar o banco do zero devido à complexidade da transformação de dados, uma preocupação de segurança e do método "Big Bang" levantada por Ana Lucia e Fabricia Doria, em contraste com a possibilidade de *backup* e *restore* para RDS SQL. O grupo ainda discutiu a separação de serviços (transacional vs. relatórios), a restrição de *containers* (aguardando .NET Core), a estrutura de banco de dados (dois *clusters* SQL em alta disponibilidade), e Bruna se comprometeu a enviar o MER do banco e *scripts* para Mariana Marcela Mercier De Oliveira, garantindo o suporte em caso de alterações no banco questionadas por Marcelo Lucio Onofre Nogueira.

### Detalhes

  - **Visão Geral e Arquitetura do Crivo** Bruna apresentou o Crivo como um monolito .NET da Transunion, que roda exclusivamente em Windows e utiliza um balanceador de carga com instâncias EC2, atualmente com sete máquinas. Ela explicou que é possível fazer uma divisão de serviços dentro das instâncias Windows, separando a API transacional de relatórios. A arquitetura a ser desenhada deve considerar o alto volume transacional do cliente ([00:00:00](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.qyto28dzeiub)) ([00:02:29](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.7qixcsw3lkzg)).
  - **Opções de Banco de Dados e Migração** Os bancos de dados homologados são SQL, Oracle e Aurora, sendo o Aurora uma opção para quem está na AWS devido ao custo ([00:00:00](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.qyto28dzeiub)). Bruna esclareceu que, se o cliente optar pelo Aurora, uma migração a partir do SQL Server atual exigiria começar o banco do zero na AWS, visto que a Transunion não migrou dados em experiências anteriores com o C6. No entanto, se optarem pelo RDS SQL, é possível utilizar backup e restore para transferir a base de dados ([00:01:10](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.rrtdqdhzr6cr)).
  - **Auto Scaling e Cache do Crivo** Bruna, com apoio de Gabriel, discutiu o auto scaling, mencionando que o Crivo na versão mais recente é compatível. No entanto, devido à característica transacional da Creditas, é necessário prever e subir instâncias antecipadamente, pois o Crivo precisa carregar um cache das políticas ao subir, o que pode levar cerca de 15 a 20 minutos ([00:03:47](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.ol2ecx7zmov7)) ([00:07:07](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.gjy8bha409vn)). O cache não é persistente nas instâncias e toda a informação reside no banco de dados ([00:04:57](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.7a1snwnygfy4)).
  - **Processo de Warm-up do Cache** Renato Zannon questionou se o cache era de consultas, mas Bruna explicou que se trata do carregamento das políticas da aplicação, um processo que depende da quantidade e tamanho das políticas ([00:04:57](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.7a1snwnygfy4)). Bruna informou que o warm-up exige pelo menos uma chamada após a instância subir ([00:07:07](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.gjy8bha409vn)). Para evitar timeouts na aplicação do cliente, as instâncias devem ter o cache aquecido antes de serem colocadas no balanceador, o que pode ser automatizado com uma chamada "fake" de login via API ([00:08:06](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.4pvtoakdiwgm)). Marcelo Lucio Onofre Nogueira perguntou sobre uma notificação de carregamento do cache, e Bruna respondeu que o status deve ser inferido pelo tempo de resposta da chamada de teste ([00:09:25](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.gk0bhlbumsib)).
  - **Requisitos de Versão e Roadmap para Containers** Renato Zannon perguntou sobre as restrições de versão do Crivo. Bruna listou as versões restritas suportadas: Servidor 2019 ou 2022, .NET 4.8, e SQL 2019 ou Oracle 19 ([00:10:41](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.z3pimuyb2cmo)). Marcelo Lucio Onofre Nogueira questionou sobre rodar em containers, e Bruna confirmou que isso só será possível com o .NET Core, o que está no roadmap da Transunion, mas não para o ano corrente, devido à complexidade da mudança ([00:11:55](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.y0o0f6grlh2x)).
  - **Estrutura e Separação dos Bancos de Dados** Rafael Leonardo questionou sobre os servidores de banco de dados e seus requisitos computacionais. Bruna explicou que os requisitos são semelhantes aos dos servidores de aplicação e prometeu fornecer os dados de CPU e memória ([00:13:10](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.1403tnoturch)). Ela detalhou a estrutura atual com dois clusters de SQL de três nós cada (um para Crivo e outro para Relatórios) em alta disponibilidade. A separação entre transacional e relatórios é mantida para evitar impacto ([00:14:26](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.hehswqnt3osr)).
  - **Separação de Serviços e Revisão de Arquitetura** Marcelo Lucio Onofre Nogueira levantou a possibilidade de separar a geração de relatórios (PDF) do serviço principal, o que Bruna confirmou ser possível ao direcionar uma URL diferente do balanceador para um pool de máquinas específico ([00:20:46](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.167o96qln1nn)). Bruna afirmou que esta revisão de arquitetura, com separação de serviços, deve ser feita em conjunto com o cliente, independentemente da migração, e pode incluir a separação por Unidade de Negócios (BU) ([00:22:52](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.rzyljv6xc3cv)).
  - **Estratégia de Migração e Preocupações de Segurança** Renato Zannon propôs uma replicação temporária via túnel reverso para uma migração contínua ([00:18:09](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.1rv18oehgl7g)) ([00:20:46](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.167o96qln1nn)). Bruna considerou a replicação de banco de dados um assunto delicado devido à segurança, visto que a rede do cluster do Crivo hospeda outros clientes. A sugestão da Bruna foi o método "Big Bang" com backup e restore, reconhecendo que migração contínua é pouco provável ([00:19:28](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.vo2z3uuoltp8)). Ana Lucia e Fabricia Doria expressaram grande preocupação com o cenário de migração tudo ou nada e o risco inerente ([00:30:54](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.73a0urntd6iv)).
  - **Planejamento da Migração e Histórico de Dados** A sugestão de Bruna para o planejamento da migração é começar pela construção do ambiente de homologação na AWS ([00:28:13](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.9pb1s57kwzi1)). Ana Lucia indagou se a migração poderia ser feita por etapas (como por BU), mas Bruna explicou que isso não seria ideal, pois a transferência do banco de dados (que é sequencial em código de operação) acarretaria em perda de histórico se as bases não fossem unidas ([00:29:37](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.wx7qymrj9ad8)). Bruna e Fabricia Doria ressaltaram que, por não haver precedente de migração neste volume, um trabalho assistido e um esforço conjunto seriam essenciais para estimativas e acompanhamento ([00:32:20](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.qioxzsmpuxqb)).
  - **Acesso e Estrutura do Banco de Dados para a Equipe de Dados** Mariana Marcela Mercier De Oliveira solicitou um usuário para ver a estrutura do banco de dados ou um script para capturar as informações, ao que Bruna respondeu que o acesso direto não seria possível. Contudo, Bruna se comprometeu a enviar o MER do banco e os scripts para criação da estrutura ([00:34:56](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.ejqr5k6yyq34)). Bruna também esclareceu que, no SQL, o setup pode criar a estrutura do banco, mas para Oracle ou Aurora, a execução dos scripts é obrigatoriamente manual ([00:37:14](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.2cg45iyi91yb)).
  - **Suporte e Motivação para Aurora** Marcelo Lucio Onofre Nogueira perguntou se a atualização ou alterações no banco de dados, como criação de índice, afetaria o suporte, e Bruna assegurou que o suporte continuaria ([00:38:23](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.bxc7nwiflcmr)). Mariana Marcela Mercier De Oliveira questionou a motivação de um cliente anterior migrar para Aurora (Postgres). Bruna confirmou que a decisão foi unicamente por redução de custo, e não houve perda de performance em comparação com SQL Server ou Oracle ([00:39:51](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.e2esbmwzz9dg)).
  - **Custos da Reconstrução de Cache na Migração para Aurora** Bruna explicou que a migração para Aurora (Postgres) é um trabalho manual de exportação e importação de usuários e políticas, sem migração dos dados do SQL. Essa decisão foi tomada devido à enorme complexidade de transformação de tipos de dados. Uma implicação é a perda do cache das fontes ([00:40:59](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.i7qyznkqz1tu)). Rafael Leonardo e Jefferson Schwantes discutiram o custo da reconstrução do cache (que leva 30 dias para normalizar) versus a economia com a infraestrutura Aurora, algo que a Creditas pode avaliar de forma autônoma usando os relatórios do Crivo ([00:45:00](https://docs.google.com/document/d/1p98NybDcuo0LNuw78WF9tZ_5xj4oBuVjRo-nrG6NpnA/edit?ouid=108913238464406425154#heading=h.mdyb55tcjbj7)).

### Próximas etapas sugeridas

  - Bruna irá mandar toda a documentação de pré-requisitos e os requisitos computacionais (processador e memória) dos bancos de dados.
  - Bruna irá discutir internamente com os DBAs e time de segurança a estratégia de replicação de banco de dados para a migração.
  - Bruna irá enviar a documentação MER e o script de criação de estrutura (sem dados) do banco transacional e de relatório para Mariana Marcela Mercier De Oliveira.
  - Bruna irá enviar as documentações e os scripts solicitados, incluindo os da Mariana Marcela Mercier De Oliveira, após o almoço.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qhSO-6u8SY28F9yNu7dTDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 10 de fev. de 2026

## Creditas \<\> TransUnion - Transcrição

### 00:00:00

   
**Bruna:** Boa. Eh, bom, então, basicamente o Crivo, ele é um sistema DNET, né, um monolito desenvolvido pela Transunion. Eh, ele roda em só em Windows, né? Eh, então a gente tem instâncias Windows, como você pode ver aqui no lado esquerdo, a gente tem um balanceador ah com cinco máquinas, foi recentemente adicionado outras duas, tá? A gente consegue fazer uma divisão de serviços, mas longe de ser um microsserviço, tá? O que que a gente consegue fazer aqui dentro dele? eh dentro das instâncias Windows que a gente tem, eh separa API, eh e relatórios, por exemplo. API é a parte de de transacional de vocês da parte de relatórios, que é o que a gente já faz hoje, tá? Então a gente tem algumas limitações por ele ser assim, mas a a arquitetura que a gente vai desenhar aqui em conjunto é importante a gente pensar principalmente no volume, né, que o volume de vocês transacional ele é ele é alto, então fazer algumas separações aqui, tá? Banco de dados, a gente tem homologado SKL, Oracle e Aurora, tá? Acho que vocês por estarem na WS podem pensar em questão de custo e paraa Aurora. Qual é o ponto aqui? Hoje vocês estão numa instância SQL.  
   
 

### 00:01:10

   
**Bruna:** Se a gente for pensar em Aurora, a gente teria que eh fazer uma migração pensando em começar esse banco do zero na WS, tá? Se for SQL, a gente pode ter eh pensar numa estratégia de fazer um backup da nossa base e alguma forma segura eh fazer esse essa cópia da base para vocês vocês restaurarem num RDS SQL. Aí tem o DMS, eu não, aí eu peço ajuda até de vocês. Acho que vocês conhecem muito mais de AWS do que a gente. Ah, com relação ao DMS. Não sei se a gente consegue converter esses dados daqui de SQL para Aurora. Não é, é a experiência que a gente teve com a C6, a gente não migrou. Então, a gente já fez uma eh uma a gente tá fazendo uma migração, tá, de um cliente nosso que saiu também de SKL para Aurora e a gente não fez essa migração dos dados, tá? Tá começando tudo do zero também lá. Então é legal a gente pôr essa premissa, porque se a gente for pensar eh em levar o histórico que a gente tem aqui, a gente vai ter que eh vocês vão ter que provisionar um RDS SQL, tá bom? sobre balanceamento, acho que um application load balancer aí vai atender tranquilamente, tá? E aí aqui tem uma questão de segurança também que é o quê?  
   
 

### 00:02:29

   
**Bruna:** Hoje o o a PI de vocês, ela tá atrás de um cloud flare, não tá representado nesse desenho, mas a gente tem um cloud flare aqui na ponta da internet, né, antes de chegar no nosso fil, eh, pr pra p de vocês. Como se numa possível migração vocês forem manter isso dentro de uma de uma mesma VPC ou até em VPC diferente com comunicação com o que vocês têm hoje que que do sistema que faz a chamada ao crio. Eu acho que a gente pode até colocar isso num numa em algo não público, né, para vocês fazerem a chamada interna aí. Ah, eu não sei também se o ALB ele obrigatoriamente dá um endereço público, mas acho que via Security Group a gente consegue fechar essa comunicação. Então aí seria algo mais estrito até porque como vocês não fazem chamada de um de outros lugares só somente do do fronte de vocês que chamam o crivo, talvez a gente poderesse pensar em algo mais restrito aí também, né, para para essa questão. Ah, bom, aqui basicamente é isso, tá? Aí vocês podem ver lá do lado esquerdo cri, do lado direito relatórios, é a separação de serviços que eu falei, balanceamentos de EC2. Aí vocês podem colocar o número de instâncias que for que for necessário pro volume. Com relação ao outcaling, acho que vou até pedir ajuda pro Gabriel.  
   
 

### 00:03:47

   
**Bruna:** Acho que a a própria C6 também já fez, né? Não sei se tá funcionando. Tá funcionando, tá? Tem uma questão de versão de crio, né? Que que precisa ser ser a versão mais recente. Mas o já tá nessa. Ah, já tá. Tá boa. Porque a gente tem a gente cria um hash da máquina. quando instala o crivo. Então, eh, para fazer o outcaling tem uma particularidade de versão aí, tá? Eh, mas eu vou até entrar um pouco um num num ponto até que a gente deveria ver um pouquinho mais paraa frente, o cuidado que a gente tem que ter com o outcaling pela característica de transação da acreditas, tá? eh não deix eh não fazer essa subida imediata logo ao ao aumento de volume, porque o crio, ele tem que carregar um cash, então as primeiras transações dele eles vão demorar um pouquinho mais. Se a gente subir isso na hora do do aumento de volume, a gente pode ter um problema de tempo de resposta para os usuários, para paraa aplicação de vocês. Então, seria mais ou menos que assim, prever os horários de maior eh volume e subir essas instâncias antecipadas, tá? vai começar a entrar volume nelas eh antes de que antes de de ter um um volume maior.  
   
 

### 00:04:57

   
**Bruna:** Mas obviamente acho que tudo isso a gente precisa testar, vai ser algumas questões que a gente precisar alinhar durante o projeto se isso for viável. Eh, fala, Zanon.  
**Renato Zannon:** Eu fiquei com uma dúvida aí. Quando você diz cash, você quer dizer cash da consulta das fontes ou outro tipo de  
**Bruna:** Não, não é um cash da aplicação. Quando ela sobe, ela precisa carregar as políticas do crio.  
**Renato Zannon:** cash?  
**Bruna:** E aí isso demora um tempinho e aí as primeiras consultas, inclusive elas vão ter um tempo um pouquinho maior, tá? Não é o das consultas da da das  
**Renato Zannon:** Tá bom?  
**Bruna:** fes.  
**Renato Zannon:** Então é basicamente um cash em memória ali do que foi do que foi definido nas políticas. Não tem nada. É, é, acho que emendando outra pergunta,  
**Bruna:** Exato.  
**Renato Zannon:** não tem nada persistente nas instâncias do crime em si, é só no banco de dados ou tem algo ali?  
**Bruna:** 100% das informações estão no banco de dados.  
**Renato Zannon:** Tá boa.  
**Eduardo Costa:** E esse processo de cash,  
**Bruna:** Porque a gente tem isso é que  
**Eduardo Costa:** de carregar as informações,  
**Marcelo Lucio Onofre Nogueira:** Oh.  
**Eduardo Costa:** ele é algo demorado?  
**Bruna:** ele depende muito da quantidade de políticas de usuário, da estrutura, do tamanho das políticas.  
   
 

### 00:05:58

   
**Bruna:** Então isso é variável conforme realmente a utilização. E hoje eh eu eu não vou falar o número hoje porque eu não tenho de cabeça do ambiente de vocês hoje aqui qual é esse tema. Se eu falar, vou est errando o feio. É, mas a gente pode obviamente levantar todas essas informações, porque passar qual o tempo hoje médio que faz essa subida de cash. Certamente, se a gente evoluir com essa conversa,  
**Marcelo Lucio Onofre Nogueira:** M.  
**Bruna:** a gente vai precisar fazer uns testes aí de principal de auto scaling, que não, que é um cenário que a gente não tem hoje com vocês. Então, eh, isso seria muito importante a gente ajustar esses tempos de subida e descida de máquina, tá? para não ter impacto na operação.  
**Rafael Leonardo:** Eh, eu eu ia perguntar justamente se isso era algo que é que é comum a todas as instâncias que eh que fazem parte do parque atualmente eh se é algo que, enfim, leva um tempo relativamente padronizado ou não. Mas eh bom, beleza, eu já entendi que a gente vai precisar evoluir isso num segundo momento, tá perfeito. Mas só, enfim,  
**Marcelo Lucio Onofre Nogueira:** Так.  
**Rafael Leonardo:** se possível, a gente consegue ter noção de uma ordem de grandeza. Eh, a gente tá falando de minutos, dezenas de minutos ou eh horas de warmup carregar  
   
 

### 00:07:07

   
**Bruna:** minutos assim abaixo de uma hora, né?  
**Rafael Leonardo:** cash.  
**Bruna:** É, deve ser só eu vou chutar, mas a gente depois consegue confirmar. Deve ser em torno de 15 a 20 minutos esse cash aí para  
**Rafael Leonardo:** Tá perfeito.  
**Bruna:** subir. Acho que  
**Renato Zannon:** E isso aí, me dando uma pergunta rápida. Perdão, Marcelo, mas eh só em cima disso.  
**Bruna:** tava  
**Renato Zannon:** Esse é um cash que é do tipo as primeiras requisições vão ser lentas porque ele tá montando o cash ou é um cash que é no momento que a aplicação sobe? Então, por exemplo, eu poderia subir uma instância e deixar ela 15 minutos sem receber tráfego para o cash fazer o warm up ou eu tenho que necessariamente ter tráfego chegando nela para performance ficar adequada? M.  
**Bruna:** normalmente tem o primeiro a primeira chamada para ele poder subir todas essas questão. Então, então você tem que subir a instância e já fazer pelo menos uma chamada, um login que seja, e aí ele vai subir todo esse cash. Então, se você já subir ela no pool para receber requisições, então todo mundo que bater ali, ele vai ficar esperando subir esse cash. Então, imagina que se fosse, vou dar exemplo aqui, imagina que fosse 15 minutos.  
   
 

### 00:08:06

   
**Bruna:** Então, toda a requisição que vai ter lá no no balanceador, já direcionar para ela, porque a porta vai est no ar, ele vai ficar esperando esses 15 minutos. Então, toda a requisição que bater ali do seu lado vai dar time out, porque você não espera todo esse tempo para receber o retorno. Então, teria que subir primeiro esse cash para dar isso e eh habilitar essa máquina no balance para poder começar a receber requisições.  
**Rafael Leonardo:** Eh, pô, eventualmente a gente, eh, até para entender como outros clientes fazem, eh, dentro dessa, assumindo essa premissa de que a gente precisa fazer uma requisição eh para gerar o armap, eh essa requisição poderia ser ah ser eh digamos assim artificial. Então, putz, como parte do meu processo de eh acrescentar uma instância dentro do balancer, eu tenho uma requisição, enfim, padrão com não dá para fazer um cliente fake, né? Mas é com dados que vão trigar eh um um processamento de política que a gente tolera não ter resposta para que eh a gente consiga fazer o processo de warmapping background. Como é que outros clientes atualmente lidam com isso? Vocês comentaram do C6 e da XP. Eh, se vocês tiverem contexto de como eles resolvem esse problema atualmente, seria, mas a gente vai precisar se aprofundar nisso depois, mas Mas para ter uma ideia,  
   
 

### 00:09:25

   
**Bruna:** Sim, sim. Mas a ideia seria essa mesmo. No no seu processo de subir a instância, daria para fazer a chamada via API do login e aí ele vai fazer essa subida do cash e você consegue sim automatizar ali e fazer a chamada depois de ah uma operação com dados fixos ali para você ter um OK e falar: "Beleza, a instância já subiu". E aí segue o o fluxo para colocar no balance, esse tipo de coisa. É é nessa linha mesmo, tá? Não precisa ser nada manual nesse processo. Dá para automatizar  
**Marcelo Lucio Onofre Nogueira:** Mas, ô,  
**Bruna:** sim.  
**Marcelo Lucio Onofre Nogueira:** ô, Sampaio, eh, esse tempo de de colocar a máquina no no balanceador, a gente recebe alguma notificação. Por exemplo, a gente pode pensar num diccionário automático de de adicionar a máquina, fazer essa chamada fake ali para começar o carregamento do do cash. Mas quando é que a gente tem uma notificação para dizer, olha, carregou o cash, a gente pode já pode colocar essa máquina no balanceador ou não tem isso?  
**Bruna:** É,  
**Marcelo Lucio Onofre Nogueira:** Eh,  
**Bruna:** não tem notificação. Acho a gente vai ter que ver o resultado desse dessa chamada teste, Marcelo. Tipo assim, ó, vê, faz essa chamada de teste, vê o tempo de resposta dela, quando tiver satisfatório, a gente jogar isso pro balance.  
   
 

### 00:10:41

   
**Bruna:** Assim, de novo, eh, a gente pode pegar detalhes aqui também com outros clientes que fazem, eh, porque realmente não tem não tô por dentro, tá? Mas o Gabriel tem contato com as pessoas lá, a gente pode pegar esses detalhes aí para discutir um pouco mais com um pouco mais de firmeza aqui do nosso lado, tá?  
**Renato Zannon:** Eu ia, eu ia um pouco na linha de requisitos. Eu queria entender assim quão restritivo o crio é em termos de versão  
**Marcelo Lucio Onofre Nogueira:** Ah.  
**Renato Zannon:** de Windows, versão de DNET framework, versão da SK Server. É algo que a gente consegue brincar um pouco ou são versões bem restritas que são suportáveis? M.  
**Bruna:** Hoje são versões restritas suportáveis. O servidor é 2019 ou 22 e a net é 4.8. E os bancos, eu também tenho o SK 2019, eh, o Oracle 19 e o Aurora. Eu preciso, eu não tenho de cabeça, mas é, não sei se é 1.15, algo assim. A gente também pode mandar toda, é, toda a documentação disso, tá, de pré-requisitos para vocês. Acho que na sequência a gente já pode enviar isso também.  
**Marcelo Lucio Onofre Nogueira:** Eh, com esse com essa versão do DCNET, a gente já consegue rodar em contain ou ter alguma  
   
 

### 00:11:55

   
**Bruna:** É só com Dnet Core que vai poder rodar em conterna,  
**Marcelo Lucio Onofre Nogueira:** Ah.  
**Bruna:** mas a gente não pode. Eh, é um sonho nosso também, tá, Marcelo? Eu ia falar que assim, eh, tá no nosso roadmap, tá? Não para agora, né, para esse ano, mas é um tema aqui que a gente que o time de produtos, né, no geral, soluções desenvolvimento, a gente já vem colocando no nosso roadmap pra gente entender como que a gente consegue possibilitar isso, tá? Eh, nessa questão de contar, realmente o que a gente falou, a gente a gente tá bastante limitado com relação é versão de Windows, né? é só em Windows que roda, eh, as versões são as mais recentes homologadas, enfim, a gente tá um pouco sim limitado com relação a isso, mas eh pelo menos pela parte de banco, a gente tem algumas algumas alternativas  
**Eduardo Costa:** É,  
**Bruna:** aí.  
**Eduardo Costa:** essa versão 4.8 tava olhando que ela é a mais atual nesse ecossistema DNET, que ele não é o core, né, que permite doerizar e etc, rodar em Linux. Eh, e a última versão de 2022, talvez, acho que não é mais evoluída, mas é a mais atual dentro desse contexto, né?  
**Bruna:** É isso mesmo.  
   
 

### 00:13:10

   
**Eduardo Costa:** é que para fazer a mudança,  
**Ana Lucia:** Ah.  
**Eduardo Costa:** né, do DNET core para esse outro é é uma mudança bem assim agressiva, né?  
**Bruna:** Bem agressiva.  
**Eduardo Costa:** Não  
**Bruna:** É. E aí o pessoal tá fazendo justamente o estudo e avaliando e vendo eh esforço, por isso tá no roadmap, né? Então eles estão fazendo estudo paraí ver o tamanho dessa desse esforço e e aí sim depois colocar no roadmap com data de entrega, entendeu? Mas é realmente tá tá em andamento isso aqui dentro, essas conversas e estudos para que isso aconteça.  
**Rafael Leonardo:** Eh, eu tenho uma eh uma dúvida em relação aos servidores de banco de dados. A gente tem dois. Ah, daí eu fiquei na dúvida de se são dois por segmento, então dois de banco do cri, dois de relatório, não são dois no total, um de cada. Eh, e aí aqui a gente tem o tamanho das bases, mas eu fiquei eh curioso para entender também o tamanho das instâncias de banco de dados atualmente, dado que são instâncias separadas. Eh, a gente tá falando de requisitos computacionais semelhantes aos de servidores de aplicação, muito maiores, muito menores,  
**Bruna:** eh bem semelhantes. Eu não,  
**Rafael Leonardo:** enfim.  
**Bruna:** a gente não colocou aqui no desenho, mas eu posso pegar esses requisitos computacionais, processador e memória, porque acho que isso influencia em licenciamento de SKL também, né?  
   
 

### 00:14:26

   
**Bruna:** Eh, quantidade de cores, etc. Eh, eu posso pegar esses dados para vocês, tá? Com relação à estrutura dos bancos são clusters on 2019. Então eu tenho hoje aqui no meu ambiente quando a gente lê DB crivo lá embaixo é um cluster de três nós em alta disponibilidade no primeiro data center porque a gente não tá na nuvem hoje, tá? Esse esse desenho de vocês, ele tá num data center da transunionel, não é a WS, não é nada, um data center um premis. Então hoje eu tenho no data center primário dois nós do Zone e no data center de DR mais um nó, tá? Isso é a estrutura que é hoje. Então, eu tenho um cluster de três nós de SQL para crio e um outro cluster de três nós para relatórios, tá? Pensando no cenário de vocês, assim, ah, a gente pode ter um RDS lá com ah com a HA, né, deles ah para crio e um outro para relatórios, tá? a gente separa transacional de relatórios para não ter impacto um no outro e a forma de uso também dos  
**Ana Lucia:** M.  
**Bruna:** dados é totalmente diferente, né? Então a instância também trabalha um pouco diferente nesse sentido, por isso que são separadas. Aí a gente pode até pensar, né, em ter uma réplica de leitura para pr pra parte de de data lake de vocês.  
   
 

### 00:15:43

   
**Bruna:** Eu não sei. Aí também eu preciso dar não, mas aí a data pode plugar direto na base de de relatório que não impacta no os nossos clientes fazem isso normalmente. É hoje não é feito direto porque tá na nossa infra aqui. É, vocês não têm acesso à nossa base, né? Mas a gente deu, tá, tá implementando essa questão de extraindo as informações das tabelas e jogando para vocês VFTP, né? Então esse processo tá acabando de ajeitar, né? Tem alguns pontos aí que a gente vai conversar com a Samila, com a Samila, com o pessoal de Acho que amanhã tem uma agenda pra gente fechar alguns pontos ainda, tá? Tá um pouco eh eh não tá 100% esse processo, mas já tá andando e enfim. Então essa teria essas duas formas de vocês também trabalhar com dado aí. Acho que na luta tá com a mão levantada.  
**Ana Lucia:** Não. E é só para falar aqui pro time de um ponto que a gente conversou ontem, que essa base de relatórios a gente tá com espurgo a cada do anos, que que a gente tá reavaliando se faz sentido, tá? Eh, talvez a cada seis meses fosse o suficiente.  
**Bruna:** Temado.  
**Ana Lucia:** Aqui do anos de relatório é muita coisa.  
**Bruna:** Não, ainda mais se transferir todos os dados para vocês, né?  
   
 

### 00:16:52

   
**Bruna:** Aí pode diminuir esse essa informação.  
**Ana Lucia:** Eh,  
**Bruna:** É, é, esses dados aí de 3.5 ta de transacional e 10 ta pode ser reavaliado, tá? porque eu sei que também eh tem o custo de manter por terra na WS,  
**Ana Lucia:** né?  
**Bruna:** né?  
**Ana Lucia:** Só um outro ponto, eu sei que é complexo, né, e tá no ro, mas o fato da gente tá falando eh do DNET, a gente tá numa versão ali de 2022 que não é evoluída, tem questão de segurança, né? Não migrar pro DNET core vai deixar a ferramenta cada vez mais exposta,  
**Bruna:** M.  
**Ana Lucia:** porque correções de segurança não são feitas, né? E aí, pensando numa ferramenta que é usada por instituições financeiras, é bastante crítico. Então, acho que fica esse alerta aí que eu se eu se tivesse no lugar de vocês estaria bem  
**Bruna:** É,  
**Ana Lucia:** preocupado e tentando priorizar o mais rápido possível.  
**Bruna:** na verdade na a gente tem tem a situação também aqui de de Infosc  
**Ana Lucia:** M.  
**Bruna:** complic e não é só porque os nossos petos utilizam, a gente também utiliza aqui como o nosso nossos produtos de entrega de crio, por exemplo, é um crio que a gente tem aqui hospedado, instalado, que a gente comercializa alguns produtos através dele.  
   
 

### 00:18:09

   
**Bruna:** Então a gente também tem essa questão interna. Então assim, não é só a preocupação de instituição financeira, a gente também tem aqui essa questão. A gente tem, tá na só para você saber também a título de informação, eh, toda a parte de scan de código, né, desenvolvimento seguro também a transunão é um birô, né? Então, a gente tem muito, muito cuidado com a a parte de segurança. O Otávio, que é o nosso gerente de segurança da informação, ele ele faz toda essa esse tracking de vulnerabilidades em código, em aplicação, eh endereça tudo isso aqui internamente. Se você quiser até um dia, a gente bate um papo para mostrar essa parte para você também, tá, Zanon?  
**Renato Zannon:** Boa. Eh, eu ia pensando nesses bancos de dados e até tentando materializar como é que poderia funcionar uma eventual migração. Eh, vocês até mencionaram DMS, né? Seria algo aceitável a gente pensar em uma replicação temporária, um processo de e enfim que que esses bancos sejam expostos de algum tipo de túnel pra gente poder replicar essa informação pro nosso pro nosso lado de um jeito mais contínuo, até pensando em sei lá, fazer um rollout, enfim, ou é algo que sei lá, na experiência de vocês geralmente é mais tudo ou nada, né?  
   
 

### 00:19:28

   
**Renato Zannon:** pega um dia que vai desligar backup restó e pronto.  
**Bruna:** Backup restor é na nas nas migrações que a gente teve, a gente teve já casos de clientes que eram rosteados e saíram, tá? Eh, foi backup restore, tá? a gente não teve nem a gente teria uma possibilidade de servir a SQL se a gente tivesse, tivesse um túnel, fechase, fizesse um CDC, algo do tipo, e depois eh fizesse essa migração. Mas tem a questão de segurança também, né? Vocês têm acesso direto ao nosso banco e esse este ambiente ele tem eh não o cluster em si, mas a rede que está o cluster tem outros clientes, né? Eh, então teria que ser a gente avaliar com calma. envolveu a a área de segurança aqui para pensar em algo do tipo, tá? Mas te adianto, já que assim o o é um assunto bem delicado, é um assunto bem delicado que exatamente pelas questões de segurança da Transunion, tá? A gente pensaria aí num backup restore mesmo, Big Bang, talvez num um backup restore full, depois um incremental só na no cutover, ah, algo do tipo, tá? Zan não não te dou muita esperança sobre ter algo contínuo assim, tá? um DMS ou algo do tipo, tá? Mas de novo vamos  
   
 

### 00:20:46

   
**Renato Zannon:** É, o que a gente poderia imaginar,  
**Bruna:** avaliar,  
**Renato Zannon:** talvez é um túnel reverso que vocês abrem o túnel pra gente, enfim, aí para porque talvez fosse mais tranquilo aí com time de segurança.  
**Bruna:** tá bom? Eu a gente avalia isso também. Se a gente evoluir, com certeza vai ser transferência de dados, vai ser um item muito importante  
**Renato Zannon:** Ah.  
**Marcelo Lucio Onofre Nogueira:** Boa.  
**Bruna:** aqui.  
**Marcelo Lucio Onofre Nogueira:** Eh, só uma dúvida, pessoal. Eh, hoje a gente tem hoje a gente tem no o nosso fluxo, a gente faz uma análise e geralmente as beas já vão atrás do PDF de relatório, né? E a gente identificou que isso tá no mesmo serviço.  
**Bruna:** Uhum.  
**Marcelo Lucio Onofre Nogueira:** A gente tem condições de separar isso hoje?  
**Bruna:** a geração de relatórios. Eh, se a gente fizer, não, acho que se a gente fizer geração de PDF, a gente de relatórios, não, de PDF, né, você diz, né, Marcelo?  
**Marcelo Lucio Onofre Nogueira:** Eh,  
**Bruna:** Mas se a gente criar uma PI como um RL para separar,  
**Marcelo Lucio Onofre Nogueira:** Ja.  
**Bruna:** não, mas se a gente fizer uma, tipo, uma instância, criar um servidor desses aí e uma URL específica para eles chamarem a a geração de PDF.  
   
 

### 00:21:43

   
**Bruna:** É assim, na arquitetura a gente pode separar isso, tá, Marcelo? Porque a a PI é a mesma, só muda o método. O que a gente pode fazer é para o a geração de PDF, a gente tem uma URL no balance diferente, balanceando para uma máquina diferente e só cair requisições de load PDF nela, por exemplo. Tá?  
**Marcelo Lucio Onofre Nogueira:** É, seria interessante colocar aí nessa infraestrutura que tá apartada ali para relatórios,  
**Bruna:** É,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Bruna:** então é é uma ideia é uma é uma boa ideia nesse sentido que a gente podia parar até algumas outras coisas adicionais, por exemplo, a o administrador, porque quem faz hoje eh a gestão das políticas, ele também cai nesse pool das cinco máquinas, né? Então a gente podia direcionar tudo que é é uso manual ali do usuário mesmo na tela, administrador, eh PDF, enfim, a gente mapear tudo que precisa. jogar para essas máquinas que estão de relatório, né, pro P de K e lá deixar só realmente a integração funcionando, né, batendo e operando. E e aí, Marcel,  
**Marcelo Lucio Onofre Nogueira:** política,  
**Bruna:** independ,  
**Marcelo Lucio Onofre Nogueira:** né? Não,  
**Bruna:** perdão.  
**Marcelo Lucio Onofre Nogueira:** deixa essa esse outro esse outro cluster só paraa execução de política, porque não impacta,  
   
 

### 00:22:52

   
**Bruna:** E e independente de de migração ou não,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Bruna:** essa revisão de arquitetura já é o que a gente tem que fazer, tá? A gente tá até pensando de repente fazer pro BU, assim por por unidade de negócios,  
**Marcelo Lucio Onofre Nogueira:** Так.  
**Bruna:** a gente ter essa separação, não sei, a gente precisa discutir aqui e independente se a gente vai criar isso na casa de vocês ou aqui dentro, essa separação de serviços, a gente vai chamar vocês para essa discussão, tá? É o a gente trouxe, né, Marcelo, acho que você tava de férias, mas a gente trouxe para Ana Lúa, né, também essa necessidade da gente rever essa arquitetura. Tem clientes nossos que eles possuem eh ambientes separados por Buss. Então, tem um ambiente só pro consignado, tem um ambiente só para pro para financiamento de alta, enfim, depende ali do negócio de cada cliente, mas existem esses casos que é para justamente não, né, ter algum tipo de impacto eh de algum produto em outro produto, né, para ele não ser ali impactado, que eu acho que faz sentido, talvez quando a gente fizer essa revisão de arquitetura, dado que vocês estão aumentando o volume, vão aumentar mais, eh, pra gente é é um item aqui que a gente vai ter que fazer com vocês, né, nos próximos prósimos dias, é da gente pensar também nesse cenário, tá?  
   
 

### 00:24:01

   
**Bruna:** Nessas possibilidades. É que tem a questão do cash, né, do banco, fontes, enfim, a gente vai ter que sentar isso independente também se for migrar ou se for ficar, tá, Marcelo? É uma é uma que a gente tem que  
**Ana Lucia:** É só para sinalizar pro Marcelo,  
**Bruna:** ter.  
**Ana Lucia:** a preocupação que a gente teve, Marcelo, que aí o pessoal da Transunião ficou com a lição de casa, é que quando a gente separa por BIU e etc, tem uma questão do cash não ser reaproveitado, cash e banco de dados também eles ficam apartados. Então a útil do pessoal aí é ver se a gente acha uma alternativa que a gente consiga separar a execução das políticas, mas mas que a gente reaproveite o cash e o banco de alguma forma.  
**Bruna:** Isso.  
**Ana Lucia:** Так.  
**Bruna:** E a gente tá vendo já esse ponto aqui internamente, tá no L. A gente tem uma uma agenda também para falar sobre esse  
**Ana Lucia:** Mom.  
**Bruna:** ponto. Mais alguma dúvida, pessoal? Vocês quiserem? Acho que eu vou voltar  
**Ana Lucia:** O material você vai mandar, né, Tinnen pra gente?  
**Bruna:** no a gente tem o manual de instalação, tem os pré-requisitos e o passo a passo lá. A gente manda para vocês, mas aí no manual ele vai ter os requisitos mínimos, eu acho, tá?  
   
 

### 00:25:22

   
**Bruna:** Então aí com relação à capacidade computacional aí, então vocês considerem o que tá no desenho, tá? Não o do manual e e a gente precisa mandar as informações do banco de bloco também.  
**Rafael Leonardo:** Eh, putz, uma última eh coisa que eu queria tentar explorar um pouco mais é algo que não tá representado nesse desenho, mas que vocês comentaram que existe atualmente é o uso da Cloudf. Eh, eu eu queria entender se a gente só usa CloudF como eh o af das requisições que estão vindo ou se eventualmente integração com birô a gente faz terminação MTLS eh na Cloudfur ou enfim, isso é feito diretamente dentro das instâncias do crio. Só enfim, tentando entender um pouco mais essa nuança de rede, acreditas da Creditas, não,  
**Bruna:** Claro,  
**Rafael Leonardo:** da Cloud Fer, era só incoming requests ou tipo tem algum outro fluxo que também tá lá?  
**Bruna:** é só incaming requests. É um AF, um AF mesmo, atua como AF, tá? Eh, se você dititar o endereço aí, creditas trço. Esqueci o o endereço de vocês, mas você vai ver que ele vai bater no endereço da Cloud Flare, tá? Para a saída a gente tem, como eu falei, algumas questões. Por exemplo, o o driver de esse fluxo, né, ele cai na internet, entra no file ou cai na nossa máquina de aplicação.  
   
 

### 00:26:43

   
**Bruna:** Quando a nossa aplicação vai consultar vocês, por exemplo, de volta, que é um driver interno, ele vai negociar com a cloud flare de vocês, tá? Mas é a instância da máquina que vai direto pr pra internet. É, aí vai, se ele vai falar com a Serasa, com a Boa Vista, COD, etc. Aí depende da da comunicação de cada PI, de cada de cada fornecedor, né, de cada fonte de informação. De novo, eu sei que a a Serasa tem um um certificado também, mas aí vai depender nenhum da dos birôs tem multis, tá? É o certificado tem que instalar na máquina, mas não é multipls.  
**Renato Zannon:** Eh, nessa nessa questão de eh acesso aos birôs, tem fontes que precisam de algum tipo de conectividade privada com vocês ou tudo passa pela  
**Bruna:** Nenhuma.  
**Renato Zannon:** internet?  
**Bruna:** Todas hoje são via internet.  
**Renato Zannon:** Ups.  
**Bruna:** Pode ter só algum lado que alguma fonte que se eu não me engano a COD tem que você tem que passar o seu range de IP para ele liberar lá para você consultar. É que pode ter a restrição de só isso. Agora eh, nada além.  
**Ana Lucia:** Meu ponto é até pegando os cases aí de clientes que vocês já fizeram esse trabalho, eh, de como é que esse trabalho pode ser feito. A gente tá falando de algo que a gente consegue fazer quebrada em algumas etapas, por exemplo, por BI e etc.  
   
 

### 00:28:13

   
**Bruna:** Eu acho que só  
**Ana Lucia:** Ou a gente tem um cenário aqui que é tudo ou nada dar um time por várias horas até a gente fazer essa migração.  
**Bruna:** para assim, nal, a gente, o talvez tenha algum histórico, porque ele já passou pela transindo aqui também há algum tempo atrás, mais alguns anos atrás, mas eh a gente não fez ainda nenhum tipo de tirar o nosso hosting daqui, né? Tirar daqui e eh migrar para outro lugar, tá? Eh aí não sei se o Tinen tem algum caso particular aqui que ele acompanhou. Tinha um, mas assim, é longe do volume de vocês, tá? na Lu, a minha sugestão seria a gente construir ah o ambiente de homologação de vocês, que é um volume muito menor, que a gente tem aqui também rosteado, tá, com vocês, é um banco de dados menor, é um ambiente que não tem balanceamento, a gente pode, poderia até colocar um balanceamento até na homologação, até pra gente experimentar o ALB funcionando, essas coisas, etc. Até o próprio a própria o outcaling, tá? Mas a sugestão seria criar um ambiente de homologação aí, tá? com com RLs, balanceamento, banco de dados, transferência dos dados do banco de dados, até pra gente ter um um uma ideia de tempo, né, de quanto acho que eu precisa ver a volumetria de do de do tamanho do banco de dados de homologação de vocês hoje, mas a gente já teria uma ideia de a grosso modo do tempo paraa transferência de dados da produção, tá?  
   
 

### 00:29:37

   
**Bruna:** E aí com o ambiente de homologação de vocês funcionando bonitinho, todo mundo acessando, eh, fazendo chamadas aí depois a gente planejar a criação desse ambiente de produção. Essa seria minha sugestão. E aí o tombamento por BU, acho que não seria muito interessante uma vez que a gente leva o banco de dados, todas as políticas vão junto, né? tudo que já tá construindo aqui, eh, já vai tá já tá no no crio de vocês, talvez, eh, o tombamento em si, mas aí também a gente tem que pensar, o único ponto nesse negócio do tombamento é que se você tiver uma parte novo ambiente de vocês, uma parte aqui com a gente, depois você não junta essa essas informações de uma base de dados só. É, é, esse é, é só o o a perda de informação que você vai ter nesse processo. Você vai ter código de operação do nosso lado e do lado de vocês depois. É, você tem problema do sequência ID, né, que é o que a gente é isso. Mas assim, não que seria um problema, é só tá mapeado esse tipo de cenário na no na migração por BU, por exemplo. É, a gente teria pensar numa estratégia de cutover. Aí o problema não é técnico, tá? Problem. Acho que é de negócio.  
   
 

### 00:30:54

   
**Ana Lucia:** Tá. É, me preocupa esse cenário porque a gente tá basicamente falando de tudo ou nada, né? com down time aqui que a gente não tem a menor ideia nesse momento ainda.  
**Bruna:** F. Precisão pensar, pensar sentar juntos e pensar o que que a gente poderia fazer ou dividir chamadas, enfim. Mas aí depois começa a transação jun é não junto o qual é a gente pode até dar um salto, né, no códig de operação lá no ambiente novo para não ficar o mesmo tipo de código, mas por exemplo, se tiver o mesmo no mesmo dia operações, depois eu não junto, não faço o merge da base. É. Esse é o é o ponto crítico aí dessa da migração.  
**Renato Zannon:** O código de operação, então, ele é sequencial,  
**Bruna:** Ele é sequencial.  
**Renato Zannon:** independente da  
**Bruna:** É, dependendo da política.  
**Renato Zannon:** política.  
**Bruna:** Ele é sequencial. Até porque até pelo código de operação também que dos códigos são gerados pelo crio, é que vocês são também cobrados, tá? por esse códigozinho ali que já era da operação que a gente faz a nossa parte de tarifação aqui também ao lado da ferramenta. Eu já  
**Ana Lucia:** É, eu acho que de tudo que a gente mais me preocupa esse ponto assim,  
**Bruna:** falei,  
   
 

### 00:32:20

   
**Ana Lucia:** qual que seria o planejamento de execução disso aqui?  
**Bruna:** a gente a gente tá à disposição para fazer assim,  
**Ana Lucia:** Parece que vai ser um movimento bem grande.  
**Bruna:** para apoiar vocês, tá, que vocês precisarem,  
**Fabricia Doria:** Eu  
**Bruna:** mas de fato a gente não tem nada eh assim já pronto, já é estruturado, tá? coisa que a gente vai ter que construir em conjunto.  
**Fabricia Doria:** acho que o fato também de não ter sido feito isso antes,  
**Bruna:** Sim,  
**Fabricia Doria:** né,  
**Bruna:** nesse volume assim,  
**Fabricia Doria:** para outros clientes,  
**Bruna:** a gente realmente  
**Fabricia Doria:** eh acho que isso é um ponto de atenção bem grande, aonde esse trabalho assistido vai ser essencial,  
**Bruna:** Sim,  
**Fabricia Doria:** né, Bruna? Então, fazer aí bem a quatro mãos ali e buscar ter o máximo de estimativa possível,  
**Bruna:** sim,  
**Fabricia Doria:** porque é um risco bem alto.  
**Bruna:** sim, com certeza. é todo o apoio de de conhecimento da ferramenta que que a gente tem, a gente vai fazer com vocês até na própria virada de madrugada a gente acompanha isso.  
**Ana Lucia:** Eu  
**Bruna:** Não tem não tem nenhuma preocupação com relação isso. A gente só precisa realmente acertar essas pontas, mas todo o acompanhamento vai ser vai ser feito pelo nosso time, tá?  
**Ana Lucia:** não apresentei que a Fá entrou depois.  
   
 

### 00:33:29

   
**Ana Lucia:** Eu lembrei agora a Fá apresentando. A Fabrícia, gente, é minha par. Ela é head de foundation infosec,  
**Bruna:** Ah,  
**Ana Lucia:** etc.  
**Bruna:** legal. Prazer,  
**Ana Lucia:** Tá.  
**Bruna:** Fabrícia.  
**Ana Lucia:** M.  
**Bruna:** Prazer,  
**Fabricia Doria:** Prazer, gente. Desculpa, eu entrei 5 minutinhos depois.  
**Bruna:** não tem  
**Fabricia Doria:** Yeah.  
**Bruna:** problema.  
**Renato Zannon:** Eh, eu ia comentar que nesse nesse planejamento seria legal a gente assim ter uma noção se uma estratégia de replicação de banco de dados é algo que faz  
**Bruna:** Tá.  
**Renato Zannon:** sentido a gente perseguir, né, explorar se, cara, tem alguma avenida possível aqui ou se a gente vai partir da premissa que realmente vai ter que ser um backup store para o mundo,  
**Bruna:** É, não, eu concordo.  
**Renato Zannon:** etc.  
**Bruna:** Não é isso muda totalmente assim, tempo de indisponibilidade. Eu vou até anotar isso aqui já para discutir internamente com esse ponto aqui eu já anotei pra gente pra gente eu vou discutir aqui com os DBAs e com o time de segurança também para ver o que que a gente que que é possível fazer, tá?  
**Ana Lucia:** Mariana, você tinha comentado de alguns pontos que para você pela perspectiva de datita seriam importantes.  
   
 

### 00:34:56

   
**Ana Lucia:** Você quer aproveitar para validar algum ponto com eles? M.  
**Mariana Marcela Mercier De Oliveira:** Eh, sim. Na verdade, eu queria só saber da possibilidades, né, se seria possível a gente ter um usuário eh de banco de dados ali que não tivesse acesso aos dados, mas que pudesse ter ali uma visão estrutural ali pra gente poder começar a entender ali algumas coisas em relação ao banco de dados em si, né, quantidade de procedos, enfim. Eh, se e se não for possível ter o usuário, se a gente poderia enviar um script para que a gente possa capturar isso eh com antecedência eh para que seja rodado aí internamente e só enviar os resultados pra gente,  
**Bruna:** Sim.  
**Mariana Marcela Mercier De Oliveira:** só pra gente começar a entender mesmo o que do que se trata esse banco de dados.  
**Bruna:** É claro.  
**Mariana Marcela Mercier De Oliveira:** Yeah.  
**Bruna:** Eh, usuário já te adianto que não, acho que não vai ser possível, tá? Isso realmente já outros clientes já pediram, mas eu posso rodar um script. Eu tenho o MER também desse banco, tá? Posso te mandar essa documentação também eh com todas as  
**Mariana Marcela Mercier De Oliveira:** Ah, eu gostaria sim,  
**Bruna:** tabelas.  
**Mariana Marcela Mercier De Oliveira:** sim. Gostaria sim, por favor.  
**Bruna:** É, pode ser o MER, mas também a gente pode mandar o script.  
   
 

### 00:35:56

   
**Bruna:** Você pode criar uma uma estrutura dessa, né, criar uma base do jeito que seria uma uma base inicial aqui, sem dado, mas você pode criar toda a estrutura aí sem problema.  
**Mariana Marcela Mercier De Oliveira:** Beleza, eu vou querer sim.  
**Bruna:** E aí só no só no paralelo,  
**Mariana Marcela Mercier De Oliveira:** Perfeito.  
**Bruna:** é a base de relatório que a gente tem aqui, a gente tá levando quase 100% dela pro ambiente de vocês  
**Mariana Marcela Mercier De Oliveira:** Então,  
**Bruna:** aí junto com a Samila. Então assim, a base de relatório que a gente tem aqui, a gente tá fazendo um exporte das tabelas ali de área, né? tá extraindo as informações diárias e jogando no FTP para vocês fazerem importação diariamente aí também. Então aí esse essa informação vocês já vão ter quase ela na íntegra,  
**Mariana Marcela Mercier De Oliveira:** na verdade,  
**Bruna:** tá?  
**Mariana Marcela Mercier De Oliveira:** a gente teria que entender eh somente ali o transacional, né?  
**Bruna:** Isso.  
**Mariana Marcela Mercier De Oliveira:** Beleza.  
**Bruna:** Mas qualquer jato a gente te manda o script dos dois, tá?  
**Mariana Marcela Mercier De Oliveira:** Tá bom.  
**Bruna:** Não tem algum.  
**Renato Zannon:** o processo de gestão do esquema do bloco de dados, criação de tabela, índice, essas coisas, isso é algo que a própria aplicação faz ou tem um processo paralelo para pra gestão do banco de dados, pensando numa atualização, enfim, coisas assim.  
   
 

### 00:37:14

   
**Bruna:** Tem pode ser das duas formas, tá? Se o usuário que a gente tá rodando o setup tiver permissão para criar a estrutura dentro da base, ele já consegue criar. Se não for algo que vocês fal assim: "Não, eu quero que o meu DBA faça a execução dos scripts e o e a e a e o setup não faça isso. Se o DBA executar os scripts manualmente, quando rodar o setup, ele vai ver que a versão já tá na versão que da estrutura que ele precisa, ele não roda nenhum script, ele já já segue adiante só a parte da aplicação. Então você tem as duas formas, tá bom? Desculpa isso, olhando para SQL, tá? Se for Oracle ou Aurora, a execução obrigatoriamente tem que ser  
**Renato Zannon:** Bom,  
**Bruna:** manual.  
**Marcelo Lucio Onofre Nogueira:** Só uma dúvida. Quanto essa a gestão do banco, eh, trazendo a infa, digamos, autonomia, né? Mas de acordo com alguns contratos, assim, quando eu trabalhei,  
**Bruna:** Isso.  
**Marcelo Lucio Onofre Nogueira:** eh, se você atualizasse o banco, o suporte não não daria mais, a empresa não daria mais suporte do que você atualizou o banco de alguma maneira, né? O banco que dá, tem isso com vocês?  
   
 

### 00:38:23

   
**Bruna:** Como assim atualizar o banco? Quando você diz atualizar a banco e atualizar a versão de do Não. Hum. Não tem problema. Não tem problema. A gente vai suportar vocês com as alterações que vocês fizerem. De novo, o banco vai ser uma responsabilidade de vocês, mas o suporte, a aplicação continua. Independente se você criou um índice ou eh mudou alguma coisa assim, óbvio, você mudar uma estrutura vai ser mais difícil da gente achar onde vai ser o problema, mas o suporte ele vai aí vai continuar, tá? Não tem, Marcelo, não tem problema nenhum com relação a isso. É o ponto só da estrutura que pode parar a aplicação, aplicação de índice, essas coisas de manutenção, esse tipo de coisa, é zero problema. Normalmente os clientes quando vê algo nesse sentido manda pra gente: "Ó, a gente tá vendo que a quer tá tem um tem uma sugestão de criação de índice". Eh, a gente avalia e fala, não tem problema ou se vai ter algum impacto ou alguma coisa, mas vocês podem também no momento que tiver, ah, tá dando uma lentidão, viu que é necessário criar o índice, sem problema, pode já criar e mesmo não avisando a gente, não tem problema algum, a o suporte continua.  
**Mariana Marcela Mercier De Oliveira:** Pessoal, vocês comentaram aí no início da reunião que havia um cliente que migrou, né, resolveu seguir pelo caminho de um novo banco de dados Aurora.  
   
 

### 00:39:51

   
**Mariana Marcela Mercier De Oliveira:** Seria um Aurora Post, Gris.  
**Bruna:** Sim, posters.  
**Mariana Marcela Mercier De Oliveira:** Eh, e vocês sabem dizer o que que foi que motivou essa mudança pelo pro lado totalmente redução de custo?  
**Bruna:** Redução de custo,  
**Mariana Marcela Mercier De Oliveira:** Beleza.  
**Bruna:** somente redução de custo. bem representativa por  
**Mariana Marcela Mercier De Oliveira:** E aí em termos de performance e a mesma coisa,  
**Bruna:** não.  
**Mariana Marcela Mercier De Oliveira:** né? Tanto para o quando estava funcionando no SQL Server e pro Aurora.  
**Bruna:** Mesma coisa. Mesma coisa tanto pro pra cliente que a gente também tem o alto volume que tem Orac também não tem um problema de performance.  
**Mariana Marcela Mercier De Oliveira:** Perfeito.  
**Bruna:** Que motivou mesmo foi a questão da redução de custo mesmo.  
**Mariana Marcela Mercier De Oliveira:** Tá bom.  
**Bruna:** Mariana.  
**Renato Zannon:** Esse processo de migração para para Aurora Coches, isso é algo que é, digamos, bem suportado? É algo que que é bem entendido ou tem vocês fizeram o caso a caso  
**Bruna:** Na verdade é caso a caso.  
**Renato Zannon:** ali?  
**Bruna:** E é como se fosse criar, a gente fez uma instalação de um cri apontando pro post, pro Aurora, né, zerado. E aí que a gente faz? Exporta os usuários de uma da máquina da via crio, né?  
   
 

### 00:40:59

   
**Bruna:** exporta os a estrutura dos usuários, enfim, importa do outro lado, exporta as políticas, importa do outro lado. Então, tem que fazer esse trabalho manual, vamos dizer assim, porque a gente não faz a a migração dos dados do SQL pro Aurora, da da complexidade, né? Isso formar diret que muda tipo de de a forma de o tipo do SQL muda pro pro Aurora e aí tem que fazer transformação. Enfim, a a complexidade ali foi foi enorme e aí a a gente viu que não é viável fazer esse tipo de de situação. E aí eu acho que tem até também a questão do cash, né, que eu acho que talvez faça, é bom a gente pontuar aqui porque per zera também. Então é como não leva os dados,  
**Renato Zannon:** Ah.  
**Bruna:** você não tem o histórico da das fontes, né? Então, se você tem um cash de 30 dias, você vai ter que começar a fazer esse cash novamente, né? Então, você tem um custo adicional no começo ali de fonte, mas o cliente, no caso, como tinha uma redução enorme de custo de infra, ele optou de ir zerado, mesmo que tivesse o custo da fonte para poder ter eh a economia total aí depois.  
**Marcelo Lucio Onofre Nogueira:** Vocês vocês encontraram impactos nessa nessa migração pro para pro FDS assim pro procedure e funções que vocês  
   
 

### 00:42:19

   
**Bruna:** A gente não tem store processo,  
**Marcelo Lucio Onofre Nogueira:** usam?  
**Bruna:** né? É, é, é, é bem mais é view e tabelas mesmo.  
**Ana Lucia:** Mais algum ponto, gente, aqui acredito.  
**Bruna:** É, e qualquer informação que vocês quiserem, tá, vocês têm o contato, contato da Bruna, eh, algum detalhe que faltou aqui a gente mostrar, eh, vocês podamos de mandar, né, também aqui o documentação, as informações do banco, a gente manda para vocês. Eh, e se vocês quiserem também eh marcar alguma outra rodada, enfim, a gente tá à disposição, tá?  
**Ana Lucia:** Bom, vocês conseguirem passar pra gente ainda hoje as documentações e tudo,  
**Bruna:** Aham.  
**Ana Lucia:** acho que tem os pontos da da Mariana também pra gente conseguir trabalhar aqui.  
**Bruna:** Instalador.  
**Ana Lucia:** E aí eu acho que pode ser uma trade de e-mail com esse grupo e a gente vai trocando ali. Se precisar de mais uma agenda, a gente puxa.  
**Bruna:** É, vou os inscritos, combinado no a gente manda assim, tá? e confção do  
**Rafael Leonardo:** Bom, eh, pô, uma última dúvida,  
**Bruna:** B.  
**Rafael Leonardo:** eh, esses minutinhos sinais aqui, talvez mais de curiosidade do que algo que eventualmente vai impactar a migração em si. Eh, mas, eh, vocês comentaram, vocês reforçaram bastante o ponto de que na migração de SKL Server para Aurora não tem migração.  
   
 

### 00:43:43

   
**Rafael Leonardo:** Imagino que isso seja verdade tanto paraa base transacional quanto paraa base de relatórios. Eh, acho que independente de quando a gente decida, caso a gente decida fazer essa migração, eh, a gente tá falando por começar tanto a base transacional quanto uma base de relatórios do zero e eventualmente ter que manter uma base diferente de relatórios ainda SKL server para fins de consulta, né?  
**Bruna:** Perfeito. É isso mesmo. E aí,  
**Rafael Leonardo:** Tá?  
**Bruna:** nesse cenário você tem que manter uma um servidor de aplicação apontando para aquela base de SQL para poder ter o histórico, vamos dizer assim, e depois a a a online ali. É, se essa fosse a decisão, a gente poderia pensar e manter o histórico aqui com a gente, né, que já estaria aqui e aí começar do zero com vocês. Mas ah, se a se precis alinhar, né? Eh, precisamos alinhar, se a decisão for essa, existe essa possibilidade técnica, porque aí também vai enviver de ter custos dos dois lados, né? Então, eh, tecnicamente a gente conseguiria fazer essa questão de dividir o histórico do do novo, eh, com menos trabalho, vamos dizer assim, mas a a gente precisa alinhar tudo isso aí.  
**Rafael Leonardo:** Legal. É, pô, eu juro que eu não queria olhar para mais uma possibilidade, tá?  
   
 

### 00:45:00

   
**Rafael Leonardo:** Mas mais  
**Renato Zannon:** Mas, mas eu acho que faz sentido,  
**Rafael Leonardo:** interessante.  
**Renato Zannon:** porque até a transição em si, ela fica mais fácil se você não precisa pensar em levar todo histórico de uma  
**Rafael Leonardo:** Exatamente.  
**Renato Zannon:** vez.  
**Rafael Leonardo:** Exatamente.  
**Bruna:** Justament Sì.  
**Rafael Leonardo:** Legal. Boa. Acho que d parte.  
**Jefferson Schwantes:** Só, só uma, uma última dúvida aqui, é do do ponto de vista eh nosso aqui,  
**Bruna:** M.  
**Jefferson Schwantes:** Creditas, o único impacto, digamos assim, que a gente teria seria a questão de a gente não ter o cash numa nova estrutura e ter que pagar esse custo aí nos 30 dias,  
**Bruna:** As fortes,  
**Jefferson Schwantes:** mas para para as fontes,  
**Bruna:** né? É só lembran que assim, ó,  
**Jefferson Schwantes:** tá?  
**Bruna:** é lembranha que o cash é de 30 dias,  
**Jefferson Schwantes:** Mas Uhum.  
**Bruna:** mas só você faz a operação no primeiro dia, aí você já tá montando cash, pro segundo é menor, pro terceiro,  
**Jefferson Schwantes:** Uhum.  
**Bruna:** então,  
**Jefferson Schwantes:** Uhum.  
**Bruna:** eh, tende a diminuir, né, o o custo ali ao longo dos, conforme os dias vão passando. M.  
**Jefferson Schwantes:** Mas mas do ponto de vista de eh funcionamento, digamos assim, da aplicação e do do consumo do crio para os nossos clientes, eu não teria nenhum prejuízo, digamos assim, nessa estratégia.  
   
 

### 00:46:07

   
**Bruna:** Nenhum prejuízo.  
**Jefferson Schwantes:** Entendi.  
**Rafael Leonardo:** Eh, pô, eu tinha falado que era a última.  
**Bruna:** Cara, manda bala. A gente não tem nenhuma depois aqui, tá? Não sei vocês como estão de horário aí,  
**Rafael Leonardo:** Boa. Eh, aproveitando esse gancho do Jeff, ah, a gente a gente tá falando bastante do impacto do custo das consultas. Isso é algo que a gente acredita, consegue avaliar de forma autônoma? Eh, ou que a gente precisaria de algum apoio da Transunion para entender o quanto começar a construir um cash do usário custaria? Acho que mais tentando, mais pensando em avaliar cenário em uma janela de tempo maior, é porque a gente tá falando de uma redução de custo significativa de infraestrutura aqui migrando para Aurora, que talvez justifique um custo maior fronte de eh reconstrução de cash, né, em uma eventual migração.  
**Bruna:** É, teoricamente você não precisa da gente fazer ciclo.  
**Jefferson Schwantes:** Não. E e e eu acho que não só isso também, né, até levando em constração um risco de uma estratégia de migração que considere, né, fazer um backup restore, levar todos os dados. Acho que tem que levar isso em consideração também, né?  
**Rafael Leonardo:** Total  
**Jefferson Schwantes:** Yeah.  
**Bruna:** Eh, teoricamente vocês não precisam da gente para fazer esse custo, porque você já tem uma fatura, por exemplo, de algum birô e aí lá ele te fala qual eh ah, não tem não. nos relatórios do próprio CRI, ele te mostra quantas informações você tem que for online e quantas você tem que for em cash. E aí você o custo que você transação,  
**Rafael Leonardo:** Legal.  
**Bruna:** você tem ali mais ou menos o custo que você teria de adicional no primeiro mês,  
**Rafael Leonardo:** Legal.  
**Bruna:** mas a gente consegue ajudar também se precisar.  
**Rafael Leonardo:** Eh, agora sim, da minha parte era bastante material.  
   
 

### A transcrição foi encerrada após 00:48:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
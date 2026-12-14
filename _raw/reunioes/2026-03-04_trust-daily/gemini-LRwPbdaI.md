# ð Observações  

 4 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMDVUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.sz8kkebcy7hj) 

  

### Resumo

Luiz Morais e Rudolfo Borges Oliveira, juntamente com Gustavo Akira Uekita e Thiago Lobo Da Silva, refinaram a documentação arquitetural de um novo sistema, simplificando o fluxo de eventos, confirmando a distribuição de tráfego pelo Flagsmith e decidindo basear o controle de *error rate* em um *rate default* e um específico por provedor. Eles debateram a persistência no MongoDB versus Postgres, concordando em levantar a questão da migração do banco de dados com Henrique, e simplificaram a lógica do *Event Publisher* e a gestão de *threshold* e *error rate*, introduzindo um novo *Mapper* para consolidar fornecedores de baixo nível. A equipe pontuou dez tarefas principais e uma nova *task* de mapeamento, totalizando 26 pontos de história (cerca de duas semanas e meia de trabalho), abordando a criação de coleções, *endpoints* de persistência, implementação do *snapshot computer* e do *worker* de eventos, e a lógica de *fallback* e roteamento.

### Detalhes

  - **Discussão Preliminar e Agenda**: A reunião começou com Luiz Morais e Rudolfo Borges Oliveira entrando no assunto da agenda, que era refinar e pontuar as \*tasks\* (tarefas), com a presença posterior de Gustavo Akira Uekita e Thiago Lobo Da Silva. Luiz Morais mencionou a necessidade de ser rápido para evitar que pareça que estão fazendo quatro reuniões de refinamento ([00:00:00](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.bjtuyq6xytx0)). Rudolfo Borges Oliveira sugeriu que a pontuação das \*tasks\* fosse feita imediatamente para que Henrique pudesse começar a trabalhar com elas, garantindo que o \*board\* tivesse tarefas prontas ([00:04:54](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.obnzac5uapfr)).
  - **Revisão da Documentação Arquitetural**: Luiz Morais compartilhou a tela para revisar o documento, que teve uma "boa enxugada" e agora continha seis tópicos mais concisos ([00:04:54](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.obnzac5uapfr)). Ele destacou que o objetivo e a visão arquitetural permaneciam os mesmos, buscando a distribuição principal via Flagsmith e baseando-se no \*snapshot\* do Redis ([00:06:12](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.8mbsudfysvyq)).
  - **Detalhes da Visão Arquitetural**: O fluxo de baixo nível foi simplificado, com o sistema ouvindo e enviando eventos se o processamento foi concluído ou se houve um erro, seguindo o fluxo de \*pub-sub\* já conversado. Foi confirmado que, caso o \*snapshot\* indique não estar saudável, a troca será feita por outro \*Fallback Provider Controller\* (FBC) com base nas configurações ([00:06:12](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.8mbsudfysvyq)).
  - **\*\*Distribuição de Tráfego e \*Fallback\*\*\***: A distribuição de tráfego principal permanece sendo realizada pelo Flagsmith. O \*fallback\* continua com a lógica de trocar pelo provedor substituto se o provedor principal não estiver aceitando tráfego ([00:07:41](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.b5p2ga2mbsqj)).
  - **Discussão sobre Persistência (MongoDB vs. Postgres)**: Rudolfo Borges Oliveira levantou uma preocupação sobre a persistência no MongoDB, visto que a empresa está em um processo de migração do Mongo para o Postgres para remover a dependência do Mongo ([00:07:41](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.b5p2ga2mbsqj)). Luiz Morais observou que, arquitetonicamente, a escolha do banco de dados não faz grande diferença para essa necessidade, pois não há requisitos de relacionamentos complexos ou consistência eventual estrita que justificariam a migração, sendo a motivação para a mudança mais relacionada à governança e manutenção ([00:08:57](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.x86m1sueqdzy)).
  - **Recomendação de Consulta sobre o Banco de Dados**: Rudolfo Borges Oliveira e Luiz Morais concordaram que é crucial levantar o ponto da migração com Henrique, dado que esta é uma determinação da empresa para migrar do Atlas/Mongo para o Postgres. Sugeriu-se que, como estão começando, eles deveriam confirmar se devem iniciar imediatamente com o Postgres ou seguir com o Mongo e migrar depois, para que Henrique possa tomar essa decisão, o que não impediria o desenvolvimento ([00:10:13](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.l2qysw4cdgok)) ([00:13:23](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.v7emviqevxxk)).
  - **\*\*Mudanças na Gestão de \*Threshold\*\*\***: Luiz Morais detalhou as mudanças no controle de \*threshold\* e de \*error rate\*, que agora será baseado em \*rate\* em vez de tipos de erro diferentes. Ele explicou que o novo sistema usará um \*rate default\* geral e um \*rate\* específico por provedor/tipo de provedor (captura e análise), e que a publicação de eventos agora alimentará o cálculo do \*error rate\* no \*snapshot\* ([00:14:20](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.83yaafotx99w)).
  - **Simplificação do Evento Publisher**: A lógica de publicação de eventos foi simplificada, com a sugestão de nomes de eventos mais claros para facilitar o rastreamento, e o evento será publicado no SQS com processamento simples. Os participantes decidiram usar apenas dois tipos de evento (\*process capture\* e \*error capture\*, e o mesmo para análise) para calcular o \*error rate\*, e será utilizado o \`Time\` do Micrometer para métricas automáticas ([00:15:49](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.7n0p18eb0ez6)).
  - **Persistência e Indexação de Eventos**: Foi decidido que a persistência dos eventos consumidos pelo \*worker\* será simples, usando o \*Repository\* do \*Redis Snapshot\* com \*TTL\* e indexação por \*timestamp\* para consultas de janela deslizante ([00:17:20](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ai6ag5bq2pt5)). Houve uma discussão sobre como as chaves de indexação deveriam lidar com a separação entre captura e análise, mas foi decidido simplificar, focando apenas no fornecedor ([00:18:52](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.cz8m0bt6ub09)).
  - **Responsabilidade do Orquestrador e Coleta de Métricas**: Rudolfo Borges Oliveira e Gustavo Akira Uekita argumentaram que o Orquestrador não deve ser um coletor de métricas de sucesso ou falha, e sim apenas entregar um provedor, delegando o domínio do erro ao serviço de \*Trust\*. O Orquestrador só precisa consultar o Redis para saber a saúde do fornecedor, enquanto a regra para decidir o \*fallback\* fica no próprio Orquestrador ([00:24:11](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.j03c8pl0wwg0)) ([00:26:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.s3aionx6m2lp)).
  - **Consolidação de Provedores e o Mapper**: Para atender à necessidade do Orquestrador de saber apenas se o fornecedor está saudável, a equipe concordou em simplificar o controle do \*rate\* para um fornecedor geral (Serasa, Único), em vez de separar por captura e análise. Isso exigirá a criação de um \*Mapper\* (ou ACL) para converter os provedores de baixo nível (como Serasa ID, Serasa Transacional) para o fornecedor de alto nível (Serasa, Único), o que será uma nova \*task\* ([00:27:51](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.v2y0swv2dnoa)) ([00:32:23](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.9gpoq6uwnzfo)).
  - **\*\*Fluxo de Atualização do Snapshot e \*Error Rate\*\*\***: O fluxo de atualização do \*snapshot\* foi simplificado, realizando uma busca pelas chaves do Redis para somar a quantidade de processamentos e erros ([00:36:21](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.m4lz8c9187rb)). O cálculo do \*error rate\* irá confrontar a taxa de erros com o \*threshold\* lido do Mongo, determinando se o provedor está aceitando tráfego ([00:38:11](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.5ool1i5cg1af)).
  - **Roteamento e Fallback com o Novo Mapper**: O roteamento e \*fallback\* precisarão de um tratamento mais elaborado: ao receber um pedido de resolução de provedor, o Orquestrador converterá o provedor para o fornecedor (via \*Mapper\*), verificará a saúde no \*snapshot\* e, se houver \*fallback\*, chamará o \*Mapper\* para converter o fornecedor substituto de volta para o provedor de captura ou análise correto ([00:41:31](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.i59iavyy3vc1)). Ficou decidido que o \*Mapper\* será um domínio de \*Trust\* e o Orquestrador não precisará lidar com essa lógica interna ([00:42:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.oo2k91lpzivs)).
  - **Resolução do Provedor de Análise e Simplificação de Tasks**: Gustavo Akira Uekita apontou que o provedor de análise sempre deve seguir o provedor de captura devido à incompatibilidade entre fornecedores para análise ([00:52:40](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ptjjj3q5o628)). Luiz Morais notou que isso simplifica a necessidade de ter uma lógica separada de \*fallback\* para análise, e a regra para garantir que o fornecedor de análise seja o mesmo da captura já existe ([00:54:20](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ai598vpqb6u3)). Consequentemente, foi sugerida a simplificação e redução das \*tasks\*, mas mantendo as que envolvem a criação do \*Mapper\* ([00:55:34](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.q8bce6kzqmgp)).
  - **Pontuação das Tarefas e Decisão de Serviço**: Luiz Morais apresentou as primeiras \*tasks\* para pontuação, começando pela implementação da modelagem e persistência no Mongo para o \*Provide Fallback Rules\* ([00:55:34](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.q8bce6kzqmgp)) ([00:58:11](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.nmxe1zogb66h)). Rudolfo Borges Oliveira questionou se seria um novo serviço ou se seria implementado dentro do \*Trust\*. Luiz Morais confirmou que será implementado dentro do \*Trust\*, pois a criação de um novo serviço adicionaria complexidade arquitetural e muitas \*tasks\* ([00:57:10](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.xj9jxy8kpw3u)).
  - **Próximas Tasks e Ferramentas de Apoio**: As próximas \*tasks\* incluem criar \*endpoints\* de escrita e consulta (POST, PUT, DELETE, GET), garantindo consistência, validação e aplicação de métricas automáticas com \*timing\* ([00:58:11](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.nmxe1zogb66h)). Para melhorar a performance, a leitura do \*snapshot\* priorizará o Redis, com \*fallback\* para o Mongo em caso de ausência ([00:59:29](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.s0w8l9yvwb7b)). A equipe decidiu começar a pontuar as tarefas imediatamente, apesar da menção sobre o uso de ferramentas de IA para agilizar o desenvolvimento, o que poderia impactar a estimativa de pontuação ([01:00:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pvkegj1hq2o)).
  - **Discussão da Pontuação de Histórias de Usuário**: Rudolfo Borges Oliveira inicialmente expressou preocupação sobre a pontuação das histórias de usuário (story points), sugerindo que o código em si não deveria ser o foco da pontuação ([01:03:18](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.hwn5tqv2dk9x)). Luiz Morais esclareceu que eles fazem a pontuação, e Rudolfo Borges Oliveira estava se referindo a uma ferramenta para pontuar \*story points\* das tarefas (tasks). A equipe concordou em usar a ferramenta de pontuação de Luiz Morais, pois eles consideravam que ela era muito simples ([01:04:13](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.yy2qkm1lps1h)).
  - **Busca e Uso de Ferramenta de Poker de Planejamento**: Os participantes buscaram a ferramenta de "poker" de planejamento que usavam anteriormente, com Thiago Lobo Da Silva sugerindo que buscassem por "poker" no histórico. Gustavo Akira Uekita mencionou que eles não faziam \*spikes\* pontuados há algum tempo, talvez mais de dois meses ([01:04:51](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.duewmlf8b7g4)). Luiz Morais solicitou que Rudolfo Borges Oliveira enviasse o link da ferramenta de pontuação no chat ([01:05:52](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.wud1ob8neax7)).
  - **Definição dos Limites de Pontuação e Correspondência com o Tempo**: A equipe discutiu os limites de pontuação, com Thiago Lobo Da Silva mencionando que o limite era cinco ou oito pontos, caso em que a tarefa teria que ser quebrada. Gustavo Akira Uekita confirmou que o limite deles também era cinco, pois oito pontos representavam duas semanas de trabalho, e cinco pontos representavam uma semana de trabalho útil. Foi estabelecido que dois pontos correspondiam a um dia de trabalho e 0,5 pontos a meio dia ([01:05:52](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.wud1ob8neax7)) ([01:09:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.g8mk13epmiht)).
  - **Pontuação da Primeira Tarefa (Criação da Collection)**: Luiz Morais solicitou que a primeira tarefa fosse relida, que era sobre a criação da \*collection\* com validações e a classe de dados (\*data class\*) ([01:07:34](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.gy7237rkwry1)). A maioria dos votos para a Tarefa 1 foi um ponto, mas Luiz Morais decidiu arredondar para dois ([01:08:28](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pm3pcqzbkzta)).
  - **Pontuação da Segunda Tarefa (End points Post/Delete e Micrometer)**: A Tarefa 2 envolvia a criação dos \*end points\* de \*post\* e \*delete\*, invalidação de \*cache\* e \*micrometer\*, o que indicava mais trabalho. Gustavo Akira Uekita observou que isso envolvia a criação do \*repository\*, da parte de \*service\* e do próprio \*controller\* ([01:08:28](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pm3pcqzbkzta)). A maioria dos votos para a Tarefa 2 foi três pontos, representando dois dias de trabalho ([01:09:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.g8mk13epmiht)).
  - **Pontuação da Terceira Tarefa (Get com Priorização)**: A Tarefa 3 envolvia a implementação do \*get\* com priorização, e Luiz Morais mencionou que já existia uma classe de \*hash set\* que simplificava o processo. A maioria da equipe votou dois pontos para a Tarefa 3, e concordaram em seguir o voto da maioria ([01:10:48](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ibt43z8xsb9c)).
  - **Pontuação da Quarta Tarefa (Snapshot Computer)**: A Tarefa 4 era sobre a implementação do \*snapshot computer\*, uma classe que recebe dados processados, erros e um limite (\*threshold\*) para calcular o \*status\*, e não é responsável pela persistência ([01:12:23](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.n7mfonkhihxp)). Houve uma breve interrupção, pois Gustavo Akira Uekita estava com um problema técnico e não conseguia ver os resultados da votação ([01:13:44](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.5ixoej15orzy)).
  - **Pontuação da Quinta Tarefa (Implementação do Processamento de Atualização)**: A Tarefa 5 tratava da implementação do processamento de atualização, um dos mais complexos, que envolvia leitura no Mongo, cálculo usando a classe da tarefa anterior e persistência ([01:14:19](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.7fy8e226dop0)). A maioria dos votos para a Tarefa 5 foi três pontos ([01:15:38](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.mobq27pvquy8)).
  - **Pontuação da Sexta Tarefa (Evento Publisher e Filas)**: A Tarefa 6 focava na implementação do \*event publisher\* e suas chamadas em pontos de falha de captura e análise, com a necessidade de criar a parte da fila \*stage prop\* e o uso do SQS ([01:15:38](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.mobq27pvquy8)). Rudolfo Borges Oliveira sugeriu refinar o planejamento por fluxo, não por código, para dar mais liberdade a quem fosse implementar, e propôs que a criação do SQS fosse uma tarefa separada ([01:17:12](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.8ak4m6gs25vi)).
  - **Criação de Tarefa para a Fila SQS e Pontuação de Publisher**: A equipe concordou com a sugestão de Rudolfo Borges Oliveira de criar uma nova tarefa separada para a criação da fila SQS, pois isso permitiria entregas menores e poderia ser feito em paralelo com outras tarefas ([01:19:02](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ud1fq687i015)). A implementação do \*publisher\* (Tarefa 6), que usaria essa fila, recebeu dois pontos ([01:20:55](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.hciqkwdkcd84)).
  - **Pontuação da Sétima Tarefa (Implementação do Repository)**: A Tarefa 7 era sobre a implementação do \*repository\* para leitura e persistência, o que envolvia trabalhar com índices e janelas deslizantes ([01:22:45](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pllid1gshxpn)). Luiz Morais notou que a complexidade aumentaria se fosse necessário modificar o \*facade\* existente para lidar com esses índices. A equipe votou três pontos para a Tarefa 7 ([01:24:01](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.r8t9gohrljxm)).
  - **Pontuação da Oitava Tarefa (Worker de Eventos)**: A Tarefa 8 era a implementação do \*worker\* que escuta a fila, delega a persistência ao \*repository\* e aciona a atualização do \*snapshot\* ([01:24:01](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.r8t9gohrljxm)). Embora Rudolfo Borges Oliveira não tenha votado, concordaram em dois pontos para a Tarefa 8, considerando o esforço de teste ([01:25:55](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.u3sjyz1h4k6)).
  - **Pontuação da Nona Tarefa (Mapeamento de Fallback)**: A Tarefa 9, que era sobre aplicar o mapeamento de \*fallback\* e a lógica de conversão de provedores, como Serasa para Serasa-Operador, recebeu três pontos. Foi notado que a complexidade do teste era maior ([01:28:03](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pmd1e1ctw42h)).
  - **Pontuação da Décima Tarefa (Resolução de Providers)**: A Tarefa 10 envolvia a implementação do método de resolução de \*providers\*, que não teria mais análise, apenas captura, seguindo o mesmo fluxo do \*fallback\* ([01:28:03](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.pmd1e1ctw42h)). A equipe votou dois pontos para a Tarefa 10 ([01:29:42](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.p4l1jfy63p7b)).
  - **Pontuação da Nova Tarefa de Mapper de Fornecedores**: A nova tarefa para incluir o \*mapper\* (mapeador) de fornecedores, que definiria o conceito de fornecedor (Serasa) e provedor (Serasa Operado, etc.), recebeu dois pontos ([01:31:18](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.4esdwy38x2sl)).
  - **Total de Pontos e Revisão das Estimativas**: A equipe revisou as pontuações, chegando a um total de 26 pontos para as tarefas ([01:33:15](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.4dhdsgk5d4l)). Baseado na estimativa de dois pontos por dia, o total representava 13 dias úteis de trabalho para uma pessoa, o equivalente a duas semanas e meia. Eles concordaram que era uma estimativa ajustada, considerando a necessidade de tempo para imprevistos e \*spikes\* ([01:36:35](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.wp6aa73igxep)).
  - **Discussão sobre Experiência com o Fornecedor Único**: A equipe discutiu as complicações com a Único, em que eles direcionaram a equipe a fazer a migração para \*custom tabs\* para vender um produto, apesar de não haver limitação técnica na \*web view\* ([01:40:50](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.p2qdq2pngdt1)). Foi mencionado que a única dependência real era para usar o produto de autenticação da Único ([01:39:37](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.gdwh9y8rk0mt)). Rudolfo Borges Oliveira comentou que o Henrique ficou chateado por ter sido direcionado a focar em um estudo que se mostrou desnecessário ([01:41:47](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.busjuhjpyevx)).
  - **Disponibilidade e Acordos de Nível de Serviço (SLA)**: A discussão se estendeu para a diferença entre os fornecedores, com Gustavo Akira Uekita comentando que o Serasa, apesar dos problemas, nunca foi desonesto como a Único ([01:42:43](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.uny8sxq46boj)). Foi comparado o \*up time\* oferecido pela Único (98%) com o padrão da indústria (99,99%) ([01:43:36](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.yk148bpmbc77)). Eles notaram que um \*up time\* de 98% significava que a Único poderia ficar indisponível por até 14 horas, o que era inaceitável em horários de pico ([01:45:17](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.ipwj2tup0nl3)).
  - **Finalização da Reunião de Pontuação**: Luiz Morais mencionou que a documentação da pontuação seria atualizada e sugeriu marcar a próxima reunião com Henrique ([01:45:59](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?ouid=108913238464406425154#heading=h.2d2na6mdldwp)). A equipe decidiu que a pontuação da documentação seria feita em outro momento, talvez na próxima \*call\* com Henrique .

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira tentará obter e compartilhar com o grupo a thread do Edu sobre a arquitetura de trust.
  - Luiz Morais e Rudolfo Borges Oliveira irão conversar com Henrique para decidir se o projeto deve seguir com MongoDB ou migrar para PostgreSQL para persistência.
  - Luiz Morais irá criar uma nova task para a criação da fila SQS, permitindo que a publicação e o 'worker' sejam feitos em paralelo.
  - Luiz Morais irá anotar os pontos de cada 'task' no Jira e deixará as 'tasks' prontas, marcando a última revisão (local) com a equipe.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lYke0u-OK42G2Ab0-OJ2DxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Fala, Rodolfo.  
**Rudolfo Borges Oliveira:** Tudo bom,  
**Luiz Morais:** Ei,  
**Rudolfo Borges Oliveira:** cara?  
**Luiz Morais:** mano. Eh, por aí, Diagão entrou. Se eu aqui, né, ó. Eh, o Henrique tinha pedido pra gente fazer uma a, né? Mas lá na B começou de entrar e dar uma olhada rápido, aí a gente precisa ser bem rápido mesmo, porque senão vai parecer que a gente tá fazendo quatro reuniões daqui da de refinamento,  
**Rudolfo Borges Oliveira:** Tá  
**Luiz Morais:** né? Deixa eu ver se aqui vai  
**Rudolfo Borges Oliveira:** beleza.  
**Luiz Morais:** entrar.  
**Rudolfo Borges Oliveira:** Você tá pensando em fazer a pontuação assim, não? Você vocês pontuam, na verdade, a as tesques.  
**Luiz Morais:** Não, a pontuação a gente pontua no na calda.  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Luiz Morais:** Pode ser uma boa ideia. Eu não lembro tinha falado na dele de fazer a pontuação já. Pronto. Aqui, ó.  
**Gustavo Akira Uekita:** Boa tarde, pessoal.  
**Luiz Morais:** Boa tarde,  
**Rudolfo Borges Oliveira:** Kira  
**Luiz Morais:** pessoal. Na não tinha agenda,  
**Rudolfo Borges Oliveira:** Да.  
**Luiz Morais:** né? Tá achando estranho.  
   
 

### 00:04:54

   
**Luiz Morais:** A gente tinha conversado lá na dele sobre entrar às 4 horas para dar uma olhada no spike, né? Vocês vão poder, é que vocês vai pra gente fazer logo a pontuação, já deixar no jeito de para quando o Henrique entrar,  
**Rudolfo Borges Oliveira:** Eu  
**Luiz Morais:** a gente vai fazer a última já. Tá bom tempo. Beleza. Compartilhar aqui.  
**Rudolfo Borges Oliveira:** acho que vale,  
**Luiz Morais:** Compartilhar aqui  
**Rudolfo Borges Oliveira:** cara.  
**Gustavo Akira Uekita:** Beleza.  
**Rudolfo Borges Oliveira:** Eu acho que a preocupação do Henrique de já ter tesques no board,  
**Luiz Morais:** rapidinho.  
**Gustavo Akira Uekita:** Угу.  
**Rudolfo Borges Oliveira:** né, para começar a puxar já, né? Nós estamos sem nada no né, então acho que vale a gente tentar chegar nesse nesse ponto aí, pelo menos parte das tesques, né?  
**Luiz Morais:** Hum. Hum. Deixar eu compartilhar a janela aqui. Compartilhar a janela inteira também não ficar muito ó. Se eu fechar aqui a versão um tá aqui, tá? Quem quiser fazer comparação, ver o que, eh, a gente deu uma boa enxugada naquela conversa daquele dia. Pelo que eu coloquei, são seis tópicos ainda, para seis tópicos, mas os tópicos estão bem mais enxutos, né?  
   
 

### 00:06:12

   
**Luiz Morais:** Vou tentar passar rápido por alguns pontos que a gente já discutiu da outra vez, mas se alguém quiser discutir mais, aí vocês falam, tá? que a gente já tinha falado o objetivo, a visão arquitetural continua a mesma coisa,  
**Rudolfo Borges Oliveira:** Ja.  
**Luiz Morais:** né, buscando o distribuição principal no flexmith, se baseando no snapshot do RS, que é que teve uma mudança mais em baixo nível. Eh, e caso esse snapshot acusa que não está saudável, faz a troca por outro FBC com base nas configes do M. Ah, uma passada bem rápida aqui, só para mostrar a parte que mudou. Vamos ver se tô mostrando. Tá, a gente deu uma enxugada e observa a semelhança aqui, tá vendo, ó? Faz a mesma coisa aqui no durante capturas e análises, ó. Observa que é o mesmo padrão. Ele escuta aqui e vai batendo aqui, mandando o evento se foi processado ou se deu erro para que o  
**Thiago Lobo Da Silva:** Ah.  
**Luiz Morais:** carinha lá o evento publ vaiá lá e publique e siga aquela mesma aquele mesmo fluxo que conversamos eh anteriormente. Tanto captura ao ser finalizado quanto geometria, corre o mesmo e o consumer vai escutar, vai fazer esse processamento aqui mais embaixo.  
   
 

### 00:07:41

   
**Luiz Morais:** A gente vai entrar em detalhes eh sobre como isso acontece naqueles tópicos em futuras capturas, biometrias. Aqui não mudou nada. Ah, continua aquela coisa, se não tiver aceitando o tráfego, ele troca pelo fall.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** Vou passando aqui. Se alguém quiser discutir algum ponto, vocês falam que eu vou pausando, tá? A distribuição de tráfego continua principal pelo flagsmith, como passou. Esse aqui só descreve o que eu já falei aqui em cima. Então, como eu já li outra vez, já falei aqui, agora vou pular isso, tá? Não tive alteração nenhuma nesse top. Aqui rodofão,  
**Rudolfo Borges Oliveira:** sobre esse ponto aí que eu tava vendo mais cedo. Ah, é o ponto dois.  
**Luiz Morais:** ó.  
**Rudolfo Borges Oliveira:** Você entra agora falando sobre a persistência no mongo. Eu acho que você tinha comentado alguns momentos ali que seria mongolo. Eu que não não me muito OK, mas a gente tá no processo de remover a o mongol, né? Eh, migrar de mongo para pôgles em e tentar acabar ali com a dependência com com  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** mongo.  
   
 

### 00:08:57

   
**Rudolfo Borges Oliveira:** Algumas apps estão sendo migradas e tal. Eu não sei se já foi uma discussão antiga, se é um padrão aqui de trust, não impede. Acho que agora já tá com um negócio meio que andado. Aí a gente vai seguir provavelmente com mongo,  
**Luiz Morais:** Eh,  
**Rudolfo Borges Oliveira:** mas só para para entender se já tem uma coisa no radar, se a gente tá pensando em migrar no futuro para post, se esse modelo encaixaria no post e como ficaria, sabe? Porque esse é um ponto que certamente vai chegar paraa gente aqui.  
**Luiz Morais:** arquiteturicamente, arquitetonicamente, não sei se eu usei, ó, conjuguei, certo? eh não faz muita diferença, eh, porque a necessidade não, a necessidade, por exemplo, de ter relacionamento de consultas complexas, nada que justificaria a necessidade da gente migrar para um banco específico ou pro outro ou impedir-se também de usar o mongo. Eh, não tem necessidade específica pro m também, tipo processamento, consistência eventual, essas coisas que faz sentido a gente escolher entre um banco e outro. Então, tanto faz, né, a visão que tiverem aí conforme seja melhor, mais para manutenção mesmo de dados. Eh, aí só faz sentido a gente fazer esse tradeof se a gente continua com mongo, se não me engano, você já falou pra gente a gente continuar com mongo e só verificar se tem uma visão futura, né?  
   
 

### 00:10:13

   
**Luiz Morais:** Então é isso.  
**Rudolfo Borges Oliveira:** Isso.  
**Luiz Morais:** A motivação pra gente mudar seria mais de manutenção eh a nível de gestão mesmo, de de governança, do que necessidade arquitetural, porque ele não faz muita diferença, vai ser uma coisa bem crude e muito simples, né? E aí a gente pode de repente juntar com outro pacote, eh, já que ele é uma coisa simples. Aí vai depender mais do da visão da governança. Você quer querem mudar cedo ou para não ficar controlando mongo e posto. Então você querem demorar mais, não vai impactar aqui praticamente nada, viu? Eh,  
**Rudolfo Borges Oliveira:** Mas eu acho que vale deixar esse ponto, Luiz,  
**Luiz Morais:** é.  
**Rudolfo Borges Oliveira:** e até talvez comentar ali com o Henrique,  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** cara,  
**Luiz Morais:** Não é importante comentar com ele.  
**Rudolfo Borges Oliveira:** porque de fato eu eh eu eu não  
**Luiz Morais:** Comentar com ele até para ver.  
**Rudolfo Borges Oliveira:** sei como estão as coisas por aqui, mas lá em user account, por exemplo, a gente tem ali uma tes que já bem antiga para migrar ali a base do count para  
**Luiz Morais:** Aqui não tem nada.  
**Rudolfo Borges Oliveira:** posters. Então,  
**Luiz Morais:** Pessoal tá falando emigrar data trusth,  
**Rudolfo Borges Oliveira:** Não.  
   
 

### 00:11:19

   
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** mas é outra coisa, né, Kira? Ali já não é  
**Gustavo Akira Uekita:** eh, então, gente,  
**Rudolfo Borges Oliveira:** Угу.  
**Gustavo Akira Uekita:** em relação a infra,  
**Luiz Morais:** infra.  
**Gustavo Akira Uekita:** a gente não tem nenhuma coisa mapeada para mudanças, nem coisas antigas, nem coisas novas. A única coisa, a Data Trust é um produto fora que é por pelo Ceraz, tá? Então, migração de data trust seria migração de fornecedor, entre muitas aspas,  
**Luiz Morais:** Inclusive,  
**Gustavo Akira Uekita:** tá? de um para um, mas não é exatamente uma grande mudança.  
**Luiz Morais:** é mais um um um é mais um pedido de negócio do que algo de governança de infra, né? Agora, Rodolfo,  
**Rudolfo Borges Oliveira:** Sì.  
**Luiz Morais:** eh seria interessante depois a gente fazer uma discussão mais abrangente, porque falamos já além disso para mear trust, tem algumas coisas que trust é tem um alta dificuldade. Eu vou fechar o parêntese bem rápido aqui, tava fugindo fogo, tem uma dificuldade terrível com latência. Você tem end points que é 7 segundos de latência,  
**Rudolfo Borges Oliveira:** Так.  
**Luiz Morais:** aumenta em pico, diminui.  
   
 

### 00:12:14

   
**Luiz Morais:** E aí a gente faz sentido a gente usar um banco distribuído como mongo em points que não tem problema com consistência virtual para ter uma performance melhor. Se a gente levar esses end points e esses dados desses end points pro posto esse com certeza vai aumentar a latência porque ele não vai fazer processamento distribuído. Tem toda uma questão, né? Eh, até faz, mas tem um conflito entre a gente gerir a consistência eventual e o o o a replicação simp do do do postes. Então, pode fazer sentido, já encerrando aqui, a gente levar uma parte pro poste, deixar outra parte aqui, a gente aproveitar o a performance do mongo em alguns em algumas na na no início da jornada, talvez, e levar alguma coisa para lá, mas enfim, isso aí já é para outro fórum, né? Eh,  
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** é bem interessante.  
**Rudolfo Borges Oliveira:** eu, eu acho complicado, cara. Acho complicado ter algum tipo de argumento, porque pelo que eu entendi, eu posso estar falando besteira, mas pelo que eu entendi, é uma decisão da empresa, sabe? ali com matar essas dependências com comas, né,  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** que a gente usa o átolas ali por baixo e e consequentemente o mongo  
   
 

### 00:13:23

   
**Luiz Morais:** Máximo.  
**Rudolfo Borges Oliveira:** e passar a usar o pôfis.  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** Não é algo assim que tá acontecendo eh eh não tá acontecendo na velocidade que talvez eles imaginassem. Não tem nada também que seja tão obrigatório assim,  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** mas é uma determinação de quem puder ir migrando. Então por isso que eu tô falando, sabe? de repente conversar com com o Henrique que a gente tá começando agora,  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** né? Então faz sentido já começar no post, ele não faz, a gente tem tempo para poder voltar e estudar essa estrutura como ficaria no post. Começa só para ele tomar essa decisão mesmo,  
**Luiz Morais:** อือ  
**Rudolfo Borges Oliveira:** porque tá ciente também sobre essa essa decisão, né, de migração pro pro COF e de repente ele fala:  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** "Não, cara, a gente vai seguir com com mongo mesmo e depois a gente migra, a gente não tem tempo para voltar e discutir". Ou então ele decide já seguir com com problema. Só assim, não é nada que vai impedir o desenvolvimento, é somente para ele tomar a decisão de que melhorar o caminho,  
**Luiz Morais:** Uhum.  
   
 

### 00:14:20

   
**Luiz Morais:** Boa.  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** Aí gosto de falar com ele mesmo. Eh, essa parte aqui teve mudanças, basicamente foi algumas simplificações, não teve tanta mudança. Eh, algumas coisas foram renomeadas para ter mais eh, ficar mais semanticamente alinhadas ao novo termo. Essa parte aqui, o trechot foi o que mais mudou. Antes estava por aqueles erros diferentes, né? Tipo de erro diferente controlando por c, agora por hate. onde tem o rate default aqui de todos e o rate por provider por tipo de provider também captura análise. Importante separar tipo de captura. Por exemplo, o único aqui, gente, caso queira rate diferente para captura e análise, eles tm o mesmo mesmo menume lá. Então se a gente colocasse junto eles iriam misturar. Aqui não mudou nada. São os falls, a ordem de priorização doback. publicação de eventos. Aí a gente mudou para invés daqueles tipos lá ã ser processado e erro, né? Eles continua com mesmo propósito de antes alimentar o cálculo do agora erro rate no snapshot, não mais que representa a saúde e a base para decidir o back. Aí a classe que vai publicar isso, tá?  
   
 

### 00:15:49

   
**Luiz Morais:** sugerido aqui como evento. Desculpa que eu tô com uma uma zia hoje, desculpa aí. Eh, vou até que tomar um uminho ali de novo. Pronto,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** voltando. Tá sugerido esse nome aqui mais para facilitar o link aqui entre as tarefas e tudo, mas depois a gente pode ir renomeandoamente, né? Ele publica no SQS processamento simples. Aqui ele mudou a forma essa lógica. Ã, aqui o event type process capture erros para dizer que teve o erro na captura, processamento captura. Mesmo para análise, ó. Esse carinha aqui, deixa eu ir direto aqui para pro exemplo. Depois eu volto para esse porque ele vai ficar mais fácil. O exemplo de us hoje onde finaliza a captura, é o momento que chama o provide, inclusive tá na classe do próprio provider aqui, aqui pode aqui ele vai bater no handp do provide, por exemplo, e aí pode dar erros, etc. E nesse ponto aqui compensado pra gente ir enviando os eventos, se processou ou se teve erro na captura ou mesmo paraa análise, se processou, se teve erro. A partir desses eventos, a gente vai conseguir calcular o erro rate e até outras coisas a mais.  
   
 

### 00:17:20

   
**Luiz Morais:** A gente vai ter essas informações, mas agora você vai calcular o erro rate. Foi pensado em métodos diferentes, né, para cada coisa. São quatro métodos para facilitar as métricas. E a gente pode usar esse carinha aqui que é o tim do micrometer.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** E ele já vai criar metas métricas automáticas de latência, de de count. o book, etc. Eh, e a gente vai poder acompanhar por eles também e ver e observando a coisa acontecendo, né? Os métodos específicos de cada coisa. Eles passam aqui o capture provide ou anal captura ou erro. Chama o método central aqui para publicar, onde vai precisar ser implementado o código para ele enviar pro SPS. Ah, nós estamos falando de publicação de eventos. Vou passando aqui no disparado. Se alguém quiser comentar, vocês levanta a mão, faz um barulhinho. Então, aí foi só publicar, né? Agora, persistência, persistência de forma simples, como falamos para não travar a biometria, não aumentar a latência, nem adicionar ponto de falha. Então, cada vento consumido pelo worker, ocorrência worker, provide ocorrência worker, depois a gente pode até mudar, nós chamando de ocorrência, vão até mandar para provider eventuma coisa, né?  
   
 

### 00:18:52

   
**Luiz Morais:** Pistido no R snapshot repositor com esse TTL aqui que já vem lá das configs, né? que diz qual é a validade e indexado do jeito que Rodolfo tinha sugerido por time stampa consulta por janela deslizante. Aí aqui tem as referências, né, de chaves. por exemplo, para quando o Work receber e que o uma captura foi processada, aí ele vai preciso nessa chave aqui, ó, process, o nome do provide eh vai de ã agora, na verdade, agora não teve deu um plano aqui, porque a gente tava falando aqui do único pegão, ele não vai diferenciar aqui se eu se eu fosse mandar provider único, não vai saber se é captura ou não. Então aqui é bom colocar também o provide, né?  
**Rudolfo Borges Oliveira:** Eu tinha,  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** eu tinha entendido que a gente iria seguir com captura e e análise com o mesmo provider. Acho que era isso que tinha passado.  
**Luiz Morais:** Eh, tem eles têm compatibilidade, mas eh eles podem ser prová diferente, inclusive O próprio Serasa ele pode fazer uma captura com Serasa. Aí na hora de fazer a análise existe lá dependendo do fluxo. Serasa payow serasa é do benéfes, né? Tá,  
**Gustavo Akira Uekita:** É ser pay,  
   
 

### 00:20:41

   
**Luiz Morais:** aquele aqui é diferente.  
**Gustavo Akira Uekita:** seras serasa e serasa transaccional. Mas como o Rodolfo falou,  
**Rudolfo Borges Oliveira:** Ne.  
**Luiz Morais:** Nacional  
**Gustavo Akira Uekita:** eu também pensei que a gente ia manter só um dos dois pra gente determinar se a gente fechava um fluxo ou não. Paraa simplificação.  
**Luiz Morais:** então só o provar só único, serasa ou alaumi. Alaumi e serasa a mesma coisa, né? fazer paper aí e simplificar só único que serasa é isso.  
**Gustavo Akira Uekita:** É, é que a gente ia determinar um dos lados, né? Se seria análise ou seria a captura. a gente tinha determinado análise, se eu não me engano, e paraa gente determinar se o fluxo ia fechar ou não, porque, por exemplo, se tiver muitos erros de análise, a gente ia fechar o fluxo paraa captura, porque não faz sentido,  
**Luiz Morais:** อ  
**Gustavo Akira Uekita:** tá travada a análise e a gente permite captura, porque não existe contingência de switch, né, que não dá para fazer switch entre os entre a captura de um e a análise de outro.  
**Luiz Morais:** Então, no caso, não vai separar por análise captura. No caso, o rate também seria junto por  
   
 

### 00:21:51

   
**Gustavo Akira Uekita:** Eh, é,  
**Rudolfo Borges Oliveira:** Tinha entido isso.  
**Luiz Morais:** análise.  
**Gustavo Akira Uekita:** é que eu é que seria só análise por enquanto, né? A gente a gente ia dividir, né? Depois em outra entrega a gente podia fazer de captura, tanto que captura tem vários tipos de erro, né? Então,  
**Luiz Morais:** Mas se de captura,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** que é o que a gente faz primeiro, começar a dar muitos erros. E a análise ele pode pouquinho mais nada de 3 minutos. Tá aqui o pessoal tá fazendo a captura e aí pá tá fora do ar.  
**Rudolfo Borges Oliveira:** Eu  
**Luiz Morais:** Aí não faz sentido a gente fechar ou de análise da serasa se eu e mandar todo mundo para  
**Gustavo Akira Uekita:** Tudo bem. Se a gente pode decidir o outro lado,  
**Luiz Morais:** on  
**Gustavo Akira Uekita:** né? fazer por captura e fechar análise.  
**Luiz Morais:** somar o rate dos dois e poder fechar a análise conforme a a queda  
**Gustavo Akira Uekita:** Да.  
**Luiz Morais:** ou o rate na captura.  
**Rudolfo Borges Oliveira:** tinha entendido isso. Eu tinha entendido que a gente iria somar em um índice só e se começar na captura em um seguiria paraa análise no mesmo, né?  
   
 

### 00:22:54

   
**Rudolfo Borges Oliveira:** Não faria sentido entregar Serasa de captura e único de de análise. tinha entendido isso.  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** Mas isso daí é uma é uma porque a gente precisa isso aí seria uma lógica do fall na hora do fall aqui a a gente vai resolver o provider e a gente vai olhar se o provider está aberto, fechado. Nessa hora a gente pode, mesmo tendo dados lá, por exemplo, que o provider de captura únicos tá com 1%, tá com 5% de erro rate e o provid de análise tá com 5%. É a gente considerar os dois algum tipo de MP aí e mandar pro CAD nesse momento, né, como regras, a gente considerar os dois. Ou vocês estão falando em controlar separado, seria interessante eh registrar essas informações separadas, essa batida aqui também ser separada, até pra gente ter métricas separadas para saber qual é que tá mais agressor, se é captura ou se é análise. você acha deixar separado, mas na hora do fback é que a gente faz um coloca a regra aqui para considerar os dois, ou seja,  
**Rudolfo Borges Oliveira:** Mas daí a gente tem que tem que entender se é responsabilidade do castrador coletar métricas,  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** né? esse tipo de métrica, porque eu eu acho que não,  
   
 

### 00:24:11

   
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** o orquestrador, ele só tem que entregar um provider. A métrica de sucesso de falha, quem quem deveria controlar é trust, né? Aqui é serviço de, não sei se nome é trust, mas é o serviço de trust que eh na verdade assim, se você for entender, se você for olhar quem quem recebe informação de erro é trust.  
**Gustavo Akira Uekita:** Так.  
**Rudolfo Borges Oliveira:** A gente só replica essa informação com orquestrador para poder somar e tomar decisão. Então eu acho que o domínio do erro é de trust  
**Luiz Morais:** Isso.  
**Rudolfo Borges Oliveira:** também.  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** Não sei se é trust.  
**Luiz Morais:** No caso o provider o desculpe, o orchestra quando ele vai resolver ele vai fazer uma consulta no R. Aí ele já vai entrar no tipo depois esse provider snapshot para ali. Aí já não é diretamente dele, vai ele vai pedir só um carinha que tá em trust mesmo, né? Uma classe de trust que vai responder ao orquestador qual é o rate dos providers. E aí o ele vai decidir na hora que tiver resolvendo se ele chama FBEC ou não. A consulta realmente seria daqui. Agora essa regra, no caso, a regra fica no questador, a regra que resolve, né?  
   
 

### 00:25:28

   
**Luiz Morais:** A regra, por exemplo, para dizer: "Ah, nós podemos aceitar um provider de análise do Serasa se a captura está X errate ou não. Vamos considerar o errate geral serasa.  
**Gustavo Akira Uekita:** Ô  
**Luiz Morais:** Aí essa regra tem que ficar na hora de resolver, porque na hora de resolver que ele vai eh ver essa regra. Na verdade, a regra vai vir de uma config e ele vai aplicar a regra lá. Regra vai tá aqui. Aí se a gente for juntar um será aí no caso tem que mudar aqui também. O trecho seria como é como que a gente controlaria.  
**Rudolfo Borges Oliveira:** Porque assim, ó, vou tentar pegar um caso prático, né? Eh, bom, eu tenho zero erros na captura e 100% de erros na análise. Faz faz sentido entregar serasa falando único. Vamos falar de único. Eu tenho 0% na captura de erro de dar único e 100% na na nada. faz sentido eh entregar único.  
**Gustavo Akira Uekita:** He.  
**Luiz Morais:** Não faz porque vai dar sucesso. Por exemplo, se essa captura tiver funcionando em análise, não, a pessoa não vai conseguir finalizar de toda forma, né?  
**Rudolfo Borges Oliveira:** Exato.  
**Luiz Morais:** Agora faz sentido a gente ter as métricas diferentes pra gente saber onde é que tá o pepino.  
   
 

### 00:26:47

   
**Rudolfo Borges Oliveira:** Eh,  
**Luiz Morais:** Tem que fazer o trble shoot mais  
**Rudolfo Borges Oliveira:** mas é que tá, a Esse é esse é o ponto que eu acho.  
**Luiz Morais:** rápido.  
**Rudolfo Borges Oliveira:** O nosso serviço de o nosso serviço de orquestração não deveria ser coletador,  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** não deveria tentar de coletar métrica, sabe, de sucesso ou erro. Nosso,  
**Luiz Morais:** Não  
**Rudolfo Borges Oliveira:** nosso serviço deveria simplesmente entregar um provider.  
**Luiz Morais:** é  
**Rudolfo Borges Oliveira:** E aí, se você quiser coletar métrica sobre definição de provider, aí acho que é dentro do domínio do orquestrador.  
**Luiz Morais:** eh, eu nem falo, não falo métrica por esse sentido. Eu falo mais desse rate que a gente na última caorou de trabalhar, por exemplo, se o único tá com 1% de erro, tá com 2% de erro, que a gente já tinha falado em quantidade, né? quantidade, o parâmetro que a gente vai usar para dizer se o prová tá saudável ou não. De quantidade para ele. Aí, esse parâmetro de help, eh, a gente, no caso, pode decidir se a gente salva juntos, por exemplo, o único geral, toda vez que bater aqui, ao invés de bater o e captura processada, análise processada, aí só bate processamento no provide tal,  
   
 

### 00:27:51

   
**Rudolfo Borges Oliveira:** Eu  
**Luiz Morais:** erro no proval ou se bate processamento de captura no provalental e erro de captura proal. Esse tradeo que a gente precisa fazer agora.  
**Rudolfo Borges Oliveira:** não sei, eu assim, minha minha minha opinião, sabe? Eu acho que levar essas coisas pro orquestrador, a gente meio que tá eh compartilhando um domínio CAD trust com com o orquestrador. Eu o orquestrador não deveria saber o que é captura nem análise, ele deveria saber o que é um um provider saudável. Então ele deveria receber eventos. Eu recebo eventos, eventos de sucesso, eventos de falha. Eu acho que não sei se a gente vai considerar eventos de sucesso, mas recebo eventos. Vamos supor que ser só eventos de falha. Eu eu recebo eventos e tem uma configuração que me diz que eh se eu tiver x números de eventos de falha para o provider tal, esse provider tá indisponível, sabe? Eu eu acho que a orquestrador não deveria conhecer esse domínio do que é captura, do que é análise, sabe? Para mim é domínio de do serviço de  
**Luiz Morais:** Então, só só o processador,  
**Rudolfo Borges Oliveira:** transfer.  
**Luiz Morais:** só o processador se ele só o rate do processador no geral, se ele tá com quantos por centro, quantas quantos processamento teve no É porque é o seguinte, ó, a gente conceitualmente fazendo, não controlando captura e análise, a gente vai conceitualmente simplificar,  
   
 

### 00:29:09

   
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** mas a gente vai eh aumentar a complexidade do código, porque hoje a gente trabalha com os providers assim, ó, são esses nomes aqui, ó, único, serasa tal. A gente controla desse jeito,  
**Rudolfo Borges Oliveira:** Угу.  
**Luiz Morais:** a gente basicamente coloca enum aqui e lá lê lê a enumbiliza por enum e aí simplifica. Se a gente somar provider de captura provis de de de coisa, por exemplo, esse carinha aqui, será IDF, será transacional, será não sei o que, a gente vai ter que fazer mé para depois eh somar o Serasa EDF, pro Cerasa Perou, Serasa não sei o quê. A gente vai ter que criar mais coisas para poder juntar eles, né? Então, simplifica conceitualmente, talvez arquitetonicamente, mas a gente a implementação a gente vai ter que criar mais coisas, porque a gente não pode mais trabalhar só com as enumes, a gente vai ter que criar, digamos, com a terceira enum para poder mapear essas daqui. Aqui ele  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** levantou.  
**Gustavo Akira Uekita:** em relação a isso, né? Eh, a gente podia fazer uma terceira enumanto, não vejo problema, mas por exemplo,  
**Luiz Morais:** Uhum.  
   
 

### 00:30:19

   
**Gustavo Akira Uekita:** os eh eu me pergunto se realmente a gente teria error rates, thrashholds diferentes de rates, de erro, porque eu acho que é uma métrica mais nossa do que a gente fazer por fornecedor. Por exemplo, eu não vou colocar um error rate diferente da paraa único ou pro Serasa. Não vou ser mais tolerante com um ou com outro, porque para mim não faz sentido, tá? Tipo, ficar, ah, beleza, Serasa pode 75% de, eu tô falando número absurdo, 75% de erro e os e o a único só pode 50. Eh, eu não acho que seria muito útil essa parte, tá? Se bem sincero,  
**Rudolfo Borges Oliveira:** Ah.  
**Gustavo Akira Uekita:** mas em relação à parte de processamento, eu concordo com o Rudolf. Parece que a gente tá colocando muita responsabilidade em relação ao orquestrador em si.  
**Rudolfo Borges Oliveira:** Ah.  
**Gustavo Akira Uekita:** Não sei se faz  
**Luiz Morais:** Uhum. Então,  
**Gustavo Akira Uekita:** sentido.  
**Luiz Morais:** primeiro ponto e no caso, esse rate, esse erro rate aqui não precisa ser específico, pode ser geral, mas só erro rate igual a tantos por, né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Não simplifica bastante operador.  
   
 

### 00:31:22

   
**Gustavo Akira Uekita:** Sim.  
**Rudolfo Borges Oliveira:** Não, eu acho que eu concordo com a Aquira, assim, eu e e até trazendo um ponto do EDU novamente, né, pra mesa. Eh, a gente tem que pensar em desenvolver escopo mínimo. O que é que vai atender? O que é que atende hoje? O que é que atenderia hoje para trust? É ter um algum alguma coisa de coleta de eventos. entender o que é um evento de sucesso, evento de falha e saber entregar um um provider ou outro, sabe? Acho que é isso. Se no futuro surge a necessidade, ah, não, acho que para único, por ser mais barato, acho que dá pra gente aceitar um rate limite maior, sabe? se isso de alguma coisa nesse sentido, a gente volta e e altera, porque acho que não faz sentido realmente a gente ficar implementando um monte de soluções que talvez nunca eh nunca vai ser usado, vai ser talvez pontos de falha dentro do código. Eh, não sei, é a minha opinião, sabe? E aí eu tô tentando assim, eu tô tentando de fato,  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** eu tô tentando realmente entender o ganho que a gente teria em separar.  
   
 

### 00:32:23

   
**Rudolfo Borges Oliveira:** Eu não tô simplesmente só questionando por questionar,  
**Luiz Morais:** Se a  
**Rudolfo Borges Oliveira:** eu tô tentando de fato entender aqui o ganho que a gente teria em separar a captura e análise.  
**Luiz Morais:** gente  
**Rudolfo Borges Oliveira:** Eu acho que a gente tá compartilhando um domínio que é de trust com o orquestrador. Eles existem existe ligação, mas domínio diferente. Um faz todo processo de biometria, outro só orquestra saúde de provider, sabe? Na minha cabeça, pelo menos.  
**Luiz Morais:** aí se a gente juntar, no caso, como seria o Vamos pensar aqui na ideia do fluxo da ordem de priorização por fluxo. Autofim, por exemplo, a gente colocaria só serasa e único. A gente pegaria uma terceira, digamos assim, que colocaria só serasa único, alumi, só essas. Alai, é mesmo serasa né? Ele não trabalha com asuns específicas dos provedores e só com, digamos, o fornecedor,  
**Rudolfo Borges Oliveira:** Então,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** o que é um provedor? É um que será e sei lá  
**Luiz Morais:** a gente criaria lá um um mapper lá de de map coisa lá,  
**Rudolfo Borges Oliveira:** CF.  
**Luiz Morais:** um ACL, alguma coisa que dissesse que esses carinhas aqui, por exemplo, é da Cerasa e a gente controlaria só por mais por, na verdade, seria pro fornecedor do que proor, né?  
   
 

### 00:33:35

   
**Luiz Morais:** Seria um nível mais alto. Beleza? Então, callback tá indico. Beleza, fixa aqui também. De toda forma vai ter precisar fazer isso aqui. Você vai mudar a estrutura. Então a tes que vai mudar o mesmo para ser tes que a gente vai mudar. Então isso aqui, pronto. Agora isso aqui a gente precisa decidir também. No caso, eu sei que não teria mais captura nem análise, né? No caso, ficaria o quê? Só processada e erro, né? E aqui ele passaria o o forne, no caso seria o fornecedor. Fornecedor aqui é OK.  
**Rudolfo Borges Oliveira:** R só fechar a porta aqui.  
**Luiz Morais:** Aí ele vai aí na hora que vai chamar aqui esse provider, quando passa aqui, esse provider que tá aqui, ele tá no formato, esse ponto aqui do sistema, ele tá no formato serasa IDF1, será transacional. Eu teria que fazer esse map aqui para ele ele passar como o fornecedor será o único apenas. Beleza? Aqui já chegou o M, mas de toda forma teria que chamar ele aqui também para controlar a batida de processada de erro. Aí tiraria esse capture, tiraria esse capture.  
   
 

### 00:34:58

   
**Luiz Morais:** Beleza. Massa. Simplifica mais, mas de toda forma vai ter que ter isso daqui. Só um do eh ó Rodo, quando tu saiu tava falando que, tipo assim, então aqui nesse ponto do código hoje ele já tem um provider. Finish capture. Quando ele chama esse provider, esse carinha aqui em memória, ele ele representa esse IDF, único, alumia, essas coisas. Então a gente queria ter criar um map, tipo para esse carinha aqui mapear ele de desses providers aí baixo nível pro fornecedor, Serasa único, etc. Aí a gente teria que mapear ele aqui já passava já o evento já como serasa ou único apenas, não mais com tanto nível de detalhe. De toda forma teria só tirar esse capture aqui, mas manteria o resto, né? Chamaria o processamento, o erro aqui, mapearia provider, beleza? E eu acho que só vai aumentar uma tesca desse mapper aí. O resto vai manter, o resto vai só renomear aqui, ó. Aqui seria tirar o analyse. Ah, aí dentro desse carinho vai ter que fazer o o map do provider para o fornecedor, digamos assim. A gente acha se não for. E aqui já está aqui mantém, no caso, já tava unificado aqui, ó, processados o provedor tal e provedor tal.  
   
 

### 00:36:21

   
**Luiz Morais:** Aqui são operações, né? eh chaves, os índices para poder fazer a a leitura coletiva, digamos assim, operação de limpeza, tudo essa mesma chave aqui. Beleza? Aqui o tempo lá de inspiração para inspirar sozinho, né? O que a nota aqui é importante considerar em potência eventual convisto impotência talvez não tem que ver, né? Não sei se é rais condition na escrita. Pronto, vamos lá falar sobre a atualização. Ah, o snapshot representa estado operacional, ponto de verdade pro rateamento, é o processamento do snapshot. Aqui tá no outra, mas a gente pode discutir isso daqui. Ele é acionado pelo worker que consome evento, né? E primeiramente o work vai persistir o evento, em seguida chamar para atualizar. Chamar esse método aqui para atualizar. Ah, na verdade para calcular o current snapshot e depois persistir. Deixando já pronto pra leitura em próximas capturas e análises. E aqui tá o fluxo de atualização do snapshot. Eh, ver se tem antes da gente esse fluxo aqui, já mostrou essa essa datap aqui, ó. Provide snapshot. Essa atualização, ela simplificou. Antes a gente persistia de quantidade de erros, tipo de erro diferente de tudo.  
   
 

### 00:38:11

   
**Luiz Morais:** Agora ela só vai fazer uma essa busca aqui pelas chaves. Ele vai somar, por exemplo, a quantidade de processamento de erros que teve, já vai trazer e a partir do cálculo ele vai montar o status e dizer se está aceitando tráfego ou não. E a razão, é razão aqui só para mais para aplicar. Eh, não, não, não tem muito detalhe. Você vai dizer que tá saudável, se a razão é por alto erro r. O fluxo seria assim, ele lê as configs, tá no mongo, onde tem o erro trechold, por exemplo, e nessa leitura já vai obter o processo s e os erros, aquela janela deslizante, que é aquele intervalo de tempo. Ao fazer essa leitura já vai vir, né, esses dois prontos. calcula o corrente snapshot através desse método aqui. Ele passa o processado, os erros e o trecho. Ã, ao calcular isso daqui, antes do ir pro quarto, deixa eu mostrar essa cálcula, esse cálculo aqui que é importante para entender o quinto. Então ele chama esse método aqui, onde como já foi dito, recebe o processad os erros e o trold, ele vai chamar esse outro método status aqui, onde ele vai confrontar com rate e dizer se aquele provider ou aquele fornecedor está saudável ou não, persistindo essa conclusão aqui no provide de shop accept traffic, mas especificamente esse carinha aqui é que vai ser a principal fonte de verdade  
   
 

### 00:39:58

   
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** aí esse Vback aqui. Então quando ele vai, vou já entrar no quarto lá na comentário, persiste corrente snapshot no RS via snapshot repository. foi pensado aqui, a gente pode discutir, mas foi pensado para que essas regras de de ler, de consultar, de fazer chaveamento de índice, tudo ficar tudo dentro desse reposito para essas regras, o as outras classes não conhecer, não precisa se preocupar com isso, ele só receber o próximo e o erro de cada serasa da um, por exemplo, isso armazenado, segregado por providers. Aqui tá um exemplo de chave. onde essa chave aqui já contém esse resultado aqui. Essas chaves ali, ó, ela já acontece só isso daqui. Que isso aqui vai ser lido na uma nova captura e análise, onde vai só ler se tá acertando tráfego e trocar ou não. Para simplificar. O próximo é roteamento. Pelo que a gente conversou, então não mudou nada aqui. Ele nessa mesma l pelo que a gente conversou agora. Roteamento e fallback. O roteamento executado de forma síncrona pelo trade por meio do resolve captou ou resolve analis provide. Desculpa, pessoal, eu tô com z com refluxo.  
   
 

### 00:41:31

   
**Luiz Morais:** Tem que cuidado.  
**Rudolfo Borges Oliveira:** Tranquilo, cara.  
**Luiz Morais:** Isso daqui a gente precisa discutir porque a gente misturou lá captura e análise tá mais distinguindo, né? Então aqui eu acho que como seria aqui a gente no caso é só um resolve provider agora, né? Óbvio que vai tá resolvendo o ponto de captura de análise, mas ele vai aí não precisa mais de 2 m agora, né?  
**Gustavo Akira Uekita:** Eh Eh,  
**Luiz Morais:** Ele só precisa passar lá o provedor, ele vai fazer aquele map para bater com fornecedor. Aí esse daqui é Serasa. Ah, vamos comparar com o snapshot. Serasa não tá saudável, então troca pela única. Aí vai lá, faz o mapper de novo. Qual é o provide de captura da Únicon? Aí é esse provedor aqui. Aí pá. Aí de toda forma tem que controlar esse essa essa questão de provedor aqui, porque esse cara aqui no código ele pede um provider. Então, independente se a gente tá controlando a saúde por provider ou por fornecedor, ele esperam um provider. A gente vai ter que converter o provider para fornecedor, para olhar a saúde daquele fornecedor para depois se trocar, converter de novo o fornecedor em um provider, uma lista de provider e devolver o provider de captura ou de análise dele, porque a gente juntou, mas aqui a gente não pode separar.  
   
 

### 00:42:47

   
**Luiz Morais:** Ó, uma vantagem de tá separado lá é que aqui a gente precisaria lidar com isso, mas eh tando junto a gente nesse ponto que resolve o providedor de captura quando pedir para resolver um provedor de análise. Aí ele vai algum ponto ele vai ter que saber, mas a gente pode chamar trust para dizer isso. Chama o domínio de trust, né? O, o orquestrador ele pode, a gente adiciona mais algum métodozinho aqui. A gente vai adicionar uma tesque, deixa eu até anotar aqui a tesque de criar esse chama de map ou ACL, coisa seria ACL, porque ACL é quando é um domínio do fornecedor que é tudo da gente. Criar criar e só que para fornecer. A gente pode criar isso, deixar ele trust. E aqui realmente o orquestrador não ter que lidar com isso. O orquestrador só recebeu o pedido. Eu quero saber se o Serasa está saudável. Se não me manda, diz quem é o próximo. Aí o questador vai dizera, tá saudável? Segue Serasa. Então ele vai dizer Serasa não está. Segue com a única. E aí ele vai chamar trust para dizer qual é o provedor de captura da UNIC.  
   
 

### 00:44:06

   
**Luiz Morais:** E vai estar nesse MEP. Essa regra está nesse MEP. Beleza? Pronto, assim dá certo, né? Tem que acrescentar esse mapper. O arquestrador não vai lidar com isso. Essa regra vai estar no domínio de trusto. Boa. Tô falando. Se vocês discordarem, você falando, viu? Então, beleza. Então, aqui já agora aqui a gente, eu acho que a gente precisa sim ter provedor de captura de análise porque as regras vão estar diferentes, né? A gente vai ter esse merde ele vai ele vai o orquestrador vai não vai controlar essa regra de provedor de captura análise,  
**Gustavo Akira Uekita:** อ  
**Luiz Morais:** mas ele vai ter que saber se vai pedir a trust um provedor de captura ou um provedor de análise, porque o o código vai pedir pro orquestrador para resolver o provide de captura. Ele não sabe qual provide de captura. Ele vai perguntar qual de captura para pro domínio de trust. E ele precisa no mínimo eh saber se o pedido é para um dominio de captura ou de análise, que é para ele saber pedir a trust separado. Então vai ter que manter, né? Beleza? Então no caso, tudo que a gente falou só acrescenta nesse ponto também um mapper.  
   
 

### 00:45:14

   
**Luiz Morais:** Ele vai ter que conversar com map. Aí substituindo a chamada diretas ao flag smith. Hoje faz essa chamada assim, ó. Hoje é exatamente assim. Get capture profile, get analyze profile. Então ele vai clicar aqui na frente, beleza?  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** E vai devolver o capture provide e devolver o analise provonde tá olhando aqui mesmo, né? Fluxo para resolver. Como esse muda aqui? Obter o provedor primário do fluxo no flag smmi precisa continuar fazendo por causa da distribuição dos percentuais. Buscar o snapshot no heads usando a classe lá do repository. Validar o snapshot. Vale data de inspiração mesmo, a última atualização com a validade para ver se não tá vencido. Ã, se vencido, expirado ou ausente, aí continua do flagm. Se válido, aí vai verificar se tá aceitando trap. Se tiver citando trap também continua do plmif, não mudou nada. Se não tiver aceitando tráfego, aí se ele invoca invoca o fall, invoca o fall. Verdade. Nesse fall aqui é que tem que o fallback é que tem que saber esse método, tem que conhecer o mér, né?  
   
 

### 00:46:49

   
**Luiz Morais:** O FBEC vai o FBEC vai receber, por exemplo, ah, o a Serasa não está aceitando o tráfego. Aí vai, o SBC vai chamar Trust e vai dizer: "Olha, vou trocar pela única. Me diz qual é o provedor de captura ou de análise da Única aí. E aí vai devolver pro cara que pediu para resolver. Anotar aqui papeada a métod provider. deve pedir ao meta para materar fornecedor serasa para um provedor do mesmo é o provedor de captura ou análise do massa que aí a regra fica em trust de trust métr O fallck continua devolvendo conforme a expectativa, mas cada coisa fica com responsabilidade de uma. Nossa, ficou top, hein? Fluxo do fallou o fall, mas vamos ver dentro do fallar aqui o que acontece. A gente vai acrescentar esse métod aqui, ó. carregar as configurações, eh, porque ele vai precisar conhecer aqui o qual é a prioridade de cada fluxo. Fica precisar carregar. carrega as configurações. É iterar, fazer um loop em cada a ordem de fogo. No caso não vai ser mais captura ou analiz vai ser aqui vai ser um só tá mandar para vai pagar o prefixo basicamente n vai buscar o snapshot do provider aí aqui em cima já dis como é que busca reposito lá em cima retornar o provider com snap, retornar o primeiro provider com snapshot válido, ou seja, que aceita tráfego.  
   
 

### 00:49:15

   
**Luiz Morais:** Eh, se for provedor de análise, validar também a compatibilidade. No caso, essa regra compatibilidade já vai ser por aqui, vai entrar esse map aí. Tá aqui em deve  
**Gustavo Akira Uekita:** Yeah.  
**Luiz Morais:** eh considerar o méd fornecedor depois de achar um nome melhor para esse mé fornecedor e procedor significa a mesma coisa. Aí se nenhum for elogí, for elegível, não tem como, vai continuar com o provedor que tá não tá saudável mesmo. Resumindo, o que a gente mudou, basicamente vai simplificar o não vai ter o trechol por provedor em geral. Aqui a gente não vai controlar captura e análise pro fornecedor, sei lá, único, etc. continua tendo as mesmas taxas de criar isso daqui. Só vai mudar o a estrutura do da classe, né? Continua contando só o processamento e os erros. Vai simplificar, vai tirar dois permanecer dois. Ã, aqui ele levantou a  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** mão,  
**Gustavo Akira Uekita:** não pode ter terminar raciocíno. Só levantei a mão só para falar que eu quero falar depois.  
**Luiz Morais:** tá? Aqui também vai simplificar por dois. Ele não vai controlar pro capturo, mas só pro processamento e erro, né?  
   
 

### 00:50:56

   
**Luiz Morais:** Geral. Vou passar o provedor. Aqui é mesma coisa, só para revisar o permanece as mesmas coisas, só que basicamente vai ser renomeado e enxugar a um pouquinho mais. Aqui permanece, né? Tava até já unificado. A atualização do snapshot também não mudou nada. Porque ele já não conhecia provis aqui, já trabalhava só com process batidas, processamentos de aqui. Vai continuar os resolvers separados, né? Porque na hora de de pedir a ele precisa pedir a tr qual é o provedor ser captura de análise na hora que vai ser acionado aqui, ele precisa, na verdade não é ele que o que precisa, é o código que tá pedindo, precisa receber específico. Então a gente precisa responder específico, mas a regra não vai ficar numa orquestrador, sim nesse mapper que é domínio de trust. Então, se por acaso ao resolver ele tiver que chamar o fall, essa regra vai est no fall, mas ele vai chamar o fback, mas é importante que ele saiba para que tipo de provider ele vai devolver. Não, não a regra, mas pelo menos uma forma de passar adiante aqui. Ah, uma forma de simplificar, vai dar o mesmo aqui seria resolve provid, mas a gente passar o parâmetro aqui do tipo.  
   
 

### 00:52:40

   
**Luiz Morais:** Talvez fique mais apropriado para que as assina os nomes dos métodos não cite captura nem análise que seja apenas os parâmetros. Deixando mais claro que eh não pertence a essa classe. Aqui mudou. A gente vai chamar o Mapper aqui, além de ver a compatibilidade, talvez o próprio Mapper veja essa compatibilidade aqui. É o Maper quem vai dizer se é perce essa especificidade e o M vai devolver o qual que vai devolver a quem tá pedindo para resolver. Beleza? Fechou aquele  
**Gustavo Akira Uekita:** Opa.  
**Luiz Morais:** levantou.  
**Gustavo Akira Uekita:** Beleza, pessoal. Eh, só uma questão em relação à troca do provedor de análise, eh, sempre, no momento atual, sempre vai cair o mesmo provedor que chegou do Flagm. Porque se for ver, por exemplo, eu tenho os provedores ser os provedores únicos, certo? H, eu não tenho intercambiação entre eles, ou seja, eu não consigo intercambiar uma análise que seria proasa para uma análise único. Então, toda vez que eu fosse fazer uma troca, um fallback, eu cairia na mesma situação aonde eu iria pro eu iria, eu ia continuar no será, né? Eu não ia fazer o fallback de qualquer forma, porque não seria compatível.  
   
 

### 00:54:20

   
**Luiz Morais:** Então, a gente só resolve de captura e de de análise. A gente tem que forçar que é o mesmo de  
**Gustavo Akira Uekita:** Exato. Sempre,  
**Luiz Morais:** captura.  
**Gustavo Akira Uekita:** porque senão a gente vai ter aqueles problemas que a gente de compatibilidade, etc.  
**Luiz Morais:** Captura. E aqui, ã, a gente vai ter que criar essa tesca, então, para garantir. Então, são duas tescas. garantir que o forneced de análise seja,  
**Rudolfo Borges Oliveira:** Acho que você já tá comentando,  
**Luiz Morais:** na verdade,  
**Rudolfo Borges Oliveira:** na  
**Luiz Morais:** isso aí nem precisa fazer isso, né?  
**Rudolfo Borges Oliveira:** verdade.  
**Luiz Morais:** Porque já tem assim, né? Não precisa fazer nada, então, na de análise, né? Só não faz nada, né?  
**Rudolfo Borges Oliveira:** Mas a gente persiste em algum lugar o qual foi o provide da captura?  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Sim.  
**Gustavo Akira Uekita:** a gente prest na captura em si.  
**Luiz Morais:** E hoje, hoje o provário da análise, ele já segue o provedor de captura. É, segue a regra tá no flag smith que a gente tem que resolver, mas eh não é o ponto agora, né? A gente digamos que já faz isso, a gente não precisa fazer.  
   
 

### 00:55:34

   
**Luiz Morais:** Então, eh, vai enxugar isso aí, só precisa resolver o provedor de análise, o que faz com que a gente agora sim não precise mais desse carinha, nem desse carinha que for a captura. Beleza, reduziu uma era uma tesca por dois, reduzir a metade da tesca, mas ainda continuou com a tesca. tá anotado aqui. De toda forma, pessoal, pelo que eu entendi, eh, as teses continuam o mesmo enxugaram uma um algumas teses que teve uma redução e acrescentou a tesque do Mapper e acrescentou, obviamente, o relacionamento entre o Vback e esse Mapper e também o aqui o evento e esse map que tanto aqui na hora que vai enviar quanto na hora que vai consultar tem que fazer esse de para fornecedor será Único para um nível mais baixo deles, que são os os providers desse fornecedor. As tescas. Vamos ver se a gente consegue pontuar, ó. Implementar. implementar implementar modelagem e persistência que é o provide for rules que é para persistir esse objeto aqui. O Rodolfo até tinha comentado sobre postas, pelo que eu entendi, a gente vai continuar com longo, mas a gente vai ver com qual é a determinação  
**Rudolfo Borges Oliveira:** Eu  
**Luiz Morais:** com então é para persistir isso daí.  
   
 

### 00:57:10

   
**Rudolfo Borges Oliveira:** eu acho que nós temos umas não sei se tá se já tá planejando isso aí,  
**Luiz Morais:** FL  
**Rudolfo Borges Oliveira:** mas parece ser um serviço novo, né? ou a gente já tem esse serviço.  
**Luiz Morais:** Boa pergunta. A gente faz em trust essas end points aqui, ó. Provide forback realiz trust. Acho pode isso aí, porque se a gente criar um serviço novo, a gente vai ter que ter as preocupações de se ciddir a o setup arquitetural do serviço e aí vai. Só isso daí já acho que dá mais de 10 testes,  
**Rudolfo Borges Oliveira:** Tá beleza. É sobre isso mesmo.  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** Mas não tem problema fazer um trust, né? Só para saber se a gente tava pensando em criar um novo, aí teria realmente esse setup ou se a gente vai.  
**Luiz Morais:** Uhum. Bom, como isso envolve? pode envolver depois seria a mesma coisa para documentoscopia porque ele vai ser ele ele não vai olhar a regra específica, ele vai dizer se o cara tá saudável ou não, né? Aí pode fazer sentido trusto. Depois seria bom a gente até fazer um sentar depois pra gente discutir a arquitetura de trust, porque realmente tem muita coisa junto, mas já é outro fórum, né?  
   
 

### 00:58:11

   
**Rudolfo Borges Oliveira:** Tem até uma trad do Edu ali bem tá bem grande essa  
**Luiz Morais:** Eh,  
**Rudolfo Borges Oliveira:** tradar.  
**Luiz Morais:** tá em qual?  
**Rudolfo Borges Oliveira:** Putz,  
**Luiz Morais:** Tá em qual grupo mesmo?  
**Rudolfo Borges Oliveira:** eu vou tentar pegar aqui, cara. Vai, vai, segue aí que eu vou pegar aqui e compartilho com vocês.  
**Luiz Morais:** É depois se tu puder mandar, beleza? Depois, pronto, eu tô implementar essa modelagem aqui, tá falando da modelagem mesmo, do o documento, a coleção mongo, eh implementar o repositório, validações estruturais, garantir a compatibilidade, essas coisas de de classe mongo aí.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** Eh, e depois criar os end point de post, put, delete, end point de escrita e do forbacks. Você vai pegar essa essa collection aí, vai assistir, obviamente, vai fazer o p to delete. Eh, aqui só mesma coisa. garantir a consistência, validação de entrada, essas coisas, padrões aqui de criõ de ponte e aplicar métricas automáticas com o timing. Aí quem já tá, para quem não tá acostumado com 3, não sei como é que tem nos outros projetos, mas a gente colocar o timing aqui que passar uma flag, ele já vai criar a métricas automáticas do micrometer.  
   
 

### 00:59:29

   
**Luiz Morais:** A terceira tesca é criar point de consulta. A mesma coisa só get, né? separado por get aquela coisa lá. Ah, detalhe que acabei passando por cima aqui, ó. Tratamento de erro, invalidação de cash. Então, ao escrever, invalidar o cash. Ao ler, eh, priorizar a leitura no Reds. Já tem muitos end points aqui na que já fazem assim, ó. Muitos nossos tem de biometria, né? Acho que aquele ele tenta ler no Red.  
**Gustavo Akira Uekita:** Temos que  
**Luiz Morais:** Se não tiver no heads, ele Isso. Tenta ler no Red. Se não tiver no RS, ele lê no M. Depois ele manda pro RS para priorizar a letra no RS, porque isso aqui vai ser muito lido, né? A cada vez que for resolver o ele vai bater aqui. Aí a pressão seria grande no mongo se não deixar. Então eh porque aqui que vai est o trechool, por exemplo, né? Então colocar no cash para questão dessa performance aí também métricas contárias, né? Agora já falando de processamento, né? criar a classe que vai completar com a lógica principal de atualização. Essa classe aqui, classe pequena, onde ela recebe o processamento, os erros, processados erros, calculo status, se tá sem tráfico ou não.  
   
 

### 01:00:47

   
**Luiz Morais:** Ah, depois implementar um método de atualização do snapshot para realizar o processamento. Basicamente esse método ele recebe o o é chamado pelo worker e ele chama esse computer. Depois ele chama o o snapshot para desculpos para persistir. O work tá antes aqui. A gente tem que colocar antes por causa da ordem porque é essa daqui depende dessa aí. evento de persistência. Vou implementar o evento publisher, onde ele vai pegar regalar as batida de erro de processado. Eh, ele vai ser chamado nessas classes de serviço, que é onde hoje tem ponto de falha de aqui, ó. Basicamente lá se eu a tes que tá falando criar esse carinha aqui e chamar ele aqui nessas classes. Mas a gente já devia dar dando ponto, né? Que vocês acham? Dá já dando ponto ou a gente depois relê ela de novo e dá ponto? Pontuar.  
**Rudolfo Borges Oliveira:** Acho que já dá para ir pontuando, cara. Não  
**Luiz Morais:** Aí pontuando, né? Aproveitar o trabalho.  
**Rudolfo Borges Oliveira:** sei.  
**Luiz Morais:** Então vamos lá. vai criar o a collection aqui, as validações. Vocês acham que é quantos pontos?  
   
 

### 01:02:15

   
**Rudolfo Borges Oliveira:** Vocêou ferramenta não  
**Luiz Morais:** É só o GT mesmo.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Joga o Spike nele aqui. Ele já o arquivinho  
**Gustavo Akira Uekita:** cadê  
**Rudolfo Borges Oliveira:** usar lá em user account.  
**Luiz Morais:** rapidinho.  
**Rudolfo Borges Oliveira:** Deixa eu usar scrumer. Deixa eu pegar  
**Gustavo Akira Uekita:** a aqui em tro Também tinha um,  
**Rudolfo Borges Oliveira:** aqui.  
**Gustavo Akira Uekita:** mas eu esqueci o nome,  
**Rudolfo Borges Oliveira:** Acho que  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** Basicamente vai jogar esse esse códigozinho aqui, ó. O GPT joga no spike todo que eu dou um contrl A aqui, contrtrol C, joga no no coisa, ele já vai ler esse documentozinho aqui e ele vai criar classes data classeszinha. Não é data class. É é data classe com o o document lá collection e tal.  
**Rudolfo Borges Oliveira:** Então, mas aí achei até um ponto que eu tava que eu acho que que vale, acho que dá pra gente conversar depois, mas ah, eu acho que não dá para pontuar pensando nisso, porque de repente outra pessoa puxa tesque e aí principalmente em tempos de a, né, que pô, você manda o prompt,  
**Luiz Morais:** Mm.  
**Rudolfo Borges Oliveira:** de repente a Ia faz.  
   
 

### 01:03:18

   
**Rudolfo Borges Oliveira:** Então, acho que não dá para não dá para pontuar pensando nesse ponto, né? Porque necessariamente vai ser esse código que tá ali,  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** sabe? Tudo bem que você colocou ali para poder tentar desenhar um fluxo, mas necessariamente vai ser o código tá ali, então não dá para pontuar talvez pensando nisso, a gente não tem garantia de que vai ser a pessoa que vai puxar, né, a  
**Luiz Morais:** é garantia que aí a não vaiar,  
**Rudolfo Borges Oliveira:** tesquei,  
**Luiz Morais:** né? Enfim, né? Vamos fazer uma média geral, considerando até mesmo a possibilidade de intervenção manual, né?  
**Rudolfo Borges Oliveira:** eu usava, eu uso esse aqui lá, cara, no lá em Zer Count, eu esqueci.  
**Luiz Morais:** Massa,  
**Rudolfo Borges Oliveira:** É bem simpleszinho,  
**Luiz Morais:** massa.  
**Rudolfo Borges Oliveira:** mas assim também se vocês quiserem pontuar aí na na call mesmo para mim também tudo  
**Luiz Morais:** Ah,  
**Rudolfo Borges Oliveira:** bem.  
**Luiz Morais:** tu colocou a ferramenta para pontuar. Ô, mano,  
**Gustavo Akira Uekita:** Sì.  
**Rudolfo Borges Oliveira:** E  
**Luiz Morais:** tu pode mandar de novo que eu fe, clicou e fechei, abri e não tá mais aparecendo para mim.  
   
 

### 01:04:13

   
**Luiz Morais:** Ah, deixa eu ver. Ah, consegui era.  
**Rudolfo Borges Oliveira:** aqui  
**Luiz Morais:** Ô, você me perdoa, mano. Eu me equivoquei aqui. Você tá falando de pontuar o story point aqui da das tes e eu tava  
**Rudolfo Borges Oliveira:** é vocês não fazem não. Eu tô falando aqui,  
**Luiz Morais:** entendendo?  
**Rudolfo Borges Oliveira:** mas nem sei se vocês fazem, cara. Aqu lá a gente faz,  
**Luiz Morais:** Não, a gente faz, a gente faz.  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** Eu que entendi. Eu alucinei aqui.  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** Eu entendi que você tá falando de uma ferramenta para gerar collection do do mongo. Eu alucinei geral aqui.  
**Rudolfo Borges Oliveira:** Não, não,  
**Luiz Morais:** A gente tem uma que é até bem simpleszinha aqui.  
**Rudolfo Borges Oliveira:** não.  
**Gustavo Akira Uekita:** esqueci o nome.  
**Luiz Morais:** Essa daqui eu não lembro.  
**Gustavo Akira Uekita:** Eu esqueci o  
**Luiz Morais:** Ô Rodolf, se você não ligar, mano,  
**Gustavo Akira Uekita:** nome.  
**Luiz Morais:** eu pegar essa daqui que a gente tá porque ela é muito simples.  
**Rudolfo Borges Oliveira:** Não, não fala. Pode usar o que vocês quiserem aí, cara.  
   
 

### 01:04:51

   
**Luiz Morais:** Agora só ver se eu acho o favorito aqui.  
**Gustavo Akira Uekita:** Eu também vou procurar aqui no meu favorito, então que já faz um tempo que a gente não faz  
**Luiz Morais:** Ó,  
**Rudolfo Borges Oliveira:** Acho  
**Luiz Morais:** meu pai é muito possível,  
**Rudolfo Borges Oliveira:** que  
**Thiago Lobo Da Silva:** Busca, busca por pôker aí no histórico.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** também.  
**Luiz Morais:** É, deixa eu ver  
**Rudolfo Borges Oliveira:** E vocês vocês fazem o quê?  
**Luiz Morais:** se é  
**Rudolfo Borges Oliveira:** Vocês pontuam como na na qual  
**Luiz Morais:** só ali cada um dá um ponto e depois ela soma o  
**Rudolfo Borges Oliveira:** mesma?  
**Gustavo Akira Uekita:** É, é que o,  
**Luiz Morais:** geral.  
**Gustavo Akira Uekita:** é que faz um tempo que a gente não faz spikes poupados, né? Porque realmente faz um tempo que a gente não faz um spike pontuado. A gente tava tão focado em tarefas, né, que aconteceram, que a gente tem aqui adicionando tarefas soltas por um tempo, que já faz já faz quanto tempo já que a gente não faz uma um um pokerzinho em no  
**Luiz Morais:** mais de dois meses, eu acho.  
**Gustavo Akira Uekita:** mínimo.  
**Luiz Morais:** Vamos ver aqui, galera,  
**Gustavo Akira Uekita:** A última vez foi na no spike do de da Único.  
   
 

### 01:05:52

   
**Luiz Morais:** como é que faz aqui? Eh,  
**Rudolfo Borges Oliveira:** Aí você pega esse link e joga aqui pra gente no chat.  
**Luiz Morais:** e  
**Rudolfo Borges Oliveira:** link aí a gente já entra  
**Luiz Morais:** boa.  
**Rudolfo Borges Oliveira:** e é aí coloca o nome  
**Luiz Morais:** Ah, é só pontuar aqui de 0 0.5 Sim. 1 2 3  
**Rudolfo Borges Oliveira:** aí e aí você contou  
**Thiago Lobo Da Silva:** Tem um limite que vocês colocam lá em Alofio. O limite era cinco. Oito. Já tinha que quebrar a tarefa já.  
**Gustavo Akira Uekita:** Eh, nosso, a nosso limite também é o nosso limite também é cinco,  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** porque é o que é oito, oito já são duas semanas pra gente que a teria que quebrar a tarefa cinco. É cinco dias, então seria uma semana útil, né? Eh, três eram três eram três dias, dois era, dois eram um dia e um eram meio-dia.  
**Luiz Morais:** Meio-dia, né? Aqui tem até meio 0.5,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** mas não se no Gira tem 0.5 Nossa,  
**Rudolfo Borges Oliveira:** Lá a gente tava usando exatamente como tá ali,  
   
 

### 01:06:51

   
**Luiz Morais:** não.  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Eu  
**Rudolfo Borges Oliveira:** 0.5 5 meiodia 1 2 3 4 e a gente  
**Thiago Lobo Da Silva:** Aira, você entrou lá no no link?  
**Rudolfo Borges Oliveira:** quebra  
**Gustavo Akira Uekita:** tô tentando entrar, gente. Eu  
**Luiz Morais:** Vamos voltar na primeira aqui.  
**Thiago Lobo Da Silva:** Ah,  
**Gustavo Akira Uekita:** juro.  
**Luiz Morais:** Vocês vão ver meu voto não voto para ninguém.  
**Thiago Lobo Da Silva:** mas como  
**Rudolfo Borges Oliveira:** aí já induziu já.  
**Luiz Morais:** Vai  
**Thiago Lobo Da Silva:** que  
**Gustavo Akira Uekita:** Aí só só companh  
**Rudolfo Borges Oliveira:** É, não tira,  
**Luiz Morais:** induzindo.  
**Rudolfo Borges Oliveira:** tira, compartilha a outra lá do É, compartilha e a tela do confus,  
**Luiz Morais:** É verdade.  
**Rudolfo Borges Oliveira:** entendeu?  
**Luiz Morais:** Eu  
**Rudolfo Borges Oliveira:** É.  
**Luiz Morais:** vou  
**Thiago Lobo Da Silva:** é que daí a gente até ver a tarefa que tá votando.  
**Rudolfo Borges Oliveira:** Exato.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** eh vocês estão com o link da tarefa aí, né?  
**Thiago Lobo Da Silva:** A gente tá vendo do pôker ainda,  
**Luiz Morais:** Pronto. Vou colocar o link da tes aqui.  
   
 

### 01:07:34

   
**Thiago Lobo Da Silva:** tá?  
**Rudolfo Borges Oliveira:** do  
**Luiz Morais:** Eu vou mostrar os dois. Eu vou não. Ah. Já na a tarefa um.  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** Ah, rapidinho,  
**Rudolfo Borges Oliveira:** Acho que vale.  
**Luiz Morais:** ó,  
**Rudolfo Borges Oliveira:** Ah, então agora tá.  
**Luiz Morais:** reler a tarefa um e voltar a tarefa um. A tarefa um é só criar a collection lá, criar collection com essas validações, essas coisas, né? Data class lá com docum, essas coisas. E aí vamos,  
**Thiago Lobo Da Silva:** OK.  
**Luiz Morais:** depois aperta em show, né? Lá em cima.  
**Thiago Lobo Da Silva:** Isso aí é coloquei dois ali,  
**Luiz Morais:** Show.  
**Thiago Lobo Da Silva:** mas forcei a barra.  
**Luiz Morais:** Ah, aqui dá para eu ver quem  
**Thiago Lobo Da Silva:** Pode ser um.  
**Luiz Morais:** fez.  
**Thiago Lobo Da Silva:** A gente mostra o show.  
**Luiz Morais:** Show. Já mostrou, né? Já tá em show.  
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** Pronto. E aí,  
**Rudolfo Borges Oliveira:** a gente a gente aí quando você coloca show,  
**Luiz Morais:** que vocês acham aqui?  
**Thiago Lobo Da Silva:** Beleza.  
   
 

### 01:08:28

   
**Luiz Morais:** Um, dois.  
**Rudolfo Borges Oliveira:** a gente vê aqui também.  
**Luiz Morais:** A maioria pegou um, né? A gente faz na maioria.  
**Thiago Lobo Da Silva:** Ah, pode ser.  
**Luiz Morais:** Vou arredondar para dois. Achar um para não ficar editando o conteúdo  
**Thiago Lobo Da Silva:** Pode ser um. Поце Então,  
**Luiz Morais:** lá e ele bugando. Eu vou anotando aqui. Aí depois a gente eu passo pela lá. Então a tesque um ponto a tesque  
**Rudolfo Borges Oliveira:** Ah.  
**Luiz Morais:** é sobre os endrita post del post parecido. Gasta o mesmo usa a mesma collection. Eh, invalidação de cash e o micrometer. Então, daí já mais trabalho, né? Tá.  
**Thiago Lobo Da Silva:** Mas isso, isso no código já.  
**Luiz Morais:** Ó, já rodando. Ah, esteja não vai mandar pra produção, né? É,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** já enfim, tá rodando já subir sim.  
**Gustavo Akira Uekita:** considera que vai ter que fazer tanto repository quanto a parte de de ser service e como o próprio  
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** controller.  
**Luiz Morais:** Como é isso?  
   
 

### 01:09:47

   
**Luiz Morais:** O um dia é dois, né? Três pontos.  
**Gustavo Akira Uekita:** É, é dois dias, um dia é dois pontos.  
**Luiz Morais:** Três  
**Gustavo Akira Uekita:** Três dias são três pontos.  
**Luiz Morais:** contar  
**Gustavo Akira Uekita:** 5 8 duas semanas.  
**Luiz Morais:** todo mundo já botar todo mundo. Então a maioria foi três que é dois dias,  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** aqui três.  
**Gustavo Akira Uekita:** Mas assim, cara, você sempre pode defender seu ponto, tá? É assim,  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** eh,  
**Thiago Lobo Da Silva:** É sim.  
**Luiz Morais:** é três. Eu eu coloquei dois aqui,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** mas eh é aquele dois assim suado. É bom ter uma mesmo,  
**Thiago Lobo Da Silva:** Acho que três que é mais tranquilo mesmo.  
**Luiz Morais:** c\*\*\*\*\*\*. Com certeza.  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** Até porque a gente para para uma coisa ou outra. Eh, o dois aqui que é o get. O dois não, perdão. Três é o get. Só com get. Priorizar o get.  
   
 

### 01:10:48

   
**Luiz Morais:** A gente já tem uma, a gente já tem uma uma classe do HS que ela já faz tudo. Basicamente a gente pede para luz e para gravar e manda a chave e o valor para eles. Não, desculpe.  
**Thiago Lobo Da Silva:** Tem que  
**Luiz Morais:** Na verdade eu não preciso projetar essa tela aí.  
**Rudolfo Borges Oliveira:** É, é exato.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Se vocês projetar voltando na  
**Rudolfo Borges Oliveira:** Aí você precisa para deixar só aí.  
**Luiz Morais:** três. Eh, nós estamos voltando na três. Aqui deu a maioria é dois aqui,  
**Rudolfo Borges Oliveira:** Acho que pode ser dois, cara. Aí vai na maioria.  
**Luiz Morais:** mas dois ou três dois ou  
**Rudolfo Borges Oliveira:** Vai na maioria. Não,  
**Luiz Morais:** três?  
**Rudolfo Borges Oliveira:** vai na maioria.  
**Luiz Morais:** Dois,  
**Thiago Lobo Da Silva:** Да.  
**Luiz Morais:** né? Bom,  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** agora vamos para quatro. Ainda falta criar dessa implementar o snapshot computer. Essa classe aí já tem um exemplo conceitual aqui do computer. Exemplo conceitual, mas obviamente vá verificar as coisas. Vocês acham que ela votar ela?  
   
 

### 01:12:23

   
**Rudolfo Borges Oliveira:** Qual é a quatro mesmo? Então,  
**Thiago Lobo Da Silva:** Desce um pouquinho aí.  
**Rudolfo Borges Oliveira:** é  
**Luiz Morais:** Desculpe, desculpa. Quatro aqui shot computó principal da atualização.  
**Rudolfo Borges Oliveira:** aí  
**Luiz Morais:** Shot criar sua classe, né, para usar ela  
**Rudolfo Borges Oliveira:** essa aqui faz atualização,  
**Thiago Lobo Da Silva:** Mhm.  
**Rudolfo Borges Oliveira:** processos eventos faz atualização.  
**Gustavo Akira Uekita:** É de calcula,  
**Luiz Morais:** não, ela só recebe o processado e o os erros e e calcula o status.  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** É uma cálculo simples, ela vai confrontar com trch, ela recebe o recebe todos os parâmetros processado, erro aqui, ó,  
**Rudolfo Borges Oliveira:** P6 Iso.  
**Luiz Morais:** ela recebe o processado, o erro e o trolde. E aí calcula aqui e já vai gerar. Ela não vai persistir, não, é só isso daqui, só essa classe aqui mesmo. Quem vai persistir vai ser o outra tesca aqui do repositor.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** É, vai ser bem parecido com isso aqui. Talvez is aqui já sirva. Ah. Dois.  
**Gustavo Akira Uekita:** Eh, pessoal,  
**Luiz Morais:** Ah,  
   
 

### 01:13:44

   
**Gustavo Akira Uekita:** eh, era para aparecer para mim os resultados também.  
**Luiz Morais:** tá aparecendo.  
**Rudolfo Borges Oliveira:** para todo mundo.  
**Luiz Morais:** Não sei  
**Rudolfo Borges Oliveira:** É para todo  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** se  
**Gustavo Akira Uekita:** e então eu estou errado,  
**Rudolfo Borges Oliveira:** mundo.  
**Gustavo Akira Uekita:** eu não consigo ver esse resultado.  
**Luiz Morais:** não consegue ver os  
**Thiago Lobo Da Silva:** Ну  
**Gustavo Akira Uekita:** Não, não, eu só tô,  
**Luiz Morais:** outros.  
**Gustavo Akira Uekita:** na verdade, eu não consigo ver nenhum meu.  
**Rudolfo Borges Oliveira:** Bugado. Eu feiju aqui. Você voltou em  
**Luiz Morais:** Eu também.  
**Gustavo Akira Uekita:** Justo. E aqui para mim,  
**Rudolfo Borges Oliveira:** dois.  
**Luiz Morais:** Todo mundo tá menos você.  
**Gustavo Akira Uekita:** aqui para mim travou com uma votação anônima do Luís.  
**Luiz Morais:** Ih, é melhor sair e entrar de novo.  
**Rudolfo Borges Oliveira:** É.  
**Gustavo Akira Uekita:** Eu vou dar um reload aqui, gente. Já  
**Rudolfo Borges Oliveira:** Essa  
**Thiago Lobo Da Silva:** ficar dois, né?  
**Luiz Morais:** Eu não é porque eu botei o nome que estreito que eu pensava que eu tava colocando o nome da  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** vou.  
   
 

### 01:14:19

   
**Rudolfo Borges Oliveira:** do  
**Thiago Lobo Da Silva:** Da sala, né?  
**Luiz Morais:** da Eu vou ter com meu nome aqui.  
**Thiago Lobo Da Silva:** É.  
**Rudolfo Borges Oliveira:** Eu também faço isso  
**Luiz Morais:** Primeira viagem assim,  
**Rudolfo Borges Oliveira:** sempre.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** deixa eu ver se eu anotei.  
**Gustavo Akira Uekita:** Recarreguei aqui. Deu para ver.  
**Luiz Morais:** Tá aparecendo o joguinho lá do Hour,  
**Thiago Lobo Da Silva:** No.  
**Luiz Morais:** agora lembrei dele.  
**Gustavo Akira Uekita:** Jogo.  
**Luiz Morais:** O quinto é implementar o processamento de atualização. Essa aqui já tá envolvendo esse método, mas ela envolve usar outras classes. Então ficar ligado na dependência que é ela vai o método de de atualização para realizar o processamento da atualização. É, aqui não entrou em detalhes porque tem bastante regrinhas. Aí para não ficar regras em lugares duplicados é melhor olhar aqui, ó. Tem esse fluxo aqui, ó. Ela vai ler, vou fazer leitura no mongo, eh, vai calcular usando a classe que a gente fez na tesca anterior, persistir usando repositor que tá na classe mais abaixo. Na verdade, seria dependência para colocar antes. Faz essa é uma classe das classes mais complexas aqui, mais complexos.  
   
 

### 01:15:38

   
**Luiz Morais:** Aqui aqui, ó, nela. Aqui, tá aqui,  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** tá aqui.  
**Rudolfo Borges Oliveira:** Vou ter aqui.  
**Luiz Morais:** Três aí, ó. Tom a quinta três, quinta três. Sexta, eventos e persistência ah implementar o evento publisher e chamadas dele. Onde ele é chamado aqui em dois pontos, né? Aí tinha conversado no anterior para chamar só nos pontos de falha de captura e de análise, não vai controlar aquelas coisas toda de ocorrência e tal.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** Então vai ela de criar ela chamando esses dois pontos. Ele também tem um exemplo aqui, data que ele guardou muita regra. Esse daqui, ó, publisher. Esse aqui vai atualizar, lembrando de ser dois, mas esse aqui vai táar o SQS. Aqui vai var dois também vai tirar o prefix.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** E vai chamar nessas classes aqui. Já tá o ponto aqui. É exatamente assim que tem lá, ó. Provide finish capture é só envolver num enquete e chamar aqui também no work.  
**Gustavo Akira Uekita:** Hum. É,  
**Luiz Morais:** criar essa casa e chamar ele aqui.  
**Gustavo Akira Uekita:** nessa  
   
 

### 01:17:12

   
**Luiz Morais:** A filha falou alguma  
**Rudolfo Borges Oliveira:** О.  
**Gustavo Akira Uekita:** eh,  
**Luiz Morais:** coisa  
**Gustavo Akira Uekita:** essa tarefa também tá englobando criar a parte da fila stage próp.  
**Luiz Morais:** naturalmente. É verdade.  
**Rudolfo Borges Oliveira:** M.  
**Gustavo Akira Uekita:** É só para deixar bem claro pro pessoal,  
**Luiz Morais:** Verdade.  
**Gustavo Akira Uekita:** né? Tipo,  
**Luiz Morais:** É, ele vai mandar para fila.  
**Gustavo Akira Uekita:** publish.  
**Luiz Morais:** Tá subentendido aqui, mas é bom. Eu vou até colocar aqui ficar  
**Gustavo Akira Uekita:** Ah, não, é só para deixar claro na hora da votação,  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** mas tipo,  
**Luiz Morais:** mais.  
**Gustavo Akira Uekita:** fica bem claro que é para adicionar também os eventos DC lá e fazer tudo certinho.  
**Rudolfo Borges Oliveira:** É,  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** eu acho até que como sugestão assim que eu tô sentindo, pelo menos, não sei se é tem percepção, mas talvez no próximo a gente refinar por por fluxo, por lógica, sabe? Não não necessariamente por código, porque da gente tá criando tesque direcionando ao código, criar classe, criar classe e talvez essa classe não exista ou não exista dessa forma.  
   
 

### 01:18:07

   
**Rudolfo Borges Oliveira:** Eu for pegar para implementar, talvez tenha uma visão diferente, sabe? Pronto, criar SQS seria uma tesque, sabe? Eh, conectar, criar consumidor de SQS seria outra tesque,  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** que acho que fica um pouco mais agnóstico e quem pega ali tem liberdade de implementar do jeito que achar que faz sentido,  
**Luiz Morais:** É, é,  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** o consumidor tá separado aqui o publicador, mas realmente a fila não tá nenhuma tesca. Aí no caso para publicar já tem que ter essa tesca, né? Vai ter que  
**Rudolfo Borges Oliveira:** Por exemplo, criar criar a fila, poderia ser uma tesque separada ali porque dá para fazer separado,  
**Luiz Morais:** ser  
**Rudolfo Borges Oliveira:** né? Então a gente teria entregas menores também, não necessariamente voltado pra classe, mas sim pro fluxo, né?  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** Implementar a lógica de decisão de  
**Luiz Morais:** É bom porque depois de criar a fila,  
**Rudolfo Borges Oliveira:** provider.  
**Luiz Morais:** você já pode criar a tesca de ler e a de e a de publicar juntos, né? Simultâneos. Você acha interessante a gente criar essa tesquec aí?  
**Rudolfo Borges Oliveira:** Oi, entendi.  
   
 

### 01:19:02

   
**Luiz Morais:** Vocês acham interessante a gente criar uma tesque nova para criar a fila? Porque aí cria uma fila pode fazer em paralelo tanto pub quanto work, né?  
**Rudolfo Borges Oliveira:** Eu acho que faz sentido ter uma técnica criar fila.  
**Luiz Morais:** Já tem a fila não.  
**Rudolfo Borges Oliveira:** Acho que faz.  
**Luiz Morais:** Tescas. Então são duas tescas.  
**Rudolfo Borges Oliveira:** Quanto menor ali, melhor, né? Que eu tava falando assim,  
**Luiz Morais:** Ла.  
**Rudolfo Borges Oliveira:** tipo, por exemplo, a, não sei se tem alguma classe ali que envolve a regra de decisão ali do do provider, né? Tipo, se criar uma tese que não cria assim,  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** ah, criar a classe provide decision, não sei, sabe? Mas criar a regra e implementar a regra de decisão de provider, sabe?  
**Thiago Lobo Da Silva:** É, fica como história mesmo  
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** É, esse é do MP,  
**Rudolfo Borges Oliveira:** fica como história.  
**Luiz Morais:** é da T que a gente vai criar.  
**Thiago Lobo Da Silva:** No.  
**Luiz Morais:** É aquele que falou para  
**Rudolfo Borges Oliveira:** Não, mas não é nem sobre não é esse ponto, né?  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** Tipo,  
**Luiz Morais:** mim  
   
 

### 01:19:50

   
**Rudolfo Borges Oliveira:** não não ligada a tesque ao à classe, ao código, sabe? Ligar a a tesque ao processo, né? A uma lógica de negócio.  
**Luiz Morais:** um pouco mais.  
**Rudolfo Borges Oliveira:** Isso é uma lógica de negócio, sabe? Ou um criação de um de de algum componente de infraestrutura.  
**Luiz Morais:** Uhum.  
**Rudolfo Borges Oliveira:** Aí faz sentido. Eu, por exemplo, esse exemplo do provider, que é a regra de decisão de provider. Se a pessoa vai criar uma classe, 10 classes, aí fica fica a critério de quem vai desenvolver, sabe? Liberdade de quem tá desenvolvendo. O importante é que faça, implemente a regra de decisão de de provider, né?  
**Luiz Morais:** mais alto nível,  
**Rudolfo Borges Oliveira:** Exata.  
**Luiz Morais:** entendeu?  
**Rudolfo Borges Oliveira:** Mas  
**Thiago Lobo Da Silva:** O que eu que eu acho legal, eh, poderias, por exemplo,  
**Gustavo Akira Uekita:** Yeah.  
**Thiago Lobo Da Silva:** deixar agnóstico mesmo, né, como Rodolfo falou, é, implementar uma fila e aí talvez na dentro da tesquec, dentro da história, né, você colocar como sugestão, tipo, o link do GitHub de uma de uma classe parecida, né, dentro, mas dentro da história.  
   
 

### 01:20:55

   
**Thiago Lobo Da Silva:** Eu vi que até tem a gente tem uns um layout lá,  
**Luiz Morais:** Uhum.  
**Thiago Lobo Da Silva:** né?  
**Rudolfo Borges Oliveira:** S  
**Thiago Lobo Da Silva:** Aí dá até para criar mais uma na próxima pode ser assim  
**Luiz Morais:** Uhum. Boa.  
**Thiago Lobo Da Silva:** já.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Esse de da fila vamos botar nele. Já aqui  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** aparecer  
**Thiago Lobo Da Silva:** Pode ser um, viu? Tranquilo.  
**Luiz Morais:** que é implementar o publisher. que vai usar essa fila, vai mandar coisas para essa fila aí. botar nele.  
**Thiago Lobo Da Silva:** Aqui ainda conseguiu votar.  
**Luiz Morais:** Falta aqui. Mostra aqui.  
**Gustavo Akira Uekita:** Ah.  
**Rudolfo Borges Oliveira:** Tá pensando aí,  
**Luiz Morais:** dois todo mundo seis dois  
**Gustavo Akira Uekita:** Gente, eu jurava que eu já tinha eu já tinha votado.  
**Luiz Morais:** pontos  
**Thiago Lobo Da Silva:** De boa.  
**Gustavo Akira Uekita:** Sabe aquela hora que você fala assim: "Não, já cliquei, gente".  
**Luiz Morais:** A7 A7 é  
**Thiago Lobo Da Silva:** Tranquilo. Oh.  
**Luiz Morais:** implementar o repository para que é a leitura e persistência no R, né?  
   
 

### 01:22:45

   
**Luiz Morais:** Vamos ver se tocou quatro aqui, viu? Eh, essa daqui ela faz bastante coisa. Ela tem que controlar com essas chaves, fazer o registro, fazer a leitura por índices eh separados. E ela tem no fluxo aqui até dá uma, não tô compartilhando não, né? Até mostra lá, tem algumas coisas tanto para persistir quanto para ler. E é interessante que toda a lógica de consulta, toda essa complexidade de armazenar por índice seja, fique tudo dentro dessa classe para que ela só retorne o processed e o status. Quando alguém disser assim, ó, get snapshot, aí ela retornar dizendo qual, quantos foram processadas e quantos teve naquele pro Rider aí. Vou falar mão  
**Rudolfo Borges Oliveira:** Só uma dúvida aí, a gente já tem editado,  
**Thiago Lobo Da Silva:** M.  
**Rudolfo Borges Oliveira:** stage, produção, tudo  
**Luiz Morais:** e já provisionado, tanto provisionado quanto a gente tem um um façade top das galáxias,  
**Rudolfo Borges Oliveira:** certinho.  
**Luiz Morais:** que a gente não precisa e manipular R templates, nada dessas coisas. A gente basicamente manda para ler e para gravar,  
**Rudolfo Borges Oliveira:** Certo. Tá beleza.  
**Luiz Morais:** só que ainda não trabalha com esses índices, janelas de lesão, essas coisas.  
   
 

### 01:24:01

   
**Luiz Morais:** Então, pode ser necessário, eh, não tá falando aqui, mas pode ser necessário ir lá nesse façade e criar novos métodos para trabalhar com essa janela deslizante, consulta por índices, eh, para que, eh, o façade continue,  
**Rudolfo Borges Oliveira:** Beleza.  
**Luiz Morais:** obviamente, ocultando a complexidade e esse reposite aqui, na verdade, chama o façade e o façade faça todas essas coisas que tm a ver com a manipulação do RX. S agora isso aqui é um pouquinho complexo para poder precisar mexer nesse passag aí votar na sete, né? coisa do outro mundo que nossa, ele tem já lock distribuído, um monte de coisa lá que já tem. Agora esse índice aí eu tenho certeza que ele não tem, né? Três, né? 7 3 conferência tr conferir 7 3 7 agora  
**Thiago Lobo Da Silva:** 33  
**Luiz Morais:** oit é o worker que vai receber os eventos possuir os eventos além de escutar a fila, ele vai delegar a a peça extensão para esse imposito que acabamos de falar e vai acionar o o a atualização do snapshot e falando na na 5 aqui para calcular escuta evento,  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** faz a consulta,  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** pede para atualizar, depois persiste atualizar.  
   
 

### 01:25:55

   
**Luiz Morais:** Ele é vai ser algo pequenininho que ele vai basicamente que é um caso de uso, mas para testar ele, acho que o esforço de teste aqui vai ser botar dois aqui, né? Ali é dois, né? Alguém quer comentar o  
**Rudolfo Borges Oliveira:** Acho que Pode seguir,  
**Luiz Morais:** três?  
**Rudolfo Borges Oliveira:** cara. Acho que eu não vou nem argumentar porque também não sei se eu enquanto eu vou puxar disso aí. Então segue com estimativa de vocês é que faz mais sentido.  
**Luiz Morais:** O problema de você um argento muito bom,  
**Rudolfo Borges Oliveira:** Não, não é problema vocês não. Problema nosso, pô. Problema nosso.  
**Luiz Morais:** um argumento.  
**Gustavo Akira Uekita:** Problema é nosso,  
**Rudolfo Borges Oliveira:** É que é problema nosso,  
**Luiz Morais:** Bom,  
**Gustavo Akira Uekita:** amigo.  
**Rudolfo Borges Oliveira:** só que eu não sei o quanto eu vou conseguir puxar, né? Então não faz sentido pontuar se eu não vou se eu não vou puxar,  
**Luiz Morais:** tô ligado, tô ligado.  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** São 8  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** Botar tudo 0.5 aqui e aí put sacanagem.  
**Luiz Morais:** 119  
**Rudolfo Borges Oliveira:** Vou puxar nada.  
   
 

### 01:26:51

   
**Gustavo Akira Uekita:** Aí é sacanagem.  
**Luiz Morais:** tiver atrasando,  
**Rudolfo Borges Oliveira:** É exato.  
**Luiz Morais:** Rod.  
**Rudolfo Borges Oliveira:** Assim, pô,  
**Thiago Lobo Da Silva:** О.  
**Rudolfo Borges Oliveira:** não é culpa minha não, pô. Eu falei que eu tava puxando as coisas de  
**Luiz Morais:** Ai rateamento de fallback.  
**Rudolfo Borges Oliveira:** sacanagem, né?  
**Luiz Morais:** Lembrando que não vai ter mais o analiz, só o captura. Analise vai sempre continuar como é hoje, seguindo da captura. Eh, a gente pode tentar perguntar, Henrique ser essa questão de controlar, fazer seguir agora, se eu não me engano, o já tava falando na dele hoje que o Gabriel ia fazer algo nesse sentido, né,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** da captura seguiu da da nada.  
**Gustavo Akira Uekita:** não, na verdade o de hoje o Gabriel tá fazendo uma parte de o começou com Provider X, vai até o com Provider X até o final. Então, tipo, ah, quando a gente tá fazendo teste da B, a gente quer a capacidade de, por exemplo, começou na serase, termina na serasa começou na único, termina na único, para ter valores mais  
**Luiz Morais:** Enfim, isso não é desse contexto.  
**Gustavo Akira Uekita:** exatos.  
**Luiz Morais:** Então é isso considerando que não vai ter controlar análise, vai ser controlar só de captura.  
   
 

### 01:28:03

   
**Luiz Morais:** Eh, conforme o fluxo, rapidinho aqui o fluxo. Esse fluxo aqui é um fluxo um pouquinho complexo, apesar da gente ter simplificado e mas ainda vai para todos os passos existirem. Só que ao invés de chamar ou o outro, vai chamar sempre esse. Se mantém. Lembrando aqui atualizar, tá? Notada aqui que a gente vai chamar, considerar aquele mapper lá e a ter que converter, por exemplo, serasa para cerasa operou. Cerasa perapé, etc. Para o que é que tem que ser devolvido e o provável não precisa não deve conhecer. Então é um aqui um de regrinhas aqui. P9 aplicar logs sobre logs. Basicamente aplicar uma linha de código mais tranquilo. Pronto. Bora volar nela. Essa FBC agora o teste de FBC mais complicado testar isso aí. Opa, todo três 9 3 9 3 agora 10 implementar método de resolução de providers não vai ter o de análise mais uma vez só de captura.  
**Gustavo Akira Uekita:** Да.  
**Luiz Morais:** Mas o fluxo é o mesmo. Substituindo a chamada direto ao flag sm. Hoje onde chama direto get cap provide provet analiz não chamar esse carinha  
   
 

### 01:29:42

   
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** aqui. E seguindo aquele mesmo fluxo. Lembrando que o fluxo tá aqui 6 se aqui é fallck e aqui é de resolver. Fack é dependência desse voltar rapidinho. Tem dois fluxos agora. Então falando desse fluxo aqui, esse vai ser mais simples porque quer dizer tanto, né? Ele vai chamar esse carinha aqui, aquela questão de controlar a regra de de serasa para serasa não sei qu vai ser nesse daqui. Esse daqui basicamente l no flag smmi, não recebe já do flag smmi, ele já tem um código aqui, é uma é um método de chama, já tá pronto. Ele vai chamar o reposito, que já deve estar pronto também. continuar fazer essas regrinhas aqui e chamar o o complexidade um pouco menor do que o outro, mas ainda tem que fazer os testes. Vamos para dar 10. Tá  
**Gustavo Akira Uekita:** Pode ser dois.  
**Luiz Morais:** 2 2 3 dois é três  
**Gustavo Akira Uekita:** Eu tava em dúvida de dois, três. Eh, pode ser  
**Luiz Morais:** não,  
**Gustavo Akira Uekita:** dois.  
**Luiz Morais:** 10. Agora cri, já coloquei aqui para criar aquela da fila que é um ponto.  
   
 

### 01:31:18

   
**Luiz Morais:** Agora falta do mapper incluir aqui. Lembrando que o maper já falei de falar aqui já quase repetitivo, mas eh começa pra gente estimar ela. Ela se vai receber, a gente precisa definir o conceito, né? fornecedor serasa e um fornecedor e provider significa a mesma coisa. Mas então quando fala fornecedor, por exemplo, serasa e Serasa tem provedores de captura, eh, comoaza, pirou, serasa treb, serasa outro lá. E aí, como o orquestrador não vai conhecer esses detalhes, ele precisa ficar sempre perguntando a esse mer, ah, eu quero um provedor de captura do da Cirasa. Aí ele vai devolver e ele vai responder para quem tá pedindo para ele resolver o provider. A regra não vai estar nele, mas vai passar por ele, vai chamar o domingo de trust para dizer isso. Daí é uma classe não é essas regrins. Vocês acham que é fácil? Opa, não começou a voltar aqui, não. Tá todo mundo assist, né? Vou deletar deletar. redonda para dois, né?  
**Rudolfo Borges Oliveira:** Pode  
**Thiago Lobo Da Silva:** Beleza.  
**Rudolfo Borges Oliveira:** ir.  
**Luiz Morais:** Dois pontos.  
   
 

### 01:33:15

   
**Luiz Morais:** Então, deixa eu compartilhar aqui com vocês. Você vai copiar vai copiar aqui.  
**Rudolfo Borges Oliveira:** M.  
**Luiz Morais:** A fila ficou um ponto, mas o metro só 2.3. três. As outros testes vai dar 1 a 10. 3 mais um quatro  
**Rudolfo Borges Oliveira:** Ne.  
**Thiago Lobo Da Silva:** 22, né? 25 no total.  
**Gustavo Akira Uekita:** e atualizar a documentação, a gente vai pontuar.  
**Luiz Morais:** 20 25 vocês falaram  
**Thiago Lobo Da Silva:** Não,  
**Luiz Morais:** 6  
**Thiago Lobo Da Silva:** tranquilo. É 26. 26.  
**Luiz Morais:** 26, né?  
**Thiago Lobo Da Silva:** Всё.  
**Luiz Morais:** 26 pontos. Beleza, né? Vou anotar, deixar as testes prontas e a gente marcar para fazer a última local, né?  
**Gustavo Akira Uekita:** OK.  
**Luiz Morais:** Deixa eu aqui.  
**Gustavo Akira Uekita:** É, a gente a gente voltou a 11 só para  
**Luiz Morais:** Ah, seis pontos.  
**Gustavo Akira Uekita:** saber,  
**Luiz Morais:** É quanto aí?  
**Gustavo Akira Uekita:** 26 pontos a gente considerar  
**Thiago Lobo Da Silva:** Mas tem, tá contando,  
**Gustavo Akira Uekita:** aqui  
**Thiago Lobo Da Silva:** tá contando o criar fila e o criar mapper fornecedor ali que aí acho que tá mais 26. É, ó.  
   
 

### 01:35:21

   
**Gustavo Akira Uekita:** 2  
**Thiago Lobo Da Silva:** 1 4 6 8  
**Luiz Morais:** Não, já, já tá somando por  
**Thiago Lobo Da Silva:** 11  
**Luiz Morais:** cima.  
**Thiago Lobo Da Silva:** 21  
**Luiz Morais:** Já somou já  
**Thiago Lobo Da Silva:** 22. Ah, tá certo. Tá certo. 26.  
**Luiz Morais:** é 23 embaixo ou mais 23 em cima?  
**Thiago Lobo Da Silva:** É isso mesmo. Isso mesmo.  
**Gustavo Akira Uekita:** 26.  
**Thiago Lobo Da Silva:** 26  
**Gustavo Akira Uekita:** cancelando que do  
**Thiago Lobo Da Silva:** di por 3.  
**Luiz Morais:** 3.  
**Thiago Lobo Da Silva:** Aí Да.  
**Gustavo Akira Uekita:** vai dar 8 24 8 V 24,6  
**Thiago Lobo Da Silva:** É, se a gente se a gente pegar 27, pegar, vamos pegar nove pontos. Nove pontos, um pouquinho mais de uma semana e meia, talvez semana e meia, duas semanas.  
**Luiz Morais:** É semana.  
**Thiago Lobo Da Silva:** Uma semana e meia, uma semana e dois dias, né?  
**Luiz Morais:** E agora a gente não pode considerar a gente nós como full. Ele sempre deixar no tempo da gente para fazer novos  
**Thiago Lobo Da Silva:** Угуm.  
   
 

### 01:36:35

   
**Luiz Morais:** spikes, eh, olhar o sniper, né? considerado tipo uns 75% seria 2 mesmo.  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Ah, também pensar que nem tudo é nem tudo dá para fazer em paralelo. Vai ter vai ter questões que vão ser bloqueantes  
**Luiz Morais:** Tem muita coisa  
**Gustavo Akira Uekita:** também.  
**Luiz Morais:** Что?  
**Gustavo Akira Uekita:** Eh, a gente costuma estimar eh nos pontos, né? Ah, estimativa de uma pessoa e da equipe também. Então, de uma pessoa daí é 26 pontos seguidos.  
**Thiago Lobo Da Silva:** Dá um mês no negócio, cada um ponto é um dia, né?  
**Gustavo Akira Uekita:** É praticamente um mês.  
**Luiz Morais:** É dois pontos no dia.  
**Gustavo Akira Uekita:** Ah, na verdade, é dois pontos.  
**Thiago Lobo Da Silva:** Ah, tá.  
**Luiz Morais:** dia seria 13  
**Thiago Lobo Da Silva:** Dois pontos um dia, não é?  
**Luiz Morais:** dias  
**Gustavo Akira Uekita:** São 13 dias úteis, né? Então seriam é duas semanas e  
**Thiago Lobo Da Silva:** Duas semanas e meio.  
**Luiz Morais:** mandos e me de uma de uma  
**Gustavo Akira Uekita:** meia.  
**Luiz Morais:** pessoa.  
   
 

### 01:38:09

   
**Luiz Morais:** Beleza. B enxugada boa. tudo lá e demorou mais uma vez.  
**Gustavo Akira Uekita:** Tomara que a gente não tenha que parar para testar nada nesse meio tempo.  
**Luiz Morais:** É, a gente tem que uma coisa ser na verdade uns 70% porque para uma coisa, o único único voltou, lançou, não sei o quê.  
**Gustavo Akira Uekita:** Tecnicamente isso vai cô hoje em  
**Luiz Morais:** É. Alguma pessoa tem que fazer um spike de uma coisa nova.  
**Gustavo Akira Uekita:** dia.  
**Luiz Morais:** O o custom tabs da único, vocês vai ter que fazer não sei o quê.  
**Gustavo Akira Uekita:** É.  
**Rudolfo Borges Oliveira:** tá seguindo o concurso no TS.  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** que eu perdi esse  
**Gustavo Akira Uekita:** tá. Eh,  
**Rudolfo Borges Oliveira:** acontecer.  
**Gustavo Akira Uekita:** o que que acontece? Eu já terminei spite, eu coloquei as atividades lá. A única questão é que como não é algo urgente, né, mais que o único falou que não é necessário, eh, que não é obrigatório,  
**Rudolfo Borges Oliveira:** Sì.  
**Gustavo Akira Uekita:** eh, o Henrique, eu tava conversando com o Henrique, seria outro momento pra gente terminar a primeira orquestração e depois fazer isso.  
   
 

### 01:39:37

   
**Rudolfo Borges Oliveira:** É, cara, eu participei de uma reunião com o pessoal da Única e eles disseram conta de uma sacanagem aqui. Bem abertamente mesmo, porque não existe nenhuma dependência, cara. Roda nov. O problema é que eles possuem um produto de autenticação, não esqueci o nome, como chama esse produto, mas eh você autentica ali com face mesmo de celular ou a biometria do seu celular, eles pegam o okey, gravam e na próxima você consegue autenticar usando só o appy sem fazer biometria.  
**Gustavo Akira Uekita:** Mm.  
**Rudolfo Borges Oliveira:** Só que eles compartilham esse webky com todo mundo.  
**Luiz Morais:** Ah.  
**Rudolfo Borges Oliveira:** É peskin, na verdade, eles compartilham esse PES K com todo mundo. Então, por exemplo, quear Único, seja cliente ali do, então seja cliente da Único, então todo usuário do Itaú que logar ali passando pelo pelo processo da Único vai gerar um PS e que vai ser vai poder ser reaproveitada com acreditas. É interessante.  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** É interessante do ponto de vista de econômico e facilidade o usuário, que ele não precisa fazer mais o processo de reconhecimento facial, ele só joga com face dele ou com biometria e ele passa sendo que ele já fez esse processo lá no Itaú em algum momento,  
   
 

### 01:40:50

   
**Luiz Morais:** C sa não,  
**Rudolfo Borges Oliveira:** sabe?  
**Luiz Morais:** né? Como? Por exemplo, você faz login com Google.  
**Rudolfo Borges Oliveira:** É um single sa.  
**Luiz Morais:** Se você tiver logado com o Google, você entra nos outros sites que pede o Google.  
**Rudolfo Borges Oliveira:** Exatamente. Eles, você faz o processo de reconhecimento ali, né, de geometria, aí em algum momento eles capturam esse pés aqui, gravam, associam o teu usuário, um usuário único que vai ser compartilhado com todos os clientes da Único e talvez até por isso o nome seja  
**Luiz Morais:** He.  
**Rudolfo Borges Oliveira:** único. E aí você consegue reaproveitar depois na Creditas ou tal consegue reaproveitar alguém da Creditas que tenha feito aqui inicialmente. é bem interessante, só que só roda no custom tabs.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** E eu fui trollado,  
**Rudolfo Borges Oliveira:** E aí eles meio que direcionaram a gente para poder fazer essa migração  
**Gustavo Akira Uekita:** então  
**Rudolfo Borges Oliveira:** pro custom tabs para poder vender o  
**Gustavo Akira Uekita:** nossa,  
**Rudolfo Borges Oliveira:** produto.  
**Gustavo Akira Uekita:** eu e lá ela escrevendo assim, não pode ser web viw. Eu eu imagino porque se  
**Rudolfo Borges Oliveira:** Cara, o Henrique ficou p\*\*\* nessa call, velho.  
   
 

### 01:41:47

   
**Rudolfo Borges Oliveira:** É,  
**Gustavo Akira Uekita:** fosse eu lá eu também estaria  
**Rudolfo Borges Oliveira:** eu não vi o resultado porque eu saí pr pra daily de user account, mas tipo,  
**Gustavo Akira Uekita:** maluco.  
**Rudolfo Borges Oliveira:** até o momento que eu estive, o Henrique tava muito p\*\*\*, ele foi bem claro assim, pô, vocês direcionaram a gente para fazer um estudo? Eu peguei uma pessoa do time, deixei focada nisso e na verdade não tem nenhum tipo de de limitação na web  
**Gustavo Akira Uekita:** Independência.  
**Rudolfo Borges Oliveira:** viw.  
**Gustavo Akira Uekita:** Nossa senhora, cara. Que isso, pô? Essa essa é como fala,  
**Rudolfo Borges Oliveira:** M.  
**Gustavo Akira Uekita:** né? Nenhum fornecedor é perfeito, mas gostam de sacanear minha cara também. Não é  
**Rudolfo Borges Oliveira:** Pois é, né?  
**Gustavo Akira Uekita:** possível.  
**Rudolfo Borges Oliveira:** Mas eu fiquei sabendo aí que a único é bem complicado nesse sentido, sabe? de eh talvez o SDK seja melhor, talvez a a curácia ali do do modelo seja melhor, mas do processo seja melhor,  
**Gustavo Akira Uekita:** Uma  
**Rudolfo Borges Oliveira:** mas nos partidores parece que é bem chatinha também  
**Gustavo Akira Uekita:** coisa que eu acho que eu nunca vou poder reclamar do Serasa.  
   
 

### 01:42:43

   
**Gustavo Akira Uekita:** O Serasa pelo eles gostam de sacanear a gente pá e tals, mas assim nunca trataram, nunca mentiram tão na cara dele assim não, tá?  
**Rudolfo Borges Oliveira:** Pois é,  
**Gustavo Akira Uekita:** É, ele sempre fala para nós,  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** nós não sabe o que tá acontecendo.  
**Luiz Morais:** Eles Eles omitiram aí,  
**Gustavo Akira Uekita:** Eles admitem a  
**Luiz Morais:** omitiram até começaram.  
**Gustavo Akira Uekita:** top.  
**Luiz Morais:** Mentira,  
**Rudolfo Borges Oliveira:** Então, tiram e eu acho que se o Henrique não questionasse,  
**Gustavo Akira Uekita:** Aham.  
**Rudolfo Borges Oliveira:** eu acho que o Henrique sacou, sabe?  
**Luiz Morais:** começou.  
**Rudolfo Borges Oliveira:** O Henrique sacou e aí se ele não questionasse acho que ficaria por isso mesmo. Eles nem falar eles só eles tudo bem que eles foram pelo menos foram honestos no momento de assumir, né, a a de fato que não tinha nenhum tipo de limitação nov e que de e que o produto que eles estavam oferecendo pra gente dependia da questão ts. Eles foram honestos nesse sentido, mas eu acho que eles não iam falar, sabe?  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** Só falaram porque o Henrique sacou e me questionou.  
   
 

### 01:43:36

   
**Gustavo Akira Uekita:** É bicho,  
**Luiz Morais:** Ninguém perfeito,  
**Gustavo Akira Uekita:** eu eu tô com uma Ainda bem que eu  
**Luiz Morais:** né? Serasa a gente pensando que era melhor do que o Serasa.  
**Gustavo Akira Uekita:** que é.  
**Rudolfo Borges Oliveira:** Pois é, né?  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Ver.  
**Gustavo Akira Uekita:** cara, é como se fala, a gente não espera nada do fornecedor. A gente só, a gente só espera que eles funcionem, porque se eu se eu esperar que eles tenham proatividade resolvendo os problemas, eu acho que eles não vão ter  
**Rudolfo Borges Oliveira:** É, eles estão oferecendo,  
**Gustavo Akira Uekita:** não.  
**Rudolfo Borges Oliveira:** é up time de 98%, né? Putz, ninguém faz isso, cara.  
**Luiz Morais:** Cir é quanto?  
**Rudolfo Borges Oliveira:** Todo mundo é 99.  
**Luiz Morais:** Ciraz é é 99.  
**Rudolfo Borges Oliveira:** 99,99 49. Aí depende muito do Mas 98 é sacanagem. 98.  
**Luiz Morais:** Agora o Serasa não entrega  
**Gustavo Akira Uekita:** em 98 é será 90 não não não.  
**Luiz Morais:** 99,99.  
**Gustavo Akira Uekita:** Pelo menos no contrato eles falaram 99.999 eu acho.  
   
 

### 01:44:29

   
**Gustavo Akira Uekita:** Alguma coisa nesse sentido.  
**Rudolfo Borges Oliveira:** três novos,  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Agora 98 direto no contrato assim na cara  
**Luiz Morais:** contrato não tem como não.  
**Gustavo Akira Uekita:** dura.  
**Rudolfo Borges Oliveira:** Não, tudo bem você não ficar, mas se você não fica,  
**Gustavo Akira Uekita:** É.  
**Rudolfo Borges Oliveira:** tem multa. Então a acreditas tem condições de de eh cobrar descobrar ali um  
**Gustavo Akira Uekita:** de judicialmente,  
**Rudolfo Borges Oliveira:** tipo de desconto por conta do da disponibilidade. Agora colocar no contrato 98 isso aí ninguém faz,  
**Gustavo Akira Uekita:** ninguém ninguém assina contrato assim,  
**Rudolfo Borges Oliveira:** cara.  
**Gustavo Akira Uekita:** porque, pô, up time hoje em dia é mínimo,  
**Rudolfo Borges Oliveira:** Sim.  
**Luiz Morais:** É o padrão isso daí, tá?  
**Gustavo Akira Uekita:** é o mínimo que você faz,  
**Luiz Morais:** 999.  
**Rudolfo Borges Oliveira:** É exato.  
**Gustavo Akira Uekita:** não é como se fosse exclusividade que  
**Rudolfo Borges Oliveira:** Aí sim. Não é uma coisa que tá que surgiu hoje aqui entre Único e Creditos.  
**Gustavo Akira Uekita:** Alguém  
**Rudolfo Borges Oliveira:** Não, pô. Isso é padrado.  
   
 

### 01:45:17

   
**Rudolfo Borges Oliveira:** Mas tá aí, tá tá rolando esses os bastidores aí.  
**Gustavo Akira Uekita:** não  
**Luiz Morais:** 2% aceitar 2%  
**Rudolfo Borges Oliveira:** Tá rolando.  
**Luiz Morais:** aqui.  
**Rudolfo Borges Oliveira:** Acho que são 14 horas, né? Ela acho que a única pode ficar 14 horas indisponível. Putz, não faz sentido.  
**Gustavo Akira Uekita:** sim,  
**Luiz Morais:** Aí você não escolhe os horários de pico.  
**Rudolfo Borges Oliveira:** É 14 horas.  
**Gustavo Akira Uekita:** 14 horas pode falar assim duas semanas que eu vou no horário de pica,  
**Luiz Morais:** acesso aí.  
**Gustavo Akira Uekita:** eu vou morrer.  
**Rudolfo Borges Oliveira:** Sim,  
**Gustavo Akira Uekita:** Eu posso escolher uma hora por dia durante duas  
**Rudolfo Borges Oliveira:** exatamente.  
**Gustavo Akira Uekita:** semanas para ela falar assim: "Não quero".  
**Rudolfo Borges Oliveira:** É, não vou, tô indisponível aqui. Se vire aí, faça,  
**Gustavo Akira Uekita:** Desliguei o servidor.  
**Rudolfo Borges Oliveira:** faça você mesmo a sua biometria que eu não tô nem com você.  
**Luiz Morais:** Essa vai um contrato,  
**Gustavo Akira Uekita:** Abra, construa seu próprio  
**Luiz Morais:** um contrato se der dois erros aqui,  
**Rudolfo Borges Oliveira:** É.  
**Gustavo Akira Uekita:** SDK.  
   
 

### 01:45:59

   
**Luiz Morais:** for for acionar o o SL o contrato. Dois erros em alto, professor.  
**Gustavo Akira Uekita:** Nossa\!  
**Luiz Morais:** Tá, é um prejuízo grande para por esse  
**Rudolfo Borges Oliveira:** Sim,  
**Luiz Morais:** danão.  
**Rudolfo Borges Oliveira:** eu acho até que pelo que a Analu comentou comigo,  
**Gustavo Akira Uekita:** Eh  
**Rudolfo Borges Oliveira:** acho que uma acho que uma hora de benefícios, acho que é 1 milhão. Isso que perde. É a grana é boa também. O benefício também tá tá aquecendo bastante aí.  
**Gustavo Akira Uekita:** eu lembro da última vez que o Seras saiu do ar, literalmente a gente ficou umas, eu acho que umas 2 horas meia, 2 horas meia tr pessoal de benefício tava maluco. Eu tava assim, gente, eu não posso fazer nada. Eu eu abri um BOP e é isso que eu posso fazer por vocês. Mas p Mas assim, eu já vi os gráficos de lá no lá na Atena tem os gráficos de originação. Cara, é uns números que eu falo assim, não sei ler, não tenho conhecimento matemático para ler isso.  
**Rudolfo Borges Oliveira:** Pois certo. Bom, mas é isso aí.  
**Luiz Morais:** Pessoal, rapidinho.  
**Rudolfo Borges Oliveira:** Fica para outro dia, né?  
**Luiz Morais:** É isso, pessoal. Rapidinho.  
**Rudolfo Borges Oliveira:** Eh,  
**Luiz Morais:** Essa a gente, na verdade, isso acontece é da documentação aqui.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** A conta errada melhor a música  
**Rudolfo Borges Oliveira:** a gente saiu, talvez fosse melhor ter outro momento por causa do Thaago,  
**Luiz Morais:** aqui.  
**Rudolfo Borges Oliveira:** né? Acho que não seria muito justo a gente ponto sem ele.  
**Gustavo Akira Uekita:** Eh, também para isso.  
**Luiz Morais:** É próxima então na cal com Henrique.  
**Rudolfo Borges Oliveira:** É, é.  
**Gustavo Akira Uekita:** Ou a gente faz assim também.  
**Rudolfo Borges Oliveira:** Ou eu ou faz assim que é pode ser, né?  
**Gustavo Akira Uekita:** É uma tarefa só.  
   
 

### A transcrição foi encerrada após 01:47:53

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Anotações  

 6 de out. de 2025

## Foundation Auto

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Foundation Auto](https://www.google.com/calendar/event?eid=NjluNWlkb2xucTcyNGk4dmNrdXU2NDNucGEgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.hugjesrhjntr) 

  

### Resumo

Aurelio Saraiva, Eduardo Costa, Ronaldo Dias e Eduardo Maçan discutiram a complexidade da migração de dados e a centralização de informações, com foco na refatoração do core do sistema para lidar com dados espalhados e a sincronização com a plataforma. Eles abordaram estratégias para escrita e leitura de dados, a implementação de repositórios no Hanami e a priorização da migração de dados de "person" devido ao seu maior impacto. Não houve decisões claras sobre os próximos passos.

### Detalhes

  - **Uso de Adapters e Consultor de Dados** Aurelio Saraiva iniciou a discussão sobre a configuração de adaptadores e o consultor de dados no core do sistema, propondo que a substituição de dados fosse feita nos próprios "e cas" em vez do adaptador. Eduardo Costa explicou que, atualmente, a entidade de domínio usada no sistema também mapeia os dados das tabelas do banco de dados, sem separação de classes de serviço ou repositório, o que pode levar a coletas de dados conforme a demanda do sistema ([00:00:00](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.x6mp5mt0kpi5)). Eles discutiram o desafio de substituir dados de tabelas com muitas colunas e dados relacionados ([00:01:42](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.aktk80nadpze)).
  - **Abordagens para Dados Nulos e Escrita Síncrona** Aurelio Saraiva levantou a questão de colunas nulas e a necessidade de continuar escrevendo nelas para evitar quebras no sistema. Eduardo Costa sugeriu que o sistema poderia retornar nulo para essas colunas e sobrescrever ou implementar um método para buscar dados de outro lugar, mas isso não foi considerado a melhor abordagem devido a impactos em PRs ([00:02:48](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.ufthvqd11ux8)). Aurelio Saraiva também propôs que o serviço de sincronização de dados com a plataforma deveria ser descontinuado, com as escritas sendo feitas de forma síncrona ([00:04:00](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.5ouq7edst3gq)).
  - **Estratégias de Escrita e Leitura de Dados** Eduardo Costa apresentou uma abordagem de focar primeiro apenas na escrita, configurando um "hook" para cada tabela que reagiria ao salvamento de dados, mas isso não estaria dentro da mesma transação ([00:04:00](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.5ouq7edst3gq)). Aurelio Saraiva ponderou se essa abordagem poderia ser usada para escrever dados na plataforma, mas expressou preocupação com a inconsistência eventual caso o "col" permanecesse como proxy. Eduardo Costa mencionou a existência de classes de "repository" para algumas tabelas no Hanami, que poderiam ser estendidas para adicionar novos comportamentos de gravação ([00:05:33](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.hsmfjxy2zts2)).
  - **Implementação de Repositórios e Hanami** Eduardo Costa explicou que o "repository" no Hanami, uma biblioteca antiga usada para o banco de dados, permite estender métodos de gravação e adicionar comportamentos novos, como visto em exemplos de "data adapter" que salvam em múltiplos lugares dentro da mesma transação ([00:08:26](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.81o0vsn9dol3)). Aurelio Saraiva confirmou a funcionalidade de update em mais de um lugar e que, em caso de erro, a transação seria revertida. A dificuldade reside na criação de "mappers" para atualizar campos específicos em tabelas diferentes e na identificação da versão correta de dados como "person" ([00:09:44](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.fshcw6hqluq1)).
  - **Sincronização de IDs e Versões** Aurelio Saraiva e Eduardo Costa discutiram a necessidade de gerar uma nova versão e atualizar o ID para garantir que todos os processos usem o mesmo ID. Eduardo Costa explicou que uma tabela no "core" já faz o mapeamento do ID da aplicação com os IDs da plataforma e grava a versão, servindo como tabela de controle. Aurelio Saraiva considerou que essa tabela poderia ser descontinuada se as conversões não fossem mais necessárias ([00:10:51](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.5colyvtc77qx)).
  - **Complexidade da Migração e Dados Espalhados** Aurelio Costa e Aurelio Saraiva discutiram a complexidade da entidade "application", que contém muitos dados misturados de diferentes contextos, como veículos, parcelas e financiamento ([00:15:14](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.moj5w1wnhlmh)). Eduardo Costa destacou que muitos desses dados poderiam usar IDs de análises de crédito e precificação, mas são replicados devido à estrutura antiga do "core" ([00:26:56](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.2oahkl3sgjnz)). Eles identificaram a "application" como a mais complexa de implementar devido à necessidade de mapear campos que hoje estão apenas no "core" para a plataforma e lidar com a agregação de dados de várias formas para construir telas ([00:12:29](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.qpl5zwnhahlp)).
  - **Desafios na Centralização de Dados de Veículos** Aurelio Saraiva e Eduardo Costa abordaram a dificuldade de centralizar dados de veículos, que estão em múltiplos locais, incluindo um sistema externo, o que causa problemas de performance e volume de requisições externas para o "core" ([00:18:29](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.3u3klr1gxcb8)) ([00:21:09](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.zfv3596es65m)). Eles consideraram a estratégia de centralizar esses dados em uma única entidade e atualizar todos os pontos de atualização, mas reconheceram a complexidade de refatorar múltiplos fluxos ([00:24:17](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.4irwykynz23o)).
  - **Estratégias de Refatoração e Limpeza do Core** Aurelio Saraiva e Eduardo Costa discutiram as abordagens para lidar com dados espalhados, como manter a implementação atual e remover fluxos obsoletos ou criar uma entidade centralizada e refatorar diversos fluxos. Eduardo Costa enfatizou que, por vezes, é necessário fazer o "trabalho difícil" de refatorar o "core", mesmo que seja trabalhoso e propenso a bugs ([00:25:37](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.t593705qifcv)). Ronaldo Dias sugeriu que o primeiro passo mais óbvio seria identificar e remover o que não é mais usado no "core", mapeando dados que não existem na plataforma e adicionando-os paralelamente ([00:40:52](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.7j4c8hv5411m)).
  - **Priorização da Migração de Dados** Eduardo Costa argumentou que, de todos os componentes, a migração de dados de "person" seria a que traria o maior ganho de utilização e que, apesar de "document" ser mais simples, a entrega seria muito pequena ([00:44:52](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.qvbp0qp6urad)). Ronaldo Dias concordou que "person" é o mais relevante em termos de "cross creditas" e sugeriu começar por "document" para "esquentar o time" e, em seguida, focar em "person" para garantir o maior impacto de valor ([00:46:28](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.yrgnyx2nxk37)).
  - **Modelagem de Dados e Abordagens de Integração** Ronaldo Dias e Eduardo Costa discutiram a complexidade da modelagem de dados no "core" e no "home", onde os dados estão fragmentados em múltiplas tabelas e, por vezes, em múltiplos "endpoints" ([00:35:32](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.sxti37e63dol)). Eduardo Maçan mencionou uma estratégia de criar um serviço "proxy" para receber chamadas que iriam para o "homecore" e redirecioná-las para a plataforma, mantendo a compatibilidade com o "homecore", mas reconheceu os "trade-offs" e a dificuldade de concluir em um "quarter" ([00:36:49](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.50z2h7m3vjer)).
  - **Preocupações com Novas Sincronizações e Manutenção** Aurelio Saraiva expressou preocupação com a criação de mais um serviço com sincronização parcial, que exigiria manutenção adicional. Ronaldo Dias concordou que esse caminho implicaria em mais trabalho e que, embora resultasse em maior desacoplamento, não seria viável em três meses ([00:38:16](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.j8aoyj76sprh)). Eles também discutiram a complexidade de determinar quem está consumindo dados, especialmente para relatórios, sugerindo a remoção de referências de tabelas mortas do código para ver o que quebra na aplicação ([00:30:58](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.jzlmds7ll4uj)).
  - **Atualização de Dados com a Plataforma** Eduardo Costa explicou as duas formas de atualização de dados com a plataforma: por meio de etapas da esteira (que podem deixar "gaps") e através de eventos emitidos pelo "core" quando dados específicos são alterados ([00:54:43](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.10k23z80yx0x)). Este último permite que um serviço separado solicite a visão atual dos dados ao "core" e os salve na plataforma, garantindo a sincronização. Ronaldo Dias sugeriu uma abordagem transitória de atualizar a plataforma com todos os dados de "person" sempre que houver modificação, garantindo que todos os pontos de escrita sejam cobertos, e, em seguida, gradualmente, reapontar a leitura para a plataforma ([00:56:17](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.s4wpbhddiwhw)).
  - **Sincronização de dados e performance** Ronaldo Dias e Eduardo Maçan discutiram sobre a sincronização de dados e como isso afeta a performance da plataforma. Eles consideraram a possibilidade de a plataforma ficar mais lenta, mas propuseram gerenciar as atualizações para lidar apenas com as diferenças após enviar os dados completos inicialmente ([00:57:45](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.oi7iyifc24s5)).
  - **Evolução do consumo de dados** Ronaldo Dias expressou preocupação sobre a evolução do sistema, caso a equipe consuma e reaja diretamente à edição das tabelas. Ele sugeriu que a sincronização deveria ocorrer antes da escrita na tabela, dentro da classe que manipula os dados, para evitar futuras dificuldades ([00:57:45](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.oi7iyifc24s5)).
  - **Abordagem de sincronização e camada de uso** Aurelio Saraiva propôs a realização da sincronização a nível de "use cases", sem uma sincronização direta, onde uma requisição de escrita seria feita e depois persistida internamente. Ronaldo Dias observou que estar na camada de "use case" permite englobar várias chamadas, o que pode ser uma vantagem, mas que exige um entendimento mais profundo do que ocorre internamente, diferentemente da camada de "adapter" que simplifica a preocupação com a persistência ([00:59:04](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.c60l7ur2p909)).
  - **Criação de canal de comunicação** Eduardo Costa precisou sair da reunião, mas sugeriu a criação de um canal de comunicação para futuras atualizações. Ronaldo Dias mencionou a existência de um canal chamado "Tiger Team Leadership" e se ofereceu para adicionar Eduardo Costa a ele ([00:59:04](https://docs.google.com/document/d/1PdIBX5NyBqwU-sFjv5GxrFCox3LMGCxrbfE1TAGD5eM/edit?ouid=108913238464406425154#heading=h.c60l7ur2p909)).

### Próximas etapas sugeridas

  - Aurelio Saraiva, Eduardo Costa e Ronaldo Dias explorarão e decidirão a estratégia a ser sugerida para o time.
  - Ronaldo Dias vai adicionar Eduardo Costa ao canal do Tiger Team Leadership.
  - Ronaldo Dias vai procurar uma agenda para explorar mais o assunto amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OlJOzxMbondQjslIrkq9DxIQOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 6 de out. de 2025

## Foundation Auto - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Eh, tá. Eh, a gente tá falando, por exemplo, lá do do uso do dos adapter, né, do do cor, né, consultor de dados, tá?  
**Eduardo Costa:** Ага.  
**Aurelio Saraiva:** Eh, então tava pensando se não se não fosse melhor a gente, cara, eh, configurar isso nos próprios e cas, né, lá em vez do próprio adapter, né, eh para fazer a substituição do dos dados, né, antes de devolver eles para paraa requisição, né?  
**Eduardo Costa:** é que assim, hoje a entidade de domínio, que é o que usa no sistema de forma geral, é a mesma entidade que mapeia os dados das tabelas do banco de dados, né? Ele não tem uma separação assim, tipo uma classe de serviço, uma classe de repository. É, é tudo misturado hoje.  
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Aí tem várias propriedades assim, né, que deixa até fácil, né?  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** você tipo pega uma application, aí você coloca assim p requester.cp. O ponto requester, na verdade é o método que chama outra classe que aí ele vai até um repositório, né? Então, normalmente quem tá usando tá achando que todos os dados ali já estão disponíveis, mas ele tem vários, para vários casos, ele na verdade vai coletando os dados conforme você vai pedindo, né?  
   
 

### 00:01:42

   
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Aí temidades que são bem extensas, né? A entidade da application mesmo, ela é bem grande, assim, tem quase 100 colunas. Eh, e na na própria tabela tem dados de alguns contextos, mas ela também se relaciona com outras tabelas que têm dados mais específicos.  
**Aurelio Saraiva:** Tá? O ponto é que eh eu tô na eu tô na dúvida de como é que a gente como é que substituiria isso, né?  
**Eduardo Costa:** Угуm.  
**Aurelio Saraiva:** Porque assim, eu vou ter que fazer uma consulta no banco de dados, né? e também uma cono mesmo tempo, né? Por exemplo, olhando os veículos como referência ali, tá? Onde tem uma tabela que tem dados de veículo, né? E dados que são da etapa onde se encontra, tá?  
**Eduardo Costa:** Так.  
**Aurelio Saraiva:** E aí, eh, só que os dados do veículo é uma coluna apenas, né? Como que eu vou chamar IP de somente para esse caso aí?  
**Eduardo Costa:** É.  
**Aurelio Saraiva:** É isso, é isso que eu tô pensando, sabe?  
**Eduardo Costa:** É.  
**Aurelio Saraiva:** Por dizer assim, quando é os dados de uma tabela só, OK?  
**Eduardo Costa:** Uhum.  
   
 

### 00:02:48

   
**Aurelio Saraiva:** Eu substituo ela pelo pelo adapter, né?  
**Eduardo Costa:** É, eu acho que nesse caso se deixar de salvar, eh, a princípio sempre retornaria nulo para essas colunas. por exemplo, as colunas de veículo no application. Aí teria que eh sobrescrever ou implementar lá o método que sempre que você acessasse alguma dessas propriedades, eh, sei lá, se tivesse nulo ou você força, eh, ele a pegar o dado de outro lugar, assim, por exemplo, sei lá, isso, só falando por cima, né, sem nem sem olhar como que tá de fato o código, né?  
**Aurelio Saraiva:** Mhm. Sim. Tá. É porque eu acho que a gente não deveria deixar a coluna nula por enquanto, né? Eu acho que a gente deveria continuar escrevendo nas colunas inicialmente, né?  
**Eduardo Costa:** Ah, é, até porque senão já vai quebrar um monte de coisa, né?  
**Aurelio Saraiva:** Tá? Questão já vai quebrar, ou seja, eu não consigo fazer um PR, a não vai conseguir fazer um PR pequeno para ir fazendo as coisas, sabe? Já vai, a cada PR já vai causar um impacto, né?  
**Eduardo Costa:** Aham.  
**Aurelio Saraiva:** Porque a gente tem aquele serviço lá que sincroniza os dados com plataforma, tá?  
   
 

### 00:04:00

   
**Aurelio Saraiva:** Eh, eu entendo que aquele serviço lá ele deveria morrer como critério, quase como critério de sucesso desse negócio aqui, né?  
**Eduardo Costa:** Tá.  
**Aurelio Saraiva:** Por quê?  
**Eduardo Costa:** Uhum.  
**Aurelio Saraiva:** A cada escrita que eu tô fazendo os dados que seriam de plataforma, deveria fazer isso de forma síncrona e não assíncrona, né?  
**Eduardo Costa:** É uma outra abordagem é às vezes primeiro só focar em escrever e não ler, né?  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** Então dá para você configurar um hook para cada tabela. entidade que toda vez que um dado é salvo, eh, você reage a isso e faz alguma coisa. Só que isso não ficaria dentro da mesma transação, sabe? Seria tipo, eu terminei a transação, atualizei a tabela, aí você reage a isso e faz outra coisa.  
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Só que aí beleza. Eh, é, aí ele vai gravar nos dois lugares. Aí depois chega essa outra preocupação, né? Na hora de ler os dados. Não sei se poderia ser uma forma a gente separar esses objetivos.  
**Aurelio Saraiva:** Tá, deixa eu ver. Não, eu acho que assim como forma de para escrever escrever os dados na plataforma poderia ser usado?  
   
 

### 00:05:33

   
**Aurelio Saraiva:** Eu acho, eu acho que inicialmente teria uma pior que não é só inicialmente, né? Porque assim, se a gente for manter, se for recriar essa estrutura aí, a gente vai manter o o col vai ficar um bom tempo como proxy ainda, né? E e sempre eu vou ter o risco de inconsistência eventual.  
**Eduardo Costa:** Uhum.  
**Aurelio Saraiva:** É, eu tava pensando porque a gente poderia ser só no começo, né, assim, fazendo da migração, né, mas o ponto é que não, né, a gente não vai voltar lá e mudar isso nos nos locais, né?  
**Eduardo Costa:** É, eu tava vendo aqui, tem algumas tem algumas tabelas que tem uma classe adicional tipo de repository, né? Aí é mais fácil, né? Porque lá na repository você pode estender ali o método de gravação, colocar um comportamento novo, tal. Então, eh, eu só não sei se todas as classes tê, a princípio sim, tem um arquivo. Você tem o o corn sua máquina aí?  
**Aurelio Saraiva:** Não tô abrindo viag  
**Eduardo Costa:** Faz tempo que não abre. abre um arquivo que é, ele tá na raiz, tem a pasta libe. RB.  
**Aurelio Saraiva:** OK.  
**Eduardo Costa:** Eh, ele faz algumas configurações.  
**Aurelio Saraiva:** Aqui é é aqui é o mapeamento da do banco de dados.  
   
 

### 00:06:59

   
**Eduardo Costa:** Isso. Então, ele sempre depois do collection é o nome de fato da da tabela.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** O entity é a entidade ali que ele usa e entidade de ao longo do sistema. E normalmente tem um repository, tá vendo? Então, eh, tem alguns repositores super simples, tipo, procura um que é address, tipo no plural, né? addresses repository. Tá tudo junto. É, eu procura no projeto mesmo, procura class espaço addressos para você ver a implementação dele. E dá dá um contrl F aí para você achar. Vai ser difícil. Procura assim, ó. Ó. Nossa, ele tem até mais de um, tem três, não sei porquê. Talvez a mente tenha três tabelas com Põe um class no prefixo aí. Class espaço. Não, não, não, não. No começo aí. Então, por exemplo, existe as imp mais simples possível é essa. Ele não tem nada, né? ele sóda de um repository. Aí tem algumas que tem algumas queres específicas.  
**Aurelio Saraiva:** Mhm.  
**Eduardo Costa:** E essa daí eu não sei o que que tem um contexto aí de de transação, mas é, mas tipo, se todo mundo tem um repository, talvez a gente possa atuar nessa classe, sabe?  
   
 

### 00:08:26

   
**Aurelio Saraiva:** CL Угуm.  
**Eduardo Costa:** Tipo, é aí onde a gente consegue interceptar e garantir que vai salvar em dois lugares, tal. Eh, só tem uma dificuldade que assim, essa a biblioteca que a gente usa aí da parte de banco é o Hanami, né, numa versão bem antiga. E a gente não quer mudar essa biblioteca porque é um trabalho. Então, só na hora de pesquisar que esses de implementação, às vezes pode ser um pouco mais chato, mas a gente acha assim como que deveria funcionar nessa versão.  
**Aurelio Saraiva:** Ah, eu acho que segue igual, né? Por exemplo, aqui eu tenho um find aqui, né?  
**Apresentação de Aurelio Saraiva:** O sea,  
**Aurelio Saraiva:** Eu não vou fazer o find.  
**Eduardo Costa:** É, é, é aquela mesma ideia, tipo um JPA repository, né? Por padrão, ele já traz as operações básicas de find by, create, update. Aí normalmente o pessoal acaba, ah, esse exemplo aí, ó, é um caso que o pessoal eh estendeu para pegar dado de fora, tá vendo? Tá vendo? Tem um data adapter ali, ó, que é auto refin, porque tem uns exemplos que o pessoal começou a fazer isso, tá vendo?  
**Aurelio Saraiva:** Ah, é verdade. É, e ele inclusive e ele faz update também, ó.  
   
 

### 00:09:44

   
**Eduardo Costa:** Então, na hora de dar um update, ó, ele é, acho que ele salva em mais de um lugar.  
**Aurelio Saraiva:** É, ela salva a entidade, né?  
**Eduardo Costa:** Ele, Ah, é perfeito. Ó, o super ele chama a implementação original e aí depois ele salva em outro lugar e tudo e tá dentro de uma mesma transação.  
**Aurelio Saraiva:** É que aí beleza. Se e der erro, né? Ele dá RCK em tudo.  
**Eduardo Costa:** Então assim, pelo é que aí provavelmente vai ter que fazer uns mappers, alguma coisa assim, porque assim, às vezes você vai salvar uma informação, uma tabela que tem cinco campos de pessoa. Aí você vai ter que saber que você vai atualizar só esses cinco campos em person, né? Às vezes vão ser mais, às vezes menos.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Então, eh, ah, não, tem uma tabela no core que responde isso a partir do ID da É a inclusive o cork salva a partir do  
**Aurelio Saraiva:** É o o mais difícil aí, por exemplo, no caso de de persa, né, você descobrir qual que é a versão de persa. Ah, tá. Tem a tabela do cor responde isso.  
**Eduardo Costa:** quer ver lá naquele arquivo core.  
**Aurelio Saraiva:** Aham.  
   
 

### 00:10:51

   
**Aurelio Saraiva:** Porque a gente vai ter que ir lá, né, fazer gerar uma nova versão e atualizar esse ID, né, para que todos os processos usem o mesmo ID, né?  
**Eduardo Costa:** É, procura esse esse texto ali naquele arquivo core. RB que tá na pasta lib na raiz. Então essa tabela hoje ele ele já faz esse depara da application ID, que é o ID do core com os IDs de plataforma.  
**Aurelio Saraiva:** Ага.  
**Eduardo Costa:** E aí tem uma tabela adicional de de pers, né? Então com essa com essas duas tabelas você e ele grava a versão, né?  
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Então essa é a tabela de controle para saber qual que é a versão que tá sendo usada.  
**Aurelio Saraiva:** Entendi. É uma tabela que poderia morrer depois só para mear tomar uma aplication.  
**Eduardo Costa:** É, se não precisar mais fazer essas conversões, né? Então eu nem lembro como que isso é populado, mas por exemplo, se você abrir o repository dessa classe aí, que esse application platformy, ele tem várias queres específicas que fizeram lá. Aí, aí são casos que tem que Ah, é que nesse caso não, né?  
**Aurelio Saraiva:** О.  
**Eduardo Costa:** Porque esse caso, ué, ah, é que você abriu de o de persons, abre o que não é de Persons.  
   
 

### 00:12:29

   
**Aurelio Saraiva:** Okay.  
**Eduardo Costa:** É que esse caso não é uma tabela que a gente tem que igrar, né? É uma, isso é só uma tabela de controle só. Então, às vezes vai aparecer algumas coisas assim, né? é um repositório que o pessoal fez várias vários selects.  
**Aurelio Saraiva:** É, mas aí tudo bem. Aí tá na tabela.  
**Eduardo Costa:** O problema é quando tem alguma coisa que fizesse vários joins, né, que sei lá, eh, que poderia ser um problema. Eu sei que, sei lá, tem uma tela lá de formalização do MDO que ela lista eh as applications que estão em determinada etapa, etc, etc. Aí lá tem uma qu bem grande assim, mas fora isso não é tão comum assim ver tanto relacionamento assim nas consultas. Não sei, tem que ver.  
**Aurelio Saraiva:** Tá. É, mas é baseado em, né?  
**Eduardo Costa:** É, tem os status também e tal. Por isso que eu acho que a low application ela deveria ser a última. Eu acho que a mais é a mais complexo de implementar. Primeiro que a gente vai ter que mapear campos que talvez hoje só estejam no core, como representar eles em plataforma. E vai ter que pegar esses casos aí que às vezes a aplicação ela usa para construir uma tela, sei lá, que aí ele agrega dados de várias várias formas, né?  
   
 

### 00:14:00

   
**Aurelio Saraiva:** Tá.  
**Eduardo Costa:** Ja.  
**Aurelio Saraiva:** É o o que acontece no, por exemplo, o lado de, por exemplo, se a gente pegar um cenário que mais básico, que né, a gente vai ali, né, criar o repositório, né, ele vai começar a escrever em real time, né, ou seja, de forma síncrona, né, e vai fazer a consulta também, tá? Eh, uma vez que todo mundo tá escrevendo no mesmo local, né, a gente poderia eh substituir essas chamadas diretamente para para não precisar mais passar por passar pelo pelo repositório para fazer uma consultoria de dados.  
**Eduardo Costa:** É, aí o chato é que é assim, aquelas tabelas que são meio a meio, né? Eh, se você quiser ler de asset, aí vai ter uma tabela que tem 30 colunas e cinco é de asset. Aí você teria que, tipo, não sei, faz o select no banco e aí depois sobrescreve a cinco. Vai teria que pensar algo assim.  
**Aurelio Saraiva:** Tá. É, então é isso que eu tava imaginando, né?  
**Eduardo Costa:** É porque assim, tem outra abordagem que é assim, ah, eu vou decidir criar uma entidade única de asset que todo mundo vai usar, só que aí vai ter que mexer no core inteiro, entendeu?  
   
 

### 00:15:14

   
**Aurelio Saraiva:** Eh, Eh,  
**Eduardo Costa:** Todo mundo quando precisar pegar um dado de na hora de gravar e na hora de ler, todo sempre que precisar um dado de veículo, aí vai ter que usar tipo essa estrutura nova. É uma abordagem, né? Ou você deixa exatamente essas entidades ou você tenta ir para essa abordagem de criar algo novo e sair refaturando um monte de fluxo.  
**Aurelio Saraiva:** É, eu acho que aí tem o receio da gente não sai do lugar.  
**Eduardo Costa:** É, além de ser trabalhoso, acho que tem até mais chances de gerar bugs, né, problemas, porque às vezes é melhor você deixar o a implementação do core como tá e esperar que esse código vai morrer conforme a gente estrangular ele e remover esses fluxos, né?  
**Aurelio Saraiva:** É, pode ser. Acho que a gente é melhor opção mesmo, tá? A gente substitui os repositórios, OK? Ja.  
**Eduardo Costa:** V ab linha 244 daquele arquivo core RB, ó. Essa é a entidade principal aí de applications, né? Tá vendo o tanto de dados diferentes que tem, ó? Você bate olho, tem uns dados de veículo, aí tem uns dados tipo parcela, eh, tempo de financiamento. O bom que pessoa não tá, né?  
   
 

### 00:16:59

   
**Eduardo Costa:** Pessoa ele referencia para outro, mas é muita informação assim misturada, né?  
**Aurelio Saraiva:** Uhum. É, muitas delas poderiam estar em um application, outras estão em asset, né? Outras não são nem daqui que são, por exemplo, aqui é consultor, tipo que provavelmente de ser de carterização ou coisa do gênero quem assim  
**Eduardo Costa:** É, deve ter colunas que nem são usadas mais, né? São coisas antigas também.  
**Aurelio Saraiva:** processability e que poderia ser uma uma propriedade adicional em uma application. Tem várias coisas aqui que poderia ser utilizado. Ja.  
**Eduardo Costa:** É aí, tipo assim, se se a ideia é começar só por documento, de fato é mais de fato é mais fácil, né? Hoje tem três tabelas só que tem dados de documento. Na verdade são duas, né? E aí só tem uma outra que sempre que você cria um contrato, que é a CCB, a aplicação ela meio que gera uma foto dos dados, né? Ela ela só replica. Aí lá ela coloca o documento também. Então, documentos são poucas entidades, é um fluxo mais específico. Eh, aí depois acho que teria que escolher, né, entre os dados de veículo ou os dados de pessoas mesmo.  
**Eduardo Maçan:** Ah.  
   
 

### 00:18:29

   
**Eduardo Costa:** Acho que de pessoas tá mais espalhado até do que de veículo.  
**Aurelio Saraiva:** O de veículo, você comentou que já começaram, né, o processo de centralização lá, né, mas ficou batendo ali.  
**Eduardo Costa:** É, e o de veículos tem um agravante aí, então uma coisa ruim. Eh, teve no passado um desenvolvimento que o pessoal queria eh registrar eh individualmente por campo, quem foi que atualizou aquela informação, sabe?  
**Aurelio Saraiva:** Так.  
**Eduardo Costa:** Se foi um consultor, se foi o cliente ou se foi um sistema. Eu não lembro muito bem o certo, mas o resultado é que existe uma implementação de dados de veículo em um outro sistema que não é o de plataforma. Então é como se hoje a gente tem dados de veículo em três lugares, na verdade.  
**Aurelio Saraiva:** Mas esse mas vamos vamos voltar um passo, né? Mas essa implementação aí para saber quem salvou cada informação poderia eh poderia tá fora, poderia ser desligado, entende?  
**Eduardo Costa:** É, só teria que, é que assim, se for usar a estrutura de aço de metadados, é é mais difícil de você construir um por campo, você falar quem foi que alterou, né? Porque é como se se eu tiver 10 versões primeiro você tem que descobrir a última vez que o campo foi alterado para saber quem foi.  
   
 

### 00:20:05

   
**Aurelio Saraiva:** Mas aí tem alguma interface para eles consumirem isso? Campa a campa, tá?  
**Eduardo Costa:** Aparece no aparece no MDO, tipo uma flagzinha ou um indicativo. Mas eu concordo que é algo que tipo  
**Aurelio Saraiva:** É porque é porque isso aí a gente pode falar com o time de Tata, tá? Eu tinha falado com o time de para com a Dani, tá? Para fazer esse mesmo processo para Person, tá? Porque a gente precisa ter essa informação que é pegar todas as diversões de uma person e achatar ela, né? Eh, marcando quem que editou a informação, né? Para o processo é o mesmo, né?  
**Eduardo Costa:** Uhum. Não, mas eu concordo que, tipo, precisa rever isso daí, se for caso, até tirar. Eh, então assim, a implementação lá que foi feita para eh salvar e buscar dados de fora foi nessa diácet, porque ele acaba pegando dados dessa outra page auto e não de plataforma, mas eh pode servir como um exemplo, né, de como que o pessoal fez, Tá.  
**Aurelio Saraiva:** Tá. É, eu tinha pensado em finalizar, né? Tipo, n foi começar a centralizar, né?  
   
 

### 00:21:09

   
**Aurelio Saraiva:** Vamos terminar para de janeiro.  
**Eduardo Costa:** É. E aí tem também um outro problema sobre esse assunto. Eh, ah, quando o pessoal desenvolveu isso daí, então, de fato, tem uma parte ali do fluxo que toda vez que ele precisa de um dado de veículo, ele tá pegando em uma API, ele faz uma integração externa e  
**Aurelio Saraiva:** Um negócio bom.  
**Eduardo Costa:** ele não vai no banco. Beleza, funcionou certinho. O problema é que eh tem um problema que eh para alguns fluxos o core fazia muitas chamadas, né, para pegar de veículo, até mesmo repetido. O pessoal conseguiu reduzir isso, mas ainda assim é um volume bem grande assim, tipo, eh, acaba fazendo muitas chamadas externas para porque é como se parte do banco tá fora, né?  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** E e já foi identificado um problema no Core que ele meio que não consegue suportar esse volume de requisições externas. Não sei se você já viu aqueles problemas que às vezes acaba criando tipo um uma fila interna para fazer requisição HTTP, porque a aplicação meio que não dá conta disso. Então ainda existe um pouco desse problema no core e se a gente for para essa abordagem de vários outros dados, eu vou pegar de API e não de banco, eh esse problema pode se agravar ou ficar bem evidente,  
   
 

### 00:22:27

   
**Aurelio Saraiva:** No.  
**Eduardo Costa:** né? tipo core não conseguir dar vazão a fazer tanta chamada externa. Eh, tem pessoas do time que tem contexto desse problema, inclusive que vão estar aí um desses dois times, mas é um problema que tem que ser corrigido, né, se a gente quiser que o core trabalhe dessa forma. E aí tem aqueles problemas clássicos, né? Tipo, o cor algumas bibliotecas, implementações que às vezes tá um pouco travada porque ele tá numa versão antiga, mas também o time não dedicou tanto tempo para tentar corrigir isso.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Então, eh, pode, acho que vai ser necessário aí dentro dessas modificações.  
**Aurelio Saraiva:** Entendi. Tá. E e se aí, beleza, vou voltar lá para estratégia louca que a gente tinha descartado, né? E se a gente focar em criar uma centralizar os dados de veículo numa única entidade? Tô tô explorando aqui. Dá aí beleza.  
**Eduardo Costa:** Uhum.  
**Aurelio Saraiva:** Aí é ref no cor, né?  
**Eduardo Costa:** É, aí primeiro teria que mapear todos os pontos que algum dado de veículo é atualizado, né? Então, a princípio, seriam aquelas tabelas que tem um mapeamento inicial.  
   
 

### 00:24:17

   
**Eduardo Costa:** Então, sempre que atualiza alguma daquelas tabelas, você deveria também atualizar essa nova entidade ou estrutura centralizada, né? Essa seria acho que a entrega um, sabe? Eu tô garantindo que tá sempre escrevendo e atualizando as versões. Aí uma vez que faz isso aí, depois também teria que revisitar todos esses pontos de coleta de dados de veículo e mudar as buscas, né, para buscar desse lugar novo também.  
**Aurelio Saraiva:** Tá. Ah, você levaria um quarto só para fazer isso. Tá vendo? Mação, a nosso dilema aqui de complexidade tá fácil não.  
**Eduardo Maçan:** Tô vendo.  
**Eduardo Costa:** É o o que o a pior parte é é essa estrutura, sabe? Que os dados elesão eles ficam espalhados. Então, tipo assim, ah, eu quero representar dados de crédito, aí você cria uma cópia de veículo, eu quero representar os dados da minha solicitação, tem uma cópia de veículo, os dados de contrato tem uma cópia e aí tem umas cinco variações assim. E aí, eh, é bem difícil até de você saber qual que é o dado mais correto. Você tem que tipo, ah, o status, se eu tô nessa etapa, eu olho dessa tabela, se não, olho dessa. Isso é muito ruim.  
   
 

### 00:25:37

   
**Eduardo Costa:** Se lá desde o começo tivesse uma única com a tabela de veículo, né, seria bem mais fácil de emigrar, porque aí é o dilema, né? Tipo, ou a gente mantém esse contrato que, tipo, ao longo do sistema, às vezes ele olha de uma entidade, às vezes de outra, às vezes de outra, às vezes de outra, né?  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Então tem que lidar aí com salvar dados em vários lugares e obter. E a outra abordagem seria tipo, ah, vou criar algo certo, né? Uma entidade aqui centralizada. Só que aí eu também tenho que refatorar vários fluxos, né? Ao invés de eles pegarem em tabelas diferentes, eu vou pegar, sei lá, o mesma tabela, o mesmo apelinho do quê?  
**Aurelio Saraiva:** É o impacto do reflex, né? É bem o impacto do ref vai ser bem grande.  
**Eduardo Costa:** É por isso que às vezes eh tem tem a decisão de tipo não mexer algo mais estrutural e esperar um cenário que tipo eu vou remover essa parte do código daquil você esperar só tirar ali o pedaço do que fazer todo. Só que tipo, na verdade, é isso é o que a gente tá beleza.  
**Aurelio Saraiva:** Esse momento nunca chega.  
**Eduardo Costa:** A gente tirou várias coisas, mas ainda tem um monte de coisa, né?  
   
 

### 00:26:56

   
**Eduardo Costa:** Então tem que fazer o trabalho difícil às vezes.  
**Eduardo Maçan:** Ah, fica tanto. Então, vou pagar o valor e eu vou esperar.  
**Eduardo Costa:** É, e e falando de veículo, tal, acho que quando for a aplication vai ser bem chatinho, né? Que antes tá mais espalhado ainda.  
**Aurelio Saraiva:** é ter muito mais informações. aí, né? Espalhado mesmo.  
**Eduardo Costa:** É. E tipo, tem muito dado de crédito que hoje em dia, conforme evoluiu muitos componentes de plataforma, não precisaria mais ter isso, sabe? Ele poderia usar os IDs das análises de crédito, os IDs de pricing para pegar esses dados, etc. Mas como é o estruturamento antigo, ele replicava muita coisa, né? Tipo, toda vez que é feito, é, toda vez que faz análise de crédito, ele armazena todos os dados, todos que foram enviados, todo tudo que foi recebido, né?  
**Aurelio Saraiva:** É, esses dados aqui, ó. Ó, esses dados tá tudo lá na na plataforma.  
**Eduardo Costa:** Então tem bastante coisa que é salva. É porque quando isso foi desenvolvido nem existia plataforma de crédito, né? Era o próprio Cor era plataforma de crédito.  
**Aurelio Saraiva:** Mhm.  
**Eduardo Costa:** Então, sei lá, fazia sentido.  
   
 

### 00:28:16

   
**Eduardo Costa:** Tá tudo no monolito ali mesmo.  
**Aurelio Saraiva:** É, fazia sentido, mas é ainda podia ser pensado de forma centralizada e tá espalhado, né?  
**Eduardo Costa:** É, é.  
**Aurelio Saraiva:** Aí, ó, aqui, ó, credit reference. Aí tem dados aqui, ó, nome completo, RG, CNH, CPF, sem.  
**Eduardo Costa:** Ó, tá vendo? Tudo misturado aí, ó. dado de pessoa, tem dado de empresa. Nossa, tem muito dado aí.  
**Aurelio Saraiva:** Ah, aí tem um perfadinho aqui.  
**Eduardo Costa:** Hum. Eu não sei se esse eu perce de novo.  
**Aurelio Saraiva:** Não, ó, d veículo aqui, ó.  
**Eduardo Costa:** Acho que não. É, acho que o pessoal pensava muito nessa ideia do tipo, sempre criar uma cópia dos dados, né, para ter um histórico do que aconteceu. Não sei.  
**Aurelio Saraiva:** Cara, confesso que eu não sei por que foi feito isso. Faço ideia.  
**Eduardo Costa:** Por exemplo, tem coisas que são mais fáceis, né? Quando você começa a migrar a pessoa, as entidades de endereço sempre são separadas ali, né? Aí beleza, mais fácil, tal. Mas quando o contexto é isolado, né? Tipo, é uma entidade só de endereço, beleza?  
   
 

### 00:29:34

   
**Eduardo Costa:** Aí é mais fácil. Agora essas tabelas que tão tudo misturadas aí é mais chato.  
**Ronaldo Dias:** Opá. Boa tarde, pessoal.  
**Aurelio Saraiva:** Esse aqui ainda é usado ainda. Esse aqui era do foi pro pro Alf, não foi?  
**Eduardo Costa:** É, eu acredito que não. E inclusive quando for fazer esse trabalho aí de começar a migrar, tem que se atentar a isso, né? Tem muita tabela, entidade que tá meio que morto ainda. Então, eh, tem coisas aí que podem ser removidas também.  
**Aurelio Saraiva:** É, teoricamente todas as tabelas têm create update, né? pode pedir fazer o script para varrer todas as tabelas que estão no colo hoje e ficar a data de hoje atualização de todas essas tabelas, né?  
**Eduardo Costa:** Угу.  
**Aurelio Saraiva:** Primeiro pra gente fazer um uma remoção da nossa lista, né?  
**Eduardo Maçan:** Ah. Yeah. Não seria o caso da gente cruzar com aquilo que eu tava comentando, da gente ver se tem alguém invocando alguma coisa dessas tabelas, plugando, sei lá, no Ruby lá na nos modelos que eles foram consultados, a gente tem um contadorzinho, porque aí a gente cobriria consultas também, né?  
   
 

### 00:30:58

   
**Eduardo Costa:** É, não acho que é uma boa. Eu acho  
**Eduardo Maçan:** Uma coisa, uma coisa a gente vê que uma tabela não tá sendo escrita mais porque, sei lá, a última vez que ela foi foi tanto, mas eu não sei se ela tá sendo lida para algum relatório, alguma coisa  
**Aurelio Saraiva:** Ah, não. Relatório. Relatório sempre tem aí, não tem como a gente saber, tá?  
**Eduardo Maçan:** assim.  
**Aurelio Saraiva:** Eh, a gente só vai descobrir a hora que quebrar a tabela, tá? Eh, mas assim, eu digo é de olhar dentro do código, né? Por exemplo, a gente analisar ali tabelas que estão que o último a criação e atualização pararam no tempo, né? E se isso acontecer, né? É, dropa, dropa, dropa não, né? Assim, desativa essas tabelas aqui de dentro do outro corpo, né? Viria aqui no no coiso, né? E removeria todas as referências dela, né? E coloca em stage e vê se quebra alguma coisa em termos de aplicação, tá? Em termos de aplicação. Agora, se quebra relatórios, né?  
   
 

### 00:31:57

   
**Aurelio Saraiva:** E já tem o DMS, né? Então o DMS para costumar funcionando igual, né? Porque a gente não vai deletar a tabela, né? A gente só queria rem, eu gostaria só de remover ela do código, né, para parar de tá aqui no nosso radar, né?  
**Eduardo Costa:** É porque eu acho que tem esse cenário que massa disse mesmo. Tem umas tabelas ali do final da da esteira, talvez você até lembra close, um negócio assim, que o core ele grava, mas a aplicação nunca usa esses dados.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** Ele só grava ali e acabou.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Você nunca vai achar um fluxo que ele ele usou esses dados para algo. Mas pelo menos no passado isso era usado aí no contexto analítico para métrica, alguma coisa assim.  
**Ronaldo Dias:** Eh, eu não sei se vocês têm uma uma outra fonte que sirva para esse propósito, tá?  
**Eduardo Costa:** Ah.  
**Ronaldo Dias:** Eh, mas em home o dado que tá em close lowans vira uma foto do que foi para servicing, né? Então tem um pouco desse valor do dado final do que fechou, porque é um dado menos mutável, né?  
**Eduardo Costa:** Eu acho que é a mesma ideia.  
**Ronaldo Dias:** Não sei se para alta tem um cáter parecido. É, então pra aplicação em si, ela só escreve meio que para manter o registro mesmo dessa foto.  
   
 

### 00:33:06

   
**Ronaldo Dias:** Acho que provavelmente não deve ter ninguém consumindo em si.  
**Aurelio Saraiva:** É, mas o o ponto é o o maldito DMS, né?  
**Ronaldo Dias:** Ele vai tá plugado enganando.  
**Aurelio Saraiva:** fez um, eu fiz um D, é, eu fiz um DMS e eu não sei quem tá consumindo, né? Essa é a treta aí.  
**Ronaldo Dias:** É, desligar qualquer coisa tem um desafio, né? Tipo, até um, se você tiver um evento que tá sendo emitido, garantir que somente quando replica no na invent lá que vai pro mission analítico, garantir que não tem ninguém com uma query plugada em algum canto. Eh, não tem uma uma governança muito boa nesse tipo de coisa. É difícil de saber.  
**Aurelio Saraiva:** difícil. Oh.  
**Ronaldo Dias:** Só para pegar o fio da meada aqui, os primeiros os primeiros meia hora aqui da do papo, vocês deram estão dando uma olhada no que tem de tabelas do core e e meio que dando uma um check aqui do que talvez faha sentido na naquela estratégia de conectar na moda ou ou não ou não tem nada a ver com isso.  
**Aurelio Saraiva:** É, então dessa estratégia tentando encontrar um jeito aí que funcione. Quer complementar aí o problema? Você tem mais contest?  
   
 

### 00:34:23

   
**Eduardo Costa:** É que assim, ó, pelo menos para todas as entidades, eu sempre tenho um repository, né? E aí lá no repository é tipo um um JPA repository, né? Que pro padrão você eh você tem ali o CRUD feito ou às vezes pra entidade o pessoal desenvolve ali algum método adicional de consulta. Aí, beleza. Isso é bom porque, por exemplo, se a gente quiser eh começar a gravar em dois lugares, no banco e na PI, a gente só vai lá no repositor e altera altera ele para eh salvar em dois lugares. E depois para ler seria a mesma coisa, né? tipo, ah, beleza, só altera o repositor até. E parece OK, parece simples. O problema é que tem muitas tabelas do core que você não tem uma tabela só para dados de veículo. Na mesma tabela se tem dados de veículos, tem dados de pessoas, tem dados de crédito, você tem dado de application. Então, tipo, é tudo misturado isso.  
**Aurelio Saraiva:** อ  
**Ronaldo Dias:** M. Modelagem não é boa, né?  
**Eduardo Costa:** E também eu acho que em home deve ser muito parecido do que tem ainda. Eh, dados de veículo não estão em uma tabela só, estão em várias.  
**Ronaldo Dias:** Exato.  
**Eduardo Costa:** Enfim, aí tem essa dificuldade porque você fala assim: "Ah, eu vou migrar veículo, tudo que é veículo eu vou salvar em plataforma e vou ler de lá. A  
   
 

### 00:35:32

   
**Eduardo Costa:** gente vai teria que mudar a implementação de várias entidades e às vezes é uma entidade que tem 30 campos e aí você vai ter que cinco dos 30 campos vai vir de lugar e os outros vão vir do banco, né?" Então, tem essa complexidade, eh, e aí teria que sair mexendo em tudo. A gente também pensou assim: "Ah, vamos se a gente criar uma entidade centralizada de veículo e meio que ela ser a fonte da verdade, eh, do mesmo jeito, a gente teria que revisitar vários cases que hoje pegam dados picados e fazer eles apontarem para essa entidade nova, né, centralizada. Então, eh, os dois cenários aí têm complexidades, né? Então, a gente tava avaliando isso.  
**Ronaldo Dias:** É, tá. Deixa eu trazer um ponto também. Até legal para ter no radar. Eu imagino que alto deve ser igual até pela estrutura, né? Por exemplo, a people de do home core, acho que é do do core deve ser igual, ela tem aqui lá employment, address, ela tem entidades separadas e isso são end points independentes também. Então, muito provavelmente a modelagem que a gente tem da pessoa e a pessoa ter, por exemplo, o seu endereço, a os seus dados profissionais pro do MDO pro core são múltiplas chamadas, né?  
   
 

### 00:36:49

   
**Ronaldo Dias:** Então, a gente tem até uma estratégia do nosso lado que na hora de mandar para person e e vai levando isso de forma gradativa pro pra plataforma. Mas é um outro ponto complicador, né? Porque às vezes não é uma o depara de de plataforma tá em múltiplas tabelas e eventualmente múltiplos end points que alimentam essas tabelas, né? Case de home. O que a gente fez foi no criou um serviço novo que fica meio como proxy, eh, recebendo as chamadas que iriam pro homecore, levam pra plataforma e a gente propaga a mudança que deveria acontecer pro Homicore. A gente criou um sistema no meio do caminho que manda pra plataforma e mantém compatibilidade com o Homecore. Mas aí também tem tradeofs esse caminho. Não sei se é o caminho que a gente gostaria de seguir para cá, né? A gente abstraiu numa camada antes da do Homecore, mas com a mesma interface no primeiro momento, eh, para facilitar, para não ter que mexer em todos os clientes.  
**Aurelio Saraiva:** อ É, o problema que eu vejo dessa estratégia aí, né?  
**Ronaldo Dias:** E aí saiu fazendo essa complexidade toda de integrar com plataforma e mantendo compatibilidade com com home core.  
**Aurelio Saraiva:** Eu tinha até comentado também com com Vitor, é que eh é muito difícil finalizar isso em um quarter, né?  
   
 

### 00:38:16

   
**Aurelio Saraiva:** E aí é, se não for priorizar, né?  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** Aí acontece, eu criei mais um serviço com uma com uma sincronização, uma sincronização parcial que o time vai ter que dar manutenção porque a gente plugou alguma coisa em profissão, né?  
**Ronaldo Dias:** E ficou com mais uma coisa para cuidar. Exato. Exato.  
**Aurelio Saraiva:** Então essa é a minha preocupação, né?  
**Ronaldo Dias:** Esse aqui é o esse é nesse nesse caminho o trabalho é maior.  
**Aurelio Saraiva:** Como é que a gente pensa?  
**Ronaldo Dias:** Obviamente fica mais desacoplado no final, mas você não pode parar no caminho e é um trabalho maior, né? Então, nesse caso, as entidades, mas tem essa complexidade da gente traduzir essa quebra, né? O home, o core vai est muito mais fragmentado o dado do que tá em plataforma.  
**Aurelio Saraiva:** Oh.  
**Ronaldo Dias:** E aí eu não sei se, por exemplo, ah, não, existe um endere, vocês têm múltiplos endereços eh em alto, então, por exemplo, tem o endereço da pessoa, o endereço, sei lá, de cobrança, o endereço onde a garantia fica ou não existe. Eu sei que, sei lá, em home tem essas características. Perguntando isso porque a entidade é a mesma, né?  
   
 

### 00:39:17

   
**Ronaldo Dias:** é adversa, mas ela muda de contexto, dependendo de onde ela tá sendo aplicada, se ela vai para asset ou se ela vai paraa person, no caso de home, né? Não sei se tem alguma outra entidade que teria uma característica parecida.  
**Eduardo Costa:** Acho que sim. Tem várias tabelas que apontam para essa tabela genérica de endereço, né? Então, mas não sei se é usado para garantia. Acho que sempre vai tá atrelado a uma pessoa mesmo.  
**Ronaldo Dias:** é que é diferente o caso de auto. É o endereço da garantia, provavelmente o endereço da pessoa, né?  
**Eduardo Costa:** É, às vezes o máximo que tem saber ali é o estado que o veículo tá vinculado. Agora não tem a necessidade, tipo, de um endereço da garantia, né? No máximo tem um estado que fica salvo aí alguma tabela e fica perdida ali junto com os dados de veículo, mesmo mundo já.  
**Ronaldo Dias:** Vou levantar essa bola porque se a gente fizer no nível da eh do us case ou da da model ali, né, a gente teria que saber para qual entidade a gente tá mandando essa informação, mas acho que você não tem esse tipo de conflito, é mais tranquilo. Então, só para pegar o fio da meada.  
**Aurelio Saraiva:** Eh, de boa.  
**Ronaldo Dias:** Opa, pode falar.  
**Aurelio Saraiva:** Eh, eu tô pensando, eh, se não deveria eh a gente tentar organizar alguma coisa em termos de do cor para preparar uma migração, né?  
   
 

### 00:40:52

   
**Aurelio Saraiva:** Eh, eu tô bem na dúvida se a migração nesse estilo vai dar certo ou a gente vai conseguir algum resultado, né? Talvez a gente tem que pensar alguma alguma estratégia de preparar o corante, né? E preparar talvez seja limpar tabelas, entender eh eh tipo remover coisas, né? Tentar talvez centralizar algumas coisas que são mais básicas, né? em algumas tabelas antes de fazer uma migração de fato.  
**Eduardo Costa:** É, dependendo da estratégia, vai precisar fazer umas melhorias no core, como eu falei, né? Tipo, hoje o core ele tem uma limitação ali de quantidade de request externa que ele consegue fazer. Se a gente começar a fazer muito mais, vai precisar melhorar ele. Então, eh, acho que dependendo da estratégia, vai ter que fazer algum trabalho assim de para que isso fique mais simples, né?  
**Ronaldo Dias:** Mas acho que dá para elencar que o primeiro passo seria é mais simples a gente conseguir tirar o que a gente já não usa, né? Então acho que esse talvez parece ser um primeiro passo mais óbvio aqui da gente mapear se tem algo que a gente poderia não se preocupar, né, dessas entidades principais. Será que não vale? A gente sabe que tem dados que a gente tem no core que não existem em plataforma.  
   
 

### 00:42:22

   
**Ronaldo Dias:** Será que esse também não seria um outro trabalho? Tipo, não sei se a gente já tem esse mapeamento de tudo que não tem. Eu não cheguei a ler o conflice total ali do que foi do mandou. Eh, mas talvez um caminho seja preparar também o o terreno, né? Talvez em paralelo a gente dá já dando uma olhada em como adicionar esses campos novos em plataforma.  
**Aurelio Saraiva:** อ  
**Ronaldo Dias:** Então, acho que tem trabalho dos dois lados, né? De preparar o home core, simplificar um pouco, né? Então acho que talvez limpar o que a gente não usa, talvez juntar algumas coisas precisam ser unificadas e do outro lado em plataforma a gente adicionar o que tá faltando para poder usar. É que são três pessoas aqui.  
**Eduardo Costa:** É, hoje acho que não, acho que hoje não tem esse mapeamento não.  
**Ronaldo Dias:** Não sei quanto dá para dividir também, né? Qu  
**Eduardo Costa:** A gente tem, a gente acredita muito que principalmente para low application tem dados hoje que não tem um depara direto, a não ser que use alguma estrutura mais genérica de low application, mas eh teria que fazer esse mapeamento, né? Só que para fazer esse mapeamento não é olhar uma tabela, né? Tem que mais ou menos o documento que eu mandei ali, tipo, ah, o contexto de solicitação de empréstimo, ah, ele é representado por todas essas tabelas.  
   
 

### 00:43:35

   
**Eduardo Costa:** Eh, aí teria que olhar os dados que contém lá, né, essas tabelas e como eles possivelmente seriam representados fora do cor, né?  
**Ronaldo Dias:** E tem que ver, sei lá, o que ainda é usado hoje, né? Porque, sei lá, não sei como é que tá a application de de auto, mas a application de home tem número de filhos da pessoa.  
**Eduardo Costa:** Isso.  
**Ronaldo Dias:** Eh, a gente nem pede isso, mas há um, sei lá, no mínimo 5 anos. Eu não, desde que eu entrei aqui não se pede essa informação, mas ela existe numa piada na tabela.  
**Aurelio Saraiva:** É, então tem que tomar cuidado para não fazer uma migração mais isso, né? Sì.  
**Ronaldo Dias:** Exato.  
**Eduardo Costa:** É, aí tem abordagens, né, de fazer todo um trabalho prévio ou tipo, conforme a gente decida atuar em um contexto do tipo, ah, agora eu vou trabalhar tudo que são veículo, né, tudo que são dados de veículo. Aí com certeza o primeiro passo é ter todo esse levantamento para depois ir fazendo o desenvolvimento ou faz os dois em paralelo, não sei. É, mas de qualquer forma acho que tem que a gente tem que explorar e decidir a a estratégia que a gente iria sugerir pro time, né, que essa questão de mudar todas as entidades, criar alguma coisa nova, refaturar não os fluxos.  
   
 

### 00:44:52

   
**Eduardo Costa:** Então tem alguns caminhos possíveis. Yeah. que eu acho que tá gerando mais receado do tempo que a gente tem.  
**Ronaldo Dias:** Eh, que tudo parece é tudo parece trabalhoso, né? V. Acho que com exceção de documents que é mais simples.  
**Eduardo Costa:** M.  
**Aurelio Saraiva:** Ah. eh que me parece que eh se a gente focar em uma única único componente de plataforma, a gente já vai ficar o quarto inteiro.  
**Ronaldo Dias:** Mas se a gente ficar falando de documents é simples, mas Aham.  
**Aurelio Saraiva:** Isso é é tirando document, né? Mas é que aí o document a gente tinha colocado como primeiro só para poder aquecer o time, né? É.  
**Eduardo Costa:** Eu acho que de todos eles, o que teria o, para mim, se eu fosse escolher um em termos de resultado ser os dados de pessoa, tipo, é muito melhor centralizar dados de pessoa comparada de asset e o da application e o de document isolado assim, tipo, acho que pode ser bom para ser um primeiro passo ou se ambientar em relação a algumas coisas, mas é onde tem um ganho menor assim também, eu acho, de utilização.  
**Ronaldo Dias:** É, pensando em cross creditas, o mais relevante é a pessoa, né?  
**Aurelio Saraiva:** É, tem um time para isso já, né?  
   
 

### 00:46:28

   
**Eduardo Costa:** M.  
**Ronaldo Dias:** É. É, então acho que aqui acho que não tem muito um caminho a não ser desbravar um pouco, né? Mas parece fazer sentido pelo menos o racional da gente começa por documentos para esquentar o time e na sequência pessoas, certo? Porque se aí acab se acabou o tempo, pelo menos a gente conseguiu fazer o aonde teria o maior impacto de valor. Provavelmente que a gente quer todo, mas não sei se a gente vai ter um menos que a gente pense algo aqui diferente e um caminho mais simples direto.  
**Aurelio Saraiva:** Uhum. É, mas se, por exemplo, se a gente fosse focar em um único componente, né, basicamente aí, eh, o Janin talvez iria para top document, né, já focaria para direto já, né, eh, já nem desviaria um timinho de de atenção.  
**Eduardo Costa:** é que se correr o risco e só entregar document, eu acho que é uma entrega muito pequena, sabe? Eh, se só entregar a pessoa, eu acho que é bem melhor assim ainda.  
**Aurelio Saraiva:** É, até até até porque ela tá alinhada com com outras estratégias de acreditos, né?  
**Eduardo Costa:** Yeah.  
**Ronaldo Dias:** Ja.  
**Aurelio Saraiva:** Então ela tem benefícios aí. Perdo.  
**Eduardo Costa:** Não concordo não.  
   
 

### 00:47:52

   
**Eduardo Costa:** Você vai falar que eh quando os dados de fato vão ser reaproveitados, né, quando eles estiverem na versão nova lá de person, né, que é V2. Só que para você usar V2 tem que usar V1. Então, faz faz parte aí da estratégia que a gente quer para todo mundo. Ok.  
**Ronaldo Dias:** Agora o ponto é, conseguimos, sei lá, chegar no plano porque querendo no documents dá um tempo pra gente respirar de planejamento e correr mais atrás. Será que a gente chega até quarta-feira com caminho focando direto em Persons? Parece que Persons é o melhor caminho, então concordo. Mas será que a gente vai ter tempo hábil nessa estratégia toda para person até quarta-feira para iniciar com o time? Esse era a vantagem de ter uma uma inicial mais simples, né?  
**Aurelio Saraiva:** É que acho que a gente precisa entrar no detalhe, tá? Assim, eu acho que maior dúvida aqui é beleza, a gente pode se fica perto e a gente envolve envolve o time já, né?  
**Ronaldo Dias:** Угуm.  
**Aurelio Saraiva:** E aí o que a gente só tem que decidir é ou pelo menos tentar entender é se a gente vai pro modelo de requisição via data, viadapter, né, ou se a gente vai pro modelo centralização de dados, né, ou sei lá, outra estratégia.  
   
 

### 00:49:42

   
**Ronaldo Dias:** pensar. de pessoa de alta é muito complexa, tem muita coisa. Eu conheço S.  
**Eduardo Costa:** É, tem a entidade centralizada, né, que é, acho que é BKF People, que ela tem duas entidades adicionais, igual você falou que é de employment e endereço, só que idade de pessoa ele é replicado em outras tabelas também. Tem umas tabelas de crédito, umas tabelas de tipo da C loance, da CCB. Então, tipo, se a ideia for migrar todos os lugares que tem algum dado de pessoa ali, aí são algumas entidades diferentes, volta aquele problema, né? O dado tá espalhado.  
**Aurelio Saraiva:** Ah.  
**Eduardo Costa:** No naquele documento que eu mandei lá, que é dados no cora, serem migrados por plataforma, eh, o que tem lá é só um primeiro nível do estudo, né? dizendo assim, por exemplo, a eh a princípio dados de participante estão contidos nessas tabelas, não significa que aquelas tabelas só têm dados de participantes, às vezes é uma parte dela.  
**Aurelio Saraiva:** อ  
**Eduardo Costa:** Aí isso também teria que entrar num detalhe do tipo, ah, essa tabela aqui, ó, é análises, data crederence das 30 das 30 colunas, eu tenho 10 colunas que são do contexto de participante.  
   
 

### 00:51:17

   
**Eduardo Costa:** Então elas possivelmente esses dados a gente vai migrar para outro lugar. Então eh esse detalhamento assim até em nível de tabela a gente não tem, né? Isso ajudaria na hora de implementar também. Yeah.  
**Aurelio Saraiva:** alguma ideia aí de experiências passadas de imigrações?  
**Eduardo Maçan:** Olha, a gente fez um domínio só, né? Então, a última grande migração que eu fiz, então era basicamente person, bom, primeiro a gente fez uma e e lá a estratégia foi reescrever, né? Reescrever mantendo contratos, né? Tá? Então assim, a gente mudou a tecnologia, mudou as coisas, mas a maior parte dos contratos a gente buscou preservar. Então aqui a a questão toda é acesso direto a banco, né? Lá a gente já tinha alguma coisa por uma boa parte por API. Então, então não sei, não consigo ver nenhum pattern assim que pudesse ser reaproveitado da minha última grande. O que a gente fez lá foi no caso de do Persons da Globo, né? Ah, a gente manteve as pessoas escrevendo na antiga e aí a dependendo do sentido da sincronização, a gente usava fila. para replicar o que tava acontecendo e dependendo a gente usava o gancho da própria chamada de API para chamar as duas APIs ao mesmo tempo, né?  
   
 

### 00:53:04

   
**Ronaldo Dias:** Ja.  
**Eduardo Maçan:** Mas aqui a gente tá falando de mudança de estrutura no no nas entidades por baixo, né? Então, tava pensando no máximo que a hora que vocês estavam falando ali de, sei lá, se a gente tivesse um uma espécie de proxy ali, em que todo mundo consultava sempre a partir do proxy e esse cara cuidava de fazer a cuidaria de fazer a tradução entre entre os diferentes modelos ali, entre salvar as coisas nos lugares certos e ler dos lugares certos para isolar o core, né? Mas sei lá, acho que a complexidade dessas coisas é bem alta.  
**Ronaldo Dias:** É, esse foi o caminho de home, só que esse acho que não cabe em três meses.  
**Aurelio Saraiva:** เ  
**Ronaldo Dias:** A gente um proxa no meio do caminho. Eh,  
**Eduardo Maçan:** É o de home eu tenho, eu ainda, acho que eu e o Aurélio, a gente ainda não tá assim 100% seguro de que o modelo de eh coreografia versus orquestração ali que home tá uma coreografando, né? Tipo, cada entidade ali é responsável por fazer sua parte e chamar a próxima.  
**Ronaldo Dias:** sim.  
**Eduardo Maçan:** Eu também não tenho muita certeza se esse é o o melhor caminho para para seguir assim pro para acreditos como um todo, mas é outra discussão.  
**Ronaldo Dias:** Ah, ponto de dúvida aqui.  
   
 

### 00:54:43

   
**Ronaldo Dias:** Hoje quando a gente modifica, sei lá, modifica a people, eh, como que tá sendo atualizado em plataforma? Tipo, tem eventos internos do core que propagam para atualizar ou quem atualiza tem o controle no use case? Como que tá sendo essa atualização com plataforma hoje?  
**Eduardo Costa:** Tem duas formas dos dados serem atualizados. Tem a partir de etapas eh da esteira. Então, tipo assim, ah, eu fiz uma análise de crédito, eu terminei a pasta, iniciei informalização, então tem um serviço à parte que ele vai ouvindo nesses eventos e ele faz a sincronização.  
**Aurelio Saraiva:** M. M.  
**Eduardo Costa:** É assim que começou, né? O problema disso é que deixa gaps, né?  
**Ronaldo Dias:** Ага.  
**Eduardo Costa:** Então, se alguém abrir o MDO e só atualizar um dado, não necessariamente isso faz mudar a etapa da esteira. Aí tem uma implementação no cor também que dependendo de quais dados forem alterados, dependendo de quais dados, em quais tabelas é o mapeamento que tá lá, o core emite um evento dizendo assim: "Meu genérico data changed, é uma coisa do tipo, ah, eu atualizei um dado que talvez faça sentido você sincronizar". Aí tem esse serviço que reage a isso e faz a a assim que for, assim, ele não tenta interpretar o que foi alterado, ele eh e como que é assim que, né, esse serviço à parte, ele pergunta pro core assim, me dá a visão atual dos dados de pessoa, de asset, de l application, o core responde e esse componente vai lá em plataforma e salva, né?  
   
 

### 00:56:17

   
**Eduardo Costa:** Então tem essas duas abordagens, tipo etapas da esteira e e esse e o core avisa que algum dado foi foi atualizado. Ja.  
**Ronaldo Dias:** tá pensando alto aqui. Eh, será que não faria sentido a gente até com um evento transitório, tá? Não pensei muito a respeito. Se a gente colocar eh hoje estão para só para alguns campos específicos, né? Se a gente mudar para falando de person, né? Para tudo que modificar person, a gente atualiza a plataforma full semo critério e e atualiza também o que tem só o que foi modificado no no core primeiro passo, né? No segundo passo, a gente vai ter já vai garantir que todos os pontos estão atualizando, porque hoje não está, né? Esse já é um primeiro ponto. A escrita, a gente levou todos os pontos por plataforma. Eh, eu acho que com isso a gente consegue também já na sequência, se a gente colocar um log, alguma coisa, ir logando quem tá a leitura, né? Então, daria para ir gradativamente reapontando a leitura. Ao invés de usar a base que do corect, aí a gente fica sempre dependente de plataforma, a gente não usa a nossa réplica interna.  
**Eduardo Maçan:** Ax, a leitura tem que ser sempre da plataforma, né? E aí a gente, tipo, forçaria essa a replicação sempre que alguma coisa no core mudasse.  
   
 

### 00:57:45

   
**Ronaldo Dias:** Exato. É que hoje e faz o core como está a plataforma na hora da leitura.  
**Eduardo Maçan:** Faz o core, consultar a plataforma também.  
**Ronaldo Dias:** O ponto é como a gente tem muitas entidades diferentes e elas estão desincronizadas, tem que ter um trabalho pra gente mais complexo pra gente casar. Talvez não seja o fim do mundo, ficar um pouco mais lento, obviamente, mas sempre mandar a full de persono de person. Depois a gente vai gerenciando como que a gente lida para atualizar só a diferença. Não sei se ajuda de alguma forma aqui ou se vocês entenderam a minha ideia.  
**Eduardo Costa:** Tipo aquele levantamento que tem, sei lá, umas 20, 30 tabelas, a gente estaria sempre reagindo a mudanças nessas tabelas, talvez interpretando alguns campos ali.  
**Aurelio Saraiva:** Ok.  
**Eduardo Costa:** Primeiro passo é esse, né, para para conseguir salvar. Ла.  
**Ronaldo Dias:** Só que acho que aí pensando em evolução, se a gente coloca eh a gente consumindo, reagindo à edição dessa tabela na na edição da tabela em si, a gente tem dificuldade depois para virar a chave ao contrário, né? Porque a dependência tá no dado. Então tem que tá em quem escreve na tabela, na classe que escreve na tabela. Antes de escrever na tabela, tem que teria que sincronizar com core, sabe?  
   
 

### 00:59:04

   
**Aurelio Saraiva:** É, então aí é que eu eu tinha pensado em fazer isso a nível de games, né, também sabe?  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** Eh, sem sem sincronização, né? Mas primeiro fazer uma requisição de escrita e depois persistir internamente, né?  
**Apresentação de Aurelio Saraiva:** Er  
**Aurelio Saraiva:** Se for o caso da Rob, né, ou sei lá, que é o que a gente tinha comentado ali anteriormente de usar o também o adap dele, né, de acesso ao banco de dados repositório.  
**Ronaldo Dias:** É porque tando no nível de us case, você tá uma camada mais para cima, você consegue às vezes englobar algumas chamadas ali, né? algumas ao invés de fazer três chamadas talvez como se tivesse uma adapter, três ou várias ali, você pode estar numa camada um pouco acima e fazer uma só, né? Tem uma vantagem, mas tem que entender um pouquinho mais o que tá acontecendo por debaixo, né? Você tá no adapter, você não precisa se preocupar tanto, você já tá muito perto de quem de onde salvaria ali, né? Aí é um tradeoff, mas os dois são viáveis.  
**Eduardo Costa:** Eh, eu vou precisar em um outro papo aqui. Eh, a gente depois tem, acho que depois a gente pode criar um canal, né, alguma coisa assim. Aí dá para ir se atualizando por lá.  
**Ronaldo Dias:** Tem o canal do Tiger Team Leadership, não sei se o nome ficou bom, a gente pode renomear depois, mas acho que vocês já estão nele, não tão?  
**Eduardo Costa:** Eu acho que eu não tô. Qualquer coisa, você puder me colocar lá.  
**Ronaldo Dias:** Já coloco lá.  
**Aurelio Saraiva:** Ah, falou, eu vou sair também, gente. Eu vou dar uma pensada aqui.  
**Eduardo Maçan:** Posso pegar você rapidinho?  
**Aurelio Saraiva:** Claro. Vai lá.  
   
 

### A transcrição foi encerrada após 01:01:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
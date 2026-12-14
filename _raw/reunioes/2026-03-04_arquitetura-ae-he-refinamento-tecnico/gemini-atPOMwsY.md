# ð Observações  

 4 de mar. de 2026

## \[Arquitetura AE/HE\] Refinamento Técnico

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br) [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com)

Anexos [\[Arquitetura AE/HE\] Refinamento Técnico](https://www.google.com/calendar/event?eid=NHR0ajJvdmxkZmtiMGRqNmM2ZmFnam1mbm1fMjAyNjAzMDRUMTgwMDAwWiByZW5hbi5zYW50b3MyQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.hk7zp1m0rcq1) 

  

### Resumo

Renan Santos e Vinicius Rodrigues discutiram a estrutura de *steps* e a criação transacional da *Low Application* (LAP), com Aurelio Saraiva sugerindo um processo SQS para lidar com a criação de *person*, *asset* e LAP de forma sequencial. Houve um alinhamento sobre o fluxo do orquestrador após a criação da LAP, com Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) detalhando a conexão entre a análise de crédito em *background* e a criação de ofertas, enfatizando que o orquestrador lida com a visão de negócio (aprovado/rejeitado). Por fim, Vinicius Rodrigues e Aurelio Saraiva alinharam a necessidade de criar um novo repositório com as configurações de infraestrutura (Kafka e SQS) ajustadas, após Vinicius Rodrigues finalizar um *bump* de segurança.

### Detalhes

  - **Visão Geral da Estrutura de Etapas (Steps)**: Renan Santos explicou que o Long Application deve retornar quais são as tarefas, buscando o fluxo de trabalho no orquestrador. A \*low application\* armazena o status de cada etapa e fornece essa visão, que se assemelha a uma \*timeline\*, ao \*back-end for front-end\* (BFF) ([00:00:00](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.v1a5qh1r0wqb)). O \*front-end\* deve saber qual tela mostrar em um dado momento e tem a inteligência para decidir a próxima tela a ser exibida, não dependendo de qual \*step\* está concluído ([00:01:24](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.vq5romisc5lq)).
  - **Segmentação e Análise em Arquitetura**: Vinicius Rodrigues afirmou que eles já começaram a implementar algumas tesques de \*back-end\* discutidas no \*refinement\* anterior, mas não avançaram em outros pontos. Renan Santos destacou que houve discussões sobre segmentação e a necessidade de criar um serviço automatizado. O próximo ponto principal de conversa seria a criação da \*low application\* ([00:02:36](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.up4camokdjww)).
  - **Criação Transacional da Low Application (LAP)**: Vinicius Rodrigues detalhou o fluxo de criação da \*Low Application\* (LAP), que envolve pegar dados de \*acquisition\* para alimentar \*person\* e \*asset\* de forma transacional. Se ocorrer uma falha, por exemplo, ao gravar em \*person\*, o fluxo deve entrar em \*retry\*. Há o entendimento de que não haveria problema se a LAP ficasse defasada, já que os recursos são versionados e isso não tem um impacto direto ([00:03:47](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.4xx3nhceiy93)).
  - **Sugestão para o Processo Transacional (SQS)**: Aurelio Saraiva sugeriu que o processo de criação da LAP fosse um processo SQS, podendo realizar as três operações (\*person\*, \*asset\*, LAP) em sequência no mesmo processo. Caso ocorra um erro, o processo volta para a retentativa, gerando novas versões dos dados, o que não é considerado um problema ([00:05:03](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.q7gqmd587diq)).
  - **Detalhes da Criação de Asset e Consulta ao Birô**: Vinicius Rodrigues perguntou sobre a escrita de dados para \*asset\*, mencionando que Aurelio Saraiva havia comentado sobre um fluxo em que o birô carregava os dados ([00:06:00](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.bho5b0ytrav9)). Aurelio Saraiva explicou que o \*asset\* de V1 usa a placa do carro informada pelo cliente para criar o ativo, batendo na API \*veículo\* que consulta o birô enfocar, e isso deve persistir todos os dados necessários para rodar políticas e ofertas ([00:06:49](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.cgebgvixlifu)).
  - **Verificação de Dados Necessários para Políticas**: Aurelio Saraiva enfatizou que é crucial verificar se todos os dados salvos em \*assets\* após a finalização do processo são suficientes para rodar as políticas e ofertas ([00:06:49](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.cgebgvixlifu)). Se o birô não fornecer alguma informação que está vindo de fora, será necessário implementar um \*PATCH\* para inserir o valor. Vinicius Rodrigues acredita que não haverá impedimentos para rodar as políticas iniciais, pois hoje os dados complementares são inseridos depois, algumas vezes pelo consultor ou por políticas ([00:07:50](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.avpibxuzp30o)).
  - **Requisição Síncrona para Criação de Asset**: Vinicius Rodrigues questionou se a requisição para criar o \*asset\* via \*buy operation\* é síncrona e rápida o suficiente para bater no birô ([00:07:50](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.avpibxuzp30o)). Aurelio Saraiva confirmou que é síncrona e não deve demorar muito, pois é a mesma API usada nas consultas atuais do \*core\* ([00:08:52](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.c8hb9810ilwo)).
  - **Marcação de Conta Recém-Criada em Acquisition**: Vinicius Rodrigues mencionou a necessidade de conversar com a equipe de \*Acquisition\* para implementar uma marcação indicando que a conta é recém-criada ([00:08:52](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.c8hb9810ilwo)). Renan Santos sugeriu que Aurelio Saraiva poderia alinhar isso com a equipe, pois Vinicius Rodrigues está focado no \*back-end\* e para não acumular tarefas. Aurelio Saraiva concordou em realizar essa tarefa para acelerar o processo ([00:09:57](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.i2qcesmslotf)).
  - **Priorização da Implementação e Testes**: Aurelio Saraiva aconselhou Vinicius Rodrigues a seguir o fluxo de implementação e realizar os testes como se a variável de conta recém-criada já existisse ([00:09:57](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.i2qcesmslotf)). Vinicius Rodrigues confirmou que é isso que eles estão fazendo, assumindo a existência do campo para posterior troca sem problemas ([00:10:44](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.yhhsj2lfo976)).
  - **Discussão Sobre o Épico para Criação da LAP**: Renan Santos sugeriu que as tesques relacionadas à identificação de dados e criação da LAP fossem agrupadas em um novo épico, como "novo \*back-end\*", pois não são mais apenas sobre segmentação. Vinicius Rodrigues concordou que após a criação da LAP, a tarefa não é mais segmentação e um novo épico pode ser criado para as primeiras regras de negócio ([00:11:29](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.r126j28uslty)).
  - **Configuração e Cópia do Repositório Offers**: Vinicius Rodrigues apontou que o projeto \*offers\* pode precisar de configurações mínimas e que a estrutura é similar à de \*loans\*, consumindo eventos Kafka e delegando para SQS. Aurelio Saraiva sugeriu criar um novo repositório ou fazer uma cópia do \*auto-loan\* para evitar reconfigurações, como telemetria e \*stages\* ([00:13:23](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.1hxzfo5iz764)).
  - **Ajustes de Segurança e Configuração da Infraestrutura**: Marcelo Rodrigues (Marcelinho) sugeriu que, antes da cópia, Vinicius Rodrigues finalize o \*bump\* para corrigir a questão do Spring Security ([00:14:34](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.3ssilr1g2z4p)). Aurelio Saraiva se comprometeu a criar o repositório, configurar a infraestrutura de Kafka, credenciais e SQS assim que fosse avisado que o ajuste de segurança estava pronto ([00:15:20](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.8b599b9f0jln)).
  - **Fluxo de Análise de Crédito e Ofertas no Orquestrador**: Aurelio Saraiva detalhou que, após a criação da \*Long Application\*, a primeira ação é a análise de crédito em \*background\*, que deve retornar para a \*Long Application\* quando finalizada. Se aprovada, uma tarefa de \*offers\* é liberada, sendo essa uma tarefa do usuário e não automatizada, permitindo que o cliente selecione uma oferta ([00:16:11](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.5b8k3g1dqer0)).
  - **Conexão entre Análise de Crédito e Oferta**: Houve uma discussão sobre se a oferta já é garantida após a aprovação do crédito em \*auto\*. Marcelo Rodrigues (Marcelinho) e Renan Santos afirmaram que, atualmente, é verificado se existe pelo menos uma oferta antes da análise de crédito ([00:17:13](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.9yjtmdwyw97v)). Aurelio Saraiva sugeriu que, se o preço não conseguir gerar uma oferta válida, o retorno da análise de crédito deve ser rejeitado, mesmo que a política tenha aprovado ([00:26:23](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.nhpo8oepserw)).
  - **Granularidade do Orquestrador e Eventos de Domínio**: Marcelo Rodrigues (Marcelinho) expressou preocupação de que combinar a análise de crédito e a validação de oferta em uma única \*step\* pode fazer perder a granularidade do erro ([00:27:15](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.1kw2se4qjxax)). Aurelio Saraiva esclareceu que o orquestrador lida com a visão de negócio (aprovado/rejeitado/erro), e a granularidade do erro interno (falha no crivo ou \*pricing\*) é responsabilidade do serviço de \*long offers\* ([00:28:04](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.kq9htpdfxopc)).
  - **Observabilidade e Tracing (Micrometer)**: Marcelo Rodrigues (Marcelinho) levantou a questão da observabilidade granular por meio de \*domain events\* para identificar falhas específicas, como problemas com o \*crivo\* ou \*pricing\* ([00:28:40](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.s0y6vyqugnut)). Vinicius Rodrigues mencionou que, com o Micrometer no Spring Boot 3, a integração deveria ser direta com o \*vendor\* (como Datadog) sem comunicação direta ([00:29:51](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.4lgryhpjh4e)).
  - **Fluxo de Eventos e Mudança de Status da LAP**: Renan Santos desenhou o fluxo onde a \*Decision\* emite um evento, \*Application Offers\* escuta, e, se o crédito for aprovado, o \*Application Offers\* atualiza o \*status\* da etapa de crédito na LAP e verifica a existência de ofertas no \*Pricing\* ([00:31:01](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.7hi57sx9cu1j)). Se houver oferta, ele cria uma \*step\* "Offer Pending". Se não houver, o \*status\* é \*reject\* ([00:32:21](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.c7ieeu28zryw)).
  - **Orquestrador, LAP Created e Step Created**: Aurelio Saraiva corrigiu o fluxo inicial, esclarecendo que \*Long Offers\* não escuta o evento "LAP Criada"; em vez disso, a \*Law Application\* inicia o orquestrador, que, por sua vez, cria uma tarefa do tipo "análise de crédito". \*Long Offers\* escuta o evento "step criada" do tipo análise de crédito ([00:34:11](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.a8wqswouaz6p)).
  - **Responsabilidade pela Criação da LAP**: Houve uma discussão sobre a centralização da criação da LAP em \*Offers\*. Aurelio Saraiva argumentou que \*Offers\* deve calcular a oferta, e que a criação da LAP deve ocorrer em outro contexto, desassociando a criação da LAP de \*Offers\* ([00:35:04](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.kqu6wp1njjw1)). O orquestrador deve escutar "LAP Created" e iniciar o \*workflow\*, independente de onde a LAP foi criada, para garantir flexibilidade ([00:35:50](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.lb0nvs3cxvjw)).
  - **Atualização de Step e Consistência do Crédito Aprovado**: Renan Santos confirmou o fluxo em que \*Offers\* escuta o \*step\* "Credit Pending" e aciona o \*Crivo\* ([00:37:24](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.8c3avela2u7i)). Aurelio Saraiva afirmou que o próprio \*Offers\* deve concluir sua tarefa, e o ideal é que ele marque a etapa como aprovada ou rejeitada para o orquestrador tomar as decisões seguintes ([00:38:16](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.656pot2rb9vx)).
  - **Separação de Componentes Front-End**: Renan Santos levantou a questão de ter um único componente para crédito (loading) e ofertas, ou separá-los ([00:44:54](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.avdii04f3av1)). Ele concluiu, com apoio de Aurelio Saraiva, que é melhor manter os componentes de crédito e oferta separados no \*front-end\* para melhor orquestração e desacoplamento ([00:46:05](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.7198xrvh2okw)). Renan Santos instruiu Mari a focar primeiro na tela de oferta ([00:47:06](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.anwc0xrtgheo)).
  - **Configuração de Acesso ao SQS no Back-End**: Vinicius Rodrigues perguntou se era necessário se preocupar com credenciais de acesso ao SQS no \*back-end\*. Marcelo Rodrigues (Marcelinho) explicou que o \*account YAML\* define as permissões ([00:48:08](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.6c7wzr9v8tdr)). Aurelio Saraiva destacou a obrigatoriedade da biblioteca \`Spring Cloud AWS\` para que o Spring Boot consiga ler automaticamente a autenticação injetada pelo Kubernetes, evitando a necessidade de configurar credenciais manualmente ([00:49:58](https://docs.google.com/document/d/1WN47ju9lw5-3kpAkJlnFscMFYiIzzrP4PLkatPOMwsY/edit?ouid=108913238464406425154#heading=h.ll2tnsuahbc3)).

### Próximas etapas sugeridas

  - Aurelio Saraiva irá alinhar com o time de Acquisition a marcação de conta recém-criada (Jon B) e puxar a definição do campo, atualizando a informação na reunião semanal.
  - Aurelio Saraiva irá criar o repositório de Offers com a cópia do projeto Auto Long, incluindo a infraestrutura (Kafka, credenciais e SQS), após Vinicius Rodrigues fechar a correção ('bump') do Spring Security.
  - Vinicius Rodrigues irá fechar o 'bump' (correção no Spring Security) e verificar a necessidade de usar a biblioteca \`Spring Cloud AWS\` para o projeto acessar a fila SQS em stage.
  - Aurelio Saraiva irá fazer um double check com o time de Price para confirmar a visão sobre a política de análise de crédito e a geração de ofertas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=l2AzuMk6fvzOoMJnpg6sDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## \[Arquitetura AE/HE\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Vinicius Rodrigues:** Ah.  
**Renan Santos:** Eh, para pegar step, ele precisa saber qual que é a step que o usuário tá para saber qual tela mostrar, para qual tela redirecionar, enfim, algo desse tipo. Ah, o Long Application teria essa responsabilidade de retornar aqui o quais são as tesques, tá? Mas ele buscaria lá no orquestrador para saber qual que é o workflow. Então, a gente tem dois pontos aqui. Eu preciso saber, o front precisa saber qual cora, então quais são todas as etapas que aquele cliente vai passar, visão futura. Eh, e a low application ela não sabe, então ela precisa buscar o orquestrador. Aí, somado a isso, eu também preciso saber o status de cada etapa. Aí entra low application. Low application tem a informação do status de cada etapa. Aí ele vai responder pro BF com essa visão, uma estrutura com todas as etapas e o status de cada uma naquele momento. Muito parecida com a timeline. A Mari acho que não chegou a ver, não sei se já é uma documentação de alta, mas o Vin conhece ali aquela estrutura de timeline que a gente tem, né, que já é hoje é inclusive uma simplificação das da Lication. Então seria algo bem parecido com isso, num nível menor, né?  
   
 

### 00:01:24

   
**Renan Santos:** Mas até usei os mesmos exemplos aqui de nome que a gente usa na timeline lá para simplificar, mas seria isso aí. o front sabe qual tela mostrar naquele momento. Eh, e aí tem a questão de coisas em paralelo, né? Então, e aqui eu dei um exemplo de etapa de crédito, né? Mas digamos que a gente estava na crédito aprovado, a gente teria oferta, identity, todas essas etapas aqui, a gente teria elas num status de pending e o front poderia decidir essa essa inteligência de qual é a próxima tela que eu vou mostrar. Aí o front teria, ele não precisa depender da step e falar para ele qual que tá, qual que tá concluído ou não para ele saber a próxima. Nesse grupo aqui, o front decide o que que ele exib ou não. Uma vez que tudo isso aqui tá concluído, aí sim, crédito é uma etapa que ela depende dessas. Então o front teria que esperar para acionar a parte de crédito daí. Acho que em resumão foi isso que a gente discutiu ali. E isso aqui eu até fiquei na dúvida se a gente manteria ou não, tá? Mas vou deixar só uma derrogação aqui para lembrar de discutir depois.  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Renan Santos:** Boa. Você tem alguma parada que você quer trazer aí de arquitetura aqui?  
   
 

### 00:02:36

   
**Renan Santos:** Visão? Alguma tese, alguma  
**Vinicius Rodrigues:** Cara, doid back ainda não,  
**Renan Santos:** dúvida?  
**Vinicius Rodrigues:** tá? Acho que a gente já começou implementar algumas daquelas que a gente discutiu no último refim, eh, mas ainda não avançamos para outros pontos que ainda possam surgir dúvida.  
**Renan Santos:** Boa. A gente falou da segmentação bastante, né? Não sei se tem tesques já para tudo.  
**Vinicius Rodrigues:** Ка.  
**Renan Santos:** E falamos do análise de não, esse aqui, né? Acho que acho avançou mais criar serviço auto  
**Vinicius Rodrigues:** avançou. É, acho que agora o próximo ponto que acho que vale a pena conversa aqui é é sobre a  
**Renan Santos:** lá.  
**Vinicius Rodrigues:** criação da low application, né? Porque quando, beleza, no primeiro no pré-filtro, assim que a gente identificar que o lead pode seguir, a gente vai eh vai enfilerar essa mensagem, né? E em background a gente vai fazer a criação da Lication, que é o meu V é basicamente pegar os dados de aquision e alimentar a application e asset, correto? Eh, acho que a gente ontem, acho que ontem a gente conversou sobre as versões que devem ser usadas, né? Então, o aplicate tudo bem, person a gente tem uma tarefinha para ver se se não tá faltando nenhum campo.  
   
 

### 00:03:47

   
**Vinicius Rodrigues:** E aí a gente faria isso de forma transacional. Eh, eh, então a gente, eh, a gente salvaria primeiro person, depois eh, pegaria as versões geradas e armazenaria na low application. Acho muito parecido com que a gente faz no platform, né? Então, esse esse transacional ele ele salva tudo e e e a e a etapa final é consolidar isso na na low application. E aqui tem algum alguns pontos, né? Por exemplo, pode ser que fale durante que fale, por exemplo, na operação de escrita para person. Eh, e aí não tem muito o que fazer, né? Não dá para dar rollback, mas aí a gente caia no fluxo de tentativa, talvez, e tentaria de novo. E aí pode ser que potencialmente eh se o erro persistir, por exemplo, ao gravar em low application, a gente teria os dados em Pon e ass preenchidos, mas mas a low application ficaria defasada. A gente entende que não tem nenhum problema quanto a isso, né? dado que é uma dado que são eh recursos eh eh versionados e que não tem um impacto direto para ninguém, né? Essa versão que não tá consolidada a modo application. Opa, pode falar.  
**Aurelio Saraiva:** Eh, uma sugestão é que isso aí fosse um processo SQS, né, para fazer isso,  
   
 

### 00:05:03

   
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** né,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** tipo, assim, e pode fazer os três em sequência no mesmo processo, tá? Não tem problema, tá? Porque assim, vamos supor, escreveu imperso, tá? Gerou a versão dois, tá? Aí tentou escrever em as, deu um erro, né? Vai voltar pro para eh paraa retentativa, né? Vai tentar fazer um retry e vai voltar pro começo do fluxo, né?  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** Escrever em pers vai gerar a versão três. Agora eu estava na versão dois,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** tentou novamente, deu erro, vai voltar para novamente, vai voltar para personar a versão 4, passou ass agora, tá? foi para LAP, LAP deu erro, ou seja, então não tem problema, ele tem as versões ali, tá? E no final é é a última versão que deu, que gerou, tá? Mesmo que mesmo que já tenha executado cinco vezes, tá? Eh, a etapa anterior de uma tipo de persons, né?  
   
 

### 00:06:00

   
**Aurelio Saraiva:** Não, não é um problema, tá? essas múltiplas versões  
**Vinicius Rodrigues:** Perfeito. Eh,  
**Aurelio Saraiva:** aí.  
**Vinicius Rodrigues:** para escrever em em person já conheço bem porque a gente fez um pouco disso no no core migration,  
**Marcelo Rodrigues (Marcelinho):** Yeah.  
**Vinicius Rodrigues:** né? Agora para escrever para asset,  
**Renan Santos:** M.  
**Vinicius Rodrigues:** eh, temos alguma ressalva? Eu vi que lá tem um inpost que basicamente vai receber esses dados. Mas acho que ontem você, ô Aurélio, você comentou que tem algum fluxo de que que é o birô que que carrega os dados. Eh, eh, mas nesse ní de esteira tem algum algum detalhe que a gente precisa conhecer?  
**Aurelio Saraiva:** Cara, a princípio, eh, sim. Quer ver? Deixa eu vou compartilhar aqui rapidinho. Não precisa compartilhar não. Acho que ele assume a tela. Já saí. Vocês estão vendo minha tela aí,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** né? Ó. Ã, as de V1,  
**Renan Santos:** Sì.  
**Aurelio Saraiva:** tá?  
   
 

### 00:06:49

   
**Aurelio Saraiva:** Você vai usar isso aqui para criar o, tá? Eh, e aí você vai passar aqui e qual que é a placa do carro que ele informou lá na frente. Com base na placa do carro, né? Ele vai criar o asset, ele vai bater lá no birô que é da enfocar, tá? Eh, na verdade eu acho que ele, se não me engano, tem que dar uma olhada no código ali, tá? Mas eu com certeza que ele bate na na veícula PI, tá? Que é de alta já. Ele vai lá, bate, né? Pega a placa e ele vai criar o Automaticamente com todos os detalhes do carro, tá? O que tem que verificar aqui é, cara, todos os dados que eu tô salvando dentro de assets, né, nesse processo aqui, após a finalização, é tudo que eu preciso para rodar política, offers e tudo mais. Então, é isso que tem que fazer, se depara, tá? Por quê?  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** Porque eh talvez essa informação já tenha na no birô e a gente só não tá persistindo, né?  
**Vinicius Rodrigues:** Uhum.  
   
 

### 00:07:50

   
**Aurelio Saraiva:** Ou se ou se é uma informação que o bureô não tem, mas o que o tá vindo de fora, né? A gente vai ter que implementar aqui um PET, né? Para inserir esse valor, tá?  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** Então acho que isso é o detalhe que tem que ter que observar aqui, tá?  
**Vinicius Rodrigues:** Eu é bem provável que já funcione porque hoje no leitad a gente pede o mínimo necessário ali sobre o veículo, né? informações complementares são imputadas depois e as e muitas delas pelo próprio consultor. Então, e algumas por políticas também, por exemplo, cor do veículo é branco porque vem da política de análise de veículo, mas acho que para rodar as políticas iniciais acho que a gente não vai ter, acredito que não vamos ter eh eh nenhum nenhum impedimento. Aí uma pergunta, Aurélio, essa essa essa requisição para criar ali pelo buy operation, ela é síncrona, né? Apesar de ter focar por baixo dos panos, é algo rápido, suficiente para bater no birô, pegar os dados e preencher, correto ou não?  
**Aurelio Saraiva:** Eh, é síncrono, tá? Eh, é síncrono. Eh, tempo eu não sei,  
   
 

### 00:08:52

   
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** tá? Não deveria ser muito tempo, porque a mesma IPI que tá sendo usada no core hoje na nas consultas de várias coisas, tá?  
**Vinicius Rodrigues:** Ah,  
**Aurelio Saraiva:** Então,  
**Vinicius Rodrigues:** legal.  
**Aurelio Saraiva:** a latência deveria estar baixa aí, tá? Eh, mas assim, eh, não tem muito o que fazer. Aí a gente, se tiver com problema de latência, a gente tem que ir ali e resolver, né?  
**Vinicius Rodrigues:** Não, ótimo.  
**Aurelio Saraiva:** Não, não necessariamente a gente,  
**Vinicius Rodrigues:** Não,  
**Aurelio Saraiva:** né? Eu tenho o time de lá agora responsável por isso.  
**Vinicius Rodrigues:** sim. Boa. É, então acho que a gente consegue chegar eh facilmente nessa etapa de ter a LAP criada, né, que é o entry point lá pro serviço de orquestração. Eh, e uma uma um único detalhe que que eu preciso aqui resolver é conversar lá com o pessoal de Acquisition para fazer aquela marcação lá que a conta foi recém criada, que é o que a gente precisa para decidir se é uma conta nova ou não. Eh, aí eu vou vou alinhar ali, talvez. Parece muito simples, tá? É, realmente é um Jon B. Então a gente vai chumbar só uma um novo metadado lá.  
   
 

### 00:09:57

   
**Vinicius Rodrigues:** E aí se eles não tiverem autonomia para fazer isso, talvez eu possa fazer um iners se for algo tranquilo de fazer. Mas isso aí eu alinho com eles.  
**Renan Santos:** Será que a gente consegue alinhar Laurélio para eles puxarem?  
**Vinicius Rodrigues:** Isso daí.  
**Renan Santos:** Porque a gente tá só com o Vini agora atuando no backend aqui que o André saiu, tá?  
**Aurelio Saraiva:** Tá. Eh,  
**Renan Santos:** E acumularia.  
**Aurelio Saraiva:** pode ser, pode ser assim, se precisar, eu eu faço um lá também para acelerar aí e deixar o Vini focado nessa nesse ponto aí.  
**Renan Santos:** Boa. É justamente porque eu queria que ele focasse do que é interno aqui pra gente,  
**Vinicius Rodrigues:** F.  
**Renan Santos:** porque aqui é só ele lá a gente consegue ainda  
**Aurelio Saraiva:** Não, tranquilo.  
**Renan Santos:** Да.  
**Aurelio Saraiva:** Minha, o que eu o assim o que eu sugeriria aqui, tá? Eh, assim, segue o fluxo aqui como se fosse a variável,  
**Vinicius Rodrigues:** data. Aham.  
**Aurelio Saraiva:** cara. Eh, supondo que já tem a variável lá, o chumbo, alguma coisa entrou ali, né?  
**Vinicius Rodrigues:** Uhum.  
   
 

### 00:10:44

   
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Você  
**Aurelio Saraiva:** batendo de aquis e tudo mais. E e segue o fluxo para fazer os testes aqui, tá?  
**Vinicius Rodrigues:** Perfeito. Acho que é isso que estamos fazendo. Inclusive, tá assumindo um campo lá e aí quando vocês definirem a gente só só troca aqui sem sem nenhum  
**Aurelio Saraiva:** Ah,  
**Vinicius Rodrigues:** problema.  
**Renan Santos:** chegou a falar com alguém lá,  
**Vinicius Rodrigues:** Beleza?  
**Aurelio Saraiva:** perfeito.  
**Renan Santos:** V já de Jais?  
**Vinicius Rodrigues:** Ainda não. Quem tava tratando isso era o André. Eu tô dando continuidade, né? Aí, mas eu acho que ele não chegou nem falar, tá? Ele já ela já foi do ponto de assumir que o campo existe e a gente faria isso em um segundo  
**Aurelio Saraiva:** Bom,  
**Vinicius Rodrigues:** momento.  
**Aurelio Saraiva:** pode ser que eu puxo esse ponto aqui,  
**Renan Santos:** Tá,  
**Aurelio Saraiva:** aí eu atualizo aqui na nesse cinco que a gente faz semanal  
**Vinicius Rodrigues:** Não,  
**Renan Santos:** tá beleza, velho. Valeu.  
**Aurelio Saraiva:** aí.  
**Vinicius Rodrigues:** beleza.  
**Renan Santos:** Boa. Então aqui a gente tá falando muito do lance ali, identificar os dados, criar lápis, tá?  
   
 

### 00:11:29

   
**Renan Santos:** Esse aqui a gente já tem o épico, tem as tesques ali, né?  
**Vinicius Rodrigues:** Temos o cara, o épico. É interess épico de segmentação e agora acho que vale a pena criar um  
**Renan Santos:** A gente não fez não.  
**Vinicius Rodrigues:** épico porque uma vez que a gente cria láp aí já é já não é mais segmentação, né? Não sei se eu não sei se é é o entendimento seu também. Aí vai, mas aí tanto faz o nome, mas se você achar interessante, dá para criar um épico novo exclusiva para essas primeiras operações, regras de negócio que a gente tá de fato construindo  
**Renan Santos:** Boa.  
**Vinicius Rodrigues:** aqui.  
**Renan Santos:** A gente tem o, eu colocaria no novo backend aqui,  
**Vinicius Rodrigues:** Pode ser.  
**Renan Santos:** tá?  
**Vinicius Rodrigues:** também foi o primeiro, um dos primeiros que a gente  
**Renan Santos:** Precisa criar um diferente.  
**Vinicius Rodrigues:** criou.  
**Renan Santos:** É, deixa eu colocar ele aqui como desmovimento. Segmentação ainda, tá?  
**Vinicius Rodrigues:** Já tá em desenvolvimento. A gente vai terminar logo logo.  
**Renan Santos:** Segmentação também.  
**Vinicius Rodrigues:** Segmentação é o essa parte do do fio dos Ah, tá. Aí é um ponto interessante.  
**Renan Santos:** que é a parte lá do  
   
 

### 00:12:24

   
**Vinicius Rodrigues:** As as tarefas do do pré-filtro foram foram alimentam anexadas a  
**Renan Santos:** legado.  
**Vinicius Rodrigues:** esse a esse a esse card aí.  
**Renan Santos:** Tá, talvez dá para mudar para ele ficar tudo no criar novo lá que fica tudo dentro dele. Aqui a gente deixa só o que for. Ah, mas bem que já tá com don aqui. Deixa assim mesmo, cara. Eu vou colocar desenvolvimento também. Na prática não faz diferença aqui. Eh,  
**Vinicius Rodrigues:** Ah,  
**Renan Santos:** tem outro. Fiz alguma coisa. Autos record los aut tem mesmo nome.  
**Vinicius Rodrigues:** acho que acho que tá duplicada. É.  
**Renan Santos:** É, depois eu dou uma olhada nisso. Tem mais um aqui. Novo backend. Ah, não, esse aqui é low application. Tá. Então,  
**Vinicius Rodrigues:** Ah,  
**Renan Santos:** centraliza nesse mesmo no L novo backend. Só deixa eu confirmar aqui se as testes que você tá agora não estão aqui, cara. Às vezes o outro ab aqui. Não, depois eu movo lá e ab. Eh,  
**Vinicius Rodrigues:** boa,  
**Renan Santos:** aí depois a gente vai para isso aqui, né?  
   
 

### 00:13:23

   
**Renan Santos:** L application offers.  
**Vinicius Rodrigues:** perfeito.  
**Renan Santos:** Que cadê? Perdi nas telas aqui. Mira, mira.  
**Vinicius Rodrigues:** Inclusive para offers, eu não sei, eu não ainda nem ainda nem puxei o projeto aqui pra minha máquina, mas talvez a gente ainda vai ter que fazer algumas configurações mínimas lá, né, porque lá vai ter uma estrutura muito parecida com o de lans, né? Eh, ele vai consumir evento cáfica como entry point, vai delegar isso para SQS, então executar uma ação, correto? que nesse primeiro momento vai ser análise de crédito.  
**Aurelio Saraiva:** Isso a gente,  
**Vinicius Rodrigues:** Так.  
**Aurelio Saraiva:** isso a ã eh offer, vai ter tudo isso também. E a gente pode fazer uma cópia do do auto long, tá? E não fazer um forque do Spring Boot,  
**Vinicius Rodrigues:** Aham.  
**Aurelio Saraiva:** tá? Assim, a gente já implementou alguma regra de negócio, alguma coisa dentro do auto long, mas se tiver pouca coisa,  
**Vinicius Rodrigues:** Já é pouca coisa.  
**Aurelio Saraiva:** né?  
**Vinicius Rodrigues:** Dá para dá para tirar o excesso  
**Aurelio Saraiva:** Tá,  
**Vinicius Rodrigues:** ali.  
**Aurelio Saraiva:** talvez faça sentido a gente a gente pegar e eu posso criar um repositório novo, tá?  
   
 

### 00:14:34

   
**Renan Santos:** Já,  
**Aurelio Saraiva:** Acho que eu já queria de offer já.  
**Vinicius Rodrigues:** Já criou de offra.  
**Renan Santos:** já tem já.  
**Vinicius Rodrigues:** É, é fazer o copy mesmo. Dá para fazer o cop na mão.  
**Aurelio Saraiva:** É isso.  
**Marcelo Rodrigues (Marcelinho):** Oper.  
**Aurelio Saraiva:** Se tiver com o primeiro os primeiros,  
**Vinicius Rodrigues:** Ja.  
**Aurelio Saraiva:** o primeiro commit da cópia, eh, eu posso copiar tudo que tá em autoacte acting projeto também. Aí dá pr aí já tem tudo para configurado. Vê se faz sentido, tá? Porque aí não precisa ficar configurando abrir tipo configuração de op telemetry,  
**Vinicius Rodrigues:** Beleza.  
**Aurelio Saraiva:** de stage,  
**Renan Santos:** Monte de per separado.  
**Aurelio Saraiva:** de cáfa, de step.  
**Marcelo Rodrigues (Marcelinho):** É, e vale corrigir até esse bump ali que você vai fazer, né, Vini,  
**Vinicius Rodrigues:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** antes. Então, vamos fechar esse bump ali para fechar certinho o security, Spring Security que tava com problema. Terminando isso aí, a gente manda esse fork,  
**Vinicius Rodrigues:** Hum.  
**Marcelo Rodrigues (Marcelinho):** esse essa cópia, né?  
   
 

### 00:15:20

   
**Aurelio Saraiva:** Boa. Me avisa,  
**Vinicius Rodrigues:** Boa.  
**Aurelio Saraiva:** me avisa a hora que tá tá OK que aí eu faço essa cópia e aí eu deixo essa infra funcionando, tá?  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** Tá.  
**Vinicius Rodrigues:** Maravilha.  
**Aurelio Saraiva:** Aí eu eu crio o CAFC ali, as credenciais, o SQS, eu deixo tudo funcionando lá para vocês já,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** Boa. Então,  
**Vinicius Rodrigues:** Maravilha.  
**Renan Santos:** Orélio puxando isso aí, a gente não precisa levar pro board. Aqui seria mais implementação mesmo. Implementação aqui é decision para política de de crédito, né? E tô precisando pensar o que que essa aplicação vai fazer, né? Ela vai bater na na na no crio para pegar a análise de crédito. Depois que rodar a análise de crédito, vai ser um AC ali. Não, não tem o que fazer em price aqui, né, cara? Eu não preciso fazer nada em price especificamente. O front quando ele for abrir e consumir o price para mostrar a tela, simplesmente vai funcionar, né, depois que a análise de crédito foi aprovada.  
   
 

### 00:16:11

   
**Marcelo Rodrigues (Marcelinho):** Iso.  
**Aurelio Saraiva:** Isso. Eh,  
**Renan Santos:** Não tem nada.  
**Aurelio Saraiva:** que tem que ter duas tarefas aqui, tá? Eh, não necessariamente talvez esteja dentro de office aqui, tá? Mas esse contexto acaba tendo duas tarefas, tá? Assim, quando eu tô falando tarefas, a gente pensa em tarefas de orquestrador, tá? Sempre. Então, assim, eh, eu criei a Long application. Uma vez que eu criar L application, a primeira a primeira coisa que vai rodar é a análise de crédito. Então, a análise de crédito é uma tarefa de background, né? seja matéria fotomática, tá? E aí ela tem um retorno, ela tem que devolver para um application quando finalizou. Quando ela finalizou e ela e ela foi aprovada, significa que eu vou liberar uma tarefa agora de offers, tá? Ou seja, e essa tarefa de offers é uma tarefa do usuário, não é uma tarefa automatizada, tá? Eh, aí, aí é não é uma automatizada, a gente pode discutir isso aí, até porque teoricamente eu poderia bater em price ainda na primeira na primeira vez e descobrir que a pessoa não tem nenhum tipo de limite para executar, ou seja, não consegui chegar nenhuma offer, tá?  
   
 

### 00:17:13

   
**Aurelio Saraiva:** Talvez eu tenha que executar uma uma off inicial ali, né, antes de mostrar a tela do  
**Renan Santos:** Então, eu perguntei algumas vezes já sobre isso, que eu tava um pouco na dúvida, tá? Aqui em alto,  
**Aurelio Saraiva:** usuário.  
**Renan Santos:** sempre que a pessoa vai pra tela de oferta, em teoria é garantido que a oferta existe, pelo que eu entendi, porque a gente já faz isso antes da análise de crédito.  
**Marcelo Rodrigues (Marcelinho):** Exato. Senão ele descarta.  
**Renan Santos:** É, a gente já olha antes quais são as ofertas disponíveis para esse cliente e vê se tem pelo menos uma para qualquer que seja parcela  
**Marcelo Rodrigues (Marcelinho):** Aham.  
**Renan Santos:** e tudo mais.  
**Aurelio Saraiva:** Uhum. É,  
**Renan Santos:** Eh,  
**Aurelio Saraiva:** então talvez, então talvez a gente tem que ter três tarefas, tá? uma que é análise de crédito, tá? Eh,  
**Renan Santos:** อ  
**Aurelio Saraiva:** uma que eu tô verificando se eu tenho uma oferta ou ou pode ser tudo junto, tá? Essa análise de crédito é oferta já e dá um reject já. Eh, e aí uma vez que essa essa etapa ela foi aprovada, né?  
   
 

### 00:17:59

   
**Vinicius Rodrigues:** M.  
**Aurelio Saraiva:** Aí eu libero uma tarefa de usuário que é offers, né? Que aí ele vai selecionar a oferta e aí eu dou opção, né? Se ele não tiver opção, ainda assim ele tem que selecionar essa opção e seguir, né?  
**Marcelo Rodrigues (Marcelinho):** É, eu entendo, na verdade, que isso aí tem que ser abstraído, né? A, não faz sentido a aprovação de crédito. Acho que a uma saída da aprovação de crédito é a oferta. Eu aprovei essa oferta. Se eu não aprovei nenhuma, eu reprovei o cliente. Acho que fica transparente, né? É porque hoje é desse negócio estranho,  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** porque tá do nosso lado,  
**Aurelio Saraiva:** é que mas é que é a é que a análise de crédito,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** né? Eh, a análise de crédito, ela vai analisar limite, valores, né? Ela vai criar limitadores, né? Só que aí ela não faz cálculos. E aí quando eu mando para prer vou pegar aqueles limitadores que foram liberado com vários parâmetros e eu vou descobrir que eu não consigo chegar no cálculo.  
   
 

### 00:18:50

   
**Marcelo Rodrigues (Marcelinho):** Então, mas aí aí é que tá,  
**Renan Santos:** Aí a ser reprovador.  
**Marcelo Rodrigues (Marcelinho):** a gente consulta antes de enviar para crédito isso hoje na esteira. Hoje, é por isso que tá esse fluxo meio esquisito. Hoje para provar análise de crédito, eles precisam saber a condição. A gente precisa pegar, consultar pricing, levar o o maior limite que eu tenho em price e já coloco isso aí como input de análise de crédito. Eles tomam como base esses dados de pricing, entendeu?  
**Aurelio Saraiva:** Tá?  
**Marcelo Rodrigues (Marcelinho):** Isso vai manter.  
**Aurelio Saraiva:** E então beleza. É isso. Acho que a gente tem que fazer um double check com eles, tá? Porque o que eu entendi é que a gente vai rodar uma política na análise de crédito. Essa política de análise de crédito, ela vai ter uns output de limitadores e esses valores de limitadores vão para price para fazer a para gerar as ofertas,  
**Marcelo Rodrigues (Marcelinho):** É, então essa visão é o que a gente não tem hoje. Na verdade, acho que Pricing não consegue lidar com isso. A gente tem até um gap de plataforma nisso,  
   
 

### 00:19:41

   
**Aurelio Saraiva:** tá? Tá. Porque o,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** se eu não me engano, o consignado tá assim, tá? Ou seja, roda uma política, ela me retorna limitadores,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** pego o output da política e tem que imputar manualmente em price na IPI, tá? Para ela calcular o calcular o o as ofertas,  
**Marcelo Rodrigues (Marcelinho):** Hum. Caramba,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** tá tudo invertido. Porque em alto ele entra como input. O dado  
**Aurelio Saraiva:** Tá. É, eu acho que vale, então, fazer um duplo check com o time de Pera aí.  
**Marcelo Rodrigues (Marcelinho):** é, não precisava ver.  
**Aurelio Saraiva:** Tá assim, isso é o que tá na consignado.  
**Marcelo Rodrigues (Marcelinho):** É.  
**Aurelio Saraiva:** E eu e eu nas conversas que teve eu entendi que a gente ia fazer esse mesmo processo,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Entendi. É que eu não sei se aí o time de Botores tá com essa mesma visão.  
   
 

### 00:20:25

   
**Marcelo Rodrigues (Marcelinho):** A gente fez uma conversa recente ali, mas a gente não entrou nesse detalhe.  
**Aurelio Saraiva:** Tá. Eu acho que a gente abre uma tradu nenhuma assim,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** tá? Dá para dar um Mas de qualquer forma a gente tem sempre duas tarefas aqui,  
**Marcelo Rodrigues (Marcelinho):** É. Uhum. Não concordo.  
**Aurelio Saraiva:** uma que eu rodar em background e uma que eu vou liberar a tarefa do usuário, né?  
**Marcelo Rodrigues (Marcelinho):** Ah, sim. Uhum. Amen.  
**Renan Santos:** Boa. Eh, então teria crivol, vamos dizer que Pricing tá separado aqui, faria essas duas coisas, uma vez que eu tenho bem que aqui é isso, né? Isso aqui é uma coisa. Depois eu tenho que ouvir um evento de só ajeitar aqui para tem mais espaço. Aí eu iria com segundo cenário que é evento da crio aqui, mas é DS, né? Sei bem quem que emite o evento aqui, mas é o evento de Ah, vai ser aí. Quem vai escutar esse evento ainda é o offers aqui, porque ele que tem que tomar essa decisão.  
   
 

### 00:21:46

   
**Renan Santos:** Eh, e aqui o que que ele faz depois que ele escuta esse evento? Ele escuta esse evento, ele vai atualizar a LAP, né? Ele vai criar uma nova step lá de crédito.  
**Aurelio Saraiva:** Sim, ele vai notificar step que acho que o Renan travou, né?  
**Renan Santos:** Tô lendo aqui. Não sei se vocês estão você estão me ouvindo? Não, não travou tudo. E outra vez. Voltei. Bora mexer.  
**Aurelio Saraiva:** Sì.  
**Renan Santos:** Você tá esquentando, eu acho, cara. Pior que nem começou a bater sol nele ainda. Mas vou virar o ventilador prévio aqui, depois eu cabo para mim, senão eu que vou eu que vou bugar aqui de calor dele. Eh, desculpa, eu até ouvi o responder, mas eu não sei nem qual pergunta ele respondeu, porque travou tudo aqui. Mas então, 10 vai emitir o evento, o application offers vai ouvir,  
**Vinicius Rodrigues:** Ja.  
**Renan Santos:** o application offer vai criar uma nova  
**Aurelio Saraiva:** Isso não não é que ele vai criar um novo step,  
**Renan Santos:** step.  
**Aurelio Saraiva:** tá? Ele vai ele vai marcar a step, né, com finalizada, no caso acaba sendo uma step nova, né?  
   
 

### 00:23:01

   
**Aurelio Saraiva:** Mas eh, mas assim,  
**Renan Santos:** É sim.  
**Aurelio Saraiva:** ele notifica que finalizou, tá?  
**Renan Santos:** É, vou vou abstrair aqui para ficar mais claro o  
**Aurelio Saraiva:** Não finalizou e o resultado, né? Se ela foi aprovada e rejeitada,  
**Renan Santos:** crédito  
**Aurelio Saraiva:** o Gzone, né?  
**Renan Santos:** ele vai mandar isso aqui para uma application e acabou.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** Na  
**Marcelo Rodrigues (Marcelinho):** inclusive isso daí acho que a gente vai ter que ver certinho porque é incompatível com a esteira atual, né? Porque a partir da hora que a gente fala: "Ah, foi aprovado,  
**Renan Santos:** verdade,  
**Marcelo Rodrigues (Marcelinho):** um monte de evento acaba reagindo, fala: "Ah, pode seguir adiante." Mas na verdade, a gente tem essa etapa antes aí para verificar, né? Se realmente eh ele foi aprovado de fato, tipo,  
**Aurelio Saraiva:** Ah.  
**Marcelo Rodrigues (Marcelinho):** tem uma oferta válida, né? Porque se a gente tem essa perninha de pricing aí, o a aprovado em crédito não quer dizer muita coisa, né?  
**Renan Santos:** sim, mas eu tô entendendo que o aprovado em créditos acontece depois que essas duas coisas  
   
 

### 00:23:59

   
**Marcelo Rodrigues (Marcelinho):** Então, mas é que tá aí, fica meio meio esquisito isso daí.  
**Renan Santos:** fecharem.  
**Marcelo Rodrigues (Marcelinho):** Boa, esse é o ponto. A gente só pode emitir esse evento ali de, olha, aprovei em crédito depois que acontecer essas duas, né?  
**Renan Santos:** É boa. Perfeito. Acho que aqui é entendi o que você  
**Marcelo Rodrigues (Marcelinho):** A gente não pode tomar como base direto a resposta do da AC,  
**Renan Santos:** falou.  
**Marcelo Rodrigues (Marcelinho):** por exemplo, né? for me co.  
**Renan Santos:** É que é que pricing ele é, né? Eu vou bater em price, ele vai me dar o resultado. Mas eu tô entendendo que você tá falando que tipo,  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Renan Santos:** ao invés de assim, então seria algo assim, né? Eu primeiro bato, eu não bato em price aqui, mas eu bato aqui embaixo, né? Tipo, quando eu tiver o crédito aprovado, daí eu vou bater em pring oferta. Se tiver uma oferta seria aí eu faria tipo sim eu iria É, é um pouco mais complexo que isso, tá? Só para oferta.  
   
 

### 00:25:19

   
**Renan Santos:** Diferenciaria aqui que ao invz pegar, sei lá, eu posso estar com crédito aprovado, mas se for se for não, eu vou forçar um reprovado lá uma análise de crédito.  
**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Mas isso assim só do ponto de vista de emissão de eventos analíticos e de eventos de mensageria pro cliente lá de comunicação, evento de comunicação pro cliente que eu não posso, não posso falar para ele, ó, você tá aprovado sendo que você não tá aprovado, eu não tenho oferta para você. Acho que só esse ponto que assim descola um pouquinho daquela ideia que a gente tinha de a ser aprovada, política a ser aprovada significa crédito aprovado. Acho que é só pra gente lembrar depois nesse desenho, né? Porque se a gente vem com inércia da esteira atual, a gente pode causar esse problema.  
**Aurelio Saraiva:** Como assim? Eh, a ser aprovado a análise de crédito foi  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** aprovada.  
**Marcelo Rodrigues (Marcelinho):** Só que a gente não pode ir com essa comunicação para adiante, porque se a gente fala que a análise foi aprovada, entende-se que tem uma oferta válida e aí fala pro cliente: "Olha, parabéns, deu certo com você".  
   
 

### 00:26:23

   
**Marcelo Rodrigues (Marcelinho):** E aí no fim não deu. Ele não tem nada porque a gente teve que consultar se tem uma oferta para  
**Aurelio Saraiva:** Não, beleza. Mas aí eh só que aqui eu tenho uma etapa de análise de crédito ainda.  
**Marcelo Rodrigues (Marcelinho):** ele.  
**Aurelio Saraiva:** Vou notificar, né, a long se essa etapa foi finalizada, se ela deu OK, né, eu avanço, né, só que aí eu tenho uma etapa seguinte,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** né,  
**Marcelo Rodrigues (Marcelinho):** Etapa seguinte.  
**Aurelio Saraiva:** de office, né, mas o que eu posso fazer aqui assim,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** análise de crédito, né, porque assim, a política pode me retornar que foi aprovado, mas daí eu tenho, se eu tiver esse cenário que você comentou, né, se eu tenho que bater em price e ele tem que devolver pelo menos uma oferta, né, aí sim, aí eu retorno que foi aprovado agora. Agora, se a política retornou que foi aprovado, eu bati em price, não consegui gerar nenhuma oferta, eu vou eu vou retornar como rejeitada.  
**Marcelo Rodrigues (Marcelinho):** Mas são de steps diferentes sequenciais ou ou  
**Aurelio Saraiva:** Tem que ver.  
   
 

### 00:27:15

   
**Marcelo Rodrigues (Marcelinho):** não mesmo fluxo de crédito,  
**Aurelio Saraiva:** Eu colocaria na mesma no mesmo fluxo, se você considera isso,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** isso no mesmo fluxo de análise de crédito,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né? Eh, em si,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** porque aí eu emito um evento,  
**Marcelo Rodrigues (Marcelinho):** concordo isso.  
**Aurelio Saraiva:** um evento consistente, tá? E aí eu e aí eu crio uma outra tarefa depois, né, que é de o usuário ver a tua a a oferta,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** né, que price validou que funciona e ele selecionar o selecionar a oferta ou fazer a alteração, né,  
**Vinicius Rodrigues:** Ora  
**Aurelio Saraiva:** e confirmar o que ele quer, né?  
**Marcelo Rodrigues (Marcelinho):** É que o problema disso é que a gente conectou duas em uma, né? Duas coisas, duas ações em uma. Se eu tenho uma falha, eu vou mandar um step de erro depois. A gente não sabe se é falha no crio ou se é falha no em pricing. A gente perde essa granularidade do step ali.  
   
 

### 00:28:04

   
**Marcelo Rodrigues (Marcelinho):** Qual que falhou?  
**Aurelio Saraiva:** Mas mas isso tá dentro do tá dentro do do serviço de long office. Ele deveria saber gerenciar isso aí. Agora, talvez, talvez ela não deva levar essa, esse nível de detalhe, tá, para dentro do do orquestrador. É isso que é,  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Aurelio Saraiva:** que é um ponto que a gente tem que pensar bem, né? Eh, se eu tiver chamadas de IPI,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** retry para fornecedores e tudo mais, né, eu vou ter vários, em vários cenários, eu vou ter tarefas desse tipo e o orquestrador ele não vai saber lidar, ele tem, ele é uma caixa preta. Ó, só análise de crédito, o que que eu tô executando por baixo?  
**Marcelo Rodrigues (Marcelinho):** Exalto.  
**Aurelio Saraiva:** Se você tá consultando fornecedores, problema seu, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Eu só sei,  
**Marcelo Rodrigues (Marcelinho):** Entendi. É  
**Aurelio Saraiva:** eu só sei, eu só sei estatus aprovado, rejeitado e gron e um erro que a tarefa regado.  
   
 

### 00:28:40

   
**Marcelo Rodrigues (Marcelinho):** verdade.  
**Aurelio Saraiva:** Agora, se eu quero entender porque que deu erro, né? Aí sim, eu tenho que ir lá no offers, né? Entender aquela tarefa, o que que aconteceu para saber o que que o que que deu problema.  
**Marcelo Rodrigues (Marcelinho):** É verdade. São coisas separadas, né? O orquestrador ele vai trazer visão de negócio, né? Ele não vai trazer visão granular sistêmica,  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** isso. Isso é a responsabilidade ainda de cada domínio, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum. Que sentido? M.  
**Renan Santos:** Só para ver se faz sentido aqui.  
**Marcelo Rodrigues (Marcelinho):** Só que aí, Vin, eu acho que um ponto importante, eh, será que vale a gente colocar domain event para trazer aquela observabilidade que a gente tinha, que nem tem no orquestrador lá, porque aqui eu entendo que não vai ser um para um, né? Aí o step, por exemplo, não vai resolver essa nossa observabilidade mais granular pra gente padronizar e evitar aquele problema que a gente tem no orquestrador atual lá, que é antes da gente migrar, né, que era use case, o listener do Cafka faz tudo e ele tá cravado o revento de domínio com  
   
 

### 00:29:51

   
**Vinicius Rodrigues:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** use case, sabe? E aí você não sabe se o erro tá na na coisa do crio, se tá ali, enfim. Mas para separar, olha, eu tive o retorno,  
**Vinicius Rodrigues:** Sim,  
**Marcelo Rodrigues (Marcelinho):** eu consegui tudo com cri. Agora o problema é que pricing não me retornou o valor, por exemplo.  
**Vinicius Rodrigues:** sim. Sim. Sim, com certeza. É, vou dar uma olhadinha nisso. Eu vou, eu quero inclusive ver como que esse essa integração do do SKS, do, na verdade, do Spring Boot 3, né, que o Micrometer, eh, tá sendo, porque a ideia é que ele seja melhor do que foi no Spring Boot 2. Então se, mas se ainda ficar um gap aí de entender onde tá o erro, a gente pode reaproveitar parte do que foi feito lá  
**Marcelo Rodrigues (Marcelinho):** Ah, show. É, o tracing a gente precisa entender também,  
**Vinicius Rodrigues:** mesmo.  
**Marcelo Rodrigues (Marcelinho):** né? O tracing precisa de comunicação direto, precisa da libeta do data do Dog ou o Open Element consegue puxar?  
**Vinicius Rodrigues:** Então, nessa nessa, então é que com agora com o micrometer, ele deveria se integrar direto com o vendor sem é com agent lá sem sem precisar, a gente não precisa comunicar direto com data do Dog, entendeu?  
   
 

### 00:31:01

   
**Vinicius Rodrigues:** E ele faz isso por baixo dos  
**Marcelo Rodrigues (Marcelinho):** Isso. Ah,  
**Vinicius Rodrigues:** planos,  
**Marcelo Rodrigues (Marcelinho):** ótimo. É, a gente só precisa ver se não tem prejuízo de trace datalog, por exemplo.  
**Vinicius Rodrigues:** tá? Isso é um ponto,  
**Renan Santos:** Boa. Fechando aqui então para ver se faz sentido o desenho,  
**Vinicius Rodrigues:** tá? Ну,  
**Renan Santos:** tá?  
**Vinicius Rodrigues:** так.  
**Renan Santos:** Eh, 10 vai emitir o evento lá de resultado da da do processo de crédito. O application office vai ver esse evento, eh, e vai fazer o post aqui para no application com resultado. Ah, fiz. Deixa eu iso aqui daqui mais claros. Eh, então no application pegar o resultado. Se o resultado for aprovado, ele vai fazer um post pelo application para mudar o status da etapa de crédito, eh, para aprovar e vai fazer um get em offer para verificar se tem uma oferta. Então a Cur comentou, a etapa de crédito tá consistente. Ela foi aprovada em crédito. Realmente o problema dele seria só em offer para ser cartado aqui em offer e price, no caso, o price vai retornar e a gente vai ver.  
   
 

### 00:32:21

   
**Renan Santos:** Tem uma oferta pro cliente, tá? Desculpa, deixa eu só pegar aqui, ó. Se for descartado, já para o fluxo aqui. Aqui é o Aí já muda o crédito para e descarta lá. Sim, vai para Pricing. Pricing retorna síncrono ali, né? Tipo, tem oferta, sim, tem uma oferta. Então, o que a gente faz é criar uma step offer pending. Ah, é isso.  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** Offer pending, que pending é o que a etapa ainda tá em andamento. O cliente o front vai mostrar pro cliente a tela de oferta para seguir. Se não tiver uma oferta, a gente for fazer o offer. Eu coloquei reject aqui, mas eu não sei se tem o status reject da stack.  
**Marcelo Rodrigues (Marcelinho):** Tem sim.  
**Renan Santos:** Existe boa.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Então a step offer seria reje lápis seria descartado nesse caso aqui de não ter oferta. É isso,  
**Vinicius Rodrigues:** Uma pergunta.  
**Renan Santos:** né?  
**Vinicius Rodrigues:** Isso aí é isso aí é o fluxo no do orquestrador, né? É ele que tá chamando Pricing?  
**Renan Santos:** Aqui não. Boa, boa.  
   
 

### 00:33:24

   
**Renan Santos:** Aqui não tem o registrador,  
**Vinicius Rodrigues:** Não, isso é offres.  
**Renan Santos:** tá?  
**Vinicius Rodrigues:** É quem?  
**Renan Santos:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Vinicius Rodrigues:** Então  
**Renan Santos:** ele é uma sequência aqui,  
**Marcelo Rodrigues (Marcelinho):** isso aí é o Isso.  
**Renan Santos:** ó.  
**Vinicius Rodrigues:** esa  
**Marcelo Rodrigues (Marcelinho):** Esse aí, essa aí é a única. Essa aí é a tarefa, sabe? A tarefa de AC que a gente tava falando lá, análise, credit análisis.  
**Vinicius Rodrigues:** sim, sim.  
**Marcelo Rodrigues (Marcelinho):** O step de credit análisis é tudo isso aí. Para você concluir o step de credit análisis, você tem que fazer tudo isso daí.  
**Renan Santos:** É, voltando, voltando do começo aqui,  
**Vinicius Rodrigues:** Tá  
**Renan Santos:** então, para fazer o caminho com completo, eh, Lication vai emitir um evento de láp criada.  
**Vinicius Rodrigues:** perfeito.  
**Renan Santos:** vai ouvir esse evento, vai acionar decision. Isso aqui é,  
**Aurelio Saraiva:** E só só uma uma uma correção,  
**Renan Santos:** pode falar.  
**Aurelio Saraiva:** tá? Eh, Long off não escuta evento de de lap criada, tá? Esse que a gente tem que separar também aqui, tá?  
   
 

### 00:34:11

   
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Aurelio Saraiva:** Eh, law application starta o orquestrador e o orquestrador cria uma tarefa do  
**Vinicius Rodrigues:** M.  
**Aurelio Saraiva:** tipo eh análise de crédito. Então, longo off escuta o evento, né, de step criada do tipo análise de crédito, tá?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Acho que é importante só aqui,  
**Marcelo Rodrigues (Marcelinho):** mas quem  
**Aurelio Saraiva:** eh, eu acho que no dia a dia talvez tá claro,  
**Marcelo Rodrigues (Marcelinho):** quem Mas quem  
**Aurelio Saraiva:** mas é importante no desenho próxima mão, tá?  
**Marcelo Rodrigues (Marcelinho):** cria é o Offers, quem que cria Application?  
**Aurelio Saraiva:** Quem vai criar long? Eh, vai ser aquele nosso serviço que a gente criou ali na na desenho anterior do Vinícius ali, né?  
**Vinicius Rodrigues:** O auto lance cria.  
**Aurelio Saraiva:** Ele vai ele vai  
**Vinicius Rodrigues:** E  
**Aurelio Saraiva:** criar.  
**Vinicius Rodrigues:** aí?  
**Marcelo Rodrigues (Marcelinho):** Mas a proposta não era L application nascer lá mesmo first lua coisa pelo  
**Renan Santos:** Então aqui  
**Marcelo Rodrigues (Marcelinho):** offer?  
**Aurelio Saraiva:** Não, não. Lá ele só tem que calcular a oferta. Assim, eu vou gerar application sem oferta, a person, né?  
   
 

### 00:35:04

   
**Aurelio Saraiva:** A asset. né? Eu possa passar talvez algumas outras condições ali, eu levo ela para dentro, ele faz uma análise de crédito, me devolve uma lap de certa forma, malap com as condições aprovadas.  
**Marcelo Rodrigues (Marcelinho):** É porque eu tinha entendido que a criação da lap ia ficar centralizada em offers, porque, por exemplo, quando for top também vai ser o mesmo fluxo. Aí eles vão ter a lap preparada do lado deles, eles não ter condições de preencher todos os láp dados da LAP. Aí a Láp já nasce com todos os  
**Aurelio Saraiva:** Isso. Então, mas mas mas tudo bem mesmo.  
**Marcelo Rodrigues (Marcelinho):** dados.  
**Aurelio Saraiva:** Se tiver esse esse esse caso aí, né, eles vão criar LAAP dentro de algum outro contexto, tá? Não necessariamente dentro de de offers,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** tá? Eh, eu acho que a gente tem que desassociar que a a Office,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** na verdade tá querendo láp, né? Porque senão a gente vai centralizar ali. Eu vou criar uma lap.  
   
 

### 00:35:50

   
**Marcelo Rodrigues (Marcelinho):** m  
**Aurelio Saraiva:** Ele eh a partir do momento que eu queria eu estartei o workflow,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** ele vai iniciar os processos que ele tem que  
**Marcelo Rodrigues (Marcelinho):** Ah, boa.  
**Aurelio Saraiva:** iniciar  
**Marcelo Rodrigues (Marcelinho):** Isso é o o orquestrador tá escutando o lap created e ele vai dar o start  
**Aurelio Saraiva:** independente de onde tá sendo criado,  
**Marcelo Rodrigues (Marcelinho):** sozinho.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Isso. Tá. Uhum.  
**Aurelio Saraiva:** Porque aí a gente dá mais liberdade pro pros produtos eh criarem o que precisar ali, tá? Inclusive lá no orquestrador, né, a gente pode ser até um pouco mais inteligente, tá?  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Aurelio Saraiva:** Que é do tipo, eh, a Láp foi criada com ases e o pers antes de iniciar o fluxo, sabe? Porque eu posso criar lap,  
**Marcelo Rodrigues (Marcelinho):** Sai  
**Aurelio Saraiva:** né? Eu posso permitir criar person,  
**Renan Santos:** Вот.  
**Marcelo Rodrigues (Marcelinho):** de  
**Aurelio Saraiva:** mas talvez eu ainda não sei o o ácida, supondo que eu tenho um fluxo de que que eu tô criando em sequência, né?  
   
 

### 00:36:37

   
**Aurelio Saraiva:** Que eu não tô criando tudo uma vez só,  
**Marcelo Rodrigues (Marcelinho):** e ele escolhe, né,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** para onde ele vai, né? Qual o fluxo que ele acionar de repente?  
**Aurelio Saraiva:** Sim, porque eles só tão alimentando uma uma proposta, né? Mas só que é o não suficiente para iniciar um  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** workflow,  
**Marcelo Rodrigues (Marcelinho):** Eu não concordo. Ou ou iniciar um workflow alternativo de repente aí vai dar modelo, né?  
**Aurelio Saraiva:** sei ou dependendo do nosso workfal,  
**Marcelo Rodrigues (Marcelinho):** De repente. Uhum.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Não concordo.  
**Renan Santos:** Tô com algumas dúvidas embaixo aqui, mas vou passar e vocês me param se tiver errado aí, tá? Então aqui, beleza, vai emitir o evento de step credit creator, não é creator, né? X eh status del status  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** pain low application. Tá aí eu tô na dúvida. O application offer não ouviria. Quem ouviria é o auto low ou é o próprio?  
   
 

### 00:37:24

   
**Marcelo Rodrigues (Marcelinho):** Não, aí, aí tá certo. Aí o offers, né?  
**Renan Santos:** Certo.  
**Marcelo Rodrigues (Marcelinho):** Aí é o offers.  
**Renan Santos:** Tá beleza.  
**Marcelo Rodrigues (Marcelinho):** Ele vai,  
**Renan Santos:** Então daí.  
**Marcelo Rodrigues (Marcelinho):** ele não vai escutar o application created, ele vai escutar o credit pending, né?  
**Renan Santos:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** E aí quem vai realizar é o offers.  
**Renan Santos:** Boa. Aí ele vai ele vai acionar cri lá  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** para 10 lá para análise de crédito. Esse price a gente vai discutir depois ali se faz  
**Marcelo Rodrigues (Marcelinho):** É esse fluxo mesmo, né, Aurélio?  
**Renan Santos:** sentido.  
**Marcelo Rodrigues (Marcelinho):** O o step create pending que dispara o offers.  
**Aurelio Saraiva:** É isso aí. A gente não precisa chamar o offer diretamente,  
**Renan Santos:** Boa. Aí perfeito.  
**Aurelio Saraiva:** né?  
**Renan Santos:** Aí Decision vai emitir um evento aqui também, né? O próprio offer pode ouvir esse evento do decision faz parte do curso dele. Ele vai verificar se tá aprovado na C. Se tiver se tiver aprovado na C, ele vai, ele mesmo cria step.  
   
 

### 00:38:16

   
**Renan Santos:** Dura também é o próprio L pode bater na o próprio application off pode bater  
**Aurelio Saraiva:** Isso. O próprio Off tem que concluir a própria a própria tarefa, tá?  
**Renan Santos:** na  
**Aurelio Saraiva:** Então isso depois a gente tem que dar uma tentar melhorar um pouco a abstração dentro do toquit, né, pra gente paronizar como que a gente notifica isso até.  
**Renan Santos:** beleza? Então ele vai atualizar crédito provável. Deixa eu ver se  
**Marcelo Rodrigues (Marcelinho):** É tipo um método mais deselecionado,  
**Renan Santos:** deve  
**Marcelo Rodrigues (Marcelinho):** você fala, né, complete step e passa só o nome, por  
**Aurelio Saraiva:** É, a gente pode pensar em algumas abstrações no toquit para isso,  
**Marcelo Rodrigues (Marcelinho):** exemplo.  
**Aurelio Saraiva:** né? Pra gente conseguir simplificar algumas coisas para todo mundo, né?  
**Marcelo Rodrigues (Marcelinho):** Concordo.  
**Renan Santos:** perfeito. Se não for aprovado crédito, ele vai mandar para application cred ejectiv eh e vai descartar lá. descartar lá que ele poderia fazer também. O ideal é que ele marque como crédito rejeitado, orquestrador identifique que foi rejeitado.  
**Aurelio Saraiva:** Acho que deixaria com orquestrad decisão,  
   
 

### 00:39:13

   
**Marcelo Rodrigues (Marcelinho):** Ador. Uhum.  
**Renan Santos:** Perfeito.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** Então ele só muda. Deixa eu  
**Marcelo Rodrigues (Marcelinho):** É meu meu ponto de dúvida inclusive o orquestrador reagiria a isso,  
**Renan Santos:** ver.  
**Marcelo Rodrigues (Marcelinho):** Aurélio, tipo dele lá e atualizar a lap em si para Olha,  
**Aurelio Saraiva:** Como assim?  
**Marcelo Rodrigues (Marcelinho):** eu vi que tá descartado. Agora faz sentido descartar, é, né? Ele vai ter uma action lá para discard lap, né?  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** Descard application.  
**Aurelio Saraiva:** porque a gente é porque a gente pode talvez ter eh descartado, mas eu posso criar algum fluxo que eu não quero descartar imediatamente.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** Eu quero iniciar algum outro,  
**Marcelo Rodrigues (Marcelinho):** sim.  
**Aurelio Saraiva:** uma outra alternativa, sei lá. Não sei. Eu acho que é importante a gente ter talvez essa flexibilidade lá, sabe?  
**Renan Santos:** É isso aí. me deu um dejavô  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Aurelio Saraiva:** senão a gente vai espalhar eh descarte em vários cenários pela empresa.  
   
 

### 00:39:49

   
**Renan Santos:** aqui.  
**Marcelo Rodrigues (Marcelinho):** Т.  
**Renan Santos:** Boa. É, a gente até já tinha falado disso, né, que eu desse desenho aqui que já eu tô meio que refazendo esse desenho aqui, mas num formato diferente lá. Só que aqui a gente ainda tava com a visão de Londons, né, sem o software lá, mas na prática quem atualiza a step é o próprio sistema ali que tá fazendo o que tem que fazer. Mas depois que o depois um evento é gerado aqui,  
**Marcelo Rodrigues (Marcelinho):** Isso é o orquestrador.  
**Renan Santos:** ó,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** depois um evento é gerado de de orquestrador que faz o descarte. Então eu vou me extrair aqui, tá? Não precisa ficar ficar claro porque não faz parte desse fluxo aqui, desse sistema. Então, eh, faz só o post ajeitado, contando pro sim, crédito aprovado e faz um get offer. Se tiver offer, vai fazer o um post. step offer con trailing, senão vai fazer só o step offer e reject também não vai descartar. É isso. Então, são dois cups aqui. Um primeiro que vai escutar o evento de STEP criada de crédito, especificamente.  
   
 

### 00:41:09

   
**Marcelo Rodrigues (Marcelinho):** É, eu acho que não vai ter um off, vai ter um offer ali. Eu acho que ele nem vai criar o offer, né? Ele  
**Renan Santos:** é que ele tem que ele tem que criar para poder indicar para para gerar o evento,  
**Marcelo Rodrigues (Marcelinho):** não  
**Renan Santos:** né, de que a step offer foi eh foi  
**Marcelo Rodrigues (Marcelinho):** o offer,  
**Renan Santos:** rejeitado.  
**Marcelo Rodrigues (Marcelinho):** a step offer é a oferta do cliente, não é do server. Então,  
**Renan Santos:** Isso, mas não tem problema.  
**Marcelo Rodrigues (Marcelinho):** mas aí ele não, mas ele vai criar uma step offer rejected,  
**Renan Santos:** Eu preciso de uma step.  
**Marcelo Rodrigues (Marcelinho):** ele já não vai rejeitar direto o ele, o aprovado na C é aquelas credit credit  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** rejected.  
**Renan Santos:** então, mas eu entendo que são que a gente traria em duas etapas separadas, né, para ficar consistente.  
**Marcelo Rodrigues (Marcelinho):** Humum. Não, vai ser uma só. Aí é credit só. Não tem essa offer ainda.  
**Renan Santos:** Crédito,  
**Marcelo Rodrigues (Marcelinho):** Aí é credit, não é?  
   
 

### 00:42:01

   
**Renan Santos:** ó, vocês que tem.  
**Marcelo Rodrigues (Marcelinho):** Tipo,  
**Renan Santos:** Eu eu tinha entendido que crédito ia ser independente de offer. Tipo, se crédito for aprovado, eu vou marcar na lápo.  
**Marcelo Rodrigues (Marcelinho):** hum, hum.  
**Renan Santos:** Eh, e aí se offer não tiver uma offer,  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Renan Santos:** marcaria na offer e foi rejeitado. aprovado.  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** não,  
**Aurelio Saraiva:** eu acho que a gente tem, é que a gente tem,  
**Marcelo Rodrigues (Marcelinho):** po.  
**Aurelio Saraiva:** é que offer acaba tem uma coisa assim, tá? É assim, eu tenho análise de crédito, tá? Que eu vou rodar a política e aí e talvez eu vou bater em price que eu gerar uma oferta para ver se eu tenho uma oferta válida. Ou seja, todo tudo isso faz parte de uma única, uma única tarefa que é chamada de análise de crédito, tá?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Mandei pro orquestrador,  
**Marcelo Rodrigues (Marcelinho):** Cal.  
**Aurelio Saraiva:** aprovado, o orquestrador fala o seguinte: "Olha, liberei uma tela de offers". Só que esse que é o problema, o office que a gente tá chamando de office aqui, tá?  
   
 

### 00:42:44

   
**Aurelio Saraiva:** Eu liberei e eu eu liberei eh uma opção pro cliente escolher a oferta. Aí eu rodí eu tenho uma tarefa de usuário, né? Que o usuário agora vê aquela oferta, ele tem a opção de mudar os valores, se ele quiser, clicar no botão seguir e avançar no fluxo, tá? Então eu tenho duas etapas diferentes aqui, tá?  
**Renan Santos:** Tá? Então, na prática, eu vou fazer, vai ser  
**Aurelio Saraiva:** uma e aí uma eu tenho diretamente o frontend já o widget já,  
**Renan Santos:** assim,  
**Aurelio Saraiva:** né?  
**Renan Santos:** aqui seria offerador.  
**Marcelo Rodrigues (Marcelinho):** Isso não, mas quem faz o offer pending é o orquestrador sozinho.  
**Aurelio Saraiva:** Isso,  
**Marcelo Rodrigues (Marcelinho):** É  
**Aurelio Saraiva:** isso. O orquestrador que faz sempre ele que faz o pending.  
**Renan Santos:** Mas não faz parte do escudo,  
**Marcelo Rodrigues (Marcelinho):** isso,  
**Renan Santos:** não entendi. Por mais que esteja dentro do componente ali, quem toma a decisão ainda é o orquestrador.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renan Santos:** Eu tenho que essa etapa secial desse componente de offer. Tem brew responsabilidade dele.  
**Aurelio Saraiva:** É, mas que é o seguinte, penso que vamos voltar pro pro ponto de flexibilidade, né?  
   
 

### 00:43:53

   
**Aurelio Saraiva:** Eu posso fazer uma análise de crédito, eu posso por baixo verificar se pelo menos tem uma oferta, né? Se eu tenho talvez uma única oferta com cliente, eh, e eu posso eh simplificar o fluxo, eu posso não exibir uma tela pro usuário selecionar a oferta, eu posso só falar o seguinte: "Olha, qual que é o seu documento? qual que é a sua biometria e mostrar a oferta para ele no final. Então eu eu poderia mudar a ordem dessa dessas etapas da análise de crédito da oferta, eu posso jogar ela para outro momento, tá? Não não só isso, tá? Ela vai existir para outro momento, inclusive se eu se eu tô lá na antes de de editar o contrato naquela tela de resumo, né? Eh, não necessariamente ela, talvez a gente tenha que pensar em outro, né? Mas eu tô essa mesma tela do usuário, eu tô mostrando ela em outros momentos, permitindo com que o cliente mude a oferta. né?  
**Renan Santos:** Tá.  
**Aurelio Saraiva:** Então eu poderia mudar mudar a ordem de execução nisso,  
**Renan Santos:** Eh, por que que eu tô perguntando isso?  
**Aurelio Saraiva:** tá?  
**Renan Santos:** Boa por que que eu tô perguntando lá justamente por causa do front, tá?  
   
 

### 00:44:54

   
**Renan Santos:** Acho que aqui que é o desenho que a gente fez lá. Eh, aqui eu desenhei separado, tá? rotas separadas. Só que a gente tá indo para um caminho que o responsável vai ser o mesmo componente. O mesmo componente vai ser responsável pelo crédito, que é um load, carregando, aguardando, enfim. E tanto e a tela de oferta. Se eu tivesse isso dentro do mesmo componente, essa questão das steps, o orquestrador não vai saber falar pro componente, tipo, eu acho, agora você tem que trocar de de etapa, né? próprio componente,  
**Aurelio Saraiva:** Então aí aí é que entra o aí é que entra o porque assim eu ten eu eui uma uma um loading, tá lá de análise de crédito, tá? Isso tá lá no frontend uma análise de crédito. Eh, o o auto longs, ele tá escutando os eventos de LAP, né? E quando chegar um momento ali uns eventos, ele vai notificar via que vai notificar o front off. Beleza, tá liberado. A próxima tarefa do usuário é é Office, né? Então é isso aí. A aí entra uma responsabilidade do do frontend de escutar os eventos e saber avançar  
   
 

### 00:46:05

   
**Renan Santos:** É,  
**Aurelio Saraiva:** isso.  
**Renan Santos:** mas eu mas eu acho que é melhor deixar separado mesmo para eh ter um componente crédito e um componente oferta para poder ter essa dinâmica de dependência talvez da na dúvida  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** aí po ver com o Mateus depois e faz diferença no que a Mari vai fazer aqui, tá? que é essa parte do front,  
**Aurelio Saraiva:** Aha. S.  
**Renan Santos:** se a gente num componente só ou não. Acho que fica mais fácil para orquestrar você ficar separado. E daí eu tenho steps, né? O front vai vir que a próxima step oferta el redireciona pra rota de oferta. Até isso é questão de rota, né? Vai ser ruim eu ter uma rota barra oferta que fica um loading que pode direcionar a pessoa para conseguir ter uma oferta. Tô pensando mais  
**Aurelio Saraiva:** Entendi.  
**Renan Santos:** nisso,  
**Aurelio Saraiva:** Não. Beleza. M.  
**Renan Santos:** tá? Depois a gente vai ler o que que fica melhor aqui, tá? Mas entendi. Então, pro desenho aqui, a gente já deu, já deu uns tempo, eu só ia comentar que tem mais um fluxo aqui, então, que é o tá, não, não teria, né?  
   
 

### 00:47:06

   
**Renan Santos:** Se for rota separada, não precisaria, tá? Aí se for dentro da mesma rota, eu precisaria que o fronte escutasse fronte do componente teria que escutar mudanças da step, que é o exemplo que você deu, né? Ele escuta lá que a step mandou para step offer for criada, ele pode só eh mostrar a tela de oferta. Só que daí a gente perde um pouquinho essa orquestração. Se eu não quero mostrar a oferta, eu quero mostrar a oferta depois e eu não consigo desacoplar. ou melhor fazer separado mesmo os componentes.  
**Aurelio Saraiva:** Sì, sì. É melhor separado.  
**Renan Santos:** Beleza?  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** Então ali, Mar, no é que você vai puxar, pode focar em oferta mesmo por enquanto, tá? Eh, a princípio a gente teria dois, então pode ficar na mesma época tudo, mas a gente vai ter a tela de oferta aqui, é a tela de oferta de auto e a gente vai ter um componentezinho ali, um widget a mais, que vai ser específico paraa análise de crédito. Eh, eu eu não cheguei a mostrar para você, eu acho, mas tem uma tela já paralela também de de auto que é que daria para aproveitar depois a gente ali.  
   
 

### 00:48:08

   
**Renan Santos:** Mas pode focar na oferta primeiro que a gente faz a seguinte. Acho que fechou aqui. Alguma dúvida de da Parkback e tal?  
**Vinicius Rodrigues:** Tenho uma dúvida rápida. Eh, só uma pergunta, acho que talvez o Aurélio Marcelinho já saiba. Eh, quando a gente configura um, eh, o sistema vai acessar uma fila SQS, do nosso lado do BE back, a gente não precisa se preocupar em ter em ter as credenciais. A gente fala qualquer região, mas não precisa das credenciais. Isso é automaticamente injetado. Essa essa esse acesso do serviço com com o SQS é feito automaticamente em algum lugar.  
**Marcelo Rodrigues (Marcelinho):** naquele accountem,  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** isso é não,  
**Marcelo Rodrigues (Marcelinho):** Eu desculpa, eu falei.  
**Aurelio Saraiva:** não. Pode, pode terminar aí.  
**Marcelo Rodrigues (Marcelinho):** É, lembra aquele account emo que tem lá em cima? Tem tem um que é o nome da fila e o account emo.  
**Vinicius Rodrigues:** Sim,  
**Marcelo Rodrigues (Marcelinho):** Aquele account emo é o que determina. Ele coloca as pólices para falar que o service pode acessar na WS.  
   
 

### 00:49:03

   
**Vinicius Rodrigues:** isso.  
**Marcelo Rodrigues (Marcelinho):** Isso aí  
**Vinicius Rodrigues:** Mas isso, mas no service account, nesse service account aí, você só fala as permissões para que acessar aquelas respectivas filas. Mas assim, mas não,  
**Marcelo Rodrigues (Marcelinho):** esquece  
**Vinicius Rodrigues:** você não fala ali qual, quais são as credenciais, o ID e a e a e a senha.  
**Aurelio Saraiva:** Não quer ver? Ó, eh, deixa eu mandar aqui. Tem que ter, eh, só que tem que ter a obrigatoriedade de uma libá no coton instalado, tá? Para não precisar disso, tá? Porque ele pega isso de forma automática. Deixa eu ver se eu acho  
**Vinicius Rodrigues:** Hum. É isso,  
**Aurelio Saraiva:** aqui.  
**Marcelo Rodrigues (Marcelinho):** o AWS.  
**Vinicius Rodrigues:** então.  
**Marcelo Rodrigues (Marcelinho):** esse client lá  
**Vinicius Rodrigues:** Porque o que que acontece?  
**Aurelio Saraiva:** Ah.  
**Vinicius Rodrigues:** Eu eu vi que não precisava,  
**Marcelo Rodrigues (Marcelinho):** Tu  
**Vinicius Rodrigues:** aí eu subi. Aí agora o projeto em stage não consegue se startar porque a primeira coisa que ele faz é tentar criar a factory respectiva ao listing. E para isso ele precisa ter acesso à fila.  
   
 

### 00:49:58

   
**Vinicius Rodrigues:** Então ele tenta bater na fila e não consegue por falta de acesso. Isso em stage na hora de dar o startup na application.  
**Aurelio Saraiva:** Ah, aqui,  
**Marcelo Rodrigues (Marcelinho):** Agora cadeira  
**Aurelio Saraiva:** deixa eu ver, ó. Precisa, obrigatoriamente precisa dessa Líbia aqui, tá?  
**Vinicius Rodrigues:** Deixa ver.  
**Aurelio Saraiva:** Isso precisa est lá. Eu vou te mandar também a implementação aqui do local.  
**Vinicius Rodrigues:** Mas essa Precisa Isa.  
**Aurelio Saraiva:** Essa Libra é obrigatória ali, tá, para usar qualquer recurso da WS da do Cleditas. Por quê? Tá, ela ela reconhece a autenticação baseada na eh baseada no que o cubernet injeta automaticamente nos pod.  
**Marcelo Rodrigues (Marcelinho):** Isso injeta os environment já, né,  
**Aurelio Saraiva:** Sim,  
**Vinicius Rodrigues:** Ah,  
**Marcelo Rodrigues (Marcelinho):** com as credenciais da WS.  
**Vinicius Rodrigues:** boa.  
**Aurelio Saraiva:** ele já injetam em vários. Então, se não tivesse a libagar o a biblioteca, não consegue saber. Aí acaba pedindo a a WS region username key, essas coisas  
**Vinicius Rodrigues:** Boa, boa.  
**Aurelio Saraiva:** assim.  
   
 

### 00:50:57

   
**Vinicius Rodrigues:** Então isso aqui com então com essa libernet vai conseguir injetar essas variáveis que tá faltando, que é justamente as credenciais de acesso,  
**Aurelio Saraiva:** Isso. O Cubanet já tá injetando essa essas variáveis,  
**Vinicius Rodrigues:** né?  
**Aurelio Saraiva:** tá? O ponto é que eh a sua implementação no Cing, ela não sabe ler essa implementação automaticamente,  
**Marcelo Rodrigues (Marcelinho):** Agora No.  
**Vinicius Rodrigues:** Tá  
**Aurelio Saraiva:** tá?  
**Vinicius Rodrigues:** beleza,  
**Aurelio Saraiva:** E aí preciso dessa lib aqui que ela vai ler e injetar isso no teu código de forma dinâmica. Assim é só instalar,  
**Vinicius Rodrigues:** perfeito.  
**Aurelio Saraiva:** não ter não ter que fazer nada,  
**Vinicius Rodrigues:** Perfeito. Não, eu só não instalei essa lib Spring Cloud WS,  
**Aurelio Saraiva:** tá?  
**Vinicius Rodrigues:** que é um warper para essa lib aqui. Então, ela não tá explicitamente e ali nas dependências, mas por baixo dos panos dessa springa WS ela existe. Mas talvez  
**Aurelio Saraiva:** Tá. É beleza. Tem que ver se a se se é a mesma implementação, tá? Isso é um ponto.  
   
 

### 00:51:42

   
**Aurelio Saraiva:** Tem que tomar cuidado aí, tá? Se essa biblioteca que vocês estão usando, ela às vezes ela não criou uma camada que impeça esse tipo de funcionamento de Cubanet, tá?  
**Vinicius Rodrigues:** Hum.  
**Aurelio Saraiva:** Porque assim,  
**Vinicius Rodrigues:** Cara,  
**Aurelio Saraiva:** pode ser que ela tá funcionando, porque assim,  
**Vinicius Rodrigues:** Ja.  
**Aurelio Saraiva:** se ela se ela impedir esse funcionamento de de pegar via conven, tá? É só para só só para validar, tá? Ou se ela às vezes ela tem uma outra implementação que abstrai também o o STS aí, tá? Não sei, talvez ela tem que instalar, tem que dar uma verificada, tá?  
**Vinicius Rodrigues:** Beleza. Eh,  
**Aurelio Saraiva:** Mas precisa de uma libre  
**Vinicius Rodrigues:** o STS, tá? Beleza. Vou vou fazer o teste aqui. Eu eu também não tenho STS aqui porque até até porque programaticamente a gente não  
**Aurelio Saraiva:** adicional.  
**Vinicius Rodrigues:** depende dela, né? Agora talvez agora agora agora entendi que por baixo dos planos o Cubnet talvez precise. Não, fechou. Vou instalar e vou ver se dá certo.  
**Marcelo Rodrigues (Marcelinho):** Mas esse essa lib,  
   
 

### 00:52:41

   
**Vinicius Rodrigues:** Hum.  
**Aurelio Saraiva:** Pior que não tem.  
**Vinicius Rodrigues:** Não tem.  
**Aurelio Saraiva:** Eu tava olhando lá,  
**Vinicius Rodrigues:** Eh,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Vinicius Rodrigues:** M.  
**Aurelio Saraiva:** eu até olhei lá. Talvez ela tinha que ter a padrão lá.  
**Marcelo Rodrigues (Marcelinho):** É isso. É, então o dura é que aquilo, acho que o pessoal enxugou porque ah,  
**Aurelio Saraiva:** Nossa,  
**Marcelo Rodrigues (Marcelinho):** nem sempre faz sentido SQS, mas pô, a gente precisava ter uma opção também, né? Que eu quero ah um template de SQS, sei lá, que nem o tipo um Spring Starter.  
**Aurelio Saraiva:** se vai precisar SQS, S3, qualquer eh red, não, tá? SQS, S3 vai obrigatoriamente precisar.  
**Marcelo Rodrigues (Marcelinho):** É, então  
**Aurelio Saraiva:** Tá?  
**Vinicius Rodrigues:** Entendi.  
**Aurelio Saraiva:** Só não precisa pro redí e pro post porque ele acaba criando uma outra distância e aí sim ele cria uma variável de ambiente,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** né?  
**Vinicius Rodrigues:** Exato. Ah, não. Beleza. Vou testar.  
   
 

### 00:53:23

   
**Vinicius Rodrigues:** Mas e aí se eu não conseguir talvez eu faça até um revert aqui do BR para Não tá logando muito, não tem muito log não tem não tá indexando muito log, tá? Acho que deu 1000 em uma hora, mas é legal corrigir para não ficar eh em retry ali em stagem. Mas beleza, gente. Obrigado.  
**Renan Santos:** Eu tô só não vou deletar, cara, para ficar aqui o histórico, tá? Responder umas algumas coisas mais antigas aqui, caso vocês queiram  
**Aurelio Saraiva:** Bom, gente, eu vou saindo já porque tá  
**Renan Santos:** consultar. Boa. Valeu, pessoal.  
**Marcelo Rodrigues (Marcelinho):** Valeu,  
**Vinicius Rodrigues:** Feito.  
**Renan Santos:** Escolhão. Deixei os desenhos, minnie, mas não crei testes ainda, tá? Imagino que ainda não precisa a gente entrar nesse detalhe aqui, porque a gente tem bastante tese que tá aqui ainda,  
**Vinicius Rodrigues:** Exato.  
**Renan Santos:** né?  
**Vinicius Rodrigues:** vai levar um tempinho.  
**Renan Santos:** Próximo refim, é,  
**Vinicius Rodrigues:** M.  
**Renan Santos:** no próximo refim a gente podechar em tarefas, tá? Voltar para cá e olhar, pô, o que que a gente já fez aqui? Que que já tá mapeado de 10 ou não, eh, pra gente mapeada aí para ficar completinho lá o que volta, olhar para esse da análise de crédito para começar a criar tesques dele, né? Que que a gente vai precisar ter de tesque?  
**Vinicius Rodrigues:** Beleza, beleza.  
   
 

### A transcrição foi encerrada após 00:55:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
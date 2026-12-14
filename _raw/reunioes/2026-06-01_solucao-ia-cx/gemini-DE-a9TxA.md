# ð Observações  

 jun. 1, 2026

## Solução IA CX

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Danilo Chicale](mailto:danilo.chicale@creditas.com)

Anexos [Solução IA CX](https://calendar.google.com/calendar/event?eid=MDc3NG81MmhodGlkZDYyMGYzY3UwM29mN2kgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?usp=drive_web&tab=t.b2zehkyn38xj) 

  
  

### Resumo

Revisão detalhada da evolução da arquitetura de agentes via migração para Twilio Flex e padronização MCP.  
  
**Evolução da arquitetura agentes**  
A migração do Twilio Studio para Twilio Flex resolveu problemas de timeout. A transição para a versão V3 adotou LangChain e LangGraph para maior controle.  
  
**Implementação de ferramentas MCP**  
Serviços agora expõem ferramentas MCP nativas para maior eficiência. A gestão de chaves por agente otimizou a análise de custos no Light LLM.  
  
**Escalabilidade e monitoramento**  
A padronização de habilidades visa escalar para 70 agentes. Dados de avaliação estão migrando do Google Sheets para o Data Lake via Quicksight.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Danilo Chicale\] Migrar Resultados Avaliacao: Transferir os dados de avaliacao do Google Sheets para o Data Lake para permitir consulta no Quicksite.
  - \[O grupo\] Planejar Escala Agentes: Agendar novas reunioes para definir a estrutura organizacional e a estrategia de escalabilidade dos agentes.

  
  

### Detalhes

  - **Histórico e evolução da arquitetura de agentes**: Danilo Chicale detalha que, inicialmente, a integração com a equipe de comunicação utilizava Twilio Studio, mas problemas de timeout, com limite de 15 segundos, exigiram uma migração para Twilio Flex. Essa nova versão permitiu maior controle sobre o tempo de resposta e melhor agregação de mensagens, contando com serviços como Flex Border e Intelligence Border, além de utilizar o Flagsmith para configurações de prompts, modelos e testes A/B ([00:01:19](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.g2xknbojwutw)).
  - **Configuração e gerenciamento de sessão**: Durante a discussão, Danilo Chicale e Aurelio Saraiva esclarecem que as configurações, como a versão do prompt ou o modelo, são globais e não persistidas por sessão individual, exceto por regras de direcionamento para agentes. A evolução da tecnologia seguiu de Langflow para o uso de LangChain e LangGraph, marcando a transição para a versão V3 dos agentes conversacionais ([00:04:18](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.okh60hy98fqs)).
  - **Evolução das ferramentas e MCP**: Danilo Chicale explica que, na primeira versão, o agente utilizava bases de conhecimento do Confluence e três ferramentas de consulta (Get Invoices, Get Installments, Get Promises by Law) que foram posteriormente consolidadas no serviço "Get Negotiation Context" para otimizar requisições ([00:05:29](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.ttm2i7qw94xh)). Além disso, operações como "send message", "escalate to human" e "close conversation" foram integradas como ferramentas MCP (Model Context Protocol), embora o "send message" tenha sido movido para o final do fluxo para garantir determinismo ([00:08:10](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.8d63wwn7ii4w)).
  - **Arquitetura de serviços e MCP**: A implementação técnica envolve serviços que expõem ferramentas MCP usando o SDK oficial em TypeScript, permitindo que o sistema atue de forma assíncrona com o Twilio Flex ([00:09:44](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.5mke15o0zpvv)) ([00:11:52](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.7kx6m863ktqb)). Danilo Chicale ressalta que essa abordagem evita a necessidade de criar um serviço intermediário complexo, preferindo integrar o MCP diretamente nos domínios específicos ([00:11:02](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.p710rzbrrwdy)).
  - **Estratégia de implementação de MCP**: Aurelio Saraiva e Danilo Chicale concordam que o ideal é que os serviços exponham MCPs nativos, em vez de depender exclusivamente do "Fast MCP", que serve apenas como uma alternativa de curto prazo. A limitação de usar apenas definições de Open API reside no fato de que essas especificações são voltadas para humanos e não fornecem descrições adequadas para que o agente utilize as ferramentas de forma eficiente ([00:13:58](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.ijfo9oyvhqwe)) ([00:16:11](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.o5buwk4xor08)).
  - **Desafios de autenticação e gestão de chaves**: Danilo Chicale menciona que a autenticação atual entre o Twilio Flex Border e os serviços internos ainda utiliza Basic auth, o que requer ajustes ([00:17:07](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.3t7i1457pw9h)). Além disso, a gestão de chaves de API passou a ser feita por agente, e não por projeto, para permitir que o Light LLM forneça dados de custos precisos por agente e por avaliador dentro da camada analítica ([00:19:19](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.uqx9cvrnlhdd)).
  - **Avaliação de performance e processamento de mídia**: Danilo Chicale relata que o processo de avaliação (LLM Judge) ocorre após o encerramento da conversa, fornecendo insights valiosos para a qualidade e para o produto. A migração para a V3 foi motivada por dificuldades técnicas anteriores, incluindo o processamento de mídia e imagens, bem como problemas com o armazenamento em PostgreSQL, visando reduzir um gap de mais de 25% de transbordo ([00:20:32](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.vmpcw59xrnn9)).
  - **Analytics e monitoramento de dados**: Atualmente, os resultados das avaliações são depositados em planilhas do Google Sheets, mas Danilo Chicale está em processo de migração desses dados para o Data Lake, permitindo uma consulta mais eficiente via Quicksight ([00:24:00](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.sxm0kgt6bwlt)).
  - **Escalabilidade e futuro dos agentes**: Para escalar o processo para outras atividades, Danilo Chicale defende a padronização de habilidades (skills) e o uso de LangChain com LangGraph, preparando a estrutura para gerenciar potencialmente cerca de 70 agentes e subagentes ([00:25:12](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.h4kmw84p0cfs)). A reutilização de componentes entre diferentes áreas, como vendas e cobrança, é vista como um benefício estratégico para evitar a redundância de desenvolvimento ([00:27:38](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.ooezxhowbxt8)).
  - **Estrutura organizacional e próximos passos**: Aurelio Saraiva questiona se a arquitetura deve continuar centralizada em uma única aplicação de API de conversação ou se deve ser distribuída para garantir maior independência entre escopos. Danilo Chicale e Aurelio Saraiva concordam em continuar o diálogo para definir uma estrutura de monorrepo ou de serviços distribuídos que facilite essa escala futura ([00:28:51](https://docs.google.com/document/d/1imNT_JwoJPKpaQ63lgk3a7k-RUytumghDnrDE-a9TxA/edit?ouid=108913238464406425154#heading=h.81m8u4519hxz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=sMP2ID8KN7eXRe1IFx0mDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## Solução IA CX - Transcrição

### 00:00:00

   
**Danilo Chicale:** LM e a Open Layer para construir o agente. Eh, a gente tem uma integração com aquilo. Todos esses essas visões é que elas são esse histórico, né, de de como a gente nasceu e como a gente foi evoluindo, né? E lá no começo, eh, desde o começo, a gente tá integrado com o te communication, né, pra gente fazer uma separação do o que que é o ilho,  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** o que que tá referente ali a à conversa em si e o que que é o agente, né? Por exemplo, o pessoal de communication hoje resolve problemas com agregação das mensagens pra gente não ficar mandando: "Oi, beleza, tudo bem pra gente". Eles fazem uma agregação ali basada em tempo. Eu não tenho mais certeza se tá em 10 ou 15 segundos, mas a gente recebe essa requisição já agrupada, né, pra gente ter um resultado um pouco melhor. Eh, toda essa construção inicialmente lá no V1 foi feita no Twil Studio e dentro do Twil Studio ele fazia a chamada pro Laneflow. Ali a gente começou a ter um problema de timeout, que basicamente é uma restrição dentro do T Stúio.  
   
 

### 00:01:19

   
**Danilo Chicale:** Ele tinha algumas integrações que o tempo máximo para resposta acho que era de 15 segundos,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** se eu não me engano. E foi um problema que o pessoal de seguros enfrentou, foi, enfim, era um problema conhecido ali pro pessoal de communication. a gente entendeu que determinadas tarefas pelo pela complexidade que que tinha ali por usar MCP server, base de conhecimento, enfim, uma série de coisas, eh a gente passava desse tempo em vários momentos e não tava sendo muito efetivo a gente fazer a integração pelo Twil Studio. Dito isso, ah, o pessoal de communication construiu uma segunda versão ali no Twil Flex. Então, de forma resumida, no Toil Flex,  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** a galera consegue sobrescrever um web hook de recebimento de mensagem e lidar com isso no tempo que for necessário, né? Então, atrás desse web hook do Tril Flex acontece a agregação, continua existindo a agregação, né? Deixa eu ver aqui se tem zoom.  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** E dali paraa frente eles trabalham essa informação até chegar no LAN flow. Isso daí passa por dois serviços de communication, que é o Flex Border, que é um serviço que ele já existia aí um tempo para lidar com com as integrações, com a parte física ali dentro da TIL.  
   
 

### 00:02:53

   
**Danilo Chicale:** E eles criaram um segundo serviço que é o Intelligence Border,  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** que é onde ele faz as integrações com os agentes em si. Então eles têm essa integração flex border inteligência border. O daqui paraa frente a já começa a entrar aqui dentro do nosso domínio do agente que a gente construiu. Quando a gente recebe essa mensagem ali pro no L flow, a gente já passou por uma camada também ali do Flagmith, né? Todo, todas as requisições que a gente faz pro agente, tem alguns parâmetros que são referentes àquela sessão, vamos chamar de tipo parâmetros adicionais de contexto. E tem as configurações normais do modelo, temperatura, qual a versão do prompt que tá sendo usada, enfim, tem uma série de coisas assim. Tudo isso hoje eh tá configurável pelo FlexMIT.  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** Então hoje se você fala assim: "Pô, eu quero usar uma outra versão do Prompt ou eu quero testar fazer um teste AB." Hoje tudo isso a gente configura ali pelo  
**Aurelio Saraiva:** Tá.  
**Danilo Chicale:** FlexM.  
**Aurelio Saraiva:** Mas eh dúvida. Se o usuário tá numa sessão com uma versão, modelo específico e eu mudo no flagsmit.  
   
 

### 00:04:18

   
**Aurelio Saraiva:** né? Ele vai mudar uma versão, uma sessão já ativa,  
**Danilo Chicale:** Ele vai mudar uma sessão objetiva.  
**Aurelio Saraiva:** ou seja,  
**Danilo Chicale:** Hoje a gente não tem nada que  
**Aurelio Saraiva:** né? A gente não tá, a gente não tá fazendo persistência de configuração para sessão,  
**Danilo Chicale:** isole.  
**Aurelio Saraiva:** né? Ela é meio que global,  
**Danilo Chicale:** Não, isso, isso. Ela é global.  
**Aurelio Saraiva:** né?  
**Danilo Chicale:** Eh, a única a única configuração que existe paraa sessão é a que faz a separação ali dos contratos ou dos tráfegos que a gente vai considerar pro agente, né? Então, tem algumas regras que a gente consegue colocar para direcionar o atendimento para um agente ou outro, né?  
**Aurelio Saraiva:** Entendi.  
**Danilo Chicale:** E na prática hoje a gente acaba tendo um eh um fluxo do L flow, um agente que é o Agent Negociation V2, ou seja, só recapitulando, a V1 a gente tinha um problema de timeout, a V2 é onde a gente resolve esses problemas de time out, mas ainda existe dentro do land flow a implementação. O conversational agents ele é a V3 disso, que é onde a gente abandona o Leng Flow e a gente passa a usar link chain, Link graph para construir o  
   
 

### 00:05:29

   
**Aurelio Saraiva:** Tá, nessa primeira versão aqui não não precisou nenhuma aplicação nova,  
**Danilo Chicale:** agente.  
**Aurelio Saraiva:** né? basicamente usou só o que já existia para ajustando eh as aplicações.  
**Danilo Chicale:** É, na primeira versão a gente tinha só base de conhecimento,  
**Aurelio Saraiva:** Ja.  
**Danilo Chicale:** que hoje as bases de conhecimento elas são produzidas pelo time no Confluence, no numa área específica para Iá, que é o PDI. E ele tinha uma  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** Tool que a gente quebrou, na verdade, ele tinha acesso a três tools que a gente transformou em uma só. Hoje até aquele lance que você tinha falado do Persons, né? Hoje todas essas consultas referente à informação do usuário e contexto adicional para negociação eram produzidas por três end points que já existiam ali  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** no no T Flex, no Flex Border, né, nessa nesse serviço aqui. E além disso, o Flexborder, ele tem as funcionalidades, por exemplo, de o send message, ele tem o escalate to human. Todas essas funcionalidades elas existem ali dentro da Twil, do universo da Twil. Então a gente foi falando assim, tá legal?  
   
 

### 00:06:42

   
**Danilo Chicale:** Eu tenho send message, tem o extalate to human, tem o close conversation, que é o que encerra, envia pesquisa de satisfação, o CESAT falou: "Legal, vamos colocar, vamos expor essas essas funcionalidades como MCP actions. E aí a gente começa a usar." Então, nessa primeira versão, a gente tinha três tools, três tools de consulta só e a base de conhecimento. Na V2 a gente já começou a evoluir mais o ecossistema de de ferramentas, né, que aí é onde a gente tá hoje, que é mais ou menos isso daqui. Eh, antes a gente usava o get invoices, get installments e get promises by law, que é onde a gente usa o loan em boa parte das transações, né? A gente percebeu que o agente ele tava tendo muita dificuldade, mesmo a gente gastando tempo com a com descrição da TU, Promptinha erros em alguns momentos quando ele fazia request para esse serviço. a gente pegou alguns casos bem interessantes ali, inclusive dele receber um ID e na hora dele fazer a requisição, ele omitir um caracter do UID, assim, do meio do UID em tempo de requisição. E aí a gente falou:  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** "Putz, é beleza. Pra gente mitigar isso,  
   
 

### 00:08:10

   
**Danilo Chicale:** a gente simplificou o serviço. Então, a gente criou o Get Negociation context, que ele só recebe um parâmetro, que é o da sessão que tá trafegando ali no momento. Então, baseado na da sessão, no backend ali atrás do MCP action, ele faz essas três chamadas em paralelo, ajusta que precisa e a gente sai do outro lado. Então, na V2, além dessa desse refinamento aí que a gente fez na nessa Tol, que era mais importante pra gente, a gente passou a dar acesso a operações de modificadores, aqui no caso, né, tipo o close conversation, o send message e o escalate touma. Essas três tools, num primeiro momento, a gente atribuiu pro agente, trabalhou no prompt e falou: "E vira aí, né? Pegue, pegue a vida". A gente trabalhou com limite de chamadas, com quantas vezes ele poderia chamar o Send Message ou Scalet Shuman ou Close Conversation.  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** E a gente também pegou alguns problemas dando autonomia total com essas ferramentas pra gente. Então a gente pegou casos em que ele invocava o send message mais de uma vez, mesmo a gente colocando alguns limites. A gente pegou alguns casos em ordem de chamada que ele também mesmo tendo o roteiro de atendimento, ele tava acionando algumas operações fora de ordem ou simplesmente não chamando.  
   
 

### 00:09:44

   
**Danilo Chicale:** E essas três que é o close conversation sem messager installas acabam sendo,  
**Aurelio Saraiva:** А  
**Danilo Chicale:** principalmente o send message, ela precisa ser determinística. Então, a gente tirou o send message do do agente e a gente deixou ele no final do fluxo, que é aí que entra o lance da gente ter o até o L graph pra gente ter um um nó ali no final e é responsável pela parte do S message Message,  
**Aurelio Saraiva:** Aha.  
**Danilo Chicale:** né? E essa é a operação a a na V2, né? A partir do momento que a gente migra pro pra sobrescrita do web hook ali no flex border e o send message que existe no final do fluxo ali do agente, aí a gente consegue ficar num cenário assíncrono, né? A Tuío invoca a gente, em algum momento o agente em si responde a mensagem. Isso daqui foi o que  
**Aurelio Saraiva:** E essas essas toas aí, por exemplo, que estão batendo lá em service,  
**Danilo Chicale:** resolveu.  
**Aurelio Saraiva:** em IPI E elas hoje elas eh onde que elas estão eh eh configuradas assim?  
**Danilo Chicale:** Todas elas estão configuradas no lá no light  
**Aurelio Saraiva:** Sim. Não, mas elas estão configuradas.  
   
 

### 00:11:02

   
**Danilo Chicale:** frenme.  
**Aurelio Saraiva:** Quem que gerou essas torres, né? Tipo, alguém tem que alguém tem que expor a tu, né? Para tá no light ll, né?  
**Danilo Chicale:** Ah, sim, sim, sim. Foi o nosso time que a gente fez. O  
**Aurelio Saraiva:** Mas aí foi feito diretamente no serviço do service. É isso. Isso que eu não  
**Danilo Chicale:** foi feito,  
**Aurelio Saraiva:** entendi.  
**Danilo Chicale:** não foi feito diretamente no Twil Flexborder. Esse cara  
**Aurelio Saraiva:** Ah, tá. Twil Flexbard.  
**Danilo Chicale:** aqui  
**Aurelio Saraiva:** Vocês estão batendo na IPI desses serviços e transformando em to.  
**Danilo Chicale:** isso,  
**Aurelio Saraiva:** Tá, entendi. Então,  
**Danilo Chicale:** mas ele ele  
**Aurelio Saraiva:** na verdade, o serviço não tá expondo nenhuma,  
**Danilo Chicale:** tá tá  
**Aurelio Saraiva:** não tá não tá expondo nenhuma Tur, né? Ele tá ele continua expondo só IPI, não, ele continua sendo expondo só IPI,  
**Danilo Chicale:** tá  
**Aurelio Saraiva:** né?  
   
 

### 00:11:52

   
**Aurelio Saraiva:** E aí na tu flex que vocês transformam a IPI em tools, né?  
**Danilo Chicale:** esse serviço aqui, ele já expunha o as IP aí agora a gente adicionou o barra mcp aqui nele usando o SDK MCP nele mesmo.  
**Aurelio Saraiva:** Ah, tá. Então ele então ele tem ele tem um MCP.  
**Danilo Chicale:** Isso. Ele ele tem o  
**Aurelio Saraiva:** Ah, tá. E ele tem um SCP.  
**Danilo Chicale:** MCP.  
**Aurelio Saraiva:** E aí ele chama as IP para operar.  
**Danilo Chicale:** Isso. Isso. Exatamente. Ele já tinha tudo que ele precisava ali dentro dele, né? Principalmente.  
**Aurelio Saraiva:** Uhum.  
**Danilo Chicale:** Eh, ah, deixa eu ver se eu lembro. Eu acho que ele já tem integração com Person, ele já tem integração com alguns outros serviços internos.  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** Toda a questão de autorização desse serviço com as dep criar um novo o FCH MCP ou qualquer coisa desse tipo, a gente adotou nesse repositório a implementação do NCP.  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** Então tem uns annotations ali para algumas operações que ficam expostas.  
   
 

### 00:12:53

   
**Danilo Chicale:** E aí a gente usa o SDK oficial do do MCP mesmo da TypeScript. Nesse  
**Aurelio Saraiva:** Tá legal.  
**Danilo Chicale:** caso,  
**Aurelio Saraiva:** Eh, bom, essa aplicação tá em Tab, é isso? Tá,  
**Danilo Chicale:** essa daqui é  
**Aurelio Saraiva:** né? Tá legal.  
**Danilo Chicale:** Tabscript.  
**Aurelio Saraiva:** É porque é essa essa é uma informação interessante aí para para eu acompanhar, né? Porque eh a gente tá, pelo que eu tendi, a gente tá tendo um serviço, né, que ela ele funciona basicamente como um quase que um BFF de MCP, né, para IPs internas, né, quando na verdade os serviços internos e que deveriam estar fornecendo MCPs, né,  
**Danilo Chicale:** Eh, a  
**Aurelio Saraiva:** tipo eh eh não deveria ter um serviço intermediário interagindo com personar e em MCP. sendo que Person, tá? Person hoje, tá? Tô querendo ainda, né? Mas é eh no final eu deveria tá delegando pros serviços, né? De específico, né? Assim como service ali, né? Service deveria, o próprio serviço de service deveria expor uns MCP específico,  
   
 

### 00:13:58

   
**Danilo Chicale:** Sim.  
**Aurelio Saraiva:** né?  
**Danilo Chicale:** oest MCP, que é basicamente uma camada que a gente poderia colocar por cima, poderia trabalhar como equivalente a um BFF e usar a integração com o a spec da Open API para expor. a gente considerou, a gente chegou a usar a p\*\*\* no começo. Só que a limitação que a gente pegou é se o seu serviço ele, o design dele tem algum, alguma coisa ali que tá dificultando a gente invocar as tools, as actions por complexidade do payload, por você ter que tá gastando muito mais tempo explicando do que plugando A com B,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** né? Eh, acaba que essa é a limitação. Você vai est limitado pelas descrições dos serviços que eles já têm. E aí se não tiver você que vai ter que criar essa sobrescrita de qualquer forma, né? Você fala: "Pô, vamos dar um exemplo, vamos assumir que eu exponho person dele da PI." Beleza? Aí vamos assumir que uma das operações nem tem descrição lá no no Sweder, beleza? nem vai ter descrição pro na definição do serviço.  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:15:11

   
**Danilo Chicale:** Dito isso, o cliente que tiver usando essa action vai ter que escrever pra gente.  
**Aurelio Saraiva:** Sim,  
**Danilo Chicale:** Então, a  
**Aurelio Saraiva:** porque são a as descrições do do Open PI são muito básicas, né? Porque elas geralmente são muito diretas para um humano,  
**Danilo Chicale:** gente  
**Aurelio Saraiva:** né? Ela só faz o update da informação, né? Esse camp é tal coisa, mas eh ela não foi, não é uma descrição de pro agente como referência de utilizar aquela aquela tua ou não, né? para a quantidade de informação que ela expõe, né?  
**Danilo Chicale:** aí é Ah,  
**Aurelio Saraiva:** Muito mais muito mais do que talvez o agente precisaria,  
**Danilo Chicale:** então acabou que se for uma uma coisa mais consciente e desenvolver as MCP actions dentro do  
**Aurelio Saraiva:** né?  
**Danilo Chicale:** domínio específico ali, sem ter só uma tradução, tem um valor maior do que simplesmente você falar: "Ah, toma aí 30 operações que necessariamente vão funcionar bem ou vão ter um resultado tão tão  
**Aurelio Saraiva:** Uhum. É,  
**Danilo Chicale:** legal".  
**Aurelio Saraiva:** esse ponto a gente tá indo assim, a gente não quer o Fest MCP, tá? Eh, assim,  
   
 

### 00:16:11

   
**Danilo Chicale:** Uhum.  
**Aurelio Saraiva:** o FCH MCP é só para, cara, é o último caso se eu precisar de alguma coisa, sabe? Mas não é a nossa ideia,  
**Danilo Chicale:** Угу.  
**Aurelio Saraiva:** né? A ideia é que o próprio serviço exponha MCP nativos, tá? Então, assim, eh, por exemplo, aquele serviço que eu mandei o de Pal ali, né? Eu tô fazendo uns testes de um agente que entra nas aplicações, né, e faz o setup de todo o processo MCP, já com várias estruturas, né? Eh, assim, tipo, ele tá criando ali um único MCP, seleciono com ação baseado em algum controller, né, básico, né, mas a ideia conforme vai precisando, né, ter que entrar na aplicação e criando novos MCP, né, mas aí é conectando com coisa que já existe, né, e aí sim, né, criando as descrições, né, coerente pro agente, né, e não descrições eh para humano só, né,  
**Danilo Chicale:** Uhum. Eh,  
**Aurelio Saraiva:** né?  
**Danilo Chicale:** né? Essa parte eu acho que tá tá meio que a gente conseguiu entender.  
   
 

### 00:17:07

   
**Danilo Chicale:** A gente testou bem o o Fash MCP porque a proposta era legal. A proposta era, pô, entregar valor rápido ou cobrir uma superfície aqui que não necessariamente a galera vai ter tempo hábil para implementar. Mas na prática, eu acho que ali o o template de cotlin, essa padronização, fala assim, ó, tem um serviço que já existe aqui, que já segue o o próprio template, é mais fácil pra galera adotar usando o SDK de cotlin, enfim,  
**Aurelio Saraiva:** Sim,  
**Danilo Chicale:** e ser mais intencional ali nas ações que a galera vai expor.  
**Aurelio Saraiva:** é com certeza. É o o que tá o que tá me bloqueando agora para começar a liberar MCP em massa é só autoendicação. É isso que tá faltando. Você fechar ponto lá da da autoindicação, né, que é eh tirando isso, a gente consegue liberar MCP em massa já para vários serviços internos, né?  
**Danilo Chicale:** Uhum. É, tem algumas coisas que a gente precisa ajustar também. no nesse próprio serviço, a autenticação que ele tem entre o o trilho flex border e o lightm tá como basic ainda, então não é ideal ainda,  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:18:15

   
**Danilo Chicale:** mas a gente preferiu colocar do que não colocar nada,  
**Aurelio Saraiva:** Sim.  
**Danilo Chicale:** né?  
**Aurelio Saraiva:** Não. Sim.  
**Danilo Chicale:** Então,  
**Aurelio Saraiva:** Legal. E assim, cara, na sua na sua opinião aí, né, dentro de tudo que isso que você mostrou,  
**Danilo Chicale:** uma  
**Aurelio Saraiva:** né? Beleza. Eh, tudo isso que você mostrou é apenas o a parte de negociação, certo?  
**Danilo Chicale:** toda é a parte de toda aquela parte do começo da da Twil.  
**Aurelio Saraiva:** De cobrança.  
**Danilo Chicale:** Hoje eu gosto de pensando assim,  
**Aurelio Saraiva:** Uhum.  
**Danilo Chicale:** na fronteira de communication eles já têm como configurar os baseado ali num conversation específico, eles têm como criar esse caminho pro agente, é configurável.  
**Aurelio Saraiva:** Угу.  
**Danilo Chicale:** A gente tem parametrização por agente no Flagsmit para invocar os agentes e tem a agregação de mensagens. Algumas dessas coisas eles estão tendo que fazer algumas melhorias ali, lidar com agregação, evento e tudo mais para ficar melhor, aguentar um volume maior. Mas por hora, todos os casos conversacionais eles vão se beneficiar desse caminho que já existe ali em communication.  
   
 

### 00:19:19

   
**Danilo Chicale:** A gente não reescreve essa parte. Então o escopo das factories acaba sendo só do agente paraa frente mesmo. H ah ah,  
**Aurelio Saraiva:** Tá.  
**Danilo Chicale:** tem um uma outra coisa também que é só um detalhe, Aurélio, tipo, a gente antes os L flows eles tinham uma credencial para acessar os modelos de  
**Aurelio Saraiva:** Ja.  
**Danilo Chicale:** linguagem por BU, por LFOW. Então eu tinha minha Open API key pro LFW communication, minha openi key proflow insurance, mas tinha um desafio que a gente tinha que era alguns desses domínios a gente falava,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** pô, tem usate que é cross communication, né, literalmente um deles que ele falava, pô, eu tenho N1, tenho collections, tenho sales, tenho toda uma estrutura aqui por baixo. Então, a gente já entendia que esse cenário era mais cross. Mas hoje a gente tá quebrando chave de API por agente,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** não por projeto, não por área, porque a gente fez um trabalho ali no Light LLM de levar os dados do Light LLM pro Lake, pra camada analítica. Isso para ter a visão de custo, não de conversa, não detalhe de do que tá acontecendo ali na conversa em si.  
   
 

### 00:20:32

   
**Danilo Chicale:** E aí, dessa forma, a gente tem os custos no nível do agente, né, do agente, do evaluator. Eh, vale também falar, isso vai ficar interessante, o o processo de evaluation que a gente tá fazendo hoje com LLMS Jud, ele acontece depois do CESAT. Então você tá conversando com o usuário, a partir do momento que colou o close conversation, a gente pega toda a sessão. Então a gente pega o ID da sessão,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** pega todas as mensagens desse ID de sessão e tá no redis, no caso, e propaga para um outro agente que é o Evaluator. Hoje a gente tem um evaluator de qualidade e um evaluator de produto. identificar todos os itens de qualidade que o Márcio trabalha aqui no time vai ajustando. E o de produto, ele levanta possibilidades de melhoria pro nosso fluxo, né? Hoje a gente já sabe que o a gente tá indo bem, o a gente tá convertendo legal e a gente já sabe qual que é o gap dele, que é processamento de imagem e mídia. Isso é o que a gente resolveu na V3,  
**Aurelio Saraiva:** Mhm.  
**Danilo Chicale:** porque a gente teve uma porrada de entr flow desde como ele lida com o pulling no PS, que é uma porcaria.  
   
 

### 00:21:54

   
**Danilo Chicale:** E aí a gente entrou numa seara com data engineering para resolver a parte de pulling, de conexão do PSG.  
**Aurelio Saraiva:** Mas por que o PG?  
**Danilo Chicale:** E aí deu uma travada nisso.  
**Aurelio Saraiva:** Por que precisou acessar o PG diretamente?  
**Danilo Chicale:** É porque quando o o Lengflow você faz o upload do arquivo, você literalmente vai manter ele num num armazenamento em algum momento. Aí a gente no caso tinha o a opção de usar o S3, mas a gente precisava de um bucket com a modalidade reading. E aí a gente não tinha disponível. E enfim,  
**Aurelio Saraiva:** Uhum. Ah, tá.  
**Danilo Chicale:** aí já não resolviam,  
**Aurelio Saraiva:** Mas isso é configuração do Light LM, né? É uma configuração. Não necessariamente vocês estão usando diretamente para acessar o PG.  
**Danilo Chicale:** não era uma config, é uma configuração do Linkflow, do próprio Lflow.  
**Aurelio Saraiva:** FL  
**Danilo Chicale:** É, a gente a gente chegou a trocar ideia com eles mesmo, com o founder lá na CR do dia que eles foram lá,  
**Aurelio Saraiva:** Mhm.  
**Danilo Chicale:** mas tava muito travado assim e não devia ser tão travado pra gente implementar essa feature, né?  
   
 

### 00:22:56

   
**Danilo Chicale:** A gente falou: "Pô, vamos fazer o seguinte, então. Vamos acelerar a migração para V3, vamos atrelar o processamento de mídia,  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** arquivo e uma série de outras coisas na V3, porque a gente já tem implementado e a gente já viu funcionando." A gente fez teste até com, para você ter ideia que foi muito divertida essa parte, com figurinha, sticker. A galera tipo falava assim: "Ah, não sei o que do meu boleto". O cara mandava tipo um gato fazendo um joia assim, falava: "É nós, parça". Aíe, ah, entendi que você quer fazer a confirmação. Ô, põe uma surpresa pra gente, porque a gente tava assumindo que a forma com que as as figurinhas iam chegar ia ser diferente da forma com que as imagens chegam na parte de mídia e comprovante de pagamento. Então a mudança para V3 pra gente foi bem isso, assim, pra gente habilitar essas features que a gente já entende que tem um gap ali de mais de 25% de transbordo. Então a gente vai ter uma mudança expressiva de performance que já tá legal. E e é isso,  
**Aurelio Saraiva:** Угуm.  
   
 

### 00:24:00

   
**Danilo Chicale:** assim, muito disso foi o processo de evaluation que a gente colocou na ponta que deu insight pra gente do que do que melhorar. Hoje a galera de negócio aqui, tipo, principalmente a Mari, ela fica plugada em algumas planilhas ali no Google Sheets, que é onde os resultados dos evaluations estão sendo depositados, mas é meio que temporário porque eu tô acertando com a galera para isso também pro pro Lake e já tá mais fácil ali para consultar no Quicksite,  
**Aurelio Saraiva:** Tá legal.  
**Danilo Chicale:** né?  
**Aurelio Saraiva:** Deixa uma, tá acabando o tempo aí, mas é, deixa eu perguntar uma última coisa, aí cara, na sua visão, porque assim, isso foi um processo, o único processo que a gente tá fazendo, sabe, de tipo de eh, cara, foi o processo de cobrança, né? Aí, só que eu tenho n tarefas para fazer. Tem muita coisa para fazer se eu quiser automatizar e fazer muito mais coisa com IA.  
**Danilo Chicale:** M.  
**Aurelio Saraiva:** Eh, hoje o que que você enxerga no seu desafio aí pra gente conseguir escalar, né? Assim, não tô dizendo nem escalar o modelo de cobrança, tá? Supondo que a gente resolve o problema de cobrança ali, porque eh token, processamento, né, e tudo mais, isso a gente resolve, mas no processo de escalar para outras atividades, né?  
   
 

### 00:25:12

   
**Danilo Chicale:** Ah,  
**Aurelio Saraiva:** Eh, porque a gente tá nessa parte de de cobrança.  
**Danilo Chicale:** sim.  
**Aurelio Saraiva:** Quanto tempo a gente levou desde o momento que a gente começou a falar? Deve tá o quê? Uns três meses já, dois, 4 meses, né? Então, na sua opinião assim, cara, eh, que que qual que é o gargalo hoje se a gente quisesse começar a expandir esse processo, né, para várias outras tarefas, né?  
**Danilo Chicale:** Uhum. Ah, para mim tá bem claro já. Inclusive, é literalmente por isso que a V3 existe, né? Por isso que eu tô nessa nessa quest. E o resultado que eu queria chegar no final é a gente vivenciou o us de cobrança aqui de collections. A gente endereçou uma série de problemas no meio do caminho e agora a gente tá assim legal, tá num resultado legal. perdão,  
**Aurelio Saraiva:** Eh,  
**Danilo Chicale:** a influ.  
**Aurelio Saraiva:** M.  
**Danilo Chicale:** E aí a gente chegou num ponto que já vale a pena replicar ou usar o que a gente aprendeu como referência. E como que isso se materializa hoje em dia?  
   
 

### 00:26:22

   
**Danilo Chicale:** Uma skill. Então o que que eu imagino?  
**Aurelio Saraiva:** Угуm.  
**Danilo Chicale:** A gente precisa já estabelecer a skill paraa criação dos agentes nesse padrão de conversacional para esse use case conversacional. Eh, para isso a gente precisava migrar pro L chain com L graph, porque era uma porcaria gerar o Jon do L Flow dentro de um STD. E olha que eu tentei, eu acho muito que é por causa do produto novo deles ali que eles estão tentando endereçar isso, mas trabalhar agora em padronização, skill e usar mais agora o processo de harness, SBD e tudo mais para construção desses agentes. E e acho que é literalmente os próximos passos agora que a gente vai começar a tomar, porque o Zandoná, por exemplo, quando ele apresentou pra gente a visão do todo, assim, na prática, é quase 70 agentes embaixo do nosso escopo, assim, entre subagentes, especialistas, o N1 que tá lá na ponta.  
**Aurelio Saraiva:** Uhum.  
**Danilo Chicale:** Então tem bastante coisa. seria inviável, por exemplo, pelo Lengflow, a gente criar todos eles ali, fluxo por fluxo, componente por  
**Aurelio Saraiva:** E os agentes hoje ficariam tudo configurado naquela naquele serviço lá.  
   
 

### 00:27:38

   
**Danilo Chicale:** componente.  
**Aurelio Saraiva:** Conversation API. Tá bem aí  
**Danilo Chicale:** Tô, tô, não é só a posta pergunta, mas sim, sim. Assim,  
**Aurelio Saraiva:** morrendo.  
**Danilo Chicale:** o a ideia seria que os agentes que estão ali na ponta no WhatsApp, que estão embaixo do contexto conversacional, eles nascessem ali por já ter todo o tooling e para eles existirem.  
**Aurelio Saraiva:** Mhm.  
**Danilo Chicale:** E fora o benefício que a gente também pegou de compartilhar o Link Flow Communication, por exemplo, com salos técnica,  
**Aurelio Saraiva:** Aha.  
**Danilo Chicale:** muitas vezes a galera de sales fazia uma coisa, meu, já tava aqui do lado, eu abri uma pasta aqui do lado, falar: "p\*\*\*, demorou". Assim que a galera resolver esse problema aqui de compactação de contexto, de memória de fatos, a gente literalmente clonava o componente e reaproveitava e evoluindo tudo meio que junto, né? Eu não tinha interação entre vários repositórios.  
**Aurelio Saraiva:** Não, legal, cara. Eu preciso ir para pra outra ali. Mas muito bom. ficou, esclareceu bastante coisas aqui. Eh, vamos ver se a gente consegue bater mais uns papos aí pra gente entender.  
   
 

### 00:28:51

   
**Aurelio Saraiva:** Eu acho que a gente podia falar em como é que a gente pensa em organizar isso na parte de dos agentes, sabe? Como é que a gente organiza a estrutura paraa gente conseguir escalar, né? Eh, minha preocupação é a gente ter, talvez nesse ponto, né, uma única aplicação conversation IPI, né, eh, com múltiplos contextos dentro acreditas, sendo que eu deveria estar com isso, talvez distribuído, né? Eh, aí entra talvez muito aquela aquilo que a gente conversou, né, no monorrepo mais organizado, talvez, né, de uma forma onde cada escopo tem o eh aluner do seu da sua estrutura de forma independente, né, claro, utilizando a a base, né, construída, né, mas vamos conversar mais, tá? Aí depois a gente poxa, mas obrigado pelo pelo pelo overview aí.  
**Danilo Chicale:** Que isso? Vamos tentar manter aí. Não sei se se que é mais difícil a sua agenda.  
**Aurelio Saraiva:** Eu tô em  
**Danilo Chicale:** Tem a em qualidade que você tá, Aurélio? Só para deixar o time aqui.  
**Aurelio Saraiva:** Valência.  
**Danilo Chicale:** Valência,  
**Aurelio Saraiva:** Sim.  
**Danilo Chicale:** tá?  
**Aurelio Saraiva:** É aqui tá 5 horas da frente. Ah, é isso.  
**Danilo Chicale:** Não fechou.  
**Aurelio Saraiva:** Fechou. Então, valeu aí,  
**Danilo Chicale:** É.  
   
 

### A transcrição foi encerrada após 00:30:10

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
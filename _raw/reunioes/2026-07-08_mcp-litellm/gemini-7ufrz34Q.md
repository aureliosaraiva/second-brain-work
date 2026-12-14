# **ð Observações**  

 jul. 8, 2026

## **\[MCP\]LiteLLM**

convidado [Nedenilson João Borges](mailto:nedenilson.borges@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [Paulo Haddad](mailto:paulo.filho@creditas.com)

Anexos [\[MCP\]LiteLLM](https://calendar.google.com/calendar/event?eid=NnBobDVvZ3ZlMm1qa2lkNGlnOTRsbDlhcXAgbmVkZW5pbHNvbi5ib3JnZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?usp=drive_web&tab=t.spvetilph4cz) 

  
  

### **Resumo**

Revisão da limpeza de aplicações e alinhamento sobre padrões de configuração e autenticação via protocolos seguros.  
  
**Limpeza de aplicações inativas**  
Interrupção de 20 aplicações inativas ocorreu com sucesso. Decidiu-se aguardar 1 semana antes da deleção definitiva da infraestrutura para evitar interrupções inesperadas.  
  
**Padronização de MCPs**  
Autenticação via JSON Web Token tornou-se obrigatória para MCPs, bloqueando liberações temporariamente. Configurações devem permanecer no repositório principal para evitar fragmentação.  
  
**Ferramentas e Infraestrutura**  
Uso do catálogo do Backstage foi rejeitado devido a riscos de segurança. Centralização das configurações via Git foi validada para garantir validações automatizadas de segurança.

  
  

### **Próximas etapas**

  - \[Nedenilson João Borges\] Pesquisar Autenticação: Pesquisar a viabilidade da autenticação via JSON Web Token no Light LLM para o cenário de M\_C\_P\_ internos.
  - \[Aurelio Saraiva\] Recuperar Thread: Recuperar a thread de discussão anterior sobre a autenticação JSON Web Token e encaminhá-la para o Nedenilson.
  - \[Paulo Haddad\] Agendar Reunião: Agendar uma reunião de trinta minutos com Aurelio Saraiva e Felipe Dias para validar o desenvolvimento de automações do Kafka.

  
  

### **Detalhes**

  - **Limpeza de aplicações inativas**: Aurelio Saraiva informou que realizou um processo para identificar e parar aplicações que estavam sem novos commits por um longo período, resultando na interrupção de 20 aplicações, incluindo Kafka, Super Set, Splash, Spider Girl, Kafka Port e Kafka Hest. Além disso, foi solicitada a remoção de outras 13 aplicações. A decisão tomada foi de aguardar o prazo de uma semana; caso não haja nenhuma reclamação, a infraestrutura será deletada permanentemente ([00:01:09](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.vzv0t2w7yj2h)).
  - **Automação do processo de MCP no Light LLM**: Nedenilson João Borges introduziu a necessidade de automação para o cadastro de novos MCPs (Machine Context Protocols) no Light LLM, visando eliminar a dependência de abertura de chamados manuais para a equipe via interface do usuário ([00:02:14](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.k7774f1lnbkd)). Aurelio Saraiva esclareceu que, embora não seja necessário um processo totalmente automático, é possível automatizar a criação de Pull Requests que registram o MCP no Light LLM, simplificando a revisão de código ([00:03:32](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.nmf4xwxr4wka)).
  - **Autenticação JWT em MCPs**: Foi discutido o requisito de segurança para os MCPs. Aurelio Saraiva enfatizou que as aplicações não devem utilizar autenticação básica, mas sim o padrão JWT (JSON Web Token) da Creditas ([00:06:11](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.qjkn8dpsnlou)). A liberação do MCP Manager no Light LLM está temporariamente bloqueada aguardando uma solução que suporte essa propagação de autenticação JWT ([00:07:23](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.xbpequi5pylp)). Nedenilson João Borges se comprometeu a pesquisar a viabilidade técnica dessa implementação no Light LLM ([00:20:21](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.cb62tm7dr9ew)).
  - **Estrutura de repositórios para configurações**: Nedenilson João Borges e Felipe Dias discutiram o local ideal para armazenar os arquivos de configuração YAML dos MCPs. Após a sugestão de criar um repositório separado, Felipe Dias recomendou manter os arquivos no mesmo repositório do Light LLM, seguindo o padrão de configuração utilizado no Kong, para evitar a fragmentação do ecossistema ([00:08:26](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.p1og3tbr9tuq)). Aurelio Saraiva concordou com essa abordagem, validando que configurações do projeto devem residir dentro do projeto ([00:09:50](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.1ja6iztzphq6)).
  - **Viabilidade do Catálogo Backstage para configurações**: Nedenilson João Borges sugeriu utilizar o recurso de Catálogo Info do Backstage para gerenciar as configurações dos MCPs ([00:10:42](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.j2aglt7nk3qk)). Aurelio Saraiva expressou cautela, pontuando que o Backstage não possui atualmente uma segregação clara entre ambientes de produção e staging, o que poderia permitir que configurações de aplicações ainda não prontas fossem injetadas em produção acidentalmente. Devido a essa limitação, a equipe não aprovou o uso do Catálogo Info neste momento ([00:12:04](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.mdz0b6sdbd1g)).
  - **Controle e validação de configurações**: Paulo Haddad questionou sobre a estratégia de longo prazo para configurações. Aurelio Saraiva defendeu a centralização das configurações em repositórios, pois isso permite a implementação de fluxos de trabalho (workflows) de validação via Git, que conferem segurança ao verificar se os parâmetros, caminhos e autenticações estão corretos, prevenindo configurações inseguras que poderiam ocorrer em modelos descentralizados ([00:15:43](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.pw67t4vrfsk5)).
  - **Configurações de Kafka e Service Accounts**: Paulo Haddad levantou dúvidas sobre o padrão a ser adotado para Kafka, tópicos e service accounts de aplicações. Aurelio Saraiva indicou que, para estes casos, o uso de componentes de infraestrutura (DLC) dentro dos repositórios faz sentido, assemelhando-se ao funcionamento de serviços de fila como o SQS da Amazon Web Services ([00:17:59](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.6u3qyak285zk)). Paulo Haddad solicitou uma reunião de 30 minutos com Aurelio Saraiva e Felipe Dias para validar essa abordagem futuramente ([00:19:16](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.5k1wrlvfv2s)).
  - **Status do ML Flow e ML Creditas**: Nedenilson João Borges questionou sobre o status do ML Flow. Aurelio Saraiva confirmou ter enviado as informações para Felipe Dias e mencionou que a ferramenta ML Creditas pode vir a ser descontinuada em favor da utilização do Data Bricks ([00:21:22](https://docs.google.com/document/d/172tHhDTXEvsJnCyWRxj3f8bUOal3sSa2l4j7ufrz34Q/edit?ouid=108913238464406425154#heading=h.tvg7fhobbvuz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jZdyXxCcN_uVbyT6kE_ODxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 8, 2026

## **\[MCP\]LiteLLM - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** Eh, seria seria a camiseta da Noruega.

**Nedenilson João Borges:** Noruega. Da hora.

**Aurelio Saraiva:** É.

**Nedenilson João Borges:** Isso aí, meu amigo.

**Aurelio Saraiva:** Ai, ai.

**Nedenilson João Borges:** Vamos lá.

**Aurelio Saraiva:** Ó, tá cheio de aplicação parada, hein?

**Nedenilson João Borges:** Tem, eu tava olhando, cara. Você tá fez um, você fez um, uma automação aí para pegar várias, várias aplicações que estão muito tempo sem, sem, eh,

**Aurelio Saraiva:** Hum.

**Nedenilson João Borges:** comitar, algo do

**Aurelio Saraiva:** Não.

**Nedenilson João Borges:** tipo?

**Aurelio Saraiva:** Eh, não. Eu tenho com eu tenho um processo aqui que pega aplicações que estão muito tempo sem commit, né? Ense, né? E aí,

**Nedenilson João Borges:** M.

**Aurelio Saraiva:** e aí eu peguei essa essas aplicações aí, tá? E ainda tem mais ainda assim, tipo, eu acabei eh porque assim, a na eu solicitei a remoção de várias mais 13 aplicações já, mas eu derrubei 20 aplicações aqui esperando alguém reclamar. 20 inclusive inclusive uma inclusive cinco ou seis de

  
  

### **00:01:09**

  

**Nedenilson João Borges:** Ah, por enquanto tá aparecendo. É nosso de dados.

**Aurelio Saraiva:** dados. Sim. É tipo,

**Nedenilson João Borges:** Oita.

**Aurelio Saraiva:** eu parei o Kafkopic, é Super Set, Splash, Spider Girl, eh, Cafk Sport, Cafka Hest, sei lá, tem várias aí.

**Nedenilson João Borges:** A esses nome que é barata capcaguel

**Aurelio Saraiva:** Não, não, cara. Cara, a gente não vai criar mais nenhum projeto com esse

**Nedenilson João Borges:** a não cara eu pior que esse do

**Aurelio Saraiva:** nome.

**Nedenilson João Borges:** super set já era para ter derrubado era a que era um processo de deita que ela testa e depois eles já iam. Para mim já tinha derrubado ele. Isso é novidade. Ele tá no ar

**Aurelio Saraiva:** Tava rodando ainda, tá? Mas eh eu derrubei os pódios,

**Nedenilson João Borges:** aí.

**Aurelio Saraiva:** tá? Então não tem nenhum pódio rodando.

**Nedenilson João Borges:** É,

**Aurelio Saraiva:** Então eh se vai ficar aí se uma

**Nedenilson João Borges:** daqui a pouco corta tudo.

**Aurelio Saraiva:** semana ninguém reclamar, eu vou pedir para eletar

  
  

### **00:02:14**

  

**Nedenilson João Borges:** É melhor coisa.

**Aurelio Saraiva:** infra.

**Nedenilson João Borges:** Bom, tava esperando mais gente, mas eu vou te adiantando só para você. Eu queria, eu queria entender porque essa demanda do MCP, para tirar um contexto, eh,

**Aurelio Saraiva:** Qual,

**Nedenilson João Borges:** veio para mim para me fazer um discorver.

**Aurelio Saraiva:** qual que é a demanda do MCP? Só para me contextualizar. É que tem tanta demanda MCP em todos os cantos,

**Nedenilson João Borges:** Eh,

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** essa essa seria o seguinte do Light LM pra gente poder eh fazer uma automação dos MCPs. quando nasceu um MCP,

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** a gente tem algum processo de que ele já vai lá pro laterel, já que determinamos que ele seria Oh. o nosso gerenciador eh interno, né, para processo MCPs internos, tá? Ministério e aí surgiu algumas dúvidas e aí eu

**Aurelio Saraiva:** Sì.

**Nedenilson João Borges:** queria tentar eh ver qual seria o melhor processo pra gente seguir nesse nesse processo,

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** nesse nessa automação de nascer o MCP e ele serja inserido no Leria pra gente não ter que abrir ticket, ti pra gente, sabe?

  
  

### **00:03:32**

  

**Nedenilson João Borges:** todo esse processo que a a que ocorre agora nesse eh quando nasceu o SCP, o pessoal tem que abrir um ticket pra gente e a gente tem que lá adicionar via UI. Fala Paulo, beleza?

**Aurelio Saraiva:** Certo.

**Nedenilson João Borges:** Só tô começando a dar um contexto aqui, tá?

**Aurelio Saraiva:** É,

**Nedenilson João Borges:** Beleza.

**Aurelio Saraiva:** manda lá, manda lá.

**Nedenilson João Borges:** Então aí o que eu queria queria mostrar como que o na doc do Lightem como que já é o processo e a gente pensou em algumas outras coisas que eu queria te tentar eh mostrar para você e ver o que que seria que seria legal para você, porque acho que você comentou com F sobre a gente ter conseguir fazer um vários MCP, tipo uma demanda De repente ele já ir automático, né? Nasceu já nasceu no lightm, algo do tipo,

**Aurelio Saraiva:** Isso É, não, não necessariamente automático,

**Nedenilson João Borges:** né?

**Aurelio Saraiva:** tá? Mas eu lembro que a gente tinha comentado para pra gente colocar as configurações do MCP, né, em repositórios, né, assim como a gente tem o Cong ali para configurar rotas de acesso, sabe? Eh, por quê? Porque na hora que eu tô criando o MCP, né, eu posso ter o agente já fazendo a abertura do PR já, né, cadastrando o MCP no Light LM, tá?

  
  

### **00:04:57**

  

**Aurelio Saraiva:** Ou seja, não é que é automático, né, mas a o processo em si de criação do do PRG poderia ser automático, né? E aí fica mais fácil, né? Porque não precisa de um ticket também, né? Só tem uma revisão de código,

**Nedenilson João Borges:** Perfeito.

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** Eita, desculpa, foi para compartilhar a tela aí. Perfeito. Então, eu eu ia te mostrar como que é como que é o o Light. Ele já faz isso, né?

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** Ele já faz isso de de uma forma e depois a gente tá tentando levar isso de outra forma também, tá? De algumas propostas que a gente tá tentando fazer. Eu sou bem local, tá? Esses erros aqui é é coisa do de CP que tem interno aqui. Mas o que acontece dentro do Light LM? Ele tem a config, tá? seria o arquivo de configuração. que eu fiz uma mistura aqui. Tirei esse arquivo de configuração do MCP, que é um Yemo, né? a gente colocaria o endereço aqui, eu tô fazendo tudo local, descrição.

  
  

### **00:06:11**

  

**Nedenilson João Borges:** Isso aqui seria a senha que os MCP quando nasce geralmente ele tem uma senha de

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** conexão ou ele usa o basic ou usa um token ou algo do tipo. Essa senha que seria uma um pequeno problema, né? Não sei se é o problema, mas ele teria que estar eh teria eh teria que tá no no Creditas, teria que ser injetado dentro do Light para ele poder buscar. Isso é um é o processo que que dá para fazer hoje, tá

**Aurelio Saraiva:** Tá, não legal,

**Nedenilson João Borges:** atual.

**Aurelio Saraiva:** mas eu acho que esse é um ponto já que tá eh tipo, as aplicações elas não vão nascer com nenhuma nenhuma autenticação basic, tá? Todas elas uso eh Credit JWT, tá? A mesma autenticação padrão da Creditas, tá?

**Nedenilson João Borges:** Jo,

**Aurelio Saraiva:** Então eh eh é essa camada da autenticação que a gente usa, tá? Não necessariamente o basic, tá? Nenhuma delas permanecer com o basic,

**Nedenilson João Borges:** tá. Então,

**Aurelio Saraiva:** tá?

**Nedenilson João Borges:** provavelmente eh quando nasceu algum MCP já vai nascer com JWT.

**Aurelio Saraiva:** Isso.

  
  

### **00:07:23**

  

**Aurelio Saraiva:** Inclusive, eh, por isso que a gente não liberou o monstro de MCP ainda, tá? Porque a gente tá esperando uma solução, uma solução para resolver esse ponto do CRT JWT, né? Em toda a camada do Light LM e propagação de informação desde a ponta, né?

**Nedenilson João Borges:** E aí eu eu vou depois eu precisar pesquisar aqui. Eu acho que ele não é só pro Enterprise que ele faz isso,

**Aurelio Saraiva:** Tá. Eh, tem uma trad, cara. Eu vou eu vou achar a trad aqui que a gente tava discutindo para você se

**Nedenilson João Borges:** tá?

**Aurelio Saraiva:** verificar, cara. E aí você você consegue ver internamente aí o com f, tá? Isso. A letra vai puxando. Sério,

**Nedenilson João Borges:** É.

**Aurelio Saraiva:** p\*\*\*\*.

**Nedenilson João Borges:** Ah, o ventrou. Legal. Isso. Tá. Eh, issos, isso seria uma a dessa forma aqui,

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** depois a gente vê a parte do eh JWT, mas isso seria a forma atual do via a documentação mesmo do LREB, que é possível fazer esse processo, né?

  
  

### **00:08:26**

  

**Nedenilson João Borges:** A gente cria uma eh um arquivo yemo, né? E depois só adiciona nessa nessa config aqui que ele já sobe, tá? Eu fiz um teste aqui, vou subir no local, ele já sobe aqui o o MCP, tá? conectado. Por enquanto eu usei essa essa essa questão do usei o basic aqui, tá, para conectar, tá? Mas foi interno. Outra opção que a gente tava pensando seria isso daqui. Deixa eu pegar aqui. Seria parecido também com o Cong, só que um repositório separado.

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** Ali eu tô falando no repositório do Light LM, tá? A gente adicionando os arquivos. A gente tá, eu tava falando com o Lucas e ele não achou legal para ficar jogando muito arquivo lá dentro do do repositório do Light LLM. Eh, e talvez uma solução seria um repositório específico para isso,

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** né, que ele ia trabalhar como igual cong, né, adicionando o a parte de de config que a gente vai precisar e um processo interno na hora de fazer o PR, ele injetar lá, fazer um posto e injetar lá no light ll quer

  
  

### **00:09:50**

  

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** falar tomou Foi nem barulho. Esto falar

**Felipe Dias:** Eh, eu só ia eu só ia comentar que pode seguir no mesmo repositório,

**Nedenilson João Borges:** foi

**Felipe Dias:** tá?

**Nedenilson João Borges:** tá mesmo

**Felipe Dias:** Talvez seguir no mesmo repositório,

**Nedenilson João Borges:** repositado.

**Felipe Dias:** eh, porque é o mesmo esquema do Kong. O o não são frequência, tem 300 arquivos lá também de

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** É, então a gente não partiria pro pr essa parte de adicionar mais um repositório para ter esse

**Felipe Dias:** É,

**Nedenilson João Borges:** esse

**Felipe Dias:** não, não, não.

**Aurelio Saraiva:** Isso aqui é mais o repositório para dar manutenção, né?

**Nedenilson João Borges:** processo.

**Aurelio Saraiva:** Mais o eh fragmentação do ecossistema. Eu acho que assim,

**Felipe Dias:** Ah.

**Aurelio Saraiva:** se a configuração é do lightame, então que fica dentro do projeto e assim e tá tudo bem, né? Se a gente tiver centenas de arquivos e adicionais, tá?

**Nedenilson João Borges:** Tá perfeito, perfeito. Tá, então isso aqui a gente já elimina. Bom que a gente a elimina. Beleza.

  
  

### **00:10:42**

  

**Nedenilson João Borges:** Outra coisa que a gente pensou foi a última coisa que acho que foi o hotel o o Lucas acho que comentou sobre isso da gente ter um processo. Eu tô tentando abrir aqui. Ah, aqui usando o nosso catálogo info. Eu achei fantástico também, né? vai, mas aí eu acho que ia envolver mais gente, talvez PE, não sei, eu não sei como funciona, tá? De repente a gente colocar as configurações no catálogo info que do próprio

**Aurelio Saraiva:** M.

**Nedenilson João Borges:** MCP, né? Catálogo do próprio MCP, a gente adiciona as a os dados de configuração, exemplo o a UR, alguma coisa já tem já, pelo que eu vi, né? Mas eh, o R e depois veio essa parte de autenticação,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** mas aí eu não sei como ele funcionaria. Aí eu precisava estudar ainda, né? Mas eu achei uma uma ideia ótima,

**Aurelio Saraiva:** Eh, eu isso eu eu gosto dessa ideia, tá? Mas eu acho que a gente tem algumas limitações porque a gente não tem nada do backstage conectado à produção, né? Hoje a gente tem um backstage, né, como uma dependência, né, de catálogo, classificação, né, eh, acesso à informação.

  
  

### **00:12:04**

  

**Aurelio Saraiva:** E e hoje seria uma uma ruptura, né, bem grande do tipo usar uma informação do backstage para alimentar alguma coisa em profissão, tá? Eh, até porque a gente também não tem, a gente também não consegue separar o que que é stage, o que que é, o que que é propção, tá? Tudo que vai para master, tá lá, mesmo que a aplicação não esteja em produção ainda, né? Automaticamente já tá no backstage e não e não tem uma segregação, sabe? Isso é backstage de produção, isso é backstage de de stage, ou seja, eu posso injetar alguma coisa em produção sem nunca ter liberado nem tá pronto. Eu só cadastrar aí já já estaria cadastrando lá e o negócio não tá nem pronto ainda. Então assim, tem alguma tem alguns desafios aí pra gente fazer. Eh, eu acho uma ótima ideia.

**Nedenilson João Borges:** А

**Aurelio Saraiva:** Eu gostaria de ter mais configurações aí automatizadas no backstage, mas eu acho que eh a gente nunca provou nenhum tipo de modelo nesse sentido para de confiabilidade pra gente alimentar alguma coisa de prod, né, com os dados do backstage, né?

**Nedenilson João Borges:** Entendi. É, eu não sabia como que tá, como que é esse processo, né?

  
  

### **00:13:21**

  

**Nedenilson João Borges:** É o show de bola. Mas é, eu acho que depois a gente pode tentar ver alguma coisa do tipo mais paraa frente. Eu acho que eu tirei todas as minhas dúvidas. Pode falar, Paulo?

**Paulo Haddad:** Oi, pessoal. Vocês estão me ouvindo? É,

**Nedenilson João Borges:** Sim.

**Paulo Haddad:** eu tô eu não tô em casa. Eh, e sobre isso aí, eu queria até estender um pouco a pergunta do do Néd a respeito disso do do

**Aurelio Saraiva:** Так.

**Paulo Haddad:** catálogo. eh uma opção, ao invés de usar o catálogo, se fosse passando eh como se fosse uma DLC, como é hoje em dia, eu entendo que existe a limitação por aí ter dependência do time de PE para conseguir criar alguma coisa ali dentro do Creditas, mas é vocês acham que a longo prazo essa é uma ideia viável ou a gente deve deveria eh favorecer outras ideias como essa do catálogo

**Aurelio Saraiva:** Eh, eu acho que o catálogo info demoraria muito mais tempo pra gente avançar,

**Paulo Haddad:** info.

**Aurelio Saraiva:** tá, bastante, porque eu acho que assim, a gente não tem nada nesse nível aí, né? E muito provavelmente envolveria um projeto em pé, sabe, em Faldes. Eh, eu não sei quando seria priorizado, tá?

  
  

### **00:14:47**

  

**Aurelio Saraiva:** CNBC,

**Paulo Haddad:** Mhm.

**Aurelio Saraiva:** tá? Eh, então assim, o a solução do arquivo ainda hoje é mais viável, tá? Tem a DLC também, tá?

**Paulo Haddad:** Угуm.

**Aurelio Saraiva:** Nucleitas. M. poderia ser uma opção. Eh, só que alguém tem que construir a DLC, né? É, via Terraform, né? Ou seja, um processo ali de fazer ali, né? Então, eh, provavelmente eh, vocês terem que construir a DLC, né? É, pode fazer o cloud fazer, né? Mas, eh, envolve um processo ali e alguém vai ter que dar manutenção nisso depois, tá? Tá em gol, né? Eh, esse processo aí, tá? Só que eh um ponto aqui também eh aí

**Paulo Haddad:** Tá.

**Aurelio Saraiva:** eu não sei o quanto que a gente quer ter visibilidade do que que a gente tá colocando com MCP também, né? Por exemplo, o o backstage, aquele catálogo, né? Beleza, vou ali cadastro automaticamente, tá? Tá cadastrado aquele MCP.

  
  

### **00:15:43**

  

**Aurelio Saraiva:** deveria, não sei, porque assim, eu tô eu tô injetando o MCP sem que eh sem que a gente eh alguma pessoa tenha visibilidade, não sei se é o problema, tá? DC também, mesma coisa, né? Eu estaria injetando, né? Sem visibilidade, né? Eh,

**Paulo Haddad:** M.

**Aurelio Saraiva:** até por isso que a gente não tem as configurações do Cong, né? Nos repositórios, né? Porque se eu deixar no repositório,

**Paulo Haddad:** Ah,

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** M.

**Aurelio Saraiva:** Se eu deixar no repositório ali,

**Paulo Haddad:** entendi.

**Aurelio Saraiva:** né? Cara, todo mundo coloca lá um asterisco lá, qualquer tipo de usuário acessa a rota e tá tudo bem. Aí depois quando a gente quer revisar, por exemplo,

**Paulo Haddad:** Entendi.

**Aurelio Saraiva:** o as configurações, né, eh, eu teria que varrer todo o repositório, eu não conseguiria controlar isso aí, tá? Agora,

**Paulo Haddad:** Uhum.

**Aurelio Saraiva:** se eu centralizo isso no repositório, né, eu consigo colocar alguns enforcement de padronização.

  
  

### **00:16:33**

  

**Aurelio Saraiva:** eu consigo colocar o o um workflow do Git Honor, validando as configurações, ver se elas estão correta, validando os PEF, validando se tem autenticação, validando, sabe, uma série de coisas no arquivo, né, que não é só cadastrar um emo, né, às vezes eu posso colocar e mais para frente, se eu quiser colocar mais parâmetros de ações para gerenciar, né, eu poderia estar colocando isso num único ponto, tá? Então eu vejo algumas vantagens da gente começar com arquivos, né,

**Paulo Haddad:** Kos

**Aurelio Saraiva:** em vez da gente tentar distribuir esse processo,

**Paulo Haddad:** Desculpa, eu caí,

**Aurelio Saraiva:** tá?

**Paulo Haddad:** mas eu eu acho que eu entendi a ideia quando você falou que eh é por design isso, né? Eh, tipo para evitar eh é como que é falar eh aquele conceito novo de segurança lá, é mínima mínima permissão,

**Aurelio Saraiva:** Mhm.

**Paulo Haddad:** tal. Acho que é tipo meio que nessa ideia,

**Aurelio Saraiva:** Não sei.

**Paulo Haddad:** né? Eh, é que eu é que eu tô com uma eh eu perguntei isso pro caso do do Light LM, mas a gente também eh vai ter mais um caso que não é exatamente isso. Na verdade, são dois, né? Um é nem conversei com com o Fe ainda, eh, que é do de como a gente pode evoluir também dendrito e e neuron para ser mais self service e daí cada cada time poder colocar Um. Um. figuração dentro de algum lugar e se faz sentido isso.

  
  

### **00:17:59**

  

**Aurelio Saraiva:** Угуm.

**Paulo Haddad:** Eh, é uma conversa que eu ainda vou ter e uma coisa que já tá acontecendo eh é de saber se a gente permite isso ou não pro para conflant, né? eh cáfica e coisas relacionadas a tópico, service account de aplicação, eh se a gente vai tomar essa eh vai pro lado também do repositório, eh, um repositório único ou versus DLC versus Então, é por isso que eu perguntei assim para entender qual que é o ponto de vista.

**Aurelio Saraiva:** Mhm.

**Paulo Haddad:** E aí eu acho que agora pelo menos assim nesses assuntos diversos que a gente tá tendo, eu consigo dar um direcionamento já sabendo do que você pensa.

**Aurelio Saraiva:** Legal. O os tópicos do Cafica,

**Paulo Haddad:** Eh,

**Aurelio Saraiva:** tá? Eh, eu acho esse, tá? Eu acho que faz sentido a gente ter no próprio repositório como uma DLC, tá? Eh,

**Paulo Haddad:** eu também.

**Aurelio Saraiva:** porque no final ele porque no final ele acaba funcionando como cara como um SQS da vida, uma WS, sabe?

**Paulo Haddad:** Sim,

**Aurelio Saraiva:** ele ele é infraestrutura da aplicação,

**Paulo Haddad:** sim.

**Aurelio Saraiva:** né? Então, eh e o acesso é somente interno, sabe?

  
  

### **00:19:16**

  

**Aurelio Saraiva:** Então,

**Paulo Haddad:** Uhum.

**Aurelio Saraiva:** o consumo de aplicações não é algo que eu tô expondo ali, né? O MCP no Light LM nem tanto, né? Eu cadastro uma aplicação ali, né? Eh, e ela vai tá sendo consumida tanto por usuários internos quanto usuários externos, tá? Não diretamente,

**Paulo Haddad:** Mhm.

**Aurelio Saraiva:** né? Mas eu posso ter um agente lá na ponta que tá consumindo MCP, né? Através do nossos do uso interno,

**Paulo Haddad:** Uhum.

**Aurelio Saraiva:** né?

**Paulo Haddad:** Ah, beleza. Eh, obrigado por abrir esse parênteses aqui. Desculpa aí. E eu eu acho que nesse caso específico do da do Cafca aí, eu eu não sei eh eu acho que a gente tá desenvolvendo ainda. Eh, eu queria perguntar para você, Aurélio e Felipe, né? Eh, se quem tá disposto a a participar de uma meia hora de conversa,

**Nedenilson João Borges:** Угу.

**Paulo Haddad:** só paraa gente mostrar o que que a gente tá fazendo e também ajudar eh ver se faz para ajudar a validar, né, se faz sentido ou não, se a gente muda de rota. Eh, quem que eu quem dos dois eu chamo, se os dois quiserem eu chamo, mas tipo, eu entendo que o tempo é escasso, né?

  
  

### **00:20:21**

  

**Aurelio Saraiva:** Ah, pode me envolver.

**Paulo Haddad:** Tá bom,

**Aurelio Saraiva:** Eu sei para

**Paulo Haddad:** eu vou chamar os dois, então.

**Aurelio Saraiva:** Uhum.

**Paulo Haddad:** Tentar, né? Vai ser para daqui, sei lá, umas semanas, mas tudo bem.

**Aurelio Saraiva:** Não, tranquilo. De boa. Manda aí.

**Paulo Haddad:** Valeu, valeu, Ned. Obrigado pelo pelo espaço para abrir o parênteses aqui.

**Nedenilson João Borges:** Ah, opa, então, só para nós finalizarmos, né, só para não tomar muito tempo. Eh, então também eh, a gente segue na no padrão do Light LM. a gente jogar os arquivos de configuração dentro do próprio que é o repositório mais ali. M, né? E eu a gente do lado nosso, eu vou verificar em questão do JWT, que essa aí não tá muito,

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** não sei como que vai ser esse processo ainda, tá? Como seria essa autenticação do próprio LM pegando essa autenticação, isso eu não eu não sei te dizer, tá? Se o souber alguma coisa aí, mas por enquanto para mim não não ficou muito não tá não sei como que se comporta o

  
  

### **00:21:22**

  

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** o Light RLM, porque eu sei que a Interprise só o Enterprise que consegue fazer esse processo. Eu não sei se na desse o que a gente usa, né, o se ele consegue fazer esse processo de autenticar lá no JWT da Acreditas, tá? Eu vou fazer essa

**Aurelio Saraiva:** tem que fazer uns testes,

**Nedenilson João Borges:** pesquisa,

**Aurelio Saraiva:** mas eu acho que vale recuperar a trad, tá? Que a gente falou sobre sobre esse assunto aí, tá?

**Nedenilson João Borges:** tá? Se vocês acharem, quiserem me adicionar, eu agradeço.

**Aurelio Saraiva:** Tá.

**Nedenilson João Borges:** Eu acho que da minha parte é isso. Se alguém quiser contestar, falar alguma coisa. Ah, só posso mudar um pouquinho o assunto? Acho que você perguntou para mim sobre o Eli Flow. Você chegou para falar com F aplicação?

**Aurelio Saraiva:** O ML Flow, eu acho que eu mandei pro Flame, não mandei. Eu mandei pro Flame,

**Nedenilson João Borges:** Eh,

**Aurelio Saraiva:** não mandei. É, não sei. Eu mandei a explicação para tanta gente.

**Nedenilson João Borges:** eh,

**Aurelio Saraiva:** Deixa eu ver aqui.

**Nedenilson João Borges:** falou sim. Ah, beleza.

**Aurelio Saraiva:** Ah,

**Nedenilson João Borges:** Beleza.

**Aurelio Saraiva:** ML, o Flowita,

**Nedenilson João Borges:** Então,

**Aurelio Saraiva:** né? É,

**Nedenilson João Borges:** é MLoditas. Isso.

**Aurelio Saraiva:** é isso aí.

**Nedenilson João Borges:** Perfeito.

**Aurelio Saraiva:** O Fe falou que vai pode ser morrido depois que morto depois de data bricks,

**Nedenilson João Borges:** Ah, não. Beleza. Show de bola.

**Aurelio Saraiva:** talvez.

**Nedenilson João Borges:** Pessoal, muito obrigado pelo tempo de vocês aí. Obrigado mesmo. Escareceu bastante coisa aqui. Boa tarde e bom feriado, né? Oléu.

**Aurelio Saraiva:** Fechou.

**Paulo Haddad:** Valeu, pessoal. Obrigado.

**Aurelio Saraiva:** Valeu, gente. Tchau.

  
  

### **A transcrição foi encerrada após 00:23:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
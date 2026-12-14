# ð Observações  

 abr. 22, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MjJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?usp=drive_web&tab=t.a8wskihinluk) 

  
  

### Resumo

Problemas de documentoscopia e biometria foram abordados com a criação de monitoramento e a implementação de contingências, enquanto pendências da Único e a migração de componentes foram discutidas como dependências.  
  
**Suporte a Documentoscopia e Biometria**  
Suporte intenso foi dado em documentoscopia e biometria; em documentoscopia, 1,40% dos usuários foram afetados pelo OCR, levando à criação do painel de monitoramento Task 2675. Em biometria, uma contingência rápida mudou o provedor para Único em um caso de cliente com 30 tentativas.  
  
**Implementação e Pendências da Único**  
Um card para o evento de biometria síncrona da Único foi criado e aguarda aprovação de Gabriel. Uma nova task foi aberta para implementar métricas no fluxo síncrono da Único, que estava encurtando o caminho sem enviar métricas necessárias.  
  
**Migração de Componentes e Dependências**  
O spike de migração de componentes para widgets é uma dependência direta para a criação das telas de residência, seguindo a recomendação de Aurélio. Luiz Morais priorizará o teste da Único em produção devido a impedimentos em staging, enquanto Thiago Lobo Da Silva assumirá o teste da CAF.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Criar Documentação: Fazer desenho no Confluence; tirar prints das telas e explicar cada uma.
  - \[Thiago Lobo Da Silva\] Atualizar Avro: Atualizar repositório de events para V1.2 e performance V2. Marcar plataforma Trust e enviar notificação para Luiz e Gabriel.
  - \[Thiago Lobo Da Silva, Luiz Morais\] Tirar Dúvida: Pedir ajuda a Luiz para resolver dúvida sobre processo de geração Avro do events.
  - \[Luiz Morais\] Realizar Teste: Fazer teste solicitado por Lúria no ambiente de staging.
  - \[Luiz Morais\] Retornar Spike: Concluir as pendências da Único e retornar ao trabalho na tarefa Spike.
  - \[Thiago Lobo Da Silva\] Assumir Teste: Pegar a tarefa de teste da CAF.
  - \[Thiago Lobo Da Silva\] Revisar Comentários: Revisar comentários do Copilot sobre aninhamento e ponto de entrada das skills.

  
  

### Detalhes

  - **Status Inicial e Retorno de Férias**: A reunião começou com o alinhamento sobre a ausência de Henrique e a decisão de iniciar a reunião, já que Henrique estava online, mas possivelmente com muitas notificações pendentes ([00:00:00](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.st85s89de3n5)). Logo após o início, Henrique se juntou à chamada e foi recebido de volta ao trabalho após as férias, embora Luiz Morais tenha notado que foi uma semana com mais feriados do que férias, e Henrique relatou ter descansado bem ([00:07:14](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.ba6g85pt5elu)).
  - **Atuação de Suporte em Documentoscopia e Biometria (Sexta-feira)**: Luiz Morais reportou que a sexta-feira anterior foi um dia intenso, com o suporte a Gabriel e à equipe de Auto Fin devido a vários tickets relacionados a problemas em biometria e documentoscopia ([00:07:14](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.ba6g85pt5elu)). Em documentoscopia, um problema estava afetando cerca de 1,40% dos usuários que utilizavam o OCR, levando à criação de um painel de monitoramento, Task 2675, para acompanhar rapidamente se a aprovação estava sendo afetada ([00:08:33](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.zfarsspeiq3o)).
  - **Medidas de Contingência em Biometria e Análise de Logs**: Em relação à biometria, Luiz Morais e Gabriel analisaram um caso de cliente que havia feito cerca de 30 tentativas recorrentes e, como medida de contingência rápida, criaram um \*pull request\* (PR) para alterar o provedor de biometria para Único, o que resolveu o problema do cliente. Em um terceiro caso de biometria, a análise de logs indicou que o usuário não havia acessado a tela de biometria, apesar de ter recebido uma mensagem via WhatsApp, e o diagnóstico de que o problema poderia ser no aparelho do usuário foi repassado à equipe ([00:09:50](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.lhiix216fnjd)).
  - **Implementação de Eventos Assíncronos da Único e Pendências**: Luiz Morais identificou que o evento de biometria síncrona da Único não estava sendo enviado ao sistema, o que levou à criação e implementação de um \*card\* que está em revisão e aguardando a aprovação de Gabriel. Foi também aberta uma nova \*task\* em "to do" para implementar métricas no fluxo síncrono da Único, pois este estava encurtando o caminho e não enviando métricas necessárias ([00:11:14](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.wu8k686ee23p)).
  - **PRs e Automatização**: Luiz Morais criou dois \*cards\* adicionais na sexta-feira, que estão em \*code review\*, referentes a uma \*skill\* e um agente para automatizar certas tarefas, o que trouxe um ganho por ter sido mais rápido de fazer do que as implementações que demandaram a automatização ([00:11:14](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.wu8k686ee23p)). Thiago Lobo Da Silva comentou que o PR do Luiz Morais sobre o driver poderia ser movido para produção, pois já havia sido aprovado e era um arquivo simples ([00:13:47](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.x2jg0rny7ki4)).
  - **Atualizações de Thiago Lobo Da Silva e Dúvidas sobre Avro**: Thiago Lobo Da Silva informou que o \*pull request\* de \*Callback URL\* para CAF foi revisado por Luiz Morais e movido para produção sem problemas. Eles precisam atualizar a \*árvore\* de eventos para adicionar o \*low application\* no evento de \*document injection\* nas versões V1 e V2, e Thiago Lobo Da Silva planeja subir as atualizações e depois buscar o apoio de Luiz Morais para gerar o Avro de eventos, pois tem dúvidas sobre o processo ([00:14:39](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.q1q6x32451yh)).
  - **Progresso da Documentação de Residência e Spikes de Luiz Morais**: Guilherme Malinski está trabalhando na documentação de residência após finalizar as telas e receber a concordância do time de negócios sobre a experiência, e Thiago Lobo Da Silva moveu a \*task\* para "in progress" ([00:13:47](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.x2jg0rny7ki4)). Luiz Morais mencionou que seu \*spike\* de migração não teve muito avanço devido a uma semana cheia com muitos eventos paralelos, mas espera finalizar o teste da Único e o \*spike\* nesta semana ([00:16:12](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.uptya1e5pdvh)).
  - **Impedimentos em Staging da Único e Divisão de Tarefas**: Luiz Morais está priorizando testes em produção com a Único devido a um impedimento em \*staging\*, onde a plataforma não está reconhecendo um \*encrypted\* necessário para a simulação, e comentou que a montagem do \*payload\* é complexa devido à necessidade de chaves. Luiz Morais se ofereceu para dividir as tarefas com Thiago Lobo Da Silva, sugerindo que Thiago poderia pegar o teste da CAF ([00:17:52](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.prg8lzbcoo4c)) ([00:20:22](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.sqacl31rrijw)).
  - **Dependência da Migração de Componentes**: Guilherme Malinski ressaltou que as próximas \*tasks\*, incluindo residência, dependem do \*spike\* de migrar componentes para \*widgets\*. Luiz Morais reforçou que Aurélio recomendou que as telas de endereço já fossem feitas com a nova estrutura de \*widgets\*, o que torna a migração uma dependência direta para a criação das telas de residência ([00:19:02](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.36vakisjpvxa)).
  - **Revisão de Code Review e Próximos Passos**: Thiago Lobo Da Silva mencionou que revisarão comentários do Copilot sobre o aninhamento das \*skills\* no \*code review\*. Luiz Morais reafirmou que, após encerrar as pendências da Único, eles retomarão o \*spike\* de migração, e Thiago Lobo Da Silva aceitou a sugestão de assumir o teste da CAF ([00:20:22](https://docs.google.com/document/d/16uknIdxZMpYKsFU2R_ADQkfAy6-uVKuEIwRFTwIDn3o/edit?ouid=108913238464406425154#heading=h.sqacl31rrijw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=THV9bVDpOjkWCuBBpvPfDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 22 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** você daria  
**Guilherme Malinski:** E aí, Thago?  
**Thiago Lobo Da Silva:** Beleza. Bom  
**Guilherme Malinski:** Beleza.  
**Thiago Lobo Da Silva:** dia,  
**Guilherme Malinski:** Ver se vai vir mandar mensagem aqui para ele.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Bom dia. Bom dia,  
**Guilherme Malinski:** E aí, Luiz? Beleza?  
**Thiago Lobo Da Silva:** Bom dia,  
**Luiz Morais:** pessoal.  
**Guilherme Malinski:** Não,  
**Luiz Morais:** Será que o Henrique vai entrar hoje? Acho que ele já voltou de férias, né?  
**Guilherme Malinski:** deixa eu dar uma olhada aqui se ele tá online. Eu não vi ele online hoje não.  
**Thiago Lobo Da Silva:** Sim.  
**Guilherme Malinski:** Agora ele tá, ó, cara. Não sei. Se quiser a gente pode ir começando. Ele deve tá com slack todo cheio de notificação lá. Qualquer coisa depois a gente repassa para ele aqui. Vai ficar com as anotações aqui já dessa daqui também. Depois ele dá uma  
**Thiago Lobo Da Silva:** Beleza.  
**Guilherme Malinski:** olhada.  
**Thiago Lobo Da Silva:** Dá um refresh aqui. Pera aí. Bora lá.  
   
 

### 00:07:14

   
**Thiago Lobo Da Silva:** Luiz, pode  
**Luiz Morais:** Pronto. Boa. Eh,  
**Thiago Lobo Da Silva:** começar.  
**Luiz Morais:** sexta-feira foi um dia bem cheio. Aí que foi  
**Henrique Luiz Sousa:** Bom  
**Luiz Morais:** também.  
**Guilherme Malinski:** E aí, Henrique?  
**Thiago Lobo Da Silva:** Bom dia,  
**Guilherme Malinski:** Bem-vindo de volta aí.  
**Henrique Luiz Sousa:** dia.  
**Thiago Lobo Da Silva:** bem-vindos.  
**Luiz Morais:** Aí, Henrique. H, teve mais feriado do que do que férias.  
**Henrique Luiz Sousa:** Ai ai. Tô de volta, gente. Tô tentando ler tudo que  
**Luiz Morais:** Ah, que bom.  
**Henrique Luiz Sousa:** aconteceu.  
**Luiz Morais:** Aí tá com a carinha mais de de descansado aí um pouquinho já,  
**Henrique Luiz Sousa:** Ah, foi bom, viu? Descansei bastante.  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** Voltei, ter animado agora.  
**Thiago Lobo Da Silva:** Muito bom.  
**Luiz Morais:** Que bom. Eh, voltando aqui, sexta-feira foi um dia bem cheio, questão do ser eh, eu vi Gabriel abrindo tickets pro Sasa e era problema em biometria e documentoscopia e tudo. E aí eu fui dar um apoio, primeiramente tirei um tempo para fazer uma análise para ajudar ver se tinha algum diagnóstico além disso.  
   
 

### 00:08:33

   
**Luiz Morais:** Ah, mas o bom que o que tinha acontecido no caso de documentoscopia tava afetando um grupo específico de pessoas, 1.40 e poucos por% do pessoal que fazia OCR. Mesmo assim,  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** eu criei esse painel aí do da Tesc, essa 2675. Eh, se puder abrir aí, Gabriel, Gabriel, Thaago, para essa aqui tá em dona primeira para ajudar, tá lá os comentários esse painel para ajudar a ficar acompanhando de forma mais rápida, porque aí ele mostra claramente o se se afetar a aprovação. Esse inclusive esse raio que tá lá embaixo é foi de madrugada, não teve nenhum problema, graças a Deus, na aprovação ou estável. Então, fiz isso aí para ajudar eles. Depois, em biometria também fez duas intervenções ainda. Sexta, eh, tem relação com esse outro card, já que está em dono. Eh, nesse caso aí tinha um senhor que tava, um cliente que tava tentando várias vezes,  
**Henrique Luiz Sousa:** Так.  
**Luiz Morais:** recorrentemente, tinha feito umas 30 tentativas de biometria. O pessoal de Autoe já tava fazendo uma pressãozinha, já tava de um dia pro outro. E aí fui dar um apoio pro Gabriel também.  
   
 

### 00:09:50

   
**Luiz Morais:** A gente juntos, fez análise e tudo e com medida assim de contingência rápida, a gente criou um C de P para mudar o provedor da biometria,  
**Thiago Lobo Da Silva:** อ  
**Luiz Morais:** porque eh não tava passando no ID, a gente não tava conseguindo identificar nenhum tipo de problema, não tinha nada conhecido. Ao trocar pro da Único, o usuário lá atentou novamente e funcionou. Não é depois a gente analisar eh esse caso aí também. Eh, eu subi esse PR paraar eles também. Ainda atuei no terceiro caso que foi do de biometria também do Alto Fim. nos passou o Vinícius paraa Gale. Como eu vi que tava cheio demais o board lá de components, o pessoal com muita coisa, eh, ele chamou aqui num grupo que tinha aqui, que tinha outro pessoal aqui, eu acabei ajudando também, mas nesse caso foi a gente identificando nos logs,  
**Henrique Luiz Sousa:** Всё.  
**Luiz Morais:** o usuário tinha recebido a mensagem pelo WhatsApp e não tinha entrado ainda. Falava que tava reclamando que tinha umas,  
**Thiago Lobo Da Silva:** Yes.  
**Luiz Morais:** vou tentar resumir que eu tô falando muita coisa, né? e tinha algum tipo de autenticação lá, mas a gente verificou eh deveria ser algo do aparelho dele mesmo, porque pelos logs, pelo registro, por não ter criado captura nenhuma, ele não tinha entrado ainda na tela de biometria.  
   
 

### 00:11:14

   
**Luiz Morais:** A gente passou essa esse diagnóstico lá e eles voltaram a conversar com o pessoal, não nos procuraram depois. Pronto. Depois disso daí, voltando agora já para aqui interno, o a biometria da Único, ela não estava, o evento não estava chegandoismo. O Gabriel deu uma ajuda nessa análise, a gente foi porque a Único tem também fluxo síncrono de biometria, ou seja, ela ela pode analisar e já aprovar na própria captura quando finaliza. E ã como o evento é enviado no segundo momento, assim como ele não estava enviando. Então criei esse card que já está em review, já implementei, tá só esperando a programação pra gente subir isso daí. Eh, sobre isso eu verifico fez outra análise e abri esse outro card que está em to. Vou pegar ele agora. E eu identifiquei que nesse fluxo síncrono ele acaba encurtando o caminho e não faz algumas coisas como enviar métrico. Aí esse eu tocaria para implementar essa métrica e verificar se tem mais alguma coisa que precisa. Ã, fora isso, eu criei esses outros dois cards ainda. Sex, tudo sexta, tá? Sexta. Eu queria esses dois card que tá em code review aí, que foi uma skill e um agente para acelerar essas essas correrias que tava  
   
 

### 00:12:35

   
**Thiago Lobo Da Silva:** อ  
**Luiz Morais:** aí para ele automatizar algumas coisas. Foi mais rápido para fazer do que para implementar as coisas. Então, acabou sendo um bom ganho. E por hoje é isso.  
**Thiago Lobo Da Silva:** comentário mais aqui?  
**Guilherme Malinski:** Ô Luiz, eu acho que só uma dúvida de uma coisa que você tava tocando junto ali, que é o da biometria do teste da Único lá. O o deu certo aquele retorno no driver. Eu tentei acompanhar a trad ali depois, mas eu vi que o pessoal não me respondeu quando deu uma perguntada lá pro Lúri.  
**Luiz Morais:** Então, o retorno do drive,  
**Thiago Lobo Da Silva:** อื  
**Luiz Morais:** ele depende desse evento. Eu falei que não estava sendo enviado porque o a único tava fazendo outro caminho que ela tem um síncrono e um  
**Guilherme Malinski:** pergun  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** assíncrono. E aí, esse PR que já está aí só pedindo aprovação, tô aguardando a aprovação do Gabriel também que tava acompanhando isso, ele já vai resolver isso  
**Guilherme Malinski:** driver também.  
**Luiz Morais:** daí.  
**Guilherme Malinski:** Beleza, foi bom.  
**Thiago Lobo Da Silva:** Tá bom, Luiz. deu também a liberdade de passar esse aqui pr pra produção que era só um arquivo, né?  
   
 

### 00:13:47

   
**Thiago Lobo Da Silva:** Já tinha provado já, só porque tem quatro,  
**Luiz Morais:** Massa.  
**Thiago Lobo Da Silva:** cinco PRs abertos, daí não precisa ficar atualizando sempre.  
**Luiz Morais:** Uhum.  
**Thiago Lobo Da Silva:** Beleza, vou passar aqui.  
**Luiz Morais:** Boa,  
**Thiago Lobo Da Silva:** Olha, a gente tinha provado semana passada já, né? Show.  
**Luiz Morais:** boa.  
**Thiago Lobo Da Silva:** Eh, passando  
**Guilherme Malinski:** Ah, isso aí eu tô fazendo, tá? Ô Thaago, a documentação aí de aí eu vou começar por residência.  
**Thiago Lobo Da Silva:** aqui  
**Guilherme Malinski:** A gente finalizou as telas ali de como que elas vão ficar. Eu já apresentei também pro time de negócios ali como que elas iam ficar na experiência. Todo mundo concordou. E aí eu só vou fazer um um desenhinho ali depois no conclu, tirar umas prints das telas e explicar cada uma também.  
**Thiago Lobo Da Silva:** muito bem. Posso remover a flag aqui então, né?  
**Guilherme Malinski:** Pode, pode.  
**Thiago Lobo Da Silva:** Pera aí, vou passar para in progress, tá?  
**Guilherme Malinski:** Tá  
**Thiago Lobo Da Silva:** Show.  
**Guilherme Malinski:** bom.  
**Thiago Lobo Da Silva:** Ã, opa, aqui ficou para mim.  
   
 

### 00:14:39

   
**Thiago Lobo Da Silva:** Deixa eu trocar sempre de volta aqui. Aí boa. Eh, aqui na minha desde uma acho que na sexta-feira a gente tinha provado, né? O, o Luiz tinha dado review no feito os comentários, dá no review no CAF, Callback URL ali hoje de manhã. Passei para Prod, fiquei analisando também, como a gente não tá utilizando o fluxo, mas não deu nenhum problema em produção. Eh, essas duas de adicionar o low application no evento de document injection, ah, tanto na V1 quanto na V2, eh, acho que tudo certo no nosso lado, mas preciso atualizar lá o árvore do events. Eh, acabei não subindo esse cara ainda. O Edu até comentou lá. Então eu vou atualizar o nosso, se eu não me engano, a V1 ficar um V1.2 lá no no repositório de events e a mesma coisa pro performance V2. Eh, aí assim que eu subir lá, eu marco platform trust e mando aí pro Luiz e pro Gabriel também. Eu só não lembro, eh, eu fiquei com uma dúvida lá no no nesse avro do events. Aí depois eu pedi uma ajuda para você e Luiz, pra gente gerar rapidinho.  
   
 

### 00:16:12

   
**Thiago Lobo Da Silva:** Eu sei que é rápido, mas eu tenho uma dúvida nesse processo aí. Aí a gente atualiza lá no no de events, no mais sem impedimentos.  
**Luiz Morais:** Beleza. Eh, eu acabei esquecendo de falar dessa do Spike aí. Semana passada foi uma semana cheia, teve Allends, tevec, teve co lá, teve refine, teve teste do da nova esteira e teve essas outras coisas de único e tudo. Ã, não, esse spike aí não teve muito avanço. Aí, semana passada foi uma semana que teve muitas coisas em paralelos, mas acredito que essa semana seja semana de conclusão dessa da da único teste da CAF também. O o Thiago subiu agora liberando a únicaz teste da CAF e aí tentar já matar esse spike também.  
**Thiago Lobo Da Silva:** Beleza. Essas duas que estão em bloque de quê?  
**Luiz Morais:** Essa teste Prod é para registrar o que tá acontecendo nesse teste da Único aí, eh, com a o Lúria. Eu tô criando outras tes porque são outras coisas que tá sendo feitas,  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** senão vai misturar tudo aí fica muito ruim. Esse de corrigir tem um impedimento em stage da da Único também.  
   
 

### 00:17:52

   
**Luiz Morais:** É por isso que a gente tá fazendo teste em produção com Lúria. Ele tá tipo pedindo o encrypted que a gente tá mandando, mas ele parece que não tá reconhecendo produção funciona. OK. Esteja não. Isso já tinha ocorrido outra vez. É um tipo de sujeira que acontece lá. E a gente tá vendo, ele pediu para fazer uma simulação, só que para montar o payload lá, o ele tem chave, tem um monte de coisa, então é bem complicado. Então tá lá no na traduação aí vai dependendo de fazer um teste daqui, tô priorizando a único em produção e depois eu vou fazer esse teste em stage que ele pediu. Aí acaba que eu tô com bastante card. Eu vi que o Thiago tá finalizando o último aí, né, Thagão? Qualquer coisa, se você quiser puxar algum desses meus aí ou esse de algum outro aí que tá,  
**Thiago Lobo Da Silva:** Uhum. Beleza.  
**Luiz Morais:** tá bom?  
**Thiago Lobo Da Silva:** Depois de events lá a gente começa a dividir mais e vou dar uma olhada no backlog também. Acho que depois do refin não tem mais refinements não tem mais nenhuma, né? Mas a gente divide depois aqui.  
   
 

### 00:19:02

   
**Guilherme Malinski:** É que daí é é que daí acho que as próximas que dá para puxar elas dependem daquela primeira spike lá que tá em  
**Luiz Morais:** Isso.  
**Guilherme Malinski:** tudo, que é do migrar os componentes para widgets lá pra gente poder começar a puxar residência, né? O Luiz tinha me explicado um pouco aí, Luiz, não sei como você tá com várias pendentes,  
**Luiz Morais:** Isso.  
**Guilherme Malinski:** talvez até puxar aqui, tá du ainda que você não iniciou talvez o spike, sabe?  
**Luiz Morais:** Eu já tinha iniciado e aí já vamos entrar considerar pois dele, né? Eh,  
**Guilherme Malinski:** Sì.  
**Luiz Morais:** eu tinha iniciado, inclusive tinha feito uma uma cal com Rodolfo e aí acaba que eu já me enviou com bastante informação para passar pro Thiago pode ser não ser uma boa, pode ser melhor passar outra coisa pro Thiago a gente dividir depois, Thaago em C aqui, viu? Agora trazendo a informação que eu acho que o Henrique não tava,  
**Thiago Lobo Da Silva:** Mm.  
**Luiz Morais:** é que o Aurélio pediu, recomendou que já fizesse o as telas de endereço já com essa nova estrutura no no nos wid e isso gera uma dependência desse spike aí. Então a gente teria que eh fazer logo essa migração para poder fazer as telas de residência.  
   
 

### 00:20:22

   
**Thiago Lobo Da Silva:** Beleza aí, só comentando rapidamente. Gente,  
**Henrique Luiz Sousa:** Bo  
**Thiago Lobo Da Silva:** começa daqui a uma essa dia a gente também é uma bem tranquilo. Acho que só teve algumas eh comentários lá do do Copilot sobre o aninhamento lá do onde entra as skills.  
**Luiz Morais:** Isso.  
**Thiago Lobo Da Silva:** Aí só revisar isso porque eu fiquei na dúvida também, mas aí atualizei lá com o épico que tava dando erro.  
**Luiz Morais:** as coisas bobo do Copa E só não já passei porque eu tava dando prioridade a questão da mas hoje eu encerro a único e aí volto para esse spike. O que é que você acha de você pegar o teste da CAF?  
**Thiago Lobo Da Silva:** Fechou.  
**Luiz Morais:** Boa  
**Thiago Lobo Da Silva:** É isso. Mais algum comentário?  
**Luiz Morais:** parte.  
**Guilherme Malinski:** Fechou. Então, galera.  
**Henrique Luiz Sousa:** Beleza,  
**Luiz Morais:** Valeu,  
**Henrique Luiz Sousa:** valeu pessoal.  
**Luiz Morais:** pessoal.  
**Guilherme Malinski:** Valeu,  
**Luiz Morais:** Tchau.  
**Guilherme Malinski:** galera.  
**Thiago Lobo Da Silva:** Valeu, pessoal, até a próxima.  
**Henrique Luiz Sousa:** Co?  
**Guilherme Malinski:** Tem mais. Faleu,  
   
 

### A transcrição foi encerrada após 00:21:28

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
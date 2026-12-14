# **ð Observações**  

 out. 2, 2026

## **Monthly Engineering Talks**

convidado [Luiz Morais](mailto:luiz.morais@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Core Components - Orchestration](mailto:orchestrator-lap-devs@creditas.com) [Creditcard Team](mailto:creditcard-team@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Victor Hugo Baggio Alves](mailto:victor.baggio@creditas.com) [Arly Da Silva Moura](mailto:arly.moura@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Monthly Engineering Talks](https://calendar.google.com/calendar/event?eid=M2NkbW9ybDJtYnY5dWdjcjY3Y2l2dWU3MnFfMjAyNjEwMDJUMTQzMDAwWiBsdWl6Lm1vcmFpc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?usp=drive_web&tab=t.sc9kn45sxwnp) [Gravação](https://drive.google.com/file/d/1q7OB5HVV-ShtdePRoZCxM66XGXP0GWt6/view?usp=drive_web) 

  
  

### **Resumo**

Reunião abordou arquitetura de sistemas com foco em execução durável via Temporal.  
  
**Arquitetura e Execução Durável**  
Discussão sobre transição para processos de nuvem. Apresentação da ferramenta Temporal para gerenciamento de fluxos.  
  
**Componentes e Funcionamento Técnico**  
Detalhes sobre workflows, activities e filas de tarefas. Explicação sobre modo replay e determinismo.  
  
**Limitações e Gerenciamento**  
Análise de limites técnicos e persistência de histórico. Alinhamento sobre criação de canal de comunicação.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Criar canal: Verificar com Luiz a possibilidade de criar um canal para compartilhar livros, blogs e recursos de arquitetura.
  - \[Marcelo Rodrigues (Marcelinho)\] Estudar versionamento: Analisar com o time do Temporal as melhores práticas para manter o histórico de versões e evitar o acúmulo de linhas de código relacionadas ao get version.
  - \[Luiz Morais\] Preparar Conteúdo: Preparar material sobre padrões de design de sistemas relacionados ao toolkit de microsserviços. Apresentar os conceitos e as implementações práticas na próxima reunião.
  - \[Marcelo Rodrigues\] Criar Grupo Slack: Criar um grupo no Slack para facilitar a comunicação assíncrona entre os membros da equipe.
  - \[Luiz Morais\] Revisar Configuração Gravação: Revisar as configurações para garantir a gravação automática das reuniões. Facilitar o acesso de todos ao conteúdo gravado.

  
  

### **Detalhes**

  - **Ingresso de Novas Pessoas e Interesse em Arquitetura**: Ingrid Rosselis participou da reunião representando o foundation e expressou interesse em arquitetura de sistemas e design voltados para desenvolvimento e plataforma ([00:00:00](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.2vftap6iwysr)). Ingrid Rosselis mencionou o desejo de voltar a programar e buscar recomendações de blogs e livros ([00:02:01](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.r527rt3ayv0h)). Marcelo Rodrigues (Marcelinho) comentou que a iniciativa era recente e levantou a possibilidade de criar um canal dedicado ao tema com a colaboração de Luiz Morais ([00:02:57](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.5cl01e6enop1)).
  - **Transição do CRUD para Processos de Negócio e Nuvem**: Marcelo Rodrigues (Marcelinho) e Ingrid Rosselis discutiram sobre a evolução do desenvolvimento, destacando que o uso de ferramentas em nuvem e linguagens como Go permitiu afastar o foco do CRUD tradicional para concentrar esforços em processos de negócio mais elaborados e visões de produto ([00:04:04](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.orzilk267eem)).
  - **Visão Geral do Temporal e Execução Durável**: Marcelo Rodrigues (Marcelinho) apresentou a ferramenta Temporal e o conceito de execução durável (durable execution), abordando os desafios de gerenciar processos longos que sofrem falhas, reinicializações ou deploys ([00:06:09](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.gkn0asckc8tk)) ([00:08:21](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.g9rtmqlw0iyn)). A abordagem virtualiza a execução, permitindo que fluxos de negócio retomem exatamente do ponto onde falharam sem limitações de tempo ([00:09:11](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.udlfwxhvk4ud)).
  - **Diferença entre Orquestrador e Temporal**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino explicaram a distinção entre o orquestrador de aplicações (como o Low Application Orchestrator) e o Temporal. O orquestrador gerencia exclusivamente os passos (steps) de jornadas de pedidos de empréstimo (como auto equity, home equity e auto fin) na aplicação centralizada, enquanto o Temporal atua como a plataforma tecnológica subjacente para suportar essa execução ([00:10:59](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.ryazyzt311js)) ([00:14:52](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.e5xxr0yhwobm)).
  - **Conceitos Fundamentais do Temporal: Workflows e Activities**: Marcelo Rodrigues (Marcelinho) detalhou os componentes básicos do Temporal, divididos em workflow (classe que define a sequência de ações e métodos de inicialização ou sinalização) e activity (responsável por chamadas externas, como execuções de políticas) ([00:12:55](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.2eb2ykv3z787)) ([00:17:03](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.7z3uo1vjbud0)). A estrutura utiliza interfaces em código para organizar essas responsabilidades de forma segregada ([00:18:10](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.nktzgpq9z8jv)).
  - **Arquitetura, Filas de Tarefas e Long Polling no Temporal**: Marcelo Rodrigues (Marcelinho) explicou o funcionamento da arquitetura baseada em eventos, onde workers executam long polling conectado ao Temporal Cloud via gRPC, utilizando filas de tarefas (task queues) para processar workflows e activities de forma distribuída entre pods ([00:21:11](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.wysh9pke1m10)).
  - **Modo Replay, Determinismo e Restrições de Código**: Marcelo Rodrigues (Marcelinho) explicou que, em caso de queda de um pod, o Temporal reconstrói o estado executando o modo replay a partir do histórico de eventos gravados ([00:25:29](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.i3s7gf7n9ars)). Para garantir o funcionamento correto, o código do workflow precisa ser estritamente determinístico, exigindo o uso de funções especiais como \`workflow current time mills\` em substituição a chamadas não determinísticas como instantes locais ([00:27:10](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.wzmpr75axwjk)).
  - **Versionamento de Workflows e Atualização Automática**: Marcelo Rodrigues (Marcelinho) apresentou o recurso \`workflow get version\` para gerenciar atualizações no código de workflows em execução sem quebrar o determinismo, permitindo tratar auto upgrades por meio de constantes e versionamentos condicionais ([00:30:02](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.ouiszqvtkib1)).
  - **Tentativas, Tempos Limites e Tratamento de Erros em Activities**: Marcelo Rodrigues (Marcelinho), Gustavo Bertolino e Ingrid Rosselis discutiram a configuração de tentativas (retries) com crescimento exponencial, o uso de \`set do not retry\` para interromper reiterações em erros específicos (como códigos 400), chaves de idempotência, limites de tempo (timeouts) e batimentos cardíacos (heartbeats) para detectar falhas em activities ([00:34:08](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.udgdxb8gzrs)) ([00:38:55](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.9i9b3eoktnbp)).
  - **Espera de Workflows, Execução Paralela e Recursos Avançados**: Marcelo Rodrigues (Marcelinho) demonstrou como utilizar \`workflow await\` para pausar fluxos com base em condições de propriedades internas, além de suportar execuções paralelas com listas e promessas, consultas (queries), updates síncronos, subworkflows e agendamentos (schedules) ([00:39:58](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.a5lzs8i8e0d8)).
  - **Limitações Técnicas da Ferramenta Temporal**: Marcelo Rodrigues (Marcelinho) pontuou os limites operacionais do Temporal na nuvem, incluindo o teto de 51.200 eventos (ou cerca de 50 megabytes) no histórico, limites de payloads (recomenda-se enviar apenas identificadores e buscar dados nas activities), restrições de atualizações simultâneas e a necessidade de planejamento no ciclo de vida dos patches ([00:46:13](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.g596kme7uf6g)).
  - **Benefícios Práticos e Facilitação de Testes**: Luiz Morais compartilhou que o entendimento dos conceitos do orquestrador e do Temporal facilitou a realização de testes em outras squads, permitindo interagir diretamente com etapas específicas das jornadas, como a documentoscopia, utilizando os endpoints disponíveis ([00:47:08](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.bjcpq87wv6lk)).
  - **Gerenciamento de Estado, Concorrência e Otimizações de Memória**: Marcelo Rodrigues (Marcelinho), Gustavo Bertolino, Vinicius Rodrigues e Luiz Morais discutiram a persistência do histórico no Temporal Cloud, a afinidade de pods para otimizar execuções em memória (stickiness), o enfileiramento de eventos e a garantia de ordenação para evitar problemas de concorrência e condições de corrida ([00:50:20](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.y8q82cy7jza1)) ([00:53:49](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.q10pxekx4j5g)).
  - **Próximas Agendas e Comunicação Assíncrona**: Luiz Morais anunciou que na próxima reunião apresentará um conteúdo sobre padrões de system design relacionados ao kit de microsserviços, incentivando outras pessoas a compartilharem conteúdos técnicos. Marcelo Rodrigues (Marcelinho) e Luiz Morais concordaram em criar um grupo no Slack para centralizar a comunicação assíncrona e facilitar o compartilhamento de gravações e configurações ([00:56:32](https://docs.google.com/document/d/1ozbbtUmzed99E3vZpUIpF_bvF_wGV_0eyAV8yLLizUo/edit?ouid=108913238464406425154#heading=h.zwmpzbu2hmd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=qi7DuOPHJKYxhOWPScY5DxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 2, 2026

## **Monthly Engineering Talks - Transcrição**

### **00:00:00**

  

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Akira Uekita:** B mais on acho que você tá falando mutado também.

**Marcelo Rodrigues (Marcelinho):** Tô tentando, não tava funcionando o botão, tava clicando e não tava abrindo o microfone.

**Gustavo Akira Uekita:** acontece.

**Marcelo Rodrigues (Marcelinho):** E aí,

**Gustavo Akira Uekita:** Beleza.

**Marcelo Rodrigues (Marcelinho):** vem tranquilo também?

**Gustavo Akira Uekita:** Cadê você? Descobriu descobriu o sexo da do bebê.

**Marcelo Rodrigues (Marcelinho):** É uma menina.

**Gustavo Akira Uekita:** É uma menina.

**Ingrid Rosselis:** Bom dia. Olá.

**Marcelo Rodrigues (Marcelinho):** Bom dia. Bem,

**Gustavo Akira Uekita:** Yeah.

**Ingrid Rosselis:** Eh, eu eu não espero que vocês não se importem. Eu tô pulando aqui de para-queda porque eu sou de foundation, na verdade, né?

**Marcelo Rodrigues (Marcelinho):** não ótimo. Muito bom. Legal. Que fiquei feliz de tá participando também. para conhecer um pouco aí das coisas diferentes aí que a gente inventando

**Ingrid Rosselis:** E eu já eu já fui dev,

**Marcelo Rodrigues (Marcelinho):** aqui.

**Ingrid Rosselis:** eu gosto muito e eu quero voltar a estudar a parte de arquitetura.

  
  

### **00:02:01**

  

**Ingrid Rosselis:** E aí eu comecei a procurar se tinha alguma coisa aqui dentro, algum grupo que vocês falavam de arquitetura de sistemas, design e tals, mas na parte de desenvolvimento mesmo, na parte de plataforma, aí eu achei essa essa reunião, por isso que eu decidi colar.

**Marcelo Rodrigues (Marcelinho):** Ótimo. Não, perfeito. É isso mesmo. Essa é a ideia mesmo. Aqui a gente vai falar até um pouco mais de uma ferramenta específica que a gente tá usando, né?

**Ingrid Rosselis:** Inclusive,

**Marcelo Rodrigues (Marcelinho):** Mas uma abordagem interessante também, né? Mas a ideia que é falar também mais de arquitetura também depois. É, não deixa de ser arquitetura, né? Essa parte aqui também,

**Gustavo Akira Uekita:** M.

**Marcelo Rodrigues (Marcelinho):** mas acho que depois é mais arquitetura de sistema mesmo, né?

**Ingrid Rosselis:** vocês tem algum canal, compartilham eh recomendações de blogs, livros. Eu tô muito tempo fora de de desenvolvimento, né? Então,

**Marcelo Rodrigues (Marcelinho):** Então essa é uma ótima ideia.

**Ingrid Rosselis:** ainda tem que pegar.

**Marcelo Rodrigues (Marcelinho):** Inclusive, assim, essa iniciativa nasceu recentemente, assim, a primeira que eu tô participando,

  
  

### **00:02:57**

  

**Ingrid Rosselis:** Hum.

**Marcelo Rodrigues (Marcelinho):** por exemplo, eu vou até ver lá com o Luiz,né, aquele que puxou essa parte, eh, para ver lá se cria um canal. Eu acho que é uma boa mesmo, né, a gente criar um canal para isso, né?

**Ingrid Rosselis:** É, eu eu até já fiz uma lixinha e baixei uns livros,

**Luiz Morais:** Всё.

**Ingrid Rosselis:** mas se vão ser bons ou não, a gente vai descobrir depois que eu ler, né?

**Marcelo Rodrigues (Marcelinho):** É sempre assim, né? Ah, mas é sempre bom, né? A gente vai refletindo, né? Mais coisas, né? Muito mais informação.

**Ingrid Rosselis:** Não tem muita coisa. A área evoluiu muito rápido.

**Marcelo Rodrigues (Marcelinho):** Mais, né? Muito rápido mesmo.

**Ingrid Rosselis:** Tenho até que voltar a programar mais que eu tô bem enferruj também.

**Marcelo Rodrigues (Marcelinho):** É,

**Ingrid Rosselis:** Eu

**Marcelo Rodrigues (Marcelinho):** o tempo às vezes atropela, né? A gente não consegue parar, né? É programar mesmo assim. Nem é gente aqui mais. Faz um tempo que eu não escrevo linha de cor.

  
  

### **00:04:04**

  

**Luiz Morais:** fer

**Ingrid Rosselis:** tô há um tempinho só usando Cloud, mandando ele fazer tudo. Eu só reviso via vim quando precisa e pro request e acabou. E foundation a gente usa muito Go,né? Então, quando eu programo é Goe Type, então assim, muito mais voltado paraa plataforma do que época que eu era Dev Python, que eu mexia com eventos e por aí vai, né?

**Marcelo Rodrigues (Marcelinho):** Mas é mesmo, a gente vai tomando distância às vezes, né? E e também o dia a dia, o que eu achei legal, pelo menos com a vinda de cloud e essas ferramentas, é que a gente sai um pouquinho do crude, né? Antes era só crude, crude. Agora a gente consegue jogar o crude lá para ele falar se vira e a gente foca em coisas mais elaboradas, né?

**Ingrid Rosselis:** É que é a parte mais divertida, né?

**Marcelo Rodrigues (Marcelinho):** Eu acho que nem agora a gente agora a pouco aqui no time a gente tava tendo discussão de processo, então como que qual o processo que a gente vai fazer de negócio para suportar?

  
  

### **00:05:05**

  

**Marcelo Rodrigues (Marcelinho):** Então não é, cara, não nos discute mais assim, são detalhes técnicos só em volta que a gente discute e o maior concentração agora é isso, é como fazendo o processo de negócio.

**Ingrid Rosselis:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Muda muito, né?

**Ingrid Rosselis:** É, e eu quero trazer isso até mais pro time, porque foundation mesmo a gente não tem muito essa visão e e até uma coisa que a gente tá tentando é trazer até uma visão mais de produto mesmo para as coisas que a gente faz, né?

**Marcelo Rodrigues (Marcelinho):** Isso é excelente.

**Ingrid Rosselis:** De certa forma deve tudo usar um time de produto no fim das contas.

**Marcelo Rodrigues (Marcelinho):** Sim, exatamente. É ajudar a suportar o toda a parte ali de a estrutura como um todo, né?

**Ingrid Rosselis:** Угу.

**Marcelo Rodrigues (Marcelinho):** Acho que é o mais crítico de todos, né? Eh, acho primeiro a gente ir começando, né? o pessoal acho que vai chegando aí aos poucos que tem bastante coisa pra gente falar aqui é muito conteúdo. colocar para gravar. Então, e aí eu não sei por Olha, quando eu boto esse Tá bugando minha tela aqui.

  
  

### **00:06:09**

  

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver se eu consigo.

**Arly Da Silva Moura:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Alguém consegue botar para gravar? Meus controles não estão funcionando aqui.

**Gustavo Bertolino:** Vou tentar aqui, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Ah, valeu.

**Gustavo Bertolino:** Tá, eu também não tenho permissão.

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver aqui. Acho que agora voltou a tela. Ah, foi agora que foi. Obrigado. Deixa eu compartilhar. Bora lá, pessoal. Então, vamos conversar um pouco aí sobre eh o Temporal, né, que a gente tava até falando na no último Lightning Talk lá sobre uma abordagem diferente, né? eh de eh um conceito um pouco diferente ali, né, de execuções longas ali, né, e a gente conseguir manter esse estado, né, de uma abordagem mais simples, né? E agora a gente, a ideia é focar um pouco mais no templo mesmo, essa ferramenta que a gente tá usando aqui, tá? E aí se tiverem dúvida pode me interromper, tá? Acho que fica mais dinâmico aí também.

  
  

### **00:07:22**

  

**Marcelo Rodrigues (Marcelinho):** Se vocês quiserem interromper qual aí, fica à vontade. Eh, bom, deixa eu Oi. Aqui. Bom, é, qual que é a ideia aqui? Eh, o roteiro que eu coloquei aqui foi a gente falar um pouco ali de rapidamente só uma revisão, né, do que a gente falou no light talking para quem não pode participar. Tirar um pouco da dúvida da questão do orquestrador, o que que é o orquestrador e o que que é tempo. São duas coisas diferentes ali. A gente vai entrar um pouco no detalhe. fundamento do temporal. Eh, e aí a gente começa a entrar mais no que que ele tem ali dentro e depois eh, olha mais algumas outras funcionalidades também, né? E no final a gente fala, mostra um pouquinho da operação, como é que funciona e quais limites também da ferramenta que a gente precisa tomar eh cuidado, tá? Assim, muita coisa aqui vai ficar mais para consulta, tá? Porque é bem denso aqui. Então, não se preocupe com a quantidade de informação aí, tá bom?

  
  

### **00:08:21**

  

**Marcelo Rodrigues (Marcelinho):** Eh, recapitulando só o que a gente falou ali em durables equion, né? Então, qual que é o o desafio que a gente tem quando a gente faz uma orquestação de processos muito longos, né, muito demorados. A gente pode ter aí no meio do caminho crash, restart, deploy, várias coisas que impedem da gente ter aquela coisa linda e maravilhosa aqui no nosso local host, né? Então, a gente não consegue fazer uma uma coisa sequencial ali e falar: "Não, ó, dá um slip 10 anos aqui, ele vai ficar bonitinho parado e quando terminar esses 10 anos ele retoma". é impossível fazer isso, né? né? Então a gente tem todas essas questões aqui também de espera de dias e meses, variáveis locais e o código também fica preso naquela maquininha, se ela cair também eu não consigo retomar em outro lugar. Então essas daqui foram as dores que guiaram para essa nova abordagem ali, né? É um novo paradigma, né? Assim já existe, tá? Ainda mais agora com IA, né?

  
  

### **00:09:11**

  

**Marcelo Rodrigues (Marcelinho):** Tá, essa paradigma tá bem mais forte. Então a ideia é justamente a gente virtualizar um pouco mais essa execução, né? Então, naquele código que gerencia aquele nosso fluxo de negócio, a gente começa a olhar numa abordagem mais simples. Aqui vocês estão vendo o meu mouse, né? Eh, então, por exemplo,

**Renato Rodrigo Chinaglia:** Amen.

**Marcelo Rodrigues (Marcelinho):** a gente tem aqui a execução de A, B, C e aí vamos supor que chegou na etapa C, naquela linha ali C, que eu faço uma chamada e deu uma falha aqui dentro. Eh, eu não preciso mais tratar isso nessa abordagem. a gente tem uma virtualização, então aquele C ele vai ficar retentando ali de alguma forma externa até que eu consiga continuar eh de uma forma transparente ali e completar as tarefas. Então, meu desenho de workflow aqui, ele fica mais simples, mostrando sem precisar ter aquele monte de tracat e tudo mais e retomadas, você consegue parar exatamente da onde ele falhou ali, tá? Também não tem limitação pelo tempo, né, com essa com esse conceito.

  
  

### **00:10:06**

  

**Marcelo Rodrigues (Marcelinho):** Então, a gente tem uma notificação aqui, a gente consegue segurar o intervalo longo, né? Então, que nem um exemplo aqui, ó, times, ó, um slip de times. Com essa a abstração, a gente conseguiria fazer isso. E aí tem preservação de estado e também agnóstico a hardware, a gente consegue ter esse trânsito ali em várias diferentes arquiteturas e tudo. Então, esse aqui era o conceito que a gente falou da da dor e aí o que que o durable execution resolve pra gente, tá? Esse conceito genérico. Aí falando um pouquinho do orquestrador, tá? que não acredito, a gente eh fala bastante às vezes, ah, orquestrador, tal, mas não ficou muito claro o que que se trata, tá? A gente tem aqui uma aplicação hoje na aqui na acredito que é low application, ela já é bem antiga, na verdade, né? Mas agora a gente tá fazendo uma estrutura nova de originação e a gente coloca ela como centro da ali de verdade da do registro de originação.

  
  

### **00:10:59**

  

**Marcelo Rodrigues (Marcelinho):** Então ela grava tanto os dados de uma originação, um pedido de empréstimo ali, quanto a evolução na jornada. Ela tem registro de steps, que a gente chama, né? São os passos na jornada. Então essa aplicação ela armazena tudo. E aí o que que seria o orquestrador? Orquestrador é uma outra aplicação que vai com o nome bem parecido dela, tá? Low application orchestrator, que ele simplesmente manipula os steps dessa Long Application. Então, a única o único única existência do orquestrador quando a gente fala é decidir o próximo step aqui dentro da Luna Application. Então, ela só conhece, o orquestrador só conhece a L application e ele atualiza esses states e até o status dela, se ela já foi concluída, quer dizer, paguei o cliente já, ou se ela foi descartada, por exemplo, ou por algum motivo não decidi não continuar com cliente. Então, esse é o propósito, tá? Por que isso? É importante a gente ver que uma coisa é o orquestrador, que é esse produto específico, muito específico aqui da que ele vai tratar inclusive diversos produtos, né?

  
  

### **00:11:57**

  

**Marcelo Rodrigues (Marcelinho):** Então, a ideia é a gente conectar conectando mais produtos nele.

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** Então a gente já tá colocando autoe equity, na sequência já vem home equity, depois autofim e a gente vai plugando todos os produtos para ter uma uniformidade. Então a gente vai ter uma plataforma única ali com formatinho único para ajudar a acelerar novos produtos, né? Então ela não é uma abstração do temporal, tá? Diferente do que a gente tinha lá, por exemplo, em Journey V2 com Camunda, que ele era como se fosse um ropper, a ideia aqui é não, o aplicador não é um ropper, ele atende exclusivamente a essa outra dor aqui que a gente colocou, tá? Eh, bom, aí entrando propriamente, eh, já tirando essa a essa questão, né, entrando propriamente no Tempor, qual que é o fundamento dele, né? Eh, o Temp é uma plataforma ali que o pessoal fez que eh ajuda a gente a aplicar o durable execution. Então, ele é muito focado naquela abordagem de durable execution que a gente conversou.

  
  

### **00:12:55**

  

**Marcelo Rodrigues (Marcelinho):** Então, o foco dele, ele ele dividiu aqui, então, em algumas peças, tá? As mais básicas que a gente tem aqui são, primeiro workflow. Então, workflow, a ideia é que você tenha uma classe que você determina ali através de métodos ali, quais são os próximos passos, a sequência de ações, né, que nem a gente falou, executar A, B, C e D. E a gente tem a activity, que é de fato a ação chamar algo externo. Então, no workflow eu falo que eu quero executar uma chamada de API, só que na activity que eu vou lá, eu chamo a activity através do workflow e quem faz a chamada de fato é Activity. Po, pode falar, Luiz. Acho que não tá saindo o áudio.

**Gustavo Akira Uekita:** Não tô conseguindo te ouvir,

**Renato Rodrigo Chinaglia:** O som tá baixo.

**Mateus Alcova:** É seu mic tá zoado, Luiz.

**Gustavo Akira Uekita:** ainda tá zoado.

**Luiz Morais:** Vou dar um jeito aqui.

**Mateus Alcova:** Aí tá bom,

**Marcelo Rodrigues (Marcelinho):** Ah, ficou bom.

**Luiz Morais:** Daqui a pouco eu pergunto boa.

  
  

### **00:13:56**

  

**Mateus Alcova:** tá bom,

**Renato Filippelli:** Segura ele aí.

**Gustavo Akira Uekita:** Voltou. Voltou.

**Mateus Alcova:** ficou bom.

**Renato Filippelli:** Segura ele aí.

**Mateus Alcova:** Segura. Coloca, pressiona na dúvida.

**Marcelo Rodrigues (Marcelinho):** M.

**Luiz Morais:** Tava quase saindo já.

**Mateus Alcova:** Ah.

**Luiz Morais:** Boa. Eh, quem tá fazendo, não sei se essa pergunta tá adiantando que você vai falar, tá?

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Luiz Morais:** Qual coisa você diz aí, quem tá fazendo cada uma dessas coisas hoje? Por exemplo, de onde tá vindo os eventos externos, quem tá controlando o workflow, se bem que você já deu uma celada, já dá pra gente intuir mais ou menos como tá aí. e as atividades e esse efeito colateral de onde tá vindo cada coisa pra gente entender. Por exemplo, tem um costume de Widget, você citou aí o L application, tem o os widgets novos, tem outras aplicações, de onde tá vindo cada uma dessas três coisas aí?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Eh, esse conceito aqui é exclusivamente do Tempor, tá? que é essa plataforma aqui. Eu vou mostrar logo na sequência o código, que acho que aí fica mais fácil paraa gente entender ali, né, o código, mas é que é mais conceitual só da ferramenta em si.

  
  

### **00:14:52**

  

**Luiz Morais:** О.

**Marcelo Rodrigues (Marcelinho):** Então esquece esses essas coisas externas ali.

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** é só da do ponto que determina. Então, deixa eu voltar na caixinha. Seria desse ponto aqui dentro. Como por exemplo, Long Application Orchestrator, ele usa o temporal. Como ele usa o temporal, ele obrigatoriamente tem que seguir esses formatos aqui. Ele tem uma classe que faz workflow, ele tem uma classe que faz a papel de activity e aí esses eventos externos, ele plui o que ele quiser ali para mandar esses sinais lá para dentro. Mas pensa com uma como a tecnologia do temple, tá? Acho que vai ficar mais fácil ali quando eu mostrar na sequência o código, tá?

**Gustavo Bertolino:** Ô, Marcelinho, só para complementar, talvez a dúvida do Luizé mais quanto a eventos de negócio da BU, por exemplo, algum evento de contrato, etc. Nesse caso, Luiz, eh existe Auto EC LAS que vai fazer algumas alguns disparos para esse fluxo e ele pode completar um step, mas o orquestrador ele só conhece steps da LA,ele não sabe de nenhum evento de negócio referente à BU, tá?

  
  

### **00:16:01**

  

**Gustavo Bertolino:** Então, sempre que for marcado como completado um step, o orquestrador vai ditar qual é o próximo passo em termos de step apenas. Só para deixar claro que o orquestrador ele só conhece essa estrutura, tá?

**Luiz Morais:** Entendi. Eu acabei relacionando, por exemplo, activity com aquelas atividades que vocês recebem, por exemplo, quando acontece algum evento de, sei lá, de documentoscopia e aí gera algum tipo de atividade interna, não tem relação a outra coisa. Seria.

**Marcelo Rodrigues (Marcelinho):** É, tenta desvincular um pouco a ideia do orquestrador por enquanto. Vamos tentar analisar o só de forma isolada para analisar a ferramenta. Eventualmente eu vou trazer uns exemplos para fazer um paralelo, tá? Mas vamos focar no tempo assim que tem bastante coisa pra gente falar. Eh, qual que é o objetivo aqui? A a atividade é toda chamada externa, né? Então, só fazendo um paralelo rápido, seria, por exemplo, eu vou disparar lá para executar uma política, por exemplo, no crime. Eu vou ter uma activity aqui dentro, ele vai aqui dentro ele vai ter um método lá executar política, por exemplo.

  
  

### **00:17:03**

  

**Marcelo Rodrigues (Marcelinho):** E aqui no workflow você consegue falar: "Olha, executa a política". Então, com essas coisas separadas, você consegue ter no workflow só a visão da sequência e aqui no activity ele vai controlar só essa parte da chamada externa. Então, essas retentativas e tudo mais, elas ficam ali meio que isoladas ali nessa activity, nesse bloquinho separado e elas não impactam ali tanto workflow, tá? Tem cenários que ainda você pode eh fazer tratamentos aqui, tá? Eh, e aí alguns eventos externos podem gerar sinais para você mandar pro workflow para mudar estados do workflow. Então, propriedades privadas no workflow você muda e você consegue através dessa programação ali com temporal reagir a isso e gerar outros comandos de e acionar activities externas, tá? Então, deixa eu mostrar o código aqui, acho que talvez facilite um pouco, tá? Eh, na na prática aqui. aqui, botando em prática e a ideia é que a gente tem sempre uma interface. Então, pra gente declarar isso daí, a gente cria uma interface. Eh, a interface aqui eu só trouxe um exemplo aí de como é que é dentro do orquestrador, tá?

  
  

### **00:18:10**

  

**Marcelo Rodrigues (Marcelinho):** Mas aí depende sempre do teu módulo lá, você pode ter qualquer tipo de assinatura. Então, a gente tem uma interface que ela vai definir qual que é o workflow, então quais são todas as possibilidades que workflow pode fazer. Então, a gente vai ter um método aqui com eh anotado com workflow method. Esse método aqui é o que inicia o teu o teu fluxo de trabalho. Você vai chamar uma única vez isso daqui. Então, no nosso exemplo al application, chamo uma única vez o start workflow, que quando eu criei a lo application lá, eu quero começar, crio uma uma entidade nova Low application, eu quero começar o tratamento dela. Então eu queria uma única vez a chamada desse método e lá dentro esse a ideia é que dentro desse método ele vai o código ali por dentro vai perdurar até a finalização lá que pode durar semanas, dias. E aí a gente tem também em paralelo os sign aqui também os métodos de sinalização, ou seja, são os métodos que podem enviar sinais externos para dentro do desse meu ambiente ali do do temporal, tá?

  
  

### **00:19:14**

  

**Marcelo Rodrigues (Marcelinho):** Desse meu workflow. Lembrando que a representação é em classe. Então, meu workflow é uma classe, ela vai ter propriedades privadas e você vai definir as propriedades privadas para aquela instância, tá? Então, tira um pouquinho a abstração de Spring, tá? Aqui é Zero Spring, tá? Pensa na classe como orientação objeto mesmo pura lá dentro. E aí a gente tem a interface aqui das activities também. Aí as a interface da activity são todos o que que você pode fazer, o que que o teu workflow consegue fazer. Então o teu workflow define o que que é o fluxo como um todo e a activity define o que que o teu workflow pode fazer. Então lá dentro do teu workflow você vai ter acesso às activities. Você vai fazer activity pate application discard application. Então o workflow vai conseguir fazer todas essas ações aqui, tá? Então, eh, acho assim, o funcionamento ele é ele depende muito, ele se adapta muito ao que você vai querer fazer, tá?

  
  

### **00:20:16**

  

**Marcelo Rodrigues (Marcelinho):** Então, é por isso que assim, eu trouxe esse exemplo aqui, mas isso aqui eh pode ser bem variado, tá? Aqui no caso eu não tenho nenhuma assinatura, mas, por exemplo, o teu workflow poderia retornar até um algum valor aqui no, né, de saída, por exemplo, tá? Então não se apegue muito ao que tá aqui. A ideia da desse daqui também. Você pode ter um valor lá, você pode chamar na activity e receber um valor externo. Faça uma consulta lá e traz um valor externo. Você pode muito bem ter, tá? Apesar daqui ser void, eh, pode ter um valor. Bom, aí trazendo um pouco da arquitetura, que acho que vai facilitar um pouco ali esse entendimento do por que a gente tem essas coisas ali segregadas, tá? Eh, como que funciona a ideia? ideia do tempor é que o código ele é separado, ele ele atua parecido de com a comca, né, como se fosse um event stream, né, ele é de fato focado como como um event stream, né?

  
  

### **00:21:11**

  

**Marcelo Rodrigues (Marcelinho):** Aí a gente tem então a imagina que a gente tem um pod aqui com as nossas com a nossa app, tá? Vamos simplificar, vamos falar que é um pod. A gente tem uma instância aqui e aí a gente vai ter o código, aquela classe do workflow que eu mostrei lá com aquelas annotations específicas, elas vão estar aqui e junto com o código da activities, tá? Eh, não necessariamente precisa estar na mesma, pode tá até em pode ser separado, é muito flexível, tá? Mas vamos simplificar aqui, só eh, vamos considerar que eles estão juntos aqui dentro dessa, desse workflow, quando o workflow faz uma chamada para uma activity, então, por exemplo, ah, agora eu quero chamar activity ponto executar tal coisa, ele vem aqui e faz uma chamada pro front end aqui do Temple.

**Maicon Barbosa Fiuza:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Então, esse service aqui do Temple, hoje a gente usa a versão cloud, é o temporal cloud. ele paraa gente não ter essa gestão interna aqui com a gente, é uma eh autogerido eh lá pela nuvem.

  
  

### **00:22:05**

  

**Luiz Morais:** por exemplo, gerar uma decisão assistida eh lá pro backoffice, seria assim.

**Marcelo Rodrigues (Marcelinho):** Exato. Exatamente. Eh, ele, a, o código aqui, o worker, na verdade, ele tem uma forma meio invertida, né? Então, ele fica com aqui, lembra que eu falei que é parecido com Kafca, né? Então ele fica fazendo pulling. Imagina que você subir o pod, ele vai ficar fazendo pulling. No caso, é um long aqui que ele faz. E ele conecta nesse front end falando: "E aí, eu tenho tarefas, eu tenho tarefas aí." E ele tem uma test que aqui que ele todo, tudo quanto é tipo de tarefa vai ficar pendente, então, por exemplo, iniciar um workflow. Iniciar workflow é um tipo de tarefa, ele vai est nessa fila de teskill e aí o meu código de workflow vai ser inicializado quando eu pegar. Então, quando eu mando um sinal pro Tempo, olha, Tempicia ali para mim o workflow de autoect. Quando ele iniciar esse workflow, ele vai colocar uma tesk que aqui, ó.

  
  

### **00:22:55**

  

**Marcelo Rodrigues (Marcelinho):** Quando você mandar esse sinal aqui para dentro, você manda via de RPC o sinal aqui dentro. Olha, crie, ele vem aqui e coloca um tesk. Olha, precisa ser feita uma tarefa de processamento defow. Então ele devolve para cá, ó. Nesse PO aqui, ele vai mandar para cá e o vai pegar o nosso worker aqui numa das threads, vai acabar pegando essa tarefa e vai começar a processar o workflow em si. Aí na primeira linha do workflow, por exemplo, ah, ela fazer a chamada externa, né? Por exemplo, lá chamar o decision de in service, por exemplo, ele vai chamar uma activity, certo? Que que ele faz? Ele interrompe em memória esse workflow, ele dá uma pausa lá, ele vai segurar essa tradicada e ele vai chamar uma atividade, uma activity. Mas como é que ele faz isso? Ele manda o sinal de volta pro GRPC. O GRPC vem aqui e coloca uma Teskill para rodar activity. Aí o que acontece?

  
  

### **00:23:45**

  

**Marcelo Rodrigues (Marcelinho):** Ele pode cair no mesmo PD ou em outro pod. E aí ele vai fazer essa leitura aqui da activity. Então ele vai cair para cá, por exemplo. Ah, precisa fazer a chamada externa. Ele faz a chamada externa, obtém o resultado e ele manda o sinal de volta para cá. Yeah. frontend. Então ele fica sempre trafegando pro server, falando o que que aconteceu em formato de eventos, fica sempre mandando isso através de eventos ali. E na Tesqueq ele vem aqui e completa essa e fala: "Ó, agora qual que é a próxima?" Então o meu estado aqui do servidor ele fica gerenciando só qual é a atividade que foi feita, o que que eu preciso fazer na sequência ali, né? Então tipo, ah, você terminou, terminou, agora a próxima é te chamar lá de volta. Ele fica só fazendo essa questão aqui de preencher essa test para você conseguir puxar aqui para pro pros podso. Aí retoma de novo o workflow.

  
  

### **00:24:32**

  

**Marcelo Rodrigues (Marcelinho):** Ah, agora eu já tenho a resposta. Ele manda na Tesk de novo. Olha, código do workflow pode continuar. Aí nesse long P que ele vai fazer aqui, ele vai acabar pegando e vai mandar continuar lá naquele lux onde ele tá. Bom, para explicar um pouco melhor essa questão, eh, tipo, a, o workflow, ele é, o temple ele é bem avançado nesse ponto, né, de ele faz uma gestão muito boa, de otimiza muito bem, né, o processamento para ser o mais rápido possível, sem gastar recurso, né, mas o que acontece, lembra que a gente falou lá em cima, o pódio pode morrer no meio do caminho, então se ele ah interromper a trad, por exemplo, né, eu falei, né, que a gente interrompe a para tentar retomar depois. Mas vamos supor que caiu esse pod. Então, a gente tem aqui eh, por exemplo, uma o worker aqui, ele foi avançando até a etapa quatro, mas por algum motivo esse worker caiu. Eu não consigo mais retomar esse worker do workflow.

  
  

### **00:25:29**

  

**Marcelo Rodrigues (Marcelinho):** Então, o que que ele vai fazer? Ele vai pegar resgatar do histórico no temple. Então, aqui no desenho até coloquei aqui o histórico de eventos. O histórico de eventos sempre tá registrado aqui. Ele também caminha junto com essa questão da da fila. ele também consegue colocar atividades lá. Então, eh, que que ele faz? Pô, eu preciso restabelecer essa classe que tava em memória com todas as propriedades lá dentro. Eu preciso restabelecer para conseguir retomar o workflow da onde ele parou. Então, como que ele faz? Ele rebobina o histórico. Então ele tem registrado em cada momento o que que aconteceu primeiro. Ah, primeiro ele recebeu um sinal X, depois ele chamou Activity B, que veio o resultado tal, depois ele chamou activity C, que veio o resultado tal. Então, com esse histórico de evento, o que que acontece? Ele vai ficar, ele vai dar um new naquela, no teu workflow, vai começar do zero, vai chamar seu método na entrada do workflow.

  
  

### **00:26:22**

  

**Marcelo Rodrigues (Marcelinho):** Só que o que que ele vai fazer? Na hora que você chamar a tua primeira activity, ele vai fingir que ele vai chamar externo, mas ele vai só colocar o valor do histórico dele. Então, com isso, ele consegue avançar daquele ponto até ele chegar na etapa quatro. Aqui, ó, ele vai colocando. Esse é o modo replay. Quando ele ativa esse modo replay, eh, ele vai rebobinar o histórico até chegar na ponta do histórico. Ó, aqui eu terminei. E aí terminando aí de fato ele vai rodar. Então, por exemplo, o cinco, ele fala: "Não, ó, esgotei meu histórico, tá tudo restabelecido". Ou seja, toda aquela classe que você criou ali e através do sign você foi manipulando. A ideia do signal é um método, né? Só relembrando aqui, a ideia do signal é um método que vai tá aqui. Aqui eu mostrei a interface, mas você vai ter implementação concreta, que é uma classe de fato que vai ter a implementando isso, né?

  
  

### **00:27:10**

  

**Marcelo Rodrigues (Marcelinho):** Seworflow interface. Eh, mas de fato o que que ela vai fazer? ela vai preencher os objetos em memória. A implementação vai preencher esses objetos em memória. Com isso, eh, você consegue ter, eh, o histórico restabelecido aqui só com essa, com esse ru binário ali de dos eventos, tá? Eh, eu vou mostrar aqui, acho que tá um pouco mais para frente, eh, que a gente talvez clarifique um pouco mais com outros exemplos, tá? Mas que que acontece? Qual o problema? Qual que é a limitação? A gente já começa a esbarrar na primeira limitação aqui. Para ele fazer esse comportamento aí, deixar bem agnóstico, a gente tem uma regra que é a gente tem que ser determinismo, tem que ter determinismo no workflow, ou seja, você não pode mudar uma vírgula do comportamento no workflow que nesse momento de replay você mudou o if, ele vai ter um comportamento diferente. E o temporal vai lá e valida isso, né?

  
  

### **00:28:09**

  

**Marcelo Rodrigues (Marcelinho):** Ele vai falar: "Pera aí, eu esperava que você chamasse activity A, você chamou a B. Então ele dá um erro de não determinar que cause um problemão ali, que ele não tem como colocar aquele valor que ele esperava colocar do meu histórico aqui. Então esse é o primeiro ponto, tá? Então sempre tem que ter eh essa questão do determinismo ali, só por causa dos leads que já estavam na esteira, né? Então, por exemplo, já tenho um workflow que já tá avançado e eu preciso só rebobinar esse workflow para chegar naquele mesmo ponto, tá? E aí tem algumas coisas aqui dentro, então pra gente evitar. Então a gente vai ter que trocar algumas coisas. Por exemplo, ah, a gente fazer um get time não pode. A gente tem que fazer um workflow current time milliss. Por quê? Quando a gente faz isso, a gente pega as coisas registradas no histórico. Quando você faz uma chamada para essas variáveis especiais do workflow, ele também registra no histórico isso.

  
  

### **00:29:04**

  

**Marcelo Rodrigues (Marcelinho):** Ele tira o current time, vê qual que é o horário, esse horário ele vai lá e grava no histórico também. Com isso, na próxima vez que você tá rebobinando, você consegue eh obter esse valor do histórico também, tá? Então, tudo que for não determinístico precisa ser rodado assim, tá bom? Na prática aqui, então, o exemplo aqui das substituições, né, ó. Então, ao invés de instante ponto nowal, você tem que fazer workflow, current time mills e assim vai. Existe também, por uma coisa mais avançada que você queira fazer eh isso no workflow, que o, lembra que tem workflow activity, né? workflow que precisa ser determinístico. Activity não tem esse problema, tá? Ele também não mantém estado na activity. Eh, aqui dá para você fazer uma uma outra tem um outro código lá também que você consegue customizar de forma mais simples também, tá? para você colocar esse, você chama esse código ali dentro, ele vai executar esse código. cóigo, o valor que ele te retornar, ele coloca no histórico.

  
  

### **00:30:02**

  

**Marcelo Rodrigues (Marcelinho):** Então, na próxima vez, ele não vai chamar esse código de novo, ele vai só pegar do histórico e plugar também, tá? Então, eh, não são, não é limitado a só essas funcionalidades que tem aqui, tá bom? Aí, como é que a gente faz então para alterar? Eu queria alterar esse fluxo porque eu quero que novos novos fluxos de trabalho se comportam de uma maneira diferente. A gente não vai ficar com workflow funcionando exatamente igual da mesma maneira. A gente tem alguns ajustes que a gente quer fazer, né, ao longo do tempo. Então, a gente tem esse recurso de workflow get version. A gente consegue ver eh através desse get version se ele já passou ou não por esse essa etapa e qual é a versão que ele tá, né? Então a ideia aqui é são fertil flags, né, injetadas ali pelo tempo. Então a gente chama lá esse work get version, a gente passa uma string que vai representar o que que é essa alteração.

  
  

### **00:30:57**

  

**Marcelo Rodrigues (Marcelinho):** E a gente sempre passa workflow pon default version aqui. Essa aqui é uma constante dele. Eh, a primeira, essa primeira aqui é o que que ele vai retornar de valor caso nunca tenha sido eh passado. Eu, por exemplo, eu tô eu tô com workflow agora, ele não tá em modo replay. Eu encontrei esse workflow get version. Significa o quê? Se eu não tô em modo de replay e encontrei esse workflow get version, quer dizer que é a primeira vez que esse workflow tá passando por essa linha, então ele vai assumir o workflow default version, tá? Agora, eh, qual que é a, aliás, eh, isso é, a gente tem o workflow defult version. Aí a, desculpa, aqui é o é o um, né? O um é a versão atual, ele vai colocar a versão, é, desculpa, eu falei invertido. Workflow default version é se ele não tem, é uma, é se ele tiver em modo, é o contrário, né? Se ele tiver em modo replay e ele não encontrou esse get version, não tem um registro lá na no histórico que teve um get version lá, porque pode ser que imagina que eu coloquei esse if novo aqui, workflow get version, mas tem algum antigo fazendo replay, ele vai acabar quebrando o terminismo que a gente falou, o determinismo que a gente falou, né, que ele tá chamando workflow get version, mas é a única função que tem uma proteção que vai lá e coloca esse workflow default

  
  

### **00:32:19**

  

**Marcelo Rodrigues (Marcelinho):** version quando faz o replay de um de um workflow antigo, né? Ele coloca essa workflow default version, é uma constante que é menos um aqui, tá? Então é um número padrão ali que eles colocam. E esse número aqui depois é o qual é a versão atual que você tá colocando aqui. Então você define pela primeira vez esse número um e aí depois se você quiser alterar esse mesmo bloco, você pode de repente colocar dois. Por exemplo, fiz uma alteração, coloco dois e aí você consegue fazer os ifs marotos aqui para ir distribuindo, tá? Isso é a complexidade, aquele tradeoff, né? pra gente fazer essa coisa meio mágica, mas só que a gente tem esse outro lado que a gente tem que controlar. eh para manter isso daí, né? Então, eh quando as antigas terminar, então vamos supor que a gente já fez esse negócio, a gente já viu que lá não tem mais nenhuma instância antiga, eu poderia remover, só que eu não posso remover o get version, tá?

  
  

### **00:33:13**

  

**Marcelo Rodrigues (Marcelinho):** Eh, o workflow get version precisa ser mantido, tá? O if pode ir embora, mas vai ficar só essa linha poluída. Esse é um é um ponto que até conversando com o temporolá, eh, a gente vai até debater mais ali para ver como é que faz, porque na prática vai ficar um monte de linha de ploget lá, imagina com alterações que a gente queira, tal, né? Como é que, qual seria a melhor prática pra gente evitar esse tipo de coisa? A gente precisa estudar mais lá com eles, tá? Mas a princípio precisa ser mantido por causa do determinimo. Eh, bom, na verdade tem assim, são duas duas versões aqui. Eu até coloquei aqui só para ficar aqui detalhado, mas não vou entrar muito no detalhe, tá? Eh, a ideia é que a gente tem auto upgrade, que é esse principal. Isso. O tempor é esse mesmo, Renato. É o tempor tem esse modo, esse modo que a gente falou aqui é o auto upgrade, tá?

  
  

### **00:34:08**

  

**Marcelo Rodrigues (Marcelinho):** É desse dessa forma que funciona. Até tem uma outra abordagem que é o pined, que aí você coloca a versão fixa, só que aí isso aqui exige uma infra que a gente não tem e eu acho que também nem faz sentido a gente ter, que é rainbow deployment. Imagina que eu tenho vários pods, cada um com sua versão lá, né? Aquela analogia de blue green que a gente tem duas versões, rainbow seria todas as cores. Então cada vez que eu tenho uma alteração, eu subo um pódio com versionamento novo. Isso faz sentido para workflows muito curtos, tá? Só que aqui até com Credit a gente não suporta e realmente não faz sentido, tá? Isso também não entro muito no detalhe aqui. Bom, aí falando um pouco de funcionalidade, né? activities. Aqui tem retry, eh, você consegue configurar ali o como que vai ser esse retry dela. Então, eh, por padrão, esse aqui é o padrão, tá?

  
  

### **00:34:56**

  

**Marcelo Rodrigues (Marcelinho):** Ela tem um, se você não fizer nenhuma configuração, por padrão, ele vai seguindo isso daqui. Eh, ele vai dobrando a cada falha. Então você tem, você não tem uma limitação, você tem tentativas infinitas aqui até ele ficar, ele vai ficar retentando para sempre aqui e ele vai dobrando a cada vez, né? Então ele vai aumentando. Então aqui é 1 segundo de tentativa, depois do 4 8 limitado a eh eu acho que são 100 segundos, se eu não me engano, tem um limite lá, tá? Acho que é 100 segundos. É bom. Eh é isso aí. E tem algumas coisas aqui que são interessantes fazer, né? A questão de chave de depoten para conseguir garantir que eh seja evite que chamem duas vezes, né? Porque se tiver algum, vamos supor que rodei lá minha activity, né? Mandei disparar activity, ela disparou de fato e ela terminou, só que por algum motivo não voltou esse sinal que completou, teve alguma falha de rede, alguma coisa.

  
  

### **00:35:57**

  

**Marcelo Rodrigues (Marcelinho):** Ele vai tentar de novo. E aí ele vai ficar baixando e duplicando aquela ação. Então isso é importante, tá? Eh, sempre olhar se faz sentido na tua solução, colocar indepotência que aqui para você tratar lá na tua aplicação depois, tá? Eh, bom, aqui é um exemplo de como que ficaria, tá? Po, pode falar, G.

**Gustavo Bertolino:** Marcelin ali no slide anterior e você disse que para erros do tipo 400 o tempor já não fica, já tem uma uma inteligência para não retentar

**Marcelo Rodrigues (Marcelinho):** Ah, desculpa, acabei não falando desse detalhe. Não tem. A ideia aqui é que você tem que configurar o chamar esse método set do notary retry para falar quais são os tipos de exceptions que você é que não são

**Gustavo Bertolino:** de erro 90.

**Marcelo Rodrigues (Marcelinho):** tentáveis. Então ele para na hora, ele não fica retentando, ele já entra em estado de falha na hora e já notifica o workflow, tá?

**Gustavo Bertolino:** E e aí você programa isso dentro do activity com esse parâmetro aí.

  
  

### **00:36:54**

  

**Marcelo Rodrigues (Marcelinho):** É, você configura isso, na verdade é na no momento de configuração, ele é bem flexível, pode ser no momento de configuração. Eu acho que até no runtime dá para você, eu não sei se no runtime dá para fazer, mas geralmente é antes na configuração, né?

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** Pode falar aí

**Gustavo Bertolino:** mas a config é dentro do da sua da parte do temporo ou na sua no seu próprio código ali que você tá implementando?

**Marcelo Rodrigues (Marcelinho):** no seu próprio código.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Gustavo Bertolino:** tá.

**Marcelo Rodrigues (Marcelinho):** toda a configuração que você faz aqui, toda essa configuração aqui é no seu próprio código. E aí você que determina como que vai ser e ele só manda esse na hora que ele envia pro histórico essas informações, já vai com tudo isso preenchido lá para pro pro cloud lá saber o que que fazer, né? O que que ele faz lá na hora?

**Gustavo Bertolino:** Entendi. M.

**Ingrid Rosselis:** Tenho duas dúvidas sobre isso só. Eh, a primeira delas é se nesse caso tem alguma eh, não é exatamente uma DLQ, mas alguma lugar que esse evento que falha ou vai.

  
  

### **00:37:50**

  

**Ingrid Rosselis:** E o segundo é se vocês conseguem fazer monitoria desse. Eu imagino que tipo, se tomar um erro 400, vocês vão querer ver o que que aconteceu, né? Aí tem algum tipo de métrica, monitoria disso.

**Marcelo Rodrigues (Marcelinho):** tem eh então Então assim, quando você retenta aqui, é, vai depender muito da modelagem, né? Porque ele é super flexível, né? É, ele vai lançar, quando ele esgota essas tentativas, assim, você tem sinais de para conseguir pegar os intermediários, as falhas intermediárias, se você quiser também. Eh, dá para você pegar, customizar isso, né, através do framework e você mesmo emitir, porque acho que por padrão acho que ele não emitia automaticamente um data do Dog, né? você precisa interceptar esses sinais e ir mandando, mas também é bem simples de fazer. Dá para pegar os intermediários e dá para pegar também o de falha final, ele não vai mais retentar. Mas quando você tem uma falha que ele não vai mais retentar, lá no código do workflow, o que que vai acontecer? Ele vai quebrar aquela regra que a gente falou de, olha, eh, não vou incomodar ele workflow com trquet.

  
  

### **00:38:55**

  

**Marcelo Rodrigues (Marcelinho):** Se ele já tentou, estressou todas as tentativas e não conseguiu mais, ele ele vai lançar uma exception lá no workflow. Então, no teu workflow, se você pode ter um tracket dentro workflow para capturar esse cenário também, tá? Se você não colocar um um um uma a um tratamento de exception lá, ele vai lançar lá e vai fazer o tratamento por lá, tá? Ele vai interromper, né, o fluxo lá. Eh, bom, é isso. Esse aqui é o só exemplo de código, tá? De como que ficaria. É assim que a configuração, activity options, ó. E você seleciona aqui que você quer de configuração. E o set do not retry, você também põe aqui, né? P set do not retry e fala aí qual que é o para deduplicar e tal, né? Também aqui tá tudo misturado, né? o set retry e o aquele indepotência key que eu falei. Ah, aí tem outras coisas também, tá?

  
  

### **00:39:58**

  

**Marcelo Rodrigues (Marcelinho):** Activity timeouts, hardcit. Então, na activity você consegue configurar também quanto tempo que ele vai demorar, falar: "Não, ó, se demorou 10 segundos na activity, eh, interrompe, ele também já entra em estado de falha, tá? Também é possível configurar". Existe também esse conceito de heartbit que você vai mandando heartbit aqui. Então você eh tem um loop, por exemplo, você manda o Heartbit. Se ele ficar x tempo sem iterar aqui e chamar esse hardbeit, ele também vai parar aqui, ele vai lançar exception. Então é bem flexível nisso, tá? Eh, workflow, eh, então, workflow a weight, tá? Como que a gente faz para interromper o fluxo ali e deixar ele parado ali esperando eh as coisas acontecerem ali, né? Eh, por exemplo, a gente faz uma chamada, ele é assíncrono, ele vai sair rodando tudo, né? Então, como é que a gente segura? A gente pode rodar workflow. E passar uma condição aqui dentro. Isso aqui é é o formato cotlin, tá?

  
  

### **00:40:58**

  

**Marcelo Rodrigues (Marcelinho):** Então, essa chave aqui representa uma passagem de método aqui é um lambida, né? Basicamente tá passando um método sem parâmetros e tá rodando uma avaliação de condição aqui dentro que retorna um buleano true ou false. Então, se esse workflow weight retornar true, ele vai passar adiante. Se ele retornar falso, ele vai ficar esperando nessa linha. Então, é assim que a gente consegue controlar as coisas que são assíncronas e síncronas, né? Por padrão é tudo assíncrono. Você chamou aquela eh, bom, depende, né? Eh, você chamou a activity, por exemplo, lá dentro, se você não esperar, ela vai ser assíncrono. Ela chama activity, eh, tipo, fire and forget, né? Ele dispara activity e vai embora. Agora, se você falar, não, eu quero que espere o activity, coloca, você pode colocar lá um a diret, tem um um jeito de fazer. Ou então, se eu quiser uma espera externa, uma espera através de algum sign externo, a gente faz esse workflow a weight.

  
  

### **00:41:53**

  

**Marcelo Rodrigues (Marcelinho):** E essa condição aqui são é uma condição olhando as propriedades internas da classe. aquela classe defow que a gente colocou, você consegue ver lá aí tratar um gul ali na classe, ele quando ele der true, ele vai continuar. Dá para você colocar também uma duration aqui, que é o também o time out de quanto você quer esperar nesse weight. Eh, enfim, dá para você ter muito flexível, tá? A ideia é que depois dá para ir vendo com calma, porque é muita coisa também para passar, né, de em pouco tempo, né? Ó, aqui um exemplo, né? Então aqui, ó, a gente tem uma classe, por exemplo, lá, que é o nosso coordinator que a gente tem dentro do orquestrador. A gente tem as propriedades privadas aqui. E aqui embaixo a gente quer olhar aqui, ó, o workflow. Tá vendo? Nesse trecho aqui, quando ele estiver andando, eu quero que pare o workflow, segure nessa linha do workflow, enquanto ou o lead foi descartado, ou seja, essa variável aqui, se ela virar true, ou se terminar o failure for diferente de nulo, ou se os steps aqui com o mapa ali de type e tal, o status tiver no wake on aqui, tipo no no acordar, então você consegue fazer uma coisa complexa aqui de avaliação para ele dar continuidade em workflow,

  
  

### **00:43:04**

  

**Marcelo Rodrigues (Marcelinho):** tá? Ele vai rodar essa função aqui, vai avaliar essas propriedades internas e vai falar se continua ou não. Aí aqui um exemplo de um workflow com prazo, né? Você põe lá em 7 dias, aí depois você consegue ver aqui se foi interrompido por causa da condição de dentro ou se porque ou por causa do timeout que deu, tá bom? Execução paralela você consegue fazer também. Então é F5 procedure é parecido até com front end, né? você põe ali uma uma chamada síncrona, né, com ah com promises, né? Então você tem várias cadeias chamando e depois você consegue fazer um join dela, né? Dá um exemplo aqui, ó. Então você tem aqui, por exemplo, ó, você tem uma lista de envios. Então isso aqui é um for, né, no cotlin. Então para cada item desse A, B e C, ele vai fazer um for aqui, vai chamar sync procedure activity enviar A, enviar B e enviar C. Então ele rodou tudo em paralelo e aqui no final ele pegou essa lista de envios aqui que ele tem essas promises aqui de assim que proceder e ele faz um it.

  
  

### **00:44:08**

  

**Marcelo Rodrigues (Marcelinho):** Então ele fica esperando aqui. Enquanto as três não terminarem, ele não avança. Então é assim que faz o joint, tá bom? Aí tem outras conceitos aqui também de eh além daqueles que a gente falou do signal lá, existe também um conceito de querer update, tá? Então, query, se você quiser resgat resgatar algum valor interno, é um método que basicamente dá um get. É um getter lá que você põe na classe, você chama, ele te responde. E o update é como se fosse um setter bem parecido com signal, tá? A diferença entre eles é que o update ele ele retorna para você um valor. O signal ele só dispara e pronto. E o update não, ele roda e roda sincronamente, espera terminar e aí devolve para você um valor, tá? Enfim, aqui tem outros detalhes aí também que dá para você fazer um validator antes de chamar lá Quando tem update method, tá? Dá para você criar subworflows também. Então, workflow new chado de workflow stub.

  
  

### **00:45:05**

  

**Marcelo Rodrigues (Marcelinho):** Então, você faz ele chamar um subwflow também, você dispara um novo workflow. Eh, dá para fazer schedules também, tá? Dentro da lá. Você configura, por exemplo, um Chrome aqui e fala: "Olha, cada x tempo aqui, você vai lá e executa esse relatório diário, por exemplo. Ele vai lá e starta um workflow, por exemplo, e chama esse workflow aqui baseado nisso, por exemplo. E aí a operação, né, só mostrando rapidinho aqui, a gente opera sempre no cloud proio, né? Aqui são duas telas de exemplo dos ficou pequenininho aqui, né? Mas eh você consegue ver os workflows e os estados, consegue ver o quais as instâncias de workflow. E se você clica aqui dentro, você consegue ver os detalhes de cada histórico, aquele histórico que a gente falou, tá? Então dá para ver bem. Depois dá para posso mostrar com calma lá se vocês quiserem. E por fim, a limitação, tá? Então aqui os limites da ferramenta, então a gente tem algumas coisas aqui que tem que tomar cuidado, tá?

  
  

### **00:46:13**

  

**Marcelo Rodrigues (Marcelinho):** Então a parte do histórico não pode passar de 51.200 eventos que dão é esse, na verdade o teto é por causa do tamanho, né? 50 m. Aqui tem uma, você consegue criar um continue y new, que ele cria com software workflow mesmo novo, uma instância nova e continua, mas ele tem uma nuance para fazer. Aí tem limite de signal, de dependência, que é coisas em paralelo. Payload é quanto que você consegue num dado só enviar. Então aqui eles sempre recomendam enviar um ID e você buscar da interactivity e não passar tudo como payload lá porque ele tem uma alimentação. Os updates dá para você fazer 10 ao mesmo tempo, né? Então se você mandar o 11º ele vai falhar como resource exusted, mas vai cair em retentativas. Depois quando liberar você consegue chamar de novo, né? E mudança de workflow é aquilo que a gente já falou que a gente precisa fazer o get version lá para evitar a quebra dele. Então essas são as limitações da da ferramenta, tá?

  
  

### **00:47:08**

  

**Marcelo Rodrigues (Marcelinho):** Tem que planejar esse ciclo de vida aí do do pet lá fazendo esse workflow get version para não quebrar o comportamento que já tá em vo. E é isso. Acabei tentando espremiar aqui um pouco porque é bastante coisa, tá? Ficou mais alguma dúvida,

**Luiz Morais:** Acho

**Marcelo Rodrigues (Marcelinho):** pessoal? para invadir o tempo aí a mais aí esperado aí.

**Luiz Morais:** que o tema é bastante denso, mas deu para clarear um pouco, né? A gente que não tá envolvido muito no nesse repositório aí, pode até surgir aquela pergunta: "Ah, eu não vou precisar muito disso agora, mas para mim, por exemplo, foi desde a integração com a nova esteira de autoec, foi importante eu entender alguns conceitos que facilitaram, por exemplo, o teste Yes. Antes eu começava a fazer o lead, fazia todas as etapas para poder chegar na documentoscopia, por exemplo, depois que eu aprendi algumas coisas, eu consigo bater direto no step, vou fazer um inource em benefit forms, eu descobri que lá tem o BPL relacionado com a LAP, que eu também poderia ir direto pra etapa de documentoscopia, né?

  
  

### **00:48:22**

  

**Luiz Morais:** Bati, achei um end point do orquestrador aí. Então, mesmo para quem trabalhou outras squads, outros repositórios, eu acho que alguma noção, acho que facilita muita coisa, como facilitou os testes para mim, né?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Eh, eu acho que assim, do temperamente dá para você usar em outras coisas. Ele tem essa característica de longly running, né? Então você consegue qualquer outra coisa que você precisa de uma orquestração, você roda. Você não precisa do orquestrador. É que essas convenções que a gente tem lá de atualizado direto é é causa da nossa plataforma lá que a gente tava tratando. É uma coisa bem específica, tá? Só pra gente não misturar as coisas. Aí as convenções que você pode mexer direto no step é uma característica da plataforma, não tem relação com essa parte do do templo, né? O templ ele só fala, ele ajuda a gente a definir justamente o que que o workflow precisa fazer, né? Porque estador precisa definir qual etapa, 1 2 3 4, como é que ele abre cada etapazinha lá.

  
  

### **00:49:15**

  

**Marcelo Rodrigues (Marcelinho):** E aí ele ajuda nessa nessa quebra, né? Muito por causa do vai vem. Imagina você fazer isso na mão com vai e vem, tipo, ele acaba o método aqui, encerra o método, aí eu vou ter que criar outro método separado em outro lugar para retomar outro evento. Aí você tem um suite case gigante, tratando várias coisas. Então você não tem uma visão de continuidade como se fosse um código. Isso aqui traz uma visão de continuidade ali, né? Como se fosse um código mesmo esperando naquela linha. É isso que facilita, tá? Pode falar mesmo.

**Gustavo Bertolino:** Eh, no caso, quando você fala que ele guarda em memória os estados ali durante o replay, eh, obviamente que o temporal também absorve esse essa esse armazenamento, né, de estado, porque se porventura o workflow ele é interrompido ali por alguma pod que não tá rodando mais, E aí o o fluxo precisa ser retomado. O a aplicação ali, o orquestrador ele precisa pegar esse histórico para rodar o replay e esse histórico tá ali dentro do tempor para ele armazenar de novo em memória, né?

  
  

### **00:50:20**

  

**Gustavo Bertolino:** Esse é o esse é esse essa é a dinâmica,

**Marcelo Rodrigues (Marcelinho):** Então, só só o histórico,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** ele não guarda as variáveis em memória, ele não mexe na tua classe, ele vai olhar a tua classe como se fosse fechada,

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** ele só vai ver, lembra que tem as annotations de signal? Ele só sabe dar new na sua classe, só sabe chamar o signal e só sabe qual o resultado de cada chamada de activity em qual ordem. Então ele olha de forma fechada. Quem remonta o estado lá dentro é a sua própria classe. Então você pode refatorar tudo, virar de ponta cabeça todas as variáveis que estão lá dentro. Ele não vai causar impacto nenhum porque ele é fechado. Você pode quebrar em subclasse sem problema nenhum. Yeah. Porque ele é sempre fechado. Ele vai fazer o quê? No histórico, ele vai rebobinar o que aconteceu na linha do tempo. E inclusive, esse é um ótimo ponto que ele eh garante para você também a questão da concorrência.

  
  

### **00:51:10**

  

**Marcelo Rodrigues (Marcelinho):** Se eu tenho duas chamadas próximas, ele sempre enfilera. Ele não ele não vai deixar você chamar em concorrência e causar um problema de processamento. Ele sempre enfilera lá dentro. Ele é feito em GO, né? Então ele é super otimizado, é muito bom mesmo. E ele enfilera essas coisas e tem os locks certinhos para você receber um por vez. Então, se você chegar em muitos sinais assim ao mesmo tempo, praticamente ele vai enfileirar e chamar um por um. Então você consegue,

**Gustavo Bertolino:** E ele garante ordem também nesse nesse para evitar esses esses efeitos de condução de corrida também.

**Marcelo Rodrigues (Marcelinho):** exatamente. Então, como entrou o evento sempre em sequência, ele vai ter um evento, por exemplo, 1 2 3 4. Ele vai rodar o histórico 1 2 3 4, igualzinho que aconteceu no passado. Por isso que é importante você ter o mesmo comportamento do código. Você pode refaturar o que for, mas tem que ter o mesmo comportamento. Você vai ter que chamar a mesma as mesmas activities com os mesmos parâmetros na mesma ordem e

  
  

### **00:52:01**

  

**Gustavo Bertolino:** na mesma ordem.

**Marcelo Rodrigues (Marcelinho):** vai ter que e eu vou te chamar ali o signal na mesma ordem também, na verdade de todos, né? Aí realmente, ó, por isso que a gente tem essa limitação, porque aqui as limitações são feitas eh porque é o armazenamento que tem lá na na cloud mesmo. Eles colocam o teto mesmo. Isso aqui vai tá no temporal cloud, isso aqui vai acabar indo para lá, né? E são os dados aí de update e tal, né? Histórico. Então ele vai a linha de histórico lá tá armazenando o dado.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Esse é o único dado que ele armazena lá na cloud.

**Gustavo Bertolino:** Porque eu penso assim, quando você falar armazenou em memória, por exemplo, eu parei no step de formalização, ele tá pendente ainda.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Se a pode morrer, aí esse processo precisa ser retomado, né? Quando esse processo for retomado,

**Marcelo Rodrigues (Marcelinho):** Isso é

**Gustavo Bertolino:** vai ocorrer o replay desse desse do workflow desse desse lead, dessa LAP.

  
  

### **00:52:58**

  

**Gustavo Bertolino:** Quando ocorrer o replay,

**Marcelo Rodrigues (Marcelinho):** isso,

**Gustavo Bertolino:** ele vai buscar de novo as coisas desse histórico, certo?

**Marcelo Rodrigues (Marcelinho):** isso do stock. Sim. É

**Gustavo Bertolino:** Para ele rebobinar e saber de onde ele tem que parar ali sem sem ocasionar nenhum tipo de nenhum tipo de quebra, né?

**Marcelo Rodrigues (Marcelinho):** isso. O próprio evento de replay, quando, lembra que tem o Teskill lá, né? O próprio evento de replay, ele vai ser colocado no Teskill como evento de replay com os dados do já lá para ele buscar e tal, né? Então ele já já é já sabe o temp já sabe que toda vez que tiver esse evento aqui de replay, retomar replay, ele precisa buscar o histórico e e sair completando. Então isso já já o próprio tempo é o que já resolve para você. Mas é isso mesmo. Ele busca esse histórico e fica só chamando externo ali até recompor o que você precisa.

**Vinicius Rodrigues:** Eu não sei se

**Gustavo Bertolino:** É por isso, por isso que me gera dúvida de falar o que o que tá em memória, sabe?

  
  

### **00:53:49**

  

**Gustavo Bertolino:** Porque não é exatamente em memória, ele tá buscando do temporo e e rebobinando a partir desse histórico, né? Flux.

**Marcelo Rodrigues (Marcelinho):** Mas

**Vinicius Rodrigues:** é acho que acho que é Okay. Eh, desculpa, sei se eu posso entendi que memória aqui não necessariamente é memória RAM, a memória do pod.

**Luiz Morais:** é assistida, né?

**Vinicius Rodrigues:** Eh, ela é persistida. A gente inclusive até consegue ver isso no templo, né? Ver o custo de de a memória usada por por

**Gustavo Bertolino:** Mhm.

**Vinicius Rodrigues:** workflow. Então, quando memória não necessariamente é memória de acesso rápido, né? Uma memória pode ser persistida em banco, aí fica tudo no cloud.

**Marcelo Rodrigues (Marcelinho):** Mas mas eu não entendi esse ponto de memória. Você fala foi com qual fala aqui?

**Gustavo Bertolino:** Para mim, quando você fala, ah, guardou em memória, guardou em memória da aplicação ali, memória efêmera mesmo. Tipo, ele tá É exato,

**Marcelo Rodrigues (Marcelinho):** Então, as duas ele sempre guarda e

**Gustavo Bertolino:** porque ele busca lá do templo e rebobina aqui de novo e guarda em memória aqui para ele, para ele continuar o fluxo, não é?

  
  

### **00:54:41**

  

**Marcelo Rodrigues (Marcelinho):** isso, mas só que nem sempre ele vai fazer replay, ele tem otimizações, tá? Então ele usa os dois, ele usa em memória, ele coloca ali, ele tem uma classe ali que você tem o que tá em memória, é a sua classe com suas propriedades, isso que tá em memória.

**Gustavo Bertolino:** Exato. Uhum.

**Marcelo Rodrigues (Marcelinho):** Mas tudo que acontece, ele sempre tá comunicando lá pro pro server falando os eventos, ele guardando esses eventos. Que acontece? Eu tenho que eu tenho uma otimização que ele consegue fazer stick stick, então tipo ele ele olha assim, olha, chegou aqui um preciso retomar esse workflow e aí tem algum pod aqui que já tá com esse workflow na memória? Tem. Ele já direciona pro pod, entendeu? Ele já pega, ele já pega ali o aquele lá, então ele retoma, ele não precisa do replay, ele retoma ali dentro.

**Gustavo Bertolino:** M.

**Luiz Morais:** Então ele tem ramas,

**Marcelo Rodrigues (Marcelinho):** Ele vai meio que por afinidade.

**Luiz Morais:** ele tem ramas. Se acontecer alguma coisa que destrua o pod, ele vai lá a partir do histórico, da memória persistida, ele reconstrói aquela memória da RAM de novo,

  
  

### **00:55:33**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** Exatamente. Ele ele dá um ele faz um parking na trad lá. Então ele abre cada workflow tem uma tradução 600 trads que ele pode abrir. Se ele consegue falar: "Não, esse aqui não tá usando um tempo, eu vou matar". Aí cai fora mas essas daqui que tem, ele consegue reaproveitar. E aí você consegue mandar aqui para esse pode e falar: "Não, esse pode aqui já tá com ela". Beleza. Então é todo um ecossistema, né? O temporal não é só uma um frameworkzinho simples,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** tem uma coisa mais elaborada de você saber para onde direcionar, quem tem esse histórico. E aí você consegue ter métricas disso também do stick. Quantas vezes bateu no stick e ele não deu replay?

**Gustavo Bertolino:** Вот.

**Marcelo Rodrigues (Marcelinho):** Porque seria uma otimização, né? Você tá com ele em memória quente, não precisa fazer o replay do de novo do zero, dando un na classe, chamando tudo de novo, um monte de IO, é só dá um continuar na trad, entendeu?

  
  

### **00:56:32**

  

**Luiz Morais:** Boa,

**Marcelo Rodrigues (Marcelinho):** Acho que é isso então, né?

**Luiz Morais:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Luiz Morais:** Na próxima eu tô preparando um conteúdo bem legal sobre padrões de system design, eh, relacionando com o Microservice to kit. A ideia é a gente comentar os conceitos dos padrões, dos princípios e relacionar com as implementações que já temos Microsoft Stit, tanto pra gente ter mais consciência do que a gente tá fazendo com Microsoft. Yeah. do kit, conhecer alguns padrões que já tem implementação pronta pra gente de repente não ficar fazendo na unha. Eh, e quem paraas próximas para futura, aí a gente tá recorrente com essa agenda. Quem tiver algum conteúdo técnico que possa interessar outras speds, por exemplo, se o Mateus Alc, não sei se ele tá aqui, não tá aqui, quiser trazer, por exemplo, Mateus, sobre costume de olho no costume de olho no web, que é importante para quem vai fazer um tipo de migração, algum tipo de integração, se quiser trazer o conteúdo nas próximas também e pro futuro aí, quem tiver algum tipo de de conteúdo para trazer também vai ser uma boa, viu?

  
  

### **00:57:38**

  

**Marcelo Rodrigues (Marcelinho):** Boa. Até eu falar, Luiz, a a Ingridtinha sugerido até de te perguntado sobre grupo, né? Eu acho que vale a gente criar um grupo mesmo Slack, né, para facilitar a comunicação, né, até coisas assínas,

**Luiz Morais:** Boa,

**Marcelo Rodrigues (Marcelinho):** né?

**Luiz Morais:** boa. Perfeito, perfeito. Depois a gente vamos revisar as configurações aqui para facilitar para pessoa poder gravar, pegar a gravação, já pegar automático para ficar bem tranquilo. A ideia é que essa calja aberta assim para quem trouxer eh quem puder compartilhar de qualquer squad.

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** Então, valeu, pessoal.

**Mateus Alcova:** Valeu, galera.

**Gustavo Bertolino:** Valeu.

**Mateus Alcova:** Boa sexta.

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Gustavo Bertolino:** Parabéns,

**Marcelo Rodrigues (Marcelinho):** Até mais,

**Gustavo Bertolino:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** hein?

**Mateus Alcova:** Parabéns,

**Ingrid Rosselis:** Valeu.

**Luiz Morais:** Valeu,

**Ingrid Rosselis:** Bom outro.

**Mateus Alcova:** Marcelinho.

**Gustavo Bertolino:** Obrigado por ter aí.

**Luiz Morais:** pessoal. Valeu, Marcelinho,

**Mateus Alcova:** Top.

**Renato Rodrigo Chinaglia:** Boa sexta.

**Marcelo Rodrigues (Marcelinho):** Obrigado.

**Luiz Morais:** parabéns. Tchau.

**Mateus Alcova:** Parabéns, cara. Falou.

  
  

### **A transcrição foi encerrada após 00:58:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
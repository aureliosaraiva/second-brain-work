# **ð Observações**  

 jul. 6, 2026

## **Fluxo técnico débitos veiculares**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [Fluxo técnico débitos veiculares](https://calendar.google.com/calendar/event?eid=MmxzZWs3N3RlYWNldXV0aGl0cDRsNTNvZWYgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?usp=drive_web&tab=t.x1hql6q6crd0) 

  
  

### **Resumo**

Revisão do projeto de débitos veiculares e adoção de fluxo simplificado via API para garantir prazos.  
  
**Atrasos e nova estratégia**  
O projeto de débitos veiculares foi adiado para o dia 13 devido a complexidades técnicas. A equipe adotou uma versão inicial simplificada via Portal de Operações para viabilizar entregas.  
  
**Arquitetura e fluxo técnico**  
Decidiu-se consultar débitos diretamente via API, contornando o sistema Crivo para evitar instabilidade técnica. Os dados serão armazenados em Assets e consumidos pela aplicação.  
  
**Evolução e regras negociais**  
Regras de negócio foram definidas para implementação direta, sem passar por motores de política. A solução final evoluirá para automação total na segunda versão do produto.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Criar Protótipo: Desenvolver um rascunho de design para a nova aba de débitos no portal de operações.
  - \[Tatiana Nogueira\] Alinhar Design: Apresentar a proposta da interface de débitos para a equipe de design.
  - \[Eduardo Costa\] Desenhar Solução: Elaborar o documento de desenho técnico detalhando a implementação da versão 1 e a evolução futura.
  - \[Tatiana Nogueira\] Alinhar Orquestração: Combinar com a equipe de orquestração a implementação do front end para a nova aba de débitos.
  - \[Tatiana Nogueira\] Alinhar Motores: Discutir a solução técnica com a equipe de motores para garantir o alinhamento das prioridades.
  - \[Eduardo Costa\] Revisar endpoints: Avaliar os caminhos de assets para assegurar a integridade do retorno dos dados.
  - \[Eduardo Costa\] Documentar endpoints: Elaborar página no Confluence descrevendo o funcionamento atual e as perspectivas futuras dos processos.
  - \[Filipe Zonatto Gusson\] Solicitar regras: Pedir a Tati o documento contendo as normas para a inserção de dados na L Application.
  - \[Filipe Zonatto Gusson\] Orientar Valéria: Mapear as tarefas necessárias e alinhar com a colaboradora o fluxo de trabalho a ser executado.

  
  

### **Detalhes**

  - **Contextualização e atraso no projeto de débitos veiculares**: Tatiana Nogueira introduz o status do projeto de débitos veiculares, reconhecendo que a equipe enfrentou atrasos devido a ausências e complexidades técnicas. A data de entrega inicial, prevista para o dia 6, foi adiada para o dia 13, sendo necessária a definição de um novo fluxo de trabalho para viabilizar a implementação ([00:03:03](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.89da8wj4l3lp)).
  - **Proposta da solução V1 (Portal de Operações)**: Para contornar a necessidade de uma integração imediata e complexa com a política, Tatiana Nogueira propõe uma versão inicial (V1) onde o time de formalização atuará via "Portal de Operações". Nesse fluxo, a política indicará os débitos, mas o analista de formalização realizará as consultas específicas e validações necessárias antes da quitação, descentralizando a complexidade técnica ([00:05:09](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.xyho5th555s0)).
  - **Desafios técnicos com o sistema "Crivo"**: Aurelio Saraiva e Eduardo Costa discutem as limitações do "Crivo", alertando que a mistura de coleta de dados com a tomada de decisão da política gera instabilidade e dificuldades na estruturação dos dados retornados. Eles destacam o risco de sobrecarregar a política com 89 possibilidades de outputs, o que pode inviabilizar a integração técnica ([00:08:50](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.e4fjdqk009s)).
  - **Decisão estratégica para a implementação**: A equipe decide, por consenso, que o caminho mais rápido para cumprir o prazo é realizar a consulta dos débitos diretamente via API, contornando o "Crivo" na primeira versão. Os dados serão armazenados em "Assets" e disponibilizados para o time de formalização, permitindo uma entrega mais ágil e menos dependente de ajustes contratuais complexos ([00:11:11](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.9vaa1vf2g74g)) ([00:18:07](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.f353kzhf4phb)).
  - **Regras de negócio específicas para quitação**: Tatiana Nogueira apresenta as regras de negócio que precisam ser codificadas, incluindo tratamentos distintos para estados como Rio Grande do Norte e Mato Grosso do Sul, além de critérios para dívidas vencidas e a vencer. O time concorda que essas definições não precisam, necessariamente, passar pela política de motores neste momento, podendo ser implementadas diretamente no fluxo de desenvolvimento ([00:16:55](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.l0a0ozqt9r7l)).
  - **Manutenção do fluxo de trabalho do time de BSP**: Em relação ao time de BSP (Banking Service Provider), discute-se que o processo de pagamento permanecerá estruturalmente similar ao atual, sem mudanças drásticas no modelo de pagamento. A principal alteração é que a equipe passará a consultar a nova aba de débitos no "Portal de Operações" em vez de depender de comentários na linha do tempo, garantindo que eles tenham visibilidade dos débitos a serem quitados ([00:21:16](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.6utcnohyuowa)) ([00:24:54](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.t7fwun9izy5q)).
  - **Distribuição de tarefas de design e arquitetura**: Aurelio Saraiva e Eduardo Costa assumem a responsabilidade de desenhar o fluxo técnico e os rabiscos de design para o "Portal de Operações". Eles simplificarão a interface utilizando o padrão existente para evitar envolvimento excessivo de outras áreas neste momento, enquanto Tatiana Nogueira alinhará a parte do front-end com o time de orquestração ([00:26:35](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.r3u8tp3hdbqd)) ([00:29:27](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.afolrpiocu3d)).
  - **Alinhamento técnico sobre "Assets" e APIs**: Eduardo Costa e Filipe Zonatto Gusson esclarecem a utilização dos "Assets" na versão V1. Eles confirmam que o fluxo envolverá a consulta às APIs pelo "Asset", com a gravação desses dados de forma que a aplicação (LAP) possa consumi-los posteriormente. Também abordam a necessidade de garantir que o CPF do titular do veículo seja passado corretamente na chamada da API, utilizando os fluxos de criação de campanha já existentes ([00:31:46](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.ifvm9346718v)) ([00:36:45](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.x1stk8255u7y)).
  - **Tratamento de exceções (Greyzone)**: Filipe Zonatto Gusson propõe que, caso os débitos sejam a única causa para uma proposta cair em "Greyzone" na política, o sistema deve aprovar automaticamente, mascarando esse status. Isso evita reprovações desnecessárias enquanto o time evolui a solução técnica de integração, mantendo a operação fluida ([00:38:05](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.dh5gpdirn3oe)).
  - **Visão para a evolução futura (V2)**: O time conclui que a solução de curto prazo é manual/semi-manual para garantir a entrega. A evolução (V2) consistirá em automatizar completamente a decisão sobre quais débitos devem ser quitados dentro da política, reduzindo a necessidade de intervenção do time de formalização e consolidando o fluxo para ser totalmente sistêmico e automático ([00:19:31](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.1oaewrk7znoz)) ([00:24:54](https://docs.google.com/document/d/1HhqEyhDLy7iwqPeEfYagwxWWMDRsAtFXwdcRr1ng4Dg/edit?ouid=108913238464406425154#heading=h.t7fwun9izy5q)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eJMj2U1Kqxe21Z0Cotz0DxITOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **Fluxo técnico débitos veiculares - Transcrição**

### **00:00:48**

  

**Eduardo Costa:** E aí, tudo

**Aurelio Saraiva:** E aí,

**Eduardo Costa:** bem?

**Aurelio Saraiva:** tudo bom? Bom de férias. Como é que foi aí?

**Eduardo Costa:** Foi bom. Eh, eu ia,

**Aurelio Saraiva:** Passim,

**Eduardo Costa:** o primeiro plano era passar as duas semanas na Itália, vários lugares, mas depois eu mudei. Aí eu acabei passando por outros países, mas acho que a pior parte foi o calor, porque tava horrível o calor demais.

**Aurelio Saraiva:** tá passando pela onda de calor agora. Aí essa semana começou uma nova. A temperatura média aqui amanhã vai estar 37º.

**Eduardo Costa:** É.

**Tatiana Nogueira:** Hum. Meu Deus, faz tempo que eu não passo por isso.

**Aurelio Saraiva:** A média é pior que a hora que algum lugar

**Tatiana Nogueira:** A média. Nossa, verdade, né?

**Aurelio Saraiva:** da alguns pontos da cidade vai est significa que vai estar

**Eduardo Costa:** E

**Aurelio Saraiva:** 45º.

**Eduardo Costa:** mas parece que o 30º na Europa não é o 30º, pelo menos aqui em São Paulo, sabe? É pior já. Então,

**Aurelio Saraiva:** Sim.

**Eduardo Costa:** esses 35, 36, nossa, é terrível, meu.

  
  

### **00:01:55**

  

**Eduardo Costa:** Tipo,

**Aurelio Saraiva:** Cara, é quase a mesma temperatura do

**Eduardo Costa:** você vai,

**Aurelio Saraiva:** Dubai.

**Eduardo Costa:** é, tipo, você vai ir de férias para aproveitar assim, você não consegue. No máximo usa a metade do dia só, porque o resto não tem como assim, é muito

**Aurelio Saraiva:** É, eu fico, eu fico só pensando,

**Eduardo Costa:** quente.

**Aurelio Saraiva:** ah, cara, tem gente que vem tira férias para ir para Sevilha no verão, ou às vezes a pessoa vai paraa Granada, né? Isso é um ponto turístico bem forte na Espanha, né, cara?

**Eduardo Costa:** Mhm.

**Aurelio Saraiva:** O pessoal não sabe o que estão fazendo. Tipo, Sevilha é um pior, eh um dos piores lugares no verão para ir em termo de calor, né? Você não consegue sair na rua.

**Tatiana Nogueira:** Dá só mais um minutinho para ver se o pessoal entra, senão vai começando a gente. E ótimo que o Edu chegou aqui e Edu tava falando, comecei a colocar o Aurélio mais aqui para apoiar a gente. O Aurélio também tava meio de férias ali, né, né? Eu quero saber como é que faz para tirar essas férias aí, Auréli. Você me explica, é só trabalhar muito, né?

  
  

### **00:03:03**

  

**Aurelio Saraiva:** Só trabalha bastante.

**Tatiana Nogueira:** Eh, isso. Eh, e aí do esse, não sei se antes de você sair de férias, a gente já tinha começado a falar desse tema de de débitos veiculares. A partir da experiência do cliente tá tranquilo ali da gente incluir na no componente de de resumo, né? Tudo bem que não tá no melhor formato, mas vamos nascer assim. O que tá pegando agora é o fluxo para pagamento desses débitos. E aí acho que a gente já teve, sei lá, uns cinco papos pelo menos. E a cada papo muda ali o que a gente vai fazer, surge alguma coisa de formalização ou surgi alguma coisa técnica. E aí eu envolvi o Auréliia no final da semana passada, tá? Então acho que a gente acabou patinando um pouco nesse nesse tema em relação à parte técnica, porque você estava de férias, o Aurélio também não conseguiu dar o suporte, Marcelo tava muito focado ali no em todas as telas e tal. Eh, e aí eu não consegui com o Ivã com o Rodrigo evoluir. O Rodrigo ficou muito focado na parte de políticas ali também. Então, eh, fora os outros temas dele, acho que o Ivan também muito focado no 30 40. Então, enfim,

  
  

### **00:04:05**

  

**Filipe Zonatto Gusson:** Оп.

**Tatiana Nogueira:** demos uma patinada aqui nesse tema. Eh, mas agora com o direcionamento da Aurélio e você estando aqui também para direcionar a gente, acho que a gente consegue fechar eh e sair do outro lado aí para te trazer pra mesma página também. que que é, eu vou colocar um slide aqui. Hoje cedo, eh, a gente teve um papo para para eu compartilhar ali um caminho que a gente tinha definido para não ter a atuação do time de formalização, eh, que era esse aqui. Deixa eu ver. Não, deixa eu ver. Já até me perdi. Acho que era esse aqui, tá? Mas nem vou, nem se apega muito nele, é só para você pegar o histórico, tá? Então a gente fala: "Ah, vamos tirar o time de formalização da jogada aqui de pagamento de débitos, eh, paraa própria política cuspir quais são os débitos que tem que ser quitados, fazer consulta de regras específicas e isso já apareceu." ser no banquinho. Aí o Aurélio, né, falando, deu um passo para trás, falou: "Não, não, não, banquinho é uma coisa, home usa, então não faz sentido a gente começar a mexer em banquinho." E aí,

  
  

### **00:05:09**

  

**Tatiana Nogueira:** o que que a gente evoluiu aqui já eh para destravar, né? Começa que a gente tinha a data do dia 6 para subir top com o CCB mãe, já escorregamos essas essa data. Então, estamos com uma nova data do dia 13, a princípio, tá, Eduardo? Mas a gente tá ainda fechando o que que tem de aberto aqui com o time, que foi o que eu mandei agora a pouco lá na no canal. E tem as dependências de motores, mas pra gente impactar menos, que que a gente falou? Então vamos num mais simples, vamos continuar tendo time de formalização, atuando e em paralelo a gente evolui para ter automações. Então aí eh eh Aurélio Zonato aqui até do nosso papo de hoje cedo, eu desenhei isso aqui, eh que é basicamente o fluxois, mas tendo a política junto. Então o analista de formalização, ele vai ter uma tarefa no portal de operações. Então isso aqui combinei com o Renan da gente puxar pelo time de orquestração essa tarefa. Eh, o analista de formalização recebendo essa tarefa, ele só vai validar o que veio da política, porque a política vai falar: "Ó, tem esse esse esse débito aqui vencido, mas ele não vai fazer as consultas ainda da dos casos específicos. Quem vai fazer isso é o analista de formalização." E aí eu coloquei aqui,

  
  

### **00:06:24**

  

**Tatiana Nogueira:** Aurélio, não sei se é isso mesmo, de inisso da política, a gente armazenar os dados de débitos em user. Não sei se é isso, tá? Depois você me corrige qualquer coisa. E aí depois a gente evolui para uma V2 para ter uma automação da política também fazendo essas consultas específicas, tendo esses débitos ali que parte vem da política, parte vem de uma consulta pelo time de formalização, eh, ele vai nessa, a gente vai criar uma aba no portal de operações para ele determinar esses débitos. vai vão subir lá da política, né, esses débitos, mas lá o analista de formalização termina de fazer a análise eh e deixa discriminado discriminado lá. Então tem que quitar esse esse esse débito. E o time de BSP, o que continua fazendo a quitação, continua recebendo da mesma forma do banquinho lá o valor somado. A diferença é que ele passa a obter os débitos listados no portal de operações, então tem que ter permissionamento para eles também lá no portal. e eles seguem o fluxo de quitação que é hoje. Isso pra gente conseguir ser mais rápido. Então aí, Zonato, Edu, eu só preciso entender ali eh do que que foi feito, né? Eh, se algo é reaproveitável ou se tem que mudar alguma coisa.

  
  

### **00:07:37**

  

**Tatiana Nogueira:** Lembrando que débitos é tanto para top quanto para first low. Fala aí.

**Eduardo Costa:** Eh, por que que a gente precisa do analista de formalização? A gente não pode ter essa regra de quais são os débitos que tem que ser considerados em sistema para não depender de um trabalho manual, de portal de operações para ser tudo automático?

**Tatiana Nogueira:** Essa é a ideia que daí até fiz aqui que é tipo a política informando no portal de operações dos débitos já com esses casos específicos, consultas específicas. Então, te respondendo, o analista de formalização existe hoje para fazer a consulta, essas consultas específicas, que é tipo Rio Grande do Norte é assim, Mato Grosso do Sul é assado, tá? E são regras que podem estar na política que a gente já validou com o time de motores, mas pelo que a gente conversou hoje cedo, eh, teria um esforço maior aqui dessa integração da política direto com ele, tomar uma decisão, entendeu? Por isso que eu entendi. Aurélio e Zonato me corrijam. E aí por isso que a gente falou, não, vamos fazer uma V1 deixando do jeito que eh do jeito que tá. E aí em paralelo, tipo julho ainda, a gente evolui para essa solução que você comentou, tá? que daí tirando a formalização, quer

  
  

### **00:08:50**

  

**Aurelio Saraiva:** É o ponto também outra que gerou uma complicação aqui, foi que a gente começou a misturar ar eh política de decisão, né, sobre o que que deveria ser pago, eh, e coleta de dados, sabe? A gente misturou, né? Basicamente a gente tava utilizando que a coleta de dado seria um retorno da política e eu ia armazenar isso aí em ces, né? Ou seja, né? Só que aí é o próprio crio ele vai retornar uma um monte de estrutura em flat, né? Não vai retornar um objeto, né? Aí quando eu retornar 10 dívidas ali, eu vou ter vou ter isso como estruturado dentro do da política. Então a gente tem um outro problema aí que é eh a gente misturou um pouco aí a decisão com com coleta de dados, né? O que qualquer estabilidade no retorno da política quebra a integração, né?

**Eduardo Costa:** Eh, tem uma coisa que o time lá de Alto Fim tá fazendo, né, que é eles implementaram integração com as API direto fora do criel, porque eles vão usar dessa forma e eles vão pagar por fora, tudo por fora também. Será que poderia ser um caminho a gente consultar os débitos direto com a Zapei?

  
  

### **00:10:16**

  

**Eduardo Costa:** E se o cribo precisar consultar, ele consulta aqui depois, porque pelo que vocês falaram, o único problema tá sendo o crivo. Ah, o problema é porque o crio tem dificuldade na hora de retornar os valores, é isso, aquilo. Então é aí, é aí onde tá o

**Tatiana Nogueira:** É, esquecemos de falar cereja do bolo,

**Eduardo Costa:** problema.

**Tatiana Nogueira:** porque daí foi um ponto que a ficou preocupado,

**Aurelio Saraiva:** M.

**Tatiana Nogueira:** que ele vai explicar melhor que eu, que a os outputs que surgiram dessa política são 89 possibilidades. E aí o Aurélio falou: "Putz, vai dar m\*\*\*\* isso em algum momento". Então, não sei, Auréli, se essa sugestão melhoraria

**Aurelio Saraiva:** Uhum. É, tem, a gente tem tem duas alternativas, tá?

**Eduardo Costa:** O

**Aurelio Saraiva:** Eu acho que essa daí que você citou, Edu, assim, eh, eu não tinha considerado, tá? Mas eu acho que assim, deveria consultar os API diretamente, tá? Sem passar pela criva, tá? Este é um ponto aí. Aí agora a gente precisa tomar uma decisão de quais são as eh quais deveriam ser paga, quais não deveriam.

  
  

### **00:11:11**

  

**Aurelio Saraiva:** Isso a gente poderia ainda tá talvez estar numa política, né? E aí tinha a na primeira opção que eu tinha dado era que no mínimo a política eh no mínimo não, no máximo a política retornaria só o ID da dívida, sabe? O ID lá da dívida na API, né? Para poder determinar ali no em asset, né? O que que a gente vai pagar, o que que não vai pagar. Ou seja, eu não tô usando, né, a política para alimentar assets, né, com todos os dados de de débito, né, ou seja, eu bato na Zapi, bato na crio, né, e o crio me devolve, tá? Mas aí tem um outro cenário aí que você trouxe agora, a gente bate em asset, asset consulta todas as dívidas, né? E aí agora o crivo, né? Eh, consulta AC para saber o que que ele deveria pagar, o que não deveria pagar, né? Poderia ser um caminho mais interessante aí pra gente deixar isso um pouco mais flexível, né?

**Tatiana Nogueira:** Bom, e aí esse papo é justamente para vocês ajudarem, vocês três aí ajudarem a definir essa parte técnica, tá? Eh, tem esse desenho e tem esse que é já automatizado.

  
  

### **00:12:10**

  

**Aurelio Saraiva:** Угу.

**Tatiana Nogueira:** E a gente tem uma data ali do dia 13 a princípio. Eh, e aí assim, o que eu queria chegar em você, com vocês é, às vezes vocês vão falar: "Não, K, já vamos direto para esse que já, né, em uma semana a gente consegue colocar isso de pé". Eu até acho melhor, tá? Porque daí eu não tenho esforço de desenvolvimento de de portal de operações na minha. Ah, não, vai ter sim para, né, pelo menos ter o lugar discriminando, mas seria, não teria o esforço de criar a tarefa aqui, né? Então é isso. O que que vocês entendem que é o escopo ideal ali de desses débitos eh eh serem definidos ali, os que precisam ser quitados e quem precisa fazer o quê do que foi feito aqui pelo Zonato, o que é aproveitável, o que que tem que recalcular a rota? Yeah.

**Eduardo Costa:** esse fluxo de você ir em asset pedir para ele consultar os débitos na ZAPI e ele gravar, isso tá uns 80% feito, que era o que eu tava fazendo junto com o time de Alto Fim de sair de férias, eles pararam um pouco com isso. Então, tem que só terminar um pedaço e terminar os testes.

  
  

### **00:13:21**

  

**Eduardo Costa:** Eh, eu acho que essa parte não seria difícil de fazer. O que eu fico preocupado é como é que o CRIO vai acessar esses dados, porque aí envolve envolve driver, envolve criar estrutura nova, abrir ticket para Transunion, que é a conversa de sempre. E não sei se a gente conseguiria fazer isso em uma semana, essa parte do crivo, a parte de ir na ZAPI, ter acesso, eu acho que a gente consegue, né? Então, a ZAPI ela retornaria todos os débitos. Aí já tem um trabalho ali, tanto no nosso conector com as API quanto em asset, que ele identifica os tipos, os cara categorizas, o que que é PVA, o que que não é, etc, etc. Aí faltaria essa parte do crio e também de escolha de quais desses débitos a gente iria considerar para somar nos valores para mandar para BSP. Então a gente reduz um pouco a questão do crio, mas eu ainda fico preocupado na parte do cri em si. Eu, se, se a gente quiser ter um uma entrega mais rápida, eh, eu acho que o mais rápido é não ter no crio. Só que aí acho que não é o que a gente o direcionamento que a gente quer seguir. Então, inclusive a decisão sobre quais débitos teriam que que seguir, isso ficaria fora da política, talvez.

  
  

### **00:14:35**

  

**Eduardo Costa:** Não sei. Eu acho que seria o jeito mais rápido para não depender definir drivers algum contrato em algo assim, sabe? M.

**Aurelio Saraiva:** É,

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** me parece que rapidinho, tá? Assim, me parece que as regras são simples, assim, não sei por que a gente precisa passar também pela política, sabe? A gente tem uma data de vencimento que é fixa, a gente tem alguns estados ali com algumas regras específicas e poderia ser codada, né?

**Tatiana Nogueira:** É, o que ia perguntar e tá um pouco relacionado a isso, assim, o quanto que a gente precisa do time de motores aqui para definir algo, sabe? Porque assim, eh, nesse ponto eu fiquei na dúvida, eles que tinham que ter falado isso pra gente antes de tipo, cara, não faz sentido uma política ou a gente pode determinar isso para eles, porque daí a gente define aqui e, enfim, segue o que for melhor do ponto de vista de arquitetura.

**Aurelio Saraiva:** É,

**Tatiana Nogueira:** M.

**Aurelio Saraiva:** é. Às vezes é melhor a gente definir para eles,

**Filipe Zonatto Gusson:** Yeah.

**Aurelio Saraiva:** tá? Porque se perguntar pro time de motores ali, eles querem sempre colocar tudo lá dentro lá, tá?

  
  

### **00:15:30**

  

**Aurelio Saraiva:** Eles vão colocar que o cri deveria até fazer o café pra gente.

**Filipe Zonatto Gusson:** É uma possibilidade eh é começar fazendo isso no deixar essas regras de definição do que tem que ser pago ou não em autoequity lo, né, que é a aplicação que já tecnicamente vai em assets buscar os dados, né? Quer dizer, hoje buscar não, né? Ele pede para desbuscar, inserir no na própria base e retornar o que encontrou, né? No caso parte da da análise. Mas então a poderia simplesmente buscar de assets todos os débitos que assets encontrou e ter a regra de definição do que deve ir para LAP, né? Que é o que vai ser bordado em contracts e auts, né? E a gente pode fazer essa implementação eh genérica o suficiente para, sei lá, a gente decidiu que essa definição de IDs vai ficar que vai ser pago ou não vai ficar no na no crivo. A gente pode mudar a regra de definição, né? Ao invés de ter as regras que estão rodadas em autocones, ter eh pegar o que o livro decidiu ou não, né?

**Aurelio Saraiva:** A gente sabe exatamente quais são as regras no

  
  

### **00:16:55**

  

**Tatiana Nogueira:** Eu tenho aqui.

**Aurelio Saraiva:** detalhe.

**Tatiana Nogueira:** Pera aí. Foi. Eu mandei até em algum canal, mas deixa eu ver se foi o Dal que me mandou. São essas aqui, ó. As específicas você tá falando, né? São essas aqui,

**Aurelio Saraiva:** Isso é que é tudo tudo é consulta na na na própria SAP,

**Tatiana Nogueira:** ó.

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** É, ó, débitos vencidos incluir obrigatoriamente para pagamento, considerando débitos do ano atual e de anos anteriores, como multa, taxa e outras obrigações de Detrã,

**Aurelio Saraiva:** Угу.

**Tatiana Nogueira:** exceto dívida ativa que segue regra própria. Débitos a vencer, não incluir, exceto nas regras específicas de Rio Grande do Norte, quando IQ externo e Mato Grosso do Sul. Daí é são essas regras aqui. Rio Grande do Norte incluir débitos vencidos e a vencer. E quando for que externo e Mato Grosso do Sul incluir débitos vencidos e a vencer com pagamento via boleto. Aí PVA 2026 incluir quando a última parcela estiver vencida. IPVA vencido, solicitar pagamento do valor total à vista. Eh, licenciamento vencido incluir e date dívida ativa incluir somente quando relacionada à garantia.

  
  

### **00:18:07**

  

**Tatiana Nogueira:** não pagarem de K. É isso. E aí,

**Eduardo Costa:** M.

**Tatiana Nogueira:** pelo que entendi com o time de motores, assim, aí eu até coloquei aqui como eh como uma dúvida se é a parte, cadê política de débitos veiculares V1 sem consultas específicas. Daí eu coloquei como concluída mais uma interrogação, porque eu entendi que ele já tem os drivers, Edu, já tem tudo, porque é dentro da política de contratos que eles estão fazendo eh uma perninha para colocar essas regras de débitos vencidos e tal. E aí, então, eu entendo que essa parte tá pronta, mas o que eles estavam acrescentando agora era eh determinar aquele PDF lá que eu mostrei para vocês, aquelas regras, para aí tomar a decisão, a política tomar a decisão de quais débitos devem ser quitados ou não. Mas aí, gente, eu fiquei então um pouco na dúvida, qual o caminho que vocês acham legal seguir? Eh, se tem algum caminho um e dois ou é só um caminho só, só pra gente definir aqui e alinhar próximos passos.

**Eduardo Costa:** Eu acho que o caminho mais rápido pra gente não inviabilizar a data de entrega é fazer por fora do crio. E aí se for por fora do crio, o crio nem precisaria consultar débito nem nada, ficaria tudo por fora.

  
  

### **00:19:31**

  

**Eduardo Costa:** ou ele consulta e simplesmente ele, bom, não sei.

**Tatiana Nogueira:** É que pode ser uma V2.

**Eduardo Costa:** Eh, vai,

**Tatiana Nogueira:** A V1 é a gente não usar crio e a V2 é eles continuam que estão fazendo,

**Eduardo Costa:** é, é isso, isso.

**Tatiana Nogueira:** mas com calma, né? Ah.

**Eduardo Costa:** É, porque o certo seria assim, a gente pode consultar por fora, aí a gente disponibiliza os débitos para eles acessarem depois, aí eles tomam a decisão do que vai ser pago, sei lá, eles vão dar o indicativo. Mas na primeira versão a gente ficaria

**Tatiana Nogueira:** vai ter o time de formalização, né? Então, a gente só vai colocar lá no portal de operações pegando por fora e aí o time de formalização que fala qual que

**Eduardo Costa:** é

**Aurelio Saraiva:** Uhum.

**Tatiana Nogueira:** quita ou

**Aurelio Saraiva:** Então,

**Tatiana Nogueira:** não.

**Aurelio Saraiva:** mas aí talvez não precisa tinha formalização.

**Eduardo Costa:** eu acho que é não deveria precisar de formalização escolher isso. Eu acho que o o futuro é ser

**Tatiana Nogueira:** Não. Sim, eu concordo.

**Eduardo Costa:** automático,

**Tatiana Nogueira:** Mas para essa solução que vocês estão falando de não depender do cribo, eh, já viria meio que uma decisão? Já não precisaria do time de formalização para olhar?

  
  

### **00:20:27**

  

**Eduardo Costa:** não.

**Tatiana Nogueira:** Já viria falando quais que tá?

**Eduardo Costa:** A gente é a gente colocaria aquelas regras do PDF em algum sistema.

**Tatiana Nogueira:** Tá?

**Eduardo Costa:** Vai vai ficar no

**Tatiana Nogueira:** E e as outras lá também diz eh vencidas e a vencer.

**Eduardo Costa:** código.

**Tatiana Nogueira:** Acho que tem algumas outras regrinhas que não são regras específicas, preciso ter ter certeza lá, tá?

**Eduardo Costa:** Sim.

**Tatiana Nogueira:** Tá bom. Então daí a gente conseguiria colocar no portal de operações já quais são as dívidas a ser quitadas só pro time de BSP consultar e lá e que tá que daí é mais ou menos esse caminho aqui. Só que não dependendo da

**Eduardo Costa:** Assim, se a gente quiser o mais rápido,

**Tatiana Nogueira:** política.

**Eduardo Costa:** hoje o time lá de BSP, eles fazem uma consulta novamente para quitar, né? Eles não, eles não têm o valor pronto. Se a gente quer o mais rápido, a gente não tem esse processo. Agora,

**Aurelio Saraiva:** Isso. A gente vai,

**Eduardo Costa:** se a gente quiser,

**Aurelio Saraiva:** a gente vai manter esse processo, tá?

**Tatiana Nogueira:** É o do MP.

**Aurelio Saraiva:** Eu o pagamento,

**Tatiana Nogueira:** A gente vai mantar,

**Eduardo Costa:** tá?

**Tatiana Nogueira:** vai manter.

  
  

### **00:21:16**

  

**Eduardo Costa:** Tá.

**Tatiana Nogueira:** Mas eu

**Aurelio Saraiva:** o pagamento vai continuar,

**Eduardo Costa:** Não, mas eu digo, a gente não vai dizer para ele o valor,

**Tatiana Nogueira:** isso.

**Aurelio Saraiva:** tá?

**Eduardo Costa:** o que que tem que ser pago, eles vão fazer o que tem hoje, né? Eles vão consultar tudo de novo.

**Tatiana Nogueira:** Então, entendi que hoje eles pegam esses valores no MDO,

**Eduardo Costa:** Ja.

**Tatiana Nogueira:** eh, mediante ao que o time de formalização coloca na linha do tempo.

**Aurelio Saraiva:** Eh, não, mais ou menos, tá? Não, não é que eles pegam o valor ali, tá? Eh,

**Tatiana Nogueira:** M.

**Aurelio Saraiva:** quando chega lá para pagar o débito, ah, a analista lá que faz, a pessoa que faz o pagamento da da dívida, né, ela pega a placa, pega o CPF, tá? Ela não olha o MMDO, tá? Ela pega a placa, CPF, vai nas API e lista todas as dívidas do cliente, tá? E aí é o padrão, ela já sabe geralmente o que que precisa ser pego, tá? excet, por exemplo, alguns cenários, por exemplo, a Rio Grande do Norte.

  
  

### **00:22:06**

  

**Aurelio Saraiva:** Quando chega Rio Grande do Norte, ela não tem certeza do que que elas deveriam pagar. Aí o que que ela faz? Aí ela vai lá na linha do tempo, vê o que tá escrito. E aí, dependendo do que tá escrito ali, ela replica ali no processo, tá? Então assim, por padrão, ela vai lá nas AP e aí ela seleciona todas as gíves ali assim, simplesmente manda pagar. Ela pega o valor que deu ali, tá? Ela não pega o valor do MDO, tá? Ela pega o valor que deu lanzap e coloca dentro do formulário lá da BSP, né, que é saldo pago de dívida, né, que isso vai subtrair do valor do a ser desembolsado pelo cliente,

**Tatiana Nogueira:** Auréliia, mas se for isso, então eu vou voltar com o Guilherme,

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** que é o gerente lá que que cuida tanto de formalização quanto BSP, porque daí assim a gente não precisa fazer nada porque eh a o débito já vai chegar lá via eh via política que nem ele nem precisaria. Eu tô entendendo isso porque se ele consultar na Zapay já vai, tipo, já vai tá linkado com o banquinho, o banquinho já vai ser informado lá que tem débitos, vai tá somado.

  
  

### **00:23:10**

  

**Tatiana Nogueira:** Ele vai lá e faz a consulta que acabou, não precisa fazer nada.

**Aurelio Saraiva:** Atenção, mas é que ela não, ela não faz isso,

**Filipe Zonatto Gusson:** Mas é que ele faz um não,

**Aurelio Saraiva:** né?

**Filipe Zonatto Gusson:** eles eles fazem uma conferência,

**Aurelio Saraiva:** Pode falar.

**Tatiana Nogueira:** Hum.

**Filipe Zonatto Gusson:** né? Eles eles buscam na linha do tempo o que o formal BSP, o analista de BSP busca o que o analista de formalização ã consultou na

**Tatiana Nogueira:** Dos casos específicos, né?

**Filipe Zonatto Gusson:** Zap, né? Ele de formalização vai lá, pega, põe, ó, tem que pagar esse, esse esse débito, né? DSP, vai lá, olha, tá? esse esse débito,

**Tatiana Nogueira:** O

**Filipe Zonatto Gusson:** consulta AP de novo, né,

**Tatiana Nogueira:** anal.

**Filipe Zonatto Gusson:** e seleciona aqueles débitos que a analista de formalização ã comentou, né? Eu acho que faz,

**Tatiana Nogueira:** É, mas são pros casos

**Filipe Zonatto Gusson:** eles fazem alguma verificação a mais e se mudou o valor,

**Tatiana Nogueira:** específicos.

**Filipe Zonatto Gusson:** eles alteram o valor em BSP, né?

  
  

### **00:23:57**

  

**Tatiana Nogueira:** Isso.

**Filipe Zonatto Gusson:** Mas eles

**Tatiana Nogueira:** Mas são só dos casos específicos.

**Filipe Zonatto Gusson:** usam

**Tatiana Nogueira:** O analista de BSP consegue descartar um

**Filipe Zonatto Gusson:** tá ali de não,

**Tatiana Nogueira:** lead?

**Filipe Zonatto Gusson:** né? Porque já o cara já, quer dizer, eles conseguem não, eles podem não aprovar o o crédito,

**Tatiana Nogueira:** Então eu começaria assim,

**Filipe Zonatto Gusson:** né?

**Tatiana Nogueira:** eh eh esses casos que BSP não conseguir olhar, ele vai recusar, daí vai entrar no nosso descarte, vai entrar no callback e aí em paralelo a gente desenha a solução ideal.

**Aurelio Saraiva:** Então, então, mas que mas ainda a gente precisa, tá? Tá, porque assim, a, a gente ainda precisa consultar as dívidas, tá? A gente deveria rodar essas regras. E aí é, eu vou pegar essas dívidas e vou copiar elas para copiar, não, vou criar uma referência delas para long proposta. Ou seja, o cliente pode ter às vezes, vamos supor, 20 dívidas, mas eu só vou pagar cinco. Eu tenho que pegar essas cinco, que são importantes do processo, e vou ter que sinalizar ela na proposta, tá?

  
  

### **00:24:54**

  

**Aurelio Saraiva:** Isso aí a gente precisa ainda. E a gente cria uma aba, né,

**Tatiana Nogueira:** no portal de operações.

**Aurelio Saraiva:** lá dentro do backoffice que o que a pessoa vai consultar,

**Tatiana Nogueira:** Tá bom.

**Aurelio Saraiva:** tá? Ou seja,

**Tatiana Nogueira:** Tá

**Aurelio Saraiva:** olha, eu tenho que pagar essas cinco díves aqui.

**Tatiana Nogueira:** bom.

**Aurelio Saraiva:** A analista de de BSP que vai fazer o pagamento, né, ela vai seguir o processo dela igual que tá fazendo hoje.

**Tatiana Nogueira:** Tá bom.

**Aurelio Saraiva:** A gente não vai mudar praticamente nada,

**Tatiana Nogueira:** Ah, beleza. Parecia que poderia ser mais simples ainda,

**Aurelio Saraiva:** tá? Isso poderia,

**Tatiana Nogueira:** mas tá bom.

**Aurelio Saraiva:** mas aí a gente deixa para uma segunda, uma segunda etapa. Uma vez que a gente tenha confiança sobre o processo de pagamento, se tá certo, aí a gente não precisa inclusive nem mais da desse processo manual. A gente poderia chamar as API automaticamente e fazer o pagamento, tá?

**Tatiana Nogueira:** Tá, tá

**Aurelio Saraiva:** Mas eu acho que a gente tem que ter essa etapa, porque como envolve dinheiro,

**Tatiana Nogueira:** assim,

**Aurelio Saraiva:** a gente precisa fazer um double check do do valor ainda, tá?

  
  

### **00:25:36**

  

**Tatiana Nogueira:** tá aí dou a solução.

**Aurelio Saraiva:** E aí em vez da pessoa, só finalizando aqui rapidinho, a em vez da pessoa consultar no MDO,

**Tatiana Nogueira:** Vai lá.

**Aurelio Saraiva:** ainda no tempo, ela vai consultar no backof, você vai saber,

**Tatiana Nogueira:** Sei,

**Aurelio Saraiva:** ó,

**Tatiana Nogueira:** sim.

**Aurelio Saraiva:** tá aqui as dívidas.

**Tatiana Nogueira:** Tá aí a solução do Edu. Então é quem que vai informar é uma automação, eh, que informações débitos, a API,

**Eduardo Costa:** O portal de operações hoje ele leu os dados da Low Application. Então,

**Tatiana Nogueira:** né?

**Eduardo Costa:** uma vez que a gente já vai inserir os débitos lá na L application, ele já conseguiria listar isso, exibir depois,

**Tatiana Nogueira:** Ah,

**Eduardo Costa:** né?

**Tatiana Nogueira:** tá bom. que daí é o que o Zanato já tava fazendo, você eato, na verdade. Tá, então posso colocar aqui LAP informações débitos a serem quitados já com casos específicos. Daí a gente só precisa de tudo e armazena dados em user ainda ou não?

**Aurelio Saraiva:** É, não é em user, tá? Na verdade em asset, né? E aí depois a gente referencia eles na L

  
  

### **00:26:35**

  

**Tatiana Nogueira:** Eu sempre falo errada, desculpa. Era,

**Aurelio Saraiva:** application.

**Tatiana Nogueira:** é que para mim é user assets, eu concedero os dois ems, tá? E aí, então isso aqui a gente faria aqui pela pela escruturação e reestruturação ou não os dois, né, o innerce, porque daí eu preciso criar o portal de operações ali o ambiente para eh esses dados serem consumidos. Daí eu tenho que alinhar com o time de orquestração. Vocês fazem a parte do back e a gente faz a parte do front aqui no portal de operações. É isso.

**Eduardo Costa:** É, hoje já existe uma tela da L application no portal de operações,

**Tatiana Nogueira:** Hum.

**Eduardo Costa:** seria só criar um uma aba nova de débitos, alguma coisa

**Tatiana Nogueira:** É sim. Eu vou ten um papo agora com a Érica lá de design,

**Eduardo Costa:** assim.

**Tatiana Nogueira:** né? a gente já faz um rabisco aqui e aí eu eh eu combino com o Renan de puxar essa parte de fronte pelo time de orquestração. É. Ou você acha que faz sentido fazer por aqui o combo todo, Edu, você usato.

**Eduardo Costa:** Se a gente conseguir ajuda é sempre melhor.

**Tatiana Nogueira:** Tá bom.

  
  

### **00:27:37**

  

**Tatiana Nogueira:** Então, deixa a orquestração, eu alinho

**Aurelio Saraiva:** É, mas assim, mas eu simplificaria, tá? Assim, eu acho que a gente não precisa da Érica aqui, tá? Envolver um monte de gente,

**Tatiana Nogueira:** aqui.

**Aurelio Saraiva:** gente, é pegar ali a lista e criar uma tabela assim, valor aí a da dívida e o nome da dívida, sabe? Eh, que é coisas básicas, sabe? Então a gente pode simplificar muito e aí sim.

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** Aí depois que tiver pronto aí a gente passa pra Érica lá. Érica, se você quiser dar uma melhorada aqui, né? Mas a gente segue o padrão que já existe lá,

**Tatiana Nogueira:** Tá bom.

**Aurelio Saraiva:** sabe?

**Tatiana Nogueira:** E você consegue, quem que vai fazer esse rabisco aí de design, então? Aurélio ou Edu?

**Aurelio Saraiva:** Posso posso puxar aí para acelerar também?

**Tatiana Nogueira:** Conclude, tá? Então, beleza. Então,

**Aurelio Saraiva:** Sim.

**Tatiana Nogueira:** você compartilha comigo depois, só para eu pegar um pentino com a Érica.

  
  

### **00:28:24**

  

**Tatiana Nogueira:** Eh, e aí com o time de motores, eh, que que eu preciso alinhar alguma coisa com eles, mudar alguma coisa?

**Aurelio Saraiva:** Muda que eles não vão precisar mais fazer

**Tatiana Nogueira:** É, então, mas para evolução precisa,

**Aurelio Saraiva:** política.

**Tatiana Nogueira:** certo?

**Filipe Zonatto Gusson:** É, se a gente quiser botar a definição dos débitos que vão ser pagos lá dentro, precisaria eles definirem quais os débitos pelo ID, né?

**Tatiana Nogueira:** É porque

**Filipe Zonatto Gusson:** Eles pegariam de eles teriam que pegar de assets, aplicar as regras na lista de assets e definir como

**Tatiana Nogueira:** é

**Filipe Zonatto Gusson:** output os IDs, né, os identificadores que devem que a gente deveria considerar ou não, né? Mas no início agora a gente vai fazer

**Tatiana Nogueira:** precisar de zero dependência deles. Eh, tá. Eu só queria uma ajuda de vocês aí, não sei quem que pode ajudar para desenhar,

**Filipe Zonatto Gusson:** А

**Tatiana Nogueira:** fazer o desenho técnico de como que ficou isso, tipo, ah, pro agora é isso,

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** sem dependência de política. Eh, a próxima é assim, com dependência de política, porque daí a gente manda mastigadinho lá.

  
  

### **00:29:27**

  

**Tatiana Nogueira:** Puxa, eu puxo um outro papo com o time de motores, eh, já mastigadinho. Amanhã até à tarde tem aquela agenda às 15 horas, que fica meio ruim pro Aurélio, mas acho que se estiver, se a gente conseguir alinhar com Aurélio antes, não, o Aurélio não precisaria participar. Eh, só pra gente deixar bem redondo, sabe? Então, tipo, ó,

**Aurelio Saraiva:** Eu

**Tatiana Nogueira:** essa a solução técnica ideal, é assim que a gente vai fazer e a evolução envolve motores, eh, é dessa forma, porque daí eu consigo alinhar até prioridades com eles, entendeu? Então essa reduziria um pouco a prioridade.

**Filipe Zonatto Gusson:** Edu, o assets consulta quando as payons

**Aurelio Saraiva:** vou pra, tá gente? Falou.

**Tatiana Nogueira:** Vai lá,

**Aurelio Saraiva:** Ciao.

**Tatiana Nogueira:** só peço o protótipo lá,

**Aurelio Saraiva:** Ciao.

**Filipe Zonatto Gusson:** Quandas

**Tatiana Nogueira:** por favor. Ô, Edu, você consegue fazer esse desenho técnico da solução do agora e do da evolução?

**Eduardo Costa:** fazer. Posso

**Tatiana Nogueira:** Tipo, não pode ser uma coisa simples assim,

**Eduardo Costa:** fazer?

**Tatiana Nogueira:** caixinha, sei lá, como que você prefere fazer,

  
  

### **00:30:24**

  

**Filipe Zonatto Gusson:** Bem,

**Tatiana Nogueira:** é mais pra gente formalizar com todo mundo, que agora, né, fechou o escopo e, enfim,

**Eduardo Costa:** Aham.

**Tatiana Nogueira:** tá bom, fechado.

**Eduardo Costa:** Mas então, Zonato, eu imagino que lá eh depois que tiver o retorno da política de contrato é

**Filipe Zonatto Gusson:** perh

**Eduardo Costa:** o mesmo fluxo, né? Nesse momento a gente chamaria AC pedindo para ele pegar os débitos, né? Aí, eh, Asset vai num outro projeto nosso, que é o Zapay Connector,

**Filipe Zonatto Gusson:** M.

**Eduardo Costa:** que é um Zap Adapter. Aí ele vai nas AP. Aí nesse retorno o asset já salvaria os débitos internamente. Aí você conseguiria ter acesso a isso. Eu imagino que já no retorno, né? Aí, uma vez que você teria a lista de todos os débitos, é nesse momento que seria aplicado as regras ali para decidir quais desses débitos iriam para LAP,

**Filipe Zonatto Gusson:** Sì.

**Eduardo Costa:** né? Eh, só só tem um ponto que hoje para consultar os débitos na VAPI via serviço direto tem que enviar alguns dados e um deles é o CPF do titular do veículo. Eh, você sabe dizer se nessa nova esteira do nosso fluxo a gente tá usando asset na versão zero, na versão um,

  
  

### **00:31:46**

  

**Filipe Zonatto Gusson:** Cara, eu acho que Putz, Eu acho que na

**Eduardo Costa:** porque,

**Filipe Zonatto Gusson:** zero.

**Eduardo Costa:** né?

**Filipe Zonatto Gusson:** Acho que na zero. Ela não tem.

**Eduardo Costa:** É porque assim, a zero é o que todo mundo sempre usou. E o problema é que ele aceita qualquer coisa, né? Até aí beleza. O eh isso que fez com que asset fosse o problema que é na CRDAS hoje, principalmente para pós originação que virou um problemão, que aí o pessoal criou o coláteros lá e etc. Então, dentro do mesmo ass ID,

**Filipe Zonatto Gusson:** M.

**Eduardo Costa:** cada versão pode ter uma placa diferente. Você pode ter a mesma placa em vários assistids diferentes. Então é toda uma bagunça. Aí quando foi criado o asset V1, ele ele é bem restrito assim, você consegue criar um asset passando a placa e aí é o componente de asset que vai lá e preenche tudo. Só que ele por si só,

**Filipe Zonatto Gusson:** Sim.

**Eduardo Costa:** ele não tem um end point aonde você possa ir lá e adicionar um dado qualquer. Ele só adiciona dados em asset a partir de fontos confiáveis ou de um resultado de uma política ou de uma integração de fato direto com fornecedor externo.

  
  

### **00:32:56**

  

**Eduardo Costa:** Uma coisa que a gente não tem na versão nova de ATV V1 é os dados do titular do veículo. É porque por mais que a BU saiba,

**Filipe Zonatto Gusson:** M.

**Eduardo Costa:** a gente não quer expor um point que a BU vai lá e falar esse aqui. Teria que construir um fluxo que A7V1 pegaria esse dado de algum lugar, alguma coisa assim. E tudo isso que eu tô falando é porque para consultar os débitos lá na ZPI, a gente precisa informar o CPF do titular, né? Mas e aí se a gente tiver usando ASV V1, só mudaria um pouco o contrato de como a gente faria isso, mas dá para resolver de uma forma mais fácil, mesmo que ainda não esteja salvo no TV VV1, a gente poderia mandar como um parâmetro separado, alguma coisa assim.

**Filipe Zonatto Gusson:** Sim. Tá.

**Eduardo Costa:** Por por

**Filipe Zonatto Gusson:** É que você que construir o Ah,

**Eduardo Costa:** exemplo,

**Filipe Zonatto Gusson:** não, já tem um end point pronto, né? É só adaptar ele

**Eduardo Costa:** qual que é o momento que a gente adiciona,

**Filipe Zonatto Gusson:** para

**Eduardo Costa:** a gente cria e adiciona os dados de de perse. Como é que tá no

**Filipe Zonatto Gusson:** ã logo na criação da campanha,

  
  

### **00:34:01**

  

**Eduardo Costa:** fluxo?

**Filipe Zonatto Gusson:** né? a partir da questão da campanha lá

**Eduardo Costa:** Será que é nesse momento que a gente adiciona o asset também?

**Filipe Zonatto Gusson:** em cara teria que chamar Carol, mas acho que sim. Deixa eu ver até aqui porque se cria o lead também, né? a partir desse desse momento,

**Eduardo Costa:** aqui. Eu sei que eu acho que tem uma regra, não sei onde que fica sem lowan, que nas operações de top o asset ID não pode ser diferente. Então, acho que a gente tem que obrigatoriamente usar o mesmo da originação da proposta inicial.

**Filipe Zonatto Gusson:** Não tem aqui. Deixa eu só atualizar. Mas isso tudo tá logo no início, né? Carol fez aquele negócio lá de enriquecer a

**Eduardo Costa:** Ah, sim. Elá tem um end point específico,

**Filipe Zonatto Gusson:** lá.

**Eduardo Costa:** né? Você cria uma LW application a partir de uma campanha.

**Filipe Zonatto Gusson:** Uhum.

**Eduardo Costa:** Deixa eu ver se eu acho aqui.

**Filipe Zonatto Gusson:** Eu tô procurando aqui e aqui, ó.

**Eduardo Costa:** Já tá reparando, né, que sempre que envolve política incrível fica tudo mais difícil, né?

  
  

### **00:35:26**

  

**Filipe Zonatto Gusson:** Sim.

**Eduardo Costa:** qualquer coisa, meu. É, é muito sofrimento.

**Filipe Zonatto Gusson:** É, cara, eu falei pro Marcelo, velho, esse negócio aí de política é muito ruim, cara. Muito feio. Tá louco. Porque vem tudo flat, cara. Vem tudo, vem tudo uns parâmetros aí. Se tu tem um número limitado de parâmetros que vem aí, se vem mais, não vai, não vai poder vir porque é que eu achei que era só vir uma lista com todos os débitos, mas não.

**Eduardo Costa:** A criação é a ele passa para um SQS

**Filipe Zonatto Gusson:** Uhum. Aí tem o en lá no application

**Eduardo Costa:** e

**Filipe Zonatto Gusson:** servid

**Eduardo Costa:** acho que não cria não, hein?

**Filipe Zonatto Gusson:** não cri o que asset.

**Eduardo Costa:** É, parece que não tem.

**Filipe Zonatto Gusson:** Oi,

**Eduardo Costa:** Aqui é um problema,

**Filipe Zonatto Gusson:** Zac.

**Eduardo Costa:** porque quando for chamar política de crédito tem que ter

**Filipe Zonatto Gusson:** Não,

**Eduardo Costa:** o

**Filipe Zonatto Gusson:** mas ele pega o asset da campanha, né?

**Eduardo Costa:** tá a tá.

  
  

### **00:36:45**

  

**Eduardo Costa:** Pode ser. Deixa eu ver. Ah, tô vendo,

**Filipe Zonatto Gusson:** É porque o asset já vai tá o asset já vai tá criado,

**Eduardo Costa:** tô vendo.

**Filipe Zonatto Gusson:** né?

**Eduardo Costa:** É, eu vi aqui tem um método de build low application data. Aí ele preenche o collateral preenchendo o asset,

**Filipe Zonatto Gusson:** Угу.

**Eduardo Costa:** que é o mesmo que já tá na campanha, tá? Ah, então é OK. Então lá deve ter que esse é o mesmo asset que chegou para Lowan lá quando foi feito o onboard, a versão específica, né? Não, então beleza. Acho que não vai ser um problema não pra gente constar ali na AP.

**Filipe Zonatto Gusson:** Mas aí que tá forilon aí foron usa o quê? Usa V1 ou V0?

**Eduardo Costa:** Ah, esse é da V0, que é o antigo. Ah,

**Filipe Zonatto Gusson:** Uhum.

**Eduardo Costa:** pera aí, eh, eu acho que eles estão usando. Não, pera, agora eu fiquei na dúvida. deveria ser o V1, né, que a gente

**Filipe Zonatto Gusson:** Deveria ser muita coisa no first long que não é, cara. Então,

**Eduardo Costa:** é

  
  

### **00:38:05**

  

**Filipe Zonatto Gusson:** mas eu não sei onde é que eles criam a lliation deles. Proposal.

**Eduardo Costa:** no É no Auto Lowens, eles recebem lá Acho que tem um evento de quando a PQ é aprovada,

**Filipe Zonatto Gusson:** M.

**Eduardo Costa:** alguma coisa assim, eles criam por lá. É um fluxo diferente. Mas a de forma resumida,

**Filipe Zonatto Gusson:** Угуm.

**Eduardo Costa:** é esse é o fluxo mesmo, tá? executa a política de contrato. Ela tem que ser aprovada porque na teoria ela não deveria reprovar o da Grezone por débitos, porque a gente também vai fazer por fora,

**Filipe Zonatto Gusson:** Mas, mas então tem que falar isso,

**Eduardo Costa:** né?

**Filipe Zonatto Gusson:** tem que ficar alinhado com motores porque eles ficam eles vão passar zone, né?

**Eduardo Costa:** É.

**Filipe Zonatto Gusson:** O que a gente, o que que eu falei paraa Valéria fazer é ela identificar no retorno da política se débitos foi a única causa de Greyzone. Se débitos foi a única causa de Greyzone, ela ela aprova automaticamente, né? Ela não usa o statusado pela política. Ela dá uma mascarada

**Eduardo Costa:** Tá. Ah,

  
  

### **00:39:27**

  

**Filipe Zonatto Gusson:** nessa.

**Eduardo Costa:** é uma boa, porque se não der tempo de eles ajustarem isso, continuaria funcionando. Só seria meio desperdício, né,

**Filipe Zonatto Gusson:** Uhum.

**Eduardo Costa:** eles consultarem algo por lá que não vai ser considerado.

**Filipe Zonatto Gusson:** É, não, mas é que eu acho que débito, débitos eles eles teriam que pelo menos indicar, né, que tem, porque senão toda vez a gente teria que buscar em ou faz sentido a gente buscar toda vez em asset.

**Eduardo Costa:** Hum. Não é verdade? É, é que a gente vai pagar duas vezes desse jeito, né? A gente vai pagar API pelo crio e por fora. Então, se fosse fazer por fora,

**Filipe Zonatto Gusson:** Mhm.

**Eduardo Costa:** era melhor ser sempre por fora para não pagar duas vezes. Mas na primeira entrega não é um problema porque é uma volumetria baixa, né? Top só de você mãe.

**Filipe Zonatto Gusson:** Sim.

**Eduardo Costa:** Aí depois a gente tem que ajustar para ter uma consulta só.

**Filipe Zonatto Gusson:** É que faria sentido ter eles, o driver consultado aqui e não por fora, né? Consulta e já ter o cash aqui, no

**Eduardo Costa:** É, aí aí a gente teria que consultar antes e chamar política de contrato para se houver débito

  
  

### **00:40:30**

  

**Filipe Zonatto Gusson:** caso.

**Eduardo Costa:** já ter isso inserido em asset e aí quando a política de contrato rodar lá no meio, ela vai usar um driver do asset para ver se existe débito. Se existir ela definiria ali o que que tem que ser pago ou não.

**Filipe Zonatto Gusson:** Mhm.

**Eduardo Costa:** Isso no futuro, né?

**Filipe Zonatto Gusson:** Mas nessa primeira versão a gente chamaria Asset e Asset iria buscar no Zap Connector. Não, a gente não faria a consulta

**Eduardo Costa:** Isso.

**Filipe Zonatto Gusson:** antes.

**Eduardo Costa:** Isso a gente faria depois o resultado da

**Filipe Zonatto Gusson:** Uhum.

**Eduardo Costa:** política.

**Filipe Zonatto Gusson:** Bom, mas essa esse outro ponto tem que validar depois, né? Porque tem questão tipo, sei lá, atualização dos débits, né? Vai que o cara tomou mais uma multa esse meio tempo. Ah, mas aí ela não vai est vencida, né? Então, dificilmente ela vai estar vencida. Mas então, acho que o que a gente já fez aqui muda um pouco, talvez não vai ser mais point que a gente vai

**Eduardo Costa:** é aquele indeparia ele.

**Filipe Zonatto Gusson:** chamar.

**Eduardo Costa:** vai ter que usar um outro lá, eh, que ele é quem de fato vai consultar o débito e nas API inserir, mas o retorno de asset seria o mesmo, né?

  
  

### **00:41:53**

  

**Filipe Zonatto Gusson:** Mhm.

**Eduardo Costa:** Porque é o mesmo subrecurso de de débitos.

**Filipe Zonatto Gusson:** Sim. Não, beleza. É,

**Eduardo Costa:** Então,

**Filipe Zonatto Gusson:** aí a gente só teria que adicionar as regras aqui para definir o que que vai ser inserido na em na L application ou não.

**Eduardo Costa:** você tem aquele PDF que a Tati mostrou com as regras, né? A gente precisa pedir só para confirmar se eh pra gente ter todos os dados

**Filipe Zonatto Gusson:** Não.

**Eduardo Costa:** sendo retornados das APIs, chegando em pra gente tomar decisão, né? É o tipo da dívida, a data do vencimento, a gente vai ter que saber o estadoonde o veículo tá licenciado, né? Porque tem regras por estado, por exemplo.

**Filipe Zonatto Gusson:** Sim, sim. Do Rio Grande do Norte,

**Eduardo Costa:** Acho que é isso.

**Filipe Zonatto Gusson:** Mato Grosso do Sul.

**Eduardo Costa:** Ja.

**Filipe Zonatto Gusson:** Não, mas a gente pode, eu posso falar com ela, pedir para ela as regras, daí é só aplicar no no que já tem hoje, né? E aí vai aí se no futuro o o crio retornar quais ah quais precisam, a gente só muda o filtro, né?

  
  

### **00:43:10**

  

**Filipe Zonatto Gusson:** Ao invés de ser o filtro com as regras locais, é um filtro com os os ideias que que o crio

**Eduardo Costa:** É, é, pensa assim,

**Filipe Zonatto Gusson:** retornou.

**Eduardo Costa:** vai ter algum método lá que você vai ter acesso à lista de débitos do asset e no final você vai

**Filipe Zonatto Gusson:** Uhum.

**Eduardo Costa:** retornar à lista dos débitos filtrados, que é o que vai ser pago, né?

**Filipe Zonatto Gusson:** Sim,

**Eduardo Costa:** No futuro só vai mudar porque essa lista já vai vir da política, por exemplo.

**Filipe Zonatto Gusson:** sei. É só muda o filtro, né? Eu muda a lógica. Não, beleza.

**Eduardo Costa:** É.

**Filipe Zonatto Gusson:** Eu vou pedir paraa Tati as regras aí. Tu sabe já tem esse end point ali? Já já tem em em assets ou Mas aí que tá.

**Eduardo Costa:** Eu vou ver isso agora. Eh,

**Filipe Zonatto Gusson:** A minha dúvida é, a gente vai ter que fazer alguma coisa lá para pegar do AP Connector inserir em assets ou isso vai ser feito já tá pronto?

**Eduardo Costa:** se a gente fez, só que é o famoso, a gente fez e não testou, tipo, integrado mais certinho, eh, mas eu vou escrever,

  
  

### **00:44:11**

  

**Filipe Zonatto Gusson:** S

**Eduardo Costa:** eu vou revisar esses end points certinho, aí vou escrever uma página no conflence rapidinho, aí eu compartilho. que é o que a o que a T pediu,

**Filipe Zonatto Gusson:** boa

**Eduardo Costa:** tanto o cenário de agora quanto o futuro, né?

**Filipe Zonatto Gusson:** sim é provavelmente quem vai fazer isso vai ser a Valéria, né? Como ela já tava fazendo essa parte antes,

**Eduardo Costa:** Tá,

**Filipe Zonatto Gusson:** eu eu mapeio para ela e sento com ela e e digo que tem que ser feito,

**Eduardo Costa:** tá,

**Filipe Zonatto Gusson:** né?

**Eduardo Costa:** mas a parte lá da BSP é o que eu tinha falado desde o começo, o ideal, dado que a gente tá super apertado, era não mudar nada, né? Só chega o valor lá e pronto.

**Filipe Zonatto Gusson:** Sim,

**Eduardo Costa:** Depois a gente

**Filipe Zonatto Gusson:** sim. É, mas é que é que o é até uma exigência do próprio time eh de formalização, né?

**Eduardo Costa:** loua.

**Filipe Zonatto Gusson:** pelo menos lá de BSP eles precisam, eles querem visualizar quais os débitos, né, para manter o fluxo que já tem, já tem hoje, né? Então foi pensado foi em BSP mesmo, mas o no banquinho mesmo, né?

  
  

### **00:45:15**

  

**Filipe Zonatto Gusson:** Mas o que o Aurélio comentou faz mais sentido, né? Porque home não home vai ter provavelmente um fluxo parecido, né? Mas não tem banquinho em home, né? Então é melhor já ter um lugar de um portal de operações mesmo.

**Eduardo Costa:** Ah, beleza. É, uma vez que já vai tá na LAP, é tranquilo aparecer no portal de operações. Mas tipo,

**Filipe Zonatto Gusson:** Sim.

**Eduardo Costa:** como que lá na BSP eles vão saber quando tem débito de multa para pagar?

**Filipe Zonatto Gusson:** Como assim?

**Eduardo Costa:** Chegou 10 contratos para liberar pagamento lá. Como é que eles sabem quais contratos tem multa ou não para pagar? Como é que eles vão saber?

**Filipe Zonatto Gusson:** Tu disse no em PSP tem um banner,

**Eduardo Costa:** É.

**Filipe Zonatto Gusson:** cara. Se tu quer Ah, eu não tô no app, mas uma hora eu posso te mostrar, mas tem quando quando a lista de formalização vai fazer a aprovação ou o descarte de uma proposta, tem um banner vermelho lá em cima dizendo, ó, esse contrato tem débitos extras, né?

**Eduardo Costa:** Ah, então beleza.

**Filipe Zonatto Gusson:** Verifique naspinho recebe só um valor agrupado, né?

  
  

### **00:46:26**

  

**Filipe Zonatto Gusson:** Tipo, ah, esse cara tem R$ 7.000 em em débitos extras, né? Aí débito extra é débito veicular, né? Multa, licenciamento e essas coisas, né? Então eles entram direto nas API e só validam o valor. Nós já tá,

**Eduardo Costa:** Entendi.

**Filipe Zonatto Gusson:** né?

**Eduardo Costa:** Ah, beleza. Aí quando tiver a marcação, agora eles vão ter que abrir o portal de operações do novo para acessar os débitos.

**Filipe Zonatto Gusson:** Isso é, eles só vão ter que abrir o portal de operações para pegar o que tem na lap, né? E não mais

**Eduardo Costa:** Talvez daria depois até para colocar um linká no BSP plataforma,

**Filipe Zonatto Gusson:** no

**Eduardo Costa:** né, para acessar o link direto. É que não sei,

**Filipe Zonatto Gusson:** poderia,

**Eduardo Costa:** eh,

**Filipe Zonatto Gusson:** mas é que depende.

**Eduardo Costa:** é que não tem

**Filipe Zonatto Gusson:** É que depende, mas é que depende,

**Eduardo Costa:** lá.

**Filipe Zonatto Gusson:** não tem lá id em em no banquinho, né?

**Eduardo Costa:** É isso.

**Filipe Zonatto Gusson:** Então, teria que fazer o onboarding disso para conseguir fazer essa esse redirecionamento.

  
  

### **00:47:10**

  

**Eduardo Costa:** É

**Filipe Zonatto Gusson:** Mas, cara, eles com certeza vão pedir isso.

**Eduardo Costa:** igual, né?

**Filipe Zonatto Gusson:** Eles vão pedir eh para que

**Eduardo Costa:** Porque eles vão ter que abrir o portal de operações,

**Filipe Zonatto Gusson:** tenha

**Eduardo Costa:** consultar a proposta pelo CPF. Aí eles vão achar a proposta, clicar e depois abrir o

**Filipe Zonatto Gusson:** é,

**Eduardo Costa:** débito.

**Filipe Zonatto Gusson:** eles vão eles vão pedir um link com certeza para portal de operações para agilizar o processo deles.

**Eduardo Costa:** Tá.

**Filipe Zonatto Gusson:** Mas aí sei lá, isso a gente vê também, a gente pode fazer e é o de menos, né? E e cara, na verdade, o banquin o a plataforma de BSP consulta dados de contracts também. Então talvez não precisa nem fazer o onboarding no banquinho, pode fazer o pegar o dado da LAAP direto de de contracts,

**Eduardo Costa:** Eh,

**Filipe Zonatto Gusson:** né? Então seria só retornar no graphic lá de context, né?

**Eduardo Costa:** boa. É, contracts tem essa referência, então pode ser mais

**Filipe Zonatto Gusson:** tem,

**Eduardo Costa:** fácil.

**Filipe Zonatto Gusson:** não precisa nem fazer um bord no banquinho. Mas é isso, cara. Eu vou ver com a TAT, então, as regras. eu mapeio aqui. E depois que tu retornar o end point lá de assets, eu eu vejo aqui e explico pr pra Valé. Eu tô vendo essas coisas de majoração, de CCB mãe, né?

**Eduardo Costa:** Majoração.

**Filipe Zonatto Gusson:** E vai ter ah,

**Eduardo Costa:** Que que é isso?

**Filipe Zonatto Gusson:** cara, tu vai entender, cara. Posso, se tu quiser, a gente pode até em outro outra sala para não estender a transcrição dessa daqui, né? Ou deixa eu encerrar

  
  

### **A transcrição foi encerrada após 00:48:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
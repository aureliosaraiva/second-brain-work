# ð Observações  

 mai. 5, 2026

## Semanal CJ Tools \<\> Business Platform

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [Semanal CJ Tools \<\> Business Platform](https://calendar.google.com/calendar/event?eid=MDUzNnRzY2s2Z2k1ZTE1dGtnY25lOWtlMHJfMjAyNjA1MDVUMTQzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?usp=drive_web&tab=t.gp8eoml32ir7) 

  
  

### Resumo

Reunião definiu responsabilidades do CJ Tools e fluxos de tarefas com comitês para processos complexos.  
  
**Responsabilidades do CJ Tools**  
Decidiu-se que o CJ Tools fornecerá apenas a estrutura de saídas, delegando a complexidade das regras de negócio e a criação de tarefas específicas para as equipes responsáveis.  
  
**Fluxo e Escopo Comitê**  
O fluxo de análise será integrado ao Camunda, com equipes de negócio criando tarefas de comitê manualmente. A versão inicial priorizará funcionalidade básica para superar soluções atuais.  
  
**Notificação e Comunicação**  
Acordou-se que a notificação de decisores ocorrerá via acionamento manual do solicitante. Melhorias automáticas de comunicação via Slack serão avaliadas em etapas futuras.

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Compartilhar Fluxo: Mostrar a tela do Camunda ou enviar print na reunião Components de quarta.
  - \[Tatiana Nogueira\] Atualizar Pauta: Adicionar tópico sobre estrutura de comitê na pauta da reunião Components.
  - \[Erika Miwa Takahama\] Mapear Funcionalidade: Mapear requisitos desejados para funcionalidade de comitê.
  - \[Erika Miwa Takahama\] Criar Slide: Desenhar um slide para explicar o fluxo do comitê.

  
  

### Detalhes

  - **Ajuste na Participação e Retorno de Tulio Coelho Lemos Freitas**: Tulio Coelho Lemos Freitas informou que tinha outra reunião e pediu para a equipe enviar uma mensagem via Slack para que eles pudessem retornar. Ronaldo Dias e Andre Da Silva Cardoso confirmaram o acordo de comunicação para quando for necessário o retorno de Tulio Coelho Lemos Freitas. O grupo estava esperando a entrada de Tati para iniciar os tópicos, o que fez com que Andre Da Silva Cardoso aproveitasse para iniciar um assunto antes da possível entrada de outras pessoas.
  - **Discussão sobre o Fluxo de Análise e Derivação de Tarefas**: Ronaldo Dias explicou que em análises complexas, a tarefa é derivada para uma pessoa com mais senioridade ou alçada para a decisão final, ou, em casos de máxima complexidade, para aprovação de Rômulo. Atualmente, tarefas que testam características têm a opção de serem enviadas para um comitê, o que, na prática, se torna uma nova tarefa para ser atuada por outra pessoa. A equipe concorda que a configuração dessas regras (como limite de alçada, valores ou complexidades) é responsabilidade de quem está implementando a tarefa, e não do CJ Tools ([00:00:37](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.2bnr0ohrcfsl)).
  - **Definição da Funcionalidade de Envio para Comitê (CJ Tools vs. Equipes de Negócio)**: Erika Miwa Takahama perguntou se a funcionalidade de "enviar para comitê" ficaria sob a responsabilidade do CJ Tools. Ronaldo Dias opinou que o comitê é apenas mais um tipo de \*output\* ou pendência, pois a decisão final (aprovar, reprovar, ou pendenciar) será tomada por uma liderança ou alguém com mais acesso ([00:00:37](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.2bnr0ohrcfsl)). Portanto, cada time (como o time de crédito, no exemplo) seria responsável por puxar a funcionalidade de comitê em sua área ([00:01:56](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.b2p2s6svavrh)).
  - **Simplificação e Orquestração das Regras do Comitê**: Ronaldo Dias argumentou que o CJ Tools deveria simplificar sua abordagem, delegando toda a complexidade e regras específicas para quem implementa a tarefa, pois essas equipes detêm o conhecimento das regras de negócio. Tatiana Nogueira observou que a estrutura de envio para o comitê é genérica (abrir uma nova tarefa) e questionou se, por isso, não deveria ser responsabilidade do CJ Tools ([00:02:59](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.4ooskh5x2zea)). Ronaldo Dias reiterou que o CJ Tools deve apenas fornecer a estrutura para múltiplas opções de saída (outputs), e cabe ao orquestrador interpretar o output e decidir a próxima ação, como abrir uma nova tarefa (exemplo: tarefa de contorno de negativa) ([00:04:09](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.w574ipo8baeu)).
  - **Visualização do Fluxo de Comitê no Camunda**: Ronaldo Dias tentou apresentar a tela do Camunda, o orquestrador de \*home\*, para visualizar o fluxo, mas teve problemas técnicos para compartilhar a tela ([00:06:19](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.9oai2ql7wpep)). Após resolver, ele mostrou que a análise de crédito, quando não aprovada automaticamente, vai para uma mesa que pode decidir entre aprovado, reprovado, estruturação, ou a solicitação de envio ao comitê ([00:08:54](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.9v97j8kn2959)). O envio ao comitê abre uma nova tarefa específica no analisador de crédito, que é então atuada por alguém com maior alçada ([00:11:25](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.v44augxl85jq)).
  - **Responsabilidade de Criação da Tarefa de Comitê por Equipe**: A discussão levou ao consenso, na opinião de Ronaldo Dias, de que cada time de negócio (como Gui para crédito ou Lucas para formalização) deve criar a estrutura da tarefa de comitê para sua área específica. Tatiana Nogueira concordou em alinhar esse ponto na agenda de \*Partner Components\* na quarta-feira à tarde ([00:12:42](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.h6r9p2qzmu09)). O grupo concordou que a inteligência de decidir se o caso vai ou não para o comitê (baseado, por exemplo, em alçada) também é papel de quem está implementando a tarefa de análise de crédito, e não do CJ Tools ([00:13:22](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.evq9goqlihl8)).
  - **Escopo Mínimo para a Primeira Entrega do Comitê**: Tatiana Nogueira sugeriu que a equipe avalie o esforço para entregar uma versão simples versus uma completa (incluindo alçada e notificações) do comitê ([00:13:22](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.evq9goqlihl8)). Erika Miwa Takahama questionou se o mínimo precisa estar na primeira entrega, e Tatiana Nogueira respondeu que um mínimo precisa ser feito para ser melhor que o MDO ([00:14:28](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.ycmexmocy9eb)). Erika Miwa Takahama mencionou que já tinha feito telas principais para o comitê ([00:15:18](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.5rm8s8v89uzd)).
  - **Notificação dos Decisores do Comitê**: Erika Miwa Takahama perguntou como as pessoas do comitê são notificadas para tomar a decisão, uma vez que elas (como Flávio) podem não usar o portal diariamente. Ronaldo Dias explicou que a comunicação é feita por distribuição de tarefas, mas mencionou que em \*home\* a pessoa que solicita o comitê (a analista, como Laí) fica responsável por acionar manualmente as lideranças, como Flávio ou Rômulo ([00:15:18](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.5rm8s8v89uzd)). Erika Miwa Takahama concluiu que a versão mais simples seria a pessoa responsável fazer a cobrança, sendo a melhoria futura avisar automaticamente por meio de comunicação, como Slack, que é mais fácil de implementar que e-mail ([00:16:13](https://docs.google.com/document/d/114V21qIu5fSDc5JtMsqYgCi09jW8Aem7ZDqn9rfDSGg/edit?ouid=108913238464406425154#heading=h.10obwwvcpm8b)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gtuKXseIZIgKexRkkkqSDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 5 de mai. de 2026

## Semanal CJ Tools \<\> Business Platform - Transcrição

### 00:00:00

   
**Ronaldo Dias:** para um, eu faço análise e derivo para uma pessoa com mais senioridade ou mais alçada para poder dar decisão final naquela questão, né? O mesmo vale para outras análises de risco, tá? Tem o nível máximo é quando é tão complexo ou tão grande que tem que passar pelo rômulo para provar, né? Eh, como isso é feito em home hoje? As tarefas que testa característica, ela tem além da opção de aprovar, recusar, penciar, ela tem uma opção de enviar para pro comitê.  
   
 

### 00:00:37

   
**Ronaldo Dias:** Então, a pessoa marca que ela tá derivando aquilo pro comitê, tá? Eh, e aí na prática isso vira uma outra tarefa que aí uma outra pessoa que não a pessoa inicial atua, né? Eh, e aí eu acho que todas essas regras de, sei lá, ticket, de não sei o quê, de não sei o que lá, o valor de móvel, valor da garantia ou complexidades, eu acho que fica a cargo de quem tá implementando a tarefa eh parametrizar lá e configurar na hora de de fazer o formulário da tarefa. Não fica uma responsabilidade de CJ Tools, eu acho. A gente deveria ter o escopo da tarefa e a possibilidade de abrir n tarefas. Eh, e a tarefa de comitê é só mais uma tarefa.  
**Erika Miwa Takahama:** Mas é a funcionalidade de enviar para um comitê ficaria com a gente distritus.  
**Ronaldo Dias:** Não, eu acho que não,  
**Erika Miwa Takahama:** Não.  
**Ronaldo Dias:** porque isso, na verdade, é só mais um output. Isso é algo comum. Eu, por exemplo, eu posso aprovar e penciar. Eh, o comitê é praticamente uma pendência se você for ver, porque você não tá tomando uma decisão de aprovação, você não tá deixando seguir direto a pendência, você tá mandando para alguém a resolver algo.  
   
 

### 00:01:56

   
**Ronaldo Dias:** O comitê é basicamente um outro tipo de pendência que na verdade ao invés de abrir uma tarefa de pendência, vai abrir uma tarefa de comitê que na verdade é uma liderança ou alguém com com acesso a mais daquela pessoa que tá analisando, que vai atuar. Então, eu acho que ela é só um caminho, um dos possíveis caminhos que pode ter de tarefa.  
**Erika Miwa Takahama:** Entendi.  
**Ronaldo Dias:** na minha opinião,  
**Erika Miwa Takahama:** Então, nesse, deixa eu ver. Eh, então, nesse caso aqui de crédito, por exemplo,  
**Ronaldo Dias:** tá?  
**Erika Miwa Takahama:** seria o realmente o time do GUI que puxaria a essa funcionalidade de comitê. E aí, por exemplo, em formalização, quando tiver em residência, biometria, não sei se também fazem comitê, aí também ficaria com o time do Gui, né? Que aí cada um faria essa parte,  
**Ronaldo Dias:** É isso.  
**Erika Miwa Takahama:** tá?  
**Ronaldo Dias:** Tá bom.  
**Erika Miwa Takahama:** Pode ser.  
**Ronaldo Dias:** Eu acho que é isso, porque aí o que a tarefa saiu como eh comitê,  
**Andre Da Silva Cardoso:** อ  
**Ronaldo Dias:** o orquestrador tem que saber que ele tem que abrir uma tarefa de comitê e aí quem é responsável para paraa implementação dessa tarefa monta como ela tem que ser, sabe?  
   
 

### 00:02:59

   
**Ronaldo Dias:** Eu acho que eu trataria de forma mais simplificada do nosso lado.  
**Erika Miwa Takahama:** Так.  
**Ronaldo Dias:** Deixaria toda essa complexidade e regras para quem vai implementar aquela tarefa em específico, porque são eles que conhecem todas as regras, né?  
**Tatiana Nogueira:** É sim, mas é que a estrutura de enviar pro comitê acho que é igual, entendeu?  
**Ronaldo Dias:** É, é abrir uma tarefa nova,  
**Tatiana Nogueira:** Isso.  
**Ronaldo Dias:** então é igual para todo mundo nesse  
**Tatiana Nogueira:** Eh,  
**Ronaldo Dias:** caso.  
**Tatiana Nogueira:** mas aí não ficaria com seitus por ser algo genérico para todo mundo, tipo criar a tarefa de comitê, eh, sabe? Tipo, ah, e a estrutura de,  
**Ronaldo Dias:** Eh,  
**Tatiana Nogueira:** eh, poder enviar para comitê e uma uma caixinha em aberto para escrever, né? É.  
**Ronaldo Dias:** eh, hum, na minha leitura não, tá? Porque o que que acontece?  
**Tatiana Nogueira:** Угу.  
**Ronaldo Dias:** As tarefas elas podem ter essas respostas que a gente comentou aqui, mas pode ter qualquer uma outra, né? Então, o a o output de saída de uma tarefa, o orquestrador vai ter que interpretar esse output e dizer se ele vai abrir uma nova tarefa para alguém fazer, se ele vai descartar o lead, o que que ele vai fazer. Isso é configuração da BU.  
   
 

### 00:04:09

   
**Ronaldo Dias:** Eh, por exemplo, né, o penciar, o Penciar ele vai abrir uma tarefa de pendência. Em home existe o de negativa. O de negativa em home, dependendo do ponto que você tá da da jornada, ele não é um descarte automático, ele abre uma outra tarefa que é um contorno de negativa. Então, sei lá, a garantia foi negada nessa análise e eu já tô bem avançada na esteira. Eh, quando o cliente é negado, eu nego na minha tarefa, então minha atividade ali tá concluída. E o orquestrador entende que o putut de uma negativa nessa tarefa não significa que eu vou necessariamente descartar o lead, que eu tenho que abrir uma outra tarefa que é um controle de negativa, que aí sei lá, o comercial ou alguém vai tentar trocar a garantia com o cliente, ver se ele tem alguma outra para oferecer, sabe? Então, acho que o nosso papel como CJ2 é ter uma estrutura que eu posso ter uma saída de  
**Tatiana Nogueira:** M.  
**Ronaldo Dias:** tarefa com qualquer opção possível, sabe? Pode ser. Ou algumas mapeadas ali, né? A gente tem algumas que são mais óbvias, né? Que aprovar, negar, tendenciar e agora a gente sabe do comitê, mas pode ser que surjam outras até que a gente não tá tendo visibilidade agora, sabe?  
   
 

### 00:05:25

   
**Ronaldo Dias:** E aí é papel do orquestrador, interpretar que essa tarefa foi concluída com essa decisão e saber o que fazer depois disso.  
**Andre Da Silva Cardoso:** Ne.  
**Ronaldo Dias:** Você abre uma tarefa nova, qual tarefa que abre? Isso é papel de orquestração, dizer o que vem na sequência.  
**Erika Miwa Takahama:** Mas a orquestração se diz tipo orquestratory lap, tipo,  
**Ronaldo Dias:** Isso,  
**Erika Miwa Takahama:** é porque nesse caso nem chega nesse nível, tá? O comitê, por exemplo, fica extremamente interno,  
**Ronaldo Dias:** exatamente.  
**Erika Miwa Takahama:** né? Eh, que quando você envia para um comitê, vai vir uma liderança maior para tomar aquela decisão e aí no final vai ser aprovar, reprovar ou penciar da mesma forma assim, eh, não gira para fora, né?  
**Ronaldo Dias:** É,  
**Erika Miwa Takahama:** fica.  
**Ronaldo Dias:** é que gira para fora, tá? Então eu segui o mesmo paralelo. Deixa eu ver se eu consigo mostrar o caminho aqui.  
**Erika Miwa Takahama:** Ah, mas assim, tipo,  
**Ronaldo Dias:** Pera aí.  
**Erika Miwa Takahama:** o cliente final sabe que tá em comitê, tipo isso.  
**Ronaldo Dias:** Não, não é,  
**Erika Miwa Takahama:** Ah,  
**Ronaldo Dias:** é,  
**Erika Miwa Takahama:** tá.  
**Ronaldo Dias:** é que depende do girar para fora,  
   
 

### 00:06:19

   
**Erika Miwa Takahama:** Yeah.  
**Ronaldo Dias:** tá? O girar para fora é sistêmico aqui, tá? Então ele conclui uma tarefa e ele abre uma outra nova. E no Camunda, que é o orquestrador de home, isso são caixinhas de tarefas diferentes mesmo, sabe? Pera aí, só um minutinho que eu vou tentar mostrar aqui. Acho que pode ficar mais visual o que eu tô tentando dizer. Não significa que eu tô dizendo, tá certo? Tá, vocês podem questionar.  
**Tatiana Nogueira:** Mhm.  
**Ronaldo Dias:** Eu só tô trazendo que eu vivenciei em home. D minuttinho.  
**Andre Da Silva Cardoso:** Ja.  
**Tatiana Nogueira:** อ  
**Ronaldo Dias:** Nossa, cab talento.  
**Andre Da Silva Cardoso:** ent  
**Tatiana Nogueira:** minutinho, já volto.  
**Ronaldo Dias:** o modeler mesmo que tá demorando. Eh, ah, não acredito. Gente, minha máquina tá com a Eu vou entrar pelo Chrome. Pera aí, galera.  
**Andre Da Silva Cardoso:** no reunião,  
**Ronaldo Dias:** Eu não, eu não consigo apresentar. Ele fica no presentation is starting e não sai disso no  
**Andre Da Silva Cardoso:** car.  
**Ronaldo Dias:** Firefox. Deixa eu ver se no Chrome vai. Pera aí que eu já entro aqui, gente.  
**Andre Da Silva Cardoso:** Ai, ai, delícia.  
   
 

### 00:08:54

   
**Andre Da Silva Cardoso:** Tem que demorar uma pessoa daqui a uma hora. Ai, ai.  
**Erika Miwa Takahama:** Meu Deus, agora eu tô curiosa quem que é.  
**Ronaldo Dias:** Nossa\!  
**Andre Da Silva Cardoso:** Do México.  
**Erika Miwa Takahama:** Ah, tá.  
**Andre Da Silva Cardoso:** Não, eu não estaria falando, perdão. Não que eu não confie em você,  
**Erika Miwa Takahama:** É,  
**Andre Da Silva Cardoso:** eu não estaria falando com você nos dois times que você trabalha. Você é horrível.  
**Erika Miwa Takahama:** é. Nossa, tô descobrindo agora assim que a pessoa tá saindo.  
**Andre Da Silva Cardoso:** Não,  
**Ronaldo Dias:** M.  
**Andre Da Silva Cardoso:** não. Putz, de forma alguma. É uma m\*\*\*\*.  
**Tatiana Nogueira:** Gente, que definemos então.  
**Ronaldo Dias:** Pera aí, gente. Deixa eu só eu consegui mostrar só agora. Vocês estão vendo minha tela? Só por garantia.  
**Tatiana Nogueira:** Uhum.  
**Ronaldo Dias:** Boa. Então, esse aqui é a carinha do Camunda, tá? Para quem não conhece,  
**Andre Da Silva Cardoso:** อ  
**Ronaldo Dias:** ele é o orquestrador de home. Então, o time de crédito, ele tem uma tarefa que é análise de crédito. Quando o lead não é aprovado no motor, né, de forma automática, cai pra mesa e a mesa tem uma tarefa para realizar e que tem eh uma série de outputsíveis de decisão para essa tarefa, tá?  
   
 

### 00:10:01

   
**Ronaldo Dias:** Tem o aprovado, que aqui, ó, você pegar aqui a linha, né, o caminho que ele segue no fluxo, o aprovado desce, pula, vai, segue a vida aqui, né? Eh, tem o reprovado, que segue um outro caminho diferente, tem estruturação, que é quando faltou informação no lead e aí ele devolve pro comercial enriquecer esse dado. E tem o comitê, ó, eh, solicitou o envio do comitê, que aí se solicitou ele abre uma outra tarefa. Se não solicitou, ele pula ela e segue em frente, né? Geralmente como uma aprovação aqui, onde a gente tem a comunicação de aprovação e tudo mais. E a negativa desce aqui para baixo onde tem o que eu comentei, né? Aviso de negativa, contorno de negativa, tá? E como que isso se materializa no tarefador? aqui. Pá, essa tarefa de da Olha que tá legal o Chrome, que fazia tempo que eu não usava o Bit no Chrome. Ele já tá até automático já o a telinha que vem pro lado aqui. Eh, essa tarefa é uma tarefa que ela não é feita no tarefador, ela é feita no sistema que o que a mesa de crédito usa, tá? Mas lá ele tem exatamente um formulário como se tivesse aqui que tem essas opções, enviar para comitê, estruturar, aprovar e negar, tá?  
   
 

### 00:11:25

   
**Ronaldo Dias:** Eh, então, mas ele abre aqui no tarefador uma tarefa em que ele fala que é feita por outro sistema, né? Então, essa tarefa deve ser realizada no analisador de crédito. E existe uma tarefa que é a tarefa do comitê. Quando eu marco lá que é o comitê, eh, ele abre uma outra tarefa que também é feita lá no analisador, mas que é de forma semelhante, só que lá não tem o enviar para comitê, tá? Ele tem estruturar, negar e aprovar, que são as opções possíveis, tá? Geralmente o estruturar é menos provável que ele aconteça nesse ponto, porque para ir para comitê, a análise de crédito inicial, ela foi realizada, né? Então, tá aqui, ó, a pessoa aprovou, mas eh como ele esse cliente ele passava da alçada que esse analista poderia decidir, ele envia para comitê, tá? Então ele mandou como aprovado, mas ele não pode aprovar esse valor todo. Então ele marcou que gostaria de enviar para comitê e abriu uma tarefa de comitê que aí a a Laí eh fica responsável, tá? Eh, nesse caso aqui é uma mecânica de como funciona para home, tá? A Laí é uma analista de crédito que fez a primeira análise e aí é papel dela puxar eh o comitê, tá?  
   
 

### 00:12:42

   
**Ronaldo Dias:** Então por isso que fica associado a  
**Tatiana Nogueira:** Tá. Mas aí você acha que essa estrutura, tipo,  
**Ronaldo Dias:** ela.  
**Tatiana Nogueira:** quando for comitê de crédito, o Gui cria, quando for comitê de formalização, o Lucas cria. Tipo,  
**Ronaldo Dias:** Exatamente.  
**Tatiana Nogueira:** tá bom,  
**Ronaldo Dias:** Minha é minha opinião, tá?  
**Tatiana Nogueira:** tá bom.  
**Ronaldo Dias:** Eu acho que o nosso formulário deveria suportar eh deveria  
**Tatiana Nogueira:** Vamos alinhar na agenda de quarto componentes, então acho que à tarde. Você consegue entrar, Rô,  
**Ronaldo Dias:** suportar quarta tarde.  
**Tatiana Nogueira:** para poder mostrar essa telinha ou me manda print, por favor?  
**Ronaldo Dias:** Consigo, consigo.  
**Tatiana Nogueira:** A quarta t.  
**Ronaldo Dias:** É essa aqui,  
**Tatiana Nogueira:** Ah, quarta.  
**Ronaldo Dias:** né?  
**Tatiana Nogueira:** É as quartas. Achei que era hoje.  
**Ronaldo Dias:** Se eu já aceitar que eu garanto que eu vou,  
**Tatiana Nogueira:** Tá bom. fechado.  
**Ronaldo Dias:** tá?  
**Tatiana Nogueira:** Daí eu vou colocar na pauta.  
**Ronaldo Dias:** Mas a minha leitura é essa, que a gente tem que ter a possibilidade de ter diferentes opções de decisão, que nem vocês viram ele em home, tem um conceito que de estruturação, que é como se fosse uma pendência, né?  
   
 

### 00:13:22

   
**Andre Da Silva Cardoso:** Так.  
**Ronaldo Dias:** Acho que daria para usar o pendência, funcionaria igual. Mas podem ter outputs variados para as tarefas como decisão, né? E é papel do orquestrador abrir as tarefas novas necessárias baseado nessa decisão e quem for o dono daquela daquele comitê implementa a tarefa, sabe? Eu minha minha leitura seria isso,  
**Tatiana Nogueira:** Tá,  
**Ronaldo Dias:** tá? E toda a inteligência de ah manda para comitê ou não manda para comitê,  
**Tatiana Nogueira:** fecharam,  
**Ronaldo Dias:** que nesse caso aqui tem o limite da alçada que é baseado no valor, no valor solicitado de crédito. Eh, isso aqui é papel de quem tá implementando a tarefa de análise de crédito,  
**Tatiana Nogueira:** tá? E aí,  
**Ronaldo Dias:** não é de Citus,  
**Tatiana Nogueira:** Érica?  
**Ronaldo Dias:** tá?  
**Tatiana Nogueira:** Érica e André.  
**Ronaldo Dias:** porque é muito específico.  
**Tatiana Nogueira:** Opa, o que eu acho é que a gente pode avaliar esforço ali de eh, né, eh, que vocês estão nas outras escolhas, né, por isso que eu tô falando com vocês. Eh, às vezes eu confundo. Eu acho que vale a pena a gente avaliar o esforço de fazer algo mais simples e algo já completo ali. E aí quando eu digo completo é ah, colocando alçada, mandando e-mail, sei lá.  
   
 

### 00:14:28

   
**Tatiana Nogueira:** Eh, tal, eu acho que a gente vai no caminho mais simples mesmo, né? Tipo, só colocar para quem é dentro da ferramenta e quem é nível maior ali vai por fora ainda e em algum momento a gente prioriza, né? Mas eu acho que vale a pena a gente fazer o mapeamento do que que a gente quer,  
**Andre Da Silva Cardoso:** Sì.  
**Tatiana Nogueira:** Érica, e aí a gente vê ali com time o esforço, mas daí a gente alinha amanhã em par  
**Erika Miwa Takahama:** Mas Tá,  
**Tatiana Nogueira:** components,  
**Erika Miwa Takahama:** mas é, você acha que isso na primeira entrega tem que ser feito também,  
**Tatiana Nogueira:** dependendo do esforço, entendeu? Eh, eu acho,  
**Erika Miwa Takahama:** tá?  
**Tatiana Nogueira:** acho que alguma coisa mínima tem que ser feita de comitê, que daí já, porque a gente não pode fazer igual o MDO, entendeu? Tem que ser um pouquinho melhor. Então, o mínimo acho que a gente tem que fazer.  
**Erika Miwa Takahama:** É.  
**Tatiana Nogueira:** Eh, mas aí,  
**Andre Da Silva Cardoso:** Ja.  
**Tatiana Nogueira:** eh, provavelmente o todo não vai ser. E aí eu acho que você nem precisa perder tempo de fazer como que é esse todo. Pode só citar, tipo, ó, esse de home é assim, a ideia é a gente fazer igual.  
   
 

### 00:15:18

   
**Tatiana Nogueira:** Eh, mas a gente também queria ter um fluxo por eh Aí você pode deixar desenhar um slide explicando como seria, sabe? Não precisa ser protótipo.  
**Erika Miwa Takahama:** Não,  
**Tatiana Nogueira:** Eh,  
**Erika Miwa Takahama:** mas eh eu já tinha feito algumas telas principais desse do comitê.  
**Tatiana Nogueira:** né? Ótimo. Tá ótimo.  
**Erika Miwa Takahama:** Eh, mas só aproveitando para perguntar, Ronaldo, eh, como que é notificado as pessoas que precisam fazer a decisão do comitê?  
**Tatiana Nogueira:** Então,  
**Erika Miwa Takahama:** É tudo pelo por uma tarefa,  
**Ronaldo Dias:** É tudo por tarefa e tem distribuição,  
**Andre Da Silva Cardoso:** M.  
**Erika Miwa Takahama:** tá?  
**Ronaldo Dias:** né?  
**Erika Miwa Takahama:** É só porque a gente tava falando com o Flávio e o Flávio ele não usa o portal no dia a dia, né? Então, para ele para tomar para ele saber que existe uma tarefa de comitê para ele realizar ali é bem mais difícil, né? E aí a gente tá pensando se não faz sentido ter e-mail, alguma coisa no Slack, alguma coisa para notificar  
**Ronaldo Dias:** Pode ter. Acho que talvez por isso até em home.  
**Erika Miwa Takahama:** ele.  
**Ronaldo Dias:** Vocês viram que, por exemplo, a Laí fez análise e ela ficou responsável pelo comitê, porque eu acho que aí é papel dela, por exemplo, para acionar Amando, Flávio,  
   
 

### 00:16:13

   
**Erika Miwa Takahama:** Falar com pessoa.  
**Ronaldo Dias:** o Rômulo para garantir que eles participem. Eu acho que deve ser por isso,  
**Erika Miwa Takahama:** Tá,  
**Ronaldo Dias:** tá?  
**Erika Miwa Takahama:** tá, faz  
**Ronaldo Dias:** Aí a gente,  
**Andre Da Silva Cardoso:** Так.  
**Erika Miwa Takahama:** sentido.  
**Ronaldo Dias:** mas dá para pensar se a gente não manda um alguma comunicação ou se deixa realmente com quem pediu o comitê ficar como responsável.  
**Erika Miwa Takahama:** É,  
**Ronaldo Dias:** Aí não sei.  
**Erika Miwa Takahama:** acho que a versão mais simplesia tipo a pessoa responsável mesmo vai lá e cobra assim, mas o uma melhoria e futuro poderia ser avisar  
**Ronaldo Dias:** É,  
**Erika Miwa Takahama:** mesmo.  
**Ronaldo Dias:** é.  
**Erika Miwa Takahama:** Boa. Então é isso.  
**Ronaldo Dias:** Não é difícil mandar slack, tá? É mais fácil do que e-mail,  
**Erika Miwa Takahama:** É o é o Renan falou do notifitas,  
**Ronaldo Dias:** na verdade.  
**Erika Miwa Takahama:** alguma coisa assim,  
**Ronaldo Dias:** Isso.  
**Erika Miwa Takahama:** né?  
**Ronaldo Dias:** Isso.  
**Erika Miwa Takahama:** É,  
**Andre Da Silva Cardoso:** Вот  
**Ronaldo Dias:** Agora e-mail é mais complexo da gente mandar e-mail na Creditas.  
**Erika Miwa Takahama:** fechou.  
**Ronaldo Dias:** A plataforma de comunicação não foi feita para mandar comunicação interna,  
**Erika Miwa Takahama:** Entendi.  
**Ronaldo Dias:** só externa.  
**Erika Miwa Takahama:** Tá fechado,  
**Ronaldo Dias:** Então tem esse desafio.  
**Erika Miwa Takahama:** então. Valeu,  
**Ronaldo Dias:** Boa,  
**Erika Miwa Takahama:** pessoal.  
**Ronaldo Dias:** gente. Valeu,  
**Andre Da Silva Cardoso:** Valeu,  
**Erika Miwa Takahama:** 하.  
**Ronaldo Dias:** pessoal.  
**Andre Da Silva Cardoso:** pessoal, até mais. Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:17:15

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
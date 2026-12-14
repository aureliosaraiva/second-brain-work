# ð Observações  

 mai. 11, 2026

## Dependências Novo AE \<\> dados

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

Anexos [Dependências Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=NW5vaXNwOTdiaWxydWtyY2E3cWo5cHRxMTkgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1tZk3DAt8NtMiL4Ka2zMwZfVzeND1JhzCIQDH-0VWBu0/edit?usp=drive_web&tab=t.5e7nfkviehji) 

  
  

### Resumo

Reunião discutiu priorização de eventos de front-end para redução de custos e análise da jornada cliente.  
  
**Entrega e custos operacionais**  
A equipe revisou a estrutura de dados e a necessidade de reduzir custos no Redshift. Eventos de front-end foram identificados como principais geradores de despesas mensais.  
  
**Análise da jornada cliente**  
Discussões focaram na granularidade dos dados comportamentais e no uso do Segment para análise. Houve divergência sobre a relevância analítica dos dados de interface versus funis agnósticos.  
  
**Priorização e definição estratégica**  
A equipe decidiu definir quais eventos são críticos para análise. Ficou estabelecido o uso do Mixpanel para validar a integridade dos dados e priorizar eventos essenciais.

  
  

### Próximas etapas

  - \[Tatiana Nogueira, Lucas Satiro\] Estruturar Dados Faltantes: Reunir-se para definir quais dados são necessários e informar Daniely Luz Santos.
  - \[Daniely Luz Santos\] Enviar Esquemas: Enviar nome de todas as tabelas e esquemas para Luccas Speranzini.
  - \[Luccas Speranzini\] Definir Prioridade Analítica: Mergulhar na análise para definir a forma de acompanhamento e quais dados analíticos são críticos. Criar a sequência de steps agnóstica a canal.
  - \[Tatiana Nogueira, Lucas Satiro\] Rascunhar Proposta: Reunir-se para rascunhar uma proposta melhorada da árvore de dados. Enviar o rascunho para Luccas Speranzini.
  - \[Renan Santos\] Compartilhar Planilha: Enviar a planilha de mapeamento de eventos de front-end para Lucas Satiro.

  
  

### Detalhes

  - **Entrega da Estrutura de Dados e Feedback Inicial**: Daniely Luz Santos iniciou a reunião buscando entender o que a equipe sentiu falta, pois a estrutura de dados, incluindo a versão V0 das aplicações, já havia sido entregue, visando uma estrutura unificada para migrações futuras \[i\]. Renan Santos abordou a questão dos dados de front-end, mencionando que embora não seja ideal usá-los, é possível simular eventos por meio de integrações com o \*backend\*, o que proporciona maior consistência \[i, ii\].
  - **Custos e Priorização de Eventos de Front-end**: Daniely Luz Santos destacou que os eventos de \*front-end\* estão entre os 10 principais geradores de custo no Redshift da empresa e há uma meta de redução de custos de 40.000 por mês, portanto, a equipe precisava justificar o impacto e quais eventos específicos precisariam estar no ambiente analítico \[ii\]. A priorização de novos eventos de \*front-end\* dependeria do alinhamento com a única pessoa em CDP (Customer Data Platform) e teria que concorrer com o trabalho de sustentação que essa pessoa já executa \[iii\].
  - **Acompanhamento da Jornada do Cliente e Dados Comportamentais**: Tatiana Nogueira expressou a necessidade de ter mais dados da experiência do cliente além do funil, como o acompanhamento da jornada e o ponto em que o cliente desiste (dropa) em uma tela ou segue via autoatendimento \[iii\]. Ronaldo Dias levantou a questão de que os \*steps\* da aplicação (LOA) não informam se o \*lead\* de fato engajou na etapa ou se apenas viu a tela, sugerindo a necessidade de marcações mais granulares, possivelmente via \*backend\* \[iv, v\].
  - **Análise Comportamental e Segmentação**: Aurelio Saraiva sugeriu que a análise de dados comportamentais deveria ser feita através da segmentação (Segment), pois não é algo para ser monitorado diariamente, mas sim investigado quando há uma baixa na conversão do funil \[v, vi\]. Ronaldo Dias contrapôs que, embora a ideia inicial de usar a segmentação possa ser válida, atualmente há um desafio em cruzar os dados de métricas de usuário gerados no Segment com as outras bases de dados existentes, dificultando a correlação \[vi, vii\].
  - **Estratégia de Priorização para Ambiente Analítico**: Daniely Luz Santos confirmou que o cruzamento de dados, como o ID do usuário e o \*person ID\* (PSA), é possível e não é um grande obstáculo, mas reforçou a importância de entender quais \*use cases\* são críticos para o ambiente analítico \[vii\]. A equipe de Lucas Speranzini se comprometeu a criar um alinhamento claro sobre a forma como eles desejam analisar os dados, definindo o que é crítico e quais eventos devem ser priorizados \[xv, xvi\].
  - **Dados de Interface no Ambiente Analítico**: Lucas Speranzini discordou da ideia de que dados de interface (tela) não são necessários de forma analítica, argumentando que a capacidade de analisar o comportamento em tela é crucial, especialmente porque o funil será mais multicanal e com maior relevância na tela \[ix, x\]. Aurelio Saraiva esclareceu que a questão não é deixar de usar os dados de \*front-end\*, mas evitar construir o funil de conversão da esteira de autoatendimento baseado neles, mantendo uma visão agnóstica ao canal \[x, xi\].
  - **Processo de Priorização e Definição de Eventos**: Lucas Speranzini e Daniely Luz Santos concordaram que o ponto crucial é o que a equipe analítica precisa definir: especificar quais eventos eles querem e justificar a necessidade de liberá-los no ambiente analítico devido aos custos \[xii, xiii\]. Lucas Satiro sugeriu refinar a "árvore" de acompanhamento de jornada para focar primeiro em uma sequência de \*steps\* agnóstica ao canal, e então correlacionar isso com as telas \[xvii, xviii\]. Daniely Luz Santos endossou o uso do Mixpanel para que a equipe defina os eventos necessários e verifique a integridade dos dados e das chaves \[xviii\].
  - **Próximos Passos e Uso das Tabelas Entregues**: Renan Santos informou que o mapeamento dos eventos de \*front-end\* voltados para design e produto, que serão enviados ao Mixpanel, já foi iniciado \[xix\]. Lucas Satiro confirmou que já possui acesso às tabelas liberadas pelo time de Daniely Luz Santos, mas que elas não estavam sendo usadas porque se assemelham ao que já estava disponível para o funil e a prioridade era a visão de telas \[xxi\]. O grupo combinou que Lucas Satiro e Tatiana Nogueira iriam se reunir para refinar uma proposta de eventos antes de encaminhá-la para Lucas Speranzini e o time de Daniely Luz Santos \[xix\].

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8_pijnnUrqvNxK_FAxHVDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 11 de mai. de 2026

## Dependências Novo AE \<\> dados - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** E aí, eh, eu queria entender um pouco do que que vocês sentiram falta, assim, porque a gente já, na teoria, a gente já entregou todas essas, inclusive naquele papo nosso, a gente entregue já as low application. Só repara que o Aurélio vai me xingar aqui, que a gente trouxe também não me xingue. É só pra gente ter a mesma estrutura depois no futuro para autofim, para quando vocês migrarem eu nem me preocupar, nem ter salas, não me envolvam, o dado já tá disponível, tá? Então a gente já trouxe a V0 também,  
**Aurelio Saraiva:** Senhor  
**Daniely Luz Santos:** não de proposta, né?  
**Tatiana Nogueira:** quer falar, Renan.  
**Renan Santos:** Eu ia falar daquele primeiro assunto lá, mas vocês já foram para outro caminho. Acho que eh sobre a questão do front ali, tá? A gente tem dados do usuário em tela, frontcha. Eu concordo com aell, não é o ideal a gente ficar usando esses dados. Eh, mas a gente consegue simular algumas dessas coisas com integrações com backend. Então, pessoa olhou parcelas, ele faz uma requisição pro back, a gente tem essa informação no backend. Pessoa selecionou uma parcela, algo desse tipo assim, tipo, eh, você consegue simular, tá?  
   
 

### 00:01:07

   
**Renan Santos:** Só teria que entender que eventos são esses que vocês precisariam para ter uma funco mais detalhada, se é necessário, e se isso já é um evento de backend,  
**Daniely Luz Santos:** Eu  
**Renan Santos:** tá? Se já existe, não, tem opções via back end, tá? Para conseguir, que daí é bem mais consistente do que pegar eventos de fronte também. M.  
**Daniely Luz Santos:** queria acrescentar aqui na parte do de fronte, que é a gente trouxe, né, acho que vocês foram o único case que a gente tem de evento de fronte. E aí, se for trazer, gente, eu só preciso alinhar muito bem sobre os ganhos, porque hoje o evento de fronte de vocês tá entrando no nossos top 10 consum geradores de custo no headshift. A gente tem uma meta aí de reduzir 40.000 por mês em headshift. Então não é a ideia, a gente não é matar esses eventos de fronte nesse momento, não, de maneira alguma. Mas a gente precisa saber muito bem o impacto, porque que vai precisar desses eventos dentro do ambiente do Rift e a quais são os eventos. Acho que da vez que foi priorizado, né, o Decker trouxe exatamente quais que precisariam estar no ambiente. E aí aquela curva que a gente teve no passado de ter um processo de evolução, né, que fazer a toda a construção, a gente não teria que passar, seria algo bem mais fácil.  
   
 

### 00:02:21

   
**Daniely Luz Santos:** Eu só preciso priorizar aqui. E também aí na questão de priorização, eu preciso alinhar aqui. Eu não conseguiria dar um prazo de priorização, porque a gente tem uma pessoa em CDP hoje, né? Então, precisaria priorizar com base em tudo que essa pessoa tá executando e entraria junto com a sustentação que ela tem que fazer pro ambiente. Gente,  
**Tatiana Nogueira:** Tá. Eh, bom, acho que Zé, não sei se você parou para estruturar ali quais dados a gente precisa ter, mas senão eu sento com Zé e te trago direitinho, tá Dani? Mas o que eu senti falta mais agora assim, funil, beleza, a gente tá conseguindo acompanhar. Eh, e o ponto é tá do melhor formato ou não? Aí entendo que não, que por enquanto o Zé tá puxando, fazendo o puxadinho, mas que você já criou a estrutura e dá pra gente começar a consumir dela. Acho que esse é um ponto, Zé. O outro é como é que eu consigo ter o acompanhamento do cliente na jornada, não só funil. Então, ah, ele dropou uma tela, ele eh ele ele seguiu via auto serviço, não seguiu viaer eh então acho que a gente precisa ter mais dados ali da experiência do cliente e não só o funil, se ele foi de uma etapa para outra, né?  
   
 

### 00:03:27

   
**Tatiana Nogueira:** E eu não sei de novo, né, a minha falta de conhecimento, o quanto é envolve vocês ou outro time aqui que eu não sei, mas é, se você tiver mais detalhes, daí vale a pena depois que todo mundo falar a gente passar aqui nos itens. Fala aí, Rou.  
**Ronaldo Dias:** Boa. Eu ia talvez um pouco na na linha que o Renan comentou ali, eh, e também um pouco da provocação do do Aurélio, se a gente deveria ter evento de fronte, né? Porque o Fronte tá muito associado com a tela, né? Mas hoje trazendo um exemplo, talvez a gente teria que olhar pro use case e a pergunta que a gente quer responder, né? Então, por exemplo, hoje só com os steps da Lap eu consigo saber se o lead ele é elegível aquela etapa. Não, se de fato ele engajou nela, né? Eh, eu vou saber se ele seguiu, mas se ele viu a tela, não fez nada, ou se ele não viu a tela, eu não consigo responder, tá? Esse é um dos exemplos ali do da escolha da proposta, por exemplo. Eu não sei se o usuário viu a proposta e não gostou e por isso ele não seguiu, ou se ele não viu a proposta e por isso ele não seguiu, né?  
   
 

### 00:04:37

   
**Ronaldo Dias:** Eh, será que a nossa a gente não deveria ter algum tipo de marcação? mais ou menos como o Reno disse ali de back end. Aí acho que aqui eu ponto talvez uma discussão em conjunto por de como a gente poderia fazer esse tipo de coisa, porque eu não acho que é necessariamente um step da L application, porque é uma é uma granularidade menor, né, eh, do que um step. E, por exemplo, se o usuário viu as condições, isso é algo que pode acontecer em qualquer interface que ele possa ter lidando com a gente na web, eh, sei lá, via um agente ou até mesmo com com um consultor, a gente tem entregue as condições para ele. Existe algum, seal, a gente pensa em alguma forma para resolver esse tipo de us case, sabe? Eh, eu não sei se a gente tem alguma estrutura genérica que daria para usar, que para mim step não seria para isso, né? Não sei a visão. Só visão. E Auréli, que você  
**Aurelio Saraiva:** Eh, provavelmente seria o segment pra gente olhar esse ponto,  
**Ronaldo Dias:** acha?  
**Aurelio Saraiva:** tá? Porque eh, isso aí é uma análise comportamental, né, do cliente, né? Não é algo que eu, na verdade, não é algo que eu imagino a gente fica olhando todos os dias, assim, eu olho de tempos em tempo, quando analiso, né, e acompanho porque eh e não um ambiente analítico,  
   
 

### 00:05:47

   
**Ronaldo Dias:** Ah.  
**Aurelio Saraiva:** né, para acompanhar, por exemplo, conversão da tela, né? Então assim, dado uma dado uma uma baixa no número da conversão em alguma parte do funil, né, ou uma melhora, eh eu vou investigar o por aquele olhar, eu vou investigamental. Aí eu quero entender o que acontece no lado do usuário, seja no ambiente via chat, seja no mobile, seja no no lform, coisa assim, sabe? Então, eh, eu vejo pelo menos pelo menos por essa ótica, tá?  
**Ronaldo Dias:** Tá? Eh, a gente trazendo us case de de como a gente lidou em home,  
**Aurelio Saraiva:** Ok.  
**Ronaldo Dias:** tá? Porque hoje segment pode ser que tenha evoluído alguma coisa, mas eu conheço aqui a gente tem um desafio que a gente consegue colocar o dado tá lá exposto pra gente poder acompanhar, mas esse dado ele não cruza com outras bases que a gente tem. Então é difícil o não ter um caminho conhecido ali para cruzar o dado que a gente gerou de métrica de usuário no segment com o restante da das bases que a gente tem aqui. Tem uma chave pra gente relacionar fácil. Eh, então talvez acho que a gente volta na ideia inicial, talvez do segment, mas talvez menos associado a tela, page viw e mais talvez a marcos temporais, marcos específicos que a gente quer acompanhar, né?  
   
 

### 00:07:01

   
**Ronaldo Dias:** Mas aí hoje a gente esbarra nesse desafio que eu citei. Não sei se tem Dani alguma coisa, tem algum ID, alguma forma que eu consigo relacionar, por exemplo, uma low application com uma marcação que a gente realizou no segment ou eu  
**Daniely Luz Santos:** Eh,  
**Ronaldo Dias:** teria que mandar uma variável nesse evento do segment para poder cruzar.  
**Daniely Luz Santos:** quando não tem sim,  
**Ronaldo Dias:** Como que seria isso?  
**Daniely Luz Santos:** porque a primeira coisa que a gente faz é criar o ID que hoje utiliza também a PSA. Então a gente tem alguns identificadores o ID do usuário como o Renan trouxe, já consegue fazer essa integração e a gente consegue fazer depois esse depara desse ID do usuário com a person porque a gente também é, né, agora cruza com a person. Então isso não não vejo um grande gap, mas eu gosto muito do ponto que vocês trouxeram, que é da gente entender quais os cases que são críticos que precisariam estar no ambiente analítico. Assim, acho que é sabendo o que que a gente dando um exemplo para vocês, em benefícios, a gente levou dois eventos só, mas esses dois eventos eram crítico para eles saberem o comportamento na tela desses eventos e também o fato de que acho que ele não tinha, ele não gerava eventos ali naquele primeiro momento também pro back end.  
   
 

### 00:08:13

   
**Daniely Luz Santos:** Então a gente consegue, conforme vocês priorizarem a gente consegue trazer. E aí, só entendia depois entender também, já que já vai passar pro Lucas, já vou jogar a bola pro time de alta aqui, entender um pouquinho sobre essa solução provisória e ver como que a gente consegue apoiar aqui com essas tabelas que a gente entregou, o quanto que a gente consegue apoiar e também assim o ponto que a gente discutiu que é a ideia é vocês começarem a usar esses dados, depois a gente pode ir produtizando, gerando as deliveries conforme vocês entenderem que são tabelas que ah, isso aqui é uma tabela que realmente faz sentido. já ser dessa forma e tudo mais. Isso porque vai ser tudo muito novo agora, né, nesse novo ambiente da jornada.  
**Ronaldo Dias:** Eh, Daniel, o pessoal tá usando a replicação do events. Então, a gente tem eventos eh de step,  
**Daniely Luz Santos:** Ah, a gente é só que ela é mais cara,  
**Ronaldo Dias:** que muito provavelmente foi a mesma fonte que vocês utilizaram para montar as tabelas.  
**Daniely Luz Santos:** tá gente? Depois eu vou lá botar agora. Vou fazer rateio,  
**Ronaldo Dias:** Ah.  
**Daniely Luz Santos:** eu boto lá no no dado do Lucas depois. É brincadeira, mas a gente já liberou todas, então já tá tudo estruturado, colunar, tipo, acho que tem uma que é um Jzon grandão, a gente já estruturou que a Lon Application V1, já tá tudo estrutur estruturada com todas as partes de qualidades aí.  
   
 

### 00:09:32

   
**Daniely Luz Santos:** Lucas, eu vou te mandar também. Eu mandei aqui no chat, mas eu te mando o nome de todas aqui. Onde que tá? Quais são as esquimas para facilitar?  
**Luccas Speranzini:** Eh, ô Daniel, não sei te responder essa sua pergunta aí, não sei se Ronaldo te respondeu, mas enfim, eu ia eu ia falar outra coisa aqui. Eh, eu escutando vocês, eu acho que eu concordo com tudo que foi falado aqui. A única parte que talvez eu não concorde muito é que, eh, a gente não precisa do dado de interface de forma analítica, assim, eu acho que na verdade precisamos, tá? Concordo com a árvore mental. ali, Aurélio, que você comentou. Primeiro eu vou olhar o step que tá caindo conversão, depois eu vou analisar, mas eu tenho que ter capacidade de de olhar as o comportamento em tela dos clientes de forma analítica aqui, tá? Eu eu acho que isso aqui deveria ter um dado eh em ambiente analítico pra gente poder analisar quando a gente quiser. E e é só só isso que eu quer queria garantir, tá? Eh, essa é uma dor que a gente sempre teve e ela não era tão grande no passado porque a nossa jornada não era em tela e a gente quer que ela seja muito mais em tela.  
   
 

### 00:10:52

   
**Luccas Speranzini:** Então, o nosso funil vai ser muito mais em tela, ele vai ser muito mais multicanal, mas ele vai ter muito mais relevância em tela também. Então a gente precisa ter essas esses eventos sim na no ambiente analítico. Então acho que o ponto ali crucial é o que o Ronaldo tava trazendo, como é que a gente consegue lincar a os dados da esteira com os dados do de interface, que hoje a gente fala de tela, mas poderiam ser qual quaisquer dados de interface. Depois a gente vai ter que linkar isso com dados de transcrição de conversa, né? Depois, enfim, a gente vai lincando, mas tem que ter essa capacidade e e acho que sim, a gente pode ir priorizando por is case, mas a gente tem que nascer com a com a com a cabeça de que isso tem que ser um dado analítico na minha cabeça, tá?  
**Aurelio Saraiva:** Eh, que eu comentei ali sobre a parte de telas, ô Lucas, assim, não é que a gente não vai usar esse dado, tá? O meu ponto é, eu não acho que a gente tem que construir uma funil de conversão, tá? Aí é um ponto que é assim, eh, colocar eh eventos de frontend para analisar a conversão de uma funil da esteira de autoecit.  
   
 

### 00:12:13

   
**Luccas Speranzini:** Não, não, não, não,  
**Aurelio Saraiva:** É muito, é muito nesse sentido, sabe? Não é que a gente não vai olhar probabilidade front,  
**Luccas Speranzini:** não.  
**Aurelio Saraiva:** a gente deveria estar olhando, tá? Por que que eu tô comentando isso? Por quê? Porque se eu mudar de canal, aquela informação eu começo a então eu preciso olhar ela de uma forma agnóstica,  
**Luccas Speranzini:** Sim.  
**Aurelio Saraiva:** né? A canal, né? Claro. Aí depois eu tenho as particularidades, eu posso ter uma visão do da web, visão do chat, né? E aí eu tenho esses outras métricas,  
**Luccas Speranzini:** Угу.  
**Aurelio Saraiva:** né, de comportamentais aí, né, que para para auxiliar, tá? Eh, e aí o ponto que aí do analítico ali da do dos frontend ali, né? Eh, assim, a gente pode mandar esses eventos tranquilamente, tá, Lucas? Pra gente problema. O custo pra gente ali cadastrar isso aí é tranquilo, tá? Eu acho que aqui o custo eh não tá em disponibilidade esses eventos, sim.  
   
 

### 00:13:00

   
**Aurelio Saraiva:** Eh,  
**Luccas Speranzini:** Угуm.  
**Aurelio Saraiva:** liberar eles no ambiente analítico, tá? Eh, pelo custo, que é o que a Dani comentou ali, né? Ou seja, para cada evento desse aí, né? a gente vai ter que justificar bem o por que a gente precisa desse evento num ambiente analítico, né? E eu acho que e aí depois outro ponto ali que é cruzar esse evento, né, com a jornada que o Ronaldo até tinha comentado ali, né, com a LCA, eu acho que esse também é um problema que a gente resolve fácil, tá, Ronaldo? Cruzar o evento do frontend, cruzar o evento com internacional, isso a gente resolve. Então assim, o maior ponto aqui é a gente especificar qual que é os eventos que a gente quer, tá? E e alguém assinar o cheque.  
**Luccas Speranzini:** Так.  
**Daniely Luz Santos:** a gente já traz com a tag de auto e aí tá eh tá tudo certo. Mas eh brincadeira à parte aqui, gente. É, só queria alinhar o processo aqui, até porque a Tati trouxe aqui que, né, para ela é meio confuso. É o ambiente analítico, se traz fazer o dado do ambiente analítico.  
   
 

### 00:13:59

   
**Daniely Luz Santos:** Todo dado, na verdade, a gente traz com priorização. A gente não decide o que a gente vai trazer por nós mesmos, tá gente? Então, só para deixar claro isso. Então, tudo vocês precisam trazer pra gente.  
**Luccas Speranzini:** M.  
**Daniely Luz Santos:** Eh, o que tava priorizado pra gente era os dados do back end, que foi da da LOA. Inclusive, queria dar um parabéns meu time aqui, que a gente cumpriu o prazo dia primeiro de abril lá, que vocês pressionaram a gente já tava desde a primeiro de abril. disponível. Mas quando a gente fala de front end, é realmente essa, só deixar aqui todo mundo na mesma página, vocês precisam trazer pra gente justificar bem cases e a gente aí a gente consegue trazer ele bem estruturado para vocês, tá? Então é só deixar repetir isso que é precisa ser priorizado, precisa levantar a mão, trazer quais são os eventos. A gente não vai trazer iss do jeito que tá. Eu tô até abrindo aqui para confirmar, mas eu acho que a gente tem a lap também entre os dados que o time eh tá mandando no frontend. Eu antes de entrar aqui eu tinha visto, tava olhando o que que tava chegando, que eu achei que no na sexta-feira o Thiago tinha trago, eu achei que era algum problema da segment que vocês estavam puxando.  
   
 

### 00:15:11

   
**Daniely Luz Santos:** E aí eu acho que a gente tem aqui a lapalho.  
**Tatiana Nogueira:** Tá aí, Dani, não sei se eu me perdi porque eu saí de férias próximo da entrega e tal, mas aí quem que foi do seu time? Só para eu saber também, só para eu saber com quem que eu posso falar.  
**Daniely Luz Santos:** Quem que foi do meu time que desculpa?  
**Tatiana Nogueira:** Quem plantou esses dados de funil?  
**Daniely Luz Santos:** Ah, os dados que foram liberados foram foi o time de originação, nosso, a gente tem um time de que só foca pro dado de originação. E aí é principalmente a Elisama que disponibilizou ali dentro do  
**Tatiana Nogueira:** Tá bom. Não cheguei a falar com ela. Tá bom. Eh, beleza.  
**Daniely Luz Santos:** ambiente.  
**Tatiana Nogueira:** Porque daí assim tem o canal ali de dados, né, que a gente criou do novo Aut. Então, acho que a gente pode tentar centralizar lá, porque, por exemplo, vocês correram, correram, entregaram e a gente não tá usando ainda, né? Então, eh, falha de comunicação aqui,  
**Daniely Luz Santos:** A gente tem preciso melhorar também a nossa comunicação.  
**Tatiana Nogueira:** não é? Não,  
**Daniely Luz Santos:** A gente já tem que já sabe disso também.  
   
 

### 00:16:03

   
**Tatiana Nogueira:** acho que todo mundo, né? Acho que é um ponto de dor de todo mundo, mas não tem problema. A gente se alinhando daqui daqui paraa frente, tá ótimo. Eh, e aí, Zé? Então, vamos se alinhar aqui para ter tudo certinho e trazer pro time da Dani. Foi, foi ótimo você trazer esse ponto, porque eu tava muito no viés de tipo, Dani, me fala aí, eh, estamos fazendo uma nova arquitetura, qual que é o melhor formato? Me conta aí. Mas eu tô entendendo que a gente também tem que trazer isso para vocês,  
**Luccas Speranzini:** É isso.  
**Tatiana Nogueira:** né? Yeah.  
**Luccas Speranzini:** Ô, ô, ô, Zé, posso pular aí na sua frente?  
**Lucas Satiro:** Pode, pode sim.  
**Luccas Speranzini:** Desculpa. V, vamos fazer o seguinte. Eu acho que tem meia culpa aqui product analytics, assim, eu acho que eh e eu me incluo, tá? Eh, talvez eu seja o maior responsável, eh de não ter claramente ah a forma como a gente quer analisar esses dados e o que que é crítico pra gente. Então eu eu acho que isso é o que tá faltando e o trabalho de vocês fica muito mais difícil a partir daí, né?  
   
 

### 00:17:01

   
**Luccas Speranzini:** Então vamos vamos focar aqui essa semana. Eh, e eu vou mergulhar aqui nisso porque acho que isso é super crítico e realmente acho que a gente meio que falhou aqui nos últimos meses em ter clareza disso, em criar os usas, criar fazer acho que stress teste aqui da forma como a gente quer analisar e tentar colocar isso numa linha do tempo, no que a gente prioriza primeiro e depois como a gente vai querer seguir, já conseguir ter uma visão disso nos próximos meses. Então, acho que esse é o trabalho que a gente tem que fazer aqui, eh, antes da gente sair fazendo qualquer coisa aí, tá? Acho que o do que eu senti da conversa é, cara, estamos preparado, eh, estruturalmente para fazer o que vocês quiserem. Vocês estão falando isso pra gente. Agora, a gente precisa ter claramente qual quais são os pontos. Então tá muito mais aqui do do lado analítico pra gente ter clareza e aí depois a gente corre atrás com essa foto aqui do que a gente precisa fazer.  
**Lucas Satiro:** É, eu acho que aqui o que eu ia fazer, esperanzinha, até para ver se é isso o caminho certo também, eu ia mostrar a árvorezinha que a gente tem como base para do que a gente quer ter como dado aqui para acompanhar a jornada.  
   
 

### 00:18:19

   
**Lucas Satiro:** Aí eu ia passar para você, Dani, tipo, o que que é cada coisinha, o que que a gente pretende ver. eh que seria ali da das partes de tela. E aí a gente dá uma até consegue priorizar quais seriam essas page principais aí pra gente.  
**Tatiana Nogueira:** Acho que é isso. Acho que a gente pode fazer uma proposta para você, Lucas Esperanzine.  
**Lucas Satiro:** M.  
**Tatiana Nogueira:** A gente, eu e o Lucas aqui, a gente se reúne hoje, Lucas, manda primeiro e aí depois você também pensa aí que você tá umas sugestões legais e aí a gente chega na proposta final para trazer pr pro time da Dânia. Ô Lucas, você tem já essa aquela arrvorezinha aí para mostrar pra gente? Porque daí só passa aqui nesses últimos minutinhos e vê se é mais ou menos isso, Dani, que você tava esperando.  
**Luccas Speranzini:** É só tem um ponto nessa árvore que o Zé vai mostrar, é que ela tá eh pensada na tela e não tá pensada nas steps.  
**Lucas Satiro:** Так.  
**Luccas Speranzini:** Então, na verdade, eu acho que tem que ser um pouquinho diferente só. E aí, por isso que eu que eu tava querendo fazer um trabalho antes de mostrar, que é vamos criar a funil. Funil é ruim, né?  
   
 

### 00:19:19

   
**Luccas Speranzini:** Mas vamos criar a sequência de steps agnóstica canal primeiro no nível de de detalhamento que a gente precisa. E aí uma ramificação disso é a correlação dessa sequência de steps com as telas, que é o que o Zé já tem preparado. Então, acho que só tem que ter uma uma visão anterior a essa. E aí acho que ajuda, entendeu?  
**Daniely Luz Santos:** Eu acho que o caminho,  
**Luccas Speranzini:** Falei dentro.  
**Daniely Luz Santos:** para mim faz sentido essa visão e aí fazer isso na mixpen porque daí lá até vocês vão conseguir saber todos os eventos que vocês vão precisar, vocês fazendo ali dentro do ambiente da Mixpan. E também a gente vai saber se para esses eventos, se a gente tem lá dentro do detalhe a LAP, a o ID da person, se tá todo completo, se ele entra dentro do nosso ambiente e consegue ser cruzado facilmente. Então acho que se assim, pensando até mesmo na no alinhamento, se fizer dentro da mixpion para mim já funciona bem assim, gera lá o que vocês acham que deveria ser o ideal. E aí com isso vocês conseguem gerar ali dentro da mixpanel quais são os eventos que vocês precisam e a gente consegue olhar a fundo dentro desse evento o que que precisaria fazer aqui, eh, se tem todas as chaves e tudo mais.  
   
 

### 00:20:41

   
**Daniely Luz Santos:** M.  
**Renan Santos:** Acho que mais pro Lucas aí a gente já tem um mapeamento mais voltado para design, tá? Análise de design, produto ali dos eventos de fronte, esteira do usuário que vão pro mixpel, tá? A gente ainda não envia esses eventos, não vai achar eles no mixpen ainda. A gente tá tá no nosso backlog aqui passar e enviar, tá? Essa integração do front, mas o mapeamento dos eventos a gente já iniciou, então a gente já sabe do lado de design quais são os eventos que a gente quer. Se tiver algo adicional talvez já vale incluir esse mapeamento, tá? eu vou te mandar a planilha ali e enfim, nas próximas conversas de consagu também, Lucas Zé, no caso.  
**Tatiana Nogueira:** Boa. Então, fechado. Eh, Lucas, Sátiro, vamos se juntar só pra gente tentar fazer um esbocinho um pouquinho melhor, daí a gente manda pro Esperanzini para já evoluir essa semana. E aí, Dani? Eh, acho que a gente, se eu não conseguir antes, tem as reuniões de quinta, que daí eu tava de quinta à tarde, que eu já tinha pedido para algumas pessoas de lá criarem o roadmap de que que vocês precisam fazer, quando vão fazer, né?  
   
 

### 00:21:51

   
**Tatiana Nogueira:** Então, do seu lado acho que não tem muito essa necessidade, mas eh que acho que a gente tá, você tá dependendo da gente mandar para você, mas dos demais a gente tá pedindo isso e aí eu acho que não envolve você, então, né? Eu pedi ali pro Max, por exemplo, pedi pro pra Marina, pedi quem mais? Fabrício. Então tem algumas outras pessoas, mas aí eu acho que não é com você, né?  
**Daniely Luz Santos:** Aí eu acho que só só vale vocês também começarem a entender, tipo, ah, cruzamentos que precisam fazer sempre. Então, ah, a gente tá usando a Luan Step com a Luan Application para fazer isso. Aí talvez a gente pode construir alguns produtos para que vocês não precisem se preocupar com esses joints, alguma coisa mais complexa. A gente pode tentar também pensar aqui. Aí depois eu mandei pro pro Lucas, acho que quase toda, só faltou a notes, mas ela não é relevante agora porque não vai ter notes de de consultor nesse momento, mas eu mandei todas as tabelas que a gente liberou. E aí, eh, Tati, você fala para mim o que que você precisa a mais  
**Lucas Satiro:** Não, elas em si eu já tinha pego, eu já peguei até o acesso a elas,  
   
 

### 00:22:53

   
**Daniely Luz Santos:** ali.  
**Lucas Satiro:** mas eu tava entendendo que elas eram mais o que a gente já tem hoje no funil e por isso que eu acabei não colocando elas no acompanhamento, tá? Foi por isso, foi esse o único motivo da gente não tá utilizando elas ainda, eh, por uma questão de que a gente precisava dessa visão mais voltada para telas, tá? Mas ali para mim tava para mim tava OK.  
**Daniely Luz Santos:** Ah, já ela.  
**Lucas Satiro:** Eu já tava com acesso, já tava tudo certo, tá?  
**Daniely Luz Santos:** É,  
**Lucas Satiro:** Mas realmente o  
**Daniely Luz Santos:** eu ia pegar aqui até no no redest para ver se tinha alguém que já tava usando,  
**Lucas Satiro:** complemento,  
**Daniely Luz Santos:** porque eu tava me sentindo uma falha aqui.  
**Lucas Satiro:** não, não.  
**Daniely Luz Santos:** Então  
**Lucas Satiro:** Isso daí já foi pego.  
**Daniely Luz Santos:** beleza,  
**Lucas Satiro:** Eu até já passei aqui pra galera de analítics, para todo mundo já pegar o acesso também. é muito mais uma questão de que a gente não precisa dessa ramificação a mais de de  
**Daniely Luz Santos:** perfeito.  
**Lucas Satiro:** informação para para ter ali a história inteira, sabe? Mas é  
**Tatiana Nogueira:** Boa.  
**Lucas Satiro:** isso,  
**Tatiana Nogueira:** Combinado.  
**Daniely Luz Santos:** Beleza,  
**Tatiana Nogueira:** Obrigada, gente. Boa semana.  
**Daniely Luz Santos:** valeu, gente. Ciao.  
**Tatiana Nogueira:** Tá.  
**Daniely Luz Santos:** Ciao.  
**Lucas Satiro:** tchau.  
   
 

### A transcrição foi encerrada após 00:23:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
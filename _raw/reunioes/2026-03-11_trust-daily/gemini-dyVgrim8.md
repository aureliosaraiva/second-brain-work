# ð Observações  

 11 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMTFUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.aqozznkwwon) 

  

### Resumo

O encontro cobriu o progresso da Tarefa 2596, com sugestão para quebrar tarefas grandes no Jira e a resolução de acúmulo de eventos em produção.  
  
**Status da Tarefa 2596**  
A Tarefa 2596, que envolve alterações biométricas e nomenclatura, está em progresso, e o desenvolvedor subirá o PR em ondas para facilitar a revisão. A duplicação de um enum será corrigida, e o trabalho será dividido em vários cards no Jira para melhor representação do estado real.  
  
**Atualizações de Biometrias e Eventos**  
As 3 biometrias para o time Decision foram concluídas e serão enviadas para abertura de chamado, juntamente com a implementação do worker para publisher e publicação de eventos. Foi levantada preocupação com o acúmulo de mais de 400 eventos de provider em produção, o que requer a exclusão das mensagens antes de ativar o listener.  
  
**Revisão e Nivelamento de Entendimento**  
As revisões de PRs para components e Trush Apps estão em andamento. O checkpoint foi fundamental para nivelar o entendimento do grupo sobre as pendências, e o projeto está em sua fase final.

### Detalhes

  - **Status da Tarefa 2596 e Nomenclatura**: Thiago Lobo Da Silva informou que subiu o \*vendor\* e conversou com Henrique Luiz Sousa e Luiz Morais sobre incluir itens dentro da tarefa 2596, que está em progresso, especialmente sobre nomenclatura e alterações biométricas. Eles também abordaram uma duplicação de \*enum\* que Thiago Lobo Da Silva irá corrigir, planejando subir o \*pull request\* (PR) em ondas para facilitar a revisão, com expectativa de subir alguns PRs relacionados à tarefa hoje. Gustavo Akira Uekita sugeriu que, para tarefas maiores, seria melhor quebrar o trabalho em vários \*cards\* no Jira para garantir que o \*board\* represente fielmente o estado real de cada tarefa ([00:03:18](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.pcvh83gzat8r)).
  - **Duplicação de Tarefas e Uso do Jira**: Thiago Lobo Da Silva concordou com a sugestão de Gustavo Akira Uekita sobre a duplicação de tarefas para maior fidelidade do \*board\* e irá duplicar a tarefa 2596, alterando o título e a descrição. Luiz Morais pediu para Thiago Lobo Da Silva priorizar o envio do PR da duplicação para que eles possam incorporá-lo na \*task\* atual ([00:04:59](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.8sl523ox4c9x)). Gustavo Akira Uekita reforçou que a dica de quebrar tarefas em vários \*cards\* no Jira se aplica a tarefas maiores, facilitando o acompanhamento e a distribuição de trabalho ([00:06:01](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.edydvgy2h7z4)).
  - **Atualizações de Luiz Morais**: Luiz Morais informou que concluiu a tarefa relativa aos métodos do \*vendor\* no \*orchestrator\*, que agora está em "Done". Eles também estão trabalhando em uma tarefa de métricas, que está em progresso; uma parte dela depende da entrega de Thiago Lobo Da Silva, mas a outra parte está sendo adiantada para evitar impedimentos ([00:06:52](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.wojvr4r95q2e)).
  - **Criação de Biometrias e Eventos em Produção**: Gustavo Akira Uekita está trabalhando na criação de biometrias, tendo finalizado as três biometrias para o time de Decision, e irá enviá-las para que o chamado seja aberto ([00:06:52](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.wojvr4r95q2e)). Eles já implementaram o \*worker\* para a funcionalidade de \*publisher\* e a publicação de eventos, resultando em mais de 400 eventos de \*provider\* acumulados em produção ([00:08:14](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.83s040ffzm2b)).
  - **Preocupações com Acúmulo de Mensagens e Documentação**: Gustavo Akira Uekita enfatizou a necessidade de apagar as mensagens acumuladas antes de colocar o \*listener\* para funcionar em produção, pois o acúmulo pode causar sujeira e uma carga inesperada. Eles alertaram para que, ao subir um \*scheduler\* ou \*publisher\* antes do \*listener\*, é crucial lembrar de apagar as mensagens existentes para evitar degradação. Além disso, Gustavo Akira Uekita está revisando e atualizando as documentações relativas ao \*orchestrator\* ([00:08:14](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.83s040ffzm2b)).
  - **Revisões de PRs e Nivelamento de Entendimento**: Gustavo Akira Uekita mencionou que estava fazendo revisões de PRs, principalmente para o pessoal de \*components\* e em \*Trush Apps\*, ressaltando que a maioria dos PRs é pontual e importante. Luiz Morais notou que o \*checkpoint\* foi importante para nivelar o entendimento sobre as pendências discutidas. O grupo concluiu que não há muito mais a ser feito no momento, já que o projeto está em sua fase final ([00:09:35](https://docs.google.com/document/d/1pE3uE5PkILzjllfIvpzPC24CZBb0islhfatdyVgrim8/edit?ouid=108913238464406425154#heading=h.k6nr17eyvfit)).

### Próximas etapas sugeridas

  - Thiago Lobo Da Silva irá duplicar a tarefa 2596 e alterar o título e a descrição, para que cada card represente uma única tarefa.
  - Gustavo Akira Uekita irá enviar a última biometria para o Zagueta para que possam abrir o chamado patrão zun.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=QsEs7d7IzISlKJYKVzI9DxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 11 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** pretenda me aprofundar isso pra gente começar a bom dia, Thaago.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Atvez o bord da beleza e você a gente consegue  
**Thiago Lobo Da Silva:** Beleza?  
**Gustavo Akira Uekita:** terilidade  
**Thiago Lobo Da Silva:** Tudo certo?  
**Gustavo Akira Uekita:** tranquilo.  
**Thiago Lobo Da Silva:** Acreditas.  
**Gustavo Akira Uekita:** Sabe, a gente tem a noção de velocidade do da para de boca e  
**Thiago Lobo Da Silva:** Show.  
**Gustavo Akira Uekita:** falar assim, não acho que fazer e daí efetivamente a gente consegue em 95% de fazer isso. É bastante diferença. Então é é esse uma movação que poder a partir disso consegue passando até com mais segurança ali que basicamente sabe então é mais uma relação de não pode fazer também assim uma parada uma semana que fala é assim como disse de médica Hum.  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** braço. Cara, obrigado.  
**Luiz Morais:** Bom dia. Bom dia, Ja.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Bom dia. Bora começar dele então, pessoal. Bora  
**Henrique Luiz Sousa:** Bora.  
   
 

### 00:03:18

   
**Gustavo Akira Uekita:** lá. É beleza, pessoal. Começar na da começar da direita pra esquerda.  
**Henrique Luiz Sousa:** lá  
**Thiago Lobo Da Silva:** ontem subiu.  
**Gustavo Akira Uekita:** Hen tá vazando seu áudio.  
**Thiago Lobo Da Silva:** Beleza. Ontem eu subi lá, né, o o vendor, acho que a gente tem muitação bem legal lá sobre nomenclatura e onde deveria estar na arquitetura. Ã, mas nada relacionado aquela tarefa, né? Então, hoje de manhã, eh, com os dois aprovos, eu fiz o merge e também conversei com o Henrique, com o Luís ontem pra gente, eh, colocar algumas coisas dentro dessa tarefa 2596 que tá em progresso, principalmente sobre nomenclatura, né, e algumas alterações vai ter no biométrica ali também por conta disso. E também o Luís me passou hoje uma duplicação ali que de enum. E aí farei e eh provavelmente vou subir esse PR aí em ondas, né, pra gente ir revisando ali certinho cada alteração, mas tô trabalhando nesse cara aí. Acho que hoje já consigo também ã subir alguns PRs relacionados a essa tarefa sem impedimentos.  
**Gustavo Akira Uekita:** Quando for nesses casos, pessoal, eu entendo que vocês queiram implementar tudo em um uma só tarefa, mas nesse caso seria bom a gente ter várias tarefas pra gente ir representando do board também.  
   
 

### 00:04:59

   
**Gustavo Akira Uekita:** Acredito que seria mais fiel também ao próprio estado da tarefa, né, por exemplo. Ã, porque tecnicamente o que a gente faz é escrever a tarefa para aquele card específico, né? Você vai ter um card representando uma tarefa. Eh, quando você faz com que uma um card represente várias tarefas, não necessariamente aquela que tá escrita ali vai ser vai ser realmente tá naquele estado, né? Por exemplo, tá implementar métodos. Se eu for fazer em vários PRs, por exemplo, diferentes, né, como ele falou de relação de enunos, etc., vai ser meio que não vai não representar aquela tarefa, mas sim outras.  
**Thiago Lobo Da Silva:** Sim, sim. Não faz sentido. Eu vou duplicar isso daí então e daí eu já escrevo. Até o Luiz colocou ontem já dentro dela uma adição, né? Descrição. Aí fica mais fácil. Eu vou duplicar ela e aí eu altero o título e a descrição também. Faz sentido.  
**Luiz Morais:** Boa. Aí se puder até passar primeiro esse PR, Thagão, é bom que eu já até já puxo ela aqui nessa tesque que eu tô fazendo,  
   
 

### 00:06:01

   
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** mas é assim, o verbalmente parece algo maior,  
**Gustavo Akira Uekita:** pode  
**Luiz Morais:** mas na prática é porque tem duas com aquele erro e processed, né? Duas com nome diferente. Aí basicamente apagar uma e importar outra.  
**Gustavo Akira Uekita:** Ah, sim. Não faz sentido, mas é só para é só para tarefas maiores, tá pessoal? Não tem problema vocês implementarem isso agora,  
**Luiz Morais:** Угуm.  
**Gustavo Akira Uekita:** mas para as próximas vezes sempre pensar se, por exemplo, ah, vamos adicionar mais uma tarefa, vamos, é bom quebrarem vários cards no Gira para ter mais para representar e também pra gente saber o que que tá  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** acontecendo, o pessoal pegar o que pegar mais fácil,  
**Luiz Morais:** É massa,  
**Gustavo Akira Uekita:** mas nenhum nenhuma reclamação não,  
**Luiz Morais:** massa.  
**Gustavo Akira Uekita:** tá gente?  
**Luiz Morais:** Não, não.  
**Gustavo Akira Uekita:** Só só uma dica.  
**Luiz Morais:** Topar até aquela cal que eu tava te chamando pra gente, nós três entrarmos ontem aí. Acho que foi bem no horário que tu saiu para casa, né? tava dando um horário e aí acabou que hoje teve o tal hinha conversado de ter hoje,  
   
 

### 00:06:52

   
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** mas é só pra gente ver essas coisinhas que tava duplicada, essas coisinhas  
**Gustavo Akira Uekita:** Não, sem problemas. Boa, Thaago. Mais algum ponto?  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Tá bom.  
**Thiago Lobo Da Silva:** Não, só isso daí mesmo, pessoal.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** ontem fiz essa aqui que tá lá em Don, que é do tá lá embaixo. Lembra aqui essa dos métodos de isso, o fall do vendo aí no arquestrator. Ahã. Depois eu puxei essa da métrica, tá? Em progress aí das métricas. Parte dela depende do que o Thiago vai entregar, mas eu tô adiantando outra parte aqui e no que dá, já que não tem outra tesca que tá totalmente liberada. E é isso.  
**Gustavo Akira Uekita:** Boa, Luiz. Da minha parte eu estou fazendo, eu fiz as, eu fiz a, eu tô fazendo a criação das biometrias. Acabei de terminar as três biometrias pro time de Decision. Eu já vou enviar pro Zagueta a última biometria para eles conseguirem abrir o chamado patrão zun.  
   
 

### 00:08:14

   
**Gustavo Akira Uekita:** Em rela em relação as de eu já eu já tinha implementado worker para fazer parte de publisher e também eu já fiz a parte de publicar os eventos, tanto que já estamos publicando os eventos de provider em produção, já tem mais de 400 eventos lá acumulados. Então eu acho que é bom a gente apagar antes de de colocar o listener para funcionar em produção, por favor, que senão vai ter uma carguinhas.  
**Luiz Morais:** É, senão vai ficar uma sujeirinha no começo, né, de teste,  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** É bom a gente apagar antes de subir pra produção lister, tá pessoal? Se a gente já tiver subido, tudo bem, acontece, mas para as próximas vezes que a gente subir um schedler ou um publisher antes de subir o listener, eh lembrar que a gente não pode deixar muito tempo, não esquecer de apagar as mensagens que já existem, porque eh fica acumulando muita mensagem, trash vai começar a ter uma carga maior do que esperado, etc. Eh, pode causar degradação, não necessariamente vai causar, mas não é bom ter sujeiras no começo do principalmente no começo. H, e eu tô revisando e atualizando as documentações com esse com relação ao orquestrador.  
   
 

### 00:09:35

   
**Gustavo Akira Uekita:** Beleza, da minha parte é isso. Ã, também teve algumas revisões pro TPR, pro pessoal de components. O Luí, eu tô fazendo também, principalmente em Trush, Trush Apps, eu coloco um comentário outro, mas na maioria do tempo passa bem rápido. São PS bem bem pontuais e bem importantes também. E é isso. Eu vou levantar algum post dele, pessoal.  
**Luiz Morais:** Não, o po dele seria esse pra gente eh pra gente ver essas essas coisas que o Thago a gente comentou, mas a gente acabou comentando entre e agora eu acho que tá tudo já  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** nivelado, né? Já tá no final também do projeto, na última pesc que aí já  
**Gustavo Akira Uekita:** Não tem muito o que fazer. é o de menos, vamos ser sinceros,  
**Luiz Morais:** foi.  
**Gustavo Akira Uekita:** não é, não é o processo inteiro. Eh, mas é isso. Então, pessoal, hã, em relação em relação às coisas, tá tudo bem? É isso. Então, é isso. Então, é isso, pessoal. Um bom um bom almoço e um bom dia para todos.  
   
 

### A transcrição foi encerrada após 00:11:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
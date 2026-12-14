# **ð Observações**  

 jun. 26, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA2MjZUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?usp=drive_web&tab=t.hw6oq92wc9vp) 

  
  

### **Resumo**

Reunião de alinhamento técnico abordou progresso no desenvolvimento de funcionalidades e definiu estratégia de identificação documental.  
  
**Progresso de desenvolvimento técnico**  
Foram finalizados testes de protótipos modais e implementações de telas de renda para o DON. A equipe centralizou o módulo de Trust para padronizar chamadas HTTP.  
  
**Estrutura de dados e políticas**  
Consolidaram tarefas de estruturas de dados para viabilizar testes. Adicionaram novos campos nos eventos do authenticity manager visando o gerenciamento de políticas.  
  
**Decisão de gestão de anexos**  
A equipe decidiu utilizar tags para identificar uploads de documentos em vez de relations. Esta solução foi escolhida por ser mais maleável e imediata.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Alterar status de tarefa: Alterar o status da tarefa de intervenção no orquestrador.
  - \[Luiz Morais\] Criar tarefa: Realizar a criação da tarefa relativa ao widget de renda.
  - \[Gustavo Akira Uekita\] Alinhar com Vinicius: Conversar com Vinicius sobre a integração do widget de renda.
  - \[Mateus Alcova\] Adicionar filtros: Incluir os campos group e external ID na query search document.
  - \[Mateus Alcova\] Criar endpoints: Implementar endpoints no BFF para requisitar os dados de residência.
  - \[Thiago Lobo Da Silva\] Abrir PRs: Criar e enviar os PRs referentes às tarefas T7 e T9.
  - \[O grupo\] Realizar treinamento: Completar o treinamento obrigatório até o final do dia de hoje.

  
  

### **Detalhes**

  - **Check-in da Equipe e Localização**: A reunião iniciou com uma breve interação social, onde Mateus Alcova compartilhou que estava trabalhando do escritório em São Paulo devido ao congresso de sua parceira, destacando as condições climáticas e o início precoce do dia ([00:00:08](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.s45p051co0dj)).
  - **Progresso de Luiz Morais - Integração e Planejamento**: Luiz Morais relatou ter concluído a implementação e os testes dos três cenários de aprovação e reprovação do protótipo modal, mencionando a resolução de impedimentos locais. Luiz Morais identificou ajustes necessários em campos de seleção e filtros, e planejou encerrar as tarefas de validação e residência após concluir esses ajustes ([00:01:31](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.5veozvxk5v89)). Além disso, decidiram cancelar a tarefa de "reação pós decisão assistida", pois a funcionalidade já existia, e Luiz Morais informou que não seria necessária intervenção adicional na tarefa relacionada ao orquestrador ([00:02:49](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.qc6ihahcg4cm)).
  - **Atualizações de Gustavo Akira Uekita - Telas de Renda**: Gustavo Akira Uekita informou que a implementação das telas de renda para o DON está quase finalizada, com atividades em revisão de código (code review) e integração. Eles também estão adicionando um novo campo nos eventos do authenticity manager para gerenciar políticas. Foi discutido o status do widget de renda, que está sendo integrado por Vinícius, e Mateus Alcova confirmou que está revisando o PR para permitir a renderização do componente ([00:04:23](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.r7afju95unr4)).
  - **Atualizações de Mateus Alcova - Módulo de Trust e Documentos**: Mateus Alcova centralizou o módulo de "Trust" no backoffice para padronizar chamadas HTTP e regras de negócio. Eles iniciaram uma nova tarefa para adicionar os filtros de "group" e "external ID" no módulo "Document Office", facilitando a solicitação de comprovantes de residência ([00:06:40](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.i5ee1hmdnnnm)). Mateus Alcova planeja utilizar esses dados na camada de BFF para renderizar os cards necessários de forma eficiente ([00:08:05](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.3dnrbtz2ks34)).
  - **Atualizações de Thiago Lobo Da Silva - Políticas e Testes**: Thiago Lobo Da Silva explicou o trabalho com a estrutura de dados (DS) nas políticas de eventos. Eles estão consolidando as tarefas T7 e T9 para criar mocks que viabilizem testes e permitam que a equipe de auto equity consuma os tópicos, com a intenção de abrir pull requests tanto para o sistema interno quanto para o Arimock ([00:09:10](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.714709187riy)).
  - **Gestão de Anexos e Identificação de Upload**: Gustavo Akira Uekita discutiu uma solicitação da equipe de orquestração sobre como identificar quem realizou o upload de documentos. Após avaliarem que o uso de "relations" seria complexo, a decisão foi utilizar "tags" como uma solução mais maleável e imediata, deixando em aberto a possibilidade de discutir futuramente uma solução específica para "uploaded by" ([00:10:44](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.ejcz8gfqx41i)).
  - **Lembrete de Treinamento Obrigatório**: Henrique Luiz Sousa lembrou a toda a equipe que hoje é o último prazo para a conclusão do treinamento obrigatório. Mateus Alcova, Luiz Morais e Guilherme Malinski confirmaram que ainda precisavam finalizar a atividade ([00:13:23](https://docs.google.com/document/d/1M4JDWtvOs5rawIZoYf7ao3x3mO3J5s3Wy3SXMAt-Gh4/edit?ouid=108913238464406425154#heading=h.z85s75meu1cy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wjx6aCHyhqWdMZyYKk8ADxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 26, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:08**

  

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** Ка.

**Henrique Luiz Sousa:** pessoal.

**Gustavo Akira Uekita:** Bom dia.

**Henrique Luiz Sousa:** Perguntação de daily terceira reel do dia. Bom dia, Mateus.

**Gustavo Akira Uekita:** Bom dia.

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** Já tentar zerar as reunião de manhã já.

**Thiago Lobo Da Silva:** Ô Ma tá tá no tá no escritório.

**Mateus Alcova:** Tô sim. É, eu, a minha namorada, ela vai participar de um congresso aqui e a gente vai ficar até amanhã aqui, ficar um pouco ir pro São Paulo assim. E eu vim trabalhar para cá.

**Thiago Lobo Da Silva:** Legal,

**Mateus Alcova:** Ela tá lá agora e eu vim trampar para cá.

**Thiago Lobo Da Silva:** legal.

**Mateus Alcova:** Melhor,

**Henrique Luiz Sousa:** Kana

**Mateus Alcova:** cara. Enxerguei cedinho aqui.

**Luiz Morais:** já tava pensando.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Eu já tava pensando,

**Mateus Alcova:** Hã,

**Luiz Morais:** se isso é um plano de fundo aí de Mateus, tá filé? Eu vou pedir a ele

**Mateus Alcova:** é, roubei uma de fundo do escritório

**Gustavo Akira Uekita:** Tá bom,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** hein,

  
  

### **00:00:50**

  

**Mateus Alcova:** hoje.

**Gustavo Akira Uekita:** cara.

**Henrique Luiz Sousa:** Tá com o escritório particular

**Mateus Alcova:** É só meu aqui, não tem ninguém que assim,

**Henrique Luiz Sousa:** aí.

**Mateus Alcova:** ó, tem uma galera para lá. Mas São Paulo tá cheio de neblina hoje. É, tá bem bem frio assim.

**Henrique Luiz Sousa:** Caraca,

**Gustavo Akira Uekita:** Ja.

**Mateus Alcova:** Eu sou de Sorocaba.

**Henrique Luiz Sousa:** de onde você é? Torocaba.

**Mateus Alcova:** Sorocaba, interior de São Paulo.

**Henrique Luiz Sousa:** Ah,

**Mateus Alcova:** Aí rapidinho, só que eu tive que acordar umas 4 e pouquinho da manhã. Aí saí de casa às 5 para ela,

**Henrique Luiz Sousa:** caraca.

**Mateus Alcova:** minha namorada tinha um horário ali,

**Luiz Morais:** Todo dia não dá não,

**Mateus Alcova:** né?

**Luiz Morais:** hein?

**Mateus Alcova:** Não, não dá, cara. Ela pega ônibus a 5,

**Henrique Luiz Sousa:** Aham.

**Mateus Alcova:** cara. Antes eu fazia isso. Antes aqui em Acreditas não era presencial,

**Luiz Morais:** Eu

**Mateus Alcova:** né? E aí eu vinha de fritado de lá.

  
  

### **00:01:31**

  

**Henrique Luiz Sousa:** Uhum.

**Mateus Alcova:** Então eu sei bem essa vida. Aí que bom que entrou o home office. Bom

**Luiz Morais:** eu eu já trabalhei em uma fábrica em Tupeva,

**Mateus Alcova:** dema.

**Luiz Morais:** era entre bem próximo da fábrica da Coca-Cola e da e da Pepsi, cara.

**Mateus Alcova:** Aham.

**Luiz Morais:** Mas eu tinha que acordar 5 horas todo

**Mateus Alcova:** É, mas não é fácil não.

**Luiz Morais:** dia. Boa. Bora. Aí. Ontem comecei a direita da esquerda paraa direita. Vamos nesse sentido agora. Eh, como eu falei, esse de integrar a modal, o protótipo, ontem, depois que eu jantei, eu voltei, atuei e foi bem, graças a Deus, foi bem produtivo. Consegui deixar implementado e testado os três cenários de aprovar, reprovar, consegui resolver alguns impedimentos que tava do teste local também. Bem legal. Tem uns ajustes, tem uns ajustes de de um campo lá que tem um momento que não tá aparecendo no preenchimento do select e no filtro também três ajustes. Mas agora acho que acabou as reuniões aqui, vou focar nisso.

  
  

### **00:02:49**

  

**Luiz Morais:** Se continuar fluindo bem, acho que à tarde ainda eu mato ela. E como não vai precisar mais da última cal abrir rapidinho aqui isso que acabamos de conversar lá, cancela essa tesque aqui, ó. cancela essa daqui de reação pós decisão assistida, porque ele já tem lá. Então, terminando isso aqui, só resta validação, stay e aí já vou partir paraa questão de residência, desculpe, de renda. Então a gente mata aí quando Mateus terminar também essa parte aí de residência, a gente já mata exceto validação esteja, a gente já mata as tesqu de residência e vamos para de renda. Pronto, da minha parte foi isso. Essas que tá em bloqueio são as outras que a gente pousou. Eh, essa daqui vale comentar,

**Gustavo Akira Uekita:** Вот.

**Luiz Morais:** eh, foi feita a intervenção lá no orquestrador, mas o pessoal fez o refluxo, então eu vou só eh mudar o status dela, porque também não vai ser necessário fazer nada. O pessoal do arquestrador vai assumir parte a o resto dela da minha parte era isso. Próximo aqui é aqui, ó.

**Gustavo Akira Uekita:** Então, ontem eu passei algumas atividades da criação das telas para DON, das telas de renda.

  
  

### **00:04:23**

  

**Gustavo Akira Uekita:** Já tô terminando basicamente a implementação. Eh, só faltou a atividade, essa atividade que tá em code review e a finalização da integração. Essas tarefas aí que foi padônia de dela. Falta essa e mais uma tarefa para começar os testes. E eu também tô adicionando um novo campo de novo campo nos eventos de autenticity manager em paralelo para fazer a questão da política. Tá bom? Eu tô lá fazendo inerourcing 10.

**Luiz Morais:** Bom, faz uma pergunta que vai servir pro próximo. Acho que eu eus vamos para residência com possibilidade ainda hoje para renda. É um widget de renda. Ele já tá no uniforme. Só ver se a gente já consegue

**Mateus Alcova:** Ah, desculpa,

**Gustavo Akira Uekita:** Eh,

**Mateus Alcova:** eu eu confundi com residência,

**Luiz Morais:** rodar.

**Mateus Alcova:** por isso que eu deu a joinha.

**Gustavo Akira Uekita:** o o de renda ele existe. Eh, o Vinícius tá fazendo a parte de integração.

**Luiz Morais:** Aqueles aquelas coisas, né?

**Gustavo Akira Uekita:** Ele já tá fazendo a parte de integração. Eh, ele não tá pronto, né?

  
  

### **00:05:33**

  

**Gustavo Akira Uekita:** Ele não tá 100% pronto. Eu acho que ainda falta os steps de tanto de daquele que a gente tá falando hoje de manhã de automatic validation, né? Mas eu acho que já é possível chamar ele. Mas aí precisa conversar com o Vinícius, tá bom?

**Mateus Alcova:** Ele,

**Luiz Morais:** Toda

**Mateus Alcova:** eu tô revisando eu, foi mal cortar, Luiz. Eu tô revisando o PR dele agora. Só, só deixei um comentário rápido lá, mas talvez ele já vai em merergear e e aí já vai ser possível renderizar o componente em tela. Beleza? Aí segue o mesmo processo, tá Luiz, que ele ensinou. Se quiser executar o end to também é bem legal, cara. Local, aí você para onde você quer e aí depois vai brincando ali com postman para avançar, que nem eu fiz, tá?

**Luiz Morais:** fazer o a criação da tesque lá.

**Mateus Alcova:** Eh,

**Luiz Morais:** e apóstolo, né?

**Mateus Alcova:** é isso

**Luiz Morais:** Boa aqui já

**Mateus Alcova:** aí.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** terminou.

**Mateus Alcova:** Sou eu. Ah, tá.

  
  

### **00:06:40**

  

**Mateus Alcova:** Foi mal. Eh, eita, não atualizou. Você pode dar um F5 aí? Não sei se atualizou bem ou é, acho que por que essa tarefa não não foi,

**Luiz Morais:** que tinha

**Mateus Alcova:** tá em déb. Ah, legal.

**Luiz Morais:** filtros.

**Mateus Alcova:** Beleza, entendi. É bom pessoal, eu passei pra dona hoje de manhã aqui o módulo de trush daí dentro de backoffice, tá, galera? Então, agora já existe um módulo de trush pra gente centralizar tudo o que for referente a trush, né? Eh, dentro desse desse módulo. Então, a gente vai ser usado em nos três, quatro backoffs que a gente vai ter novos novos ali, né? eh componentes chamadas HTP, regras de negócio, tudo vai tá centralizado dentro desse módulo, tá? E aí, graças a isso, eu tô abri uma nova tesque de existe um módulo de documento office que Aurélio criou. Ele bate, ele vai lá no Citas Lab, onde tá o nosso graphic e as carries. E aí ele já tem a carry search document. E aí, basicamente, eu vou adicionar dois novos filtros para essa car, que é o group e o externo ID, que é aonde a gente consegue requisitar realmente um comprovante de residência do, tá?

  
  

### **00:08:05**

  

**Mateus Alcova:** E aí fazendo isso aí eu vou no backoffice, na minha camada ali de BFF, tal, vou criar end points, né? Eu chamo esse gateway, né? E passando já esses dados, eu já tenho em tela muito rápido o que eu preciso para renderizar ali. Eh, e é, então é isso. Hoje é de renderizar aquele card, finalmente. Eh, valeu pelo por todo o papo aí, galera. Tava meio nebuloso aonde eu requisitaria, mas deu certo agora.

**Gustavo Akira Uekita:** Boa. Лот.

**Luiz Morais:** Essa parte que cham gráfico real é no na camada de BFF, né,

**Mateus Alcova:** Isso é,

**Luiz Morais:** Mateus?

**Mateus Alcova:** tem um gateway lá que ele já faz isso, já executa lá. Então, tranquilo.

**Luiz Morais:** falar algo dessa. Falar alguma coisa dessa daqui, Mateusão.

**Mateus Alcova:** Ah, qual, qual que é essa aí? Eh, ah, tá. E aí, essa aí é isso aí, é a TEB mesmo, né? Eu tô tô pegando coisas paralelo e atacando essa aí,

**Luiz Morais:** Tebagão.

**Mateus Alcova:** né?

  
  

### **00:09:10**

  

**Mateus Alcova:** também em paralelo.

**Thiago Lobo Da Silva:** Boa. Passei a T6. Desce um pouquinho aí, Luiz, por favor. tá lá embaixo. Aí passei esse que é o DS lá, né, que a gente recebe na política do evento, o consumo. Ela aqui fez o comentário hoje cedo, a gente viu ali que tava mais ou menos correto. E aí, agora eu tô puxando a T7 junto com a T9, que é basicamente o MOC, né, pra gente ter o teste de conseguir fazer o CRON para chegar até o o tópico ali pro pessoal de auto equity de consumir. Eh, acho que aco que já tô puxando as duas juntos, tá? porque ficou meio confuso aí os eu reescrevi, mas é basicamente dar o greayone ali e já vou já abro esse PR aí pra gente conseguir liberar para eles. Aí devo agir tanto no nosso lado quanto lá no Arimock. Aí eu mando os os PRs lá. Eh, qualquer dúvida também eu acho que tá rolando aqui, mas acho que vai dar bom.

**Luiz Morais:** Pozes, pessoal.

**Gustavo Akira Uekita:** Eu tenho um é rapidinho, pessoal.

  
  

### **00:10:44**

  

**Gustavo Akira Uekita:** Eh, em relação aos anexos lá no backofice, o pessoal de Orquestration, eu acho, eh, veio veio conversar comigo sobre possibilidades de inserção de quem fez o upload da pessoa ou do documento, tá? Eh, eu expliquei que não tem nenhuma forma muito semântica de colocar isso em document além de relations, né? que aí poderia ter uma relation chamada buy, mas teria que fazer no teria que fazer toda essa parte, mas no primeiro momento não seria tão fácil para assim para eles fazerem essa essa essa parte, pelo menos que eu foi que eu entendi. Aí eu sugeri que eles colocassem as tags, que aí é um é um modelo mais maleável, é mais fácil de gente inserir por causa que a gente não faz nenhuma tipo de validação nelas. Então eles vão seguir com a ideia de tex no primeiro momento, eles vão conversar com a gente sobre fazer um upload deedad buy, mas aí a gente pode discutir se vale a pena colocar ou em relations que já existe, né? Por exemplo, a gente já faz relação com person, a gente já faz relação com lap, então não faz sentido fazer relação com quem?

**Luiz Morais:** Esse upload deadby seria o consultor,

**Gustavo Akira Uekita:** Não só o consultor,

**Luiz Morais:** né?

  
  

### **00:12:02**

  

**Gustavo Akira Uekita:** né? Tipo, você pode ter outros outros cenários, né? que eu tava vendo lá, que eles estavam falando que pode ser que não seja só o consultor de paranalista, então realmente pode ser outras outras fontes. Então seria bom ter um ter algo mais específico, mas em primeiro momento eles vão colocar em tex, beleza?

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Eh, mas só para deixar todo mundo alinhado sobre que possivelmente vai ter mais tags em document. A gente já utiliza tags, tá, pessoal? Trust utiliza tags tanto para marcar pela injection quanto para colocar biometria, que por exemplo aquela self perência, aquela biometria, a gente coloca em tex, mas aí depende muito do de como a gente vai querer manter texs e como a gente vai fazer a pesquisa no futuro sobre tex por enquanto a gente não tem, beleza? Mais algum ponto, pessoal?

**Luiz Morais:** Fechou, né?

**Mateus Alcova:** Acho que é isso por hora.

**Luiz Morais:** Vamos.

**Henrique Luiz Sousa:** Fechou.

**Gustavo Akira Uekita:** Что?

**Mateus Alcova:** Boa.

**Henrique Luiz Sousa:** Eh, só para confirmar,

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** todo mundo fez o treinamento até

**Mateus Alcova:** Ainda não fiz.

  
  

### **00:13:23**

  

**Luiz Morais:** deixei deixei para hoje aqui,

**Henrique Luiz Sousa:** hoje.

**Mateus Alcova:** Eu preciso

**Guilherme Malinski:** Vou fazer, mano. Ainda bem que você lembrou,

**Mateus Alcova:** fazer.

**Guilherme Malinski:** mano. Eu deixei aberto para fazer ontem. Aí a reunião lá pegou nós, fazer

**Mateus Alcova:** É,

**Luiz Morais:** mas

**Mateus Alcova:** eu também vou.

**Gustavo Akira Uekita:** Olha,

**Henrique Luiz Sousa:** Boa,

**Mateus Alcova:** fazer aqui agora.

**Guilherme Malinski:** hoje.

**Mateus Alcova:** Tá aberto aqui também na a semana inteira tá aberto na

**Henrique Luiz Sousa:** boa. Prazer é hoje.

**Guilherme Malinski:** Meu

**Mateus Alcova:** verdade.

**Henrique Luiz Sousa:** O meu tá assim também, gente. Eu olhei aqui, falei: "Nossa,

**Guilherme Malinski:** também

**Henrique Luiz Sousa:** hoje é o último dia".

**Mateus Alcova:** Caraca. Bora lá.

**Henrique Luiz Sousa:** Boa. Valeu, gente.

**Luiz Morais:** valeu pessoal.

**Mateus Alcova:** Valeu,

**Henrique Luiz Sousa:** Bom dia para todos.

**Thiago Lobo Da Silva:** Valeu,

**Gustavo Akira Uekita:** pessoal,

**Thiago Lobo Da Silva:** pessoal.

**Mateus Alcova:** abraço.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** That's

  
  

### **A transcrição foi encerrada após 00:13:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 nov. 10, 2026

## **Modernização das Negociações (Collections + EnR)**

convidado [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Modernização das Negociações (Collections + EnR)](https://calendar.google.com/calendar/event?eid=MzVmb2h2YjdhZzdvbXA2N2RrYWR2cTVvNTZfMjAyNjExMDRUMTQwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?usp=drive_web&tab=t.dd5dmsnmo7yj) 

  
  

### **Resumo**

Modernização alinhou roadmap com arquitetura unificada para flexibilizar negociações e reduzir a inadimplência na Acreditas  
  
**Alinhamento e Limitações Atuais**  
Roadmap unificou arquitetura e jornadas entre times distintos para resolver regras engessadas no código. Calculadoras divergentes geravam discrepâncias de cálculo que a padronização eliminará.  
  
**Negócios e Métricas de Mercado**  
Altos índices de renegociação exigem maior flexibilidade na criação de produtos eficazes. Plataforma visa atingir portfólio mais saudável através de testes rápidos.  
  
**Expansão e Arquitetura Centralizada**  
Escopo de negócios abrangerá oferta para clientes adimplentes visando evitar inadimplência. Arquitetura centralizará negociações e efetivará novos contratos integrados.

  
  

### **Decisões**

## **Alinhada**

  - **Unificação de roadmap e arquitetura** A equipe definiu a adoção de uma visão unificada, com um único roadmap e arquitetura, para os dois times separados que atuam no mesmo projeto.
  - **Reaproveitamento de componentes arquiteturais** Ficou alinhado o uso dos mesmos componentes e arquitetura, incluindo as calculadoras, entre a estruturação e a reestruturação de contratos.
  - **Definição de papéis por frente** A equipe estabeleceu a separação de responsabilidades entre as frentes de Collection, E Factory e EnR na nova arquitetura.

  
  

### **Próximas etapas**

  - \[The group\] Reunião com Stakeholders: Agendar uma reunião com os donos do projeto (stakeholders) para tentar materializar os números e objetivos de negócio esperados com a modernização da plataforma.

  
  

### **Detalhes**

**Contextualização e Alinhamento Inicial da Modernização**: Jovana Caetano apresentou o trabalho realizado para unificar a frente do projeto, consolidando o roadmap, a arquitetura e as jornadas entre dois times separados que atuam no mesmo projeto ([00:01:59](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.tdyt0rki33fe)). Foi recapitulado o macrofluxo para o primeiro caso de uso, que é a extensão de prazo, englobando as quatro frentes: Collection, EnR, E Factory e Programa de Risco ([00:02:25](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.5zp0cqp87loa)).

-----

**Motivadores Técnicos e Limitações Atuais da Negociação**: Jovana Caetano destacou que boa parte das regras de negociação atuais está fixada no código, dificultando a flexibilização e exigindo a atuação da engenharia para qualquer manutenção, o que gera discrepâncias entre a elegibilidade e a pós-originação ([00:02:59](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.l3gmikbq0pwl)). Além disso, grande parte dessas opções não está disponível em autoatendimento, limitando a jornada agêntica essencialmente à extensão de prazo ([00:03:35](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.y2wogjb5tsdq)).

-----

**Padronização de Componentes e Calculadoras**: Jovana Caetano apontou o desafio histórico da Acreditas em relação à divergência entre as calculadoras de originação e pós-originação, que utilizam linguagens de programação diferentes (como aplicações e Python), resultando em discrepâncias de cálculo, como em centavos do IOF. A modernização prevê o uso dos mesmos componentes e calculadoras estruturais (como a de proposta preliminar) para estruturação e reestruturação de contratos, resolvendo problemas de uniformidade nas esteiras ([00:04:02](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.fuwzrqxvkz9d)) ([00:05:35](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.awialjvhe46f)).

-----

**Motivações de Negócio e Testes de Flexibilidade**: Zandan e Victor discutiram que os produtos de renegociação atuais apresentam falhas, citando que 70% do público que renegocia na Acreditas volta a ficar inadimplente após três meses, refletindo uma falta de flexibilidade ([00:07:52](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.g5slawaqyn9s)). Foi relatado que testes na extensão de prazo eram engessados pelo código, exigindo intervenção da engenharia para calibrar perfis ([00:07:00](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.xa5eiwswo5x6)). A nova arquitetura visa permitir testes rápidos para descobrir produtos mais eficazes e adequados ao perfil do cliente ([00:07:22](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.t9ixmgb7xvl)) ([00:10:52](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.10jklv720tqg)).

-----

**Métricas de Mercado e Gestão de Portfólio**: Victor e Jovana Caetano mencionaram dados de mercado, citando que o Nubank registrava 12% do portfólio em renegociação no ano anterior, enquanto a Acreditas renegociava cerca de 3% ([00:09:12](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.ygbcqd6ws0eh)). A meta com a nova plataforma é obter uma gestão de portfólio mais saudável e criar produtos de negociação melhores ([00:09:38](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.xz23brsljv6t)).

-----

**Expansão para Ofertagem a Clientes Adimplentes**: Jovana Caetano e Victor destacaram que o escopo de negócios inclui passar a ofertar produtos de negociação para clientes adimplentes dentro da mesma plataforma, com o objetivo de identificar sinais e evitar que cheguem à inadimplência, beneficiando tanto o cliente quanto a empresa ([00:10:04](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.gspra3hekgtr)).

-----

**Divisão de Responsabilidades entre as Frentes de Arquitetura**: Jovana Caetano detalhou a separação arquitetural proposta, onde a Collection transita para uma plataforma de negociação centralizada (abrangendo canais do aplicativo e o portal do consultor junto com o Rename), a E Factory contribui com a jornada agêntica integrada, e a EnR é responsável por efetivar a negociação na esteira existente ([00:11:20](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.mwdka9j7bxu)). A etapa final envolve o serviço de efetivação da negociação, abrangendo desde a emissão de novos contratos aditivos até o pagamento de débitos em aberto, contando também com a participação do programa de risco ([00:12:22](https://docs.google.com/document/d/1LnqhpdPnUH8RJ30D6FFCGeir15Y6XuIU8oGRQsotbm4/edit?ouid=108913238464406425154#heading=h.z6ayo3u1cndw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=3Ih39_LJz3cPP0f-YDe2DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 10, 2026

## **Modernização das Negociações (Collections + EnR) - Transcrição**

### **00:00:34**

  

**Jovana Caetano:** parado assim. Só que eu tô com sobre essa blus. Eu vim só com a luzinha térmica por baixo, mas já tô com calor também. Para eles, eu vou ficar com calor mesmo, porque debaixo desse negócio com uma camiseta v\*\*\*\*\*\*\*\*. Eu não pensei em tirar. Não tem mais e tô gordinha também. É gordura que eu saí antes.

  
  

### **00:01:11**

  

**Jovana Caetano:** Começou. Tá faltando qu já do minutos só tira, mas ela me avisou que vai. Então vamos começando. Vamos fechar ou não? Eu vou mandar mensagem para eles. Nós vamos começando. Escreveu que chego na metade. Tá pronto. Não, chegar pegar. Então, só essa semana e não sou até cista.

  
  

### **00:01:59**

  

**Jovana Caetano:** Eh, então, só pra gente combinar aqui a conversa e eu vou só vou começar aqui, mas vamos fest para complementar, a gente fez um trabalho de unificar eh essa frente. Então, apesar de serem dois times separados, atuando no mesmo projeto, a ideia é trazer uma visão unificada. Então, o rod, arquitetura um só. A gente vai falar aqui sobre outras jornadas também.

  
  

### **00:02:25**

  

**Jovana Caetano:** Poder passar, por favor. Então, só recapitular as motivadoras da modernização, como a gente separou ali em papéis e responsabilidades entre as quatro frentes, digamos assim, né? EnR Collection E Factory e Programa de risco que tem aqui uma etapa que não é necessariamente uma dependência, mas fazem parte do do fluxo ali do novo motor, o macrofluxo para o primeiro US case, que é a extensão de prazo, a jornada, o roadmap e o desenho de arquitetura também unificado.

  
  

### **00:02:59**

  

**Jovana Caetano:** tá consolidado. E aí os motivadores da modernização, então hoje boa parte das regras de negociação são hardcore de fato, que dificulta ali a flexibilização. Eh, qualquer manutenção depende do tipo de engenharia. Hoje há uma uma um abismo gigantesco entre o que é oferecido como uma regra de negociação e o que de fato garante as regras na elegibilidade e isso gera diversos problemas na pós-originação.

  
  

### **00:03:35**

  

**Jovana Caetano:** A gente não tem boa parte desses 11es dentro do alto serviço. Hoje só tem própria da data de conhecimento. E a jornada agêntica hoje, se eu não me engano, só a extensão de prazo de fato. Então começa a entrar aqui com integral da política de desconto. Claro, né, que isso aqui não resume a modernização, mas esses são os principais motivadores, pelo menos dessa do da proposta da arquitetura dessa primeira versão.

  
  

### **00:04:02**

  

**Jovana Caetano:** Tem um item que é bastante importante também aqui, é só a gente lembrar da questão arquitetural da gente usar os mesmos componentes para estruturação e reestruturação dos contratos, inclusive das calculadoras. sempre tem os desafios de quando portuguê, etc. Mas para socializar com o grupo, caso alguém aqui não saiba. Hoje a gente tem calculadoras diferentes na originação e no pós-originação.

  
  

### **00:04:30**

  

**Jovana Caetano:** Isso é uma dor antiga da da Acreditas. Desde que eu entrei na Creditas, a gente fala sobre deveríamos ter uma única calculadora, já foi pior no passado, não sei se vai lembrar. Tinha umas calculadoras manual na alteração, tinha cada área de botinha a sua calculadora. era um negócio maluco cabe na originação. Então também tem uma questão aqui da gente usar não só o application, mas a gente usa Pythons, a gente usar a própria calculadora de prem proposal, que são esses mesmos componentes.

  
  

### **00:05:01**

  

**Jovana Caetano:** E hoje até pela questão das calculadoras estarem em linguagens de programação diferentes, o cálculo será diferente. Tem alguns décimos ali. Ah, eu lembro que você falou isso. Tem alguns décimos que muda pela linguagem ser diferente calculador aí. Então a gente fala cálculo de não deveria mudar muito, né? Desde que acreditas, eu já tive um uma meia dúzia de iniciativas nos meus times para ajustar cálculo de, por exemplo.

  
  

### **00:05:35**

  

**Jovana Caetano:** Aí essa demanda a gente tem que sempre cincar direitinho para entrar nos dois times, porque senão um time calcula o IF de um jeito lá na originação, outro time calcula de outro jeito lá no portfólio, né? Então acho que tem essa questão da da arquitetura ser reaproveitada entre estruturação e reestruturação. E bem lembrado que eh não há nenhum reaproveitamento entre as calculadoras.

  
  

### **00:05:59**

  

**Jovana Caetano:** tá falando vai resolver o problema do IOF, a gente seguisse com as duas hoje com tecnologias completamente diferentes, não queria reaproveitar ou dificultaria, estamos bem lembrado, acho que cabe mais uma caixinha aqui sobre eh essa uniformidade das esteiras com a modernização. E aqui a ideia é não trazer motivações de negócio mesmo, né, paraa apresentação. A gente tá falando mais do porquê modernizar a negociação pensando em sistemas e dificuldades que a gente tem hoje pela forma como as renegociações são feitas, não necessariamente algo relacionado ao negócio.

  
  

### **00:06:41**

  

**Jovana Caetano:** Existe um motivador negocial também que é de flexibilizar um pouco mais, mas hoje a gente a gente não conhece números. Se a gente olha para como a gente faz hoje, qual é o número e com a modernização, qual é o número que a gente vai alcançar? Pode ser uma provocação da gente sentar com os andonar e tentar materializar isso.

  
  

### **00:07:00**

  

**Jovana Caetano:** Mas hoje a gente a gente a gente tem o de hoje, a gente não sabe o que vai ter. Quer falar? Não, acaba sendo uma coisa ligada à outra. Eh, quando a gente fala de regras fora de código, a gente tá passando agora por um teste da extensão de prazo, que tava tudo bombado no código e a gente queria entender o perfil melhor das pessoas que pedem uma extensão de prazo.

  
  

### **00:07:22**

  

**Jovana Caetano:** A gente não conseguia fazer isso porque era até 30 dias, tinha outras regras que eram fixas lá, não ninguém conseguia mexer. Então, dependeu de engenharia, mudar essas regras para minimamente fazer um teste de seleção de público. Então, eh, eu acho que descobrir o melhor produto também passa pela estratégia de negócio. E se você não tem uma maneira fácil de testar um produto para você descobrir o melhor perfil para ele, eh, acho que faz parte da estratégia também.

  
  

### **00:07:52**

  

**Jovana Caetano:** Aí envolve aquilo que, eh, agora o Zandan tá reforçando os produtos de Reneg hoje eles não funcionam. depois de X meses continua três volta de implente. Eh, então, eh, existe até uma lista de desejos que eles estão chamando ali, que já tem várias eh vários, vários não, mas existem alguns combos que eles querem incluir nessa arquitetura, mas esse teste da extinção de prazo, ele é um um start eh na arquitetura atual pra gente calibrando a Essa apresentação é nossa, né?

  
  

### **00:08:30**

  

**Jovana Caetano:** Uhum. É nossa. É, mas eu acho que é bom. Para mim tem também uma motivação de negócio forte. Tudo isso começou quando a gente se deparou com os números de que 70% do público que renegocia não acredita as bota cair na implente é três meses tr meses tr meses e a falta de flexibilidade.

  
  

### **00:08:51**

  

**Jovana Caetano:** Aí falou nossa, a gente tá ofertando produtos que não estão funcionando pro cliente, produtos de negociação, de cobrança. Foi quando a gente come toda essa conversa, só para dar o contexto quem não tava desde o começo das conversas, né? Então, acho que a plataforma tem isso que o Victor falou, a gente não sabe quais números a gente pode, em quais números a gente pode chegar.

  
  

### **00:09:12**

  

**Jovana Caetano:** A gente tem drives do mercado, né, de concorrentes. Quanto que era os nobank? 12%, se eu não me engano. Hã, acho que era 12%, se eu não me engano. 12% do portfólio renegociava, né? Uhum. E a gente tava renegociando, mais ou menos isso, né? A gente tava renegociando quanto do nosso 3% do tr% do nosso portfólio tava renegociando.

  
  

### **00:09:38**

  

**Jovana Caetano:** O o Nubank ano passado divulgou que eles estavam renegociando 12% do portfólio. Então no final a gente quer ter uma melhor gestão do portfólio, né? E um portfólio mais saudável. E aí para isso a gente precisa criar produtos de negociação melhores. Quando a gente fala de produtos de negociação, a gente tá falando de inadimp, mas a gente também está falando de adimplantes.

  
  

### **00:10:04**

  

**Jovana Caetano:** Então hoje outra coisa dentro dessa frente do ponto de vista tanto técnico quanto negócio, é a gente dentro da mesma plataforma a gente passar a ofertar produtos de negociações para publicar adente. Por quê? Porque a gente quer evitar que esse cliente chegue na inadinfluência, né? Pô, então se eu tiver sinais de que esse cliente está próximo de ficarem na implant, então será que eu consigo ofertar alguma negociação para ele para que ele não entre nessa influência?

  
  

### **00:10:33**

  

**Jovana Caetano:** É bom pro cliente, é bom pra gente. Então acho que tem um escopo maior de negócios sim, que tudo bem, não tá aqui porque é uma apresentação para nós, mas é importante que esse grupo tem um socialize e que a gente consiga trabalhar isso também ali com os donat, né? Sim. É, essa parte de arquitetura vai ser um habilitador, né?

  
  

### **00:10:52**

  

**Jovana Caetano:** Isso para ser fácil testar e fazer mudanças. Negócio precisa descobrir e a arquitetura precisa permitir com que eles descubram rápido e fácil e sozinhos for possível quais são esses produtos. Acho que tinha os complementos depois. Então, e aí aqui um pouco da separação que a gente fez olhando pro pra arquitetura, né, proposta. Uhum.

  
  

### **00:11:20**

  

**Jovana Caetano:** E aí depois isso vai ficar um pouco mais mais claro também, mas aqui grandes separações assim grandes marcos seria collection responsável pelas camadas dos canais ali entre a jornada do app e o portal do consultor junto com o rename, né? Porque antes era tudo collection platform CP. A gente sai desse domínio só de collection e passa a trabalhar com plataforma de negociação de fato, que é quem vai centralizar.

  
  

### **00:11:50**

  

**Jovana Caetano:** toda e qualquer negociação feita pelo cliente na ponta ou que vai casar com gestão de portfólio e assim por diante. Então tem esse trabalho a ser feito e se debruçar em cima dos dois canais, a jorn o aos serviço no app e o portal do consultor. E a Efector contribuindo com a gente ali na jornada agêntica integrada essa nova arquitetura naturalmente e EnR responsável por efetivar essa negociação ali dentro da esteira que já funciona hoje, né, Protopap.

  
  

### **00:12:22**

  

**Jovana Caetano:** Eh, e concluindo a etapa final service, enfim, tudo que é necessário para efetivação dessa negociação, se já ela envolvendo a emissão de luto, tá? Que era uma conversa que a gente estava tendo ontem, inclusive negociação que tem emissão de novo contrato aditivo e e tudo mais e outras não necessariamente, às vezes só um pagamento dos débitos que estavam em aberto, né, entre outras coisas. E aí, programa de risco entra aqui. Motivar, deixa só te cortar rapidinho.

  
  

### **A transcrição foi encerrada após 00:13:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
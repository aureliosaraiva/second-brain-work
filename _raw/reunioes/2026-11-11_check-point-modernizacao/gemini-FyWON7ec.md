# **ð Observações**  

 nov. 11, 2026

## **Check point Modernização** 

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Check point Modernização ](https://calendar.google.com/calendar/event?eid=MHJraTk2b2poNTEyY21zdXZpdWZ0N2lxaTRfMjAyNjExMTFUMTIzMDAwWiBnYWJyaWVsYS5tYXJxdWVzMUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1ouQ_yckOD19VS9EIUDiucHtsTjehTqo-FmTqqs3d228/edit?usp=meet_tnfm_calendar) [Notes by Gemini](https://docs.google.com/document/d/18siUYrL2cFlT3deRKc3K-7hARWXEkR6YAW7yMQcjMy8/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?usp=drive_web&tab=t.5h2x866eswt) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1TjfgMnrRX4vOSZP7zta9TW5VRKzVoxWxXH7PBOltMXA/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Revisão operacional detalhou desalinhamentos comerciais com agentes inteligentes e gargalos tecnológicos na vistoria automatizada.  
  
**Alinhamento com vendas e IA**  
Negociações atípicas revelaram desalinhamentos entre a equipe comercial e o comportamento do agente de inteligência artificial. Descontos progressivos não autorizados evidenciaram falhas de governança nas transações automatizadas.  
  
**Status da vistoria automatizada**  
A implementação do novo agente de vistoria eliminou a dependência de análise humana prévia por parceiros. Testes iniciais demonstraram falhas na triagem automática de imagens que exigem correção técnica.  
  
**Fraudes e fragmentação da jornada**  
A fragmentação da experiência do usuário gerou discrepâncias visuais em fluxos integrados via iframe. A alta incidência de golpes telefônicos exigiu a adoção de novas contramedidas de segurança operacional.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Alinhar casos vendas: Analisar casos específicos de negociações de valores e alinhar diretrizes com o time de vendas.
  - \[Tatiana Nogueira\] Mapear golpes recebidos: Realizar um levantamento com base nas gravações de chamadas de tentativas de golpe recebidas.

  
  

### **Detalhes**

**Alinhamento com a equipe de vendas e o agente de inteligência artificial**: Tatiana Nogueira levantou os números atualizados trazidos por Raquel e apontou um desalinhamento com a equipe de vendas, que está focada em refluxo, citando uma negociação atípica em um caso de Greyzone. Nessa negociação, o agente de inteligência artificial começou oferecendo R$ 9.800 e reduziu o valor progressivamente de R$ 100 em R$ 100 até chegar a R$ 5.000, com a concordância do cliente, embora a transação não tivesse aprovação interna.

-----

**Status do agente de vistoria e formalização**: Tatiana Nogueira relatou que o agente de vistoria estruturado por Maria está pronto, mas a entrada de casos está travada devido a um problema de política, havendo avanços na parte de formalização ([00:00:51](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.rswdq0wym4o5)). A vistoria anterior dependia de fotos avaliadas por humanos em um parceiro, enquanto o novo agente analisa as fotos diretamente, cabendo ao parceiro apenas a captura e o armazenamento ([00:01:15](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.isvzj5dz4lt1)).

-----

**Implementação e arquitetura do componente de vistoria**: A implementação do componente de vistoria na arquitetura foi realizada por Zerasset, com acompanhamento de Lucas ([00:01:35](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.k57a1823nsaz)). Tatiana Nogueira destacou que uma foto de um teclado enviada em caráter de teste acabou sendo aprovada pelo sistema, levantando preocupações sobre a confiabilidade da análise automatizada. A equipe técnica justificou o ocorrido por configurações específicas, mas a situação evidenciou falhas na triagem ([00:01:59](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.6jna4c5uywrw)).

-----

**Decisão assistida e governança do processo de vistoria**: Tatiana Nogueira discutiu a atuação humana parcial em processos de inspeção por meio de decisão assistida, que apresenta retornos rápidos de aproximadamente um minuto ([00:02:49](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.gnlinb5lin6e)). A responsabilidade pela captura, inicialmente alocada com User Asset, foi debatida quanto a uma possível realocação futura para a área de Trust, devido à similaridade com fluxos de checkout e prevenção de fraudes ([00:03:10](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.coyea1aqva7e)). Além disso, Tatiana Nogueira contrastou a vistoria com a experiência de envio de documentos de identidade, que possui uma jornada mais guiada, automatizada e robusta sem necessidade de análise humana de conteúdo ([00:04:26](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.a2ndlin9tvm5)).

-----

**Jornada do usuário e fragmentação da experiência**: Tatiana Nogueira apontou que a nova jornada de vistoria incorporada via iframe gera uma discrepância visual em relação ao estilo da interface própria da empresa. Em contrapartida, observou-se um ganho relevante de conversão na validação de documentos de identidade ao substituir a experiência pura da Serasa por uma experiência própria ([00:05:18](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.7pcbw6qfxqb6)). Tatiana Nogueira criticou a fragmentação geral da infraestrutura, dos silos de dados e da experiência do usuário, resgatando o incômodo inicial com o envio de links externos ([00:06:00](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.y5zs5o73y3gq)).

-----

**Incidentes de fraudes financeiras e golpes telefônicos**: Tatiana Nogueira abordou a alta incidência de fraudes e a vulnerabilidade dos usuários diante de golpes sofisticados, relatando uma tentativa recente de fraude direcionada que utilizou dados reais, como número de agência e conta bancária antiga ([00:06:22](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.xz87ls7gapq8)). Tatiana Nogueira e Fernando explicaram que os golpistas agem de forma profissional, utilizando números reais de WhatsApp e nomes associados a instituições bancárias como o Itaú para simular gerentes ([00:06:52](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.6fighyyxxfce)). Como contramedida, Tatiana Nogueira relatou gravar todas as ligações recebidas no celular devido à frequência de tentativas de golpes por telefone ([00:07:38](https://docs.google.com/document/d/1U7VknNF8OdH0fQkOxWr1czfkymIZDOJEM8nFyWON7ec/edit?ouid=108913238464406425154#heading=h.a6v8e6p7mlju)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fq-xuqexrNFwxgGw-OlzDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 11, 2026

## **Check point Modernização  - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** noite, eh, eu queria levar esse ponto da Raquel, os números atualizados. Não sei se tem mais algum alguma pauta. É isso do ah e do agente de a, né? Eh, acompanhar ali com sales. Eu peguei alguns casos ali que eu quero alinhar com eles, mas eles estão focado em refluxo. Teve uma conversa bem esquisita num caso de Greyzone.

  
  

### **00:00:29**

  

**Tatiana Nogueira:** Então a gente ficou tentando chegar numa oferta pro cliente, sabe? Não conseguia chegar. Então a conversa começou o agente falando de 9.000 R$900 terminou em 5.000, só que ele ficava baixando de R$ 100 em R$ 100 de R 9800 até 5.000 E o cliente falando sim, pode ser sim pode ser sim pode ser. aqui para resiliente dinheiro aqui.

  
  

### **00:00:51**

  

**Tatiana Nogueira:** Aprovado em nenhum lugar a gente também não aprovou aqui. Isso aí eu repassei lá para eles. Então, né? Isso. E aí da Maria eh, ela falou que tá pronto a gente de vistoria, mas não tá entrando nenhum caso por causa do problema que a gente tá na política. Eh, mas então tá avançando lá por ela ter os agentes ali nessa parte de formalização.

  
  

### **00:01:15**

  

**Tatiana Nogueira:** O agente de vistoria, ele a nossa vistoria era feita pelo próprio cliente com fotos que eram avaliadas por uns humanos em um parceiro. O nosso agente de substituí a gente analisa que analisa a foto. É, a gente não é o parceiro. O parceiro só põe a foto pra gente só para pegar foto e a captura.

  
  

### **00:01:35**

  

**Tatiana Nogueira:** Você acredita nisso? Acredito paga por isso. Aham. Exatamente. Eles vem tudo bem porque hoje, tipo, a gente vai bicodava isso em 10 minutos, mas até uns anos atrás não é uma experiência legal. E eles vem que eles fazem uma pré-análise. Mas aí aqui foi o Lucas tava acompanhando na época e o Zerasset foi que implementou esse esse componente lá no arquitetura.

  
  

### **00:01:59**

  

**Tatiana Nogueira:** Ele falou que tirou uma foto do teclado, mandou e passou. Mentira. Foi essa não sabia. Aí eles justificaram que não tava usando não sei o quê do não sei o quê, mas ficou um pouco estranho. Tá a entender que dá para pergar qualquer coisa que passa. pode não ser totalmente verdade pelo todo.

  
  

### **00:02:19**

  

**Tatiana Nogueira:** A experiência é é bem, provavelmente eles devem ter uma equipe reduzida e eles fazem para amostragem e aí essa saiu fora da mostr e situação, né? Então, análise e análise efetivamente é a área de formalização que ele ditas que deve ter uma meia ali fazendo o cara claxar as fotos e o teclado não passou por nenhum dos me surpreendeu a car big data.

  
  

### **00:02:49**

  

**Tatiana Nogueira:** Eles falam eles têm atuação humana em alguns processos que é o que a inspeção. Fala é uma eh decisão assistida. assistida. Só que é muito vai, beleza, a gente tá falando que às vezes leva um minuto para voltar, mas pô, um negócio que eventualmente depende de um ser humano levar um minuto para ter um retorno é muito rápido.

  
  

### **00:03:10**

  

**Tatiana Nogueira:** Isso não é trust, né? Eh, essa captura, essa parte tinha ficado com user asset, é porque tinha a ver com a garantia organização de squads, eh, a gente até poderia pensar se esse poderia ficar com trust futuro, porque tem a ver com checkout de fraude, o mesmo problema. Não, não seria estranho se ficasse com trust.

  
  

### **00:03:44**

  

**Tatiana Nogueira:** Não, não, só essa parte da discutir aí fica com hoje ficou com orchestration porque era parte Чест. coloca um padrão com parte de É porque se a gente usa uma empresa só para capturar foto e a gente que analisa é isso, é esquisito mesmo, porque assim, no caso de biometria e a gente usa, é uma empresa que faz análise pra gente, né?

  
  

### **00:04:26**

  

**Tatiana Nogueira:** baixar uma base e retorna resultado. Agora não tá adicionando inteligência alguma no processo. E e outra coisa, quando o cliente manda documento, a gente bate numa base também para checar o documento dele. O documento entidade, sim. Tá, porque aí sen não seria o mesmo problema na experiência, não. Não. O documento de identidade a gente tem uma experiência que ela é mais guiada, tá?

  
  

### **00:04:50**

  

**Tatiana Nogueira:** Então o componente ele já orienta melhor ali a forma de estramear o documento, de tirar para frente verso, se é um sim, se é um uma CH, coisa do tipo. E ele roda uma uma análise automática aí que aí sim é mais robusta. Tanto que a gente não tem nem análise humana do conte. Agora o da vistoria não é legal.

  
  

### **00:05:18**

  

**Tatiana Nogueira:** colocou ainda é uma jornada que não é tão legal, porque na experiência antiga ela direcionava o cliente pro pro parceiro. Na nova a gente entendeu que era um caminho melhor embedar a experiência via frame na nossa, só que dá umaada visual porque não é exatamente a nossa experiência do estilo assim, fica a mesma coisa. E a gente viu um ganho grande no documento com documento de identidade, eh, quando a gente parou de usar a experiência pura serasa e começou a usar a nossa experiência, a gente viu um ganho de conversão importante.

  
  

### **00:06:00**

  

**Tatiana Nogueira:** Mas é, é, é mais fluido, né? Ficar mais com a mesma cara, dá mais segurança pro cliente, a gente consegue resolver mais da cidade. Isso foi uma das coisas que eu quando cheguei aqui achei muito estranho, né? Bom, nossa infraestrutura ela é fragmentada, nossos cidades dados são fragmentados e nossa experiência ela é muito fragmentada, né?

  
  

### **00:06:22**

  

**Tatiana Nogueira:** Essa coisa de mandar link para fora e mais eh sempre me me incomodou um pouco assim na na chegada. E quem não é um produto financeiro, tem muita fraude por aí, né? O usuário acaba ficando um pouco o que eu percebo saiado. Esses dias atrás eu recebi um um de golpe quase lançou. Ele usou o meu banco, meu número da conta.

  
  

### **00:06:52**

  

**Tatiana Nogueira:** Eh, Fernando. Pera aí. Ó, os caras só fam Eh, o que aconteceu é que como eu mudei de agência, o Ru da mudou também e eles mandaram um aviso relativo à minha. Eu sei que o Itaú não manda nada disso, mas eh então já era uma fraude, mas eles usaram o meu nome completo, o a minha agência bancária, meu número de conta antigos, né?

  
  

### **00:07:18**

  

**Tatiana Nogueira:** Us, mas daí isso aí é é foi a única coisa que na cara deu de cara que que se derrama no B. Eles são muito profissionais, eles ligam para você de número real de WhatsApp, sabe? Tipo assim, sei lá, a sua gerente do seu banco te manda um WhatsApp de verdade, o número real. Aí vai aparecer lá Tatiana.

  
  

### **00:07:38**

  

**Tatiana Nogueira:** Tatiana é Banco Itaú. Aí começa a ligar, tipo, banco Itaú, você fala é gerente, não é? Tá aprendendo também. Uhum. Eu gravo todas as ligações que eu recebo no celular e eu só recebo golpe. Ninguém liga mais para o número de telefone. E aí tem eu tenho várias aqui, eu quero fazer um lado aí a

  
  

### **A transcrição foi encerrada após 00:08:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
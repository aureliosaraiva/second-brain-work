# ð Anotações  

 18 de ago. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Guilherme Zangali~~](mailto:guilherme.zangali@creditas.com.br)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA4MThUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.1e2hgmx0bw2h) 

  

### Resumo

Daniely Luz Santos atualizou a equipe sobre sua saúde, mencionando cólica renal e infecção, o que a levará a se ausentar para exames. Pedro Correia levantou questões sobre a migração de dados da Brazy para a Creditas, onde Daniely Luz Santos explicou o uso do User ID e a não aplicabilidade do MDM para esse fim.

Preocupações sobre o Person e o CRM foram levantadas, com Daniely Luz Santos esclarecendo que o problema do CRM é específico e a solução via CDP é eficaz. Daniely Luz Santos informou a Pedro Correia que revisará o material do North Star, finalizará o plano de 2026 e as documentações de backoffice e LOAN.

Henrique Luiz Sousa e Daniely Luz Santos confirmaram o fechamento da atividade de documentação de requisitos, enquanto Rodolfo Borges Oliveira discutiu testes de consumidores e a alteração de nomes de PRs. Eduardo Costa expressou preocupação com o uso do Mongo DB para o componente Person, sugerindo a migração para PostgreSQL, com Rodolfo Borges Oliveira propondo antecipar a parte do código para agilizar o processo.

### Detalhes

  - **Saúde de Daniely Luz Santos** Daniely Luz Santos atualizou a equipe sobre sua condição de saúde, revelando que teve cólica renal e está com uma infecção nos rins, chamada pielonefrite ([00:00:00](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.kf14h98m0zhf)). Ela mencionou que o médico está investigando a possibilidade de pedras nos rins devido à demora para a infecção aparecer ([00:03:28](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.adkfcnds8ege)). Daniely Luz Santos também informou que precisará se ausentar em alguns horários durante a semana para realizar exames e consultas com um nefrologista ([00:00:00](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.kf14h98m0zhf)).
  - **Migração de Dados e Identificadores Únicos** Pedro Correia levantou uma discussão sobre a migração de dados da Brazy para a Creditas, questionando o uso do MDM em vez do "person" para coletar um identificador único. Daniely Luz Santos explicou que o User ID é gerado antes do cadastro do usuário na Creditas para rastrear a pessoa desde o primeiro momento de entrada ([00:04:52](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.ipy46pait48v)). Ela esclareceu que o MDM não é utilizado para esse propósito, pois o "person" e o MDM exigem um CPF ou chave básica, o que não faz sentido para a situação ([00:06:29](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.2whagcu7eldv)).
  - **Preocupações com Person e CRM** Pedro Correia expressou surpresa com a conversa de que o Person precisaria de ajustes, e Daniely Luz Santos associou isso a comentários do time de CRM. Daniely Luz Santos expressou sua preocupação com a percepção de que o Person não resolveria os problemas do CRM, pois o problema do CRM era muito específico e a solução atual via CDP é uma conexão entre Segment e MDM, permitindo o envio de várias chaves ([00:09:17](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.tn21fmiitxuu)). Ela ressaltou a importância de esclarecer essas diferenças para garantir que não haja informações incorretas dentro da equipe de Data ([00:10:35](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.ejvinppdaasy)).
  - **North Star e Plano 2026** Pedro Correia perguntou a Daniely Luz Santos sobre o material do North Star, e Daniely Luz Santos informou que irá revisá-lo com a Carol, visando validar 100% dos comentários até o final do dia ([00:11:50](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.4g8df87emu89)). Daniely Luz Santos também mencionou que sua programação para a semana inclui fechar o plano 2026 e trabalhar nas documentações de backoffice e LOAN, com o objetivo de finalizá-las ([00:15:57](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.dgiawy7xrs92)). Ela planeja iniciar as discussões para o planejamento do Q4 ([00:17:16](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.6czw4jmfpm7c)).
  - **Atividades e Status dos Projetos** Henrique Luiz Sousa perguntou a Daniely Luz Santos se a atividade de "documentar requisitos" poderia ser fechada, e Daniely Luz Santos confirmou que sim ([00:15:57](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.dgiawy7xrs92)). Rodolfo Borges Oliveira comentou sobre os testes dos *consumers* que implementou e uma alteração no nome de uma PR, que estava como "source type" e será revisado para algo mais ligado ao tipo de origem da informação ([00:13:23](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.ulaoud97s0wj)). Henrique Luiz Sousa e Pedro Correia também discutiram a duração de uma reunião de refinamento, com Pedro Correia sugerindo estender de 30 minutos para uma hora ([00:19:24](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.6pl7vzr1ex98)).
  - **Migração de Banco de Dados do Componente Person** Eduardo Costa levantou uma preocupação sobre o uso do Mongo DB como base de dados para o componente Person, explicando que é o único cluster compartilhado entre todas as aplicações e que tem apresentado episódios de alto consumo, podendo afetar a Creditas como um todo ([00:19:24](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.6pl7vzr1ex98)). Ele mencionou que já existe uma tarefa em backlog para a migração para PostgreSQL, um banco de dados mais amplamente usado na Creditas com um processo de acompanhamento mais maduro ([00:20:37](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.xw3bub3kceut)). Rodolfo Borges Oliveira sugeriu antecipar a parte do código, provisionando o banco e desenvolvendo o código antes da migração de dados, para agilizar o processo ([00:21:57](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.41o9zog540ll)). Eduardo Costa concordou que é algo a ser discutido, considerando a opção de manter a estrutura de dados como JSON no PostgreSQL para facilitar a migração ou definir um modelo de dados estruturado ([00:23:24](https://docs.google.com/document/d/1oqKe3T3E-xhcVfklm8iMaiIz9TptsypkEM4ns-8q8VM/edit?ouid=108913238464406425154#heading=h.3j7zx0vhtfim)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8TXuMBamksILTITwUXPTDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 18 de ago. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** Так.  
**Pedro Correia:** Tudo bem?  
**Daniely Luz Santos:** Tudo bem? E você?  
**Pedro Correia:** Tá melhor eu mensagem agora. Não sabia que você tava mal.  
**Daniely Luz Santos:** Hospital desfalecida. Eu tive cólica renal na sexta-feira.  
**Pedro Correia:** Sério? Mas o que aconteceu? Tava mal de novo. Não. Caramba.  
**Daniely Luz Santos:** Eh, tô com infecção nos rins e aí eu tava investigando, tô vou começar a investigar a semana, pode ser que eu fique alguns dias eh desaparecida em alguns horários, porque eu vou ter que fazer um exame de tomografia, essas coisas só no horário comercial, né? E é sábado eu tava assim, não levantava a cabeça.  
**Pedro Correia:** Nossa.  
**Daniely Luz Santos:** Eu emagreci 2 kg de sexta para cá, tipo, situação crítica, mas nada como drogas, né, gente?  
**Pedro Correia:** Sério? Ô louco. Kom.  
**Daniely Luz Santos:** Brinc, gente, só d contexto remédio, tá? antibiógico.  
**Eduardo Costa:** Entrei. A primeira coisa que eu vi nada como drogas.  
**Henrique Luiz Sousa:** Ouv.  
**Daniely Luz Santos:** Ai não, é que eu tive sexta-feira eu fiquei off e até explicando. Semana passada, gente, já passar minha parte da dele aqui que da semana passada eu só consegui entregar o plano e ainda eu acho que hoje vale a gente revisitar porque eu tava eu tava desde segunda-feira com uma dor e aí a dor foi piorando.  
   
 

### 00:03:28

   
**Daniely Luz Santos:** Na sexta ela veio com febre, eh, enjoo, dor no corpo, tudo junto. Fui pro pronto socorro, estou com infecção renal. Eh, e aí chama piela nefrite, o nome completo dela. Eh, e o médico tá com tá investigando pedra nos rins porque demorou paraa infecção aparecer, então ele acha que pode ser pedra nos rins. E aí eu devo ficar ter ter que sair a semana porque eu tenho o retorno do nefrologista também e tudo mais, mas fiquei ali sobre o uso de emagreci 2 kg de engio, como eu fiquei com nada, mas tô bem hoje, tá gente? Só para deixar claro, assim, nada como remédios, vou usar outra palavra para nãoar mal, mas também antibiótico e tô tomando medicação para dor e tô bem de boa, não?  
**Pedro Correia:** Boa. Espero que seja melhor. Qualquer coisa conta com a gente aí, tá bom, Dan?  
**Daniely Luz Santos:** Sim, essa semana vou sair com as coisas, tá gente? Semana passada eu tava fazendo e ainda teve monográfico do C semana passada, então assim, botei toda a minha energia lá, então perdi chat, perdi tudo porque não não tinha muita saúde depois das 5 6 da tarde, assim, tava meio mal mesmo.  
   
 

### 00:04:52

   
**Daniely Luz Santos:** M.  
**Pedro Correia:** Imagina. O Rodolfo também disse que ele vai se atrasar um pouquinho, mas a gente pode ir batendo papo. Ô, Danis. E aproveitando eh só comentando aqui contigo sobre, eu acho que esse é um tema até relevante pra gente falar isso do fórum. Eh, eu tava numa discussão semana passada sobre migração da Brazy, eh, da responses para Brazy, tá? Eh, e uma coisa que eu achei bem estranho assim, que duas coisas achei bem estranha, sendo muito sincero. A primeira foi que o pessoal tá utilizando, não tá utilizando person para coletar um identificador único da Creditas, tá utilizando o MDM. Eu achei um pouco estranho.  
**Daniely Luz Santos:** Não, não utiliza o MDM não, tá?  
**Pedro Correia:** Eh,  
**Daniely Luz Santos:** Eu vou explicar que eles não sabem explicar às vezes.  
**Eduardo Costa:** é o user ID, né, que gera no front.  
**Daniely Luz Santos:** Respond. É, é porque o user ID ele é gerado mesmo.  
**Eduardo Costa:** É.  
**Daniely Luz Santos:** A ideia do user ID ele é gerado antes da pessoa eh ter cadastrado na Creditas. A gente usa o user ID para construir desde o momento, é, antes de acquisition, para você ter uma noção, que é a partir do momento que a pessoa tem um identificador forte, que a gente chama, que é pode ser o mobile ID, o o GA ã ID e tem mais outro identificador, a gente já gera um ID para ele.  
   
 

### 00:06:29

   
**Daniely Luz Santos:** É, esse ID ele é mais volátil, até que tem o CPF, ele pode ir se alterando, mas o user ID é gerado desse momento pra gente traqueando a pessoa desde o primeiro momento que ela entra. E se ela retornar, por exemplo, eu tenho CPF dela, o user ID dela, se ela retornar, eu quero identificar ela sem criar um anonymous ID, uma questão de custo na segment, porque eu ficava gerando vários anônimos lá. Então, se eu já sei que esse mobile já entrou aqui, eu identifico ele primeiro pelo CPF daquela pessoa, é, pelo mobile ID da pessoa. Então, por isso que a gente não usa o person que não faz sentido para pra situação e não é do MDM. também foi uma grande mudança, porque o MDM tinha o mesmo problema da person que a gente precisa de um CPF, precisa de uma chave básica. Então não é nem do MDM também não, porque a gente quis desatrelar.  
**Pedro Correia:** Uh.  
**Daniely Luz Santos:** Isso é uma chave de ID da navegação da pessoa.  
**Pedro Correia:** E onde que é gerado isso, sabe?  
**Daniely Luz Santos:** Eh, na na antiga Stippi e aí tem um nome mais bonito. Eu te passo depois. Eu peço pro Fabrício me mandar, mas tem é uma uma API da nossa mesmo, da segment da CDP, né?  
   
 

### 00:07:46

   
**Pedro Correia:** Ah, tá, entendi.  
**Daniely Luz Santos:** Não é da segment segment de ferramenta, é da plataforma em si.  
**Pedro Correia:** Boa. Лиду.  
**Eduardo Costa:** Não, acho que é na primeira tela que abre já tem uma integração ali do front estrutura de data. Eu não sei também qual é a P e como funciona, mas o que eu sei alto nível é isso, sabe? mesmo antes de cadastrar um lead, já tem um identificador que é gerado ali no fronte e que ele vai sendo propagado e que na visão de data para eles, esse é o identificador único. Inclusive, quando tem algumas rotinas de enviar dados pro segment, tanto no front quanto no back end, eh ele passa por uma PI que eh que a gente que chama event track. E essa page eventra, um dos objetivos dela é resgatar esse user ed. Então tem até algumas fotinas que dado outros identificadores, ele consegue chegar no user ID. O próprio Aquis é uma das formas de conseguir fazer essa relação. Então, na visão de data, esse acaba sendo assim, data que eu digo mais de topo de funil nessa parte de marketing. Acho que é o que eles mais olham mesmo.  
**Pedro Correia:** Hum, boa. Legal. E outra coisa que eu fiquei um pouco que eu até mandei para fiquei um pouco, não é recioso, mas eu fiquei um pouco surpreso que nessa conversa a galera falou que Personalha de arrumar algumas coisas.  
   
 

### 00:09:17

   
**Pedro Correia:** Então, acho que eh eu tenho um pouco de receio não  
**Daniely Luz Santos:** Ah, mas foi foi CRM que falou isso. foi deita. Estranho, tá?  
**Eduardo Costa:** É porque na visão do CRM realmente, né, o Person não vai ajudar CRM agora.  
**Daniely Luz Santos:** Eu vou conversar com eh eu a eh eu depois você me passa no chat eh as pessoas acho que  
**Eduardo Costa:** Eh, e também Perso não vai resolver os problemas de data, né? Pera é um dos lugares que vai ser usado como fonte. Mas eu também fiquei surpresa assim quando o Pedro me disse  
**Pedro Correia:** Ja. Угуm.  
**Daniely Luz Santos:** eh o ponto aqui é que para pro pro contexto de CRM ah a personada para resolver o problema de CRM. Acho que esse é o ponto. E CRM tem muito, muito, muito cor de enriquecimento também, tipo, a gente recebe dados que o que as empresas parceiras mandam, né? E aí que não vai ser o nosso core mesmo. Eh, mas me me preocupou por ser direita, tá?  
**Pedro Correia:** Mas eu o objetivo não é nem pegar e eh expor. Eu acho que o objetivo, meu objetivo principal é putz, se essa é uma percepção até dessas das pessoas de datita, a gente tem que ter um pouco de cautela ou até explicar um pouco mais sobre o que que é personal.  
   
 

### 00:10:35

   
**Daniely Luz Santos:** Porque quando eu entrei até até trazendo aqui, quando eu entrei falaram assim, ó: "Não pode colocar o MDM de nome de person, nada relacionado a person porque a gente tem trauma. Person  
**Pedro Correia:** Угуm.  
**Daniely Luz Santos:** não resolve nada. Tipo, so bem transparente assim, tipo lá dois anos e pouco atrás. Eh, mas porque o problema de CRM era muito específico e tinha que ser um grande agregador de e a gente hoje a gente consegue enviar pela CDP porque a solução de de CRM é uma conexão entre segment e MDM, não só MDM, porque eu posso mandar só o e-mail da pessoa se ela cadastrou no leitador, aí não é MDM, aí é segment direto. A gente manda várias chaves para o o MDM é como se fosse um birô da segment e vai mandar o dado que ela ainda não tem. Mas me preocupa, Pedro, eu não acho que é não acho, não entendo você como uma caça as bruxas aqui não e tal. Me preocupa porque eu achava que isso era apaziguado dentro de deita e às vezes as pessoas expressam errado assim. Então, acho que é importante eu conversar e trazer pro porque acho que a gente tem, eu tenho levado muito a grande parceria, assim, os dois lados vão crescer muito.  
   
 

### 00:11:50

   
**Pedro Correia:** M.  
**Daniely Luz Santos:** Eh, e hoje para mim é muito claro a diferença entre os dois, sabe? Tipo, não tenho nenhuma dúvida e a importância dos dois. Eh, até porque senão a Porção teria que tá resolvendo muita coisa e o MDMD teria que tá resolvendo muita coisa que traria uma complexidade que não faz sentido para ambas as aplicações. Então, depois me passa de verdade que eu vou conversar com não com as com a pessoa em si, eu vou garantir que a mensagem seja passada e que a gente não tenha detratores dentro de Deito. Acho que não faz sentido.  
**Pedro Correia:** Boa. Fechado. É, ô Dani, outra coisa, aproveitando, eu também coloquei algumas mensagens, algumas coisas no material de p\*\*\*, esqueci North Star, tá? Não sei se chegou a bater olho.  
**Daniely Luz Santos:** Grande astar não vou olhar hoje. Eu vou, eu combinei já mandei pra Carol. Hoje é o último dia, né? Então eu vou olhar com a Carol que eu dou um OK para ela eh de PPMA. Carol eh hora que finalizar. Eh, mas acho que que vou tentar validar 100%. Antes com todos os comentários até o final do dia, eu dou um OK.  
   
 

### 00:13:23

   
**Daniely Luz Santos:** Manda lá no grupo a hora que eu fechar, eu mando mais você, tá bom?  
**Pedro Correia:** Uhum. Boa. F. Tranquilo.  
**Daniely Luz Santos:** Na sexta eu não olhei mesmo.  
**Pedro Correia:** Não devia ter olhado. Boa. Eh, aí só comentando. Ô, ô Henrique, vamos só comentar rapidinho ali sobre mais que o Rodolfo não esteja aqui, acho que vale a pena só deixar todo mundo na mesma página sexta-feira.  
**Henrique Luiz Sousa:** Boa. Eh, que que eu acho que eu vou compartilhar o board aqui. Pera aí, só um minuto.  
**Pedro Correia:** Obrigado.  
**Henrique Luiz Sousa:** Ó, falou no Rodolfo, ele chegou, hein?  
**Daniely Luz Santos:** pontual. Rodolfo.  
**Rudolfo Borges Oliveira:** Opa, desculpa aí, pessoal.  
**Daniely Luz Santos:** Não, você foi pontual. A gente tava falando de outro assunto que chegou na na parte do boot desapareceu.  
**Rudolfo Borges Oliveira:** Boa.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Deixe então. Acho que tá.  
**Henrique Luiz Sousa:** Eu compartilhei aqui se você quiser comentar.  
**Rudolfo Borges Oliveira:** Tá bom. Ah, acho que essa ali tá faltando os testes da dos consumers que eu implementei aí para concluir, tinha uns tesques de backofs que eu Ah, tá ali.  
   
 

### 00:14:51

   
**Rudolfo Borges Oliveira:** A gente colocou.  
**Pedro Correia:** Pô, já tava falando caramba, matou todas as as duas semana passada.  
**Rudolfo Borges Oliveira:** É, então é, tava exatamente isso.  
**Henrique Luiz Sousa:** É que eu selecionei só com a sign.  
**Rudolfo Borges Oliveira:** Eh, dessa dali do do CV, eu conversei com o Edu na sexta e acho que o nome ali não ficou legal, né? Daí a gente vai, vou voltar ali para revisitar aquela questão do nome que inicialmente tava como um source type. Então, acho que vou vou subir só uma uma alteraçãozinha rápida nessa PR, mas acho que basicamente isso dessas aí. Eu não fechei nenum nome, ainda pensei bastante na seesta, mas dar nome as coisas é complicada. Mas eu entendi ali o que o Edu comentou. Acho que tá mais ligado ao tipo, né, de person a a informação está vindo.  
**Eduardo Costa:** M.  
**Rudolfo Borges Oliveira:** Então, acho que faz sentido. Eu vou dar uma alterada só nesse ponto. Acho que é isso. Dessa outra é só os testes integrados que eu tô ali, que na verdade já existe testes integrados, só que como eu mudei a lógica, um consumer que existia hoje só tá jogando na no no fila.  
   
 

### 00:15:57

   
**Rudolfo Borges Oliveira:** E aí eu implementei outro para poder fazer a tratativa, que é o que existe atualmente. Então tem que mudar a lógica ali dos testes integrados um pouquinho.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Acho que é isso.  
**Henrique Luiz Sousa:** Ô Dani, essa de documentar requisitos a gente pode fechar?  
**Daniely Luz Santos:** Aí pode, pode.  
**Henrique Luiz Sousa:** Pode.  
**Daniely Luz Santos:** Essa já tá fechada. Eu já fiz todos os ajustes. Aí eu vou essa semana a minha passa, aproveitando que eu abri o microfone aqui, essa semana a minha programação eh hoje fechar o plano 2026 efetivamente e aí trabalhar na da na do backoffice e loan aqui para fechar as duas que estão em aberto. Acho que dá para fechar as duas essa semana, porque eu tenho bastante documentação no backoffice e aí eu tenho uma reunião na quarta com o pessoal de backofice para fechar essa documentação. Então, acredito que eu consiga fechar as duas. Eh, vou criar porque a do backoffice tem, mas acho que do backoffice tem aí. Eh, mas eu vou criar a de LOAN, que ainda não tem. Eh, nesse caminho até trazendo aqui, eh, eu acabei de mandar pro pessoal de PPMA perguntando sobre o plan planejamento de Q4, porque daqui a pouco vai bater isso na porta.  
   
 

### 00:17:16

   
**Daniely Luz Santos:** E aí eu acho que na dúvida é melhor a gente ir usando essas agendas que a gente tem para ir discutindo o que que a gente vai trazer para Q4 e tal. A hora que chegar a gente já tá muito mais amenizado. Eles falaram que vai ser mais tranquilo, mas a gente precisa fechar, né? Acho que indiferente deles, do quanto eles vão cobrar, acho que pra gente efetivamente. Então, eh, acho que vale essa semana minimamente abrir um documento mesmo pra gente ir discutindo. E, Pedro, a semana a gente começa o monográfico, né? Vamos começar. Vai dar certo.  
**Pedro Correia:** Pois é, mais um.  
**Daniely Luz Santos:** Mais um.  
**Pedro Correia:** Eh, e ficou para imperson, eu não me lembro.  
**Daniely Luz Santos:** Eu tenho mais um com Sérgio essa semana porque ele pediu para expandir, mas tá tudo bem. Esse é só apresentar. A na Lu falou que puxou pro Impersonal. Eu, deixa eu só ver aqui. Ah, já tem aqui agenda. Eh, terça-feira 10 da manhã.  
**Pedro Correia:** Hum, boa. Legal.  
**Daniely Luz Santos:** Ah, não tinha visto ainda também não.  
   
 

### 00:18:17

   
**Pedro Correia:** É, boa.  
**Daniely Luz Santos:** Beleza.  
**Pedro Correia:** Legal.  
**Daniely Luz Santos:** Mas tem aí um prazo legal para trabalhar e os que fechar bem.  
**Pedro Correia:** Eh, ô Henrique, naquela atividade da Dani, coloca como tag, como flag, na verdade. Ai, esqueci como que é o nome da flag. Ai, eu vou pegar porque como como a gente deixou muito tempo parado, ela vai contar contabilizar como é?  
**Daniely Luz Santos:** Não conta não, Pedro. Valideixa não conta no roteio.  
**Pedro Correia:** Olha que bom.  
**Daniely Luz Santos:** É, eh, eu tenho aqui, eu mando para vocês. Eu tenho anotado aqui todos que não conta. Eu vou mandar aqui nesse chat, gente, só para não mandar fora de contexto em outro lugar, mas validation. Eh, o que na verdade eu tenho que conta aqui. Aí tudo fora deste aqui não conta. Foi o pessoal de PPMA que me mandou. Então, descobri conta. Eh, e aí te validation conta validation não.  
**Pedro Correia:** Ah\! Ah\! Bo\! Perfeito.  
**Daniely Luz Santos:** Por isso que eu tava tranquila, tá?  
**Henrique Luiz Sousa:** Boa.  
**Daniely Luz Santos:** Só para deixar claro.  
**Pedro Correia:** Legal.  
   
 

### 00:19:24

   
**Henrique Luiz Sousa:** Tá, na verdade são esses os que contam, então fora fora disso, tá?  
**Daniely Luz Santos:** É, esses são os que contam. Fora disso não conta. Tudo que a gente deixar fora não conta custo.  
**Henrique Luiz Sousa:** Entendi. Legal.  
**Pedro Correia:** Tá bom.  
**Henrique Luiz Sousa:** Boa.  
**Pedro Correia:** Eh, bom. Ô pessoal, vocês foram Henrique, você foi bem audácoso colocar só meia hora pra gente fazer refinamento ali de pessoa verificada manhã, hein? Ah, joga para uma hora daí.  
**Henrique Luiz Sousa:** Será que é pouco? Boa. Vou vou aumentar o tempo, então.  
**Pedro Correia:** É isso, pessoal. Pô, eh, ah, estamos quase finalizando. Finalizamos o primeiro época ou ainda não? Eu não me lembro.  
**Henrique Luiz Sousa:** Tá fechando, né? Falta, acho que falta o último card.  
**Pedro Correia:** Hum. Boa. Estamos quase.  
**Rudolfo Borges Oliveira:** test integradas desse último C.  
**Pedro Correia:** Boa.  
**Eduardo Costa:** Ah, deixa, deixa eu comentar um ponto. Eh, na semana passada a gente teve um episódio assim, dando um passo atrás, né?  
**Henrique Luiz Sousa:** Boa. Ah.  
**Eduardo Costa:** Hoje o componente de Persons, ele usa o Mongo DB como base de dados.  
   
 

### 00:20:37

   
**Eduardo Costa:** Eh, o Mongo DB é um alternativa, né? A base de dados não relacional na Creditas, que ela foi usada para alguns sistemas eh alguns anos atrás, mas ela é muito pouco usada hoje para novos sistemas. Eh, e sinceramente, a maioria dos usos não foi muito justificável assim, sabe? A gente realmente não ganha o valor de usar uma outra opção. Em paralelo a isso, a a sei lá, 95% ou mais das aplicações acreditas usam postgres como banco de dados e tem uma série de benefícios de usar postgres porque o time de data de database, né, eles têm um acompanhamento e um processo muito mais maduro para uso no postp. Eh, e aí o problema hoje do Mongo DB que a gente tem é o fato de ele ser o único cluster compartilhado entre todas as aplicações que fazem uso. Então, é como se fosse uma única instância de pôstes e todo mundo tá pendurado lá. E tem alguns processos até fora de aplicação, como extração de relatórios num contexto aí de pós-originação. E semana passada, de novo, teve um episódio de autoconsumo nesse banco, eh, que o time de database eles olharam ativamente, né? Mas aí o pessoal atuou lá para não gerar problemas. Mas aí mais uma vez eu fiquei preocupado, né? Porque se a gente vier ter um problema nessa estrutura e afetar person, a gente afeta acreditas como um todo.  
   
 

### 00:21:57

   
**Eduardo Costa:** A gente já tem no backlog uma tarefa sobre isso, né? como que seria esse processo de migração de banco, que com certeza não é algo simples, mas eu sei que tem alguns projetos que já passaram por isso, principalmente em pós-originação. Eu vou eu vou puxar algumas pessoas para conversar, tanto lá de pós originação quanto de pessoal que trabalha com database, né, para entender como que seria esse processo, até questão de down time, etc. Não para algo que a gente vá puxar essa semana na próxima, mas para para pelo menos começar a a entender o que seria necessário para essa migração. Eh, considerando aí que a gente quer cada vez mais evoluir persons e ser ele mais usado, eu acho que isso é algo que a gente vai precisar fazer no médio prazo para trazer uma segurança maior. Então, acho que eu vou reservar um tempo para começar a olhar sobre isso, porque como vai ser um processo eh mais complicado, é bom a gente entender o tamanho desse problema, né, que vai ser essa migração.  
**Rudolfo Borges Oliveira:** Eh, eu tinha conversado com horário sobre isso, Adô, e até tinha até sugerido a ele a gente antecipar a parte de código, porque hoje a gente tem um objeto lá, um domínio Person, que é um documents do Mongo, né, que tem tudo dentro dele. E se a gente for ali para um relacional, a gente vai ter quebrar isso em várias outras entidades, né?  
   
 

### 00:23:24

   
**Rudolfo Borges Oliveira:** Sei lá se vai, não sei se a gente usa o IM aqui ou não, mas independente a gente vai ter que criar um aumentar o nosso domínio ali. Então, talvez faça sentido a gente já antecipar a parte de código. A gente já provisiona um banco, antecipa a parte de código e depois o código fica pronto só para essa migração de dados. Talvez faça sentido, porque a migração de dados realmente é complexa, Foi o né? que tinha comentado que iria dificultar um pouquinho, mas se a gente puder antecipar já o código, acho que já agiliza um pouco.  
**Eduardo Costa:** É, acho que é algo pra gente conversar, porque a gente tem não só projetos que migraram do Mupgris, mas outros projetos que já nasceram em Postgers, que o pessoal faz uso de estruturas em Jon binário no Postg e não é um problema assim e começa a ser um problema quando a gente eh precisa fazer filtros em cima desse Jason.  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Eduardo Costa:** Não que o post cris não dê suporte, eu acho que num cenário básico e médio ele atende muito bem, mas começa a ficar um pouco complicado.  
**Rudolfo Borges Oliveira:** Sì.  
**Eduardo Costa:** A gente tem um exemplo que é o componente de low application que é a solicitação do empréstimo, que assim quase todos os dados estão num Jason dentro do PostGIS e tem uma série de filtros a partir de API que são feitos e vir e mexe a gente tem alguns problemas ali de índex e performance, eu não diria nem por causa do banco, mas até um pouco de falta de conhecimento nosso.  
   
 

### 00:24:38

   
**Pedro Correia:** Так.  
**Eduardo Costa:** Então, mas é algo pra gente conversar. A gente tem até essa opção, sabe, de manter estrutura data como um Jason e se se funcionar vai facilitar bastante a migração ou a gente pensar nessa questão de ter um modelo definido na hora de salvar os dados também.  
**Pedro Correia:** E a gente também não precisa fazer fazer um big bang.  
**Rudolfo Borges Oliveira:** Ah, perfeito. Ja.  
**Pedro Correia:** A gente pode fazer utilizar Jason primeiro, depois fazer essa migração para para um RM.  
**Henrique Luiz Sousa:** É, a gente pode fazer uma convivência dupla também, né?  
**Pedro Correia:** Eu só uma coisa que eu acho que eu faria uma provocação aqui do é se a  
**Henrique Luiz Sousa:** Eh, começa com essa nova estrutura, se o dados, se o dado já tá na nova estrutura, a gente retorna ele, senão a gente vai na estrutura antiga, né? até que tudo tenha sido migrado organicamente.  
**Pedro Correia:** gente consegue utilizar eh org diferente no mongo. Você falou que o problema foi que um um banco acabou consumindo muito, foi isso que entendi, né?  
**Eduardo Costa:** Tem um estudo.  
**Pedro Correia:** Um banco acabou consumindo muito o recurso do da ORG e isso pactou todos os outros. Foi isso que eu entendi ou não?  
**Eduardo Costa:** É, é, é, é um cluster só. E aí cada aplicação ela tem seus documentos. Então, é como se fosse um banco e cada aplicação tem suas tabelas.  
**Pedro Correia:** Hum.  
**Eduardo Costa:** Então, hoje não tem essa separação, mas eh também acho que quando eu for conversar lá com o pessoal eu vou perguntar sobre isso, né? Porque eh pode ser uma ação mais de curto prazo para trazer um pouco de segurança também.  
**Pedro Correia:** É, eu penso pelo menos pra gente eh ficar um pouco mais tranquilo a curto prazo e a gente ter tempo para pensar nessa nessa migração.  
**Eduardo Costa:** É, beleza.  
**Pedro Correia:** Boa. Fechou, pessoal. Muito bom.  
   
 

### A transcrição foi encerrada após 00:26:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
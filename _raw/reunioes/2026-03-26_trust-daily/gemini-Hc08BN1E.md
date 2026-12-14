# ð Observações  

 26 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjZUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.pn1sbk2ze170) 

  

### Resumo

A reunião cobriu a plenária do Q2 e atualizações de tarefas, destacando-se a necessidade de um épico para o merge de campos e a pendência na autenticação para testes em staging.  
  
**Plenária Q2 e Métricas CAF**  
Foi discutida a próxima plenária da tarde, com foco nas entregas do Q2. Thiago Lobo Da Silva iniciou a criação de um painel (dashboard) de métricas CAF, solicitando contribuições da equipe.  
  
**Atualizações de Tarefas e Épicos**  
Luiz Morais finalizou o endpoint de Callback e o campo LAP ID para biometria, mas ambas as tarefas de adição de campos exigem um épico para o merge. Gustavo Akira Uekita moveu a documentação para 'done' e solicitou revisão.  
  
**Bloqueio em Testes e Catalogue Info**  
Os testes em staging foram bloqueados devido a credenciais de autenticação incorretas, exigindo uma nova tarefa para alterar o tipo de autenticação do Core API. O grupo concordou em definir em breve as categorias Tier e Product para atender ao novo padrão Catalogue Info.

### Detalhes

  - **Verificação de Áudio e Presenças Iniciais**: A reunião começou com uma breve verificação de áudio, onde Gustavo Akira Uekita enfrentou problemas de som, que foram resolvidos após sair e retornar à chamada ([00:00:00](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.v7fg34o8fo4v)). Foi confirmada a presença de Thiago Lobo Da Silva, Gustavo Akira Uekita, Erika Miwa Takahama, e Luiz Morais, enquanto se notou a ausência de Gu, Henrique, e Rodolfo ([00:03:16](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.qeaa1ku37fy1)).
  - **Discussão sobre a Reunião Plenária da Tarde (Q2)**: Luiz Morais mencionou a existência de uma plenária marcada para a tarde, e Gustavo Akira Uekita esclareceu que se trata de um grupo de discussão, onde inicialmente participarão do grupo três e depois irão para o grupo um ([00:00:00](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.v7fg34o8fo4v)). Eles debateram se o tema seria sobre projetos ou iniciativas de Q2, com Gustavo Akira Uekita e Erika Miwa Takahama sugerindo que o foco será o que será entregue no segundo trimestre (Q2). Gustavo Akira Uekita expressou preocupação com a duração do evento (das 14h às 18h), temendo que ocupe muito tempo ([00:01:58](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.71oteeneopvh)) ([00:12:11](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.jmh168afrvgv)).
  - **Atualizações de Thiago Lobo Da Silva (Métricas CAF)**: Thiago Lobo Da Silva informou que retirou as principais métricas relacionadas ao CAF e começou a criar um painel (dashboard) para validação, solicitando contribuição conjunta ([00:03:16](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.qeaa1ku37fy1)). Eles também planejam incluir no mesmo painel uma tarefa relacionada a alguns monitores que estão no nome deles ([00:04:45](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.nd72lngxy44o)).
  - **Atualizações de Luiz Morais (Tarefas Concluídas e Em Revisão)**: Luiz Morais finalizou o \*endpoint\* de \*Callback\*. Ele fez a tarefa de adicionar o campo \*LAP ID\* à biometria, que está em \*Code Review\*, e também subiu um agente que já usava para testes de engenharia para o repositório dentro da pasta Open Code ([00:04:45](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.nd72lngxy44o)). O agente em \*Code Review\* foi projetado para economizar \*tokens\* e ser mais eficiente, seguindo os padrões do projeto ([00:06:31](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.ii7vxdxyqa6a)).
  - **Requisito de Épico para Merge de Tarefas**: Gustavo Akira Uekita alertou que as duas tarefas de adição de campos precisam de um épico para que o \*merge\* possa ser realizado. Caso não haja um épico, ele sugeriu classificá-las como suporte RBO (Risk-Based Optimization) ([00:06:31](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.ii7vxdxyqa6a)).
  - **Atualizações de Gustavo Akira Uekita (Documentação e Testes)**: Gustavo Akira Uekita moveu a documentação de "document" para "done" e solicitou que a equipe a revise e deixe comentários. Ele mencionou que os guias de integração também estão prontos e no \*card\* da tarefa, mas precisam de revisão para garantir que tudo esteja correto. A tarefa de testes em \*staging\* foi bloqueada porque as credenciais recebidas indicavam que a autenticação estava baseada em um produto diferente (CAF Connect) do que a equipe possui (Core API) ([00:08:15](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.rbv0c1b8nhs5)).
  - **Mudança no Tipo de Autenticação e Dúvidas com o Cliente**: Gustavo Akira Uekita irá criar uma nova tarefa para alterar o tipo de autenticação do Core API (via token) e espera terminá-la no dia para poder prosseguir com os testes ([00:08:15](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.rbv0c1b8nhs5)). Erika Miwa Takahama perguntou se a dúvida sobre a experiência em celular versus \*desktop\* foi enviada para o cliente, e Gustavo Akira Uekita confirmou que precisa enviar essa questão ainda hoje ([00:09:37](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.k50oddhqmyq)).
  - **\*\*Discussão sobre \*Catalogue Info\* (Tier e Product)\*\***: Gustavo Akira Uekita adicionou tarefas relacionadas às novas anotações de \*catalogue info\* sobre \*Tier\* e \*Product\* e ressaltou a necessidade de discutir o \*Tier\* e \*Product\* das aplicações, mencionando que existem \*ADRs\* sobre o assunto. Luiz Morais apontou que essas informações já estão impedindo o \*merge\* do PR deles, que exige que \*Tier\* e \*Product\* sejam obrigatórios ([00:10:45](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.6bnumpv3q8r)).
  - **\*\*Padrão de \*Catalogue Info\* para o Futuro\*\***: Gustavo Akira Uekita esclareceu que, embora as mensagens alertem sobre a obrigatoriedade de \*Tier\* e \*Product\*, isso ainda não é um impedimento, mas será no futuro para estar em conformidade com o novo padrão da Creditas. O impedimento atual do PR de Luiz Morais é a falta de um épico para o \*card\* ([00:10:45](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.6bnumpv3q8r)). Eles concordaram em decidir sobre as categorias \*Tier\* e \*Product\* em breve para se adequarem ao novo padrão ([00:12:11](https://docs.google.com/document/d/18--DFLQHQVNQD5y2wu-KQycx_TqdbOn4TcxHc08BN1E/edit?ouid=108913238464406425154#heading=h.jmh168afrvgv)).

### Próximas etapas sugeridas

  - \[Thiago Lobo Da Silva\] Validar Dash: Conferir com a equipe o novo painel criado para validação.
  - \[Gustavo Akira Uekita\] Atribuir Épico: Colocar RBO suporte como épico para tarefas de adicionar campos, se necessário.
  - \[O grupo\] Revisar Guias: Analisar documentação e guias de integração para verificar se há problemas.
  - \[Gustavo Akira Uekita\] Criar Tarefa: Criar tarefa para modificar o tipo de autenticação.
  - \[Gustavo Akira Uekita\] Mudar Autenticação: Alterar o tipo de autenticação para desbloquear a continuação dos testes hoje.
  - \[Gustavo Akira Uekita\] Enviar Dúvida: Mandar dúvida questionando se as experiências de uso em celular são diferentes do desktop.
  - \[Gustavo Akira Uekita\] Enviar ADRs: Postar os documentos de ADRs na thread apropriada para discussão.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=aHi8X0YD2nK3BHwwvhceDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 26 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Pá, bom dia. Tranquilo.  
**Thiago Lobo Da Silva:** Tranquilo.  
**Gustavo Akira Uekita:** Tá me ouvindo?  
**Thiago Lobo Da Silva:** Tô. Tá me ouvindo? me escuta?  
**Gustavo Akira Uekita:** Acho que meu som.  
**Thiago Lobo Da Silva:** Alô, alô, alô, alô,  
**Gustavo Akira Uekita:** Opa,  
**Thiago Lobo Da Silva:** alô.  
**Gustavo Akira Uekita:** tô te ouvindo, mas não pelo meu fone.  
**Thiago Lobo Da Silva:** Ah, tá.  
**Gustavo Akira Uekita:** Alô.  
**Thiago Lobo Da Silva:** Eu tô te ouvindo. Eu tô te ouvindo. Tá me ouvindo? Tô te ouvindo. E você me ouvindo? Alô, alô, alô, alô, alô, alô. Beleza. Так. Alô,  
**Gustavo Akira Uekita:** Opa,  
**Thiago Lobo Da Silva:** bom dia.  
**Gustavo Akira Uekita:** beleza. Tô te ouvindo agora.  
**Erika Miwa Takahama:** Bom  
**Gustavo Akira Uekita:** É que o Opa, bom dia,  
   
 

### 00:01:58

   
**Thiago Lobo Da Silva:** О.  
**Gustavo Akira Uekita:** Eric.  
**Erika Miwa Takahama:** dia,  
**Gustavo Akira Uekita:** É que o meu o meu Mac fez o favor de mutar o meu mutar o meu headset.  
**Erika Miwa Takahama:** evolução das máquinas, não querem que as pessoas trabalhem.  
**Luiz Morais:** Bom dia,  
**Erika Miwa Takahama:** Onda,  
**Gustavo Akira Uekita:** Bom di  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** Jesus.  
**Luiz Morais:** pessoal. É hoje aquela plen não sei o que, né?  
**Gustavo Akira Uekita:** É pele p  
**Luiz Morais:** Sinceramente eu não sei o que eu vou fazer lá, mas vou lá  
**Gustavo Akira Uekita:** grupo de discussão, na verdade,  
**Luiz Morais:** escutar  
**Gustavo Akira Uekita:** né? Que vai separar em grupinho. A gente vai estar no grupo três, trft, né? A gente vai estar no grupo três, depois a gente vai pro grupo um, depois que terminar com três, eles colocaram algumas instruções  
**Luiz Morais:** essas in essas iniciativas eu eu li essas iniciativas.  
**Gustavo Akira Uekita:** ali.  
**Luiz Morais:** as que eles falam. Será que estão falando de projetos? Projetos ou será que estão falando de  
**Gustavo Akira Uekita:** Uhum. Muito provável que eles vão estar falando das nossas iniciativas de  
   
 

### 00:03:16

   
**Luiz Morais:** ideias?  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** Q2.  
**Erika Miwa Takahama:** é o que a gente vai entregar em Q2.  
**Gustavo Akira Uekita:** Então, provavelmente vai ser o pessoal falando do que eles vão precisar da gente, o que que a gente vai fazer também. Então,  
**Luiz Morais:** E eu havia entendido que isso aí a liderança já sabia. Pelo que eu tinha inferido no início, era que ele queria fazer algum tipo de  
**Erika Miwa Takahama:** Eu  
**Luiz Morais:** braço.  
**Gustavo Akira Uekita:** é, é que tipo, é que tipo assim, normalmente isso é o time de produto que faz aí o time de produto faz, vai lá e combina tudo certinho. Dessa vez nós tá junto.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Olha que legal. A gente vai já vai ficar sabendo toda hora assim, ó. Mas nossa, das duas 16 é o Vocês acham que vai tomar todo esse tempo mesmo?  
**Erika Miwa Takahama:** acho que vai, porque vai ser bagunça.  
**Gustavo Akira Uekita:** Pô, justo no dia que eu que eu vejo algum algumas coisa errada em trash. E só só iso é só o combo.  
**Erika Miwa Takahama:** É  
**Gustavo Akira Uekita:** Que isso?  
   
 

### 00:04:45

   
**Gustavo Akira Uekita:** Será que eu peço o pessoal vem?  
**Luiz Morais:** falou nada, né?  
**Erika Miwa Takahama:** o invite.  
**Thiago Lobo Da Silva:** No.  
**Erika Miwa Takahama:** Eles confirmaram. Tá faltando o Gu Henrique Rodolfo.  
**Gustavo Akira Uekita:** Ah, Rudolfo tadinho. Rudolfo tá tá enrolado com as coisas lá em user assets.  
**Erika Miwa Takahama:** ต  
**Gustavo Akira Uekita:** Ponte  
**Henrique Luiz Sousa:** Bom dia,  
**Gustavo Akira Uekita:** Henrique,  
**Henrique Luiz Sousa:** Yeah.  
**Gustavo Akira Uekita:** bora começar dentro, pessoal.  
**Luiz Morais:** Bora.  
**Thiago Lobo Da Silva:** Bora.  
**Gustavo Akira Uekita:** Bora lá. Você quer apresentar, Luiz?  
**Luiz Morais:** Não, acho que a gente vai ideia mesma hora derar aqui.  
**Gustavo Akira Uekita:** Se você quiser à vontade. Bora lá, Tiago.  
**Thiago Lobo Da Silva:** Boa. Isso daí eh eu retirei, né, as principais métricas aqui relacionadas ao CAF que a gente tava fazendo. Comecei a criar um um dash aqui. Acho que depois eu confiro com vocês. Botei em em validação justamente para isso e aí a gente contribui juntos. Mas sem impedimentos.  
   
 

### 00:06:31

   
**Thiago Lobo Da Silva:** Ã, tem uma outra tarefinha que acho que dá para pegar também tirar do meu nome ali que acho que é é unos monitores também. E acho que eu já vou inserir na nessa mesma dash, talvez.  
**Gustavo Akira Uekita:** Boa,  
**Thiago Lobo Da Silva:** É isso.  
**Gustavo Akira Uekita:** boa.  
**Luiz Morais:** Eu eh acho que lá embaixo, lá em Doni, tem uma lá no finalzinho. Isso. Esse daí eu tava com ela, finalizei ontem, mandei pra Don que era do end point de Calback. Eh, o contexto dela acabou sendo fragmentado um pouquinho em outras tes por causa do teste. Test feito necessário a fazer. Aí eu fiz o resto, já passei. Ah, aí fiz essa ontem, puxei, fiz essa do adicionar campo do LAP ID na biometria, essa que tá em CD review, primeira. Ah, tanto na biometria quanto nos dados, a questão do índice, tudo. Ah, tá aí o PR C review. Ontem também eu peguei um um agente, eu já tava usando aqui, teste enganar e aí eu subi também pro repositório lá dentro do da pasta do Open Code. Se a gente já é especializado também nos mesmos contextos, convenções, padrões do projeto, isso faz com que ele gaste menos toque, seja mais eficiente, a gente possa ir especializando ele.  
   
 

### 00:08:15

   
**Luiz Morais:** Ahã. Tá em C reguil também. Depois eu puxei essa adicionar o campo do lapik também na documentoscopia. Já foi mais pro final do dia.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Aí até a próxima dele eu faço isso daí e puxo outra coisa.  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** sem.  
**Gustavo Akira Uekita:** só essa só em relação a essas duas tarefas, tá? De adicionar campos, elas precisam de um épico pra gente conseguir fazer a parte de eh merge. Então, aí que se não tiver nenhum épico, eu vou colocar como RBO eh suporte. Pode ser.  
**Henrique Luiz Sousa:** Pode ser.  
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** F.  
**Gustavo Akira Uekita:** Eh, beleza. O Guilherme não tá. Beleza. E falei que o Guilherme não tava. O Guilherme entrou. Vai, Guilherme. Bom  
**Luiz Morais:** А  
**Gustavo Akira Uekita:** dia.  
**Guilherme Malinski:** Ja.  
**Gustavo Akira Uekita:** Beleza. Mover filtros. Alguma atualização dessa tarefa. Beleza.  
   
 

### 00:09:37

   
**Gustavo Akira Uekita:** Da minha parte eu tenho algumas tem algumas coisas para para falar, né? Ã, eu coloquei em dona a documentação de document. Qualquer coisa vocês vão lá depois podem colocar os comentários lá dentro do da própria documentação, sem problemas. Aqui também tá o que é de integração,  
**Luiz Morais:** O link tá aí aqui na tesqu.  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** tá?  
**Luiz Morais:** Nossa, até dar uma  
**Gustavo Akira Uekita:** tá na tesc todos os tem os guias de integração também que já tá pronto.  
**Luiz Morais:** olhada.  
**Gustavo Akira Uekita:** Só tô esperando vocês darem uma olhada para conferir se tá tudo certinho,  
**Luiz Morais:** Nossa.  
**Gustavo Akira Uekita:** se tem algum ponto. E eu coloquei uma a tarefa de testes em stage blocked por causa que hoje de manhã a Bruna me mandou os as credenciais para eu acessar o portal da CAP e eu percebi que as tarefas de autenticação estavam sendo baseadas em um produto que a gente não tem. Então eu vou mudar o tipo de autenticação, vou criar uma tarefa para mudar o tipo de autenticação e espero terminar essa tarefa hoje pra gente para eu poder prosseguir com os testes. É, pode falar,  
**Erika Miwa Takahama:** Uma dúvida.  
   
 

### 00:10:45

   
**Gustavo Akira Uekita:** Erica.  
**Erika Miwa Takahama:** Eu lembro que você tinha falado que ia mandar algumas dúvidas para eles. Eh, eu não lembro se a gente, você tinha incluído aquela dúvida sobre a experiência do celular, se acaba sendo diferente do desktop.  
**Gustavo Akira Uekita:** Ah, verdade, eu não, eu tenho que mandar essa dúvida para eles para eu, para eles conseguirem falar se eles conseguem, se tem experiências diferentes. Vou mandar hoje. Eh, em relação aos produtos diferentes, tá pessoal? É que na na CAF tem dois tipos de produto, tem o Core API e o Connect e o CAF Connect. a gente tem o core,  
**Thiago Lobo Da Silva:** F.  
**Gustavo Akira Uekita:** então autenticação em Olf 2 não, a gente não tem, a gente é uma autenticação via token, então só vou mandar lá depois. Não tem nenhuma modificação de transaction, então não é nenhuma mudança muito abrupta, é só tirar código na na teoria. Beleza? Algum p dele, pessoal? Eu só adicionei algumas tarefas em relação a os novos, as novas anotações do catalogue info em relação a tir e produto, tá? A gente tem que discutir qual é o tir das nossas aplicações, qual é o producte, se alto impacto.  
   
 

### 00:12:11

   
**Gustavo Akira Uekita:** A gente tem algumas adrs em relação a isso.  
**Luiz Morais:** É isso que já tá barrando o PR. É que eu tô falando.  
**Gustavo Akira Uekita:** O quê?  
**Luiz Morais:** É isso daqui já tá barrando o PR. Meu PR aqui tá pedindo catálogo e blá  
**Gustavo Akira Uekita:** Ah, não, não é.  
**Luiz Morais:** blá.  
**Gustavo Akira Uekita:** Eles não obrigam agora, eles falam, eles dão a mensagem que é obrigatório, etc., mas ainda não é impeditivo.  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** Impeditivo será em outras eh será em outro tempo. Agora, o que tá impedindo seu PR é a isso, que a gente precisa colocar um épico pro seu pro card para ele conseguir passar.  
**Luiz Morais:** É, tá dizendo assim, ó. Tire é obrigatório.  
**Guilherme Malinski:** M.  
**Luiz Morais:** Product é obrigatório.  
**Gustavo Akira Uekita:** e  
**Luiz Morais:** PT Foi para  
**Gustavo Akira Uekita:** depreciado.  
**Luiz Morais:** cá.  
**Gustavo Akira Uekita:** Isso é que na verdade essas o impacto dessas novas tir produto é só pra gente ter isso catalogado no novo novo padrão creditas que no futuro vai ser obrigatório até mesmo para fazer os os merches. Por enquanto ainda não tá  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** sendo.  
**Luiz Morais:** vou ver logo o PRzinho para ver tudo limpinho. Ah, já tá esse daí,  
**Gustavo Akira Uekita:** A gente só tem que isso já tá já tem as tarefas.  
**Luiz Morais:** né? Boa.  
**Gustavo Akira Uekita:** Eu só queria discutir com vocês qual é o eh qual o tipo de tier e qual tipo de produto. A gente pode fazer isso mesmo, não tem problema. Eu vou lá mandar as ADRs lá no na trad que eu coloquei. É só para deixar avisado que já tem as tarefas prontas, já tá tudo certinho. Aí decidindo essas partes, a gente já pode puxar pra gente tá de acordo com o novo padrão. Beleza? Mais alguma coisa, pessoal?  
   
 

### A transcrição foi encerrada após 00:14:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
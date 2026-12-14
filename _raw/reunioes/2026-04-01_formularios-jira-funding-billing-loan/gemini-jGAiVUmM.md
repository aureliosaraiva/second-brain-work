# ð Observações  

 1 de abr. de 2026

## Formulários Jira - Funding, Billing, Loan

Convidados [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com)

Anexos [Formulários Jira - Funding, Billing, Loan](https://www.google.com/calendar/event?eid=N2FtYmo0a2s4Nmtudjd0NnVsNzEyY2d2cTggZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.v43qkdqf6pe7) 

  

### Resumo

O estudo do modelo de atendimento interno foca na reformulação de formulários antigos e automação de tickets recorrentes, reconhecendo a complexidade na classificação e o impacto no tempo de trabalho dos desenvolvedores.  
  
**Automação para Chamados Recorrentes**  
O estudo de modelos de atendimento na Acreditas busca automatizar cenários de chamados internos recorrentes, com a equipe incentivada a identificar tickets que poderiam ser resolvidos via API ou webhook, como exemplificado pelo problema do ClickSign.  
  
**Definindo Classificação e Criticidade**  
Houve consenso sobre a necessidade de reformular os formulários de abertura, eliminando campos como o de severidade e labels irrelevantes como 'brilho em cobrança', para melhorar a precisão da classificação, que hoje é aleatória. A dificuldade reside na variedade de plataformas e contextos, que geram múltiplos problemas críticos simultaneamente.  
  
**Melhoria de Fluxo e Produtividade**  
A equipe confirmou que a ausência de triagem N1 e campos obrigatórios gera tickets com informações mínimas, impactando a produtividade dos desenvolvedores que dedicam 2 dias para atendimento. A única decisão tomada é que alterações imediatas na triagem devem ser solicitadas ao time de Corporate via ticket para Ariel.

### Detalhes

  - **Objetivo do Estudo de Modelos de Atendimento**: Gabriel Mocelin está coletando e estudando informações para determinar o melhor modelo de atendimento para chamados internos na Acreditas, atuando como porta-voz para um grupo maior de pessoas, incluindo Zanon, Fabrícia e Jefferson de Foundation ([00:00:00](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.ow94dx422keu)). Eles incentivam a equipe a identificar cenários de chamados recorrentes que poderiam ser automatizados ou resolvidos por meio de APIs para aliviar a carga de trabalho do time ([00:01:30](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.qpprntt00w1h)).
  - **Propostas de Automação e Resolução de Tickets Recorrentes**: O time discutiu a possibilidade de automatizar problemas recorrentes, citando o exemplo de um ticket de alta recorrência relacionado a \*ClickSign\* que foi resolvido ao se tornar "auto-resolvível" via \*webhook\* ([00:01:30](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.qpprntt00w1h)). Eles incentivam a equipe a trazer cenários passíveis de automação para análise ([00:02:58](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.l5q59hxsegqs)).
  - **Dificuldade na Separação e Classificação de Tickets**: Elisa Basbaum De Souza Vieira explicou que a unificação de três \*squads\* separadas em uma só, juntamente com o surgimento de novas demandas, requer um trabalho de separação de cenários de \*tickets\*, como criação de \*features\* e APIs para automação. Eles notaram que os formulários de abertura de chamado são muito antigos e levam as pessoas a preencherem temas aleatórios ([00:02:58](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.l5q59hxsegqs)).
  - **Melhorias na Documentação e Resolução Própria pelo Consultor**: Foi observado que alguns \*tickets\* chegam apenas para solicitar documentação, sendo que o consultor poderia resolver o problema sozinho, como no caso de reenvio de e-mail de renegociação ([00:04:12](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.239dsibletp0)). A equipe pensou em incluir categorias de renegociação mais relevantes no Miro, e notaram que para os casos de alteração e envio de termo de renegociação por e-mail, a documentação já existe, podendo ser automatizada para direcionar o usuário ou até corrigir o problema ([00:05:01](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.hscqt9vqto6x)).
  - **\*\*Problema com Classificação Incorreta e \*Tickets\* de Outras Áreas\*\***: A equipe está tentando remover opções de classificação irrelevantes, como "brilho em cobrança", que é frequentemente usado para problemas da área "recupera". Elisa Basbaum De Souza Vieira sugeriu adicionar uma \*label\* ou indicador no campo de boleto para avisar o consultor que o problema de boleto do "recupera" deve ser aberto no \*ticket\* específico daquela área, já que muitas vezes escolhem aleatoriamente onde abrir o chamado ([00:06:41](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.ey36kus0yfpb)).
  - **Revisão da Funcionalidade e Remoção do Campo de Severidade**: O campo de severidade é visto como não funcional, com Manoel Jose De Freitas Neto e Elisa Basbaum De Souza Vieira sugerindo a sua remoção, pois os usuários tendem a classificar tudo como crítico, sem conhecimento do impacto real ([00:09:26](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.cucsd1pgowic)). Gabriel Mocelin concordou que a criticidade precisa ser melhor pensada do que um campo, citando o exemplo da Home, onde o valor da proposta era um dado determinante para a criticidade ([00:10:15](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.5012g44a1t6a)).
  - **Complexidade na Definição de Criticidade e Priorização**: Os participantes debateram a complexidade de classificar a criticidade dos \*tickets\* devido à variedade de plataformas (\*Funding\*, \*Billing\*, \*Law\*) e contextos (decisões judiciais, problemas que podem causar multas, grandes perdas financeiras), com múltiplos problemas críticos ocorrendo simultaneamente ([00:11:30](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.z7iv24ycn74b)). Gabriel Mocelin reconheceu a dificuldade da situação, mencionando que o volume de \*tickets\* é assustador e afeta a produtividade ([00:13:10](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.d6irsanp87jn)) ([00:22:49](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.82jc81uo7p4k)).
  - **Necessidade de Reformulação dos Campos e Uso de Dados para Classificação**: Eles concordaram que o formulário é muito antigo e precisa de uma reformulação, sugerindo que o campo de classificação concorre com o título e que os usuários nem sempre sabem o que estão selecionando ([00:16:59](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.9hnrfde5wyrl)). Gabriel Mocelin mencionou que futuramente se poderia usar a base de dados para treinar uma IA que ajudaria a classificar a criticidade, mas que isso levará tempo ([00:13:54](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.13ykqrg4b1v2)).
  - **Propostas de Melhoria na Descrição e Campos do Formulário**: Elisa Basbaum De Souza Vieira sugeriu tornar o título mais claro ou usar automação para auxiliar na classificação ([00:13:54](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.13ykqrg4b1v2)). Foi proposto eliminar classificações genéricas como "Billing Cobrança" e "MDO Servicing", e usar um vocabulário mais direcionado, como mudar para "Boleto, Pix e Repasse Consignado", com subcampos para o tipo de problema (ex: não refletiu no MDO, não consigo gerar boleto) ([00:15:05](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.yxx22bde3emz)).
  - **\*\*Problemas com a Falta de Informações Obrigatórias e Chamados Diretos no \*Slack\*\*\***: Foi confirmado que os \*tickets\* caem diretamente para os desenvolvedores, sem uma triagem de N1. A equipe notou que a falta de campos obrigatórios leva a \*tickets\* com informações mínimas ou incorretas (ex: "erro legado," "erro recupera"), e concordaram em tornar o máximo de dados possível obrigatório, como o campo de contrato ([00:19:58](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.m3nd5ixix39a)) ([00:21:59](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.w7nqai8v3152)).
  - **Impacto no Trabalho dos Desenvolvedores e Necessidade de Troca de Contexto**: Manoel Jose De Freitas Neto explicou que o alto volume de \*tickets\* levou à decisão de atender chamados apenas em dois dias da semana (terça e sexta), para que pudessem ter tempo para codificar ([00:20:57](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.z7rrevhj38ff)). Gabriel Mocelin lamentou que a equipe precise parar dois dias para lidar com \*tickets\*, reconhecendo o impacto negativo na produtividade ([00:21:59](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.w7nqai8v3152)).
  - **Próximos Passos e Orientação para Alterações Urgentes**: Gabriel Mocelin informou que o processo de mudança será gradual, pois eles ainda estão coletando dados ([00:22:49](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.82jc81uo7p4k)). Ele mencionou a possibilidade de implementar campos dinâmicos no futuro, mas que alterações imediatas na triagem devem ser solicitadas diretamente ao time de Corporate, através de um \*ticket\* para Ariel, já que não será Gabriel Mocelin quem fará as alterações rapidamente ([00:23:56](https://docs.google.com/document/d/1KLStHfMQtUM1Hi3QVCIzMNqNoQ_EpFhuAQnjGAiVUmM/edit?ouid=108913238464406425154#heading=h.jmk9l7wri9nw)).

### Próximas etapas sugeridas

  - \[Elisa Basbaum De Souza Vieira, Manoel Jose De Freitas Neto\] Discutir Necessidades: Trocar ideias com a equipe de desenvolvimento. Solicitar necessidades, problemas, ou chamados diretos no Slack.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pCn8OLEKsqccOGaiz6mXDxIVOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 1 de abr. de 2026

## Formulários Jira - Funding, Billing, Loan - Transcrição

### 00:00:00

   
**Gabriel Mocelin:** E aqui a Elisa colocou que precisava adicionar novos campos. E aqui tem um detalhado no Miro. Muito legal que cada pessoa que preencheu eh trabalhou de uma maneira diferente. Interessante. Mir,  
**Manoel Jose De Freitas Neto:** A feleta muito trabalho,  
**Gabriel Mocelin:** outro colocou de assim,  
**Manoel Jose De Freitas Neto:** pô.  
**Gabriel Mocelin:** sinceramente não tem certo errado porque depois eu vou fazer um apanhadão. Eu tô fazendo um apanhadão de tudo e também tô anotando muitas coisas. Eh, principalmente as coisas que o pessoal não coloca no formulário. Acho que a a as dores eh efetivamente, tá? Eh, então não tem muito certo, errado e e tá tudo bem. funciona da forma que funciona para para cada pessoa. Porque isso assim, eu não vou pegar o que vocês colocaram, ah, a gente precisa colocar um campo a mais aqui ou uma lógica de um campo e e sair implementando. Não, isso aqui eu tô fazendo um apanhado, um estudo para levantar pro pessoal eh para um foro maior. Então aqui eu tô colocando o Zanon,  
**Manoel Jose De Freitas Neto:** Угу.  
**Gabriel Mocelin:** tô colocando a Fabrícia, tô colocando o Jefferson de Foundation.  
   
 

### 00:01:30

   
**Gabriel Mocelin:** Eu tenho uma galera que tá que tá participando, eu tô sendo muito mais o porta-voz. de de estudo para a gente entender qual o melhor modelo eh de atendimento de chamados internos aqui para acreditas, tá? Que esse efetivamente é o objetivo final. E enquanto isso, enquanto a gente vai discutindo, vocês podem ir pensando se se possível se tem algum cenário no dia de vocês, eh, em que chega chamados eh recorrentes. Um exemplo, todo dia chega uma quantidade de chamados ou dia sim, dia não, em que tem que fazer uma chamada de API ou tem que que seria palpável eh automatizar ou abrir uma API para resolver, para para pro próprio pessoal de N1 bater e resolver isso e não ficar honerando o tempo do time eh no dia a dia, porque isso também é escopo desse time, tá? Eh, esse time que que eu tô fazendo parte agora, ele também vai ajudar os times eh a criar automações para resolver esse tipo de problema. Exemplo, tem um ticket que tinha uma recorrência extremamente era o top assim de anil um de auto equity, que era um problema com click sign e tudo mais, a questão de token que faz que honerava bastante a galera de N1, eles tinham que abrir o o clique saind na mão, a interface e fazer uma série de alterações ali dentro.  
   
 

### 00:02:58

   
**Gabriel Mocelin:** e que isso virou um ticket autoresolvível que manda um web hook para Nchen resolve todo o problema. Eh, ele faz as chamadas que são necessárias e e e resolve assim boa parte do do dos problemas e foi realmente muito comemorado pra galera. Então, esse tipo de cenário que poderia ser ser automatizado, vocês também podem trazer aqui para mim que a gente pode parar, sentar e e olhar de que forma a gente pode resolver isso, tá? Pode falar,  
**Elisa Basbaum De Souza Vieira:** Tá. Eh, aqui é o ponto,  
**Gabriel Mocelin:** Elisa.  
**Elisa Basbaum De Souza Vieira:** acho que principal é a gente tinha três squads separadas que estão virando uma só. E a gente também tem coisas novas que começam a explodir. E aí parte do que a gente tinha feito antes era um trabalho de separar exatamente cenários de  
**Gabriel Mocelin:** Угу.  
**Elisa Basbaum De Souza Vieira:** tickets que a gente tem que criar features, coisas que a gente já tá criando, inclusive coisas que a gente precisaria criar, por exemplo, APIs para que pudessem ser automatizadas. Então, também que não existe hoje, que também não fomos feito ainda. E tem uns outros que eu até botei, eh, eu fiz o Miro porque tem esses formulários, eu acho que eles são muito antigos, as pessoas abrem a aleatoriamente, elas escolhem um tema X e só jogam os assuntos.  
   
 

### 00:04:12

   
**Elisa Basbaum De Souza Vieira:** E aí, eh, tem coisas que às vezes é só mandar uma documentação, então a gente às vezes, tipo, o próprio consultor consegue resolver o problema dele sozinho, só que ele abre o ticket e ele espera que a gente explique para ele o que ele tem que fazer. Eh, e aí eu não sei, até coloquei nesse nesse Miro, a gente colocou uns que seriam isso,  
**Gabriel Mocelin:** M.  
**Elisa Basbaum De Souza Vieira:** porque a documentação já tá até pronta. Então, por exemplo, tinha um cenário de reenvio de e-mail, de renegociação, porque o e-mail tava errado. O o próprio consultor consegue entrar no no MDA, não, no backoffice lá,  
**Gabriel Mocelin:** Угуm.  
**Elisa Basbaum De Souza Vieira:** porque quando a migração de persones acabaram no lugar onde eles mudavam, os consultores não sabiam onde eles faziam isso mais. E aí eles abriram o ticket para mandar o e-mail. Então, a gente colocou aí eh aí acho que a Lin, pera aí,  
**Gabriel Mocelin:** Tu quiser entrar no mirou,  
**Elisa Basbaum De Souza Vieira:** é manda para mim o link aí,  
**Gabriel Mocelin:** eu posso ir dando follow aqui. Você  
   
 

### 00:05:01

   
**Elisa Basbaum De Souza Vieira:** por favor, que eu já com certeza eu já perdi ele.  
**Gabriel Mocelin:** claro.  
**Elisa Basbaum De Souza Vieira:** A gente até colocou, então, por exemplo, eh, deixa eu compartilhar aqui. Ah, você tá compartilhando já.  
**Gabriel Mocelin:** Eu é,  
**Elisa Basbaum De Souza Vieira:** Você podia me seguir também.  
**Gabriel Mocelin:** posso posso seguir aqui, não tem problema.  
**Elisa Basbaum De Souza Vieira:** Ah, qu. O que a gente pensou aqui, renegociação, eh,  
**Gabriel Mocelin:** Угу.  
**Elisa Basbaum De Souza Vieira:** a gente começou, a gente pensou em criar outras porque as que estão aqui não fazem sentido algum com o que existe hoje. Então, nada disso aqui faz sentido. Então, as pessoas estavam escolhendo aleatoriamente qualquer um, porque realmente são coisas que não t ver com a renegociação.  
**Manoel Jose De Freitas Neto:** อ  
**Elisa Basbaum De Souza Vieira:** Eh, então a gente pensou em incluir essas e aí,  
**Gabriel Mocelin:** Угуm.  
**Elisa Basbaum De Souza Vieira:** por exemplo, essas duas aqui, alterar e-mail para envio de termo de renegociação e enviar termo de renegociação, a gente já fez a documentação de como resolver. Então não precisaria criar um ticket.  
   
 

### 00:05:52

   
**Elisa Basbaum De Souza Vieira:** Talvez a própria automação já pudesse mandar a pessoa para como fazer ou até já corrigir.  
**Gabriel Mocelin:** Угуm.  
**Elisa Basbaum De Souza Vieira:** Aí eu já não sei qual que é o melhor caminho, tá? Eh, outro ponto também aí os outros realmente a gente tem que fazer eh aí Manu, eu não sei se essa de cancelar é uma chamada de API só. Talvez pudesse virar ali uma coisa, eu não sei o talvez algum desses ou a gente possa entrar um pouco mais nesse detalhe e passar para  
**Manoel Jose De Freitas Neto:** Mhm.  
**Gabriel Mocelin:** Угу.  
**Elisa Basbaum De Souza Vieira:** você depois. Eh, mas os de e-mail eu tenho certeza, eles vêm e aí é o consultor realmente ele consegue resolver sozinho problema,  
**Manoel Jose De Freitas Neto:** Inclusive  
**Elisa Basbaum De Souza Vieira:** ele não precisa da gente. A gente gasta tempo só para ler e explicar para ele o que é para fazer.  
**Manoel Jose De Freitas Neto:** aquele esses os casos que abrem que não são pra gente, né?  
**Elisa Basbaum De Souza Vieira:** É que aí é o da do recupera, que aí eu ia entrar que é os daqui,  
**Manoel Jose De Freitas Neto:** Uhum. Isso.  
**Elisa Basbaum De Souza Vieira:** ó, que normalmente esse daqui, ó.  
   
 

### 00:06:41

   
**Elisa Basbaum De Souza Vieira:** Um outro ponto também, o povo adora entrar nos nossos de porque o problema começa aqui,  
**Gabriel Mocelin:** Угуm.  
**Elisa Basbaum De Souza Vieira:** ó, chama brilho em cobrança, que a gente quis quer remover daqui, porque esse bilho em cobrança, o que cai de gente, que é recupera, que não é nada a ver com a gente entrando aqui, é absurdo. E aí a gente tem que abrir o ticket e ver que não é nosso. Eh, mas o de boleto a gente não pode tirar e nada impede do consultor de negociação achar que boleto recupera o problema do boleto, mas o problema não recupera. Então, a gente pensou em talvez no de boleto, eh, numa label, qualquer coisa de a gente botar um recupera só para falar pro consultor que não é ali que ele tem que abrir. Pensei em algo assim, eu não sei porque o que acontece hoje, eles abrem aqui, escrevem, por exemplo, não consigo gerar boleto, mas o problema é o recupero. E aí vem um printzão do recupero assim. Eh,  
**Gabriel Mocelin:** Tá,  
**Elisa Basbaum De Souza Vieira:** mas eu não sei que que é melhor porque tem um ticket do recupera,  
**Gabriel Mocelin:** tá.  
**Elisa Basbaum De Souza Vieira:** tá?  
   
 

### 00:07:35

   
**Elisa Basbaum De Souza Vieira:** Existe o ticket chamado recupera.  
**Gabriel Mocelin:** Sim.  
**Elisa Basbaum De Souza Vieira:** Eles também abrem lá,  
**Gabriel Mocelin:** Eu conversei,  
**Elisa Basbaum De Souza Vieira:** mas eles abrem  
**Gabriel Mocelin:** conversei já com o pessoal,  
**Elisa Basbaum De Souza Vieira:** aleatório.  
**Gabriel Mocelin:** conversei já com o pessoal que cuida do recupera e não me não me sinalizaram, mas é curioso que isso aconteça,  
**Elisa Basbaum De Souza Vieira:** É porque normalmente o que acontece é vir para cá,  
**Gabriel Mocelin:** porque tem um lugar específico.  
**Elisa Basbaum De Souza Vieira:** o contrário é acontece menos. O que acontece mais é o que eu acho,  
**Gabriel Mocelin:** Uhum.  
**Elisa Basbaum De Souza Vieira:** eles trabalham com os dois tickets abertos e eles escolhem aleatoriamente para onde eles querem abrir a troco do da vontade do consultor no  
**Gabriel Mocelin:** Não, perfeito.  
**Elisa Basbaum De Souza Vieira:** momento.  
**Gabriel Mocelin:** É esse tipo de coisa que eh que eu queria de fato pegar aqui com vocês, tá? Porque se eu não fosse,  
**Elisa Basbaum De Souza Vieira:** Uhum.  
**Gabriel Mocelin:** se eu me baseasse só num formulário, eu nunca ia saber que isso acontecesse. Eh,  
**Elisa Basbaum De Souza Vieira:** Eh,  
**Gabriel Mocelin:** e e imagina que eu tô nessa reunião em loop, gente. Eu tô tipo site um tem 16 pessoas que preencheram.  
   
 

### 00:08:22

   
**Gabriel Mocelin:** Eu tô tipo um atrás do outro. Tá, minha cabeça já tá fazendo nó. Mas é muito legal que vocês legal não é uma m\*\*\*\* que isso aconteça, mas é legal saber que que isso acontece porque a gente tem um problema muito muito sério para resolver porque isso honera todo mundo. Você tem que parar uma pessoa e ficar trocando de contexto toda hora para entender que poxa, isso aqui nem era aqui no final do  
**Elisa Basbaum De Souza Vieira:** Exato. Exato.  
**Gabriel Mocelin:** dia,  
**Elisa Basbaum De Souza Vieira:** É, mas também parte dessa culpa é porque isso aqui nada faz sentido.  
**Gabriel Mocelin:** tá?  
**Elisa Basbaum De Souza Vieira:** Então a o que a gente botou aqui nesse miro é basicamente o que a gente pensou em remover, então tentar deixar mais direcional o pro usuário, né, o que que ele tem que fazer e aí remover campos inúteis,  
**Gabriel Mocelin:** Uhum.  
**Elisa Basbaum De Souza Vieira:** porque, por exemplo, não faz sentido a gente perguntar pro para uma pessoa de consultora ali de negociação porque que esse erro acontece, ele não sabe. Então a maioria vinha, não sei, não sei, não sei. e um descritivo coleatório. Eh, aí também informações pra gente solicitar mais, porque quando, por exemplo, em renegociação, a gente precisa saber como que vai ficar questão judicial.  
   
 

### 00:09:26

   
**Elisa Basbaum De Souza Vieira:** Normalmente é renegociação. A gente precisa saber como é que vai ficar cab plano de par.  
**Gabriel Mocelin:** Uhum.  
**Manoel Jose De Freitas Neto:** Ну,  
**Gabriel Mocelin:** Deixa eu agora que eu vi um ali, eu quero fazer uma pergunta.  
**Elisa Basbaum De Souza Vieira:** Eh,  
**Gabriel Mocelin:** Eh, tem um campo ali que é severidade. O quanto isso é um dos primeiros? É o terceiro, se eu não me engano, desse desse que você tá eh quarto, aliás.  
**Elisa Basbaum De Souza Vieira:** é,  
**Gabriel Mocelin:** Eh, o quanto isso,  
**Manoel Jose De Freitas Neto:** eu acho que poderia remover isso aí também, tá?  
**Gabriel Mocelin:** o é,  
**Elisa Basbaum De Souza Vieira:** pode remover nem um pouco.  
**Gabriel Mocelin:** eu ia falar o quanto isso é funcional para vocês. Isso é o problema que eu tenho debatido com a galera, com todo mundo, porque eu eu enquanto desenvolvedor ali,  
**Elisa Basbaum De Souza Vieira:** Угуm.  
**Gabriel Mocelin:** eu já se olv, ah, beleza, tudo crítico. O usuário ele não tá nem aí porque ele não sabe o que que o coleguinha tá pedindo. Então, tudo é crítico, é tudo é tá caindo o mundo, acreditas? fechar não resolver o meu problema aqui.  
   
 

### 00:10:15

   
**Gabriel Mocelin:** Eh, então o que e e eu não digo, eu digo que a gente precisa ter um um processo de classificar a criticidade, mas isso tem que ser melhor pensado do que um campo, tá? Eu vou dar um exemplo do que entende para eles. O que nos conversos com home, eles entenderam o que faz mais sentido para eles. E assim, vocês não precisam me dar me dar essa resposta agora, mas é mais para colocar isso a cabeça para pensar em relação a isso. Paraa home, a galera entende que o ticket da proposta ele é um um algo um dado determinante na criticidade. o tamanho do do valor do ticket da proposta. Talvez aqui para vocês obviamente seja seja diferente porque alguma coisa muito mais cross, mas eles colocam isso como um fator determinante para entender se aquilo é crítico ou se não é, porque geralmente quando é crítico isso vai escalar para pessoas que têm e um um uma moral muito maior e vai descer isso pr pra galera,  
**Elisa Basbaum De Souza Vieira:** Угуm.  
**Gabriel Mocelin:** entendeu? Existe existe,  
**Manoel Jose De Freitas Neto:** Mas aí uma,  
**Gabriel Mocelin:** existe isso, tá?  
**Manoel Jose De Freitas Neto:** mas uma dúvida, Gab. O, é eles que fazem isso ou é o time de operação que faz isso?  
   
 

### 00:11:30

   
**Gabriel Mocelin:** O time de operação vai lá e começa a a pentelhar a  
**Manoel Jose De Freitas Neto:** Ah, tá.  
**Gabriel Mocelin:** galera. Eh, falar: "Pá, o ticket é muito alto, não sei o quê". E daí por vezes eles acabam dando mais prioridade por conta de fato o ticket do cliente efetivamente,  
**Manoel Jose De Freitas Neto:** É, é,  
**Gabriel Mocelin:** sabe?  
**Manoel Jose De Freitas Neto:** é que aqui a gente tem uma certa prioridade no sentido de, tipo, decisão judicial é o mais prioritário de tudo, porque senão porque a gente tá a gente tem uma data muro ali,  
**Gabriel Mocelin:** Perfeito.  
**Manoel Jose De Freitas Neto:** ou a gente tem uma data muro ou a gente tá pagando multa a cada dia que a gente não faz e a gente não pode deixar de fazer.  
**Elisa Basbaum De Souza Vieira:** É,  
**Gabriel Mocelin:** Perfeito.  
**Elisa Basbaum De Souza Vieira:** mas aí,  
**Gabriel Mocelin:** Isso pode isso.  
**Elisa Basbaum De Souza Vieira:** mas aí depende,  
**Gabriel Mocelin:** Pode ser.  
**Elisa Basbaum De Souza Vieira:** porque aí a gente, aí você tá entrando só no contexto de low, que aí aí que começa a complicar para nós,  
**Manoel Jose De Freitas Neto:** É  
**Elisa Basbaum De Souza Vieira:** porque a A gente tem três plataformas. Se a gente for pensar que funding,  
**Manoel Jose De Freitas Neto:** verdade.  
   
 

### 00:12:18

   
**Elisa Basbaum De Souza Vieira:** se dá um problema em funding, a gente tá, o pedido de ceder às vezes milhões,  
**Gabriel Mocelin:** Так.  
**Elisa Basbaum De Souza Vieira:** ele é mais prioritário que decisão judicial. Só que também ao mesmo tempo,  
**Manoel Jose De Freitas Neto:** Sim.  
**Elisa Basbaum De Souza Vieira:** se tiver um problema numa baixa de algum boleto gigantesco ou geração de kinap lá em billing, às vezes ele é maior. Então é muito difícil a gente falar qual dos nossos problemas ele é pior,  
**Gabriel Mocelin:** Ok,  
**Elisa Basbaum De Souza Vieira:** porque tudo depende do contexto e tudo depende ou por exemplo da de qual da decisão judicial é, porque a decisão judicial que o juiz se a gente não fizer até amanhã a gente pode ser preso, por exemp. Então não que a gente seria, né? Mas algo do dia vai pagar uma multa milionária é maior.  
**Gabriel Mocelin:** ok. Não, perfeito,  
**Elisa Basbaum De Souza Vieira:** Então ouvidorias vendi é complexo.  
**Gabriel Mocelin:** perfeito.  
**Elisa Basbaum De Souza Vieira:** Nossos contextos misturam  
**Gabriel Mocelin:** É, e eu presumo,  
**Elisa Basbaum De Souza Vieira:** muito.  
**Gabriel Mocelin:** eu presumo que eles não aconteçam eh concorrendo um com os outros ao mesmo tempo ali, tipo, ah, vai deu,  
**Manoel Jose De Freitas Neto:** Na verdade acontece.  
   
 

### 00:13:10

   
**Elisa Basbaum De Souza Vieira:** Você quer ver nosso B de ticket?  
**Gabriel Mocelin:** p\*\*\* m\*\*\*\*.  
**Manoel Jose De Freitas Neto:** Na verdade  
**Elisa Basbaum De Souza Vieira:** Vou mostrar para ele só para ele ver como é que tá a nossa  
**Manoel Jose De Freitas Neto:** acontece.  
**Gabriel Mocelin:** Tá, eu quero sentir o drama ali.  
**Elisa Basbaum De Souza Vieira:** situação.  
**Gabriel Mocelin:** Vamos lá. Dam, gente, que é, vocês estão com uma área bem crítica mesmo, né? Vocês  
**Elisa Basbaum De Souza Vieira:** Isso aqui é só biling. Aí esse aqui é fand. Fand tá menor,  
**Gabriel Mocelin:** tá,  
**Elisa Basbaum De Souza Vieira:** mas ainda tem. E aí aqui é Lour. É assim o problema, um problema também que a gente sente muito é o nome que as coisas vem, ó. Baixa e análise e parcela baixada.  
**Gabriel Mocelin:** isso é importante também.  
**Elisa Basbaum De Souza Vieira:** Aí pagamento não refletido no MDO. A gente não sabe que que é se eu tenho que priorizar esse daqui. Erro duplicidade, sabe? Eu não  
**Gabriel Mocelin:** Sim, sim. Eu eu eu acho que a gente vai caminhar inevitavelmente para ter um e talvez a  
   
 

### 00:13:54

   
**Elisa Basbaum De Souza Vieira:** sei.  
**Gabriel Mocelin:** gente possa usar a nossa própria base ali para treinar ela para ela entender o que que é crítica ou não. Eh,  
**Elisa Basbaum De Souza Vieira:** Uhum.  
**Gabriel Mocelin:** para para compreender isso. Não vai acontecer agora, gente. Vai vai demorar. não é uma coisa que vai acontecer durante o dia. Sei que o time de data de data já está usando pro me ajuda de data alguma coisa muito similar e talvez a gente tenha um caminho para acelerar  
**Manoel Jose De Freitas Neto:** M.  
**Gabriel Mocelin:** isso, tá? Mas eh vai vai obviamente vai isso vai tomar tempo e e eu concordo 100%  
**Elisa Basbaum De Souza Vieira:** Tá.  
**Gabriel Mocelin:** porque não tem padrão algum para para novo.  
**Elisa Basbaum De Souza Vieira:** É,  
**Gabriel Mocelin:** Ah,  
**Elisa Basbaum De Souza Vieira:** talvez isso.  
**Gabriel Mocelin:** enfim.  
**Elisa Basbaum De Souza Vieira:** Não sei se talvez no cadê? Eu perdi o miro aqui. Pera aí. Ai, Jesus. Abrir de novo. Perdi onde eu tava. Eh, não sei se talvez no título deixar mais claro, tipo, gente, explique melhor ou eu não sei, ou se na automação daria para colocar, eu não sei se daria alguma forma de votar, porque, por exemplo, a gente acabando com esse bilim cobrança, eu acho que já começa a ficar um pouco mais direcionado, porque a gente começa a ter uma separação melhor do tipo do problema.  
   
 

### 00:15:05

   
**Elisa Basbaum De Souza Vieira:** Então, se é, sei lá, baixa boleto comparado com outras coisas, porque você vê que a maioria das pessoas enfia tudo em bilho em cobrança, então não faz sentido.  
**Gabriel Mocelin:** Sim.  
**Manoel Jose De Freitas Neto:** É porque bil em cobrança é algo assim tudo,  
**Elisa Basbaum De Souza Vieira:** É exato.  
**Manoel Jose De Freitas Neto:** né?  
**Elisa Basbaum De Souza Vieira:** igual MD Servicing, que eu acho que para mim MDO Servicing deveria virar uma coisa mais focada  
**Manoel Jose De Freitas Neto:** เฮ  
**Elisa Basbaum De Souza Vieira:** em estou com um problema no MDO, não consigo acessar, não acessar não, porque com a gente, mas não consigo, sei lá, apertar um botão, tá dando um erro, alguma coisa desse gênero e não um lugar onde eles jogam tudo.  
**Manoel Jose De Freitas Neto:** tela ou especificamente qualquer coisa desse tipo.  
**Elisa Basbaum De Souza Vieira:** Eh, é. E aí eu lembro até que talvez aqui, eu não lembro se era em boleto que a gente botou. Pera aí. É aí boleto. A gente falou para mudar para boleto Pixes e repass consignado. Então a gente entende que é um problema relacionado a um método de pagamento. E aí aqui também a gente coloca o tipo do problema.  
   
 

### 00:16:09

   
**Elisa Basbaum De Souza Vieira:** Então não refletiu no MDO ou não consigo gerar o boleto, que aí pagamento não refletiu significa que é um problema de conciliação. Não consigo gerar um boleto. É, na hora que eu apertei o botão ali, eu não consegui que aquela cobrança fosse gerada. Pensamos em algo assim para tentar também separar um pouco mais. Eh, e no de repasse do consignado, eu não sei o que que poderia colocar,  
**Gabriel Mocelin:** Mhm.  
**Elisa Basbaum De Souza Vieira:** porque ele não é nenhum desses outros dois. Na teoria, a gente vai criar uma PI para botar para N1, N2, eu não sei que eles conseguissem baixar ou até para BP, eu não sei quem ficaria com essa PI para resolver os problemas de repaso consignado,  
**Gabriel Mocelin:** Угуm.  
**Elisa Basbaum De Souza Vieira:** mas talvez a gente pudesse colocar alguma coisa aqui também relacionada ao repaso consignado. Repaso consignado é o método de pagamento do consignado, Gabriel. Não sei se você tem esse contexto, mas é que ele não tem nem por boleta,  
**Gabriel Mocelin:** Não, não.  
**Elisa Basbaum De Souza Vieira:** nem por Pix.  
**Gabriel Mocelin:** Beleza.  
**Elisa Basbaum De Souza Vieira:** É uma informação na data prévia.  
   
 

### 00:16:59

   
**Elisa Basbaum De Souza Vieira:** Eh,  
**Gabriel Mocelin:** Curioso.  
**Elisa Basbaum De Souza Vieira:** é o nosso maior problema de hoje,  
**Gabriel Mocelin:** Eh,  
**Elisa Basbaum De Souza Vieira:** basicamente.  
**Gabriel Mocelin:** tá. é um problema por vezes.  
**Elisa Basbaum De Souza Vieira:** Não,  
**Gabriel Mocelin:** Eh,  
**Elisa Basbaum De Souza Vieira:** mas acho que é  
**Gabriel Mocelin:** caraca, o o de o de vocês é um cenário bem assim curioso, sabe?  
**Elisa Basbaum De Souza Vieira:** isso.  
**Gabriel Mocelin:** Eu peguei alguns cenários curiosos e é e é e é muito eh interessante como cada Bug trabalha eh nesse formulário. O de vocês parec bem antigo, tem algum uma porrada de coisa para remover, coisas que não fazem sentido e e tudo mais, né? Eh, e apesar de ter um esse campo, principalmente esse campo de classificação do problema, ele meio que concorre a classificação de solicitação, ele meio que concorre com o título, porque ele pode ser muita coisa dentro dessa classificação, né? Então isso e às vezes o usuário nem sabe o que tá selecionando porque sei lá, a pessoa chegou há pouco tempo, ah, é aqui que abre o chamado, beleza, ele vai lá e abriu o chamado com qualquer coisa, porque ele não sabe que para ele a análise pode ser qualquer coisa.  
**Elisa Basbaum De Souza Vieira:** Porque nada disso aqui faz sentido.  
   
 

### 00:18:00

   
**Elisa Basbaum De Souza Vieira:** Não, porque nada disso aqui faz sentido. Eu não sei nem o que que é isso. Entrada de dados incorretos,  
**Gabriel Mocelin:** Tá. Quando você tá colocando,  
**Manoel Jose De Freitas Neto:** Integração com SCD.  
**Elisa Basbaum De Souza Vieira:** integração com esse CD.  
**Gabriel Mocelin:** quando você tá colocando tudo que você  
**Elisa Basbaum De Souza Vieira:** Nada daqui faz sentido pro Nada,  
**Manoel Jose De Freitas Neto:** Bug de boleto.  
**Elisa Basbaum De Souza Vieira:** nada é remove todos os  
**Gabriel Mocelin:** colocou ali, remover, é remover a caixa inteira. Só sem  
**Elisa Basbaum De Souza Vieira:** dados. Todos só deixa, ó, por exemplo,  
**Gabriel Mocelin:** eh e  
**Elisa Basbaum De Souza Vieira:** isso daqui é remover esses dois, deixar só esses dois e adicionar esses.  
**Gabriel Mocelin:** só. Ah, tá beleza.  
**Elisa Basbaum De Souza Vieira:** É.  
**Gabriel Mocelin:** Eh, OK. ter que vai vai ter que vai rolar uma reformulação nesse negócio com toda certeza.  
**Elisa Basbaum De Souza Vieira:** Eh  
**Gabriel Mocelin:** Bom, gente, e assim, tem mais alguma coisa que vocês pegam no dia a dia que tá para além aqui, que você acabou não colocando? Vocês pararam e discutiram isso com o time?  
   
 

### 00:18:45

   
**Gabriel Mocelin:** que isso é uma coisa que eu tenho provocado a galera, porque eh muito do que o pessoal colocou era um filho do pessoal de produto ou o que preencheu, não teve desenvolvedores efetivamente que acabaram ã preenchendo efetivamente. E quem sofre na pele é o desenvolvedor que pega o ticket para resolver. Ele pega aquilo ali, ele lê isso ali e fala: "Que m\*\*\*\* é essa? Eu não entendi nada". E vai ele tem que chamar a pessoa no slack. Aí a pessoa não sabe, não sabe muito bem eh se expressar ou o que que tá acontecendo. Daí tem que mostrar e tudo mais. Eu não sei se isso foi compartilhado com com com o time. Eh, se não, eu quero eu quero fazer uma provocação para vocês para sei lá, pode me mandar por assim que depois eh trocar essa ideia com a galera e pedir, gente, vocês têm alguma coisa que vocês sentem eh vocês têm necessidade ou problema que vocês têm que ficar trocando eh ideia com as pessoas ou tem muita gente que fica chamando diretamente no slack. Isso também é um problema. Esse talvez seja o maior dos problemas que que tem, pelo menos o que o pessoal tem sinalizado, eh, nas demais conversas, eh, conversas sendo chamando diretamente os desenvolvedores para para responder e principalmente eu queria entender se esses chamados estão caindo direto para vocês ou tem um N1 ali que faz uma triago direto para vocês.  
   
 

### 00:19:58

   
**Elisa Basbaum De Souza Vieira:** nenum. Sim, direto pra gente.  
**Gabriel Mocelin:** OK.  
**Elisa Basbaum De Souza Vieira:** E o ponto, a gente não passou com eles eh esses detalhes, mas é porque o nosso tá tão mal guiado que assim,  
**Gabriel Mocelin:** M.  
**Elisa Basbaum De Souza Vieira:** acho que até difícil deles conseguirem pensar o que que eles fizeram de dados, porque as coisas que chegam é assim erro legado, chega nesse nível de ticket pra gente.  
**Manoel Jose De Freitas Neto:** É, erro recupera.  
**Elisa Basbaum De Souza Vieira:** Eh, erro recupera um print aleatório sem CCB,  
**Gabriel Mocelin:** Tá.  
**Elisa Basbaum De Souza Vieira:** sem nada. Então a gente até colocou aqui, eu acho, eu manteve a caixinha de contrato, porque às vezes as pessoas não preenchem,  
**Manoel Jose De Freitas Neto:** ไม่  
**Elisa Basbaum De Souza Vieira:** tem que ser obrigatório. Então você receber informações o máximo de dados possíveis, isso tem que ser obrigatório porque as pessoas elas simplesmente preenchem erro 49.  
**Manoel Jose De Freitas Neto:** Mas relação a isso daí que você falou, Celin, o tem assim, eu acho que tem duas questões aqui, tá? A gente passa todos os dias o o todos os tickets que a gente tem, a gente precisou com os deves,  
   
 

### 00:20:57

   
**Gabriel Mocelin:** Mhm.  
**Manoel Jose De Freitas Neto:** né? Então o que que aconteceu? A gente precisou literalmente dizer, vamos atender tickets apenas tal e tal dia da semana, no caso aqui é terça e sexta, porque senão a gente não conseguia mais codar.  
**Gabriel Mocelin:** Perfeito.  
**Manoel Jose De Freitas Neto:** Então isso daqui é muito da visão deles mesmos também, sabe? Porque todos os dias a gente vai olhando os tickets e vendo, poxa, mas isso daqui aconteceu tal coisa, isso daqui podia fazer tal coisa, isso daqui não tá fazendo sentido ou coisas parecidas esse tipo, sabe? Então assim, o que a Elisa pôs aí é muito do feeling do dia a dia mesmo, porque laisa,  
**Gabriel Mocelin:** da galera.  
**Manoel Jose De Freitas Neto:** a gente tá no no na no ao vivo ali,  
**Elisa Basbaum De Souza Vieira:** Uhum.  
**Manoel Jose De Freitas Neto:** sabe?  
**Elisa Basbaum De Souza Vieira:** É. E aí,  
**Gabriel Mocelin:** Boa.  
**Elisa Basbaum De Souza Vieira:** normalmente, eu que tenho que traduzir o que tá escrito, eh, ou tentar decifrar. E aí o que eu tô batendo na tecla com eles é: "Para de adivinhar", pergunta para usuário e começa a forçar a pessoa para encher direito.  
   
 

### 00:21:59

   
**Elisa Basbaum De Souza Vieira:** Porque a gente ficava com bola de cristal, eles, né? Eles têm essa quer ajudar. E aí começa aí tentando investigar e começa a olhar um monte de coisa, sendo que a pessoa escreveu só um negócio aleatório. Eu falou: "Não, você pergunta para quem abriu o ticket, o que que ela precisa." Então também eu não sei se no ticket a gente consegue é isso, botar mais campos obrigatórios possíveis para dificultar a pessoa ficar abrindo ticket aleatório com pouca informação, sabe? Eu acho que esse é o um caminho e a gente vai ensinando aqui do outro lado também para  
**Gabriel Mocelin:** Boa,  
**Manoel Jose De Freitas Neto:** Sim.  
**Elisa Basbaum De Souza Vieira:** continuar alimentando ali os dados,  
**Gabriel Mocelin:** boa.  
**Elisa Basbaum De Souza Vieira:** talvez.  
**Gabriel Mocelin:** Não, perfeito, perfeito. Nossa, super, super compreendo a dor da galera e e sinceramente é muito triste ouvir que a galera tem que  
**Elisa Basbaum De Souza Vieira:** Você  
**Gabriel Mocelin:** parar dois dias para ficar olhando ticket, porque particularmente é é saco ficar ficar matando o ticket.  
**Elisa Basbaum De Souza Vieira:** viu como é que tem o volume,  
**Gabriel Mocelin:** E não, o volume é assim,  
**Elisa Basbaum De Souza Vieira:** né?  
   
 

### 00:22:49

   
**Gabriel Mocelin:** eu fiquei um pouco assustado com o volume, tá gente? sendo bem sincero, eh, e obviamente isso vai diminuir a produtividade. Essa é uma das razões dessa área, porque o pessoal se conseguir focar, sei lá, tu a semana inteira, que que legal seria trabalhar a semana inteira no que você deveria estar trabalhando em vez de resolver problemas, né? Você ia ser você ia fazer muito mais entregas. Eh, beleza, gente, eu tô bem bem bem satisfeito aqui que vocês me mostraram. Eh, de novo, não vai não vai acontecer do da noite pro dia as coisas. Eu ainda tô tô juntando, eu tenho mais quatro papos ainda com com pessoas, não hoje, graças a Deus, o de hoje, esse de vocês é o último. Tô de novo, tô em loop conversando sobre isso com as pessoas e tem bastante insumo e é o mais compartilhando com é muito curioso assim, tem uma área, por exemplo, que o único campo que tem é título e descrição. E é completamente um e funciona. Isso é o mais curioso para mim. Ela funciona. Eles falaram que funciona super bem. só com ter a linguagem natural da pessoa explicando o que que é o problema. Assim, não sei se isso se aplica para todos os cenários de vocês.  
   
 

### 00:23:56

   
**Gabriel Mocelin:** Claramente não se aplicaria porque, né, a gente tá tá caminhando, faz bastante sentido que vocês falaram de restringir bastante e obrigar preencher campos e tudo mais. Tem muita coisa que a gente pode colocar eh campos dinâmicos, tá? Se preencher um campo com tal valor, abre outros campos e obriga ele preencher esses outros dois campos, sei lá, esses doisos campos que foram abertos. Dá para colocar umas lógicas assim para que vocês tenham mais insumo eh para resolver o ticket e ser mais ágil ali. Eh, espero que no futuro a gente consiga colocar uma IA que assim acabe fazendo as chamadas de API, resolva tudo isso e não precisa ter nem automações. Aí há mesmo um agente de A que que resolva esses cenários. Mas a gente vai demorar ainda um pouquinho para chegar lá. Mas vai, vai chegar. E é isso, gente. Qualquer outro ponto que vocês tiverem para me trazer assim, poxa, lembrei de uma coisa, vocês podem me mandar no no slack, não tem problema nenhum. Eu tô eu fiz algumas anotações que eu tô tô colocando aqui em relação ao que vocês me falaram também. E bem legal a maneira que vocês apresentaram.  
   
 

### 00:24:59

   
**Gabriel Mocelin:** Parabéns. Isso me ajuda bastante. Me ajuda bastante.  
**Elisa Basbaum De Souza Vieira:** Bom,  
**Gabriel Mocelin:** Obrigado mesmo.  
**Manoel Jose De Freitas Neto:** Deixou.  
**Gabriel Mocelin:** E assim que eu tiver novidades eu trago para vocês. Belé.  
**Manoel Jose De Freitas Neto:** Beleza.  
**Elisa Basbaum De Souza Vieira:** beleza.  
**Gabriel Mocelin:** Fechou, gente. Se ah último,  
**Elisa Basbaum De Souza Vieira:** Obrigada.  
**Gabriel Mocelin:** se vocês precisarem de alguma alteração mais rápida, porque não vai ser eu, que quem vai quem vai fazer a alteração, vai ser o time de corporate. Eu só tô fazendo uma apanhado e tudo mais. Se tiver alguma coisa para ajudar lá, eu vou meter a mão na massa. Não gira, mesmo sem conhecer muito. Eh, se tiver alguma alteração que vocês precisem eh para ontem, aí vale abrir um ticket lá com corporate que daí o Ariel consegue fazer essas alterações mais rápidas, porque eu não sei quando efetivamente eu vou colocar a mão na massa para fazer esses ajustes e tudo mais. Beleza,  
**Manoel Jose De Freitas Neto:** Beleza,  
**Elisa Basbaum De Souza Vieira:** Beleza,  
**Gabriel Mocelin:** valeu, gente. Obrigado.  
**Manoel Jose De Freitas Neto:** obrigado.  
**Elisa Basbaum De Souza Vieira:** valeu.  
**Gabriel Mocelin:** Até mais.  
**Manoel Jose De Freitas Neto:** Até mais,  
**Elisa Basbaum De Souza Vieira:** É,  
**Manoel Jose De Freitas Neto:** gente.  
**Elisa Basbaum De Souza Vieira:** tchau.  
**Gabriel Mocelin:** Boa sorte com os tickets, gente. Fique aí.  
**Elisa Basbaum De Souza Vieira:** Obrigada.  
**Manoel Jose De Freitas Neto:** Valeu.  
   
 

### A transcrição foi encerrada após 00:26:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
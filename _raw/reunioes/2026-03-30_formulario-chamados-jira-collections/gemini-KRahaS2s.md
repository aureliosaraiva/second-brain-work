# ð Observações  

 30 de mar. de 2026

## Formulário chamados Jira - Collections

Convidados [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com)

Anexos [Formulário chamados Jira - Collections](https://www.google.com/calendar/event?eid=Mmc0cDdkamJ0cmkwOGc1dW9rcHVpZzY4dGwgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.uca080ejg0el) 

  

### Resumo

Reunião de *Support Tooling* focada na padronização de formulários JIRA para otimizar o atendimento, identificando campos obrigatórios e definindo o escopo de automação.  
  
**Análise Formulários de Cobrança JIRA**  
A padronização dos formulários foi definida como foco principal para evitar confusão, como o *issue type* COB+, o qual persiste apesar de o produto não existir mais. O time deve investigar a possibilidade de renomear este *issue type* para “recupera”.  
  
**Obrigatoriedade e Detalhamento de Campos**  
Foi enfatizada a necessidade de detalhamento e obrigatoriedade de campos nos formulários, sendo decidido que CPF e número de contrato devem ser obrigatórios para quase todas as categorias de atendimento. A equipe decidiu mapear tipos de chamados e campos obrigatórios em uma planilha para consolidar as necessidades.  
  
**Escopo de Automação de Chamados**  
Gabriel destacou que a área de *Support Tooling* resolverá demandas que oneram os times e identificou uma oportunidade de automação no sincronismo de pagamento via API. A análise está focada nos formulários do JIRA e no mapeamento de demandas que afetam a qualidade do dia a dia.

### Detalhes

  - **Introdução e Objetivo da Reunião**: A reunião, facilitada por Gabriel Mocelin, teve como objetivo coletar insights e entender as dificuldades diárias dos participantes para padronizar e melhorar os formulários e processos de atendimento no JIRA e Service Desk, utilizando a nova área de "Support Tooling". Gabriel, que voltou à função de colaborador individual, está atuando como \*staff\* em \*Support Tooling\*, focando em automação, uso de IA, e principalmente na organização e padronização dos formulários desorganizados do JIRA ([00:04:22](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.d9ocb4g4avan)). O tema inicial da discussão foi baseado em pontos levantados por Yarema em um formulário anterior, focando no cenário de "collections" e produtos relacionados ([00:05:29](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.uzgt6heass0v)).
  - **Discussão sobre o Produto COB+ (Recupera)**: Foi esclarecido que o produto COB+ (COB Mais) não existe mais como ferramenta, mas o \*issue type\* no JIRA com esse nome ainda persiste, o que pode causar confusão. Alexandre Santos sugeriu que o nome do \*issue type\* fosse alterado, talvez para "recupera", para refletir a ferramenta anterior, enquanto Victor Barros Maciel questionou se o time ainda estava abrindo \*tickets\* para a plataforma descontinuada ([00:06:29](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.nh35knwr456)) ([00:08:41](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.c0vv45w3kpp3)). Gabriel observou que, se a opção estiver disponível, os usuários provavelmente continuarão a utilizá-la, mas a padronização dos formulários é o foco principal, e eles devem investigar se é possível alterar o nome do \*issue type\* ([00:06:29](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.nh35knwr456)) ([00:09:39](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.h7ysvznoxtwy)).
  - **Necessidade de Detalhamento e Obrigatoriedade de Campos**: A discussão avançou para a necessidade de campos obrigatórios mais detalhados nos formulários, pois as informações existentes eram vagas ([00:07:33](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.oeexdjxfsey5)) ([00:10:41](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.cizbidsed2fy)). Victor Barros Maciel enfatizou que, para quase todas as categorias de atendimento, CPF e número de contrato devem ser campos obrigatórios ([00:09:39](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.h7ysvznoxtwy)). Eles concordaram que é necessário um mapeamento mais detalhado para identificar outros campos obrigatórios, como o número da parcela ([00:10:41](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.cizbidsed2fy)).
  - **Definição de Formato de Mapeamento e Próximos Passos**: Alexandre sugeriu que a formatação do formulário original não ajudou, e propôs a criação de uma planilha (uma \*sheet\*) para mapear os tipos de chamados, as seleções internas e os campos que deveriam ser obrigatórios ou novos, desdobrando as necessidades por categoria ([00:10:41](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.cizbidsed2fy)). Este trabalho de mapeamento é o "trabalho de casa" para a equipe de Victor e Alexandre, com o objetivo de consolidar as informações para o próximo encontro e entender a "dor" de quem atende os \*tickets\* ([00:11:35](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.nim7lqbmelh2)) ([00:17:46](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.qa095yukae36)).
  - **Oportunidades de Automação e Autoatendimento**: Gabriel destacou a importância de automatizar tarefas para evitar sobrecarregar os times de desenvolvimento e N3, mencionando que já resolveu um problema de \*token\* de \*click sign\* que gerava muitos chamados ([00:12:32](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.um1ttll02egl)). Eles identificaram um cenário de automação prática relacionado ao sincronismo de pagamento entre o CRM de cobrança (\*Recupera\*) e as bases de pagamentos, onde os \*tickets\* podem ser resolvidos automaticamente com uma chamada de API, fechando o \*ticket\* via \*web hook\* após a ação ([00:15:47](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.q3z4mav2gn5p)). Gabriel afirmou que a responsabilidade da área de \*Support Tooling\* é resolver demandas que oneram os times e afetam a qualidade do dia a dia, buscando padronização entre as diferentes áreas da Creditas ([00:14:38](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.c1r51r2ka3qn)).
  - **Escopo da Análise de Formulários e Direcionamento Futuro**: A análise está focada nos formulários do JIRA. Alexandre questionou sobre o direcionamento pós-formulário, mas Gabriel explicou que o processo ainda não está bem definido, com a possibilidade de integrar IA para resolver o N1 e otimizar o encaminhamento dos chamados ([00:18:54](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.8xvcr3gv2sp6)). Além dos formulários de "collections", eles também devem mapear o formulário específico do Creditas App, na categoria "Gerenciamento de Empréstimos", que é direcionado para eles ([00:20:39](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.8uhsghx4pu1z)).
  - **Conclusão e Próximo Encontro**: Foi acordado que Victor e Alexandre fariam o trabalho de mapeamento (a \*sheet\* sugerida por Alexandre) e que agendariam um novo encontro na próxima semana para apresentar o levantamento consolidado ([00:17:46](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.qa095yukae36)). O objetivo é que o material seja ideal para eles, e Gabriel adaptará o formato para as demais áreas se fizer sentido ([00:20:39](https://docs.google.com/document/d/13mXe-Zz-U0AFVf0YT0ZvoLb37I5W23wkvl-KRahaS2s/edit?ouid=108913238464406425154#heading=h.8uhsghx4pu1z)).

### Próximas etapas sugeridas

  - \[Gabriel Mocelin\] Verificar Nome: Verificar possibilidade de mudar nome do tipo de issue COB+.
  - \[Alexandre Santos, Victor Barros Maciel\] Criar Planilha: Criar planilha detalhada de chamados de cobrança. Mapear campos internos, campos obrigatórios, e necessidades de novos campos.
  - \[Alexandre Santos, Victor Barros Maciel\] Mapear Necessidades: Fazer levantamento detalhado de maiores problemas e campos faltantes nos formulários. Identificar oportunidades de automação de processos.
  - \[Alexandre Santos\] Agendar Reunião: Marcar próxima reunião para apresentar levantamento de problemas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nsqi8zUrnIzSCjjEhmK6DxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 30 de mar. de 2026

## Formulário chamados Jira - Collections - Transcrição

### 00:00:00

   
**Victor Barros Maciel:** Opa,  
**Gabriel Mocelin:** Opa, boa tarde, Vitor. Tudo bom?  
**Victor Barros Maciel:** tudo certo? Tudo certo. E você?  
**Gabriel Mocelin:** Tudo ótimo.  
**Victor Barros Maciel:** Desculpa o atraso aí,  
**Gabriel Mocelin:** Boa.  
**Victor Barros Maciel:** eu tava com uma lei aqui no ano a ano,  
**Gabriel Mocelin:** Sem problemas,  
**Victor Barros Maciel:** inclusive eu vou pedir para ele entrar aqui com a gente.  
**Gabriel Mocelin:** sem problemas nenhum. Ô,  
**Victor Barros Maciel:** Tudo bem?  
**Gabriel Mocelin:** perfeito. Seria incrível. Eh, se ele conseguir, a gente já depois eu de qualquer forma, eu vou eu vou gravar a transcrição,  
**Victor Barros Maciel:** Boa.  
**Gabriel Mocelin:** eh, que eu fazer um teste junto com a Carol GV, a R de design com o cork ali para ver se o cork da cloud traz alguns insightes maneiros pra gente.  
**Victor Barros Maciel:** Ah, legal. Já tá usando.  
**Gabriel Mocelin:** Boa. Ela tá usando, tem um pessoal usando, largaram um e-mail agora a pouco em relação a pedido de licença para pro uso do comork. Eh, tem um videozinho ali do Mazuk também, um PT apresentando ferramenta, mas eles vão liberar contagotas aí, pelo que eu compreendi.  
   
 

### 00:04:22

   
**Victor Barros Maciel:** Uhum.  
**Gabriel Mocelin:** Eh,  
**Victor Barros Maciel:** Beleza.  
**Gabriel Mocelin:** mas a ideia é pegar a nossa conversa que tava falando ali, que eu tô pegando a transcrição, que eu vou passar pra Carol, a Gancev ali que tá com a licença já e depois ela vai jogar lá no cork para ver o que que sai de legal. A gente já tá em relação ao tema.  
**Alexandre Santos:** Boa, boa.  
**Gabriel Mocelin:** Boa, gente. Eu, bom, o Al já já me conhece, você bem bem breve aqui. Eh, eu tava atuando como EL há um tempo atrás e faz mais ou menos um mês eu voltei pra cadeira de colaborador individual. Então, tô como stff nessa área nova que é sportuling. Resumo do support Tooling é melhorar a vida de engenharia e CFDESK. eh automatizar tudo que for possível, usar I onde onde for cabível e também, principalmente, a gente tem um problema grande, né, dos formulários e do Gira que é tudo bagunçado, não tem padrão, não tem nada.  
**Victor Barros Maciel:** Угу.  
**Gabriel Mocelin:** E é, esse é um tema que começou ali com o Igor, o Igor Oliveira, ele rodou um forbs ali. E eu tô marcando papo com todo mundo que preencheu ou pelo menos um grupo de pessoas que tm preenchido ali, que que tem preenchido os formes para pegar um pouco mais de insite, entender as dores mais de vocês para entender de que forma a gente vai solucionar isso e padronizar,  
   
 

### 00:05:29

   
**Gabriel Mocelin:** tá? Eh, dito isso, eh, quem preencheu o formulário aqui no no momento foi a Yarema, que já não tá mais na na Creditas, e ela colocou algumas pontuações aqui. Eu acho que pelo menos é um ponto de um ponto de entrada, pelo menos, pra gente eh começar a nossa discussão, até chegar a resposta dela aqui pra gente debater um pouquinho eh e vocês me passarem um pouco qual que é as dores que vocês têm na prática em relação a esse cenário aqui, que a gente tá falando de collections, né? Ela colocou uma porrada de produtos aqui,  
**Victor Barros Maciel:** Sì.  
**Gabriel Mocelin:** então não precisa. Se quiserem entrar um pouco mais em cada um desses produtos, não tem problema nenhum. Mas a ideia é que a gente debata sobre o que que tá faltando e qual que é o problema. Qual que é o problema que vocês sentem ali no dia a dia? Eh, se tem alguma coisa assim de muito amplo mesmo assim, tá gente? Eh, ah, service des que demora para respassar, ah, a triagem não vem certa, sei lá, qualquer tipo de problema ele é super válido aqui nesse momento, tá?  
**Victor Barros Maciel:** Boa. Eh, eu já vi que teve um ali que não existe mais.  
   
 

### 00:06:29

   
**Gabriel Mocelin:** Boa.  
**Victor Barros Maciel:** A gente pode até desconsiderá ali, que é o COB+. Quais contextas de produto cob mais? Gente, desligo.  
**Alexandre Santos:** É só um detalhe,  
**Victor Barros Maciel:** Vale,  
**Gabriel Mocelin:** Uhum.  
**Alexandre Santos:** COB+ não existe como ferramenta, ele não existe mesmo. A plataforma a gente descontinuou, não tem mais contrato e tal. A nossa ISO no gira, ela é do tipo COB+ado porque a gente não pode excluir a issu Cob  
**Gabriel Mocelin:** Hum. Hum. Perfeito.  
**Alexandre Santos:** Mais a gente para de receber ticket desse tipo. Mas a plataforma não existe mais. O sistema é que o issue type do Gira é cob  
**Gabriel Mocelin:** Tá.  
**Alexandre Santos:** mais.  
**Gabriel Mocelin:** Eu vou ver para se a gente tiver a possibilidade de mudar o nome dela ali.  
**Victor Barros Maciel:** Eita.  
**Gabriel Mocelin:** Eh, faz mais sentido até para não confundir ninguém.  
**Alexandre Santos:** Sim, sim.  
**Gabriel Mocelin:** Alguma sugestão?  
**Alexandre Santos:** Pode ser recupera. COB+ Mais era o antigo recupera,  
**Gabriel Mocelin:** Beleza,  
**Alexandre Santos:** a gente trocou de ferramenta. Eh, só que a ISO a ISO ainda existe.  
**Gabriel Mocelin:** beleza.  
**Alexandre Santos:** Se a gente excluir ela do girão.  
**Gabriel Mocelin:** Ah, não, perfeito, perfeito. Eu não consigo editar a a mensagem dela aqui, mas eu tenho consolidado numa tabela.  
   
 

### 00:07:33

   
**Gabriel Mocelin:** Já vou anotando aqui cada pontuação que vocês forem forem fazendo.  
**Victor Barros Maciel:** Mas tem recupera ali, ó, depois de negativação.  
**Gabriel Mocelin:** É,  
**Victor Barros Maciel:** Então, recupera.  
**Gabriel Mocelin:** mas ficou eh duplicado a informação, mas talvez no momento que ela preencheu como mais existia ou o issue type existe ainda. Mas não tem problema,  
**Victor Barros Maciel:** Угуm.  
**Gabriel Mocelin:** assim, não é nem esse eh o maior problema para mim é muito mais eh o modos des operante no dia a dia, sabe? Eh, efetivamente aqui foi ela apontou que precisava adicionar novos campos obrigatórios, tudo mais. Eh, ela trouxe uma breve explicação aqui de campus. Eh, mas eu precisava entender um pouquinho mais da prática. É tipo, ah, beleza, eu preciso que tenha um comportamento, ah, preencher esse campo abre mais dois, duas informações para preencher outros campos. Ah, isso aqui é relevante para esse cenário, mas não é para esse. Sabe esse tipo de de comportamento eh que que ocorre hoje que eu preciso saber, sabe? Até tem o link aqui, a gente pode abrir o formulário eh e entrar no  
**Alexandre Santos:** Boa. Perfeito. E aí, até já adiantando aqui,  
**Gabriel Mocelin:** detalhe.  
   
 

### 00:08:41

   
**Alexandre Santos:** mano, talvez é essa parte que eu te falei que a gente vai precisar de um pouco mais de tempo para mapear. Já tem algumas dores que que a gente mapeou. Ó lá, Vitão, cob mais lá, ó, o brabo. Eh,  
**Gabriel Mocelin:** Угуm.  
**Alexandre Santos:** já tem algumas dores que a gente mapeou aqui,  
**Victor Barros Maciel:** Okay.  
**Alexandre Santos:** mas eu acho que a gente precisa de um de um tempo para refazer esse trabalho, porque foi bem nessa transição de a gente tava fazendo entre o time, a Iá, a Iá saiu, a gente precisa retomar isso com o time e desenhar. Eh, mas aí eu acho que o importante é aqui a gente combinar formato, né? Como é que a gente faz esse esse levantamento para trazer de uma forma que fique efetiva? Eh, aqui, por exemplo, eu acho que é o do COB Mais ou do Recupera, não lembro. Um dos dois que quando tu marca  
**Gabriel Mocelin:** Dá para  
**Alexandre Santos:** Ah,  
**Gabriel Mocelin:** ver  
**Alexandre Santos:** não, acho que é o do Recupera mesmo.  
**Victor Barros Maciel:** Mas o pessoal a eh realmente continua abrindo aí?  
**Alexandre Santos:** É o do  
**Victor Barros Maciel:** Não, não cabe mais.  
**Gabriel Mocelin:** potencialmente sim,  
**Alexandre Santos:** AV.  
**Gabriel Mocelin:** tá? Eh,  
   
 

### 00:09:39

   
**Victor Barros Maciel:** Car,  
**Gabriel Mocelin:** se tem disponível,  
**Victor Barros Maciel:** mano.  
**Gabriel Mocelin:** o usuário vai usar. Não tem muito para onde  
**Alexandre Santos:** Eh, tem um aqui que eu acho que é pagamento não refletido,  
**Victor Barros Maciel:** Ja.  
**Alexandre Santos:** não recupera.  
**Gabriel Mocelin:** fugir.  
**Alexandre Santos:** Esse, por exemplo, eu acho que já mudaram. Beleza? Eu ia falar besteira, eu acho que já mudaram. Até quando a gente fez o levantamento, tem o campo, tinha ali o campo CPF, o campo número do contrato, mas eles não eram obrigatórios. Esse aqui mudaram recentemente.  
**Gabriel Mocelin:** Mhm.  
**Alexandre Santos:** Não sei se se tu que chegou pedir, Vitão, ou se foi com com caminho da IA. Então, tipo, tem essas coisas, tem lugar que a gente precisa de campo e não existe. Tem coisa que existe, mas não é  
**Gabriel Mocelin:** Entendi, entendi.  
**Victor Barros Maciel:** Cara,  
**Alexandre Santos:** obrigatório.  
**Victor Barros Maciel:** que vale a pena a gente entrar nesse detalhe,  
**Gabriel Mocelin:** Bora.  
**Victor Barros Maciel:** porque assim, para tratar, acho que todas essas categorias aqui que a gente tá tá vendo, eh CPF, contrato tem que ser  
**Alexandre Santos:** Não. Sim. Eh,  
**Victor Barros Maciel:** obrigatório.  
**Alexandre Santos:** acho que o detalhe é o que a gente vai ter que entrar aqui, Vitão, o trabalho de casa pra gente mapear no detalhe se tem outros campos que a gente precisa,  
   
 

### 00:10:41

   
**Victor Barros Maciel:** Ah, tá,  
**Alexandre Santos:** tipo o número da parcela.  
**Gabriel Mocelin:** Eh,  
**Victor Barros Maciel:** entendi.  
**Alexandre Santos:** Tipo, tem o CPF, o contrato,  
**Gabriel Mocelin:** é,  
**Alexandre Santos:** mas qual é o número da parcela que que não baixou?  
**Victor Barros Maciel:** Tá.  
**Gabriel Mocelin:** é,  
**Alexandre Santos:** Tipo, só que a gente tem que mapear caso a caso para entender eh  
**Gabriel Mocelin:** ela colocou aqui também,  
**Alexandre Santos:** qual ela colocou ali,  
**Gabriel Mocelin:** ela colocou aqui, né, quebrar a categoria de produto,  
**Alexandre Santos:** ó, campo  
**Gabriel Mocelin:** tudo mais, mudança de pessoa física,  
**Alexandre Santos:** obrigatório.  
**Gabriel Mocelin:** sei lá, campo obrigatório. Mas é é muito vago ainda, sabe? É ficar muito tipo, beleza, vou ter que adivinhar que que ela precisa e tal. É porque tá tá tá tá tá um pouco nebuloso aí, por isso por isso os papos assim. E não foi só ela, tá? Acho que todo mundo entendeu a a dinâmica, mas e eh eu ia ter que precisar entrar no detalhe de qualquer forma. Esse esse esse era o  
**Alexandre Santos:** Exato. É, acho que foi até o formato de ser um form não ajudou.  
**Gabriel Mocelin:** ponto.  
**Alexandre Santos:** Deveria ser uma sheit que aí o que eu sugiro a gente fazer aqui, Vitão, a gente criar uma planilha e a gente coloca qual que é o o tipo do chamado no primeiro nível lá.  
   
 

### 00:11:35

   
**Alexandre Santos:** Então que nem lá tem cobre mais e recupera naquele começo. Putz, dentro do chamado, qual o campo interno selecionou?  
**Gabriel Mocelin:** Что?  
**Alexandre Santos:** Putz, escolheu baixar parcela, escolheu parcela não refletida, quais campos deveriam ser obrigatórios para esse tipo? Então, meio que a gente fazer uma planilha nesse sentido, tipo ir desdobrando, porque aí a gente tem o que já tem.  
**Gabriel Mocelin:** Угу.  
**Alexandre Santos:** Aí a gente faz um bate com o que já existe hoje. Então, se precisar criar um campo em alguma dessas categorias, a gente cria, a gente coloca lá como campo novo. Se algum precisa ser obrigatório, a gente coloca lá como obrigatório e faz essa árvore. E aí num no próximo papo a gente tem isso bem mais eh consolidado. Eh, a gente até faz uma rodada com o time para entender, putz,  
**Gabriel Mocelin:** É,  
**Alexandre Santos:** qual é a dor que a sente,  
**Gabriel Mocelin:** eu acho que é válido.  
**Alexandre Santos:** qual que é a dor que a galera sente quando vai atender, né?  
**Gabriel Mocelin:** É, e exato. Esse,  
**Victor Barros Maciel:** Ага.  
**Gabriel Mocelin:** esse era um dos pontos que eu queria eh trazer com vocês, trazer com todo mundo. É tipo, quem atende efetivamente é quem vai entender qual que é a dor.  
   
 

### 00:12:32

   
**Gabriel Mocelin:** É tipo, ah, pô, sempre que eu vou atender chamado do tipo tal, cara, vem pela metade, eu tenho que chamar cinco, seis pessoas para entender o que que tá acontecendo. Então, esse tipo de de situação aí que o o pessoal na prática ali, os STFs, o pessoal, os desenvolvedores eles vão vão conseguir eh solucionar e efetivamente pontos que vocês entendam e eles também obviamente que poxa, isso aqui dá para automatizar, dá para fazer um puxado ou isso virar efetivamente uma demanda dentro do dentro do time ou o time, eu no caso aqui consigo apoiar vocês de alguma forma. Então, por exemplo, auto equity, eu resolvi um problema de token de click sign que gerava milhões de milhões de chamados. Era tipo, deixa eu até até mostrar para vocês para vocês não achar que eu tô brincando. Mas basicamente, ó, dos últimos 12  
**Victor Barros Maciel:** Ô Gabriel, desculpa te interromper,  
**Gabriel Mocelin:** meses,  
**Victor Barros Maciel:** mas você falou que ia colocar lá a transcrição, mas não tava transcrevendo aqui, hein?  
**Gabriel Mocelin:** não. Ah,  
**Alexandre Santos:** Acho que tá,  
**Gabriel Mocelin:** ele tá tá sim, tá sim.  
**Alexandre Santos:** tá sim, tá sim, tá  
**Victor Barros Maciel:** Ah,  
**Gabriel Mocelin:** tá peg tá pegando as notas boa é aqui que o que que eu uma coisa que eu  
   
 

### 00:13:37

   
**Victor Barros Maciel:** vi. Ah,  
**Alexandre Santos:** sim.  
**Victor Barros Maciel:** desculpa, desculpa.  
**Gabriel Mocelin:** automatizei pro time por exemplo envio de to click sign se vocês ver aqui nos últimos 12 meses ele tem mais que o dobro do chamado aqui para n entendeu o pessoal de ia lá clixar e fazer os negócios manuais se vocês tiverem qualquer tipo deação nesse sentido, a gente mapeia e traz aqui a gente tenta resolver da melhor forma, sabe? É, tipo, eu, a gente tá começando essa área, essa área e a ideia é que os times atuem junto ali em nessas pequenas demandas, automações que sejam necessárias ali para que não honere e não deixar chegar em N3 de forma alguma assim e e que a gente consiga ter uma triagem satisfatória e que N1 e N2 consigam dar conta do recado e últimos casos mesmo chegar ali pro pessoal. E por isso a gente precisa ter algo muito bem documentado e e entendido aqui.  
**Victor Barros Maciel:** О.  
**Gabriel Mocelin:** E esse esse é o ponto. Vai demorar, vai demorar para c\*\*\*\*\*\*, assim, não tenha dúvida que vai demorar pra gente chegar num um num movimento satisfatório em relação a isso, mas eh de algum lugar tem que começar, né? É  
**Alexandre Santos:** E aí, só para entender,  
   
 

### 00:14:38

   
**Gabriel Mocelin:** isso.  
**Alexandre Santos:** a gente quando a gente fala de automação aqui, a gente tá falando de, por exemplo, fazer requisição em point de aplicação.  
**Gabriel Mocelin:** Exato. Essa essa, por exemplo, que eu dei o exemplo, eu fiz com o NHN. O pessoal lá abriu uma API, então a autor que eu tinha abriu uma API para eu pegar o número do contrato. Eh, e eu fiz já, o N já tá configurado para bater nas APS do Acreditas. Então eu bati essa API do Acreditos, pegava e depois eu batia as APS da Click Direto para fazer o reenvio ou esse tipo de coisa, troca de e-mail e tudo mais. Então, essas demandas que honeram efetivamente os times ali, eh, e que acabam com a qualidade do do do dia da pessoa, qualidade do dia a dia da pessoa que eu que eu tô responsável por resolver, além de obviamente resolver as questões de formulário, a gente conseguir tentar padronizar, obviamente cada área da Creditas vai ter o seu a suas respectivas particularidades, né? collections é uma coisa, benefícios é outra coisa. Então, cada um vai ter vai ter suas particularidades, mas a ideia é que a gente consiga eh padronizar e conseguir que N1 faça uma ótima triagem quando isso não for resolvível eh do lado deles.  
   
 

### 00:15:47

   
**Gabriel Mocelin:** Esse é o ponto inicial,  
**Alexandre Santos:** Perfeito. A dúvida é mais porque tem tem esses procedimentos que aí até eu tava falando de comitão,  
**Gabriel Mocelin:** assim  
**Alexandre Santos:** talvez essa semana a gente puxe com o time aqui de mapear alguns cenários desses que são tem coisa que chega aqui pra gente ticket que é chamar uma PI literalmente é um end  
**Gabriel Mocelin:** esse tipo de coisa, esse e esse cenário, ó, vou dar um exemplo, é super prático. Esse mesmo cenário que que eu trouxe é um ticket do gira autorresolvível. Ele ele recebe, pega os campos do formulário e manda o web hook pro acionar o fluxo no EITM e ele já fecha o ticket. É tipo coisa super simples assim,  
**Victor Barros Maciel:** Então,  
**Gabriel Mocelin:** super simples. É alto serviço do  
**Victor Barros Maciel:** Isso que isso que eu ia falar,  
**Gabriel Mocelin:** pessoal.  
**Victor Barros Maciel:** Lê,  
**Alexandre Santos:** Perfeito.  
**Victor Barros Maciel:** não dá pra gente trazer c para esse para tá que tá fresco aí  
**Alexandre Santos:** S da dá  
**Victor Barros Maciel:** no porque basicamente,  
**Gabriel Mocelin:** Eh,  
**Victor Barros Maciel:** Gabriel, aqui, tipo,  
**Gabriel Mocelin:** eh.  
**Victor Barros Maciel:** a gente tem muito problema de sincronismo do que a gente considera no nosso CRM de cobrança, que é o recupera, versus servicing ali as bases de pagamentos depois da conciliação.  
   
 

### 00:16:51

   
**Gabriel Mocelin:** Mm.  
**Victor Barros Maciel:** tal. Então, o cliente paga o acordo, paga uma parcela, reflete, a gente concilia bonitinho para pra gente esse contrato ele tá pago ali, só que não atualiza no CRM de cobrança, que é o recupera.  
**Gabriel Mocelin:** M.  
**Victor Barros Maciel:** Aí o ticket basicamente é o time vai lá, pega o contrato e chama uma PI e faz o sincronismo ali, tipo, só pega se aquela parcela, né, já tá paga e e da baixa da parcela no CRM,  
**Gabriel Mocelin:** É, é,  
**Victor Barros Maciel:** entendeu?  
**Gabriel Mocelin:** é só  
**Alexandre Santos:** E é o cenário mais E é o cenário mais bonito possível,  
**Gabriel Mocelin:** precisa,  
**Alexandre Santos:** porque a API você nem precisa passar parâmetros, você só passa o número do contrato, ela se resolve.  
**Gabriel Mocelin:** Nossa,  
**Victor Barros Maciel:** Ne.  
**Alexandre Santos:** Eh,  
**Gabriel Mocelin:** é, é um,  
**Alexandre Santos:** ela ali entende o que tá acontecendo.  
**Gabriel Mocelin:** é um é um get fazendo um post ali que você só passa o ID,  
**Alexandre Santos:** É só passa aí contato  
**Gabriel Mocelin:** o negócio, tá? E e exato.  
**Alexandre Santos:** aí.  
**Gabriel Mocelin:** Então, são e essas essas situações que o time vai resolver, né? Mas para isso a gente precisa ter bem mapeado os formulários, sabe?  
   
 

### 00:17:46

   
**Alexandre Santos:** Perfeito.  
**Gabriel Mocelin:** Então, eh, se existir, se existir essa API, que aparentemente, caso vocês estão falando, é só fazer uma chamada de API, p\*\*\*\*, quantas vezes a galera para e para, pô, vou ter que lá fazer essa chamada ou perde uma linha de raciocínio, porque a gente conhece bem o modos operante de da operação, tudo é urgente, tudo é para ontem. Então, essa e isso vai isso acaba todo mundo,  
**Victor Barros Maciel:** M.  
**Gabriel Mocelin:** né? Então, parar, ficar trocando contexto. Então, e esse é o problema que a gente quer resolver aqui. Bom, eh, de qualquer forma, o que ela colocou aqui até para não deixar deixar cobrir tudo, né? O campo existente se é necessário, deve ser obrigatório, inclui tópicos que acrescentaram acima, né? Como eu disse, isso é um pouco vago. E daí eu quero pedir a colaboração de vocês, se vocês conseguiram, não precisa ser para pr para amanhã, pode ser semana que vem, sei lá, eh no no tempo que que vocês conseguirem ali, porque eu vou fazer essa mesma reunião com muitas pessoas ainda, eh, não vou não vai dar tempo de olhar tudo. E para tentar fazer um apanhado de entender, tipo, os maiores problemas que acontecem, coisas que vocês acreditam que dá para automatizar, eh campos que vocês acham que estão faltando, eh comportamentos que vocês esperam nos formulários, esse tipo de situação.  
   
 

### 00:18:54

   
**Gabriel Mocelin:** É, ela vai ser incrível mesmo.  
**Alexandre Santos:** Perfeito, perfeito, perfeito. E aí,  
**Gabriel Mocelin:** Belê.  
**Victor Barros Maciel:** B.  
**Alexandre Santos:** mano, só mais um detalhe que aí eu também fiquei meio na dúvida. Eh, nesse levantamento a gente tá olhando pro formulário do Gira,  
**Gabriel Mocelin:** Claro.  
**Alexandre Santos:** mas o direcionamento pós-mulário também vai a gente pode trazer nesse  
**Gabriel Mocelin:** Vai entrar depois, eu acho. A gente não tem muito bem definido.  
**Alexandre Santos:** Sì.  
**Gabriel Mocelin:** É, isso é uma dúvida que eu também tenho,  
**Victor Barros Maciel:** M.  
**Gabriel Mocelin:** tá alé? Mas o Igor tá de férias e daí eu não consegui pegar todo esse contexto com ele. Além do Igor, eh, tem a Carol que vai vai auxiliar aqui os demais, o Zanon também vai tá tá tá auxiliando nesse processo, tá? Eh, então a gente vai juntar tudo assim, o primeiro momento a gente dividiu, tá, Marcelinho, dá uma olhada ali o que que tem e vai e vai resolvendo. A gente deu um passo atrás, falou: "Pô, beleza, vamos juntar todo mundo porque senão o Gabriel vai fazer do jeito que ele acha e com certeza não vai ser a melhor forma, sabe? Acho que é uma coisa que a gente tem que discutir todo mundo.  
   
 

### 00:19:45

   
**Gabriel Mocelin:** Então acho que esse esse cenário aí que você colocou, ela ainda não tá extremamente bem bem definido de como é que vai ser, mas eu acredito que deve passar por algum, se a gente conseguir colocar uma IA pelo menos para resolver o N1 e depois direcionar, vai ser o melhor cenário do mundo, sabe? Algo muito bem bem bem coeso e testado ali, obviamente, né? Vamos ver. Tem tem espaço para muita coisa.  
**Alexandre Santos:** Perfeito.  
**Gabriel Mocelin:** tem espaço aqui para resolver muita coisa assim, de verdade. Eh, tô me divertindo assim, apesar de só CBO, mas tô me divertindo. É,  
**Alexandre Santos:** É tipo porrada de bomba,  
**Gabriel Mocelin:** é,  
**Alexandre Santos:** mas tá legal.  
**Gabriel Mocelin:** é, é isso, é isso. Bom, gente, é, é, era, era isso do do meu lado. Não vou me estender muito mais eh em relação a a isso, até porque vocês vão ter que me ajudar com o trabalhinho de casa. Não tem outra resposta da da Iarema aqui, mas tem de outras pessoas, mas a gente vai conversando. Belê?  
**Victor Barros Maciel:** Tá,  
**Alexandre Santos:** Tá bom. Eh,  
**Victor Barros Maciel:** esse se a gente criesse cheats que o Al falou,  
   
 

### 00:20:39

   
**Alexandre Santos:** Ja.  
**Victor Barros Maciel:** seria o o necessário por agora.  
**Gabriel Mocelin:** Eu assim, o material que vocês acharem ideal assim para vocês, eu me viro depois, sabe? Não, não tem problema. Se quiserem estabelecer um padrão,  
**Victor Barros Maciel:** Так.  
**Gabriel Mocelin:** como vocês são os primeiros que eu tô puxando aqui, eh, vocês quiserem estabelecer um padrão, eu, se eu entender que tá fazendo sentido, eu repasso pros demais. Não tem muito certo errado aqui, desde que a informação esteja clara. É, é  
**Victor Barros Maciel:** Tá aqui a gente tá fal tá aqui a gente tá falando de aí de negociação,  
**Gabriel Mocelin:** isso.  
**Victor Barros Maciel:** operação de negociação, aí tem o de retomada, o app tem um um formulário específico ali,  
**Alexandre Santos:** App tem um formato específico também, eh, que o nosso É o gerenciamento de empréstimos,  
**Victor Barros Maciel:** tá?  
**Gabriel Mocelin:** Boa.  
**Alexandre Santos:** porque dentro do app você tem problemas com login, problemas com o próprio app, tem uma pancada de problema e tem um que é gerenciamento de empréstimos. Esse é o que vem pra  
**Gabriel Mocelin:** É, ó.  
**Victor Barros Maciel:** Tá.  
**Gabriel Mocelin:** Eh, dentro do link aqui, ó,  
**Alexandre Santos:** gente.  
**Gabriel Mocelin:** eu acho que é 118, né?  
   
 

### 00:21:38

   
**Gabriel Mocelin:** Dá para ir mudando ali o cenário em cima. Eh, o meu tá em inglês por causa do do tem, tá escrito collections. Vocês podem ir mudando ali, vocês podem conseguir ver os demais formulários que tange o escopo de vocês.  
**Alexandre Santos:** Perfeito.  
**Gabriel Mocelin:** Eh,  
**Alexandre Santos:** Acho que até o do o do app tá até fora, mano.  
**Gabriel Mocelin:** é, aí é tem crídep aqui,  
**Alexandre Santos:** Quer ver?  
**Gabriel Mocelin:** alteração de nome  
**Alexandre Santos:** É,  
**Victor Barros Maciel:** Yeah.  
**Alexandre Santos:** acho que tá nesse Zep.  
**Gabriel Mocelin:** clientes.  
**Alexandre Santos:** Deixa eu até compartilhar aqui. Eu não sei exatamente onde tá, mas eu acho que é nesse cara aqui, ó. Acredita Zep. É esse mesmo, ó.  
**Victor Barros Maciel:** É um link  
**Alexandre Santos:** Esse outro gerenciamento de empréstimo cai com a gente. Então tem alteração de nome de cliente,  
**Victor Barros Maciel:** antes.  
**Alexandre Santos:** problema no app, gerenciamento de empréstimo. Esse aqui é com a gente,  
**Gabriel Mocelin:** Boa,  
**Alexandre Santos:** os outros não.  
**Gabriel Mocelin:** boa. Então é o o que tem collectionos crito beleza, beleza,  
**Alexandre Santos:** Isso.  
**Gabriel Mocelin:** beleza, beleza. Fechou, gente. Era isto.  
**Alexandre Santos:** Fechado. Fechado. A gente faz o dever de casa e marca uma próxima para apresentar.  
**Gabriel Mocelin:** Fechou. Beleza. Beleza. Posso embarcar para semana que vem?  
   
 

### A transcrição foi encerrada após 00:22:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
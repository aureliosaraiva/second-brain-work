# ð Anotações  

 21 de out. de 2025

## Aurelio / Eduardo

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://www.google.com/calendar/event?eid=Zml2OGIxNWxjcDNiNDNmNG8xYjYya2w2MzJfMjAyNTEwMjFUMTQwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.i84cv550qywe) 

  

### Resumo

Aurelio Saraiva e Eduardo Maçan discutiram a recuperação e infraestrutura da AWS, com Eduardo Maçan sugerindo a migração para a Creditas e a reescrita de sistemas em Kotlin para reduzir a dependência da AWS e otimizar custos, embora Aurelio Saraiva tenha levantado a complexidade da transição. Eles também abordaram preocupações com o Sales Force, a viabilidade de migrar serviços menores como RQ e Pusher, e o progresso dos Tiger Teams. Eduardo Maçan e Aurelio Saraiva revisaram o time do México e discutiram desafios culturais de um time misto, além de considerarem a realocação de Marcelinho de gestor para desenvolvedor. Finalmente, eles focaram na estratégia de autoatendimento para seguros e na redução de headcount, com discussões sobre desligamentos baseados em performance.

### Detalhes

  - **Recuperação e Infraestrutura da AWS** Aurelio Saraiva e Eduardo Maçan discutiram a recuperação do sistema após um incidente com a Amazon AWS ([00:00:00](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.f6d52hdjl8ox)). Eduardo Maçan mencionou a ideia de reduzir a dependência da AWS, considerando a mudança da infraestrutura da Minuto para a Creditas e a criação de novos serviços em Kotlin, em vez de DNET ([00:03:24](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.3s0zpzfm4qap)). Aurelio Saraiva destacou a complexidade de mover a infraestrutura atual, que está em São Paulo, para a Virgínia, devido às interconexões de componentes da AWS e à falta de conhecimento aprofundado da equipe da Minuto ([00:01:10](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.1h2clttw4d9z)).
  - **Reescrita e Migração de Infraestrutura** Eduardo Maçan propôs que a reescrita em andamento inclua a transferência de todos os sistemas para a infraestrutura da Creditas, visando a eliminação gradual da infraestrutura da Minuto. Eles concordaram que os novos desenvolvimentos, como o OGM, deveriam nascer na infraestrutura da Creditas e ser construídos em Kotlin ([00:03:24](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.3s0zpzfm4qap)). Esta abordagem visa simplificar a transição e centralizar os serviços.
  - **Preocupações com Sales Force e Prazos** Eduardo Maçan expressou preocupação com o "span" da equipe e a frente de saída do Sales Force, especialmente após a saída de um membro, com prazos curtos e muitas coisas surgindo que ainda não foram mapeadas. Aurelio Saraiva identificou o "autofin" como a parte mais fácil de migrar, já bem estruturada e com maior segurança para ser internalizada ([00:04:33](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.sao99cbo34ik)). No entanto, as parcerias B2B e benefícios, que utilizam estruturas desconhecidas, são os maiores pontos de estresse, e Aurelio Saraiva expressou dúvidas sobre a possibilidade de migrar tudo ([00:05:53](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.4ijx4krnucce)).
  - **Estratégia de Redução de Custos com Sales Force** Para lidar com a dificuldade de migração completa, Eduardo Maçan sugeriu buscar uma redução do contrato do Sales Force, focando no mínimo necessário para sustentar os serviços não migrados. Aurelio Saraiva já havia sugerido essa abordagem, propondo que se mantenha o contrato mínimo e se priorizem algumas coisas, talvez até o final do ano seguinte, para permitir a conclusão da migração ([00:07:25](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.glcid7n8n5bs)). A saída do "autofin" já permitiria desligar a Molly Soft no primeiro semestre, gerando uma economia significativa ([00:08:29](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.illjeyr2iszb)).
  - **Migração de Serviços Menores (RQ e Pusher)** Eduardo Maçan levantou a questão da descontinuação de serviços menores, como o RQ e o Pusher, que geram custos mensais ([00:12:45](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.oygtbbo1s5sc)) ([00:15:06](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.knzsedv7re2d)). Aurelio Saraiva explicou que a substituição do RQ pelo SQS da AWS exigiria a reescrita de todo o ecossistema de seguros devido a aplicações antigas e bibliotecas desatualizadas, o que inviabiliza a migração no momento ([00:14:07](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.8wedoyb7usbd)). No entanto, a migração do Pusher para o EBL (Elastic Beanstalk) parece viável, sendo uma atividade de dois a três dias, pois o MDO (sistema que o utiliza) já usa Apple e possui a estrutura necessária ([00:15:06](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.knzsedv7re2d)).
  - **Avanço dos Tiger Teams** Eduardo Maçan compartilhou que os Tiger Teams estão avançando na instrumentalização do repositório para feature flags e abstrações necessárias para o domínio "Person", com trabalhos que prometem ser reutilizáveis. Eles planejam uma reunião semanal ou quinzenal para apresentar os avanços ao negócio ([00:17:10](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.fy3qjoqx5f4v)). Aurelio Saraiva reconheceu o progresso, mas expressou cautela, buscando mais interações para confirmar a sustentabilidade do engajamento da equipe e a necessidade de apoio adicional ([00:18:48](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.s4h4fqnaq9fj)).
  - **Revisão do Time no México** Eduardo Maçan discutiu a redução do time de Home no México, de seis para quatro pessoas, considerando a manutenção de um time misto (metade no Brasil, metade no México) ([00:20:14](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.zevfj1338zi0)). Ele sugeriu manter os dois membros mais seniores no México, o Edu Rosado e o Ruben, que estão desempenhando bem suas funções. Aurelio Saraiva expressou preocupação com a saída de membros, pois a cultura local pode levar os demais a buscar outras oportunidades ([00:21:13](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.fqwalglrlexm)).
  - **Desafios do Time Misto e Cultural** Aurelio Saraiva destacou os desafios de manter um time misto em duas nações, citando problemas de fuso horário, diferenças culturais e a dificuldade da Creditas em trabalhar de forma síncrona. Ele enfatizou a importância da liderança ter experiência multicultural para evitar desequilíbrios, algo que foi um fator para o fechamento de operações anteriores ([00:24:52](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.ljnb3vmc97mw)). Aurelio Saraiva sugeriu que, a médio e longo prazo, o ideal seria ter o time 100% no México ou 100% no Brasil, devido a essas dificuldades. Eduardo Maçan, por sua vez, não vê a equipe 100% no México devido à dificuldade de atrair e reter talentos seniores lá, favorecendo uma expansão para o Brasil a médio prazo ([00:26:09](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.rtcjl9eujnqr)).
  - **Desafios de Gestão do Marcelinho** Eduardo Maçan considerou realocar o Marcelinho de gestor para desenvolvedor, pois ele se mostrou mais como um contribuidor individual do que um gestor de pessoas, com a tendência de realizar muitas tarefas sozinho e expor pouco o trabalho da equipe ([00:27:16](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.kuiiutlu8juc)). Aurelio Saraiva observou que o Marcelinho se empolga mais em discussões técnicas. Eduardo Maçan pretende discutir com Marcelinho se ele realmente deseja ser um gestor de pessoas ([00:28:46](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.rbb8mamazz9p)).
  - **Foco em Autoatendimento para Seguros** Eduardo Maçan e Aurelio Saraiva discutiram a estratégia para a área de seguros, com ênfase no autoatendimento ([00:30:11](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.8ahcyp6hwmt3)). Eduardo Maçan propôs focar o trabalho nas seguradoras que possuem API para transmissão automática, permitindo um caminho de autoatendimento de ponta a ponta ([00:31:22](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.k8i5zfvefh5)). Aurelio Saraiva observou que o time de seguros ainda estava muito focado no CRM para o vendedor e estava olhando para muitas seguradoras (16), quando deveriam focar em apenas três ou quatro, e que a comunicação sobre a redução de escopo precisava ser mais clara ([00:30:11](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.8ahcyp6hwmt3)).
  - **Orquestração e Direcionamento da Liderança** Eduardo Maçan e Aurelio Saraiva abordaram a questão da orquestração ([00:32:28](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.gp4k21p176hl)). Aurelio Saraiva mencionou que o Sérgio, da liderança, precisaria reforçar a mensagem de focar no autoatendimento e parar de escalar com pessoas, pois a equipe de seguros ainda parece resistir a essa mudança, focando em consultores. Eduardo Maçan também percebeu essa resistência, mesmo com a mensagem sendo dada ([00:33:30](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.s8uvm7xkuo9k)). Eles concordaram em continuar reforçando o direcionamento para o autoatendimento.
  - **Redução de Headcount e Desligamentos** Eduardo Maçan e Aurelio Saraiva discutiram a redução de headcount, com sinais mistos sobre a intensidade da redução. Eduardo Maçan mencionou que alguns fóruns, como o Sérgio, foram incisivos sobre a necessidade de reduzir 150 pessoas até o final do ano, enquanto outros, como Sveio, estão tentando evitar o exercício de redução ([00:34:36](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.jy4apqim632z)). Eduardo Maçan está realizando reduções pontuais em Home e Rentals, priorizando o desligamento de pessoas com dúvidas sobre sua entrega ([00:36:08](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.j7haorla1arh)). Aurelio Saraiva comentou que as revisões de performance (Performance Review) serão cruciais para identificar quem será desligado, especialmente aqueles no quadrante inferior, a menos que houvesse uma razão específica para uma queda de desempenho ([00:37:22](https://docs.google.com/document/d/17qApoqjhlkpPJ2UCkxVSLvdbYfrIt9pb3JIfrROg6Vo/edit?ouid=108913238464406425154#heading=h.hgyyjn3u1i84)).

### Próximas etapas sugeridas

  - Eduardo Maçan buscará a discussão onde Aurelio Saraiva fez o pedido sobre o mínimo de contrato com a sales force para trazer o assunto à tona na thread com o Icuta.
  - Eduardo Maçan e Aurelio Saraiva perguntarão à Luísa sobre o avanço no mínimo de contrato com a sales force para tentar delimitar o que podem fazer e focar no objetivo principal de saída.
  - Eduardo Maçan falará para o pessoal colocar a migração do pusher do MDO de auto para o EBL na task list desta leva de migrações.
  - Eduardo Maçan perguntará a Monin se ele realmente quer ser um gestor de pessoas nos próximos one ou ones.
  - Eduardo Maçan puxará a discussão do seguro focando nas seguradoras que têm transmissão automática e listar quais ficam de fora dessa jogada.
  - Eduardo Maçan colocará Aurelio Saraiva para ver a nova versão do do insurance para que ele possa dar feedbacks.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4_Ej-8q9-w3pn_DU7dGGDxIXOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 21 de out. de 2025

## Aurelio / Eduardo - Transcrição

### 00:00:00

   
**Eduardo Maçan:** E como é que estamos?  
**Aurelio Saraiva:** É, tudo bem. Se recuperando o carro de ontem, mas tudo bem.  
**Eduardo Maçan:** Ah, pois é. Eh, pegou muito para você. E você tava no na hora que você já tava de pé na hora em que começou a dar rolo com com Amazon, né?  
**Aurelio Saraiva:** Ah, sim. Mas é, eu só fiquei sabendo, eh, era 8 9 da manhã só. pessoal não me acionou não.  
**Eduardo Maçan:** Hum. Achei que se eu tivesse de repente visto alguma coisa obviamente quebrada assim, porque parece que tava o caos mesmo, né?  
**Aurelio Saraiva:** É, não é, é, tava um calo, mas eh como de manhã tô fazendo outras coisas fora do computador livre, lembre pela manhã é quase offline.  
**Eduardo Maçan:** Hum. Ah, sim. É, eu aproveitei para puxar para eu sempre puxo para mais cedo os nossos papos aqui quando o dia começa a ficar eh desafiador. Esse é um recurso que você me permite.  
**Aurelio Saraiva:** É, não. Beleza. Aqui mais fácil, né? Dá para fazer, trabalhar mais cri, né?  
   
 

### 00:01:10

   
**Eduardo Maçan:** Eh  
**Aurelio Saraiva:** Ah, no caí, né? Daqui a pouco, daqui a pouco surge algum alguém aí falando que vocês já não estão surgindo, né? Ah, vamos reduzir a dependência WS, vamos criar uma, vamos mudar para, vamos mudar para GCM, coisa do GCP, daqui a pouco surj alguns papos assim, tá?  
**Eduardo Maçan:** ainda não. Eu, aliás, nessa história eu, eu descobri, talvez já até soubesse, mas não lembrava, que a minuto tá toda em São Paulo. V, mas por que que não tá em, eu perguntei pro pessoal, por que não tá em Virgínia?  
**Aurelio Saraiva:** Agora você ainda tá ali por causa que tá a infraestrutura toda lá, né?  
**Eduardo Maçan:** A gente tá pagando extra só para porque custa mais caro ficar aqui, né?  
**Aurelio Saraiva:** Teria que mover tudo que tá na infra. Tudo é feito manualmente, né? Então é um um p\*\*\* trabalho fazer fazer isso, né?  
**Eduardo Maçan:** Uhum.  
**Aurelio Saraiva:** E quem que vai fazer isso? O time da minuto, time da minuto não sabe nem como é que funciona essa WS direito.  
**Eduardo Maçan:** Não, pois é.  
   
 

### 00:02:12

   
**Eduardo Maçan:** É, o time lá mudou bastante, na verdade, né? Porque eh com a saída do Mumu e do e do Ribeiro, eh acho que dali o eu diria que o Jonatas sabe. Eh mas e tem muita gente nova ali que eu acho que que ainda tem tem potencial para crescer, mas é, você tem razão. Acho que assim, não tem ninguém ali que ativamente poderia tocar o negócio.  
**Aurelio Saraiva:** Não tem, não tem assim nem nem cara nem mesmo o Jonathan tá assim com mesmo conhecimento que ele tem ali, sabe aprofundado. Eh, levar o que tá ali da de São Paulo para Virgínia não é uma tarefa simples, cara. Eh, existe muito componente da WS interconectado. Uma coisa é você se aprofundar, por exemplo, dentro das máquinas S2, né, Windows, né, que que tem dentro dela. Outra coisa é se aprofundar nas VPC, nas interconexões, né, nas outras regras ali que mam lei, né, coisa que a gente não sabe nem que existe, vai descobrir na hora que tá lá, porque tá rodando, por exemplo, é  
**Eduardo Maçan:** Ah, sim. Inf tá adaptada. É, não, não.  
   
 

### 00:03:24

   
**Aurelio Saraiva:** um conector da WS lá conectando duas pontas que simplesmente funciona. Так.  
**Eduardo Maçan:** Pois é. É, acho que assim, o o melhor que a gente tem a fazer ali nesse caso é nessa reescrita que a gente tá que a gente tá propondo já ir colocando as coisas todas na infra da Creditas e estrangulando a infra da Minuto, né? Aí a gente vai descobrindo essas coisas eh progressivamente, né? Eh, uma parte até já tá, né? a parte que tá lá no no lead formes e etc. Mas a esse novo OGM que a gente tá falando de de criar, por exemplo, isso deveria nascer na infraamuta. E se a gente for fazer não, desculpa, eu falei isso deveria nascer dentro da infra minuto.  
**Aurelio Saraiva:** Não, isso pode ser dentro do backof, tá? Isso já já tá alinhado, já tá com o Juta, tá?  
**Eduardo Maçan:** Foi foi lapso meu. Isso deveria nascer dentro da estrutura da Acreditas, dentro da infra da Creditas, das coisas da Acreditas. E se a gente tiver algum serviço novo para ser construído, já fazer em Cotlin e não em DNET.  
   
 

### 00:04:33

   
**Eduardo Maçan:** Isso é o que eu tinha alinhado com eles também.  
**Aurelio Saraiva:** Ah, legal.  
**Eduardo Maçan:** Mas vamos lá, a gente tem bastante bastante coisa acontecendo ao mesmo tempo, né? Eu tô um pouco preocupado com a com o nosso spen.  
**Aurelio Saraiva:** Tem tem bastante coisas aí. E eh e eu acho e eu tô com um pouco de preocupação com a frente de C de todo ali, principalmente com a saída do Se tem muita coisa surgindo e a gente não mapeou tudo  
**Eduardo Maçan:** Sim. Eh, o a oi.  
**Aurelio Saraiva:** e o prazo tá curto. E o prazo tá bem curto.  
**Eduardo Maçan:** Tá, para saída da seos force ali, o que que a gente tem de de ponto positivo aqui que a gente já caminhou e que tá mais ou menos encaminhado? O que que você diria?  
**Aurelio Saraiva:** Eh, eu acho que assim, tem a parte de alto fim tá encaminhada, já a gente já conseguiu estruturar.  
**Eduardo Maçan:** Угуm.  
**Aurelio Saraiva:** Acho que assim, eu diria que o de alto fim é o que mais tá fácil da gente trabalhar, tá? é o que a gente explorou bastante, é o que a gente a gente tem muito mais segurança ali em trazer para dentro do seu respost para dentro do do backs, né?  
   
 

### 00:05:53

   
**Aurelio Saraiva:** Eh, o ponto de maior stress, eu diria assim, tá nas coisas que estão fora de autofim, né? Parcerias B2B, né? Benefícios, né? São coisas que estão usando lá estrutura de que que a gente nem sabe direito, né? por exemplo, como surgiu ali da lua ali o market for, né, né, page capturando dados direto pro seu posse, né? Então tem essas coisas aí. Eu acho minha minha visão, eu acho que assim eh a gente não vai conseguir migrar, tá?  
**Eduardo Maçan:** Tá dulpa da da da nossa  
**Aurelio Saraiva:** Eh, porque assim, a gente vai, todas essas migrações aí, elas dependem muito da vib e a vib gente para paralelizar tudo que isso aí ao mesmo tempo. O web, a consultoria web, né?  
**Eduardo Maçan:** Tá, mas assim essa essa Essas outras coisas aqui, elas também elas também usam camunda, por exemplo, desculpa, Camão, o Missoft,  
**Aurelio Saraiva:** Camunda não, nada uso Camunda não só a só fim, tá?  
**Eduardo Maçan:** eu tô tendo uns lápis, então a gente consegue, vamos lá, a gente, eh, vamos ser otimistas em relação ao alto fim, que era o propósito original, era tirar fim.  
   
 

### 00:07:25

   
**Eduardo Maçan:** Esses dois, esses, esses, esses outros aqui vieram meio que a gente foi descobrindo.  
**Aurelio Saraiva:** Tirar alto fim. Pesso aí ao fim a gente consegue. É isso aí.  
**Eduardo Maçan:** Eh, eu acho que assim, o que a gente tem que fazer nesse caso é olhar o quanto de sales force a gente precisa ter para sustentar esses caras aqui. Será que a gente já não consegue uma redução do contrato pelo menos?  
**Aurelio Saraiva:** Então, eh, eu tinha mandado isso numa trad, tá?  
**Eduardo Maçan:** Угуm.  
**Aurelio Saraiva:** Eu falei pro pessoal, né, pra gente tentar, porque assim, eu acho, eu achava muito difícil a gente conseguir conseguir eh finalizar tudo, né? Eh, e eu tinha falado, beleza, então o que que a gente pode fazer aqui para manter o mínimo de o mínimo de contrato? até perguntei lá paraa Luía, né, e dá uma verificada, né, eh, qual que é o mínimo de contrato que a gente poderia manter com a com a se força, tá? Aí, com base no mínimo de contrato, a gente prioriza, eh, algumas coisas aí, deixa deixa alguém lá da se resposto, né, até o final do ano que vem, né?  
   
 

### 00:08:29

   
**Aurelio Saraiva:** E beleza.  
**Eduardo Maçan:** É, mas aí, mas a gente deixa, talvez nem precise fazer até o final do ano que vem, não sei, de repente na na renovação tem alguma cláusula.  
**Aurelio Saraiva:** Eh, é, é, não vai, vai ser, vai ser anual, né?  
**Eduardo Maçan:** É, é que se esforço é meio que anual e força a mão para isso, né? Mas é exato.  
**Aurelio Saraiva:** Então, mas eh o ponto é, a gente teria até o final do ano que vem para terminar de tirar o que tá lá, tá? Mas com a saída do alto fim, a gente já consegue desligar a a Molly Soft na metade do ano, acho no primeiro semestre. Então assim, já são 600.000 ali, 800.000, né?  
**Eduardo Maçan:** Então, acho que já é mais 800.000 A última renovação, não.  
**Aurelio Saraiva:** É, então 800.000 aí que a gente não precisaria renovar, tá? E aí além disso, a gente tem redução do número de licenças que Autofim utilizaria, né? De qualquer forma, a gente tem redução aí que a gente teria que fazer as contas, né?  
   
 

### 00:09:20

   
**Eduardo Maçan:** Beleza, vamos, vamos. A, a, a entrou no, no, no jogo agora depois que que a gente descobriu mais coisas, né? e vamos puxar com ela. Tem uma outra uma outra trad do Icuta, eh, pra gente se alinhar sobre isso. Então a gente, se, se você conseguir achar essa, onde essa discussão onde você fez esse pedido do do mínimo, eu trago isso de novo à tona ali pra gente puxar essa essa trad, puxar esse fio.  
**Aurelio Saraiva:** Ah, tá. Eu fiz isso no canal do CJ tudo mesmo, tá? Eh, era no canal do Squete, tá? Mas assim, nada muito importante, não, tá?  
**Eduardo Maçan:** Tá, tá.  
**Aurelio Saraiva:** Em resgatar, tá?  
**Eduardo Maçan:** Não, só para Sim. E aí, quanto a isso, a gente tenta eh delimitar o que a gente consegue fazer aqui, né, e focar nesse objetivo principal.  
**Aurelio Saraiva:** Eh, mas a gente pode perguntar com a com a Luícia, ver se ver se ela avançou, tá? Uhum.  
**Eduardo Maçan:** Se a gente conseguir avançar alguma coisa que facilite ou que dê clareza pro resto, já seria eh já seria lucro.  
   
 

### 00:10:29

   
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Isso fica entre a gente aqui pro time e a gente continua falando que quer sair do  
**Aurelio Saraiva:** Tá. Não, não. Eu acho que eu acho que a a estratégia continuar ainda continuar saindo essa resposta. Pode ser que a gente não consiga encerrar final do ano, tá? Mas eh assim, no primeiro quarto do do ano que vem, já deveria não estar utilizando, deveria estar pagando se resposta de forma cela, no mínimo deveria estar pagando, sabe? Eu acho que a gente não tem que esperar até o final do ano para poder para poder sair do seu esforço novamente, né?  
**Eduardo Maçan:** E eu acho difícil, mas eh principalmente ente porque outras coisas vão concorrer com atenção, né? Mas mas eu entendo, mas eu entendo que é devia ser um objetivo. Acho que na na hora de priorizar vai falar assim: "Ah, mas a gente consegue eh e fazer isso no segundo semestre, então a gente não vai ter como ter desconto se se antecipar". Então, provavelmente isso acaba ficando mais pro fim do ano.  
**Aurelio Saraiva:** É, pode ser.  
**Eduardo Maçan:** Mas assim, eu entendo, a gente tem que estar já com tudo desenhado para fazer esse desligamento e combinado para tá Eh  
   
 

### 00:11:44

   
**Aurelio Saraiva:** É porque aí aí tá uma certa, por exemplo, se alguém eh se alguém quiser continuar mantenda, por exemplo, seu esforço até o final do ano, tá? Ainda do ano que vem, tá? Por causa desse discurso aí, ah, vamos podemos postergar pro próximo quarter. Eh, o ponto é o seguinte, a gente pega todo o curso da do seu esforço e coloca na na BU, sabe?  
**Eduardo Maçan:** Pois é.  
**Aurelio Saraiva:** Aí acontece aí na minha opinião, os postos deixam de ser aí nesse ponto aí, tá? Um custo de corporate, né? Um custo cross, ele passa a ser um custo 100%, por exemplo, vamos supor que é B2B que tá usando ali ainda, tá? Sabe? Cara, é o curso inteiro de B2B, vai entrar vai entrar do rateiro, não é não é rateado por restante. Por quê? porque as outras unidades saíram, né? Então assim, eh, tem que começar a jogar o custo para do do da disse tudo, né, para dentro dessas estruturas, né, para justificar a gente conseguir acelerar algumas algumas saídas, né, mais que as pessoas, né?  
   
 

### 00:12:45

   
**Eduardo Maçan:** Sim. E tem e tem uma outra um outro contratinho, só que esse é peanuts, né? Tipo, sei lá, 300, uma coisa assim que caiu aqui para mim, que é do eh acho que não era do Pher quem que era?  
**Aurelio Saraiva:** Ale isso descontinuando o pusher para pelada, né?  
**Eduardo Maçan:** É, mas a AB era um que a gente tava migrando para, né? Então, teve uma, eu não lembro se era o Pusher, pode ser que sim.  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** Deixa eu só pegar aqui a trad com o Jonatas. Ah, não é, é o Poxer mesmo, porque eu tava falando para ele da que chegou uma nota que eu nunca tinha visto aqui para eu eu aprovar que era da Cláudia MQP. Eu nem sabia que a gente tinha um um rap e a gente tem muito muito servicinho picado, né?  
**Aurelio Saraiva:** Ah, o kill. A gente usa RQ aí.  
**Eduardo Maçan:** Tipo, eh, sei lá, eu imagina se a gente fosse usar uma uma um infraestrutura gerenciada de de mensageria, eu jogaria isso para dentro da WS. Eles têm, sei lá, bilhões de de equivalentes lá.  
   
 

### 00:14:07

   
**Aurelio Saraiva:** Ah, sim. Não, eh, a substituição disso aí é o SKS, tá? Eh, seria o SQS para substituir o RQ, né?  
**Eduardo Maçan:** É.  
**Aurelio Saraiva:** O o ponto é a gente tentou fazer essa migração ano passado já, tá?  
**Eduardo Maçan:** Ah, é.  
**Aurelio Saraiva:** Já tentamos já. E assim, a gente basicamente vai ter que reescrever o ecossistema de da de seguros inteiro, porque assim, primeiro que as aplicações são muito antigas, elas não suportam SQS, tá? E aí é eh todas as bibliotecas que tem da da dos recursos antigos lá, né? Elas estão configuradas pro RQ, né? Eh, a gente não consegue nem fazer o eh utilizar uma biblioteca mais recente porque a STEC tá muito muito desatualizada, né?  
**Eduardo Maçan:** Ixe, entendi.  
**Aurelio Saraiva:** E meio que a gente ficou amarrado aí e não consegue sair, sabe? Então, a gente tá no, a gente tá no loquinho aí.  
**Eduardo Maçan:** Ah, bom. É bom, de qualquer forma, é também não é um um serviço que custa caro. Deixa eu ver quanto é que foi.  
   
 

### 00:15:06

   
**Eduardo Maçan:** 350 por mês.  
**Aurelio Saraiva:** É, e tem cara deve deve ter mais deve ter mais 50 filosas.  
**Eduardo Maçan:** É, caramba. É bom.  
**Aurelio Saraiva:** É, é coisa.  
**Eduardo Maçan:** Por 350 por mês, eu prefiro deixar ele lá. Eh, o doble pro pusher é que eu acho que o último que tá que tá usando ainda é alto, se eu não me engano. E pelo que eu vi, o Edu tinha comentado que era alguma coisa no MDO.  
**Aurelio Saraiva:** Nó assim, ele usa para notificar lá de atualizações.  
**Eduardo Maçan:** E aí assim, sei lá, essa também é outra notinha de de 300, sei lá, não lembro quanto que é o valor aqui que eu aprovei, mas só vai ficar o MDO de auto usando. De repente você nessa leva de de migrações que a gente tá fazendo aqui, se sobrar espaço, eu incluiria essa migraçãozinha também.  
**Aurelio Saraiva:** Pode ser, dá para dá para fazer isso. Não, não deveria ser muito complexo, tá? A gente tá falando aí de uma atividade de dois, três dias, tá?  
**Eduardo Maçan:** Ah, então não, porque só bastaria trocar o a SDK ou a biblioteca que usa ali para que que eles tm uma biblioteca cliente, né?  
   
 

### 00:16:11

   
**Aurelio Saraiva:** Eh, sabe, uma atividade do três dias, tá? A assinatura do processo é a mesma ali, tá? Não é um isso porque o o MD já usa Apple, tá? O MDO já tem, então ele já tem, ele tem, eu coloquei para outros contextos lá no passado, né?  
**Eduardo Maçan:** Ah, já. Угуm.  
**Aurelio Saraiva:** já tem lá dentro. O ponto é que existe algumas coisas ainda em perer, né, que o pessoal não migrou, que é uma comunicação entre o core, né, e o e o melhor, né? Ou seja, processo de background que acontece no cor, né, manda uma notificação eh pusher, né, que é enviada pro browser via web socket, né, usando pusher, né? Eh, então é isso assim, mas são coisas bem simples, tá?  
**Eduardo Maçan:** Bom, a estrutura de web, a estrutura de web socket não vai mudar, né?  
**Aurelio Saraiva:** Não, não.  
**Eduardo Maçan:** oh, vou vou falar pro pessoal colocar isso no no na tesque list de migrar do do pusher do pro EBL nessa.  
**Aurelio Saraiva:** A biblioteca, biblioteca abstrai tudo já. É muito fácil a abstração.  
   
 

### 00:17:10

   
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** Mas vamos lá, então, vamos falar rapidinho aqui do dos Tiger Teams. Eu fiz a eu participei da primeira daily, minha primeira daily com eles lá. Eles estavam trabalhando em tarefas ali de, bom, eles estavam fazendo ali pelo que eu entendi, trabalhando ali na instrumentalização do eh ali da do nosso repository lá, né, para começar a fazer eh os feature flags e  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** e a abstração necessária lá para poder chamar o O, é, Person, começando com Person, mas eles estavam trabalhando em uma coisa que o Marcelinho tava comentando que ia ser reutilizável para outros domínios também. Então, acho que eles estavam trabalhando ali nos nas eh sei como é que chama isso em rub ali nas anotações ali que você faz ali dos métodos e, né? Então, pareceu que a gente tava caminhando. É que ontem foi um dia meio esquisito, né? Eh, tava no meio da da fogueira lá do da WS. Eh, então não não deu para pegar muito, mas foi legal. Agora a gente tá vendo de fazer uma weekly ali em que a gente vai o quinzenal, vamos ver que a gente vai eh falar dos avanços que a gente tá tendo pro para negócio também.  
   
 

### 00:18:48

   
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Então isso provavelmente vai vai ser na nas reuniões que a gente tem as quintas-feiras de manhã. Eh, tá bom, isso mais para te colocar o par aqui. Ali, você acha que que a gente tá avançando assim de acordo com a tá bem entendido o espaço do problema ali? E o pessoal agora já tá já tá começando a acelerar na sua opinião.  
**Aurelio Saraiva:** Eh, sim, eu acho que tá andando ali assim, mas eh a gente a gente não sei, eu preciso de mais algumas interações para saber se negócio tá andando mesmo ou se a gente é só fogo de palha, sabe?  
**Eduardo Maçan:** Tá.  
**Aurelio Saraiva:** Porque assim, eh, as coisas geralmente começam muito com todo mundo muito muito engajada, né? E aí passa duas semanas pessoas enga. Então a gente precisa ver como é que tá esse andamento disso, né? E ver se não vê se a gente não precisa ajudar mais, né?  
**Eduardo Maçan:** OK. E aí a gente tem CJ Tools, os Tiger Teams.  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** HH tem mais um tópico grande que a gente tá que a gente tá olhando aqui. Eu devia ter anotado antes.  
   
 

### 00:20:14

   
**Aurelio Saraiva:** Hã.  
**Eduardo Maçan:** Eu devia ter anado antes.  
**Aurelio Saraiva:** O não, né?  
**Eduardo Maçan:** Tópicos home.  
**Aurelio Saraiva:** Hem, a gente não tá olhando agora aqui isso.  
**Eduardo Maçan:** Não, home. A gente fez, eu fiz o desligamento do Víor.  
**Aurelio Saraiva:** Aham. Mas é comentou, comentou assim da umação dela ali, né?  
**Eduardo Maçan:** Eh, o Ah, sim. Eu não, não comentei com você. Eh, incios, o que ou comentei, não comentei. Comentei, eu comentei da menina, né? A gente, a Na entrou lá.  
**Aurelio Saraiva:** E e também do Monin comentou.  
**Eduardo Maçan:** É, o Mocelinho, eu também tá na na minha lista ali de pessoas a revisar nesse nesse movimento aqui, mas eh talvez uma talvez eu puxe o o André que tá olhando pro México, que tá também querendo mais ali, que o México é pequeno, né?  
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** E a gente e deve diminuir um pouquinho. Eh, eu a gente tem hoje seis pessoas lá, o que é um time grande até pro que pro tá rolando mesmo de do que o negócio tava exigindo deles.  
   
 

### 00:21:13

   
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Então, a gente tava falando de reduzir para quatro pessoas. Aí eu tava pensando nas duas pessoas que trabalham aqui no alocadas aqui no Brasil, que tem uma DEV que tá mandando super bem e uma nova deve contratada que ainda é uma incógnita, começou agora. Mas eu gosto da ideia de ter um time misto aqui, metade no Brasil, metade no México. E aí as duas pessoas que ficariam no México, eu tô na dúvida de quem. E eu, a minha a minha sugestão seria deixar os dois mais seniors lá, que são o Edu Rosado, que acho que você já conhece, que tava trabalhando em autos e e o Ruben, que é que é um cara  
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** que tá mandando super bem na ausência do Edu lá e basicamente tá tomando conta do do time tecnicamente. Meu único receio é tipo a gente se desfazer de um desses lá e o outro sair eventualmente.  
**Aurelio Saraiva:** É, então o pessoal é um pouco mais sentimental nesse sentido lá. A hora que sai vai sair um cara, a galera e que começa a procurar outras outras coisas, não vai entender a estratégia, sabe?  
**Eduardo Maçan:** Pois é o André tá indo pro pro México daqui uns dias.  
   
 

### 00:22:25

   
**Aurelio Saraiva:** Eu acho que vai ter dificuldade em entender o que que ele tá fazendo. Ja.  
**Eduardo Maçan:** Ele vai porque ele não conhecia as pessoas eh pessoalmente ainda, né? E eu acho que, pelo que eu entendi do do da cultura do México, isso é muito importante, eh, para você construir um vínculo ali, né? Eh, e aí ele vai, eu, ele vai fazer um um pouco de team building lá com a com a turma que tá lá. Mas eu eu o próprio Edu que eu trouxe aqui pro Brasil para dar uma refrescada ali na no ânimo dele tava discutindo comigo falando que ele não sabia se tava tava na em dúvida se continuaria ou se olharia pro mercado. Uma coisa é ele sair espontaneamente, outra coisa é a gente demitir esse cara e os demais se sentirem injustiçados e tal. Então, a minha sugestão, provavelmente, vai ser manter os dois my seniors de lá e as duas pessoas aqui. Eu ter que ver com a com a Gabi ainda.  
**Aurelio Saraiva:** Hoje nosso hoje o time tá 100% lá no México. Ah.  
**Eduardo Maçan:** Tá mais ou menos, né? Porque o o Edu, o André, o L tá aqui.  
   
 

### 00:23:45

   
**Eduardo Maçan:** Tem uma dev que tá assim, que é a estrela do time que foi contratada aqui. Só que ela tá atuando muito sozinha, né? Eu sempre falei: "Olha, a gente precisa ter pelo menos dois desenvolvedores. A gente contratou mais um que começou agora". Então,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** a gente tá hoje com 30% do time aqui e 60 lá.  
**Aurelio Saraiva:** Tá, entendi.  
**Eduardo Maçan:** Aí eu esses esses 10% extra de lá que eu acho que a gente diminuir ficar com 5050. Mas eu tava comentando, é, a EN tinha essa  
**Aurelio Saraiva:** É uma uma alternativa aí, né? Eh, mais para frente, né? Era ver se a gente trazia o time de ser possí pro Brasil, né?  
**Eduardo Maçan:** tinha esse esse esse push. O que eu acho que eu não sei o o que eu acho que é que é uma coisa que a gente perde e eu tava segurando esse movimento mais por conta disso, é o fato da gente ter ali o conhecimento local, né? Conhecimento ali da da cultura local, do do dos serviços que existem na lá no México, de todas as, sei lá, que tem a o círculo de crédito e não sei o quê.  
   
 

### 00:24:52

   
**Aurelio Saraiva:** Mhm. Eh,  
**Eduardo Maçan:** esse conhecimento, esse aprofundamento que que é útil para um desenvolvedor mexicano e menos útil pro para um desenvolvedor brasileiro, né? Aqui a gente se envolveria com isso se tivesse uma necessidade de de implementação óbvia lá. Eles é parte da cultura deles do de TEC, né?  
**Aurelio Saraiva:** sim.  
**Eduardo Maçan:** Eu penso.  
**Aurelio Saraiva:** É, o meu o meu meu ponto aí é que assim é que eu acho que a gente falhou muitas vezes em manter um time misto entre eh entre duas duas nações, sabe? Duas dois países diferentes, tá? Com fuso horários. Eh, e esses problemas tá muito muito relacionados a uma forma que assim, acreditas não conseguem trabalhar de forma síncrona bem, tá? Então assim, eh, o time tem que trabalhar muito bem de forma cícona, né, para poder trabalhar cada um seu horário, né? Eh, a diferença de cultura é bem grande, tá? E a e aonde a gente mais pecou, geralmente ele não geralmente a liderança, né?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Se a liderança não tiver experiência multicultural para compreender as diferenças eh entre cada time, né?  
   
 

### 00:26:09

   
**Aurelio Saraiva:** Eh, eu certo a mesma expectativa pro pessoal do do Brasil. mesmo expectativa pessoa do México, né? E aí tá e tá errado.  
**Eduardo Maçan:** diferentes.  
**Aurelio Saraiva:** É, tá e tá errado. Então assim, aí a gente acaba tendo alguns desequilíbrios aí, né? Eh, que a gente viu aí muito acontecerem em Valência, como as principais razão da gente ter fechado, encerraram completamente por causa dessas falhas, né? Então, eh, eu consideraria eu consideraria uma opção, talvez da gente trazer ou 100% lá no México ou 100% aqui, sabe? Porque eh pelo pelo menos no médio longo prazo, tá? Talvez no curto prazo, eu não sei, né?  
**Eduardo Maçan:** Ah, sim. No, e eu não vejo a gente 100% no México porque a gente não tem tamanho para ser atrativo lá. E as pessoas, a gente tentou meses eh trazer um L e e quando a gente trouxe foi uma decepção.  
**Aurelio Saraiva:** M. Uhum.  
**Eduardo Maçan:** Então eu vejo muito mais a gente trazendo para cá do que indo para lá no no pelo menos no médio prazo.  
   
 

### 00:27:16

   
**Eduardo Maçan:** Não sei, com uma possível expansão do México, talvez esse cenário mude, mas hoje eu não tô vendo.  
**Aurelio Saraiva:** É para aí que tá pra gente é pra gente ter uma estrutura lá, a gente tem que contratar, né?  
**Eduardo Maçan:** E mas é, e aí o eu acabei entrando nesse tópico por conta do André, porque ele é que é uma pessoa que eu tô considerando para fazer esse para para seguir com customer journey tools se a gente chegar  
**Aurelio Saraiva:** Aí não dá, não adianta contratar só duas, três pessoas, eu ter que expandir o  
**Eduardo Maçan:** à conclusão que não tem espaço pro pro Mcelin, porque o Mcelin ele ele é mais um desenvolvedor do que um gestor de pessoas ainda foi.  
**Aurelio Saraiva:** É, entrou como deve, né?  
**Eduardo Maçan:** E acho que ele foi meio que acelerado para essa posição. Eu eu tentei deixar claro para ele que ele tá sendo testado, né? Porque mas eu não sei, eu acho que ele ele ele tem ali ainda uma eh uma ingenuidade eh a respeito de como as coisas funcionam, da gestão, tipo, o pessoal reclama muito que que ele expõe pouco o trabalho da das pessoas que estão com ele e ele faz muita coisa ele mesmo.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Então assim, ele ele meio que tem essa sede de de de fazer coisas que atraiam atenção para ele, que tragam o crédito para ele, sabe?  
   
 

### 00:28:46

   
**Eduardo Maçan:** E isso é uma coisa muito do trabalho do contribuidor individual. E o gestor tem que eh expor o que a equipe faz e potencializar a equipe, né, através da do trabalho dele. Então, e essa mecânica, eu acho que ele ainda não não tem, sabe? Então assim, você pode ver muitas coisas que ele chega e fala: "Ah, eu fiz eu mesmo aqui com Aurélio, eu fiz uma poque, tá? Tá,  
**Aurelio Saraiva:** Eh, é assim, discussões técnicas, ele vai bem assim, ele se empolga mais, me parece.  
**Eduardo Maçan:** t tal". É, então até até uma pergunta que tenha que fazer para ele, se ele realmente quer ser um gestor de pessoas, né? Eu vou fazer isso em algum dos dos próximos one ou anos. Eh, tá. Tinha um um tinha um outro tópico, mas a gente estourou o nosso tempo aqui. Eu não consegui lembrar o que que era. Além de Journey Tools, a gente tem o o ã os Tiger Teams. E tinha uma terceira coisa, mas é, pode ser, pode ser insurance.  
**Aurelio Saraiva:** Me chor Não. Угуm.  
**Eduardo Maçan:** Eh, o que eu tô fazendo ali com eles e o semana passada o Jonathan não conseguiu trabalhar muito aqui, era a gente avançar naquele numa segunda rodada para fazer com Sérgio que ele sugeriu lá para pra gente encapsular melhor o discurso, na verdade.  
   
 

### 00:30:11

   
**Eduardo Maçan:** E aí assim, o qual que vai ser o discurso?  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** falar assim: "Olha, a gente vai fazer tudo que a gente vai fazer agora focando na no alto serviço em primeiro lugar. Eh, e depois a gente vai pensar em como encaixar o que sobrar de de atendimento eh humano ao redor desse auto serviço.  
**Aurelio Saraiva:** É o até pegando esse gancho aí, né? Eh, ontem falei com o Jonas, ele mandou um miro lá com eh que eles estavam definindo ali de estratégia, né, de de escopo, né, para essa nova frente, né? Eh, eu até fiz alguns comentários lá, não me respondeu ainda porque fiz agora de manhã, né?  
**Eduardo Maçan:** А  
**Aurelio Saraiva:** Mas um ponto que me chamou atenção ainda é que eles ainda estão focando muito na no CRM ali, sabe, na parte do vendedor conseguir vender, customizar e fazer algumas coisas, né? Eh, eu, e assim, se levar que esse esse mesmo story t que ele tá ali pro Ses novamente, ele vai bater na tecla novamente porque a gente tá focando muito no consultor, né?  
**Eduardo Maçan:** Sim. Na verdade, uma, na verdade, uma a Porto que tem quatro, cinco marcas principais.  
   
 

### 00:31:22

   
**Aurelio Saraiva:** Eh, e não só isso, né? Eh, o outro ponto ali que eu levantei foi eh ele está olhando para 16 seguradoras, gente. Deveria tá olhando para três, quatro seguradoras, no máximo. Deveria tirar o resto, né?  
**Eduardo Maçan:** O então, então, exato.  
**Aurelio Saraiva:** Então, e ali é acontece, tem que deixar claro essa essa redução, sabe, de de escopo, né? Então, eh, tá muito abrangente. Eh, eu achei, eu achei que tá muito abrangente ainda, né? e ainda não focado muito no maor serviço.  
**Eduardo Maçan:** E o meu ponto de puxar pelo alto serviço é justamente esse, porque eu tava discutindo com eles ontem, que a Porto, por exemplo, tem API para fazer a transmissão automática, as demais não tem. Então vamos pegar e vamos focar o nosso trabalho naquelas que t a transmissão automática, que a gente pode ter um caminho feliz de alto serviço de ponta a ponta e e listar quais ficam de fora dessa eh dessa jogada e se elas são interessantes ou não, né?  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Então eu tô tô puxando isso também.  
   
 

### 00:32:28

   
**Eduardo Maçan:** O o outro ponto que eu que agora eu lembrei, mas depois a gente fala, não tem eh big no big deal, é a questão do da orquestração.  
**Aurelio Saraiva:** Ah, tá. Daquestação ali, tá?  
**Eduardo Maçan:** É, a gente lançar aquela discussão lá que eu achei que foi muito boa também.  
**Aurelio Saraiva:** Ah, ah, tá. É, então eu tocando lá no no community lá, né?  
**Eduardo Maçan:** É, depois se você a gente tem mais uma na quinta-feira agora, né? Se você consegueta  
**Aurelio Saraiva:** É, essa é essa quinta eu não vou conseguir participar. Eu vou estar em Madrid, vou estar em Madrid. Eh, eh, eu vou lá ter uma reunião com o Sérgio lá e aí eu volto só final do dia para mim aqui mais 5 chegar mais umas 7 da noite só. É. Ah, preta. S. Quero saber assim. É que eu já tinha, eu tinha pedido para marcar uma conversa com ele há um tempo atrás aí pra gente se alinhar, que a gente não fazia tempo que a gente não se alinhava, né? Aí ele marcou para quinta-feira, né?  
   
 

### 00:33:30

   
**Eduardo Maçan:** Não, muito bom. sempre sempre bom fazer um c com a alta liderança.  
**Aurelio Saraiva:** É o bom para eh aquele momento que eu falo assim, Sérgio, preciso é que você martele na outra direção. Você tá martelando na direção errada. Eu preciso que você martele no nos VP aí para falar: "Olha, eu não quero mais eh consultores, então a gente precisa trabalhar ao serviço, chega de de querer escalar com pessoas.  
**Eduardo Maçan:** É, é. Ah, pois é, cara. Mas eu eu tenho a impressão que essa que que e o recado tá bem dado e tá entendido, mas parece que as pessoas têm uma alguma resistência, não acham que seja possível, sabe? Uma coisa assim.  
**Aurelio Saraiva:** Aham. É, eu não sei. Minha visão é que o recado não tá dado ainda, não tá? Por quando eu vejo, quando eu vejo, por exemplo, cara, a gente falou isso várias vezes na reunião de de seguro e a gente possui botando o plano ali assim os consultores na na frente, né?  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Eh, sinal, tipo, que a gente não tá vendo assim, gente, eu não quero consultor, não quero um consultor, então aí que tá, tem que ser, tem que ser mais explícito e a e no meio da, das discussões do  
   
 

### 00:34:36

   
**Eduardo Maçan:** É, é sim.  
**Aurelio Saraiva:** monográfico, né, que o Sérgio tenha muito colocado essa esse ponto de vista, né, dele, às vezes, eh, entra no meio da discussão, mas não entra como direcionamento. Claro.  
**Eduardo Maçan:** Bom, vamos nessa. Eu eu vou continuar puxando ali e já vou vou colocar você também na para para ver o a nova versão que a gente tá fazendo no do E aí você vai dando os pitacos na na como é que eles chamam mesmo? Quando quando tem um uma nova um novo lançamento de um filme antigo com Directors Edition.  
**Aurelio Saraiva:** Sim. E esse aí não saiu nada ainda, né? A gente ainda tá ainda nessa discussão de mantear ainda o as pessoas ainda.  
**Eduardo Maçan:** O quê? De de do de redcount?  
**Aurelio Saraiva:** Sim.  
**Eduardo Maçan:** Não, ainda ainda tá. E inclusive daqui a pouquinho tenho um papo com a com a Eno, vou trazer algumas coisas. Ach, cara, o viés é de redução e em alguns fóruns parece que o Sérgio foi bem incisivo em relação a tipo terminar o ano bem mais enxuto na com aqueles números, né, que que ele tinha comentado, reduzir 150 pessoas.  
   
 

### 00:36:08

   
**Aurelio Saraiva:** Ou seja, não é o exercício  
**Eduardo Maçan:** Eh, então, cara, pois é, essa questão do E aí falando com Sveio, ele tava falando que tava ele, ele comentou comigo que tava trabalhando no budget e tentando fazer ali a matemática fechar pra gente não ter que fazer aquele exercício. Então, assim, eu vejo sinais diversos a respeito do tema. E em Rome, por exemplo, a Tatiane Monsef já tava querendo deixar cinco pessoas só lá e e demitir o resto.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** Engenharia tá atrasado. Então assim, tem diferentes temperaturas vindo de diferentes lugares ali. Eu ainda acho meio confuso. O que eu vou fazer muito provavelmente vai ser mais uma reduçãozinha em home que a mesou a gente ontem à noite para conversar e em home e rentals e home fin eh em home equity eu ainda tô devendo  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** uma um olhar ali, mas a gente já entregou duas posições, uma que eu tirei de lá, que é nada e o Vittor que tava locado lá. Então assim, vamos ver como é que a gente vai pilotando isso. Eu eu não queria fazer, óbvio, ninguém quer fazer layof.  
   
 

### 00:37:22

   
**Aurelio Saraiva:** Eh, sì.  
**Eduardo Maçan:** Agora o que a gente tá tentando fazer é olhar as coisas que a gente, tipo, o Víor, eu tinha dúvidas sobre a entrega dele, então dúvida igual a não, sabe? Se você tem dúvida, a gente tá, eu é o que eu tô assumindo, se eu não tô plenamente satisfeito ou eh convencido para mim não. E aí eu tô tomando essas decisões mais duras.  
**Aurelio Saraiva:** É o que eu o que eu comentei contigo na outra vez lá, né, é que assim, a gente tem performance review agora, sabe? Performance review agora eh várias pessoas eh a gente vai eleger algumas pessoas aí e através de performance review, né?  
**Eduardo Maçan:** É, é.  
**Aurelio Saraiva:** Todo mundo que tiver no quadrante inferior, né? Eh, se não for uma pessoa que, tipo, tava em alta performance, eh, na última performance review, né, por alguma razão específica, né, eh vai ser desligada provavelmente nesse quadrante.  
**Eduardo Maçan:** É, mas eu eu eu vejo teve algum teve Teve alguns times que não teve ninguém em baixa performance, por exemplo.  
**Aurelio Saraiva:** Então, assim, o performance review vai dar muito insight e agora eh para saber quem que vai ser desligado, né?  
**Eduardo Maçan:** Então aí é vou ter que fazer a a barra, né?  
**Aurelio Saraiva:** eh não faz eh aí não.  
**Eduardo Maçan:** Forçar um pouquinho a barra. Basicamente autos e e home. E e o a questão também é que auto tem muita gente nova, teve muita gente que nem entrou no performance review porque tinha menos de 4 meses, entendeu?  
   
 

### A transcrição foi encerrada após 00:39:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
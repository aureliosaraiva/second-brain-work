# **ð Observações**  

 jul. 23, 2026

## **Baixa de gravame**

convidado [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Anderson Goncalves Alves~~](mailto:anderson.goncalves1@creditas.com)

Anexos [Baixa de gravame](https://calendar.google.com/calendar/event?eid=NzdsY2k1OGthMTJ0Y2lubjM4MTlhMTFqYWMgZ2FicmllbGEubWFycXVlczFAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?usp=drive_web&tab=t.2dcd9n6gvpg4) 

  
  

### **Resumo**

Reunião abordou falhas em gravames com definição estratégica centralizada no domínio de Collaterals para mitigação definitiva.  
  
**Falhas no sistema de gravame**  
A equipe identificou falhas sistêmicas liberando garantias indevidamente. Optou-se pela implementação de regras de elegibilidade no domínio de Collaterals para garantir modularidade.  
  
**Integração e escopo técnico**  
Foi confirmada a integração necessária com o sistema de cartão de crédito para verificação de elegibilidade. O escopo foi expandido para incluir o encerramento obrigatório da CCB mãe.  
  
**Estratégia e decisão final**  
Ficou decidido aceitar o risco do fluxo atual durante o desenvolvimento da solução definitiva de 2 semanas. A equipe liderará a execução com suporte operacional conjunto.

  
  

### **Próximas etapas**

  - \[Eduardo Costa\] Compartilhar documentos: Disponibilizar os documentos de estudo sobre a elegibilidade da baixa de gravame no canal de comunicação da equipe.
  - \[Ana Lucia, Gabriela Marques\] Socializar proposta: Levar a proposta de solução e o plano de retomada do rollout ao comitê de cartão e comunicar a decisão final ao time.

  
  

### **Detalhes**

  - **Problema de liberação indevida de gravame**: A equipe discutiu uma falha sistêmica onde o sistema de baixa de gravame está liberando garantias de veículos de forma indiscriminada ao detectar a quitação de contratos "filhote", sem considerar a existência de contratos "CCB mãe" (cédula de crédito bancário principal) ou outros critérios de elegibilidade do cliente ([00:04:04](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.n7nphlq2ukub)) ([00:17:39](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.v8n6o6l354in)).
  - **Proposta de soluções técnicas**: Eduardo Costa apresentou duas opções para implementar a regra de elegibilidade: a primeira seria inserir regras no domínio de "Banking" (curto prazo, mas com maior risco e complexidade de teste) e a segunda, no domínio de "Collaterals" (recomendada por ser um serviço isolado, mais fácil de alterar e mais alinhado à estrutura futura do domínio) ([00:05:47](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.a4bw0aleb140)).
  - **Consenso sobre o caminho de implementação**: Após validar com Manoel Jose De Freitas Neto, a equipe recomendou seguir com a opção de colocar a regra no domínio de "Collaterals", pois essa abordagem permite entregas mais seguras, modulares e evita a complexidade de realizar alterações sensíveis dentro do componente principal de Banking ([00:07:14](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.5zcg6mk1763y)).
  - **Integração com o sistema de Cartão de Crédito**: A solução depende de uma integração com o componente de cartão de crédito para verificar se o cliente possui uma linha ativa ou faturas em aberto. Eduardo Costa confirmou que essa integração já está disponível através do "endpoint" identificado no card 1447, que já foi desenvolvido pela equipe de cartão ([00:11:01](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.pdqqhee265q)).
  - **Estratégia de gerenciamento de portfólio**: Ana Lucia destacou a importância estratégica de centralizar as regras de elegibilidade no domínio de "Collaterals", argumentando que a organização está se movimentando para ter uma gestão mais próxima de seu portfólio de garantias. Ronaldo Dias reforçou que o componente de "Collaterals" já consome eventos e possui responsabilidades que justificam essa atribuição ([00:12:17](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.ft5elkxrw3ee)).
  - **Mitigação emergencial durante o desenvolvimento**: A equipe discutiu a possibilidade de implementar uma regra paliativa e imediata no "Banking" para travar a baixa de gravames em contratos atrelados a uma CCB mãe enquanto a solução definitiva de duas semanas é desenvolvida ([00:08:53](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.3f7hc1ou7q6a)) ([00:15:11](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.dejl01f2kx03)). Ficou acordado que, embora o processo manual via tíquetes para casos legítimos precise ser desenhado, a equipe está disposta a aceitar o risco do fluxo atual durante o período de desenvolvimento ([00:18:52](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.nr4m82owkn8t)).
  - **Identificação de requisitos adicionais**: Miriam Komatsu apontou um risco importante não mapeado anteriormente: ao baixar o gravame, o sistema também deve disparar o encerramento da vigência da CCB mãe, caso não existam outros vínculos. Gabriela Marques confirmou que, se o gravame for baixado, a CCB mãe deve ser obrigatoriamente encerrada, e Eduardo Costa anotou essa necessidade como parte do escopo ([00:22:05](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.95zanidxyk3r)).
  - **Definição de alocação de equipe**: Ana Lucia sugeriu que o desenvolvimento seja realizado por uma pessoa da área de Cartão de Crédito e outra da área de Operações de empréstimos ("Loan"). A sugestão incluiu o nome de Amanda para liderar a frente, com o suporte técnico da equipe de operações para garantir que o conhecimento da estrutura do portfólio seja aplicado corretamente ([00:24:57](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.tosgtfkaqovh)).
  - **Próximos passos e retomada do "rollout"**: Ana Lucia e Gabriela Marques ficaram responsáveis por levar a proposta de assumir o risco e retomar o "rollout" para os responsáveis pela decisão, após socializar o plano de desenvolvimento de duas semanas com as áreas de negócio e comitês competentes ([00:20:58](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.yi2ynrurd15c)) ([00:27:00](https://docs.google.com/document/d/1_qrVXOdPvzoLaV9WmCjvqfiMPcmqM7_Aj8zalny92Uc/edit?ouid=108913238464406425154#heading=h.qrntzan5y1py)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=MELp1CABmXOJLX8s_y7ZDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 23, 2026

## **Baixa de gravame - Transcrição**

### **00:00:44**

  

**Miriam Komatsu:** E aí,

**Manoel Jose De Freitas Neto:** Dzinha,

**Miriam Komatsu:** tudo bom? E você,

**Manoel Jose De Freitas Neto:** tô bem também.

**Miriam Komatsu:** você já se mudou? Ei,

**Manoel Jose De Freitas Neto:** Já já tô aqui no Ceará já.

**Miriam Komatsu:** que beleza, hein? Tá

**Manoel Jose De Freitas Neto:** Tá só não tá porque eu tô ar condicionado, mas se que não tivesse

**Miriam Komatsu:** calor.

**Manoel Jose De Freitas Neto:** F.

**Eduardo Maçan:** Olá,

**Miriam Komatsu:** Ла.

**Ana Lucia:** Olá,

**Rodrigo Silva De Carvalho:** Olá,

**Ana Lucia:** vamos.

**Rodrigo Silva De Carvalho:** boa tarde.

**Miriam Komatsu:** Tard

**Manoel Jose De Freitas Neto:** Tara

**Ana Lucia:** Sobrou até pro maçã, coitado.

**Manoel Jose De Freitas Neto:** daí.

**Eduardo Maçan:** Se eu tivesse, eu tava aqui pensando, se eu tivesse um carro financiado, eu não tenho nenhum carro, nenhum carro financiado hoje, eu ia entrar com a piadinha que eu já fiz na outra deleção de usuário assim: "Opa, vamos abaixar o graf aqui de deleção de usuário." Foi: "Me diz quem é esse usuário que eu deleto na hora". Aqui seria, opa, vamos falar lá sobre baixar o gravame do meu veículo, mas hoje eu tô deixando os gravames pros motoristas

**Eduardo Costa:** Olá, boa tarde.

  
  

### **00:02:33**

  

**Manoel Jose De Freitas Neto:** Tard

**Tatiana Nogueira:** Olá,

**Ana Lucia:** Rodrigo, sabe o que eu tava vendo? Aquela nossa agenda da Canastra, amanhã tá conflitando com a calibração, mas era importante ela acontecer.

**Rodrigo Silva De Carvalho:** Hum.

**Ana Lucia:** Preciso inclusive atualizar vocês de novas de news, informações. Vou tentar fazer um tétris, mas com certeza eu vou atropelar alguma coisa. Desculpa aí. M.

**Rodrigo Silva De Carvalho:** Tá bom. Exatamente.

**Tatiana Nogueira:** Agora vai. Chamula nos reforça aqui.

**Ronaldo Dias:** Вот.

**Tatiana Nogueira:** Agora vai.

**Gabriela Marques:** O quê? O quê? Tá rolando? Não

**Eduardo Costa:** Acho que não começou ainda.

**Tatiana Nogueira:** Falei que agora,

**Gabriela Marques:** entendi.

**Tatiana Nogueira:** n, a gente vai vai começar agora. Eu falei que agora vai porque agora tem reforço.

**Eduardo Costa:** É,

**Gabriela Marques:** Vamos lá.

**Eduardo Costa:** bom, vamos lá. Eh, bom, da última agenda para agora, eh, nós fizemos estudos sobre as opções que nós temos. Eu conversei com o Manuel também para validar os, os possíveis caminhos. Eh, e a gente tentou exercitar, né, aquelas questões que hoje uma parte da regra, tá, é um sistema da BSP, tá? Então, um dos caminhos era, por mais que não é por onde a gente quer seguir, inserir mais regras no domínio de BSP, não é de banking, né?

  
  

### **00:04:04**

  

**Eduardo Costa:** inserir mais regras em banking, seja no sistema A ou no B, pensando até em curto prazo para conseguir ter isso, ter essa ter essa mudança. E aí a Analu trouxe uma provocação sobre a questão do colateral, né, que tem essa relação da CCB mãe com coláeral e aí o gravam tá atrelado ao coláter e tudo mais. E por mais que tenham problemas no componente de si de colateral, o domínio em si é algo que faria sentido. Eh, aí deixa eu compartilhar aqui minha tela. A gente chegou a estudar bastante coisa, tá? A gente até gerou aqui um documento com várias informações. A ideia não é passar por todo ele, mas ele depois eu posso compartilhar, ele escreve o problema, a regra de negócio que a gente quer eh de fato implementar, né, para de fato garantir a elegibilidade nesse cenário, os requisitos, tal, o que que a gente discutiu, eh, como que funciona hoje, tá? algumas descobertas e e aí dado isso, a gente foi por um caminho de considerar dois cenários viáveis, que é o que eu tinha comentado. Um deles seria pensando muito em curto prazo, que é vamos colocar mais coisas ainda dentro de banking. E aí hoje uma parte da regra que tá num componente intermediário de banking, que é esse DSP events, ele não seria totalmente elegível porque ele funciona só num fluxo entre sistemas.

  
  

### **00:05:47**

  

**Eduardo Costa:** A gente não conseguiria reaproveitar essa implementação eh naquele fluxo manual que a gente comentou, sabe? Então, se um cliente entrasse em contato dizendo que quer dar baixa no gravão,

**Eduardo Maçan:** M.

**Eduardo Costa:** que isso ia virar um ticket, que alguém faria o atendimento e que por um portal de operações alguém acionaria algum sistema que iria rodar a regra. Eh, para atender esse cenário, esse componente intermediador, que hoje faz metade da regra, não poderia ser usado. Então, se o cenário é manter em banking, a gente teria que deixar isso tudo dentro do banquinho mesmo, tá? que o banquinho ali é o principal componente de bank, que é inclusive quem aciona de fato o Gravame, né, abaixo de Gravame, mas seria pensando em mudar em menos sistemas e ter um tempo menor. Essa foi a primeira linha de raciocínio. Eh, o segundo cenário seria de fato colocar isso em coláteros. Coláteros passaria a ser dono da regra de elegibilidade de um gravame, de um coláteros que tá relacionado uma CCB mãe. Então, a gente estudou a fundo esses dois cenários. A gente tinha ainda um terceiro cenário que era a criação de um componente novo, mas a gente descartou porque existem muitas dúvidas, né, sobre de fato como deveria ser esse domínio, esse fluxo.

  
  

### **00:07:14**

  

**Eduardo Costa:** Eh, então tem muita chance de a gente criar algum componente que não seja correto e também porque a gente teria um esforço adicional que é disponibilizar um serviço do zero e tem que passar por algumas etapas aqui na credência. Aí quando a gente começou a estudar esses cenários, a gente imaginou que o cenário A ele seria o curtíssimo prazo e talvez o B seria o curto médio prazo. Mas aí eu tava conversando até com o Manuel pra gente fazer uma estimativa mais alto nível e a gente chegou a uma previsão que talvez o esforço seja até parecido, porque por mais que uma parte da regra já esteja a em bank, implementar isso lá em bank, principalmente no banquinho, é menos alteração, mas é mexer em um ponto muito mais sensível. é um ponto que é mais complexo de testar, é mais complicado, eh, principalmente se for uma pessoa sem tanto conhecimento. Já no outro cenário de garantias ali, que é o do coláteros, teria um pouco mais de mudança, eh, mas é um serviço isolado e ele é muito mais fácil de ser alterado. Então, em ambos os cenários, a gente fez um um tempo aqui de duas semanas, que cada um tem vantagem por um lado, um é mais fácil de testar, mas altera mais, outro é mais difícil de testar, altera menos. Eh, a gente entende que talvez duas semanas seja muito ruim, dado que a gente tinha conversado.

  
  

### **00:08:53**

  

**Eduardo Costa:** Aí tem uma outra opção que é eu de fato escolho um desses dois planos que vai demorar aí de um a duas semanas. E emergencialmente eu talvez faço uma regra muito rápida lá no em banking que é se chegar um pedido debaixo de gravame de um contrato atrelado a CCB mãe, eu não faço, né? Então não não é a regra correta porque a gente não vai olhar os outros critérios, mas seria uma trava de segurança só pra gente ter um certo respiro enquanto uma dessas soluções a gente iria implementar aí que passaria nas duas semanas. E aí, considerando que o esforço talvez seja parecido, a gente recomenda explorar de fato o cenário B, que é de que é considerar coláteros passando a ser o dono, né, dessa elegibilidade, desse fluxo. Então, é isso que a gente conseguiu evoluir, deu para estudar bastante coisa. Eh, então, esses são os cenários que a gente considerou, comentários

**Manoel Jose De Freitas Neto:** Tem um tem uma um que eu queria deixar aqui no cenário B, é que a gente consegue favear ele. Eh, hoje a gente tem ainda alguns steps ali para fazer ele e a gente consegue de fazer entregas menores com mais até com mais segurança do que fazer tudo no banquinho. banquinho, a gente teria lá como até como ter eh fit flags também, mas seria algo muito reverte o PR, eh seria algo muito mais big bang mesmo com a Future Flag, por conta que o banquinho ainda é um ainda é ainda tem algumas questões para serem desenvolvidas.

  
  

### **00:11:01**

  

**Ana Lucia:** Tem um pré-requisito aqui, me corrijam se eu entendi errado, que é um desenvolvimento em cartão de crédito, que é para notificar alguma coisa ali pra gente saber se o cartão do cliente tá ativo ou não. É, eu lembro de ter pego alguma coisa assim ontem que o Anderson tava falando,

**Eduardo Costa:** tem,

**Ana Lucia:** ele falou: "Deixa que lá em cartão a gente abstrair isso".

**Eduardo Costa:** é,

**Ana Lucia:** M.

**Eduardo Costa:** tem, mas é uma implementação que já tá disponível já. Eh, eu coloquei aqui, né, tem a comparativo do que que teria que ser feito nos dois cenários. Aí esse card aqui, né, que esse card 1447, ele é referente a essa história que já foi feita pelo time de cartão. É um end point de status de cartão dado uma pessoa. Aí ele retorna a vários cenários dizendo se existe linha ativa com cartão, não existe linha ativa, se tem futuro parcelado, tem vários cenários. Então, a gente entende que,

**Eduardo Maçan:** M.

**Eduardo Costa:** independente de quem quem deveria ter essa regra, seja em Bank ou seja em coláteros, teria essa integração com componente cartão de crédito. Aí tem algumas coisas. Eh, teria que ter uma pequena alteração lá em BSP Contracts para expor uma regra de CB mãe.

  
  

### **00:12:17**

  

**Eduardo Costa:** Enfim, aí tem algumas outras coisas, mas tem algumas coisas mais específicas e técnicas aqui, mas é o que a gente comentou que eh feriu mudanças nos dois cenários, vai ter que eh considerar regras adicionais, mas o que muda bastante é essa questão de o escopo dos testes, né, que que deixa mais sensível em um dos em um dos lados ali.

**Ana Lucia:** É, e eu acho que eu ainda acho, amanhã posso achar outra coisa, tá? Mas hoje, dia 23 de julho de 2021, 17, eu acho que eh a gente esse ano ainda vai ter muitas discussões e revisões em cima de ácidos e coláteros, pelo que eu tô participando das conversas com as áreas de negócios. A gente hoje não faz uma gestão mesmo do nosso portfólio, da das nossas garantias. a gente avalia quando entra, avalia na hora de fazer a retomada e as áreas estão se movimentando bastante para se organizar para ter esse olhar de portfólio. E aí essas regras estando ali estando ali em coláteros, eh, invariavelmente em algum momento a gente vai ter que aproximar a discussão acet colateral, entender esse universo, o que que a gente vai fazer. Se ficar dentro do banquinho, a chance da gente esquecer que tem essa perna lá dentro do banquinho é grande e a gente acabar morrendo aquilo lá porque a gente esqueceu, né?

  
  

### **00:13:48**

  

**Ana Lucia:** M.

**Eduardo Costa:** É, tem um lado positivo que é dar mais responsabilidade a colateral vai fazer com que a gente passe a olhar mais para ele ao mesmo tempo, né? Hoje ele, um componente ali que ele é usado alguns fluxos. Uma vez que ele passar a ser dono disso, acho que vai ter um acompanhamento mais próximo e é o que você comentou que já vai ter algumas conversas mais planejadas, né?

**Ronaldo Dias:** Colateral, ele não é só um repositório de dados que nem asset, né? Hoje ele faz mais coisas já ou não? Aliás, simplesmente um repositório.

**Eduardo Costa:** faz, ele consome vários eventos, ele já atualiza alguns status já, então ele tem algumas responsabilidades adicionais. Sim, a gente só comentou na outra conversa, Ronaldo, que hoje ele é um componente um pouco órfão assim de ter um dono no papel, mas não na prática, de não ser um componente que tem muitas mudanças, mas que tem muito potencial. inclusive para essas discussões que a Lu disse que assim hoje a gente tem o asset e o coláterus, da mesma forma que a gente tem a low application e o lowa, né? a gente separa as entidades entre a originação e o pós-originação. E aí tem conversas do quanto é ruim ter isso separado ou não. Mas eh a gente entende que funciona nesse cenário.

  
  

### **00:15:11**

  

**Eduardo Costa:** E aí é o que eu comentei, né? Se esse prazo aí de duas semanas é algo muito ruim, eh, a gente pode considerar, enquanto isso tá sendo feito, aplicar uma regra meio que emergencial lá no banking, só para eu bloqueio o gravame de contratos ligados ao CCB mãe.

**Ronaldo Dias:** E teria como subir na mão. Acho que a proposta é nesse caso, a gente bloqueia sistemicamente, alguém avalia e libera na mão a subida, certo? ou nesse caso viria para para algum time destravar via ticket, não sei qual que era o processo aí que você imaginou

**Manoel Jose De Freitas Neto:** M.

**Eduardo Costa:** Acho que a parte de contornar isso, a gente precisaria estudar ainda. Eh, o o que que eu comentei que seria rápido é garantir que isso que não seguisse esse gravame que que poderia ser válido, né? Mas se de fato fosse um cenário que a gente deveria aceitar, sei lá, em uma semana, a gente ainda teria que estudar como contornar isso mesmo que manualmente.

**Ronaldo Dias:** Tá, porque até onde eu sei, eu não conheço muito do banquinho ali, né? Mas tem uma subida de gravan, gravame manual, eh, do que eu conheço,

**Miriam Komatsu:** Tem baixo

**Ronaldo Dias:** né?

**Ana Lucia:** Mas é aqui é é aqui é a baixa.

  
  

### **00:16:21**

  

**Ronaldo Dias:** Tem baixa também,

**Miriam Komatsu:** também.

**Ronaldo Dias:** baixa baixa. Eh, baixa do gravando, desculpa. Eh, deve, se tem a subida, deve ter a a baixa, né? Eh, talvez se dependendo de como a gente travar essa baixa, a manual poderia continuar funcionando e seria talvez de grandes ajustes ali da operação já poderia lá. Talvez muito mais um combinado com a operação do que uma mudança sistêmica a mais depois dessa

**Miriam Komatsu:** Sim,

**Ronaldo Dias:** trava.

**Miriam Komatsu:** tem a baixa manual, mas o que não existe são as ferramentas para formalização ou para quem tá manuseando essa baixa checar se ele pode fazer,

**Eduardo Costa:** M.

**Miriam Komatsu:** né? Então, seria muito paliativamente durante o tempo em que a gente desenvolve a saída sistêmica, porque não tem onde consultar o cartão, se tem fatura aberta, se não tem.

**Ronaldo Dias:** Entendi. Ne.

**Eduardo Costa:** Acho que eu virar um ticket, ia virar um chamado que o time de engenharia teria que analisar tudo manualmente e aí se tiver o que ele acionaria esse processo manualmente também. Ah.

**Leandro Zacarias:** Ah.

**Ana Lucia:** Mas é meio, eu me perdi nessa parte do, desse fluxo, porque o que a gente tá falando é que hoje o sistema tá baixando quando não deveria baixar, porque ele entende que as loans foram quitadas e ele baixa.

  
  

### **00:17:39**

  

**Ana Lucia:** Não tem como a gente impedir isso aí agora de acontecer.

**Miriam Komatsu:** Sim.

**Ana Lucia:** O fluxo manual seria regravar manualmente. E aí por conta de duas semanas,

**Miriam Komatsu:** Não,

**Ana Lucia:** eu não sei se a gente dá muita volta, vai fazer sentido, sabe? Yeah.

**Miriam Komatsu:** eu acho que assim, eh ficou esquisito agora. Hoje a gente tá liberando a baixa indiscriminar. Examente quitou a filhote, fez abaixo. É isso que a gente não quer. Só que aí o outro lado é fechar. Se tiver CCB mãe não faz a baixa do Gravame. A gente não tá olhando ainda os critérios de cartões e tudo mais. Tem receber mãe não faz. E aí durante eh se isso entrar em vigor e a gente precisar baixar um gravame de verdade, o paliativo é manual.

**Ana Lucia:** Mas é que o que eu tô pensando aqui é na assunção de risco. Acho que a gente tem que levar, eu e a Gabri esse prazo aqui de duas semanas e entender. E assim, a gente teve um caso que aconteceu, não vai acontecer com tanta velocidade de volume, eu acho. A gente tem um monte de cliente que faz um ftil e em um mês ele quita esse fortil. Foi isso que aconteceu.

  
  

### **00:18:52**

  

**Ana Lucia:** Cliente acabou de criar o empréstimo, ele quitou, a gente baixou. Eu acho que vale a gente negociar, tentar seguir nas coisas como elas são. Vai abrir,

**Leandro Zacarias:** M.

**Ana Lucia:** a gente já tem uma estratégia, a gente já tem uma solução. A gente começa a reabrir a esteira de cartão enquanto o time trabalha nisso aqui e vida que segue. Ah, pode ser que aconteça um caso outro no meio do caminho. Pode, pode acontecer, mas acho que é uma assunção de risco bastante pequena.

**Gabriela Marques:** Mas aí são duas semanas, né?

**Ana Lucia:** É. E é pouco tempo, sabe? Então não sei se nesse caso aqui vai compensar a gente dar muita volta.

**Leandro Zacarias:** na Na último refinamento que a gente teve sobre esse tema, eu estava olhando algumas documentações. Existe um fluxo de abertura de ticket para baixa de gravam, existe um fluxo de baixa de gravame automático. Eu entendo que no fluxo automático a gente deveria barrar olhando para essa PI que foi criada em cartão de crédito. No fluxo manual a gente consegue barrar também olhando para essa PI de alguma forma ou não? Hoje no manual não. Eu acho que o maior risco aqui é no manual, certo? O foco não deveria serum.

  
  

### **00:20:02**

  

**Eduardo Costa:** É que hoje do jeito que tá nos dois fluxos, ele vai passar,

**Leandro Zacarias:** Não, beleza, mas no automático é simples,

**Eduardo Costa:** né?

**Leandro Zacarias:** né? Basicamente é olha paraa flag, se tiver um um um uma cartão ativo, impede, aí ele teria que recorrer pelo manual, né? Provavelmente alguém abriria um ticket, pô, aquele gravame não baixou, o cliente tá solicitando para baixar. Deveria também nesse fluxo manual ter algum impedimento sistêmico para ele não conseguir dar baixo nesse

**Eduardo Costa:** Isso. A gente conversou que talvez a gente vai ter que desenhar um fluxo novo,

**Leandro Zacarias:** gravam.

**Eduardo Costa:** que é esse a partir do portal de operações ou até mesmo desse ticket, o processo para baixo,

**Leandro Zacarias:** Uhum.

**Eduardo Costa:** ele vai ser o novo processo.

**Leandro Zacarias:** Tem que seguir um workflow onde passa por essa verificação.

**Eduardo Costa:** Isso ele vai passar no mesmo lugar aonde passo automático.

**Leandro Zacarias:** Uhum. Tá.

**Eduardo Costa:** Então, se a regra tiver em coláteros, no processo de baixa, ele primeiro vai perguntar pro coláteros se eu posso,

**Leandro Zacarias:** Uhum.

**Eduardo Costa:** do mesmo jeito que o fluxo automático também passa.

**Leandro Zacarias:** Tá bom.

**Eduardo Maçan:** M.

  
  

### **00:20:58**

  

**Eduardo Costa:** Então,

**Leandro Zacarias:** Ele vai ter que vai ter que desencadear o mesmo o mesmo workflow e ser barrado na mesma etapa,

**Eduardo Costa:** a gente pensou nisso,

**Leandro Zacarias:** né?

**Eduardo Costa:** é,

**Leandro Zacarias:** Uhum.

**Eduardo Costa:** a gente pensou que essa regra tem que tá centralizada para automático,

**Leandro Zacarias:** Uhum. Perfeito.

**Eduardo Costa:** manual algum outro consultar no mesmo lugar.

**Leandro Zacarias:** Perfeito.

**Eduardo Maçan:** Да.

**Eduardo Costa:** M.

**Leandro Zacarias:** Sim. Legal.

**Gabriela Marques:** Ô, Nalu, quarta-feira tem comitê de cartão, a gente pode levar essa proposta lá de reabrir o o

**Leandro Zacarias:** Valeu,

**Gabriela Marques:** rollout, eh, tendo em vista que a gente tem um plano aqui que deve durar mais ou menos duas semanas e aí a gente faz a assunção de risco lá.

**Ana Lucia:** Ah, sei lá. Eu já ia já iria mandando lá pro povo e pensando. Eu, eu não sei vocês, mas eu quero reabrir esse negócio logo. Tô jado.

**Gabriela Marques:** É que assim, o Rom tá de férias, mas o que eu falei com ele hoje,

**Ana Lucia:** Fala para Raquel decidir.

**Gabriela Marques:** ele tá Camila tá de

**Ana Lucia:** Fala, Raquel.

**Gabriela Marques:** férias,

**Ana Lucia:** Aquela decide, aquel é a nossa autoridade.

  
  

### **00:22:05**

  

**Gabriela Marques:** tá? Depois, depois a gente fala.

**Ana Lucia:** Sim. Deixar o pessoal falar, depois eu falo.

**Miriam Komatsu:** Fala

**Eduardo Costa:** falar

**Ana Lucia:** Zaca,

**Eduardo Costa:** Isacudo.

**Miriam Komatsu:** aí,

**Ana Lucia:** esqueceu a mão levantada. M.

**Eduardo Costa:** M.

**Leandro Zacarias:** ficou levantada da última vez, desculpe.

**Miriam Komatsu:** tá. Não, então sou eu. Desculpa, mas eu tava aqui pensando depois disso que o Edu falou que o mesmo componente que vai ter as regras do automático, se pode ou não baixar o Gravame, tem vai existir pelo caminho do manual. Eh, se o cliente ele tiver uma CCB mãe vigente e não tiver mais nada pendurado lá, CCB filhote, não tem fatura em aberter, não, não tem cartão ativo e ele pedir para cancelar, para baixar o Gravame do veículo, ele vai poder porque se uma das regras é TCC mãe v genteente, nem pelo manual ele não vai conseguir. Não tá me parecendo muito certo isso.

**Ana Lucia:** É com a Gabi, eu não sei dizer não. Essas regras aí eu não tô ligada. M.

**Miriam Komatsu:** E outra, né? Se se o gravame for baixado com uma CCB mãe vigente, será que um outro processo?

  
  

### **00:23:37**

  

**Miriam Komatsu:** Se ele entrar na esteira novamente e a gente encontrar uma CCB mãe vigente,

**Gabriela Marques:** Aí pode.

**Miriam Komatsu:** vai criar uma filhote sem um gravame vinculado?

**Gabriela Marques:** Se baixar gravame tem que baixar a CCB mãe. Você encerra a CCB mãe.

**Miriam Komatsu:** Hum.

**Gabriela Marques:** Tem que encerrar ela. Se você baixar o Gravame antes do vencimento da CCB mãe, ela precisa ser encerrada.

**Miriam Komatsu:** Então esse mecanismo, esse componente que vai centralizar as regras, ele vai deixar no manual baixar o gravame. E aí uma um outro fluxo precisa ser startado, que é de encerrar a vigência da CCB mãe.

**Gabriela Marques:** Isso.

**Miriam Komatsu:** Tem uma perninha que a gente não tava considerando aqui.

**Gabriela Marques:** Exatamente.

**Eduardo Costa:** Tem. E aí eu começo a ficar com medo de aparecerem mais, mas eu vou anotar aqui que realmente não tava no escopo isso, porque eu entendo que isso não foi desenvolvido, né? porque a gente não parou para pensar embaixo para saber mãe.

**Gabriela Marques:** Não.

**Eduardo Costa:** Então aí uma coisa que eu ia comentar até no ponto da LU do tipo, ah, eu por mim já virava, já começava a fazer, eh, uma vez que a gente entra em consenso aqui sobre a solução, aí a gente vai ter um outro problema que é decidir quem que vai atuar nisso, né?

  
  

### **00:24:57**

  

**Ana Lucia:** Sim. M.

**Eduardo Costa:** Acho que tem uma questão de crescimento ali do do domínio, né? Então, eh, pessoas que já conhecem esse fluxo e tudo mais e ao mesmo tempo pessoas que estão disponíveis para isso. Aí, isso também eh vai ser bom a gente já começar a conversar porque vai possibilitar já começar o quanto antes mudanças.

**Ana Lucia:** Eu tenho uma sugestão, obviamente, que vocês têm que me ajudar a avaliar se faz sentido, tá? Minha sugestão é a gente pegar uma pessoa de cartão e uma pessoa que tá em operação de LOAN para trabalhar nesse nessa frente, tá? pela criticidade e a e o tempo que a gente tem com isso aqui. Talvez a Amanda, Amandinha lá, Zaca, que é quem mais conhece da estrutura de portólio,

**Leandro Zacarias:** Sim, ela conhece, né? Uhum.

**Ana Lucia:** ela não conhece tanto de Loa,

**Leandro Zacarias:** Pensei nela também.

**Ana Lucia:** mas ela tem uma uma ideia porque ela tava eh com

**Leandro Zacarias:** Uhum. Eu ten um pezinho no pós ali, né? Conhece mais?

**Ana Lucia:** alguém ali apoiando ela e tal.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Talvez não precisasse ser uma pessoa de Luan dedicada, mas alguém que fosse apoiando e direcionando ela enquanto ela vai trabalhando nisso aí.

  
  

### **00:25:58**

  

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Mas é uma sugestão,

**Leandro Zacarias:** Sim.

**Ana Lucia:** tá? Na minha cabeça passou isso aí.

**Leandro Zacarias:** Tá bom.

**Eduardo Costa:** Depois eu compartilho esses materiais lá no canal, tá? M.

**Ana Lucia:** Fechou. Vocês estão com essa cara de velório, gente. Ótimas notícias.

**Leandro Zacarias:** Boa.

**Ana Lucia:** Pelo amor de Deus,

**Leandro Zacarias:** Então assim,

**Ana Lucia:** vamos se animar.

**Leandro Zacarias:** a gente vai volta o rollout, só para entender, né? Volta o rollout, mas corre com isso ou não?

**Ana Lucia:** A gente precisa, não, a gente precisa socializar primeiro,

**Leandro Zacarias:** Tá.

**Ana Lucia:** fazer uma assunção de risco. É que eu sou doida,

**Leandro Zacarias:** Aham.

**Ana Lucia:** eu já, entendeu,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** mas eu não posso tomar essa

**Leandro Zacarias:** Tá, tá bom.

**Ana Lucia:** decisão.

**Leandro Zacarias:** É, é a chancea, né, de surgir um caso parecido, mas ela é muito grave, né? Se ela acontece. Uhum.

**Ana Lucia:** Não sei. O povo tá gastando R$ 100 no cartão.

**Eduardo Maçan:** Yeah.

**Ana Lucia:** Então aí a gente fala assim: "Nossa,

  
  

### **00:27:00**

  

**Leandro Zacarias:** É,

**Ana Lucia:** aí tá sem a garantia,

**Leandro Zacarias:** nossa, não vai. É, não,

**Ana Lucia:** uma garantia que eu não vou poder executar,

**Leandro Zacarias:** não tem razão também acho. É,

**Ana Lucia:** eu vou tomar um carro por causa de R$ 100,

**Leandro Zacarias:** é, não vai, né?

**Ana Lucia:** não vai,

**Leandro Zacarias:** É isso, né? Os limites são baixos,

**Ana Lucia:** entendeu?" Exato,

**Leandro Zacarias:** né? Eu, asções ainda são baixas.

**Ana Lucia:** exato.

**Leandro Zacarias:** Sim. É.

**Ana Lucia:** Mas enfim, não, não, a decisão não é minha.

**Leandro Zacarias:** Aham.

**Ana Lucia:** Eu e a Gabi a gente trabalha aqui para socializar e a gente avisa o time se for para retomar o rollout.

**Leandro Zacarias:** Aham. Sim.

**Ana Lucia:** Eu acho que o, independente da gente retomar rápido ou não o rollout,

**Leandro Zacarias:** Porque

**Ana Lucia:** é a gente se organizar para ver se essa ideia que eu dei para de pé, se a gente tem uma outra sugestão pra gente começar a colocar a mão na massa quanto antes nesse

**Leandro Zacarias:** tá se a gente faz não faz também rollout,

**Ana Lucia:** tema.

**Leandro Zacarias:** a gente fica sem CCBs para poder testar também o fluxo de É,

  
  

### **00:27:41**

  

**Ana Lucia:** E o nosso deadline E o nosso deadline batendo.

**Leandro Zacarias:** você entra num paradoxo aqui que não vai ter

**Ana Lucia:** Em agosto era para est rodando a base inteira de autoecet,

**Leandro Zacarias:** exatamente pegou um café.

**Ana Lucia:** era para est rodando uma galera de home. E nós estamos aqui com nove cartões ativos,

**Leandro Zacarias:** อือฮ

**Ana Lucia:** né? Então,

**Leandro Zacarias:** M.

**Ana Lucia:** show. De novo. Tô achando vocês muito desanimados. Tá bom.

**Eduardo Maçan:** É o cansaço da acumulado da semana. Já é quase sexta-feira. Amanhã todo mundo ressurri de novo.

**Eduardo Costa:** Isso.

**Ana Lucia:** Ah, eu tomei os dois dedinhos de Coca agora, gente. Coca

**Leandro Zacarias:** Essa semana para mim tá parecendo que teve uns 15 dias já,

**Ana Lucia:** zero.

**Leandro Zacarias:** só da mudança de segunda-feira. Meu Deus.

**Ana Lucia:** Pois é, né?

**Leandro Zacarias:** eu mostrar uma,

**Ana Lucia:** Mudança tem.

**Leandro Zacarias:** se eu mostrar uma foto para vocês da, da, do apartamento,

**Eduardo Costa:** Mas você tá em São Paulo ainda?

**Leandro Zacarias:** eu mudei do Eu mudei de um apartamento pro outro,

**Ronaldo Dias:** Você mudou de andar só,

  
  

### **00:28:34**

  

**Ana Lucia:** Sério?

**Leandro Zacarias:** no mesmo prédio.

**Eduardo Costa:** Já deu

**Ronaldo Dias:** Zaca.

**Leandro Zacarias:** Hum.

**Eduardo Costa:** trabalho.

**Ronaldo Dias:** Você mudou de andar e tá reclamando dessa mudança.

**Leandro Zacarias:** Mas eu mudei,

**Ronaldo Dias:** Essa mudança é linda.

**Leandro Zacarias:** eu mudei de um apartamento maior para um menor, então as coisas não cabem.

**Manoel Jose De Freitas Neto:** Ô, ô, Zaca, eu mudei de estado,

**Ronaldo Dias:** Aí,

**Manoel Jose De Freitas Neto:** tá? Não, nem nem não tô essa dessa reclamação toda,

**Leandro Zacarias:** Ah,

**Manoel Jose De Freitas Neto:** não.

**Leandro Zacarias:** mas sei lá.

**Ronaldo Dias:** essa é uma mudança difícil.

**Ana Lucia:** Manuel saiu de São Paulo pro

**Leandro Zacarias:** Mas você levou, você levou as coisas.

**Ana Lucia:** Ceará.

**Manoel Jose De Freitas Neto:** Tem carro ainda.

**Leandro Zacarias:** Tô doido.

**Ronaldo Dias:** Nossa,

**Ana Lucia:** Manuel disse que assim, a última ida que ele foi e voltou algumas vezes. A última ida que ele foi era ele,

**Ronaldo Dias:** levar

**Ana Lucia:** os bichos no colo,

**Leandro Zacarias:** Não.

**Ana Lucia:** a criança, o colchão amarrado,

**Leandro Zacarias:** E se não e entregaram o ar condicionado hoje em casa?

**Ana Lucia:** né, Manuel? M.

**Leandro Zacarias:** Tem caixa de ar condicionado agora na sala desse tamanho assim.

  
  

### **00:29:13**

  

**Leandro Zacarias:** Mano, você vai passar assim no corredor, tem que ser desviando, tá difícil,

**Ronaldo Dias:** Zaca,

**Leandro Zacarias:** mas vai se regular.

**Ronaldo Dias:** pensa positivo, pensa positivo, cara.

**Leandro Zacarias:** Hã.

**Ronaldo Dias:** A minha a minha mudança, eu fiz uma mudança trazendo as minhas coisas e depois eu tive que mandar o caminão de novo para trazer as minhas

**Leandro Zacarias:** Uhum.

**Ronaldo Dias:** plantas,

**Leandro Zacarias:** Não, você não sabe da maior.

**Ronaldo Dias:** porque eu não cabia tudo minhas plantas e eu não ia deixar minhas plantas para trás.

**Leandro Zacarias:** Você tá É, não dá, né? A planta é pet, né?

**Ronaldo Dias:** É planta é pet, é o cachorro e as plantas.

**Leandro Zacarias:** Não vai deixar para trás.

**Ronaldo Dias:** O cachorro veio no primeiro, o cachorro veio comigo agora as

**Leandro Zacarias:** Sim. Não, as plantas ficaram por último em casa também,

**Ronaldo Dias:** plantas.

**Leandro Zacarias:** porque elas foram transferidas com cuidado, né, no carrinho, né? Não veio, não veio no meio da mudança. Não. E pior que eu vou me mudar de novo daqui uns dois, três meses.

**Ana Lucia:** Nós

**Leandro Zacarias:** Isso aí é o pior de tudo. É só, essa é temporária. Essa daqui é só enquanto a que eu vou mudar para uma casa, né? Então, mas é legal, é divertido.

**Ronaldo Dias:** Ai aji. Okay.

**Ana Lucia:** vamos ter fé, gente. Obrigada.

**Leandro Zacarias:** Hum. M.

**Ana Lucia:** M. A gente vai falando assin aí só sobre cenas do próximo capítulo, né?

**Leandro Zacarias:** Valeu, gente.

**Ana Lucia:** Tá bom?

**Ronaldo Dias:** Valeu, gente. Tchau.

**Manoel Jose De Freitas Neto:** Valeu,

**Leandro Zacarias:** É isso.

**Eduardo Costa:** Valeu, ciao.

**Leandro Zacarias:** Tchau.

  
  

### **A transcrição foi encerrada após 00:30:18**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
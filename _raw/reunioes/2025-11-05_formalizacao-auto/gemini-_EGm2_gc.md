# ð Anotações  

 5 de nov. de 2025

## Formalização Auto

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Bel Reis](mailto:isabel.reis@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com)

Anexos [Formalização Auto](https://www.google.com/calendar/event?eid=MTh0MDIwb25rdDk1cmJyazdqMWY4YnQ4ZGggZGFuaWVsYS5ib3JnZXNAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.z4j50zkdtrsd) 

  

### Resumo

Aurelio Saraiva e Daniela Borges discutiram a função do componente de documentoscopia e se o *core* precisava replicar o documento, com Aurelio Saraiva sugerindo que o Formalization orquestre e a equipe apenas escute o resultado de conclusão. Bel Reis detalhou o fluxo de validação de identidade e biometria via microfrontend Trust e como a política de contrato, que hoje valida biometria e documentoscopia, será expandida para incluir outras validações para definir um "cliente ouro" e gerenciar clientes que caem na *greyzone*. Aurelio Saraiva e Bel Reis concordaram que a camada de orquestração não deve tomar decisões de negócio, que devem estar centralizadas em uma política, e que o principal desafio é o *workflow* legado no Core/MDO, com Aurelio Saraiva mencionando que o Credit Suisse está desenvolvendo uma solução de orquestração plataformizada para resolver o problema a longo prazo.

### Detalhes

  - **Componente de Documentoscopia e Formalização** Aurelio Saraiva e Daniela Borges discutiram o papel do componente de documentoscopia e se o *core* precisaria replicar o documento, dado que o Trust já deve ter realizado essa ação. Aurelio Saraiva sugeriu que o Formalization pode fazer a orquestração, mas o evento de conclusão da documentoscopia deve ser recebido diretamente do componente, e a equipe deveria apenas escutar o resultado, não acionar. Bel Reis mencionou que o *core* faz uma replicação que não deveria, mas já está configurado assim, e essa replicação não interfere na decisão, que é tomada mais adiante pelo motor de formalização, sendo que nessa etapa o documento é apenas marcado como completado ([00:00:53](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.w4cf088zwo05)).
  - **Fluxo de Validação de Identidade e Biometria** Bel Reis descreveu a jornada do cliente, que inclui o upload de documentos, a passagem pela documentoscopia, e depois a biometria, ambas usando o microfrontend Trust ([00:01:57](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.fovt9piks7wx)). A conclusão da biometria é ouvida, e o resultado é salvo em *person* pelo Trust, o que já está em funcionamento. Bel Reis explicou que a "pasta completa" é atingida quando o cliente envia os documentos e preenche as informações adicionais, acionando novamente o componente Trust via orquestração Auto Refin API para rodar a política de contrato ([00:03:08](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.8mhs3srz0xrb)).
  - **Política de Contrato e Cliente Ouro** Inicialmente, a política de contrato valida apenas a biometria e a documentoscopia ([00:03:08](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.8mhs3srz0xrb)). Bel Reis informou que, a partir do final do mês, a política será expandida para incluir diversas outras validações, como consulta ao Serasa e B3, para substituir o dossiê de autoequity ([00:04:30](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.2brst2ivxry2)). Se o cliente for aprovado pela política, ele é chamado de "cliente ouro" ([00:05:55](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.h12fmcr39r11)). Em caso de aprovação, o fluxo de trabalho é atualizado, e campos do MDO são preenchidos automaticamente, um processo que hoje é manual ([00:04:30](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.2brst2ivxry2)).
  - **Fluxo para** ***Greyzone*** **e Descontinuação** Bel Reis detalhou que, se um cliente cair na *greyzone*, o MDO é preenchido, mas o caso segue para a mesa de formalização para uma repescagem, envolvendo análise humana ([00:04:30](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.2brst2ivxry2)). Se o cliente não cair na *greyzone*, é recusado e o lead é descontinuado. Bel Reis mencionou que, atualmente, 0,6% da esteira está passando nesse fluxo automático, pois estão validando apenas a biometria ([00:05:55](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.h12fmcr39r11)).
  - **Orquestração e Decisões de Negócio** Aurelio Saraiva discutiu a complexidade dos diagramas e a distinção entre fluxos de negócio e fluxos de orquestração ([00:07:12](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.9qd5hqysxny5)). Ele argumentou que a camada de orquestração não deveria tomar decisões de negócio, mas sim executar etapas ou ações completas ([00:08:13](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.uofo796fze3h)). Bel Reis concordou que as decisões deveriam estar em uma política ([00:10:28](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.b6um5de80kna)). Aurelio Saraiva enfatizou que a orquestração deveria ser simples o suficiente para ser capaz de ter um resultado ("aprovado" ou "rejeitado") apenas apertando um botão ([00:09:22](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.wckcapyx213i)).
  - **Implementação da Solução e Desafios** Daniela Borges e Bel Reis confirmaram que todas as decisões estarão dentro da política, simplificando o processo ([00:10:28](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.b6um5de80kna)). Bel Reis mencionou um desafio técnico: a solução atual foca no autoatendimento via hub, mas é necessário cobrir também o anexo de documentos feito por consultores via MDO. Aurelio Saraiva sugeriu que o componente interno de anexo deveria ser responsabilidade do time de Trust, assim como a interface do cliente, mesmo que o desenvolvimento comece internamente devido a prazos ([00:11:35](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.v00blfvvasyl)).
  - **Dificuldades com o** ***Workflow*** **Legado** Bel Reis destacou que a maior complexidade não está nas novas implementações (uso de microfrontend Trust, política), mas sim no *workflow* existente no Core/MDO, que é difícil de manter e usar ([00:13:51](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.bhwcv52p5eo7)). Aurelio Saraiva explicou que o que é chamado de *workflow* em Auto Equity é, na verdade, um sistema de coreografia, onde eventos são emitidos e as ações não são claras ([00:16:18](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.hpiagq04m4l)). A dificuldade é generalizada, e não apenas em Auto Equity ([00:17:24](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.ckwzstqrxk20)).
  - **Solução Plataformizada de Orquestração** Aurelio Saraiva confirmou que a Credit Suisse está trabalhando em uma frente para resolver a orquestração de fluxo de forma plataformizada, provavelmente amarrada ao Loan Application, mas ainda não há uma solução de curto prazo para substituição ([00:17:24](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.ckwzstqrxk20)). Eles estão trabalhando para delimitar as áreas de atuação entre *workflow* de fluxo de negócio e *workflow* de decisão para não cometer erros do passado, onde tentaram orquestrar tudo no Camunda ([00:18:20](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.7lu7wlksttru)). A solução plataformizada substituiria completamente a orquestração de fluxo existente (formalization e simulation em Auto) ([00:20:20](https://docs.google.com/document/d/123BtpS0aadme0zpvPnvDEtZMPlBeQY0zCzp_EGm2_gc/edit?ouid=108913238464406425154#heading=h.7i2cqnkoyrfx)).

### Próximas etapas sugeridas

  - Bel Reis vai conversar com o Luquinhas para obter detalhes sobre a replicação de documentos feita pelo core, que não deveria ocorrer, mas está acontecendo.
  - Aurelio Saraiva vai trocar uma ideia com o Henrique sobre a viabilidade e complexidade de transformar o componente de anexo de documentos do MDO em uma 'postura compartilhada' e de responsabilidade do time de trust.
  - Daniela Borges vai agendar uma nova reunião com Aurelio Saraiva para discutir Autofin.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eyYTn8c8dvsTtnuB9yOsDxIROAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 5 de nov. de 2025

## Formalização Auto - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Sabe, eu tenho isso já tá lá dentro desta turma, né?  
**Daniela Borges:** Tá, eu coloquei para  
**Aurelio Saraiva:** E aí é eh é aí já roda por dentro a documentoscopia também, né? Evento que usando documentoscopia, né? Tudo isso aí quem emite é o próprio componente de documentoscopia, né? E aí é eh vale entender, né? Como que isso tá tá funcionando, né?  
**Daniela Borges:** Tá. Não, beleza. Então eu coloquei para tomar nota, só para não se preocupar.  
**Aurelio Saraiva:** Isso é é tô tô trazendo aqui, tá?  
**Daniela Borges:** Agora a gente tá anotando e não a gente chega.  
**Aurelio Saraiva:** Eh, posso estar falando besteira alguns pontos porque pode ter mudado, tá? Mas é só para pra gente rever depois, tá?  
**Daniela Borges:** Acho que então primeiro eu te dou aqui a gente checar eh se de fato o core precisaria replicar esse documento em document porque Trust já deve ter feito isso.  
**Aurelio Saraiva:** Isso. Não, não só isso, né? Mas se o long formalization, tá? Eles têm que fazer essas chamadas aí, tá? Porque beleza, eu entendo que formalist vai fazer talvez ali a parte de orquestação, né?  
   
 

### 00:00:53

   
**Aurelio Saraiva:** Mas eh evento de conclusão de documoscopia, né?  
**Daniela Borges:** Uhum.  
**Aurelio Saraiva:** No momento que eu fiz o pil, eu já deveria já deveria receber esse evento da do próprio componente. Então não deveria talvez eh vocês deveriam apenas escutar o resultado dele e não acionar, né?  
**Daniela Borges:** Aham. Tá? Aí, só uma coisa, eh, nessa etapa aí, eh, a gente não toma decisão nenhuma em cima da análise do documento.  
**Aurelio Saraiva:** Uhum.  
**Daniela Borges:** Então, a decisão vai ficar mais para frente numa etapa ali que a gente tá chamando de motor de formalização. Aqui a gente só vai marcar do nosso lado como completado. Então, ah, consegui eh validar o documento, mas a decisão vai ser mais na frente.  
**Aurelio Saraiva:** Uhum. Não. Beleza.  
**Bel Reis:** É, tem um motivo aqui, tá? É por conta dessa do core. O core ele faz uma uma replicação ali que não deveria, mas ele já tá assim hoje e a gente meio que passou por cima. O Luquinhas tem isso no detalhe, posso conversar com ele.  
**Aurelio Saraiva:** Uhum.  
**Bel Reis:** O Luquinhas que tá no time de foundation.  
**Daniela Borges:** O motivo de documents de tá replicando.  
   
 

### 00:01:57

   
**Aurelio Saraiva:** Não, tranquilo assim. Se é e não tranquila.  
**Bel Reis:** É, perfeito.  
**Daniela Borges:** Ah.  
**Aurelio Saraiva:** Se é se é necessário às vezes por causa do da da estrutura, OK, né? Eh, mas lembrando mesmo para as vezes não pegou esse detalhe, né, que a gente já tem salvo lá, né?  
**Daniela Borges:** M.  
**Bel Reis:** É importante pra gente validar essa informação, não? E aqui é uma troca mesmo, tá, Aurélio? que você puder contribuir com a gente, eh, pode eh ir falando que aqui eh quero, tô aqui também para paraa gente tá entendendo como que a gente pode aproveitar melhor ainda o que tá na plataforma.  
**Aurelio Saraiva:** Ah, perfeito. Угуm.  
**Bel Reis:** Eh, bom, ali na jornada o cliente também, a próxima telinha que ele vai ter, então ele vai fazer os, vai subir os documentos e aí ele vai ter a a validação de identidade, né? Então ele ele faz o upload dos documentos, já passa pela documentoscopia, não seria upload, né? Seria ali mesmo que você comentou que tira aquela fotinha que fica verdinho pelo microfrontend trust. E aí a gente vem pra biometria que ele também usa o microfrontend trust que tá desenvolvido, isso já tá funcionando, tá?  
   
 

### 00:03:08

   
**Bel Reis:** Eh, a gente ouve o evento de conclusão da biometria eh realizada, a gente recebe esse resultado da biometria e salva em person. Na verdade, quem salva em person é trust também. Isso já tá acontecendo hoje, tá?  
**Aurelio Saraiva:** Isso é o próprio serviza lá ori, né?  
**Bel Reis:** Isso. Isso. E aí aqui, eh, é o que a gente fez de novo, Aurélio, que é o que a gente entende de pasta completa aqui em autoequity, né? Então, quando o cliente fechou a pasta, ou seja, ele mandou os documentos, ele preencheu as informações adicionais na hubetria, fechou a pasta. Nisso a gente vai chamar aqui o componente eh de Trust de novo através da nossa orquestração Auto Refim IPI.  
**Aurelio Saraiva:** Угуm.  
**Bel Reis:** Eh, Trust vai chamar o crivo, eh, através do vai chamar cri collector cri para rodar a política de contrato. A política, por enquanto, ela vai ter somente biometria e documentoscopia. Ele vai validar as decisões que foram tomadas nesses dois casases.  
**Aurelio Saraiva:** Угу.  
**Bel Reis:** A partir do final desse mês, eh, a gente vai começar a rodar em shadow mode, mas a partir só entra no final do mês, a gente vai ter nessa nessa política aqui várias outras decisões.  
   
 

### 00:04:30

   
**Bel Reis:** Então, por exemplo, aqui no Serasa, deixa eu só corrigir aqui. B3, por exemplo, para saber se esse cliente tem eh algum tipo de IQ, a gente vai visitar a B3 para saber se o documento, o nome tá tudo certinho, a gente vai pegar a informação da Infocar. Então, tem uma lista, um Excel assim com umas 50 linhas de validações que hoje estão sendo feitas no dossiê. Você conhece o dossiê de autoequity, Aurélio?  
**Aurelio Saraiva:** Qu Угу.  
**Bel Reis:** que é aquele Excelzão é aquele, a gente vai substituir aquele dossiê por informações que vão estar aqui na política, tá? E a decisão vai ser tomada aqui. Eh, mas isso aí entra no fim do mês. O que a gente tem hoje? documentoscopia e biometria. As decisões a gente vai eh receber através do nosso orquestrador. Em caso de aprovado, a gente vai atualizar o workflow e vai fazer o preenchimento automático de campos do MDO, que hoje é feito pelo pela pessoa na lista de formalização. Então, a gente vai fazer isso automaticamente e a gente vai também dar a possibilidade ali na hubil.  
**Aurelio Saraiva:** Угу.  
**Bel Reis:** Eh, caso a gente o cliente caia em GR zone, a gente vai preencher também o o MDO, mas a gente vai cair na mesa de formalização para uma repescagem, tá?  
   
 

### 00:05:55

   
**Bel Reis:** E aqui não é não é o fluxo automático, aqui vai ter uma pessoa analisando. E caso mesmo na GRE zone, eh, caso não cai na greyzone, significa que foi recusado. Então esse lead tá descontinuado. Hoje aqui tá com 0.6% da esteira passando nesse fluxo, porque a gente tá validando só biometria, tá? Então 0.6 Vocês estão sendo descartados automaticamente. A gente ligou hoje em 100% essa feature ã. Deixa eu ver se tem mais um ponto aqui. É isso. O que é o cliente ouro? Que a gente tá chamando da jornada do cliente ouro, que vai ser essa primeira visão de automação da jornada. Aurélio, a gente vai fazer documentoscopia do lead, a biometria, ele vai fechar a pasta. Fechando a pasta, a gente vai rodar a política com essas duas informações e mais outras n validações que o pessoal de de motores e risco tão fazendo nessa política. E a gente vai tomar a decisão aqui, se ele tiver aprovado, ele é chamado de cliente ouro, tá?  
**Aurelio Saraiva:** Так.  
**Bel Reis:** Eh, somente se ele tiver aprovado. Então, então o cliente ouro é essa caixinha aqui. Posso até mudar a cor dela para algo assim, para deixar claro que esse é o nosso cliente aprovado.  
   
 

### 00:07:12

   
**Bel Reis:** Se cair em Greyzone, por qu cai em GR zone já vai precisar de uma pessoa para resgatar, para fazer aestagem desse L, tá?  
**Aurelio Saraiva:** Aham.  
**Bel Reis:** Eu acho que é isso, pessoal. Aurélio, você tem dúvida?  
**Aurelio Saraiva:** Eh, não, eu acho que nesse ponto aqui eu acho que ficou ficou claro assim. É que quando eu tava olhando, por exemplo, os os diagramas que a que a Grande tinha passado, né? Eh, eu não peguei esse esse desenho aí, tá? É, tinha tantas coisas ali que eu olhei horas, né?  
**Daniela Borges:** Não, mas esse também a gente trabalhou mais de ontem para hoje, né, Bel?  
**Aurelio Saraiva:** Ah, tá, entendi.  
**Daniela Borges:** Eh, e eu te mandei uns diagramas que eu acho que era mais a visão de negócio, que são muitas etapas, né?  
**Aurelio Saraiva:** Uhum.  
**Daniela Borges:** Tipo, tem uma etapa lá só de emissão do contrato, vistoria, eh, liberação.  
**Aurelio Saraiva:** Uhum.  
**Daniela Borges:** E o objetivo longo prazo é a gente simplificar o máximo essas etapas para que sistemicamente a gente consiga fazer tudo que aquele povo faz.  
**Aurelio Saraiva:** Tá legal. É porque o assim, por exemplo, o que eu que eu tinha visto, né?  
   
 

### 00:08:13

   
**Aurelio Saraiva:** E aí na naquele diagrama era era alguns workflow de decisões, né? Eh, ali, eh, que não tava claro se era só workflow de negócio, né? ou se era um workflow que eu gostaria de ter numa camada de orquestração, sabe? Eh, tipo, eh, decidir, por exemplo, ah, vou se, ah, se o cliente for da cidade XPTO, não lembro os campos, tá gente?  
**Daniela Borges:** Угу.  
**Aurelio Saraiva:** Assim, se o cliente fpto, vai para tal coisa. Se se for o carro até tal ano, eu vou executar tal política ou outra política, né? eh em si.  
**Daniela Borges:** Угу.  
**Aurelio Saraiva:** Eh, por, né? Eh, isso aumenta muita complexidade, porque eu entendo que na camada de orquestração, como a gente tá olhando para camada de orquestração nova depois, né, ela ela deveria executar etapas, né, ações, né, que fossem tarefas completas, né, e não tomar uma decisão de ela não deveria tomar decisão de negócio, sabe? no workflow, no workflow não, na orquestração. A orquestração não deveria ter uma decisão de negócio, ela tem, ela tem uma decisão de de workflow, assim, sabe?  
   
 

### 00:09:22

   
**Bel Reis:** Perfeito.  
**Aurelio Saraiva:** Eh, olha, agora o cliente vai pra etapa de biometria, agora o cliente vai pra etapa de documentoscopia, agora eu vou rodar contrato ou agora eu vou rodar contrato antes, eu vou rodar documento antes, sei lá, eu vou fazendo todas as experimentações aí de orquestração, né, de fluxo, né? E aí o que é decisão, né? Eh, para mim é, ele deveria ser tão simples, né, a ponto de eu inserir na minha jornada de de orquestação, né, eh, que poderia eu poderia substituir, por exemplo, se eu não quiser, se eu não tivesse uma camada de orquestração, eu poderia apresentar uma tela para uma pessoa apertar um botão e eu e tivesse o resultado aprovado e rejeitado, sabe? Então, eh, esse que é o ponto, né? Eh, eu deveria ser capaz de apenas eh apertar um botão, né, e ter um resultado. Só que aqui quem quem vai quem vai executar esse botão não é o botão, é acabadação, né?  
**Daniela Borges:** Угуm. Угу.  
**Aurelio Saraiva:** Então, eh, é nessa simplificação assim de offlow, né, que eu tava imaginando.  
   
 

### 00:10:28

   
**Aurelio Saraiva:** E aí no desenho eu tava fiquei na nossa, será que a gente vai trazer muit decisões de, né, decisões de formalização do que fazer para dentro do workflow, né? Ou se a gente vai levar essas decisões para dentro de uma política, né?  
**Bel Reis:** Uhum.  
**Aurelio Saraiva:** Para mim eu deveria estar dentro de uma política, né? Mas desde isso é Uhum.  
**Bel Reis:** É sim.  
**Daniela Borges:** É, vai tá tudo dentro da política. Aquele tá bem detalhado o operacional como é hoje, assim. Então, a gente não vai simplesmente tornar sistêmico o que ele faz hoje, que é abre o site do Autovist, pega o PDF que tá lá e anexa não sei aonde, não.  
**Bel Reis:** Isso.  
**Daniela Borges:** Essa a informação do Aovist a gente consegue resgatar dentro do crio, então consulta no crio e já toma uma decisão a partir daquilo, né?  
**Aurelio Saraiva:** Угу.  
**Bel Reis:** Uhum. Perfeito. E aqui eu acho que tem alguns detalhes, Aurélio, que a gente ainda tá entendendo como resolver.  
**Daniela Borges:** Então vai ficar bem mais simples.  
**Bel Reis:** Primeiro é que assim, essa solução que eu contei para vocês aqui, a gente tá pensando na hub, né? A gente tá pensando o cliente fazendo anexo de documentos dele, mas acontece também do consultor anexar documentos no MDO, né?  
   
 

### 00:11:35

   
**Bel Reis:** O cliente tá, o consultor tá ali conversando no WhatsApp com o lead e aí ele mesmo faz esse upload. Então, a gente tá nessa semana com uma com uma papo com o RIDEC, que é da do time de Autofim, para entender como eles desenvolveram em Altofim eh uma bem parecido que é um anexo de documentos eh lá no do logista, né, Dani, para entender se a gente pode fazer aqui no MDO também, porque aí a gente vai cobrir, né, todos os dois lados, tanto auto serviço quanto os clientes que são atendidos offline.  
**Daniela Borges:** Угу.  
**Bel Reis:** via consultor. Então, acho que tem esse ponto que a gente ainda tá entendendo tecnicamente como resolver.  
**Aurelio Saraiva:** Uhum.  
**Bel Reis:** E aqui  
**Aurelio Saraiva:** Legal. Esse ponto, esse ponto ali dessa parte do MDO, né? Eu posso até depois trocar uma ideia com o Henrique também, né? Porque pode ver uma forma de levar esse postura compartilhada, tá? É que para mim e esse inclusive esse componente aí interno deveria ser responsabilidade do time de trust, tá? Sabe? Assim como, por exemplo, a tenho componente lá da interface do cliente, sabe?  
**Daniela Borges:** Tá.  
**Aurelio Saraiva:** Que faz a documentoscopia, faz o piloto, faz tudo, né?  
   
 

### 00:12:47

   
**Daniela Borges:** Uhum.  
**Aurelio Saraiva:** Quem deveria ser responsável por esse componente que eu vou utilizar, para mim é o time de trust também. Cara, não faz não tem problema a gente começar aqui porque a gente tem prazos e tudo mais, alinhar tudo mais, mas eu acho que se a gente pudesse extrair ele, né, depois ali e deixar dentro de uma estrutura  
**Daniela Borges:** Tá.  
**Bel Reis:** Uhum. Perfeito.  
**Aurelio Saraiva:** que fosse separado e falar depois pro time de CR: "Olha, beleza ó, vocês vão assumir isso aqui, garantir que tá funcionando em dentro de alto fim, dentro de auto consignado ou sei lá qualquer on assim, sabe? Para  
**Daniela Borges:** Aham.  
**Aurelio Saraiva:** mim deveria ter mesmo ponto.  
**Daniela Borges:** É, tá. Não, você tem razão. Eu acho que vai ter algum retrabalhozinho aqui, porque no caso de Autofim, no portal logista lá, a gente já desenvolveu dentro de Altofim mesmo, a experiência ali do do upload de documentos fora de Trush, tá chamando Trush para o OCR e tal, mas o microfrontend lá não não estamos usando de trusth, mas aqui acho que a gente pode pensar e ver como que a gente deixa isso mais genérico e reaplicar isso pro MDO aqui. aqui.  
**Aurelio Saraiva:** Sim. É, eu dou uma olhada depois com Henrique para ver como é que tá, né?  
   
 

### 00:13:51

   
**Daniela Borges:** Tá, tá.  
**Aurelio Saraiva:** E ver como é que tá a viabilidade disso e complexidade, né?  
**Daniela Borges:** Aí, só para você saber assim, isso que a gente tá te apresentando, MDO, é aqui. Aí não é o Henrique, tá? O Henrique tá cuidando lá do logista, que é o Autofim. Aqui quem tá como Stef aqui é o Malvar, só que ele tá de férias agora.  
**Bel Reis:** É.  
**Daniela Borges:** Então, tem um sênior aí apoiando a gente que é o Mateus Bebiano.  
**Aurelio Saraiva:** Ah, tá legal.  
**Bel Reis:** E aí, Aurélio, eu até parei de compartilhar para dizer assim que eh todos esses pontos assim que a gente tá desenvolvendo tecnicamente, usar o microfrontend trust, bater política e tal, isso assim, é claro, tem seu, a gente precisou do prazo para fazer, mas não é nada difícil, assim, não é nada complexo.  
**Aurelio Saraiva:** Угу.  
**Bel Reis:** nossa complexidade. E aí eu não sei o quanto o time eh de foundation poderia entrar, mesmo que fosse o ano que vem, é usar o workflow que hoje a gente tem no MDO, no Corli. Ele aquele workflow, ele assim é um tá um ninho de mafagafo e a gente precisava rever a forma tanto quanto ele tá construída, porque ele tá muito difícil de manutenção, ele tá muito difícil de ser usado, assim, a  
   
 

### 00:14:54

   
**Aurelio Saraiva:** อ Eh,  
**Bel Reis:** maior dor hoje tá sendo workflow, tá? A gente pode até depois chamar uma outra c onde a gente pode te explicar o porquê dessa dor. Eh, acho que aqui não vai, a nossa cal vai até às 4, porque se for até não, mas é porque a gente e aí ia te explicar certinho em detalhes o que acontece, o que ideias assim de como  
**Daniela Borges:** Agora  
**Bel Reis:** poderia ser melhor, sabe? Mas usar hoje workflow que tem no core é é muito complexo.  
**Aurelio Saraiva:** é, tá dividido em dois em duas etapas, né, que é originação e formalização ainda, ainda por cima, né?  
**Bel Reis:** Exato.  
**Aurelio Saraiva:** Uhum.  
**Bel Reis:** E a gente percebe assim, a gente em aute equity, a gente renovou muito o time, né?  
**Aurelio Saraiva:** Угу.  
**Bel Reis:** Se a gente for falar de 16 de, três devs t conhecimento da BU, eh, a nível de legado, assim, em profundidade.  
**Daniela Borges:** Так.  
**Bel Reis:** Então, é um, o meu time, por exemplo, tem de 4 meses de creditas, né? Então, é eh assim, dá para ver claramente a dificuldade que os deves novos têm, sabe, com com para mexer no para manipular, para fazer qualquer tipo de eh manutenção ali.  
   
 

### 00:16:18

   
**Bel Reis:** Então, pro futuro, assim, acho que se hoje eh a gente tivesse uma prancheta, onde eu pudesse preencher, poxa, hoje qual que a tua maior dor que o time de Foundation poderia resolver na raiz. E eu falaria o workflow com certeza.  
**Aurelio Saraiva:** Uhum. Tá legal. É, o problema ali do do auto é que aquele ali não é um workflow, né? E a gente a gente diz que isso ali é o sistema de coreografia, né? É tipo coreografia, ou seja, evento estão sendo emitido em todas as camadas, né? E aí alguém tá escutando esse evento e fazendo alguma ação que a gente não tem clara claro o que tá fazendo, né? E meio que fica um serviço pulando pro outro, né?  
**Bel Reis:** Exato.  
**Aurelio Saraiva:** e fica nesse ponto. Ou seja, eu não tenho workflow, eu não tenho mais uma alguém que decida, olha, eh, esse é o próximo passo, né? Eu tenho eh um evento que eu emito, por exemplo, a documentoscopia, finalizou, eu emito ali algum lugar no meu ecossistema, vai escutar o evento e vai tomar uma decisão que vai talvez mudar algum step em algum lugar, mas ele vai emitir um outro evento, né?  
   
 

### 00:17:24

   
**Aurelio Saraiva:** e vai dizer o seguinte: "Olha, eu finalizei a minha parte aqui, alguém aí tá escutando para saber a próxima o que tem que fazer?"  
**Bel Reis:** Agora É, é, não tem nenhum orquestrador fazendo esse gerenciamento, vamos dizer assim.  
**Aurelio Saraiva:** Então, eh, não temador, né? É um, é uma meio que total coreografia, né?  
**Bel Reis:** É, é total coreografia.  
**Aurelio Saraiva:** Eh, eu eu me aprofundei ali com o time do C Foundation, né? E aí a gente tava analisando, a gente eu vi esse caf que é, né? A orquestração disso aí, né?  
**Bel Reis:** Exato.  
**Aurelio Saraiva:** meio meio denso ali, mas eu diria que é isso é é um problema eh generalizado, tá?  
**Bel Reis:** É, então,  
**Aurelio Saraiva:** Não é só alto, não, tá? Meio que quase todos os produtos estão assim, tá? Tá. A gente tá inclusive tem uma uma frente, tá? Eh, que a gente tá semanal, que a gente tá falando só sobre como é que a gente vai resolver a parte orquestação de fluxo na críticas.  
**Bel Reis:** é isso que eu ia perguntar.  
   
 

### 00:18:20

   
**Bel Reis:** Então, poderia se se tá se poderia ser uma solução plataformizada, então, né?  
**Aurelio Saraiva:** É, a ideia é ser uma solução economizada, muito provavelmente amarrada a Long Application, né?  
**Bel Reis:** Perfecto.  
**Aurelio Saraiva:** Eh, como fonte fonte da verdade ali, né? Eh, não é necessário migrar toda a estrutura para o aplication, né? Né? Mas a gente tá olhando para esse cenário assim, né? Mas não é ainda não é no eu não diria que no curto prazo a gente vai ter uma solução que olha a gente vai substituir, tá? Eu acho que tem muita coisa pra gente discutir e mapear ali ainda, porque um erro que a gente fez no passado de tentar resolver a orquestração foi tratar a orquestração eh todos os tipos de orquestração da mesma forma.  
**Bel Reis:** Ah,  
**Aurelio Saraiva:** Aí a gente misturou orquestração de fluxo, orquestração de decisão, né? E e o outro é é orquestração dentro do próprio serviço para tomar alguma decisãozinha pequeninha.  
**Daniela Borges:** Угуm.  
**Aurelio Saraiva:** Aí a gente queria orquestrar tudo no Camunda.  
**Daniela Borges:** Угу.  
**Aurelio Saraiva:** Aí a gente queria criar um BPM gigante.  
   
 

### 00:19:24

   
**Aurelio Saraiva:** Aí eu queria criar um workflow ali que afetasse lá na plataforma de risco, né? Como que o negócio afetar? Aí meu, virou uma salada que ninguém entendia.  
**Daniela Borges:** M. Угу.  
**Bel Reis:** Não.  
**Aurelio Saraiva:** Então a gente tá tentando delimitar, por exemplo, a a as áreas de atuação, né? Tipo, olha o que que o que que é uma o que que é workflow eh de fluxo de negócio, o que que é o workflow de decisão, tá? Por exemplo, um workflow de de tomada uma decisão de formalização é um workflow de decisão. Para mim poderia ser uma caixa preta.  
**Bel Reis:** Sim. Total.  
**Aurelio Saraiva:** O workflow, assim, workflow de flux, ele é uma caixa preta, ele vai chamar, ele tem um resultado.  
**Bel Reis:** Uhum.  
**Aurelio Saraiva:** Como ele tomou esse resultado? Não me interessa.  
**Daniela Borges:** Угу.  
**Aurelio Saraiva:** Tá lá no work fluxo, né? Então é, a gente tá tentando delimitar essa essas caixinhas aí pra gente não cair no no problema. Beleza? Ó, temos uma solução de outflow. Aí na primeiro momento é a gente mistura tudo ao mesmo tempo aí.  
   
 

### 00:20:20

   
**Aurelio Saraiva:** Aí a gente volta para estar casado novamente, né?  
**Bel Reis:** Sim, é bom que tendo esse esse histórico aí, bom pra gente não errar em coisas que já aconteceram, né? Mas fiquei curiosa que como essa essa solução de eh orquestração plataformizada funcionaria. Mas acho que isso a gente pode continuar essa discussão, Aurélio, porque assim, aí cada BU deveria ter o seu orquestrador que vai usar essa solução ou ele vai orquestrar junto com um orquestrador nosso.  
**Aurelio Saraiva:** Eh, não tem um orquestrador único, tá, na empresa inteira, tá? A ideia é ter uma orquestação única na empresa inteira, porém cada produto tem o seu próprio fluxo, tá? Então cada produto tem sua próprio fluxo, né?  
**Bel Reis:** Entendi.  
**Aurelio Saraiva:** Então, mas a ideia é uma um serviço único, né, de orgção, né? Assim como por exemplo surgiu muito journey aí, né, com camunda, né, seriam alguma coisa centralizada nesse ponto também?  
**Bel Reis:** Então, esse orquestrador eh plataformizado substituir a nossa orquestração de fluxo.  
**Aurelio Saraiva:** Sim, completamente. Sim, sim.  
**Bel Reis:** Tá, entendi.  
**Aurelio Saraiva:** Mas eh, mas assim, mas eu não consigo prometer ainda.  
**Bel Reis:** É isso.  
**Daniela Borges:** que seria o autofim, o seria o auto refinim simulation, como que é?  
**Aurelio Saraiva:** É, oi.  
**Daniela Borges:** O simulation formalization e o seos engag não sal engagement é outra coisa simulation, né?  
**Aurelio Saraiva:** Eh, o formalization e o simulation. É, no caso de auto substituir os dois, né?  
**Daniela Borges:** Tá.  
**Bel Reis:** os dois orquestradores, tá?  
**Daniela Borges:** E o seos engagement lá é carterização, né? Eh, é outra coisa, né?  
**Aurelio Saraiva:** É. carterização. Sim, talvez eh eu não cheguei a me aprofundar, mas talvez a gente substitua, tá?  
**Daniela Borges:** Que também tende a ser substituído pela solução de J tools, né?  
**Aurelio Saraiva:** Toda a parte de caracterização seja substituída por esse componente também.  
**Bel Reis:** Show.  
**Aurelio Saraiva:** Tá bom. Tá. E a gente fala então. Fechou.  
   
 

### A transcrição foi encerrada após 00:22:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 ago. 10, 2026

## **Integração AI Factory x Modernização**

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjA4MTBUMTYwMDAwWiBiZWF0cml6LnNhbmNoZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?usp=drive_web&tab=t.p71aah6ooi7d) 

  
  

### **Resumo**

Reunião definiu diretrizes para a liberação da IA focada na escolha de ofertas e fluxo de autenticação.  
  
**Estratégia e comunicações transacionais**  
A equipe validou a distinção entre comunicações obrigatórias e engajamento. Decidiu-se integrar sinalização ao Customer IO para gerenciar disparos duplicados.  
  
**Release e testes A/B**  
A primeira versão foca na seleção de ofertas com direcionamento para autosserviço. Implementação de teste A/B começará no dia 17 para medir eficácia de conversão.  
  
**Autenticação e governança**  
Desafios com verificação via WhatsApp exigirão um grupo de trabalho focado. A periodicidade das reuniões foi reduzida para uma vez por semana.

  
  

### **Próximas etapas**

  - \[O grupo\] Criar tarefa board: Incluir no board uma tarefa para sinalizar ao Customer IO quando a conversa do cliente entrar ou sair dos fluxos.
  - \[Yasmin Alves\] Criar mensagens teste: Elaborar mensagens para o teste AB comparando o redirecionamento para atendimento da IA com o formato atual. Compartilhar o conteúdo das mensagens com a equipe.
  - \[Renato Zannon\] Criar canal autenticação: Transformar a thread existente em um canal de comunicação dedicado ao grupo de trabalho sobre autenticação via WhatsApp. Adicionar todos os membros pertinentes ao novo canal.
  - \[Beatriz Sanches Da Silva\] Ajustar agendas: Alterar a frequência das reuniões de projeto de duas vezes para uma vez por semana.

  
  

### **Detalhes**

  - **Estratégia de comunicação transacional**: Ronaldo Dias sugere desabilitar a comunicação transacional configurada atualmente para o cliente, pois ela interfere na resposta da IA. Aurelio Saraiva pondera a necessidade de diferenciar comunicações obrigatórias (ex: crédito aprovado) de cadências de engajamento, as quais podem ser interrompidas. Renato Zannon menciona discussões paralelas sobre opt-in e uma tipologia de comunicação, visando permitir ao usuário escolher quais mensagens deseja receber ([00:01:10](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.v8ojpo8b5s5a)).
  - **Integração futura com Customer IO**: Guilherme Dekker aprova a sugestão de enviar um sinal ao Customer IO para decidir, mensagem a mensagem, qual comunicação deve disparar em duplicidade. A equipe concorda em criar uma tarefa no board para implementar esse sinal, permitindo que a decisão de disparo seja tomada no futuro ([00:02:33](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.bxvyxe8yo8w2)).
  - **Escopo e cronograma da primeira release**: A primeira release, focada na escolha da oferta, está prevista para o dia 17 (segunda-feira da próxima semana). Isabella Sakis esclarece que, neste momento, o agente conduzirá a seleção da oferta e responderá dúvidas sobre etapas subsequentes, mas direcionará o cliente para o autoserviço para realizar as ações práticas, como o envio de documentos ([00:04:50](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.jatgae7xxe24)).
  - **Ajustes nas comunicações e CTA**: Yasmin Alves confirma que as mensagens baseadas em autoserviço precisam ser adaptadas para incluir um CTA que direcione o cliente para a IA ([00:02:33](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.bxvyxe8yo8w2)). A equipe decide não interromper as cadências atuais imediatamente, mas planeja modificações para o futuro, mantendo as mensagens transacionais de eventos (ex: análise de crédito) independentes do atendimento pela IA ([00:03:42](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.yujxvf9hlcpa)).
  - **Implementação de teste A/B para atendimento**: Para testar a eficácia do direcionamento para a IA, a equipe concorda em realizar um teste A/B, começando na segunda-feira (dia 17) ([00:11:06](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.rywsyw2jj68h)). Yasmin Alves propõe utilizar templates diferentes: um mantendo o fluxo normal e outro com um quick reply que direciona o cliente para o atendimento via IA. O sucesso será mensurado pela performance das diferentes abordagens na esteira ([00:12:03](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.e1ir4f1zatk0)).
  - **Desafios na autenticação (OTP) via WhatsApp**: Ronaldo Dias levanta a preocupação sobre a etapa de validação de dados (OTP) no fluxo conversacional, dado que a maioria dos usuários não possui o claim de telefone verificado ([00:13:16](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.8v8sbgs12kr8)). Renato Zannon explica que a baixa taxa de claim de telefone ocorre porque o sistema Acision não envia essa informação para a autenticação, afetando usuários vindos da esteira web ([00:14:33](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.131x0hja6w4q)).
  - **Estratégias para autenticação e WhatsApp**: Renato Zannon comenta que a Meta está introduzindo usernames e um CTA nativo para compartilhamento de número de telefone no WhatsApp, o que pode auxiliar na autenticação ([00:19:14](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.bdh5yep4sqg6)). A equipe discute que, como alternativa à falta de claim de telefone, o envio de código via e-mail ou o redirecionamento para fluxos de recuperação de conta são as vias mais viáveis, embora nada esteja definido ([00:20:31](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.bd39ujnwroal)).
  - **Criação de grupo de trabalho para autenticação**: Dada a complexidade do tema de autenticação, Ronaldo Dias e Renato Zannon concordam em centralizar as discussões técnicas e estratégicas em um canal de trabalho específico. O grupo incluirá os participantes da reunião e representantes de produto e design relevantes para garantir a colaboração e previsibilidade na entrega da solução ([00:21:56](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.l5nji1hgxdhh)) ([00:29:11](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.t0qzcdtn1oha)).
  - **Revisão da cadência de reuniões**: Beatriz Sanches Da Silva propõe reduzir a frequência das reuniões de duas vezes por semana para uma, devido aos alinhamentos já estabelecidos. A equipe concorda, contanto que haja atualizações e acompanhamento do progresso do desenvolvimento via Slack durante a semana ([00:30:05](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.njzc9f2uzvf6)).
  - **Resumo final da entrega e monitoramento**: Beatriz Sanches Da Silva sintetiza que o agente para a release do dia 17 focará na escolha da oferta, redirecionando o cliente para a web para autenticação e documentos ([00:32:22](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.bqkabcu6epi9)). Tatiana Nogueira questiona sobre o monitoramento de situações não mapeadas; Beatriz confirma que a base de conhecimento será acompanhada e os prompts ajustados conforme necessário, com a criação de um agente específico para essa nova arquitetura ([00:33:27](https://docs.google.com/document/d/1ljz2htgbU6GFosawIIXeH_DsS3g5rFMoWzjCg__XKJo/edit?ouid=108913238464406425154#heading=h.aw2mf2ia5lla)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=6XNxwUK11zk7t92EH09-DxIROBEBMgUIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** desabilitar a comunicação eh da forma como ela tá transacional hoje. Acho que tem uma pra gente puxar o cliente para ele responder a IA, né? Eu acho que essa a gente precisa modificar. Eh, mas talvez não ter cadência, não sei, não ter da forma como tá configurado hoje no customer. E dali paraa frente eu deixaria o transacional. Aí eu acho que esse ponto passa a ser importante quando a gente for habilitar eh o restante das etapas, que eu sei que é logo na sequência, mas talvez curto prazo eu iria desse jeito, porque não tem nem dependência de um campo a mais, eu acho, pra gente poder ligar. Faz sentido. Ali tá com a mão

**Aurelio Saraiva:** Eh, eh,

**Ronaldo Dias:** levantada.

**Aurelio Saraiva:** só ia comentar é que eh eu não sei se a gente tem que classificar exatamente o que que são as mensagens transracionais, tá? Mas assim, tem mensagem tradoncional que eu preciso mandar independente de do processo, tá? Porque assim, comunicação com o cliente e comunicação de alguma etapa, de algum processo, eu tenho que mandar ini, sabe? Outra coisa é cadência, né, para fazer o cliente voltar pro fluxo que eu tô usando as mensagens transacionais. Essa eu talvez eu tenha que parar, mas por exemplo, se eu vou mandar um uma e-mail de crédito aprovado pro cliente, eu tenho que mandar de qualquer jeito.

  
  

### **00:01:10**

  

**Aurelio Saraiva:** Não é só porque ele ele tá falando com alguém, não deveria mandar o e-mail transacional, sabe? Então, só precisa separar aí o que que a gente tá chamando de transacracional de fato, né? Comunicação que o cliente precisa receber e diversas cadências aí, né, que a gente também tá mandando via transnacional, né?

**Ronaldo Dias:** О.

**Renato Zannon:** Ótimo ponto, Aurélio. Eh, inclusive isso liga para uma outra conversa que tá acontecendo em paralelo, que é a questão do optin op comunicação, né, que a gente não pode, tem, a gente não pode deixar de comunicar o usuário em todos os contextos, né? Por exemplo, uma mensagem de cobrança, a gente provavelmente não vai querer deixar de enviá-lo, mas a gente quer permitir que o usuário faça optout de determinadas comunicações de marketing eventualmente até transacionais. Então tem uma conversa paralela rolando ali com communication pra gente classificar melhor ter uma tipologia mesmo das comunicações e a plataforma de comunicação ter isso claro também como um atributo que a gente envia e acho que liga com esse ponto aqui também.

**Guilherme Dekker:** Então é isso pra gente fechar o assunto e pra questão do ATP. Eh, eu acho que como o Ronaldo bem levantou ali, eh, sabe, a gente pode mandar em duplicidade as duas comunicações, vai ser ruim a experiência, mas acho que para OK.

  
  

### **00:02:33**

  

**Guilherme Dekker:** Pro futuro, eu gostei muito da sua sugestão de, tipo, você ia mandar uma mensagem, a gente deveria mandar essa flag pro customer IO e tomar essa decisão cadência a cadência, mensagem a mensagem do que que dispara em duplicidade, o que que não dispara. Aí resolve o ponto aqui do Aurélio e do Zannon. E eu acho que é isso. Acho que tem ter uma tarefa no board pra gente fazer essa essa mandar esse sinal pro customero, sabe? Que tipo que a conversa entrou ou saiu dos fluxos da sabe?

**Aurelio Saraiva:** M.

**Guilherme Dekker:** E podemos resolver no futuro. Tipo, acho que nada por agora pro backlog da IAS, mas talvez o que tem agora pro backlog da IAS é saber, tipo, se se tá certinha a comunicação lá e tudo mais.

**Yasmin Alves:** É, a minha dúvida era justamente sobre essa questão da comunicação e corte do que a gente sai daqui, porque assim, todas as mensagens elas foram muito baseadas nas mensagens de auto serviço mesmo. E e pelo que eu tô entendendo aqui, elas elas vão precisar mudar para que esse cliente responda e aí a faça o atendimento. É isso, né? Então, ao invés de eu só falar pro cliente seguir pelo alerviço, eu também tenho a possibilidade de ser atendido pela IA.

  
  

### **00:03:42**

  

**Yasmin Alves:** Então é isso,

**Aurelio Saraiva:** M.

**Yasmin Alves:** a gente deveria ter ali um CTA para que fizesse ele responder essa mensagem para cair na IA e a gente começasse a fazer os testes e tudo mais. Seria isso,

**Guilherme Dekker:** É isso aí. Esse é o tido dois que a gente pensou que tinha era isso de você fazer as comunicações,

**Yasmin Alves:** né?

**Guilherme Dekker:** essas que são de lembrar o cliente e parar de acontecer. Mas aí acho que podemos combinar aqui de você não fazer isso agora.

**Yasmin Alves:** Tudo bem? Não, beleza. As cadências então elas vão continuar de toda forma, mas pro futuro aí elas deveriam parar. E aí eu concordo, tá? que as mensagens transacionais de eventos, é, você entrou nesse evento, precisa análise de crédito, documentos e tudo mais, elas devem continuar independente do atendimento ou não, porque elas são faseadas mesmo. O cliente performou o evento, eu envio. Aí se o cliente não continua, eu entendo que aí sim manda as cadências e aí entra a IA. Mas aqui nesse primeiro ponto, então a gente vai atuar só na primeira fase ali de seleção de oferta ou já vai seguindo ali paraa documentação e tudo mais,

**Ronaldo Dias:** Nossa primeira release vai ser só a escolha da oferta, tá?

  
  

### **00:04:50**

  

**Ronaldo Dias:** Eh,

**Yasmin Alves:** tá?

**Ronaldo Dias:** mas acho que e até legal para dividir com você, tá? A gente tá mirando uma data alvo do dia 17. tá? Vou segunda-feira da semana que vem para tentar colocar essa parte no ar. Eh, mas na sequência, uma vez no área, a gente talvez vai ter algum aprendizado, algum ajuste, acho que sempre acontece, mas na sequência, em teoria, a gente já avançaria para pro agente conseguir interagir com com o restante, tá?

**Yasmin Alves:** Boa. Eu tô abrindo aqui a parte da documentação da só para ver qual é a mensagem que a gente pode mudar e enfim. A gente pode conversar agora.

**Ronaldo Dias:** Eh,

**Yasmin Alves:** Deixa eu compartilhar aqui porque aí qualquer coisa eu já mudo entre hoje e amanhã. Eu tava até conversando com o rei que tem um ajuste que a gente vai fazer no no fluxo de biometria e tudo mais de refluxo. Eu já aproveito, já faço todas essas alterações, tá? Eh, Isa, se você quiser falar,

**Isabella Sakis:** Eu só ia complementar também para você,

**Yasmin Alves:** pode passar.

**Isabella Sakis:** Ias, que nesse primeiro momento o agente ele vai fazer a condução da seleção da

**Aurelio Saraiva:** M. Yeah.

**Isabella Sakis:** oferta, mas aí ele também vai tá apto a responder dúvidas sobre as próximas etapas, mas ainda assim vai devolver pro alerviço, pro cliente fazer as ações por lá.

  
  

### **00:06:13**

  

**Isabella Sakis:** Então acredito que as comunicações que vão ser modificadas são mais essas do início da da seleção de oferta. Mas assim, na nossa na atual, né, na antiga, eh, as comunicações estão sendo enviadas e a conversa da IA tá fluindo normalmente, mesmo que tenham essas mensagens no meio de cadência transacional e tal.

**Yasmin Alves:** Aham.

**Isabella Sakis:** M.

**Yasmin Alves:** Então, só para só para você entender, se ele performar ali o evento, a mensagem transacional, que é essa primeira aqui, então assim que ele é aprovado em crédito por de 3 minutos aqui, eu já aviso, já mando essa mensagem aqui e também falo para ele escolher a oferta. A próxima mensagem é só 4 horas, caso ele não tenha respondido, não tenha escolhido a oferta aqui, né? Então não tem aquele step de conclusão. Eh, essa mensagem aqui,

**Aurelio Saraiva:** M.

**Yasmin Alves:** ela precisa ser modificada. Essa primeira

**Ronaldo Dias:** Eu acredito que sim, porque ela, da forma como ela tá, ela tá com o botão que leva pro pra experiência. Acho que aqui o nosso interesse é,

**Yasmin Alves:** Uhum.

**Ronaldo Dias:** eu não sei como é a comunicação na esteira atual, mas eu imagino que deve ser um quick reply ou alguma coisa do tipo, incentivando o usuário a responder.

  
  

### **00:07:24**

  

**Yasmin Alves:** Não,

**Ronaldo Dias:** Não.

**Yasmin Alves:** todos a gente tenta seguir pro alto serviço. A, ela é bem parecida, inclusive aqui. Então, tem o escolher oferta, tem as cadências, mas o que acontece? O cliente ele pode responder a mensagem a qualquer momento, independente se eu se eu incentivo ou não. E a partir do momento em que ele responde, eu entendo que se tiver ele segmentado, ele cai para pro atendimento da IA. O que a gente tinha feito é após três cadências tinha essa divisão da mensagem. Então, se ele tiver pelo atendimento da IA, eu não falo para ele responder nem nada. Eu só falo: "Ah, foi concluída para dar continuidade aqui, tipo, continuar e eu ainda coloco ele na hub. Mas se ele, senão eu faço ele cair no atendimento, que é esse quick de falar com a equipe. E aí ele,

**Ronaldo Dias:** que essa equipe é o agente nesse caso ou é com consultor.

**Yasmin Alves:** na verdade era para ser o consultor. Aí eu não sei como tá mais segmentado, porque tinha segmentação do teste que era que se ele se ele é segmentado com uma IA, ele não deveria cair ali pro consultor. Mas eu acredito que aqui é se ele responder a mensagem, quem atende primeiro é IA, né, Isa?

  
  

### **00:08:40**

  

**Yasmin Alves:** Então, provavelmente eles devem estar caindo todos aqui, tá?

**Ronaldo Dias:** Ah, tá. É porque eu imaginei que a nossa primeira mensagem já tinha um pouco mais essa característica. Eh, não sabia que a gente fazia toda, priorizava a experiência e só no último caso derivava ali para uma opção ou pegava o usuário que

**Yasmin Alves:** Nesse

**Ronaldo Dias:** já tem o hábito de de responder mensagem. É que tem um público, uma parte público que não responde mensagem automática, né? Me coloca um pouco nesse nesse pool de pessoas.

**Yasmin Alves:** é o que a

**Ronaldo Dias:** Pode ser que eu tô ficando velho,

**Yasmin Alves:** gente pode fazer então talvez seja mudar aqui e já mudar essa primeira mensagem porque

**Ronaldo Dias:** Mas

**Yasmin Alves:** ali é do serviço é após três cadências, mas lembrando que a qualquer momento esse cliente pode responder. Se ele responder um oi, provavelmente ele cai ali no atendimento da IA antes de ser filtrado pro consultor, né? Então, então aqui a gente pode mudar caso vocês queiram fazer um teste bem mais rápido, né? Então, a a partir da primeira cadência que eu já posso alterar fazendo um quickle play ao invés de colocar ele dentro da

**Guilherme Dekker:** É, concordo. Só muda o CTA final,

**Yasmin Alves:** hubo.

**Guilherme Dekker:** acho que ou da primeira mensagem ou de todas as mensagens, possibilitando as duas coisas, talvez, se quiser.

  
  

### **00:09:53**

  

**Ronaldo Dias:** Dá para ter um reply e um c action no mesma. Ah,

**Yasmin Alves:** Eu não coloco dois calltions ou dois quick reply.

**Guilherme Dekker:** Eh,

**Ronaldo Dias:** entendi.

**Yasmin Alves:** Infelizmente não consigo ter um e outro.

**Ronaldo Dias:** Dá para botar o link também, né? Acho que não é

**Yasmin Alves:** Dá para botar o link,

**Ronaldo Dias:** o

**Yasmin Alves:** provavelmente c a diminui ali a conversão, né, dos cliques do link, mas dá para colocar que,

**Ronaldo Dias:** Aham.

**Yasmin Alves:** tipo, se você tiver escolher a oferta no nosso site, dois pontos, o link eh com o reduzido,

**Ronaldo Dias:** cortado, alguma coisa assim,

**Yasmin Alves:** cortado, isso. E aqui ou dúvidas falar com falar com a equipe,

**Ronaldo Dias:** né?

**Yasmin Alves:** acho que pode funcionar o clique ply porque se ele clicar falar com a equipe cai no atendimento da IA. Aqui a gente consegue ou fazer com que esse cliente siga no al serviço ou ele responder para EA. Eu acho que pra questão de teste, talvez essa mudar esse primeira mensagem aqui seja mais rápido do que esperar ele receber e mudar nessa cadência, sabe?

**Ronaldo Dias:** É, aí eu deixo mais com aqui. Eu gostei mais dessa segunda sugestão, mas aqui acho que quem manda mais Decker,

**Yasmin Alves:** Че?

**Ronaldo Dias:** Tati, Isa.

  
  

### **00:11:06**

  

**Ronaldo Dias:** Beatriz, que que vocês acham e a opinião de vocês aí? Tá, acho que a jornada

**Guilherme Dekker:** é dona do do produto de auto equity aí,

**Yasmin Alves:** Fecha

**Guilherme Dekker:** mas para mim eu testaria minha opinião, tá? Faz um C, pode ser até um CTO action direto para falar com consultor ou falar com o atendente,

**Ronaldo Dias:** Eh,

**Guilherme Dekker:** não precisa falar que é IA, tá? Isso é importante, inclusive. E testa B, é o que eu faria, tá?

**Yasmin Alves:** B.

**Guilherme Dekker:** É,

**Yasmin Alves:** 50% do

**Guilherme Dekker:** acompanhei por um tempo e aí se você vê que tá dando bom,

**Yasmin Alves:** de

**Guilherme Dekker:** você vira tudo pro pro 100%.

**Ronaldo Dias:** é fácil fazer teste AB,

**Tatiana Nogueira:** Vai ter volume para no topo.

**Ronaldo Dias:** né?

**Tatiana Nogueira:** Vai ter volume,

**Ronaldo Dias:** Ele tem no topo até que a gente tem,

**Yasmin Alves:** Beleza.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** quanto mais vai avançando que vai ficando mais complexo,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** né? Porque aqui essa etapa filtra muito já pra gente

**Tatiana Nogueira:** é. O teste é mais seguro, então.

**Ronaldo Dias:** hoje.

**Yasmin Alves:** É fácil, Ronaldo, né? É só colocar um delayzinho a mais ali e 50% o público recebe uma mensagem, 50% recebe outra.

  
  

### **00:12:03**

  

**Ronaldo Dias:** B.

**Yasmin Alves:** Dá pra gente fazer assim.

**Ronaldo Dias:** Aí depois só tem que ver como que a gente mede quem recebeu uma, quem recebeu a outra para ver como se comportou.

**Guilherme Dekker:** pegar pela tabela de conteúdos da mensagem,

**Yasmin Alves:** Eh,

**Guilherme Dekker:** é o jeito mais seguro.

**Yasmin Alves:** a gente tem pelos templates também, eu posso cadastrar um elegível para IA e o outro normal. Assim,

**Ronaldo Dias:** Tá.

**Yasmin Alves:** a gente conseguear a partir da DA.

**Ronaldo Dias:** É só pra gente conseguir medir, né?

**Yasmin Alves:** Acho que dá sim, tá Ronaldo? Tipo, se a gente ligar o teste quarta-feira,

**Ronaldo Dias:** Boa.

**Yasmin Alves:** não sei, é segunda-feira que vocês estãoando, né? Se a gente ligar o teste segunda-feira, a gente coloca, ó,

**Ronaldo Dias:** Segunda.

**Yasmin Alves:** esse template aqui é o que vai continuar com a hub normal, eh, e o outro com o quick reply ali pro pra IA. E aí a gente consegue pegar todo mundo que recebeu esse template a partir do dia 17 e aí ver como performou ali na esteira.

**Ronaldo Dias:** Boa.

**Yasmin Alves:** fechado.

**Ronaldo Dias:** Eu acho que

**Yasmin Alves:** Então,

**Ronaldo Dias:** sim.

**Yasmin Alves:** beleza. To do a gente fica aqui. Eu vou fazer as mensagens do teste AB, posso compartilhar ali com vocês.

  
  

### **00:13:16**

  

**Yasmin Alves:** Um, enviando pro atendimento da IA, né, sem falar que é IA, então se seria ali se tiver dúvidas falar com a equipe ou falar com o atendente e outra mensagem como tá agora paraa segunda-feira. É isso, né? E a gente faz esse teste a B.

**Ronaldo Dias:** Eh, eu não se eu te coloquei, mas senão já te coloco também. Eh, e as para você ficar no nosso canal aí, qualquer coisa dá para centralizar a comunicação lá, tá boa?

**Yasmin Alves:** Perfeito.

**Ronaldo Dias:** Gente, aproveitar os 30 minutos finais aqui, eu acho que a gente talvez não feche o tema porque o tema é complexo, que é a questão do ATP e aí a gente aproveita aqui que o o Z não conseguiu participar com a gente. Pode ser? Então, contexto aqui para todo mundo ficar na mesma página, né? Hoje na jornada do Novo Auto Act, logo depois da escolha da proposta, a gente tem a etapa de OTP, né? Na prática, a gente tá pedindo o OTP validando o e-mail da pessoa e para quem tem o clan do telefone, a gente pede do telefone também, tá? Só que é uma minoria de usuários que tem o claim do telefone, tá? A grande maioria só tem claim de e-mail e a gente tá validando hoje com base nos cla que estão lá em Atentication, tá?

  
  

### **00:14:33**

  

**Ronaldo Dias:** Eh, o ponto que a gente ficou pensando aqui é como que a gente lidaria com esse step, né, de de validação de dados. num fluxo conversacional no WhatsApp ali, né, no chat. Eh, opa, aquela hora não adiantou.

**Renato Zannon:** Perdão, mandei,

**Ronaldo Dias:** Eu não sei no que falar para não cortar o fluxo,

**Renato Zannon:** mandei no chat deix Então vamos ter eh

**Ronaldo Dias:** mas sou curioso.

**Renato Zannon:** perdão, não,

**Ronaldo Dias:** Ai,

**Renato Zannon:** agora que eu já interrompi, acho que eu eu comento.

**Ronaldo Dias:** manda

**Renato Zannon:** Eh, não é que a gente tem descobriu recentemente eh a causa desse share baixo de

**Ronaldo Dias:** aí.

**Renato Zannon:** telefone, essencialmente porque Acision não manda, tá? Então,

**Ronaldo Dias:** Hum.

**Renato Zannon:** por mais que aquisiam receba o telefone, aquisiam hoje não manda pra parte de autenticação. Então, todo mundo que entra pela esteira de auto de home, pela web, hoje não tem clã de

**Ronaldo Dias:** Então,

**Renato Zannon:** telefone.

**Ronaldo Dias:** muito provavelmente esse público que a gente tem aqui ou é um público mais antigo que deve ter os dois clãs ou porque entrou por algum outro fluxo que não foi ali o principal de acquisition,

**Renato Zannon:** É,

**Ronaldo Dias:** sei lá, B2B,

**Renato Zannon:** o entrou é fez um pedido benefí também passa por requisito.

  
  

### **00:15:35**

  

**Ronaldo Dias:** não sei, app, não sei.

**Renato Zannon:** É, mas eh entrou num produto de benefícios,

**Ronaldo Dias:** Tá,

**Renato Zannon:** por exemplo, que inclui ou logou no app.

**Ronaldo Dias:** tá.

**Guilherme Dekker:** Quando vocês falam fazer o claim, quando o usuário entra, um usuário novo entra, a gente quer se certificar que esse essa pessoa que entrou possui mesmo aqueles e-mails, tipo, ela tem posse, tem poder daquele e-mail e daquele telefone que ela informou aí que é

**Ronaldo Dias:** Isso é o A OTP que valida.

**Renato Zannon:** Exato.

**Guilherme Dekker:** o

**Renato Zannon:** Exato. É, e mais que uma prova de posse,

**Guilherme Dekker:** tá

**Renato Zannon:** que também serve para isso, mas valida que existe,

**Ronaldo Dias:** Isso.

**Renato Zannon:** né?

**Guilherme Dekker:** aqui.

**Renato Zannon:** Porque é uma uma dor recorrente, inclusive é erro de gitação ou colocar um e-mail falso qualquer, enfim.

**Guilherme Dekker:** E a gente faz algum tipo de bate com CPF, esse tipo de coisa. Eu consigo lá no agora fazer um lead Renato Zanon e botar o meu CPF com o meu e-mail, com o meu telefone.

**Renato Zannon:** Se acreditas nunca viu Renato Zanon. Sim. Se acredita já viu o Renato Zanon? Sim, Renato Zão já tem uma conta. Não.

  
  

### **00:16:47**

  

**Ronaldo Dias:** E no fim da esteira, Decker, a gente também faz um check de dados hot. Então, vamos dizer que mesmo que o Zanon não tivesse nenhum vínculo você fizesse essa criação. Lá no final da esteira a gente olha se a gente tem nos birôs, né, o vínculo desse meio que você forneceu pra gente com o CPR informado. Se não tiver, cai para uma análise manual. Aí eu não sei qual o critério como um todo que eles olham para isso, mas dá um grayzone lá na política de contratos, tá? a gente verifica se dá derrote. Obviamente não é 100% seguro, dá para esquentar birô e tornar esse meio que você tá criando hot. Não é perfeito, mas tenta me chegar um pouco desse problema, tá? E aí eu eu fiquei pensando aqui em caminhos, né? O do telefone talvez poderia ser até um pouco mais óbvio, porque se a pessoa tá falando comigo pelo WhatsApp, eu não sei se mudou agora com aquela questão que tem o usuário do WhatsApp, né? Não precisa ser mais o telefone, não sei como tá exatamente isso agora. Eh, em teoria, a pessoa teria posse do número de telefone que ela forneceu pra gente, né? Se o número que ela tá falando é o mesmo que ela forneceu pra gente, meio que o o acesso, o controle desse dado e a validação desse dado eu acho que estaria OK.

  
  

### **00:17:58**

  

**Aurelio Saraiva:** M.

**Ronaldo Dias:** Agora, o e-mail é que talvez seja o ponto mais complexo, né? Eu acho que talvez ou a gente insenta, sei lá, de alguma forma, ou eu não veria outro caminho que não seja tentar emular um pouco do que a gente tem na tela da experiência pelo agente ali, né, de falar: "Ó, mandei um token no seu e-mail". Eh, você pode digitar aqui o código que você recebeu e a gente validar, sabe? Não vejo um caminho talvez tão diferente desse, mas não sei se vocês já pensaram em algo ou já usaram algo diferente.

**Renato Zannon:** Pô, acho que antes de de entrar nas respostas, acho que vale comentar assim: essa discussão que a gente tá tendo é uma discussão sobre alterfil para para para separar as coisas, é uma discussão sobre autenticação. Eh, a gente precisa que o usuário esteja autenticado para fazer determinadas modificações. E o jeito que a gente faz isso hoje é viap, mas é só para separar, porque a gente pode, inclusive encontrar meios alternativos de autenticar o usuário que não v o TP. Eh, e outro comentário, eh, essa exata discussão está acontecendo em Ultra E Factory, eh, no momento, eh, justamente porque essa mesma dor bateu lá, tá? um que tava puxando essa essa discussão, inclusive e junto com o time de comunicação.

  
  

### **00:19:14**

  

**Renato Zannon:** Eh, e aqui eu entrar justamente nisso. Eh, tem por alguns motivos, eu já tava puxando com o time de comunicação essa discussão sobre validação de telefone em grande parte por conta da mudança dos usernames, né, só para todo mundo tá tá a parar. Eh, a meta tá introduzindo essa funcionalidade de usernames no WhatsApp. Eh, que é em resumo da história, você poder entrar em contato tanto com pessoas, aliás, pessoas poderem entrar em contato com você e você poder entrar em contato com a empresa sem compartilhar o seu telefone, né, via WhatsApp. Eh, então já tá tendo toda uma mudança, tem umas breaking changes na TI da meta, enfim, tem toda uma loucura lá que o time de Comunication correr atrás, eh, por conta disso, isso influencia diretamente essa estratégia de autenticação, certo? A gente tem implicitamente alguns fluxos dentro de comunicação hoje que contam com esse telefone, então a gente já vai ter que mudar isso. Anyway, eh, mas a boa notícia é que o próprio WhatsApp tá introduzindo uma funcionalidade que é um CTA nativo do WhatsApp, eh, para quando você tá falando com uma empresa, quando a empresa solicita que você compartilhe o seu número com ela. Então, vai ter um clique lá para você falar: "Olha, quero sim compartilhar".

  
  

### **00:20:31**

  

**Renato Zannon:** E aí a gente só vai ter que ajustar nossos nossos bots para garantir que a gente vai ter isso no nesses cenários que a gente precisa saber quem é o usuário, que acho que é vasto da maioria deles. Eh, então assim, eu não tenho uma resposta fechada ainda, tá? Sobre como como isso vai acontecer, mas o que eu posso colocar de premissa é a gente vai precisar de um jeito padrão de se autenticar no WhatsApp que vai necessariamente passar pelo telefone, tá? Okay. Isso é o o mais nativo para usuários que não tem claim de telefone associado no telefone no na conta, que são essa maioria que entrou por autoect home, a gente vai precisar de jogar ele pro e-mail porque senão eu não consigo verificar que aquela que aquele número de WhatsApp que tá entrando em contato comigo é de fato a pessoa que é a dona da conta nem do Acreditas, né? ou a gente envia o e-mail para pro e-mail registrado ou então a gente joga ele pro fluxo de account recovery, que aí envolve o eco da creditas. Enfim, acho que é uma disrupção maior. Eh, provavelmente vai ser algo via email, tá? E a gente vai ter que linkar isso de alguma forma com aquela conversa do WhatsApp. Então, por exemplo, eu te envio um código pelo telefone, você pelo e-mail, você responde o bote falando isso, ou então você recebe um e-mail que você clica um link e aí isso meio que torna aquela conversa como segura a partir dali,

  
  

### **00:21:56**

  

**Renato Zannon:** porque você vai ter se autenticado, tá? Tem bastante formas ainda diferentes. Acho que dá para perceber, não tem nada muito fechado, mas vocês não são os primeiros a abater esse problema. Boa notícia. uma notícia que a solução ainda não tá entend

**Ronaldo Dias:** E Zanão, você comentou que tem um outro fórum que até tá de communication e uma outra área de I Factory que já tá sendo tá tá já tá discutindo esse assunto. Será que não vale a pena no barra? Não faz sentido a gente juntar porque até para colaborar junto, né? Acho que a gente tá interessado aqui no assunto e eventualmente pode até apoiar de alguma forma para fazer acontecer, tá? Eh, não sei se você consegue nos adicionar nessas discussões, se é uma discussão que tá recorrente. Ah,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** o Henrique é o Hideki. Ah,

**Aurelio Saraiva:** é só eu ia comentar porque na verdade não é,

**Ronaldo Dias:** tá.

**Aurelio Saraiva:** acho que não é duas frentees não, tá?

**Ronaldo Dias:** Eu vi,

**Aurelio Saraiva:** É a mesma frente ainda, tá?

**Renato Zannon:** Ah,

**Aurelio Saraiva:** É currículo tá aqui.

**Renato Zannon:** mes perdão,

**Ronaldo Dias:** eu vi o Zão falando Henrique.

  
  

### **00:22:49**

  

**Renato Zannon:** gente.

**Ronaldo Dias:** Eu falei:

**Aurelio Saraiva:** É.

**Ronaldo Dias:** "Talvez algum Henrique, eu não conheço".

**Renato Zannon:** Perdão, eu, eu que eu não vi o Henrique aqui. Assum que era outra confesso que eu perdido em quem tá tá em qual?

**Ronaldo Dias:** Boa.

**Renato Zannon:** Yeah.

**Guilherme Dekker:** Mas, ô Ronaldo, eu acho que independente,

**Ronaldo Dias:** Да.

**Guilherme Dekker:** esse ponto do Ronaldo é muito bom assim, tipo, qual é o qual é o nosso mecanismo aqui de trabalho que a gente vai usar para resolver esse ponto, tipo, sei lá, esse tema tá priorizado nos nos teus nos times que você influencia ou você não, tipo, ah, acho que é isso, só que, tipo, é legal o ponto do Ronaldo, sabe como como vocês querem trabalhar juntos nisso assim. Acho que é, a gente não precisa resolver o problema agora em 20 minutos, mas tipo, vamos só tipo combinar o jogo de como resolver, sabe?

**Renato Zannon:** Boa. Tem tinha rolado de forma mais indireta, vi algumas tres no Slack, tá? Eh, talvez agora tendo noção da prioridade disso para vocês, a gente dá uma dá um bumpzinho aqui. Eh, em parte tá um pouco mais no background por conta de prioridades de communication que também vai ter

**Ronaldo Dias:** ou

  
  

### **00:23:49**

  

**Renato Zannon:** que ser envolvido aqui. Eh, mas talvez a gente consiga juntar as forças aqui para dar um para dar um gás nisso. De todo jeito, a gente tem que funcionar. Yeah. finalizar o design primeiro, tá? Então eu acho que dá essa visão de us cases, acho que essa essa informação também da vasta maioria dos usuários não ter pelo menos de alto, né, não ter o telefone influencia também nas soluções possíveis que a gente pode pensar aqui, né? a gente necessariamente vai ter que ter um fallu que tá eh que não tem cliente de telefone ainda. Então, talvez ajudar a pensar em alguns usases, ajudar a visualizar que tipo de ação que esse usuário que tá entrando em contato via eh via WhatsApp, ele vai precisar fazer dando acreditos. Isso aí já ajuda a dar uma funilada no design, tá? E aí o Henrique já tá envolvido nas questões mais técnicas também.

**Guilherme Dekker:** Tem algum designer ou PM lá do lado de communication ou não sei, do lado de authentication?

**Renato Zannon:** É, do lado de do de autenticação, não. Eh, do lado de communication, sim. Mas eu não sei se tá todo o time envolvido. Eu acho que foi mais o Tom que que participou da conversa. Não.

  
  

### **00:25:00**

  

**Guilherme Dekker:** A gente mapeou aqui alguns algumas jornadas para justamente pensar nesse problema. Eu acho que a gente pode só eleger um grupo, um grupinho de trabalho. Eu sei que é chato trabalhar assim que, mas só pra gente discutir mesmo.

**Ronaldo Dias:** É, acho que é importante a gente manter avançando o tema, até porque assim, Zão, dividindo com você, a estratégia que a gente pegou de pateamento de entregas, né, para essa primeira que a gente tá indo, essa questão do OTP, eh, generalizando OTP autentic aqui, ela acaba travando. Seria bacana já ter autenticação, né? Porque na experiência da web ele já estar ali logado, mas a gente tentando trazer uma certa equivalência entre a jornada que ele teria na web e a jornada no WhatsApp, eh, a gente só pede o ATP depois da escolha da proposta, né? Então, a gente vai colocar a escolha da proposta agora no ar. Dali paraa frente já começa muito envio de documentos, algumas outras informações que são mais acho que até delicadas ali. Então acho que num cenário ideal pra gente evoluir, muito provavelmente a gente vai esbarrar muito forte nessa questão. Então por isso que ela passa a ganhar um peso maior pra gente ou eu não sei como que tá sendo enfrentada essa questão em seguros, por exemplo.

  
  

### **00:26:11**

  

**Ronaldo Dias:** Eh, você tem contexto lá, Decker, porque lá eles já estão mais avançados, mas eu não sei se lá tão tratando de alguma forma essa parte de autenticação. É que é his de catelió de seguros, então eu tenho pouco

**Guilherme Dekker:** Não sei,

**Ronaldo Dias:** contato.

**Guilherme Dekker:** cara. Eu não sei se eles estão mais avançados.

**Aurelio Saraiva:** É,

**Guilherme Dekker:** Tá.

**Aurelio Saraiva:** é que lá lá não tem autenticação, tá?

**Ronaldo Dias:** Ah,

**Aurelio Saraiva:** Não tem esse não,

**Ronaldo Dias:** lá é tudo deslogado, né?

**Aurelio Saraiva:** não é não tem nada logado lá,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** né? É que é seguro, né? Então a pessoa não tá fazendo pagamento,

**Ronaldo Dias:** é.

**Aurelio Saraiva:** não tá compartilhando, d a gente não tá devolvendo dados, né? A pessoa na verdade tá devolvendo um monte de dados pra gente e emite uma pólice pela seguradora que faz todo KC e outras coisas nem fica dentro da gente com a gente, né?

**Ronaldo Dias:** É, é.

**Aurelio Saraiva:** É um pouco diferente fluxo lá.

**Ronaldo Dias:** É, então não é um baseline legal aqui pra gente. É, eu tava pensando só para ver se algum paralelo, alguma coisa que a gente pudesse aproveitar já, mas até eu sei que lá a estrutura de comunicação é diferente também, né?

  
  

### **00:27:00**

  

**Ronaldo Dias:** Eles não estão necessariamente no na mesma estrutura que o Hermes e eles que a gente tá.

**Renato Zannon:** É, o parelo mais próximo acho que seria a parte de CX,

**Ronaldo Dias:** É.

**Renato Zannon:** mas honestamente eu acho que não é um bom benchmark pra gente se basear, tá? Porque as operações são um pouco sensíveis.

**Ronaldo Dias:** Aham.

**Renato Zannon:** Primeiro e segundo a gente já sabe que tem alguns gaps ali que permitem acesso indevido, tá? Então depende muito de validação humana. Então, enfim, acho que a gente tem que ir para um outro patamar aqui.

**Ronaldo Dias:** caminho mais automático, né? Então, boa, gente. Putz, acho que aqui a gente não tem nenhum output, mas eh Zano, acho que o ponto que a gente precisaria com você aqui entender, ver se você consegue fazer uma ponte pra gente, eh, talvez começar a ter mais, eh, botar o assunto com mais com mais ênfase aí nas áreas, né? E é pra gente começar a ter um pouco de previsibilidade de quando que a gente pode contar com com alguma solução, tá? Eh, por enquanto que eu nem comentei, por enquanto não é um blocker, mas talvez quando a gente começar a implementar o restante, eu não sei se a gente vai querer assumir o risco de aceitar envio de documento sem ter uma etapa dessa de autenticação no WhatsApp.

  
  

### **00:28:10**

  

**Ronaldo Dias:** Eh, na esteira nova, né? Na ex antiga já tá rolando, isso já acontece 100, mas na nova a gente tá tentando nascer mais direitinho, então não sei se a gente toparia seguir 100. Aí passa a ter um peso maior aqui pra gente ter alguma alguma alternativa,

**Renato Zannon:** Perfeito. É, acho que a gente vai ter que experimentar aqui,

**Ronaldo Dias:** tá?

**Renato Zannon:** tá? Eh, porque esse processo de autenticar o usuário no WhatsApp não tem muitas escolhas muito eh certas,

**Ronaldo Dias:** É.

**Renato Zannon:** principalmente quando a gente não pode contar com telefone. Então, a gente vai ter que experimentar um pouco inclusive do ponto de vista de de o ex do usuário mesmo, conta a fricção que a gente tá tocando colocar, enfim.

**Ronaldo Dias:** Boa. Então acho que é isso. Ah,

**Renato Zannon:** Eu

**Aurelio Saraiva:** Eu

**Ronaldo Dias:** não você conseguir então depois um que acho que você já tá no nosso canal lá que acho que até ali que você tá conversando com o Hideki, né,

**Renato Zannon:** nem lembro em qual canal que eu tava falando com ele,

**Ronaldo Dias:** que é o E Factory.

**Renato Zannon:** mas eu vou chegar aqui. Qual coisa te peço para mim colocar?

**Ronaldo Dias:** Tá, tá um grupo

  
  

### **00:29:11**

  

**Aurelio Saraiva:** acho que é uma é um um grupo paralelo, tá? Eu acho que a gente não criou uma. É,

**Ronaldo Dias:** menor,

**Aurelio Saraiva:** eu vou achar ele aqui. Transform ele no canal aqui.

**Ronaldo Dias:** tá? Então, vira um canal do grupo de trabalho específico de autenticação via via WhatsApp, tá? Apesar do tema ser necessário para cá, acho que a gente pode discutir até no fórum mais fechadinho ali.

**Guilherme Dekker:** Ok.

**Ronaldo Dias:** Belê,

**Renato Zannon:** É uma DN. Eu achei aqui. Já transformo ela no canal e coloco.

**Ronaldo Dias:** boa.

**Renato Zannon:** Quem que eu coloco lá?

**Ronaldo Dias:** Acho que eu, Marcelinho, Aurélio, acho que Decker,

**Guilherme Dekker:** Eu me coloca,

**Ronaldo Dias:** não sei quem mais.

**Guilherme Dekker:** por favor.

**Ronaldo Dias:** Aí vocês vão daqui a pouco,

**Guilherme Dekker:** Eu quero quero adaptar.

**Renato Zannon:** Eu

**Ronaldo Dias:** tá todo mundo que tá aqui nesse daí. Acho que era melhor.

**Guilherme Dekker:** Eu acho que pode estar eu.

**Ronaldo Dias:** Vira outro

**Guilherme Dekker:** Eu acho que pode estar Tati, acho que pode estar Rafa e acho que pode ter representantes de produto e design de outras áreas também, tá? Acho a Bia também, por favor, coloca ela aqui.

  
  

### **00:30:05**

  

**Ronaldo Dias:** É,

**Beatriz Sanches Da Silva:** É, coloca aí, por favor.

**Renato Zannon:** vou te colocar de você decide quem que você coloca,

**Ronaldo Dias:** é

**Renato Zannon:** senão eu vou esquecer alguém.

**Ronaldo Dias:** melhor.

**Renato Zannon:** Aí alguém vai ficar chateado.

**Aurelio Saraiva:** Então é melhor que fique chateado com o deck.

**Ronaldo Dias:** Boa estratégia.

**Guilherme Dekker:** passando a responsabilidade.

**Ronaldo Dias:** Ah.

**Beatriz Sanches Da Silva:** Boa. Eh, eu acho que os dois pontos de hoje a gente já conseguiu endereçar, ter uma visão. E aí, Ronaldo, eu tinha te mandado no privado se a gente podia diminuir a recorrência.

**Ronaldo Dias:** Eu

**Beatriz Sanches Da Silva:** E aí eu queria saber, dado a reunião que a gente teve hoje, você acha que vale a gente continuar com duas reuniões na semana ou a gente pode fazer a reunião uma vez por semana?

**Ronaldo Dias:** acho que dado que a gente vai tratar esse tema da de autenticação num grupo apartado, eu não vejo hoje paustas paraa quarta. Eh, a única coisa que eu pediria é vocês durante a semana se vocês puderem dar um FUP pra gente de como tá sendo o andamento do desenvolvimento, tá? Que aí acho que ele, putz, é uma reunião que pode ser um slack, né? Se vocês podem falar, putz, estamos indo bem, tá tudo firme para dar tudo do dia 17, acho que é perfeito.

  
  

### **00:31:20**

  

**Ronaldo Dias:** É mais, é mais esses feeling durante a semana que eu talvez sentiria falta, mas deixa a Tati dar a visão dela aí também.

**Beatriz Sanches Da Silva:** Beleza.

**Tatiana Nogueira:** É, não. Eh, se for suficiente por mensagem, tá bom. É porque eu voltei de férias hoje, então eu tô sem visibilidade de tipo o que que tá sendo feito para subir na segunda, né? Eh, tá tudo bem, tá tudo alinhado, tá tudo redondinho, precisa validar algum ponto, né? Acho que é, se não tiver claro isso para todo o grupo, daí eu manteria a quarta, mas se tiver tranquilo aqui para todo mundo, eu me atualizo depois com alguém.

**Beatriz Sanches Da Silva:** Boa. Tá, tá claro. Tá? O basicamente resumo em um tweet aqui. Em vez de fazer toda a mudança do agente para ele lidar com todas as fases, a gente vai começar faseado. Então o agente ele vai lidar só com a parte da oferta. Dado o aceite do cliente, ele direciona pro pra experiência da web. Então incluir fazer autenticação, incluir documento, todas as questões vai continuar na na web.

  
  

### **00:32:22**

  

**Beatriz Sanches Da Silva:** E aí a diferença é que também o WhatsApp vai ficar ativo lá se o cliente tiver alguma dúvida. Então, ah, posso mandar o comprovante de residência no nome da minha mãe? Ele vai est apto para responder esse tipo de informação. Mas o upload do documento continua sendo na experiência web, então ele sempre vai direcionar pro web, tipo, volta lá, tá? Então, basicamente para entregar dia 17 é isso, é o agente, a estrutura do agente pronto para, beleza, chegou a conversa até ele, ele consegue lidar e direcionar pro pro web.

**Tatiana Nogueira:** Bom, que acho que Então,

**Ronaldo Dias:** M.

**Tatiana Nogueira:** maiores gargalas do momento que a gente vê, né, essa questão de escolher a oferta e poder ter alguma dúvida ali para evoluir, tá? Eh, só uma dúvida, esse cenário que você colocou ali, por exemplo, dele, vai lá, posso mandar o documento, não sei que lá e aí vocês respondem, mas direciona para mandar no site. Vocês adaptaram prompto. Então,

**Beatriz Sanches Da Silva:** Exato. Estamos trabalhando aí para

**Tatiana Nogueira:** com certeza vai ter algum cenário que a gente não mapeou,

**Beatriz Sanches Da Silva:** isso,

  
  

### **00:33:27**

  

**Tatiana Nogueira:** né? E aí vai ter que ir ajustando aí. Eu não sei se se a gente consegue atorar isso. Tem algum algum monitoramento do lado de vocês?

**Beatriz Sanches Da Silva:** no sentido de tipo, ah, eh, que dá um exemplo,

**Tatiana Nogueira:** Ou a gente não soube responder?

**Beatriz Sanches Da Silva:** ah,

**Tatiana Nogueira:** Eh,

**Beatriz Sanches Da Silva:** sim, a gente acompanha,

**Tatiana Nogueira:** eu tenho que ajustar o prompt, né? Tá bom.

**Beatriz Sanches Da Silva:** a gente acompanha as conversas aqui e aí o que de fato tá fora,

**Tatiana Nogueira:** Beleza.

**Beatriz Sanches Da Silva:** a inclui, mas hoje a gente já tem uma base de conhecimento um pouquinho grande assim sobre o que acreditas,

**Tatiana Nogueira:** Uhum.

**Beatriz Sanches Da Silva:** produto e o que pode fazer ou deixar de fazer, mas ela tá em constante

**Tatiana Nogueira:** Ah, tá. Não, eu fico mais preocupada nesse direcionamento, porque assim, o agente de vocês hoje,

**Beatriz Sanches Da Silva:** atualização.

**Tatiana Nogueira:** até onde eu sei, ele tá preparado para fazer ponta a ponta, né? Então, ao invés dele seguir lá fazendo ponta a ponta, ele ir sempre direcionando pro site nas situações que existirem. M.

  
  

### **00:34:17**

  

**Beatriz Sanches Da Silva:** O que a gente vai fazer basicamente é criar um outro agente só para lidar com a nova arquitetura. Então ele vai ter um pront específico para lidar com isso. E aí esse problema de alucinação reduz um pouco.

**Tatiana Nogueira:** Tá bom.

**Beatriz Sanches Da Silva:** Gente,

**Tatiana Nogueira:** Yeah.

**Beatriz Sanches Da Silva:** gente, até tá brincando que a antiga é a Ana e a nova é Antonela. Aí Antonela vai lidar com que é a Ana Moderna, vai lidar com a modernização. Bom, combinado.

**Tatiana Nogueira:** fecha. Então, acho que uma vez por semana é suficiente.

**Ronaldo Dias:** Boa.

**Beatriz Sanches Da Silva:** Então,

**Ronaldo Dias:** Tá.

**Beatriz Sanches Da Silva:** fechou. Então, vou ajustar as agendas aqui. Muito obrigada, pessoal.

**Ronaldo Dias:** Valeu, Táa. Quer posso roubar os últimos minutinhos? 8 minutos seu antes da próxima.

**Guilherme Dekker:** Tchau.

**Tatiana Nogueira:** Ih,

**Yasmin Alves:** Obrigada, gente.

**Renato Zannon:** Cadê, gente?

**Ronaldo Dias:** Valeu,

**Isabella Sakis:** Tá.

**Tatiana Nogueira:** valeu.

**Ronaldo Dias:** galera.

**Tatiana Nogueira:** Vou tirar a anotação. Pera aí. E do Fathom não vou conseg. Ah, tem que expulsar o Feton.

**Ronaldo Dias:** Boa. Senão nós abre um novo aqui se tiver difícil.

**Tatiana Nogueira:** Eu tô tirando aqui. Pronto.

**Ronaldo Dias:** Boa.

**Tatiana Nogueira:** Pera aí. Ela só não foi do de

**Ronaldo Dias:** Valeu.

**Tatiana Nogueira:** ainda. Demói não para. Bom,

**Ronaldo Dias:** Stop.

**Tatiana Nogueira:** se não tiver problema a gravar,

**Ronaldo Dias:** Take puts.

**Tatiana Nogueira:** manda bala.

  
  

### **A transcrição foi encerrada após 00:35:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
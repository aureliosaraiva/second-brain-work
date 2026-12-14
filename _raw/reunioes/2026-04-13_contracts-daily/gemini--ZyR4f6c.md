# ð Observações  

 abr. 13, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MTNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?usp=drive_web&tab=t.g5m5pmlty4zx) 

  
  

### Resumo

Reunião de acompanhamento técnica com poucos participantes debateu a funcionalidade da Dead-Letter Queue (DLQ) para processamento de erros e verificação de mensagens na fila de contratos.  
  
**Discussão de Presença na Reunião**  
A reunião começou com a constatação da ausência de vários participantes confirmados, limitando a discussão aos presentes. Constatou-se a presença de Renata Dias Batista e Maicon Barbosa Fiuza para lidar com as questões agendadas.  
  
**Esclarecimento de Filas e DLQ**  
Maicon Barbosa Fiuza detalhou o sistema de filas no SG, confirmando o uso de uma Dead-Letter Queue (DLQ) para onde as mensagens com erros vão. A DLQ, que utiliza SQS na Ftech, é o local onde o reprocessamento de contratos com falha, como falta de assinatura, é realizado.  
  
**Identificação da Fila de Envelopes**  
A discussão focou na dificuldade de identificar a fila de processamento do envelope, sendo sugerida a fila signature manager application. A verificação das mensagens na fila mostrou a possibilidade de analisar como o request chega para os contratos enviados.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Enviar Links Fila: Compartilhar links da fila signature manager application e da DLQ (Dead Letter Queue). Fornecer referências relevantes para o processamento do envelope.

  
  

### Detalhes

  - **Atrasos na Reunião e Participação**: Renata Dias Batista e Maicon Barbosa Fiuza notaram que estavam apenas eles na reunião e que outros participantes, como Natan e Gui, haviam confirmado que não entrariam. Maicon Barbosa Fiuza mencionou que Henrique estava de férias, e eles não tinham certeza se Renato e Érica entrariam ([00:00:00](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.i0zqsfnnlgna)).
  - **Consulta sobre o Funcionamento da Fila no SG**: Renata Dias Batista perguntou a Maicon Barbosa Fiuza sobre como funciona o sistema de filas no SG, aproveitando a presença deles na chamada ([00:00:00](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.i0zqsfnnlgna)). Maicon Barbosa Fiuza compartilhou que existe uma DL (Dead-Letter Queue) na fintech para onde as mensagens vão quando "morrem" ou há algum erro ([00:01:53](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.5w80p846zxq)).
  - **Processamento de Erros e DLQ**: Maicon Barbosa Fiuza explicou que a DLQ (Dead-Letter Queue) é usada quando ocorre algum erro, como um contrato que não chegou para assinatura do cliente, e é onde o pessoal geralmente reprocessa as coisas. A fila utiliza o SQS e está na Ftech, e Renata Dias Batista estava investigando o processamento do envelope que é enviado para a fila ([00:01:53](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.5w80p846zxq)).
  - **Identificação da Fila de Processamento de Envelopes**: Renata Dias Batista comentou que não conseguiu achar o nome da fila responsável por processar o envelope, nem quem a processa ou o \*worker\* que a escuta. Maicon Barbosa Fiuza sugeriu que a fila em questão poderia ser a \`signature manager application\` ([00:03:03](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.g78ksillsh0o)).
  - **Discussão sobre "Envelope" e Endpoint**: Maicon Barbosa Fiuza mencionou que, embora o termo "envelope" seja usado, talvez não esteja sendo batido o \*endpoint\* de envelope, e que eles fazem o "documento pro documento". Renata Dias Batista considerou que, como talvez haja poucas coisas para mudar, talvez fosse possível aproveitar o que já existe ([00:03:03](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.g78ksillsh0o)).
  - **Verificação de Mensagens na Fila**: Maicon Barbosa Fiuza mostrou a possibilidade de verificar as mensagens na fila, e Renata Dias Batista observou que as mensagens podem aparecer em grande volume. Maicon Barbosa Fiuza mencionou que há chamados de contratos que foram enviados, o que permite ver como a \*request\* chega ([00:03:03](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.g78ksillsh0o)).
  - **Conclusão e Próximos Passos**: Renata Dias Batista confirmou que farão o \*status\* do processo e que isso resolve a questão por agora. Maicon Barbosa Fiuza se colocou à disposição para contato caso necessário, concluindo a conversa sobre o tema ([00:03:03](https://docs.google.com/document/d/1cPz_KjXfC0JtzatvIa81N0crVwOmxIVPKx9-ZyR4f6c/edit?ouid=108913238464406425154#heading=h.g78ksillsh0o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=yvjtqlKp1qcrCyUmN7ccDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 13 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Olá, bom  
**Maicon Barbosa Fiuza:** E aí, Renata?  
**Renata Dias Batista:** dia.  
**Maicon Barbosa Fiuza:** Bom dia. Eu tava vendo aqui,  
**Renata Dias Batista:** Hum.  
**Maicon Barbosa Fiuza:** capaz que esteja só gente,  
**Renata Dias Batista:** Ah, onde que você viu mais coisa  
**Maicon Barbosa Fiuza:** é no prodá.  
**Renata Dias Batista:** aí?  
**Maicon Barbosa Fiuza:** Aí eu até mandei lá se o pessoal quer fazer assim que o Natan falou que não vai entrar. Aí o Gui falou que não vai entrar. Eu não sei se Aí o Henrique tá de feders, né? Aí eu não sei se o Renato e a e o menino vai entrar  
**Renata Dias Batista:** Uhum.  
**Maicon Barbosa Fiuza:** também, a Érica, né?  
**Renata Dias Batista:** Hum. Hum, verdade.  
**Maicon Barbosa Fiuza:** A,  
**Renata Dias Batista:** É, não sei te perguntar como é que funciona essa coisa de fila no SG. Vocês sabem explicar? Aproveitar que ele está  
**Maicon Barbosa Fiuza:** meu, tem uma dea compartilhar aqui. Pera aí,  
**Renata Dias Batista:** aqui.  
**Maicon Barbosa Fiuza:** vou só fechar minha câmera que eu tô no quatro.  
   
 

### 00:01:53

   
**Maicon Barbosa Fiuza:** Fui fechar a câmera e fechei o microfone. Que delícia. Aí minha internet tá um pouquinho ruinzinho, mas vou compartilhar aqui. Aí tem um uma DL, não sei se é bem isso que você tava pensando, mas ela fica na fintech. Não sei se tá aparecendo minha tela já.  
**Renata Dias Batista:** Tá, tá  
**Maicon Barbosa Fiuza:** É, mandar o link aqui,  
**Renata Dias Batista:** sim.  
**Maicon Barbosa Fiuza:** mas normalmente quando morre vai para essa DLQ tá na Ftech aqui. Aí é meio que o pessoal faz lá quando tem um chamado lá de reprocessar as coisas, tipo assim, ah, não chegou para assinar tudo pro cliente, aí normalmente caiu, quando dá algum erro, ele vai para essa DLQ aqui, né?  
**Renata Dias Batista:** Uhum.  
**Maicon Barbosa Fiuza:** Ele usa o SKS.  
**Renata Dias Batista:** Porque eu vi aqui que a gente já usa envelope, só que tá usa mais ou menos. E aí a gente envia pra fila,  
**Maicon Barbosa Fiuza:** É.  
**Renata Dias Batista:** pra fila processar o envelope. Aí eu queria ver como que tava sendo o processamento do envelope, né?  
   
 

### 00:03:03

   
**Renata Dias Batista:** Mas eu não achei o nome da fila,  
**Maicon Barbosa Fiuza:** Uhum.  
**Renata Dias Batista:** logo não achei o resto. Quem que o processor dela,  
**Maicon Barbosa Fiuza:** Eu acho que  
**Renata Dias Batista:** o qu fica escutando ela?  
**Maicon Barbosa Fiuza:** essa essa signature manager application, eu acho que é essa fila aqui. Já vou te mandando os links aqui. DCS3.  
**Renata Dias Batista:** Так.  
**Maicon Barbosa Fiuza:** Aí quando cai na DQ, essa DQation mandar também. Mas eu acho que é que nem você falou, né? é um envelope que não é não é um envelope. Aí acho que a gente faz esse documento pro documento que apesar de tá sendo dito envelope lá, a gente não tá batendo o end point do envelope, né?  
**Renata Dias Batista:** Uhum. Que talvez tem pouca coisa para mexer,  
**Maicon Barbosa Fiuza:** Aí tem essa daqui.  
**Renata Dias Batista:** às vezes dá para aproveitar.  
**Maicon Barbosa Fiuza:** Ah, boa. Até ver uma, deixa eu ver se tem alguma coisa de aqui. Aí dá até para ver as min, como que são as mensagens aqui. Deixa eu ver. Tem n Como que é? Não tem nada,  
**Renata Dias Batista:** Eh,  
**Maicon Barbosa Fiuza:** né?  
**Renata Dias Batista:** pois é. Daqui a pouco aparece aí 300 mensagens  
**Maicon Barbosa Fiuza:** Aham.  
**Renata Dias Batista:** aí.  
**Maicon Barbosa Fiuza:** Mandei falou: "Pô, tem um monte de chamado lá de contrato que foi enviado aí que daí para ver como que chega aqui a request.  
**Renata Dias Batista:** Uhum. Ah,  
**Maicon Barbosa Fiuza:** Ai  
**Renata Dias Batista:** beleza. Então, a gente faz a lá também o o status e  
**Maicon Barbosa Fiuza:** boa.  
**Renata Dias Batista:** e é isso.  
**Maicon Barbosa Fiuza:** É isso, R. Tamamos junto. Qualquer coisa dá um toque  
**Renata Dias Batista:** OK. Valeu, até mais então.  
   
 

### A transcrição foi encerrada após 00:04:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
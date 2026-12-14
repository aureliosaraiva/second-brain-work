# **ð Observações**  

 jul. 2, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MDJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?usp=drive_web&tab=t.tslxj2t7amyx) 

  
  

### **Resumo**

Discussão de pendências técnicas e operacionais para o fechamento do segundo trimestre e planejamento da Versão 3.  
  
**Definição de cache técnico**  
A solução de cache via Redis foi estabelecida para o Click Pay B3 visando evitar reprocessamentos. Testes integrados seguem aguardando ajustes de política e revisão de contratos.  
  
**Migração e rollout Versão 3**  
Fluxos de assinatura foram integrados à equipe de componentes enquanto métricas de status de contrato passam por ajustes. O cronograma da Versão 3 aproxima-se da finalização técnica.  
  
**Encerramento do segundo trimestre**  
Equipes priorizam a conclusão de pendências operacionais antes da virada do terceiro trimestre. Desbloqueios em ambiente de produção dependem apenas da formalização de assinaturas contratuais.

  
  

### **Próximas etapas**

  - \[Henrique Luiz Sousa\] Mover Card: Mover o card de fechamento do envelope para o quadro de componentes conforme discutido.
  - \[Renata Dias Batista\] Obter Logs: Obter os logs recentes do webhook da versão 3 para conferência.
  - \[Renata Dias Batista\] Reunião V3: Realizar uma reunião com Renato e Natan para resolver as pendências da versão 3.
  - \[Renata Dias Batista\] Criar Card: Criar o card de tarefas referente ao link do botão da esteira nova.
  - \[Renata Dias Batista\] Ajustar Mensagem: Modificar a mensagem da tela de sucesso conforme as orientações de Erica.
  - \[Natan Rodrigues De Oliveira\] Atualizar Status: Atualizar o status do card de IQ externo no canal de contratos para garantir a visibilidade da dependência do time de banco.
  - \[Maicon Barbosa Fiuza\] Criar Painel: Criar painel no Data Dog com as métricas do SGM.
  - \[Natan Rodrigues De Oliveira\] Focar V3: Focar nos pontos da versão 3 junto com Renata para viabilizar a virada e conclusão do segundo trimestre.

  
  

### **Detalhes**

  - **Atualização sobre Testes Integrados**: O grupo discutiu o status dos testes integrados, com Renato Filippelli esclarecendo que, embora os testes tenham sido encerrados, ainda há pendências de política e uma agenda futura a ser organizada para conversar com os motores. Natan Rodrigues De Oliveira questionou sobre a passagem pelos contratos, e Renato Filippelli explicou que ainda não ocorreu devido a um ajuste pendente de Mateus, mas garantiu que a revisão acontecerá antes da liberação final ([00:03:37](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.4djm1t44168x)).
  - **Revisão da Experiência Perfil Ouro**: Henrique Luiz Sousa comunicou a inclusão em uma agenda para a tarde, focada na revisão da experiência do perfil ouro na esteira nova. Para evitar conflitos de horário com outra reunião sobre um incidente com a equipe de componentes, Henrique Luiz Sousa moveu essa segunda agenda para o dia seguinte ([00:04:57](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.jysyvys5nxi5)).
  - **Implementação de Cache no Click Pay B3**: Renato Filippelli apresentou uma estrutura técnica pensada com Claudinho para o Click Pay B3, abordando a ausência de chave única. A solução proposta consiste em armazenar o corpo da requisição em um cache para ignorar reprocessamentos, utilizando o Redis que já está implementado na aplicação, embora não estivesse em uso anteriormente ([00:06:22](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.328pknb54v1n)).
  - **Migração de Cartões e Ajuste de Métricas**: Natan Rodrigues De Oliveira propôs a transferência do cartão relacionado ao fluxo de assinatura para a equipe de componentes, o que foi validado por Henrique Luiz Sousa. Adicionalmente, Natan Rodrigues De Oliveira planeja ajustar as métricas de status de contrato para monitorar estados de limbo, como as fases de assinatura para pagamento e os momentos anteriores à proposta ([00:07:27](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.3ysar7bvm08j)).
  - **Rollout da V3 e Webhooks**: Renata Dias Batista e Natan Rodrigues De Oliveira discutiram os pontos críticos para o rollout da V3, destacando a necessidade de revisar Webhooks e logs recentes. Renata Dias Batista mencionou que as tarefas estão próximas da finalização, mas requerem colaboração adicional entre as partes para resolver pontos que surgiram após a conclusão inicial de uma tarefa ([00:09:40](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.ctzwnsaeguwq)).
  - **Criação de Telas e Bloqueios**: Renata Dias Batista relatou que a criação do card de telas está pendente, aguardando o envio de um link por parte de Guilherme, cuja liberação depende de outro time. Henrique Luiz Sousa comprometeu-se a contatar Guilherme para agilizar o desbloqueio, ressaltando que o link seria repassado a Renata Dias Batista. Foi mencionado que a última mensagem na tela de sucesso também será alterada conforme conversas anteriores com Érica ([00:11:00](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.su9m5npphye5)) ([00:15:52](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.2zqcr8uids99)).
  - **Validação de Contratos com o Banquinho**: Natan Rodrigues De Oliveira informou que testes de IK externo foram bem-sucedidos e registrados corretamente, mas que aguarda retorno do pessoal do "banquinho" para validar o fluxo de pagamento. Este retorno é esperado para o dia seguinte, pois a equipe está ocupada com o fechamento contábil do fim do mês ([00:11:58](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.h8c4q8de9xyn)). Natan Rodrigues De Oliveira reforçou que a equipe está acompanhando o processo nos canais de comunicação apropriados ([00:13:11](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.vii2fhuwb6e)).
  - **Atualizações de Backoffice e Assinatura**: Maicon Barbosa Fiuza executou o termo em produção e enviou para assinatura de Júlia Barroso, a representante legal. Após essa assinatura, serão desbloqueados itens que estão em "code review". Maicon Barbosa Fiuza também planeja testar a versão 1.70 e criar um dashboard no Data Dog com a parte do SGM ([00:14:13](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.18tje3s5l9yy)).
  - **Encerramento do Q2 e Planejamento para o Q3**: Henrique Luiz Sousa orientou a equipe a priorizar o fechamento das pendências do segundo trimestre (Q2) nos próximos dias. Natan Rodrigues De Oliveira foi instruído a focar na virada da V3 em conjunto com Renata Dias Batista, visando iniciar as atividades do terceiro trimestre (Q3) na metade da semana seguinte ([00:15:52](https://docs.google.com/document/d/1DfndxWEXmIEY_8rXIlI7KObSo6D_jlbBwBL-B0SVV9o/edit?ouid=108913238464406425154#heading=h.2zqcr8uids99)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=C5uqnlSe5DrHp4VN3WrMDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:11**

  

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** Alô, alô. E aí, Renato? Tá bem, mano.

**Renato Filippelli:** Tô bem.

**Natan Rodrigues De Oliveira:** Tranquilo. Ô, que céu azul, hein,

**Renato Filippelli:** Bonito, né? Mas na câmera é mais bonito.

**Natan Rodrigues De Oliveira:** mano?

**Renato Filippelli:** Não sei se é filtro, mas não dá para olhar não. Arde o

**Natan Rodrigues De Oliveira:** Cézão azul, mano.

**Renato Filippelli:** olho.

**Natan Rodrigues De Oliveira:** E aí, M?

**Maicon Barbosa Fiuza:** E aí, gente?

**Natan Rodrigues De Oliveira:** Onde que tu tá, Renato?

**Renato Filippelli:** Guaros.

**Natan Rodrigues De Oliveira:** Barulhos. Você se mudou para aí,

**Renato Filippelli:** Não,

**Natan Rodrigues De Oliveira:** foi?

**Renato Filippelli:** meus pais são daqui. Aí vira e mexe. Eu tô por

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** aqui.

**Natan Rodrigues De Oliveira:** legal.

**Renato Filippelli:** A Dutra. Conhece a Dutra?

**Natan Rodrigues De Oliveira:** Ya, eu já passei, já passei por aí.

**Renato Filippelli:** Já passou aqui já,

  
  

### **00:01:42**

  

**Natan Rodrigues De Oliveira:** Legal, legal.

**Renato Filippelli:** mas é muito claro, mas é o que eu tenho.

**Maicon Barbosa Fiuza:** Eu da bate

**Natan Rodrigues De Oliveira:** Mas tá

**Maicon Barbosa Fiuza:** caverna.

**Natan Rodrigues De Oliveira:** ótimo.

**Renato Filippelli:** Hfelizmente

**Henrique Luiz Sousa:** E aí, pessoal,

**Maicon Barbosa Fiuza:** Bom dia,

**Henrique Luiz Sousa:** bom dia.

**Natan Rodrigues De Oliveira:** Henrique, bom dia.

**Maicon Barbosa Fiuza:** Ja.

**Henrique Luiz Sousa:** Ó, o Renato tá num cenário novo aí,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** hein? Tomando um sol.

**Renato Filippelli:** não tô no meus pais,

**Henrique Luiz Sousa:** Ah,

**Renato Filippelli:** cara. Eu faço bastante isso,

**Henrique Luiz Sousa:** tá.

**Renato Filippelli:** mas acho que ultimamente eu tô antecipando a vinda para cá na hora do do almoço, mas eu tô desde ontem aqui, então de

**Henrique Luiz Sousa:** Ah, entendi. Seus pais são de onde?

**Renato Filippelli:** Guarulhos é perto,

**Henrique Luiz Sousa:** Barulhos. Ah,

**Renato Filippelli:** mas é longe, né? É 1 hora e meia, dependendo da hora que

**Henrique Luiz Sousa:** pode quê?

**Renato Filippelli:** você

**Natan Rodrigues De Oliveira:** É perto,

  
  

### **00:02:34**

  

**Henrique Luiz Sousa:** Depende muito do momento,

**Natan Rodrigues De Oliveira:** mas é São Paulo, né?

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** não é nem São Paulo, né? Guarulas em teoria,

**Natan Rodrigues De Oliveira:** É.

**Renato Filippelli:** mas eu tô bem do na divisa aqui São Paulo e Guarulhos. Mas é um caos

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** caraito.

**Henrique Luiz Sousa:** a chegada aí é bem bem complicada, acho que por conta do aeroporto, né? Imagino eu.

**Renato Filippelli:** Ah, é Dutra também, né, Fernão Dias? É muita é muita via que conecta em todo lugar,

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** sabe? Mas o a treta em si não é muito adultra, é mais chegar na adultra. Então eu pego a Eu sou ruim de nome.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** Pera aí de resgatar o a Maluf. Salinfaram Maluf. Não sei se vocês conhecem tá ali.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** É um caos que é que conecta aqui.

**Henrique Luiz Sousa:** Não conheço.

**Renato Filippelli:** Não, aí é o caus.

**Henrique Luiz Sousa:** Eh, eu precisei ir algumas vezes para Guarulhos.

  
  

### **00:03:37**

  

**Henrique Luiz Sousa:** Toda vez que eu que eu fui, eu peguei um trânsito terrível, cara.

**Natan Rodrigues De Oliveira:** Ah, sempre

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Ja.

**Renata Dias Batista:** Hello yes. Yes.

**Henrique Luiz Sousa:** Terminou a agenda lá de de teste integrado ou ainda ficou gente lá? Você

**Renato Filippelli:** Foi para mim, desculpa.

**Henrique Luiz Sousa:** é você tava lá, né? Você ou Natã, não sei.

**Renato Filippelli:** Fiquei em alguns fiquei em alguns momentos,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Eu

**Renato Filippelli:** mas fecharam os testes lá.

**Henrique Luiz Sousa:** Aham.

**Renato Filippelli:** Agora acho que tem algumas coisas de política que eles vão fazer outra outra agenda para conversar com motores, alguma coisa assim.

**Henrique Luiz Sousa:** Ah, boa.

**Natan Rodrigues De Oliveira:** só fiquei com dúvida se eles passaram, chegaram a passar por contracts aqui,

**Renato Filippelli:** Cara,

**Natan Rodrigues De Oliveira:** fizeram um teste com sucesso.

**Renato Filippelli:** não chegou, não chegou. Tem um ajuste que o Mateus vai fazer, mas não chegou em contra, mas a princípio não mudou nada. A gente vai passar antes de de fato liberar.

**Natan Rodrigues De Oliveira:** Ah, beleza.

**Renato Filippelli:** Mas o que eles o que eles mudaram ali?

  
  

### **00:04:57**

  

**Natan Rodrigues De Oliveira:** P.

**Renato Filippelli:** Qual que a intenção do desse teste? É mais a etapa antes de chegar em contra,

**Natan Rodrigues De Oliveira:** Uhum. Pode

**Renato Filippelli:** sabe?

**Henrique Luiz Sousa:** Eu fui incluído em uma agenda agora à tarde, eu tô vendo que você não tá nela,

**Natan Rodrigues De Oliveira:** crer.

**Henrique Luiz Sousa:** ô Felipe, de revisão da experiência. Eh, chama revisão experiência perfil ouro. Aí tal,

**Renato Filippelli:** Nova antiga,

**Henrique Luiz Sousa:** na hã,

**Renato Filippelli:** esteira nova, esteira antiga,

**Henrique Luiz Sousa:** deixa eu

**Renato Filippelli:** home alto.

**Henrique Luiz Sousa:** ver. Eu entendi que era da esteira nova, né? Hum. Mas na foi quando o Ronaldo comentou comigo, eu vou te adicionar também conseguir participar aí. Tá,

**Renato Filippelli:** Beleza.

**Henrique Luiz Sousa:** eu até movi a a agenda que a gente ia ter com o pessoal de componentes lá para falar do incidente para amanhã, porque conflitava os horários. M.

**Natan Rodrigues De Oliveira:** Gente, vou compartilhar aqui então. Deixa começar. Bora lá. Eh, Renato, eu tenho um invalidation, mas parece que já foi entregue, né?

  
  

### **00:06:22**

  

**Renato Filippelli:** Cara,

**Natan Rodrigues De Oliveira:** E depois

**Renato Filippelli:** eu eu mandei ali eh se se a gente pode ter discutir na no refinamento hoje, mas foi mais ou menos uma estrutura que que eu com Claudinho pensamos na potência do da Click Sci B3, tá? Em resumo, eh não tem chave única, né? pelo que eu estudei ali nos nas documentações, seria de fato pegar o body e colocar em cash. Que que isso quer dizer? Se é clicar em tentar mandar alguma coisa de novo e a gente já ter processado, vai ignorar. Acho que resumo do resumo seria isso.

**Natan Rodrigues De Oliveira:** Tá. Eh, o cash foi remoto. O cas foi remoto.

**Renato Filippelli:** Oi.

**Natan Rodrigues De Oliveira:** Tipo, você tu tá usando algum main cash ou redist da

**Renato Filippelli:** É, a aplicação tem redis,

**Natan Rodrigues De Oliveira:** vida?

**Renato Filippelli:** só que não tem nada ligado no não tá em uso,

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** tá?

**Natan Rodrigues De Oliveira:** tá.

**Renato Filippelli:** Não sei se eu também fiquei surpreso, mas tem redis já implementado e a ideia é utilizar o

**Natan Rodrigues De Oliveira:** Tá,

**Renato Filippelli:** redis.

  
  

### **00:07:27**

  

**Natan Rodrigues De Oliveira:** deixa posso colocar para Dani então ou deixa aqui pra gente discutir,

**Renato Filippelli:** Vamos discutir.

**Natan Rodrigues De Oliveira:** tá?

**Renato Filippelli:** Vamos.

**Natan Rodrigues De Oliveira:** Vou deixar aqui aberto então.

**Renato Filippelli:** Valeu,

**Natan Rodrigues De Oliveira:** Esse cara, ô Henrique, eu tô t um tempo para te falar sobre esse cara aqui pra gente transferir ele para components. Acho que eles que vão mexer, né, com essas questões de melhoria do fluxo de assinatura. Tu tá no

**Henrique Luiz Sousa:** Opa. Tá, tava no mundo aqui. Tá.

**Natan Rodrigues De Oliveira:** mundo

**Henrique Luiz Sousa:** Esse esse cara aí ele ele é Ah, aquela questão do fechamento do envelope, né? Acho é acho que faz sentido a gente mover para lá assim.

**Natan Rodrigues De Oliveira:** isso?

**Henrique Luiz Sousa:** Você quiser me passar aqui, eu movimento para lá o card. Me é ah,

**Natan Rodrigues De Oliveira:** Tá beleza.

**Henrique Luiz Sousa:** eu pego no board, cara.

**Natan Rodrigues De Oliveira:** Tá. Eh, beleza, gente. Eu vou falar depois das minhas coisas, mas como eu tô meio que esperando o Gui e tal, eu pensei em pegar esse card aqui, que é para fazer alguns ajustes nas métricas ali que a gente tem dos status do contrato para pelo menos do ponto de vista técnico, a gente ter um acompanhamento melhor sobre eh estado estados de limbo ali, né, principalmente assinatura de assinatura para pagamento e até mesmo antes de proposed de para eh esperando assinatura.

  
  

### **00:08:42**

  

**Natan Rodrigues De Oliveira:** Tá, eu pensei em puxar isso aqui rapidinho assim. Assim que não, eh, em paralelo com Cloud. Ô, rei, você levantou a

**Renato Filippelli:** Eu ia sugerir, cara, eh,

**Natan Rodrigues De Oliveira:** mão.

**Renato Filippelli:** a gente tentar focar na virada da V3, então que a gente ia discutir técnico, não sei se dá para adiantar alguma coisa pra gente já conversar ali na na agenda das duas ou das três, não lembro.

**Natan Rodrigues De Oliveira:** Virada da V3. Entendi.

**Renato Filippelli:** o

**Natan Rodrigues De Oliveira:** Já já vamos falar disso então. Renata,

**Renato Filippelli:** rollout.

**Natan Rodrigues De Oliveira:** como é que tá essa questão da virada para V3?

**Renato Filippelli:** É, desculpa, mas acho que o que o da R tá vendo é é frame, né?

**Natan Rodrigues De Oliveira:** É que

**Renato Filippelli:** Pode ser pode ser um subependência da virada da V3.

**Natan Rodrigues De Oliveira:** esse

**Renato Filippelli:** A V3. A gente não conversou em nenhum momento.

**Natan Rodrigues De Oliveira:** manda aí

**Renato Filippelli:** Ô, possoar pega?

**Renata Dias Batista:** Eh, e são dois dois pontos da V3 que a gente tá resolvendo.

  
  

### **00:09:40**

  

**Renata Dias Batista:** Precisa dele para poder virar com segurança. Eh, então o Web Hook, eh, eu vou deixar pra gente conversar também junto. É, eu tenho os logs aqui, mas o o Renato tinha mandado ali uma pergunta e aí eu fui conferir e aí eu fiquei mais na dúvida ainda. Então eu vou pegar login, né, recente aqui pra gente poder conferir certinho. Ã, e essa segunda eu faço uma pergunta pro Cláudio, ele me me intervolí complicado aqui porque já tava resolvida a tarefa, mas aí o Michael, né, sou primeiro. Aí eu vou, eu fiquei aqui meio que com outras questões aqui, então vou chamar vocês, eh, você e o Natã para poder conversar ali, eh, pra gente poder resolver essa questão aqui, porque tem alguns pontos, eh, a mais, mas as duas estão bem próximas de finalizar

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** já.

**Natan Rodrigues De Oliveira:** beleza. eu posso te ajudar nessa questão aqui, então a gente faz junto ali.

**Renata Dias Batista:** Uhum.

**Natan Rodrigues De Oliveira:** Eh, fechou. Então, ô Renato, esse esse épico acho que não ficou tão preciso assim, né, do que que a gente tá mexendo aqui. É, é, é claro que ele foi específico pra gente fazer as jornadas de de assinatura, mas ele também ficou muito focado, é, ele também ficou muito focado ali na questão do das V3, né, porque é uma dependência que a gente criou ali,

  
  

### **00:11:00**

  

**Natan Rodrigues De Oliveira:** mas basicamente esse époco aqui é o da V3, tá? Para te dar mais contexto aí também. Beleza, temos agora da criação das telas. A gente não tem nenhum nenhuma tesqu.

**Renata Dias Batista:** Eh, tem uma que eu tenho que criar o card.

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** Eu não criei o card ainda.

**Natan Rodrigues De Oliveira:** tá. Você quer comentar sobre sobre

**Renata Dias Batista:** Sim. Eh,

**Natan Rodrigues De Oliveira:** ela?

**Renata Dias Batista:** acho que o Guin ainda não me enviou o link que precisa adicionar lá no botão. Ele falou que outro time tinha que liberar. Eh, e aí ele pediu prioridade e tudo mais, mas ainda não me enviou. E tem a questão da da última mensagem ali na tela de sucesso que que a Érica também tinha falado que eles tinham conversado lá e ia decidir mudar. Então, vou mexer nessa assim que eu que eu vi liberar lá o link.

**Natan Rodrigues De Oliveira:** Beleza, entendido.

**Henrique Luiz Sousa:** Eu tô dando um ping nele,

**Natan Rodrigues De Oliveira:** Fechou então.

**Henrique Luiz Sousa:** no guia aqui sobre esse link, pra gente tentar desbloquear isso.

**Natan Rodrigues De Oliveira:** Boa, boa.

  
  

### **00:11:58**

  

**Natan Rodrigues De Oliveira:** Fechou. Eh, outros segmentos, eu tô só aguardando testes por enquanto, tá? Eu já mapei esse card aqui pra gente fazer o inner. Na verdade, esse aqui é o ajuste de contracts, né, que a gente também vai precisar fazer. O card de innerce eu não criei porque eu ainda não sei como é que vai funcionar, mas tô aguardando o retorno do Guilherme também, tá? Eh, aqui a gente já passou um teste, um teste de de IK externo, tá? A gente já passou um teste de IK externo, eh, chegou no banquinho, inclusive a gente mandou tudo certinho com o Doc ID e tal, registrou no banquinho, tudo certinho. Eh, o contrato ficou com as informações necessárias ali para indicar pro analista de formalização que ele tem IQ, tá? que é o IQ externo, mas eh eu ainda preciso de ajuda do pessoal do banquinho ali para validar como é que se segue o pagamento a partir dali, se tem algum ajuste que a gente precisa fazer, tudo mais. Eu tô esperando eles retornar, provavelmente eles retornam só amanhã porque eles estão em fechamento do 30 40 de relatórios contábeis e aí sempre que tem fechamento de relatório contábil na virada do mês é muito complicado ali para eles, tá?

  
  

### **00:13:11**

  

**Natan Rodrigues De Oliveira:** Então, amanhã a gente tem um retorno disso aqui. Enquanto isso, o Neri tá passando outros contratos ali, tanto com débitos API, né, que agora a gente já passou IK externo, vamos passar débitos API. E eu acho que é isso, né? A gente mataria ali os cenários. Então, por enquanto aqui eu tô só acompanhando.

**Renato Filippelli:** Só uma dúvida desse que a gente tem talvez uma dependência ou uma valeração do do time de banquinho.

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** Eu acho que vale a gente formalizar isso, deixar claro ali no canal de que e tu acho que o Gui fez isso, né? Mas talvez atualizar o status ali e de fato deixar como ponto de atenção que que tá faltando validar essa parte, sabe?

**Natan Rodrigues De Oliveira:** Ah, eu vou não,

**Renato Filippelli:** É, é mais pro Gui que eu ia trocar uma ideia.

**Natan Rodrigues De Oliveira:** eu tô é eu fiz isso. Eu fiz isso aqui dentro de risk solutions. Eu vou colocar para seu conhecimento contracts também. Eu só tinha marcado o GU e o Neri, tá? Mas a gente tá acompanhando aqui nessa trad.

**Renato Filippelli:** Mas tem uma tradui abriu de CCB mãe em não,

  
  

### **00:14:13**

  

**Natan Rodrigues De Oliveira:** Ah, eu não vou saber.

**Renato Filippelli:** um dos meu canais.

**Natan Rodrigues De Oliveira:** Entendi. Não. Beleza.

**Renato Filippelli:** Deixa eu ver se eu acho aí eu te eu te mando.

**Natan Rodrigues De Oliveira:** E você dá um Tá, fechou. Fechou. A gente atualiza lá sim. Indo para outros aqui. Backoffice. Vou pular. Michael assinatura automática.

**Maicon Barbosa Fiuza:** Boa, boa. Eu executei agora de manhã o termo ali em produção, né? Aí eu já assinei aqui do meu lado como adminta e mandei pra Júlia Barroso que vai ser a nossa representante legal, né, para ela assinar também. Aí tendo essa assinatura,

**Natan Rodrigues De Oliveira:** Olha

**Maicon Barbosa Fiuza:** desbloqueio uns dois ali que estão em COD review, que já estão aprovados. Aí eles podem ir para para Dan. Aí tirando isso, eu tô acabando de subir ali o 17 um 70 ali para testar e na tarde eu já vou puxar ali o último ali que é o criar um dashzinho no Data Dog ali com a parte do SGM.

  
  

### **00:15:09**

  

**Natan Rodrigues De Oliveira:** Tá. E esses aqui você já mandou o link pra gente revisar?

**Maicon Barbosa Fiuza:** Já já foi os de ontem lá.

**Natan Rodrigues De Oliveira:** Eita. Beleza, eu vou ver então.

**Maicon Barbosa Fiuza:** Acho que tu revisou já,

**Natan Rodrigues De Oliveira:** Eh,

**Maicon Barbosa Fiuza:** bicho.

**Natan Rodrigues De Oliveira:** ah, já não. Beleza, então só só esperar, só esperar aí.

**Maicon Barbosa Fiuza:** Valeu.

**Natan Rodrigues De Oliveira:** Fechou. Beleza. Beleza. Mais algum comentário, Marcão?

**Maicon Barbosa Fiuza:** Não, não, só isso,

**Natan Rodrigues De Oliveira:** Gente,

**Maicon Barbosa Fiuza:** tá ligado?

**Natan Rodrigues De Oliveira:** de board é isso, então. Tá. Eh, aí, ô, Henrique, eu queria queria perguntar para você eh como é que tá a questão aí do prazo das

**Maicon Barbosa Fiuza:** Ja.

**Natan Rodrigues De Oliveira:** entregas, eh, como é que tá o calor, como é que tá dependências de outros produtos? A gente tem até quando para finalizar esses épicos aqui que em teoria são do Q2, né?

  
  

### **00:15:52**

  

**Natan Rodrigues De Oliveira:** Aí semana que vem já entraria Q3 oficialmente.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** Como é que tá essa

**Henrique Luiz Sousa:** Boa. É,

**Natan Rodrigues De Oliveira:** questão?

**Henrique Luiz Sousa:** é o foco é a gente fechar mesmo o que tem pendente para nós aqui de Q2. Então, eh, e até pedir para você que agora tá tá um pouco mais liberado aí, né? Dá uma focada na no ponto que o Renato comentou ali do da V3, né? Entra, puxa eh junto com a RE,

**Natan Rodrigues De Oliveira:** Ага.

**Henrique Luiz Sousa:** dá uma olhada naquela questão que tá tá bloqueando e vamos focar em já fazer essa virada. pra gente nas na próxima na próxima semana ali ou mais paraa metade dela já começar a olhar mais para as coisas de Q3. Eh, do nosso lado, eu não vejo nada que tá bloqueando, né, os outros, mas vale a gente já focar em matar tudo de Q2 a agora nos próximos dias.

**Natan Rodrigues De Oliveira:** Beleza, fechado.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** É isso, gente.

**Henrique Luiz Sousa:** É isso aí, galera.

**Natan Rodrigues De Oliveira:** Fechou

**Henrique Luiz Sousa:** O o Gui me respondeu aqui que ele tava dependendo do Léo Cruz, né, lá de para para pegar o link.

**Natan Rodrigues De Oliveira:** então.

**Henrique Luiz Sousa:** Ele me me passou que que ele respondeu. Acho que ele já vai repassar para você o link lá. Mas qualquer qualquer coisa me dá um toque se não se ele não te passar à

**Renata Dias Batista:** Tá beleza. Eh, Natã, você prefere conversar agora, depois?

**Henrique Luiz Sousa:** tarde.

**Renata Dias Batista:** Que que você acha?

**Natan Rodrigues De Oliveira:** Não, agora eu vou eu vou ter que sair para cortar cabelo, né? Mas aí na volta do almoço a gente pode começar sim.

**Renata Dias Batista:** Tá beleza. Eu vou estruturar aqui as os pontos que a gente vai precisar conversar,

**Natan Rodrigues De Oliveira:** Beleza,

**Renata Dias Batista:** então.

**Natan Rodrigues De Oliveira:** fechou. Valeu, R.

**Renata Dias Batista:** OK. Olha,

**Henrique Luiz Sousa:** Boa.

**Renata Dias Batista:** gente.

**Henrique Luiz Sousa:** Valeu, gente. Bom almoço.

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Bom trabalho.

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** Ciao. Ciao.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:17:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
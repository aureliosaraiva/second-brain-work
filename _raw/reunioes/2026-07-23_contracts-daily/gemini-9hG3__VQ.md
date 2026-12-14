# **ð Observações**  

 jul. 23, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MjNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?usp=drive_web&tab=t.7j7f97foyk1c) 

  
  

### **Resumo**

Reunião abordou atualizações de rotina e ajustes técnicos no fluxo de trabalho e desenvolvimento de endpoints.  
  
**Ajustes de fluxo e BSP**  
Testes na pipeline do BSP Controls foram corrigidos para viabilizar retomadas. A dependência de flags no SGM foi removida para simplificar a ativação em produção.  
  
**Desenvolvimento do endpoint Toit**  
O Toit foi liberado para início de implementação técnica. Inconsistências identificadas no endpoint atual estão sendo corrigidas pela equipe.  
  
**Investigação de funcionalidades consignadas**  
Uma análise técnica foi iniciada para avaliar a viabilidade de habilitar a funcionalidade de assinatura em tela para o projeto consignado.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Mesclar pipeline: Mesclar o ajuste no pipeline do SGM e monitorar a execução correta.
  - \[Renata Dias Batista\] Corrigir endpoint: Corrigir as inconsistências encontradas no endpoint de to it.
  - \[Renata Dias Batista\] Avaliar opções: Avaliar opções adicionais para discussão posterior conforme sugerido no chat.
  - \[Natan Rodrigues De Oliveira\] Investigar assinatura: Investigar soluções para habilitar assinatura em tela para o consignado.

  
  

### **Detalhes**

  - **Conversa casual e atualizações de rotina**: Maicon Barbosa Fiuza compartilha com o grupo sobre a adaptação a uma nova residência e a experiência em uma nova academia, que opera com um sistema de circuito em vez do formato tradicional de séries de exercícios ([00:00:20](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.sch7owksrq8m)). Erika Miwa Takahama, Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza trocam opiniões sobre diferentes estilos de treinamento funcional e Crossfit, discutindo a percepção de intensidade e os benefícios desses treinos ([00:02:00](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.auxr5pb68a0y)). Henrique Luiz Sousa junta-se à conversa e menciona mudanças na notificação sonora do Google Meet ([00:04:24](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.elkkaorxd0k)).
  - **Ajustes no fluxo de trabalho e BSP Controls**: Maicon Barbosa Fiuza informa que realizou testes para subir uma branch no BSP Controls utilizando o workflow principal e, após uma falha, Eduardo Costa implementou um ajuste na pipeline que possibilita a retomada dos testes. Maicon Barbosa Fiuza também descreve uma melhoria no processo do SGM, na qual a dependência de uma flag controlada pelo Yemon foi removida, permitindo que a ativação em produção seja realizada utilizando apenas as flags já existentes no Flex Meet, o que simplifica o procedimento ([00:05:59](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.bszyblkedqhr)).
  - **Desenvolvimento do endpoint Toit**: Renata Dias Batista comunica a liberação do Toit e o início do trabalho no primeiro endpoint, que ainda não está em fase de discussão. Durante a implementação, Renata Dias Batista identificou inconsistências no endpoint do Toit e está trabalhando na correção, além de continuar avaliando outras opções sugeridas pela equipe no chat ([00:07:13](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.ya8xutf1y7ed)).
  - **Investigação sobre assinatura no projeto consignado**: Natan Rodrigues De Oliveira relata ter iniciado um spike na parte da manhã para investigar soluções técnicas que permitam habilitar a funcionalidade de assinatura em tela para o consignado. Natan Rodrigues De Oliveira se compromete a trazer mais informações sobre o assunto assim que a análise for concluída ([00:07:13](https://docs.google.com/document/d/191mfMZetCEVW_8EAfFozMFs3KZLof0VRbOh9hG3__VQ/edit?ouid=108913238464406425154#heading=h.ya8xutf1y7ed)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Sxs6XHRsCrTZiu3LrK0QDxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 23, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:20**

  

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** Ah, eu tava mutado. E aí, mano? Bom,

**Maicon Barbosa Fiuza:** Tudo bom,

**Natan Rodrigues De Oliveira:** certinho.

**Maicon Barbosa Fiuza:** mano?

**Natan Rodrigues De Oliveira:** E a e a casa nova já conseguiu se adaptar? Conseguiu achar cabeleireiro, conseguiu achar um açog mais barato?

**Maicon Barbosa Fiuza:** Ah. mais ou menos, mas eu achei academia. Só que aconteceu um evento que eu não sabia,

**Natan Rodrigues De Oliveira:** Legal.

**Maicon Barbosa Fiuza:** vi que existiam outros tipos de academia que não fosse academia, tipo tu só ir lá e marar, tá ligado?

**Natan Rodrigues De Oliveira:** Como

**Maicon Barbosa Fiuza:** que lá é tipo um circuito,

**Natan Rodrigues De Oliveira:** assim?

**Maicon Barbosa Fiuza:** então academia separada em partes, aí que separam em sessões, aí tu tem que, sei lá, ficar uns 10 minutos em cada sessão fazendo uns exercícios lá, depois tu vai para outra sessão, dá para tu chegar lá e falar assim: "Ah, vou malhar peito". E f\*\*\*-se, tu vai pegando os avalos que tu quer?

  
  

### **00:01:16**

  

**Maicon Barbosa Fiuza:** Aí eu fiquei meio: "Ah, meu

**Natan Rodrigues De Oliveira:** Caramba.

**Maicon Barbosa Fiuza:** Deus,

**Natan Rodrigues De Oliveira:** Caramba. Que diferente. É, é. Mas é, é tipo, é tipo um funcional ou não?

**Maicon Barbosa Fiuza:** não, pior que é com tipo com máquina, mas só sei lá. Pessoal fala, hoje é o dia aqui do posteriores.

**Natan Rodrigues De Oliveira:** Caramba,

**Maicon Barbosa Fiuza:** Aí tô obrigado em seguindo lá espacinho.

**Natan Rodrigues De Oliveira:** entendi.

**Maicon Barbosa Fiuza:** Falei: "Caraca,

**Natan Rodrigues De Oliveira:** Ah, legal isso aí,

**Maicon Barbosa Fiuza:** é meio estranho.

**Natan Rodrigues De Oliveira:** tá? Quer dizer, diferente, mas

**Maicon Barbosa Fiuza:** Eh, que putz,

**Natan Rodrigues De Oliveira:** interessante.

**Maicon Barbosa Fiuza:** eu tava acostumado tipo ir na academia, aí fazia uma sériezinha, aí eu desc descansava 2 minutos, aí depois fazia outra série.

**Natan Rodrigues De Oliveira:** Uhum.

**Maicon Barbosa Fiuza:** Só que nessa que eu fui, tu tem que ficar 8 minutos fazendo exercícios lá sem parar, aí depois tu descansa dois. Eu, pô, sedentalhaço, morri muito rápido, sabe?

  
  

### **00:02:00**

  

**Natan Rodrigues De Oliveira:** Mas quem quem monta esses treinos é alguém é alguém profissional,

**Maicon Barbosa Fiuza:** É, tem a personal lá.

**Natan Rodrigues De Oliveira:** tá?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Ah, legal,

**Maicon Barbosa Fiuza:** Aí,

**Natan Rodrigues De Oliveira:** legal.

**Maicon Barbosa Fiuza:** ela deixa um uns quadros lá com as coisas.

**Natan Rodrigues De Oliveira:** Isso é bom.

**Maicon Barbosa Fiuza:** Achei achei diferente, né?

**Natan Rodrigues De Oliveira:** Isso é bom.

**Maicon Barbosa Fiuza:** E aí, meninas? É, bom dia.

**Erika Miwa Takahama:** Bom dia.

**Natan Rodrigues De Oliveira:** Bom

**Erika Miwa Takahama:** Tudo bom?

**Natan Rodrigues De Oliveira:** dia.

**Erika Miwa Takahama:** Você tá fazendo hox?

**Maicon Barbosa Fiuza:** Ser,

**Erika Miwa Takahama:** Parece aquele hox. Se vocês já ouviram falar, não é um funcional. Eh, que tem uns parece um crossfit,

**Natan Rodrigues De Oliveira:** não.

**Erika Miwa Takahama:** só que menos agressivo,

**Maicon Barbosa Fiuza:** mano, parecia muito um crossfit.

**Erika Miwa Takahama:** talvez.

**Maicon Barbosa Fiuza:** Eu quase entrei na seita assim sem querer. Falei: "Meu Deus, só queria levantar um

  
  

### **00:02:44**

  

**Erika Miwa Takahama:** Parece uma saída

**Natan Rodrigues De Oliveira:** Mano, por favor,

**Maicon Barbosa Fiuza:** peso.

**Erika Miwa Takahama:** mesmo.

**Natan Rodrigues De Oliveira:** respeita o crossfitzinho. Não chama de seita não.

**Erika Miwa Takahama:** Você faz transfit,

**Maicon Barbosa Fiuza:** Ele está se

**Erika Miwa Takahama:** né?

**Natan Rodrigues De Oliveira:** Não, eu eu já fiz e era cara,

**Erika Miwa Takahama:** Tá se

**Natan Rodrigues De Oliveira:** era muito bom, mano. Eu gostava,

**Maicon Barbosa Fiuza:** divertou.

**Natan Rodrigues De Oliveira:** eu gostava.

**Erika Miwa Takahama:** libertad.

**Natan Rodrigues De Oliveira:** Yeah. Para cara. Que isso mano? Olha o cara fit bom demais

**Maicon Barbosa Fiuza:** Acho que o teu tá mudo. R tá falando. Saiu aqui o som.

**Renata Dias Batista:** Não tão me ouvindo agora?

**Maicon Barbosa Fiuza:** Agora foi,

**Natan Rodrigues De Oliveira:** agora.

**Maicon Barbosa Fiuza:** agora foi.

**Natan Rodrigues De Oliveira:** Tô vendo.

**Renata Dias Batista:** O meu fone não tá agora.

**Natan Rodrigues De Oliveira:** Tô

**Renata Dias Batista:** Agora deu. Deitei agora.

  
  

### **00:03:29**

  

**Renata Dias Batista:** Que a maioria do povo ou machuca ou sai,

**Natan Rodrigues De Oliveira:** vendo.

**Renata Dias Batista:** né? Não tem, não sai assim porque que é assim, é saído.

**Natan Rodrigues De Oliveira:** Ah, mas saudades, gente. Cit era muito bom. Eu eu só saí porque eu porque eu mudei de de casa, né? Aí não consigo mais ir. Mas nossa, muito bom. E aí tinha uma senhora que fazia comigo, eh, mesma turma assim, ela tinha 82 anos. Mano, soma nós nós quatro aqui e não dá ela. Sério, ela é muito forte.

**Maicon Barbosa Fiuza:** Cara, cara, lembrou da grande irmã Mar

**Natan Rodrigues De Oliveira:** É tipo isso,

**Maicon Barbosa Fiuza:** Lúcia.

**Natan Rodrigues De Oliveira:** tá ligado? Irmã Marlúci da das ideias, ela era muito boa e ela gostava bastante. Aí o nosso crossfit lá fechou. Eh, um tempo depois que eu saí de lá e aí ela foi paraa outra e aí ela continuou, mano. Tá, tá lá firme,

**Maicon Barbosa Fiuza:** Aí, ó.

  
  

### **00:04:24**

  

**Natan Rodrigues De Oliveira:** forte,

**Maicon Barbosa Fiuza:** Às vezes o segredo, né, é o é o crossfit.

**Natan Rodrigues De Oliveira:** não

**Maicon Barbosa Fiuza:** Não, não, essa não caiu

**Natan Rodrigues De Oliveira:** é?

**Maicon Barbosa Fiuza:** não.

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Maicon Barbosa Fiuza:** Bom

**Erika Miwa Takahama:** Bom

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia.

**Erika Miwa Takahama:** dia.

**Henrique Luiz Sousa:** Meu sonzinho do MIT mudou agora,

**Maicon Barbosa Fiuza:** dia,

**Henrique Luiz Sousa:** finalmente. Tá igual, acho que tá igual de vocês.

**Erika Miwa Takahama:** O meu acho que não mudou ainda.

**Henrique Luiz Sousa:** Diferente. Ah, não.

**Natan Rodrigues De Oliveira:** Aí,

**Henrique Luiz Sousa:** Achei que eu era o último da lista de atualização.

**Maicon Barbosa Fiuza:** é um sonzinho muito diferente, mano. Quando Vinet, tu vai saber na hora assim, só meu Deus, que é isso? Vamos começando.

**Natan Rodrigues De Oliveira:** Bora.

**Maicon Barbosa Fiuza:** Vou guardar aqui pra gente. Boa. Começar aqui no pequenas evoluções. work.

  
  

### **00:05:59**

  

**Maicon Barbosa Fiuza:** Throw. Ontem eu tinha comentado que tava testando, né? Tinha feito um teste para subir no USB contando a brint lá que a gente utiliza no BSP Controls da Brent Main como a principal. Aí nesse workfrow novo aí tá setado a master aí tava quebrando. Aí eu comentei numa trage aí eu acho que foi o Eduardo Costa, ele abriu um ajuste lá no na pipe do workfrow, ele mergiando. Acho que já dá para testar novamente esse ajuste. Mas o do SGM também já tá aberto. Vou mergear agora à tarde e acompanhar para ver se passa para corretamente. Hum. Qual? Esse daqui ainda não teve assinatura. Eu li agora de manhã, mas eu fiz um ajuste ali para facilitar na hora que assinarem, porque eu tinha deixado uma flag no SGM que era controlado ali pelo Yemon, né? Aí se eu tivesse que trocar, ativar ia ter que fazer um deploy lá. Aí eu tirei essa dependência e deixei só com as flags que a gente tem hoje em dia já no flex meet, né?

  
  

### **00:07:13**

  

**Maicon Barbosa Fiuza:** Então agora quando for ligar em prod vai ser só realmente colocar ligar uma flag, colocar um valor em outra flag. Então facilitou a vida. Tem um com Renato. O Renato tá aí. Acho que não, né? Seguimos com a renda.

**Renata Dias Batista:** Eh, eu liberei esse do do toit e aí eu puxei o primeiro end point que não está em discussão ainda, então ele é é o mais tranquilo de fazer. E aí eu já achei inconsistência ali com o end point do do toit. Então tô corrigindo essa essa parte ali do dos dois e no mais tô ali avaliando outras coisas pra gente poder discutir hoje mais tarde algumas outras opções que eu que eh a galera colocou lá no no chat ontem. E é isso.

**Maicon Barbosa Fiuza:** Boa. Aí ficou as duas, né? Tem aqui um novo com a tanque que é já da parte do consignado. Acho que é um spike aqui,

**Natan Rodrigues De Oliveira:** Eh, tô, eu vou,

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** eu puxei esse spike hoje pela manhã para investigar soluções aí para pra gente habilitar a assinatura em tela pro consignado, tá? Quando tiver mais eh informações aí eu

**Maicon Barbosa Fiuza:** Boa, mano.

**Natan Rodrigues De Oliveira:** volto.

**Maicon Barbosa Fiuza:** Que quadro é isso, gente?

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** P. Beleza,

**Natan Rodrigues De Oliveira:** Fechou então.

**Renata Dias Batista:** Fechado. Valeu,

**Henrique Luiz Sousa:** fechou.

**Renata Dias Batista:** gente.

**Natan Rodrigues De Oliveira:** Valeu,

**Renata Dias Batista:** Até mais.

**Natan Rodrigues De Oliveira:** gente.

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** Bom,

**Erika Miwa Takahama:** pessoal. Tchau tchau.

**Maicon Barbosa Fiuza:** Gente,

**Natan Rodrigues De Oliveira:** moço para vocês.

  
  

### **A transcrição foi encerrada após 00:09:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
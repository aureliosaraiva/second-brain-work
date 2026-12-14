# ð Observações  

 abr. 14, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MTRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?usp=drive_web&tab=t.m0tx8cac3p8) 

  
  

### Resumo

O encontro cobriu problemas de conectividade com a Vivo e atualizações da adequação MFE, ajustando épicos de *persons* para incluir o retorno JSON V2.  
  
**Problemas de Conectividade da Vivo**  
Relatos de sérios problemas de internet devido ao cancelamento do serviço Vivo após mudança de endereço, exigindo uma longa espera para a visita de um técnico. A dependência da Vivo foi destacada, pois a concorrência local oferece serviços inferiores.  
  
**Adequação MFE e Retorno JSON V2**  
As atualizações de adequação MFE incluíram uma mudança na URL do *asset*, agora exigindo o uso de *header* para comunicação. O épico de *persons* foi ajustado para incluir o retorno JSON V2, seguindo o padrão implementado em *Assets*.  
  
**Ajustes de Cancelamento e Assinatura**  
Foi discutida a finalização do processo de assinatura e a necessidade de definir o modelo 'top' para preparar os *widgets* para uso. A funcionalidade de cancelamento de contrato foi ajustada, alterando o *status* enviado para a LAAP de 'reject' para 'cancelled'.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Ajustar Persons: Fazer ajuste no épico persons. Incluir retorno do JSON V2.
  - \[Guilherme Malinski\] Enviar Mensagem: Enviar mensagem para Anderson sobre processo de assinatura. Validar detalhes sobre como será feito.
  - \[Natan Rodrigues De Oliveira\] Implementar Assinatura: Implementar e adaptar o processo de assinatura. Preparar widgets para esteira, autofin home.
  - \[Maicon Barbosa Fiuza\] Enviar PR: Enviar o link do PR para Natã novamente.
  - \[Natan Rodrigues De Oliveira\] Revisar PR: Revisar ajuste no status de cancelamento. Status deve ser canceled, não reject.
  - \[Maicon Barbosa Fiuza\] Testar Cancelamento: Rodar mais um teste em staging. Validar ajuste de status antes de publicar.
  - \[Guilherme Malinski\] Validar Assinatura: Passar para Anderson questão de assinatura em massa automática. Pedir para ele tentar validar isso com a equipe.

  
  

### Detalhes

  - **Problemas de Conectividade com a Vivo**: Maicon Barbosa Fiuza relatou estar com sérios problemas de internet, operando com 4G, devido a dificuldades em atualizar o endereço de sua conexão Vivo após uma mudança, o que levou ao cancelamento de seu serviço ([00:00:00](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.xi08uxut83ob)). Eles descreveram uma luta contínua com o suporte da Vivo desde sábado, incluindo um técnico que foi enviado para o endereço antigo, e tiveram que esperar 24 horas para uma nova solicitação de técnico após a atualização do endereço no sistema. Natan Rodrigues De Oliveira observou que a dependência da Vivo é alta, pois a concorrência local, como a Claro, oferece serviços inferiores que são sujeitos a mais interferência ([00:01:10](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.4r3bq6vopj2z)).
  - **Atualizações de Adequação MFE**: A equipe discutiu as atualizações de adequação MFE, que foram enviadas na sexta-feira. Maicon Barbosa Fiuza confirmou que estas incluíam uma mudança na URL do \*asset\*, que agora requer o uso de \*header\* ([00:03:33](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.xf9qf6py1edo)). Natan Rodrigues De Oliveira mencionou que este é um épico específico do \*front-end\* e eles estão em paz com as mudanças ([00:04:27](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.m8vb28u75l44)).
  - **\*\*Ajuste em \*Persons\* e Retorno JSON V2\*\***: Natan Rodrigues De Oliveira informou que puxou de volta o épico de \*persons\* para fazer um ajuste, aproveitando um comentário de Renato. O ajuste visa incluir o retorno JSON V2, seguindo o mesmo padrão implementado por Maicon Barbosa Fiuza em \*Assets\* ([00:04:27](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.m8vb28u75l44)).
  - **Processo de Assinatura e Dependências**: A equipe discutiu a necessidade de finalizar o processo de assinatura, especificamente em relação ao modelo "top". Guilherme Malinski informou que iria enviar uma mensagem para obter definições sobre o processo, pois não havia conseguido contatar a pessoa no dia anterior. Natan Rodrigues De Oliveira aguarda a definição para implementar e adaptar o processo, o que preparará os \*widgets\* para uso na esteira (\*esteira\*), incluindo \*autofin home\* ([00:05:05](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.2tcx1kfzac3b)).
  - **Ajustes na Funcionalidade de Cancelamento de Contrato**: Maicon Barbosa Fiuza reportou que ajustou a funcionalidade de cancelamento de contrato, alterando o \*status\* enviado para a LAAP de 'reject' para 'cancelled'. Eles planejam testar novamente em \*stage\* antes de publicar em produção devido à instabilidade de sua internet ([00:08:03](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.dq95lmvclv6q)). Guilherme Malinski confirmou que o envio do termo 'reject' faria com que o L fosse descartado na LAAP ([00:08:49](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.w08cqrdidnj)).
  - **Validação de Assinatura em Massa no CNPJ**: Guilherme Malinski se comprometeu a discutir com Anderson a validação de assinaturas em massa de forma automática por CNPJ. Eles planejam pedir que Anderson valide isso, aproveitando a agenda contínua de validação da equipe ([00:08:49](https://docs.google.com/document/d/1jJ4-_Znm6B1PLtVe8m7hJEYKDdkgAc1ogQsn5mHB2Qg/edit?ouid=108913238464406425154#heading=h.w08cqrdidnj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DjUuxpmSfAoNzPa0CEUXDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** E aí, Natã? Ben dias.  
**Natan Rodrigues De Oliveira:** Alô. E  
**Maicon Barbosa Fiuza:** E aí, mano?  
**Natan Rodrigues De Oliveira:** aí,  
**Maicon Barbosa Fiuza:** Fechar minha câmera aqui que eu tô no 4G aqui. A minha internet tá meio m\*\*\*\*. Estou numa batalha fortíssima que conta vivo desde desde sábado tentando recuperar minha internet, mas tá difícil.  
**Natan Rodrigues De Oliveira:** Nossa, mano.  
**Maicon Barbosa Fiuza:** Não, bicho, eu mudei, né? Aí os caras fizeram, eu não cancelei a internet,  
**Natan Rodrigues De Oliveira:** Угуm.  
**Maicon Barbosa Fiuza:** né? Eu pedi para trocar pro novo endereço. Aí eu levei o mod, instalou tudo certinho. Aí sábado proc virou minha fatura, né? Aí parou de pegar minha internet. Falei: "Cara, que estranho, paguei a fatura, tal". Aí eu fui lá no app da Vivo, tá cancelado minha internet,  
**Natan Rodrigues De Oliveira:** Nossa.  
   
 

### 00:01:10

   
**Maicon Barbosa Fiuza:** esqueceram de atualizar no sistema o meu endereço.  
**Natan Rodrigues De Oliveira:** Nossa.  
**Maicon Barbosa Fiuza:** Aí eu tô, nossa bicho, um ódio maldito Davi. Aí eu liguei lá ontem, agendei técnico, beleza? Daí o técnico não veio, aí aí liguei de novo, aí tá, engendei técnico, aí o técnico veio pro endereço errado, que era um antigo. Aí eu tive que ligar lá de novo para atualizar meu endereço. Aí você fala assim: "Não, agora vai dar certo a atualização de endereço, mas você tem que esperar 24 horas para poder ligar de novo para pedir um técnico, porque senão vai dar a mesma coisa. O cara vai pro lugar errado. Meu, que sistema  
**Natan Rodrigues De Oliveira:** Mano,  
**Maicon Barbosa Fiuza:** horroroso.  
**Natan Rodrigues De Oliveira:** pior que a gente fica muito na mão, né, dessas empresas e assim a Vivo, pelo menos na minha experiência aqui na na minha cidade, a Vivo, ela é a melhorzinha, sabe? Então, por exemplo,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** a Claro, a Claro não leva fibra até sua casa, ela leva fibra até um ponto do bairro e aí a partir dali vão cabos coaxiais, né,  
   
 

### 00:02:15

   
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** que sofrem mais eh então que sofrem mais eh interferência ali.  
**Maicon Barbosa Fiuza:** c\*\*\*\*\*\*.  
**Natan Rodrigues De Oliveira:** E aí a claro é é bem ruinzinha, mano, assim, dá dá muita oscilação, cai uma vez por semana pelo menos, entendeu? Então aqui eu fico totalmente dependente da Vivo. Se a Vivo falhar, acabou. Velho, eu vou ter que ir pro escritório.  
**Maicon Barbosa Fiuza:** Depressão. Ah, eu tô em está de barril aqui. P. Infelizmente também eu tinha a tin antes e a tinha a mesma pegada, era também,  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** só que tinha um ponto no bairro ali que era fibra, eles puxavam os cabos. Aí era bem ruinzinha. Aí mais um refém da vivo aqui também. Quase ficando morto. Refé da vivo. Ah, versão V1, versão V2.  
**Natan Rodrigues De Oliveira:** É, eu vou eu vou abrir, mano. Vou compartilhar a tela aqui só pra gente repassar.  
   
 

### 00:03:33

   
**Natan Rodrigues De Oliveira:** Acho que ninguém mais vai colar ali.  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** Não sei se alguém vai colar, mas a gente sabe mais ou menos por onde ir, né?  
**Maicon Barbosa Fiuza:** sim. Boa,  
**Natan Rodrigues De Oliveira:** A re a re ela tá focada ali na entrega dela e a gente que tá mais corrida aqui com o contract, né?  
**Maicon Barbosa Fiuza:** tá aí.  
**Natan Rodrigues De Oliveira:** Pera aí, cadê? Cadê? Beleza. Eh, adequação MFE. Ah, isso  
**Maicon Barbosa Fiuza:** Foi só aquelas lá de sexta lá que a gente subiu,  
**Natan Rodrigues De Oliveira:** aqui.  
**Maicon Barbosa Fiuza:** que foi a parte do do asset que mudou a URL lá, que agora é tudo por o header,  
**Natan Rodrigues De Oliveira:** Ah, tá,  
**Maicon Barbosa Fiuza:** né, que veio a versão.  
**Natan Rodrigues De Oliveira:** tá.  
**Maicon Barbosa Fiuza:** E teve mais um ajuste que subiu antes, mas eu ã esse daí o Aham.  
**Natan Rodrigues De Oliveira:** Ah, tá.  
**Maicon Barbosa Fiuza:** Mas eu não lembro qual que é.  
**Natan Rodrigues De Oliveira:** É aqui.  
**Maicon Barbosa Fiuza:** Eu eu joguei aí, infelizmente,  
   
 

### 00:04:27

   
**Natan Rodrigues De Oliveira:** Não,  
**Maicon Barbosa Fiuza:** que agora a len não tem nada a ver,  
**Natan Rodrigues De Oliveira:** não,  
**Maicon Barbosa Fiuza:** né, com que eu fiz, mas  
**Natan Rodrigues De Oliveira:** não, mas tá em paz. Tá em paz. Aqui é aqui é um é um épico específico do front.  
**Maicon Barbosa Fiuza:** aí  
**Natan Rodrigues De Oliveira:** Aí eu fico até confuso. Ué, mas você mexeu em cids? Como assim? Não, mas tá em paz. Eu tô tô lembrando agora. Eh,  
**Maicon Barbosa Fiuza:** ahum.  
**Natan Rodrigues De Oliveira:** eu eu puxei esse épico aqui de volta porque eu eu tenho um ajuste para fazer em persons. Eh, e aí eu vou vou aproveitar que o vou aproveitar que o Renato comentou aquilo ali, eu já faço ajuste também para person,  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** que é basicamente colocar aquele retorno lá do Jon V2, sabe?  
**Maicon Barbosa Fiuza:** Ah, se de boas,  
**Natan Rodrigues De Oliveira:** Igual tu fez lá no lá em Assets,  
**Maicon Barbosa Fiuza:** então. Ah,  
**Natan Rodrigues De Oliveira:** né?  
   
 

### 00:05:05

   
**Maicon Barbosa Fiuza:** é seguido o mesmo padrãozinho.  
**Natan Rodrigues De Oliveira:** Boa.  
**Maicon Barbosa Fiuza:** Buenas.  
**Guilherme Malinski:** E aí, galera? Bom, e vocês? Assim já sabe onde que vai tem que fazer o ajuste. Tá bom. Então que bom. Beleza, mano. Tranquilo.  
**Natan Rodrigues De Oliveira:** e fechar ali como é que vai ser esse esse processo de assinatura, eu já consigo implementar e adaptar.  
**Guilherme Malinski:** Tá bom.  
**Natan Rodrigues De Oliveira:** Beleza?  
**Guilherme Malinski:** Da do de assinatura, aquele que a gente conversou de top, né?  
**Natan Rodrigues De Oliveira:** É,  
**Guilherme Malinski:** Tá bom. Tá. Eu vou mandar uma mensagem aqui para ele porque pelo que eu vi ontem ele não tava por aqui.  
**Natan Rodrigues De Oliveira:** beleza.  
**Guilherme Malinski:** Foi por isso que eu não marquei ontem. Aí eu ia ver com ele hoje, mas não achei ele aqui ainda. Então eu mando uma mensagem aqui,  
**Natan Rodrigues De Oliveira:** Não fechou. Quando a gente fechar, eu já começo a implementar.  
**Guilherme Malinski:** Fechou.  
**Natan Rodrigues De Oliveira:** E aí todo esse esses widgets aqui eles já ficam preparados para no esteira, né?  
   
 

### 00:08:03

   
**Natan Rodrigues De Oliveira:** Top para frente, autofin home e por aí vai. E por último, feature de cancelamento de contrato.  
**Maicon Barbosa Fiuza:** Boa. Eu subi o ajuste lá que tu comentou, Anto, que acho que era só um a men, o status que a gente tava mandando pra LAAP ali, né? Quando a gente cancelava ali, tava reject, né? Aí tinha que ser canceled. Aí eu ajustei esse carinha. Aí tu puder dar mais uma revisadinha nele. Vou tentar testar em stre de novo. Tô apanhando um pouco aqui pra minha internet, mas aí eu vou pelo menos rodar mais um teste aí antes de publicar esse cara ali em prod.  
**Natan Rodrigues De Oliveira:** Não fechou. Eu só não tô lembrando onde tá.  
**Maicon Barbosa Fiuza:** Ah, eu te mando o per de novo, bicho.  
**Natan Rodrigues De Oliveira:** Ah, beleza.  
**Maicon Barbosa Fiuza:** É,  
**Natan Rodrigues De Oliveira:** Valeu, valeu.  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** Fechou, gente. Eh, acho que é isso.  
   
 

### 00:08:49

   
**Natan Rodrigues De Oliveira:** Esses épicos aqui estão em andamento. É isso, gente. Alguma pergunta aí?  
**Guilherme Malinski:** Nenhuma. Só vou passar pro Anderson lá, que lá que a gente combinou, tá, Natã? Vou falar que a gente não manja lá de assinatura em massa, assim, de forma automática, né, por um CNPJ. E aí eu vou pedir para ele tentar validar lá. Como eles já vão ter uma agenda contínua aqui que saem para validar algumas coisas, eles já podem descobrir isso também. Beleza?  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Fechou aí, ô Maicon, só para mim pegar aqui do end point de cancelamento lá, você tem algum  
**Maicon Barbosa Fiuza:** Cara,  
**Guilherme Malinski:** ponto,  
**Maicon Barbosa Fiuza:** só a gente só tá ajustando ali o retorno que tá na lap, né, que eu tinha colocado como reject,  
**Guilherme Malinski:** tá?  
**Maicon Barbosa Fiuza:** mas na verdade é cancelled. Aí terminando isso, já tá pronto pra subir ali. Só vou testar mais uma vez em stage, né? Mas aí já vai est  
**Guilherme Malinski:** Beleza. É que se manda re ele descarta o L de lá também.  
**Maicon Barbosa Fiuza:** pronto.  
**Guilherme Malinski:** Aí nós pede tudo de bola. Bele, valeu, mano.  
**Natan Rodrigues De Oliveira:** Olha,  
**Guilherme Malinski:** Valeu, galera.  
**Maicon Barbosa Fiuza:** Tamamos junto.  
**Guilherme Malinski:** Mostraí.  
**Natan Rodrigues De Oliveira:** gente, falou  
**Maicon Barbosa Fiuza:** Falou. M.  
   
 

### A transcrição foi encerrada após 00:09:52

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
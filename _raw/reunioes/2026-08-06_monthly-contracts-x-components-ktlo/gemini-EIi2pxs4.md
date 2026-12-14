# **ð Observações**  

 ago. 6, 2026

## **\[Monthly\] Contracts x Components KTLO**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Monthly\] Contracts x Components KTLO](https://calendar.google.com/calendar/event?eid=M2JxMTZibzRkaGVhc2JvZzM0bWJraXM5b2pfMjAyNjA4MDZUMTIzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?usp=drive_web&tab=t.9luv7g9h1j6w) 

  
  

### **Resumo**

Reunião abordou instabilidades técnicas na migração da V3 com ajustes necessários nos fluxos de pagamentos e contratos.  
  
**Migração V3 e pendências**  
A reunião sobre a migração da V3 foi remarcada para o dia seguinte para garantir melhor compreensão dos processos. A equipe aguarda essa atualização para alinhar a gestão de signatários.  
  
**Falhas técnicas e biometria**  
Problemas na documentoscopia e biometria da Serasa causam instabilidade operacional persistente. O carregamento infinito de SDKs em staging motivou o envio de solicitação técnica aos parceiros.  
  
**Ajustes de pagamentos e contratos**  
A equipe implementou filtros para corrigir a duplicação de dívidas de IPVA e mapeou campos ausentes no payload de contratos. O sistema foi validado em ambiente de testes com sucesso.

  
  

### **Próximas etapas**

  - \[Gabriel Da Costa Alves Junior\] Registrar problemas V3: Anotar as dificuldades enfrentadas com a V3 para esclarecer dúvidas na reunião de amanhã.
  - \[Naomena\] Testar mapeamento Produção: Validar a correção do campo de payload no ambiente de produção para o fluxo da V2.

  
  

### **Detalhes**

  - **Cancelamento e reagendamento da reunião sobre a V3**: Samuel Cezar Da Silva Chagas e Gabriel Da Costa Alves Junior discutem o cancelamento e o reagendamento da reunião sobre a migração para a V3, agora marcada para o dia seguinte ([00:00:47](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.h16u14jllikn)). Há um interesse comum em compreender as mudanças na dinâmica de criação de envelopes e na gestão de signatários, visto que a equipe tem focado na resolução imediata de problemas sem um entendimento aprofundado das novas implementações ([00:01:40](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.npwu6c1jcmud)). Renata Dias Batista confirma que a reunião foi remanejada por Henrique, e o grupo concorda em aguardar pela atualização na data seguinte ([00:02:44](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.hfkanae36r6l)).
  - **Investigação de problemas na documentoscopia e biometria**: Gabriel Da Costa Alves Junior relata problemas contínuos com a documentoscopia da Serasa e a biometria da Único. A investigação da documentoscopia foi inicialmente dificultada pela ausência de logs e dados completos de sessão, o que levou ferramentas de suporte a fornecer informações imprecisas ([00:02:44](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.hfkanae36r6l)) ([00:04:08](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.8drt5kmitl02)). Embora melhorias no código tenham sido realizadas para estabilizar o sistema, a biometria da Serasa apresenta uma taxa de falha elevada, gerando instabilidade na amostra analisada ([00:05:04](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.qbke18m2t)).
  - **Falhas no carregamento de SDKs em ambiente de staging**: Gabriel Da Costa Alves Junior descreve um problema de carregamento infinito ao utilizar o SDK da Serasa no novo fluxo em ambiente de staging ([00:06:05](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.usm1cvqrd9f1)). Apesar de utilizar a versão mais atual do SDK, o sistema não finaliza o processo, diferentemente do que ocorre no fluxo legado, mesmo utilizando o mesmo SDK ([00:07:26](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.d45f25z1v5qy)). Samuel Cezar Da Silva Chagas e Gabriel Da Costa Alves Junior consideram a necessidade de realizar uma sessão técnica conjunta com a Serasa para investigar a discrepância entre os sistemas, sendo que Samuel Cezar Da Silva Chagas informa que um e-mail já foi enviado à Serasa solicitando análise ([00:08:15](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.c252d9pn07yf)).
  - **Ajustes no fluxo de pagamentos de IPVA e dívidas duplicadas**: Samuel Cezar Da Silva Chagas explica a resolução de problemas envolvendo pagamentos de IPVA via Zapay, que apresentavam valores duplicados. A equipe identificou que a unidade de negócios de alto padrão começou a enviar todas as dívidas, incluindo as com status de pendente ou cancelado, que o sistema de Contratos somava incorretamente ([00:09:47](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.ya4ydjon9ya0)) ([00:11:41](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.glklpfl4rhxf)). Para corrigir isso, Samuel Cezar Da Silva Chagas implementou filtros por status de dívida, e Gabriel Da Costa Alves Junior destaca a importância de levar essa mudança de padrão de envio de dados para a reunião do dia seguinte, visto que a alteração não foi comunicada previamente ([00:10:50](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.kx4bz93hbpr8)).
  - **Divergência entre V1 e V2 no payload de contratos**: Samuel Cezar Da Silva Chagas detalha uma falha onde contratos de alto padrão utilizavam a versão V2 do endpoint, enquanto outros utilizavam a V1, resultando em um campo ausente no payload que definia indicadores de cor na interface ([00:11:41](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.glklpfl4rhxf)) ([00:15:06](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.v17g6gnx1cdk)). Esse campo era responsável por sinalizar se o pagamento deveria passar automaticamente ou seguir para a mesa de formalização manual, causando erros na cor exibida aos operadores. Com o suporte de Nathan, o campo foi mapeado na V2 e testes foram realizados com sucesso em staging, restando aguardar o retorno de Naomena sobre o desempenho em produção ([00:12:58](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.79b4oi4bclm0)) ([00:15:06](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.v17g6gnx1cdk)).
  - **Desafios operacionais e instabilidade de sistemas**: Gabriel Da Costa Alves Junior e Samuel Cezar Da Silva Chagas comentam brevemente sobre a dinâmica da equipe, citando o ritmo acelerado de Jorge durante processos de integração e análise de contratos ([00:16:06](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.ryls1cbjumi5)). Adicionalmente, mencionam instabilidades em sistemas como o Deis e ressaltam que problemas na política de Sidney ou nas biometrias impactam diversos serviços conectados, refletindo na operação geral ([00:16:49](https://docs.google.com/document/d/1W1o-Wa6Eu_iXWW1Pnla5L9Btc9JDQoWTq36EIi2pxs4/edit?ouid=108913238464406425154#heading=h.szgn224v72ev)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=pBH5iNINFEOG6Tb7VJnRDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 6, 2026

## **\[Monthly\] Contracts x Components KTLO - Transcrição**

### **00:00:47**

  

**Samuel Cezar Da Silva Chagas:** E aí, Gabriel? Bom dia.

**Gabriel Da Costa Alves Junior:** E aí? Bom

**Samuel Cezar Da Silva Chagas:** Bom dia. Não sei se você viu,

**Gabriel Da Costa Alves Junior:** dia.

**Samuel Cezar Da Silva Chagas:** mas cancelaram essa agenda aqui. Acabaram de cancelar. Tava entrando,

**Gabriel Da Costa Alves Junior:** Eita\!

**Samuel Cezar Da Silva Chagas:** pitou o popup aí.

**Gabriel Da Costa Alves Junior:** Tá bom, tá bom. Mas eu tava curioso para entender

**Samuel Cezar Da Silva Chagas:** Acho que tá tendo. Eu também, cara. tava esperando essa agenda aqui,

**Gabriel Da Costa Alves Junior:** melhor.

**Samuel Cezar Da Silva Chagas:** mas jogaram para amanhã mesmo horário. Acho que é por causa dos beometria que tá rolando. H deve ter colocar

**Gabriel Da Costa Alves Junior:** É o noss que tá mais tá mais dentro dos rolos aí de benef

**Samuel Cezar Da Silva Chagas:** lá

**Gabriel Da Costa Alves Junior:** de Foi mal.

**Samuel Cezar Da Silva Chagas:** de Contracts.

**Gabriel Da Costa Alves Junior:** Minha mente tá meio meio evento. Tô dormindo super mal esses dias.

  
  

### **00:01:40**

  

**Samuel Cezar Da Silva Chagas:** Nossa, aí é ruim.

**Gabriel Da Costa Alves Junior:** Fal mesmo. Você que tá mais no nos aí de contracts. Eh, mas tem pego algumas coisas. Eu tô meio meio, cara, que que essa essa V3 que que ela, rapaz fica trazendo tanto porque são problemas assim que para mim que não tô muito por dentro, é meio meio assim

**Samuel Cezar Da Silva Chagas:** É, eu também não sei, cara. Eu queria,

**Gabriel Da Costa Alves Junior:** aleatório.

**Samuel Cezar Da Silva Chagas:** eu tava bem curioso com essa agenda aqui para ver quais que são os benefícios de migrar paraa V3 ali. Eh, eu acho que teve mudança na dinâmica de criação de envelope,

**Gabriel Da Costa Alves Junior:** Isso aí.

**Samuel Cezar Da Silva Chagas:** eh, na questão de dos signers também, dos envelopes. Então, eu queria bastante entender ali o que que que tá rolando ali de principais mudanças. Eu tô meio perdido também, tô só resolvendo bo, apagando incêndio, mas não tô por dentro do do que tá do que tá sendo implementado, não. Minha esperança é que fique mais claro depois dessa aí,

**Gabriel Da Costa Alves Junior:** Aí é até vou vou

  
  

### **00:02:44**

  

**Samuel Cezar Da Silva Chagas:** depois dessa agenda,

**Gabriel Da Costa Alves Junior:** até ver os problemas que aconteceram. anotar para amanhã tirar dúvida,

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** mas é que os os incêndios estão me cercando aqui.

**Samuel Cezar Da Silva Chagas:** Tão acontecendo aí, né? M.

**Gabriel Da Costa Alves Junior:** Sim.

**Samuel Cezar Da Silva Chagas:** É.

**Gabriel Da Costa Alves Junior:** Documentoscopia tá com problema. Biometria Serasa tá com problema.

**Samuel Cezar Da Silva Chagas:** Nossa.

**Gabriel Da Costa Alves Junior:** Biometria único. Não, a biometria único tá com problema. Mas bom dia,

**Renata Dias Batista:** Bom dia,

**Gabriel Da Costa Alves Junior:** Renata.

**Samuel Cezar Da Silva Chagas:** Bom dia,

**Renata Dias Batista:** gente.

**Samuel Cezar Da Silva Chagas:** Renata. Tudo joia?

**Renata Dias Batista:** Tudo de joia?

**Samuel Cezar Da Silva Chagas:** Eu tava até comentando com o Gabriel, a agenda ela foi para amanhã, né? Ô,

**Renata Dias Batista:** Não

**Samuel Cezar Da Silva Chagas:** acho que acho que o Henrique eh remanejou ela ali,

**Renata Dias Batista:** foi

**Samuel Cezar Da Silva Chagas:** mas a gente já tava aqui dentro, aproveitando para para trocar uma ideia aqui.

  
  

### **00:03:26**

  

**Renata Dias Batista:** entende. Bom, é, eu não cheguei a ver que ele ele é ele faz bem em

**Samuel Cezar Da Silva Chagas:** É, foi agora, logo no na hora do do

**Renata Dias Batista:** cima da hora, né?

**Samuel Cezar Da Silva Chagas:** início,

**Renata Dias Batista:** Ele ele recebe o aviso, falou: "Opara, não vai dar não". E vai. É, então

**Samuel Cezar Da Silva Chagas:** desse jeito aí. Amanhã a gente vê,

**Renata Dias Batista:** beleza.

**Samuel Cezar Da Silva Chagas:** a gente tá curioso para saber da da V3 aí, porque a gente acaba ficando apagando incêndio aqui e não tá muito por dentro, né, do que que mudou ali.

**Renata Dias Batista:** Aham.

**Samuel Cezar Da Silva Chagas:** Mas amanhã a gente

**Renata Dias Batista:** É,

**Samuel Cezar Da Silva Chagas:** atualiza.

**Renata Dias Batista:** esperou até hoje, né? Esperar até amanhã. Tá bom.

**Samuel Cezar Da Silva Chagas:** É um dia mais uma menos.

**Renata Dias Batista:** Sim. Então beleza, até mais então gente.

**Samuel Cezar Da Silva Chagas:** Até mais.

**Gabriel Da Costa Alves Junior:** Так.

**Samuel Cezar Da Silva Chagas:** A documentoscopia tá com problema também.

  
  

### **00:04:08**

  

**Samuel Cezar Da Silva Chagas:** A documentoscopia foi a análise que ele pediu para puxar lá, né?

**Gabriel Da Costa Alves Junior:** É, mas eh além disso,

**Samuel Cezar Da Silva Chagas:** Ah, é outro

**Gabriel Da Costa Alves Junior:** a análise eu fiz,

**Samuel Cezar Da Silva Chagas:** BO.

**Gabriel Da Costa Alves Junior:** puxei aqui. É como é a é o novo fluxo, tem muita coisinha ali. E e o Cláudio ali me levou para uns lados muito errado.

**Samuel Cezar Da Silva Chagas:** Nossa, aí é f\*\*\*,

**Gabriel Da Costa Alves Junior:** Primeiro, eu não,

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** já não já não conhecia a aplicação.

**Samuel Cezar Da Silva Chagas:** Uhum.

**Gabriel Da Costa Alves Junior:** Aí o Cláudio, cara,

**Samuel Cezar Da Silva Chagas:** M.

**Gabriel Da Costa Alves Junior:** por isso que demorou tanto assim, primeiro porque não tinha log, segundo porque não tinha não tinha action, sessões e tudo completas. Então isso não dava insumo suficiente pro Cloud entender as coisas. Aí ele me me ele ele alucinou demais.

**Samuel Cezar Da Silva Chagas:** Não,

**Gabriel Da Costa Alves Junior:** Aí ele montava tudo, olia aquilo, fal assim: "Cara, isso não faz sentido não,

  
  

### **00:05:04**

  

**Samuel Cezar Da Silva Chagas:** não faz sentido,

**Gabriel Da Costa Alves Junior:** pera aí".

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** Aí eu ia fazer investigação. Falou assim: "Não, mas pera aí, tá fal não tá mostrando aqui o que normalmente eu usaria para poder investigar aí Trust e Trush tava fazendo a mesma coisa que eu, que eles estão montando dashboard lá também". Aí eles viram: "Opa, tá faltando log, vamos colocar". Aí colocava log,

**Samuel Cezar Da Silva Chagas:** Hum,

**Gabriel Da Costa Alves Junior:** eu conseguia chegar em algum lugar.

**Samuel Cezar Da Silva Chagas:** entendi.

**Gabriel Da Costa Alves Junior:** Eh, mas agora teve teve nos últimos dias teve e não são tantos tantos casos assim para poder ter uma amostragem grande, mas deu certo. Chegou em várias melhorias de código ali, de coisinhas poucas, mas que tão causando estabilidade, anomalia ao montar esse SDK. E mas é, tá, tá, é que agora não tá mais usando.

**Samuel Cezar Da Silva Chagas:** Amen.

**Gabriel Da Costa Alves Junior:** Mudou para único.

**Samuel Cezar Da Silva Chagas:** Uhum.

**Gabriel Da Costa Alves Junior:** Não, não, pera

**Samuel Cezar Da Silva Chagas:** Mudou. Eu vi que teve uma mudança.

  
  

### **00:06:05**

  

**Gabriel Da Costa Alves Junior:** aí.

**Samuel Cezar Da Silva Chagas:** Acho que voltou 100% pro Seraza. Não foi não. Eu vi ensinar alguma trad, mas não sei se eu tô viajando também.

**Gabriel Da Costa Alves Junior:** É, tá, não tá aqui. É que documentoscopia é só serasa com a

**Samuel Cezar Da Silva Chagas:** Ah,

**Gabriel Da Costa Alves Junior:** biometria.

**Samuel Cezar Da Silva Chagas:** verdade.

**Gabriel Da Costa Alves Junior:** Então, mas não tá tá 50% lá não tá passando não.

**Samuel Cezar Da Silva Chagas:** Hum. É um índice alto, né?

**Gabriel Da Costa Alves Junior:** é que o o fluxo em si não tá não nem se compara com outros, mas já, por exemplo, essa semana foram tento e não foram

**Samuel Cezar Da Silva Chagas:** Угуm.

**Gabriel Da Costa Alves Junior:** 90 que não passaram. Eh, aí analisei, aí entrei, abri sessão, várias sessões, sessão, mas deu assim, tem algumas sugestões agora que para mim fazem mais sentido da divul aí, biometria eh da Únicon. A a biometria do Serasa não tá carregando nesse novo fluxo, ele fica com load infinito lá.

**Samuel Cezar Da Silva Chagas:** Mas isso tá para todos ou para uma

  
  

### **00:07:26**

  

**Gabriel Da Costa Alves Junior:** Cara, eu fiz em staging,

**Samuel Cezar Da Silva Chagas:** parte?

**Gabriel Da Costa Alves Junior:** eu fiz uma pancada de teste. Não tá carregando geometria, cara. Aham.

**Samuel Cezar Da Silva Chagas:** É mesmo que é aquele que é igual aqueles vídeos

**Gabriel Da Costa Alves Junior:** Fica no load infinito.

**Samuel Cezar Da Silva Chagas:** que o Ronaldo trouxe ali. O Nossa,

**Gabriel Da Costa Alves Junior:** É o

**Samuel Cezar Da Silva Chagas:** então tá acontecendo geral. Achei que era para uma pequena amostragem.

**Gabriel Da Costa Alves Junior:** assim staging aconteceu em todos os testes que eu fiz.

**Samuel Cezar Da Silva Chagas:** Nossa.

**Gabriel Da Costa Alves Junior:** Só que só que o que é pior primeiro atualizei versão stage dos dois, beleza? Tá na versão mais atual, tá acontecendo.

**Samuel Cezar Da Silva Chagas:** Uhum.

**Gabriel Da Costa Alves Junior:** Então quando entra a gente baixa o SDK do Serasa e depois disso o SDK do Serasa baixa os SDKs que ele usa.

**Samuel Cezar Da Silva Chagas:** Que é o FaceT, tal, tal,

**Gabriel Da Costa Alves Junior:** É,

**Samuel Cezar Da Silva Chagas:** tal.

**Gabriel Da Costa Alves Junior:** nisso ele não termina. E enquanto ele faz isso,

  
  

### **00:08:15**

  

**Samuel Cezar Da Silva Chagas:** Hum.

**Gabriel Da Costa Alves Junior:** fica lá o loading, não termina não. Só que termina de baixar lá no no nos quando você olha no network lá, todos os recursos baixam, só que o loading não para.

**Samuel Cezar Da Silva Chagas:** Entendi. Que isso, cara?

**Gabriel Da Costa Alves Junior:** Só que só no fluxo novo,

**Samuel Cezar Da Silva Chagas:** Entendi.

**Gabriel Da Costa Alves Junior:** no fluxo legado,

**Samuel Cezar Da Silva Chagas:** Que estranho.

**Gabriel Da Costa Alves Junior:** o mesmo SDK, na mesma versão não tem esse problema.

**Samuel Cezar Da Silva Chagas:** Hum. Será que é alguma coisa ali no front

**Gabriel Da Costa Alves Junior:** Então,

**Samuel Cezar Da Silva Chagas:** end?

**Gabriel Da Costa Alves Junior:** mas ó, esse load ele é do SDK, mas o SDK tá tá funcionando diferente nos dois fluxos. Então,

**Samuel Cezar Da Silva Chagas:** Uhum. Que doideira,

**Gabriel Da Costa Alves Junior:** nem o Cláudi um dia inteiro ele ele conseguiu achar.

**Samuel Cezar Da Silva Chagas:** cara.

**Gabriel Da Costa Alves Junior:** Imagino. É, esse cara é é no Serasa, mas é com a gente também. Alguma coisa nossa não tá batendo com neles

**Samuel Cezar Da Silva Chagas:** Às vezes vai ter que rolar alguma sessão igual foi aquele dia ali,

  
  

### **00:09:04**

  

**Gabriel Da Costa Alves Junior:** aí.

**Samuel Cezar Da Silva Chagas:** logo no início, uma das primeiras sessões que eu vi com Seraz ali, que eles entraram com a gente, foram te guiando ali no código. Você lembra que teve, Será que vai precisar rolar isso?

**Gabriel Da Costa Alves Junior:** Eh,

**Samuel Cezar Da Silva Chagas:** Porque não faz sentido funcionar em um e não funcionar em outro,

**Gabriel Da Costa Alves Junior:** né?

**Samuel Cezar Da Silva Chagas:** cara.

**Gabriel Da Costa Alves Junior:** É capaz. É capaz. É capaz. que que que eles pensam até porque de desde ontem também eles não deram

**Samuel Cezar Da Silva Chagas:** Eles responderam hoje,

**Gabriel Da Costa Alves Junior:** resposta.

**Samuel Cezar Da Silva Chagas:** falaram que tá que estão analisando do lado deles ali, mandaram um e-mail hoje.

**Gabriel Da Costa Alves Junior:** Ah, hoje ah,

**Samuel Cezar Da Silva Chagas:** É,

**Gabriel Da Costa Alves Junior:** tá dor que você já tinha mandado, né?

**Samuel Cezar Da Silva Chagas:** é.

**Gabriel Da Costa Alves Junior:** Então, aí estamos nessa, cara. Coisas misteriosas aí. Isso que eu

**Samuel Cezar Da Silva Chagas:** Nossa, né? Ontem eu fiquei preso no BOPE, praticamente a tarde inteira.

  
  

### **00:09:47**

  

**Gabriel Da Costa Alves Junior:** odeio.

**Samuel Cezar Da Silva Chagas:** Ainda tá aberto o BOPE, cara. aquele lance dos valores duplicados, do não pagamento do IPVA no Zapay, acabou que a gente teve que fazer dois ajustes aqui em

**Gabriel Da Costa Alves Junior:** É, eu acab eu eu não consegui acompanhar, cara.

**Samuel Cezar Da Silva Chagas:** contracts.

**Gabriel Da Costa Alves Junior:** Mas eh, então tinha, mas era são ajustes que a gente fez para poder interpretar ajuste no bloquinho ou não tava coisa errada do nosso lado mesmo?

**Samuel Cezar Da Silva Chagas:** Um ajuste a gente fez para poder interpretar um ajuste que a BU de alto fez. a de alto que lança os débitos na LAP,

**Gabriel Da Costa Alves Junior:** Hum.

**Samuel Cezar Da Silva Chagas:** no fluxo deles.

**Gabriel Da Costa Alves Junior:** Tá.

**Samuel Cezar Da Silva Chagas:** E a e aí esses débitos chegam aqui pra gente, a gente simplesmente somava os débitos e repassava pro banquinho. Só que tinham alguns débitos que vinham com status, status pend, status cancelado, status pago e a gente não filtrava.

**Gabriel Da Costa Alves Junior:** Hum.

**Samuel Cezar Da Silva Chagas:** E aí eh somava tudo e mandava,

**Gabriel Da Costa Alves Junior:** Somava tudo.

**Samuel Cezar Da Silva Chagas:** independente se tivesse cancelado e tal.

  
  

### **00:10:50**

  

**Gabriel Da Costa Alves Junior:** Esse é novo no no na BU.

**Samuel Cezar Da Silva Chagas:** E aí eu precisei fazer isso é novo.

**Gabriel Da Costa Alves Junior:** Então,

**Samuel Cezar Da Silva Chagas:** Novo na

**Gabriel Da Costa Alves Junior:** e não, pera, e não e pera.

**Samuel Cezar Da Silva Chagas:** bu.

**Gabriel Da Costa Alves Junior:** A BU fez isso. E, ó, é uma coisa importante para falar amanhã, já vou anotar aqui. era conhecido que era pra gente fazer esse essa essa consideração, porque se a BU passou a mandar status, ó, se esse problema é recente, provavelmente a EBU não mandava todos os a as dívidas,

**Samuel Cezar Da Silva Chagas:** Hum.

**Gabriel Da Costa Alves Junior:** ela mandava só as dívidas ativas.

**Samuel Cezar Da Silva Chagas:** É, suspende. Exatamente.

**Gabriel Da Costa Alves Junior:** Então, se ela passou a mandar todas aí,

**Samuel Cezar Da Silva Chagas:** E não avisou a gente vai estourar o problema.

**Gabriel Da Costa Alves Junior:** aí, aí é complicado,

**Samuel Cezar Da Silva Chagas:** Ah,

**Gabriel Da Costa Alves Junior:** cara.

**Samuel Cezar Da Silva Chagas:** exatamente isso aí.

**Gabriel Da Costa Alves Junior:** Mas isso seria, mas como isso duplicava? Ela não dava a mesma dída duas vezes.

  
  

### **00:11:41**

  

**Samuel Cezar Da Silva Chagas:** Ué, duplicar. Ah, tá. Não, aí esse problema eu não sei. Ficou, não ficou claro pra gente. Isso foi um ajuste direto lá na BU.

**Gabriel Da Costa Alves Junior:** Так.

**Samuel Cezar Da Silva Chagas:** A BU eh, persistindo esses dados na LP. E aí tinha algum problema lá que eles estavam duplicando. Mas não sei qual foi a solução. Isso daí não passaram pra gente não. Só passaram que resolveram, que não tava mais duplicado e que agora a gente precisava considerar o status ali. Mas beleza, ficou assim. E o outro ponto é que a gente eh quando chama o banquinho desse fluxo novo de alta, a gente chama o end point V2 para criar application. Os contratos de alto que são originados lá chamam a V1.

**Gabriel Da Costa Alves Junior:** Ка.

**Samuel Cezar Da Silva Chagas:** E nesse nessa no objeto de payload da V1 para V2, estava faltando nós mapearmos aqui em Contracts um campo que não tava indo. E esse campo que é relacionado a débito também fazia com que a tela lá em BSP Contracts ficasse verde ou vermelha, o que indicava pros operadores se tinha ou não que ir pra mesa de formalização.

  
  

### **00:12:58**

  

**Samuel Cezar Da Silva Chagas:** Aí a gente mapeou esse campo novo no V2 aqui, passamos e agora tô na pendência de alguém testar para mim que em stage a gente conseguiu testar, deu certo, mas em Prod eu tô esperando a naomena lá, né?

**Gabriel Da Costa Alves Junior:** Uhum.

**Samuel Cezar Da Silva Chagas:** eh me dá um um retorno aqui, tá? Desde em outro em

**Gabriel Da Costa Alves Junior:** Isso só mudava a curva ou ou e induzia o o consultor a

**Samuel Cezar Da Silva Chagas:** pródio. É,

**Gabriel Da Costa Alves Junior:** mandar?

**Samuel Cezar Da Silva Chagas:** isso mudava a cor e eles trabalham com essas cores lá para cair pra mesa de formalização ou para passar direto os pagamentos. Então isso altera no fluxo deles lá. Eu não sei a fundo o que o que que é, mas é essa parte da cor estar verde ou vermelha que estava fazendo falhar a última ponta de do IPVA ser pago na Zay ou não, entendeu? No final das contas estava relacionado a isso.

**Gabriel Da Costa Alves Junior:** uma cor muda tudo.

**Samuel Cezar Da Silva Chagas:** É uma

**Gabriel Da Costa Alves Junior:** Aí, por exemplo,

**Samuel Cezar Da Silva Chagas:** coro

**Gabriel Da Costa Alves Junior:** não precisa, ó, sei lá, não precisava pagar nada.

  
  

### **00:14:05**

  

**Gabriel Da Costa Alves Junior:** Ou se precisasse pagar, não, se se precisasse pagar e tivesse verde, não ia pagar porque não ia pra formalização,

**Samuel Cezar Da Silva Chagas:** isso aí. Tinha que precisar apagar e estar vermelho.

**Gabriel Da Costa Alves Junior:** não ia pra mesa.

**Samuel Cezar Da Silva Chagas:** Por estar chegando verde,

**Gabriel Da Costa Alves Junior:** Tá bom.

**Samuel Cezar Da Silva Chagas:** o pessoal passava direto. Acho que parece que tem alguma etapa mais manual nessa nesse pagamento da ZPI aí. Aí quando tá vermelho cai pra formalização manual, pessoal vai ver ali o valor de PVA, se tá tudo certinho e fazer o pagamento para Zapay. Foi o que eu meio que entendi, sabe? que ficar vermelho direciona para um fluxo mais manual ali que vai cair na ZI. Mas enfim, é,

**Gabriel Da Costa Alves Junior:** Tá bom.

**Samuel Cezar Da Silva Chagas:** não tá tão claro na minha cabeça também essa ponta final ali, não. Mas passaram pra gente que a tela deveria estar ficando vermelho, estava ficando verde. Aí, Gente, foi por que que tá ficando verde, não tá ficando vermelha. Aí lá na na sala do BOP analisamos, analisamos,

  
  

### **00:15:06**

  

**Gabriel Da Costa Alves Junior:** Так.

**Samuel Cezar Da Silva Chagas:** vimos que ali que os contratos de alto todos ficavam certo, aí a gente ficou incado. Por que que os de alto ficam certos e os nossos ficam errados? Chegamos na na descoberta de que eles batem no V1 e a gente no V2. Aí fomos chegando perto e aí no final vimos que o objeto de payload ali de V1 e V2 estava um pouquinho diferente entre nós e eles. Não, Nathan salvou, viu? O Natan já conhecia mais ou menos esse fluxo. Aí a gente puxou ele ali, ele deu uma salvada boa. Já já foi mais ou menos direto no ponto ali onde

**Gabriel Da Costa Alves Junior:** A gente até poderia chegar,

**Samuel Cezar Da Silva Chagas:** que

**Gabriel Da Costa Alves Junior:** mas a gente ia ter que fazer, puxar um da meada ali e entender essa aplicação de alto de

**Samuel Cezar Da Silva Chagas:** exato.

**Gabriel Da Costa Alves Junior:** do de alto que e olhar para esse campinho. Puxa

**Samuel Cezar Da Silva Chagas:** É,

**Gabriel Da Costa Alves Junior:** vida,

**Samuel Cezar Da Silva Chagas:** foi eu, ele e o e o Jorge olhando.

  
  

### **00:16:06**

  

**Samuel Cezar Da Silva Chagas:** O Jorge é doidão.

**Gabriel Da Costa Alves Junior:** já cara,

**Samuel Cezar Da Silva Chagas:** Ele é doidaço. Eu fico, desespia lá, lá

**Gabriel Da Costa Alves Junior:** eu atuei esses fim de mês aí para para poder fazer onboard em tudo.

**Samuel Cezar Da Silva Chagas:** na

**Gabriel Da Costa Alves Junior:** Jorge acelerado,

**Samuel Cezar Da Silva Chagas:** Ele é malucão.

**Gabriel Da Costa Alves Junior:** malucão.

**Samuel Cezar Da Silva Chagas:** É,

**Gabriel Da Costa Alves Junior:** Ele manda um contrato, 2 minutos depois ele manda o mesmo contrato.

**Samuel Cezar Da Silva Chagas:** é. Tá errado. Ai,

**Gabriel Da Costa Alves Junior:** Vai,

**Samuel Cezar Da Silva Chagas:** meu Deus.

**Gabriel Da Costa Alves Junior:** vai. Mas beleza, cara.

**Samuel Cezar Da Silva Chagas:** Não, boa. É, vamos lá. Vamos seguindo aqui.

**Gabriel Da Costa Alves Junior:** Vamos

**Samuel Cezar Da Silva Chagas:** Esperar essa agenda amanhã ali, ver o que que vai dar, né?

**Gabriel Da Costa Alves Junior:** maravilha.

**Samuel Cezar Da Silva Chagas:** Ih, já abriram um bop ali para esse aprovação da política de

**Gabriel Da Costa Alves Junior:** Valeu,

  
  

### **00:16:49**

  

**Samuel Cezar Da Silva Chagas:** cont. Ah, não, é outra coisa. Vixe, agora de alto. Parece que Deis tá bem bugado ali hoje, hein?

**Gabriel Da Costa Alves Junior:** então. E quando fala política,

**Samuel Cezar Da Silva Chagas:** É.

**Gabriel Da Costa Alves Junior:** eh,

**Samuel Cezar Da Silva Chagas:** afeta tudo,

**Gabriel Da Costa Alves Junior:** é,

**Samuel Cezar Da Silva Chagas:** né?

**Gabriel Da Costa Alves Junior:** é como tá concentrando política de Sidney, coitada deles. Eh,

**Samuel Cezar Da Silva Chagas:** É

**Gabriel Da Costa Alves Junior:** tudo passa por lá. Então,

**Samuel Cezar Da Silva Chagas:** nossa,

**Gabriel Da Costa Alves Junior:** se der algum problema na biometria nossa, vai reflete lá.

**Samuel Cezar Da Silva Chagas:** reflete lá, né?

**Gabriel Da Costa Alves Junior:** Se lá tiver com problema, reflete também.

**Samuel Cezar Da Silva Chagas:** Humum.

**Gabriel Da Costa Alves Junior:** Então, mas pelo que eu vi aqui, os nossos números estão

**Samuel Cezar Da Silva Chagas:** É, eu vi que você comentou ali mesmo.

**Gabriel Da Costa Alves Junior:** bons.

**Samuel Cezar Da Silva Chagas:** Não, mas é isso. Beleza, Gabriel. Daqui a pouco a gente encontra na dele, ali, então.

**Gabriel Da Costa Alves Junior:** Valeu, valeu.

**Samuel Cezar Da Silva Chagas:** Valeu, falou. Так.

  
  

### **A transcrição foi encerrada após 00:17:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
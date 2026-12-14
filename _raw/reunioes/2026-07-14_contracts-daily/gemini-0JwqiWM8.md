# **ð Observações**  

 jul. 14, 2026

## **\[Contracts\] Daily**

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MTRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?usp=drive_web&tab=t.sne0oicgqw2q) 

  
  

### **Resumo**

Reunião abordou atualizações de fluxos, validação de assinaturas, configurações técnicas e priorização crítica de correções operacionais.  
  
**Fluxos e Termos CCKS**  
Implementados ajustes na esteira de auto equity para processar dados existentes. Decisão tomada de aguardar retorno de férias para finalizar assinatura do novo termo CCKS.  
  
**Configurações e Orquestração**  
Debatida a necessidade de testes na versão 3 em staging e alinhamento do fluxo de orquestração. Fluxos de CCB mãe e débitos exigem validação técnica adicional.  
  
**Priorização de Contratos**  
Identificada falha crítica no envio de contratos para o Servicing que impacta a esteira de crédito. Sugerida abertura de Business Operations Problem para priorizar a correção.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Validar fluxo: Confirmar com o desenvolvedor do time NR se o fluxo de CCB mãe e reestruturação foi totalmente testado e validado.
  - \[Renata Dias Batista, Renato Filippelli\] Alinhar fluxo: Realizar uma reunião para desenhar o fluxo de alteração de passos do orquestrador.
  - \[Guilherme Malinski, Maicon Barbosa Fiuza, Renato Filippelli\] Testar débitos: Validar o fluxo de débitos em contracts e sua integração com o backoffice do banco em ambiente de staging.
  - \[Guilherme Malinski\] Solicitar massa: Abrir uma thread temporária para solicitar a preparação da massa de dados com débitos para teste.
  - \[Henrique\] Investigar contratos: Priorizar e investigar o bug que impede a subida de contratos no servicing.
  - \[Guilherme Malinski\] Avaliar chamado: Verificar com Anderson o status do bug de contratos e avaliar a abertura de um chamado de prioridade de negócios.

  
  

### **Detalhes**

  - **Atualizações de Fluxo e Esteira de Auto Equity**: Maicon Barbosa Fiuza informou sobre evoluções nos envios de dados, tratando especificamente do DDI +55, e Renato Filippelli confirmou que a equipe está testando fluxos da nova esteira de auto equity e reestruturação. Foi identificado que, como os dados persistidos podem vir com configurações diferentes para clientes existentes, ajustes foram necessários e já implementados no ambiente de produção ([00:02:56](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.a2j1cakx4foz)).
  - **Status da Assinatura do Termo CCKS**: Maicon Barbosa Fiuza comunicou que a equipe de CCKS cancelou um termo anterior e gerou um novo documento. Guilherme Malinski confirmou a validação do novo termo, mas ressaltou que a assinatura está pendente devido às férias de Júlia, que retorna apenas no dia 21 de agosto ([00:02:56](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.a2j1cakx4foz)). A decisão foi aguardar o retorno da pessoa para finalizar o processo, sendo que a habilitação da funcionalidade já foi validada ([00:04:50](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.uwthbgpz1u2f)).
  - **Verificação da Flag V3 em Staging**: Maicon Barbosa Fiuza questionou sobre a flag da versão 3 em staging estar desligada, visto que os testes estavam sendo direcionados para a versão 1. Renato Filippelli e Maicon Barbosa Fiuza discutiram a configuração do produto auto equity e a necessidade de realizar testes adequados no ambiente de staging para garantir o funcionamento correto ([00:05:25](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.lv5r74dxrsvr)).
  - **Alinhamento sobre Fluxo de Orquestração**: Renata Dias Batista levantou um ponto sobre a definição dos passos e a função do orquestrador, mencionando a necessidade de maior clareza sobre o que compõe um "passo" (step) no processo. Renato Filippelli sugeriu uma reunião específica entre a equipe para desenhar o fluxo e alinhar os impactos, evitando envolver outras pessoas desnecessariamente neste estágio inicial ([00:06:22](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.785zo3sh5oys)).
  - **Fluxo de CCB Mãe e Reestruturação**: Guilherme Malinski detalhou o funcionamento da estrutura de CCB mãe para todos os produtos que passam pelo contrato, incluindo o cenário de top-up e reestruturação. Guilherme Malinski explicou que, ao quitar um contrato anterior e gerar um novo, a estrutura reaproveita o gravame da mãe e ressaltou a necessidade de validar esse fluxo com o time responsável pelas novas liberações para garantir que não haja impedimentos técnicos ([00:08:21](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.u5uxw2qb11os)).
  - **Testes do Fluxo de Débitos no Contracts**: Guilherme Malinski expressou a necessidade de testar como os débitos são processados no sistema Contracts e transmitidos ao banco para garantir visibilidade no back office. Foi decidido que Guilherme Malinski organizará uma agenda com André Neri e Anderson para validar esse fluxo em staging, com a sugestão de Renato Filippelli de preparar uma massa de dados antecipadamente para simular o processo de forma eficiente ([00:12:35](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.5zafxjlkfegz)).
  - **Priorização da Correção de Contratos em Servicing**: Guilherme Malinski relatou um problema crítico onde contratos não estão sendo enviados para o Servicing, fazendo com que, ao retornar para a esteira de crédito, o sistema trate o cliente como um lead que não contratou crédito, o que permite novas contratações indevidas e prejudica a experiência do cliente. Renato Filippelli sugeriu a abertura de um Business Operations Problem (BOP) para garantir que o tema receba a devida atenção e priorização, visto que a falha afeta a jornada do cliente e a integridade da operação ([00:14:37](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.j1uiz6lfrozn)) ([00:16:22](https://docs.google.com/document/d/1oN_fPxpETXwaqtaDApZvur6OZjcxM5-BP-g0JwqiWM8/edit?ouid=108913238464406425154#heading=h.ol58qtex448c)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=YHbp8hnVQYXSSJ5TS0P0DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 14, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:07**

  

**Guilherme Malinski:** E aí, Renato?

**Renato Filippelli:** Beleza.

**Guilherme Malinski:** Beleza,

**Renato Filippelli:** Você tá frio,

**Guilherme Malinski:** muito frio aí ou não?

**Renato Filippelli:** hein,

**Guilherme Malinski:** p\*\*\*\*,

**Renato Filippelli:** velho?

**Guilherme Malinski:** mano, ontem bateu 5 gra aqui na minha cidade, mano.

**Renato Filippelli:** Caraca, da onde você é mesmo?

**Guilherme Malinski:** Su de São Rock.

**Renato Filippelli:** Nossa, aqui bateu nove.

**Guilherme Malinski:** Ontem ficou muito frio.

**Renato Filippelli:** Eu tô

**Guilherme Malinski:** Ontem de noite, eu tava que eu tava era umas 9:30, já tava uns 8 gra. Aí de madrugada fez 5 grau,

**Renato Filippelli:** chorando.

**Guilherme Malinski:** cara. Eu acordei para ir no banheiro de 5 gra. Você tá louco? É muito frio, mano. Aqui venta para c\*\*\*\*\*\* também. Meu quarto é muito gelado o dia inteiro, mano. Não bate um sol aqui no no meu quarto. Você é louco.

**Renato Filippelli:** Eu tô em Guarulhos hoje, né? Eu moro em São Paulo, na região da saúde, e meus pais em Guarulhos.

  
  

### **00:01:54**

  

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** Aí eu tô, a gente tá cuidando do meu pai, ele tem uns problemas de saúde e a gente fica revesando, eu meus irmãos de dormir aqui. Aí na sacada, p\*\*\*, tá até aberta a janela, deixa eu fechar um pouquinho. Mas ela ela vaza,

**Guilherme Malinski:** Esse vento gelado aí, pô.

**Renato Filippelli:** sabe? Acaba vazando um pouco,

**Guilherme Malinski:** Imagina.

**Renato Filippelli:** né? Porque tem as prestas aqui, não veda perfeitamente,

**Guilherme Malinski:** Sim.

**Renato Filippelli:** mas eu tô com três meias e e a toca.

**Guilherme Malinski:** Você é louco. Eu tô morrendo de frio também, man.

**Renata Dias Batista:** Bom dia.

**Guilherme Malinski:** E aí,

**Renato Filippelli:** Bom

**Guilherme Malinski:** Relê?

**Renata Dias Batista:** Joia. Bom dia,

**Renato Filippelli:** dia.

**Guilherme Malinski:** E aí, Mar?

**Renata Dias Batista:** Michel.

**Guilherme Malinski:** Belê,

**Maicon Barbosa Fiuza:** tá com muito

**Renato Filippelli:** Tá

**Maicon Barbosa Fiuza:** frouquinha

**Guilherme Malinski:** p\*\*\*\*.

**Renato Filippelli:** frio.

**Maicon Barbosa Fiuza:** até no fundo.

**Guilherme Malinski:** E bora aí.

  
  

### **00:02:56**

  

**Guilherme Malinski:** O Henrique não vem. Eu acho ele recusou aenda. Acho que dá pra gente começar já.

**Maicon Barbosa Fiuza:** manda mando hoje.

**Renata Dias Batista:** Pode mandar aí, por favor.

**Maicon Barbosa Fiuza:** Qu nas evoluções tem aqui com relato tratar DDI mais 55 envio.

**Renato Filippelli:** Boa. Esse aí o pessoal testando algum fluxo do da nova esteira de autoecut reestruturação. É como a gente tá usando, como o cliente já existe e os dados eh persistidos podem ser da person, ele acaba vindo com uma configuração diferente que esse mais aí tava quebrando. Eu fiz esse ajuste, na verdade eu já subi para prod. Depois eu movo ele.

**Maicon Barbosa Fiuza:** Pode mandar pra dona aqui. Boa. Esses dois estão

**Renato Filippelli:** Pode.

**Maicon Barbosa Fiuza:** com boa. Ontem o pessoal da CCKS já cancelou o outro termo lá. Aí já gerei o novo, mandei pro Gui e eu acho que o Gui também mandou já pro pessoal de é legal, né? Acho que é liga para para lidar novamente ali para poder

  
  

### **00:04:50**

  

**Guilherme Malinski:** Boa, mano.

**Maicon Barbosa Fiuza:** acenar.

**Guilherme Malinski:** Eles validaram. Só que a Júlia tá de férias, mano. Você acredita? p\*\*\* que pariu. E eu não sei quando que ela volta,

**Maicon Barbosa Fiuza:** Ai que tristeza.

**Guilherme Malinski:** mano. Parece que ela volta daqui duas semanas.

**Maicon Barbosa Fiuza:** Caraca.

**Guilherme Malinski:** Deixa eu só confirmar aqui. Ela volta no dia 21.

**Maicon Barbosa Fiuza:** Putz.

**Guilherme Malinski:** ali. Eu acho que não vence até lá não,

**Maicon Barbosa Fiuza:** Não, não.

**Guilherme Malinski:** né?

**Maicon Barbosa Fiuza:** Esse daqui vence só dia,

**Renato Filippelli:** M.

**Maicon Barbosa Fiuza:** é mês oito, né? Eu vou dar o dia certinho,

**Guilherme Malinski:** Tá.

**Maicon Barbosa Fiuza:** mas eu sei que é em

**Guilherme Malinski:** É, ela volta ali no dia 21,

**Maicon Barbosa Fiuza:** agosto.

**Guilherme Malinski:** pelo que eu vi aqui. Aí, infelizmente vai ter que dar uma segurada aí só até ela voltar dia 21 ali.

**Maicon Barbosa Fiuza:** Boa,

  
  

### **00:05:25**

  

**Guilherme Malinski:** Mas eles já validaram o termo, tá tudo certinho ali.

**Maicon Barbosa Fiuza:** boa.

**Guilherme Malinski:** Agora eles concordam lá com a habilitação da feature pro nome da Júlia e só esperar ela voltar para assinar mesmo.

**Maicon Barbosa Fiuza:** Boa, mano. Pô, eu vou subir esse cara aqui à tarde. Eu tava terminando esse cara aqui. Aí eu vou subir esse daqui e ficar de olho. Ele tá desligado. Então o ideal é que não ocorra nada ali, mas só para ficar de olho, ver se não vai dar ruim. Aí, esse daqui vou subir, vou testar em staging aí. Renato, uma dúvida. Eu acho que tá desligado, né, a flag do da V3 stagem, né? Não sei se eu tô viajando, mas eu tava tentando testar de manhã, aí eu vi que tava indo sempre para V1. Tem bel, a gente ligar ela pelo menos em stage,

**Renato Filippelli:** Não, qual que é o produto?

**Maicon Barbosa Fiuza:** cara. Eu vou pegar o nome da Flex certinho para te mandar, mas eu

  
  

### **00:06:22**

  

**Renato Filippelli:** Não, a flag eu eu sei.

**Maicon Barbosa Fiuza:** já

**Guilherme Malinski:** У

**Renato Filippelli:** Mas o produto qual que você tá testando?

**Maicon Barbosa Fiuza:** tô gerando, é, pode testar com qualquer um, né? Mas eu tô gerando os ar lá para que esse link aqui, ó, do auto equity aqui.

**Renato Filippelli:** É o novo autoact.

**Maicon Barbosa Fiuza:** First, é,

**Renato Filippelli:** É o boom,

**Maicon Barbosa Fiuza:** acho que vai first logo valeu

**Renato Filippelli:** é o produto autoect mesmo. Eu já faço isso.

**Maicon Barbosa Fiuza:** demais. Aí tem a da R e eu acho que ainda não tá aparecendo aqui na no a história.

**Renata Dias Batista:** Eh, esse aí eu tô conversando ali com os meninos para poder fechar o o Spike. E aí eu acho que tá tendo ali uma confusãozinha ali entre os os o que que é STEP, o que que não é, o que que o orquestrador vai fazer, que que não vai. Eh, o Renato sinalizou ali pra gente fazer uma conversa, aí a gente conversa com todo mundo, Renato, que tá ali conversando, os quatro.

**Renato Filippelli:** Hum. Hum. Não, po ser só nós dois ou só nós três aqui por enquanto.

  
  

### **00:07:28**

  

**Renata Dias Batista:** Tá.

**Renato Filippelli:** Vamos, vamos manter com a gente.

**Renata Dias Batista:** Eh,

**Renato Filippelli:** Não vamos envolver eles

**Renata Dias Batista:** porque o que eu entendo ali que precisa de mudar de passos é só aquele último lá que você viu,

**Renato Filippelli:** não.

**Renata Dias Batista:** porque hoje ele já já começa terminando, né? E aí seria só aquele último. No resto não precisa de mexer nos nos eventos agora.

**Renato Filippelli:** É que muda um pouco a forma de como o processo funciona, sabe? Eu queria dar uma repassada justamente nesse ponto, se a gente tá prevendo todos os impactos ali. Aí a gente na agenda a gente desenha um fluxo.

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** Acho que fica mais

**Renata Dias Batista:** Tá beleza.

**Renato Filippelli:** claro.

**Renata Dias Batista:** Eu acho que você tem um horário assim umas duas 2:30 mais ou menos. se eu consigo marcar aqui. Então,

**Renato Filippelli:** Pode pegar um horário livre

**Renata Dias Batista:** beleza.

**Renato Filippelli:** aí.

**Renata Dias Batista:** Então é isso.

**Maicon Barbosa Fiuza:** Que quadro é isto?

**Guilherme Malinski:** Boa, galera. Eu tenho um ponto e uma dúvida.

  
  

### **00:08:21**

  

**Guilherme Malinski:** Ontem eu tive uma agenda lá pra gente ligar o perfil de CCB mãe para todo mundo, tanto para quem tem cartão tanto para quem não tem. E aí eles levantaram uma preocupação lá que é esse fluxo aqui que eu tinha desenhado, ó. Deixa eu só pegar ele aqui para mostrar para vocês que é esse

**Renato Filippelli:** F.

**Guilherme Malinski:** aqui, ó. Compartilhar a tela. Eh, ver se eu ten um desenho melhor aqui. Não, vou tirar esse aqui, senão ele vai atrapalhar. E esse aqui também. Boa. Que é nesse cenário aqui, tá? Então, vamos pensar o seguinte. Esse cliente ele pode ou não ter um contrato de cartão vinculado aqui a essa CCB mãe dele. O contrato de cartão ele pouco importa aqui pra estrutura de CCB mãe. Ele nasceu com essa ideia de CCB mãe, mas para esse futuro que a gente tá prevendo aqui para todos os produtos que estão passando por contracts todos vão ter ali a CCB mãe para autoecity, tá? Então aqui pouco importa se tem ou não um cartão, mas uma vez que ele tem uma CCB mãe e ele tem uma primeira operação de crédito, ou seja, um first law line autoe equity, ele vai gerar uma CCB filhote vinculada a essa mãe aqui.

  
  

### **00:09:30**

  

**Guilherme Malinski:** Beleza? O problema é em Topap. Em top eles estão seguindo um modelo que é o seguinte, é sempre reestruturação para essa primeira entrega. Eles sempre vão fazer o quê? vão. Então, só para continuar aqui, para não embaralhar as coisas, tá? Eu contratei um first low, eu tenho lá uma linha de crédito, uma operação que eu pedi lá 30.000, eu vou pagar 60 parcelas de 30.000, por exemplo. Beleza? E aí é esse contratinho de CCB filhote aqui. Se ele volta de novo aqui na nossa esteira, ele quer mais dinheiro, ou seja, p\*\*\* cara, eu quero mais R$ 10, R$ 5.000 ali, eu quero incluir um top. A gente faz uma reestruturação. O que que é uma reestruturação? A gente quita aquele contrato primeiro que ele entrou, só o contrato e gera um novo, acrescentando o valor adicional que ele pediu e fazendo um novo plano de parcelas tudo junto nisso daí para ele quitar. E uma vez que isso acontece na estrutura de CCB mãe, a gente reaproveita o gravame da mãe.

  
  

### **00:10:34**

  

**Renato Filippelli:** H

**Guilherme Malinski:** Então o que que a gente não pode fazer? Eu não sei se é aqui, tá? Mas a gente, uma vez que a gente vai quitar esse IQ interno que a gente tem aqui, que é esse contrato, e vai gerar um novo sobrando apenas esse daqui, ou seja, eu matei essa daqui para poder ficar apenas com essa reestruturação aqui, reaproveitando o gravame da mãe que já foi feito antes,

**Renato Filippelli:** He.

**Guilherme Malinski:** tá? Eu queria eh ver com vocês se isso realmente tá assim, se a gente precisa fazer alguma coisa, se a gente tem alguma preocupação pensando nesse fluxo aqui de CCB mãe para top e reestruturação. Eu não sei se o Natan comentou alguma coisa com vocês no repasse dele antes dele sair de férias também, mas isso é um fluxo que a galera já tá testando lá em reestruturação e reestruturação, que é a esteira que vai cuidar desse fluxo que eu tô mostrando. E queria ver se do nosso lado a gente tem alguma coisa para olhar ou não. Aí queria ver quem podia me apoiar aqui para ter certeza se vai est tudo certo ou não.

**Renato Filippelli:** Cara, a princípio do das entregas não tem nada pendente, então que o que o fluxo deveria funcionar,

  
  

### **00:11:41**

  

**Guilherme Malinski:** Tá

**Renato Filippelli:** mas de fato acho que a validação precisa ser precisa acontecer porque é o primeiro uso desse novo fluxo, né? equival dar em stage.

**Guilherme Malinski:** isso é isso aí.

**Maicon Barbosa Fiuza:** É o Felipe que tá desenvolvendo essa parte aí do lado lembro Qual o nome do time C? NR.

**Guilherme Malinski:** É ele. Isso.

**Renato Filippelli:** Eles estão mexendo bastante,

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** Ah,

**Renato Filippelli:** tá?

**Guilherme Malinski:** eles estão fazendo inercer aqui ainda para mexer no fluxo. Ah,

**Renato Filippelli:** Sim.

**Guilherme Malinski:** então eu acho que eu só vou validar com ele. Então lá, vou perguntar até onde que ele mexeu, ver se ele conseguiu validar esse fluxo todo aqui, se vai precisar de algum teste ali da instage do fluxo inteiro, sabe? para ver se a gente vai precisar apoiar ele aqui. Mas se foi a iners que eles mexeram aqui, eu vou só confirmar se tá tudo certo lá,

**Renato Filippelli:** He.

**Guilherme Malinski:** porque me gerou uma preocupação sobre esse fluxo aqui,

**Maicon Barbosa Fiuza:** Так.

**Guilherme Malinski:** porque uma vez que vai entrando muito form, a gente tem que tá pronto para isso aqui, né?

  
  

### **00:12:35**

  

**Guilherme Malinski:** Então só vou confirmar com ele se tá tudo certo. Aí tem um outro, mas daí aqui vai,

**Maicon Barbosa Fiuza:** Что?

**Guilherme Malinski:** a gente vai precisar atuar que é eu anotei aqui, ó. A gente vai precisar testar o fluxo de débitos em contracts e como que isso vai chegar lá pro banquinho, tá? O que que acontece? O time de auto equity esteira antiga, eles estão migrando o perfil que tem débitos para passar aqui por contracts. O que que eles estão fazendo? Eles salvam total de débitos lá na Lap. Hoje contrax, pelo que eu entendi que o Nat desenvolveu, ele faz busca as informações de débitos lá na LAP e repassa isso lá pro backofice do banquinho para ter aquele alertinho lá de que tem débitos para quitar na operação. A gente queria fazer um teste em stage, não sei se dá, mas eu acho que dá. Pensando no fluxo que a gente já testou de garantidor, se a gente consegue validar esse fluxo, aí eu ia marcar uma agenda com o André Neri, que é de Autoe Ster Antiga, e com o Anderson, pra gente validar esse fluxo antes de ligar. Porque o que que aconteceu?

  
  

### **00:13:42**

  

**Guilherme Malinski:** Eles ligaram sem ter visão desse perfil, que daí eu alertei eles lá que esse perfil pode impactar. Passou, a gente pagou contratos que tinham débitos. Então ele tinha mais de R$ 1.000 de multa ali. A gente pagou. Pra visão geral de operação, não é tão tão ruim. Tipo ruim assim, ruim é, mas não é tão preocupante,

**Renato Filippelli:** Кака

**Guilherme Malinski:** sabe? Porque é baixo valor, pensando que era valor de IPVA. era R$ 1.000 ali em PVA que o cara não tava não tava pagando. Então para garantir que essa esteira tá certinha, ou seja, o analista do banquinho vai saber que tem um débito, ele vai conseguir visualizar o detalhamento lá no MDO, a gente precisa só verificar se esse fluxo tá certo, tá? E aí eu não sei, o Maon, Renato, não sei quem tá mais livre ali, eu queria pedir um apoio, tá? Para poder testar ali depois. Aí eu já marco com o André ali e com o Anderson também, tá?

**Maicon Barbosa Fiuza:** Pode marcar. Dá para marcar ali.

  
  

### **00:14:37**

  

**Guilherme Malinski:** Boa fechou. Não. Beleza.

**Maicon Barbosa Fiuza:** Botar.

**Guilherme Malinski:** Bom, acho que é isso. E aí eu vou marcar ali, então eu coloco a Renata de opcional, aí o Maon ajuda ali no teste, então e eu incluo o Renato ali também para pegar a anotação da agenda, se ele quiser, tá? Mas acho que é só para alinhar esses fluxos aí que eu tô validando com a galera lá para ligar CCB mãe, tá? E aí, pelo que eu vi, o mais tardado até quarto ali a finaliza esses alinhamentos ali para tentar ligar novamente, tá? Acho que é só tudo isso. Tem um outro que eu mandei ali na traden e o Henrique comentaram que é dos contratos que não estavam subindo em servicing lá. Eu pedi prioridade lá pro Henrique no time de Cateló, mas eu eu vou ver lá com o Henrique se eles vão conseguir priorizar, porque isso aqui é muito prioritário, tá? Uma vez que eles estão impedindo subir a entrega por conta que não tá subindo em service uns contratos, a gente vai precisar dar uma olhada. Mas o Henrique falou que era lá de KLO, só tô vendo ali com ele se ele consegue priorizar esse tema ali.

  
  

### **00:15:35**

  

**Guilherme Malinski:** Beleza? Mas acho que é isso. Acho que ficou claro aqui para mim. Eu vou puxar esse só esse teste de débitos aqui pra gente tentar simular o ambiente de stage, tá? Como que ficaria?

**Renato Filippelli:** Ô, Gui, uma sugestão. Talvez todo mundo na agenda logo de cara não vale a pena. talvez pro Neri já preparar uma massa eh de um

**Guilherme Malinski:** Так.

**Renato Filippelli:** contrato antes de chegar em BCP, na verdade, bem ali, porque aí a gente começa a de fato rodar o processo,

**Guilherme Malinski:** Ага.

**Renato Filippelli:** sabe? Acho que fica mais eh fica

**Guilherme Malinski:** Vou abrir uma tradução acho que é melhor, tá? Daí assim que ele prepara a massa lá do lado dele de auto com débitos,

**Renato Filippelli:** meio

**Guilherme Malinski:** aí uma vez que ele for chamar contracts, aí a gente só valida a estre staging aqui, né? Beleza. Boa. Acho que é

**Renato Filippelli:** é aí. Aí essa parte acho que dá para fazer quatro mãos,

**Maicon Barbosa Fiuza:** Угу.

**Guilherme Malinski:** melhor.

  
  

### **00:16:22**

  

**Renato Filippelli:** cinco, mas até aí tem bastante coisa para pra esteira antiga popular,

**Guilherme Malinski:** Beleza.

**Renato Filippelli:** sabe? Aí dá para fazer

**Guilherme Malinski:** Não, show de bola. Maravilha. Eu vou abrir uma trad aqui temporária que daí a gente já pede essas massas aqui e a gente vai acompanhando.

**Renato Filippelli:** paralel

**Guilherme Malinski:** Então, boa. Fechou, galera. Só tudo isso. Então,

**Renato Filippelli:** só um ponto também, Gui, eh,

**Guilherme Malinski:** fala aí.

**Renato Filippelli:** dos casos de produção aí que você comentou, ã, que é time catelot, tal, eh,

**Maicon Barbosa Fiuza:** M.

**Renato Filippelli:** é um problema que tá afetando originação ou alguma coisa

**Guilherme Malinski:** Eh, não, originação não. Eu só não sei o que que significa,

**Renato Filippelli:** assim.

**Guilherme Malinski:** tá, não subir em service lá, mas é a única etapa que não tá acontecendo. O cliente tá sendo pago, ele recebe o dinheiro. Ah, não. Lembrei, lembrei, lembrei. Quando ele não sobe em service, uma vez que ele volta ali pra esteira de crédito, ele volta como um lead, volta comigo.

  
  

### **00:17:19**

  

**Renato Filippelli:** Felô.

**Guilherme Malinski:** É como se ele ainda não tivesse contratado um crédito. Então ele não compromete a renda, não compromete a operação. Se por um acaso ele contratar novamente um Forilan ali, ele consegue.

**Renato Filippelli:** Eita\!

**Guilherme Malinski:** Pelo que eu vi, é um bug bem crítico assim, sabe? Ele ele não fica travado na esteira para seguir, ele volta como se ele pudesse continuar a operação dele normal,

**Renato Filippelli:** É,

**Guilherme Malinski:** sabe?

**Renato Filippelli:** eu acho que talvez em em o banquinho vai travar alguma coisa, talvez.

**Guilherme Malinski:** É,

**Renato Filippelli:** Mas de fato,

**Guilherme Malinski:** eu imagino que sim, mas pro cliente ali a experiência fica totalmente assim,

**Renato Filippelli:** a

**Guilherme Malinski:** sabe? E se ele baixa o app lá, por exemplo, ele não consegue pedir um topup. Porque bem que não avançou no processo esse first chilã dele, entendeu?

**Renato Filippelli:** Cara,

**Guilherme Malinski:** É isso aí.

**Renato Filippelli:** tem que abrir BOP para isso.

**Guilherme Malinski:** É, eu também acho,

**Renato Filippelli:** Você já e parabéns a primeira

**Guilherme Malinski:** cara. Eu eu que eu nunca abri um BOP. Eu não sei como que abre, mas eu acho que tinha que olhar. Mas o,

**Maicon Barbosa Fiuza:** Так.

**Renato Filippelli:** vez.

**Guilherme Malinski:** esse caso aí foi ontem que a galera levantou esses pontos ali. O time de cartão já ia olhar também, mas eu falei que a gente ia olhar aqui também, mas eu tá tá nesse fluxo aí, sabe?

**Renato Filippelli:** É, qual que é a intenção do BOP? é de fato mapear e juntar os responsáveis para ter um dia direcional, como tem muita gente talvez olhando, ninguém tá olhando. Então só para dar criticidade no processo, sabe? Se for um negócio crítico para negócio, aí a gente vale abrir um bop.

**Guilherme Malinski:** Tá, eu vou só ver lá com o Anderson como que ele tá, se ele olhou alguma coisa, que daí a gente já vê junto. Então, boa.

**Renato Filippelli:** Beleza,

**Guilherme Malinski:** Mais algum ponto? Seis. Boa. Fechou. Então, galera. Valeu aí. Bom almoço para vocês.

**Renato Filippelli:** valeu, M.

**Renata Dias Batista:** Valeu, até mais.

  
  

### **A transcrição foi encerrada após 00:19:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
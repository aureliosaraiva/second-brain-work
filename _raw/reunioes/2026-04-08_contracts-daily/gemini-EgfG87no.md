# ð Observações  

 8 de abr. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MDhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.sc2c1m2e6gid) 

  

### Resumo

A equipe de desenvolvimento revisou o progresso do board e avançou no épico de cancelamento de contrato, mas levantou preocupações significativas sobre a sustentabilidade e a adaptabilidade da arquitetura de templates de assinatura para novos produtos.  
  
**Revisão de Progresso e I Frame**  
O quadro de trabalho foi revisado, indicando que o I Frame está em fase finalização e o card de migração de componentes widget aguarda aprovação de Mateus. O épico de cancelamento de contrato avançou com a liberação do merge no SGM e o controle de emissão de cancelamento está sendo finalizado para revisão.  
  
**Ajuste de Assinatura Auto Equity**  
Natan Rodrigues De Oliveira identificou a necessidade de adaptar a assinatura, pois o componente atual é muito específico para assinatura consignada. Este ajuste simples será implementado até amanhã para evitar interrupções nos testes end-to-end do pessoal.  
  
**Preocupação com Templates de Assinatura**  
Uma preocupação foi levantada sobre a sustentabilidade da manutenção de templates e regras de negócio no lado do contracts para novos produtos como Autofin e Home equity. A equipe decidiu que Guilherme Malinski conversará com Edu Costa e Amanda para entender a extensão técnica do problema antes de quaisquer ajustes estruturais.

### Detalhes

  - **Discussão sobre Entrega de Mesa e Trabalho Remoto**: Maicon Barbosa Fiuza comentou que a entrega de sua mesa, comprada no Mercado Livre, está prevista apenas para sexta-feira, o que tem resultado em trabalhar no sofá durante a semana ([00:00:00](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.roxjhvhe7koy)). Natan Rodrigues De Oliveira e Renata Dias Batista concordaram que trabalhar no sofá ou em cadeiras de bar não é confortável para longos períodos, diferentemente de quando estão em lazer ([00:00:52](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.x2nh8s265vyz)).
  - **Atualizações e Progresso no Board**: Natan Rodrigues De Oliveira revisou o quadro e mencionou que o I Frame de Renata Dias Batista está sendo finalizado, com a intenção de subir o código em breve, apesar de um erro de formatação. Natan Rodrigues De Oliveira também destacou que a criação das telas de assinatura e sucesso ainda está em refinamento e que a migração de componentes widget está em andamento, com um card esperando aprovação de Mateus ([00:03:20](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.8yrr76sejgnq)).
  - **Progresso no Épico de Cancelamento de Contrato**: Maicon Barbosa Fiuza relatou que com a ajuda de Natan Rodrigues De Oliveira, eles ajustaram o \*pipe\* no \*signature manager\* e liberaram o \*merge\* na parte do SGM. Maicon Barbosa Fiuza está trabalhando na parte de controle para emitir o cancelamento e espera liberar isso para revisão no final do dia ([00:04:19](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.va4bfa1defj4)).
  - **Pendência de Adaptação para Auto Equity**: Natan Rodrigues De Oliveira identificou a necessidade de adaptar a assinatura para \*auto equity\*, já que o componente atual está muito específico para assinatura consignada. Ele planeja resolver este ajuste, que é simples, no máximo até amanhã para evitar interrupções nos testes \*end-to-end\* do pessoal. Guilherme Malinski se comprometeu a vincular o card no épico de MFA para ajustes ([00:05:29](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.cq0ztzn0amwt)).
  - **Preocupação com Templates de Assinatura e Regra de Negócio**: Natan Rodrigues De Oliveira levantou uma preocupação sobre a manutenção da experiência atual de assinatura, pois os templates e sua escolha estão no lado do \*contracts\*, o que implica manter regras de negócio da BU. Ele explicou que, segundo Edu Costa, isso não é sustentável para produtos como \*Autofin\* e \*Home equity\*, e que a questão surgiu recentemente para o \*auto equity topup\*, que também exigirá diferentes templates ([00:06:42](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.7kea4y44ztm9)). A preocupação de Natan Rodrigues De Oliveira é que o sistema atual não está preparado para receber os templates nem os canais de assinatura específicos para cada tipo de signatário através do \*front\* ([00:09:22](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.rwut2fr367ki)).
  - **Necessidade de Análise Adicional sobre Templates**: Guilherme Malinski e Henrique Luiz Sousa sugeriram entender melhor a real necessidade de troca de templates para outros produtos e o impacto dessa parametrização na complexidade do componente ([00:10:35](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.wm0lkue5ztkw)). Natan Rodrigues De Oliveira reforçou que a principal preocupação é que o \*auto equity topup\*, uma entrega do Q2, pode já exigir mais de um template, o que coloca regras de negócio dentro do \*contracts\* ([00:11:50](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.thoncu2j4x5g)). Guilherme Malinski se comprometeu a conversar com Edu Costa e Amanda para entender a nível técnico a extensão do problema e os ajustes necessários ([00:12:52](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.4cqcfj5bu8g)).
  - **Estimativa de Esforço para Adaptação**: Ao ser questionado por Guilherme Malinski sobre o esforço para adaptar a plataforma para que a BU chame o template, mantendo a regra de negócio fora do \*contracts\*, Natan Rodrigues De Oliveira estimou o esforço como médio. Ele explicou que o back-end seria mais fácil de alterar, mas o front-end exigiria uma reflexão maior, pois não está preparado para receber as informações necessárias para gerar as telas ([00:13:40](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.5rvhmjmfrm9o)).
  - **Plano de Ação Imediato**: Natan Rodrigues De Oliveira decidiu que, por enquanto, o trabalho continuará seguindo a abordagem atual até que se consiga um alinhamento melhor sobre as necessidades de mudança na estrutura com Guilherme Malinski. A equipe concordou em continuar com o alinhamento atual até que a necessidade de uma nova estrutura seja confirmada ([00:13:40](https://docs.google.com/document/d/1Qkz5y9tuWczskbX4X_rhqcQz6STJC0tyTuOEgfG87no/edit?ouid=108913238464406425154#heading=h.5rvhmjmfrm9o)).

### Próximas etapas sugeridas

  - \[Maicon Barbosa Fiuza\] Liberar Controle: Liberar parte do controle de cancelamento para revisão.
  - \[Guilherme Malinski\] Vincular Épico: Vincular o card sem épico ao épico MFA para ajustes necessários.
  - \[Guilherme Malinski\] Agendar Reunião: Agendar conversa com Edu Costa (e Natã) para entender tecnicamente os ajustes necessários nos templates. Confirmar se diferentes templates para contratos representam um problema.
  - \[Guilherme Malinski\] Contatar Amanda: Contatar Amanda para entender a visão da reestruturação de top-up e o processo de esteira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=EybOsc8wZWvR6kWHucypDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 8 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã?  
**Natan Rodrigues De Oliveira:** E aí,  
**Maicon Barbosa Fiuza:** Hello.  
**Natan Rodrigues De Oliveira:** mano?  
**Maicon Barbosa Fiuza:** Tudo bem, mano? E você?  
**Natan Rodrigues De Oliveira:** Me ouve? Me ouve?  
**Maicon Barbosa Fiuza:** Te ouço.  
**Natan Rodrigues De Oliveira:** Boa. Tás bem?  
**Maicon Barbosa Fiuza:** Estou bem. Tu,  
**Natan Rodrigues De Oliveira:** Tranquilo. A mesa nada ainda,  
**Maicon Barbosa Fiuza:** cara, só sexto aí. É,  
**Natan Rodrigues De Oliveira:** mas já já tá aí.  
**Maicon Barbosa Fiuza:** eu comprei no Mercado Livre, né? Aí não sei se por causa do 4/04 aí só entregar para sexta-feira, por mais que fosse mele mais lá, né, que teoricamente entrega mais rápido aí.  
**Natan Rodrigues De Oliveira:** É só teoricamente mesmo,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** Aí eu tô em estado de sofá semana.  
**Natan Rodrigues De Oliveira:** E aí, R?  
**Renata Dias Batista:** E aí, gente, tudo joia?  
**Natan Rodrigues De Oliveira:** Tô de joia.  
   
 

### 00:00:52

   
**Maicon Barbosa Fiuza:** Tudo joia.  
**Natan Rodrigues De Oliveira:** Eu nunca, eu nunca tive assim que trabalhar no sofá por um período temporário, mas eu já tive que trabalhar naquelas cadeirinhas de bar, sabe? As costas depois de uma semana  
**Maicon Barbosa Fiuza:** É f\*\*\* que quando a gente tá no bar,  
**Natan Rodrigues De Oliveira:** doía.  
**Maicon Barbosa Fiuza:** né, é uma delícia a cadeirinha ali, mas para trabalhar não rola  
**Renata Dias Batista:** O sofá é a mesma coisa.  
**Maicon Barbosa Fiuza:** não.  
**Natan Rodrigues De Oliveira:** É, não, sofá é triste também.  
**Maicon Barbosa Fiuza:** quando est à vontade vendo uma série aqui, uma delícia.  
**Renata Dias Batista:** Pois é, para trabalhar não dá não.  
**Erika Miwa Takahama:** Bom dia,  
**Renata Dias Batista:** Bom  
**Maicon Barbosa Fiuza:** Bom  
**Erika Miwa Takahama:** Ja.  
**Maicon Barbosa Fiuza:** dia.  
**Natan Rodrigues De Oliveira:** É, é igual, é igual o Gabriel, né? Esse, esses dias ele tava de férias e ele foi viajar,  
**Renata Dias Batista:** dia,  
**Natan Rodrigues De Oliveira:** aí ele falou: "Pô,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** o único problema foi ter que acordar 4 da manhã para fazer canoagem em alto mar". Eu falei:  
   
 

### 00:01:45

   
**Natan Rodrigues De Oliveira:** "Pô, acordar 4 da manhã para fazer canoagem, beleza, a gente acorda feliz, tal, mas acordar 9 para trabalhar é outra coisa, né? A dureza tudo é  
**Renata Dias Batista:** tudo depende, né? Tudo é relativo.  
**Natan Rodrigues De Oliveira:** relativo.  
**Henrique Luiz Sousa:** Pô, mas 4 da manhã para fazer canoagem, eu não sei se eu acordaria também não, viu?  
**Natan Rodrigues De Oliveira:** Pô, mas devia ter sido uma bate experiência, né? Canoagem automótica,  
**Henrique Luiz Sousa:** Ah, putz,  
**Natan Rodrigues De Oliveira:** um monte de gente.  
**Henrique Luiz Sousa:** viu? Vê o sol nascer lá em alto mar também, né?  
**Natan Rodrigues De Oliveira:** É não,  
**Maicon Barbosa Fiuza:** Eh  
**Henrique Luiz Sousa:** É, deve ser fera.  
**Natan Rodrigues De Oliveira:** mas realmente qu da manhã é muito muito triste.  
**Maicon Barbosa Fiuza:** Ah.  
**Natan Rodrigues De Oliveira:** Vamos.  
**Henrique Luiz Sousa:** Vamos.  
**Maicon Barbosa Fiuza:** Bora que bora.  
**Natan Rodrigues De Oliveira:** Alguém manda aí? Quer que eu mande? Vou compartilhar  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** aqui. Ah, aqui. Pera aí, gente.  
   
 

### 00:03:20

   
**Natan Rodrigues De Oliveira:** Fechou. Vamos lá. Tão vendo minha tela já, né?  
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** Eh, ah, esse cara tá Dani pulando ele. I Frame R quer comentar?  
**Renata Dias Batista:** Í, eu finalizei ontem, tô tentando fazer aqui os comites, separ os arquivos certinho. Tá dando um erro aqui de formatação, tal, mas já vou subir isso aí já.  
**Natan Rodrigues De Oliveira:** Boa.  
**Renata Dias Batista:** Yeah.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, criação de telas, telas do de assinatoria e sucesso a gente ainda tá refinando, né? Ainda tá para ser feito. Eh, migrar migrar componentes widget. Eu fechei um hoje, esse cara aqui tá só pro Mateus aprovar. Eh, esses dois cards é num PR só. E esse cara aqui, eu acho que o agente já já implementou aqui. Eu só preciso rever. Mas eu dei uma pausa por conta de um de um card ali embaixo. Aí eu posso comentar melhor. Mas esse cara tá andando, não tem tantos bloqueios assim.  
   
 

### 00:04:19

   
**Natan Rodrigues De Oliveira:** Só uma pendência que eu quero falar após da com vocês, tá? Mas nada muito preocupante. Eh, vamos então pular aqui pro épico de cancelamento de contrato. Michel.  
**Maicon Barbosa Fiuza:** Boa. Ontem Nat deu um helpzaço ali pra gente ajustar a pipe ali do signature manager. Aí a gente ajustou, aí liberou o o merge ali do na parte do SGM, né? Subi agora de manhã e tô na parte do controle ali. Aí eu tô fazendo como a gente comendou ontem de emitir o na lap lá o cancelamento, né? Também. Aí, esse cara eu acho que tarde já consigo liberar ele para review.  
**Natan Rodrigues De Oliveira:** Nice. Beleza. Eh, tem um aqui com sem épico. Eu criei não sabendo em qual épico eu colocava, mas que que o que que foi que que aconteceu? Eh, fazendo a migração do nosso componente pro CJ widgets, eu notei, principalmente na parte de na parte ali de assinatura, que eu não tinha feito, eu não tinha adaptado a assinatura para autoequity.  
   
 

### 00:05:29

   
**Natan Rodrigues De Oliveira:** a gente ainda tá muito específico paraa assinatura eh de consignado. No entanto, esse ajuste é bem simples. Eu pretendo resolver ainda hoje, não, mais tarde amanhã para não atrapalhar o pessoal ali nos testes to end. Eu acho que eles já estão usando o nosso componente ali, né, quando chegar na parte de contratos. Então eu só vou condicionar ali para caso seja um contrato de auto equity, a gente chamar o end point, correto, tá? Eu tinha esquecido disso. Eh, é isso, gente. Algum comentário aqui do board? Eu queria puxar um pst dele com vocês.  
**Guilherme Malinski:** Acho que não. Eu vou vincular, ô Natã, esse daí no épico do MFA que a gente tinha criado há um tempo atrás, tá? Para fazer os ajustes lá.  
**Natan Rodrigues De Oliveira:** Ah, beleza, beleza,  
**Guilherme Malinski:** Eu vou pôr nele mesmo aqui.  
**Natan Rodrigues De Oliveira:** fechou. Valeu, Gui.  
**Guilherme Malinski:** Nossa.  
**Natan Rodrigues De Oliveira:** Eh, gente, eu queria puxar um puse dele com vocês. Tem uma coisa que tá me preocupando, que é o seguinte, eh, durante o refin, vou parar de compartilhar aqui, durante os refinamentos ali de cartão de crédito, tal, né, a gente percebeu que talvez continuar com a experiência de assinatura que a gente tem agora  
   
 

### 00:06:42

   
**Natan Rodrigues De Oliveira:** não seja tão interessante assim. Por quê? Porque os templates estão do lado do contracts como devem estar, só que a escolha a depender do contrato, do perfil, tudo mais, também é nossa. Então a gente meio que colocou uma regra de negócio aqui dentro, muito por achar que cada produto, cada perfil ali específico ia ter apenas um template específico, né? Só que o Edu Costa, o principal ali, ele tinha comentado que isso não é verdade para Autofim e para Home equity, né? Então, a gente teria que fazer esse ajuste, pelo menos, eh, aprimorar aqui a nossa experiência de assinatura, muito para não deixar com que regras da BU fiquem aqui dentro de contracts. Então, a gente tem que bater em outras coisas para entender o contexto daquele contrato para depois escolher os templates. Isso não pode acontecer. Mas eu achei que era muito paraa frente assim, que vinha só para autofim, home equity, a gente mexeria talvez até no Q3, Q4, mas o Edu recentemente entrou em contato comigo falando que para auto equity topup eh é esperado que tenha outros tipos de template também, tá? Então isso acendeu um alerta aqui na minha na minha mente, muito por conta dessa migração do CJ Widgets ali, porque a gente ainda tá seguindo muito aquela lógica de eh o cliente vai ter a tela de revisão de contrato assim que ele aperta no botão ali que ele clica, né, que ele eh aperta, aperta no botão ali, ele a gente já chama o endpint de assinatura, só que a gente não pede informações da BU, tá?  
   
 

### 00:08:18

   
**Natan Rodrigues De Oliveira:** Então, a gente ainda não iria conseguir, pelo menos no CJ Widget, fazer essa adaptação de enviar os templates. Aí eu queria entender com vocês eh se primeiro que ali, né, principalmente se Autoe equity Top realmente vai ter diferentes templates ali para cada cliente ou pelo menos diferente template do Auto E first la Se vale a pena a gente investir eh nessa análise e implementação para aprimorar a nossa experiência de assinatura para receber esses templates.  
**Guilherme Malinski:** Primeiro, uma dúvida, esses templates é o quê? É o formato do contrato?  
**Natan Rodrigues De Oliveira:** Não é o É é como se fosse um ID para apontar pro template de documento. Aí a gente preenche os documentos para mandar pro SGM.  
**Guilherme Malinski:** Tá. E aí o template que você fala é o conjunto de documentos  
**Natan Rodrigues De Oliveira:** Eh,  
**Guilherme Malinski:** ali,  
**Natan Rodrigues De Oliveira:** eh, cada documento, cada documento. Então,  
**Guilherme Malinski:** identidade,  
**Natan Rodrigues De Oliveira:** por exemplo,  
**Guilherme Malinski:** biometria. Isso  
**Natan Rodrigues De Oliveira:** não, não, eh, sabe aquele HTML que o Vini teve que produzir?  
**Guilherme Malinski:** sei.  
**Natan Rodrigues De Oliveira:** Então, ele é o template.  
**Guilherme Malinski:** Entendi.  
   
 

### 00:09:22

   
**Natan Rodrigues De Oliveira:** Aí, por exemplo, para conseguir nada, a gente tem três templates aqui,  
**Guilherme Malinski:** Sì.  
**Natan Rodrigues De Oliveira:** mas a gente sempre usa os três, entendeu? Não tem muito o que bater de regra de negócio. Agora, se entrar auto equity topup com diferentes templates, se entrar autofim, home equity com mais de seis templates, talvez a gente estaria colocando regra de negócio da BU aqui dentro. Essa é a minha preocupação.  
**Henrique Luiz Sousa:** Aí, nesse cenário,  
**Natan Rodrigues De Oliveira:** Você acha?  
**Henrique Luiz Sousa:** eles não deveriam informar o template que eles  
**Natan Rodrigues De Oliveira:** Sim.  
**Henrique Luiz Sousa:** querem.  
**Natan Rodrigues De Oliveira:** Só que a gente não tá preparado para isso. Esse é o ponto.  
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** Principalmente pensando no front, assim,  
**Henrique Luiz Sousa:** tá.  
**Natan Rodrigues De Oliveira:** como é que a gente receberia esses dados no front? A gente também não tá preparado para receber via front. Para além dos templates, também tem a questão dos canais de assinatura para cada para cada assinante, né? Por exemplo, se a gente tratar um autofim que tem tanto lead quanto um um PJ, né, que seria a concessionária, eh, talvez a gente teria que condicionar, né, o o lead vai fazer assinatura em tela ou no limite no WhatsApp ali, mas dificilmente a gente mandaria um link de WhatsApp pra concessionária, geralmente seria e-mail, né, pensando numa coisa um pouco mais formal.  
   
 

### 00:10:35

   
**Natan Rodrigues De Oliveira:** Então, a gente também teria que adaptar, isso é uma pergunta, a gente também teria que adaptar os canais para diferentes assinantes.  
**Guilherme Malinski:** Cara, eu juro que eu não sei, tá? Eu eu não sabia do da necessidade aí que a gente tinha para trocar os templates. Preciso entender ele  
**Henrique Luiz Sousa:** né? Acho que vale a gente tentar entender se isso é uma necessidade de outros  
**Guilherme Malinski:** melhor.  
**Henrique Luiz Sousa:** produtos também, né? Eh, a parametrização torna o nosso componente mais flexível, mas também traz alguma certa complexibilidade, né, de utilizá-lo e e a gente adaptar do nosso lado, né?  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** Só para mim entender,  
**Natan Rodrigues De Oliveira:** per então.  
**Guilherme Malinski:** hoje não é cada B. que tem o seu template.  
**Natan Rodrigues De Oliveira:** Sim. E aí aqui do nosso lado a gente vê se é autoecode a gente escolhe o template da BU. Se é consignado, a gente escolhe os três templates da BU. Então é meio que um para um, não tem regra de negócio. Só que o Edu Costa que comentou: "Pô, isso não é verdade pros outros produtos da empresa."  
**Guilherme Malinski:** Então, mas autofim é assim também, não?  
   
 

### 00:11:50

   
**Natan Rodrigues De Oliveira:** Então ele falou que para Autofim teria mais de um template a a depender do cenário. Foi uma pergunta que eu fiz em uma reunião de refinamento ali de cartão de crédito e ele falou que sim. Então, por exemplo, para um produto, a gente pode ter mais de um template a ser escolhido. E aí, esse é o ponto, como é que eu vou escolher eu, enquanto contracts, como é que o contracts vai escolher o template se isso for verdade, né? Se o entendimento correto? E aí,  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** eh, recentemente,  
**Guilherme Malinski:** Так.  
**Natan Rodrigues De Oliveira:** Gui, aí, esse é o ponto principal, por isso que eu tô ocupando o tempo de vocês aqui nessa dele. O ponto principal é, ele comentou que isso já iria acontecer para autoequity topup, que é a entrega desse Q2. Mas minha preocupação vem  
**Guilherme Malinski:** É top, eu não sei.  
**Natan Rodrigues De Oliveira:** daí  
**Guilherme Malinski:** É porque a gente olha o produto equity, não importa se é top, se é fortilow, é isso, né? Eu acho que é por isso que ele tá preocupado.  
**Natan Rodrigues De Oliveira:** assim, eh, podemos olhar, tá?  
   
 

### 00:12:52

   
**Natan Rodrigues De Oliveira:** Podemos olhar. Ah.  
**Guilherme Malinski:** Eu acho que é isso que ele tá preocupado. Mas eu vou ver lá. Eu vou chamar ele, tá? Vou ver se eu consigo aqui hoje à tarde tá f\*\*\*, mas eu vou tentar ver com ele amanhã um horário e aí eu chamo ele, você, eu coloco o indecional se ele quiser. A gente dá uma conversada aqui só para entender a nível mais técnico aqui até onde que a gente precisa ajustar alguma coisa e se realmente é um problema,  
**Natan Rodrigues De Oliveira:** Realmente é um problema.  
**Guilherme Malinski:** tá? É, eu não tô enxergando ainda o problema,  
**Natan Rodrigues De Oliveira:** Exatamente.  
**Guilherme Malinski:** daí ele me explica lá qualquer coisa também, mas fechou. Obrigado, viu,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Natã, pela pelo aviso aí.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Já anotei aqui também para não esquecer aqui. Daí amanhã a gente já fala com ele lá.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** E aí, só uma dúvida, tá? Só para entender do esforço também. Se a gente tivesse que adaptar paraa BU, eh, a BU chama o template que é para ser gerado, né?  
   
 

### 00:13:40

   
**Guilherme Malinski:** Então, a regra de negócio fica fora de contracts. Isso daí a gente teria que ter um esforço legal aí, né? Porque você falou que nem o front tá preparado para receber informação, para gerar o as telas ali, né? Eu não sei, não entendi, mas seria grande o esforço no geral, né?  
**Natan Rodrigues De Oliveira:** Eh, eu colocaria médio, tá? Muito porque a gente tem que alterar em dois lugares o o back.  
**Guilherme Malinski:** Tá.  
**Natan Rodrigues De Oliveira:** A alterar o back seria mais fácil, mas o front talvez teria que realmente pensar um pouco mais assim. Não é uma coisa tão trivial, pelo menos minha opinião,  
**Guilherme Malinski:** Tá bom. Tá.  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** Não, beleza. Maravilha. Eu vou chamar a Amanda também para entender que tá cuidando de reestruturação lá de top e aí ela já deve ter essa visão de como que vai ser a esteira lá também. Mas beleza, maravilha.  
**Natan Rodrigues De Oliveira:** Fechou. Por enquanto eu vou continuar do jeito que a gente tá,  
**Guilherme Malinski:** Não é?  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** Vamos com o mesmo alinhamento até que a gente consiga alinhar melhor aqui o que precisa ser feito pra gente, se precisar, daí a gente contorna aqui e já começa a pensar nessa nova estrutura aí.  
   
 

### A transcrição foi encerrada após 00:14:55

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
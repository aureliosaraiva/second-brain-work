# ð Observações  

 25 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMjVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.ub3efv255s35) 

  

### Resumo

A reunião se concentrou em detalhes da PI Planning, revisando tarefas em code review e discutindo o refinamento de um spike de iframe do Click Sign, culminando na apresentação de uma proposta para uma experiência de assinatura em tela cheia.  
  
**Detalhes e Cancelamento da PI Planning**  
Foi confirmado que a participação na PI Planning não é obrigatória, embora a reunião vise alinhar a estratégia da equipe e mapear dependências para o Q2. Foi definido que será priorizado o desenvolvimento do endpoint de cancelamento em colaboração com a Auto.  
  
**Atualizações de Code Review e Spikes**  
Diversas tarefas estavam em code review, incluindo a adaptação de controller e o mapeamento da criação do step V2, que envolve um evento Kafka. Foi sugerida uma reunião de refinamento no final do dia para o spike do iframe do Click Sign.  
  
**Proposta de Assinatura em Tela Cheia**  
Foi apresentada uma proposta de front-end para o iframe de assinatura em tela cheia visando melhorar a experiência de visualização em mobile. A implementação foi considerada viável, com a necessidade de parametrizar o bloco de texto final da tela de sucesso para diferentes BUs.

### Detalhes

  - **PI Planning e Obrigatoriedade de Participação**: Os participantes discutiram a agenda extensa da PI Planning marcada para o dia seguinte, que ocorreria das 14h às 18h. Havia dúvidas sobre a obrigatoriedade da participação, mas foi mencionado que a criação da reunião no canal sugeria que seria mais obrigatória ([00:00:00](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.4mdsfcukb3j8)). Erika Miwa Takahama confirmou que nenhum material precisa ser levado e que o convite contém um link com mais detalhes sobre a dinâmica ([00:02:45](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.dpw0j2sh82mo)).
  - **Expectativas para a PI Planning**: A reunião de PI Planning visa o alinhamento sobre a estratégia da equipe e o mapeamento de dependências, sendo esperado que todos tenham em mente o que será entregue no Q2 ([00:02:45](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.dpw0j2sh82mo)). Cada disciplina deve se juntar para discutir dependências e complexidades, e o resultado será consolidado em um roadmap para fornecer uma visão geral ([00:03:54](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.wrvogchn4t76)). Guilherme Malinski já completou o pré-trabalho de cadastrar as atividades no Jira, e é sugerido que se pergunte a ele sobre os objetivos do Q2 ([00:04:55](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.9ci0imnkxb3)).
  - **Atualizações de Code Review**: Natan Rodrigues De Oliveira informou que a tarefa de "Adaptar controller" está em \*code review\* e depende de Maicon Barbosa Fiuza enviar um contrato \*autoeput\* em \*staging\* para verificação. Maicon Barbosa Fiuza atualizou sobre a tarefa de "Mapear a criação do step V2," que envolve a criação de um evento Kafka para leitura, e planeja subir o código e testar em \*staging\* à tarde ([00:06:26](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.qfk5lowux1yq)). Natan Rodrigues De Oliveira mencionou que outra tarefa em \*code review\* foi adicionada para subir o evento \*application não criada\*, já que testes em paralelo indicaram que o contrato não estava sendo criado ([00:07:29](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.7zym5j1br0u)).
  - **Refinamento do Spike iframe Click Sign**: Renata Dias Batista está refinando um \*spike\* para o \*iframe\* do Click Sign e sugeriu uma reunião de refinamento à tarde, idealmente incluindo toda a equipe (desenvolvedores, Erika, Henrique e Guilherme). Erika Miwa Takahama sugeriu que a presença dela, Henrique e Guilherme seja opcional, e Renata Dias Batista planeja tentar marcar a reunião no final do dia ([00:07:29](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.7zym5j1br0u)).
  - **Desenvolvimento de Adaptação de Fluxos**: Natan Rodrigues De Oliveira está trabalhando em uma \*task\* para adaptar o \*state task\* para torná-lo genérico e para adaptar o fluxo V1 do contrato \*autoecit\*, visando buscar informações na LAP conforme adaptam do lado deles. Maicon Barbosa Fiuza confirmou que está trabalhando na \*task\* "Create case" (que é uma história que envolve a escuta de eventos da LAP), e planeja subir o código para \*code review\* à tarde, após adaptar a forma como os campos \*nullable\* são recebidos ([00:08:28](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.t9ztm5o08ej4)).
  - **Organização de Acessos no Confluence**: Renata Dias Batista informou que criou uma página no Confluence com uma lista dos acessos principais da equipe, um esforço que começou após uma reunião com outro time. O objetivo é que essa página sirva de referência para novos membros da equipe ou quando houver necessidade de acesso, e a equipe pode editar o conteúdo conforme necessário ([00:09:26](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.66drl2pmg38a)).
  - **Proposta de Assinatura em Tela Cheia para iframe**: Erika Miwa Takahama aproveitou a presença de Renata Dias Batista para apresentar uma proposta de \*front-end\* para o \*iframe\* de assinatura em tela cheia, já que sua agenda estava complicada e seria difícil marcar para sexta-feira ([00:10:30](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.vtggfdvwhq3k)). A proposta visa melhorar a experiência de visualização em mobile, onde o modal atual é pequeno e oferece uma visualização ruim ([00:11:24](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.j2gekbjff5rt)).
  - **Detalhamento da Experiência de Assinatura em Tela Cheia**: A proposta inclui um modal em tela cheia, começando com uma tela de introdução com orientações sobre a assinatura do contrato ([00:11:24](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.j2gekbjff5rt)). Ao clicar para ler e assinar, o \*iframe\* do Click Sign é aberto em tela cheia, e se o usuário fechar, retorna para a tela de introdução. Após preencher os dados e avançar, há uma tela de \*token\* para preenchimento, e ao finalizar, o usuário é direcionado para uma tela de sucesso, que incentiva o download do aplicativo ([00:12:26](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.qfxwsswghlsw)).
  - **Viabilidade e Variabilidade da Tela de Sucesso**: Renata Dias Batista acredita que a implementação do \*iframe\* em tela cheia é possível, pois a renderização é customizável. Erika Miwa Takahama destacou que o bloco de texto na tela de sucesso deve ser parametrizável, permitindo que cada Unidade de Negócios (BU), como Seguros ou \*Autoequity\* e \*Home\*, coloque o texto mais apropriado, pois a mensagem de "crédito contratado com sucesso" pode não fazer sentido em outros contextos, como em Benefícios ([00:13:43](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.n5buhq4mtmhz)) ([00:16:32](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.9q3fgq45fco0)).
  - **Direcionamento para Download do Aplicativo**: Natan Rodrigues De Oliveira questionou o botão de baixar o aplicativo na tela final, pois acreditava estar no aplicativo, mas Guilherme Malinski e Erika Miwa Takahama esclareceram que o fluxo atual é pela web, no site (\*top-app\* ou \*topup\*). O direcionamento para o download do aplicativo é útil para que o cliente acompanhe seu crédito e solicite um \*topup\* futuro no aplicativo ([00:14:44](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.6rahoxjckno)).
  - **Considerações para Usar o Componente no App**: Foi discutido que, caso o componente de assinatura seja usado dentro do aplicativo em fluxos futuros, como o \*topup\*, o botão de "baixar aplicativo" precisará se tornar um parâmetro, possivelmente mudando para um botão de "entendi" para apenas fechar o componente ([00:15:43](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.i6llhosby9rj)). Guilherme Malinski confirmou que o consignado já utiliza o componente atual de micro \*frontend\* para contrato ([00:16:32](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.9q3fgq45fco0)).
  - **Status e Ajustes Finais da PI Planning e Cancelamento**: Guilherme Malinski informou que não é necessária a participação na PI Planning. Ele dará um contexto das iniciativas e verificará dependências com outras tribos, confirmando que o \*endpoint\* de cancelamento está sendo priorizado com a \*Auto\* e será verificado com Rodrigo. Natan Rodrigues De Oliveira já subiu o \*endpoint\* de cancelamento de \*auto\* em produção, mas ainda faltam integrações como a de expiração do documento, as quais serão refinadas posteriormente ([00:17:37](https://docs.google.com/document/d/12JSbk68IKngXBkWfwlG5oqMXurpX3riaPz_EXeW1asU/edit?ouid=108913238464406425154#heading=h.53221fmrfzpe)).

### Próximas etapas sugeridas

  - Maicon Barbosa Fiuza irá subir o 'Mapear a criação do step V2' e o 'create case' para Code Review hoje à tarde, e testar em stage à tarde para verificar se a parte do Kafka está funcionando, alinhando-se com Natan Rodrigues De Oliveira sobre o teste em stage.
  - Guilherme Malinski irá adicionar o Figma da Erika no épico do iframe, detalhando a história, e enviá-lo no canal para visibilidade.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=38hK-o-Kafi7MVBajd9ZDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 25 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natão, buenos dias,  
**Natan Rodrigues De Oliveira:** amigo.  
**Maicon Barbosa Fiuza:** tudo bom?  
**Natan Rodrigues De Oliveira:** Bom,  
**Maicon Barbosa Fiuza:** Mano,  
**Natan Rodrigues De Oliveira:** pô, o Henrique não vai participar hoje. Eu queria perguntar sobre a PI Planning que vai ter na amanhã.  
**Maicon Barbosa Fiuza:** bicho, tava, tô com essa puguinha também de dúvida que é uma agendona,  
**Natan Rodrigues De Oliveira:** Hum. Pode crer.  
**Maicon Barbosa Fiuza:** né, rapaz? Das duas às seis.  
**Natan Rodrigues De Oliveira:** Então,  
**Maicon Barbosa Fiuza:** Que caca.  
**Natan Rodrigues De Oliveira:** a minha a minha entrega de quinta-feira vai ser reunião.  
**Maicon Barbosa Fiuza:** Exatamente.  
**Natan Rodrigues De Oliveira:** Cadête?  
**Maicon Barbosa Fiuza:** Eu tinha visto assim na agenda antes, eu falei: "Ah, talvez não seja obrigatório, né? Mas aí ontem mandaram criar no canal, né?" Eu falei: "Caraca". Então acho que talvez seja mais obrigatório.  
**Natan Rodrigues De Oliveira:** Ah.  
**Renata Dias Batista:** Bom  
**Maicon Barbosa Fiuza:** Bom dia.  
**Natan Rodrigues De Oliveira:** Bom  
**Maicon Barbosa Fiuza:** H.  
   
 

### 00:02:45

   
**Renata Dias Batista:** dia.  
**Natan Rodrigues De Oliveira:** dia.  
**Erika Miwa Takahama:** Bom dia,  
**Renata Dias Batista:** Bom dia,  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Erika Miwa Takahama:** pessoal.  
**Maicon Barbosa Fiuza:** Ja.  
**Natan Rodrigues De Oliveira:** Ô, Éric, aproveitando que tu chegou, eh, amanhã a gente vai ter uma agenda grande de PI Planning. Você sabe, você sabe falar mais sobre ela? Se a gente precisa levar algum material? O que que é inspirado?  
**Erika Miwa Takahama:** Eh, não precisa levar nenhum material, tá? Eh, deixa eu só compartilhar aqui com vocês. Não sei se vocês chegaram a ver, mas no próprio invite desse desse PI Planning, ele tem um link, ele tem um pouco de descrição aqui também dos esperados nessa dessa reunião.  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** E ele tem um link. Ai, meu Deus, onde que abriu agora? Enfim, deixa eu abrir outro. Eh, e tem um link com mais detalhes do que que vai eh acontecer dentro da dessa dinâmica, assim, eh, vai ser bem alinhamento sobre estratégia do da equipe. Eh, confesso que eu fiquei pensando será necessário estar todo mundo assim, porque eu acho que vai ficar mais bagunça do que realmente eh um resultado ali bom,  
   
 

### 00:03:54

   
**Natan Rodrigues De Oliveira:** Exato. Exato.  
**Erika Miwa Takahama:** mas vamos ver como que vai ser,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Erika Miwa Takahama:** né? Não sei,  
**Maicon Barbosa Fiuza:** M.  
**Erika Miwa Takahama:** tão testando também. Eh, mas a ideia é que a gente tenha esse mapeamento de dependências. Então eu acho que o mínimo eh que a gente tem que saber aqui é um pouco do que que a gente vai entregar em Q2. Tendo isso em mente, eh a gente vai fazer esse mapeamento de dependência. Eh e aí parece que cada pessoa, cada, eh, disciplina aqui vai se juntar para conversar um pouco sobre as dependências e complexidade dessas atividades, né, dessas entregas. E aí no final a gente só vai juntar no roadmap mesmo para mostrar como que vai ser a visão geral. eh tendo em vista a percepção de cada pessoa, né, cada eh disciplina ali sobre essas entregas. Eh, acho que pelo que eu entendi foi isso, assim, mas se vocês quiserem dar uma olhadinha também no link aqui, eu mando aqui para vocês,  
**Natan Rodrigues De Oliveira:** Não,  
**Erika Miwa Takahama:** eh, e aí vocês podem ver também o que que vocês entendem.  
   
 

### 00:04:55

   
**Erika Miwa Takahama:** Mas tudo de que era de prwork o Gui já fez, que é cadastrar as atividades no gira. Eh,  
**Natan Rodrigues De Oliveira:** Ah,  
**Erika Miwa Takahama:** e aí não sei se alguém vai entrar, mas também lá no canal talvez você pode perguntar para ele também, dá uma explicada mesmo sobre os objetivos da de Q2, que aí a gente só tendo isso em mente já tá  
**Natan Rodrigues De Oliveira:** Boa,  
**Erika Miwa Takahama:** ótimo.  
**Natan Rodrigues De Oliveira:** boa. Fechou.  
**Erika Miwa Takahama:** que também falei isso para vocês, mas assim não é 100% de certeza que é isso, foi o que eu peguei da apresentação. No.  
**Natan Rodrigues De Oliveira:** Beleza, mandei lá. Bora começar aqui, gente. Compartilhar  
**Maicon Barbosa Fiuza:** Bora.  
**Natan Rodrigues De Oliveira:** aqui. Beleza. Alguém quer comentar algo que entregou no dia de ontem?  
**Maicon Barbosa Fiuza:** Done não, man.  
**Natan Rodrigues De Oliveira:** Beleza. Code review. Tem uma comigo aqui. Adaptar controller. Tá em code review. Esse cara, eu vou fazer só um teste ali.  
   
 

### 00:06:26

   
**Natan Rodrigues De Oliveira:** Eh, eu tô esperando Malvar mandar ali um um contrato de autoeput em stagion para ver se tá tudo certinho. Mas aí com esse cara aqui a gente já tem ali a entrada do controller já apontando pro pra classe de route ali que eu criei, tá? Beleza? Mapear a criação do step V2  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Michael.  
**Maicon Barbosa Fiuza:** Esse cara aí é a criação do evento Cafi que a gente vai ler, né? Aí tô deixar alguns comentários ali sobre o Worker, né? Aí eu já vou subir esse cara agora e à tarde minha ideia é testar em stage ali para ver se a parte do cap que tá funcionando ali. Criei a série lá no canal pra leitura do tópico aí. Mas eu te dou um toque também para não atrapalhar teu teste ali, né? Que eu acho que tu vai testar em stage do sua brin também, né?  
**Natan Rodrigues De Oliveira:** É boa.  
**Maicon Barbosa Fiuza:** A gente se alinha aí nessa parte.  
**Natan Rodrigues De Oliveira:** Valeu. Fechou. Eh, esse cara eu tava fazendo em paralelo, a gente não tava enviando o o evento, né, de application não criada lá no banquinho.  
   
 

### 00:07:29

   
**Natan Rodrigues De Oliveira:** E aí eu peguei um teste ontem com Malvar e aí a gente a gente seguiu com fluxo mesmo o contrato não não tendo sido criado lá no banquinho. Aí eu adicionei esse cara aqui pra gente pra gente pra gente subir, né? Beleza. Eh, também tá em C review. Fazendo tem a Renata iframe click sign um spike, né?  
**Renata Dias Batista:** Isso. Esse aí. Então eu já tô eh tentando refinar um pouquinho mais pra gente ter o que conversar. Eu acho que a gente pode marcar só nos três, né, para poder fazer esse refinamento. Nós três  
**Natan Rodrigues De Oliveira:** Ah,  
**Renata Dias Batista:** deves.  
**Natan Rodrigues De Oliveira:** seria bom a Érica também. A Érica e o Henrique.  
**Renata Dias Batista:** Tá, eu  
**Erika Miwa Takahama:** Acho que pode colocar todo mundo e aí se você quiser colocar opcional e eu,  
**Renata Dias Batista:** vou.  
**Natan Rodrigues De Oliveira:** Eh  
**Erika Miwa Takahama:** Henrique e o Gui, talvez.  
**Renata Dias Batista:** Uhum. Tá. E aí eu tô só dando aqui uma, vou tentar resolver isso hoje, marcar hoje, eh, a, a, na parte da tarde paraa gente poder dar uma refinada melhor, né?  
   
 

### 00:08:28

   
**Renata Dias Batista:** Isso aí.  
**Natan Rodrigues De Oliveira:** Beleza. Ah, indo aqui para baixo. Esse cara aqui é só história mesmo, só para representar as tes que estão abaixo dela. A tesque C eu também tô implementando agora. Isso aqui para adaptar o state testk, pra gente poder deixar genérico e adaptar o fluxo V1 do contract do autoecit pra gente poder também ir buscando na LAP conforme eles vão adaptando lá do lado deles, né? A gente deixa isso preparado aqui dentro de casa. Eh, ouvi eventos da Lap,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Michael.  
**Maicon Barbosa Fiuza:** Esse daí é a história aí. O que eu tô mexendo mesmo é aquele ali de baixo que é o  
**Natan Rodrigues De Oliveira:** Ah, tá.  
**Maicon Barbosa Fiuza:** create case. Aí eu tô subindo esse cara dá uma adaptadinha ali também no que agora a gente tá recebendo os campos como no label ali, né? Aí só para não quebrar ali o o outro fluxo. Aí tirando esse vai ter mais uma tesque aí. Aí já mata essa essa parte.  
   
 

### 00:09:26

   
**Maicon Barbosa Fiuza:** Mas esse daí eu já consigo subir hoje à tarde ali para C review.  
**Natan Rodrigues De Oliveira:** Fechou. Beleza, gente. De board. É isso. Não tem muito mais coisa aqui no Tio. Beleza. Algum comentário aí? Alguma pergunta?  
**Maicon Barbosa Fiuza:** Acho que não tem pr hoje,  
**Natan Rodrigues De Oliveira:** Partiu a música?  
**Maicon Barbosa Fiuza:** né? Acho que é as duas.  
**Natan Rodrigues De Oliveira:** Parece que sim. Parece que sim.  
**Renata Dias Batista:** Eh, ontem a gente teve uma reunião com o outro time e aí eu tinha feito aqui uns eh listado aqui nossos acessos. Aí eu dei permissão no arquivo, mas aí acabou que consegui colocar criar uma página nova lá no Confluence. Então a nossa primeira página já tá já tem alguma alguma, algum conteúdo, né, pra gente poder acessar. E aí sempre que vier alguém novo ou precisar de de dos acessos, esses são os principais. E aí a gente vai editando conforme precisar a  
**Maicon Barbosa Fiuza:** Show demais.  
**Renata Dias Batista:** matu  
**Maicon Barbosa Fiuza:** Ficou  
   
 

### 00:10:30

   
**Natan Rodrigues De Oliveira:** Beleza, valeu,  
**Maicon Barbosa Fiuza:** top.  
**Natan Rodrigues De Oliveira:** R.  
**Erika Miwa Takahama:** Eh, só um ponto. Eu falei ontem, né, no quando a R mostrou a coisa do iframe, eh, eu falei que eu ia marcar um papo para mostrar um pouco da sugestão que a gente tava querendo dar para pro iframe no front, né? Eh, tá bem f\*\*\* de reunião esses dias. Vocês acham que seria eh ruim eu marcar para sexta-feira? Será que atrapal atrapalharia o refinamento de vocês de hoje? Acho que não,  
**Renata Dias Batista:** Acho que não.  
**Erika Miwa Takahama:** né? É o a ideia em si. Na verdade, vocês têm o tempo? Agora sim, vamos rapidinho. Eu posso mostrar para vocês a sugestão.  
**Maicon Barbosa Fiuza:** Bora.  
**Renata Dias Batista:** Sim,  
**Maicon Barbosa Fiuza:** Ah.  
**Renata Dias Batista:** sim, tranquilo.  
**Erika Miwa Takahama:** É isso. Perdão, Gui, você acabou de entrar na na dele. Já tá um causa.  
**Guilherme Malinski:** Que aconteceu?  
   
 

### 00:11:24

   
**Guilherme Malinski:** Você precisando de alguma  
**Erika Miwa Takahama:** Eu vou mostrar só aquela estuda que eu fiz sobre assinatura em tela,  
**Guilherme Malinski:** coisa?  
**Erika Miwa Takahama:** só porque a Rei vai puxar hoje na parte da tarde um refinamento eh do airframe. E aí eu acho que talvez vale só passar pra galera. E aí também a agenda tava minha principalmente tá horrorosa, então só conseguiria a sexta e a talvez seja tarde mais, não sei. Eh, boa. Rapidinho, gente. Eh, aqui a proposta da assinatura em tela é que a gente hoje, na verdade, deixa eu ver se eu consigo mostrar para vocês como é o que eu tinha visto. Hoje a gente tem esse modal bem fechadinho, pequenininho, né, para assinatura na versão mobile. Não sei porque que não tá carregando aqui, mas enfim. E aí, como é uma visualização meio ruim, né, para celular, o o modal meio pequenininho, a gente tava querendo sugerir para que esse modal expandisse eh em tela inteira, tela cheia. Eh, aqui, eh, teria uma tela inicial de introdução, né, pra gente falar um pouco das orientações de como que vai ser assinar esse contrato.  
   
 

### 00:12:26

   
**Erika Miwa Takahama:** E aí tendo um um botão aqui fixo de ler e assinar contrato. Quando a pessoa clica nele, já vai abrir o iframe ali do click sign, só que tela cheia. Eh, e aí, eh, não sei, né, se seria possível fazer aqui. Acho que vem muito da percepção de vocês, mas aí tendo a tela cheia, a gente tem o mesmo campozinho lá, né, de assinar o contrato aqui dentro, o header deles. Eh, também mantive o xizinho aqui de fechar do deles, né? Se ele o usuário clicar em fechar aqui, ele retorna para essa tela de introdução que a gente tem. Eh, senão ele continua clicando aqui em assinar. eh, vai paraa tela, né, do confirmação de dados daquela pessoa, preencheu tudo, legal, avançou, ele tem a tela de token. Eh, aqui o usuário vai receber o token, né, aqui pelo celular. E aí ele já preenche aqui certinho. Clicou em finalizar, tem o loading do click sign e aí a gente cai numa tela nossa de sucesso falando que vai cair o dinheiro, tá tudo certinho. E a gente incentiva a pessoa também a já baixar o aplicativo para acompanhar ali as informações do crédito para quando vir todas as informações de boleto, ela já tem o o aplicativo baixado.  
   
 

### 00:13:43

   
**Erika Miwa Takahama:** Aí acho que só uma observação que aqui o texto, né, seria um parâmetro para que cada BU colocasse o que seja necessário, né, para seguros talvez a informação aqui seja diferente.  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** E e aí para autoequity e esse aqui serve para home pode ser outra coisa também. Então isso também tem que ser variável. Eh, mas a sugestão é essa. A maior acho que alteração aqui seria de deixar esse iframe em tela cheia. Vocês acham que seria possível fazer isso?  
**Renata Dias Batista:** Acho que sim, por causa do tinha uma uma parte lá de como é que fala de renderização que é é editável, customizável. Então eu acredito que dá para poder fazer essa parte. Sim.  
**Natan Rodrigues De Oliveira:** Legal.  
**Erika Miwa Takahama:** Sucesso. É isso. Eh, a gente ainda que tentou manter todas as coisas do iframe, só tentando deixar uma visualização um pouco mais fluída. Fechou?  
**Natan Rodrigues De Oliveira:** Boa. Ô, ô,  
**Erika Miwa Takahama:** É isso.  
**Natan Rodrigues De Oliveira:** Érica, eh, você pode compartilhar esse link com a gente que a gente usa na nesse,  
   
 

### 00:14:44

   
**Erika Miwa Takahama:** Claro. Compartilhou. Sim.  
**Natan Rodrigues De Oliveira:** nesse refinamento que a gente vai ter aí. Só um ponto ali, eu vi eu vi que você colocou um botão baixado aplicativo lá na última tela. Eh, mas eu já não tô no app.  
**Erika Miwa Takahama:** Não, você tá na na web, no veio do do da link page e aí você tá na experiência totalmente web. Não sei se tem experiência que pode ser dentro do app, Gui, você sabe?  
**Guilherme Malinski:** de first low. Eu acho que não, eu acho que é só top, tá?  
**Erika Miwa Takahama:** Topap. É verdade. Topap  
**Guilherme Malinski:** E aí, ô, ô Natã,  
**Natan Rodrigues De Oliveira:** อื  
**Guilherme Malinski:** por que que é o direcional de baixar o app, né? Até para poder fazer o top depois, tá? Já deixar direcionado ali.  
**Erika Miwa Takahama:** tá,  
**Guilherme Malinski:** Mas é um ponto, cara, não é só topup, né? Dá para fazer o consignado lá também pelo app, se eu não me engano, e aí funciona para todo mundo e o direcionar para baixar o  
   
 

### 00:15:43

   
**Natan Rodrigues De Oliveira:** Ah, tá. Esse cara,  
**Guilherme Malinski:** aplicativo.  
**Natan Rodrigues De Oliveira:** esse cara então é, é, é eh quando eu tô falando de cliente ouro, eu não tô falando necessariamente de um cliente que já tem um app,  
**Guilherme Malinski:** Não,  
**Natan Rodrigues De Oliveira:** que tá fazendo a jornada pelo app.  
**Guilherme Malinski:** não é não, não é no site mesmo,  
**Natan Rodrigues De Oliveira:** Ah, tá,  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** entendi,  
**Guilherme Malinski:** No site mesmo.  
**Natan Rodrigues De Oliveira:** entendi.  
**Guilherme Malinski:** E aí eu pode ser mobile ou desktop lá. que desktop não dá para fazer quase nada ali,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Erika Miwa Takahama:** mas acho que pensando que no futuro, né, esse fluxo também, esse componente também vai servir para Top, é um bom ponto de talvez ser um parâmetro ali pra gente mudar eh essa esse botão para só tipo entendí fecha esse fluxo, né?  
**Guilherme Malinski:** Mas eu gosto,  
**Erika Miwa Takahama:** Pode ser.  
**Guilherme Malinski:** tá, de mandar pro app, porque é o que você falou ali, né? Ele vai acompanhar o crédito dele lá no app e se ele quiser solicitar um top, fica tudo lá no app. Aí ele se tenta se autoservir sozinho e para conseguir nada a mesma  
   
 

### 00:16:32

   
**Erika Miwa Takahama:** Mas, mas top ele se ele já tá no app,  
**Guilherme Malinski:** coisa.  
**Erika Miwa Takahama:** a gente só tem que fechar a tela, né? O componente que ele já tá no app.  
**Guilherme Malinski:** Ah, de usar esse componente no app, você  
**Erika Miwa Takahama:** Isso.  
**Guilherme Malinski:** fala.  
**Erika Miwa Takahama:** Se no futuro assim tiver top e usar esse componente no app, eh talvez seja interessante esse botão, eh,  
**Guilherme Malinski:** Ah, sim,  
**Erika Miwa Takahama:** ser um parâmetro ali para falar de tipo, beleza,  
**Guilherme Malinski:** sim.  
**Erika Miwa Takahama:** eh, quando tá no aplicativo aqui, só tá o entendi e só fecha o componente, né?  
**Guilherme Malinski:** Uma dúvida, Natã. Hoje em consignado a gente usa esse componente de microfrontend aí também,  
**Natan Rodrigues De Oliveira:** Qual componente?  
**Guilherme Malinski:** esse do contrato que a gente tem  
**Natan Rodrigues De Oliveira:** Sim, sim,  
**Guilherme Malinski:** atual,  
**Natan Rodrigues De Oliveira:** a gente usa, a gente usa aí,  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** ô Érica, só mais uma pergunta. Ah, o texto que deve ser parametrizável é esse? É esse o dinheiro cairá na sua conta bancária das próximas horas?  
   
 

### 00:17:37

   
**Natan Rodrigues De Oliveira:** todo o resto. Ah, tá beleza. Beleza, fechou.  
**Guilherme Malinski:** Eu  
**Natan Rodrigues De Oliveira:** Ficou muito bom, tá? Gostei. Gostei. Tá  
**Guilherme Malinski:** vou pôr lá no épico também, tá? Do iframe lá.  
**Natan Rodrigues De Oliveira:** legal.  
**Guilherme Malinski:** Eu eu criei um épico detalhando um pouco mais lá a história que a gente vai ter que fazer para finalizar e aí depois eu eu mando ali no canal também, só para vocês terem visão, tá? Agora que tem um Figma também ali da Érica, eu já coloco aqui também. Ó,  
**Renata Dias Batista:** Até mais,  
**Guilherme Malinski:** Natã,  
**Renata Dias Batista:** gente.  
**Guilherme Malinski:** aí rapidão, não, não precisa da PI Planing lá, tá? te respondi ali rapidão. Eh, a Carol me chamou ali, eu vou dar um contexto só do que que vai ser cada iniciativa que a gente vai puxar, tá? E ver se tá faltando alguma coisa lá que a outra tribo vai ter dependência na gente, mas no geral é aquilo mesmo, tá? Talvez vai vir agora, vou só confirmar hoje à tarde numa agenda com os stakeers de alta, aquele end point de cancelamento. Aí a gente tenta encaixar ele aí depois nas nossas sprints, não? Beleza, tá bom. Ah, pô, coisa maravilhosa, então, porque vai vai ser muito bom. Priorizei lá com alto já. Aí eu só vou ver com Rodrigo lá, tá? Mas deu certo lá. Chorei muito lá e deu bom. Maravilha. Só não tem a integração de na ativar o link lá, essas coisas que tá, tá bom. Aí a gente depois só refina isso melhor para depois fazer tudo certinho. Mas maravilha.  
   
 

### A transcrição foi encerrada após 00:20:18

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 jul. 1, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MDFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?usp=drive_web&tab=t.c81jdwg0hryk) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobrindo correções de webhooks, métricas de CRM e migração de API.  
  
**Correções e status operacional**  
A equipe validou estratégias para tratar webhooks duplicados e finalizou correções de bugs em notificações. O status dos cartões de desenvolvimento e atividades de assinatura automática foi reportado para acompanhamento.  
  
**Integrações e métricas CRM**  
Foi solicitada a criação de links com UTMS para monitorar métricas de clique e download. O time definiu necessidades de banco de dados para recebimento de débitos detalhados.  
  
**Planejamento API e Idempotência**  
Decidiu-se agendar um refinamento futuro para dividir o rollout da API 3.0 em etapas. O grupo enfatizou a necessidade de garantir a idempotência do sistema contra eventos duplicados.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Mover cards: Mover a tarefa 195 e outras pendentes para a fila da Dani no sistema.
  - \[Natan Rodrigues De Oliveira\] Cancelar card: Cancelar a tarefa 198 referente a documentação nos cards anteriores.
  - \[Maicon Barbosa Fiuza\] Alterar dados: Atualizar os dados do assinante automático em produção antes de realizar o merge.
  - \[Guilherme Malinski\] Abrir thread: Iniciar uma discussão com o time sobre a priorização dos ajustes nos campos do banco.
  - \[Renato Filippelli\] Compartilhar analise: Enviar as descobertas do Datadog e MCP para o time de componentes.
  - \[Henrique Luiz Sousa\] Discutir Datadog: Conduzir a reunião agendada para amanhã às 16 horas para repassar os problemas identificados no Datadog.
  - \[O grupo\] Planejar migração: Realizar a reunião de refinamento amanhã para definir o plano de migração da API 1.9 para 3.0.

  
  

### **Detalhes**

  - **Ajustes em webhooks e validação de estágio**: Renata Dias Batista discutiu o erro de webhooks duplicados no iframe, informando que a solução envolveu a criação de uma estratégia para juntar os dois webhooks e tratá-los de forma diferenciada em estágio de validação. Embora as correções iniciais tenham sido feitas, testes adicionais na versão 1 (V1) ainda são necessários para assegurar o funcionamento correto e evitar a perda de dados ([00:03:30](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.llnai58ogi50)).
  - **Correções de bugs e movimentação de cards**: Renata Dias Batista corrigiu um bug relacionado às notificações de SAN, decorrente de regras tratadas incorretamente, estando na fase final de testes. Quanto à gestão de cards, Natan Rodrigues De Oliveira solicitou a movimentação de itens, incluindo os cards 195 e outros, para "Dani" ([00:04:35](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.h9bnft49exct)). O card 198 poderá ser cancelado, pois a documentação já foi tratada em outros cards, e há um card aguardando retorno de Guilherme Malinski sobre a implementação de "inner source" ([00:05:49](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.7sjmn4ajyyj)).
  - **Atualizações sobre assinatura automática**: Maicon Barbosa Fiuza reportou o status das atividades de assinatura automática, com dois itens em code review e dois em desenvolvimento ([00:05:49](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.7sjmn4ajyyj)). Maicon Barbosa Fiuza já testou a parte de contrato da assinatura automática e está finalizando o card 170, que trata de visibilidade de falhas, além do card 167, focado no cadastro do assinante em produção. Foi ressaltada a necessidade de alterar os dados do assinante automático em produção antes do merge ([00:07:01](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.gcg067dq9c6g)).
  - **Solicitação de métricas para CRM**: Guilherme Malinski abriu um chamado com o time de CRM para a criação de um link contendo UTMS, visando acompanhar métricas de clique e download em um componente interno. O time de CRM, representado por Léo, priorizou a entrega do link para o dia atual, visto que a entrega anterior foi dedicada a outros benefícios ([00:07:01](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.gcg067dq9c6g)).
  - **Definição de integração e campos de dados**: Guilherme Malinski informou que abrirá uma thread para definir se o time deve realizar ajustes ou auxiliar na adição de novos campos no banco de dados para o recebimento de débitos detalhados ([00:08:12](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.4j8o9zdxh3dv)). Natan Rodrigues De Oliveira confirmou que as entregas de débitos e garantidor em produção foram realizadas e que André, responsável pela iniciativa, realizará testes à tarde ([00:09:06](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.v1iz65w6l2ry)).
  - **Apoio à esteira de alta**: Guilherme Malinski agendou um touch point para as 14:00, envolvendo André, Maicon Barbosa Fiuza e Renata Dias Batista, para avaliar a necessidade de suporte na antiga esteira de alta. O objetivo é assegurar que a equipe tenha suporte necessário para tocar suas atividades atuais ([00:09:06](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.v1iz65w6l2ry)).
  - **Planejamento para a API 3.0 e ClickSign**: Renato Filippelli levantou preocupações sobre o planejamento para a virada de chave para a API 3.0 da ClickSign, ressaltando a falta de visibilidade sistêmica sobre o rollout ([00:09:54](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.vl2dzuzd9l67)). Foi esclarecido que o domínio de "Contracts" possui uma interface V2 com novos endpoints, enquanto o "ClickSign" possui uma API 3.0, necessária para a funcionalidade de assinatura em tela ([00:11:20](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.jqudbvqtcw4y)). A nova arquitetura exige tanto a migração para Contracts V2 quanto o rollout da API 1.9 para 3.0 ([00:16:08](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.ire665iujw4n)). Ficou decidido que o tema será discutido em uma reunião de refinamento agendada para o dia seguinte, visando dividir o processo em etapas ([00:18:18](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.qqccsmi07agg)).
  - **Tratamento de idempotência**: Henrique Luiz Sousa enfatizou a necessidade de garantir a idempotência ao receber eventos duplicados, independentemente da correção do fluxo de API. Embora a correção da fonte do problema seja necessária, o sistema deve ser capaz de lidar com a duplicidade de eventos, com Renata Dias Batista confirmando que partes do código já possuem verificações, mas que um plano de garantia total é necessário ([00:20:17](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.krbaw8h592rf)).
  - **Revisões de código no Signature Manager**: Renato Filippelli compartilhou que realizou revisões de código (PRs) no Signature Manager, incluindo índices e correções de configuração identificadas via Datadog e MCP. Henrique Luiz Sousa agendou uma reunião para as 16:00 do dia seguinte para realizar o repasse destas atividades e discutir o endereçamento dos problemas ([00:20:52](https://docs.google.com/document/d/1oNRD09uC7r4QuQBPIdVVr3mqU76Irdc4gGZxrGDoc6U/edit?ouid=108913238464406425154#heading=h.46ka9a54zvck)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xN7MirIcCdEw37s_AjiyDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 1, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:20**

  

**Renata Dias Batista:** Bom dia.

**Natan Rodrigues De Oliveira:** E aí,

**Renata Dias Batista:** Eia.

**Natan Rodrigues De Oliveira:** B?

**Maicon Barbosa Fiuza:** E aí, gente, belezinha com

**Renata Dias Batista:** Ah,

**Natan Rodrigues De Oliveira:** E aí,

**Maicon Barbosa Fiuza:** vocês?

**Renata Dias Batista:** beleza.

**Natan Rodrigues De Oliveira:** Eu

**Maicon Barbosa Fiuza:** Sempre que eu entro na dele eu vejo que eu estou muito descabelado. Aí aquele momento assim que eu me vejo no dia, né?

**Renata Dias Batista:** Eu tiro, eu tiro o microfone, coloco microfone. Aí quando eu vou ver, tá daquele jeito, sabe? Parece um sol.

**Maicon Barbosa Fiuza:** Fem marcado o cabelo. Acontece direto.

**Natan Rodrigues De Oliveira:** eu tô pensando cortar o meu. Eu vou amanhã no eu vou amanhã no almoço.

**Maicon Barbosa Fiuza:** Mas eu vou caçar alguém para cortar hoje porque desde que eu me mudei, eu não consegui achar cabeleir ainda.

**Natan Rodrigues De Oliveira:** p\*\*\*\*,

**Maicon Barbosa Fiuza:** Então, eu tô no está de barril aqui sem corte

**Renata Dias Batista:** É ruim por isso, né? Até você achar tudo que você já te

**Maicon Barbosa Fiuza:** cabelo.

  
  

### **00:01:20**

  

**Natan Rodrigues De Oliveira:** é,

**Renata Dias Batista:** acostuma.

**Natan Rodrigues De Oliveira:** nossa, é muito ruim isso. Muito ruim. Quando eu me mudo também, eu fico acho que uns mês e meio assim procurando gente para cortar, vendo onde é

**Maicon Barbosa Fiuza:** Mano,

**Natan Rodrigues De Oliveira:** melhor.

**Maicon Barbosa Fiuza:** até agora procurando um açug aqui que tem só um mercado que é a Copa aqui perto, mas o açug lá, nossa, é muito caro, muito caro. Saudade de açog de bairro.

**Natan Rodrigues De Oliveira:** Não, você falou que é o Swift aí, né?

**Maicon Barbosa Fiuza:** É a COP, mas tem lá na COP tem um subitzinho, mas tem o açog de lá já é bem caro também.

**Natan Rodrigues De Oliveira:** Tô ligado,

**Guilherme Malinski:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** Dian.

**Guilherme Malinski:** Bê.

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom,

**Renato Filippelli:** Hello.

**Natan Rodrigues De Oliveira:** hoje é quarta.

**Guilherme Malinski:** Quarta

**Natan Rodrigues De Oliveira:** Te crer.

**Guilherme Malinski:** Так.

**Renato Filippelli:** Pode crer.

**Natan Rodrigues De Oliveira:** Pode crer,

**Renato Filippelli:** Você é bom ou ruim?

  
  

### **00:02:17**

  

**Renato Filippelli:** Pode

**Natan Rodrigues De Oliveira:** cara.

**Renato Filippelli:** crer.

**Natan Rodrigues De Oliveira:** Meio da semana, né? Então acho que é meio que bom e meio que ruim ao mesmo tempo. E aí, considerando final de Q2?

**Renato Filippelli:** Agora que é três, né? aqui dois e já

**Natan Rodrigues De Oliveira:** Mas calma aí, pô. Calma aí. A semana ainda não acabou.

**Renato Filippelli:** foi.

**Natan Rodrigues De Oliveira:** É tipo aquele aquele bom dia, aquele bom dia depois do meio-dia que você não não almoçou. Só conta depois do almoço. Ô, dá para começar não. Olha lá, eu compartilhei ontem, então manda aí alguém.

**Renata Dias Batista:** Deixa eu compartilhar aqui.

**Natan Rodrigues De Oliveira:** Manda aí.

**Renata Dias Batista:** Ã, primeiro aqui em ajustes tem um flegado com o Natã. Quer comentar?

**Natan Rodrigues De Oliveira:** Ô,

**Renata Dias Batista:** Não precisa.

**Natan Rodrigues De Oliveira:** e esse daí, esse daí eu passei pro pessoal de components. Eh, eu não sei se vale a pena mandar o card também ali. Eu vou ver com o Henrique depois como é que faz isso, tá?

  
  

### **00:03:30**

  

**Renata Dias Batista:** Tá beleza.

**Natan Rodrigues De Oliveira:** Mas por enquanto pode

**Renata Dias Batista:** Uhum. Tenho aqui com o Renato sobre,

**Natan Rodrigues De Oliveira:** pular.

**Renata Dias Batista:** nossa, eu acho muito difícil sobre servido.

**Renato Filippelli:** É, não é fácil não.

**Renata Dias Batista:** Click.

**Renato Filippelli:** Me enrolo também para falar. Eh, eu tava fazendo umas análises, conversando com a Rei, com o Natã ontem. Eh, eu queria trazer um ponto pós dele sobre isso. Aí não finalizei, eh, não cheguei, não, não entregava dessa tarefa ainda e depende do que a gente for conversar depois.

**Renata Dias Batista:** Beleza. Ã, aqui comigo do iframe tem eh o erro aqui dos dos web hooks que estão chegando duplicados. Eh, também vai depender ali um pouquinho do que que a gente tem para conversar e tudo mais, mas eu já fiz um, juntei ali os dois, eh, webs para poder tratar ele diferente, tá? Em stage validation. Eh, já criei algumas coisas, passaram ali, tem que fazer um pouquinho mais de teste ali, principalmente com a V1 para poder ver que que vai comportar direitinho e não vai perder nada no meio do caminho.

  
  

### **00:04:35**

  

**Renata Dias Batista:** Ã, com relação a esse outro bug aqui também, que é os os SAN estavam sendo notificados, eh eu também já corrigi, tô finalizando ali a parte de teste e tudo mais. Eh, o Michael até passou ali pelo problema, então era as rules que eu tinha tratado ali de de forma diferente. E dessa parte é só criação da tela. Tem um card aqui para criar. Eu acho que nem eu criei nem o o Gui, mas eh falta ali os ajustes aqui. Eh em contra de outros segmentos. Tem algumas aqui com Natã em Code Review Stage Validation.

**Natan Rodrigues De Oliveira:** Hum. Tem. Eh, eu eu fiz eu fiz as entregas hoje. Ô, você pode, por favor, mover a que tá em code review para Dani, a 195 que tá stage validation e a de

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** baixo também, por favor.

**Renata Dias Batista:** Pra dona

**Natan Rodrigues De Oliveira:** Aí não para para Dani, para Dani.

**Renata Dias Batista:** também

**Natan Rodrigues De Oliveira:** As próximas eu já trago mais certinho.

**Renato Filippelli:** acho que foi para cancelado.

**Renata Dias Batista:** cancelado,

**Renato Filippelli:** É, você tá jogando para cancelado.

**Maicon Barbosa Fiuza:** Você para cima ali.

  
  

### **00:05:49**

  

**Renata Dias Batista:** Donic.

**Natan Rodrigues De Oliveira:** Ah, é isso.

**Renata Dias Batista:** Ah, fala sério. Depois eu volto lá no

**Natan Rodrigues De Oliveira:** Ajusto, justo aí, só para passar ali também.

**Renata Dias Batista:** outro.

**Natan Rodrigues De Oliveira:** Eh, cara, eu acho que esse 198 deve ter sido alguma coisa ali que o que o que o agente criou, né? Mas eu já fiz tudo com relação à documentação também nos cards anteriores. Eu acho que eu vou cancelar essa, então eu posso cancelar depois. A de baixo, eh, esse daí eu tô esperando o Guim me dar um retorno para ver se a gente vai fazer o inner source, tá? E aí, essa parte aí do do inner source é o que eu tô tentando registrar nesse card, beleza? É isso.

**Renata Dias Batista:** Esse aqui. E tá flegado, mas é do backofice, não precisa. E aqui de assinatura automática com Michael tem duas encod review e duas eh sendo

**Maicon Barbosa Fiuza:** Boa, boa.

**Renata Dias Batista:** feitas.

**Maicon Barbosa Fiuza:** Essa primeira Nicod review ali é a parte do contrat que faz a parte assinat automático. Consegui testar esse cara ontem, eu deixei já no card, tá liberado para review.

  
  

### **00:07:01**

  

**Maicon Barbosa Fiuza:** Eu só não posso esque esquecer de alterar ali o em prod, né,

**Renato Filippelli:** O sea,

**Maicon Barbosa Fiuza:** a os dados ali do assinante automático ali antes de emergar esse cara. Aí eu sou tô com esse adendo na cabeça ali antes de mandar para frente. Aí eu tô fazendo aquele eh o 170 ali que é ajuste com os erros ali quando falha também pra gente ter essa visibilidade. E o 167 eu puxei agora que é basicamente cadastrar ali o signer em prod ali,

**Renato Filippelli:** О.

**Maicon Barbosa Fiuza:** né? O automático ali. M.

**Renata Dias Batista:** Beleza, debord. É isso.

**Guilherme Malinski:** Eh, rapidinho. Sobre aquele link, ô, ô, eu já abri um chamado pro time de eh CRM lá criar esse link com até com um, como que ele chama lá? Acho que é o o UTMS, se eu não me engano, que é para poder acompanhar lá quantas pessoas estão clicando e fazendo o download lá, que eu acho que é uma métrica legal pra gente ter dado que vai ficar dentro do nosso componente. E aí eles estão, o Léo falou que vai priorizar para hoje.

  
  

### **00:08:12**

  

**Renata Dias Batista:** Угуm.

**Guilherme Malinski:** Ontem ele não conseguiu porque eles estavam fazendo uma entrega lá para benefício, se eu não me engano. E hoje ele já vai conseguir me dar o o link ali, tá? Que ele vai priorizar com o time. Aí eu te mando ali para poder incluir na última telinha, tá bom?

**Renata Dias Batista:** Так,

**Guilherme Malinski:** Eh, o do Natã. Ô, Natã, eu falei um pouco ali com o Felipe, mas ele ele falou de novo para fazer que eu que eu já falei que eu ia fazer, mas acabei não fazendo ontem, que abrir uma trad que ela vai querer priorizar, tá, para fazer, se ele vai priorizar o ajuste do lado dele ou se a gente vai ajudando eles ali a fazer esse acréscimo dos novos campos lá no banquinho para chegar esses débitos detalhados lá, né? Então eu vou abrir agora cedo essa trad ali só para perguntar. Eu já te incluo nela também e assim que o pessoal for me respondendo, a gente já sai com um direcional ali para ver se puxa agora ou se deixa eles fazer, tá bom? Eh, hoje à tarde tem também um touch point ali que eu marquei, tá?

  
  

### **00:09:06**

  

**Guilherme Malinski:** Só para ver ali com o André se ele tá precisando de alguma coisa pra antiga esteira de alta. Eu acho que eu inclui todo mundo aqui. Acho que eu, não inclui o Natã, mas o André ali, o pessoal que tá mais à frente dessa iniciativa para deixar o Maichael e a Renata mais tranquilo ali com as atividades que eles já estão tocando. Mas é mais para ver se eles precisam de algum apoio, alguma coisa ali na esteira antiga, tá? É duas horas ali a agenda. Aí se puder priorizar para entrar, já alinhei lá com o André também. Beleza? Bom, acho que são só tudo isso aí.

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** Ah. Yeah.

**Natan Rodrigues De Oliveira:** Beleza, não era mais para reforçar mesmo a minha pergunta era mais para reforçar mesmo essa questão, forar mesmo. A minha pergunta era mais para reforçar mesmo essa questão, porque eu já fiz a entrega, tá? A gente já tá com os débitos passando e também eh garantidor passando em produção. Aí o André, ele falou que vai testar hoje à tarde. Eh, ele ele vai falar ali depois, né?

  
  

### **00:09:54**

  

**Natan Rodrigues De Oliveira:** Mas ele falou que vai testar hoje à tarde a parte dos débitos, tá? E da solicitação de pagamento. E aí eu só queria saber porque eh eh eh porque agora eu tô meio só esperando mesmo essa esse retorno da TAT, tá? Mas aí lá na tradou acompanhar.

**Renato Filippelli:** Boa. Eh, eu queria alinhar com vocês como que a gente tá planejando a virada para Click V3. Eh, eu não tô com uma visão muito boa e não sei se se de fato tem um planejamento ou não, aí queria ouvir de vocês. Eu perguntei pro Gui ali, ele falou que em teoria a gente já poderia nascer na V3, mas eu não vi sistemicamente a gente fazendo esse rollout, né?

**Guilherme Malinski:** É, não. O o que que acontece, ô Renato, aí eu te expliquei ele meio separado, mas eh pra antiga esteira de alto, que é a que o André tá tocando, ele aí, Natã, você me corrige, eles já estão apontando pra nossa PI3.0 ou ainda não? A que o André tá utilizando ali?

**Natan Rodrigues De Oliveira:** Não, ô Gui, não são coisas diferentes, mano. Tem os novos end points de contracts e tem a V3, a Click, que em teoria deveria ser transparente para para todas as BU.

  
  

### **00:11:20**

  

**Natan Rodrigues De Oliveira:** Mas te eh te respondendo, o André só vai usar um dos end points novos, que é a solicitação de pagamento. O resto vai continuar com os end points atuais.

**Guilherme Malinski:** Tá. Eh, tá. Se era para ser transparente da 1.9 para 3.0, existe rollout. Então aqui para fazer em alguma coisa, cara? Eu fico, eu tô muito confuso, tá? Porque eu eu sempre comento uma coisa e a gente, eu acabo entendendo que aí se eu vou repassando a informação, tá? Mas vamos, só para mim entender, então,

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** a API 3.0, ela tem os novos end points lá que a gente criou, que um deles é a solicitação de pagamento. É

**Henrique Luiz Sousa:** Что?

**Guilherme Malinski:** isso?

**Natan Rodrigues De Oliveira:** Não, Gui, eh, são dois são dois são duas frentes são duas interfaces diferentes, tá?

**Guilherme Malinski:** Tá,

**Natan Rodrigues De Oliveira:** Tem a os novos end points de contracts que a gente pode chamar de V2 até para poder separar,

**Guilherme Malinski:** tá.

**Natan Rodrigues De Oliveira:** tá? E aí os end points V2 de contracts, os clientes que vão usar, que tem aí a separação do pagamento, né, e tudo mais.

  
  

### **00:12:36**

  

**Natan Rodrigues De Oliveira:** Aí, eh, do lado do SGM tem o consumo dos novos end points V3 da ClickSign, que aí novamente em teoria deveria ser transparente pros clientes. Mas eu acho que o que o Renato tá trazendo é porque a gente teve, né, toda essa essa questão de duplicação de eventos com dois com dois web hooks cadastrados e como que a gente tá pensando em fazer esse rollout para virar a chavinha da V1 para V3, da Click Sign, tá? E aí independe. Eh, consignado, nem tá passando por pelo novo fluxo de contracts, eles também vão ser eh direcionados para V3, por exemplo. Só para ficar claro. Aí eu acho que quem pode mais dar uma luz aqui pra gente é a Renata, que participou um pouco mais desse desenvolvimento. Ô, R, o que que você acha com relação a rollout?

**Renato Filippelli:** A gente pode sentar e conversar sobre isso, tá gente? Mas acho que o importante é é ter isso no radar. Eu acho que se tá do nosso lado, melhor quanto antes a gente fizer. Aí a tasca de ID que eu tava vendo ali, ela na verdade ela funciona, mas o principal problema é que a gente recebeu o mesmo evento em duas camadas, né?

  
  

### **00:13:52**

  

**Renato Filippelli:** porque a gente acabou ligando ali em produção. Então, de fato, o que se a gente virar tudo para um lado, fica mais fácil o controle e até reduz as cargas na app ali. Mas eu marquei um, eu não sei se eu queria trazer esse ponto para todo mundo ficar na mesma página e a gente pode ir discutindo os próximos passos. A minha maior preocupação é qual use case a gente tá deixando de atender por conta de não tá na V3 ainda. V3 dá click sign aí, se eu não me engano é assinatura em tela, né?

**Guilherme Malinski:** Boa. Aí, qual que é a a relação eh da assinatura em tela com a PI 3.0? Se a gente tem esse essa outra interface que são só os end points separados, sabe? Eu tô tentando fazer a relação aqui, não tô entendendo.

**Renata Dias Batista:** A CXI ela tem uma estrutura nova e aí a gente precisa dessa estrutura que são IDs diferentes pra gente poder montar a tela.

**Henrique Luiz Sousa:** Okay.

**Renata Dias Batista:** Então se a gente não cadastrar na V3, a gente não tem esse ID e não consegue montar a tela.

**Guilherme Malinski:** Tá? E a 1.9 não tem isso,

**Renata Dias Batista:** Isso.

  
  

### **00:15:12**

  

**Guilherme Malinski:** tá? E e end point é uma coisa totalmente diferente disso que você acabou de falar. Então ele pode ele ele tá independente se tá na 1.9 ou na 3.0 ali.

**Renata Dias Batista:** é essa parte do contract, né, que o contract é que é que vai fazer essa parte, né, vai chamar a gente para poder ter esse aí esse aí de novo.

**Guilherme Malinski:** Isso.

**Renata Dias Batista:** Então eh eh o que a gente faz ali por trás eh não vai é transparente pro cliente porque ele só conhece ele contracts e não conhece o SGM.

**Guilherme Malinski:** Tá. Ah. Tá, tá. Acho que eu entendi agora. Acho que eu tô começando a entender, tá? Então, os end points eles são do domínio de contracts.

**Natan Rodrigues De Oliveira:** Aí,

**Guilherme Malinski:** Aqui a gente tem a versão V2 que a gente incluiu mais end points. Um deles é a solicitação de pagamento, que não tem correlação com a PI3.0 da Clix,

**Natan Rodrigues De Oliveira:** perfeito,

**Guilherme Malinski:** porque é um serviço externo ali do fornecedor, certo? Então,

**Natan Rodrigues De Oliveira:** perfeito.

**Guilherme Malinski:** o que a gente tem aqui dentro é paraa nossa aplicação, solicitar pagamento pro banquinho, assinatura, eh, enfim, eh, gerar o contrato.

  
  

### **00:16:08**

  

**Guilherme Malinski:** Isso é tudo o domínio nosso. Então, não tem nada a ver com a PI1.9. 9 3.0. Certo? Beleza. Aí, boa. O que a gente tem que alinhar é o André Neri, ele tá chamando os end points antigos e o end point novo que é a solicitação de pagamento. E para ele tanto faz se vai ser na 1.9 ou na 3.0 API, porque eles não utilizam a assinatura em tela e a nossa experiência de assinatura lá. Beleza? Perfeito. Só para ir lembrando os uses aqui pra nova arquitetura eles vão ter a assinatura em tela, portanto eles precisam estar na API 3.0. Beleza? E também para aproveitar esse gancho, a gente quer fazer a migração pro novo Contrax, que é o Contrax V2 ali para eles, certo? para eles poderem entrar nessa estrutura do redesenho que a gente montou, no qual o produto tem o seu o seu template de contrato, no qual ele vai ter tudo isso, isso daí de benefício também, certo? Então, paraa nova arquitetura é adaptar para V2 de contracts e entrar no novo redesenho no qual eles são donos do template de contrato e também fazer o rollout da 1.9 para 3.0 para permitir a assinatura em tela.

  
  

### **00:17:31**

  

**Guilherme Malinski:** Beleza?

**Renato Filippelli:** Eh, essa atividade para mim, eu acho que a gente não chegou a a mapear. E se a gente consegue fazer

**Guilherme Malinski:** É, essa daí é essa daí exclusivamente pra nova arquitetura.

**Renato Filippelli:** isso,

**Guilherme Malinski:** Eu tô prevendo ela aqui no roadmap de Q3 como inercer lá em

**Renato Filippelli:** não, mas Gui, eh,

**Guilherme Malinski:** orquestração.

**Renato Filippelli:** a gente tem uma camada interna contra que tá sobre o nosso domínio de chamar V3 ou V1

**Guilherme Malinski:** Ah, tá bom,

**Renato Filippelli:** a click,

**Guilherme Malinski:** tá bom, certo.

**Renato Filippelli:** sabe?

**Guilherme Malinski:** Tá bom. Agora que eu consegui separar, realmente não tinha previsto, tá? Esse rollout aí. Boa.

**Renato Filippelli:** E aí para possibilitar esses cases tem que tanto tá na oit lá que tem que migrar

**Guilherme Malinski:** Essa daí vai ter que fazer isso.

**Renato Filippelli:** e também tem a parte nossa do nosso lado conseguir tratar o que que vai na V3 ou não,

**Guilherme Malinski:** Isso.

**Renato Filippelli:** ou por que a gente não vai tudo na V3, enfim, eu não sei se foi discutido isso,

**Guilherme Malinski:** Não, isso não foi.

  
  

### **00:18:18**

  

**Renato Filippelli:** né?

**Guilherme Malinski:** Eu achei que era uma coisa só, tá? tanto, tanto esse essa estruturação ali que a gente faria da nova arquitetura para se adaptar em contracts e esse esse negócio de API já viria junto, mas é um ponto que a gente não falou não, tá? E acho que é aí eu não sei, acho que é você marcou uma agenda, você falou para tarde, como como que foi?

**Renato Filippelli:** Cara, eu marquei um refinamento recorrente, que a ideia é a gente ir falando desses temas e antecipando essas definições.

**Guilherme Malinski:** Tá para amanhã, né? Tá bom. Eu acho que a gente pode falar amanhã dele, tá? Para ver como que a gente pode fazer essa migração aí da 1.9 para 3.0, se pode fazer para todos os us cases, se vai ter algum impacto migrar todo mundo e aí a gente discute nela, então, para poder fazer esse primeiro passo para depois a gente fazer esse esse essa outra etapa que seria esse inercer, certo? É isso, né? Dividindo em etapas é mais ou menos isso, né? Primeiro a gente tem que lidar com o problema de duas APIs ali a 1.9, a 3.0.

  
  

### **00:19:16**

  

**Guilherme Malinski:** Vê se dá para migrar todo mundo para 3.0. para depois a gente pensar em mexer na estrutura de fazer o innerce lá, de migrar a galera pro novo contra, certo? É isso.

**Renato Filippelli:** ou pensar em quando eu migrar pro novo contraxout para V3 de click sign que um caminha junto com o outro,

**Guilherme Malinski:** Boa. Tá bom.

**Renato Filippelli:** né?

**Guilherme Malinski:** Tá. Não. Boa. Beleza. Amanhã a gente fala então

**Renato Filippelli:** Mas gente,

**Guilherme Malinski:** Добрий.

**Renato Filippelli:** eu tô quase sem contexto, foi mais conversando com vocês e pegando do Cloud aqui. Então, por favor, me corrijam se eu tiver falando alguma besteira, tá?

**Henrique Luiz Sousa:** Eh, um ponto rapidão, só voltando uma uma atrás aí sobre a ID e potência. Eh, se você o que você tá fazendo já tá preparado para lidar com o recebimento dos eventos duplicados, né? pensando no cenário que a gente tá com dois web

**Renato Filippelli:** Eh,

**Henrique Luiz Sousa:** hooks

**Renato Filippelli:** não, na verdade isso não seria de potência, isso seria correção de fluxo mesmo

  
  

### **00:20:17**

  

**Henrique Luiz Sousa:** e da impotência é a gente lidar com um evento que chega duplicado.

**Renato Filippelli:** na mesma PI,

**Henrique Luiz Sousa:** Independ eh eu concordo que tem o erro eh eu eu sei concordo que tem o erro de API é de

**Renato Filippelli:** né? Entendeu? Você você entendeu o problema?

**Henrique Luiz Sousa:** fluxo e precisa ser corrigido, mas é importante a gente ter ter esse tratamento, né?

**Renato Filippelli:** na mesma versão do Webhook, concordo.

**Henrique Luiz Sousa:** Boa. Uhum.

**Renato Filippelli:** Mas não em versões diferentes. É o,

**Henrique Luiz Sousa:** Por Uhum.

**Renato Filippelli:** na verdade, a gente tem outra oportunidade, né, de fechar uma das

**Henrique Luiz Sousa:** É, não, aí não faz sentido receber os dois na separado.

**Renato Filippelli:** portas,

**Henrique Luiz Sousa:** Mas beleza, beleza. O importante é o

**Renato Filippelli:** mas a ideia daí da potência é realmente isso.

**Henrique Luiz Sousa:** evento.

**Renato Filippelli:** No mesmo V3, eu tô recebendo duas vezes a mesma informação. a gente consegue

**Henrique Luiz Sousa:** Boa, boa.

**Renata Dias Batista:** Eh, alguns pontos do código, eu sei que faz isso. Então, sei lá, a gente confere, por exemplo,

  
  

### **00:20:52**

  

**Renato Filippelli:** tratar.

**Renata Dias Batista:** já recebeu, aí olha no banco e não não processa de novo e tal,

**Henrique Luiz Sousa:** Valeu,

**Renata Dias Batista:** mas eh não tem um um plano, sabe, que eu garanto que tá tudo assim e tudo mais assim. Então, é bom verificar mesmo.

**Renato Filippelli:** É isso da minha parte. Ah, ontem eu fiz algumas peres ali no signature manager. Eh, acho que criação de, eu vou até compartilhar com o pessoal de componentes,

**Henrique Luiz Sousa:** Угуm.

**Renato Filippelli:** Henrique. Eh, índice e algumas correções ali de configuração, tá? Eh, foi mais pegando macro com datadogm e com MCP do datadog oportunidades ali. Ele já tinha identificado algumas coisas que não resolve 100%, mas ajuda a gente a minimizar possíveis problemas aí, tá? Eu vou compartilhar com

**Henrique Luiz Sousa:** Maravilha. Eu puxei para para 4 da da tarde amanhã uma agenda pra gente falar disso.

**Renato Filippelli:** eles.

**Henrique Luiz Sousa:** Aí já a gente faz o repasse do que aconteceu, deixa todo mundo na mesma página e começa a discutir eh o endereçamento aí desses problemas. Boa. Fechou. Valeu, gente.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Bom almoço para todos.

**Guilherme Malinski:** galera. Almoça aí.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Guilherme Malinski:** M.

**Renato Filippelli:** Valeu,

**Maicon Barbosa Fiuza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:22:30**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 jul. 6, 2026

## **core-component- tech alignment**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA3MDZUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?usp=drive_web&tab=t.3degc6htix32) 

  
  

### **Resumo**

Revisão técnica do sistema abordou melhorias operacionais, instabilidades de performance e implementação de diagnóstico via MCP.  
  
**Melhorias e ajustes operacionais**  
Implementada refatoração no processamento de dados para automação no backoffice. Realizados ajustes pontuais na interface de upload de documentos.  
  
**Investigação de instabilidade técnica**  
Identificado aumento inexplicável no tráfego do backoffice causando travamentos. Investigação aponta possível sobrecarga de conexões paralelas no Node devido a clientes HTTP isolados.  
  
**Diagnóstico de performance via MCP**  
Decidido utilizar o MCP para configurar e analisar requisições, resolvendo a falta de correlação de logs no Datadog sobre atrasos no Active Lap.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Ajustar botao de upload: Realizar ajustes no botao de upload de documentos para alinhar ao layout correto.
  - \[Renato Filippelli\] Analisar repositorio: Revisar o repositorio para verificar problemas de conexoes HTTP paralelas.
  - \[Mateus Alcova\] Investigar sessoes de usuarios: Analisar os registros de usuarios que permanecem na tela de redirecionamento por mais de 1 minuto.
  - \[Mateus Alcova\] Configurar Model Context Protocol: Configurar o Model Context Protocol do Datadog para permitir melhores diagnosticos.
  - \[Mateus Alcova\] Correlacionar logs e traces: Utilizar ferramenta de IA para realizar a correlacao entre logs e traces de requisicoes com alta latencia.

  
  

### **Detalhes**

  - **Refatoração do processamento de dados**: Mateus Alcova implementou uma solução de refatoração para eliminar a necessidade de criar novos passos (maps) no processamento de dados. O fluxo de \*end to end\* foi atualizado, permitindo que a jornada seja gerada e atualizada para contrato automaticamente no \*backoffice\* após a aprovação ([00:00:12](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.it5o6vq223b1)).
  - **Status do onboarding de contratos**: Mateus Alcova e Renato Filippelli discutiram que o evento de \*contract onboarding completed\* permanece como um passo automático na versão antiga do sistema. A evolução deste processo está pendente da migração para o \*widget\* e da implementação do esquema de \*customer\* ([00:01:17](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.chsxg56ndurl)).
  - **Ajustes de UI no backoffice**: Mateus Alcova realizou um ajuste pontual no botão do modal de \*upload\* de documentos para garantir que o componente esteja em conformidade com o \*layout\* definido ([00:01:17](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.chsxg56ndurl)).
  - **Instabilidade no backoffice e CJ Tools**: Renato Filippelli relatou problemas de travamento no \*backoffice\*, possivelmente ligados ao CJ Tools, observados no final de semana. O tráfego de acesso ao \*backoffice\* dobrou em uma semana sem justificativa aparente, levantando suspeitas de que automações ou agentes de IA possam estar causando o excesso de requisições ([00:02:22](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.txq8orsdp2vg)).
  - **Investigação de performance do Node**: Renato Filippelli levantou a hipótese de que o travamento das requisições pode estar relacionado ao uso de um \*client\* HTTP não compartilhado, o que causaria a abertura de muitas conexões paralelas e sobrecarga no \*node\* ([00:03:33](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.jckhhgb2t13t)). Mateus Alcova fornecerá o repositório do \*client\* via Slack para que Renato analise se os submódulos estão utilizando instâncias de conexão isoladas ([00:04:46](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.4yssgdrv2kas)).
  - **Análise de automação via IA**: Sobre a possibilidade de agentes de IA causarem a instabilidade, Mateus Alcova mencionou que Aurélio possui um \*workflow\* de \*GitHub Actions\* para um agente de IA, mas que este ainda não foi mesclado, tornando improvável que seja a causa da instabilidade atual ([00:06:15](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.3rg1qy7wzhq1)).
  - **Análise de atrasos na tela de redirecionamento**: Mateus Alcova identificou em \*session replays\* que usuários aguardam mais de um minuto na tela de redirecionamento, com evidências de \*poolings\* extensos no \*Active Lap\* que não retornam resposta dentro do tempo esperado ([00:07:52](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.yxxff7qi0lyb)) ([00:10:51](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.ogjq3cc7e5mw)). Não foi possível identificar inicialmente o ID do usuário ou da requisição para correlacionar esses eventos de longa espera com os \*traces\* ([00:09:13](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.ap0pxp5n3qe)) ([00:13:29](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.a3bq5h1t836z)).
  - **Dificuldades de correlação no Datadog**: Mateus Alcova e Renato Filippelli tentaram localizar \*traces\* e logs específicos no Datadog para diagnosticar os atrasos no \*Active Lap\*, mas encontraram dificuldades devido à falta de correlação entre os \*request headers\* e os \*traces\* do \*backend\* ([00:13:29](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.a3bq5h1t836z)). A investigação confirmou que, embora as requisições retornem sucesso (código 200), o sistema apresenta comportamentos de longa espera em certos cenários que não estão sendo rastreados corretamente ([00:17:32](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.b75hhbsjd6xr)).
  - **Plano de diagnóstico via MCP**: Para resolver a falta de visibilidade nos logs e a correlação de dados, eles decidiram utilizar o MCP para configurar e analisar as requisições, com o objetivo de identificar o motivo da demora no \*Active Lap\* ou a causa de possíveis rejeições nas políticas de acesso ([00:22:28](https://docs.google.com/document/d/1p_HN_eo0CIyInpo-hNl_iy12zq38whm0dAf_RGhngCw/edit?ouid=108913238464406425154#heading=h.pfau81d0yxhw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=u07jC3nSOdhqJmOX-CRyDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:12**

  

**Mateus Alcova:** Olá, Renato. Bom dia.

**Renato Filippelli:** Beleza, Mat.

**Mateus Alcova:** Beleza.

**Renato Filippelli:** Eu acho que vai ser só nós hoje de novo.

**Mateus Alcova:** Beleza.

**Renato Filippelli:** E aí?

**Mateus Alcova:** E aí,

**Renato Filippelli:** Ô, melhorou o áudio agora, hein?

**Mateus Alcova:** agora deu bom. Bloquei o

**Renato Filippelli:** Boa.

**Mateus Alcova:** microfone.

**Renato Filippelli:** E aí, como que não acompanhei muito de perto lá? Você tá acompanhando os

**Mateus Alcova:** Eh,

**Renato Filippelli:** testes?

**Mateus Alcova:** boa. Eu na sexta eu testei bastante, eh, implementei aquela solução que a gente que você sempre vinha falando, né, do de não ter necessidade de colocar novos steps na processão dados, né, ficar criando um map, né, para cair lá. Eh, e aí eu já subi esse refect, tá?

**Renato Filippelli:** Boa.

**Mateus Alcova:** E aí eu atualizei o end to end e fiquei gerando jornada,

**Renato Filippelli:** Угу.

**Mateus Alcova:** sabe? Eh, com end to end. E é legal que quando ficava na prção de dados, eu ia lá rapidinho no backofice, aprovava e voltava na no end to end, ele já atualizava para contrato.

  
  

### **00:01:17**

  

**Mateus Alcova:** Então, tá bem funcional. Eh, tanto aquelas últimas alterações também do contract onbard completed, né, que ele é um um evento automático,

**Renato Filippelli:** É o esse step do contract aí,

**Mateus Alcova:** um step automático.

**Renato Filippelli:** né? A gente vai evoluir quando migrar pro idget,

**Mateus Alcova:** Aham.

**Renato Filippelli:** sabe?

**Mateus Alcova:** Não, eu entendo. Eh, ainda tá o antigo lá,

**Renato Filippelli:** É, ele não tá com esquema do customer.

**Mateus Alcova:** né?

**Renato Filippelli:** Acho que por enquanto só ele que ficou de fora, né?

**Mateus Alcova:** Sim.

**Renato Filippelli:** Aí

**Mateus Alcova:** E aí, cara, basicamente é isso,

**Renato Filippelli:** M.

**Mateus Alcova:** assim, os backofs estão bem OK. Eh, nada demais. Eu, tipo, como eu gerei uma modal lá de upload de doc, eh, a IA que gerou mesmo, só que aí só tem um detalhe no botão para ajustar mesmo, para tá de acordo com o layout. Algo bem simples mesmo.

**Renato Filippelli:** Boa. Tô bom, mano. Eh,

**Mateus Alcova:** Boa.

**Renato Filippelli:** acho que é isso.

  
  

### **00:02:22**

  

**Renato Filippelli:** Acho que semana passada, na sexta e no sábado, a gente teve um probleminha no backoffice que tá meio, tá mais com CJ Tools ali, tá?

**Mateus Alcova:** Tá.

**Renato Filippelli:** Mas aparentemente a aplicação tá tá sofrendo algum problema de não sei se é de recurso, não sei se se é muito acesso ou não, não sei se tem algum alguma automação rodando por IA, sabe?

**Mateus Alcova:** Ah,

**Renato Filippelli:** Mas tá tá dando umas travadas e a gente ainda não sabe a causa,

**Mateus Alcova:** entendi.

**Renato Filippelli:** mas o pessoal de CJ CJ T vai pegar isso

**Mateus Alcova:** Cara,

**Renato Filippelli:** aí teve

**Mateus Alcova:** parece que teve esse final de semana de novo, né? Eh, eu quando na época que eu saí no ti ainda,

**Renato Filippelli:** sábado.

**Mateus Alcova:** mas eu fiquei sabendo que eles colocaram, né, uma automação lá, então realmente eu não sei.

**Renato Filippelli:** Eh, cara, é assim, aumentou muito de uma semana para cá, sabe? O acesso no backofice, tipo,

**Mateus Alcova:** Caraca.

**Renato Filippelli:** dobrou assim e não tem justificativa por enquanto. Então, por isso que a gente chuta aqui alguma automação, sabe? Algum agente lá.

  
  

### **00:03:33**

  

**Renato Filippelli:** Mas a causa de o que que acontece, né? ele ele começa a travar sequests aí eu não sei se são se são as aplicações dependentes e o node acaba segurando conexão e aí começa a ter impacto no em todas as requests. Aí do nada libera,

**Mateus Alcova:** M.

**Renato Filippelli:** aí do nada solta. Em questão de recurso assim do do APM, né, de infra, não tem nada. H, aparentemente não tem nada visível, mas o Cloud deu uma sugestão aqui que o a gente não tá usando um http client compartilhado, então pode táar abrindo muitas conexões em paralelo e o nude tá se perdendo. Aí não sei se faz sentido ou não, mas eu tô dando uma estudada aqui.

**Mateus Alcova:** Ah, entendi.

**Renato Filippelli:** Eu acho que os submódulos eles estão à parte com HTTP client e cada um subindo o

**Mateus Alcova:** Eh

**Renato Filippelli:** seu. Eu não entendi muito bem, mas eu vou dar uma estudada. E pode ter isso, pode ter pode ser até uma eh um motivo que ele tá sofrendo,

**Mateus Alcova:** você pode fazer com ele,

**Renato Filippelli:** sabe?

**Mateus Alcova:** ó. Quer ver? Eh, para dar contexto para ele.

  
  

### **00:04:46**

  

**Mateus Alcova:** Deixa eu te passar o repositório certinho aqui. Aí você baixa na sua máquina e aí traz esse histórico para ele. Pera aí. Eh, toosp client. Aqui é toda aquela questão aqui, ó. Acho que é melhor te mandar no no slack.

**Renato Filippelli:** Não pode tá

**Mateus Alcova:** E aí, basicamente,

**Renato Filippelli:** tranquilo.

**Mateus Alcova:** eh, ele abre uma conexão mesmo e por conta do security contact, né, também ele tenta salvar ali numa solução de node.

**Renato Filippelli:** Uhum.

**Mateus Alcova:** Deixa eu ver aqui qual era a solução. Eh,

**Renato Filippelli:** Mas o backof você usa isso

**Mateus Alcova:** cara, usa também porque eh isso aqui que ficou

**Renato Filippelli:** também.

**Mateus Alcova:** padronizado para passar o security contact, sabe? Então, deixa eu ver. Mas pensando bem, às vezes e o ideal seria cada um se conectar mesmo, né? Só que daí não tem tá não tá tendo recurso para manter esse total de request, né?

**Renato Filippelli:** É, pode ser.

**Mateus Alcova:** E aí o a ideia é tipo, pô, eh, e recurso, a ideia, a questão é qual recurso, né?

  
  

### **00:06:15**

  

**Renato Filippelli:** Vou dar uma olhada nesse repositório.

**Mateus Alcova:** Boa. Eh, é engraçado porque, poxa, será que tá rolando? Ah, deixa eu ver uma coisa. Pera aí. H não, não é no backof.

**Renato Filippelli:** Угуm.

**Mateus Alcova:** Ah, tá. O Aurélio ainda não subiu. Ele colocou um agente de IA lá no, na verdade um kit hub actions ali, um workflow pra gente de A. Aí, mas ele não fez um merge ainda, sabe? Dá para ver nessa P aqui, mas eu acho que não é isso não. Também é isso. É mais com CJ Tools

**Renato Filippelli:** Boa.

**Mateus Alcova:** mesmo.

**Renato Filippelli:** Fechou, mano. Acho que da minha parte é isso. Tem alguma

**Mateus Alcova:** Ã,

**Renato Filippelli:** coisa?

**Mateus Alcova:** não, eu acho que a gente vai abrir hoje, né, para um público maior, né?

**Renato Filippelli:** Uhum.

**Mateus Alcova:** E aí eu tava pensando, eh, acho que a gente tem as dashs do lado do de back end, né? Eu no Widiget eu tentei ao máximo colocar umas coisas bacanas aqui, ó.

  
  

### **00:07:52**

  

**Mateus Alcova:** Eh, também eu vou ficar acompanhando por lá. Eh, vamos ver o que que ocorre. Eu coloquei um rank de PV também. Ah, uma coisa que eu queria trazer, cara, bem rápido, tem uma sessão em session em replays que tem usuários que fica aguardando mais de um minuto na tela de redirecionamento, cara.

**Renato Filippelli:** А

**Mateus Alcova:** Eh, tem casos a casos aqui, tem que teria que investigar um por um, porque o datadog parece que ele se usuário deslogou e foi lá na fazer o login em Alf, eh, parece que ele continua contar contando a sessão. Mas como a gente sabe que o usuário travou? Ao clicar ali nas opções, eh, tem o pulling na no nos traces ali dele do Active Lap. Ó, você consegue ver que o usuário ficou realmente aguardando e não retornou nenhuma lap, cara.

**Renato Filippelli:** Qual que é a Mas ele a gente sabe a lap depois que

**Mateus Alcova:** Eh,

**Renato Filippelli:** retornou?

**Mateus Alcova:** não sabemos. Eh, porque não retornou, sabe? Isso que é estranho, um tempo muito grande e não retornou, sabe? Aqui ficou 10 minutos, cara. Não é possível.

  
  

### **00:09:13**

  

**Renato Filippelli:** Tem ID, tem algum ID?

**Mateus Alcova:** Também também não.

**Renato Filippelli:** Acquisition

**Mateus Alcova:** Deixa eu ver se eu consigo. Hum,

**Renato Filippelli:** account.

**Mateus Alcova:** faz sentido. Deixa eu ver aqui. Pera aí. Deixa eu ver como eu consigo identificar isso. Será que é nos traces aí? Os traces eu consigo. Deixa eu ir tentar ver se vai pros traces lá. Play atributos. É, eu não tenho não, viu? Ah, deixa eu ver se nos metadados aqui. Pera aí. DD request AD. Será que conta? Não, né? É o dia da request só.

**Renato Filippelli:** Compartilha aí pra gente dar uma

**Mateus Alcova:** Humum. Deixa eu ver

**Renato Filippelli:** saada.

**Mateus Alcova:** aqui.

**Renato Filippelli:** É, tem um tem um ID ali. É um get do que isso aí? Ah, ele não passa.

**Mateus Alcova:** É, ele não tem nada para passar e ele tá é a primeira request do nosso fluxo para pegar a lap, né?

  
  

### **00:10:51**

  

**Renato Filippelli:** Hum.

**Mateus Alcova:** H user anonymus ID. Ah, eu acho que é isso aqui, né? Talvez algum ID do segment, alguma coisa.

**Renato Filippelli:** Não

**Mateus Alcova:** Talvez o Anônimus ID.

**Renato Filippelli:** sei.

**Mateus Alcova:** Estranho.

**Renato Filippelli:** Aí você tá onde? Você tá,

**Mateus Alcova:** Eu tô, ó, basicamente é essa sessão aqui.

**Renato Filippelli:** né?

**Mateus Alcova:** E aí é tipo usuários que aguardaram acima de 1 minuto na tela de redirecionamento, né? Aí esse cara aguardou 10, por exemplo. E aí, olha aqui um exemplo. Isso que eu quis dizer, ó. Ele aguardou em tela. Como que eu sei? Porque ele realmente aguardou os pullings. Ó, se você vê o pulling do Active Lap,

**Renato Filippelli:** Uhum.

**Mateus Alcova:** ó, gigante, ó. Não para, aí começa a vir o tempo aqui, né? Conforme ele vai aguardando,

**Renato Filippelli:** Uhum.

**Mateus Alcova:** ó. Tá vendo? Ele não saiu da tela.

  
  

### **00:11:59**

  

**Renato Filippelli:** Sobe, sobe mais vai no começo.

**Mateus Alcova:** Boa.

**Renato Filippelli:** Esses aí não tem nada que a gente possa pegar alguma

**Mateus Alcova:** Aqui. Ã, resource. Deixa eu ver. Opa, esse aqui é o source,

**Renato Filippelli:** informação.

**Mateus Alcova:** é o trace, né? Não, não é actions. Não. Ah, trace só. Vamos ver. Ixi.

**Renato Filippelli:** Ah.

**Mateus Alcova:** Hum. Será que a gente precisa? Hum. Faltou configurar alguma coisa no frontend de aonde a request tá o domínio que é que os nossos backends estão. Ele conseguiu fazer o map aqui nos três. Será?

**Renato Filippelli:** Hum.

**Mateus Alcova:** Acho que faltou isso também, cara. Seria uma melhoria

**Renato Filippelli:** Mas clica,

**Mateus Alcova:** legal

**Renato Filippelli:** dá um zoom nesse nesse recurso aí mesmo, no Active Lab.

**Mateus Alcova:** no Active Lap.

**Renato Filippelli:** Entra em

**Mateus Alcova:** Tá. Opa. Aqui não,

**Renato Filippelli:** um

**Mateus Alcova:** né? Naqu ele vai para essa sessão de

  
  

### **00:13:29**

  

**Renato Filippelli:** atributo. Não tem nada.

**Mateus Alcova:** Não. Ah, tá. Tem aquilo que a gente estava mesmo.

**Renato Filippelli:** Edinho.

**Mateus Alcova:** X1.

**Renato Filippelli:** M.

**Mateus Alcova:** O complicado que o Active Lap, cara, ele é só uma uma camada, se bem que ele bate no end point da low application, né? Eh, então acho que tem isso nos traces. Será que tem mesmo? Acho que sim, né? A L application tá na no dat dog, né?

**Renato Filippelli:** Mhm.

**Mateus Alcova:** Acho que esse ID aqui ele é do filter daqui para ver onde que ele filtrou. Ué. Não, que ele realmente esperou. Deixa eu ver aqui na PM. Ah, tá. Ela tá em logs, então, né? Service application. Vai ter trilhões de de logs. Como que eu então não tem uma PM aqui da da Lapton, né? da Low application. No caso tenho.

**Renato Filippelli:** Tem ficar na

**Mateus Alcova:** Ups.

**Renato Filippelli:** lli

**Mateus Alcova:** Envie todos.

  
  

### **00:15:38**

  

**Renato Filippelli:** é com F.

**Mateus Alcova:** Ah, valeu, Data Dog. Caraca, velho. Entendi. Tras. Eu vou filtrar os traces por active. É que lap mesmo. Recurso que dev. Não lembro. Não,

**Renato Filippelli:** na V1 deve est mais para baixo.

**Mateus Alcova:** é boa. Ah, é by current user. Eu que coloquei active lap. Que raiva\! Eh\! É estranho. Não filtrou nada de traces para essa para incendir point.

**Renato Filippelli:** Vai pro É que acho que ele não tá conseguindo pesquisar.

**Mateus Alcova:** Hum, entendi.

**Renato Filippelli:** Vai em três,

**Mateus Alcova:** Tem que três explorer aqui,

**Renato Filippelli:** vai em três lá em cima. Isso.

**Mateus Alcova:** né? Abri uma nova tela.

**Renato Filippelli:** Ah,

**Mateus Alcova:** Tá

**Renato Filippelli:** aí tenta filtrar no Já tá o período grande, mas ele deve estar no canto esquerdo ali os resources, ó. Mas o canto esquerdo,

**Mateus Alcova:** quantas?

  
  

### **00:17:32**

  

**Renato Filippelli:** nos filtros ali de controls. Desce um pouco,

**Mateus Alcova:** Ah, tá. Entendi. Ah, aqui, né? Entendi.

**Renato Filippelli:** desce mais aí, ó.

**Mateus Alcova:** Ah, tá legal.

**Renato Filippelli:** Tenta filtrar aí. Ali, ali tá ali, ó.

**Mateus Alcova:** Entendi.

**Renato Filippelli:** Tô vendo em cima do MIT.

**Mateus Alcova:** Ah, aqui. Ah, only, né?

**Renato Filippelli:** Então aí ele traz, clica em cima de um

**Mateus Alcova:** Vamos ver.

**Renato Filippelli:** aí.

**Mateus Alcova:** É que ele tá retornando 200 sempre,

**Renato Filippelli:** É, ele vai retornar,

**Mateus Alcova:** né?

**Renato Filippelli:** mas vamos ver se tem algum ID que a gente pode correlacionar. Desce um pouco aí.

**Mateus Alcova:** Ah, entendi. Perfeito. Eh, an, tá, eu quitas off, ó, esse ID aqui, ó. Userame.

**Renato Filippelli:** é o account aí disso aí,

**Mateus Alcova:** Legal.

**Renato Filippelli:** mas como que a gente sabe fazer a correlação,

**Mateus Alcova:** Boa.

  
  

### **00:18:32**

  

**Mateus Alcova:** Deixa. Aham.

**Renato Filippelli:** né?

**Mateus Alcova:** Perfeito. Gostei. Deixa eu ver aqui. Eh, era aqui atributos, né? Isso. Existe um session.

**Renato Filippelli:** Ne.

**Mateus Alcova:** Run A me

**Renato Filippelli:** Ah.

**Mateus Alcova:** vai ser difícil isso aqui, cara.

**Renato Filippelli:** tenta filtrar esse request aí de

**Mateus Alcova:** Tá pelos traces aqui mesmo,

**Renato Filippelli:** Ah,

**Mateus Alcova:** né?

**Renato Filippelli:** não sei.

**Mateus Alcova:** Aqui, ó. É isso mesmo. E uma semana não, não? Hum.

**Renato Filippelli:** Esse nome, não sei se é esse nome de campo.

**Mateus Alcova:** É, né? Tá. Tem que ver. Tem quatro opções aqui. Deixa eu ver qual é exatamente. É DD Record, né? É isso, né?

**Renato Filippelli:** Ó, mas no na low application não sei.

**Mateus Alcova:** Tá.

**Renato Filippelli:** Pega, limpa esse recid. Vamos pegar o que ele expõe aí.

  
  

### **00:20:33**

  

**Mateus Alcova:** Uhum.

**Renato Filippelli:** Vamos ver qual que é.

**Mateus Alcova:** Não tem, cara. Algum request de Não,

**Renato Filippelli:** lá para baixo não

**Mateus Alcova:** não encontrei

**Renato Filippelli:** tem.

**Mateus Alcova:** nenhum. Ó, request header accept só. E só run time me diia run time me diia. Isso aqui não vai ter também. Não, tem como pesquisar aqui sece não também é complicado. Logs, não é legal. Ó, tem isso aqui também. Esse log é quando para esse usuário não achou nenhuma ainda no no primeiro puling, mas depois achou. Então, o que que isso quer dizer?

**Renato Filippelli:** Naquele cara,

**Mateus Alcova:** Seria muito legal.

**Renato Filippelli:** naquele cara deve ter esse log,

**Mateus Alcova:** Hã,

**Renato Filippelli:** né? Lá do do session replay.

**Mateus Alcova:** faz sentido. Nossa, é o f\*\*\*

**Renato Filippelli:** Dá para cair no log?

**Mateus Alcova:** é que a gente a gente não conseguiu linkar

**Renato Filippelli:** Linkar.

**Mateus Alcova:** o a essa request com APM. Sabe?

  
  

### **00:22:28**

  

**Renato Filippelli:** Que será?

**Mateus Alcova:** Eh,

**Renato Filippelli:** Acho que vale tentar brincar no Claudinho passando os dois.

**Mateus Alcova:** sim, mano.

**Renato Filippelli:** E você, você já configurou o MCP do datadog?

**Mateus Alcova:** Não, ele não vou fazer

**Renato Filippelli:** É, aí é aí você passa as configes ali,

**Mateus Alcova:** isso.

**Renato Filippelli:** ele dá uma pesquisada, ele pode dar uma solução aí para nós.

**Mateus Alcova:** Fechou. Beleza.

**Renato Filippelli:** Mas é estranho esse cara.

**Mateus Alcova:** Mas

**Renato Filippelli:** Ou ele tá, qual que era a minha ideia? Pegar a lap pra gente entender,

**Mateus Alcova:** eh

**Renato Filippelli:** pra gente entender que que aconteceu, né? Se se quirolápia ou não, se parou em algum lugar, foi rejeitado ou a política

**Mateus Alcova:** sim.

**Renato Filippelli:** demorou.

**Mateus Alcova:** É, se desse para filtrar aqui, ó, por exemplo, aqui eu tenho três ID de cada request, então um tracid que tem várias, tipo, muitos logs de no Active lap, sabe? Isso é um indício,

**Renato Filippelli:** Promes

**Mateus Alcova:** sabe?

**Renato Filippelli:** tr

**Mateus Alcova:** Não sei como eu conseguiria filtrar algo assim, sabe?

**Renato Filippelli:** ped pro cláudio, ele faz isso.

**Mateus Alcova:** Beleza.

**Renato Filippelli:** Так. Dê,

**Mateus Alcova:** Beleza, acho que é isso aí,

**Renato Filippelli:** boa.

**Mateus Alcova:** manão.

**Renato Filippelli:** Vale mat.

**Mateus Alcova:** Falou, até mais, então. Valeu,

  
  

### **A transcrição foi encerrada após 00:24:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
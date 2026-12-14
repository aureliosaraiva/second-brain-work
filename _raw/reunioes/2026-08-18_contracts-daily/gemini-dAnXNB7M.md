# **ð Observações**  

 ago. 18, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MThUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?usp=drive_web&tab=t.y1ytqqbztqmx) 

  
  

### **Resumo**

Reunião de alinhamento técnico abordando correções de sistemas, gestão de tarefas e monitoramento de rollout.  
  
**Correções e atualizações técnicas**  
Implementada correção para condição de corrida na assinatura de contrato mantendo lógica no backend. Concluídos testes bancários com documentação registrada em pull request.  
  
**Monitoramento e processos**  
Funcionalidade liberada para 5% dos clientes com sucesso no processamento. Estabelecida manutenção da taxa para coleta de dados antes da expansão.  
  
**Gestão de fluxo**  
Atualizada documentação de fila de dados. Decidido o remanejamento da tarefa 2283 para redistribuição de carga entre membros da equipe.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Enviar Feedback MixPanel: Confirmar com Joao Amorim qual tabela do Mix Panel utilizar para monitorar a jornada do cliente. Enviar o feedback sobre a analise no canal da equipe.
  - \[Maicon Barbosa Fiuza\] Atualizar Tarefas: Transferir a tarefa 2283 para Daniel. Alterar o status do Rollout para Validation no quadro de tarefas.
  - \[O grupo\] Acessar Canal Rollout: Entrar no canal temporário de Rollout de cartões para acompanhar as discussoes sobre a validade da Cedula de Credito Bancario.

  
  

### **Detalhes**

  - **Renato Filippelli - Ajuste de Assinatura de Contrato**: Renato Filippelli realizou um ajuste para corrigir uma condição de corrida ("race condition") na solicitação de assinatura de contrato. A solução implementada envolveu a escuta do evento "contract state updated", mantendo a lógica no backend e sem alterar as etapas do orquestrador ([00:00:25](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.wiwjqywvd1n)).
  - **Renata Dias Batista - Revisão de Código**: Renata Dias Batista está com uma tarefa em revisão e já implementou as correções apontadas por Mateus. Além disso, durante o processo, Renata Dias Batista identificou um problema adicional que exigiu alterações em três projetos, estando atualmente em fase de liberação do último item ([00:10:26](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.nm735wlg94io)).
  - **Natan Rodrigues De Oliveira - Rollout e Monitoramento**: Natan Rodrigues De Oliveira subiu a funcionalidade e ativou a "feature flag" para 5% dos clientes, relatando que os contratos estão sendo processados com sucesso e rapidez. Natan Rodrigues De Oliveira optou por manter a taxa de 5% para coletar mais dados antes de avançar ([00:10:26](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.nm735wlg94io)). Para acompanhar a jornada e identificar possíveis erros, Natan Rodrigues De Oliveira está em contato com o designer de consignado, João Amorim, para definir quais tabelas do Mixpanel devem ser utilizadas para monitoramento. Natan Rodrigues De Oliveira fornecerá um retorno para o time assim que essa confirmação for obtida ([00:11:43](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.2ch4xp4q9i5y)).
  - **Natan Rodrigues De Oliveira - Gestão de Tarefas**: Natan Rodrigues De Oliveira solicitou o remanejamento da tarefa 2283 para Daniel e solicitou que a tarefa de "rollout" seja movida para o status de "invalidation" ([00:11:43](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.2ch4xp4q9i5y)).
  - **Maicon Barbosa Fiuza - Documentação e Integração Bancária**: Maicon Barbosa Fiuza atualizou a documentação da SCD após esclarecer o significado do termo e preparou uma apresentação para a tarde focada na fila de dados ([00:11:43](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.2ch4xp4q9i5y)). Referente à tarefa bancária, Maicon Barbosa Fiuza concluiu os testes solicitados, deixou a documentação registrada no "pull request" e solicitou a revisão. Maicon Barbosa Fiuza confirmou que o ajuste para o envio do endereço de "asset" já está pronto ([00:12:58](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.9ybzngjmsvhs)).
  - **Henrique Luiz Sousa - Discussão sobre Validade da CCB**: Henrique Luiz Sousa abordou a questão levantada por Natan Rodrigues De Oliveira sobre a validade da Cédula de Crédito Bancário (CCB) mãe. Henrique Luiz Sousa informou que existe um canal temporário específico para o rollout de cartões onde esse tema está sendo discutido e recomendou que a equipe acompanhe as atualizações por meio desse canal ([00:12:58](https://docs.google.com/document/d/1PwaWxzdeG4_WLFlganey2OyoEeUue02icfndAnXNB7M/edit?ouid=108913238464406425154#heading=h.9ybzngjmsvhs)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Rbg5NbvLGYHZanf-SY7kDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 18, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:25**

  

**Renato Filippelli:** M. M.

**Maicon Barbosa Fiuza:** E aí, Renato?

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** Beleza?

**Renata Dias Batista:** Bom dia, Maicon.

**Renato Filippelli:** Bom, Ja.

**Natan Rodrigues De Oliveira:** E aí, gente?

**Maicon Barbosa Fiuza:** E aí,

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Nat? Certo.

**Renata Dias Batista:** Bom dia. Tudo joia.

**Natan Rodrigues De Oliveira:** Bem grum. Okay.

**Maicon Barbosa Fiuza:** Acho que eu vou começando aqui. É 36, né? Hum. Vamos começar com o Renato aqui. Esse aqui tá bloqueado. Tem um invalidation aqui.

**Renato Filippelli:** Boa. Esse eu consegui fazer um ajuste ontem que era a gente tava com race condition na hora de solicitar a assinatura do contrato. Aí depois eu fiz um uma correção que a gente tá ouvindo o evento ali de contract state updated. Com parte disso a gente intriga a solicitação de assinatura. A princípio a gente não mudou nenhum step de orquestrador, ficou de fato no backend de auto longe.

  
  

### **00:10:26**

  

**Maicon Barbosa Fiuza:** Boa, mano. Pular para Renato. Agora tem uma encode

**Renata Dias Batista:** Eh,

**Maicon Barbosa Fiuza:** review.

**Renata Dias Batista:** esse aí o Mateus eh tá olhando, já apontou algumas coisinhas, eu já corrigi, eh, e aí ele já tá olhando ali de novo. Eh, junto com a tarefa ali do Renato, eu também achei uma uma coisinha ali que eu tô corrigindo, então eu precisei mexer em três projetos. Eu tô agora liberando o último.

**Maicon Barbosa Fiuza:** Boa, Natã, tem um induin aqui. Rollout.

**Natan Rodrigues De Oliveira:** E aí, eh, eu subi tudo, eh, acabei de ligar a FLG ali para 5% dos clientes. Alguns contratos estão passando com sucesso, a assinatura tá acontecendo de forma rápida ali, como esperado. É, eu só tô, como como estão passando poucos contratos, eu vou manter, eu vou manter esse 5%, né, até para gerar mais insumos ali para uma análise mais aprofundada. Mas eu tô batendo ali com o João Amorim, que é o designer de consignado. A Malu tá tá de férias ainda.

  
  

### **00:11:43**

  

**Natan Rodrigues De Oliveira:** Eu tô falando com ele para ver em qual das tabelas lá do Mix Panel eu consigo acompanhar um leading específico, tá? para eu ver como é que tá a jornada, se tá tendo erro, se o cliente tá vendo as telas que ele tem que ver. E confirmando isso, eu dou um feedback para todo mundo lá no no nosso canal. Beleza? Aí Maicon, eh, se eu puder arrastar a 2 283 para Daniel e colocar a do Rollout em Validation, talvez. Olha, mano.

**Maicon Barbosa Fiuza:** Agora ah, não, tá aqui da Don já apareceu aqui. Deixa pular para eu agora. Boa. Eu ajustei o ponto lá que tu comentou, Natan. Realmente eu dei uma confundida ali, pô, no significado da SCD lá. Eu ajustei lá no documento. Eu também preparei um apresentaçãozinha ali paraa tarde pra gente falar sobre o que a gente tá ouvindo e o que tá publicando de fila. Aí no refinê esse cargo aí sobre o docet. Esse daqui já subiu.

  
  

### **00:12:58**

  

**Maicon Barbosa Fiuza:** E o último lá do banquinho, eu já fiz todos os testes que o pessoal tinha pedido. Eu deixei documentado no PR e pedi o review. Aí esse daqui é o último. Subindo, vai tá já ajustado o envio ali do do endereço do waset aí de quadro. É isto. E aí, Henrique?

**Henrique Luiz Sousa:** E aí, gente?

**Maicon Barbosa Fiuza:** Beleza.

**Henrique Luiz Sousa:** Beleza. Boa. Alguém tem algum póstil para hoje? Não, tranquilo. Então, eh, sobre aquela questão, a, acho que você já viu lá na trad, né? Ô, ô, Natã, sobre aquela questão que você abriu lá sobre a validade da CCB mãe, eh, tem um outro canal que eles estão discutindo exatamente isso. A, acho que vale acompanhar lá. Eu não sei se todo mundo tá nesse canal de é é um canal temporário do do Rollout de cartões. Boa.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Beleza, fechamos então.

**Natan Rodrigues De Oliveira:** Fechamos. Valeu,

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** gente.

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Valeu, gente.

**Renata Dias Batista:** Mais

  
  

### **A transcrição foi encerrada após 00:14:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
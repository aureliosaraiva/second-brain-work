# **ð Observações**  

 ago. 24, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?usp=drive_web&tab=t.loykk2d0g3b3) 

  
  

### **Resumo**

Reunião validou processos de onboarding e resolveu dependências contratuais através da discussão de integração de APIs e migrações.  
  
**Validação e assinaturas digitais**  
Validação do onboarding confirmou estabilidade do sistema. Assinatura em tela foi definida como entrega independente sem bloqueios técnicos.  
  
**Correções contratuais e técnicas**  
Erro na geração de contratos foi solucionado após ajustes em variáveis de modelo. Processo de repetição infinita no sistema de gerenciamento foi corrigido via atualização de código.  
  
**Integração de API e filas**  
Integração da nova interface de programação de aplicativos enfrentou erros de mapeamento exigindo correções no fluxo frontal. Migração de filas do Simple Queue Service está pronta para execução.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura do BSP Contracts em análise** A necessidade de manter o mapeamento de variáveis no BSP Contracts com a nova API será avaliada em um fórum separado para definir a arquitetura e responsabilidades.

  

## **Alinhada**

  - **Mudança na lógica do onboarding definida** A estratégia de acionamento do onboarding foi definida para realizar a chamada via endpoint após a ativação da flag, eliminando o acionamento automático.
  - **Desvinculação da assinatura em tela** A entrega da funcionalidade de assinatura em tela não será bloqueada pela implementação da entrega do onboarding.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=CotYB3VOzoraAsJ_NuL6DxISOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=CotYB3VOzoraAsJ_NuL6DxISOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Compartilhar métricas: Entrar em contato com Malu para compartilhar métricas de conversão e originação.
  - \[The group\] Discutir arquitetura: Discutir em um fórum separado a necessidade do BSP Contracts realizar o mapeamento de variáveis com a nova API.
  - \[Renato Filippelli\] Validar fluxo: Realizar testes em ambiente de staging e enviar para Renata Dias Batista para validar o fluxo.
  - \[Renato Filippelli\] Finalizar card: Mover o card de validação de envio de ativos para a coluna de concluído.
  - \[Renato Filippelli\] Revisar migração: Revisar os comentários pendentes no cartão de migração de filas SQS.

  
  

### **Detalhes**

  - **Validação e Orquestração de Onboarding**: A pessoa participante Natan Rodrigues De Oliveira informou que o item de validação pode ser movido para concluído, visto que não ocorreram problemas durante o final de semana enquanto o sistema permaneceu ligado ([00:03:30](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.v6y4p6gx3axg)). Para garantir a precisão, a intenção é entrar em contato com Malu para compartilhar métricas de conversão e originação. Sobre a orquestração do onboarding, a estratégia definida é aguardar o endpoint após a habilitação da flag, em vez de realizar a chamada de maneira automática, e os testes estão sendo realizados em ambiente de staging ([00:04:41](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.2je44cxxkfxt)).
  - **Dependência da Assinatura em Tela**: Henrique Luiz Sousa levantou um questionamento sobre um comentário feito por Renato Filippelli, que sugeria que uma entrega específica seria pré-requisito para a assinatura em tela ([00:04:41](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.2je44cxxkfxt)). A perspectiva apresentada por Henrique Luiz Sousa é que a assinatura em tela oferece valor por si só e não deve ser bloqueada por essa entrega, ponto com o qual Renato Filippelli e Natan Rodrigues De Oliveira concordaram durante a discussão ([00:06:04](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.qhvq552bzopm)).
  - **Geração de Contratos e Problemas no SGM**: Renata Dias Batista relatou ter solucionado um erro na geração de contratos que era causado por variáveis de template. Durante a investigação, a pessoa participante identificou um problema adicional no SGM envolvendo um processo de repetição infinita, o que levou à criação de PRs para o front-end. Após esclarecimentos, foi confirmado que os comentários anteriores de Natan Rodrigues De Oliveira no código referiam-se a restos de testes que já foram limpos ([00:06:51](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.japlc8k8uefy)).
  - **Integração de Nova API e BSP Contracts**: Renato Filippelli discutiu problemas ao testar a nova API, que resultaram em erro no front-end devido à falta de mapeamento de variáveis no novo fluxo. Foram enviadas PRs para correção, mas Renato Filippelli levantou uma questão arquitetural sobre se o módulo BSP Contracts ainda deveria ser responsável por esse mapeamento. O teste em staging será realizado em breve, seguido de coordenação com Renata Dias Batista para fechar o fluxo, enquanto uma Spike mencionada permanece pausada apesar de uma revisão solicitada anteriormente ([00:07:59](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.145axfyglz7p)).
  - **Onboarding de Asset e Migração de Filas SQS**: Maicon Barbosa Fiuza solicitou a conclusão do item de envio de asset, pois, após a ativação da flag na sexta-feira, um teste "comet V1" foi bem-sucedido na manhã do dia da reunião, conforme documentado no card ([00:09:16](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.8rkg71lbqh5)). Além disso, Maicon Barbosa Fiuza informou que a história para a migração das filas SQS foi gerada e as tarefas relacionadas estão sendo finalizadas para início da execução. Renato Filippelli se comprometeu a revisar o código referente a essa migração ([00:10:38](https://docs.google.com/document/d/14Trw-wv7VsqoV70opphCdpeAbF8UtAxmSDKcnSPpiws/edit?ouid=108913238464406425154#heading=h.tazpsv3xxsan)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=CotYB3VOzoraAsJ_NuL6DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:06**

  

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia.

**Renato Filippelli:** Tudo bem, mano?

**Maicon Barbosa Fiuza:** Tudo certo? E

**Renato Filippelli:** Tudo

**Maicon Barbosa Fiuza:** você?

**Renato Filippelli:** bem?

**Renata Dias Batista:** Bom dia,

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Hã.

**Renato Filippelli:** Ja.

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia, Ja.

**Henrique Luiz Sousa:** Yeah.

**Natan Rodrigues De Oliveira:** Cadê ele?

**Renato Filippelli:** Será que é hoje?

**Henrique Luiz Sousa:** que significa não pode.

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** Olha,

**Renato Filippelli:** acho que eu falei em cima do Henrique.

**Henrique Luiz Sousa:** Pode, pode falar, Renata, não tem problema.

**Renato Filippelli:** Será que é hoje que eu vou compartilhar dele?

**Henrique Luiz Sousa:** Será que é hoje o quê?

**Renato Filippelli:** Olha,

**Natan Rodrigues De Oliveira:** mentira que isso

**Renato Filippelli:** vai chover,

**Henrique Luiz Sousa:** OK,

**Renata Dias Batista:** É só todo mundo ficar calado, tá vendo?

**Maicon Barbosa Fiuza:** Eita,

**Renata Dias Batista:** Ah, já estamos pegando aqui o esquema. Como é que funciona?

  
  

### **00:03:30**

  

**Renato Filippelli:** cara.

**Henrique Luiz Sousa:** cara. E começou a ficar tudo cinzento o céu aqui, hein,

**Maicon Barbosa Fiuza:** a janela aqui já também.

**Henrique Luiz Sousa:** rapaz.

**Maicon Barbosa Fiuza:** Так.

**Renato Filippelli:** Acho que é hoje então, hein? Será que eu tô no certo? visão. Acho que sim,

**Maicon Barbosa Fiuza:** Eu acho que a gente pro épico ali.

**Renato Filippelli:** né?

**Maicon Barbosa Fiuza:** Aí,

**Henrique Luiz Sousa:** Sim.

**Maicon Barbosa Fiuza:** mas aí funciona também.

**Natan Rodrigues De Oliveira:** É, acho que assim funciona também. Fica tudo junto ali,

**Maicon Barbosa Fiuza:** É mais fácil.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Boa. Então, acho que eu vou começando. Tudo bem? Começar pelo Natan.

**Natan Rodrigues De Oliveira:** Boa. Eh, beleza, cara.

**Renato Filippelli:** Validation.

**Natan Rodrigues De Oliveira:** Eu acho que dá para colocar esse cara já em Dani ali, tá? Eh, a gente não, de novo, não teve BOP, não teve, perdão, não teve nenhum problema durante o final de semana, a gente deixou o final de semana todo ligado.

  
  

### **00:04:41**

  

**Natan Rodrigues De Oliveira:** É, e aí agora que a Malu voltou,

**Renato Filippelli:** Вот.

**Natan Rodrigues De Oliveira:** eu vou entrar em contato com ela para ela ir compartilhando algumas métricas assim de conversão, de conversão e originação, né, pra gente ver se tá tudo certinho. Beleza. Aí o que tá em doing, eu arrastei ali do épico que a Renata tá tá tá fazendo eh para colocar a orquestração do onboard em luz. Eu compartilhei com vocês aí hoje pela manhã, tava tinha uma mensagem programada ali eh sobre a estratégia, mas como é uma coisa meio simples, eu só decidi mesmo compartilhar ali o artifact do do cloud. Eh, mas a ideia, como o M até comentou, a ideia é seguir mais ou menos o que a gente já segue ali pro pro passo do signed, né? Então, quando a gente habilitar flag pro type específico, a gente não mais vai chamar o onboarding de maneira automática, vai esperar o end point. Beleza? Eh, já eu tô abrindo os perrs aí para vocês. Tô só fazendo um testing stagion.

**Henrique Luiz Sousa:** Beleza. Eu só só tenho um ponto desse aí. Eh, eu, eu cheguei atrasado lá na trad e aí eu vi que um um comentário do Renato e dizendo dizendo ali que isso poderia ser um pré-requisito paraa entrega da assinatura em tela, né?

  
  

### **00:06:04**

  

**Henrique Luiz Sousa:** Aí eu não sei se vocês eh chegaram a discutir mais alguma coisa sobre

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** Não vi ele.

**Henrique Luiz Sousa:** isso,

**Natan Rodrigues De Oliveira:** Eita,

**Henrique Luiz Sousa:** mas eu não,

**Natan Rodrigues De Oliveira:** confesso que não vi.

**Henrique Luiz Sousa:** né? Eu não bloquearia a assinatura em tela por conta dessa entrega. Só só precisar acoplar ali. Eh, a assinatura em tela, ela já entrega bastante valor na experiência por si só, né? Só esse detalhe aí.

**Renato Filippelli:** não lembro, mas eu concordo com o Henrique. Não sei se fui eu que falei isso, mas eu concordo com o Henrique,

**Henrique Luiz Sousa:** Ô, que era você mesmo, cara. Não sei se eu entendi. Talvez eu tenha entendido errado,

**Renato Filippelli:** tá?

**Henrique Luiz Sousa:** tá? Desculpa, passei rápido pela trad, mas boa, boa. Estamos de

**Natan Rodrigues De Oliveira:** B fecha.

**Renato Filippelli:** Tiu,

**Henrique Luiz Sousa:** acordo.

**Natan Rodrigues De Oliveira:** Beleza.

**Renato Filippelli:** esse aqui tá em tudo. Não,

**Natan Rodrigues De Oliveira:** É isso aí.

**Renato Filippelli:** deix quieto.

  
  

### **00:06:51**

  

**Natan Rodrigues De Oliveira:** Tem tudo. Não tô fazendo

**Renato Filippelli:** Tá, agora eu vou pro para R. Sai Natã aí.

**Natan Rodrigues De Oliveira:** não.

**Renata Dias Batista:** Eh, isso aí que acontece, a gente tava tendo um erro na hora de gerar o contrato e eu não tava conseguindo pegar o que que

**Renato Filippelli:** Boa.

**Renata Dias Batista:** era. A gente viu ali que era alguma coisa do templato, viu que era alguma variável, tava tentando fazer. Eh, aí parece que agora o Renato conseguiu ver ali o que que era. E aí ao ver esse problema, a gente, eu vi outro no SGM, por exemplo, na hora de fazer o retry, ele fazia lá infinita vez e e tudo mais. Então eu separei ali eh no SGM para mandar ali o o PR. Então no eu olhar uma coisa, eu tava acabando achando outras ali. Eh, mas agora as PR já estão abertas lá do do fronte. O Natã comentou um, fez um comentário lá, mas era restante de código ainda desses meus testes ali que fui fazendo um puxadinho para poder tentar passar lá, porque achei que era podia ser porque tava passando on board, eh, o contract on board e o contract eh generation junto, enfim, é a bagunça ali para tentar testar e achar isso aí.

  
  

### **00:07:59**

  

**Renata Dias Batista:** Mas agora já tá tudo limpo lá. E é isso.

**Renato Filippelli:** Beleza, Maicon. Vou te deixar por último que acho que o meu tem relação com o da R.

**Maicon Barbosa Fiuza:** Beleza.

**Renato Filippelli:** Desculpa. É, é bom, né? Quando você apresenta, você pode causar. Eu gosto de causar, né? Vocês perceberam. Mas vamos lá. Eh, bom, na parte ali do fazendo os testes na nova PI, como a recomendou, eh, chegou a dar um um erro ali no fronte, né? Aí fui, a gente foi analisar mais no back end, no final de semana eu eu tava sem fazer muita coisa, eu comecei a a dar uma suçada. Aí eu eh na prática, na hora de a gente montar a chamada pro SGM, a gente tava deixando de mapear algumas variáveis. Isso por conta do novo fluxo ali de APIs. Ah, mandei umas PRs. Aí acho que o Nata avaliou, mas na prática a gente não tava fazendo o build de das variáveis eh referente a ao processo ali de autoecut. Eu tô na dúvida ainda se isso ainda precisa est em BSP contracts, tá?

  
  

### **00:09:16**

  

**Renato Filippelli:** Mesmo com essa nova API, mas a gente pode discutir num num fórum à parte, mas questão de de arquitetura e responsabilidades, tá? se ainda faz sentido o BSP Contracts fazer esse mapeamento ou não, mas depois a gente discute. E eu vou fazer um teste agora em stage, não consegui passar as propostas, né? Aí eu já mando para R pra gente ver certinho eh se a gente consegue fechar esse esse fluxo. E essa da Spike, cara, eu cheguei a pedir pro Claudinho fazer um review, mas eu não dei atenção nele. Eu vou deixar parado ainda. M.

**Maicon Barbosa Fiuza:** Boa, boa, boa. Aquele último ali que tá em validation do envenio do asset, pode mandar para don, por favor, Renato. Ele tinha ligado a flag na sexta.

**Renato Filippelli:** Вот.

**Maicon Barbosa Fiuza:** Aí, inicialmente ali tinha passado já um teste com um que ainda não era asset V1, tinha dado certo, mas não tinha passado nenhum ainda comet V1, né? Aí passou um agora cedo, aí deu tudo certo, o gravando foi certinho lá, até documentei aí no card. Aí pode donar esse cara boa.

  
  

### **00:10:38**

  

**Maicon Barbosa Fiuza:** Esse do da migração eu fiz o tinha mandado lá na sexta, né, o a parte lá da de migrar as filas do SQS. Aí eu gerei também a história desse cara. Agora tá terminando de gerar as tesques. Aí eu já vou botar para tudo começar a mexer nesse cara.

**Renato Filippelli:** Bom, esse de ver, cara, peço desculpas,

**Maicon Barbosa Fiuza:** Não,

**Renato Filippelli:** nem marquei lá no comentário, mas eu vou dar uma olhada hoje.

**Maicon Barbosa Fiuza:** tranquilo.

**Renato Filippelli:** Beleza. Acho que de de Bard é isso. Até o ano que vem que eu apresento de

**Maicon Barbosa Fiuza:** Faz aniversário de

**Renato Filippelli:** novo.

**Maicon Barbosa Fiuza:** apresentação.

**Henrique Luiz Sousa:** Bom, acho que a gente pode eleger o Renato aí para ser o nosso mestre de cerimônias aí.

**Renato Filippelli:** Ah, não.

**Maicon Barbosa Fiuza:** Então bem na defesa.

**Natan Rodrigues De Oliveira:** Ele apresentou muito bem, né? Eu gostei.

**Henrique Luiz Sousa:** Foi, foi bom para caramba.

**Renato Filippelli:** Não vou começar a faltar nas

**Henrique Luiz Sousa:** Gostei.

**Natan Rodrigues De Oliveira:** Oi.

**Henrique Luiz Sousa:** Ai,

**Renato Filippelli:** deles.

**Henrique Luiz Sousa:** ai. Beleza, gente. Alguém tem mais algum ponto aí fora? Não. Então, fechamos. Boa semana para todos aí e bom trabalho.

**Natan Rodrigues De Oliveira:** Beleza. Valeu, gente.

**Renato Filippelli:** Segundo,

**Natan Rodrigues De Oliveira:** Falou. Yeah.

**Henrique Luiz Sousa:** Valeu,

**Renata Dias Batista:** Pera aí, gente.

**Maicon Barbosa Fiuza:** Valeu, Valeu,

  
  

### **A transcrição foi encerrada após 00:12:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
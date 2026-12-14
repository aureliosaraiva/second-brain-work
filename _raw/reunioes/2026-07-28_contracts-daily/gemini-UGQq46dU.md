# **ð Observações**  

 jul. 28, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MjhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?usp=drive_web&tab=t.8rwvroh5g9od) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobriu integrações do Contracts, atualizações de infraestrutura e planejamento estratégico de migração.  
  
**Status de integrações SGM**  
O fluxo SGM foi operacionalizado com sucesso. O código do Contracts está em fase de revisão após correções de dependências na plataforma.  
  
**Projetos de Backoffice e Assinatura**  
A equipe decidiu manter a refatoração da Click Sign V3 e priorizar a implementação simplificada de assinaturas no produto de Consignado.  
  
**Estratégia de migração técnica**  
O time focará no encerramento de pendências atuais antes de iniciar o mapeamento para a migração da estrutura SCD para Acreditas Fintech.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Revisar Merge: Revisar e aprovar o merge do workflow de contratos.
  - \[Renato Filippelli\] Validar Versão: Confirmar se todos os web hooks da Click Sign em produção estão na versão 3.
  - \[Renata Dias Batista, Renato Filippelli\] Realizar Testes: Realizar testes end to end no endpoint de contratos com auxílio da equipe de produto.
  - \[Natan Rodrigues De Oliveira\] Agendar Reunião: Agendar reunião para repassar a solução de assinatura em tela para consignado.
  - \[Maicon Barbosa Fiuza\] Mapear Migração: Realizar mapeamento e spike para a migração da infraestrutura da SCD.
  - \[Guilherme Malinski\] Enviar Detalhes: Enviar o épico detalhado da iniciativa de migração SCD para o Maicon.
  - \[Henrique Luiz Sousa\] Agendar Reunião: Agendar reunião com o time de componentes para repasse de conhecimento sobre entregas recentes e futuras.

  
  

### **Detalhes**

  - **Conversa inicial e alinhamento pessoal**: Os participantes iniciaram a reunião com uma conversa informal sobre o crescimento rápido de cabelo, o estresse relacionado à profissão e a percepção de envelhecimento, estabelecendo o contexto antes de transicionarem para os tópicos técnicos da reunião ([00:00:57](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.77k4vgtwb6on)).
  - **Atualização do fluxo SGM e Contracts**: Maicon Barbosa Fiuza informou que o fluxo de trabalho do SGM foi mesclado com sucesso e está operacional. Em relação ao Contracts, Maicon relatou que houve uma dependência não resolvida com a equipe de plataforma que foi corrigida, permitindo que Maicon subisse a atualização novamente; o código está aguardando revisão após ter passado pelo deploy em ambiente de \*stage\* ([00:05:11](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.ziaepfg4vl17)).
  - **Ajuste na expiração de assinatura**: Renata Dias Batista está trabalhando na adaptação do parâmetro de data de expiração no contrato, removendo a obrigatoriedade da informação via \*payload\* e passando a utilizar o valor da \*lap\*, conforme alinhado com Gui ([00:06:09](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.yp5s3aqsw69)).
  - **Status do Backoffice e Assinatura Automática**: O projeto de Backoffice permanece em espera devido a prioridades definidas por Gui. Maicon Barbosa Fiuza mencionou um esquecimento na ativação da \*flag\* para assinaturas automáticas, perdendo uma oportunidade de teste em produção; foi observado que, de nove cartões, três não pagaram a fatura, sendo um destes um teste e dois normais ([00:07:14](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.keylgthzjtp2)).
  - **Status da Click Sign V3**: Renato Filippelli confirmou que os \*webhooks\* da versão V3 já estão em produção e que o foco atual é a refatoração do código para remover a versão V1, incluindo a decisão sobre a manutenção do sufixo "V3" no nome da classe ([00:08:00](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.4lmcstwz03qu)).
  - **Adaptação do orquestrador no Auto Equity**: Renata Dias Batista finalizou o \*endpoint\* de contratos e planeja revisar a implementação dos testes em \*stage\* com o apoio de Renato Filippelli, visando garantir a qualidade em fluxos que já estão em produção ([00:09:44](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.cxw3fi772tv3)).
  - **Solução de assinatura para Consignado**: Natan Rodrigues De Oliveira apresentou uma proposta de implementação de baixo esforço para levar a experiência de assinatura em tela para o produto de Consignado, com foco na entrega rápida antes da adequação completa à nova esteira prevista para o quarto trimestre (Q4) ([00:12:06](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.vvo1xxrsou23)).
  - **Consulta de políticas e validação de chaves Pix**: Natan Rodrigues De Oliveira planeja uma reunião para compartilhar os detalhes da solução para o Consignado. O grupo discutiu a consulta de políticas (proposta, contrato e assinatura), e Guilherme Malinski esclareceu que a validação de chaves Pix ocorre em outro domínio, o de bancarização, e não no Contracts ([00:13:26](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.j5li7bdoac31)).
  - **Resolução de divergência de endereço para Gravame**: Guilherme Malinski abordou o problema de endereços divergentes entre residência e licenciamento do veículo, propondo que o endereço do veículo seja armazenado em \*assets\* e o residencial em \*person\* ([00:17:35](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.5956zvbo31m1)). A equipe aguarda uma confirmação do time de \*compliance\* sobre a necessidade de manter o endereço residencial dentro da plataforma do bancarizador antes de prosseguir com a implementação ([00:19:50](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.mi0w4yl38q85)).
  - **Migração para Acreditas Fintech**: A equipe discutiu a necessidade de realizar um estudo técnico para migrar da estrutura SCD para Acreditas Fintech ([00:19:50](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.mi0w4yl38q85)). Renato Filippelli sugeriu que a equipe foque em encerrar as atividades em andamento, como a validação do fluxo de Auto Equity, antes de iniciar novas tarefas, com Maicon Barbosa Fiuza ficando responsável pelo mapeamento inicial desta frente de migração com o apoio do restante do time ([00:21:06](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.nuouzupw51fg)).
  - **Teste de penetração e transferência de conhecimento**: Henrique Luiz Sousa informou que está ocorrendo um teste de penetração na estrutura da SCD, o que pode gerar demandas de suporte para o time de Contracts ([00:24:17](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.cib523vml8f)). Adicionalmente, Henrique planeja agendar uma conversa com o time de \*components\* para repassar conhecimento sobre as entregas recentes e futuras, visando reduzir o volume de chamados sem contexto recebidos pela equipe ([00:25:36](https://docs.google.com/document/d/14OZytW0Rn26MFx_3FopVr-qesA_I8vHxtrwUGQq46dU/edit?ouid=108913238464406425154#heading=h.k8iuy1nsecyf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rNb8VcS5-KME84bQ5LmbDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 28, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:57**

  

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** E aí, mano? Bom dia. Tudo bem?

**Maicon Barbosa Fiuza:** Tudo certo você?

**Natan Rodrigues De Oliveira:** Tudo certo. Só um pouco irritado porque meu cabelo tá grande de novo, mano. Meu cabelo cresce muito rápido, mano. Isso.

**Maicon Barbosa Fiuza:** Mas você sabe que em algum lugar do mundo tem um calvo agora que está

**Natan Rodrigues De Oliveira:** Hã? Pode crer,

**Maicon Barbosa Fiuza:** muito triste com essa sua fala.

**Natan Rodrigues De Oliveira:** pode crer. Vamos respeitar os cavos também, né? entender a dor deles. Mas, pô, eu eu sou aquele tipo de Não,

**Maicon Barbosa Fiuza:** Tu não achou o cabeleireiro ainda ou tu tá

**Natan Rodrigues De Oliveira:** eu achei eh eu sou aquele tipo de pessoa que eu gosto de ir ao cabeleireiro uma vez por mês só, eh, porque, enfim, não é um ambiente que eu gosto de assim, nossa, meu ambiente principal, né? Eh, mas assim, em um mês tá crescendo muito, tá ligado? Aí fico feião.

  
  

### **00:01:57**

  

**Natan Rodrigues De Oliveira:** Tem que ir com mais frequência ou cortar um pouco mais baixo também, né? É uma estratégia

**Maicon Barbosa Fiuza:** É, mas é f\*\*\* cortar mais baixo que às vezes tu corta tão baixo que eu não fala assim,

**Natan Rodrigues De Oliveira:** boa.

**Maicon Barbosa Fiuza:** pô, já não gosto. Aí fal assim, vou me esconder durante uma semana porque acabequecer um pouco, aí depois eu apareço no mundo. É f\*\*\*.

**Natan Rodrigues De Oliveira:** Queria bom

**Maicon Barbosa Fiuza:** E aí, Henrique?

**Henrique Luiz Sousa:** E aí,

**Maicon Barbosa Fiuza:** Bom dia.

**Henrique Luiz Sousa:** bom dia.

**Natan Rodrigues De Oliveira:** dia.

**Henrique Luiz Sousa:** Tão falando de cabelos.

**Maicon Barbosa Fiuza:** Estamos chorando

**Henrique Luiz Sousa:** Eh,

**Natan Rodrigues De Oliveira:** É olhando as pitang aqui.

**Henrique Luiz Sousa:** sempre foi uma dor para

**Maicon Barbosa Fiuza:** aqui.

**Henrique Luiz Sousa:** mim

**Natan Rodrigues De Oliveira:** Mas assim, uma coisa que o Michael falou e a verdade, né? Deve ter algum calvo agora no mundo chorando por essa conversa aqui,

**Maicon Barbosa Fiuza:** Tranta

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** querendo, querendo um cabelo igual ao nosso,

**Natan Rodrigues De Oliveira:** Eh,

  
  

### **00:02:39**

  

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** então vamos também se compadecer,

**Henrique Luiz Sousa:** É verdade. É verdade.

**Maicon Barbosa Fiuza:** reclama.

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** Aí eu mesmo de vez em quando olho assim minha testa crescendo, fala: "Ah,

**Maicon Barbosa Fiuza:** Ah.

**Henrique Luiz Sousa:** saudade de quando eu tinha bastante cabelo e e reclamava dele."

**Natan Rodrigues De Oliveira:** Cara, eu estou com uma entrada Desse lado aqui. Acho que vocês não enxergam, né? Mas eu tô com uma entrada desse lado aqui que tá me incomodando um pouco. Sempre quando eu corto meu cabelo, eu volto com um pouco mais de entrada aqui, né? Aí eu fico falando: "Poxa, que coisa, né, cara? A idade tá

**Henrique Luiz Sousa:** Eh, é, eu tenho uma entradinha grandinha aqui também,

**Natan Rodrigues De Oliveira:** chegando.

**Henrique Luiz Sousa:** né? Mas fazer o qu, né? Parte da vida.

**Natan Rodrigues De Oliveira:** E aí, Renato, tudo certinho?

**Renata Dias Batista:** Ei, gente, tudo de joia? Meu cabelo também tá caindo.

  
  

### **00:03:30**

  

**Renata Dias Batista:** Tô achando que é é a profissão.

**Henrique Luiz Sousa:** Ah,

**Natan Rodrigues De Oliveira:** Pode ser também,

**Henrique Luiz Sousa:** deve

**Natan Rodrigues De Oliveira:** né? Pode

**Renata Dias Batista:** Quase certeza.

**Henrique Luiz Sousa:** ser.

**Renata Dias Batista:** E o meu é um pouquinho grande, então assim, eu tiro um fio desse tamanho assim.

**Natan Rodrigues De Oliveira:** ser.

**Renata Dias Batista:** Aí puxão fora, terrível. Aí a bolinha do que a Caroto passa é dá para tirar, sabe? Aquele tanto de bolinha lá de cabelo da bolinha. É triste. Eu acho que é profissão, acho que a gente estressa demais, pensa demais o céreb ficar cozinhando,

**Natan Rodrigues De Oliveira:** Pode ser.

**Renata Dias Batista:** aí vai

**Henrique Luiz Sousa:** cozinha os folículos capilares,

**Renata Dias Batista:** desfortáo.

**Henrique Luiz Sousa:** aí eles jogam o cabelo fora. Ai ai. Então o jeito é a gente ir paraa praia e viver da nossa arte.

**Renata Dias Batista:** Difícil ter arte,

**Natan Rodrigues De Oliveira:** Não fala duas vezes não,

**Renata Dias Batista:** né?

**Natan Rodrigues De Oliveira:** viu?

**Maicon Barbosa Fiuza:** Passa fome na minha arte.

  
  

### **00:04:19**

  

**Natan Rodrigues De Oliveira:** Ero.

**Henrique Luiz Sousa:** Eh, se eu tivesse uma arte eu faria isso. Ai ai.

**Natan Rodrigues De Oliveira:** Bora lá. Posso compartilhar aqui hoje? Faz tempo que eu não

**Henrique Luiz Sousa:** Bora. Pô, faz tempo que a gente não tem uma dele presencial,

**Natan Rodrigues De Oliveira:** compartilho.

**Henrique Luiz Sousa:** né?

**Maicon Barbosa Fiuza:** É verdade.

**Henrique Luiz Sousa:** Não sei se é minha cabeça que tá me enganando ou se se é

**Maicon Barbosa Fiuza:** Eu falar essa semana não teve,

**Henrique Luiz Sousa:** real.

**Maicon Barbosa Fiuza:** mas hoje é terça ainda, né?

**Natan Rodrigues De Oliveira:** Não, mas acho que sexta,

**Henrique Luiz Sousa:** Eu acho que eu perdi sexta. É, sexta também,

**Natan Rodrigues De Oliveira:** sexta não teve também.

**Henrique Luiz Sousa:** né?

**Maicon Barbosa Fiuza:** Ah,

**Henrique Luiz Sousa:** É,

**Maicon Barbosa Fiuza:** teve a cal lá,

**Natan Rodrigues De Oliveira:** Pode ser por isso. Por

**Maicon Barbosa Fiuza:** né?

**Henrique Luiz Sousa:** é verdade.

**Natan Rodrigues De Oliveira:** isso, tá? Vamos lá. Pequenas evoluções. Temos uma com Michael, outra com a Renata.

  
  

### **00:05:11**

  

**Natan Rodrigues De Oliveira:** Mael, começando contigo,

**Maicon Barbosa Fiuza:** Boa. Esse do workfow, o do SGM já tá mergeado, tá funcionando lá certinho. O do contrats tava com um ajuste que eu tava dependente do pessoal de acho que é plataforma, mas eles ajustaram lá que na C lá sempre tava pegando brant e a gente era main, né? Aí eles fizeram esse ajuste. Aí eu subi novamente esse cara, mas tava com tá dando uma travada para rolar ali o quality gate. Aí eu ajustei esse cara novamente e pedi o review ali novamente se vocês puderem dar uma olhadita. Eu mergei ali,

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** eu tinha deixado o deploy em stage automático para testar, né? Aí ele foi, subiu certinho, deixei no salvo ali, né? No. card, tudo certinho aí? Mergeado, depois eu escar, né? aprovado. Emergando para frente.

**Natan Rodrigues De Oliveira:** Beleza. Assim que sair eu dou um aprove lá.

  
  

### **00:06:09**

  

**Natan Rodrigues De Oliveira:** re eh ajustar a inspiração de assinatura para ser equivalente à inspiração

**Henrique Luiz Sousa:** Yeah.

**Renata Dias Batista:** A respiração de quê? Galápia. Ah, tá. Eh, eu conversei com Gu ontem,

**Natan Rodrigues De Oliveira:** Да.

**Renata Dias Batista:** então a gente eh eu eu é estranho falar aí a gente, porque aí eu já virei do time de alto, já tô do time de todo mundo, eu vou conversar com o Gui, o Gui também é. Aí, enfim, tá meio coisa, mas vamos lá. O, o contracts, ele recebe um uma um como parâmetro a data de inspiração. E aí eu fui perguntar para pra qual valor ali que a gente ia colocar. E aí o Gui falou que a gente já tem esse valor na lap, que é para usar de lá. Então, eh, ao invés, né, de pedir essa comunicação pelo payload, eu tô alterando BSP Contracts para poder não ser mais obrigatória essa essa informação e a gente conseguir pegar. E aí, eu tô testando essa aqui agora.

**Natan Rodrigues De Oliveira:** Boa, fechou. Eh, beleza. Aqui de pequenas evoluções, acho que é isso, né?

  
  

### **00:07:14**

  

**Natan Rodrigues De Oliveira:** Vamos paraa frente, então. Eh, esse aqui backoffice acho que ainda tá em hold aqui, né? Ainda tá

**Maicon Barbosa Fiuza:** É, eu ia puxar esse cara ontem ali voltar.

**Natan Rodrigues De Oliveira:** aguardando,

**Maicon Barbosa Fiuza:** Aí o Gui até comentou que talvez tenha as coisas mais prioritárias. Vai passar alguma atividade na frente dessa aí.

**Natan Rodrigues De Oliveira:** tá? Então entendo que essa aqui ainda tá em hold. Assinatura automática. Podemos

**Maicon Barbosa Fiuza:** Ainda não. Tô deu uma vaciladinha, bicho.

**Natan Rodrigues De Oliveira:** fechar.

**Maicon Barbosa Fiuza:** Eu esqueci de pedir para ativar a flag hoje de manhã. Aí passou um contrato, né, que era no teste ali pra gente utilizar para testar em prod.

**Natan Rodrigues De Oliveira:** Uhum.

**Maicon Barbosa Fiuza:** Mas vou ativar e esperar passar outro ali, né? É que é passam poucos, né? Porque precisa de alguém que não pague a fatura. Ah, eu acho que olhei na na C esse mês teve

  
  

### **00:08:00**

  

**Natan Rodrigues De Oliveira:** Uhum.

**Maicon Barbosa Fiuza:** três,

**Natan Rodrigues De Oliveira:** Caramba, dos nove cartões que a gente tem, três não pagaram.

**Maicon Barbosa Fiuza:** mas um foi teste, né,

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** que eu pedi pra pessoa não pagar.

**Natan Rodrigues De Oliveira:** tá, tá.

**Maicon Barbosa Fiuza:** Aí dois foi normal.

**Natan Rodrigues De Oliveira:** Não, beleza.

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** Vou parar de falar da vida dos outros aqui. Eh, Clix V3 tem uma com Renato virar web hook.

**Renato Filippelli:** Boa pergunta. Como que tá isso aí? Em Prod a gente não virou nenhum, mas em stage estão todos. Acho que é mais planejar, cara. Eu vou eu vou dar mais atenção nessa atividade. Eu vou compartilhando com vocês as propostas.

**Natan Rodrigues De Oliveira:** Não, tranquilo. Eh, se precisar de ajuda aqui, R, eh, pode contar comigo, tá? Porque aí eu posso ir vendo ali, a gente pode ir combinando o jogo.

**Renato Filippelli:** Tá bom.

**Natan Rodrigues De Oliveira:** Tem essa aqui também de refatorar.

**Renato Filippelli:** É,

  
  

### **00:08:56**

  

**Natan Rodrigues De Oliveira:** quer

**Renato Filippelli:** acho que esse é só explicando, né? A gente já tá. Sem. 100% na V3 do webhook.

**Natan Rodrigues De Oliveira:** querar.

**Renato Filippelli:** Pera aí, virar o web hook. Click V3. Não, essa aí tá don em produção.

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** A gente já tá na V3.

**Natan Rodrigues De Oliveira:** então a gente já tá na V3. Tá,

**Renato Filippelli:** Eu tinha pensado e tinha entendido que esse era o a gatilha inicial,

**Natan Rodrigues De Oliveira:** entendi.

**Renato Filippelli:** não é o retorno da Click. Então aquela já foi, acho que tá duas semanas, uma semana, não lembro. E agora a gente precisa, é só refaturar o código removendo a AV1, né?

**Natan Rodrigues De Oliveira:** Hum. Tá

**Renato Filippelli:** porque não tá mais em uso e até talvez sem nomear.

**Natan Rodrigues De Oliveira:** boa.

**Renato Filippelli:** Aí a gente precisa pensar se vale a pena deixar o V3 de fato no no nome da classe,

**Natan Rodrigues De Oliveira:** Boa, Henrique. Manda

**Renato Filippelli:** sabe?

**Natan Rodrigues De Oliveira:** aí.

  
  

### **00:09:44**

  

**Henrique Luiz Sousa:** Opa. Eh, não, eu só ia comentar, ô, ô, Renato, como você tá bastante na correria aí essa semana, qualquer coisa a gente pode passar pro próximo que que se liberar para fazer olhar a parte ali de produção, só pra gente matar esse esse esse card mesmo. E aí você só dá um apoio ao invés de de toar.

**Renato Filippelli:** Boa. Mas acho que esse já foi, cara. De fato.

**Henrique Luiz Sousa:** É. Ah, então beleza.

**Renato Filippelli:** Só vou confirmar na Click Sign se tá tudo na V3 lá em Prod,

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** mas entendo que sim.

**Natan Rodrigues De Oliveira:** Beleza. Eh, adaptar o orquestrador. Tá, esse aqui é o inner source em auto equity, né? Manda

**Renata Dias Batista:** Isso. Eh,

**Natan Rodrigues De Oliveira:** aí.

**Renata Dias Batista:** ontem eu finalizei a primeira ali que é o barra eh contrato e e aí eu conversei com com o Renato ali, a gente tinha eh liberado com com a future flag e tudo certinho e tinha testado, mas eu não tinha feito o teste exatamente em staging para poder passar eh um contrato lá.

  
  

### **00:10:51**

  

**Renata Dias Batista:** E aí a gente voltou com o código e aí hoje eu vou chamar ele ali paraa gente poder eh melhorar essa questão ali do dos testes da desse end point e dos dos outros ali também. Mas aí eu vou precisar da da ajuda dele.

**Renato Filippelli:** Boa. Aí, só trazendo o contexto, pessoal, ã, em produção, a gente já tá chamando o processo de uma forma, né? Acho que o que a gente precisa garantir em todas as nossas entregas é que mesmo se a gente tá mudando a forma para não ter impacto, né, no caso tá desligado a feature flag nesse nesse cenário, é que não teve de fato a integração tá funcionando. Acho que é mais nesse sentido, tá? Então acho que vale para essa atividade e para as demais também. Se a gente tá mexendo num fluxo que hoje já está em produção, adicionando condições, eh, é interessante a gente fazer um teste end ali e aí a gente pede ajuda pro pessoal da do produto, a gente testa junto. Acho que isso não tem problema não.

**Henrique Luiz Sousa:** Não é, você tá sem som. M.

**Natan Rodrigues De Oliveira:** Ô, perdão, gente. Eh, indo pro próximo épico aqui, a gente tá falando do innerce agora em consignado, né?

  
  

### **00:12:06**

  

**Natan Rodrigues De Oliveira:** E aí, como como Henrique, o Henrique e o Gui, eles comentaram bastante de que o time do consignado vai fazer a adequação à nova esteira em Q4, eles vão priorizar em Q4. Então, essa solução aqui é uma solução realmente bem eh custo custo baixo do ponto de vista de tempo de desenvolvimento, mas pra gente poder adicionar a tela de a experiência de assinatura em tela para eles, tá? Então, nenhuma adaptação aqui tá sendo feita com relação a end points, a fluxo de lap, coisas desse tipo, até porque o o consignado aqui dentro de casa passa por um fluxo antigo, então é mesmo que a gente já possa fazer alguma adaptação nesse sentido, a gente não consegue, teria que fazer grandes mudanças, né? Aí eu deixei isso de lado só pra gente realmente entregar de maneira rápida eh a a experiência de assinatura em tela, dado que a gente tá agora já apontando para V3, a gente consegue fazer isso. E aí eh como eu fiz essa spike sem compartilhar a solução com vocês, eu tô pensando em usar a agenda das duas que a gente vai ter, né, só para repassar aqui em conjunto essa solução, beleza? É uma é uma coisa realmente bem direta, bem simples ali, mas acho que vale a pena, porque a gente consegue detalhar o que que vai ser feito.

  
  

### **00:13:26**

  

**Natan Rodrigues De Oliveira:** Beleza, Henrique?

**Henrique Luiz Sousa:** Beleza, rapidão. Eh, pensando que benefícios vai eh vai entrar

**Natan Rodrigues De Oliveira:** He.

**Henrique Luiz Sousa:** nessa estrutura de orquestrador e que ele vai precisar passar pelo fluxo novo de contracts para se adequar. Eh, nós precisamos alterar algo em cont para poder receber esse fluxo de benefícios nas novas APIs.

**Natan Rodrigues De Oliveira:** Eu entendo que não, tá? Eh, assim que eles conseguirem colocar, quer dizer, vamos lá, né? Porque tem algumas pendências que a gente vai precisar validar com time de consignado. Hoje a gente faz algumas buscas em políticas, né? Então, a gente bate diretamente em decisioning. Eu não sei se essas informações vão estar na Lap, como é que a gente vai trafegá-las, mas assim, se tudo estiver na Lap, eu entendo que aqui do nosso lado só teria mesmo um ajuste de interface, né, da gente pegar não tem tudo na lap. Então a gente vai ter que só adequar mesmo essa questão, tá? A gente só vai ter que adequar essa questão de como a gente vai buscar essas informações impolíticas que hoje a gente já busca, né? Então seria trazê-las pro novo fluxo de cont.

  
  

### **00:14:40**

  

**Natan Rodrigues De Oliveira:** Mas assim, falando de end point, falando de outras integrações, eh, eu entendo que funcionaria tudo certinho.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** Tá. Eh, será que Contracts deveria, a gente pode falar isso, discutir isso depois, né? Mas será que Contracts deveria olhar a política,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** né? Isso não deveria ser input, vindo do de quem tá usando o contrato, fica o o questionamento aí para pra gente pensar depois.

**Natan Rodrigues De Oliveira:** Bom ponto. Eh, beleza. Mas para esse épico, o o escopo é bem pequeno, tá? Eu tô mexendo basicamente no lead formado. Eh, vamos só passando aqui, vamos ter uma flag ali para decidir se a gente chama widget de contrato ou experiência is, né? A gente controla por uma flag ali caso de problema em produção, coisa desse tipo. Fechou, Gui?

**Guilherme Malinski:** Ô,

**Natan Rodrigues De Oliveira:** Manda aí.

**Guilherme Malinski:** Natã, só uma dúvida. Eh, a política, você sabe qual que é a política que olha

**Natan Rodrigues De Oliveira:** A gente olha duas políticas, a política de proposta e a política de contrato.

  
  

### **00:15:42**

  

**Guilherme Malinski:** hoje?

**Natan Rodrigues De Oliveira:** A política de proposta para pegar seguro as informações de insurance e a política de contrato para pegar

**Henrique Luiz Sousa:** Что?

**Natan Rodrigues De Oliveira:** as informações do PJ,

**Guilherme Malinski:** Tá bom.

**Natan Rodrigues De Oliveira:** tá? E para consignado, a gente a gente a gente dispara uma política,

**Guilherme Malinski:** Beleza.

**Natan Rodrigues De Oliveira:** a política de assinatura. A gente é o é o é o trigger, né? A gente não consulta, a gente que executa.

**Guilherme Malinski:** Entendi. É, eu acho, aí só falando rapidinho, eu acho que isso daí tudo em algum quando chegasse o orquestrador lá,

**Henrique Luiz Sousa:** Угу.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** seria o orquestrador que faria o disparo para executar essas políticas também, né? uma vez que aconteceu essa essa migração de consignado paraa orquestração lá em Q4, mas aí eu só fico pensando que tem alguma, eu não sei qual dessas três aí é aquela política do Pix, né? Eu sei que existe uma política do Pix em algum lugar, não sei qual dessas políticas ela tá, que é justamente para validar se o se o Pix bate com as informações do cliente ali.

  
  

### **00:16:48**

  

**Guilherme Malinski:** Tem uma política dessa aí,

**Natan Rodrigues De Oliveira:** Eu

**Guilherme Malinski:** eu acho. Aí essa daí seria antecipado já lá pelo próprio componente do Pix que existe hoje, né, em alto. Aí já dá para até reduzir uma política. É que eu acho que ela é uma política, ela é uma dessas três aí. Eu tenho que ver lá com o Vitinho depois.

**Natan Rodrigues De Oliveira:** acho. Ah, beleza, a gente pode ver. Mas assim, eh, em contida com política do Pix, não é?

**Henrique Luiz Sousa:** Eu

**Natan Rodrigues De Oliveira:** É mais com essas três que eu comentei. Talvez lá em lá no no banquinho eles fazem uma consulta com Netrm,

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** né, para validar a chave Pix. Não sei se é

**Renato Filippelli:** Acho que é alguma coisa disso.

**Natan Rodrigues De Oliveira:** isso.

**Henrique Luiz Sousa:** acho que é isso.

**Renato Filippelli:** Eh, SPB, eu lembro que dava umas tretas de de qual que é o destino da conta.

**Henrique Luiz Sousa:** Sì.

**Natan Rodrigues De Oliveira:** Hum. Mas não é aqui em Contrax, não, Vice. É lá, é lá em em bancarização

  
  

### **00:17:35**

  

**Guilherme Malinski:** Ah,

**Natan Rodrigues De Oliveira:** mesmo.

**Guilherme Malinski:** então se essa daí não tá vinculada, beleza. Show. M.

**Natan Rodrigues De Oliveira:** Uma a menos, né? Beleza, gente,

**Renato Filippelli:** Divertido.

**Natan Rodrigues De Oliveira:** de board é isso aqui.

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** Vocês têm algum comentário para trazer aí?

**Guilherme Malinski:** Ah, acho que só do do Maon ali que ele já liberou para puxar outra tesqu. Eh, tem uma tesque que é essa aqui a passar prioritária, mas eu tô esperando chamada de compliance ainda para me responder aqui que é sobre até esqueci mano, que que era. Lembrei do endereço do Gravam que Autoecity lá vai resolver o problema de UF divergente e a gente de contrax hoje só recebe um tipo de endereço que normalmente é o residencial que ele que vai tanto pro contrato quanto lá paraa BSP. Só que uma vez que tiver endereço de UEF divergente, ou seja, o cara, a pessoa mora em um local e o carro está em outro endereço, ou seja, em outro estado, a gente tem que coletar os dois endereços e pro contrato usa o endereço de residência e para vincular o Gravame, a gente vai usar o endereço aonde está o veículo licenciado daquele estado.

  
  

### **00:18:42**

  

**Guilherme Malinski:** E aí esse do esse do carro vai pra BSP, o residencial pro contrato e o time de service em consulta o endereço residencial lá pra auditoria, retomada, enfim, para essas situações

**Renato Filippelli:** É,

**Guilherme Malinski:** ali.

**Renato Filippelli:** acho que um pouco mais técnico no que o Gu tá falando. Eh, hoje a gente tem as informações de garantia dentro da de certo a gente vai colocar as informações ou o endereço de que tá registrado o

**Guilherme Malinski:** Iso.

**Renato Filippelli:** veículo em assets. Então, a gente vai ter o endereço da pessoa em person continua. e a gente vai ter o endereço de do veículo eh licenciado em assets. Então, na prática, quando a gente implementar isso, eh, endereço do veículo é assets, endereço da pessoa é person, 100% dos casos.

**Guilherme Malinski:** Isso, isso.

**Renato Filippelli:** E aí, eh,

**Henrique Luiz Sousa:** M.

**Renato Filippelli:** se precisa mandar alguma coisa diferente para algum lugar,

**Guilherme Malinski:** Só.

**Renato Filippelli:** as bases são essas, tá? Veículo em asset e a pessoa em person.

**Maicon Barbosa Fiuza:** F.

**Renato Filippelli:** Pode ser o mesmo e pode não ser, mas paraa gente, a gente sempre vai ter que se basear nesses

**Guilherme Malinski:** E aí, até para ficar um padrão,

  
  

### **00:19:50**

  

**Renato Filippelli:** dois.

**Guilherme Malinski:** eh, a partir do desse momento que vai salvar esse endereço do veículo em asset, todos os casos terão o endereço do veículo salvo, mesmo se não tiver o F divergente, que daí já cria o a padronização aí da esteira. Então o de asset a gente manda pro BSP,

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** o de residência a gente gera o contrato e o time de service consulta o residencial a partir de person, que é o que eles fazem já hoje. Aí meio que não impacta tanto a esteira e não precisa de inercer no banquinho para receber o outro campo lá que é o do endereço do cliente, né? Que é isso que eu tô validando, né? Só tô vendo se compliance tem alguma regulamentação que precisa ter o endereço residencial dentro da plataforma do bancarizador, não apenas o de gravam, né? Que é esse o ponto que eu tô aguardando, porque se tiver vai ter que escalar ou pro banquinho, enfim, a gente vai ter que ver como que vai criar esses novos campos lá no bancarizador caso precise, mas estamos rezando aqui para que não. Belê. E aí, dito isso, o Maon vai ficar assim tesqueado de puxar aquela migração da SC CD para Acreditas Fintec que a gente tem que fazer todo o estudo aqui para poder levantar os pontos que a gente precisa para fazer isso.

  
  

### **00:21:06**

  

**Guilherme Malinski:** E a gente, acho que o Henrique tinha comentado até com o Renato dele tentar puxar essa frente, que ela é uma um, vai ser bastante trabalhoso assim no geral, mas aí o Renato conseguiria iniciar, acho que só a partir da semana que vem ali a gente pensou em ver se o Maicon conseguir ir puxando e a contando com a ajuda aqui do time também para ir olhando para essa tarefa aí para poder fazer o mapeamento, spike, discutir todo mundo junto.

**Renato Filippelli:** Eu gosto de causar.

**Guilherme Malinski:** Você

**Renato Filippelli:** A gente tá tem atividades em andamento. Eu focaria nas atividades em andamento, Gui.

**Guilherme Malinski:** acha que divide m com mais alguém

**Renato Filippelli:** Acho que juntar forças aí pra gente fechar fechar o que a gente tá rodando.

**Guilherme Malinski:** ali?

**Renato Filippelli:** Então não sei se o que o Nata tá fazendo, se vale uma ajuda ou o que a R tá fazendo vale uma ajuda. Não sei se me fez entender.

**Guilherme Malinski:** Tem que ver com os meninos ali. Eu, por mim, eu tudo bem. É que eu sempre mapei três aqui, né, de em em sequência. E aí,

**Henrique Luiz Sousa:** Eu

**Guilherme Malinski:** se a gente achar que é melhor de sempre ir entregando as que estão pendente aqui antes de puxar uma nova, eu concordo super, sabe?

  
  

### **00:22:10**

  

**Guilherme Malinski:** Igual a outra lá que que a Rede já tava puxando, Natã ia apoiar ela, mas daí o Natan foi fazer uma nova também. Mas concordo.

**Henrique Luiz Sousa:** acho que o o Natan já partiu para esse outro porque o da R não era muito grande, né?

**Renata Dias Batista:** Ah.

**Henrique Luiz Sousa:** E aí o do Natã também não é muito. Então não sei se se vocês vocês vem algum ponto onde a gente pode dividir alguma tarefa.

**Renato Filippelli:** Ah,

**Henrique Luiz Sousa:** Se tiver boa.

**Renato Filippelli:** acho que nem dividir, fazer per, tu precisa validar o fluxo de novo autoecut, acho que é uma boa, tipo, a rei e o michel puxar isso aí de ponta a ponta, sabe?

**Henrique Luiz Sousa:** Hum.

**Maicon Barbosa Fiuza:** Certo.

**Henrique Luiz Sousa:** Pensando. Bom,

**Renato Filippelli:** É a sugestão,

**Henrique Luiz Sousa:** tá bom.

**Renato Filippelli:** tá gente?

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** Não, não, pelo amor de

**Henrique Luiz Sousa:** é, é, eu acho que seria seria legal a gente,

**Renato Filippelli:** Deus.

**Henrique Luiz Sousa:** o Macon já começar a olhar para isso, cara, e deixar a e a reeguir na nessa nessa validação. Boa,

  
  

### **00:23:19**

  

**Renato Filippelli:** Oh.

**Henrique Luiz Sousa:** que aí a gente já vai ter pelo menos o início ali já documentado, mapeando todos os pontos pra gente ter uma uma visão se cabe agora, se a gente puxa ou não, né? É importante a gente eh ter essa visão rápido para para decidir se isso vai entrar agora ou se a gente deixa para depois e traz alguma outra coisa que vai entregar mais valor. Belê.

**Guilherme Malinski:** Beleza,

**Renato Filippelli:** Belez

**Guilherme Malinski:** eu já te mando ali,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** então, tá, Maon,

**Renato Filippelli:** Yes.

**Guilherme Malinski:** o épico detalhado dessa iniciativa ali,

**Henrique Luiz Sousa:** Да.

**Guilherme Malinski:** daí a gente faz o mapeamento em Spike para ver se a gente mapeou. Yeah. todos os pontos pra gente poder migrar e aí a gente você vai contando com a ajuda aqui do time se precisar de alguma coisa também. Beleza,

**Maicon Barbosa Fiuza:** fechado. Ne.

**Guilherme Malinski:** boa. Já te mando aí já. Valeu. Então, galera, mais algum ponto?

**Henrique Luiz Sousa:** Ah, eu tenho um rapidinho,

**Guilherme Malinski:** Opa.

  
  

### **00:24:17**

  

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** Oi,

**Henrique Luiz Sousa:** só para compartilhar com todo mundo, tá rolando um pain teste no na estrutura ali do banquinho na SCD, né? E o pessoal pediu o nosso apoio aqui aqui na aqui de

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** cont para eh criação de contratos, né, e e de repente tirar alguma dúvida, alguma coisa que eles tenham. Então, a a princípio não temos nenhum ponto de ação, mas pode ser que em algum momento o resultado desse pain test traga eh ponto de ação para nós aí. alguma correção do nosso lado ou a necessidade da gente apoiar no entendimento ali na análise do que eles encontraram, né? Mas para compartilhar com todo mundo que eh acredita tá parte de SCD tá passando por essa

**Renato Filippelli:** A,

**Henrique Luiz Sousa:** iniciativa.

**Renato Filippelli:** Henrique, não seria cateló o ideal pensando estrutura? Acho que não tem problema se eles não tiverem braço suficiente, mas eu entendo que não sei,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** tá? Na minha visão é mais com a atelió, mas não tenho certeza

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** também.

**Henrique Luiz Sousa:** talvez, tal, talvez faça sentido.

**Renato Filippelli:** Aí, tipo, eles puxarem e a gente ser o co cooper.

  
  

### **00:25:36**

  

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** dessa missão, dessa

**Henrique Luiz Sousa:** tá. É, é importante a gente, de qualquer forma, a gente tá por dentro do que tá rolando, porque o, o contexto é nosso, né?

**Renato Filippelli:** Så

**Henrique Luiz Sousa:** pensando que eh no fim do ano a tendência é que acabe o Catel e que todos os domínios voltem pros times de produto. É, não é não é uma informação oficial, né? Mas pode acontecer, né? Talvez eu talvez eu esteja viajando, mas o eu entendi que o Catelo é mais até o final do ano e se a gente conseguir inclusive zerar o Cató antes, os o pessoal vai pro time de produtos.

**Renato Filippelli:** Não sei o que responder.

**Henrique Luiz Sousa:** Boa. É,

**Renato Filippelli:** Acho que não tem nem informação.

**Henrique Luiz Sousa:** talvez seja a minha a minha leitura, tá? Não é não é uma não é uma informação oficial, mas eu entendi que que uma vez que a gente consiga chegar o cataleu a um nível sustentável, a gente consegue levar os meninos para produto também. Mas enfim, como o domínio é nosso, é importante sim a gente tá de olho aí no que tá acontecendo, por mais que de repente a gente não vai executar algo que vier de lá, mas é importante a gente tá por dentro. E outro ponto, eu vou puxar eh eh uma agenda pra gente conversar com o pessoal de components, eh, com relação às as os as nossas entregas recentes, uma passagem de conhecimento rápida com eles e a gente dá uma visão também de próximas entregas, que é uma dor que eles têm reportado lá, que em alguns momentos eles recebem chamados de algo que eles ainda não tinham contexto, né? Então, vale essa agenda aí pra gente ir fazendo o repasse para eles. Beleza, fechamos então galera, bom almoço para todos e bom trabalho.

**Natan Rodrigues De Oliveira:** Ol, pessoal,

**Guilherme Malinski:** Valeu, galera. Bom.

**Renata Dias Batista:** Gente,

**Henrique Luiz Sousa:** Valeu,

**Renato Filippelli:** Yeah. M.

  
  

### **A transcrição foi encerrada após 00:32:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
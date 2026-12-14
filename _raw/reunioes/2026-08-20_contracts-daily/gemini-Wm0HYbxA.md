# **ð Observações**  

 ago. 20, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?usp=drive_web&tab=t.4vsiyac6rxh5) 

  
  

### **Resumo**

Equipe debateu otimizações de custos, performance de testes e definiu cronograma estratégico para assinaturas digitais.  
  
**Ajustes técnicos e orquestração**  
O volume elevado de solicitações visa reduzir gastos com infraestrutura. Ajustes no orquestrador foram concluídos, mas ainda exigem validação completa em ambiente de teste.  
  
**Desempenho e rollout sistêmico**  
O lançamento para consignado atingiu 50 por cento de cobertura sem afetar métricas de conversão. Testes de integração foram ajustados para eliminar falhas por concorrência.  
  
**Estratégia de assinatura digital**  
Foi decidido aguardar até a próxima semana para implementar a assinatura em tela. O grupo evitou soluções improvisadas que causariam retrabalho em sistemas legados.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Criar ticket performance: Mapear o gargalo de performance dos testes de integração no quadro de tarefas através de um novo ticket.
  - \[Renata Dias Batista\] Revisar documentação assinatura: Enviar o guia sobre assinatura em tela para Natan e Henrique revisarem o conteúdo.
  - \[Maicon Barbosa Fiuza\] Compartilhar plano implementação: Enviar no canal do time o plano para substituição do SKSP por Kafka para revisão coletiva.
  - \[Henrique Luiz Sousa\] Agendar reunião Ingrid: Marcar um horário com Ingrid Rodriguez para alinhar contextos sobre o banquinho e o desacoplamento.
  - \[Natan Rodrigues De Oliveira\] Ativar flag asset: Ligar a flag no Flagmit para monitorar a implementação da parte do ativo.
  - \[Natan Rodrigues De Oliveira\] Validar tooltip jornada: Confirmar com Érica a existência do texto do tooltip na jornada de auto equity.
  - \[Natan Rodrigues De Oliveira\] Ajustar tooltip jornada: Levantar a provocação sobre o ajuste do tooltip com Renan.

  
  

### **Detalhes**

  - **Atualizações de Cloud e Pull Requests**: Renato Filippelli menciona um alto volume de Pull Requests abertos no ambiente de cloud, visando otimizar custos que estavam estourando frequentemente, elevando o gasto significativo com a ferramenta ([00:01:37](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.8w226v8833d7)).
  - **Testes de Fluxo e Investigação de Erros**: Renata Dias Batista relata dificuldades em validar um fluxo de teste, encontrando comportamentos inconsistentes em variáveis e eventos, o que gera a necessidade de comparar exemplos funcionais com os problemáticos. Natan Rodrigues De Oliveira observa que o problema pode estar relacionado à sequência de processamento de eventos, do estado pendente para concluído, e Renata planeja documentar todos os problemas encontrados para facilitar a resolução ([00:03:24](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.3c3szwkjenst)).
  - **Ajustes no Orquestrador e Download de Contratos**: Renato Filippelli informa que os ajustes no backend para os novos passos do orquestrador foram concluídos e mesclados, embora o fluxo completo ainda não tenha sido validado em ambiente de staging. Renato destaca que identificou um problema na funcionalidade de download de contratos, onde apenas o documento assinado estava disponível, sendo necessária a correção para disponibilizar também o original ([00:05:47](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.r35vao1hi5sb)).
  - **Desempenho de Testes de Integração**: Renato Filippelli aponta gargalos de performance nos testes de integração, que ocasionalmente falham devido à concorrência, e informa que criará um ticket para monitorar essa questão. Renato confirma que desativou os testes que rodavam durante o deploy em produção, mantendo-os restritos aos Pull Requests para evitar impactos desnecessários ([00:07:31](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.z4ueq5qz9hs4)).
  - **Investigações no Frontend e Backend**: Renata Dias Batista está corrigindo problemas no frontend e backend, onde o bloqueio de um passo antigo causava falhas devido à concorrência de eventos. Natan Rodrigues De Oliveira coloca-se à disposição para auxiliar na investigação, caso necessário ([00:08:45](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.298kzly6nt44)).
  - **Plano de Implementação do Spike e Alinhamento com o Banquinho**: Maicon Barbosa Fiuza apresenta um plano para substituir o SQS pelo Kafka, denominado Spike, e solicita auxílio para contatar a equipe do "banquinho" para validação técnica. Henrique Luiz Sousa informa que já obteve a orientação de falar com Ingrid Rodriguez para alinhar o desacoplamento e o suporte necessário, ficando acordado o agendamento de uma reunião para fornecer contexto à equipe ([00:09:52](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.dn8jbip8ygjn)).
  - **Atualização de Flags e Refinamento**: Maicon Barbosa Fiuza confirma que as revisões da parte de ativos foram concluídas e implantadas com uma flag ativa, sendo necessário solicitar que Natan Rodrigues De Oliveira habilite a flag no Flagmit para acompanhamento. Os participantes concordam em realizar uma reunião rápida de refinamento para discutir o plano de publicação de eventos que desbloqueiam os contratos ([00:10:55](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.ci9tyl5xgadi)).
  - **Rollout de Consignado e Monitoramento**: Natan Rodrigues De Oliveira reporta que o rollout para consignado está em 50% e não apresentou impacto negativo nas métricas de conversão ou originação ([00:12:05](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.bo969knk80yw)). A estratégia definida é atingir 100% de rollout ainda hoje à tarde para identificar possíveis bugs prontamente ([00:12:57](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.l12e2rc9epn4)).
  - **Validação de Componente e Tooltip**: Natan Rodrigues De Oliveira levanta uma questão sobre um texto em um tooltip na jornada de Auto Equity que está incorreto ou ausente no Figma, sugerindo a necessidade de confirmar com Érica e validar com Renan ou Edu. Maicon Barbosa Fiuza menciona que esse código pode já existir no CJ web e se compromete a ajudar na verificação ([00:12:57](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.l12e2rc9epn4)) ([00:16:04](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.h3cfnqq39psj)).
  - **Sincronização com Data Prev**: Henrique Luiz Sousa questiona sobre o congelamento de dados da Data Prev e possíveis impactos operacionais. Natan Rodrigues De Oliveira esclarece que a acumulação ocorre no sistema do "banquinho" antes da averbação e não afeta o fluxo de assinatura, com o retorno do serviço programado para o próximo domingo ([00:14:12](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.pamq5mad9me9)).
  - **Estratégia de Assinatura em Tela**: Henrique Luiz Sousa propõe a implementação da assinatura em tela para melhorar a conversão da esteira de Auto Equity, questionando a possibilidade de desacoplar essa entrega dos ajustes de edição de propostas do orquestrador ([00:17:58](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.fws4xiq9jp9x)) ([00:21:39](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.ahk1qiywno86)). Renato Filippelli explica que a implementação depende dos passos do orquestrador e que, atualmente, não há flexibilidade para antecipar essa funcionalidade sem riscos ou retrabalho no componente legado ou microfrontend ([00:19:25](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.ze6sl8igztx0)) ([00:21:39](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.ahk1qiywno86)). O grupo concorda em aguardar até a próxima semana, concluindo que a entrega planejada é mais eficiente do que tentar antecipar com soluções improvisadas ([00:22:47](https://docs.google.com/document/d/1yJdPiOFDdHUQVD44em1MdFvA6lgWpcY1mJjWm0HYbxA/edit?ouid=108913238464406425154#heading=h.c3pwd5ehdfsn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SgKrsRlMoSVkLKxu4SdrDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 20, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:37**

  

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia.

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** Belezinha. E aí, Natan? Bom

**Natan Rodrigues De Oliveira:** E aí, gente,

**Maicon Barbosa Fiuza:** dia.

**Natan Rodrigues De Oliveira:** bom dia. Tão bem

**Maicon Barbosa Fiuza:** Deu certo, mano. E

**Natan Rodrigues De Oliveira:** certinho?

**Maicon Barbosa Fiuza:** você?

**Natan Rodrigues De Oliveira:** vendo algumas coisinhas aqui de melhorias, tal, mas isso de boa. E Renato, tu tá uma máquina de abrir PR,

**Renato Filippelli:** Cara, eu tô,

**Natan Rodrigues De Oliveira:** hein?

**Renato Filippelli:** não sei se tá fazendo sentido, mas tem uns 20 trades abertos aqui no cloud.

**Natan Rodrigues De Oliveira:** Caraca.

**Maicon Barbosa Fiuza:** fazendo valer o custo do Call.

**Renato Filippelli:** Ah, eu tenho o prem, né? Eu eu pedi faz um tempo já,

**Maicon Barbosa Fiuza:** Ah, sim.

**Renato Filippelli:** porque tava estourando a cada 2 horas

**Maicon Barbosa Fiuza:** Caraca.

**Natan Rodrigues De Oliveira:** No,

**Renato Filippelli:** de R$ 100 ou $, não, acho que é R$ 100. Foi para 600. Mas é isso.

  
  

### **00:03:24**

  

**Natan Rodrigues De Oliveira:** é, tem que fazer valer a pena. Ei, re, você conseguiu testar ontem? Deu

**Renata Dias Batista:** Eh, bom dia. Não, não deu certo não.

**Natan Rodrigues De Oliveira:** certo.

**Renata Dias Batista:** Testei,

**Maicon Barbosa Fiuza:** Ja.

**Renata Dias Batista:** mas não deu não. Aí eu tô aqui testando outra coisa aqui para ver agora que que é que pode ser.

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** Tristeza.

**Renata Dias Batista:** Mas é uma variável mesmo. Aí eu tô falando com ele aqui, ó. Tem uns exemplos que deram certo, uns exemplos que não deram certo. Já pedi para comparar e tal, não achou não. Mas aí eu vou fazer a mesma chamada pelo postado para poder ver se se dá algum

**Natan Rodrigues De Oliveira:** Entendi.

**Renata Dias Batista:** problema.

**Natan Rodrigues De Oliveira:** Pior que é aquilo, né? Você manda um evento com pending, ele vai ser processado, vai dar completed e o outro já vai ser mandado, né?

**Renata Dias Batista:** Hum.

**Natan Rodrigues De Oliveira:** Porque tem uma cadeiraita ali.

**Renata Dias Batista:** É, tá estranho, mas eu nem conversei com o Renato depois, não.

  
  

### **00:04:33**

  

**Renata Dias Batista:** Tô deixando para resolver o negócio aqui agora. Aí já manda aquele textão, sabe? Texto problema um, problema dois, problema 50, já que eh eu ficar mais fácil, acho. Parelho uma vez só. Pareilho por três dias, talvez, mas é uma vez só.

**Renato Filippelli:** Так.

**Natan Rodrigues De Oliveira:** Ou será que a Érica vai entrar?

**Maicon Barbosa Fiuza:** Acho que o dela tá como conflito de agenda aqui, mano.

**Natan Rodrigues De Oliveira:** Tá como? O quê? Perdão.

**Maicon Barbosa Fiuza:** Conflito de agenda. Tá com

**Natan Rodrigues De Oliveira:** Eh, ah,

**Maicon Barbosa Fiuza:** aqui.

**Natan Rodrigues De Oliveira:** depois eu falo com ela então no no privado.

**Guilherme Malinski:** E aí, galera? Bom dia,

**Maicon Barbosa Fiuza:** E aí, Gu?

**Natan Rodrigues De Oliveira:** Bom dia.

**Henrique Luiz Sousa:** E aí, gente?

**Renata Dias Batista:** Bom dia,

**Henrique Luiz Sousa:** Bom dia,

**Renata Dias Batista:** No.

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom

**Maicon Barbosa Fiuza:** Ja.

**Natan Rodrigues De Oliveira:** dia. Bora lá.

  
  

### **00:05:47**

  

**Natan Rodrigues De Oliveira:** Vou compartilhar aqui. Beleza, Renato. Tem alguns cards aqui contigo? Quer comentar?

**Renato Filippelli:** deixa eu ver por onde eu começo. Bom, a parte ali do novo novos steps do orquestrador

**Natan Rodrigues De Oliveira:** Угуm.

**Renato Filippelli:** de de contractando com a R. Na parte do backend, a gente chegou só na até a criação do contrato e solicitação de assinatura. Eh, já tá desenvolvido e já tá mergeado, tá, esses ajustes, mas em stage a gente ainda não conseguiu validar o fluxo inteiro. Ah, eu puxei uma atividade do backoffice que é possibilitar o download de do contrato gerado original e assinado. Eu acho que foi tudo para Prod.

**Natan Rodrigues De Oliveira:** Ка.

**Renato Filippelli:** Só para você dar uma olhada se tá funcionando. Qualquer ideia, né? A gente tem a aba ali de busca de propostas pela Lapinha a aba contratos,

**Natan Rodrigues De Oliveira:** Угуm.

**Renato Filippelli:** só que tava ontem tava com um problema e eu fiz um fix e e depois eu fui ver que na hora de baixar o o documento, ele só disponibilizava o assinado e não o original. A ideia os dois, tá?

  
  

### **00:07:31**

  

**Renato Filippelli:** E eu tô fazendo, não tá em tesque, mas eu tô mexendo em algumas permissões ali de BSP contract em parte de Gitubs. Eu vou até abrir um card, um ticket aí por conta da performance do integration test que pode ser um gargalo já existente, né?

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Eu vou tentar ver oportunidades que a gente tem.

**Natan Rodrigues De Oliveira:** Ele é mesmo, demora

**Renato Filippelli:** Eu peguei um cenário que por concorrência às vezes dá, às vezes não,

**Natan Rodrigues De Oliveira:** bastante.

**Renato Filippelli:** que ele falha o integration test. Acabei subindo uma PR que meio que corrigi isso, mas pode fazer o integration test demorar um pouco mais, mas eu vou criar um ticket para deixar mapeado aí no board.

**Natan Rodrigues De Oliveira:** É, eu vi eh com aquela nossa com aquela nossa nova esteira, a gente tá rodando testes para fazer deploy em produção, né?

**Renato Filippelli:** Desativei isso. Isso agora só tá em

**Natan Rodrigues De Oliveira:** Por tá menos

**Renato Filippelli:** PR.

**Natan Rodrigues De Oliveira:** mal. Fechou. Valeu demais pelas melhores aí, tá? Eh, Renata, manda aí, R.

**Renata Dias Batista:** Eh, então eu duas coisas que eu tô testando, que é o front e o back end.

  
  

### **00:08:45**

  

**Renata Dias Batista:** Eh, na questão do front, eu fiz algumas alterações ontem, umas correções. É, e aí eu conversando com o Renato, ele falou para criar uma future flag ali pra gente poder é já subir o pé porque ele tá ficando muito longo. tem, né, algumas coisas dizendo para corrigir e tudo mais. Eh, então eu fiz isso pra gente poder testar em já subir, meiar sem quebrar nada. E no backend, eh, eu tava achando que tava quebrando as chamadas porque tavam indo dois eventos ao mesmo tempo. E aí quando eu bloqueava o evento, o step, né, aliás, o step antigo, ele quebrava. Então eu achei que, tipo assim, talvez tava gerando alguma coisa nesse step que o step novo não tá gerando, não tá fazendo, mas eu ainda não consegui chegar numa numa resposta bem assim se é isso que tá acontecendo, o que é que tá faltando de um pro outro. Mas aí então eu sigo com as duas investigações.

**Natan Rodrigues De Oliveira:** Fechou. Eh, se precisar de ajuda, pode dar um toque, tá? Agora tô um pouco mais mais livre, aí eu consigo realmente sentar num s e tal. Beleza,

  
  

### **00:09:52**

  

**Renata Dias Batista:** Beleza.

**Natan Rodrigues De Oliveira:** Mich? Manda aí, meu mano.

**Maicon Barbosa Fiuza:** Boa, boa, boa. Tem esse que tá em code preview, né, que é o do Spike. Eu gerei lá o que eu tinha comentado, que é meio que o plano ali de inerce, né, da gente trocar ali o SKSP do Cafkaa. Eu vou mandar no nosso canal também pra gente dar uma revisada. Aí depois eu pedir um help do Henrique ou do Gu para ver com quem do banquinho a gente consegue falar agora. Que eu acho que no outro lá que a gente fez, a gente conseguiu falar com o Ivan, né? Mas o Ivan acabou saindo. Aí ele direcionou lá pro time dar uma revisada antes da gente conseguir começar a implementar,

**Henrique Luiz Sousa:** Boa. Tem essa resposta já.

**Maicon Barbosa Fiuza:** né?

**Henrique Luiz Sousa:** Falei com o Rodrigo ontem, eh, para ele direcionou pra gente falar com a Ingrid Rodriguez. Aí, pelo que eu entendi, ela responde tanto pelo banquinho quanto por service. Já fazer esses alinhamentos e e falar daquela questão ali de desacoplar também, né?

  
  

### **00:10:55**

  

**Maicon Barbosa Fiuza:** Boa. Aí tem o de baixo ali.

**Henrique Luiz Sousa:** Aí não ia ia falar para você

**Maicon Barbosa Fiuza:** Ah, perdão, Henrique, para te falar.

**Henrique Luiz Sousa:** para para marcar uma agenda, tá? Pra gente conversar lá com eles e já dar um contexto para ela e aí ela vê quem ela pode, quem ela consegue adicionar lá do time também para para apoiar. Boa.

**Maicon Barbosa Fiuza:** Boa, boa. Aí eu consegui lá os reviews no banquinho finalmente. Aí consegui subir agora de manhã o que faltava lá da parte do asset, né? Eu deixei com a flag ligada inicialmente. Eu tô acompanhando aqui, tá funcionando normalmente. Aí à tarde vou pedir um relzito ali para Natã para ligar a flag no Flagmit lá para mim dar uma acompanhada aí nesse cara.

**Natan Rodrigues De Oliveira:** Fechou. Beleza. Mais algum ponto, Mike?

**Maicon Barbosa Fiuza:** Não é isso.

**Natan Rodrigues De Oliveira:** Ah, eh, aproveitando que tu falou aqui sobre plano de implementação. Você quer usar a agenda de hoje de refinamento pra gente discutir ou

  
  

### **00:12:05**

  

**Maicon Barbosa Fiuza:** Pode ser, mano. Mas é é realmente bem bem rapidinhozinho,

**Natan Rodrigues De Oliveira:** não?

**Maicon Barbosa Fiuza:** tá ligado? Seria coisa de 10 minutos. Eu acho que talvez seja mais fácil mandar a gente ler ali qualquer coisa, porque é meio que a ideia que a gente você tinha dado já sabe de reaproveitar aquele evento que a gente já

**Natan Rodrigues De Oliveira:** Perfetto.

**Maicon Barbosa Fiuza:** tem para publicar os dois ali que destravam o contrato, né, que é o Active e o Finish, e ter um novo ali pros outros dois,

**Natan Rodrigues De Oliveira:** Uhum.

**Maicon Barbosa Fiuza:** lá. Так.

**Natan Rodrigues De Oliveira:** Tranquilo. De boa. Agora eu eh tô acompanhando o Hollout. Hoje liguei a flag ali para consignado, né, em 50%. Eh, ontem a gente, eu liguei para 10% no período da manhã, 25% no período da tarde. Perguntei hoje pro João como é que tá as métricas ali de conversão, originação, por aí vai. Não tivemos impacto, tá?

  
  

### **00:12:57**

  

**Natan Rodrigues De Oliveira:** Eh, então beleza. Eu subi hoje para 50%, depois do almoço, se não der nada, se ninguém me apitar aqui, eu vou colocar 100%, tá? hoje à tarde, eh, porque eu queria, se tiver algum problema, se tiver algum bug, eu queria captar o quanto antes, tá? E aí a gente a gente já deixa 100% hoje, pelo menos nessa tarde. A gente pode desligar ali e tal para passar essa noite, mas aí eu acho que já dá para ligar 100%, tá? Não temos problemas. Eh, beleza. Isso do da assinatura em tela. Esse cara aqui eu abri porque o Edu comentou sobre um texto que tá errado ali na nossa experiência do componente. Tem um tool tip na jornada de auto equity que tá específico eh de consignado. Só que assim que eu arrastei esse card para du eh eu vi ali no nosso Figma que a gente não tem esse toip para auto equity. E aí, pensando melhor, foram foi o time de R que fez essa implementação. Então, não sei se a gente pegaria, tá? Aí eu vou confirmar ali com a Érica se a gente tem esse texto, tal, e levantar essa provocação na tradu e o Renan, tá?

  
  

### **00:14:12**

  

**Natan Rodrigues De Oliveira:** Eu não sei se é pra gente fazer esse fix, mas podem comentar

**Renata Dias Batista:** Yeah.

**Natan Rodrigues De Oliveira:** aí,

**Henrique Luiz Sousa:** Eh, eu ia voltar um pouquinho ali no benefícios. Eh,

**Natan Rodrigues De Oliveira:** tá?

**Henrique Luiz Sousa:** eu vi que tava rolando uma tradezing da data prév, né? Eh, a gente, eu, eu só fiquei na dúvida com relação ao freezing se tá passando lead suficiente, como que tá o volume ou está passando realmente,

**Natan Rodrigues De Oliveira:** Tá, tá assim, tá? O o freezing acontece no banquinho é um pouco antes da verbação. Então os clientes assinam normalmente

**Henrique Luiz Sousa:** tá? Tá bom. Ah, então eles chegam até a assinatura e aí é é o final lá na comunicação com a data prévia que tá tá com esse freezing.

**Renato Filippelli:** Что?

**Henrique Luiz Sousa:** E a gente tá acumulando aqui e depois vai ter que fazer a

**Natan Rodrigues De Oliveira:** Isso.

**Henrique Luiz Sousa:** sincronização

**Natan Rodrigues De Oliveira:** Eh, eh, mas esse, mas essa acumulação acontece lá no banquinho, tá, Henrique?

**Henrique Luiz Sousa:** no banquinho,

**Natan Rodrigues De Oliveira:** Não,

**Henrique Luiz Sousa:** tá?

**Natan Rodrigues De Oliveira:** não é aqui não.

  
  

### **00:15:11**

  

**Henrique Luiz Sousa:** Tá bom.

**Natan Rodrigues De Oliveira:** A gente dá tudo OK,

**Henrique Luiz Sousa:** Ah, beleza.

**Natan Rodrigues De Oliveira:** tudo certinho, tá?

**Henrique Luiz Sousa:** Boa. Então, eh, eu vi que a a o retorno do freezing tá programado para domingo. Eh, nesse caso,

**Natan Rodrigues De Oliveira:** Isso.

**Henrique Luiz Sousa:** a gente não tem nenhum impacto, né?

**Natan Rodrigues De Oliveira:** Eu entendo que não. Tá

**Henrique Luiz Sousa:** Boa. Beleza.

**Natan Rodrigues De Oliveira:** beleza. Fechou.

**Henrique Luiz Sousa:** Maravilha.

**Natan Rodrigues De Oliveira:** Aí, gente, só sobre esse card aqui.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Vocês têm o mesmo entendimento que eu?

**Maicon Barbosa Fiuza:** Cara, eu tenho uma informaçãozinha desse cara aí que eu tinha perguntado um tempo atrás para Érica, ela comentou que realmente tinha sido o pessoal já tinha implementado. Eu acho que eles já implementaram eles só não trouxeram para o nosso, acho que é o CJ web lá, né? Aí meio que já tem esse código. Eu tenho uma trad aqui que até o Eduard C tinha comentado que eles já tinham feito, só não tinha passado lá pro atualizado o nosso rap lá.

  
  

### **00:16:04**

  

**Maicon Barbosa Fiuza:** Então eu posso te marcar lá também para dar uma olhada,

**Natan Rodrigues De Oliveira:** Não. Então, ô, ô, Michael,

**Maicon Barbosa Fiuza:** mano.

**Natan Rodrigues De Oliveira:** mas isso aí, esse problema que deu ontem, ele é relativo ao componente e não ao widget,

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** entendeu? Então, a acho que deve ter ficado algum textinho, né, que que ficou desse toip e aí eles querem esse ajuste. Mas aí eu só tô com dúvida se é a gente,

**Maicon Barbosa Fiuza:** Угу.

**Natan Rodrigues De Oliveira:** porque a gente não tem nenhum texto, né? A gente não tem nem essa jornada eh documentada lá no Figma. Então, como é que eu faria essa esse ajuste? Beleza, eu acho que eu posso levantar ali com a Érica, então, eh, como é que tá, se ela sabe, se tem algum Figma com esse texto. E aí eu levanto essa provocação lá pro Renan. Eu acho que o Renan, que é o o El ou não é outra pessoa.

**Renato Filippelli:** De quê?

**Natan Rodrigues De Oliveira:** E R.

**Renato Filippelli:** Não sei. Acho que é outra pessoa.

  
  

### **00:17:03**

  

**Renato Filippelli:** É uma pessoa nova, não tenho certeza.

**Natan Rodrigues De Oliveira:** Tranquilo, eu posso falar.

**Renato Filippelli:** Mas manda na trad lá. Eu acho que o direciona podu,

**Natan Rodrigues De Oliveira:** Feix.

**Renato Filippelli:** ele que tá meio que puxando.

**Natan Rodrigues De Oliveira:** Ah, é verdade. O Edu

**Renato Filippelli:** Mas assim, na prática a gente vai precisar fazer,

**Natan Rodrigues De Oliveira:** é

**Renato Filippelli:** talvez cortar o caminho é a gente fazer mesmo. Mas acho que isso seria mais direto. A gente não tem o texto precisaria do texto, né?

**Natan Rodrigues De Oliveira:** fechou. Eu levanto lá então. Beleza, gente. De board. É isso, tá? Não tem mais nada. Algum comentário, algum ponto? Partiu o almoço, então.

**Henrique Luiz Sousa:** Ah, ah, eu tenho, eu tenho, eu tenho. Desculpa, gente.

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** Só para atrasar o almoço. Sacanagem. Eh, tava conversando com o Ronaldo e essa a senatora em tela, né?

  
  

### **00:17:58**

  

**Henrique Luiz Sousa:** Yeah. a gente eh o assunto era relacionado a melhorar a conversão, né, na esteira nova de alto e ele trouxe ali ah alguns clientes que que acabam ficando perdidos, né, na na no momento em que chega ali na na assinatura de contrato. E ele tava comentando ali, pô, acho que a assinatura em tela pode ser um um fator positivo aí pra gente melhorar essa a conversão. E aí eu queria, acho que os mais envolvidos é a Renata e o Renato, né? São, mas fica aberto para todo mundo, eh, entender com vocês se a gente consegue desacoplar, né, da entrega que o pessoal de orquestração tá fazendo agora, porque, pelo que eu entendi, a nossa entrega de assinatura em tela tá dependente da edição de proposta que eles estão fazendo lá agora. Eh, pelo que o Renan falou, vai ficar, isso ficaria pronto mais paraa semana que vem. E só que nós não dependemos especificamente disso, né? Aí não sei se eh me corrijam se eu estiver errado, mas o que a gente precisa agora para assinar em tela é que o orquestrador já gere o step do nosso da nossa tela de assinatura, certo? É o gato que o Natan fez em benefícios.

  
  

### **00:19:25**

  

**Henrique Luiz Sousa:** É, eu não sei. Eu eu eu acho eu, pelo que eu entendo, a gente precisa da da step da assinatura em tela para o nosso componente aparecer. Aí passo a palavra para vocês,

**Renata Dias Batista:** Aí eu vou repetir.

**Henrique Luiz Sousa:** Renatos.

**Renato Filippelli:** só vai acontecer ali no quando o time finalizar mesmo a edição de proposta.

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** step em específico só vai acontecer junto com a edição de proposta se não dá para antecipar, a não ser que a gente mexa no microfrontend atual e habilite ele ter a assinatura em tela. Sei se falei besteira, me corrigindo, pessoal.

**Henrique Luiz Sousa:** Renata, você ia falar algo.

**Renato Filippelli:** Eu falei em cima da renda.

**Renata Dias Batista:** Eh, eu ia falar que eu só ia repetir, aí ele ia falar dos steps, mas aí não deu. Mas eu acho que é assim,

**Renato Filippelli:** Perdão.

**Renata Dias Batista:** só se a gente trocar o gatilho ali por algum outro mecanismo que não seja eh, né, esse step específico, talvez algum que já aconteça, alguma coisa assim, mas vai ser só pativo mesmo, né? Então, sei lá, se cada BU vai ter, vai implementar seus passos, todo mundo vai implementar esse mesmo passo que é o da tela, sabe?

  
  

### **00:20:42**

  

**Renata Dias Batista:** vai ser um comum para todo mundo, mas eu tenho aqui uma documentação que eu ainda não finalizei, então já já mexi nela várias vezes. O até fiz isso, é que eu já, eu mesmo já tava me confundindo e aí então eu coloquei lá na, na documentação três coisas, três tipos de de assinatura. tem antiga, nova que o Natane fez mais ou menos e a minha. Então, eh, eu vou dar uma uma passada ali no link pro Natan, dar uma olhadinha se eu falei alguma besteira ali na parte dele, mas aí eu acho que vai ter vai ser um guia ali para pra gente ter as opções, sabe, que que as pessoas vão ter para poder usar assinatura em tela.

**Henrique Luiz Sousa:** Tá. Compartilha comigo, por favor,

**Renata Dias Batista:** Aí eu é,

**Henrique Luiz Sousa:** esse esse documento também. Eu queria dar uma

**Renata Dias Batista:** tá, eu vou vou deixar lá,

**Henrique Luiz Sousa:** lida.

**Renata Dias Batista:** mas assim, pode ser que esteja, né, para corrigir alguma coisa, mas a a ideia é a mesma.

**Henrique Luiz Sousa:** Uhum. Boa. Eh, aí, ô, ô, Renato, eu não não ficou claro para mim ainda por que a gente precisa de dar edição de proposta para isso, cara.

  
  

### **00:21:39**

  

**Henrique Luiz Sousa:** Isso deveria ser uma coisa separada.

**Renato Filippelli:** A gente Tem três três demandas falando no mesmo tema ao mesmo tempo. O problema é que a gente não conseguiu quebrar essas atividades.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** A gente precisa no orquestrador ter as as os steps eh tirar de contras e levar pro pro orquestrador, certo?

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** Essa é uma necessidade. Para fazer isso, tem eh a parte de de edição de propostas

**Henrique Luiz Sousa:** Certo.

**Renato Filippelli:** também, que é o novo step no orquestrador. O orquestrador ele não é não está tão flexível em steps, é mudança de workflows, sabe?

**Henrique Luiz Sousa:** Mhm.

**Renato Filippelli:** Então o o eu acho que o grande problema é ter mais de uma versão em curto período de tempo. Então a nossa ideia é fazer o passo do dos steps do orquestrador de uma vez só.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** E para isso a gente precisa que a revisão de revisão de proposta, tá? Na edição, revisão de proposta seja no ar.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** falando de de steps do orquestrador, seria isso. Agora, se a gente quer antecipar a assinatura em tela hoje do fluxo atual,

  
  

### **00:22:47**

  

**Henrique Luiz Sousa:** Так.

**Renato Filippelli:** eh, eu entendo que a gente tem que modificar ali o CJ web para ou chamar o Iget direto, contemplando a forma antiga de se gerar contrato, né, onde BSP contrast que vai passando paraa frente os steps ou alterar o microfrontend

**Henrique Luiz Sousa:** Угу.

**Renato Filippelli:** legado para chamar assinatura em tela. Acho que seriam essas duas abordagens.

**Henrique Luiz Sousa:** Entendi.

**Renato Filippelli:** Agora o tempo disso eh ter que avaliar se faz sentido talvez a gente ter esse esforço versus que a gente tá

**Henrique Luiz Sousa:** Ou espera até semana que vem, né?

**Renato Filippelli:** é essa parte as eh que eu comentei no final

**Henrique Luiz Sousa:** Boa. Tá, entendi. Entendi.

**Renato Filippelli:** de outro era o CJ web do AutoCT para chamar o edit versus o outro era o nosso componente legado para chamar a assinatura em tela.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** Eu não tenho tanto contexto técnico de como se seria muito complexo ou não, tá? Então,

**Henrique Luiz Sousa:** Так.

**Renato Filippelli:** mas eu vejo que seriam essas opções se a gente quiser apartar a assinatura de em tela em específico. Aí eu peço ajuda aos universitários. Eu falei alguma besteira.

  
  

### **00:24:08**

  

**Henrique Luiz Sousa:** Beleza, entendi. Hum.

**Renato Filippelli:** assim, lá no Auto a gente tá tentando, cara, de alguma forma fazer virar a curva desse de de conversão, né? Então, a gente tá tirando para todos os lados mesmo, tá? Então,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** acho que a provocação do Ronaldo era mais a gente tentar de alguma forma testar isso,

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** né, quanto antes,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** mas não vejo o problema se a gente sinalizar, se tudo bem,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** a gente segurar até semana que vem,

**Henrique Luiz Sousa:** Sim. É.

**Renato Filippelli:** sabe?

**Henrique Luiz Sousa:** E a minha provocação é é relacionada a eh a se a gente consegue desacoplar isso e já entregar algum valor antes, né? Mas entendi, entendi, entendi os pontos aí. Talvez talvez não, não traga um ganho esperado, né? A gente entregar, sei lá, na quarta-feira com uma gambiarrinha, não sei se vai ter tanto valor quanto entregar na sexta, né? Não. Beleza, gente, agora sim podemos ir almoçar. Valeu, pessoal. Bom dia para bom almoço para todos e bom trabalho e boa tarde.

**Guilherme Malinski:** Valeu, galera.

**Natan Rodrigues De Oliveira:** Valeu,

**Renato Filippelli:** Valeu,

**Natan Rodrigues De Oliveira:** gente.

**Renata Dias Batista:** Olha aí.

**Natan Rodrigues De Oliveira:** Até mais.

**Maicon Barbosa Fiuza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:25:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
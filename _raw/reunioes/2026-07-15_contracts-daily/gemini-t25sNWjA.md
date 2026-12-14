# **ð Observações**  

 jul. 15, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MTVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?usp=drive_web&tab=t.e1ax8fiv3sx7) 

  
  

### **Resumo**

A reunião abordou correções técnicas, status de contratos e alinhamento de responsabilidades entre as equipes envolvidas.  
  
**Desafios técnicos e integrações**  
Dispositivos de áudio e vídeo apresentaram instabilidade na detecção. O mapeamento do evento de assinatura foi incluído para viabilizar os testes.  
  
**Gestão de contratos pendentes**  
O épico de contratos de outros segmentos foi encerrado após confirmação de débitos resolvidos. Falhas no carregamento de contratos derivam da vinculação da Cédula de Crédito Bancário mãe.  
  
**Definições de governança operacional**  
A documentação da fase de exploração foi finalizada com sucesso. Houve decisão para intervir no alinhamento de responsabilidades sobre o fluxo de ingresso de novos contratos.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Adicionar evento Adsigner: Mapear o evento Adsigner no ambiente de sandbox para viabilizar testes.
  - \[Guilherme Malinski\] Transferir épico: Transferir a responsabilidade do épico sobre débitos para a Dani.
  - \[Guilherme Malinski\] Consultar Tati: Verificar com a Tati o design e o momento da implementação da tela de visualizador de lap.
  - \[Guilherme Malinski\] Responder thread: Responder a thread sobre o onboarding de contratos para esclarecer a responsabilidade da tarefa com o Anderson.
  - \[Guilherme Malinski\] Consultar Felipe: Questionar o Felipe sobre o uso de garantia interna no modelo de reestruturação para evitar problemas no radar.

  
  

### **Detalhes**

  - **Configuração de Hardware e Áudio**: Maicon Barbosa Fiuza relata desafios técnicos com o microfone e a câmera, que frequentemente perdem a configuração após o uso de plataformas de reunião como o Zoom. Renato Filippelli sugere ajustar as configurações no sistema operacional ou verificar o uso de hubs de conexão para resolver a instabilidade na detecção dos dispositivos ([00:02:28](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.3mumhaxss2ye)).
  - **Conclusão de Contratos de Outros Segmentos**: Renata Dias Batista inicia a discussão sobre o encerramento de um card referente a contratos de outros segmentos. Guilherme Malinski confirma que, após verificar com o time de BSP, a questão dos débitos está resolvida e o épico pode ser encerrado, embora permaneça pendente uma confirmação com Felipe sobre a reutilização de gravames da CCB mãe ([00:06:41](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.7jpmdet6ipoz)).
  - **Status do Visualizador de LAP**: Guilherme Malinski informa que este item permanece bloqueado devido à falta de definição sobre o design da tela no visualizador de LAP. É necessário consultar Tati para decidir se o item continuará no board do Q3 ou se será removido, visto que a estrutura final das telas ainda é incerta ([00:07:46](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.bmd27on6lb7r)).
  - **Mapeamento de Eventos de Assinatura Automática**: Maicon Barbosa Fiuza relata um problema com o evento "Adsigner" em ambiente de staging, que não aparecia para mapeamento como ocorre na versão V1 ([00:08:24](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.13akevg8dyts)). Renato Filippelli ajuda a verificar no console a existência do evento e decide incluir o mapeamento do "Adsigner" para possibilitar os testes, corrigindo o fluxo de integração ([00:09:28](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.1gonva7dgp1y)).
  - **Finalização de Spike e Planejamento**: Renata Dias Batista anuncia a conclusão da tarefa de Spike, com a documentação devidamente registrada no Confluence ([00:10:32](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.amsgysykvp4q)). O trabalho para a próxima fase está sendo planejado, com uma estimativa de desenvolvimento de, no máximo, duas semanas ([00:11:34](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.ustpgprp8cch)).
  - **Correção de Erros de Subida em Servicing**: Guilherme Malinski discute a resolução de falhas no carregamento de contratos em "servicing", que impediam clientes de solicitar produtos como o "top-up". Samuel e Anderson identificaram a causa raiz relacionada ao vínculo da CCB mãe e estão trabalhando em conjunto para solucionar o problema de onboarding ([00:12:46](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.z93nhklsqghf)).
  - **Definição de Responsabilidade sobre Onboarding de CCB**: Henrique Luiz Sousa e Guilherme Malinski abordam a falta de clareza sobre qual equipe é responsável pelo fluxo de onboarding dos contratos de CCB mãe, o que gerou bloqueios para Samuel. Guilherme Malinski se compromete a intervir na comunicação para alinhar as responsabilidades entre os times envolvidos, incluindo o time de cartões ([00:14:55](https://docs.google.com/document/d/14vaXsYO9DiCtcHdljG4_ZcbzAJLob0mUGoct25sNWjA/edit?ouid=108913238464406425154#heading=h.1jvcryisyvab)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=T0FJv7gb3_nUDSDfJ1wCDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 15, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:02:28**

  

**Maicon Barbosa Fiuza:** E aí, Renato? Boas. Beleza.

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** Nossa, depois que eu entrei no na outra call lá no Zoom, parece que toda cal que eu entro, meu microfone ele não reconhece. Eu tenho que acelerar o ele de novo aí.

**Renato Filippelli:** Caraca, você usa doc e alguma coisa.

**Maicon Barbosa Fiuza:** Cara, eu uso um Não, mas eu só tenho, é que eu não conecto direto na USB aqui. USB. Aqui só tem um rapzinho aqui. Meio que eu boto todos as USBs aqui que sou muito do fio, né? Ah, mas não não sei. Sempre que eu saio de lá,

**Renato Filippelli:** Mhm.

**Maicon Barbosa Fiuza:** aí eu vou entrar de novo e tenho que conectar, configurar de novo a câmera com o microfone. Ele pega sempre o errado.

**Renato Filippelli:** Deve ser o default. Dá para você setar o você usa MEC.

**Maicon Barbosa Fiuza:** Não, não tô no Linux.

**Renato Filippelli:** Tá, mas deve ter alguma configuração de focus.

  
  

### **00:03:28**

  

**Renato Filippelli:** Você pode setar no sistema operacional e te ajuda.

**Maicon Barbosa Fiuza:** Ah,

**Renato Filippelli:** Eu sofro bastante disso quando eu quando eu tô aqui e vou para casa,

**Maicon Barbosa Fiuza:** boa.

**Renato Filippelli:** porque aí eu tenho o hubo né, que conecta. Isso aí fica uma bagunça. Não funcionar o meu monitor do lado. Vai ter que reiniciar a máquina, cara. Então,

**Maicon Barbosa Fiuza:** É mais

**Renato Filippelli:** só que eu lembro disso na eu lembro disso na hora de entrar na agenda.

**Maicon Barbosa Fiuza:** fácil.

**Renato Filippelli:** Aí, tipo, fica em cima

**Maicon Barbosa Fiuza:** Tristeza. Ah.

**Guilherme Malinski:** E aí, galera?

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** Beleza?

**Maicon Barbosa Fiuza:** beleza?

**Renata Dias Batista:** Bom dia, gente.

**Maicon Barbosa Fiuza:** Obrigado.

**Renato Filippelli:** Yeah.

**Maicon Barbosa Fiuza:** Yeah. aqui. Boa.

**Guilherme Malinski:** Bora.

**Maicon Barbosa Fiuza:** eu mandas ou eu mando

**Renata Dias Batista:** Manda aqui. Bom, primeira aqui pequenas evoluções. Tem só um aqui.

  
  

### **00:06:41**

  

**Renata Dias Batista:** To não tem mais nada. Ã, escitadone, esse contract de outros segmentos. Eh, a gente acho que o Guia tem uma reunião ontem, não é? É essa esse card aqui que a gente ia ver se podia fechar.

**Maicon Barbosa Fiuza:** Acho que esse daí que o Neri respondeu lá, né, mano?

**Guilherme Malinski:** Ah,

**Maicon Barbosa Fiuza:** Que ele tinha testado com Natã até já aquela parte que você comentou ontem, aquelea, aquele papo lá que você colocou.

**Guilherme Malinski:** da dos débitos lá,

**Renata Dias Batista:** อ

**Guilherme Malinski:** né? Tá, lembrei agora.

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** Eu li aqui a trad dele. Eh, aí eu até cheguei a confirmar lá com o time de BSP também lá se eles tinham conseguido receber e pelo visto tá tudo certo, tá? Eu não sei se precisa de uma nova massa mesmo, não, tá? Desses casos lá eu não cheguei a responder, tava aqui, mas eu não enviei. Mas o, acho que tá tudo certo aqui dos débitos. Eu falei lá com o Felipe também, mas ele ainda não me respondeu, tá? sobre o IK interno lá, como que eles estão fazendo, se eles estão, se eles mexeram na estrutura de CCB mãe para reaproveitar o gravame da mãe para não ter que vincular novamente.

  
  

### **00:07:46**

  

**Guilherme Malinski:** Mas ele não me respondeu. Mas cara, eu acho que dá para fechar assim, tá? Porque daí a gente já mata esse épico. Aí se surgir alguma outra coisa, a gente abre uma nova tarefa aí, um novo épico,

**Renata Dias Batista:** Beleza. Mov aqui então pra Dani,

**Guilherme Malinski:** tá? Depois eu passo esse épico para Daní.

**Renata Dias Batista:** tá? Eh, esse aquix a gente não tem nada ou tem

**Guilherme Malinski:** É,

**Renata Dias Batista:** esse?

**Guilherme Malinski:** esse ainda não. Esse segue bloqueada porque que nem eu comentei,

**Maicon Barbosa Fiuza:** Não,

**Renata Dias Batista:** Não,

**Guilherme Malinski:** ele vai ser feito lá no visualizador de lap e ainda a gente não chegou a olhar para como que vai ser essa tela ali no fim, tá? Eu preciso ver com a Tati

**Renata Dias Batista:** beleza.

**Guilherme Malinski:** ainda.

**Maicon Barbosa Fiuza:** esse esse daí ele vai vir em Q3 ou ele ficou mais paraa frente?

**Guilherme Malinski:** Esse aqui é três, mas eu não sei,

**Maicon Barbosa Fiuza:** Ah, tá.

**Guilherme Malinski:** sei só o momento que a gente vai puxar e nem e nem se vai ser essas telinhas mesmo,

  
  

### **00:08:24**

  

**Renato Filippelli:** อ

**Guilherme Malinski:** sabe? se ela vai mudar alguma coisa ali, porque, enfim, eu tenho que só ver com ela lá depois.

**Maicon Barbosa Fiuza:** Então eu acho que vai manter ainda no board que eu ia falar se fosse só Q4, né? Talvez tirar do board aí.

**Guilherme Malinski:** Sim. É, mas acho que sei mante mesmo.

**Maicon Barbosa Fiuza:** Uhum. Boa,

**Renata Dias Batista:** Eh, aqui é assinatura automática

**Maicon Barbosa Fiuza:** boa, boa.

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** Tem aquele ali que tá Red Deproy. Eu não subi ele ainda, que ontem o Felipe veio me procurar. Ele falou que eu eu deixei ativa. privado um tempo de ficar em stagion ele falou que tava dando um errinho ali no fluxo que ele tava testando. Aí eu tô dando uma olhada aqui para ver o que é se foi a partir desse PR mesmo.

**Renata Dias Batista:** Beleza. E esse aqui em B3.

**Maicon Barbosa Fiuza:** Boa. Esse daí eu fiz o ajuste ali, aí eu fui testar em stage, eu vi que não tava nem chegando ali na real o adsigner.

  
  

### **00:09:28**

  

**Maicon Barbosa Fiuza:** o evento ali, né, Web Hook. Aí eu fui conversar com o Bajo, que ele tem acesso lá o o de o meu Deus, esqueci o admin. Aí ele viu que não tava habilitado lá no dia staging o evento do sign, ele viu que nem tem na real, que lá tem um evento chamado ed só. Aí eu subiri um ajuste agora de mapear esse ED também para fazer esse testing stage para ver se esse cara é o mesmo.

**Renata Dias Batista:** Beleza.

**Renato Filippelli:** Mas dúvida, perdão,

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** existia antes.

**Maicon Barbosa Fiuza:** Então não, no V1 não tem, a gente não mapeava, só mapeava o signer. Aí no V3 tem o Adsigner. Aí em PR eu olhei aqui no painel, tá bonitinho lá, aparece para adicionar. Só que em stage não aparece stage, né? O o sandbox deles ali.

**Renato Filippelli:** Mas em PR aparece.

**Maicon Barbosa Fiuza:** Isso aparece.

**Renato Filippelli:** Mas o que que você vai fazer? Qual que é o ajuste? Não

  
  

### **00:10:32**

  

**Maicon Barbosa Fiuza:** Eu meio que botei um virgulazinho ali e coloquei o para ele

**Renato Filippelli:** tem

**Maicon Barbosa Fiuza:** mapear o ED também para testar em stage para ver se é o mesmo.

**Renato Filippelli:** não, mas aí acho que a gente precisa conversar com a Clix porque talvez não é o mesmo

**Maicon Barbosa Fiuza:** Ah, faz sentido.

**Renato Filippelli:** evento. Eu eu tô com acesso a Sand box também. Eu pergunto isso para eles, aí eu te

**Maicon Barbosa Fiuza:** de

**Renato Filippelli:** retorno.

**Renata Dias Batista:** Eh, esse aqui comigo, eu finalizei o o Spike ontem, eh, coloquei lá no conflic e, né, igual a gente tinha comentado o que fazer. E agora tô rodando aqui o play paraa próxima tarefa aqui.

**Renato Filippelli:** Boa. Posso falar de novo? Tem sim, mano.

**Renata Dias Batista:** Não entendi.

**Renato Filippelli:** Eu vou adicionar aqui. Eu voltei pro Maicon,

**Renata Dias Batista:** Repete.

**Renato Filippelli:** perdão. Eu achei no console aqui.

**Maicon Barbosa Fiuza:** Tem o designer.

**Renato Filippelli:** Tem, eu vou adicionar,

**Maicon Barbosa Fiuza:** Ah, bom demais. É isso,

  
  

### **00:11:34**

  

**Renato Filippelli:** tá?

**Maicon Barbosa Fiuza:** pô.

**Renata Dias Batista:** Beleza.

**Maicon Barbosa Fiuza:** Ok.

**Renata Dias Batista:** Então, finalizada essa. Coloquei lá, abri um um uma pasta no nosso confl chamado spike pra gente poder e mapear lá, colocar lá. e tô fazendo plan dessa aqui. E acho que é só só essa, né? A última do do bord.

**Henrique Luiz Sousa:** Eu

**Renata Dias Batista:** É isso. Algum ponto do board? Fora do board.

**Henrique Luiz Sousa:** tenho o ponto do Spike. Eh, só eh você já fez a quebra de tarefas ali, né? Eh,

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** já tem você tem ideia de mais ou menos quanto tempo leva pra gente fechar esse

**Renata Dias Batista:** Hum.

**Henrique Luiz Sousa:** esse spike?

**Renata Dias Batista:** para fechar o o como para poder o desenvolvimento

**Henrique Luiz Sousa:** Ô, desculpa para fechar o NSS

**Renata Dias Batista:** todo. H,

**Henrique Luiz Sousa:** todo.

**Renata Dias Batista:** acredito que no no máximo duas semanas, mas acho que não chega isso tudo

**Henrique Luiz Sousa:** Ah,

**Renata Dias Batista:** não.

**Henrique Luiz Sousa:** tá bom.

**Renata Dias Batista:** Nada.

  
  

### **00:12:46**

  

**Renata Dias Batista:** Alguém mais alguma coisa?

**Henrique Luiz Sousa:** Obrigado.

**Guilherme Malinski:** Acho que só para alinhar aqui também, eh, o, eu tinha aberto aquele chamado lá pro Samuel dar uma olhadinha lá nos contratos que não estavam subindo lá em servicing e o Anderson também já tinha olhado do lado deles lá, tá? Então eles conseguiram identificar um problema lá que tava causando nesse erro ali e aí eles só estão mapeando uma

**Renata Dias Batista:** F.

**Guilherme Malinski:** forma para resolver na causa raiz. Mas ontem mesmo já tinha avisado pro Samuel para ele falar com o Anderson para eles se juntarem ali para atuar nesse problema, tá? Então, se o que o Samuel tivesse descoberto, o Anderson já apoiava ali também no que eles estavam validando do lado deles, tá? Acho que só para alinhar que também já tá endereçado ali pra gente resolver esse dos contratos com CCB mãe que não estavam subindo lá em servicing, tavam meio que num língua ali, né? E isso daí impedia do cliente entrar lá no app, pedir um top e avançar na nossa esteira, né? Teoricamente era esse o problema que tava acontecendo. Ele ficava parado na esteira. A gente não identificava que ele já tinha contratado um first low e que ele podia seguir pro próximo passo, que daí era um top ou pediu algum outro produto, tá?

  
  

### **00:13:50**

  

**Guilherme Malinski:** Mas já tá endereçado. E o dos débitos lá também a gente já fechou, que daí é o que eu comentei um pouquinho mais cedo na dele, que não precisa testar novamente o fluxo de débitos, que é o que vai est chegando lá pro time do banquinho validar, porque isso aí já foi testado lá pelo André e o Natã. O outro ponto só que tá pendente, aí eu só vou dar um toque aqui no Felipe de novo, que é sobre os o IK interno, né? Se a gente vai est conseguindo reaproveitar a garantia, uma vez que eu vou estar fazendo o modelo de reestruturação lá em Topap, só para ver se não tá fugindo nada do radar ali, tá? Esse é o único que tá pendente ainda do que eu trouxe ontem. Belê.

**Henrique Luiz Sousa:** Beleza. Ô, ô, Gui, só esse ponto do chamado, quem encontrou o problema foi foi o Samuel ou foi o time do Anderson?

**Guilherme Malinski:** O, então o Samuel, ele tinha me perguntado lá que ele já tinha feito uma descoberta que a

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** CCB mãe parece que a gente tava mandando lá para vincular em service. Aí ele tava se questionando se deveria ser ela mesmo, se deveria ser a filhote.

  
  

### **00:14:55**

  

**Guilherme Malinski:** Foi basicamente o que o Anderson também mapeou lá do lado deles, tá?

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** de que tava dando problema, não tava sendo encontrado lá em service justamente porque a filha não tava encontrando para lá. Aí ele só tem que pensar o que que tem que chegar e o que que não tem.

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** Mas daí eu já pedi pro Samuel para tudo que ele for fazer ele falar junto com o Anderson,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** porque eles também puxaram em paralelo essa essa análise lá,

**Henrique Luiz Sousa:** Tá. Porque ontem,

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** no fim do dia, o Samuel me me procurou sobre esse tema e comentou que o Anderson eh tinha passado para ele que não sabia quem que deveria cuidar desse desse tema de de onboarding ali no banquinho. Então o o Anderson tá tá puxando também.

**Guilherme Malinski:** É, o Anderson respondeu ontem 11:58. Aí eu não sei porque depois disso o Samuel também me chamou e aí eu falei só para ele ver lá com o Anderson se ele já tinha feito algum ajuste da manhã ontem.

**Henrique Luiz Sousa:** 58 anos. Hum. Tá bom. Eu

**Guilherme Malinski:** Então eu acho que o Anderson tá tá nesse alinhamento então que é o que ele falou contigo então que o Anderson deve ter passado para ele

  
  

### **00:15:54**

  

**Henrique Luiz Sousa:** vou,

**Guilherme Malinski:** que não sabe se são eles que puxam ser a gente,

**Henrique Luiz Sousa:** então, eh,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** tá meio que nesse ponto. Na verdade, e eu o Samuel tá travado que ele não sabe qual é a regra, como que deveria se comportar para pensar em um em um tratamento ou não. Aí ele tava procurando o pessoal de service para tentar entender um pouco melhor lá também.

**Guilherme Malinski:** É o

**Henrique Luiz Sousa:** Aí, nesse caso, acho que não deveria ir para components,

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** né? Uma coisa que não teve passagem de conhecimento ainda e foi o inerce lá de contra do pessoal de cartões que que puxou,

**Guilherme Malinski:** então agora que você trouxe,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** eu acho que é, sabe, eu acho que é do time lá de cartões para eles resolverem, Porque como foi no justamente no fluxo de CCB mãe lá, o problema de subir em servicing, eu não sei se faz sentido ficar com o Samuel não. Eu posso dar um alô aqui na trad? Eu acho que eu acho que eu só não te coloquei nela. Eu vou te pôr aqui, mas eu dou um alô aqui na trad para responder o Anderson aqui.

**Henrique Luiz Sousa:** Beleza. Да.

**Guilherme Malinski:** Boa.

**Renata Dias Batista:** Então isso aí pessoal, qualquer coisa estão aí chamar até mais almoço

**Guilherme Malinski:** Valeu, pessoal. Bom almoço para vocês também.

**Henrique Luiz Sousa:** Valeu, gente.

**Guilherme Malinski:** Amen.

**Henrique Luiz Sousa:** Vamos.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:17:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
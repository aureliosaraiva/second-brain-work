# ð Observações  

 abr. 28, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?usp=drive_web&tab=t.52x7pcp951yt) 

  
  

### Resumo

O teste de política de Auto Equity foi concluído e liberado, enquanto se decidiu manter uma agenda interna de troca de conhecimento e solucionar problemas de exibição de iframe.  
  
**Política Auto Equity Liberada**  
A política de Auto Equity estava pendente, mas foi recriada e testada, e agora acredita-se que ela chegará no BSP sem intervenção manual. A nova política está finalizada, mas ainda não foi testada em produção.  
  
**Agenda de Conhecimento Mantida**  
Foi decidido manter a agenda interna de troca de conhecimento entre os times Contracts, Trust e Components, apesar da existência de uma agenda externa. A equipe fará a checagem da agenda externa para evitar redundância de conteúdo na agenda interna.  
  
**Problema iFrame ClickSign**  
Um problema de exibição de iFrame para cartão de crédito foi detectado, e a análise revelou que a equipe não tem permissão para usar o iFrame da ClickSign. O fluxo de produção não precisa ser revertido, pois a assinatura via SMS ainda funciona, mas um Pull Request foi aberto para remover a chamada direta ao iFrame.

  
  

### Próximas etapas

  - \[Renata Dias Batista\] Abrir PR: Abrir pedido de pull request para signatures.
  - \[Maicon Barbosa Fiuza\] Ajustar Responsável: Trocar responsável no card Signature Manager para Renata.
  - \[Maicon Barbosa Fiuza\] Mapear Visibilidade: Colocar trabalho em spike, mapear tarefa. Marcar reunião rápida para mostrar alternativas de quadro.
  - \[Henrique Luiz Sousa\] Remover Conteúdo: Pedir ao Luís para remover conteúdo redundante da agenda após reunião das 5.
  - \[Guilherme Malinski\] Notificar Equipe: Avisar time Auto sobre problema de permissão do iframe ClickSign.
  - \[Renato Filippelli\] Monitorar ClickSign: Acompanhar de perto problema de permissão do pacote iframe ClickSign.
  - \[Guilherme Malinski\] Planejar Histórias: Apresentar histórias de monitoramento de contratos na planning de amanhã.

  
  

### Detalhes

  - **Status da Pendência e Política de Auto Equity**: O projeto Auto Equity está com uma pendência relacionada às políticas antes de chegar em BSP, mas a equipe acredita que um teste será realizado hoje e chegará em BSP sem a necessidade de intervenção manual. Foi necessário recriar uma política (a que o IC pertence) para a liberação, e o pessoal conseguiu liberá-la hoje ([00:00:00](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.obdlvj8qp0o3)).
  - **Política Nova e Testes em Produção**: A política nova está finalizada, mas ainda não foi testada em produção ([00:00:00](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.obdlvj8qp0o3)).
  - **Agenda de Troca de Conhecimento e Evento de Terceiros**: Há uma agenda interna criada por Henrique Luiz Sousa para troca de conhecimento entre os times (Contracts, Trust e Components), onde a ideia é ter recorrência para compartilhamento de estudos e aplicações, como o que seria apresentado pelo Luiz sobre o tema "trust" ([00:02:01](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.vhnqa761ahza)). Existe também uma agenda externa agendada para as cinco horas da tarde, do time "e a factory", que Renato Filippelli mencionou, e a decisão é manter a agenda interna, pois ela é mais focada no papel da equipe ([00:04:03](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.kw6fcxe637r7)).
  - **Evitar Redundância na Agenda de Conhecimento**: A sugestão é que, antes da agenda interna de troca de conhecimento, a equipe confira a agenda externa (a das cinco horas) para que se possa remover conteúdos já abordados e evitar redundância, otimizando o tempo ([00:05:08](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.xqxq7aw0mpaq)).
  - **Evoluções e Ajustes de MFE**: Maicon Barbosa Fiuza compartilhou que a correção de um problema no MFE, onde se perdiam informações de SMS ao recarregar a página, já está em produção ([00:05:08](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.xqxq7aw0mpaq)). O ajuste de API relacionado a \`discon\` é um tópico para discussão hoje à tarde, e Natan Rodrigues De Oliveira planeja fechar o \*card\* e o \*epic\* relacionados após essa conversa ([00:06:47](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.w0jn05mfapr6)).
  - **Status do Signature Manager**: Renata Dias Batista está trabalhando nos \*signatures\* e planeja abrir um \*Pull Request\* (PR) em breve ([00:06:47](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.w0jn05mfapr6)).
  - **Visibilidade de Contratos Assinados**: Maicon Barbosa Fiuza está analisando a visibilidade do número de contratos assinados por dia e por plataforma, testando algumas funcionalidades no Metabase e irá mapear isso como um \*spike\* ([00:06:47](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.w0jn05mfapr6)). Eles farão um encontro rápido para mostrar alternativas de painel ([00:08:10](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.1yuefzxlad6e)).
  - **Problema de Exibição de iFrame e Permissão da ClickSign**: Natan Rodrigues De Oliveira reportou um problema na exibição do \*iframe\* para cartão de crédito pela experiência de Auto Equity, onde a equipe não estava conseguindo exibir o \*iframe\* do link que BSP retorna. Foi identificado, por meio de análise na plataforma da ClickSign, que a equipe não tem permissão para usar o \*iframe\* deles ([00:08:10](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.1yuefzxlad6e)).
  - **Planos de Implementação e Permissão do iFrame**: Uma thread foi aberta para verificar a contratação de um pacote à parte com o time de compras, mas se a compra não for aprovada, será necessário implementar o que o Auto Equity faz, que é usar um \*script\* HTML diretamente. O problema de não exibição do \*iframe\* parece afetar todos os contratos que passam por essa esteira ([00:09:28](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.ai2je6agazns)).
  - **Impacto do Problema do iFrame e Solução de Contorno**: O fluxo de Auto Equity em produção não precisa ser revertido porque o cliente ainda consegue assinar via SMS, mas foi aberto um PR para consertar o problema, removendo a chamada direta ao \*iframe\* da ClickSign. A experiência de cartão de crédito não havia alterado o fluxo e estava enfrentando o problema em produção ([00:10:31](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.vv3wsnquuzx5)).
  - **Monitoramento e Próximos Passos de Organização**: Guilherme Malinski está finalizando a escrita de histórias para o monitoramento dos contratos que passam por Contracts, o que é um KPI que a equipe irá acompanhar. Ele planeja compartilhar a organização e as novas histórias na \*planning\* de amanhã ([00:10:31](https://docs.google.com/document/d/1JMlLk8O1_YugoyIZXscWLfG9JKjhTY_Ei2bjwXrVe7U/edit?ouid=108913238464406425154#heading=h.vv3wsnquuzx5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RDnHkuqUUYlCkzfnnQH_DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** E aí, Renato?  
**Renato Filippelli:** Vem,  
**Natan Rodrigues De Oliveira:** Bom,  
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** belezinha, como estamos ali com auto equity, mano? Sabe se a gente já  
**Renato Filippelli:** Tá com uma pendência nas políticas antes de chegar em BSP.  
**Natan Rodrigues De Oliveira:** liberou?  
**Renato Filippelli:** Mas acham que hoje vai ter um teste que vai chegar em BSP na sem marretar nada, sabe?  
**Natan Rodrigues De Oliveira:** Uhum. Pr.  
**Renato Filippelli:** Uhum.  
**Natan Rodrigues De Oliveira:** Legal.  
**Renato Filippelli:** Teve uma política ali que a gente precisou recriar de que o IC, mas o pessoal conseguiu liberar  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** hoje.  
**Henrique Luiz Sousa:** E aí, gente? Bom dia.  
**Natan Rodrigues De Oliveira:** E aí? Bom  
**Renato Filippelli:** Bom dia.  
**Henrique Luiz Sousa:** Tá pronta a política nova? Acho que vai ser.  
**Natan Rodrigues De Oliveira:** dia,  
**Renato Filippelli:** Tá,  
**Henrique Luiz Sousa:** Boa.  
**Renato Filippelli:** acho que a gente só não testou em produção ainda, mas já finalizaram.  
**Henrique Luiz Sousa:** Ah, beleza.  
**Maicon Barbosa Fiuza:** E aí, pessoal? Bom dia, né?  
   
 

### 00:02:01

   
**Henrique Luiz Sousa:** Bom  
**Renata Dias Batista:** Bom dia, gente.  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** B.  
**Renato Filippelli:** Ja.  
**Henrique Luiz Sousa:** dia,  
**Renato Filippelli:** Eu vi que a gente tem uma agenda de falando de a eh, na primeira eu não consegui participar, mas hoje também vai ter uma outra do time de e a factory, a cinco. Aí eu não sei se faz sentido manter ou não, só trazendo esse esse ponto para  
**Henrique Luiz Sousa:** Ah, boa,  
**Renato Filippelli:** cá.  
**Henrique Luiz Sousa:** cara. Eu criei essa agenda pra gente fazer uma troca de conhecimento mesmo, eh, entre nós aqui. Aí, a princípio eu peguei os times que eu tô à frente, né? Então, é, contracts, trust e components. E aí, nessa nessa primeira eu queria e eu o Luiz ia puxar um papo falando um pouquinho ali, né, da da das coisas que ele tem estudado e que ele tem aplicado em trust. E e a ideia é que a gente tivesse uma recorrência nessa agenda pra gente fazer troca de conhecimento, né? Levar temas aí que a gente tá estudando e e compartilhando entre deves boa.  
**Renato Filippelli:** Boa. Não, acho que faz sentido manter  
   
 

### 00:04:03

   
**Henrique Luiz Sousa:** Mas aí se se for muita agenda também,  
**Renato Filippelli:** também.  
**Henrique Luiz Sousa:** essa da cinco eu não eu não estou nela, né? Mas se for muita agenda a gente pode mover ela para mais pro fim da semana ou paraa semana que vem, né? para não sobrecarregar também. Todo mundo todo mundo tá na nessa outra agenda da cinco.  
**Renato Filippelli:** É, não tá no invite, mas foi um uma mensagem lá no Project  
**Henrique Luiz Sousa:** Ah, eu vi do zero lá,  
**Renato Filippelli:** Technology. Isso.  
**Natan Rodrigues De Oliveira:** Eu tô  
**Henrique Luiz Sousa:** né?  
**Renato Filippelli:** Mas, cara, eu acho que vale a pena.  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** Aqui é mais essa que você criou é mais focada no nosso papel, né? ali, eu não sei o quanto vai ser aderente à nossa a nossa execução. Então, acho que vale manter se não for problema para de agenda.  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** Provavelmente essa da cinco vai ser gravada, entendeu?  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** Dá para assistir depois quem não quiser, quem não puder, na verdade.  
**Henrique Luiz Sousa:** Tá. é o o começo dessa agenda, eu ia pedir pro eu pedir pro Luís eh trazer um pouco ali do de algo semelhante ali ao do zero, né?  
   
 

### 00:05:08

   
**Henrique Luiz Sousa:** Falando um pouquinho de das técnicas também, de como do que que a gente pode utilizar, né? Talvez acho que vale a pena a gente dar uma olhada nessa da cinco primeiro e aí eu pedi para que ele já remova conteúdos que foram abordados, assim não fica redundante e a gente aproveita melhor o tempo.  
**Renato Filippelli:** Eu não quis  
**Henrique Luiz Sousa:** Acho que eu vou É,  
**Renato Filippelli:** causar não, desculpa.  
**Henrique Luiz Sousa:** não, mas foi foi bom,  
**Renato Filippelli:** Tá  
**Henrique Luiz Sousa:** foi válido pra gente não ser redundante e ganhar tempo também, né?  
**Renato Filippelli:** bom.  
**Guilherme Malinski:** E aí, galera, bom dia. Ja.  
**Maicon Barbosa Fiuza:** Bom dia, Deixa eu vou compartilhar aqui pra gente 6 minutinhos. Pequenas evoluções. Esse daqui a você já tinha subido, né, Natel? Bom dia.  
**Natan Rodrigues De Oliveira:** Opa, esse já subir já.  
**Maicon Barbosa Fiuza:** Esse é do MFE que tá tá perdendo as informações ali de SMS quando a gente recarregava a página. Aí subiu ontem pós leid, né? Aí já tá em produção.  
   
 

### 00:06:47

   
**Maicon Barbosa Fiuza:** Esse cara tem um invalidation, acho que é o do papo de hoje à tarde, né? Esse de ajuste API contra discon.  
**Natan Rodrigues De Oliveira:** Perdão, gente. Eh, sim, esse daí é o de hoje à tarde. Eh, passando ali, eu já fecho esse card também, fecha esse épico aí.  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Tem o do Signature Manager com a Renata.  
**Renata Dias Batista:** É isso aí. Eu tô justamente nos nos signatures e aí eu vou abrir um PR daqui a pouquinho já com  
**Natan Rodrigues De Oliveira:** Ô,  
**Renata Dias Batista:** esse  
**Natan Rodrigues De Oliveira:** só eh troca ali o a o meu rostinho pra Renata.  
**Renato Filippelli:** Ah.  
**Natan Rodrigues De Oliveira:** Eu acho que eu movi para Du foi automático para mim.  
**Renata Dias Batista:** pode ficar problema nenhum.  
**Natan Rodrigues De Oliveira:** Não, de boa.  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Tô tranquilo, viu? Pode ligar.  
**Maicon Barbosa Fiuza:** Esse daqui a gente vai puxar pois desse daqui, né? Ah, eu tô dando, esqueci de mapear. Vou mapear aqui já tesc, mas tô dando uma olhada naquele papo que a gente teve de ter uma visibilidade lá do número de contratos assinados por dia por plataforma.  
   
 

### 00:08:10

   
**Maicon Barbosa Fiuza:** Eu tô testando algumas coisas aqui já no metabase e vou colocar no spike. Aí eu posso marcar um papinho ali ou o po dele rápido ali para mostrar algumas alternativas pra gente de quadro. É isso, gente.  
**Natan Rodrigues De Oliveira:** Beleza. Eu tenho um ponto para reportar. Eh, hoje me chamaram ali pro go de cartão de crédito, tava dando um probleminha com a assinatura. Na verdade, não foi assinatura, mas o pessoal não tava conseguindo ver pela experiência de auto equity, pelo iframe de auto de autoe equity, né? Eh, que a gente manda ali o link. E aparentemente eh auto equity antiga esteira que tá passando aqui por contracts, aparentemente também não tá. Eu não sei se o pessoal nãoou porque, enfim, falta alguma coisa ali ou se a volumetria tá um pouco baixa, mas aparentemente a gente não tá conseguindo exibir o iframe do link que BSP eh provê ali, né, que retorna ali. E aí a gente viu analisando a plataforma da Clixign e que a gente não tem a gente não tem permissão, a gente não tem eh conta para poder usar o iframe deles, tá? Isso é um ponto pra gente ver aqui também.  
   
 

### 00:09:28

   
**Natan Rodrigues De Oliveira:** ALU abriu uma trad ali, eh, pra gente poder ver isso com time de compras, mas se compras não aceitar, se a gente não conseguir contratar esse pacote à parte, a gente vai ter que fazer a implementação que a autoecut faz, que é basicamente usar ali algumas coisas e tal, e colocar eh eh diretamente um script HTML, beleza? Só para vocês terem noção aí do que tá  
**Guilherme Malinski:** Ô,  
**Natan Rodrigues De Oliveira:** rolando.  
**Guilherme Malinski:** Natã, aí só uma dúvida. É só pro por conta do cartão tá acontecendo isso ou no geral em todos os contratos então que a gente  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** tá buscando esse link, exibindo lá no auto serviço, tá dando esse problema,  
**Natan Rodrigues De Oliveira:** eh, a gente entendeu que é para todos, tá?  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Em teoria não é para funcionar o que tá hoje em produção.  
**Guilherme Malinski:** Tá, vou avisar o time de alta aqui  
**Natan Rodrigues De Oliveira:** Eita, sim. É, seria bom.  
**Guilherme Malinski:** também.  
**Natan Rodrigues De Oliveira:** E aí, ô rei, só um ponto ali pra gente acompanhar isso mais de perto também, porque em teoria a gente não tem permissão para usar o pacote de iframe diretamente lá da ClickSign,  
   
 

### 00:10:31

   
**Renata Dias Batista:** Угу.  
**Natan Rodrigues De Oliveira:** tá? Fechou.  
**Renato Filippelli:** Mas a gente tem algum fluxo que a gente precisa reverter o processo em produção por conta disso?  
**Natan Rodrigues De Oliveira:** Nós não não, até porque o cliente consegue assinar pelo SMS, mas parece que abriram PR justamente para consertar isso. Aí eles não vão mais chamar o iframe da ClickSign, tá? É isso da minha parte.  
**Guilherme Malinski:** Então, mas em alta a gente não chama o iframe ou a gente chama. Agora tô em dúvida.  
**Natan Rodrigues De Oliveira:** O auto sem passar por BSP não chama, por isso que dá certo. Mas auto quando chama por BSP aparentemente chama, tá?  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** Inclusive a a experiência de cartão de crédito não alterou isso e eles estão com problema em  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** produção.  
**Guilherme Malinski:** Tá, vou avisar aqui o  
**Natan Rodrigues De Oliveira:** É só só para dar um toque para ver se isso tá acontecendo também.  
**Guilherme Malinski:** Tem  
**Natan Rodrigues De Oliveira:** Mas é o André Neri tava nessa reunião, ele tá acompanhando ali o PR e ele também falou que ia avisar o time, tá?  
**Guilherme Malinski:** Beleza. Bom, eh, acho que só para alinhar, né?  
**Renato Filippelli:** Ja.  
**Guilherme Malinski:** Enfim, eu tô terminando de escrever aqui algumas histórias aqui, tá? Que a gente pode ir puxando também, que é do monitoramento do dos contratos que passam aqui em Contrax, que é um clip que a gente vai puxar e depois do papo do Natã também vai surgir algumas coisas ali paraa gente poder fazer, tá? E aí eu passo amanhã na playing lá só paraa gente se organizar, tá? Ficar melhor naquela agenda que tá tudo centralizado e vai ficar gravado também. Belê? Fechou? É isso.  
**Natan Rodrigues De Oliveira:** Fechou. Valeu,  
**Guilherme Malinski:** Então,  
**Natan Rodrigues De Oliveira:** gente.  
**Guilherme Malinski:** galera, bom trampo aí.  
**Maicon Barbosa Fiuza:** Gente, Ч.  
**Henrique Luiz Sousa:** Valeu, pessoal.  
**Renata Dias Batista:** Mais  
**Henrique Luiz Sousa:** M.  
**Renato Filippelli:** Так.  
   
 

### A transcrição foi encerrada após 00:12:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
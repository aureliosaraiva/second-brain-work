# ð Observações  

 jun. 1, 2026

## core-component- tech alignment

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=Nmo2azA1YzFsZDBlM2xhYTQydWhqZWdodDBfMjAyNjA2MDFUMTIwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?usp=drive_web&tab=t.kliq1dhm5vfu) 

  
  

### Resumo

Revisão do fluxo de orquestração com definições técnicas de integração e estruturação das tarefas especialistas.  
  
**Integração Orquestrador e LAP**  
O fluxo automatiza o registro de tarefas de backoffice via Greyzone. A integração vincula o ID da etapa original para manter a rastreabilidade.  
  
**Definição do Fluxo Refluxo**  
O refluxo de tarefas deve gerar novas solicitações em vez de reabrir processos anteriores. A sinalização visual facilita a identificação no frontend.  
  
**Estratégia Agent First Definida**  
A equipe prioriza a especialização em tarefas isoladas para reduzir vieses. Foi decidido adotar análises por contextos específicos em detrimento de uma política única.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Renato Filippelli, Marcelo Rodrigues (Marcelinho)\] Testar endpoints de análise: Executar testes nos endpoints de análise para validar o funcionamento do sistema. Verificar a criação de etapas e confirmar o fluxo de aprovação e rejeição.

  
  

### Detalhes

  - **Uso da Ferramenta Miro e Organização do Board**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) discutem a necessidade de evoluir o Miro para mapear a arquitetura e os passos do orquestrador, visando clareza nas entregas das próximas fases. Renato encontra dificuldades técnicas no uso da ferramenta, e Aurelio Saraiva orienta sobre a utilização do board, explicando que o sistema utiliza réplicas para garantir que as atualizações sejam consistentes em um único local ([00:02:00](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.2djb8m64upqu)).
  - **Fluxo de Integração entre Orquestrador e LAP**: Aurelio Saraiva detalha o processo automático onde o orquestrador identifica uma "Greyzone" e cria uma tarefa de backoffice, o que dispara automaticamente a criação de um registro de análise na LAP ([00:04:27](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.46s0qlfoox85)). Essa análise é vinculada ao ID da etapa original, garantindo que o contexto seja mantido durante o processamento ([00:07:05](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.4r1remkiwefg)).
  - **Atuação do Consultor e Alteração de Status**: Ao assumir uma tarefa, o consultor realiza a carterização, mudando o status para "pend" (pendente de análise), momento em que o atendimento é contabilizado e associado ao consultor ([00:09:09](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.scse2zj8zw02)). Após a análise, o consultor pode aprovar, rejeitar ou pendenciar o item, e a LAP automaticamente cria uma etapa concluída com o resultado, permitindo que o orquestrador defina os próximos passos ([00:10:16](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.4r3vnu65pnhx)).
  - **Tratamento de Resultados pelo Orquestrador**: A equipe confirma que o sistema já está configurado para que a LAP replique o resultado (aprovação ou rejeição) para o orquestrador, mantendo o vínculo com a análise original através do "reference code" ([00:11:32](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.syjaleo64rce)). O orquestrador não descarta casos de "Greyzone", mas os utiliza para iniciar novas tarefas de backoffice, garantindo a continuidade do fluxo conforme a necessidade de cada caso ([00:13:32](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.9rseyn85oldn)).
  - **Conceito e Necessidade de Refluxo**: Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva discutem o "refluxo", que ocorre quando um consultor precisa pendenciar uma tarefa (por exemplo, por um documento desfocado). A equipe estabelece que o refluxo não deve ser tratado como um erro no sistema, mas como uma etapa válida onde o orquestrador deve criar uma nova solicitação para o cliente (como nova coleta de documento) para que o fluxo possa prosseguir ([00:16:34](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.xiy7qdmxj5a4)).
  - **Implementação Técnica de Novas Etapas**: O grupo concorda que, tecnicamente, não se deve "reabrir" tarefas, mas sim criar novas etapas no fluxo ([00:20:29](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.hcmfs3jzxos4)). Discute-se a possibilidade de incluir uma sinalização de refluxo para o frontend, facilitando a identificação pelo usuário de que se trata de uma pendência e não de uma nova solicitação padrão, sem complicar excessivamente a nomenclatura do modelo ([00:21:20](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.s2p6wdv48mby)).
  - **Independência de Políticas e Especialização de Tarefas**: Renato Filippelli questiona sobre a possibilidade de múltiplas coletas e a dependência de políticas ([00:24:01](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.fwsqw8uybrkx)). Aurelio Saraiva esclarece que nem todas as tarefas precisam de uma política rodando para serem iniciadas; o sistema deve focar em tarefas bem delimitadas (ex: identidade, vistoria, renda) em vez de depender de uma "política Big Bang" no final, permitindo que a análise ocorra em contextos específicos ([00:25:28](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.cf746xpjs5p9)).
  - **Abordagem "Agent-First" e Redução de Viés**: A equipe reforça a estratégia "Agent-First" (focada em agentes/AI), onde os consultores atuam em tarefas isoladas e pontuais para manter o julgamento frio e evitar vieses ([00:29:16](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.i8j5utl3atf5)) ([00:31:17](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.3ff25ati8gka)). Essa especialização permite ter times focados em áreas específicas (como vistoria ou documento) em vez de um time geral de formalização, que deve atuar apenas na análise final de contratos ([00:32:06](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.qa649392tr0x)).
  - **Próximos Passos e Agenda**: Devido a compromissos de agenda e feriados, a equipe decide adiar a continuação da discussão para a próxima semana ([00:32:50](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.hnw51dzcmgl7)). Como tarefa final, Aurelio Saraiva instrui os participantes a realizarem testes nos endpoints de análise (criação, aprovação e rejeição) para consolidar o entendimento do fluxo de integração antes da próxima reunião ([00:33:26](https://docs.google.com/document/d/1KQJznY1j-CrKGmCQmFSEfejHGww5qVGY9R_JSjV_z6g/edit?ouid=108913238464406425154#heading=h.yd60p2z3o3ri)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AJQ69RhySOV17z7O2l_vDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## core-component- tech alignment - Transcrição

### 00:00:00

   
**Renato Filippelli:** É, é meio que Opa, valeu.  
**Aurelio Saraiva:** Kom.  
**Renato Filippelli:** Tava procurando aqui. Era evolui o Miro ali, sabe? Então, com com as entregas que a gente tem de para as próximas fases, o que que a gente precisa evoluir a arquitetura e o orquestrador para ficar mais claro os passos e e talvez a gente compartilhar esse documento pros outros times também fica mais fácil deles entenderem.  
**Aurelio Saraiva:** Tá beleza. Eh, é, nem sei. Esse Miro, eu conheço bem pouco dele assim.  
**Renato Filippelli:** Não, esse é o nosso, né? Não, pera aí. É isso  
**Marcelo Rodrigues (Marcelinho):** Ben ia falar boa.  
**Renato Filippelli:** aqui.  
**Marcelo Rodrigues (Marcelinho):** Isso aí.  
**Aurelio Saraiva:** É, é que essa beleza. Essa parte aí do rollout, né? Do rollout. Tá claro ali  
**Renato Filippelli:** Ô Jesus, eu não nunca soube trabalhar no Miro,  
**Aurelio Saraiva:** assim.  
**Renato Filippelli:** mas hoje eu tô apanhando de verdade.  
**Aurelio Saraiva:** Outro dia tava apanhando de mentira.  
**Renato Filippelli:** Tava apanhando menos.  
   
 

### 00:01:04

   
**Marcelo Rodrigues (Marcelinho):** que tá apanhando.  
**Renato Filippelli:** Mas acho que um tema bom pra gente puxar aqui, não é? Meio que a gente, não sei se você acha, Marcelinho, tem as spikes ali, mas você acha que vale a pena trazer os steps de refluxo pra gente trocar uma  
**Marcelo Rodrigues (Marcelinho):** Refluxo.  
**Renato Filippelli:** ideia?  
**Marcelo Rodrigues (Marcelinho):** Acho uma boa.  
**Aurelio Saraiva:** Cara,  
**Marcelo Rodrigues (Marcelinho):** Aquelas aqueles spikes lá estão focados mais na parte simples que é sem o refluxo  
**Aurelio Saraiva:** sim.  
**Marcelo Rodrigues (Marcelinho):** ainda. E o spike tem uma a gente subdividir, né, como se fossem ondas, né? Então onda zero tá olhando o spike só da parte linda ali, ó, maravilhosa ali, que é a sequência, porque já vai ter coisas ali de processamento, de verificação manual, talvez. Então isso V tá tocando. Eh, eu coloquei mais para baixo. Depois das atividades a gente fazer spike. Só vai alimentar outra spike.  
**Renato Filippelli:** Putz, eu tô sem edição, mano.  
**Aurelio Saraiva:** Sem edição.  
**Renato Filippelli:** M.  
   
 

### 00:02:00

   
**Aurelio Saraiva:** Como assim? Não,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** você tem que acessar o board, correto. Clica em cima do board. Pera aí. Tá vendo a setinha ali, ó? Tem uma setinha ali em cima do Clica nele.  
**Marcelo Rodrigues (Marcelinho):** É, ele é um  
**Aurelio Saraiva:** Ali, ó. Tem uma setinha. Isso.  
**Marcelo Rodrigues (Marcelinho):** frame  
**Aurelio Saraiva:** Esse é o original. Clica nele aí. e deve abrir o o board, correto?  
**Marcelo Rodrigues (Marcelinho):** que legal. Não sei o que que dá para fazer  
**Aurelio Saraiva:** Tipo, é uma eu na época quando eu fiz ali uma cópia,  
**Marcelo Rodrigues (Marcelinho):** aqui  
**Aurelio Saraiva:** porque imagina só, todo mundo copia pro seu board e começa a ficar desatualizado. Aí eu atualizo em um local só e ele replica,  
**Marcelo Rodrigues (Marcelinho):** é meu. Isso é  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** Boa. A nível de aplicação,  
**Aurelio Saraiva:** Você  
   
 

### 00:02:34

   
**Marcelo Rodrigues (Marcelinho):** ótimo.  
**Renato Filippelli:** acho que não vai mudar muito board, mas  
**Aurelio Saraiva:** tava duplicando. Cuidado que você deleta, deleta todo mundo aí. Tá certeza?  
**Renato Filippelli:** eu não dupliquei. Sim.  
**Aurelio Saraiva:** Você duplicou  
**Renato Filippelli:** Aqui nesse aqui,  
**Aurelio Saraiva:** onde?  
**Renato Filippelli:** ó. Eu peguei do de da esquerda. Não duplicou.  
**Aurelio Saraiva:** Deixa eu ver.  
**Renato Filippelli:** Duplicou, mas não,  
**Aurelio Saraiva:** Clica em cima do Cliquea em cima do bord.  
**Renato Filippelli:** mas  
**Aurelio Saraiva:** Esse não é,  
**Renato Filippelli:** vamos.  
**Aurelio Saraiva:** os dois são réplicas. Tá vendo ali em cima que tem uma setinha?  
**Renato Filippelli:** Jesus, que vergonha que eu tô passando.  
**Aurelio Saraiva:** Tá vendo o balãozinho ali que é uma setinha?  
**Renato Filippelli:** Tô  
**Aurelio Saraiva:** Então se você deleta aí,  
**Renato Filippelli:** vendo.  
**Aurelio Saraiva:** deleta tudo. Mas assim, mas nesse caso aí, ô Renato, eh ele não afeta o refluxo, né?  
   
 

### 00:03:28

   
**Aurelio Saraiva:** Você é um mapa,  
**Renato Filippelli:** Sim, sim.  
**Aurelio Saraiva:** esse aí é só um diagrama de Tá.  
**Renato Filippelli:** Eu ia criar só uma caixa pra gente começar a desenhar. Era essa a minha  
**Aurelio Saraiva:** Ah, beleza. É,  
**Renato Filippelli:** intenção.  
**Aurelio Saraiva:** então realmente você tá bem ruim no Miro.  
**Marcelo Rodrigues (Marcelinho):** Acho que é frame, não é? Ali, ó. É mais embaixo, embaixo do lápis,  
**Aurelio Saraiva:** É frame.  
**Marcelo Rodrigues (Marcelinho):** mais em cima. Aí é põe  
**Aurelio Saraiva:** É isso aí. É brutal isso aqui,  
**Marcelo Rodrigues (Marcelinho):** canon ao vivo  
**Renato Filippelli:** É isto.  
**Marcelo Rodrigues (Marcelinho):** registrado. Vai lá.  
**Aurelio Saraiva:** gente.  
**Marcelo Rodrigues (Marcelinho):** Próxima próximos passos Renato estudar.  
**Renato Filippelli:** Mexer no miro. Boa. É esse convert  
**Aurelio Saraiva:** Tá, mas assim, para entender o refluxo ali, eh, tá claro para vocês como que aquele o fluxo de decisões de análise da LAP funciona?  
**Marcelo Rodrigues (Marcelinho):** Em em que sentido assim a estrutura você fala como os sistemas se comunicam.  
   
 

### 00:04:27

   
**Aurelio Saraiva:** É, não como o sistema se comunica, né? Mas como é que funciona toda essa parte aí de zone? Cria uma tarefa. Essa tarefa gera uma análise, a análise gera uma step, né?  
**Renato Filippelli:** Vamos começar por isso.  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** É, não ficou muito claro ainda não. Eu imaginei a step como  
**Aurelio Saraiva:** é que tá, é que tá um pouco, tá meio automático, tá ali o processo. Então  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Aurelio Saraiva:** deixa só um minutinho, deixa eu pegar meu, porque para entender o refluxo tem que começar por ali, gente. Ah, aqui deve estar um pouco desatualizado da última vez que eu mexi, mas tem que atualizar e atualizar mais vai servir pra gente. Tá, tá todo mundo vendo aí,  
**Renato Filippelli:** Sì.  
**Aurelio Saraiva:** tá? Eh, o que acontece, tá? Eh, só vamos lá. Dentro do orquestrador, né, em algum momento a gente vai ter uma vai ter uma uma guer zoning, tá? Não não não necessariamente precisa ser uma zone para startar uma análise manual, tá?  
   
 

### 00:05:56

   
**Aurelio Saraiva:** Poderia ser algo automático, inclusive, tá? Tipo, eh, poderia ter uma etapa que é exclusivamente manual, tá? Então, ou seja, saiu de uma etapa X, eu vou criar automaticamente uma etapa de backoffice, tá? Não necessariamente é obrigatório uma grade zone, tá? Eh, o normal é que a gente saia direto de uma gray zone, né? Eh, porque a gente quer eh derivar de uma processo manual para uma tarefa eh uma tarefa automática para uma tarefa manual, tá? Aí, o que que acontece? Quando o orquestrador ele criar lá uma uma tarefa, tá, do tipo backoffice, tá? Olha aqui, assim, isso aqui não necessariamente é análise, tá? Não é o que originou o backoffice. É quando essa tarefa de backoffice ela é criada, automaticamente um registro de análise é criado na LAP, tá? Sabe aqueles aquele hand point lá novo que eu que eu tinha criado lá? Autofim, ou seja, a gente vai criar uma análise, né, automaticamente que ela vai ficar pendente ali de uma de uma revisão. Isso é é o que a gente tá chamando de tarefas, tá?  
   
 

### 00:07:05

   
**Aurelio Saraiva:** Isso aqui é um processo automático dentro da LAP. Assim que eu crio um pend, automaticamente cria uma análise. E essa análise, inclusive, ela é vinculada, né? Ou seja, eu pego o ID da step, né, e vinculo naquela análise ali assim para ter referência, tá?  
**Marcelo Rodrigues (Marcelinho):** Mas antes disso, a gente tem uma tarefa automática, né,  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** geralmente, né, a gente tem uma automática que vai rodar essa análise. Ah, passa a análise e tal, opa, Greyzone, né? Aí o orquestrador escuta GRON e cria essa step de bex.  
**Aurelio Saraiva:** cria uma não vai criar uma tarefa do tipo backoffice,  
**Marcelo Rodrigues (Marcelinho):** Isso ele coloca como pend uma uma tarefa que é do tipo backofice,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Isso. E aí, eh, dentro da lap automaticamente, tá? não é algo que precisa ser feito. Eh, toda vez que eu crio uma tarefa do tipo backoffice pend, ele cria uma análise pend, tá? Isso é é automático nele processo, tá?  
   
 

### 00:08:05

   
**Aurelio Saraiva:** E aí é ele vai ele vai chamar o contexte aqui, né? É o nome da tarefa, ou seja, é o nome da tarefa que se eu tiver análise de vistoria manual, sei lá, né? Análise de vistoria backoffice, eu vou criar uma análise com contexto que vai usar o mesmo nome da step, tá? por padrão. Eh, eh, a gente cria aqui como created, tá? Ou seja, eu acabei de criar, significa que eu não tenho nenhuma ação sobre ela ainda. O code aqui vem o step idem o step type, tá? É isso que basicamente acontece. Toda vez que eu crio essa step de tipo de backoffice, ele cria essa essa análise. Esses outros campos aqui, a sourcer vai vir intern, né, automaticamente. Eh, e esses outros campos aqui, eles não vão existir nesse momento, ou seja, eles vão estar nulos. Por quê? Porque eu vou ter uma tarefa lá que vai est pendente, tá? Então, o estatus é criar a tarefa. Quando eu criar essa tarefa, ela vai aparecer lá no backoffice, tá?  
   
 

### 00:09:09

   
**Aurelio Saraiva:** tá lá na tarefa de backoffice, ou seja, uma tarefa de documento ali pendente. O consultor, quando ele entra nessa tarefa, ele pode ter a opção ali de atribuir essa a tarefa para mim, ou seja, ele pode ali, eh, digamos assim, eh, tipo,  
**Renato Filippelli:** Colocou o nome dele.  
**Aurelio Saraiva:** fazer uma carterização, tá? Quando ele clica nessa fazer uma carterização, a gente muda o status para pend, tá? Porque tá agora, agora sim tá pendente de análise. Uma vez, antes eu só tinha criado ela, agora ela tá pendente de análise. Eu começo a contar análises a partir desse momento porque agora eu já sei quem que é o consultor que vai atender, tá? Esse essa carterização hoje eh tá manual, tem um botão, mas ela poderia ser automática via carterização, tá? E aí quando a gente faz isso, automaticamente a gente faz esse assign aqui que a gente salva o usuário que acabou de de fazer a a atribuição. Ou seja, então aquela tarefa agora tá associada à aquela pessoa, tá? Quando a pessoa eh o consultor ele vai lá, ele faz análise, né?  
   
 

### 00:10:16

   
**Aurelio Saraiva:** Tudo que ele precisa fazer, né? Ele ele precisa aprovar, rejeitar. Aqui não tá, mas eh ter ociar, tá? Então ele pode fazer uma dessa uma dessas três alternativas aqui. E aí, beleza, junto com penci ele vai mandar motivo, vai mandar algumas outras atribuições, né, algumas informações adicionais. Tudo isso vai aqui dentro de anal, né? E e isso é persistido ali, ou seja, quem que fez a análise, né? E qual que é o resultado, qual que é o parecer dela, tá? Paraegar o LAP. Quando a gente faz o a provo de reject ou o pendenciar, né, de uma tarefa, eh, o consultor não tem que fazer nada para seguir, tá? Automaticamente essa análise, ela vai criar uma step concluída. Agora ele vai pegar a mesma step que ele criou ali, tipo, com o mesmo exequi type, o mesmo específico ali o name dela, né? E ele vai criar agora uma tarefa dizendo lá, ó, tarefa concluída ou step concluída, tá? Então, quem conclui a step é a própria LAAP e quem cria a análise é a própria a LAP também.  
   
 

### 00:11:32

   
**Aurelio Saraiva:** Então, esse processo também é amarrado ali, tá? Tá claro até aqui?  
**Renato Filippelli:** Só uma pergunta. Você fala que a LAAP que é responsável hoje já tá assim.  
**Marcelo Rodrigues (Marcelinho):** Что?  
**Renato Filippelli:** É, já tá,  
**Aurelio Saraiva:** Já, já, já tá assim, tá?  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** Então, se você acessar via postm aí, tá? eh criou uma manualmente uma step lá de de backoffice, tá? Você vai ver que automaticamente se você bater no end point de análise vai ter uma vai ter uma análise  
**Renato Filippelli:** Вот.  
**Aurelio Saraiva:** criada lá, tá? E se você acessar o end point de aprovar ou rejeitar a análise, tá? Eu vou abrir aqui para vocês verem. Hum. Ó, eh, se vocês chamarem, por exemplo, o end point de approve aqui, né? Beleza? Aí você manda aqui as análises, né? tudo que precisa fazer. Eh, ele automaticamente esse end point ele vai criar uma step com o mesmo nome que originou ela, marcar ela como concluter, ou seja, eu vou delegar aí, nesse caso, vai delegar automaticamente pro orquestrador e o orquestrador, né, vai decidir a próxima etapa, tá?  
   
 

### 00:12:46

   
**Aurelio Saraiva:** Tá claro até aqui?  
**Marcelo Rodrigues (Marcelinho):** Sim, mas ele coloca o resultado lá, né?  
**Aurelio Saraiva:** Tá,  
**Marcelo Rodrigues (Marcelinho):** Se é a proved, ele troca lá o step para proved também,  
**Aurelio Saraiva:** isso, isso. Ele ele replica como profe lá,  
**Marcelo Rodrigues (Marcelinho):** o clique,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Isso aí ele replica corretamente.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Aí dá como concluído, mas ele fala como tipo approv reject ou gron, tá? Para para orquestrador seguir.  
**Marcelo Rodrigues (Marcelinho):** Ещё  
**Aurelio Saraiva:** E aí ele salva também lá no reference ID, eu acho, ou reference code, não lembro agora que que que tinha lá no step, o ID da análise que originou aquela aquele resultado, tá? Se a gente quiser saber cruzar mais rápido a informação, tá? Eu sei exatamente qual foi a análise que tem o resultado final, né? Por quê? Tá? Eh, porque lá só vai ter o resultado final, né? Agora, se eu quiser saber por que o qual que é o motivo, né?  
   
 

### 00:13:32

   
**Aurelio Saraiva:** O motivo que o consultor declarou ali, né? Os detalhes item por item, né? Eu vou só vou saber dentro da análise, tá? A Step não tem essa informação.  
**Renato Filippelli:** a nível de orquestrador, nessa parte ele só precisa entender o resultado final, né, como está hoje. Na verdade, ele não pode mais, não vai poder mais ignorar Gone e e rejeitado. Rejeitado não sei, vamos falar de Gorzone. Não vai não vai mais trabalhar em cima do status Gone, vai entrar essa camada que é essa análise e aí ela vai derivar um aprovado ou rejeitado e o orquestrador continua, né?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** He.  
**Marcelo Rodrigues (Marcelinho):** Ao invés de descartar o lead, ele vai criar uma tesque nova de desse tipo aí eh backoffice como  
**Renato Filippelli:** Ele vai criar uma tarefa de becs,  
**Marcelo Rodrigues (Marcelinho):** pending, que aí vai dar início a essa análise aí,  
**Renato Filippelli:** tá?  
**Marcelo Rodrigues (Marcelinho):** né, que ela explicou.  
**Renato Filippelli:** Pá, é, não tinha pulado essa parte. Para mim ele ia direto pro, ele ia ignorar, mas ele precisa criar, né?  
   
 

### 00:14:40

   
**Marcelo Rodrigues (Marcelinho):** Isso é ele é que eu falei antes dela, né, que a gente tá na tava falando depois já chegando no momento depois,  
**Renato Filippelli:** Mm.  
**Marcelo Rodrigues (Marcelinho):** mas a primeira parte ali na no orquestrador é isso, chega, vai ter uma análise provavelmente automática, né, geralmente a gente aqui depende da modelagem, né, mas geralmente vai ter uma automática, né, essa automática verifica alguma coisa falando, não dá para seguir GR zone manda Greyzone,  
**Renato Filippelli:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** o orquestrador recebe esse GR zone. vai lá e cria uma beca pending. E aí que a LAP entra aqui e completa esse backofice depois que a pessoa atua, né, que pode aprovar, rejeitar, né?  
**Renato Filippelli:** Aí a LAP vai também escutar esse evento e vai ter que completar o outro a, na verdade vai completar o backoffice com o resultado do que o usuário selecionou e a original  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Renato Filippelli:** também.  
**Marcelo Rodrigues (Marcelinho):** isso. Ele vai completar a backfice isso. A step backofice isso. Ele completa essa análise aí que ele criou e o step backofice que originou essa análise  
**Renato Filippelli:** So  
   
 

### 00:15:40

   
**Marcelo Rodrigues (Marcelinho):** aí. Aí o orquestrador escuta de novo e continua,  
**Aurelio Saraiva:** Tá claro isso?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Mas a gente não edita, por exemplo, quem originou o backofice, né? Quem originou backofice é o estado final dela, tá lá, né?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** para isso.  
**Aurelio Saraiva:** Tá aqui é que eu acho que a gente entra no processo de de  
**Renato Filippelli:** Oh.  
**Aurelio Saraiva:** refluxo, né? Por quê? Porque dependendo da tarefa, dependendo da situação do da análise, né? Eu posso eu posso ter uma tarefa de backoffice, tá? Que ela foi derivada como uma groning também, tá? Aí a se vai grone ou se a gente pode botar outro outra outro tipo de status, tá? Não necessariamente, tá?  
**Marcelo Rodrigues (Marcelinho):** Mhm.  
**Aurelio Saraiva:** Mas eu posso deligar como se fosse o o pendencial, tá? que é eh o consultor que fez a análise de documento da CNH do cliente falou  
**Marcelo Rodrigues (Marcelinho):** M.  
   
 

### 00:16:34

   
**Aurelio Saraiva:** o seguinte: "Olha, eu não consigo, o documento tá desfocado, eu não consigo nem dizer se é fraude, se não é aceito, se nada. O documento é desfocado." Então ele vai marcar lá, aí vai ter aqui na informação que o o documento foi rejeitado, né? Foi rejeitado, não, foi penciado por causa aqui, tá desfocado, tá? E aí isso vai derivar uma step lá que é com status em aberto ainda. Ou seja, aí nesse caso, né, a gente vai ter que criar uma novamente uma step eh uma step de coleta de documento pro cliente preencher novamente o documento para que ele possa seguir. Aí entra aí entra no fluxo novamente, né? Aí ele preenche o documento, aí depois roda talvez uma política, né? se for o caso, né, e assim por diante, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum. É que nasceu o refluxo,  
**Aurelio Saraiva:** Aí que nasce o refluxo. Agora,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** o desafio disso aí é como deixar esse negócio sem fácil da manutenção, né? E principalmente, né, que ele não seja tratado, né, como um edase de pô um bug no na esteira, né?  
   
 

### 00:17:48

   
**Aurelio Saraiva:** Esse que é o ponto importante, né? Eh, tipo, refluxo não é um bug, né? como é tratado hoje em alto em alto refim,  
**Marcelo Rodrigues (Marcelinho):** Exato. É o que que eu imaginei olhando até como funciona o temporo,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** é que assim, aí tem a parte do orquestrador, né? Eu imaginei a princípio o refluxo, né? o step lá como reflow, mas aí muda um pouquinho porque tem análise aqui. A gente precisa só definir esse modo aí, acho que fica mais claro que nem você falou, né? Pendenciar a  
**Aurelio Saraiva:** É, assim, é, eu eu não sei, eu não sei se tem uma análise novamente, tá? Eu tô, eu sugeria um, por exemplo, ali, ah, beleza,  
**Marcelo Rodrigues (Marcelinho):** mais.  
**Aurelio Saraiva:** depois que o cliente faz o pil novamente documento, eu poderia rodar uma análise de de política novamente, né? E aí, então, eh, a política poderia às vezes aprovar, ou seja, eu nem mando pro consultor, ou eu poderia novamente delegar para Margaron,  
   
 

### 00:18:36

   
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** É, é que é que acho que tem que ficar bem direcionado para não ficar genérico assim, né? Tipo,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** para para não ficar eh dupla interpretação, né? Nesse fluxo. Eu acho que se o o consultor ele falou penciar, acabou penciar, né? Não tem porquê. que o consultor é meio que a última palavra, é a o que a gente tem de recurso mais avançado é o consultor. Eu entendo, ele é melhor do que uma política. Se ele falou que é para pendenciar, pendenciar e já era. Ó, caiu penciar, vamos jogar para trás. Aí o ponto que eu fico em dúvida é se a gente vai precisar relacionar, eu entendo que é um step relacionado, né? Aqui a gente começa a ter uma ligação no outro, porque esse step ele é referente a uma tarefa ou uma ou mais tarefas, né? Não sei se mais sempre um para um,  
   
 

### 00:19:31

   
**Aurelio Saraiva:** Não é sempre perão.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Pronto,  
**Marcelo Rodrigues (Marcelinho):** Eh, será que a gente deveria ter um cadastro que relaciona isso?  
**Aurelio Saraiva:** pronto.  
**Marcelo Rodrigues (Marcelinho):** Eh, qual tarefa de backoffice, eh, sobre qual item eu tô atuando pra gente fazer essa  
**Aurelio Saraiva:** Como assim? Porque já tem essa informação, né?  
**Marcelo Rodrigues (Marcelinho):** reabertura?  
**Aurelio Saraiva:** Aqui.  
**Marcelo Rodrigues (Marcelinho):** Tem na análise, né?  
**Aurelio Saraiva:** Isso. A análise já tem essa esse vínculo, né? E a step E a step, o resultado da step tem o vínculo da  
**Marcelo Rodrigues (Marcelinho):** É que acho que isso de certa forma vai ficar duplicado lá na modelagem do orquestrador,  
**Aurelio Saraiva:** análise.  
**Marcelo Rodrigues (Marcelinho):** né? Porque quando ele perceber que essa step virou pendenciada, opa, eu vou precisar reabrir a outra. Então ele sabe que indiretamente que essa aqui é relacionada com aquela outra.  
**Aurelio Saraiva:** Ah, tá. Não, mas mas eu acho que esse esse eu acho que é um ponto importante.  
   
 

### 00:20:29

   
**Aurelio Saraiva:** Eh, eu não eu não reaberiria aquela, né? Eu criaria uma nova step, né? Novamente assim, não necessamente reabrir,  
**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Isso não é conceitualmente realmente não existe reabrir.  
**Aurelio Saraiva:** Tá isso é.  
**Marcelo Rodrigues (Marcelinho):** É sempre um step novo, né?  
**Aurelio Saraiva:** E aí o que o que eu acho que talvez deveria ter ali na step, ô Marcelinho, era que pudesse ter alguma sinalização que é uma reabertura, ou seja, como vocês sabem,  
**Marcelo Rodrigues (Marcelinho):** Reflow,  
**Aurelio Saraiva:** para que o orquestrador saiba lidar corretamente com esse cenário,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Mas aí ele vai precisar, porque eu entendi que se você pendar isso daí, quem vai criar a step é o orquestrador, então ele já tá sabendo que é um refluxo, né? A tarefa de pendar já indica pro orquestrador que tem um refluxo.  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** A princípio eu tinha pensado nisso, né? Joga um reflow lá direto na tesque e ele  
   
 

### 00:21:20

   
**Aurelio Saraiva:** Ah, não, mas é que assim, mas o ponto é quando você eh quando você precisava criar duas steps de  
**Marcelo Rodrigues (Marcelinho):** reabre.  
**Aurelio Saraiva:** coleta de documento pro cliente. Então, o cliente ele vai aparecer uma step para ele, coleta de documento, tá? que ele já foi concluída, por mais que ele foi ela foi rejeitada mais à frente, né? E aí eh você pode ter alguma algumenciar que crie novamente a step de coleta de documento.  
**Marcelo Rodrigues (Marcelinho):** Isso  
**Aurelio Saraiva:** Ou seja, aí lá na timeline eu vou ter duas steps ali,  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Aurelio Saraiva:** só que uma ocorreu no primeiro fluxo normal e outra ocorreu logo após uma uma tarefa de backofice penciada, né?  
**Marcelo Rodrigues (Marcelinho):** Isso é é que realmente assim, tecnicamente não tem nem como reabrir uma tarefa, né? É sempre criar uma nova, né? O step lá a gente altera para aquele outro status lá novo dele e ele fica assim, né? Ou você vê com uma tarefa diferente, um step novo, não, né? É o mesmo step que a gente  
**Aurelio Saraiva:** É, eu acho que é o mesmo step.  
   
 

### 00:22:16

   
**Aurelio Saraiva:** Eu não não complicaria ali do tipo,  
**Marcelo Rodrigues (Marcelinho):** tá  
**Aurelio Saraiva:** vamos criar uma uma nova nomenclatura ali, porque isso vai complicar inclusive pro frontend.  
**Marcelo Rodrigues (Marcelinho):** é, então fica ruim, né? Mas eu entendi, tipo, seria interessante para sinalizar, não tanto não pro orquestrador, mas pro componente. Às vezes eu quero falar assim: "Ah, no front end eu quero mostrar lá, ó, isso aqui, ó, tá pendente, né? Não é uma um envio novo que você não fez.  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** Aí de mostrar aquela pendência  
**Aurelio Saraiva:** talvez alguma coisa.  
**Renato Filippelli:** Boa. Para isso, eh, aí essa análise ela sempre deriva para um step, então a gente precisa ter a premissa que todas as ações de usuário tem uma política executando a parte para ela, né? Que que isso quer dizer?  
**Aurelio Saraiva:** Não necessariamente eu preciso de uma política, tá, Renato? Eu assim, eu posso ter uma, eu posso ter o orquestrador fazendo todo o processo sem política.  
**Renato Filippelli:** документовско  
**Aurelio Saraiva:** Eu posso simplesmente, ó, o cliente mandou o documento, eu abro uma tarefa de backoffice.  
   
 

### 00:23:16

   
**Aurelio Saraiva:** Cliente fez biometria, eu abro uma tarefa de backofice. Assim, eu poderia criar tarefa de backoffice sem uma  
**Marcelo Rodrigues (Marcelinho):** É verdade. É que tô olhando muito autoec,  
**Aurelio Saraiva:** política.  
**Marcelo Rodrigues (Marcelinho):** por isso que eu induzi a isso. Mas se você nem tem a tarefa automática, você essa tarefa aqui só dá para fazer manual, você já abre direto,  
**Aurelio Saraiva:** É o que vai acontecer muito em Rome,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** por exemplo. Home, eu vou mandar direto com uma tela manual nova, não vai ter política rodando,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** não tem o R para validar um documento,  
**Renato Filippelli:** Eu  
**Marcelo Rodrigues (Marcelinho):** por exemplo. Putz, já manda direto, né?  
**Aurelio Saraiva:** Não,  
**Marcelo Rodrigues (Marcelinho):** Eh, isso aí, olhando vocês têm mais algum tópico desse? Eu tava pensando a gente entrar um pouco mais no orquestrador ali.  
**Aurelio Saraiva:** não era mais ver se eu compreendi esse esse workflow aqui, né? Senão pode entrar.  
   
 

### 00:24:01

   
**Renato Filippelli:** tenho mais Uma dúvida. Esse é rápido. Eh, é possível, a gente vai possibilitar solicitar coleta de informações de usuário eh mais de uma coleta de mais de um tipo de coleta. Por exemplo, eu tô analisando alguma pelúdica final e eu quero derivar a coleta de biometria do cometoscopia de novo. Então aí entra no cenário de N, né? Não, um para um.  
**Aurelio Saraiva:** Isso entra, tá? Pode, mas assim, cada uma delas dá uma tarefa separada, que inclusive elas pode ser concluída por pessoas diferentes.  
**Renato Filippelli:** Mas se, mas assim, vamos pensar que a gente só tem uma uma análise. É que eu tô com a cabeça muito em política.  
**Aurelio Saraiva:** Угуm.  
**Renato Filippelli:** Esse acho que é o meu ponto. Hoje a gente tem uma política final que olha tudo, mas na verdade o que a gente tem que talvez dar um passo para trás é começar na no que o usuário preenche e a gente possibilitar, como você como você falou, que não necessariamente depende de uma política para fazer uma análise de uma informação que o cliente preencheu, né? Então, no caso de biometria, por exemplo, a gente não tem uma política no direto, só no final que a gente vai poder descobrir alguma coisa, numa análise final, que é de formalização, por exemplo, ali, ele poderia criar duas etap duas novas solicitações numa só, né?  
   
 

### 00:25:28

   
**Renato Filippelli:** Eu, e eu Renato tô analisando o a política final e eu quero penciar duas coisas. Eu quero pendar que ele me mande o comprovante de endereço e a biometria de novo.  
**Aurelio Saraiva:** Mas é que você não é que não vai ter uma tarefa eh política de contrato, né? Eu sempre vou ter tarefas muito mais orientadas a contexto muito bem delimitado. Ou seja, eu tenho uma tarefa de análise de documento de identidade, eu tenho uma tarefa de biostoria, uma tarefa de comprovar de renda, uma tarefa de endereço, né? Eh, eu sempre tenho tarefas muito muito direcionadas e não uma tarefa eh análise de política de contrato. Por quê? Porque não é uma derivação de política de contrato, né? Então assim, eu posso ter uma política big bang lá no final, só que eh essa política big bang, ela no máximo ela poderia talvez delegar para uma uma decisão final ali, né, de uma tarefa de, sei lá, análise de risco, sabe? Só que essa análise de risco, provavelmente ela seria uma tarefa final, assim, ela não teria um penciar,  
**Renato Filippelli:** Eh, B ou racha,  
**Aurelio Saraiva:** né?  
   
 

### 00:26:38

   
**Aurelio Saraiva:** É, vai racha porque já passou pelas etapas anteriores,  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** Não,  
**Marcelo Rodrigues (Marcelinho):** fazer.  
**Renato Filippelli:** perfeito.  
**Marcelo Rodrigues (Marcelinho):** Mas eu  
**Renato Filippelli:** Eh,  
**Aurelio Saraiva:** Tipo,  
**Renato Filippelli:** mas aí no ponto o que a gente precisa de novo ter como premissa são todas as etapas de usuário.  
**Marcelo Rodrigues (Marcelinho):** acho  
**Renato Filippelli:** A gente conseguir mapear isso quando for implementar essa essa solução, né? Hoje biometria a gente não tem.  
**Aurelio Saraiva:** não, não, mas é que assim, que eu dei um exemplo de biometria, né, mas eh pelo pelas análises ali assim, a gente não precisa de uma tarefa de biometria. Se a biometria foi rejeitada, rejeitou, né?  
**Renato Filippelli:** M.  
**Aurelio Saraiva:** A gente não tem ali uma uma tarefa de biometria, mas eu tenho uma tarefa de endereço, de vistoria, sabe? O ponto é nem tudo que o usuário preenche vira uma vira uma vira uma necessariamente uma política ou necessariamente vira uma tarefa, né? Isso vai dependendo do do fluxo, né? Que é que a gente vai adotar na esteira.  
   
 

### 00:27:29

   
**Marcelo Rodrigues (Marcelinho):** Exato. Mas eu acho que o ponto do Renato é muito bom. Será que a gente vai conseguir fazer sempre esse um para um? Eu tenho dúvida, viu? Porque, por exemplo, eu lembro que tá numa conversa forte lá do time que tá levantando, acho que foi a Érica, né, que tá puxando isso, eh, motivos de refluxo. E aí tem uma planilha lá que eles tinham 900 itens de refluxo e agora eles estão enxugando, falando: "Não, vamos reduzir isso aqui para entender porquê, porque tem algumas coisas duplicadas e  
**Aurelio Saraiva:** Ah, não, mas isso ali não é o motivo assim.  
**Marcelo Rodrigues (Marcelinho):** tal".  
**Aurelio Saraiva:** Ali tem agrupamento, tá? Ali, por exemplo, eu tenho uma motivos agrupados por vistoria, documento, eh, renda, né? E isso ali eh vai virar um dropdciamento, ou seja, dentro da tarefa de documento, eu vou penciar aquele documento com um daqueles itens de motivo de refluxo.  
**Marcelo Rodrigues (Marcelinho):** Isso. Mas, por exemplo, o formalização não olha um item só.  
   
 

### 00:28:25

   
**Marcelo Rodrigues (Marcelinho):** Formalização é como se fosse o goleiro. Ele vai passar um pente fino. Tem alguma coisa estranha aqui. Vou passar um pente fino. Ih, olha, peguei esse item. E se eu na política, por exemplo, de repente não pegou e ele viu, preciso ajustar a política. Eu não poderia colocar pendar mais de um item.  
**Aurelio Saraiva:** Ele só consegue penciar o item, por exemplo, se ele se a pessoa é que é que muda muito A forma como eu trabalho hoje é ali, sabe?  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Aurelio Saraiva:** Hoje o pessoal pode pegar uma tarefa e olhar de ponto a ponta e resolver tudo, né? Aqui foi desenhado para ser individual, né? Ou seja, eu tenho uma tarefa que é exclusivamente vistoria, sabe? Que que a pessoa vai ter, ela vai ter acesso somente a informação de vistoria e talvez o resultado da política de vistoria. Não, ela não vai analisar eh informações se o documento do cliente tá eh eh fraudado.  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** Ela não vai analisar se a biometria do cliente bate com a foto.  
   
 

### 00:29:16

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Não é responsabilidade dela, não é responso dela resolver. Ponto dela verificar se a vistoria bate com as informações que estão ali e a análise, ou seja, ela conclui aquela tarefa, pega a próxima, tá? Não significa que a gente não possa ter a mesma pessoa atuando em várias tarefas.  
**Marcelo Rodrigues (Marcelinho):** F.  
**Aurelio Saraiva:** Tá? Só que mesmo que eu tenha a mesma pessoa no baixo da tarefa,  
**Marcelo Rodrigues (Marcelinho):** Mm.  
**Aurelio Saraiva:** ela conclui uma tarefa e pega outra. Conclui uma tarefa e pega outra. Conclui uma tarefa e pega outra. Nunca é tudo ao mesmo tempo. E pô, a própria interface já bloqueia isso, ou seja,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** eu tenho uma tarefa de vistoria. Concluí ela. Eu quer eu preciso do meu julgamento frio ali sobre vistoria. Próxima tarefa.  
**Marcelo Rodrigues (Marcelinho):** Tira o viés,  
**Aurelio Saraiva:** Preciso do meu julgamento frio sobre sobre documento.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Documento, né?  
   
 

### 00:30:07

   
**Aurelio Saraiva:** Quem vai decidir se as coisas batem ou não bate é a política final lá ou é a a o orquestrador que diz: "Olha, beleza, a pessoa aprovou vistoria, aprovou documento, aprovou renda, segue o fluxo.  
**Marcelo Rodrigues (Marcelinho):** Entendi. É, tira um pouco do viés também, né? Ah, será que é fralde? não sei o quê e acaba até tendenciando em outro  
**Aurelio Saraiva:** Isso que assim assim nada impede, tá, que a pessoa, por exemplo, eu tô analisando vistoria, tá? Aí ela tá olhando algumas informações ali e quer saber se o veículo tá batendo com a com o proprietário. Sim, ela ela pode ir lá nas políticas, né, que executou outras análises, né, ela pode complementar, buscar mais informações na análise tranquilamente, sabe? Só que ela ela não pode chegar lá e dizer assim: "Ah, olha, eh, o nome da pessoa não tá batendo novamente aqui, não tá não não é motivo para ela dizer o seguinte: "Olha, eh, comercial, abra uma pendência para coletar o documento do cliente novamente." Não, ela só ter que, nesse caso, rejeitar o documento de vistoria porque não bate com com documento.  
   
 

### 00:31:17

   
**Aurelio Saraiva:** Ela não consegue abrir uma uma pendência, né, para coletar um documento que é fora do escopo daquela tarefa. muda, muda bastante, tá? Porque eh quando a gente começar a colocar os agentes de A para fazer essas análises aí, cara, é tarefas muito pontuais, cara. Análise de vistoria, análise de de documento e não uma análise de tudo, né? Ou seja, né?  
**Marcelo Rodrigues (Marcelinho):** Exato. Porque senão não dá certo, né? É verdade.  
**Aurelio Saraiva:** Senão não dá certo,  
**Marcelo Rodrigues (Marcelinho):** Bem pensado.  
**Aurelio Saraiva:** né? É muito complicado. Eu inclusive, né, o modelo que tá sendo proposto aqui,  
**Marcelo Rodrigues (Marcelinho):** É.  
**Aurelio Saraiva:** né? Eh, eu poderia ter um time especializado em vistoria. Eu não preciso ter um time de formalização. E aí que tá. E no final a gente chama sempre de formalização, mas não é formalização. Formalização, a única coisa que formalização faz é analisar o contrato final lá de a última política.  
   
 

### 00:32:06

   
**Aurelio Saraiva:** Deveria ser eles, né? Só só para só que eu não precisaria chamar de formalização um time que valida essa vistoria, tá? OK. Eu não deveria ter um time de formalização para analisar se a renda tá OK, tá? Esse aí, na verdade, é uma etapa, é como se fosse um time de auditoria.  
**Marcelo Rodrigues (Marcelinho):** É, é por isso que eu chamo de goleiro, né? Eles olham tudo, né?  
**Aurelio Saraiva:** É, hoje,  
**Marcelo Rodrigues (Marcelinho):** Tenta pegar tudo.  
**Aurelio Saraiva:** hoje eles olham tudo,  
**Marcelo Rodrigues (Marcelinho):** Não sabe onde que vai pegar, vai olhar, tenta analisar  
**Aurelio Saraiva:** entendeu? Então assim,  
**Marcelo Rodrigues (Marcelinho):** tudo.  
**Aurelio Saraiva:** por isso que eh sempre vai ter uma tarefa de um para um nesse caso,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** sabe?  
**Marcelo Rodrigues (Marcelinho):** É ótimo. Esse é um ótimo ponto da gente lembrar desse ponto de agente, da gente ser a a ar first, né? A gente fala, né?  
**Renato Filippelli:** Menos é mais.  
   
 

### 00:32:50

   
**Renato Filippelli:** Só vai olhar que tem que olhar.  
**Marcelo Rodrigues (Marcelinho):** Ótimo.  
**Aurelio Saraiva:** Só vai olhar, tem que  
**Renato Filippelli:** Boa.  
**Aurelio Saraiva:** olhar.  
**Renato Filippelli:** Eu vou pedir desculpa,  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
**Renato Filippelli:** mas a gente tem uma agenda 1:30. Eu preciso sair, senão eu não consigo almoçar.  
**Aurelio Saraiva:** Ah, é,  
**Renato Filippelli:** Aí,  
**Aurelio Saraiva:** eu também tenho ali.  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** Eu preciso vou lá comer alguma coisa também.  
**Renato Filippelli:** aí, Marcelinho, você acha que a gente continua na semana que vem ou você acha que puxa uma para essa semana? Tentou imagina com você ia falar de um tema aqui,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renato Filippelli:** né? A gente acabou  
**Marcelo Rodrigues (Marcelinho):** é, é que amanhã não vou porque eu vou ter que ir lá para Teresina.  
**Renato Filippelli:** não.  
**Marcelo Rodrigues (Marcelinho):** Aí essa semana acho que vai ter quinta também é feriado, né?  
**Renato Filippelli:** Ixe, é  
**Marcelo Rodrigues (Marcelinho):** Então acho que dá pra gente deixar pra próxima. Qual coisa manda assícolo lá,  
   
 

### 00:33:26

   
**Renato Filippelli:** verdade.  
**Marcelo Rodrigues (Marcelinho):** porque que eu tava pensando só rapidinho e o orquestrador, a gente não fazer no fluxo desenhado, fazer como se fosse um subworkflow para refluxo, sabe? algo nesse sentido.  
**Renato Filippelli:** Porque aí fica agnóstico a a produto, né?  
**Marcelo Rodrigues (Marcelinho):** Isso que agnóstico a produto e ele não é não necessariamente assim, na verdade é mais no desenho assim porque ele não sabe quando que vai ter o refluxo assim, esse é o ponto, né? Mas depois a gente entra no detalhe  
**Aurelio Saraiva:** Uhum. Tá, mas assim,  
**Marcelo Rodrigues (Marcelinho):** ali.  
**Aurelio Saraiva:** é, o que eu recomendo para vocês, dá uma olhadinha nos points de análise, tá?  
**Renato Filippelli:** Чё?  
**Aurelio Saraiva:** faz os testes ali para vocês ver assim,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** cria as step, ele vai criar análise e vocês conseguem aprovar, rejeitar e e ver as step criadas, né?  
**Marcelo Rodrigues (Marcelinho):** Boa. Ótimo. Uhum. Fechou.  
**Aurelio Saraiva:** Show.  
**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.  
**Renato Filippelli:** Valeu,  
**Marcelo Rodrigues (Marcelinho):** Vamos  
   
 

### A transcrição foi encerrada após 00:34:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
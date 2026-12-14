# ð Observações  

 mai. 19, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MTlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?usp=drive_web&tab=t.j3r2skexqo0y) 

  
  

### Resumo

Reunião de alinhamento técnico sobre CCB, fluxos de reestruturação e ajustes de cronograma com planejamento operacional.  
  
**Desafios operacionais da CCB**  
A ausência de automatização na reestruturação da Cédula de Crédito Bancário exigirá seleção manual de contratos. A equipe manterá o endpoint de identificação de contratos disponível temporariamente.  
  
**Falhas técnicas e integrações**  
Falhas de iframe em ambiente de stage e erros de concorrência dificultam a implementação. Uma análise técnica aprofundada foi definida para resolver limitações na estrutura de cartões.  
  
**Planejamento e cronograma**  
A reunião de planejamento foi remarcada para revisar o roadmap do 2 trimestre. Houve consenso sobre a necessidade de alinhar o cronograma devido à ausência de membros.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Ajustar card painel: Verificar com Guilherme como exibir a tarefa do backoffice no painel de acompanhamento.
  - \[Renata Dias Batista, Natan Rodrigues De Oliveira\] Testar ClickSign: Realizar testes de integracao para resolver problemas no ambiente de staging.
  - \[Guilherme Malinski\] Desenhar fluxo: Criar diagrama no Miro detalhando o cenario de CCB mae e processos relacionados ao banquinho.
  - \[Guilherme Malinski\] Contatar time banking: Solicitar apoio do pessoal do banquinho para atender as demandas tecnicas mapeadas.
  - \[O grupo\] Realizar planning: Executar reuniao de planejamento das 3 as 4 horas para revisar fluxos, entregas e roadmap do segundo trimestre.

  
  

### Detalhes

  - **Complexidade da Parametrização de Reestruturação**: Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza discutem os desafios da reestruturação da Cédula de Crédito Bancário (CCB), observando que a ausência de regras de negócio automatizadas exigirá que o cliente selecione manualmente quais contratos serão reestruturados, resultando em uma carga operacional mais elevada ([00:00:00](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.g1b2amfr5ewt)).
  - **Implementação de Endpoint para CCB Mãe**: Natan Rodrigues De Oliveira propõe a criação de um endpoint para identificar todos os contratos vinculados a uma CCB mãe. Maicon Barbosa Fiuza destaca que nem todas as CCBs antigas possuem o identificador "Plataforme", e a equipe concorda em manter o endpoint disponível para consulta enquanto a solução técnica definitiva é definida ([00:02:48](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.h74v1b25hxmz)).
  - **Daily e Status de Tarefas de Maicon Barbosa Fiuza**: Maicon Barbosa Fiuza informa a conclusão de ajustes solicitados por Natan Rodrigues De Oliveira e a finalização da tarefa de documentos. Maicon Barbosa Fiuza relata dificuldades em visualizar um "spike" de backoffice no painel do JIRA, e Natan Rodrigues De Oliveira esclarece que os cartões não aparecem se estiverem com status de "backlog", recomendando a alteração para "to do" ([00:05:07](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.fmz2ojva06fe)).
  - **Desafios do Iframe e Integrações - Renata Dias Batista**: Renata Dias Batista reporta falhas na implementação do iframe em ambiente de "stage", especificamente problemas de comunicação entre o PSP e o SGM, além de erros de concorrência de filas. Também são mencionadas dificuldades na validação de dados com o ClickSign, o que levou Natan Rodrigues De Oliveira a se comprometer a auxiliar nos testes durante o período da tarde ([00:05:58](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.963cd8wy76up)).
  - **Análise Técnica dos Segmentos de Contrato**: Natan Rodrigues De Oliveira detalha um entrave técnico em que a estrutura de CCB mãe está configurada apenas para cartões com o tipo de "top-up" específico, o que impede a execução de desembolsos ou a quitação de outros tipos de contrato. É definida a necessidade de aprofundar a análise técnica em conjunto com a equipe do banquinho ([00:06:55](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.xvgqw0b58gw4)).
  - **Planejamento e Capacidade da Equipe**: Guilherme Malinski planeja uma reunião para revisar o fluxo de trabalho através de uma planilha e desenhos no Miro. O grupo expressa preocupação com o cronograma de entregas até o fim de junho, considerando a ausência programada de duas semanas de Maicon Barbosa Fiuza e a necessidade de alinhar esforços com a equipe do banquinho ([00:08:08](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.lwaqafqs5xyh)).
  - **Ajuste da Reunião de Planejamento**: Henrique Luiz Sousa e Guilherme Malinski concordam em realocar a reunião de planejamento para hoje, entre as 15h e as 16h. O objetivo é revisar o roadmap do segundo trimestre, os fluxos de CCB mãe, débitos e garantidores ([00:10:27](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.p7rpfmaypaky)).
  - **Escopo de Renegociação**: Guilherme Malinski questiona se a mudança na data de vencimento impactaria o projeto de contratos. Natan Rodrigues De Oliveira esclarece que essa funcionalidade refere-se a renegociações e, portanto, não faz parte do escopo atual ([00:11:28](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.t64nn6yftryq)).
  - **Encerramento da Reunião**: Maicon Barbosa Fiuza comunica à equipe que terá uma folga no dia seguinte, sendo liberado pelos demais participantes após a finalização da pauta ([00:11:28](https://docs.google.com/document/d/1utUQmNbZTYP6d-NH__FB_FZNdsquAmanLywBB7Y-xdk/edit?ouid=108913238464406425154#heading=h.t64nn6yftryq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=H2lHJbL8dq9BcQgvesb6DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 19 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** Não vem com sorrisinho não.  
**Maicon Barbosa Fiuza:** Mano,  
**Natan Rodrigues De Oliveira:** Não vem com esse teu sorrisinho não, tá? Pelo amor de Deus.  
**Maicon Barbosa Fiuza:** que defão, caraca.  
**Natan Rodrigues De Oliveira:** Caraca, velho. Ô, mas aquilo aquilo que a Gabi comentou de ser parametrizável no me deu uma dor de cabeça,  
**Maicon Barbosa Fiuza:** Humum.  
**Natan Rodrigues De Oliveira:** velho.  
**Maicon Barbosa Fiuza:** Porque poxa, se tiver que te dar esse desligar esse negócio assim do nada deu um  
**Natan Rodrigues De Oliveira:** Nó, pelo amor de Deus.  
**Erika Miwa Takahama:** Bom  
**Maicon Barbosa Fiuza:** susto.  
**Natan Rodrigues De Oliveira:** E aí,  
**Erika Miwa Takahama:** dia.  
**Natan Rodrigues De Oliveira:** Érica sobrevivendo ao presencial?  
**Erika Miwa Takahama:** Tá difícil.  
**Maicon Barbosa Fiuza:** A dor na voz.  
**Erika Miwa Takahama:** Tá um clima assim cinzento que dá vontade de ficar em casa fazendo nada assim. Esse é o pior pior momento para estar no presencial.  
**Natan Rodrigues De Oliveira:** Obrigade.  
**Renata Dias Batista:** Oj, ai.  
**Erika Miwa Takahama:** Jaí,  
**Natan Rodrigues De Oliveira:** E aí?  
**Maicon Barbosa Fiuza:** Yeah.  
**Natan Rodrigues De Oliveira:** Porque é fácil, quando chega uma proposta de reestruturação, é fácil a gente só pegar a CCB do cartão de crédito e não mandar pro banquinho, né, para ser quitada.  
   
 

### 00:01:35

   
**Natan Rodrigues De Oliveira:** Mas como vai ter que ser via parametrização, dá um pouquinho mais de dor de cabeça, né?  
**Maicon Barbosa Fiuza:** Tem sim,  
**Natan Rodrigues De Oliveira:** que aí o o cliente que vai ter que nos informar quais são os contratos que serão  
**Maicon Barbosa Fiuza:** bicho.  
**Natan Rodrigues De Oliveira:** reestruturados, porque senão não tem como saber, pô. E aí ou não?  
**Maicon Barbosa Fiuza:** Hum. Poxa.  
**Natan Rodrigues De Oliveira:** Porque assim, não tem não tem regra de negócio.  
**Maicon Barbosa Fiuza:** Uhum. É  
**Natan Rodrigues De Oliveira:** Não tem regra de negócio. Não tem regra. O cliente que vai que vai ter que decidir quais são os contratos que vão ser  
**Maicon Barbosa Fiuza:** f\*\*\*.  
**Natan Rodrigues De Oliveira:** reestruturados. Na minha humilde visão, né?  
**Maicon Barbosa Fiuza:** É. E poxa, e essa informação com que ela vai chegar aqui, né? O cara escolheu os contratos lá que ele  
**Natan Rodrigues De Oliveira:** É,  
**Maicon Barbosa Fiuza:** vaium.  
**Natan Rodrigues De Oliveira:** então enquanto enquanto não se resolvem o que que vai na lap, o que que não vai, a gente deixa no end point.  
   
 

### 00:02:48

   
**Natan Rodrigues De Oliveira:** Quem precisar tá lá, né?  
**Maicon Barbosa Fiuza:** Sim. Que aí já dá para ir construindo, né?  
**Natan Rodrigues De Oliveira:** E aí, uma coisa que eu acho que a gente precisa é um end point que você manda o plataforma aí de da CCB mãe e ela retorna todos os contratos  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** ali,  
**Maicon Barbosa Fiuza:** Mano, sim.  
**Natan Rodrigues De Oliveira:** todos os contratos que estão abaixo dela.  
**Maicon Barbosa Fiuza:** O f\*\*\* é que eu acho que a gente foi a partir daquela subida lá que a gente implementou essa parte de do CNTS lá, né, do nosso prefixo lá, nosso ID que tem,  
**Renato Filippelli:** Ah.  
**Maicon Barbosa Fiuza:** né, os que são posteriores aí não tem o nosso plataforme, né?  
**Natan Rodrigues De Oliveira:** É, eh.  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** É verdade.  
**Maicon Barbosa Fiuza:** Talvez por CPF. É meio sed, né? Fazer por CPF,  
**Natan Rodrigues De Oliveira:** Não, mas assim,  
**Maicon Barbosa Fiuza:** mas vocês vão  
**Natan Rodrigues De Oliveira:** o se o problema for só receber mãe, acho que todos vão ter ou não?  
**Maicon Barbosa Fiuza:** ter. É que foi meio recente esse negócio que a gente subiu,  
   
 

### 00:03:52

   
**Natan Rodrigues De Oliveira:** Não sei. É verdade.  
**Maicon Barbosa Fiuza:** não foi,  
**Natan Rodrigues De Oliveira:** Não tô lembrando agora.  
**Maicon Barbosa Fiuza:** mano. Eu acho que faz pouco tempo. É, eu acho que todos que vieram antes não,  
**Natan Rodrigues De Oliveira:** Pode ser que tem. Pode crer.  
**Maicon Barbosa Fiuza:** que esse campo ele nem é obrigatório,  
**Natan Rodrigues De Oliveira:** Pode crer.  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** Pode crer. Verdade, verdade. Eu acho que tem CCB mãe que não tem plataforma de mais bizarro,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** Sim, sim.  
**Natan Rodrigues De Oliveira:** Bora, bora de daily. Posso compartilhar aqui? Faz tempinho que eu não  
**Maicon Barbosa Fiuza:** Ja.  
**Natan Rodrigues De Oliveira:** compartilho. Pera aí.  
**Maicon Barbosa Fiuza:** Угуm.  
**Natan Rodrigues De Oliveira:** aqui acabar. Beleza, bora lá, gente. Eh, pequenas evoluções. Maon, tem um com  
   
 

### 00:05:07

   
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** você.  
**Maicon Barbosa Fiuza:** Esse cara aí eu subiu o ajusto que você comentou, Natã. Aí te pedi um review ali depois para dar uma olha dito. Tinha o aquele ali dos documentos acionados, eu passei para Don. Aí depois se o Gui comentar algum ponto ali, eu abro outro card para ele. Aí tirando isso, eu puxei o spike lá do backoffice, só que eu não consegui mandar aparecer, né, a tesque aí no do painel. Depois eu vou ver com Gu como que eu faço. Coloquei em desenvolvimento lá, mas ela não tá aparecendo aí no nosso Bird.  
**Natan Rodrigues De Oliveira:** Tá beleza. Tá, tá aqui dentro desse épico.  
**Maicon Barbosa Fiuza:** Não, não, ele criou um outro épico aí.  
**Natan Rodrigues De Oliveira:** Não entendi. Ah, tá,  
**Maicon Barbosa Fiuza:** Eu não sei se tem um jeito de eu para aparecer  
**Natan Rodrigues De Oliveira:** tá.  
**Maicon Barbosa Fiuza:** aí.  
**Natan Rodrigues De Oliveira:** Eu eu acho que é só uma questão de status, mano.  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Depois você pode mexer lá para ver se aparece.  
   
 

### 00:05:58

   
**Natan Rodrigues De Oliveira:** Eh, bele. Ó,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** o os épicos aqui, eu não sei se eles precisam estar num status específico, mas a os cardias, se eles estão em backlog, eles não aparecem.  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** Eles têm que estar em tiodu para frente.  
**Maicon Barbosa Fiuza:** Boa. Vou dar uma fuçada aqui, hein. Qualquer coisa eu peixo com G.  
**Natan Rodrigues De Oliveira:** Pode ser que seja isso.  
**Maicon Barbosa Fiuza:** Ok.  
**Natan Rodrigues De Oliveira:** Fechou. Implementar e frame. O re quer comentar,  
**Renata Dias Batista:** Eh,  
**Natan Rodrigues De Oliveira:** Renata?  
**Renata Dias Batista:** esse aí eu coloquei stage ontem, eh, e aí eu tive alguns problemas que eles não estavam conversando entre si, então o, o PSP não tava chamando o SGM. E aí eu resolvi essas questões. Aí eu tive outro problema que foi a questão de concorrência entre as filas. Então, eu preciso de uma informação paraa outra poder ser chamada, né? tem aquele fluxo. E aí essa parte eu mexi ontem, dei uma melhorada na minha máquina, funcionou, deu deu deu bom, mas lá stage não tá dando bom.  
   
 

### 00:06:55

   
**Renata Dias Batista:** Aí eu queria ajuda para poder testar essa parte agora na parte da tarde. Continuei, né, fazendo alguns testes agora de manhã, mas eh agora tá dando outros problemas que ele não tá aceitando o tipo de informação que eu tô mandando lá para ClickSign. E aí para mim aqui funciona mandando CPF com ponto, sem ponto e lá ele tá reclamando. Então eu vou precisar de de ajuda mais para poder entender essa questão de cená de teste mesmo para ver se a  
**Natan Rodrigues De Oliveira:** Boa.  
**Renata Dias Batista:** gente libera estrec.  
**Natan Rodrigues De Oliveira:** Bora, bora as duas aí a gente pode ver certinho.  
**Renata Dias Batista:** Beleza.  
**Natan Rodrigues De Oliveira:** Fechou? Perdão. Eh, criação das telas ainda não puxou. Contract segmentos é spike que eu que eu fiz ali, né? Eh, só precisa entrar um pouco mais no detalhe do técnico ali. Eu pedi ajuda pro pessoal do do do banquinho, né, para me ajudar a entender quais são os pontos de alteração. Eu peguei por cima, tá? Mas eu acho que precisa adentrar um pouco mais no técnico. Por exemplo, eh o o pessoal de cartões, eles estão mandando a CCB mãe eh com o tipo de top sem recompra, ou seja, eh topup top aditivo, né?  
   
 

### 00:08:08

   
**Natan Rodrigues De Oliveira:** Então mesmo que hoje em produção para cinta hoje se um cliente autoe equity pede um cartão, ele entra pela estrutura CCB mãe, só que lá no banquinho tá com pap. Então é uma coisa que precisa ajustar. E aí, se eu quiser enviar outros topups dentro da estrutura CCB mãe, eu não consigo, porque como tá específico de cartão, ele não faz desembolso, ele não quita eh outros contratos e por aí vai. Então são essas as mudanças principais, tá? para dar também uma geral aqui.  
**Henrique Luiz Sousa:** Não,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** ele tá fazendo  
**Natan Rodrigues De Oliveira:** Eh, ah, esse cara aqui tá Dani fechou,  
**Henrique Luiz Sousa:** 37.  
**Natan Rodrigues De Oliveira:** gente. Bardem comentar alguma  
**Henrique Luiz Sousa:** Aí o que que fazer?  
**Natan Rodrigues De Oliveira:** coisa?  
**Guilherme Malinski:** Eh,  
**Henrique Luiz Sousa:** Agora  
**Guilherme Malinski:** eu mandei aqui o link da daquela planilha, tá, que o que o pessoal tava apresentando lá. Eu vou puxar uma agenda ainda essa semana, só pra gente repassar por todo aquele fluxo ali, pra gente poder ver se faltou algum caso, tá? E aí eu vou desenhar lá no Miro também, igual a Gabi fez ali, só para ficar legal ali de entender como que vai ser o cenário dentro de uma CCB mãe e e tudo que for de banquinho, a gente vai tentar puxar também pro time de banquinho tentar puxar,  
   
 

### 00:09:23

   
**Guilherme Malinski:** tá? A gente vai falar com eles aqui também para que eles consigam atender essa demanda, sabe? Porque se a gente for puxar, talvez alguma coisa vai ter que cair, né? Eu vi aí o o Henrique comentou que o Maon vai sair de férias duas semanas. A gente tem três tarefas em em paralelo ali para entregar até fim de junho.  
**Henrique Luiz Sousa:** Ok.  
**Guilherme Malinski:** Então se for considerar os ajustes de contrato só do nosso time, né, do domínio de contb estrutura, assinatura automática, já vai levar um tempinho, por mais simples que seja os ajustes, já vai levar um tempo para todos os usas. Agora, se for, tem que pegar lá no banquinho também, até a gente teoricamente aprender o que que tem que mexer, subir PR, a galera analisar, validar, já demora muito mais, né? Então eu vou puxar uma agenda só pra gente mapear do nosso lado que precisa e aí em paralelo a gente vai movendo as mãos aqui para pra galera dar um apoio aqui, tá?  
**Henrique Luiz Sousa:** Ô Gui, eu ia sugerir para nós puxarmos a nossa planing para hoje. Aí a gente já olha para tudo isso, repassa os perfis e já faz um planejamento aí revisando essas questões de roadmap também.  
   
 

### 00:10:27

   
**Guilherme Malinski:** Eu consigo depois das 5. Vocês conseguem? Hoje  
**Henrique Luiz Sousa:** Eh, se a gente trocar o horário, pegar as duas, que é a planing de de trust,  
**Guilherme Malinski:** eu ten uma reunião de produto até 2:20. Eu tenho,  
**Henrique Luiz Sousa:** hã,  
**Guilherme Malinski:** eu consigo trocar na das três às 4 aqui uma agenda aqui.  
**Henrique Luiz Sousa:** as três, as quatro.  
**Guilherme Malinski:** Isso.  
**Henrique Luiz Sousa:** Pode ser,  
**Guilherme Malinski:** Se puder ser esse horário, eu marco aqui. Aí eu declino outra agenda aqui.  
**Henrique Luiz Sousa:** pode ser. Eu vou mover aqui pras três, então a nossa planning.  
**Guilherme Malinski:** Beleza?  
**Henrique Luiz Sousa:** Aí a gente faz essa essa revisão.  
**Guilherme Malinski:** Não, fechou. Aí a gente passa nos fluxos também, revisa a as entregas que a gente vai ter que fazer e constrói o novo world map para Q2, tá? Dada essa prioridade de CCB mãe, deixa bem claro ali que que a gente precisa fazer, tá? E aí, tipo, a CCB mãe não é nem só estrutura de CCB mãe, mas é débito, garantidor, é tudo aquilo que a gente que eu mapei lá na Spike mesmo, mas no na esteira de CCB mãe para ver se influencia alguma coisa.  
   
 

### 00:11:28

   
**Guilherme Malinski:** E aí tem outro cenário que é aquele lá do trocar a data de vencimento, isso influencia contracts ou não? Pelo que eu vi é cobrança. Aí não muda o contrato, né? Mas não sei.  
**Natan Rodrigues De Oliveira:** Isso aí é Reneg,  
**Guilherme Malinski:** Ah,  
**Natan Rodrigues De Oliveira:** não passa por aqui não,  
**Guilherme Malinski:** então ah,  
**Maicon Barbosa Fiuza:** Helloa,  
**Guilherme Malinski:** então show de bola. Perfeito. Achei que tinha faltado algum use case.  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** Já fiquei até preocupado lá, mas show de bola. Então, top. Beleza? Aí a gente fala hoje então das 3 às 4.  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Valeu, pessoal.  
**Maicon Barbosa Fiuza:** Só um recadinho aqui rapidinho.  
**Henrique Luiz Sousa:** Да.  
**Maicon Barbosa Fiuza:** É que eu peguei uma folguinha amanhã.  
**Guilherme Malinski:** Fechou?  
**Maicon Barbosa Fiuza:** Eu tô quase de férias ali, mas quema, já tô de volta e hoje estamos aí à tarde também.  
**Guilherme Malinski:** Tá liberado não,  
**Natan Rodrigues De Oliveira:** Henrique cancelar,  
**Guilherme Malinski:** mano.  
**Maicon Barbosa Fiuza:** Cancelou.  
**Guilherme Malinski:** Tá liberado não,  
**Natan Rodrigues De Oliveira:** viu?  
**Guilherme Malinski:** ó.  
**Natan Rodrigues De Oliveira:** Tem que cancelar a desse cara aí.  
**Guilherme Malinski:** Tá cancelado. Cancelado.  
**Maicon Barbosa Fiuza:** Agora vai ter que me pegar.  
**Guilherme Malinski:** Cancelado.  
**Natan Rodrigues De Oliveira:** Pode não.  
**Guilherme Malinski:** Quem? Quem deixou? Tá liberado?  
**Maicon Barbosa Fiuza:** Tem que pegar no aeroporto.  
**Guilherme Malinski:** Tranquilo, mano. Descansa lá, mano.  
**Maicon Barbosa Fiuza:** Junto, gente.  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** É nós.  
**Henrique Luiz Sousa:** Valeu,  
**Renata Dias Batista:** Olha,  
**Henrique Luiz Sousa:** gente.  
**Erika Miwa Takahama:** pessoal. Tchau, tchau.  
**Renata Dias Batista:** gente,  
**Natan Rodrigues De Oliveira:** Olha pessoal.  
**Maicon Barbosa Fiuza:** ดี  
**Renata Dias Batista:** Studo. Meu cachorro, tu par falou comigo.  
   
 

### A transcrição foi encerrada após 00:25:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
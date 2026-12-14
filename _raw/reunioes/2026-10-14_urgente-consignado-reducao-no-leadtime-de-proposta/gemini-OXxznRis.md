# **ð Observações**  

 out. 14, 2026

## **\[URGENTE\] - Consignado - Redução no leadtime de proposta**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [\[URGENTE\] - Consignado - Redução no leadtime de proposta](https://calendar.google.com/calendar/event?eid=MjRmMDVobDRlbTAxajNkcjF0cWg4a2xhcGQgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?usp=drive_web&tab=t.uc3kn4knphh5) 

  
  

### **Resumo**

Revisão de consignado debate gargalos e otimizações de infraestrutura.  
  
**Problemas no tempo de resposta**  
Atrasos em propostas de consignado comprometem metas de originação. Consultas em lote na DataPrev superam a meta de 5 segundos.  
  
**Otimizações de infraestrutura**  
Unificação de produtos de dados reduz chamadas e melhora a velocidade da jornada. Migração de modelos de risco para a plataforma de inteligência artificial otimiza fluxos.  
  
**Direcionamentos de médio prazo**  
Equipe debate simplificação de testes e fluxos para mitigar desafios de precificação. Status das evoluções será reportado para a liderança.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Migração do modelo de risco para a pré-proposta** O grupo avaliou a possibilidade de puxar o modelo de risco que roda no Crivo diretamente para a pré-proposta via Dendrito, exigindo alinhamento e desenvolvimento futuro.
  - **Criação de frente de médio prazo para propostas** A liderança estruturará uma frente de trabalho de médio prazo para resolver estruturalmente a questão do tempo de resposta das propostas e o papel do Crivo nos fluxos.

  

## **Alinhada**

  - **Otimização de infraestrutura e plataforma de decisão** A equipe implementará otimizações mapeadas de infraestrutura e ajustes na plataforma de decisão até o final da semana para reduzir o tempo de resposta das propostas de consignado.
  - **Priorização da unificação de produtos de dados** O time priorizará a unificação dos produtos de dados na plataforma de features para mitigar os impactos de tempo na jornada.
  - **Antecipação de regras para o filtro** O time de políticas antecipará regras e consultas da PJ para o filtro com o objetivo de apoiar na velocidade e reduzir custos.

  
  

### **Próximas etapas**

  - \[Eduardo Costa\] Otimizar fluxo Decisioning: Investigar se o fluxo do consignado na plataforma de decisão possui otimização específica para o cenário atual. Verificar se a configuração genérica impacta negativamente o tempo de resposta.
  - \[Rodrigo Silva De Carvalho\] Validar cronograma infraestrutura: Confirmar as datas de implementação das melhorias de infraestrutura mapeadas. Compartilhar o cronograma atualizado com o time até o final da semana.
  - \[Felipe Dias\] Priorizar produtos dados: Priorizar com Thiago a unificação das quatro tabelas de produtos de dados. Avaliar a viabilidade técnica para reduzir o tempo de latência na jornada.
  - \[Flávio Costa Schechter\] Antecipar regras filtro: Antecipar as regras da Pessoa Jurídica da PQ para o filtro principal. Verificar a possibilidade de entrega desta implementação ainda nesta semana.
  - \[Ana Lucia\] Comunicar status evoluções: Consolidar o status das evoluções realizadas pelo time. Enviar a mensagem de reporte para Sérgio e Ricardo até o horário de almoço da próxima sexta-feira.
  - \[O grupo\] Compartilhar atualizações: Reportar o progresso das tarefas individuais no canal de comunicação. Auxiliar na compilação das informações necessárias para o reporte final.

  
  

### **Detalhes**

  - **Problema de Tempo de Resposta nas Propostas de Consignado**: Ana Lucia apresentou que a revisão da MFLE sobre consignado revelou um problema crítico no tempo de resposta das propostas de empréstimo solicitadas na Carteira de Trabalho Digital (CTPS) ([00:00:06](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.rkh1i553tejy)). O processo opera por consulta em lote (polling) na DataPrev, e a meta anterior de resposta em até 5 segundos não tem sido cumprida, com atrasos que chegam a minutos ([00:03:14](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.9oxfpzayyyfo)). Esse atraso prejudica a competitividade no leilão da carteira de trabalho e compromete a meta agressiva da unidade de negócios (BU) de aumentar a originação em 50% no próximo ano ([00:04:28](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.cmkdud54sq6c)).
  - **Análise de Gargalos e Mapeamento de Processos**: Eduardo Costa e Aurelio Saraiva discutiram melhorias passadas no pricing e na experiência de crédito, com Aurelio Saraiva compartilhando uma análise que aponta etapas levando mais de 1 minuto e meio devido a processos assíncronos e lacunas de rastreamento ([00:05:34](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.93s52kp7o31k)). Caio Quini questionou a separação de tempos entre o dendrito, a precificação dinâmica e a plataforma de decisão, ao que Aurelio Saraiva esclareceu que não há tal distinção detalhada de tempo para cada modelo na execução ([00:06:29](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.vvjo6ae7mokv)).
  - **Otimização na Obtenção de Features na Plataforma de Dados**: Felipe Dias apontou que o tempo para obtenção das features utilizadas pela proposta (PR) permanece no radar, destacando que realizar quatro chamadas separadas a tabelas na plataforma de dados consome quase 400 milissegundos, enquanto uma única chamada consolidada reduziria o tempo para 60 milissegundos ([00:08:36](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.hqjk70g3rdio)) ([00:10:47](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.wbrlqltu4t0i)). Felipe Dias mencionou que analisou o impacto dessa melhoria na jornada geral, considerando-a um ganho viável ([00:08:36](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.hqjk70g3rdio)) ([00:14:24](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.kg1chn12te1y)).
  - **Ajustes na Plataforma de Decisão e Otimizações de Infraestrutura**: Eduardo Costa avaliou que o sistema de gerenciamento de risco e a nova plataforma de decisão (Decisioning) podem estar rodando um fluxo genérico de consignado sem as otimizações específicas que existiam no sistema anterior (Credit) ([00:10:47](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.wbrlqltu4t0i)). Ana Lucia e Rodrigo Silva De Carvalho indicaram que otimizações de infraestrutura mapeadas estão programadas para subir até o final da semana, embora a porcentagem exata de melhoria sobre os 3 segundos ainda não possa ser precisamente quantificada por Rodrigo Silva De Carvalho ([00:12:15](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.l81zfv80hacw)).
  - **Unificação de Produtos de Dados**: Felipe Dias propôs priorizar junto a Thiago a unificação dos produtos de dados para eliminar as quatro chamadas separadas, estimando um ganho imediato de cerca de 2% em toda a jornada. Ana Lucia solicitou que a pessoa participante responsável alinhe o contexto com Thiago e envolva Ana Lucia caso precise de apoio institucional ([00:14:24](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.kg1chn12te1y)).
  - **Revisão de Regras de Política e Consultas Antecipadas**: Flávio Costa Schechter abordou os ofensores relacionados às políticas e regras, informando que a equipe está construindo esta semana a antecipação de consultas de pessoa jurídica (PJ) para o filtro visando economizar custos e melhorar a velocidade ([00:15:23](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.819qpvkiffrl)). Flávio Costa Schechter mencionou que ainda precisa confirmar com a equipe se a entrega ocorrerá nesta semana e qual será o impacto exato ([00:16:18](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.sc5l0c109eiv)).
  - **Migração de Modelos de Risco para a Plataforma de Inteligência Artificial**: Caio Quini e Felipe Dias discutiram a possibilidade de puxar o modelo de risco que roda no Crivo para o momento da pré-qualificação (pré-Q), executando-o diretamente via dendrito na plataforma de inteligência artificial (AI Platform) visto que as consultas são internas. Aurelio Saraiva manifestou apoio total à execução direta para remover o Crivo do caminho, e Felipe Dias confirmou que o esforço de adequação não é elevado, embora exija priorização ([00:17:36](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.kovuoblsyxqm)).
  - **Governança e Criticidade do Sistema de Pré-Qualificação**: Eduardo Costa destacou que o sistema que executa a pré-qualificação nasceu como uma solução provisória e carece de monitoramento dedicado e responsável formal, configurando um assunto crítico de médio prazo ([00:18:37](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.xvfhg9h6536q)) ([00:20:55](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.vfdzvw7ffcyl)). Caio Quini ponderou que, embora a plataforma permita monitoramento natural por tabelas de eventos, a equipe precisa redobrar a atenção com os combinados e ajustes nas regras propostas por Flávio Costa Schechter para evitar impactos negativos de infraestrutura ([00:22:09](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.u21vyqa3dar1)).
  - **Cronograma de Atualização de Status para a Liderança**: Ana Lucia estabeleceu o compromisso de reportar o status das evoluções para Sérgio e Ricardo até a hora do almoço de sexta-feira (horário do Brasil), alinhando o prazo com o encerramento do dia na Espanha. Ana Lucia pediu que a equipe compartilhe os avanços no canal de mensagens de forma assíncrona até sexta-feira para permitir a compilação do relatório, com Flávio Costa Schechter confirmando o compromisso de apresentar números ou entregas parciais ([00:24:29](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.v7h7kpdrvivt)) ([00:26:38](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.g4n44v7nqc3x)).
  - **Desafios de Médio Prazo e Complexidade da Precificação**: Caio Quini e Flávio Costa Schechter debateram os direcionamentos de médio prazo, contrastando as solicitações da Karina para aumentar a complexidade da precificação com a provocação de Sérgio para simplificar os testes e fluxos ([00:27:25](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.17z6kicw0mpf)). Felipe Dias e Ana Lucia discutiram a necessidade de reavaliar o papel do Crivo nos fluxos que exigem menor tempo de resposta, decidindo focar nas ações de curto prazo enquanto Ana Lucia estrutura uma frente estratégica de médio prazo para o tema de propostas ([00:29:29](https://docs.google.com/document/d/1ubjGWolC_7eRdTTJMb56LcAvpstYGNzZhPeOXxznRis/edit?ouid=108913238464406425154#heading=h.c8xmqm9t8v0o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sATuJLPCRjIAn6Zn7_miDxIUOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 14, 2026

## **\[URGENTE\] - Consignado - Redução no leadtime de proposta - Transcrição**

### **00:00:06**

  

**Rodrigo Silva De Carvalho:** Alô, Felipe. Bom dia,

**Ana Lucia:** Bom dia, Felipe. Que não é bem dia. Apesar que aí vocês falam bom dia o dia inteiro, né? M.

**Felipe Dias:** me perco, eu me eu me perco aqui no nos fle idiomático. É o mesmo que eu tô falando, falando sim, sim.

**Ana Lucia:** Não sei mais o que eu tô falando, né?

**Eduardo Costa:** Bom dia. Hein?

**Ana Lucia:** Bom dia. Coitado do Edu.

**Aurelio Saraiva:** Ó,

**Ana Lucia:** Edu voltou hoje de férias.

**Aurelio Saraiva:** gente.

**Ana Lucia:** Aí ele me mandou uma mensagem. Ah, tudo bom? Bom dia. Voltei. Se tiver alguma coisa urgente, eu falei: "Tem, tem uma agenda com o título urgente, 9:30 agenda".

**Eduardo Costa:** Pior que tem algo talvez até mais urgente,

**Ana Lucia:** Viu?

**Eduardo Costa:** porque parece que a gente tá com problema lucrível. Estamos com golpe aberto.

**Ana Lucia:** Socorro Deus.

**Aurelio Saraiva:** Você chegou, já abri um BP no CR.

**Eduardo Costa:** É.

**Ana Lucia:** Entendi. Socorro Deus. Eh, Flávio falou que teve um enrosco pessoal, não vai conseguir entrar.

  
  

### **00:01:45**

  

**Ana Lucia:** Deixa eu confirmar aqui com o G.

**Felipe Dias:** Vamos fazer um teste. Pega mais uns dias de féas para ver se os problemas desaparecem.

**Ana Lucia:** Bom, enquanto a gente vê se o pessoal entra aqui, alguém de motores, acho que dá pra gente começando. Não sei se ficou claro para todo mundo, pro Edu com certeza não, que não tá entendendo nada, então vou gastar dois minutinhos para deixar todo mundo na mesma página, tá? Eh, semana passada a gente teve MFLE review de consignado e para minha surpresa ali tinha um tópico na MFLE sobre tempo de resposta das propostas, tá? Eh, teve um tempo atrás, mais ali final de Q1, começo de Q2, não recordo exatamente quando, a gente fez muitos trabalhos dentro da BUD consignado para tentar baixar o tempo do envio das propostas. Eh, como é que isso funciona, tá? Não é um web hook. Toda vez que uma pessoa solicita uma proposta na CTPS, é um pulling. A gente tem que ficar batendo na data prévia e falando tem proposta, tem proposta, tem proposta. É muito inteligente esse processo.

  
  

### **00:03:14**

  

**Ana Lucia:** E e a gente foi baixando esse tempo do pulling até o limite, porque isso era parte dos fatores, etc e tal. E lá atrás a gente tinha uma meta que era responder em até 5 segundos, né, paraa maior parte das propostas. Eu achava até que a gente tinha chego nesse patamar. Lá no canal eu mandei para vocês o print do que rolou na reunião, se eu não me engano. E aí a gente vê que, na verdade, teve um período que a gente até teve um respostas acima de 5 segundos numa porcentagem maiorzinha, mas que realmente isso nunca aconteceu e vem piorando. A gente começou a ter inclusive coisas de minutos, né? Começou a crescer uma barrinha ali de propostas enviadas a cada 5 minutos. Qual que é o problema disso? Eh, o produto do consignado é um leilão na carteira de trabalho no final do dia. E o tempo ele é muito importante, porque a priorização quando a pessoa entrar na carteira de trabalho e fala: "Quero um empréstimo tanto e aquilo lá é eh eh as IFs vão fazendo pul e vão pegando isso. A ordem,

  
  

### **00:04:28**

  

**Ana Lucia:** a ordem que aparece as propostas, elas seguem uma lógica do lado da data prévia, que é menor taxa e maior tempo e menor tempo, né? menor taxa, menor tempo. A gente sabe que em termos de taxa a gente não é tão competitivo no mercado, então o nosso diferencial é tempo. Por isso que esse tema ele é tão crítico. Quando a gente fala que a gente tá com tempo muito alto pro envio das propostas, no final do dia fica difícil a gente chegar na nossa meta de aumentar a originação. A gente tem metas super agressivas do lado da BU, começando esse ano, de dobrar tipo o dobro de orig, o dobro não, 50% de originação no ano que vem, coisas assim. Então, por isso que a gente tá aqui, por isso que a gente tá tentando tratar esse tema como um tema urgente,

**Caio Quini:** Yeah.

**Ana Lucia:** né? Porque impacta no resultado da BU diretamente, tá? a gente vem vendo como se fosse uma taxa de desinteresse ou uma queda de entrada, mas na verdade pode ser um pela questão do tempo que a gente tá respondendo.

  
  

### **00:05:34**

  

**Ana Lucia:** Até aqui tudo bem, todo mundo acompanhou?

**Eduardo Costa:** Sim,

**Ana Lucia:** O Caio já tá ligada.

**Eduardo Costa:** só complementando,

**Caio Quini:** Já. Bom dia,

**Eduardo Costa:** quando a gente teve episódio há um tempo atrás de revisão desse processo melhoria, eh no começo a gente tava batendo muito na questão da das políticas do crime envolvidas, mas aí na época a gente fez uma análise maior e a gente achou melhorias em diversos lugares, não só no consignado, mas em pricing também na parte de fazer o cálculo, a gente paralelizou os cálculos e se diminuiu. E na época também a gente achou uma melhora, uma oportunidade de melhoria no sistema de credit experience que ele faz eh ele a intermediação, né, entre a BU e o crivel, que também a gente fez um ajuste na época e melhorou, né? Eu lembro que na época foi exatamente nesse momento que a gente teve uma redução, o pessoal eh teve números melhores, mas desde então eu não acompanhei mais. Eu não sei se algo piorou, né, desde então, mas acho que vale a gente avançar.

**Ana Lucia:** Super.

  
  

### **00:06:29**

  

**Eduardo Costa:** M.

**Aurelio Saraiva:** Eh, eu te mandei ali,

**Ana Lucia:** Eu te adicionei,

**Aurelio Saraiva:** ô Edu,

**Ana Lucia:** né?

**Aurelio Saraiva:** ah, rapidinho, eu te mandei, Edu, o link ali de uma análise que eu que eu fiz ali, né, do passo a passo, né, desde o momento que a gente recebe uma proposta, né, o tempo que tá levando mais 1 minuto e meia até o final quando a gente devolve a proposta, né? Porque a gente tem muito processo assíncro no caminho, né? Tem alguns gaps ali que a gente não consegue rastrear direito, né? Mas dá para ter uma visão bem clara de onde tá os gargalos em si, né?

**Caio Quini:** Eh, ô, ô, Edu, eu, bom dia, gente. Desculpa o atraso aí. Eu eu eu até tinha dado um pouco desse contexto que a gente tinha feito isso com a ajuda do Fe aqui. A gente tinha feito até alguns testes estressando ali, principalmente a parte de pricing, né, que era uma assim um ponto de dúvida que a gente tinha ali. Mas aí e até Aurélio, sobre esse a análise lá que você colocou, aí me surgiu uma dúvida que eu não sei se é nomenclatura ou se é também é falta de conhecimento minha, eu não sei distinguir, gente, o que que é a o que rola dentro dos do neuro, do dentrito, do pricing dinâmico.

  
  

### **00:07:37**

  

**Caio Quini:** E o que que é a plataforma de pricing lá, decision? Que eu eu não tenho muito contexto de eu não consigo separar o tempo de cada uma ali assim, sabe? Tá tá junto ou tem os nomes específicos. Vocês puderem me passar depois só para eu saber.

**Aurelio Saraiva:** Não, não tem não tem essa distinção ali, tá? A gente tem o acho que o dendrito ali com e o e no máximo a gente tem o crio, né? Mas eu não sei, por exemplo, o tempo que levou o modelo para chegar na execução, sabe? Eu não tenho essa informação para cruzar, né?

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** Isso eu não tenho informação.

**Felipe Dias:** Eu tava vendo,

**Aurelio Saraiva:** is

**Felipe Dias:** sim, eu tava vendo o tempo da última vez que eu olhei o tempo da PR, porque não a gente não tinha muito bem ali, tava com tempo resposta a bom. Eh, mas o que ainda continua no radar é um tempo para obtenção das features que a PRP utiliza. Porque eu até escondi ali na tradur são quatro tabelas que estão lá na feature

  
  

### **00:08:36**

  

**Flávio Costa Schechter:** Yeah.

**Felipe Dias:** platform. E pra gente ter uma tabela consolidada criar um produto de dados. Teria que ser priorizado problema da future platform,

**Caio Quini:** Ja.

**Felipe Dias:** mas é um problema de modelagem. Eh, e aí eu tô analisando também o percentual de impacto desse tempo na jornada como um todo, tá?

**Caio Quini:** Oh.

**Felipe Dias:** Mas desde eu lembro que a gente até tinha questionado, tipo assim, ah, é um ponto relevante ou não lá atrás, né, na última análise que tinha sido feito do do tempo. E a resposta que a gente teve foi que não e que o tempo já tava já tava OK dentro do do que tava sendo esperado ali.

**Caio Quini:** Só reagendedor rapidinho. F. Acho que tem dois pontos ali que tem a precificação dinâmica e tem os modelos que rodam dentro do pricing de pricing dinâmico, que aí eu acho que ali tava, eu vi a diferença, né? tava lá a precificação, a a préq filtro tava lá, mas na parte de precificação que eu eu não consegui separar, sabe, os modelos estavam rodando ali, porque são três modelos e mais um fluxo de caixa, que na prática é um é um modelo também que eu eu acho que é importante a gente olhar,

  
  

### **00:09:49**

  

**Felipe Dias:** Uhum.

**Caio Quini:** sabe?

**Felipe Dias:** Tá.

**Caio Quini:** Yeah.

**Felipe Dias:** Só ia perguntar se esse esse novo modelo de precificação se ele entra se a partir de quando a galera começou a observar um aumento no tempo de resposta se tá próximo do deploy desse modelo ou não. Porque se que a gente tinha um outro modelo de classificação dinâmica também e agora a gente tem um

**Caio Quini:** É o mesmo.

**Felipe Dias:** segundo.

**Caio Quini:** Não, não é o mesmo ainda.

**Felipe Dias:** Ah, tá. Não, são dois, mas tipo dentro dessa jornada é um só. que é a precipitação do consignado,

**Caio Quini:** Então é é que dentro da do da

**Felipe Dias:** né? Uhum.

**Caio Quini:** precificação dinâmica do consignado tem três modelos.

**Felipe Dias:** Aham.

**Caio Quini:** Acho que um tá desligado, só tem dois. Mas é,

**Felipe Dias:** Uhum.

**Caio Quini:** é isso.

**Felipe Dias:** Sei. Tá, isso que eu tinha comentado de dois, mas eu acho que é vale a gente olhar para essa parte o que a gente que a gente ainda não tem não tem análise nenhuma feita, tá?

  
  

### **00:10:47**

  

**Felipe Dias:** desse desse tempo aí, mas só para trazer aqui no do que a gente sabe que dá para atacar ali é do desse produto de dados, tá? De como que tá modelado, porque são quatro chamadas ali a gente vai para quase 400 msegundos, né? Sendo que, tipo assim, se a gente fizesse numa única chamada, sem mudar arquitetura nem nada, iria para 60 milundos, sabe? Então é um ganho que dá pra gente ter.

**Eduardo Costa:** É, eu tava falando aqui o documento do Aurélio e tem um ponto que a gente vai pode focar aqui no time de programa de risco, que é justamente o sistema que faz a intermediação da BU com o crio, né, que agora quem roda é o Decisioning, porque quando a gente fez análise 13 meses atrás e conseguiu reduzir tempo. Era nesse mesmo sistema, só que na época era um outro sistema, né, que era o sistema antigo de execução de políticas, que era credit. E não faz muito tempo que a gente fez a mudança para o consignado usar a nova plataforma de decisão. Eh, isso não significa que a nova plataforma ela eh tem problemas ou menos capacidade que a antiga, mas é que na antiga a gente tinha feito eh configurações bem específicas para atender esse cenário eh do consignado, né?

  
  

### **00:12:15**

  

**Eduardo Costa:** E aí o que eu vou ver aqui com o time é se a gente colocou esse fluxo do consignado no novo sistema ali de decisão e um fluxo meio que genérico, eh, que não tem talvez uma otimização específica para esse cenário que a gente tem uma necessidade de tempo maior, né? Então, a gente já tem aqui um trabalho para fazer e acho que a princípio eu tenho uma oportunidade de de bastante melhoria nessa parte.

**Ana Lucia:** Boa. Eh, era isso que eu ia trazer. Pelo que eu vi ali da análise do Aurélio, me parece que as duas grandes oportunidades é na plataforma de de decisão mesmo ali, que tem até uma questão de prioridade que o consignado acho que tá numa prioridade padrão, a gente poderia subir a prioridade do consignado para rodar na frente, algumas coisas ali. Eh, também tem um ponto, Rodrigo, que você tinha trazido lá no canal de algum deploy que tava previsto, que ia trazer algumas melhorias. Eu não me recordo exatamente o que que era, mas acho que era alguma coisa de infra.

  
  

### **00:13:26**

  

**Rodrigo Silva De Carvalho:** Tem otimização de infraestrutura que já tá mapeado, já tá subindo. O que a gente ainda não conseguiu fechar e por isso eu não trouxe, é o percentual de melhoria em cima desses 3 segundos. Isso eu não consigo precisar para vocês. Então, estamos fechando lá a análise para poder trazer com mais assertividade. Mas tinham diversas ações, né, que foi aquele HTML que eu tinha compartilhado com Aurélio e com, aliás, na trad ali com todo mundo, que é esse que eu vou compartilhar com o Eduardo, inclusive.

**Ana Lucia:** E aí a gente tem previsão de subida desses ajustes que já estão mapeados?

**Rodrigo Silva De Carvalho:** sobe até o final da semana, mas como eu não tenho as datas exatas de cada uma das subidas, eu vou levantar aqui com o time e compartilho com vocês. Mas a proposta é fechar até o final da semana.

**Ana Lucia:** Tá bom. E aí, Flávio, que bom que você conseguiu entrar. Eu acho que a gente tá vendo aqui, né, o Felipe falou: "Cara, tem um negocinho aqui do meu lado que pode ajudar nesse tempo".

  
  

### **00:14:24**

  

**Ana Lucia:** E talvez esse negócio da proposta sempre seja um rolmail assim, sabe? Todo mundo tentando tirar um tempinho da do seu pedaço paraa somatória no final ficar controlada. Então, Felipe viu uma oportunidade. Daí, Felipe, eu não sei essa oportunidade que você viu, como é que a gente poderia endereçar? Eh, PR

**Felipe Dias:** precisaria só priorizar junto com o Thiago ali pro time de data products para fazer essa unificação desses produtos, né? Ver o quanto que é viável fazer essa unificação, tá? Mas da última vez, que a gente tinha visto era viável, era só uma questão de priorização mesmo, tá?

**Ana Lucia:** você me faz o favor, você explica o contexto pro Thiago etc. Se você achar que você precisa de um apoio, alguma coisa,

**Felipe Dias:** Tá,

**Ana Lucia:** aí você me envolve também que eu posso falar com ele.

**Felipe Dias:** tá, tá. Ali já tinha acontece disso, mas eu vou passar ali. Eu tava fazendo até análise aqui e junto com o Cloud,

**Ana Lucia:** Uhum.

**Felipe Dias:** assim de bate pronto seria tipo uns 2% assim de ganho.

  
  

### **00:15:23**

  

**Felipe Dias:** É pouco perto do de toda a jornada que a Orel compartilhou ali.

**Ana Lucia:** do todo.

**Felipe Dias:** Mas assim, é que a gente falou, a gente vai juntando de pouquinho a pouquinho a gente chega lá.

**Ana Lucia:** De pouquinho em pouquinho a gente vai.

**Felipe Dias:** Sh.

**Ana Lucia:** Beleza. Aí a gente tem uma série de coisas aí dentro da decisão engine de configuração, de enfrentar o que o time já mapeou, tá tocando agora com a volta do Edu. Vamos ver se ele também encontra mais alguma oportunidade e tal. E aí, Flávio? E política. A gente sabe que o outro ofensor ali é política, porque é política, né? Tem muita regra, muita coisa ali. Eh, vocês chegaram a mapear alguma oportunidade em política que a gente pudesse mexer para reduzir esse tempo de política?

**Flávio Costa Schechter:** Sim,

**Ana Lucia:** Yeah.

**Flávio Costa Schechter:** já já tá em construção essa semana. Eh, a gente já, na verdade, já tinha mapeado antes, né? Eh, desde aquela história lá da de fortalecer o filtro, né?

  
  

### **00:16:18**

  

**Flávio Costa Schechter:** Mas eu não sei que eu não sei se não sei se a gente entrega essa semana, isso eu preciso pegar com a galera, tá? Mas a ideia é quando a gente colocou por conta de grana aquelas consultas de PJ na no filtro, ah, a gente se ligou que a gente podia antecipar mais coisas e por conta de grana e aí obviamente vai acabar apoiando na parte de velocidade também, tá? Eh, depois eu consigo, depois eu trago para vocês o impacto. Isso eu não vou ter aqui e o dia que a gente consegue colocar no ar, mas eh o foco essa semana, tá? Antecipar coisas da PQ pro filtro.

**Ana Lucia:** อ

**Flávio Costa Schechter:** No limite a gente podia discutir em algum momento. A aí voltando pra grana, eh, não ter o crivo nessa etapa. ele é o maior ofensor eh da grana da grana da transúnion, né? É a política de proposta. Eh, mas aí é uma situação mais mais complicada, né? Ô, ô, ô, Cai, não sei se você vai falar do papo que rolou, que eu não entrei, eu não fui nesse papo, mas a gente chegou a fazer um papo time com vocês do negador modelo, né?

  
  

### **00:17:36**

  

**Flávio Costa Schechter:** Ajuda aí. M.

**Caio Quini:** É, eu ia falar isso mesmo. Hoje o modelo de risco que roda no crio, na política, a gente até falou sobre isso ontem com o time de AI Platform, tô tentando me acostumar com o nome, eh pra gente puxar ele para pro momento da pré-P ali, né? Então a gente não usaria o crio para chamar ele, a gente chamaria direto via dendrito, Porque não tem consulta externa, todas as consultas são internas.

**Aurelio Saraiva:** Eu

**Caio Quini:** Daria para fazer isso, só que isso também demanda desenvolvimento, né? Acho que não nosso,

**Felipe Dias:** Aham.

**Caio Quini:** mas muito mais de vocês, né? F.

**Felipe Dias:** Aí a uma coisa que Sim,

**Aurelio Saraiva:** só sei vocês a favor, tá gente, de ir direto, tá? Se quiserem, a gente começa a fazer isso agora e tira ovo do caminho.

**Felipe Dias:** eh, sim, eu eu nunca gostei do crime desde quando eu cheguei na acredit assim. Esse é outro as eh isso que o Caio comentou tem a ver com tipo hoje a plataforma ali de AI platform a gente eh ela suporta os modelos tradicionais de aprendizagem de máquina, só que tem esses outros modelos que vivem em outros cantos que nebulosas assim, né?

  
  

### **00:18:37**

  

**Felipe Dias:** E ano passado a gente discutiu até com o time de motores sobre a migração desses modelos pro brain. Eh, e é outra coisa que precisaria ser priorizado, tá? Mas e a gente fez todo, tipo, o que que precisaria ser feito eh para se adequar e o esforço não é muito grande, tá? Ah, e aí sobre isso que o Caio falou ali no contexto de Platform, como a gente já tem a prep, é só seguir o mesmo o mesmo fluxo eh de deploy que a gente tá utilizando para prep. Tam.

**Ana Lucia:** aqui.

**Eduardo Costa:** É, eu comentei aqui, né, tem um ponto negativo que hoje o sistema que roda préq, ele é um sistema rascunho, né, que quando ele foi feito lá atrás, ele foi feito com esse objetivo de vamos criar algo provisório, tal, depois a gente precisa evoluir, até mesmo ter,

**Ana Lucia:** Não vou esquecer o dia que a gente chamou o Caio. A cara da cara.

**Eduardo Costa:** a gente precisa definir o dono, responsável, tudo mais, e a gente não evoluiu para isso. Então ele atende, a gente consegue fazer mudanças nele, mas como a como a préq tende a ficar cada vez mais importante, tem mais responsabilidade, isso é um assunto que a gente precisa endereçar para melhorar.

  
  

### **00:19:50**

  

**Felipe Dias:** Tem ah, disso você comentou do ali do lado de Air Platform, o que a gente vê mais como anomalia é a gente chamar tipo um fluxo eh com regrinha Z tinha mais de um modelo no fluxo de tomar decisão, né? Mas isso é outro assunto assim, mas é um primeiro, é um primeiro, eu acho, não vejo isso como um problema assim, como uma anomalia, tá? Os modelos normalmente nascem assim mesmo. A galera vai entendendo as variáveis, entende a base de dados e depois treina um modelo tradicional. Não vejo problema nisso, tá? Eh, eu só vejo problema desses modelos que t essas n regras estarem em lugares que a gente não conhece, né? E de repente, ah, modelo, não sei que a gente, gente, mas a gente nem conhece esse modelo, né? E é uma regrinha que tá rodando lá no cripto, tá? Isso eu vejo como anomalia. Assim, eu tô falando só do fluxo de modelagem, eu acho que isso tá mais tranquilo.

**Eduardo Costa:** M.

**Felipe Dias:** Eh, agora o que ficou ruim desse debate pronto, né, tipo assim, que a gente precisou fazer ali para préq fazer join n tabelas, que é o que eu tinha comentado aqui no início, né?

  
  

### **00:20:55**

  

**Felipe Dias:** Então, tipo assim, ah, preciso de todas essas variáveis aqui. a gente usa, consome todas elas em produção e aumenta o tempo de consumo sem modelagem, sem ter parado para fazer um um produto de dados ali. Isso vejo como um problema assim, tá? De porque aí a gente depois fica sofrendo para resolver. M.

**Eduardo Costa:** É, eu tinha mais comentado até na no sistema e a gestão dele, né? Porque hoje ele é meio que um sistema órfão, né? Então, muita preocupação sobre se de fato tem alguém acompanhando ele, se ele tá com problema de recurso, tem monitoramento. Eh, mas enfim, isso é um assunto de médio prazo, né? Mas isso para agora a gente consegue alterar ele para absorver mais responsabilidade.

**Ana Lucia:** Eh, Eh,

**Flávio Costa Schechter:** Então, posso só reagir aqui na rapidinho Fal? Eh, a gente tá prevendo, acho que é um bom ponto aí, Edu, me preocupou um pouco, a gente tá prevendo essas mudanças, acho que vale a gente conversar na real antes, prevendo essa, algumas antecipações de regra. E aí fiquei com a impressão que dependendo se a gente botar muita coisa, antecipar muita coisa, pode dar pau, sei lá, eh, de infra, acho que valeria olhar, né?

  
  

### **00:22:09**

  

**Flávio Costa Schechter:** É bom ter um pé atrás, digamos assim.

**Eduardo Costa:** Não, eu acho que é é válido revisar junto com as regras como que tá o sistema hoje, se não vai trazer algum problema.

**Flávio Costa Schechter:** Tá bom.

**Eduardo Costa:** Então, talvez ter o apoio ali de alguém do time de programa de risco, só para validar como que tá hoje esse sistema, se a adição dessas novas regras pode gerar algum efeito negativo. Eh, porque como eu falei, não é um sistema que alguém tem acompanhado ele, né? Então, ficou assim,

**Flávio Costa Schechter:** Sim.

**Eduardo Costa:** isso já isso é algo já muito crítico, né? Porque a préptado, mas dado que a gente tá passando por ele, fazendo alterações, acho que é uma oportunidade para rever alguns pontos.

**Flávio Costa Schechter:** Vale, bora. Vamos seguir, mas com esse essa preocupação na cabeça e envolver a galera, né? Tá bom. Вот.

**Caio Quini:** É, cara, eu eu ia falar mais ou menos dessa linha mesmo, Flávio. O que eu vejo, cara, é que eh o fluxo ali é que a gente meio que usa o fluxo dos modelos para colocar uma regra.

  
  

### **00:23:13**

  

**Caio Quini:** A gente na época da PREPEC, a gente até falava, pô, eventualmente isso aqui vai virar um modelo. É que a gente não tem tempo para fazer e nem histórico para fazer isso agora, mas pode ser que no futuro a gente evolua para isso. Levar o Termination Score para lá já é uma evolução nesse nesse caminho. Eu acho que eu eu não fico assim, como a gente usa bastante a plataforma, eu não tenho muita preocupação sobre escalabilidade, sobre o monitoramento, mas acho que esse ponto que tanto você quanto falaram que a gente precisa se atentar, né? precisa ser monitorado, mas a plataforma permite esse monitoramento de uma forma relativamente natural, assim e simples, né? Toda tabela de eventos e tudo mais. Então, é mais questão da gente se atentar com esses combinados mesmo. E mas eu fico bastante tranquilo, sabe? Yeah.

**Ana Lucia:** Bom, beleza. Só para cetar a expectativa, eu vou enviar uma mensagem. Minha expectativa é honrar com compromissos, né? Sair da agenda ali da Mfley de Consignado com compromisso de voltar num canal que a gente tem de quem participa da Mflet consignado com Sérgio até sexta-feira agora para levar um status dessas evoluções, tá?

  
  

### **00:24:29**

  

**Ana Lucia:** Eh, eu vou mandar, minha ideia é mandar no máximo até a hora do almoço, porque, né, eles têm a questão do fuso horário ali, o Sérgio Ricardo. Então, eu queria mandar no máximo até a horária do almoço na sexta-feira. Eh, então eu peço que tudo que for evoluindo de agora até sexta vocês vão trazendo ali, por favor, no canal pra gente compilando essa visão e aí depois eu poder montar. Eu compartilho primeiro com vocês ali no canal o texto, tá, que eu vou mandar lá no no canal com com Sérgio, Ricardo e o pessoal da MFLE e aí eu mando ali na sexta, porque eu acho importante até sexta-feira a gente tentar evoluir o máximo que a gente consegue. Flávio, eu não sei se de repente aí no teu pacote de coisas alterar eh se tem algumas coisas que já daria para ir ajustando até sexta-feira. Talvez você não consiga fazer na completude, mas eu acho que fica um pouco ruim a gente passar a mensagem de que rodou uma semana desde a MFLE e a gente não evoluiu com,

**Flávio Costa Schechter:** V,

  
  

### **00:25:37**

  

**Ana Lucia:** entre aspas,

**Flávio Costa Schechter:** vamos estar fazendo,

**Ana Lucia:** nada, sabe?

**Flávio Costa Schechter:** ó. Vamos estar fazendo. Escreve no gerundio que tá tudo resolvido.

**Ana Lucia:** Ah, então vou deixar o seu mandar sua mensagem lá que comigo não funciona esse gerúndio

**Flávio Costa Schechter:** Os espanhóis não vão, os espanhóis os espanhóis não vão entender,

**Ana Lucia:** não.

**Flávio Costa Schechter:** né?

**Ana Lucia:** É, esse ger não funciona não.

**Flávio Costa Schechter:** É, não, a gente, a ideia, a ideia é a gente conseguir já tentar colocar algo no ar essa semana. Se não der, na pior das hipóteses, a gente vai ter número, tá? Que eu não tenho aqui agora, mas a gente consegue eh sim, número pelo menos assim, quantidade de regra, tá? O tempo, o tempo, só o tempo vai dizer, né? Mas aí mas a gente tá comprometido com isso também, tá?

**Ana Lucia:** Tá bom. Eh, vou tentar fazer assim que, tá, gente? Se eu só sentir ali que não tá tendo movimentação no canal, você achatona de marcar uma agenda síncrona pra gente bater as coisas antes do horário do almoço na sexta, mas se rolar assíncrono, não precisa.

  
  

### **00:26:38**

  

**Aurelio Saraiva:** Ó, ô, Nalo, uma dúvida. O horário do almoço da Espanha ou do Brasil? É o da Espanha.

**Ana Lucia:** Do Brasil.

**Aurelio Saraiva:** É do Brasil. Ah, tá.

**Ana Lucia:** Do Brasil.

**Aurelio Saraiva:** Porque é isso já é final do dia na Espanha, tá?

**Ana Lucia:** Isso não,

**Aurelio Saraiva:** Então, só para lembrar.

**Ana Lucia:** mas é isso. Assim, é sexta final do dia para o Sérgio. Para mim o prazo é sexta até sexta. E aí tem que ser sexta final do dia para ele,

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** porque final do dia nosso É muito tarde lá, né? Então até a hora do almoço eu mando essa mensagem,

**Aurelio Saraiva:** Uhum. Ah, não.

**Ana Lucia:** tá?

**Aurelio Saraiva:** Beleza. Só para saber se ele tava mesmo com pressão.

**Ana Lucia:** Não, ele falou até sexta, né? Ficamos ali de voltar até sexta. Então eu tô colocando o limite aí da nossa hora do almoço, que é final do dia ela para eles. Beleza, gente? A gente vai se falando ali no assíncrono.

  
  

### **00:27:25**

  

**Ana Lucia:** Então, se eu só sentir que a gente não tá se falando suficiente, vocêou achatona aí de puxar mais uma agenda. Beleza?

**Caio Quini:** Beleza,

**Rodrigo Silva De Carvalho:** Beleza.

**Caio Quini:** gente.

**Eduardo Costa:** Tá bom.

**Ana Lucia:** Isso é curto prazo, né? médio prazo, eh, eu vou pensar, mas eu acho que a gente vai ter que discutir alguma frente, pensando em médio prazo, para arrumar esse negócio. É um item muito estratégico paraa BU para ficar solto do jeito que tá. Eu ainda não tenho a resposta de como vamos resolver, mas eu acho que a gente vai ter que ter uma frente sobre isso.

**Caio Quini:** Concordo na Lu e eu não ia falar, eu cheguei a erguer a mão para falar, desistir, porque acho que isso é mais paraa frente. A gente tem bastante provocação, tá recebendo da da Karina de evoluir nos conceitos da precificação. E quando eu falo isso, eu quero dizer aumentar a complexidade. Então assim, se a gente tá tendo problemas agora, se a gente começar a pensar em fluxos diferentes, sequenciais de da precificação, isso vai impactar nosso tempo de resposta, né?

  
  

### **00:28:32**

  

**Caio Quini:** Então, acho que é é bom a gente olhar para isso de forma intencional mesmo.

**Flávio Costa Schechter:** Meu comentário é o contrário,

**Felipe Dias:** Uh.

**Flávio Costa Schechter:** o porque o Sérgio provocou, eh, e o time de políticas poderia pensar e talvez Priscing deveria também em fazer o negócio mais simples possível, né, para testar. Ele, ele fez essa provocação, né, tira tudo que tem aí para poder ver o Sempre fica, pô, fica. Tô inventando demais. Então, acho que tem e eu não tenho, eu não tenho resposta, né? Mas aí, para qual caminho que o negócio vai, né? para complexidade ou paraa simplicidade meio f\*\*\*.

**Caio Quini:** Nós vamos fazer vários testes, né? Mas só de ter os testes já aumenta a complicidade do price, né? Então, pô, vai ter teste com taxa fixa, vai ter teste sem taxa fixa, com banguela, sem banguela, aí o negócio vai ficar doido.

**Felipe Dias:** Um assunto que na que eu acho que a gente pode tentar explorar é o que melhoriza, a gente consegue fazer ainda ali no contexto da Crevo, tá?

  
  

### **00:29:29**

  

**Felipe Dias:** Porque a gente sempre teve problema com o tempo de resposta quando a CRO tava no meio do caminho. A gente teve ali num outro caso Termination Score também, sabe? Então a gente teve que fazer tipo, ó, uma política para, tipo assim, ó, tenta nesse daqui que o que responde mais rápido,

**Aurelio Saraiva:** Да.

**Felipe Dias:** senão bate nesse daqui, se não pô, é ruim, sabe? Esse tipo de estratégia. Aí eu acho que só a gente pode parar para discutir o papel da cri dentro desses fluxos,

**Aurelio Saraiva:** Что?

**Felipe Dias:** onde a gente precisa ter um tempo de resposta eh menor, tá? Yeah.

**Flávio Costa Schechter:** É, mas Yeah. O tempo de resposta do crio não demora, geralmente são as fontes, né? E aí as fontes são inevitavelmente consultadas de qualquer maneira.

**Felipe Dias:** Ah, tem muita coisa ali.

**Ana Lucia:** É,

**Flávio Costa Schechter:** É.

**Ana Lucia:** mas eu acho que a gente tem que, essa conversa eu acho que ela é válida, mas eu acho que a gente com casos reais, tipo, isso aqui está demorando, aí a gente mapeia, porque pode estar no crio, pode estar na fonte, pode estar no nossa indí interna também. Tem muitos pontos que quando a gente fala o crio tá com problema, muitas coisas na verdade podem estar com problema e a gente acaba também falando cri. Então para ser justo, acho que é legal a gente trazer os exemplos e a gente vai destrinchando, tá bom? Mas assim, um dia de cada vez, vamos focar o que a gente pode fazer no curto prazo. Agora eu vou sentar aqui com meus botãozinhos, pensar como é que a gente estrutura uma frente no médio prazo, nessa questão de proposta, tá bom? Valeu, gente. Obrigada aí. Bom dia.

**Rodrigo Silva De Carvalho:** Valeu, até mais.

**Ana Lucia:** Tchau.

**Rodrigo Silva De Carvalho:** Ciao.

**Eduardo Costa:** Valeu,

**Flávio Costa Schechter:** falou,

**Rodrigo Silva De Carvalho:** Ciao

**Flávio Costa Schechter:** gente.

**Felipe Dias:** Ciao.

**Eduardo Costa:** Co?

**Felipe Dias:** ครับ

**Flávio Costa Schechter:** Valeu. Valeu,

  
  

### **A transcrição foi encerrada após 00:31:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
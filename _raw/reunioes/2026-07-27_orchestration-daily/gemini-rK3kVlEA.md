# **ð Observações**  

 jul. 27, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA3MjdUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?usp=drive_web&tab=t.xt2c0g9vlqv) 

  
  

### **Resumo**

Reunião abordou atualizações operacionais, ajustes técnicos em fluxos e definições estratégicas para melhoria da observabilidade sistêmica.  
  
**Ajustes funcionais e endereçamento**  
Lançamento da atividade assistida ocorreu com sucesso. Decidiu-se que a aba de endereço será restrita à tarefa de residência para otimizar a escalabilidade.  
  
**Infraestrutura, observabilidade e logs**  
Problemas técnicos exigem melhorias na observabilidade e logs da aplicação. A equipe priorizará correções de infraestrutura para evitar gargalos operacionais na esteira.  
  
**Melhorias de processo operacional**  
Notificações do backoffice serão otimizadas via alertas no canal do Slack. Decisões sobre o histórico de leads focarão em discovery de negócio antes de implementações complexas.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Realizar Merge: Realizar o merge da funcionalidade que habilita o fluxo de consultor comercial e time de formalização.
  - \[Renato Filippelli\] Mapear Endereços: Mapear a necessidade de entrega de informações de endereço via interface de programação de aplicações com a equipe responsável.
  - \[Tatiana Nogueira\] Confirmar Mudança: Confirmar com o time de formalização a viabilidade de absorver a mudança de endereço no sistema.
  - \[Gustavo Bertolino\] Abrir PR: Submeter a solicitação de alteração para a aba de endereços assim que os pull requests anteriores forem aprovados.
  - \[Kauan Takeda\] Discutir detalhes: Discutir os detalhes técnicos da edição de endereço de veículo com o desenvolvedor Vinicius Rodrigues.
  - \[Tatiana Nogueira\] Consultar Procedimento: Consultar o colaborador André sobre o procedimento correto para criação de nova tarefa no quadro de gestão.
  - \[Tatiana Nogueira\] Alinhar Evolução: Alinhar o cronograma de evolução das funcionalidades comerciais com a Gabi.
  - \[Marcelo Rodrigues (Marcelinho)\] Investigar Emissão: Solicitar suporte ao Carlos da equipe de Aquisição para investigar a causa raiz dos problemas de emissão de eventos.
  - \[Mateus Alcova\] Ajustar Ícone: Realizar o ajuste do ícone na tela de introdução de pendências antes da revisão de código.
  - \[Mateus Alcova\] Priorizar Design: Analisar o documento com as melhorias de design sugeridas para priorizar as tarefas que serão executadas.
  - \[Ronaldo Dias\] Criar Automação: Implementar uma automação no Make para notificar a equipe sobre tarefas pendentes de formalização no Slack.
  - \[Renato Filippelli\] Gerar exemplo notificação: Criar um exemplo simplificado de notificação de alerta e encaminhar para os participantes.
  - \[Vinicius Rodrigues\] Mapear campos endereço: Coletar informações de endereço buscadas via CEP e persistir os dados no JSON do banco.
  - \[Raul\] Atualizar dashboard funil: Incluir eventos de visualização de página na análise de funil para identificar quedas por etapa.
  - \[The group\] Cancelar passos pendentes: Investigar e assegurar que o descarte de uma proposta cancele automaticamente todos os passos ativos associados.

  
  

### **Detalhes**

  - **Planejamento de Férias**: Ronaldo Dias e Vinicius Rodrigues conversaram sobre o agendamento de férias da equipe, enfatizando que não é permitido que os membros tirem férias simultaneamente, com um tom descontraído sobre a gravação da reunião.
  - **Implementação de Fluxo de Formalização**: Vinicius Rodrigues reportou o sucesso do lançamento da funcionalidade de "atividade assistida" para formalização, confirmando que a aprovação ocorreu de forma rápida e sem gerar erros no sistema. Ele também detalhou o refinamento realizado com Edu sobre a criação do subcurso de "endereço" em "asset", necessário para tratar casos de UFs divergentes e permitir que as informações sejam encaminhadas via BSP ([00:00:38](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.yu5b2va7pyex)).
  - **Integração de APIs**: Renato Filippelli e Vinicius Rodrigues alinharam a necessidade de um endpoint de API para que as informações de endereço sejam encaminhadas corretamente para o BSP Contracts, garantindo o fluxo de dados após o onboard ([00:01:46](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.necgy0p2cwbf)).
  - **Validação de Mudança de Endereço**: Tatiana Nogueira comprometeu-se a verificar com Gui e Henrique se a equipe de contratos tem capacidade para absorver a mudança de tratamento de endereço para o Gravame, prometendo um retorno após uma reunião à tarde ([00:02:43](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.t6aedaosqc8g)).
  - **Desenvolvimento da Funcionalidade de Endereço**: Gustavo Bertolino informou que dividiu os PRs da funcionalidade de endereço para facilitar o code review e fornecer evidências ([00:03:36](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.o43wv7cbsrhj)). Após discussão com Tatiana Nogueira e Ronaldo Dias, foi decidido que a aba de endereço será exibida apenas na tarefa de residência, visando evitar poluição visual e garantir escalabilidade ([00:04:53](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.17jvaujtlpg7)).
  - **Categorização na Zorro**: Kauan Takeda e Ronaldo Dias discutiram a implementação da categorização na Zorro, que depende de uma implementação pelo fornecedor WebPiic ([00:06:32](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.qus9rmn7op4z)). Ronaldo orientou Kauan a priorizar a edição de endereços antes de avançar com outras tarefas em paralelo, visando garantir a entrega das demandas atuais ([00:07:48](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.dl7tent1bbl2)).
  - **Nova Tarefa de Visibilidade no Portal**: Tatiana Nogueira solicitou que Kauan Takeda e Naonara incluam a visibilidade do tipo de lead e do canal de entrada no portal de operações, tanto nas decisões assistidas quanto nos detalhes da proposta, alinhando os próximos passos com Érica ([00:09:00](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.u1l1m7tfv22k)).
  - **Investigação do BOP de Segunda-feira**: Marcelo Rodrigues (Marcelinho) relatou que o problema no BOP de segunda-feira não foi a emissão do Kafka, mas possivelmente um erro na tela de formalização, que está sendo investigado com apoio da equipe de Acquisition ([00:09:52](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.71h33rjzdkz0)). Ronaldo Dias ressaltou a necessidade de cobrar melhorias na observabilidade e nos logs da aplicação, visto que o problema impactou a entrada de leads ([00:11:07](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.bg2or2m7ht6s)) ([00:12:49](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.h4ub608tpdem)).
  - **Desenvolvimento na Hub e Fluxo de Pendências**: Mateus Alcova atualizou sobre o progresso na Hub e o ajuste na tela de introdução, enquanto Mariana Munari Sampaio informou que está ajustando a tarefa de refluxo, focada na escolha de pendência pelo usuário ([00:15:06](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.f7fgfjcotw2v)).
  - **Infraestrutura e Correção de CEP**: Renato Filippelli comentou sobre o andamento de melhorias de infraestrutura e monitores. Ele também reportou correções implementadas para tratar casos de CEP inválido ou placa inexistente, garantindo que o fluxo prossiga para o cliente mesmo com falhas pontuais ([00:16:53](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.8k317z574xad)).
  - **Debate sobre Tratamento de CEP e Endereço**: Ronaldo Dias, Tatiana Nogueira e Renan Santos discutiram a necessidade de um melhor tratamento para CEPs que não localizam o endereço ([00:18:24](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.g7fwtmynhtxu)). O grupo debateu se a engenharia deveria focar em um tratamento para evitar o envio de comprovante de residência, concluindo que, embora o CEP seja obrigatório, o sistema precisa permitir a complementação dos dados faltantes para evitar gargalos na esteira ([00:19:21](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.brv99ytpyysj)).
  - **Melhorias de Design e Prioridades**: Tatiana Nogueira solicitou que Mateus Alcova revisasse uma lista de melhorias de design da Hub para definir o que pode ser priorizado na semana, mantendo a prioridade máxima na entrega da Hub Refluxo ([00:24:51](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.3s0gu8wdk26e)).
  - **Logs de Dados Bancários**: Ronaldo Dias pediu atenção para a implementação de logs que ajudem a identificar o erro de dados bancários em branco, para que o caso seja monitorado caso ocorra novamente ([00:26:03](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.m0lm6tl0yr4m)).
  - **Notificação de Tarefas de Formalização**: Renato Filippelli, Renan Santos e Ronaldo Dias discutiram a falta de notificação para o time de backoffice sobre novas tarefas de formalização ([00:28:00](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.lmi36ybxxijg)). Acordaram em avaliar uma solução simplificada utilizando alertas do Datadog para o canal do Slack, evitando a confusão visual causada por mensagens complexas ([00:29:57](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.dendxoniky83)).
  - **Processo de Identificação de Leads no Backoffice**: A equipe debateu a dificuldade operacional do backoffice em identificar o histórico de leads, concluindo que, no momento, a solução será processual, enquanto se discute no futuro formas melhores de notificação ou automação na carteira dos responsáveis ([00:31:35](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.lcsv4bkphn25)).
  - **Cancelamento de Agenda**: Renan Santos decidiu cancelar a reunião de refinamento agendada para o dia, permitindo que a equipe foque na finalização dos pontos pendentes ([00:35:46](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.ysegc7erwot7)).
  - **Análise de Métricas e Drop de Funil**: Marcelo Rodrigues (Marcelinho) e Renan Santos analisaram a queda de leads no funil de contratos ([00:39:02](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.6mu2cxk0xv2y)). Concluíram que é necessário melhorar a observabilidade e buscar apoio da equipe de dados para ter uma visão mais clara e em tempo real, evitando análises baseadas apenas em suposições ([00:37:33](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.ccz9hy97ry60)) ([00:42:48](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.4pwlckol6rpo)).
  - **Comunicação de Histórico no Backoffice**: Renan Santos e Gustavo Bertolino discutiram a dificuldade de manter um histórico claro das ações realizadas no lead ([00:46:32](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.3un733wzqgk7)). Concordaram que evitar funcionalidades precipitadas e focar em um discovery de negócio é o melhor caminho antes de implementar soluções complexas de histórico ([00:47:36](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.58o728fz46pq)).
  - **Descarte de Propostas e Limpeza de Steps**: A equipe discutiu o comportamento do sistema ao descartar uma proposta (LAP) e a necessidade de garantir que todas as steps associadas também sejam marcadas como canceladas, evitando que leads descartados permaneçam com steps pendentes visualmente ([00:52:07](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.amv6svn56apl)) ([00:53:46](https://docs.google.com/document/d/1bFvhs2MLpk67RQ8aL9lxLUwHoSLwkvDRCcrrK3kVlEA/edit?ouid=108913238464406425154#heading=h.39i8dp6kuv23)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=GgEY9469XsuvAnRaqiomDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 27, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:01**

  

**Ronaldo Dias:** Então, V, você já tá sabendo, quando você for pegar férias esse programa, por volta das 10, aí você aceita aqui com a sua conta pessoal, você vem, abre o board, porque senão não vai sair dele.

**Vinicius Rodrigues:** Ó, se tiver eu ou fun. Ó lá, o Gustavo entrou, ó. Gustavo também é proativo para

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** O Gu puxa também,

**Tatiana Nogueira:** é também puxa.

**Ronaldo Dias:** né? O Gu puxa também.

**Tatiana Nogueira:** É verdade.

**Ronaldo Dias:** Ó, vocês não podem tirar férias junto,

**Vinicius Rodrigues:** É.

**Ronaldo Dias:** hein?

**Tatiana Nogueira:** Não pode.

**Gustavo Bertolino:** Bom dia,

**Tatiana Nogueira:** proibido.

**Vinicius Rodrigues:** Bom

**Ronaldo Dias:** Bom dia.

**Marcelo Rodrigues (Marcelinho):** Ne.

**Ronaldo Dias:** Ô, pior que tá,

**Gustavo Bertolino:** pessoal.

**Ronaldo Dias:** você botou para gravar bem ou soltando a piada que não pode,

**Tatiana Nogueira:** Bom

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** dia.

**Ronaldo Dias:** né?

**Tatiana Nogueira:** dia.

**Ronaldo Dias:** Falando pro pro V entrar nas férias. Não pode. É brincadeira, viu, gente? Pelo amor de Deus. Tem filho para criar,

**Tatiana Nogueira:** Já era. Vou tá gravado.

  
  

### **00:00:38**

  

**Tatiana Nogueira:** Tá

**Ronaldo Dias:** hein?

**Vinicius Rodrigues:** É, vamos lá.

**Tatiana Nogueira:** gravado.

**Vinicius Rodrigues:** Eh, então, comigo, eu tô com essa teste aqui, tá? World to Prod, né, que habilitar lá o fluxo eh consultor comercial e time de formalização. Eu só não fiz o merge ainda porque eu deixei para fazer hoje, porque na sexta a gente ligou a funcionalidade lá de de atividade assistida para formalização, daí eu não queria correr o risco de gerar algum bug e tudo mais. Então, eh, a formalização deu bom, inclusive passou até um caso lá no fim da sexta. Maravilha. Eu até assustei porque foi muito rápido. Eu até imaginei, meu Deus, até um furo. E o L foi direto, não é? Não passou na de contrato e foi embora. Mas não, eh alguém apro Isso.

**Ronaldo Dias:** Tem certinho. Foi aprovado mesmo,

**Vinicius Rodrigues:** Ainda bem.

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** E essa aqui já é para criar o recurso de asset, tá? O perdão, o recurso, o subcurso de address em asset. Então refinei ali junto com com o Edu em de formar CNC. Daí a gente aprovou e a gente pode seguir com com o que a gente refinou.

  
  

### **00:01:46**

  

**Vinicius Rodrigues:** Beleza?

**Tatiana Nogueira:** Para que que precisa desse recurso emit?

**Vinicius Rodrigues:** É o é o endereço,

**Tatiana Nogueira:** Ah,

**Vinicius Rodrigues:** né?

**Tatiana Nogueira:** tá bom.

**Vinicius Rodrigues:** pra gente poder Isso.

**Tatiana Nogueira:** É por causa da F divergente.

**Ronaldo Dias:** Isso.

**Tatiana Nogueira:** Lembrei, lembrei, lembrei. Tá bom. Yeah.

**Vinicius Rodrigues:** Perfeito,

**Renato Filippelli:** Talvez mapear isso em contracts, né,

**Vinicius Rodrigues:** perfeito.

**Renato Filippelli:** também.

**Vinicius Rodrigues:** O Renan já sinalizou que a gente vai ter que passar eh alguém eh depois de BSP, né, que é onde a gente faz o onboard em servicing, dali em diante a gente precisa desse desse endereço. Então a gente precisa passar isso via BSP Contes encaminharem essa informação, né? Aí o

**Gustavo Bertolino:** Mas vai passar de maneira aberta também ou pelo ID ele já o BSP

**Vinicius Rodrigues:** Ren

**Gustavo Bertolino:** busca? Ah, beleza, beleza.

**Vinicius Rodrigues:** Pel aí eu não sei se para mapear já vale tentar mapear isso lá com o

**Renato Filippelli:** Tudo

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** pessoal Renato de de BSP como seria essa esse

**Renato Filippelli:** Cara,

**Vinicius Rodrigues:** encaminhamento não

**Renato Filippelli:** se tiver um cur open API ali, acho que a partir disso a gente já consegue.

  
  

### **00:02:43**

  

**Renato Filippelli:** Então não,

**Vinicius Rodrigues:** perfeito.

**Renato Filippelli:** se se quebrar a atividade e pelo menos entregar o o esqueleto da PI, a gente já consegue falar com eles.

**Vinicius Rodrigues:** Ah, perfeito. Maravilha.

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** Fechou.

**Ronaldo Dias:** tem uma dúvida, Tati. Ô Renan tá aqui com a gente? Nem não vi aqui, mas que acho que a Tati participou lá do papo, né? O Renan falou para mim que vocês conversaram já com, não sei se foi com Gui ou com Henrique ou com ambos sobre essa mudança. Eles chegaram a passar uma previsão de se eles conseguiriam absorver por agora?

**Tatiana Nogueira:** Qual que era a mudança? Desculpa.

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** R.

**Ronaldo Dias:** a gente tá adicionando o endereço, no caso, da UEF divergente,

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** e esse endereço tem que ser passado para contracts porque é com base nele que a gente vai subir o Gravam.

**Tatiana Nogueira:** sim, sim. Eu acho que eles vão conseguir sim, mas eh a gente tem um papo hoje à tarde da gente dar um double check melhor, tá?

**Ronaldo Dias:** Tá boa.

**Tatiana Nogueira:** Mas entendi que sim.

**Ronaldo Dias:** Isso aí, Renato. Senão eu participava da dele lá e dava uma cutucada

  
  

### **00:03:36**

  

**Tatiana Nogueira:** Tava vendo,

**Ronaldo Dias:** também.

**Tatiana Nogueira:** tava vendo o vídeo aqui do do Gustavo da do endereço, mas depois a gente fala. Yeah.

**Ronaldo Dias:** Belê.

**Gustavo Bertolino:** Beleza.

**Vinicius Rodrigues:** Fechou.

**Gustavo Bertolino:** Boa. Eh, o F ali de endereço já consegui testar localmente. Fiz até um vídeo com um vídeo de evidência ali. Tem uns PRzin aberto ali. Quebrei um PR maior que tava com bastante código ali para facilitar o code review. gerou certo empilhamento ali, mas acho que agora vai ficar mais fácil de fazer o code review, porque tá em bloquinhos bem bem isolados ali com poucas mudanças. E aí tô com essa tesque só do que é a última perninha ali, né, do do que é justamente o teste que eu fiz ali localmente, que é para prover o form em formato de tab ali no no decisão assistida. Então, assim que esses PRs forem aprovados, eu já abro esse esse último PR para Tab, tá? Aí a gente pode já ter o forb de endereço ali provisionado e eh disponível para utilizar.

**Tatiana Nogueira:** Boa. Ô Gu, uma dúvida. Eh, a aba de endereço só vai aparecer quando tiver nessa

  
  

### **00:04:53**

  

**Gustavo Bertolino:** Então,

**Tatiana Nogueira:** tarefa?

**Gustavo Bertolino:** a gente pode eh a gente pode eh eh parametrizar isso, tá, Tati? Eu posso mostrar em todas as tarefas ou só em uma tarefa, por exemplo, só de residência.

**Tatiana Nogueira:** Uhum.

**Gustavo Bertolino:** Aí você me fala que eu que eu ajusto aqui que e é e esse ajuste é justamente

**Tatiana Nogueira:** Tá. Tô na dúvida.

**Gustavo Bertolino:** nessa tarefa que eu tô tocando, tá? Se precisar mostrar em todas ou em só em uma,

**Tatiana Nogueira:** Uhum.

**Gustavo Bertolino:** eu consigo ajustar,

**Tatiana Nogueira:** Tá, eu vou confirmar aqui com formalização.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** É que eu acho que se fosse para 100 todas eu talvez colocaria no visualizador,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** porque senão daqui a pouco a gente vai tá a gente vai tá poluindo daqui a

**Tatiana Nogueira:** eu tô mais a favor de deixar só na tarefa,

**Gustavo Bertolino:** É, é.

**Tatiana Nogueira:** porque eu acho que vai ficar esquisito aquela. Eu também.

**Ronaldo Dias:** pouco muita coisa editando, não vai escalar bem,

**Tatiana Nogueira:** É isso. Eu pensei exatamente isso.

**Gustavo Bertolino:** E eu,

**Ronaldo Dias:** galera.

**Tatiana Nogueira:** Vamos deixar só na tarefa então.

  
  

### **00:05:35**

  

**Tatiana Nogueira:** Não vou nem perguntar

**Gustavo Bertolino:** tá, e eu fui ali,

**Tatiana Nogueira:** para

**Gustavo Bertolino:** então eu coloquei só na tarefa de residência. Aí, tipo, a gente pode também flexibilizar isso, tá

**Tatiana Nogueira:** acho que é na de residência mesmo, né?

**Ronaldo Dias:** Eh

**Tatiana Nogueira:** Pode ser isso. Fechou.

**Ronaldo Dias:** Ja.

**Tatiana Nogueira:** só na tarefa de residência.

**Gustavo Bertolino:** bom?

**Tatiana Nogueira:** Então,

**Gustavo Bertolino:** Tá.

**Renato Filippelli:** É importante a gente deixar nas tarefas porque não tem políticas avaliando alterações de dados direto na na de proposta. Então vamos por horas travar. nas alterações assistidas, né?

**Gustavo Bertolino:** É, eu nem coloquei no visualizador, tá gente? Coloquei só no decisão

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** mesmo.

**Vinicius Rodrigues:** Acredito que a mesma premissa vale pro endereço de veículo, né?

**Gustavo Bertolino:** Ah, com certeza.

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** Ah.

**Vinicius Rodrigues:** Fechou. Vamos passar pro

**Kauan Takeda:** Ó,

**Vinicius Rodrigues:** Cauan.

**Kauan Takeda:** daí a essa daí eu só puxei mesmo, mas é para fazer reutilizar que eu vou tá usando para editar aba de ainda do endereço de veículo, mas ainda vou discutir com Vini os detalhes.

  
  

### **00:06:32**

  

**Kauan Takeda:** Código mesmo não fiz. Daí eu vou pular um pouco para CJ to ou a gente pula depois? É melhor fazer depois, Ronaldo.

**Ronaldo Dias:** Tá.

**Kauan Takeda:** Ou já vai falando aí.

**Ronaldo Dias:** Ah, já aproveita, mano. Já tá com você que senão mais fácil.

**Gustavo Bertolino:** M.

**Kauan Takeda:** Daí sexta a gente teve eh a gente colocou a web pique, deu uns, eles finalizaram metade, vão tentar finalizar essa semana uma outra metade lá, só que essa primeira metade já gerou algumas mudanças que a gente vai precisar fazer. E daí eu comecei a puxar, né? E também come eh começou a puxar aí uma parte vai falar mulher.

**Ronaldo Dias:** Boa. Acho que eu só ia sugerir para vocês, eh, boa, tá? Contexto pros demais,

**Kauan Takeda:** Ah,

**Ronaldo Dias:** tá? Eh, a carterização na Zorro,

**Kauan Takeda:** tá.

**Ronaldo Dias:** pessoal, ela depende de uma implementação pelo pela web, que é o fornecedor nosso, que a consultoria que presta serviço pra gente relacionado a Zorro, tá? Então, uma parte de desenvolvimento fica do nosso lado, uma parte de desenvolvimento fica do lado deles, tá? Eh, o time tinha feito ali a carterização de formalização em CJ to us, o que dava pra gente fazer sem a dependência da da web piic.

  
  

### **00:07:48**

  

**Ronaldo Dias:** E aí começou a trabalhar. Agora a gente foi fazer um um teste mais integrado ali, viu alguns pontos opção de ajuste. Aí só o que eu ia sugerir, Kauan, eh, não sei se é possível, tá? Mas talvez para você seguir focado no na que você tá aqui no board de orquestration aqui de da edição de endereço e talvez a na tocar a parte da carterização ou pelo menos, sei lá, eu tentaria finalizar o que você tá fazendo aqui antes de puxar outra, tá?

**Kauan Takeda:** Tá. Eh,

**Ronaldo Dias:** Mais foco na outra. Questão você ficar com duas em paralelo,

**Kauan Takeda:** como a Uhum.

**Ronaldo Dias:** tá?

**Kauan Takeda:** Mas como a minha tá dependendo um pouco do Gus e um pouco do Vini, daí nesse meio tempo eu eu puxei.

**Ronaldo Dias:** Aham.

**Kauan Takeda:** Era uma na minha parte era uma parte mais simples.

**Ronaldo Dias:** Ah, belê.

**Kauan Takeda:** Acho da Nike é mais maior mesmo.

**Ronaldo Dias:** complexo não.

**Kauan Takeda:** É.

**Ronaldo Dias:** Perfeito.

**Vinicius Rodrigues:** p\*\*\*\*,

**Tatiana Nogueira:** Eh,

**Vinicius Rodrigues:** fechou.

**Tatiana Nogueira:** depois eu só queria entender Caô e Naonara, como é que tá aí o backlog de vocês, porque eh tem uma tarefinha ali que eu queria pedir para vocês, que eu tô vendo com a Érica, que นะ Deixa eu tentar lembrar.

  
  

### **00:09:00**

  

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Pop,

**Tatiana Nogueira:** para dar visibilidade no portal de operações o o tipo do lead e o canal de

**Ronaldo Dias:** né?

**Tatiana Nogueira:** entrada. Eh, e aí quando eu liberasse esse desse, eu queria colocar

**Kauan Takeda:** É, hum.

**Tatiana Nogueira:** essa.

**Kauan Takeda:** Mas aí na página de decisões assistidas ou na de proposta, detalhes de proposta ou nas na listas.

**Ronaldo Dias:** Угуm.

**Tatiana Nogueira:** Eu acho que nas duas, tanto decisões assistidas quanto na Lápia.

**Kauan Takeda:** OK.

**Tatiana Nogueira:** Vaz, né?

**Kauan Takeda:** Uhum.

**Tatiana Nogueira:** A Érica deu um joinha. Tá bom. Aí eu eu vou falar com o André porque eu não sei ainda, tipo, como é que faz para criar no board. Falei mandei pro Ronaldo, acho, né, ou como é que a gente faz para criar isso no board que eu não tenho acesso, enfim. E aí eu também tô preocupada ali com os próximos passos da parte de comercial, né, como é que vocês vão evoluir, porque vocês estão fazendo em pedacinho, mas e as demais features, né? Aí, então vou bater um papo com a Gabi também para me alinhar com ela. Como é que a gente faz aqui para evoluir, tá?

  
  

### **00:09:52**

  

**Tatiana Nogueira:** M.

**Kauan Takeda:** Tá aí essa parte de até esqueci, mas depois a gente escreve certinho os detalhes dessa que pedir para ficar mais gravado,

**Tatiana Nogueira:** É,

**Kauan Takeda:** né?

**Tatiana Nogueira:** se quiser eu faço por fora a história, sei lá, a gente vê direitinho, a gente se fala. M.

**Kauan Takeda:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Bom, eu coloquei eh em hold essas duas ali, porque essa do JWT eu vou só revisar lá os novos sistemas que a gente tem, né? Tô deixando aí fazer lá isso daí, mas tá em segundo plano. Eu parei para focar lá na questão até dos BOPs lá, porque o pessoal devolveu pra gente lá para preencher o pósmem. Eu preenchi o pósmem e coloquei como causa inconclusiva aquele BOPE de segunda-feira, porque foram encontradas a as métricas lá que a emissão, aquele problema não era aquisi que nem a gente viu. Então a emissão do Cafca não era o problema na causa raiz, né? E aí eu deixei cozinhando aqui e agora devolvi pedir uma ajuda de novo pro pro Carlos lá de Acquisition, que é o Stef Aquisition, para ele dar uma olhada nesse ponto, porque parece ter alguma coisa dentro do forme.

  
  

### **00:11:07**

  

**Marcelo Rodrigues (Marcelinho):** Então o problema não era emissão de evento do Cafka, era alguma coisa, talvez algum erro que acaba colocando na tela que ele não emitiu complet da tela. Essa é a hipótese que tá rolando, tá? E aí é importante isso porque vai que acontece de novo, né? Eh, e acho que faz até sentido, né? Porque essa tela é justamente o de directs, que é o que a gente sente mais na esteira, que a gente não trata B2B, tá? Então, só esse é assunto aí que tá rolando

**Ronaldo Dias:** Boa. Mas Marcelinho,

**Marcelo Rodrigues (Marcelinho):** aí.

**Ronaldo Dias:** acho que aqui acho que a gente cobrar eles mais, tá? Até acho que tipo quando você falou que, pô, não era causa raiz, eu falei: "Put, será que tinha alguma coisa depois?" Mas achei até estranho porque foi o restarting acquisition que destravou a coisa. Mas eu acho que esse de p dive,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** essa análise mais ali é é a gente cobrando eles, tá? Acho que não é necessariamente a gente fazendo.

**Gustavo Bertolino:** E dado dado que o E só um complemento,

**Marcelo Rodrigues (Marcelinho):** Isso.

  
  

### **00:11:57**

  

**Gustavo Bertolino:** dado que o L Yeah. Eu também já iria pela pelo caminho de que em alguns navegadores a gente faz o o tenta enviar proposta, ele não envia. E isso também não poderia ter relação ali com esse

**Marcelo Rodrigues (Marcelinho):** É que foi num período específico, foi bem segunda-feira,

**Gustavo Bertolino:** problema.

**Marcelo Rodrigues (Marcelinho):** teve uma um drop grande assim, ó, de quantidade de lises que entraram, aí deu restarting na acquisition misteriosamente, voltou ao normal. Esse é um ponto que é assim é um trabalho, tá de convencimento,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** tá Ronaldo, você senti uma resistência lá. Então é esse o ponto assim, eu tava conversando, então tive que coletar métrica para provar, porque ah não, ó, tá aqui, ó. Tá vendo, ó? Ó aqui,

**Ronaldo Dias:** А

**Marcelo Rodrigues (Marcelinho):** ó, a quantidade é essa. Falei, tá, quantidade é essa, mas olhando de auto, olha aqui, ó, nosso painel, tá vendo? E aí eu eu soltei lá e para fazer uma mastigada lá mais ampla, porque como eu conheço aquele ponto da e já tem skill para isso, né, que explica como é que é a sequência para provar isso daí.

  
  

### **00:12:49**

  

**Marcelo Rodrigues (Marcelinho):** Então, tive esse trabalhar mais, mas aí eu devolvi para ele, falei: "Cara, a gente precisa sair lá, né?

**Ronaldo Dias:** Se pegar muito lá, eu começar a te demandar mais aqui, dá um toque que eu entro na conversa. Porque, cara, não tem nem o que a gente tá metendo pedir,

**Marcelo Rodrigues (Marcelinho):** Uhum. É,

**Ronaldo Dias:** cara. Ou é muita coincidência,

**Marcelo Rodrigues (Marcelinho):** então,

**Ronaldo Dias:** eles vão ter que provar pra gente essa coincidência, porque foi o restart voltou.

**Marcelo Rodrigues (Marcelinho):** Pois é,

**Ronaldo Dias:** Assim, é algo lá.

**Marcelo Rodrigues (Marcelinho):** cara.

**Ronaldo Dias:** Aí se não for, tipo, putz, eles que vão ter que provar que não foi, porque a gente restartou no BOP e resolveu.

**Marcelo Rodrigues (Marcelinho):** É, foi bem na É, então foi bem na hora, entendeu?

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Foi o que eu falei para ele. Falei: "Cara, e tá tudo bem, esses números aí, outra tá tirando métrico em cima de log".

**Ronaldo Dias:** tem.

**Marcelo Rodrigues (Marcelinho):** Eu falei, cara, primeiro ponto, ó, um ponto já que já sabe, vocês têm que melhorar a observabilidade, cara, porque a IA não conseguiu, ela ficou patilhando em um monte de lugar porque tem muito ponto cego na aplicação.

  
  

### **00:13:34**

  

**Marcelo Rodrigues (Marcelinho):** Vamos melhorar isso aí. Não tem visão de nada lá, cara.

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** Nada. Mas enfim, aí vamos ver aqui qualquer coisa.

**Ronaldo Dias:** Acho que o Renan desistou. Acho que não sei se ia falar algo que falamos.

**Renan Santos:** Ah, não, porque a gente já tomou mais tempo, cara. Porque eu ia só comentar que o se for no primeiro BOP,

**Ronaldo Dias:** Tá.

**Renan Santos:** cara, não faz sentido ser no front problema porque o restart do da PI que resolveu, não tem não pode ter relação.

**Marcelo Rodrigues (Marcelinho):** Não.

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Aí teve o segundo BOP que

**Marcelo Rodrigues (Marcelinho):** mas ela pode alguma consulta, por exemplo,

**Renan Santos:** talvez

**Marcelo Rodrigues (Marcelinho):** se ela tem alguma consulta que carrega na tela e tá dando erro, sei lá, tal, a pessoa não consegue avançar na tela,

**Renan Santos:** é,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** ainda seria um problema de back,

**Marcelo Rodrigues (Marcelinho):** Eu falo ali, mas é BF,

**Renan Santos:** mas entendi.

**Marcelo Rodrigues (Marcelinho):** é isso.

**Renan Santos:** Não, não, não é evento.

  
  

### **00:14:11**

  

**Marcelo Rodrigues (Marcelinho):** BFE.

**Renan Santos:** Entendi. Não é evento, mas é a PI respondendo por fronte. poderia terado e boa,

**Marcelo Rodrigues (Marcelinho):** Exato. Exato. Uhum. É, não, não, não é bug de fronte realmente, alguma coisa de API, mas é naquele meio termo ali até completar, enfim, até tá maior, mas aí o foco maior acho que é vale depois a gente fazer no a conversa aqui pós dele pra gente pegar mais métricas que do nosso lado a gente também não tem aí mudou de assunto, né? A gente não tem uma métrica clara de funil ali. A gente tem dúvida em alguns drops que estão rolando pra gente avaliar.

**Vinicius Rodrigues:** Fechou. Vai lá, Mat.

**Mateus Alcova:** Boa. Do meu lado, eh, eu voltei pra parte de refluxo ali, tá, pessoal, na hub. Eh, basicamente, então, na sexta, né, a gente codou aquela tela aí, tá até em em dev ali. Só vou arrumar o ícone mesmo. Aí já dá para colocar para cor de review.

  
  

### **00:15:06**

  

**Mateus Alcova:** A tela é de introdução, a pendência, né? E a de cima só falta basicamente eh fazer o slider lá, fazer funcionar duas pendências ao mesmo tempo. É isso que eu tô tentando até case para que a não entendeu de primeira assim, sabe? E tô anotando pra gente ajustar isso.

**Vinicius Rodrigues:** Beleza.

**Mariana Munari Sampaio:** Eu tô seguindo com o desenvolvimento dessa tarefa que que é a parte do refluxo, né, para fazer o o fluxo mesmo. Eu dei uma pausa nela porque o Mateus deixou alguns comentários no nessa tarefa que tá em COD review. Eu tô terminando de ajustar e fazendo o teste dela, que é aquela do usuário poder escolher o independente, né, qual ele quer realizar das Pode falar.

**Renan Santos:** Não ia perguntar se a gente chegou a criar aquela que a gente discutiu com o Raul de Boa. Beleza. Daí fica na fila. Pode ficar pro final, tá? Não precisa de urgência não.

**Mariana Munari Sampaio:** Beleza. Na minha parte é isso.

**Vinicius Rodrigues:** Net Так.

**Renato Filippelli:** Boa, cara. Não, não atuei em nenhuma dessas, mas a princípio eu tava dando uma olhada nas no mesmo que a gente fez de remoção de banco do Auto Luan também tem Lua Proposal e ali é mais caro, é 170. Eu acho que tem eh Multizone no banco, então a gente tá removendo também.

  
  

### **00:16:53**

  

**Renato Filippelli:** A parte de estratégia da de Person é um é um assunto bem bem complexo, né? Então eu tô coletando informações ainda, sem de fato trazer alguma coisa paraa gente mudar essa semana para não atrapalhar as entregas que a gente tá prevendo. Mas eu tô em conversas com motores ali de algumas informações que a gente coleta da eh da política e tá persistindo em pers que pode atrapalhar a gente. E eu tô em paralelo rodando o cloud em algumas avaliações de infra e melhorias que a gente pode ter de monitores. Então, tô fazendo esse trabalho um pouco mais esporádico e eu tô abrindo tickets para isso também, giras, né, no caso, que é o último. Aí,

**Vinicius Rodrigues:** Beleza.

**Renato Filippelli:** ah, um ponto importante, a gente pegamos eh, deixa eu tentar ser resumir aqui. Quando a gente cria a na nova arquitetura a proposta, tem casos que a gente recebe algumas informações, por exemplo, de CEP inválido e de placa que não existe nem

**Ronaldo Dias:** M.

**Renato Filippelli:** assets. Aí eu abri essas duas trades em paralelo. Ã, no caso de CP, eu entendo que seja mais o time de acquisition e de assets. O Edu deu uma mão ali que talvez a gente possa consultar um um fall de algum outro birô externo para pegar as informações de placa, mas eu corrigi na nossa aplicação para que se tiver alguma falha nesse processo ele volte pro fall.

  
  

### **00:18:24**

  

**Renato Filippelli:** Antes ele ficava travado o lead, tá? Então ele vai seguir o fluxo pro cliente e não vai ser impactado nesse cenário. Aí a correção definitiva a gente vai fazendo assim.

**Ronaldo Dias:** Deixa eu até aproveitar esse tema que o Renato trouxe de CP. Eh, Tati, será que a gente não consegue tentar uma priorização lá com Acquisition para eles colocarem o tratamento quando o CP não localiza o endereço?

**Tatiana Nogueira:** Foi a provocação que o Speranzini fez. Tipo, a gente tá viabilizando lá a edição de endereço, mas essa não é a causa raiz, né?

**Ronaldo Dias:** É,

**Tatiana Nogueira:** A gente pode tentar lá com o Léo,

**Ronaldo Dias:** é porque assim, às vezes a gente tá pedindo comprovante residência para um cliente que se ele tivesse preenchido,

**Tatiana Nogueira:** tá? É bug.

**Ronaldo Dias:** ah, médio, né? Eu acho que foi uma falta de um tratamento que deveria ter sido feito.

**Tatiana Nogueira:** Por que que tem branco?

**Ronaldo Dias:** Não,

**Tatiana Nogueira:** A gente sabe.

**Ronaldo Dias:** não é porque simplesmente não tem. Quando a gente busca o CEP e é um CEP pra cidade inteira,

**Tatiana Nogueira:** Ah, tá bom que a gente não pede o dado, né? Ah,

**Ronaldo Dias:** ele não pede o dado.

  
  

### **00:19:21**

  

**Tatiana Nogueira:** eu já tinha pedido isso.

**Ronaldo Dias:** Então eu não sei se foi bug ou foi intencional,

**Tatiana Nogueira:** Deixa eu perguntar.

**Ronaldo Dias:** mas se foi intencional, tu tipo, putz,

**Tatiana Nogueira:** Eu já tinha pedido

**Ronaldo Dias:** a gente tá dando uma jornada facilitada no topo e muito pior na sequência,

**Tatiana Nogueira:** isso.

**Ronaldo Dias:** que é muito melhor eu digitar o endereço e talvez não precisar mandar um compromidência, minha opinião, né? Do que eu ter que só preencher meu CP e mandar um comprometência que é chato de pegar,

**Tatiana Nogueira:** É para fazer igual home,

**Ronaldo Dias:** sabe?

**Tatiana Nogueira:** né?

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Eu já tinha pedido,

**Ronaldo Dias:** então eu tá eh eu tentaria dar uma cutucada aí

**Tatiana Nogueira:** vou perguntar se ele priorizou. M.

**Ronaldo Dias:** porque pode ser uma alavanca pra gente não precisar pedir comprovante de endereço, tá? E o N parece que é grande porque é um dos principais motivos é ou diminuir, né? Ou diminuir é um dos principais motivos que a gente tá derrubando lá as coisas em na análise do comprovante de residência, tá? Não é tão inexpressivo assim não.

**Renan Santos:** Boa. Acho que eu ia falar do outro assunto, mas acabei olhando o CEP ali.

  
  

### **00:20:21**

  

**Renan Santos:** O CP no LFM é obrigatório hoje, tá? Ele pode ser que a pessoa coloque um CP que não existe realmente,

**Ronaldo Dias:** ó

**Renan Santos:** aí teria esse esse complemento, tá? Mas hoje é obrigatório colocar um CP válido. Ele valida se tem o CP, se não tiver ele não deixa seguir, tem que ser um CP válido. Eh, o problema é que ele não deixa complementar os dados faltantes, né? Que é o que a gente vai ter que fazer no no backoffice lá. Aí talvez vale alinhar essas duas coisas, né? Além de completar o endereço todo e a partir do CP, né? Pegar o endereço completo ali, garantir que ele tá completo, deixar a pessoa editar lá, né? Já colocou inseri os dados ali.

**Ronaldo Dias:** M. M. Eu acho que aqui a mudança não é só em acquisition, né? Acho que a mudança f vem nesse caso, infelizmente também na esteira antiga, que eu acho que a gente não tá preparado para receber o endereço completo ali no get de acquisition na hora de criar o lead, provavelmente,

**Renan Santos:** É,

**Ronaldo Dias:** né?

**Renan Santos:** mas a gente não resolveria estira antiga, né?

**Ronaldo Dias:** É que acho que não tem como tem como só resolver pra

**Renan Santos:** Tem porque são campos novos,

  
  

### **00:21:19**

  

**Ronaldo Dias:** nova.

**Renan Santos:** né? a gente vai ter um campo, campos a mais na em acquisition que a estira antiga não consome, a gente vai passar a consumir, pega o endereço completo de acquisition, então continuaria o problema, daria para fazer uma correção lá também para para evitar, né?

**Ronaldo Dias:** Tá,

**Renan Santos:** Eh,

**Ronaldo Dias:** mas é a gente já tem alguma coisa já batendo aqui existe um do nosso lado,

**Renan Santos:** não sei se priorizariam,

**Ronaldo Dias:** não, né?

**Renan Santos:** a gente a gente cadastra os dados do lead na lap a partir daquis. Então,

**Ronaldo Dias:** Ah, tá.

**Renan Santos:** a gente bate lá para pegar o dado isso,

**Ronaldo Dias:** Então daria para resolver só do nosso lado. Ah, então perfeito.

**Renan Santos:** né?

**Ronaldo Dias:** Eu achei que a gente tava se baseando no core para para criar lap.

**Renan Santos:** Ah, não é, é que daí realmente se eu tivesse que criar o lead primeiro e pegar os dados do lead,

**Vinicius Rodrigues:** M.

**Renan Santos:** eu ia ter que fazer o lead e ter o endereço, tem mais trabalhoso.

**Ronaldo Dias:** Aham. Tá. Então,

**Renan Santos:** M.

**Vinicius Rodrigues:** A a este antiga faz o mesmo procedimento,

**Tatiana Nogueira:** B

**Gustavo Bertolino:** Mas é exatamente é isso que eu ia falar.

  
  

### **00:21:59**

  

**Ronaldo Dias:** putz.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Tipo, eles vão se beneficiar também do com essa feature,

**Vinicius Rodrigues:** É isso.

**Gustavo Bertolino:** né? tanto a esteira nova como a antiga.

**Vinicius Rodrigues:** Exato. Aí a diferença é que lá quando você não tem o endereço completo, eh, você tem uma ficha incompleta e com uma ficha incompleta você precisa de de um atendimento comercial, você não segue automaticamente. Então a tratativa já acontece logo no início da esteira, né? Alguém já entra em contato para coletar essas informações faltantes aí.

**Ronaldo Dias:** É bom, a Tati já trouxe uma notícia aqui pra gente. Eles não vão conseguir priorizar. Então acho que é aquela ver nossa lista de coisas para fazer prioridades, se a gente acha que é relevante um innerce, mas eu acho que precisamos de mais número para tomar um uma decisão aqui. Se a gente encara essa treta do Trouble Winner,

**Renan Santos:** Esse é treta mesmo, hein, cara.

**Ronaldo Dias:** tem que criar uma piar campo no banco. Esse é mais,

**Renan Santos:** Não tem um monte, cara.

**Ronaldo Dias:** mas

**Renan Santos:** Tem que testar a B lá no uniform para ver se não vai cair conversão, porque eles no passado, eu sempre bastante essa técnica,

**Ronaldo Dias:** é,

**Renan Santos:** o passado é bem passado, tá?

  
  

### **00:23:02**

  

**Renan Santos:** faz bastante tempo, dá para testar de novo, mas se a gente coloca ali, eles começam a achar que baixou a conversão, eles vão pedir para alterar.

**Ronaldo Dias:** eu vou pedir para tirar, né?

**Renan Santos:** Aí é um trabalho eh grande que é banco,

**Ronaldo Dias:** É,

**Renan Santos:** BFF, fronte, validação, cheio de coisa ali para talvez não resolver,

**Ronaldo Dias:** ó. E eu jogar jogar a bomba aqui pro Kauan.

**Renan Santos:** sabe?

**Ronaldo Dias:** Coitado do cão é craque, pelo menos o de home, né? Em adicionar campo no leador. Fizemos bastante em home ali porque a gente levou boa parte do do PA lá pro pro Lead Form.

**Tatiana Nogueira:** Credo\!

**Ronaldo Dias:** Boa parte não, todo o processamento foi para

**Renan Santos:** Boa.

**Ronaldo Dias:** lá.

**Renan Santos:** Eu acho válido tentar se a gente tiver o ganho é claro pra gente, né? É que putz, o ganho era mais claro atrás ali, né? A gente finalizando a questão do endereço, a gente consegue resolver. Só que a gente tá resolvendo de forma ruim, né?

**Ronaldo Dias:** É,

**Renan Santos:** Precisando um ano lá e completar o endereço.

**Ronaldo Dias:** acho que aqui a diferença é eh o envio do comprovante

**Renan Santos:** Ah, do comprovante você falou, né?

  
  

### **00:23:57**

  

**Renan Santos:** de

**Ronaldo Dias:** Good. Talvez nosso ponto aqui é,

**Renan Santos:** comprom.

**Ronaldo Dias:** acho que teria que calcular, né, o qual é o gap que a gente perde por não envio de comprovante de residência que a gente poderia ter aprovado.

**Renan Santos:** Eu só confirmaria,

**Ronaldo Dias:** Só não sei se o N justifica, tá?

**Renan Santos:** é,

**Ronaldo Dias:** Aí é outro sk.

**Renan Santos:** eu só confirmaria se de fato evita o comprovante só de por completar,

**Ronaldo Dias:** É

**Renan Santos:** o endereço, né?

**Ronaldo Dias:** porque

**Renan Santos:** Porque às vezes sendo um endereço desse tipo que não tem rua, eh, às vezes nem no birô tem, sabe? Talvez ele não consiga nem bater para comprovar alguma coisa.

**Ronaldo Dias:** pode ser, pode ser também.

**Renan Santos:** Pode confirmar lá o pessoal que cuida da da

**Tatiana Nogueira:** Eh, tinha duas coisas para falar.

**Renan Santos:** política.

**Tatiana Nogueira:** Deixa eu ver. Eu tenho zero minutos,

**Ronaldo Dias:** Так.

**Tatiana Nogueira:** mas vamos lá. Eh, a gente vai mandar a plan eh viu que tem espaço para colocar alguma coisa de melhoria de design. Até pedi pro Raul entrar aqui que daí tem uma listinha que a Rafa tinha feito de de melhoria. Deixa eu mandar para vocês. Não sei se vocês têm aqui de melhorias.

  
  

### **00:24:51**

  

**Tatiana Nogueira:** E aí, Mateus, eu nem sei o que que você já fez, o que não, o que fez ou se mais alguém fez alguma coisa. Então, dessa listinha aqui, eu vou, não sei se eu podia compartilhar, mas vou compartilhar. Eh, cadê? Acho que foi. Eh, eu preciso ver dessa listinha o que que já foi feito aqui pela squad, o que não foi, pra gente escolher qual que daria para priorizar. Daí acho que vocês podem até sugerir aqui, tá? Não sei se seria mais o Mateus que puxaria com a Mari, enfim. Eh, Mateus, posso deixar com você isso para você dar uma olhadinha nesse documento e, tipo, falar: "Ó, isso aqui eu já fiz, esse aqui eu eh sugiro a gente puxar essa semana e aí tem um que não tá,

**Mateus Alcova:** Beleza, com certeza.

**Tatiana Nogueira:** fechou". A, então vou deixar genérico lá na planning como melhoria de design e aí vocês escolhem, tá? Isso é a prioridade é a hubir a hub refluxo, né? Mas eh terminando a hub refluxo, a parte de endereço, o que tá tudo na boca do GO, a gente vai mandar aqui, a gente poderia puxar já algo de design e aí na semana que vem a gente já poderia puxar spikes da próxima iniciativa que eu e a Érica estamos estruturando aqui de que externo, tá?

  
  

### **00:26:03**

  

**Tatiana Nogueira:** Acho que é a próxima prioridade da Squad. Então, só queria ver o que que a gente caixa aqui. Outra coisa que teria, Mateus, que eu acho que não deve estar nessa lista, é a hub.

**Renan Santos:** Sì.

**Tatiana Nogueira:** A hubia, o steppers também poderia ser um a ser priorizado, tá? Aí eu deixo a a seu critério aí junto com o time de qual que a gente prioriza, tá? E aí, visando não impactar o restante do que a gente tem de prioridade.

**Ronaldo Dias:** Boa. E galerinha também se alguém puder dar um, o Kid fez aquele ajuste, a gente colocar algum log, observabilidade, alguma coisa para tentar pegar aquele erro do dados bancários em branco. Acho que é uma coisa assim,

**Mateus Alcova:** É,

**Ronaldo Dias:** não é?

**Mateus Alcova:** eu tô dando uma olhada, noo nisso aí.

**Ronaldo Dias:** Tá. Só se acontecer algum. Tipo,

**Mateus Alcova:** Sim.

**Ronaldo Dias:** acho que ele falou que só descolocou, mas não tinha rolado nenhum ainda. Precisava de algum rolar pra gente botar nessa. Eu sei que não é uma melhoria de usabilidade, é quase um bug aqui, mas pra gente botar na lista também, não deixar passar fora do radar, tá?

  
  

### **00:26:57**

  

**Mateus Alcova:** Beleza. Beleza.

**Tatiana Nogueira:** Vou lá. O outro vai esquecer.

**Ronaldo Dias:** Belê.

**Mateus Alcova:** Так.

**Tatiana Nogueira:** Se eu lembrar eu mando no canal depois também.

**Ronaldo Dias:** Boa. Gente, eu vou fugir pro Daily de Trust, mas eh meu pedido aqui, vamos tentar botar uma energia para fechar. Acho que a parte que o Gast tá fazendo ali de edição de endereço. Me parece que tá mais na cara do gol. E é bom que destrava até o Kauan também na próxima. Se vocês puderem botar uma energia aí para pra gente tentar fazer acontecer e subir mais pro período da tarde, acho que seria bem cirúrgico aí pra gente destravar a próxima. Isso aí, Mega Brain. Muita gente assistindo o mano Davin aqui, hein? Ou eu esqueci o nome do cara lá, eh, que o mano Davin tava zoando,

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** É o fint lá,

**Vinicius Rodrigues:** É o Thiago F.

**Ronaldo Dias:** o cara que do Mega Brain isso,

**Marcelo Rodrigues (Marcelinho):** né? O fint.

**Ronaldo Dias:** Thiago Fint. Espero que vocês estejam vendo, mano Davin, não, Thiago Fint. Acho que nada contra o Titente,

  
  

### **00:28:00**

  

**Mateus Alcova:** Não, Nice.

**Ronaldo Dias:** mas o que eu vi do Mega Brain me chamou atenção pelo motivo errado.

**Marcelo Rodrigues (Marcelinho):** Use toda a força do Fredo, todo o poder do Fred. Yeah.

**Renato Filippelli:** Bom, eu acabo mandando mensagem falando, né? Acho que o até o Renan já me deu feedback, cinco tradal no mesmo assunto, mas tem três backoffice e formalization análisis pendente. Quem a gente

**Renan Santos:** lá no canal Rollout.

**Renato Filippelli:** avisa?

**Renan Santos:** Avisa a Thaís. Eh, é um problema, eu acho, ainda, tá, de a gente não ter notificação lá no no backoffice.

**Renato Filippelli:** Posso mandar o datadog avisar lá ou vai confundir mais

**Renan Santos:** Cara, não acho.

**Renato Filippelli:** ainda?

**Renan Santos:** Eu acho que vai confundir eles por causa da estrutura que o DataG envia lá.

**Gustavo Bertolino:** Ah,

**Renato Filippelli:** Posso aprovar? Tô brincando, já falei isso algumas vezes.

**Gustavo Bertolino:** mas assim,

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** era para ela tá, tipo, dado que ela tá dedicada ali, ela deveria já, tipo, fazer uma sempre olhar aquela listagem para ir pegando as tarefas de formalização,

  
  

### **00:29:00**

  

**Ronaldo Dias:** é que eu acho que dado volume,

**Gustavo Bertolino:** né?

**Ronaldo Dias:** ela não está exclusivamente alocada. Eu acho que esse o ponto.

**Vinicius Rodrigues:** Tem ela e o Léo e o Léo Pádua,

**Renan Santos:** Isso.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** O Léo que que aprovou a primeira tesca de formalização a da semana

**Renan Santos:** Mas estão se dividindo,

**Vinicius Rodrigues:** passada.

**Ronaldo Dias:** eh, posso pensar em algo aqui?

**Gustavo Bertolino:** M.

**Renan Santos:** então.

**Ronaldo Dias:** Dá para botar um low code para ver mudança de step lá no make e mandar uma mensagem mais friendly. É coisa provavelmente eu faço em 5 minutos. Eh, não garanto agora pela manhã, mas quem sabe pós almoço eu boto lá. Só não sei se vai poluir muito ali a

**Renan Santos:** O make ele pode,

**Ronaldo Dias:** visão.

**Renan Santos:** ele já tem, sei lá, conexão com dat dog, ele consegue pegar um evento ali ou na datadog, é da base mesmo,

**Ronaldo Dias:** Não é data do Dog. Não é Data do Dog.

**Renan Santos:** da base mesmo, evento e tem conexão com Slack,

**Ronaldo Dias:** É exato.

**Renan Santos:** por exemplo, para mandar uma mensagem, né?

**Ronaldo Dias:** Eu teria que ver como que eu pego ali o melhor jeito de pegar isso mais real time, tá?

  
  

### **00:29:57**

  

**Gustavo Bertolino:** Ô, Renato, tinha sug direito de criar um alerta para essas tarefas de formalização.

**Vinicius Rodrigues:** Ja.

**Gustavo Bertolino:** Aí poderia embutir essa automação da mensagem a partir desses alertas.

**Renan Santos:** Sentindo cheinho de notifitas aí, cara.

**Ronaldo Dias:** É quase isso.

**Gustavo Bertolino:** Eh

**Renan Santos:** É basicamente fazer

**Ronaldo Dias:** Bom,

**Renato Filippelli:** Gambaritas,

**Vinicius Rodrigues:** M.

**Renato Filippelli:** eu achei que é mais gambiar.

**Ronaldo Dias:** gambiarritas. É,

**Renan Santos:** notif

**Ronaldo Dias:** eu iria numa solução rápido porque assim,

**Renato Filippelli:** Não conheço not fitas, tá? Foi só a solução que a gente tá desenhando aqui.

**Gustavo Bertolino:** Yeah.

**Ronaldo Dias:** não, não,

**Vinicius Rodrigues:** Так.

**Ronaldo Dias:** a gente tá num gambiarritas mesmo. Eu eu só iria no mais mais simplista porque pode ser que só tipo, pô, galera,

**Renato Filippelli:** Eu

**Ronaldo Dias:** tá começando a pingar novos aí, tendência vir mais volume, talvez vocês tenham que uma tensão mais rápida,

**Renan Santos:** o alerta do datadog lá dá para limpar ele,

**Ronaldo Dias:** talvez isso já resolva.

**Renan Santos:** Ren? Tipo, deixar sem todo aquele boiler plate lá. Eu não sei se aquilo lá vem da descrição que a gente coloca ou é um padrão que ele tem.

  
  

### **00:30:43**

  

**Renan Santos:** Se tiver como fazer um simples com textinho, cara, acho que dá para alinhar que daí é o mais curto é usar o alerta mesmo.

**Ronaldo Dias:** É que é o mais fácil de tudo,

**Renan Santos:** É fácil da gente fazer.

**Ronaldo Dias:** né?

**Renato Filippelli:** vou tentar gerar o mínimo possível aqui.

**Renan Santos:** É beleza.

**Renato Filippelli:** E eu mando um exemplo para vocês. Vamos ver o que que

**Ronaldo Dias:** Boa.

**Renan Santos:** É só, mas acho que cara,

**Renato Filippelli:** sai.

**Renan Santos:** se não tiver um monte de coisa em inglês, um monte de coisa aleatória, é só explicar para eles lá. Quando aparecer isso aqui significa que tal formalization análisis.

**Renato Filippelli:** É, mas um ponto que a gente precisa ter em mente, o backofice, você precisa ter essa essa user case de alguma forma. Ele precisa ter alguma coisa de notificar o os responsáveis ali em fazer isso, sabe? Ou e-mail, não sei. Tem que se pensar numa forma de conseguir direcionar isso mais fácil.

**Renan Santos:** É, no futuro eles vão ter caracterização. Não sei na o Kauan se na para para

**Renato Filippelli:** Você

**Renan Santos:** carterização a gente tá prevendo essa notificação de decisões existidas ou se não não é a mesma coisa.

  
  

### **00:31:35**

  

**Renato Filippelli:** falou duas coisas no meu ponto de vista. Assistidas e carterização.

**Renan Santos:** É que é que n na esteira

**Ronaldo Dias:** Não é que a distribuição de lead,

**Renan Santos:** antiga

**Ronaldo Dias:** você atribui o lead e avisa de alguma forma o cliente de que isso aconteceu para ele

**Renato Filippelli:** Вот.

**Ronaldo Dias:** saber que ele tem que atuar,

**Renan Santos:** isso,

**Gustavo Bertolino:** É

**Ronaldo Dias:** né?

**Renan Santos:** a carterização normalmente tem esse escopo inteiro, tipo de eu carterizo,

**Gustavo Bertolino:** sim.

**Renan Santos:** eu é que na verdade a de formalização é tipo é que a gente chamava de surprise lá, tá? a pessoa simplesmente caracterizava para ela. Nesse caso, ela tem que carterizar, ela só tem que ter uma notificação, talvez de que tem novos itens, né, para, tipo, chegaram novos eventos, alguma coisa do tipo assim. Mas não sei se tá previsto lá no escopo de carterização. Imagino que

**Kauan Takeda:** M.

**Renato Filippelli:** é que e como funciona para outras backofs que a gente tem hoje?

**Renan Santos:** não.

**Renato Filippelli:** Não seria carterização,

**Renan Santos:** Então,

**Renato Filippelli:** né?

**Renan Santos:** MDO, por exemplo, o MDO ele tem uma caracterização de formalização, carterização de comercial, eles conseguem, só que lá é estilo, tem um esquema que é surprise, eles clicam no botão e pegam o próximo lead e tem um esquema que é automático.

  
  

### **00:32:31**

  

**Renato Filippelli:** Tá, entendi.

**Renan Santos:** Esse automático para comercial é via mensagem, então eles são notificados na Twiilho direto. Ali e notifica, que é o empurrada que eles chamam lá, né? Chega um lead na trilho, eles vêm pra carteira deles, então eles sabem por causa da notificação da trilho. E no caso de formalização, cara, sinceramente, eu nem sei como é que formalização na esteira antiga descobre que chegou o ID de novo, tá? Imagina que na carteira deve ter algum update, alguma coisa lá.

**Renato Filippelli:** Acho que a gente precisa de um discovery, M. desse processo aí, né, antes de de fato trazer alguma coisa para

**Renan Santos:** Boa. Dá para ver depois que que seria uma melhor opção,

**Renato Filippelli:** ti.

**Renan Santos:** mas beleza. Era só essa dúvida mesmo que eu se tava previsto. Então não tá. A gente vai demorar um pouquinho para ter. Acho que vale a pena notificação slack mesmo. Simpleficada aí

**Vinicius Rodrigues:** Aí, Renan, formalização nem precisava de notificação,

**Renan Santos:** tá

**Vinicius Rodrigues:** porque eles geralmente atuavam em um lead por vez. Então, eles eh o lead pingava na tela para eles,

  
  

### **00:33:13**

  

**Renato Filippelli:** Eu

**Vinicius Rodrigues:** eles atuavam e se e se ia pra frente, sabe?

**Renan Santos:** mas era surprise também,

**Vinicius Rodrigues:** Então,

**Renan Santos:** né? eles clicaram para pegar o próximo ou

**Vinicius Rodrigues:** e também, mas de todas as formas,

**Renan Santos:** não?

**Vinicius Rodrigues:** a tela, a tela era a carteira deles, eles não precisava ser notificado, né?

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Porque eles ficavam ali fazendo o puling,

**Renan Santos:** era só a carteira

**Vinicius Rodrigues:** né? É o tempo

**Renan Santos:** e

**Renato Filippelli:** eu perdi o qual que é a o canal?

**Vinicius Rodrigues:** todo

**Renato Filippelli:** Qual que é o canal que eu preciso avisar mesmo?

**Renan Santos:** cara. Rollout.

**Renato Filippelli:** Rolout, Tempo Rollout,

**Vinicius Rodrigues:** o tempo,

**Renan Santos:** O nome del é,

**Vinicius Rodrigues:** temp rollout.

**Renato Filippelli:** nova arquitetura.

**Renan Santos:** o nome dele é gigante. Eu só lembro do Rollout para ficar especulê.

**Renato Filippelli:** Cabajara, Tempo Rollout, nova arquitetura,

**Vinicius Rodrigues:** Ja.

**Renato Filippelli:** novos perfis Catadão.

**Renan Santos:** Traz traço no superfo.

**Gustavo Bertolino:** dois traços.

**Renato Filippelli:** Catadão.

**Renan Santos:** Esses dois traços eu trouxe lá do do bem, hein.

  
  

### **00:33:59**

  

**Renan Santos:** Acho que só os front vão saber o que

**Renato Filippelli:** Fechou.

**Renan Santos:** querem.

**Vinicius Rodrigues:** Eh, faltando aquel aquele assunto de aquisition do endereço, acho que seria mais fácil, tá, fazer esse ajuste lá. Não precisava, não precisaria de de imigrante nem nada. Outros dados de endereço são persistidos em um J zumbi. Então, ótimo, a gente só tem que mapear esse campo lá, não tem necessariamente migration. Eh, a gente não precisa não não precisa criar um novo campo no Lform, porque hoje a gente já tem o campo de CEP, endereço, eh, perdão, CP, é número e complemento. Então, a, quando a gente digita o CP, a informação já é buscada. O que acontece hoje é que esse essa informação buscada via CP, ela é descartada, ela é exibida em tela ali pro cliente, não é utilizada. O que a gente precisaria fazer é coletar essa informação e persistir no Jumbi também, sabe? Eh, então é só questão de mapeação, de mapeamento de campo mesmo,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** tá?

**Renan Santos:** A alteração do front é para complementar, vi, seria tipo o CEP não trouxe logrador e bairro, eu abro o lugrador e bairro pra pessoa poder digitar para complementar,

  
  

### **00:35:03**

  

**Vinicius Rodrigues:** Ah,

**Renan Santos:** entendeu?

**Vinicius Rodrigues:** perfeito. Faz

**Renan Santos:** Aí para ter isso teria que meio que mostrar acho cara o formulário comum do CP.

**Vinicius Rodrigues:** sentido.

**Renan Santos:** Você você digita o CEP, ele preenche outros campos automaticamente, sabe? Aí a pessoa não precisa preencher. Só que nesse caso, se ti é o que a gente vai fazer inclusive na isso.

**Vinicius Rodrigues:** É exato.

**Gustavo Bertolino:** É o que a gente vai fazer no no decisão assistida.

**Vinicius Rodrigues:** É, faz sentido. É, é perfeito.

**Gustavo Bertolino:** É a mesma coisa.

**Renan Santos:** Só que daí o cliente já resolveria isso lá na ponta, né?

**Gustavo Bertolino:** É.

**Renan Santos:** Isso que é vantagem.

**Vinicius Rodrigues:** Hum.

**Renan Santos:** Mas o,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** enfim, eh,

**Vinicius Rodrigues:** É, mas tem tem essa vantagem aí que é um dia zumbi,

**Renan Santos:** depois a gente pode boa.

**Vinicius Rodrigues:** né? Não é, não tá

**Renan Santos:** Beleza.

**Vinicius Rodrigues:** fechou.

**Renan Santos:** Eu hoje a gente tem retrospectiva e teria uma planning, planning não, eh, refinamento. Eu vou cancelar a agenda de refinamento, então, para ficar um pouquinho mais de tempo pra gente focar, como o Ronaldo falou ali, para dar uma uma prioridade aí pra gente fechar logo esses pontos.

  
  

### **00:35:46**

  

**Renan Santos:** A retro a gente faz daí porque a retro mensal ficar remarcando ela a gente vai usando mais tempo ainda. Mas o refim de hoje acho que dá para desmarcar, tá? A gente não tem nenhum item para refinar,

**Renato Filippelli:** Ah. Yeah.

**Renan Santos:** pelo menos do que tá previsto para essa semana, é mais completar as coisas que a gente tá tocando, tá? Então qualquer coisa a gente pega o refim de quarta daí para começar a olhar assuntos para semana que vem. Daí talvez e que se a se a gente já tiver algo para trazer, tá? Ou outros assuntos. Fechou? Eu vou cancelar aqui a agenda de hoje, seria às 15,

**Marcelo Rodrigues (Marcelinho):** Então, o até o ponto que eu ia falar também,

**Renan Santos:** então.

**Marcelo Rodrigues (Marcelinho):** né, aquela questão da métrica, né? Eh, a gente não tem claramente ali, não tem uma visão muito boa de drop de funil. Será que alguém consegue ajudar a gente para montar essa visão? Tem alguém de data aqui que pode apoiar? Como é que funciona aí?

**Renan Santos:** Cara, tem alguns algumas formas.

  
  

### **00:36:39**

  

**Renan Santos:** A gente tem essa visão em analíticas. que aí só que o problema dela que ela não em tempo real. Então, pensando no problema que a gente pegou ali de BOP, não resolveria. Que que eu conseguiria saber em tempo real se tem algum problema? Eh, tem o mix panel, que dá uma visão mais de produto aqui também, né, para usar. Eh, só que daí ali ali bom, funciona também porque você tem um é igual os os funis que o pessoal sempre usou lá no amplitude, né? Eh, lead passou pro lead form,

**Marcelo Rodrigues (Marcelinho):** I

**Renan Santos:** foiq, porque tem um evento que chega lá normalmente. Ah,

**Marcelo Rodrigues (Marcelinho):** então, mas ele tá incompleto.

**Renan Santos:** e aí para,

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto que

**Renan Santos:** mas daí você vai pegar a diferença, né? Você vai,

**Marcelo Rodrigues (Marcelinho):** acontece.

**Renan Santos:** você vai conseguir pegar um drop de tipo, putz, o lead form tá normal, o volume tá normal, mas chegou nesse determinada etapa, o volume tá abaixo do normal, costuma ser,

**Marcelo Rodrigues (Marcelinho):** Então, mas é que tá,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** a gente fez essa análise e deu 50% de drop lá na frente na tela de qual que era a tela mesmo, esqueci o nome.

  
  

### **00:37:33**

  

**Marcelo Rodrigues (Marcelinho):** Deixa eu pegar aqui.

**Mateus Alcova:** É a tela entre Pix e contrato.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** Ah, você tá falando da nossa.

**Marcelo Rodrigues (Marcelinho):** isso da nossa.

**Gustavo Bertolino:** Pix.

**Renan Santos:** Acho que tá falando do lado do problema do

**Marcelo Rodrigues (Marcelinho):** Ah, não,

**Renan Santos:** LC.

**Marcelo Rodrigues (Marcelinho):** não. Do da nossa aqui da nossa esteira, porque acho que o nosso foco aqui é aumentar a originação. Acho que isso essa que é a missão da semana.

**Mateus Alcova:** No.

**Marcelo Rodrigues (Marcelinho):** Então, eh, tipo, cara, não é não é isso que vai mudar o ponteiro. Vamos deixar de lado essas atividades, vamos focar mais nesse ponto

**Gustavo Bertolino:** É. Aí pode ser dados de D,

**Marcelo Rodrigues (Marcelinho):** aí.

**Gustavo Bertolino:** D d D mais um, né, Marcelin? Não tem problema, né? Tipo, não precisa ser real time,

**Marcelo Rodrigues (Marcelinho):** É, é exato. Até poderia ser,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** inclusive um bom ponto, porque eu lembro que tinha uma base replicada de da Long Application, cara.

  
  

### **00:38:11**

  

**Marcelo Rodrigues (Marcelinho):** Só que eu não sei onde que é, onde que fizeram. É, é difícil, cara. Não tem essa observaridade ali. Eu acho que precisava a gente falar, precisava falar com alguém de tá lá para dar uma ajuda pra gente nessas coisas

**Renato Filippelli:** Boa. O que eu escutei no Alls ou toll Allends,

**Marcelo Rodrigues (Marcelinho):** aí.

**Renato Filippelli:** é abrir chamado para pros times, para alguém de lá chegar e entender nosso cenário, sabe? Talvez o caminho seja esse,

**Marcelo Rodrigues (Marcelinho):** Вот.

**Renato Filippelli:** tipo abrir essa aí a gente começar a debrulhar lá com eles quais as nossas necessidades. Muitas vezes eles não vão ter pronto algumas coisas, mas eles já vão mapeando para evoluir o produto. por exemplo, eu escuto bastante, ah, não é real time os eventos, cara, hoje não, mas dependendo da nossa necessidade, a gente precisa ter alguma funcionalidade para isso e talvez eles consigam entregar, sabe? Yeah.

**Marcelo Rodrigues (Marcelinho):** Exato. Aí, ó. Exatamente. Aí, ó.

  
  

### **00:39:02**

  

**Marcelo Rodrigues (Marcelinho):** Ó o sete contrato. Sete contrato, ó. Tem 50%, ó,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** de drop em cima.

**Mateus Alcova:** esse é o nosso maior drop,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** É para o mouse no no verde escuro,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** não naquele gráfico mesmo de contrato. Isso aí, ó. Ó, 92, aliás, ó, falei errado. 92% de drop.

**Renato Filippelli:** Mas aí tem QS, tem formalization análisis, tem credit card análises.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** Yes.

**Mateus Alcova:** Isso.

**Renan Santos:** é que eles não tm os eventos lá, porque aqui é evento de frud, cara. O Raul tem essa visão. O Raul, o Ronaldo tem essa visão de drop completo, mas ele tá perdendo data do Dog.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Renan Santos:** Ele tá montando a partir do datadog ali. Ah, minto, desculpa, acho que ele ele tava no datadog, agora ele tá pegando da base dos eventos mesmo.

  
  

### **00:39:43**

  

**Renan Santos:** Pega lá no redesh, os eventos de de step, né? Step created ali. A gente consegue pegar pelo step. Acho que dá para conferir status,

**Gustavo Bertolino:** M.

**Renan Santos:** cara. Tem que ver só se ele montou um dashboard, alguma coisa lá. pronto ou se ele tá só pedindo para eventualmente montar para ele lá, mas ele tem apresentação, a gente tá, a gente tá analisando isso aqui, mas normalmente a gente não traz pro time, tá?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** O detalhamento, a gente tá analisa ali com ataque, produto e e a gente ali, tá? Para foi daí inclusive que a gente tirou aquela semana de foco na política de contrato, que é ela que tava gerando maior drop. E aí a gente pegou também alguns probleminhas de residência e tal, aí que surgiu as melhorias lá de endereço. Então a gente tava com bastante drop na análise de precoce de endereço, que é o que a gente tá tratando, e de renda por causa do campo que faltava lá. Eh,

**Marcelo Rodrigues (Marcelinho):** Ah, você já tem a

**Renan Santos:** a além delas, é,

**Marcelo Rodrigues (Marcelinho):** visão.

**Renan Santos:** então ele tem, mas é eu acho que é tipo um gerado por IA,

  
  

### **00:40:36**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** não tem um link que eu que eu consiga pegar e eu sei que tá nesse link.

**Marcelo Rodrigues (Marcelinho):** Ah, não. Ah,

**Renan Santos:** Tem que ver se se tiver no cloud,

**Marcelo Rodrigues (Marcelinho):** não. De

**Renan Santos:** dá para ele compartilhar.

**Marcelo Rodrigues (Marcelinho):** boa.

**Renan Santos:** Posso pedir para ele mandar depois no canal, tá? A gente consegue seguir também. Mas acho legal, cara. A gente deveria ter isso mais à mão mesmo da gente mesmo,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** tá? Faz sentido sim.

**Marcelo Rodrigues (Marcelinho):** não,

**Renan Santos:** Melhor do que,

**Marcelo Rodrigues (Marcelinho):** mas é,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** mas é que o ponto era mais pra gente tirar dúvida, porque assim, a, o MAT tava falando, ó, tem aquela questão lá da gente continuar que o Kidduidu colocou, será que isso é prioridade? A gente deveria focar nisso agora?

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** Isso tá causando drop. Então essa pergunta a gente precisa ter resposta paraa gente saber o que priorizar aqui, se a gente toca ou não aquele problema que o Kid levantou.

  
  

### **00:41:10**

  

**Marcelo Rodrigues (Marcelinho):** Se ele é um problema de drop,

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** a gente tem que tocar. Se não é, cara, vamos deixar para depois, cara.

**Renan Santos:** É, tem que ver o volume, o quanto tá tá quanto quantos usuários estão caindo naquilo ali,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** tá? Eu acho, é a mesma pegada que a gente tinha lá para priorização de ticket, lembra? Final da esteira a gente prioriza mais do que início da esteira.

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** Como o Pix é o último,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** cara. Tipo, p\*\*\*\*, a pessoa passou às vezes por vistoria, várias coisas ali. A vistoria, enfim, não é para todo mundo, né? Mas pode ser que a pessoa passou por várias coisas que são muito mais chatas do que o Pix, que é uma validação simples. E a gente tá dropando o cara no Pix por causa de um problema na tela, sabe? Então eu perder três usuários, cara, no Pix, por mais que o volume na no percentual seja baixo, são três usuários que, p\*\*\*\*, tava um pezinho para chegar no na política de contrato,

  
  

### **00:41:51**

  

**Marcelo Rodrigues (Marcelinho):** potencial Co?

**Renan Santos:** sabe? Então, por ser mais pro final assim, só por isso mesmo que eu olharia Mas se for caso isolado,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** um ou outro usuário, cara, não é o cuidado, tá? Quando a quando a Rafa traz lá, por exemplo, ah, putz, peguei uma gravação X, às vezes é um usuário só e beleza, acontece, cara. Deu um problema para um usuário, a gente mapeia, mas precisa priorizar a correção. Agora, uma coisa que a gente tem que investigar é esse problema que aconteceu com esse usuário, se tá acontecendo com mais usuários que eu talvez não esteja vendo em gravações e tal, aí que é o é o cuidado, tá? Isso a gente vai conseguir nesse drop que você falou. Acho que realmente, só que por evento acho mais, é o que a gente tem, na verdade, por evento é melhor do que por tela aqui, tá? Porque não tem a gente até tem o evento de tela, né, Mateus, de loading, né, daquela tela de processando dados.

**Mateus Alcova:** Sim, o evento você fala de de pro segment ou Sim.

**Renan Santos:** Evento de view é o evento de view que vai pro segment.

  
  

### **00:42:48**

  

**Mateus Alcova:** É PGV, a gente tem. Daria para colocar aí nesse lado aí,

**Renan Santos:** Boa.

**Mateus Alcova:** sabe?

**Renan Santos:** Porque daí você consegue separar o que é pix aqui do que é o

**Mateus Alcova:** É sim.

**Renan Santos:** restante.

**Mateus Alcova:** Ela chama processando dados tudo junto mesmo. Daria para digitar e colocar.

**Renan Santos:** Só uma dúvida, é a mesma rota,

**Mateus Alcova:** É processando.

**Renan Santos:** né? No começo e no final.

**Gustavo Bertolino:** é de página.

**Mateus Alcova:** É,

**Renan Santos:** Putz, daí não vai. Ah, bom. Se bem que aqui é funil.

**Gustavo Bertolino:** É.

**Renan Santos:** Funil ele normalmente pega pela ordem.

**Mateus Alcova:** é funil. Pega. É verdade.

**Renan Santos:** Eu vou pedir pro Raul atualizar porque eu ainda não sei mexer nisso aqui. Eu tô com medo de estragar o negócio que ele fez aqui.

**Mateus Alcova:** Não tá certo, cara.

**Renan Santos:** Aí eu vou pedir para ele incluir ali, tá? Aí a gente consegue ter essa visão do drop. Pô, é enfim, outro assunto que eu tinha era com o Kauan ali, que é a sugestão que a Tati fez, mas ele teve que sair, então outra hora eu faço.

  
  

### **00:43:34**

  

**Renan Santos:** A gente faz assim que daí tá. Eh, acho que são, é para, a ideia é colocar ter mais informação no backoffice, tá, sobre o lead que a gente ainda não tem. Então, a gente não sabe se le é top ou não é top, não sabe se ele é de parceria, por exemplo. Coisas são bem comuns lá no MDO, já conforme a gente for aumentando a quantidade de pessoas atuando ali no backofice, vai ser importante ter essa visualização. Aí acho que a Tati entende que deveria ficar mais com o time de CJ Tools ali, tá?

**Vinicius Rodrigues:** Mas a prioridade do Kauan agora ali é é o é ass,

**Renan Santos:** Sim.

**Gustavo Bertolino:** É o é

**Vinicius Rodrigues:** né? Beleza,

**Renan Santos:** a isso é finalizar aquilo ali.

**Vinicius Rodrigues:** beleza.

**Renan Santos:** Esse na verdade do de ter visualização em tela não é nem prioridade, tá? Acho que daí vai para to eles rediscutem lá o que que puxa o

**Vinicius Rodrigues:** Boa. Só para alinhar um ponto, Renan,

**Renan Santos:** nome.

**Vinicius Rodrigues:** eh, o, e, eh, esse formadro de endereço para asset vai ser vai ser vai tá ali na decisão assistida de do consultor comercial, né?

  
  

### **00:44:31**

  

**Vinicius Rodrigues:** Então,

**Renan Santos:** Jesus.

**Vinicius Rodrigues:** consultor comercial que imputa os dados e o time de formalização só só confere, né?

**Renan Santos:** Só confer

**Vinicius Rodrigues:** Eh, hoje, só para dar um contexto, né?

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** Hoje na esteira antiga o pessoal salva a eh no MDO, né? persiste a informação lá na ficha e ainda publica isso na linha do tempo. Então, quando o time informalização eh volta para atuar em cima desse lead, ele olha ele olha lá pra linha do tempo e entende que aconteceu eh aqui no na nova esteira, como como a gente vai vai como a analista vai entender que que o endereço já foi preenchido. Eu sei que ele pode ir lá ir lá e olhar, né, mas ele vai ter que fazer esse essa esse essa conferência em cima dos dados, né, e não de uma mensagem que o consultor comercial deixou para ele, para ele entender o qual qual foi a atuação em cima do com o cliente.

**Renan Santos:** Hoje vai ser uma solução processual, cara. Eles vão ter que combinar de tipo, putz, todo mundo que for, já é um problema hoje, tá? Todo mundo que for cair pegar essas tarefas de análisis,

**Gustavo Bertolino:** Так.

**Renan Santos:** formalization análises ali, ele não sabe o que aconteceu.

  
  

### **00:45:38**

  

**Renan Santos:** Ele vai ter que ir primeiro ir lá na na política para ver o que aconteceu. Segundo problema, ah, beleza. Daí na política ele tem todos os dados, ele decide ali se ele vai, qual motivo ele vai escolher.

**Vinicius Rodrigues:** M.

**Renan Santos:** O segundo problema é que sempre que surgiu uma tarefa de formalização análises, pode ser esse caso que o comercial concluiu alguma coisa e tá retornando. Não é não é a primeira vez que tá tendo formalization análisis backofice daquele daquele lead, por exemplo. Então eles vão ter que ter um processinho para identificar se é a primeira vez ou não. Tipo, hoje tá ruim mesmo, tá? Mas é ruim porque é é agrupado, a gente tá agrupando tarefas, tá? Eh, e o histórico não é tão claro, tá? Tem o histórico. Então, o que que eu falei até para T? Pô, quais as informações que tem no backofice, eles conseguem identificar, só que eles vão ter que ter um processo, tipo, ah, primeira coisa, vou lá no storic e ver o que aconteceu com o lead. Eh, no históric ele vai saber se já teve uma tarefa comercial, por exemplo, ou não, ou se é a primeira vez que, desculpa, primeira vez eles vão saber, tá?

  
  

### **00:46:32**

  

**Renan Santos:** Porque a gente, apesar da da das steps da Lap lá serem sempre criada uma nova, o nosso histórico agrupa pelo nome. Então, ao invés de mostrar mais de uma vez no histórico que teve formalization análisis, ele vai só mostrar a última atualização. Isso é ruim para eles. Para eles, o ideal era que tivesse o histórico linear mesmo de tudo que aconteceu, sabe? Tipo, eh, todas as steps, vamos dizer assim, né? É, só que para ter todos os steps, você vai ter uma step pendía, daí uma step pend lá na frente uma step concluída. Tipo, talvez também não seja o ideal, mas enfim, eles conseguem ver no histórico se foi, a gente teve comercial, eles não vão saber o que comercial fez. Então a comunicação deles vai ter que ser por notas. Tipo, a gente não fez uma timeline, mas fez, né? Vai vai continuar tendo uma timeline que eles vão inventar hashtag, eles vão acabar tendo que usar dessa forma, não tem muito o que fazer. Uma possível solução para isso seria ter tarefas muito específicas, tipo lá na política de contrato já identificar qual são quais são os problemas e criar uma tarefa específica para aqueles problemas. Então eu sei que tem restrições, criei uma tarefa de restrições. Sei que tem o F divergente, cria uma tarefa de F divergente.

  
  

### **00:47:36**

  

**Renan Santos:** Daria para ser algo assim. Aí ela sempre relacionada, né? Tipo, criar uma tarefa de UF divergente de formalização, que se pendenciar vai gerar uma tarefa de UEF divergente comercial, que se concluir vai gerar uma tarefa nova def divergente só de validação, por exemplo, eh, com outro nome. Só que aí a gente tem que mapear um monte de possíveis tarefas de vai e volta. Então ainda não tem o ideal,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** sabe, de como que seria assim para com esse com esse esquema de tarefas, tá? Acho que o ideal é ter um histórico bem claro nessas tarefas que são genéricas, eh, e uma forma de comunicar, que é o que a gente tem as notas ali, tá? Não tem muito para onde fugir ali

**Gustavo Bertolino:** É, e até complemento, né? É melhor ver o processo deles primeiro para depois a gente modelar aí,

**Renan Santos:** disso.

**Gustavo Bertolino:** trazer features aqui do que tentar fazer alguma feature meio precipitada do falou, né, começar a encher um histórico ali de steps e tudo mais e talvez seja melhor resolver no no lado processual mesmo, até para não inchar muito a as iniciativas,

**Renan Santos:** Isso é,

**Gustavo Bertolino:** sabe?

  
  

### **00:48:36**

  

**Renan Santos:** tem que ser planejado, cara. A gente tem, eu sempre falo que o discovery de negócio nosso, cara, sempre a gente dedica pouco tempo por ter pouco tempo mesmo para dedicar. E é o mais importante, cara, é entender certinho, ter tudo desenhado, o fluxo certinho de como deveria ser antes de chegar para engenharia.

**Gustavo Bertolino:** O que é

**Renan Santos:** E a gente precisa disso ali, cara, porque igual eu falei,

**Gustavo Bertolino:** que

**Renan Santos:** ah, a gente poderia sair, criar várias tarefas, vai surgir problema que a gente não tinha mapeado. Então, o ideal é mapear certinho como ficaria, testar com o usuário, enfim, fazer todo o processo de descover certinho para ver se o que que seria o ideal ou não, não ideal, tá? Tarefa de comercial é uma ideia eh como é que posso dizer, só para agora, tá? Pode ser que no futuro a gente não tenha tarefas do pro comercial atuar, porque comercial vai ter a cartalização. Então seria mais ou menos como MDO, conclu uma tarefa que ao invés de gerar uma tarefa nova, ele levaria esse link lá pra carteira do cliente, acionaria na carteira do do comercial que aquele link precisa de umação. Eh,

**Gustavo Bertolino:** Comercial.

  
  

### **00:49:31**

  

**Renan Santos:** então a gente não teria essa também essa questão de tarefas, facilitaria um pouquinho, tá? Só que paraa formalização é a mesma coisa. Eh, comercial conclui, vai vir paraa formalização o negócio para fazer tudo no zero assim, sabe? tipo olhar o a ficha inteira. Isso a gente ainda não tem muito para onde fugir.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Agora, então agora no futuro pode ser que eu rode a política de novo, eu não preciso tarefização. Por exemplo, se eu coloquei o endereço da pessoa e coloco uma regra na política que se for o f divergente, mas tiver um endereço cadastrado em asset, eu aprovo. Aí eu posso rodar política de novo, ela passa, não vai paraa formalização, sabe? Então são algumas opções que a gente tem pro futuro aí de para reduzir, mas acho que é a gente vai conviver um pouquinho com formas não ideais,

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** tá, de de fazer isso. Fechou?

**Renato Filippelli:** Boa. Eu mandei,

**Gustavo Bertolino:** Fechou.

**Renato Filippelli:** o Cláudio mandou uma mensagem lá no canal, não sei se ficou muito amigável ou não.

**Gustavo Bertolino:** É estranho,

  
  

### **00:50:30**

  

**Renato Filippelli:** Quem que eu Ah,

**Gustavo Bertolino:** viu? Porque deveria cancelar, viu, Renato, quando tem descarte.

**Renato Filippelli:** perdão, eu mandei duas.

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** O que eu tô falando agora no canal Temp.

**Gustavo Bertolino:** Ah, tá. Eu falei da sua no nosso

**Renato Filippelli:** Boa. É,

**Gustavo Bertolino:** canal.

**Renato Filippelli:** esse eu peguei de fato no nosso dash do Dog.

**Gustavo Bertolino:** Você sabe qual tarefa que é? Outipo? Desculpa, se é de formalização, de renda.

**Renato Filippelli:** Encame, profe.

**Gustavo Bertolino:** Hum. De renda.

**Vinicius Rodrigues:** Gu, deveria cancelar a decisão assistida.

**Renan Santos:** M.

**Vinicius Rodrigues:** M.

**Renan Santos:** Yeah.

**Gustavo Bertolino:** deveria cancelar a tarefa. Exatamente. O análisis quando a lá foi

**Renato Filippelli:** Acho que eu acho que o análise cancela,

**Vinicius Rodrigues:** Tô.

**Renato Filippelli:** mas o step talvez ficou solto,

**Gustavo Bertolino:** descartada.

**Renato Filippelli:** entendeu? Porque o dash ele vê o step. Aí não sei se vale a pena a gente pensar em alguma

  
  

### **00:51:07**

  

**Vinicius Rodrigues:** Ah.

**Renan Santos:** Aproveitando esse escopo,

**Renato Filippelli:** coisa.

**Renan Santos:** tá?Á lá no lá no quase um mês atrás, aí a gente teve um lead que foi aquele que foi pago na esteira antiga e tava com contrato assinado na nova, não sei se vocês vão lembrar. Ele ele também ficou com uma step, acho que o Vinice chegou a cancelar ele na mão, né, Vini? Descartar a proposta na mão. Não lembro se a gente chegou a fazer, mas era essa era a ideia. Descartar na mão, ele ia gerar o fall e a gente descartaria na esteira antiga o fall dele para não confundir. Só que o descarte não descartou as steps. Aí no lead fica como se tivesse pending ainda lá. Como a gente não tem a visualização de na no topo do da tela lá que ele tá descartado,

**Gustavo Bertolino:** M.

**Renan Santos:** parece que o L tá pendente e aí rolou um negócio estranho que sexta-feira do nada foi atualizada uma step para esse cliente Cancelled, uma outra step que já tinha sido concluída, surgiu do nada pro lead lá,

**Renato Filippelli:** O BSP Contrax faz

**Marcelo Rodrigues (Marcelinho):** He.

**Renato Filippelli:** isso.

**Renan Santos:** mas era ah contract generation que era

  
  

### **00:52:07**

  

**Renato Filippelli:** Tabajara. Ele

**Renan Santos:** ele. Boa, ele fez ele ele atualizou o lead lá, um lead antigo, tá?

**Renato Filippelli:** m

**Renan Santos:** Mas eu só notei isso que tipo ele cancelou lá, beleza? Só que ficou uns pendentes lá que não foi cancelado. Aí não sei se o comportamento deveria ser esse, tá? Cancelou a lap, cancela, marca, sei lá, rejected para qualquer step que tiver pending ainda, alguma coisa do tipo, sabe? Se precisa ser assim, tá? Talvez não precise, mas só para talvez tenha

**Vinicius Rodrigues:** Так.

**Renato Filippelli:** precisa Vale pensar um

**Renan Santos:** relação.

**Marcelo Rodrigues (Marcelinho):** É questão semântica, né?

**Renato Filippelli:** pouquinho.

**Marcelo Rodrigues (Marcelinho):** É que é complicado isso daí, né? Porque se retomar

**Renato Filippelli:** Não retomar não vai.

**Marcelo Rodrigues (Marcelinho):** é,

**Renato Filippelli:** O Alap foi

**Gustavo Bertolino:** É,

**Renan Santos:** É depois descarta a gente que na é que naira antiga tem o revive,

**Gustavo Bertolino:** foi descartado, não tem como.

**Marcelo Rodrigues (Marcelinho):** mas ele tinha que jogar pendo.

**Renato Filippelli:** descartado.

  
  

### **00:52:53**

  

**Gustavo Bertolino:** M.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** É, entendeu?

**Renan Santos:** A gente consegue voltar dos mortos lá.

**Marcelo Rodrigues (Marcelinho):** É. Uhum. Issoitar o vídeo. Não, mas é faz sentido.

**Renato Filippelli:** É, acho que não é um problema funcional, é mais visualização pra gente,

**Renan Santos:** Isso é mais visualização.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Acho que o se tivesse se desse para ver que a láp tá descartada em tela, acho que já é já reduz um pouco assim. não seria tão problemático.

**Gustavo Bertolino:** Agora, voltando ao seu ponto, Renato, ali do do da tarefa, eh, quando ocorre o descarte da LAP, se ela é marcada como descarter, deveria também ser rejecer como cancelada a tarefa. independente do step dela, tá?

**Renato Filippelli:** Acho que o análises, eu tô sem visão do análises, tá?

**Gustavo Bertolino:** Hum.

**Renato Filippelli:** Aqui foi mais no step.

**Gustavo Bertolino:** Ah, tá,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** tá.

**Marcelo Rodrigues (Marcelinho):** o análise faz sentido mesmo e a Lap deveria fazer isso.

  
  

### **00:53:46**

  

**Gustavo Bertolino:** Isso mesmo. Tipo, a lap se ela, a lap tem que tá marcada como scarted ali, tá?

**Marcelo Rodrigues (Marcelinho):** Não, mas a LAP faz isso.

**Gustavo Bertolino:** Aí,

**Marcelo Rodrigues (Marcelinho):** A LAP quando ela for, ah, tem sinal de descarte, ela vê, tem análise, Tem cancela também.

**Gustavo Bertolino:** Isso já isso isso já tem atualmente,

**Marcelo Rodrigues (Marcelinho):** A LAP deveria ter isso,

**Renan Santos:** Já

**Gustavo Bertolino:** tá?

**Marcelo Rodrigues (Marcelinho):** tá?

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** Então beleza.

**Gustavo Bertolino:** inclusive a tarefas em voo ali em andamento, elas são todas

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** canceladas.

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Gustavo Bertolino:** Agora o step não finalizado, realmente, aí precisa olhar, fazer um dip ali,

**Marcelo Rodrigues (Marcelinho):** Eu acho que a Lap deveria também ter esse controle aí,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** né? Pegar todos os steps que ela tem. Pend.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** e mandar cancelar tudo.

**Renato Filippelli:** Posso parar de gravar aqui?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Так.

  
  

### **A transcrição foi encerrada após 00:54:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
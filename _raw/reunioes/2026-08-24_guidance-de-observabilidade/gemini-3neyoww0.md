# **ð Observações**  

 ago. 24, 2026

## **Guidance de observabilidade**

convidado [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ingrid Rosselis](mailto:ingrid.rosselis@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Hudson Douglas Pereira](mailto:hudson.pereira@creditas.com) [Joseph Lopes](mailto:joseph.lopes@creditas.com)

Anexos [Guidance de observabilidade](https://calendar.google.com/calendar/event?eid=NDkyaWQwdWVpZnFydnVidm85Y3F0MTVibTUgcmFmYWVsLmxlb25hcmRvQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?usp=drive_web&tab=t.upyet3wp9prg) [Gravação](https://drive.google.com/file/d/1reQYTIK2stVzCu7neq-52gNbj1DNljqm/view?usp=drive_web) 

  
  

### **Resumo**

Discussão sobre padronização de observabilidade com foco na migração para protocolo OpenTelemetry via automação de processos.  
  
**Avanços na instrumentação técnica**  
A implementação de autenticação via monitoramento de desempenho demonstrou eficácia, apesar das lacunas na orientação sobre sinais. Faltam diretrizes para substituir logs por rastreamentos.  
  
**Padronização através de automação**  
A equipe focará em resolver dores latentes de engenharia, automatizando a aplicação de padrões via analisadores de Pull Requests. Isso reduz a dependência de vontade individual no desenvolvimento.  
  
**Migração para protocolo OpenTelemetry**  
Foi decidido migrar a instrumentação para o protocolo OpenTelemetry como orientação oficial. Ferramentas serão criadas para automatizar a transição e garantir a conformidade técnica.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Padronização de SDK entre Datadog e OpenTelemetry** A definição do padrão de instrumentação entre o SDK do Datadog e o OpenTelemetry permanece em discussão devido ao impacto em dashboards, alertas e na necessidade de migração de aplicações existentes.

  

## **Alinhada**

  - **Definição de fontes para guidance de observabilidade** A equipe decidiu utilizar os post-mortems (BOPs) e os engajamentos pontuais com squads (como o do Risk Banking) como fontes primárias para a construção dos guias de melhores práticas de observabilidade.
  - **Adoção de postura opinativa sobre sinais de observabilidade** Ficou estabelecido que o time adotará uma postura mais opinativa, recomendando oficialmente o uso de traces e métricas em vez de logs para monitoramento de negócio, com a formalização dessa diretriz nos novos documentos de orientação.
  - **Adoção de migração para OpenTelemetry** A migração da instrumentação do DataDog na aplicação para o protocolo OpenTelemetry foi estabelecida como o caso de orientação inicial a ser explorado pela equipe.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=PeL1DgnGxVAe26J_F4-qDxIUOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=PeL1DgnGxVAe26J_F4-qDxIUOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[O grupo\] Expandir engajamento técnico: Replicar a iniciativa realizada com o Risk Banking para outras squads ao longo dos próximos meses. Identificar oportunidades de melhoria prática na medição de sucesso das aplicações.
  - \[O grupo\] Analisar post-mortems: Focar na análise de incidentes e documentos de post-mortem para extrair necessidades reais dos times. Utilizar esses dados como fonte de insumos para a criação de novos guias de melhores práticas.
  - \[O grupo\] Colaborar AI Factory: Estabelecer contato com a equipe de desenvolvimento para incluir requisitos de instrumentação em agentes autônomos. Garantir que processos de PR e rollout automatizados integrem padrões de monitoramento e visibilidade.
  - \[A guilda\] Documentar padrões de instrumentação: Definir e documentar as soluções oficiais para instrumentação de métricas. Apresentar alternativas claras para o uso de logs versus Open Telemetry.
  - \[Joseph Lopes\] Revisar ADRs e documentação: Ajustar as definições de documentos de decisões de arquitetura e documentação técnica conforme as discussões realizadas. Verificar o alinhamento com os novos padrões de observabilidade.
  - \[A guilda\] Criar guia de migração: Desenvolver um guia técnico para a migração de instrumentação do Data Dog para o protocolo Open Telemetry. Incluir orientações sobre a recriação de dashboards e alertas.
  - \[A guilda\] Desenvolver script de migração: Criar uma ferramenta ou script para automatizar a transição do agente do Data Dog para o Open Telemetry. Facilitar a recriação de componentes na nova interface.
  - \[Rafael Leonardo\] Agendar reunião de acompanhamento: Organizar um novo encontro da guilda em 2 semanas. Ajustar o horário para acomodar a diferença de fuso horário internacional dos participantes.

  
  

### **Detalhes**

  - **Contexto inicial e participação em evento**: Renato Zannon participou do evento Cira Brtex e conectou-se à reunião via celular. O grupo aguardou a entrada de outros participantes, mencionando a conclusão de uma reunião anterior e a necessidade de se alimentar ([00:00:25](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.cs844mlzvevu)).
  - **Instrumentação do plugin de autenticação**: Rafael Leonardo apresentou avanços na instrumentação do plugin Creditas JWT, realizados por Renato Zannon. Essa implementação permite identificar o tipo de token, usuário e status da chamada (permitido ou não) em diversas aplicações usando o DataDog APM. A tecnologia utilizada possui um sampling agressivo de 15 minutos, mantendo traces detalhados apenas nesse intervalo, a menos que haja erros ou alta latência configurados no DataDog ([00:05:33](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.8i0ji85pehy6)).
  - **Lacunas no guidance de observabilidade**: Rafael Leonardo apontou que a equipe de observabilidade carece de feedback sobre a aderência dos times de engenharia aos guias atuais. Existe uma carência de orientações claras sobre como escolher o sinal adequado (APM, métricas ou logs) para cada pergunta de negócio, o que impede a reprodução eficaz dos ganhos de visibilidade obtidos pelo plugin de autenticação em outros contextos ([00:05:33](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.8i0ji85pehy6)).
  - **Benefícios do uso de Spans e Rastreamento (Tracing)**: Renato Zannon defendeu que a anotação de atributos de negócio em spans de rastreamento proporciona uma visibilidade superior à dos logs e métricas. O argumento central é que, ao instrumentar um span, é possível derivar métricas e manter o contexto da cadeia de requisições, enquanto métricas puras perdem a granularidade dos serviços relacionados ([00:10:44](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.ob9cqjm8nzla)).
  - **Desafios para estabelecer padrões de observabilidade**: Joseph Lopes comentou sobre a dificuldade em criar documentações de padrão devido à falta de conhecimento profundo sobre como a engenharia utiliza as ferramentas atualmente. Foi destacado o risco de padrões ficarem defasados rapidamente, o que desestimula a adoção e manutenção pelos times ([00:13:43](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.yf39w97l06l9)).
  - **Necessidade de foco em problemas reais da engenharia**: Renato Zannon argumentou que o estabelecimento de padrões deve partir da resolução de dores latentes dos times de engenharia, como problemas de resiliência e incertezas em deploys. O foco deve ser entender as necessidades reais, em vez de apenas agir como suporte técnico do DataDog ([00:17:05](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.i6zqwws07no1)).
  - **Iniciativa de engajamento com a squad de Risk Banking**: Jefferson Schwantes e Joseph Lopes informaram que estão conduzindo um engajamento pontual com a squad de Risk Banking. O objetivo é construir observabilidade a quatro mãos, revisar aplicações e replicar esse modelo com outras squads ao longo do ano, aumentando a proximidade entre a equipe de observabilidade e a engenharia ([00:21:29](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.gqfu0ye0hy33)).
  - **Automação e barreiras (Guardrails) de qualidade**: Aurelio Saraiva enfatizou a preocupação com a dependência da cultura para garantir boas práticas, comparando a falta de testes automatizados com a falta de padronização na observabilidade. Foi sugerida a necessidade de criar mecanismos automáticos ou bloqueios para garantir que as aplicações sigam padrões de estrutura, reduzindo a dependência da vontade individual dos desenvolvedores ([00:24:24](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.83o96skntx8c)).
  - **Uso de agentes para padronização**: Rafael Leonardo destacou que parte das decisões de observabilidade pode ser delegada a agentes autônomos. A implementação do plugin de autenticação foi citada como um exemplo de execução 100% via agente. A equipe pretende se aproximar da AI Factory de Development para embutir requisitos de observabilidade e agentes especializados diretamente no ciclo de desenvolvimento ([00:27:40](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.i9b7v4vyjkn9)).
  - **Observabilidade voltada para o sucesso do produto**: Renato Zannon e Aurelio Saraiva discutiram que a observabilidade deve ser orientada para o sucesso do fluxo de negócio, em vez de métricas técnicas isoladas. O objetivo é que as ferramentas notifiquem automaticamente quando algo sai do esperado, reduzindo a necessidade de monitoramento manual pelos desenvolvedores durante deploys ([00:30:38](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.x02eiihhf5ov)).
  - **Fontes para identificação de padrões**: Joseph Lopes sugeriu utilizar o Tech DevOps, tickets de suporte (como PSD) e BOPs (Pós-mortes) como fontes de informação para entender o funcionamento da engenharia. Rafael Leonardo complementou que os BOPs e o acompanhamento de deploys específicos, como no novo consignado, são fontes mais acionáveis para definir recomendações de observabilidade ([00:33:06](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.l2hm93d8ooj2)).
  - **O debate sobre cotas de logs e dependência do DataDog**: Hudson Douglas Pereira questionou a viabilidade de buscar alternativas ao DataDog para indexação de logs, dado o alto custo. Rafael Leonardo esclareceu que métricas geradas a partir de logs não dependem de indexação, mas admitiu que a "dependência de logs" (log addiction) é um problema atual que poderia ser mitigado com a migração para traces e métricas, evitando o custo e a necessidade de gerenciar índices manualmente ([00:39:48](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.6x6s9y9ek8nk)).
  - **Postura opinativa sobre o uso de Logs para métricas**: Aurelio Saraiva defendeu uma postura mais opinativa da equipe de observabilidade, afirmando que logs não devem ser utilizados para gerar métricas de negócio. A sugestão é direcionar o uso de Kafka, Segment ou traces para esse fim, tratando o esgotamento da cota de logs como uma consequência esperada caso o padrão não seja seguido ([00:45:29](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.r0ei5e8vauav)).
  - **Estratégia napoleônica para a adoção de padrões**: Rafael Leonardo propôs que a equipe adote uma estratégia de divisão e conquista, trabalhando em conjunto com a AI Factory para inserir padrões de observabilidade no ciclo de desenvolvimento. A ideia inclui usar o analisador de Pull Requests para exigir configurações (como o arquivo hotel config) que forcem a adoção de boas práticas, como atributos obrigatórios em traces, incentivando o abandono gradual dos logs em favor de APM ([00:52:15](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.ykjl3tz33h7s)).
  - **Padronização de SDKs e Exporters**: Aurelio Saraiva e Rafael Leonardo discutiram os riscos de migração entre diferentes SDKs, como DataDog e OpenTelemetry, que podem invalidar dashboards e alertas existentes. Foi reconhecida a necessidade de definir um padrão oficial sobre qual ferramenta utilizar para evitar o retrabalho e garantir que as métricas funcionem corretamente em toda a organização ([00:55:20](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.4712n5feyli1)).
  - **Plano de Ação para Mapeamento de Sinais**: Rafael Leonardo propôs avançar com um plano de ação para mapear sinais, independentemente da tecnologia de instrumentação utilizada. A estratégia baseia-se na sugestão de Joseph Lopes, que envolve engajamento pontual com os times, especificamente com o Borgja do BOP, além da realização de pesquisa qualitativa e trabalhos focados no desenvolvimento ([00:59:22](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.doejjm4wxnii)).
  - **Revisão de ADRs e Documentação**: Joseph Lopes destacou a importância de revisar os Registros de Decisão de Arquitetura (ADRs) e a documentação existente, assegurando que o material esteja alinhado com o que foi definido nas discussões recentes ([00:59:22](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.doejjm4wxnii)).
  - **Migração de Instrumentação para OpenTelemetry**: Foi definida a migração da instrumentação do DataDog para o protocolo OpenTelemetry como uma orientação prática. Joseph Lopes indicou que este caso servirá como uma oportunidade inicial para explorar a implementação técnica e estabelecer diretrizes de migração ([00:59:22](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.doejjm4wxnii)).
  - **Automação da Migração**: Hudson Douglas Pereira sugeriu a criação de um script ou ferramenta para automatizar a migração do DataDog Agent para o OpenTelemetry. O objetivo é reduzir a fricção para os times que precisam realizar a transição, automatizando a recriação de dashboards, embora tenha sido ressaltado que a ferramenta pode não criar monitores automaticamente ([01:00:50](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.xbmlrddk2l0w)).
  - **Encerramento e Reagendamento**: Rafael Leonardo encerrou a reunião por ter atingido o limite de tempo estipulado e propôs um acompanhamento em duas semanas. Devido ao deslocamento de Aurelio Saraiva para a Espanha, o que resultaria em um conflito de fuso horário (10 da noite), Rafael Leonardo se comprometeu a ajustar o horário do próximo encontro para um período mais cedo, buscando atender à disponibilidade de todos os participantes ([01:00:50](https://docs.google.com/document/d/19huaaadUeOINssU_wVNHzNm6VG-9UDjYzUT3neyoww0/edit?ouid=108913238464406425154#heading=h.xbmlrddk2l0w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PeL1DgnGxVAe26J_F4-qDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **Guidance de observabilidade - Transcrição**

### **00:00:25**

  

**Joseph Lopes:** E aí? p\*\*\*, meu fone não conectou de

**Renato Zannon:** E aí, atleta?

**Joseph Lopes:** boa.

**Renato Zannon:** De boa. Tô com câmera fechada, que eu tô no celular, tô aqui no evento no Cira Brtex e aí tive que tive que conectar pelo

**Joseph Lopes:** Não fechou.

**Renato Zannon:** celular aqui.

**Joseph Lopes:** Pô, meu fone não tá conectando.

**Joseph Lopes:** Agora sim. É, eu vi que você tava lá no que você colocou no status que tá no evento. Achei que você nem participar.

**Jefferson Schwantes:** Tarde,

**Joseph Lopes:** Boa tarde,

**Jefferson Schwantes:** pessoal.

**Renato Zannon:** Tarde. Sí.

**Jefferson Schwantes:** Pessoal já deve tá entrando. A gente acabou de terminar um aí.

**Rafael Leonardo:** Não, não era agora, cara. Entendi. Eh, a gente não deveria remarcar,

**Renato Zannon:** Não tá suave. M.

**Rafael Leonardo:** tá? Jeito diferente de curtir eventos. Beleza.

**Joseph Lopes:** Enquanto a galera entra,

**Rafael Leonardo:** Eu vou pegar uma

**Joseph Lopes:** eu vou pegar água Yeah.

**Rafael Leonardo:** água também e alguma coisa para mim beliscando, morrendo de fome. Vem. M.

**Jefferson Schwantes:** Foi bom evento hoje, Zanon.

**Renato Zannon:** algumas coisas legais, mas muito high level também, sabe?

  
  

### **00:03:12**

  

**Renato Zannon:** Aí um pouquinho de Acho que o mais forte ser a feira mesmo,

**Jefferson Schwantes:** Aham.

**Renato Zannon:** porque as acho que as palestras e tal, acho que o público é um pouco menos técnico. Aí eu acho que eu estava procurando algo diferente.

**Jefferson Schwantes:** Uhum. Sim. É primeiro que tu vai.

**Renato Zannon:** É,

**Jefferson Schwantes:** É.

**Renato Zannon:** Pepinha.

**Jefferson Schwantes:** Aham. Eu eu nunca fui em Frabão. Nunca fui.

**Renato Zannon:** Então foi um pouco pouco frustrante alguns aspectos, mas o evento é legal. M.

**Jefferson Schwantes:** Uhum.

**Joseph Lopes:** O T falou que já vai entrar.

**Jefferson Schwantes:** Угуm.

**Joseph Lopes:** Ele tá terminando um papo com Paulo de Data.

**Rafael Leonardo:** Pô, eu essencialmente tinha marcado essa reunião por motivos de por motivos de de sugestão do Zanon. Eh, e aí eu acabei não trazendo tanta pauta, porque eu imaginei que o Z não fosse conseguir conduzir. Eh, o que eu acho que não vai ser verdade hoje por, enfim, motivos de ele não tá em casa. E o ponto que, enfim,

**Hudson Douglas Pereira:** Yeah.

**Rafael Leonardo:** a gente eh essencialmente tava discutindo na última semana, eu não lembro exatamente que dia, era sobre put, a gente caiu nessa trage por conta das instrumentações recentes que ele fez no Authentication.

  
  

### **00:05:33**

  

**Rafael Leonardo:** Eu não sei, enfim, quem chegou a acompanhar. Boa, bele, beleza. Mas eh putz, essencialmente o Zamon fez algumas instrumentações do plugin do Credita JWT que agora nos permitem eh independente de, enfim, Eh, inde. ente de qual aplicação tá usando ou da instrumentação que o time fez, se ele usa o plugin, eh a gente consegue saber eh no contexto das chamadas que foram feitas para aquela época, eh, quem qual que era o tipo de token usado pelo pelo pelo chamador, eh, qual que era o user, qual que foi o resultado, se p\*\*\*\* foi permitido, se não foi. Eh, e p\*\*\*\*, se não foi permitido por e tal. E essencialmente agora, eh, a gente consegue consegue eh olhando para todas as aplicações, conseguir responder uma mesma pergunta do domínio da authentication. E tem ressalvas aí. Então, putz, o a boa, boa. Eh, a tecnologia que o Zenão usou eh essencialmente tem um sampling muito agressivo, ele usou a PM. Então, durante 15 minutos, a gente até mantém bastante trace, mas, pô, depois eh depois de 15 minutos, a gente só mantém aquilo que explicitamente o Data Dog tem pipeline de retenção configurada, ou que deu erro ou que, enfim, tempo de resposta eh acabou sendo muito alto e tiveram eh eh tem dois aprendizados que acho que foram important seriam importantes trazer para squad de observabilidade, que é o primeiro deles, a gente eh tem pouco material de guidance pros times de engenharia em relação a que tipo de sinal eles deveriam usar para responder um determinado tipo de pergunta.

  
  

### **00:07:42**

  

**Rafael Leonardo:** Eh, a gente tem um guia de recomendações relacionados ao uso da PM, a gente tem um guia de recomendações relacionados ao uso de métricas, a gente tem um uso, um guia de recomendações relacionados ao contexto de log. Mas acho que o primeiro ponto em relação aos guias é, a gente tem pouca amragem eh de aderência ou pouco feedback por parte dos usuários e tal. Então, eh mesmo o quão acionável aqueles materiais estão pros usuários alvos, eh eh pros pro nosso público alvo, eh a gente não tem tanto feedback assim. E bom, tudo bem. Eh, mas daí o segundo ponto é, eles cobrem essencialmente como eu deveria estar usando aquilo, mas não como eu escolho o que que eu vou usar. Eh, e aí consequentemente, eh, p\*\*\*\*, tem perguntas que faram super sentido serem respondidas pelo APM, que não dá para responder com log, porque, p\*\*\*\*, daí você não consegue fazer eh query estruturada entre os serviços e etc. no logma você consegue no APM. Eh, mas por a gente não ter uma linha na areia traçada de quando eu vou para um lado, quando eu vou pro outro, isso vinculado a uma estratégia mais clara de como é que eu deve eh o que que eu deveria estar usando para observar cada para observar cada eh do ponto de vista de eh enfim, essencialmente essencialmente reproduzir esses aprendizados ou esses ganhos que o Zanão trouxe eh no contexto do authentication para acreditas todo é algo que a gente ainda tem bastante dificuldade em entender como tradcionar.

  
  

### **00:09:24**

  

**Rafael Leonardo:** Eh, e aí até conversas, sei lá, mais mais eh mais especializadas, como o uso do Iver, que a gente sugestão do Zanon também, referência do Zanon, na verdade. Eh, tava conversando na última sexta-feira que, putz, daí daria para ter uma convenção de atributos nos nossos spãs e, p\*\*\*\*, no contexto do APM, eh, ganhar ainda muito mais capacidade do ponto de vista de observabilidade, eh, quando a gente recomendar o uso dele. Coincidentemente teve e não sei se vocês acompanharam, até marquei o Joseph, mas talvez a Ingrid não tenha não tenha visto, nem o Aurélio, nem os anômas. Teve uma discussion que eu acho que uma alvar começou a puxar, uma DR que ele começou a puxar sobre exatamente sobre essa temática, eh, quando a gente deveria usar determinado tipo de sinal. Então, eh, p\*\*\*\*, acho que isso mostra que tem mais pessoas preocupadas com esse tema nesse momento. Eh, e aí, enfim, acho que essencialmente contestaria isso. Só até posso mostrar o que a gente tem no plugin do authentication e bom passar vergonha de fazer uma live demo e alguma coisa não funcionar. Mas enquanto isso, enquanto eu tô abrindo o DataD aqui, eh, você quer complementar alguma coisa, Zon?

  
  

### **00:10:44**

  

**Renato Zannon:** Eu ia, eu ia basicamente concordar, Rafa, com você. Eu acho assim, eh, tem dois componentes, na verdade, no que você comentou. Uma coisa é acho que é o posicionamento nosso até hoje, que é um posicionamento de ajudar a tirar dúvidas técnicas, mas pouco de guiar, né, do tipo faça isso, faça aquilo, eh, em parte porque dá para fazer muita coisa, tá no data do Dog, pinteletro e tal, né? Tipo, tem vários jeitos de fazer. e a gente não defini o jeito creditas de fazer isso. Então, a gente tem muita variabilidade dentro disso. Eh, e outra coisa é, eu quanto tempo que eu pego para experimentar eh com esse tipo de instrumentação, eu percebo quanto potencial tem que a gente não tá utilizando, tá? De e aqui eu tô falando especificamente dessa parte do descrip trace, né? Eh, cara, você anotar algumas visões de negócio ali, algumas alguns atributos de negócio eh dentro de um trace, stop absurdamente o valor que ele consegue trazer, tá? Ve de você achar uma transação de negócio e você conseguir ver claramente quais foram as aplicações que tiveram erro naquele contexto, por exemplo. Eh, e além disso, cara, é, ele é meio que o sinal mais rico de todos, tá?

  
  

### **00:12:12**

  

**Renato Zannon:** Porque a gente conseguear métricas, derivar métricas a partir de spams muito facilmente. Você consegue eh falar que o determinado spam tem que ser retido. Eh, mas ao mesmo tempo você tem a o acesso daquele cara, daqueles serviços relacionados e todos os outros naquela cadeia de requisições. É, você não tem nenhum outro sinal que consiga dar esse nível de granularidade, sabe? Eh, e eu quase arriscaria um um guidance assim no sentido de preferir eh anotar um spam ou gerar um spam customizado, enfim, dependendo do contexto, eh do que um log, por exemplo, falar que isso deveria ser o primário e a gente vai pros outros sinais ser necessário, tá? Porque eh vou dar um exemplo aí, o Rafa tá tá custando, por exemplo, a gente tá com uma lista de todas as requisições que foram permitidas pro serviço de persens e no no naquele período. Do. Daí eu consigo gerar uma métrica trivialmente no ditadog, mas se eu tivesse instrumentado a aplicação para gerar uma métrica, eu não teria as outras informações que eu consigo mesmo jeito, sabe? Então, eh, você tem uma perda sempre que você instrumenta uma métrica e dependendo da forma também no log, mas se você instrumenta no spam, você não tem essa perda, você consegue derivar os outros sinais disso, sabe?

  
  

### **00:13:43**

  

**Renato Zannon:** Então, eh, lógico que tem limitações, tem o sampling, eh tem casos que são mais complexos de imaginar como um spam, tipo, sei lá, você não vai colocar a quantidade de memória que a aplicação tá usando como como atributo. Mas, cara, acho que para boa parte dos casos de negócio esse deveria ser o principal. Eh, mas isso é uma ideia que eu estou chegando depois de experimentar. Eh, eu acho que a gente deveria, como de observability, estar explorando essas eh essas formas diferentes de dar visibilidade das nossas aplicações de negócio, especificamente das dores que os times da Creditas t para conseguir chegar num guidance mais generalizado que a gente aplique para todos.

**Joseph Lopes:** Eh, eu acho isso, a ideia muito boa, muito boa. E eu particularmente falando por mim, não sei se on tem essa mesma visão, mas a gente achou chegou a falar algumas vezes sobre guidance ou sobre ter padrões que eh podem ser aproveitados pela engenharia. Só que eu tenho dois problemas para começar a escrever ou começar a pensar em ideias. O primeiro é entender os cases. Eu acho que eh por mais que a gente seja da squad de observability, a gente não tem tanta informação. E aí talvez e fazendo um pouco de minha culpa aqui, de como a engenharia tá usando hoje esse, eh, como a engenharia usa o, o quais são as necessidades da engenharia em relação à observabilidade.

  
  

### **00:15:36**

  

**Joseph Lopes:** por mais que a gente converse, a gente já lançou eh alguns alguns serveis, algumas pesquisas ali para entender, só que ainda falta um pouco mais de material ou de entender, assim, talvez eh sentando e conversando com a engenharia. Isso ia ajudar bastante a gente até mesmo a a como direcionar esses eh os guidances e tudo mais. Eh, uma coisa que ajudou bastante foi eh esse engajamento que a gente tá fazendo com o SKBank e que a gente como tá conversando com eles assim com mais frequência, tá? Eh, não no dia a dia, mas pelo menos duas vezes por semana conversando, a gente tá entendendo como eles trabalham, como eles atuam ali, o que eles fazem no Data Dog. Então isso tá ajudando bastante. Eh, esse é o primeiro ponto. E o segundo ponto eh, talvez um, pode ser um receio da minha parte, mas eh quando a gente cria um padrão, é muito fácil dele ficar eh defasado. Então, já eu lembro de casos no passado da gente eh indicando métricas, traces e isso com o tempo acabar sendo perdido. Então, eh, esse para mim também é um ponto que eu acho, eh, relevante, que impede de construir esse esse guidance. Então, eu queria até ouvir vocês assim, como eh seria possível pensar em na construção desses documentações.

  
  

### **00:17:05**

  

**Joseph Lopes:** Não sei se tem uma outro eh um outro se a gente tá pensando em mais opções, mas eu vejo que documentação seria a primeira opção. como construir algo que que permaneça eh atualizado a palavra, mas como é relevante pra engenharia e ao mesmo tempo que consiga englobar eh cases diferentes. E aí o Zaron, ele percebeu isso instrumentando ali, trabalhando com eh a instrumentação do da aplicação. Então isso ajudou bastante. Mas do nosso lado, assim, eu queria saber o que vocês pensam a respeito.

**Renato Zannon:** Deixa eu dar um pitaco num num ponto primeiro assim. Eh Eh, eu acho que a gente duas coisas, vou começar começar pelo seu segundo ponto. Eu acho que isso, o fato dos padrões anteriores não terem pegado, colocando dessa forma, é porque faltou essa ligação com o dia a dia da galera, então aquilo não tava respondendo uma necessidade que eles tinham. Eh, seguir ou não seguir o padrão não mudava muita coisa. Então isso acaba fazendo com que ele seja perdido. Então acho que tem um potencial aqui da gente tentar ligar as coisas, mas também ligar com necessidades realmente da galera, do dia a dia. Então, por exemplo, procurar soluções que impactem um problema que eles estão tendo agora, sabe? E aí demonstrar como que isso resolve aquele problema.

  
  

### **00:18:42**

  

**Renato Zannon:** E aí a questão do padrão, eu acho que necessariamente passa por coisas que estejam em mais de um time, por exemplo. Cara, se todo mundo seguir esse padrão aqui, a gente tem essa esse benefício X, sabe? Enquanto que se você tomar uma decisão diferente em cada time localizado, você não tem essa vantagem. Então, eu iria para essa linha. Eh, e até ligando com com seu ponto anterior, assim, primeiro ponto, eh, eu não sei se é muito ver como os times usam o de data do Dog, porque eu acho que a gente pode cair naquele problema, caindo no clichê aqui, muito clichê, mas a gente pode cair naquela parada do as pessoas não eh podem estar pedindo um cavalo mais rápido, sabe? eh, do tipo, não necessariamente eles sabem que tipo de solução resolveria os problemas deles. Eles sabem o que que eles usam e sabem que, sei lá, querem mais cota de logo. Eh, mas não que, cara, se reestruturasse a parada, você teria uma solução muito melhor, eh, usando desse outra forma aqui, sabe? ele conseguiria ter visibilidade melhor dentro daquele jeito. Eu acho que vai muito na linha de entender os problemas que os aplicações têm de resiliência. Então, pô, que tipo de incidente que a gente tem, que tipo de visibilidade que o time não tem, quando que o medo do time tem medo de fazer o deploy, sabe?

  
  

### **00:20:02**

  

**Renato Zannon:** Quais que são os motivos deles fazerem rollbacks, sabe? Eh, qual que são as dores que a gente tem na esteira de desenvolvimento? E aí a gente voltar e pensar, p\*\*\*, que soluções de observabilidade a gente tem que conseguem abacar esses problemas ao invés de só olhar como eles usam observabilidade hoje, sabe? Porque um pouco a minha premissa aqui é que a galera não sabe que existe, não sabe porque seria útil e talvez exista um degrau aí que eles teriam que parar para estudar e experimentar, etc, que eles não têm tempo para dedicar. Então a gente tem que colocar essa energia para ajudá-los a enxergar um caminho potencial, sabe? Mas eu acho que começa começando é ouvindo os problemas deles mesmo, senão a gente pode acabar sendo só um time de suporte técnico do Dita Dog.

**Jefferson Schwantes:** Ah. Mas vamos lá, Joseph. Acho que tu tu meio que respondeu um pouco de parte da pergunta, né? A gente tá justamente agora fazendo o engajamento aqui com o primeiro time. Eu acho que tá em tempo aqui ainda da gente ajustar eh e eventualmente colocar isso como parte do engajamento, né? a gente falou de fazer aí as duas primeiras semanas, mas se precisar ajustar ou aumentar um pouquinho mais o escopo aqui para que depois a gente consiga replicar, né?

  
  

### **00:21:29**

  

**Jefferson Schwantes:** Acho que o Zanon tá por dentro. Não sei se o se o Aurélio tá tá a par também. a gente começou ali uma uma iniciativa agora, eh, questão de uma semana e pouco atrás, o Hudson e o Joseph pegaram o time de Risk Banking aqui e começaram a fazer um engajamento pontual, construindo a quatro mãos aqui, revisando as aplicações, o que que tem de oportunidade ali para evoluir a observabilidade. A ideia é terminar e que a gente possa aí nos próximos meses até o final do ano ir replicando essa iniciativa com outras squads aqui, seja da estrutura da Anal, do Mação, do ou do Thiago. Essa primeira a gente tá fazendo junto, o Hudson, o Joseph. Talvez a próxima a gente faça junto, mas depois a ideia é que o Joseph possa puxar um, o Woodson outra e que a gente possa escalar isso dentro da engenharia, tá? Então assim, a gente não tem mais essa desculpa de tá distante da engenharia, né? A gente vai fazer esse engajamento e tem a guilda aí também. Então, acho que assim, a gente eh tem condições de ter proximidade, entender as dores aqui e trazer isso junto para para nossa proposta aqui de engajamento. Pode falar.

**Joseph Lopes:** Boa.

  
  

### **00:22:48**

  

**Joseph Lopes:** Eh, eu até a minha pergunta, ela veio também eh até depois de refletir sobre hoje como a engenharia tá falando com a gente a respeito eh na guilda ali e tudo mais, eu percebo que eh a gente teve contato, a gente teve algumas requests ali e as requests são bem algumas são mais específicas. Então, por exemplo, eh, ausência de template ou outros cenários que talvez façam sentido somente no time e não paraa engenharia inteira. Então, a minha pergunta foi muito nesse sentido, assim, como identificar que, eh, algo que tá acontecendo para um time, ele também pode ser eh pode resolver o problema de outras pessoas na engenharia? Mas eu acho que a resposta ali do Zon faz muito sentido. É, e a gente tá olhando, como o Jeff falou ali pro para esse engajamento, não é só engajamento, a gente tá olhando para outros outras agendas relacionadas e também que dá pra gente trazer pro nosso cenário até como insumo pro Yeah. para esse paraa documentação, pro gear. Eh, por exemplo, com Etiops, a gente tá olhando para eh pósmortes. Então, eh, eu vejo que tem bastante espaço paraa gente poder trabalhar nisso. Eh, eu acho uma boa, assim, acho que tem muita coisa que dá pra gente fazer, eh, que dá pra gente criar. Eh, tô de acordo assim, acho que o que eu tinha de dúvida e comentário era isso.

  
  

### **00:24:24**

  

**Joseph Lopes:** é talvez fazer esse levantamento, essa triagem e a gente começar não só como o Zão falou ali, ser quem responde as trads, quem tá eh mais como suporte e passar a determinar esses padrões.

**Aurelio Saraiva:** Eh, eu não sei, não sei se vocês já falaram desses pontos aqui, né, mas vou trazer aqui. Tava situação complicada aqui, não escutei muito bem as coisas. Eh, mas uma coisa que eh me preocupa, né, é como é que a gente ainda cria, né, algum tipo de mecanismo que a gente consiga, de certa forma eh automatizar e acelerar o processo, sabe? Eh, eh, eu nunca, assim, eu nunca fui fã de a gente tentar eh de a gente esperar que engenharia, né, que as pessoas tomem consciência por conta própria e vamos colocar no dia a dia, né? É a mesma coisa, a gente quer que as pessoas também façam coverage de teste automatizado e elas não fazem no dia a dia, sabe? Eh, então assim, tem coisas tão básicas na engenharia que o pessoal já não faz. né? Se como é que eu coloco esse negócio de uma forma que automatizado ou algum guard rails, algum bloqueio, né, que não deixe as coisas irem eh sem sem alguns padrões, né, sem algumas estruturas, né?

  
  

### **00:26:01**

  

**Aurelio Saraiva:** Então, eh não não tô dizer o que a gente precisa agora, mas eu acho que é uma coisa que a gente tem que pensar, sabe? O que que a gente faz para automatizar esse processo, né? Porque depender só de cultura, gente, eh, teste automatizado deveria ser cultura básica do dev e o dev não faz, tá? E às vezes chega uma aplicação aqui para eu fazer revisão, para colocar em produção e não tem uma linha de código de teste, para vocês terem uma ideia.

**Rafael Leonardo:** Ah, mas aí você tá querendo demais, pô. Tá maluco. Não, brincadeira. Que isso? Tá, p\*\*\*\*, tá gravando, eu falando que t Enfim. Eh, interessante que eu acho que parte da resolução desse problema passa por você, inclusive, eh, em relação a Podдеo. É o teste, pô. Eh, em relação a o cristitas AI agent, eh, que, cara, acho que a gente guidance sobre o que que eu deveria usar para determinado contexto e documentações mais específicas de boas práticas sobre aquilo que eu escolhi usar, não serve só para humano. Acho que eh essencialmente muitas das, né, essencialmente eh decisões de observabilidade não são completamente delegáveis para agentes. Eh, e acho que a implementação que o Zanon demonstrou no plugin do Authentication mostra exatamente isso.

  
  

### **00:27:40**

  

**Rafael Leonardo:** Eh, p\*\*\*, ela foi 100% implementada por um agente, mas não foi, mas foi 0% arquitetado por um agente. Eh, mas ainda assim, agentes independentes, agentes autônomos e são eh uma forma de responder parte dessa pergunta. Eh, e a outra é, por mais que a gente não tenha uma adesão ampla do Harness CMD, eh, e aí acho que é algo que a EI Factory tá, enfim, tentando entender como calibrar e etc, mas a gente já tem alguma, eh, alguma instrumentação, alguma instrumentação, não, alguma adesão do harness eh por parte da engenharia no geral. Então, eh, acho que parte do parte da dor que o Joseph Woodson trouxe, que o Joseph trouxe, eh, passa essencialmente pra gente também se aproximar eh, da Ei Factory de Coding para que, cara, a gente consiga, eh, embutir perguntas no GRIO e agentes especializados em instrumentação de observabilidade, porque a gente já tá aumentando o testage dessa forma. eh aumentar a nossa capacidade de observabilidade também é uma é uma parada desejável, inclusive para desbloquear capacidades que a própria factory pretende colocar em breve, que são processos de automatizado de PR e putz, um maior pós rollout para pensar em rever automatizado. Para isso aar minimamente, tá?

  
  

### **00:29:19**

  

**Rafael Leonardo:** Bom, a gente não a gente não precisa, mas seria minimamente desejável eh eh avanços e progresso do ponto de vista de observabilidade e padronização. Então, pô, acho que a gente tem uma p\*\*\* oportunidade de evitar os as falhas que a gente teve no passado de adesão, eh, colocando essas práticas no ped de desenvolvimento agêntico, cara.

**Aurelio Saraiva:** né? E não concordo, faz total sentido, né? E aí trazendo outro ponto também que é tipo uma coisa que eu vejo que vai mudar o comportamento desenvolvimento. assim, deve já no geral já faz filtragem empírica,

**Rafael Leonardo:** Так. Так.

**Aurelio Saraiva:** né, sobre quando deveria acompanhar um deploy quando não deveria, né? Então, quanto mais perras a gente tem dentro do nosso workflow, tá? Eh, cara, se eu se eu tiver que fazer eh deploy daquele PR, acompanhar ele em produção, né, gastar um tempo ali assim, né, para ver se tá tudo OK, se não deck da Hbec, né, eh, analisar, por exemplo, as métricas, né, isso cada vez mais vai desaparecer, na minha opinião, porque assim, é tanto perg que tem que fazer merge que no final do dia e o def não vai ficar olhando data do Dog.

  
  

### **00:30:38**

  

**Aurelio Saraiva:** Então, a gente precisa criar eh mecanismo de observabilidade, né? Ou seja, as ferramentas precisam estar bem instrumentadas para que elas consiga dar o hback automático, né? Ou notificar o humano rápido, né? Porque, cara, eu não vou, eu assim sem PR para provar no dia, eu não vou ficar gastando ali assim 15 minutos no meu dia para cada PR, acompanhando um a um de data dog, sabe? É, é complicado. E hoje já é feito isso pelo dev. Ele avalia empiricamente, ah, esse PR eu posso, eu vou acompanhar, esse eu não vou acompanhar, né? Só que cada vez mais a gente vai ter menos fer para acompanhar.

**Renato Zannon:** Boa. Eu eu concordo total. Inclusive eh eu acho que quando de fala que vai segurar um deploy paraa segunda-feira, por exemplo, isso pra gente tinha que ser uma yellow swag, porque significa que ele tá com medo de que aconteça algo e ele não perceba assim que aconteceu. Então é é um sinal aí que, cara, tem algum sinal de observabilidade que a gente não tá capturando, né? de algum jeito, a gente não tá conseguindo medir o sucesso da parada.

  
  

### **00:31:47**

  

**Renato Zannon:** Eh, eu concordo a total comelho. Aí a nossa expectativa não pode ser que o Dev vai ser especialista em data Dog, vai ficar lá eh que nem na Matrix com 30 monitores acompanhando tudo que tá acontecendo, cara. Ele quer seguir com o tranco dele e o papel da plataforma é avisar ele quando algo tá acontecendo de errado. Só que o que tá acontecendo de errado não pode ser o seu pode estar usando 90% de memória. Tem que ser algo orientado pro sucesso do produto dele. E para isso a gente precisa saber o que que sucesso significa. Aí a gente vai pro papo de SLOS, etc. Então eu acho que tem bastante tranco aqui, cara, de da gente conhecer as principais ferramentas, sabe? a gente conhecer as principais aplicações e os principais fluxos de negócio pra gente poder ir pra prancheta e pensar junto com de engenharia como que a gente mede o sucesso disso. É aí que a gente consegue chegar nessa parada, porque inclusive o tava discutindo um cenário de, enfim, deploys eh baseados em agentes e tal, mas cara já acontece de do nada as coisas pararem de funcionar, né? Yeah. É, seja porque, sei lá, um fornecedor tá dando pau, seja porque outro time fez um deploy que influencia no seu, já acontece e às vezes o time demora para descobrir, né?

  
  

### **00:33:06**

  

**Renato Zannon:** Então, eh, acho que a gente só pioram isso um pouquinho mais, mas é um problema que a gente já tem há alguns anos. Так.

**Joseph Lopes:** Eh, eu tava aqui pensando sobre fontes que a gente pode ter para eh entender hoje como a engenharia funciona. Talvez não seja esse o termo, mas eh entender aonde a gente pode eh atacar primeiro ali pensando eh em tudo o que foi discutido. Eu pensei em algumas, eu queria ver se faz sentido. Eu pensei pra gente olhar pro Tech DevOps, é um lugar que muita gente manda dúvidas, olhar também pra parte de tickets, PSD principalmente, né? Acho que é a única fonte ali que a gente tem hoje. Eh, a gente tem oportunidade também com esse engajamento que que eu tinha comentado, conversar com os times ali, pegar esses casos. Eh, e tem um quarto, eu esqueci qual era. Eh, tá, se eu lembrar eu falo, mas eu acho que eh eu queria entender, né, se olhando para esses cenários, para esses pontos vocais, eh, a gente consegue ter uma base para começar a atacar, só para não ficar sendo algo eh, por mais que a gente tenha falado aqui de entender eh como a engenharia eh trabalha hoje, etc., para não ficar algo muito vago.

**Rafael Leonardo:** Eh, pô, eu ia falar exatamente sobre isso também, sobre puts, próximas etapas e acho que conexões que a gente já pode eh já poderia começar a fazer agora.

  
  

### **00:35:03**

  

**Rafael Leonardo:** Ah, acho que a primeira delas era, cara, eu acho que o, eu acho que o PSD e o Tech Devops vão ser fontes pouco acionáveis de informação aqui. Eh, porque, pô, essencialmente a gente não tem, não lembro, pelo menos, apesar de estar mais distante eh do detalhe dos tickets que entraram nos últimos dois meses, eh, por amostragem, eu não lembro de nenhum onde a gente tivesse sido acionado de forma consultiva sobre como eu instrumento um determinado sinal ou putz, tô com dificuldade em observar um determinado comportamento. na minha aplicação, o que que eu deveria fazer? Eh, e a mesma coisa vale pro Tech Devops. Acho que eh os times consideram muito mais nesse momento, pelo menos buscar a gente quando algo eh que eles esperam avam que funcionassem de uma determinada maneira, não tá funcionando, por exemplo, a cota de logs que acabou, eh, do que como eh eles deveriam estar instrumentando eh eh um determinado fluxo de negócio para entender se ele tá funcionando ou não. Acho que os incidentes são uma excelente, os BOPs são eh uma excelente origem, assim, eu começaria eh sei lá, eu focaria nos BOPs nesse momento e eu focaria em um time ou em um squad em específico, eh, para entender como aquela squad acompanha as features, as entregas que ela coloca no ar.

  
  

### **00:36:36**

  

**Rafael Leonardo:** Cara, a Naalu tem excelentes exemplos assim de times dela, eh, que tem exatamente esse tipo de de discussão pré-rollout no contexto, acho que o principal talvez seja no contexto de, eh, do novo, do novo consignado, onde inclusive, como a gente vai observar aquela entrega em produção é um critério de aceite. essencialmente, eh, como a gente vai observar, geralmente é respondido com adiciona um novo atributo no logo, adiciona um novo log. Eh, então o como as pessoas estão fazendo isso nesse momento não é necessariamente que a gente vai querer extrair, mas essencialmente que problema elas estão tentando resolver ou eh quais informações para elas são importantes ao longo de um deploy para que a gente tem soma para discutir sobre p\*\*\*\*, faz mais sentido recomendar um trace nesse sentido, faz mais sentido recomendar um log. Eh, possam acontecer. Eu focaria talvez nessas duas, nessas duas verticais. Eh, e cara, ao mesmo tempo, acho que a gente já poderia abrir uma uma aresta com a Ictory de Development para eh entender se a gente tem espaço para também eh fazer pitaco e feature request no bom, a gente pode fazer cursar também, né? Acho que até entender a abertura disso, mas eh o quanto dado que isso beneficia e factory de development, o quanto a gente já não consegue embutir uns feature request de observabilidade para as próximas elises.

  
  

### **00:38:15**

  

**Joseph Lopes:** Boa. Eh, eu ia até fazer esse questionamento se em relação ao Tech Devops a gente não conseguiria pegar insumos que existem lá hoje. Eh, teve, por exemplo, esses dois casos aí que aconteceram semana passada de cota de logs que mandaram, um deles foi até o que acabou eh resultando na DR. E tem uma discussão interessante ali, porque eh eu mesmo tinha feito a recomendação de deles deixarem de usar logs para monitoramento e passarem a usar métricas a partir do log. Eh, e aí uma teve uma sugestão ali na trad, ao invés de usar métrica, eh, que veio dos logs proveniente de logs, usar trace para isso. Isso meio que talvez poderia virar um case de guidance pensando em eh prefira traces do Kilogs e aí passa como instrumentar aplicação, entra no nos detalhes, né, que eh daria para fazer. Então, eu vejo que existe uma oportunidade, se a gente souber, não eh em responder o que tá acontecendo ali na trad, mas sim em extrair o que o time quer fazer, que eu acho que vem também um pouco eh de encontro com o que eu tinha falado no começo de que eh a gente não tem tanta informação do que a engenharia faz e talvez isso aconteça porque a gente não esteja olhando o que eles querem fazer e sim responder a pergunta, né? Então eu vejo uma oportunidade, mas eu acho também que não vale a gente ficar enchendo de de verticais para olhar para não expandir muito esse escopo.

  
  

### **00:39:48**

  

**Joseph Lopes:** Ah.

**Hudson Douglas Pereira:** tava mutado.

**Jefferson Schwantes:** Tá bom.

**Hudson Douglas Pereira:** Só reagindo à pergunta do Aurélio ali, eu acho que há um tempo atrás eu fiz uma pergunta parecida em uma cal e hoje mais cedo conversando com o Joseph, eu me tava me perguntando a mesma coisa. Eh, tem vários times indo para criar, indo pro lado de criar monitores a partir de logs e isso tem um potencial de aumentar muito o custo da data do Dog se tornar comum, né? Aí vale a pergunta novamente, né? Será que a gente tem que ficar olhando para log só no datad?

**Aurelio Saraiva:** Угу.

**Joseph Lopes:** Eh,

**Rafael Leonardo:** Cara, não entendi a pergunta.

**Joseph Lopes:** så Так.

**Hudson Douglas Pereira:** Cara, será que não valeria a gente ter uma outra ferramenta que pudesse trabalhar com a indexação de logs e aí o pessoal poderia fazer os monitores a partir de log, monitor de jornada e essas coisas sem depender do custo do datadog? Lógico, esse custo ia passar para algum outro lugar, né? Mas essa limitação de cota de logs no data do Dog hoje não tá não tá sendo um entrave pro pessoal, para um caminho que o pessoal tá seguindo ou ou o que se espera do tipo de observabilidade é é determinar isso que não, a gente não vai usar métricas a partir de logs no datadog ponto, mas em qual que daí seria outra alternativa?

  
  

### **00:41:07**

  

**Hudson Douglas Pereira:** E eu não tenho resposta para isso, tá? É uma uma reflexão que eu fiquei me fazendo nas últimas semanas.

**Rafael Leonardo:** Pô, desculpa cortar a frente,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** acho que é só importante.

**Aurelio Saraiva:** M.

**Rafael Leonardo:** Eh, isso causa bastante confusão mesmo, mas métricas geradas a partir de log são geradas mesmo quando o log não é indexado. você não precisa que o log seja indexado para gerar uma métrica a partir dele. Então, se virtualmente a cota fosse um log e aí zerou, ou seja, tipo, não tem cota, a gente não indexa, eh,

**Hudson Douglas Pereira:** Travou.

**Rafael Leonardo:** ainda assim a gente não comprometeria a observabilidade de métricas que são geradas a partir de

**Hudson Douglas Pereira:** Desculpa,

**Rafael Leonardo:** logs.

**Hudson Douglas Pereira:** Rafa, para mim deu uma travada monstra, mas acho que foi só para mim, porque apagou todo mundo. Você pode repetir?

**Rafael Leonardo:** Claro. É, eu disse disse que métricas geradas a partir de log não depende da indexação.

**Hudson Douglas Pereira:** Угуm.

**Rafael Leonardo:** Você pode não indexar nada, mas gerar métrica para 100% dos logs que foram pro intake do datadog. Eh, e aí, putz, acho que a nossa talvez busca por um outro indexer de logs eh reflita a o o que o Joseph comentou, que é a nossa essencialmente postura atual de tentar fazer o que a pessoa desenvolvedora tá pedindo, eh, ao invés de conseguir guiá-la de forma mais efetiva sobre p\*\*\*, na verdade, o que você precisa é isso daqui.

  
  

### **00:42:34**

  

**Rafael Leonardo:** É, você tipo, por exemplo, não faz sentido indexar log. Tô chutando uma parada polêmica aqui porque sei que ninguém vai conseguir me bater porque tô eu tô em casa,

**Hudson Douglas Pereira:** M.

**Rafael Leonardo:** mas a gente não deveria indexar log info e é isso. Tipo, 100% droped. Eh, a nossa o nosso volume de logs no datadog vai cair nos 90%, porque a gente só vai indexar erro e warning e e exception. Eh, mas isso acaba com a visibilidade dos times dentro da plataforma. Eh, porque essencialmente a galera nesse momento, eh, porque a gente não consegue eh prover guidances como o que o Malvor tá propondo nesse momento, eh, depende só de log, então é log addicted. E aí a nossa resposta para tipo cota de logs nesse momento e é ou a gente aumenta o nosso comit no contrato, que continua sendo uma opção, tá tudo bem, é, ou a gente sobe um EK e gerencia indexer na mão e, enfim, eh, volta pro lugar de onde a gente veio antes de migrar pro Data Dog. Eh, quando na verdade, cara, assim, a gente deveria tá ajudando os times a diminuírem a dependência do serviço de log e não o contrário. p\*\*\*\*, com certeza Kak é minha opção favorita.

  
  

### **00:43:56**

  

**Rafael Leonardo:** M.

**Joseph Lopes:** Eh, eu foi o que eu falei pro Hudson, se a gente propor isso daí, os dev vão na casa dele reclamar do do da troca. Eh, mas respondendo essa pergunta do do Aurélio, a gente chegou a falar do de restringir logível no Data Dog. Eh, e aí a gente chegou a comentar sobre algumas opções, por eh, logs, cota de log por tribe, eh, ou dependendo o tier da aplicação ter acesso a mais logs. Só que a gente não chegou ainda numa definição. Eh, mas eu acho que eventualmente isso no futuro a gente vai acabar eh atacando, porque é um ponto que hoje acaba sendo uma dor, por assim dizer, porque eh o Rafa comentou já o o a engenharia é logo addicted e Yeah.

**Aurelio Saraiva:** M.

**Joseph Lopes:** a gente acaba tendo muito problema de cota de logariamente. Ela é esgotada e isso já acontece há um tempo. Mesmo que a gente fale, vamos aumentar no contrato o número de logs, vai acabar batendo conforme o número de aplicação for subindo. Então, eh, eu acho que vale a gente olhar pro, pra forma como a gente gerencia logs, talvez um médio prazo, médio longo prazo, mas eventualmente a gente vai acabar eh tocando nesse assunto. C.

**Aurelio Saraiva:** Tá?

  
  

### **00:45:29**

  

**Aurelio Saraiva:** Eh, eu não sei não, tá? É assim, eh, eu acho que, eh, a gente tinha que restringir a forma como as pessoas estão usando log, tá? E eu acho que a gente tinha que ser mais opinativo de que log não é para usar para métricas, log é para analisar o comportamento da aplicação, né, a nível técnico, né, talvez algum workflow ali para pro deve entender alguma coisa, mas não para gerar métrica, tá? Eu acho que a gente tem que ser bem mais opinativo nesse sentido. A gente tem o que o que não falta é a gente ter a gente ferramenta para monitorar, para fazer gerar métrica, né? A gente tem custom do do git do do datadog, claro que tem os costos, mas é uma opção. A gente tem o trace datad para enriquecer, para gerar métrica, tá? Isso olhando pro data do quando a gente sai datadog, a gente tem o Cafka, que é assim, se é métrica de negócio, cara, manda pro Cafka. Se tem eh se tem métrica de comportamento de usuário, a gente tem um segment assim, eh não existe justificativa na minha opinião, tá? para nenhum time da Creditas de usar log para gerar métricas não existe assim.

  
  

### **00:46:49**

  

**Aurelio Saraiva:** Isso é para mim, desculpa, gente, mas é para mim é galera tá com preguiça de pensar na hora de fazer o desenvolvimento. Assim, o custo de eu escrever uma linha, o custo de eu escrever uma linha de log ali é o mesmo de eu enriquecer, assim, de uma aplicação de de eu enriquecer ali uma um spam. É, é limpo, cara. Em várias aplicações tem um monte de implementação pronta. Assim, eu chamo uma única classe e eu enriqueço ali um item adicional, sabe? Eh, claro, Cafca e o Segmit é um pouquinho mais trabalhoso, mas assim, cara, é algo que os times estão fazendo isso no dia a dia, né? E e o pessoal tá com uma uma vibe de vamos escrever de qualquer jeito aqui, porque eh é mais fácil para Iá, tá? A I não conhece o segmento eh que a gente tem internamente. A Ia não conhece que a gente tem o CFC aqui para fazer métrica. Então por padrão, a as soluções estão saindo com a IA criando a métrica baseando em log, sabe? E o time tá com preguiça de de de revisar essa essas instruções aí do ponto de vista de assim, do ponto que assim de chegar explicações aqui para mim e a pessoa reclamar que tá demorando para fazer

  
  

### **00:47:55**

  

**Hudson Douglas Pereira:** M.

**Aurelio Saraiva:** revisão, porque diz assim:"Ah, mas o o o E aí veio com vem com o disco, tá? Ah, o Sérgio quer que a gente dependa menos do time, dependa menos de de eh eh por exemplo, de várias barreiras que a gente não acredita para conseguir testar as coisas mais rápido, sabe? Aí o que que isso gera? gera galera tem preguiça, não vai se esforçar para fazer a métrica, né? Eh, cria uma aplicação sem teste, né? Cria uma aplicação com desatualizada há 5 anos com uma versão do Node, porque não foi nem não não conseguiu nem instruir a a IA para usar a versão mais nova do Node, né? Então, assim, tem uma série de coisas aqui que é assim, né? Eh, se a gente não não dá o que que qual que é o padrão, né? Eh, o pessoal eh vai fazer o que quer, sabe? E a mesma coisa é com médica. A gente tem que dizer, ó, gente, olha só, médica é segment, é, é cfka, é spam. Essas são as opções.

  
  

### **00:49:03**

  

**Aurelio Saraiva:** Logão. Se você reclamar que tá ficando sem log, não tá conseguindo gerar métrica por causa de log, cara, o problema é seu. Todo mundo sabe que não existe que não existe eh log infinito para para métrica, né? Então, até tem uma tradí assim, cara, me incomoda bastante a galera abrir uma traduca, né? Então eu acho que a gente tem que ser mais opinativo nesse sentido aí, tá?

**Hudson Douglas Pereira:** E a tradou atualização de área de tô sem log, tô sem log, tô sem

**Aurelio Saraiva:** É, é assim,

**Hudson Douglas Pereira:** log.

**Aurelio Saraiva:** aí a galera tá abrindo prédia, sabe? E todo mundo sabe que tem problema log, só que mesmo assim eles estão criando.

**Rafael Leonardo:** É, cara, mas aí eh, fazendo o advogado do dev for de eh entendedores entenderão, mas fazendo o advogado do dev, acho que tem um ponto relevante aqui, que é a gente, de certa forma tá numa situação confortável, onde a gente diz que, p\*\*\*\*, eh, você não deveria estar usando log. Eh, mas ao mesmo tempo, eh, e aí eu tô assumindo desconhecimento do time e não uma vontade como variável, eh, ou, enfim, eh, outros fatores, eh, mas a gente essencialmente não tá dando alternativa ou mostrando a versatilidade que um spam tem, porque o lance de, cara, eu consigo gerar uma métrica a partir de um spam ou eu consigo gerar uma métrica a partir de um log,

  
  

### **00:50:37**

  

**Aurelio Saraiva:** M.

**Rafael Leonardo:** eh, ou eu consigo instrumentar a aplicação com com Open Telemetry, Exporter de métricas e ou cometels e ter outros mecanismos de de observabilidade. P. É algo que assim em relação ao spam a gente nunca falou. Eh, em relação ao Promitals, a gente teve falas muito muito eh pontuais. você poderia táar fazendo desse jeito ou você poderia estar fazendo desse outro jeito. Eh, de forma concreta, até a trad do Filipelli, a última, eh, onde que inclusive gerou a a DR que o Malvar propôs, eh, foi de forma pragmática o fórum ou a ocorrência onde a gente mais considerou alternativas, eh, e onde a gente mais talvez tenha tido, eh, profundidade em discutir a dinâmica de uso de logos atualmente. É, acho que parte do motivo pelo qual essas trades sempre existem e sempre sempre existiram e voltaram de tempos em tempos, eh, vem de um lugar de que a gente, eh, sempre assumiu que fazer um melhor uso da nossa cota de logs era a resposta pro problema. E não à toa aquela aquela iniciativa de quebrar cota em cotas por tribos, cota por tribo, eh, era uma resposta, é uma resposta que a gente ainda pretende dar eh para essa problemática de tipo, cara, daí cada tribo pode gerenciar sua própria cota e problema de vocês.

  
  

### **00:52:15**

  

**Rafael Leonardo:** Com isso, a gente tá delegando o problema de eh a gente tá delegando o problema de mão e não tá recomendando os tourings adequados pro sinal que o time gostaria de observar. Eh, inclusive, p\*\*\*\*, não à toa, a sessão que a gente pretendia trazer com a Data Dog nesse nesse encontro do do encontro da guilda de observabilidade era

**Hudson Douglas Pereira:** Да.

**Rafael Leonardo:** justamente sobre instrumentação de aplicações cotlin com observabilidade de métrica, porque, cara, a gente nunca falou sobre fóruns mais amplos, nunca demonstrou eh como instrumentar aplicações com sinais que a gente deveria estar usando para responder perguntas que a gente responde com log hoje. Eh, eu sei que essa não é a solução do problema no geral, eh, porque, p\*\*\*\*, daí tem turnover, tem aderência, não, tipo, a gente tem quase 250 desenvolvedores, geralmente participam 80 dos encontros da guilda. a gente não vai atingir todo mundo. E ainda assim tem um lance que é o time começar a trampar com aquilo, mas aqui acho que é meio e estratégia napoleônica de de vídeo para conquistar, tipo, eh a gente tem um uma clara oportunidade de de trampar em conjunto com a factory de development, porque, p\*\*\*\*, uma vez tendo respostas, eh, a gente consegue dar essas as respostas na mão de quem tá codando agora, que não é o dev, eh, p\*\*\*\*, é a é a Iá do dev.

  
  

### **00:53:52**

  

**Rafael Leonardo:** E ao mesmo tempo a gente consegue pensar em ser chato com os times. Eh, e aí sim acho que enforçando e sendo mais opinativo em relação a padrão, como por exemplo, cara, agora o P request analyzer vai exigir, esqueci o nome do arquivo, mas é aquele hotel config file, eh, onde, p\*\*\*\*, o time precisa definir qual que é o nome da eh atributos específicos que eu vou adicionar em spam, adicionar em spams daquela daquela aplicação como código, tipo, p\*\*\*\*, teu spam precisa adicionar a versão da aplicação que eu vou te injetar como variável de ambiente. Então, o spam precisa adicionar, sei lá, qual que é a tua tribo? Não sei se a tribo faz sentido, mas atributos que fariam algum atributo, eh, sei lá, propagação de trace context, por exemplo, para que a gente consiga via p request analyzer garantir que todo mundo começou a instrumentar sua aplicação com APM via Open Telemet e consequentemente fazendo exigências incrementais e em cima disso que forcem os times a caminhar para onde a gente gostaria que eles caminhassem. assim que é para de usar log, começa a usar PM e aí propagar mais a palavra do matrix from traces. Eh, assim, eu concordo contigo, táurélio? Só enfim, discordo da abordagem.

  
  

### **00:55:20**

  

**Aurelio Saraiva:** É assim, eh, cara, eu discordo, eh, Eh, eh, um, e concordo com vários pontos, tá? Mas, eh, eu acho que assim, a gente tem alternativas, tá? Eu acho que assim eh agora é difícil, é difícil a gente chegar ali bloquear o time e dizer assim:"Ah, você não pode mais usar o lock", tá? Mas eu acho que agora o trabalho nessa frente de de essa guilda de observabilidade, né? Eh, é definir qual que são as alternativas, né? E apresentar pro Devil. Olha só, essa é a alternativa logo que não é para ser usado para América, né? Aí sim, né? Aí a partir desse momento, né? Uma vez que a gente define esse esse Genline, é porque até então a gente nunca fez esse processo, sabe? A gente meio que se deixou na eh fizemos teal, fizemos comunicado, mas sempre foi de uma maneira tentativânica, sem apresentar as soluções realmente oficiais para gerar médica, né? Eu acho que aqui a gente deveria eh eh ter essa documentação de olha, é assim que você deveria. Se você quer instrumentar esse tipo de médica, é o CCAS, quer esse tipo de médica, é o segment, se quer esse tipo de médica, é o spam, se for isso, custão mé, sei lá, qualquer coisa assim, a gente tem que tem vários níveis aqui,

  
  

### **00:56:37**

  

**Aurelio Saraiva:** né, de do que que eu quero monitorar, né, e entregar pro pro dev. Olha gente, é assim que daqui daqui pra frente, daqui pra frente se você tá usando logs para médica, você não vem reclamar que tá ficando sem métricas, né? Eu acho que tem que ser para mim,

**Hudson Douglas Pereira:** M.

**Aurelio Saraiva:** é nessa nessa nessa abordagem, sabe? Aproveitar que a gente já tem uma frente dedicada para isso, né? Que é organizar isso, né? E e aí uma um ponto que só que me preocupa,

**Hudson Douglas Pereira:** He.

**Aurelio Saraiva:** tá? Aí só mudando, você me trouxe uma lembrança aqui, tá? Eh, a gente tem muita coisa relacionada a eh América no Data Dog, tá? E a gente tem aplicações usando o datadog e usando o Open Telemeter, tá? Eh, muda, eu não sei se eu quanto que vocês viram, mas assim, muda completamente a forma como organiza as coisas dentro do data, dentro do dat dog da interface lá para consumir, né? Assim, se eu mudar do agitado da DOG pro Open Telemetry e assim, né? todas as minhas métricas dashboard que eu criei, basicamente quase tudo pare de funcionar.

  
  

### **00:57:53**

  

**Aurelio Saraiva:** Então, eh, esse é um ponto importante aí, né? Se a gente quer, talvez quer avançar com acelerar a questão de data de observabilidade, talvez a gente tenha que definir um padrão aqui de qual delas vai utilizar, porque às vezes tem aplicações que vai ter que ser instrumentada de um jeito, outras vão ser instrumentadas de outro, né? E aí a gente tem tá perdendo, tá perdendo informação aqui, né? E aí se a gente quiser também exportar médicas, o datadog já não funciona direito, eu vou ter que ir pro Open Telem. Aí eu tenho que migrar minha aplicação inteira. Todos os dashboard médic alertas que eu criei, vários vão parar de funcionar, né? E tem que refazer. Então é um ponto de atenção aqui com relação a o como é que a gente vai capturar isso das aplicações, tá?

**Rafael Leonardo:** É, pois é, até a escolha de SDK que a gente vai usar para gerar trace e meter, que é algo que eh, como vou dizer que tá em aberto, eh, mas que tá descolado, enfim, mesmo que tá definido, tá descolado da da realidade das nossas apps vale ser revisitado, tipo, enfim, eh, qual que é o exporter de métricas status de ou open c\*\*\*\*\*\*, como matrix ou open telemetry, né?

  
  

### **00:59:22**

  

**Rafael Leonardo:** Tipo, hoje a gente tem os três sendo usados,

**Aurelio Saraiva:** Uhum. Sim. Eh,

**Rafael Leonardo:** mas assim, temos eh independente independente da tecnologia,

**Aurelio Saraiva:** trabalho para você.

**Rafael Leonardo:** acho que eh pelo menos um plano de ação em relação a mapear sinais que a gente deveria estar recomendando, independente de como a gente vai instrumentar, a gente já consegue avançar. E aí, eh, essencialmente o plano que o Joseph tinha sugerido de, ah, olhar pro Borgja do do BOP, engajamento pontual com os times, pesquisa qualitativa e também. tradí mais pontuais no te developes.

**Aurelio Saraiva:** M.

**Joseph Lopes:** Bom, eh, um ponto também agora refletindo na discussão final aqui, é que vale a gente dar uma olhada no que a gente tem definido de ADR para deixar de acordo com o que foi

**Aurelio Saraiva:** Ora

**Joseph Lopes:** discutido, olhar também o que a gente tem de documentação. E eu vejo que esse último ponto do Aurélio sobre eh sobre pera aí que tec, mas o último ponto do Aurélio eu vejo que ah, lembrei, é a parte do Open Telemetry ali fazer a migração do Data Dog instrumentado na app para Open Telemetry Protocol. Eh, cabe como um guidance aqui, então a gente já tem pelo menos um caso que dá pra gente explorar mais.

  
  

### **01:00:50**

  

**Joseph Lopes:** Eh, eu vejo que é uma plano de ação também interessante pra gente já atacar de de largada. Yeah.

**Hudson Douglas Pereira:** E eu acho que daria para fazer um um não script propriamente dito, né, mas uma uma orientação, porque a gente sabe que o pessoal vai recriar isso com o cloud, mas fazer já mais meio que uma skill que fizesse essa migração, né? Tá usando o datogent para migrar pro telemetry e faz isso e aí o próprio cloud já vai recriar. Monitor eu sei que ele não cria, mas dashboard ele recria, talvez. eh, facilitaria, diminuiria a fricção, né, do do dos times que tiverem que migrar.

**Rafael Leonardo:** Eh, pô, a gente bateu o time box. Eu vou precisar sair, mas é o element, enfim, def do clock faz uma cotinha. Tem bastante coisa, inclusive usando já, mas eh temos próximos passos. Vale a gente ter mais um followup sobre o tema num par de semanas.

**Hudson Douglas Pereira:** Acho que sim.

**Joseph Lopes:** Vale sim.

**Rafael Leonardo:** Boa.

**Joseph Lopes:** M.

**Rafael Leonardo:** Vou puxar nesse mesmo dia, nesse mesmo horário, só não nesse mesmo. Vocês entenderam? Eh, beleza. Valeu,

**Aurelio Saraiva:** É, se você conseguir colocar para mais cedo,

**Rafael Leonardo:** gente.

**Aurelio Saraiva:** melhor, tá? Eh, é que agora eu tô no Brasil, né?

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** No próximo próximo tô na Espanha,

**Rafael Leonardo:** beleza. Ah,

**Aurelio Saraiva:** já vai ser 10 da noite.

**Rafael Leonardo:** OK. Beleza.

**Aurelio Saraiva:** Se for daqui a 15 dias, próximo Espanha.

**Rafael Leonardo:** Tá. p\*\*\*\*, muito difícil conseguir a agenda comum de você dos Arão, cara.

**Aurelio Saraiva:** E ó, coloca em cima do

**Rafael Leonardo:** Mas tá tá

**Aurelio Saraiva:** BPM.

**Rafael Leonardo:** justo, mas bom, bele, eu ajusto aqui. Valeu,

**Jefferson Schwantes:** Valeu,

**Rafael Leonardo:** gente.

**Jefferson Schwantes:** turma.

**Ingrid Rosselis:** Valeu,

**Hudson Douglas Pereira:** Tom Obrigado.

**Ingrid Rosselis:** turma. Até mais.

**Joseph Lopes:** pessoal. Yeah.

  
  

### **A transcrição foi encerrada após 01:03:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
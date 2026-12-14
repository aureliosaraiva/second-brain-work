# **ð Observações**  

 jul. 23, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjA3MjFUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião de alinhamento sobre estratégia comercial, adoção de IA autônoma e otimização de infraestrutura técnica.  
  
**Decisões e estratégias comerciais**  
Implementação de decisões assistidas e time boxes visa agilizar a área comercial. Decidiu-se adotar uma solução externa temporária para consultas veiculares devido a gargalos em políticas.  
  
**Arquitetura e agentes IA**  
Apresentação de protótipo de agente de IA utilizando Model Context Protocol para cálculos e consultas. Discussão sobre viabilidade de estratégias de inner source para plataformas legadas.  
  
**Automação e observabilidade**  
Planejamento de integração entre agentes autônomos e Datadog para monitoramento de erros. Definição da diferenciação entre automação de tickets e auto-recuperação sistêmica para alinhamento futuro.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Falar com Zanon: Verificar com Zanon formas de estabelecer um padrão para deploy de experimentações internas ao retornar das férias.
  - \[Eduardo Maçan\] Preparar Apresentação: Finalizar a apresentação do comitê de arquitetura e alinhar os pontos de dor sobre a aceleração da esteira com Gabi e Anal.
  - \[Aurelio Saraiva\] Reunião Igor: Marcar uma reunião com Igor ao retornar das férias para entender as iniciativas de self healing e automação.
  - \[Aurelio Saraiva\] Integrar Datadog: Conectar o agente autônomo ao Datadog após o retorno das férias para monitorar logs em busca de erros.
  - \[Eduardo Maçan\] Propor InnerSource: Discutir com André Balielo a possibilidade de realizar InnerSource no Crivo para verificar a receptividade e viabilidade técnica.

  
  

### **Detalhes**

  - **Decisões assistidas e agilidade organizacional**: Eduardo Maçan discutiu com Ronaldo a importância de utilizar decisões assistidas para a área comercial como medida temporária, visando agilizar o contato com problemas e antecipar soluções definitivas. Eduardo enfatizou a necessidade de aplicar "time boxes" nas discussões, onde os participantes devem chegar com propostas concretas para análise, em vez de debates sem foco, a menos que identifiquem um bloqueador real para o caminho proposto.
  - **Consulta de débitos veiculares e plataforma Crivo**: Eduardo Maçan planeja alinhar com André Balielo o processo de consulta de débitos veiculares; embora o Crivo seja considerado a solução ideal a longo prazo, a equipe seguirá com uma implementação externa temporária para evitar esperas, assumindo o custo extra. A discussão abordou a percepção de que a área de políticas atua como um gargalo, levando Eduardo a sugerir a adoção de uma estratégia de "inner source" no Crivo, permitindo que a equipe contribua com propostas para validação pelo time responsável.
  - **Viabilidade técnica da estratégia de "inner source" no Crivo**: Aurelio Saraiva expressou ceticismo quanto à viabilidade de permitir contribuições externas na plataforma Crivo, descrevendo a ferramenta como arcaica e complexa de operar, exigindo treinamento específico. Aurelio ressaltou que, mesmo com profissionais contratados para a função, a capacidade de modificar políticas é muito baixa, embora Eduardo planeje manter a pressão como uma forma de sinalizar a importância de destravar a agenda de políticas.
  - **Questões operacionais de residência**: Aurelio Saraiva compartilhou um problema de infraestrutura com o ar-condicionado central de seu apartamento, que requer autorização da prefeitura e, possivelmente, o uso de guindastes para reparo, com um custo estimado de 3.000 €. Devido à complexidade do processo e ao período de 40 dias em que Aurelio estará no Brasil, o problema permanecerá sem solução imediata.
  - **Desenvolvimento de protótipo de agente de IA**: Eduardo Maçan apresentou um protótipo de agente de IA desenvolvido em Python e React, utilizando o MCP (Model Context Protocol) para realizar cálculos de parcelas e consultar dados da Fundação Instituto de Pesquisas Econômicas (FIP) via DuckDB. O sistema utiliza um esquema de memória "in-memory" e socket web para depuração, servindo como uma prova de conceito funcional desenvolvida rapidamente.
  - **Infraestrutura para experimentação interna**: Eduardo Maçan e Aurelio Saraiva discutiram a necessidade de estabelecer um padrão para hospedar experimentos e provas de conceito internamente, utilizando repositórios no GitHub e instâncias de curta duração para testes estruturados. Eduardo pretende consultar Zanon após o retorno das férias do colega para definir como implementar esse ambiente de forma temporária e econômica.
  - **Modernização de arquitetura e calendários**: Eduardo Maçan mencionou que está concentrado nas calibrações de equipe, o que tem impactado sua disponibilidade, e prepara uma apresentação sobre arquitetura para discutir a modernização de coleções e a sincronização de dados, temas reportados por Lu como mais complexos do que o esperado. Eduardo planeja alinhar com Gabi e Anal a estratégia de execução para acelerar a elegibilidade e a expansão da esteira comercial.
  - **Integração do agente com Catelo e observabilidade**: Eduardo Maçan e Aurelio Saraiva discutiram a convergência entre os esforços do agente autônomo e a iniciativa de Catelo conduzida por Igor, com foco em conectar automações ao Datadog. Aurelio explicou que seu modelo de agente já está configurado para replicar workflows em diversos repositórios de forma automatizada, realizando análises de segurança, cobertura de testes e refatoração, com a meta de integrar logs do Datadog para monitorar erros e realizar "self-healing" após suas férias.
  - **Diferenciação entre automação de tickets e self-healing**: A conversa destacou uma diferença conceitual entre o trabalho atual de Igor, focado em resolver tickets de N1 (tarefas manuais), e a visão de "self-healing" baseada em logs, que busca identificar e corrigir proativamente degradações de sistema ou timeouts. Aurelio e Eduardo concordaram em agendar uma conversa com Igor após as férias de Aurelio para alinhar essas iniciativas e avaliar a viabilidade de escala.
  - **Conflito de agenda e logística**: Eduardo Maçan relatou dificuldades logísticas para participar de um evento externo de IA devido à manutenção da rede do escritório até as 18:00 e à localização do evento no Rochaverá, que exigiria um deslocamento considerável.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hVnjjOl6DA26TSAzF8tXDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
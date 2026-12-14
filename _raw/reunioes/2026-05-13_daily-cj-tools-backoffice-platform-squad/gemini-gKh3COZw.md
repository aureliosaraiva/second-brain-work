# ð Observações  

 mai. 13, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MTNUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Revisão do status do projeto, estratégia de distribuição de tarefas e alinhamento sobre o time CJ Tools.  
  
**Status técnico e carterização**  
Desenvolvimento segue conforme planejado com foco na página de busca e investigação de bugs. Iniciado discovery para carterização baseada em experiências anteriores para estruturar decisões assistidas.  
  
**Distribuição manual de tarefas**  
Definida a distribuição manual de tarefas como versão 1, priorizando responsabilidade individual. Implementação de confirmação via clique evitará conflitos de atribuição entre analistas simultâneos.  
  
**Planejamento e futuro estratégico**  
Roadmap para o segundo e terceiro trimestres permanece inalterado. Equipe buscará alinhamento estratégico com liderança sobre o propósito futuro do time CJ Tools.

  
  

### Próximas etapas

  - \[Tulio Coelho Lemos Freitas\] Criar Spike: Criar o spike de carterização no backlog. Entender como pode ser feita a distribuição automática de tarefas.
  - \[Kauan Takeda, Eduardo Alves Leonardo\] Adquirir Conhecimento: Adquirir conhecimento sobre a solução de carterização Zorro CRM. Consultar Naionara Ramos De Maceda e André para detalhes.
  - \[Erika Miwa Takahama\] Design Atribuição: Criar design no Figma para o fluxo de atribuição de tarefa. Incluir modal de erro/confirmação para evitar conflito. Compartilhar no canal.
  - \[Kauan Takeda\] Implementar Regras: Implementar regras de atribuição de tarefas. Desenvolver o modal de confirmação no fluxo.
  - \[Erika Miwa Takahama\] Revisar Documento: Revisar o documento de seguros. Preparar material para as reuniões da próxima semana.

  
  

### Detalhes

  - **Status atual de bugs e desenvolvimento**: Naionara Ramos De Maceda relatou problemas na tela de "Pois crédito" e no primeiro microfone change do Greenc, estando em fase de investigação após tentativas anteriores de correção na branch master. Eduardo Alves Leonardo informou que está finalizando a parte do Gateway e iniciará a segunda subtarefa em breve. Kauan Takeda concluiu a parte da primeira página de busca e iniciou a segunda página com detalhes e abas, garantindo a continuidade do fluxo de trabalho técnico.
  - **Introdução ao Discovery de Carterização**: Tulio Coelho Lemos Freitas introduziu o tema da solução de carterização e distribuição de tarefas, citando a experiência anterior com o Zorro CRM desenvolvida no final do ano passado. O objetivo é utilizar essa expertise para estruturar decisões assistidas, sendo que o planejamento envolve a criação de um "spike" no backlog para analisar a viabilidade dessa distribuição, embora isso não altere as tarefas atuais em execução.
  - **Estratégia de distribuição manual (V1)**: Ficou definido que, nesta primeira versão, a distribuição de tarefas será manual, permitindo que cada analista selecione sua própria tarefa ou assuma a tarefa de outro profissional em casos de exceção, como ausências. Tulio Coelho Lemos Freitas reforçou que a regra base é a responsabilidade individual pela tarefa atribuída, enquanto a automação completa (V2) permanece como um objetivo de estudo para o futuro.
  - **Roadmap e planejamento para Q2 e Q3**: Não haverá alterações nos planos de entrega para o final do Q2 e início do Q3, mantendo o foco do time CJ Tools nas decisões assistidas. Iniciativas como o uso de agentes para backoffice estão em fase inicial de descoberta (discovery) e previstas apenas para o Q3, sendo necessário que o time adquira conhecimento sobre esses tópicos sem que isso impacte as entregas imediatas.
  - **Desafio técnico na atualização de tela**: Erika Miwa Takahama levantou preocupações sobre a falta de atualização automática (refresh) na página de listagem de tarefas, o que pode causar conflitos se dois analistas tentarem atribuir a mesma tarefa simultaneamente. Kauan Takeda esclareceu que implementar Webhooks para manter a conexão aberta exigiria mudanças estruturais no servidor, optando-se, portanto, por uma abordagem alternativa para gerenciar o estado das atribuições.
  - **Solução para conflitos de atribuição**: O time decidiu implementar uma funcionalidade de confirmação no momento do clique para "atribuir para mim". Se a tarefa já possuir um responsável, o sistema exibirá uma mensagem de erro ou um modal de confirmação, permitindo que o analista saiba que a tarefa já foi capturada por outra pessoa. Kauan Takeda desenvolverá essa lógica, enquanto Erika Miwa Takahama realizará os ajustes necessários de texto no Figma.
  - **Discussão sobre o futuro e relevância do time CJ Tools**: Tulio Coelho Lemos Freitas expressou preocupações sobre a continuidade e o propósito do time CJ Tools, visto que o direcionamento da empresa mudou e não há mais a prioridade de migrar ferramentas legadas, como o Bitrix, para o portal. O time discutiu a necessidade de alinhar com a liderança, especificamente com Gabi, sobre os próximos passos após a conclusão do projeto de decisões assistidas, visando evitar a perda de relevância do grupo.
  - **Alinhamento sobre a carterização e processos**: Foi discutido que o próximo passo do discovery de carterização envolverá entender as filas e as necessidades de cada área, como a de vistoria, para definir modelos de atendimento. O grupo reconheceu que, embora parte do trabalho resida no Zorro CRM, haverá necessidades específicas de adequação que o time precisará gerenciar.
  - **Documentação de Seguros e reuniões agendadas**: Tulio Coelho Lemos Freitas solicitou a revisão de um documento sobre seguros, mencionando que haverá uma prévia na segunda-feira e uma reunião oficial com Sérgio na quarta-feira da semana seguinte. Erika Miwa Takahama comprometeu-se a analisar o material, e o time concordou em deixar o conteúdo pronto para as apresentações.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=t4hYlj6bIHWSd5RaEZpIDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# ð Observações  

 abr. 14, 2026

## Semanal CJ Tools \<\> Business Platform

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [Semanal CJ Tools \<\> Business Platform](https://calendar.google.com/calendar/event?eid=MDUzNnRzY2s2Z2k1ZTE1dGtnY25lOWtlMHJfMjAyNjA0MTRUMTQzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento focada na primeira entrega do projeto e no desenvolvimento do tarefador, priorizando o reaproveitamento de estruturas existentes e a necessidade imediata da carterização.  
  
**Primeira Entrega e Tarefador**  
Foi definida a estrutura de trabalho para a próxima fase, focada no desenvolvimento do tarefador, considerado uma entrega de valor. O time avaliou o uso de um tarefador existente como base, minimizando o tempo gasto na transferência para a estrutura do monorepo.  
  
**Carterização e Visualização de Tarefas**  
A equipe discutiu a necessidade de focar na carterização, essencial para o aumento de volume previsto para o Q2. Inicialmente, a distribuição das tarefas será manual, e o sistema deverá incluir funcionalidade de transferência de tarefas entre responsáveis.  
  
**Discovery e Escolhas Técnicas**  
Foi decidido que o time fará 1 semana de discovery para evitar problemas de planejamento, focando em escolhas técnicas e infraestrutura. O permissionamento seguirá o padrão AutoFin, usando o IAM para definir os níveis de acesso.

  
  

### Próximas etapas

  - \[Andre Da Silva Cardoso\] Agendar Papo: Puxar conversa com equipes Comercial e Home. Discutir necessidades sobre tarefas puxadas e carterização.
  - \[Nai\] Mostrar Carterização: Apresentar o processo de carterização Zorro. Detalhar sistema feito para Autofim.
  - \[Andre Da Silva Cardoso\] Adicionar Participantes: Incluir Aurélio e Naonara na agenda da reunião de amanhã.
  - \[O grupo\] Discovery Técnico: Alocar 1 semana para realizar discovery. Focar no detalhamento técnico do tarefador.

  
  

### Detalhes

  - **Configuração Inicial e Próximos Passos**: Andre Da Silva Cardoso iniciou a discussão abordando as configurações de login e a câmera, mas rapidamente mudou para os próximos passos do projeto. A primeira entrega está prevista para hoje, e a próxima fase envolve o desenvolvimento do "tarefador". Ficou definido que a estrutura de trabalho provavelmente seguirá o modelo de um tarefador, o qual é considerado uma entrega de valor muito boa.
  - **Utilização do Tarefador Existente e Trade-offs**: A equipe discutiu a possibilidade de usar o tarefador de home como base, pois é um projeto separado e agnóstico a Unidades de Negócio (BU). Este tarefador inclui um formbuilder para formulários simples, mas formulários mais complexos exigem programação manual, e ele foi feito na estrutura antiga da Creditas, o que exigirá a transferência para o base layout do monorepo. Andre Da Silva Cardoso sugeriu que o uso do cloud service talvez ajude nessa transferência, minimizando a necessidade de gastar tempo considerável com ajustes.
  - **Estrutura e Objetivo do Tarefador**: Andre Da Silva Cardoso e um colega (Túlio) prepararam uma proposta de tela para consulta e exibição de tarefas, mas a equipe precisa entender o objetivo detalhado do tarefador. A tela proposta incluiria informações como ID, cliente, produto, criação, tarefa, status e responsável. A discussão com Aurélio sugeriu que a equipe de CJ Tools prepararia a estrutura base e o ferramental (a casca), e cada componente (squad) decidiria como faria sua parte interna.
  - **Visualização de Tarefas e Carterização Inicial**: A visualização de tarefas deve mostrar as tarefas disponíveis e em execução, sendo que, inicialmente, os consultores ou um TL teriam que distribuir as tarefas manualmente, pois a carterização automática não estaria pronta. Essa visualização serviria tanto para o tarefador quanto para a carterização no início. Foi sugerido focar no formulário da tarefa, topo e rodapé, mas a equipe deve pensar em uma forma de visualizar o histórico ou tarefas concluídas, talvez por meio de uma listagem detalhada.
  - **Discussão sobre Carterização e Priorização**: O grupo discutiu que o mais importante para o operador é saber quais tarefas estão atribuídas a eles, e não necessariamente o ID do lead. Andre Da Silva Cardoso levantou a possibilidade de priorizar o desenvolvimento da carterização, dado que a equipe de CJ Tools é composta por três desenvolvedores e a carterização é útil e necessária. A carterização é crucial para lidar com o aumento de volume, previsto para o final do segundo trimestre (Q2).
  - **Transferência de Tarefas e Atribuição de Responsável**: Foi reconhecida a necessidade de uma funcionalidade para transferir tarefas entre pessoas, especialmente quando um colaborador sai de férias (o chamado "transbordo"). A liderança precisará redistribuir as tarefas para outra pessoa, o que pode ser feito, inicialmente, com a opção de atribuir ou trocar o responsável manualmente. A atribuição de responsabilidade no tarefador, no entanto, deve ser decidida se será por meio de surpresa (automática) ou se a liderança fará a distribuição manual, sendo a última mais provável para evitar que consultores peguem apenas os "melhores leads".
  - **Reaproveitamento de Estrutura Existente e Desafios**: Andre Da Silva Cardoso propôs que a equipe deve apresentar a solução mais fácil (atribuição manual) para amanhã e, se houver objeções, eles pensarão em algo mais automático. Foi solicitado que fosse apresentada a carterização feita na Zorro para o AutoFin, para que a equipe possa entender e potencialmente reaproveitar a estrutura. No entanto, foi confirmado que a solução do AutoFin não é plataformizada, estando conectada especificamente a ele, mas a estrutura visual geral é semelhante e pode ser aproveitada.
  - **Ações e Generalidade da Tela de Tarefas**: A equipe precisa garantir que a tela de tarefas seja genérica, evitando botões de ação fixos como "aprovar" e "reprovar" na parte principal, pois nem todas as tarefas serão de avaliação. As ações devem ser colocadas dentro da tarefa ou ter um botão de "salvar" rascunho e "concluir" no footer, sendo que o comportamento do botão pode ser alterado por tarefa. Andre Da Silva Cardoso confirmou que a estimativa de entrega do tarefador até o final de junho é razoável.
  - **Necessidade de Discovery e Escolhas Técnicas**: A equipe concordou que é necessário um período de "discovery" (descoberta) de pelo menos uma semana para evitar os problemas de falta de planejamento do Q1, que dificultaram a implementação. O discovery deve incluir discussões sobre a escolha técnica, como a infraestrutura de tarefas, modelagem do banco de dados, e a utilização ou não do Zorro para distribuição, além de como sinalizar eventos analíticos ao concluir tarefas.
  - **Controle de Acesso e Permissionamento**: O controle de acesso e permissionamento deve seguir o padrão do AutoFin, que permite um nível de granularidade grande sobre quem pode acessar ou modificar tarefas. O permissionamento foi criado por Aurélio e deve ser o mais genérico possível, sendo que a definição de acesso é feita pelo IAM (Identity and Access Management). A informação que indica uma possível fraude, por exemplo, deve ser registrada no tarefador, mas com cautela sobre quem pode visualizá-la.
  - **Nomenclatura do Projeto**: Foi discutida a nomenclatura para o sistema, com Andre Da Silva Cardoso sugerindo "Hub de Atividades" ou "Gerenciador de Atividades", preferindo "atividades" em vez de "tarefa" por ter uma conotação menos negativa.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ocnA4cyyc-HSm50wh-OaDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
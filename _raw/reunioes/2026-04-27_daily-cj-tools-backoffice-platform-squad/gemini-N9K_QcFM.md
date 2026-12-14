# ð Observações  

 abr. 27, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA0MjdUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de status abordou o progresso técnico do visualizador de laps e o treinamento do time CX.  
  
**Status técnico das entregas**  
O visualizador de laps atingiu a fase final de ajustes com testes de produção bem-sucedidos. O deployment das demais funcionalidades segue pendente devido a bloqueios externos em ambientes de PR.  
  
**Alinhamento com time CX**  
A equipe decidiu formalizar o treinamento do visualizador para o time de atendimento. Uma apresentação será criada para garantir a capacitação adequada dos usuários finais.  
  
**Definição de novas prioridades**  
O foco operacional será migrado para a demanda de Tarefas Assistidas. A equipe iniciará o registro e desenvolvimento técnico logo após a conclusão do projeto atual.

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Submeter PR: Tentar submeter um PR para o pessoal de home para rodar 'tarefitas' em produção.
  - \[Tulio Coelho Lemos Freitas\] Pressionar Equipe: Pressionar a equipe responsável para que resolvam o ticket de criação do ambiente PR do Neg Flow quanto antes.
  - \[Erika Miwa Takahama\] Preparar Apresentação: Pedir a Cláudio para fazer uma apresentação simples do visualizador (slides) para compartilhamento com o time de CX.
  - \[Tulio Coelho Lemos Freitas\] Coordenar Abordagem: Coordenar com Tati e Bruna Rice a melhor maneira de abordar a apresentação do visualizador ao time de CX.
  - \[Erika Miwa Takahama\] Apresentar Telas: Apresentar as telas e protótipos do projeto Tarefas Assistidas, conforme planejado para amanhã.

  
  

### Detalhes

  - **Atualização de Progresso Geral**: Andre Da Silva Cardoso informou que ainda não iniciou as tarefas de abrir as \*trads\* e os canais, pois prefere fazer isso com calma para evitar sobrecarga de trabalho e garantir que as anotações sejam feitas corretamente, caso haja muitas pendências. Naionara Ramos De Maceda relatou que o pipeline de \*carteritas\* teve erros que foram resolvidos por Kauan Takeda, permitindo agora fazer \*deploy\* e colocar \*logs\*, embora a funcionalidade plena ainda esteja em depuração.
  - **Status das Entregas de MDO e Tarefitas**: O \*closing lan\* já foi para Produção (\*Prod\*), e o \*tarefitas\* funcionou em \*stage\*, com a próxima etapa sendo tentar subir um \*Pull Request\* (PR) para validação em \*prod\*. Eduardo Alves Leonardo finalizou a migração para consumir do \*Leng Flow\* no \*chat\* e validou localmente, mas a subida para \*stage\* está pendente devido a um bloqueio na criação do ambiente em PR do \*Leng Flow\*.
  - **Bloqueio na Criação de Ambiente PR**: Eduardo Alves Leonardo e Tulio Coelho Lemos Freitas notaram que o impedimento para o ambiente de PR do \*Leng Flow\* é externo, relacionado a uma validação pendente do lado da outra equipe. A equipe não tem mais ações a serem realizadas além de aguardar e pressionar para que o \*ticket\* seja resolvido o mais rápido possível antes de poder subir a implementação.
  - **Ajustes Finais no Visualizador de Laps**: Kauan Takeda está ajustando os cinco \*tags\* finais na mesma PR, já que todos estão na mesma página, o que representa os últimos detalhes do visualizador de \*laps\*. Tulio Coelho Lemos Freitas confirmou que esses ajustes são os detalhes finais para concluir o visualizador.
  - **Testes de Produção e Feedback do Visualizador de Laps**: Ronaldo Dias confirmou que seu CPF está sendo usado para os testes de produção e que utilizou a tela de \*low application\* de ponta a ponta, o que ajudou a identificar o que estava acontecendo. O teste funcionou corretamente e permitiu que ele passasse pedidos de coisas que sentiu falta para a equipe.
  - **Situação Atual do Visualizador e Próximos Passos**: Ronaldo Dias informou que os testes do visualizador de \*laps\* estão na reta final, faltando apenas um ajuste na política de \*New York Customer\* para que a esteira fique totalmente funcional. A expectativa é rodar um último teste com Thiago Gonçalves amanhã ou na quarta-feira de manhã, com a possibilidade de liberar a ferramenta para um pequeno público real na quarta à tarde ou quinta-feira.
  - **Comunicação e Treinamento do Time de CX**: Ronaldo Dias levantou a preocupação de que, embora o visualizador de \*laps\* seja para todos, o time de \*Customer Experience\* (CX) pode não estar ciente de sua existência ou de como utilizá-lo. Erika Miwa Takahama confirmou que o visualizador foi apresentado para formalização, crédito e comercial, mas não para CX, e se comprometeu a verificar com Tati sobre as comunicações.
  - **Plano de Ação para CX e o Visualizador**: O time considerou que, como o visualizador é a base, a equipe de Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas deveria fazer a apresentação para o time de CX, enquanto futuras \*features\* específicas podem ser apresentadas por quem as desenvolveu. Tulio Coelho Lemos Freitas informou que está verificando com Tati se a apresentação já ocorreu e, caso negativo, Erika Miwa Takahama pode pedir a Cláudio para criar uma apresentação simples que será compartilhada, possivelmente com a participação de Bruna Rice, líder de CX, para definir a melhor abordagem.
  - **Tarefas Assistidas como Próxima Demanda**: O próximo grande foco da equipe será a demanda de Tarefas Assistidas, e Erika Miwa Takahama e Tulio Coelho Lemos Freitas esperam apresentar as telas e o protótipo ajustado no dia seguinte. O objetivo é registrar isso no Jira e começar a trabalhar na demanda imediatamente após a conclusão da \*feature\* de \*laps\*.
  - **Participação Futura de Ronaldo Dias nas Reuniões**: Ronaldo Dias, que participou da reunião, informou que pretende comparecer às \*dailies\* ocasionalmente para acompanhar o andamento dos projetos e oferecer ajuda. Ele explicou que está tentando se aproximar dos diferentes \*squads\*, não com o intuito de monitorar, mas sim para agregar e se manter atualizado sobre os detalhes do dia a dia.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PmjqadHMqPiILmPWlHF0DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
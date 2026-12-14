# ð Observações  

 abr. 27, 2026

## \[Weekly\] - User Account tática

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://calendar.google.com/calendar/event?eid=NWRxOWF2bjBvNzNpbjY1OHBkb2pyaXFyZjZfMjAyNjA0MjdUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião abordou atualizações operacionais com foco na estratégia de fornecedores e alinhamento do roadmap de projetos.  
  
**Status do Projeto Vistoria**  
A equipe implementou um fallback com V0 na esteira após falhas na V1. O foco atual é concluir o discovery da vistoria.  
  
**Decisão Estratégica de Fornecedores**  
Decidiu-se manter os fornecedores atuais para evitar dificuldades na metrificação de melhorias arquiteturais. A adoção de novas tecnologias ocorrerá como uma fase posterior de otimização.  
  
**Planejamento e Roadmap Semanal**  
O plano prioriza a definição dos fornecedores de inspeção via comunicação interna. A equipe retomará o desenvolvimento do account recovery caso o ponto de verificação do OTP atrase.

  
  

### Próximas etapas

  - \[Lucas Souza\] Perguntar Cláudio: Perguntar sobre método de transição para o agente Gemini.
  - \[Lucas Souza\] Definir Fornecedor: Publicar dúvida no canal sobre fornecedores de vistoria para Aurélio e Edu. Marcar André no tópico para acompanhamento.
  - \[Erika Miwa Takahama\] Comunicar Transição: Informar à equipe que estava olhando documentação de vistoria sobre a transição em curso.
  - \[Andre Da Silva Cardoso\] Compartilhar Link: Enviar link do Workshop Cloud Code Zero to Hero para Lucas Souza.

  
  

### Detalhes

  - **Discussão Sobre a Semana de Trabalho e Feriados**: A reunião começou com uma conversa sobre a semana de trabalho reduzida devido ao feriado, com Erika Miwa Takahama e Lucas Souza concordando sobre a eficácia de uma semana de trabalho de quatro dias. Eles mencionaram que o modelo de 4x3 era um desejo, apesar de empresas que estavam tentando implementá-lo terem aparentemente "abafado o caso". Lucas Souza brincou sobre a utilidade do Gemini, mencionando que a economia seria significativa se cancelassem a assinatura.
  - **Retorno do Andre Da Silva Cardoso e Incidente nas Férias**: Andre Da Silva Cardoso se juntou à reunião, pedindo desculpas pelo atraso devido a problemas com a autenticação de fator duplo. Ele compartilhou um relato dramático de suas férias, onde o hotel-fazenda onde estava hospedado pegou fogo no último dia, obrigando-os a acordar de madrugada e evacuar. Apesar do susto e de uma infecção no olho, Andre Da Silva Cardoso confirmou que ninguém se machucou.
  - **Atualização do Status do Projeto "After Prod" e Ativos (Assets)**: Lucas Souza atualizou Andre Da Silva Cardoso sobre o trabalho em andamento no "after prod" da esteira, que na verdade está em "prodigos" (interno) e deve ser aberto para o cliente final em breve. Eles mencionaram que a semana anterior envolveu alguns ajustes, principalmente relacionados aos ativos (assets). Foi implementado um \*fallback\* usando a V0 para a nova esteira, porque a V1 não estava encontrando veículos na pós-originação.
  - **Discovery da Vistoria e Discussão de Fornecedores**: O time está em vias de finalizar o \*discovery\* da vistoria, um tema que não estava bem definido. A discussão se aprofundou sobre a escolha dos fornecedores de vistoria, com o time utilizando dois fornecedores atuais e considerando um terceiro novo. O novo fornecedor oferece benefícios significativos, como ferramentas de captura próprias, comunicação via API e pré-análise de imagem com IA, que resolvem as limitações dos fornecedores atuais.
  - **Decisão Estratégica Sobre a Inspeção e Fornecedores**: Lucas Souza e Andre Da Silva Cardoso discutiram o dilema de implementar o novo fornecedor de vistoria imediatamente. A troca do fornecedor junto com a melhoria da arquitetura dificultaria a metrificação do ganho, não permitindo relatar o motivo exato da melhoria. Eles concordaram que a melhor prática seria prosseguir com os fornecedores atuais, cujos problemas já são conhecidos, e trazer o novo como melhoria posterior.
  - **Necessidade de Definição do Aurélio para o "Inspection"**: Foi decidido que a dúvida sobre a escolha dos fornecedores de inspeção precisava ser resolvida imediatamente com Aurélio via Slack, tagueando Edu, para evitar que Erika Miwa Takahama comece a desenhar e que o time de desenvolvimento trabalhe com base em algo não definido. Andre Da Silva Cardoso enfatizou que retrabalho é "estúpido" e citou um caso em que o Kiddo teve que refazer um trabalho inteiro por falta de definição.
  - **Plano de Trabalho Semanal e Retomada de Projetos**: Para a semana atual, o plano é focar na resolução da dúvida dos fornecedores e, se o \*end point verify\* para atualização do OTP estiver pronto (o David está verificando), puxar essa tarefa para implementação. Se o OTP não estiver pronto, a equipe retomará a implementação do \*account recovery\*, que estava perto de ser finalizada, para manter a moral da equipe e garantir atividade. Esse plano visa dar fôlego para finalizar o \*discovery\* da inspeção na semana seguinte.
  - **Visão e Acompanhamento do Roadmap e do OTP**: O esboço do \*roadmap\* para o Q2 previa trabalhar com o tema da vistoria (inspection) durante todo o mês de maio, seguido por ajustes no portal de operações e edição de dados. No entanto, a priorização em abril, que incluía o AB e a mudança do OTP, foi despriorizada ou barrada. A ordem das tarefas dependerá da confirmação de que o OTP está pronto e se a vistoria pode ser trazida na próxima semana.
  - **Utilização do Cloud e Token Management**: Andre Da Silva Cardoso expressou o desejo de utilizar o Cloud para gerenciar a equipe e acompanhar o que é discutido nas reuniões \*one-on-one\*. Erika Miwa Takahama alertou sobre o risco de esgotar os \*tokens\*, citando a experiência de Henrique. Lucas Souza compartilhou que já tem uma tarefa agendada que usa o Cloud para gerar um relatório semanal do \*squad\*, conectado ao Jira através do conector nativo da Atlassian e ao GitHub.
  - **Agendamento de Workshops e Esclarecimento de Staffing**: O grupo discutiu o agendamento de um workshop chamado "Cloud Code Zero to Hero", que Andre Da Silva Cardoso mencionou ser amanhã de tarde, embora Erika Miwa Takahama e Lucas Souza mencionaram que havia um hoje. Lucas Souza solicitou o link para participar, já que não estava incluído. Erika Miwa Takahama perguntou sobre a previsão de contratação de um novo \*staff\*, e Andre Da Silva Cardoso informou que a ideia é dividir um STF, provavelmente Marcelinho, mas a definição ainda não está completa.
  - **Discussão Sobre Participação em Reuniões e Links Úteis**: Andre Da Silva Cardoso perguntou se deveria adicionar Kid e David à reunião, e Lucas Souza sugeriu que isso fosse feito pontualmente, especialmente ao discutir caminhos de implementação para obter a visão daqueles que têm a "mão no código". Lucas Souza enviou um link no chat com o resumo executivo da semana anterior gerado pelo Cloud, que detalha o andamento no Jira e as entregas no GitHub.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=J7yDgEpSuVf6OmflGYznDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# ð Observações  

 jun. 23, 2026

## Alinhamento Novo AE \[prodtech e design\]

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjA2MjNUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### Resumo

Reunião abordou atualizações técnicas, reorganização de equipe e estratégias para mitigar gargalos críticos na implementação dos drivers.  
  
**Evolução da Hub versão 2**  
Equipe iniciou o desenvolvimento da Hub versão 2 com fluxo flexível e implementou rota de redirecionamento para contornar limitações da plataforma Meta.  
  
**Reorganização e gargalos técnicos**  
Reorganização do squad priorizou a equipe de Trust, enquanto atrasos nos drivers da Transunion impactaram o cronograma de entrega dos motores.  
  
**Estratégia de implementação técnica**  
Decisão focou em desenvolver adaptador parametrizável via sistema Crivo para reduzir dependências externas na integração de dados.

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Monitorar chamadas: Verificar as gravações das chamadas e coletar feedbacks sobre a experiência do usuário, dado que não houve acompanhamento recente.
  - \[O grupo\] Ajustar comunicação: Ajustar a comunicação para direcionar os clientes à hub após a escolha da proposta e implementar a rota de tratamento no redirecionamento.
  - \[O grupo\] Testar B2B: Realizar o teste ponto a ponto do B2B em ambiente de staging ainda esta semana.
  - \[Eduardo Maçan, Ronaldo Dias\] Revisar planilha PMO: Revisar a planilha do PMO da TIV para alinhar os status e próximos passos do projeto antes da reunião de sexta-feira.
  - \[Ronaldo Dias\] Otimizar drivers: Contatar o time de risco para discutir a viabilidade de criar um adaptador genérico ou parametrizável no Crivo, visando eliminar a dependência de 15 dias da Transunion.
  - \[Eduardo Maçan\] Ler documentação: Ler o documento preparado pelo Marcelinho sobre a implementação e refluxos no Temporal.

  
  

### Detalhes

  - **Conversa inicial e atualizações pessoais**: A reunião teve início com trocas de informações sobre saúde, incluindo comentários sobre a recuperação de gripes, sinusite e discussões sobre o processo e a disponibilidade de vacinas contra a gripe e a dengue.
  - **Monitoramento de mudanças e releases**: Ronaldo Dias informou que a equipe está adotando a prática de enviar os releases sempre que houver mudanças, permitindo um acompanhamento mais preciso de experiências e dados, além de identificar datas exatas das implementações. Foi mencionado que um cliente atingiu a etapa de política de contrato, mas foi recusado, embora o motivo exato ainda esteja sob análise.
  - **Desenvolvimento da Hub V2 e orquestração**: Ronaldo Dias detalhou o início do desenvolvimento da versão 2 da Hub, que contará com um fluxo menos linear para permitir a execução de tarefas na ordem preferencial após a chegada à Hub. Adicionalmente, será implementado um tratamento na rota de redirecionamento genérico, garantindo que usuários que já passaram pela escolha da proposta sejam direcionados adequadamente para a Hub.
  - **Desafios com o Dashboard e ambiente de staging**: Foi discutida a complexidade da página de dashboard de aquisição, que Rafaela Grochewski e Ronaldo Dias classificaram como confusa e não prioritária para alterações até o momento. Eduardo Maçan questionou sobre a possibilidade de testar esses fluxos em ambiente de staging, e Ronaldo Dias explicou que o desafio reside na montagem da massa de testes devido às especificidades de perfis de usuário e produtos como Auto Equity e Home, que alteram o comportamento da página.
  - **Limitações na plataforma Meta e estratégia de redirecionamento**: Ronaldo Dias explicou uma dificuldade técnica onde a Meta não permite o uso de variáveis dinâmicas em certos links, impactando a redireção para a Hub. Como solução, a equipe implementou uma rota de redirecionamento baseada no usuário logado e está ajustando a comunicação para contornar essa limitação e direcionar os usuários de forma mais eficiente.
  - **Reorganização do squad para Decisões Assistidas**: Ronaldo Dias comunicou que Kido e Gustavo Bertolino estão focados na tela de Decisões Assistidas para vistoria, a qual já possui um formato navegável em ambiente local. Devido a uma necessidade urgente da equipe de Trust, o squad foi reorganizado, com a alocação de Mateus Alcova para apoiar Trust, resultando em uma desaceleração na evolução da Hub, mas priorizando os objetivos gerais do projeto.
  - **Documentação de implementação e Temporal**: Marcelinho elaborou um documento detalhado sobre a implementação do Temporal, incluindo cenários de re-fluxos, o qual Eduardo Maçan ainda irá revisar, mas que servirá como base para as entregas do trimestre.
  - **Gargalos com a Transunion e drivers**: Existe um desafio crítico relacionado aos drivers da Transunion, que demandam um prazo de 15 dias para implementação, impactando o cronograma de entrega dos motores. Ronaldo Dias informou que o time solicitou urgência para tentar antecipar essa entrega para esta semana ou início da próxima, visando viabilizar os testes completos para o dia 6.
  - **Metas e preparação para o PMO**: Eduardo Maçan reforçou a necessidade de preparar o status do projeto para a reunião de sexta-feira, destacando a importância de mostrar progresso, visto que o volume de vendas alcançado (cinco vendas) ainda está abaixo da ambição da equipe. O objetivo é garantir que os fluxos de Decisões Assistidas e a escalabilidade dos produtos estejam em evidência para evitar atrasos nos próximos meses.
  - **Progresso do B2B e parceria com Serasa**: Ronaldo Dias informou que a implementação de B2B está em andamento, com testes previstos em staging para esta semana. A equipe está pivotando a estratégia de testes para incluir uma amostra da Serasa, buscando maior volumetria em comparação a parceiros menores, o que ajudará a validar a operação de forma mais robusta.
  - **Brainstorming sobre dependências técnicas**: Ronaldo Dias propôs uma discussão sobre como reduzir a dependência de 15 dias para implementações de drivers na Transunion, sugerindo a criação de uma API ou driver mais genérico. Eduardo Maçan ponderou que, embora a ideia seja válida, a solução pode residir em uma funcionalidade do próprio sistema Crivo, e sugeriu envolver o time de Risk para avaliar a viabilidade de um adaptador parametrizável que contorne o gargalo atual de governança e implementação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KPLzIKHj1AcsHbhczCFEDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
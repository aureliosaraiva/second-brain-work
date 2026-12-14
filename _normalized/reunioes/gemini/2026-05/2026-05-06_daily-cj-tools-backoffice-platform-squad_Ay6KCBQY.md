---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-05-06
datetime_madrid: "2026-05-06 16:32"
datetime_brt: "2026-05-06 11:32"
source: gemini-meet-notes
drive_id: 1SF8nZv0NBlcyclhauXfoa0Us9MK9R2-VNqkAy6KCBQY
drive_url: "https://docs.google.com/document/d/1SF8nZv0NBlcyclhauXfoa0Us9MK9R2-VNqkAy6KCBQY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-06_daily-cj-tools-backoffice-platform-squad/gemini-Ay6KCBQY.md
raw_id: reu-2026-05-06-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião abordou atualizações de PRs, ajustes de design e definições para implementação de métricas de uso.

**Status de PRs e Design**
PRs foram aprovados e o lançamento da funcionalidade está previsto para a próxima semana. Alterações de nomenclatura no portal foram integradas ao cronograma de desenvolvimento.

**Investigação de Métricas Únicas**
A equipe debateu a viabilidade de medir visualizações únicas de usuários para avaliar novas funcionalidades. Foi decidido iniciar uma investigação técnica para implementar essa coleta de dados.

**Monitoramento e Processos**
A equipe começou a utilizar o Data Dog para acompanhar acessos por URL. O monitoramento será parte integrante das entregas, visando decisões baseadas em dados.

## Detalhes

- **Ajuste de Cronograma e Notificações de Aprovação de PRs**: Andre Da Silva Cardoso abriu a reunião pedindo desculpas por ter que mover o horário, citando uma agenda lotada, e afirmou que Naionara Ramos De Maceda poderia sugerir outro horário, se o ajuste fosse inconveniente, o que foi aceito por Naionara Ramos De Maceda. Naionara Ramos De Maceda compartilhou que os PRs deles foram aprovados mais cedo, sendo que dois já foram carregados para o \*backoffice\* e estão apenas ajustando URLs erradas para que o carregamento aconteça ainda naquela tarde. Eles também mencionaram que um chamado foi aberto para obter mais permissões no site a fim de testar totalmente o restante do trabalho, e Andre Da Silva Cardoso pediu para ser avisado caso o pessoal demore, notando que a equipe tem tido uma alta concorrência de pedidos recentemente.
  - **Atualização sobre o PR do CRM Bridge e a Saga de Stage**: Naionara Ramos De Maceda mencionou estar atento a um PR da equipe AI Factory para o CRM Bridge, que precisa de atenção especial para evitar problemas com o \*backoffice\*. Eduardo Alves Leonardo informou que a "saga" de stage estava aparentemente resolvida, após as alterações sugeridas pela equipe de Foundation, e que os erros encontrados durante os testes foram corrigidos pela equipe de ML. A única pendência era a criação do projeto via \*credentials\* em PR pelo Aurélio, para que a funcionalidade pudesse ser ligada em produção, e a previsão mais conservadora para o lançamento seria no início da semana seguinte.
  - **Questões de Design e Tarefas Pendentes**: Erika Miwa Takahama perguntou sobre a mudança do nome do portal de "operação" para "operações", um pedido do Tulio Coelho Lemos Freitas, e se isso estava incluso no PR de Eduardo Alves Leonardo. Eduardo Alves Leonardo respondeu que ainda não havia subido a alteração, pois ela seria incluída no momento em que a barra fosse adicionada na \*home\*. Kauan Takeda comentou que a tarefa deles estava concluída, mas dependia das definições de APIs que Aurélio estava criando.
  - **Problema com Visualização de Task no Board**: Erika Miwa Takahama e Tulio Coelho Lemos Freitas investigaram a aparição de uma tarefa de design criada por Erika Miwa Takahama no \*board\* da reunião, que eles não esperavam. Erika Miwa Takahama mencionou que a tarefa era uma subtask em um \*board\* de design, e não sabia por que estava refletindo no \*board\* deles, e que daria uma olhada no ocorrido. Naionara Ramos De Maceda sugeriu que poderia ser um problema no Jira ou GitHub, já que ambos estavam com instabilidade no dia anterior.
  - **Discussão sobre Métricas de Visualização de LAPs**: Tulio Coelho Lemos Freitas questionou se seria possível medir o número de pessoas que acessaram o visualizador de LAPs e ter acesso a essa métrica. Andre Da Silva Cardoso e Kauan Takeda sugeriram verificar o Data Dog para a quantidade de visualizações da aplicação, embora isso forneceria apenas o total de visualizações e não um número único por usuário. Tulio Coelho Lemos Freitas argumentou que a visualização única é crucial para evitar métricas "sujas", pois um mesmo usuário pode acessar várias vezes, e essa informação é importante para um comparativo após a implementação da nova funcionalidade de "decisões assistidas".
  - **Proposta de Spike para Investigação de Métricas**: Tulio Coelho Lemos Freitas propôs a criação de uma \*spike\* de tarefa para investigar a possibilidade de implementar a análise de visualização única, destacando que essa métrica seria relevante para começar a medir e levar informações aos \*stakeholders\*. Andre Da Silva Cardoso afirmou que a quantidade de cliques pode ser feita via \*heatmap\* no Data Dog, mas a visualização individual por usuário é mais complexa e exigiria salvar a informação em outro lugar, como o Mix Panel, através do Segment. Erika Miwa Takahama confirmou que precisaria enviar os eventos para o Segment, mas notou que o processo é complexo, especialmente por se tratar de um portal interno.
  - **Requisitos Técnicos para Visualização Única e Padronização**: Kauan Takeda pontuou que a granularidade e o tempo de retenção dos dados (semanas, meses, um ano) são fatores que alteram a forma de implementação da coleta de métricas. Eles também mencionaram que o Data Dog teria uma limitação de retenção de dados, mas que existe uma biblioteca Event Track na Creditas, criada para padronizar nomes de eventos e cliques, o que poderia facilitar a conexão com o Segment. Andre Da Silva Cardoso acrescentou que há uma etapa burocrática envolvendo o time de dados (mencionando Edamares) que precisa criar o projeto para definir onde os dados serão enviados.
  - **Medição de Cliques em Módulos e a Importância dos Dados**: Andre Da Silva Cardoso confirmou que é possível obter os dados de quantos cliques ocorreram em cada módulo dentro do portal de operações usando o Data Dog e puxando por URL. Tulio Coelho Lemos Freitas ressaltou a importância dessa métrica, especialmente para acompanhar a migração de MDOs e para as novas soluções, como o visualizador de LAPs e o futuro tarefador. A equipe concordou que os dados devem ser parte integrante da entrega, e não apenas um adicional, para determinar os próximos passos do produto e da engenharia.
  - **Aumento do Tempo de Release Devido à Documentação e Métricas**: Andre Da Silva Cardoso compartilhou uma experiência do México onde três pontos importantes foram resolvidos, incluindo a criação de um \*release tracker\* para documentar lançamentos, testes, URLs de \*staging\* e métricas quando aplicáveis. Andre Da Silva Cardoso alertou que a inclusão de métricas e documentação aumenta o tempo de \*release\*. Tulio Coelho Lemos Freitas reconheceu que a complexidade e o tempo aumentam, mas considerou que isso faz parte do processo que precisa ser implementado.
  - **Acesso Inicial às URLs Acessadas no Data Dog**: Naionara Ramos De Maceda enviou um link do Data Dog, onde já era possível visualizar as URLs acessadas, permitindo que a equipe iniciasse o acompanhamento .

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NoaUuUEd3ebh5X0ent0vDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

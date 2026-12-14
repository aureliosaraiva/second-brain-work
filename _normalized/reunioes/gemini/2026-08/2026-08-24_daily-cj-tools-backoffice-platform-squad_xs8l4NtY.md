---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-08-24
datetime_madrid: "2026-08-24 17:16"
datetime_brt: "2026-08-24 12:16"
source: gemini-meet-notes
drive_id: 1cN7IWbOpRWb9kKwv64eLRB8xqhDthxrkVjtxs8l4NtY
drive_url: "https://docs.google.com/document/d/1cN7IWbOpRWb9kKwv64eLRB8xqhDthxrkVjtxs8l4NtY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Gabriela Marques, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-24_daily-cj-tools-backoffice-platform-squad/gemini-xs8l4NtY.md
raw_id: reu-2026-08-24-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião alinhou atualizações técnicas, debatendo prioridades de design para viabilizar fluxos operacionais de back-office.

**Atualizações técnicas e validações**
2 rotinas foram validadas e ajustes de interface na aba de tarefas concluídos. Identificou-se lentidão na busca por placas, exigindo análise da indexação do banco de dados.

**Debate de design comercial**
Propostas para simplificar a interface e exibir etapas de leads foram discutidas para melhorar a usabilidade. O time avaliou os desafios arquiteturais ao tentar centralizar ações em sistemas baseados em tarefas.

**Priorização estratégica do back-office**
Foi decidido suspender a criação de uma nova tela comercial para priorizar a viabilização das funções do back-office. O foco da equipe será a migração de fluxos para o sistema atual.

## Detalhes

- **Abertura e conversas informais**: A reunião iniciou com uma breve interação entre Ronaldo Dias, Naionara Ramos De Maceda, Tatiana Nogueira, Kauan Takeda e Renan Santos, abordando temas triviais como dietas e rotinas diárias antes de começarem as atualizações de trabalho.
  - **Atualizações de validação de rotinas**: Naionara Ramos De Maceda relatou que duas rotinas estão em fase de validação. Uma delas foi enviada para o ambiente de produção e aguarda o processamento noturno, enquanto a outra foi objeto de correção de um problema identificado na ferramenta, resolvido via Zorro. Naionara também criou uma estratégia de contingência para falhas em fins de semana, mantendo-a em espera.
  - **Ajustes de interface e busca por placa**: Kauan Takeda informou a conclusão de ajustes de tradução e a adição de segundos nas marcações de tempo na aba de tarefas, visando auxiliar na identificação de fluxos de documentos. Kauan destacou um problema de lentidão na busca por placas de veículos no ambiente de produção, suspeitando de uma falha na indexação do banco de dados, dado que o recurso funciona corretamente no ambiente de teste.
  - **Coordenação com a equipe de orquestração**: Renan Santos sugeriu que o problema de desempenho na busca por placas seja compartilhado no canal da equipe de orquestração. Ronaldo Dias recomendou o uso do Datadog para analisar o perfil de execução das consultas e verificar o uso de índices. O grupo enfatizou a importância de garantir que a equipe de orquestração assuma a responsabilidade pela verificação de índices, reduzindo a dependência de membros específicos, como o Edu.
  - **Organização do quadro de tarefas**: Renan Santos iniciou um processo de limpeza no quadro de gestão, removendo filtros desnecessários e esclarecendo a distinção entre iniciativas (identificadas visualmente como itens verdes) e tarefas acionáveis. Erika Miwa Takahama observou que algumas tarefas de design apareciam indevidamente no quadro devido a um erro anterior e comprometeu-se a removê-las.
  - **Definição da caracterização comercial**: Erika Miwa Takahama trouxe para discussão a funcionalidade de "próximo contato", usada no sistema atual, onde consultores definem datas e horários para acompanhamento. O grupo debateu se é necessário replicar essa lógica no novo sistema, considerando que os fluxos de trabalho permitem o atendimento de múltiplos leads simultaneamente, diferenciando-se do modelo atual de "um por vez".
  - **Exibição de status e etapas**: A equipe discutiu como exibir o status e as etapas dos leads na interface. O consenso foi de que é possível adaptar componentes existentes, como os do visualizador de propostas, para mostrar a etapa atual (por exemplo, biometria) de forma limpa, garantindo que a informação seja relevante para o consultor.
  - **Identificação e visualização de refluxo**: O time avaliou formas de identificar e rotular casos de "refluxo" no sistema. Como não existe uma categoria explícita de refluxo, Ronaldo Dias sugeriu que o sistema deduza essa condição através das etapas pendentes e que a informação seja visualizada adicionando um sufixo ou marcação ao status atual, evitando a criação de colunas ou campos adicionais desnecessários.
  - **Proposta de design e usabilidade**: Erika Miwa Takahama apresentou uma proposta de design que simplifica a interface, movendo ações para um formato baseado em tarefas, em vez de menus suspensos (dropdowns) complexos. Houve preocupação do grupo sobre a dificuldade de inferir automaticamente quando uma tarefa é considerada "concluída" pelo consultor, especialmente quando múltiplas ações são necessárias antes da finalização.
  - **Centralização de ações versus descentralização**: A equipe debateu a experiência do usuário ao centralizar ações em um único local versus distribuir as funções nas abas correspondentes (como documentos ou dados). Erika Miwa Takahama expressou preocupação com a duplicação de informações e a descentralização, enquanto Renan Santos destacou o desafio arquitetural de forçar uma abordagem de "tarefas" em um sistema que lida com dados variados.
  - **Arquitetura e edição de dados**: Discutiu-se como o sistema lidará com campos editáveis no futuro. Renan Santos observou que a arquitetura atual é centrada em tarefas, o que complica a edição de dados que não pertencem estritamente a um fluxo de tarefa de usuário. O grupo concordou que, embora o modelo atual atenda ao "caminho feliz", cenários de exceção, como edições de dados em casos de refluxo, exigirão um planejamento mais robusto.
  - **Próximos passos para o design**: Erika Miwa Takahama comprometeu-se a desenvolver duas propostas de design distintas para solucionar os problemas de usabilidade e centralização discutidos. A equipe decidiu envolver Aurélio na próxima reunião para validar as decisões arquiteturais e de fluxo.
  - **Alinhamento e cronograma**: O grupo definiu que utilizará o horário de refinamento no dia seguinte para validar as propostas de design com a participação de Aurélio. Renan Santos mencionou a possibilidade de cancelar outras reuniões de refinamento se o consenso for atingido rapidamente.
  - **Migração para o Backoffice (Green Care)**: Renan Santos reforçou o plano de migrar os fluxos restantes para o Backoffice e desativar sistemas antigos. Naionara Ramos De Maceda pontuou que o sucesso dessa transição depende de testes rigorosos pelos usuários. Estabeleceu-se uma meta para concluir essa transição até a primeira semana de agosto.
  - **Visibilidade de histórico e tarefas do cliente**: Na parte final, o grupo discutiu a necessidade de melhorar a clareza da aba de histórico, permitindo diferenciar entre atualizações feitas pelo cliente e ações realizadas pelo time de backoffice. Foi sugerido que filtros ou rotulagem na exibição do histórico poderiam resolver a confusão visual para a equipe comercial.
  - **Interface e Fluxo de Trabalho Comercial**: Renan Santos e Erika Miwa Takahama discutiram a implementação de uma nova tela ou aba para o atendimento comercial. Renan Santos sugeriu focar nos entregáveis iniciais já definidos em vez de criar algo novo agora, argumentando que a notificação via Slack poderia ser suficiente para identificar o status do cliente. Kauan Takeda questionou como a equipe comercial identificaria o status sem a carteirização, sugerindo que o histórico atual poderia ser insuficiente. Renan Santos esclareceu que, atualmente, o atendimento comercial completo ainda não é possível, pois a equipe não possui a visão de onde o cliente parou no processo. A decisão foi suspender temporariamente a criação da nova tela e aguardar uma confirmação de Tati sobre a necessidade real da funcionalidade, priorizando o uso do histórico existente.
  - **Priorização do Back-office versus Carterização**: Erika Miwa Takahama sugeriu adiantar a parte da carteirização com o sistema Zorro para evitar retrabalho futuro. Renan Santos explicou que a prioridade definida por Ronaldo e Tati é capacitar o comercial para atuar no back-office, e não a carteirização neste momento. Renan Santos destacou que, embora a carteirização seja importante, a equipe não possui o escopo definido e desfocar o trabalho agora prejudicaria o desenvolvimento das funcionalidades necessárias para o comercial. A equipe concordou em focar primeiro na viabilização das funções do back-office, deixando a carteirização para uma fase posterior, a menos que seja possível realizar as tarefas em paralelo, o que ainda é um desafio devido à falta de recursos.
  - **Desafios na Execução de Projetos Paralelos**: Kauan Takeda compartilhou experiências de projetos anteriores, como o de formalização, onde o desenvolvimento interno foi rápido, mas o progresso foi limitado pela dependência de feedback externo, que ocorria de forma intermitente. Renan Santos reconheceu a dificuldade da equipe em lidar com dois escopos simultâneos, observando que Erika Miwa Takahama já estava atuando em múltiplas frentes. Foi discutido que, embora o trabalho paralelo seja o ideal, a capacidade da equipe e a falta de escopo definido para a carteirização dificultam essa abordagem no momento.
  - **Escopo e Definições para a Carterização**: Renan Santos detalhou os requisitos necessários para avançar com a carteirização, destacando a necessidade de definir quais dados serão enviados para o sistema Zorro, como serão priorizados e quais serão as filas de atendimento para o comercial. Renan Santos reiterou que a tela de interface é responsabilidade da equipe interna e deve ser adaptada após a definição dos parâmetros para o Zorro. O consenso foi que, uma vez definidas as filas e as regras de priorização, seria possível seguir com o desenvolvimento dessas partes, mantendo a interface para uma etapa posterior.
  - **Gestão de Canais de Comunicação e Documentação**: A equipe discutiu a organização dos canais de comunicação para tratar da carteirização comercial, notando a existência de diversos canais para diferentes operações como crédito e formalização. Houve incerteza sobre qual canal seria o correto para a carteirização comercial, com menções a conversas anteriores conduzidas por Túlio e Aurelio. Naionara Ramos De Maceda relembrou um processo anterior de documentação de priorização de tarefas de crédito e formalização, que serviu como base de aprendizado. Renan Santos decidiu contatar André e Ana para verificar os canais corretos e as definições de priorização, utilizando a documentação de formalização existente como modelo para o escopo comercial.
  - **Planejamento Semanal e Encerramento**: Renan Santos mencionou que Tati enviou a "planning da semana" no canal CJ Tools, listando as atividades em andamento: a "Visão TL", o "Buscador de placa" e o desenvolvimento inicial das fichas comerciais. Com as responsabilidades alinhadas e a estratégia de comunicação definida, a reunião foi encerrada.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Sr7YpjIG7EE6nyCrtICnDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

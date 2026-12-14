---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-11
datetime_madrid: "2026-03-11 15:13"
datetime_brt: "2026-03-11 11:13"
source: gemini-meet-notes
drive_id: 1BoTHWNaY6ZaW3h7oOKv2Bl3WFHp6pJ0jEr2Z3k5iM_s
drive_url: "https://docs.google.com/document/d/1BoTHWNaY6ZaW3h7oOKv2Bl3WFHp6pJ0jEr2Z3k5iM_s/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda]
absent: [Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-11_daily-cj-tools-backoffice-platform-squad/gemini-Z3k5iM_s.md
raw_id: reu-2026-03-11-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O encontro definiu prioridades com foco em migrações de MDA e implementação de "bread crumb", esclarecendo responsabilidades e o foco organizacional no KTLO.

**Definição de Responsabilidades e Entregas**
Reunião inicial com CL para definir orientações e esclarecer responsabilidades foi concluída. As entregas prioritárias para o Q1 incluem a finalização das migrações de MDA e o desenvolvimento de um visualizador simples de dados da Lapa.

**Atualização de Progresso Técnico**
A implementação do 'bread crumb' foi para produção com a integração do código concluída, adicionando uma funcionalidade para retorno à tela de busca. A migração MDA foca na tarefa "auto act", corrigindo rotas em HTMLs devido a formatos de URL inconsistentes.

**Foco Organizacional e JIRA**
O foco da organização nos primeiros meses é o KTLO, abrangendo Repair e User Support. Foi solicitado que a equipe tente criar cards no JIRA para itens como alterações em "readme", que se enquadraria em "Repair".

## Detalhes

- **Definição de Próximos Passos e Responsabilidades**: Andre Da Silva Cardoso comunicou que houve uma reunião com a equipe de CL para definir as orientações e esclarecer as responsabilidades, eliminando dúvidas sobre quem faz o quê. O objetivo imediato é concluir as migrações de MDA (que Naionara Ramos De Maceda está executando) e o 'bread crumb' (que Eduardo Alves Leonardo está fazendo com o apoio de Kauan Takeda). As próximas entregas para o Q1 incluem a 'po de A', descrita como o mais simples possível, e um possível visualizador 'read only' de dados da Lapa, que deve ser simplório e sem estresse.
  - **Visão de Entregas e Esclarecimento de Dúvidas**: As entregas do Q1 estão definidas, e as do Q2 são consideradas mais complexas em termos de prioridade, mas também já possuem uma visão definida. Andre Da Silva Cardoso afirmou que as dúvidas iniciais sobre capacidade e responsabilidades já estão mais bem definidas, e a equipe deve estar mais tranquila em relação a isso. Eles têm uma reunião mais séria marcada para a manhã seguinte, na qual Túlio (e não Andre Da Silva Cardoso) participará e trará informações sobre os próximos passos e definições de responsabilidade.
  - **Atualização do Progresso da Migração MDA**: Naionara Ramos De Maceda informou que focou na tarefa 'auto act' primeiro, pois ela já estava em andamento, e que existem APIs que não estão sendo lidas devido ao formato de URL com o backoffice que não segue o padrão. Ela também está trabalhando na correção das rotas nos HTMLs que não estavam sendo lidas pelo formato de barra MDO, sendo um trabalho detalhado que exige testes contínuos para verificar o que ainda está fora de ordem.
  - **Conclusão da Implementação do Bread Crumb**: Eduardo Alves Leonardo reportou que a implementação do 'bread crumb' foi para o 'stage' e produção, e que ele integrou o código na manhã. Com o apoio de C, ele simplificou a implementação e adicionou um comportamento que não estava na tela base de clientes, permitindo que os usuários voltem para a tela de busca após clicarem nos dados de um cliente. Andre Da Silva Cardoso considerou a conclusão da implementação excelente e sugeriu que a equipe comece a pensar na 'po de A', possibly com um refinamento simples.
  - **Discussão sobre Criação de Cards no JIRA**: Kauan Takeda perguntou se a equipe tem autonomia para subir 'pull requests' (PR) e criar cards no JIRA para itens como alterações em 'readme'. Andre Da Silva Cardoso solicitou que eles tentem criar os cards e, se não conseguirem, avisem para que a permissão seja concedida ou para que ele crie o card nesse meio tempo. Andre Da Silva Cardoso mencionou que os cards devem ser vinculados à iniciativa correta do JIRA, que atualmente é focada em KTLO (Repair e User Support).
  - **Contextualização do Foco da Creditas (KTLO)**: Andre Da Silva Cardoso compartilhou a visão de foco da Creditas para os primeiros meses, que é o KTLO (Keep the Lights On), composto por OPEX, Repair, e User Support. 'Repair' envolve a correção de problemas e pequenos ajustes, enquanto 'User Support' cobre a ajuda a pessoas como a equipe de operação e formalização que solicitam assistência, tarefa que Naionara Ramos De Maceda realiza frequentemente.
  - **Organização das Tarefas no JIRA (Repair vs. Capex)**: Andre Da Silva Cardoso explicou que a mudança no 'readme' mencionada por Kauan Takeda se encaixaria em 'Repair', pois não foi solicitada por um usuário. O trabalho de evolução se encaixaria em 'Capex', que ainda não foi implementado no JIRA, mas o 'Repair' será criado como uma iniciativa para a equipe se organizar melhor no sistema.
  - **Comunicação sobre Reuniões Recorrentes**: Andre Da Silva Cardoso comunicou que marcou reuniões individuais recorrentes ('one on ones') em suas agendas, mas que eles não precisam participar esta semana. Ele instruiu a ignorar os horários por enquanto e confirmou que as reuniões foram agendadas para o futuro com base na agenda, mas se o horário não funcionar para qualquer pessoa (por exemplo, se colidir com horários de estudo ou foco), eles podem conversar e reagendar.

## Próximos passos

- Andre Da Silva Cardoso criará uma iniciativa de 'repair' no Gira para o grupo se organizar.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ToFOdMaclVpHff43MnEJDxIXOAIIigIgABgFCA&detailid=standa

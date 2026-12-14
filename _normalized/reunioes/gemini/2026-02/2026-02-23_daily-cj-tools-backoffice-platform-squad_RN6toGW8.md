---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-02-23
datetime_madrid: "2026-02-23 15:18"
datetime_brt: "2026-02-23 11:18"
source: gemini-meet-notes
drive_id: 1G1GlL1bFCyHFMkIKRNOguDK7lXkNTSrGHaIRN6toGW8
drive_url: "https://docs.google.com/document/d/1G1GlL1bFCyHFMkIKRNOguDK7lXkNTSrGHaIRN6toGW8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas]
absent: [Andre Da Silva Cardoso, Gabriel Mocelin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-23_daily-cj-tools-backoffice-platform-squad/gemini-RN6toGW8.md
raw_id: reu-2026-02-23-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Erika Miwa Takahama confirmou o status da apresentação das telas e a definição das tarefas de desenvolvimento do menu e *header*, incluindo uma *spike* de IA, enquanto Eduardo Alves Leonardo iniciou o domínio lateral e Mariana Munari Sampaio começou o desenvolvimento do *header*, utilizando Mateus como recurso principal, conforme incentivado por Tulio Coelho Lemos Freitas. Naionara Ramos De Maceda detalhou o *status* da migração dos *proxies* MDOs, focando em *servicing* e alinhando com Erika Miwa Takahama e Tulio Coelho Lemos Freitas a necessidade de mapear as aplicações impactadas pela desativação de rotas antigas e implementar redirecionamentos. O roteiro de migração foi ajustado para focar no *discovery* de *servicing* e, em seguida, em *home equity* e *green care*, visando cumprir as três entregas do trimestre, e Tulio Coelho Lemos Freitas planeja obter clareza sobre o roteiro estratégico de médio e longo prazo em uma reunião futura com Gabi.

## Detalhes

- **Discussão da Retomada dos Trabalhos e Status das Telas**: A reunião começou com uma breve checagem de presença e um status da reunião anterior, onde Erika Miwa Takahama havia apresentado os detalhes das telas. Erika confirmou que a apresentação ocorreu e que as tarefas para iniciar o desenvolvimento já estavam definidas, começando com o menu e o *header*, com uma *spike* prevista para o trabalho com IA. Eduardo Alves Leonardo informou que começou a trabalhar na tarefa do domínio lateral, embora ainda estivesse em um estágio bem inicial, já que a semana anterior havia sido dedicada a finalizar pendências relacionadas à *home*.
  - **Atualização sobre o Desenvolvimento do** ***Header*** **e Uso de Recursos**: Mariana Munari Sampaio compartilhou que havia conversado com Mateus na sexta-feira para tirar dúvidas e que já iniciou o desenvolvimento do *header*. Eles mencionaram que o processo está gerando algumas dúvidas devido à biblioteca (LIB) do Material, mas esperam que avance bem, e elas continuarão conversando com Mateus. Tulio Coelho Lemos Freitas incentivou a equipe, incluindo Eduardo Alves Leonardo no desenvolvimento do menu, a utilizar Mateus como recurso principal, devido ao seu vasto conhecimento, e a levantar as mãos em caso de dúvidas.
  - **Status da Migração de MDOs e Próximos Passos**: Naionara Ramos De Maceda forneceu um *status* detalhado sobre a migração dos *proxies* MDOs (Auto Equity, Home Equity, Servicing, Green Care). Naionara Ramos De Maceda está focada na migração de *servicing*, cujo *discovery* foi testado com sucesso em *staging*, mas ainda faltam resolver problemas de permissões (*bypass*) e dois botões que apresentaram *timeout*. A previsão é que o *discovery* de *servicing* termine em breve, permitindo o início da migração do CBM e, posteriormente, a migração para *home equity*, que é mais simples devido à lógica parcialmente pronta.
  - **Questões Pendentes na Migração e Impacto nos Atalhos**: Tulio Coelho Lemos Freitas e Naionara Ramos De Maceda discutiram a tarefa de *auto equity*, que está migrada, mas precisa de alinhamento com a equipe para garantir que todos estejam usando o *backoffice* antes de derrubar a rota antiga. Erika Miwa Takahama levantou a preocupação de que a derrubada das rotas MDO quebraria atalhos existentes em outros sistemas. Naionara Ramos De Maceda confirmou que os atalhos teriam que ser desativados e que seria implementado um redirecionamento para o *backoffice* no MDO. A equipe concordou que precisariam mapear todas as aplicações que usam esses atalhos para evitar prejuízos, embora a rota específica de *servicing* não estivesse mapeada em outras aplicações, até onde sabiam.
  - **Priorização do Roteiro de Migração e Entregas do Trimestre**: O roteiro de migração foi ajustado para focar na finalização do *discovery* e, em seguida, na migração de *servicing*, seguida por *home equity*, e, por último, o *green care*, que exigirá um *discovery* próprio. Tulio Coelho Lemos Freitas enfatizou a importância de manter o foco nessas migrações e nas tarefas de tela de *home*, bem como na evolução da *spike* de IA, para cumprir as três entregas principais do trimestre. O gerente demonstrou confiança no sucesso das entregas, apesar das mudanças no time, como a chegada de Eduardo Alves Leonardo e Mariana Munari Sampaio, e o foco total de Erika Miwa Takahama.
  - **Alinhamento Estratégico e Roteiro de Médio/Longo Prazo**: Tulio Coelho Lemos Freitas mencionou que teria uma reunião com Gabi (GPM ou RH) para discutir o andamento do trimestre, as entregas passadas e o futuro estratégico do Portal de Operações, especialmente em vista de outras ferramentas das BUAs migrando para lá. O objetivo é obter clareza sobre o roteiro de médio e longo prazo, uma vez que o curto prazo já está definido. A equipe não deve esperar uma interação rápida, pois Gabi também está em transição de contexto, mas este item permanecerá no *backlog* para trazer mais clareza sobre a direção estratégica do CJ Tools.
  - **Encerramento e Incentivo à Colaboração**: Tulio Coelho Lemos Freitas encerrou a reunião incentivando Eduardo Alves Leonardo, Mariana Munari Sampaio e os demais membros a aproveitarem ao máximo o conhecimento de Mateus, Mocelin (após as férias), e André, além da própria Naionara Ramos De Maceda, para acelerar a curva de aprendizado no novo time de CJ Tools. Ele reforçou a importância de comunicar prontamente quaisquer problemas ou a necessidade de ajuda para garantir resultados contínuos e o sucesso da equipe .

## Próximos passos

- Erika Miwa Takahama irá validar se a autofim usa algum tipo de atalho para o servicing.
  - Tulio Coelho Lemos Freitas irá colocar a lógica de migração dos MDOs em uma timeline para garantir que o roadmap seja cumprido.
  - Tulio Coelho Lemos Freitas irá conversar com Gabi para pedir ajuda estratégica sobre o portal de operações e o escopo do CJ Tools.
  - Tulio Coelho Lemos Freitas irá compartilhar atualizações e mais clareza de roadmap de médio e longo prazo com o grupo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XDcxE1y6geMH2Bu9KrPxDxIXOAIIigIgABgFCA&detailid=standa

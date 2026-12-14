---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-08
datetime_madrid: "2026-04-08 16:22"
datetime_brt: "2026-04-08 11:22"
source: gemini-meet-notes
drive_id: 1yTHP4CQGbJbv9djWm0sAu2KCd3xJ83JTjpCv9GU2XIg
drive_url: "https://docs.google.com/document/d/1yTHP4CQGbJbv9djWm0sAu2KCd3xJ83JTjpCv9GU2XIg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Aurelio Saraiva]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-08_daily-cj-tools-backoffice-platform-squad/gemini-v9GU2XIg.md
raw_id: reu-2026-04-08-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de tecnologia abordou a evolução de cargos, a importância da adaptabilidade profissional e o progresso em diversas implementações.

**Evolução de Cargos em Tecnologia**
Discutiu-se que cargos tradicionais como DBA evoluíram para Data Engineer, e o papel de PO está sendo substituído por PM. Essa mudança reforça a necessidade de profissionais generalistas e adaptáveis no setor de tecnologia.

**Progresso de Aplicações e PRs**
Um Pull Request de backoffice foi quebrado em aplicações menores, com a aplicação tarefitas sendo unida para monitoramento em produção. O Lang Field foi rodado localmente e está sendo movido para o ambiente de stage para validação.

**Descoberta do Projeto Tarefador**
A próxima entrega principal será o 'tarefador', focado na automação de tarefas manuais de aprovação de crédito para consultores. A equipe decidiu realizar um discovery detalhado, focado na arquitetura de carteirização, para evitar problemas de desenvolvimento futuros.

## Detalhes

- **Evolução de Carreiras em Tecnologia**: Andre Da Silva Cardoso e Naionara Ramos De Maceda discutiram como certas funções tradicionais em tecnologia, como DBA (Database Administrator), evoluíram para papéis como \*Data Engineer\* ou \*Big Data\*, indicando que ser um DBA "hoje em dia não faz muito sentido". Houve uma observação de que o papel de PO (Product Owner) está sendo substituído por PM (Product Manager), e as estruturas de equipe Scrum Master e PO separadas estão se tornando menos comuns. Tulio Coelho Lemos Freitas notou que essa mudança também afetou a Engenharia, com o surgimento de novas funções como \*Business Owner\* (BIO) e a criação de mais níveis hierárquicos seniores (como \*Head\* ou \*Distinguished\*).
  - **Necessidade de Adaptação e Generalismo**: Andre Da Silva Cardoso enfatizou que a mudança no fluxo de trabalho (\*workflow\*) e nas necessidades organizacionais é a causa da evolução dos papéis, citando o exemplo de coordenadores que se tornaram microgerentes. Eles destacaram a importância da adaptabilidade e sugeriram que ser um profissional generalista é a abordagem mais vantajosa na área de tecnologia. Andre Da Silva Cardoso então pediu desculpas por falar muito, indicando que a reunião deveria passar para a revisão do Jira.
  - **Revisão de PRs e Aplicações (Backoffice)**: Naionara Ramos De Maceda relatou que, a sugestão de Aurélio, eles quebraram um \*Pull Request\* (PR) do \*backoffice\* em diferentes aplicações. O trabalho progrediu com a separação da aplicação \*tarefitas\*, que está sendo unida (\*merged\*) agora, e se não houver problemas em produção, eles planejam subir as outras aplicações, incluindo o MDO, ao longo do dia.
  - **Progresso da Implementação do Lang Field**: Eduardo Alves Leonardo informou que conseguiu rodar o \*Lang Field\* localmente e abrirá um PR para subir o projeto para o ambiente de \*stage\*. Após a validação em \*stage\*, será necessário solicitar à \*Foundation\* a criação do ambiente de produção, pois eles estão controlando a criação de novos agentes, mas o agente funcionou corretamente, inclusive buscando informações no Confluence.
  - **Próximos Passos para o Lang Field e Finalização de Tarefas**: Tulio Coelho Lemos Freitas perguntou a Eduardo Alves Leonardo se o teste demonstrado no chat estava em \*stage\*, e Eduardo Alves Leonardo esclareceu que era um teste local, e que estava subindo para \*stage\* no momento. Eduardo Alves Leonardo também mencionou que está finalizando a refatoração de alguns arquivos no projeto, especialmente a parte de esquema, antes de abrir um PR.
  - **Status das Tarefas de Histórico e DFP**: Kauan Takeda informou que está finalizando a tarefa de histórico, restando apenas a parte do DFP. Naionara Ramos De Maceda conseguiu destravar a tarefa DFP e está desenvolvendo, mas precisa aprender como realizar testes localmente para essa parte.
  - **Discussão e Descoberta do "Tarefador"**: Tulio Coelho Lemos Freitas mencionou que eles tiveram uma discussão sobre o "tarefador", um projeto que provavelmente será a próxima entrega da equipe após as tarefas atuais. Eles explicaram que o "tarefador" visa automatizar tarefas manuais existentes no fluxo de aprovação de crédito, como validação de renda ou documentos, criando uma interface simples onde consultores podem revisar e aprovar tarefas sequencialmente.
  - **Desafios Arquiteturais do Tarefador**: Andre Da Silva Cardoso apontou que o maior desafio é a arquitetura de "carteirização", onde uma tarefa precisa sair da lista quando um usuário clica nela. Eles planejam conduzir um \*discovery\* inteligente, analisando as soluções existentes (como as usadas em \*Auto Equity\* e \*Home\*) e tirando todas as dúvidas antes de iniciar o desenvolvimento, evitando problemas como os enfrentados no Q1. Andre Da Silva Cardoso também sugeriu que, devido à similaridade, faz sentido conversar com a equipe de \*Home\* para adaptar a ideia para \*Auto Equity\*.
  - **Reorganização de Reuniões One-on-One**: Andre Da Silva Cardoso comunicou que os \*one-on-ones\* (individuais) programados para a tarde seriam adiados para o dia seguinte, pois eles precisariam levar o cachorro para remover os pontos de uma cirurgia. Eles garantiram que, embora não estivessem no computador, estariam disponíveis no Slack para responder a quaisquer mensagens.

## Próximos passos

- \[Naionara Ramos De Maceda\] Encerrar Tarefa: Afastar tarefa Tarefitas se não houver problemas em produção.
  - \[Eduardo Alves Leonardo\] Abrir PR: Abrir Pull Request para subir o Lang Feld para o ambiente de Stage.
  - \[Eduardo Alves Leonardo\] Solicitar Ambiente: Pedir ao pessoal da Fudation para criar o ambiente de produção.
  - \[Eduardo Alves Leonardo\] Criar Tarefa: Criar nova tarefa para o item Lang Feld já resolvido.
  - \[Eduardo Alves Leonardo\] Refatorar Esquema: Reorganizar e fatorar arquivos de esquema, depois abrir o Pull Request.
  - \[Naionara Ramos De Maceda\] Teste Local: Perguntar à equipe como testar o DFP localmente.
  - \[Andre Da Silva Cardoso\] Definir Escopo: Trazer informações definidas sobre o Tarefador na próxima semana para iniciar as discussões.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9HkaCSpQgiwKtIgqPAzDDxIPOAIIigIgABgFCA&detailid=standa

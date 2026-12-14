---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-20
datetime_madrid: "2026-03-20 15:20"
datetime_brt: "2026-03-20 11:20"
source: gemini-meet-notes
drive_id: 1hi3Afu7vtyOWLiXkYNlTEm_GWRiqGbGnPN__5d1tu9M
drive_url: "https://docs.google.com/document/d/1hi3Afu7vtyOWLiXkYNlTEm_GWRiqGbGnPN__5d1tu9M/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Eduardo Alves Leonardo, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Aurelio Saraiva, Erika Miwa Takahama]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-20_daily-cj-tools-backoffice-platform-squad/gemini-_5d1tu9M.md
raw_id: reu-2026-03-20-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão dos projetos MDO e status de implantação, com foco na priorização e escopo do visualizador LAP para entrega em 6 de abril.

**Status MDO e Estratégia Deploy**
O projeto 'Carteritas' MDO foi finalizado no backoffice, e a equipe de desenvolvimento decidiu adiar o deploy dos 4 projetos MDO combinados para a segunda semana de abril para evitar sobrecarregar a equipe de Home Equity. Após a conclusão dos projetos MDO, será iniciado o discovery do projeto "Greencare" para fechar o ciclo.

**Status de Integrações e Chat**
A página de chat foi enviada para produção, mas está mockada; o próximo passo é conectar ao BFF via endpoints definidos. A integração do Leng Flow com Confluence e API 15 está sendo finalizada, o que deve simplificar a conexão e evitar desenvolvimento interno.

**Escopo e Priorização do LAP**
O visualizador de LAP foi priorizado em detrimento da nova tela inicial e dos cards; a data limite para entrega de partes do visualizador é 6 de abril. Foi decidido que a entrega inicial incluirá Busca de LAP por CPF, Resumo Superior e Detalhes da Proposta.

## Detalhes

- **Discussão sobre a Reunião de "Introdução para Leigos: Portal de Operações"**: Andre Da Silva Cardoso adicionou Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas, Kauan Takeda e Eduardo Alves Leonardo a uma conversa mais tarde com Natália Lopes, que estava buscando entender o que é o portal de operações, sua estrutura e acessos. O propósito é que Naionara Ramos De Maceda apoie e responda às perguntas sobre o lado técnico, enquanto Tulio Coelho Lemos Freitas entende a parte do produto, e Andre Da Silva Cardoso responderá pelo lado objetivo. A inclusão de Kauan Takeda e Eduardo Alves Leonardo visa a que eles também aprendam, especialmente sobre a parte de \*back-end\* e MDOs, já que estavam em um processo de \*onboarding\* nessa área.
  - **Atualização do Status do Projeto "Carteritas" (MDO)**: Naionara Ramos De Maceda informou que fez o projeto "Carteritas" funcionar no \*backoffice\*, com a mesma funcionalidade do MDO. Eles estão em processo de limpeza de código, mas o projeto funcionou, e a intenção é passar para o projeto "Tarefitas" em seguida. A equipe concordou em não realizar \*deploy\* na última semana do mês, seguindo a preferência do pessoal de \*Home Equity\*, e os \*deploys\* seriam agendados para a segunda semana de abril.
  - **\*\*Estratégia de \*Deploy\* do MDO\*\***: Naionara Ramos De Maceda propôs que, como haverá quatro projetos MDO e quatro \*pull requests\* (PRs), eles fiquem em \*hold\* até que todos estejam prontos para serem enviados juntos para aprovação, a fim de evitar sobrecarregar o pessoal de \*Home Equity\*. Isso se alinha ao fato de que os \*deploys\* não ocorreriam na última semana do mês, e a equipe de desenvolvimento não vê problemas em adiar o \*deploy\* dos projetos para abril, já que não é uma entrega de extrema urgência. Naionara Ramos De Maceda mencionou que, se terminarem, começará o \*discovery\* do projeto "Greencare" e então o ciclo de MDO será encerrado.
  - **Progresso da Página de Chat e Integração BFF**: Kauan Takeda informou que enviou a página de \*chat\* para produção, mas ela ainda está \*mockada\*. O próximo passo é começar a conexão com o BFF, usando os \*endpoints\* definidos previamente.
  - **\*\*Setup para \*Leng Flow\* e Integração com \*Confluence\*\*\***: Eduardo Alves Leonardo está finalizando o \*setup\* para rodar o \*Leng Flow\* e fechar a primeira parte do estudo. Ele observou que o projeto já possui integração nativa com \*Confluence\* e API 15, o que deve simplificar a conexão e evitar desenvolvimento interno.
  - **Ajustes de Calendário e Aviso de Ausência**: Eduardo Alves Leonardo informou que estará de folga na segunda-feira devido ao seu aniversário no dia seguinte. Tulio Coelho Lemos Freitas solicitou a Andre Da Silva Cardoso que permanecesse um minuto após a reunião para uma conversa.
  - **\*\*Discussão sobre o \*Roadmap\* e Grupo de Trabalho\*\***: Tulio Coelho Lemos Freitas informou Andre Da Silva Cardoso sobre sua participação em um grupo de trabalho com membros sêniores, onde foi apresentado o \*roadmap\*. A parte de interesse do time no \*roadmap\* se concentra nas telas prototipadas por Érica.
  - **Status das Entregas de MDO e Telas Iniciais**: Andre Da Silva Cardoso confirmou que a parte de MDO, especificamente os projetos \*Home Equity\* e \*Green Care\*, está quase finalizada, embora os \*deploys\* não ocorram nesta semana devido à política de não realizar implementações na última semana do mês. Em relação à nova tela inicial, dos novos \*cards\*, do \*Breadcrumb\* e do \*Front-end POC\*, apenas o \*Breadcrumb\* está OK, e o \*Front-end POC\* está \*mockado\*. A nova tela inicial e os novos \*cards\* não foram priorizados, tendo sido adiados para mais tarde.
  - **\*\*Status da \*POC\* de IA e Integração com a Cria\*\***: Andre Da Silva Cardoso afirmou que o refinamento técnico da \*POC\* de IA foi concluído, e o time está na fase de integração com a Cria. A integração está mais difícil do que o esperado devido a definições técnicas e à necessidade de replicar um projeto existente. A expectativa é que a integração seja finalizada na próxima semana.
  - **Priorização do Visualizador de LAP**: O visualizador de LAP foi priorizado em detrimento dos novos \*cards\* e da nova tela inicial, considerados melhorias visuais. A data limite para entrega de partes do visualizador é 6 de abril, conforme definido no \*roadmap\*. O time focou nos itens solicitados para essa data.
  - **Definição de Escopo para Entrega do Visualizador de LAP (6/04)**: Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas alinharam o escopo de entrega do visualizador de LAP até 6 de abril. Eles concordaram que é possível entregar a \*\*Busca de LAP pelo CPF\*\*, o \*\*Resumo Superior\*\* (com dados básicos e \*status\* atual), e os \*\*Detalhes da Proposta\*\* (incluindo subcampos como taxas, desde que disponíveis). Itens como dados pessoais, veículo, dívida e histórico ficariam para um momento posterior.
  - **Confirmação do Escopo de Entrega (6/04)**: Após a discussão, Tulio Coelho Lemos Freitas confirmou que, com base nas informações de Andre Da Silva Cardoso, a equipe consegue entregar quase tudo o que foi solicitado pelo Renan e Aurélio para 6 de abril. O único item que ficaria de fora da entrega para essa data seria o histórico. Andre Da Silva Cardoso se comprometeu a corroborar a razão técnica pela qual os itens não podem ser entregues.

## Próximos passos

- Naionara Ramos De Maceda vai passar o 'Carteiritas' para o 'Tarefitas' mais tarde, e manterá o 'Carteiritas' e os projetos de MDO 'on hold' até que todos os quatro projetos e quatro PRs estejam prontos, para enviar todos os PRs de uma vez ao pessoal de Home, e puxar o 'green care' em seguida.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZB7qmMntQVRGYmfFkZeDDxIPOAIIigIgABgFCA&detailid=standa

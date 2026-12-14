---
title: "[User Account] Daily"
date: 2026-03-24
datetime_madrid: "2026-03-24 14:47"
datetime_brt: "2026-03-24 10:47"
source: gemini-meet-notes
drive_id: 1ZYSB9xsKHKnHOHKWXNWRQ4QbfI5ft2K6r8wdJsMcyHw
drive_url: "https://docs.google.com/document/d/1ZYSB9xsKHKnHOHKWXNWRQ4QbfI5ft2K6r8wdJsMcyHw/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-24_user-account-daily/gemini-dJsMcyHw.md
raw_id: reu-2026-03-24-user-account-daily
---

# [User Account] Daily

## Resumo

O planejamento e escopo foram ajustados para priorizar o mínimo viável no tradição, com a definição da arquitetura de eventos sendo um desafio pendente.

**Ajuste de Escopo e Prazos**
Foi decidido focar no mínimo do mínimo no tradição, priorizando o funcionamento do auto equity existente. A equipe concordou em deslizar o cronograma em 1 semana, reconhecendo a necessidade de estimativas mais precisas nos próximos planejamentos.

**Desafios de Arquitetura e Eventos**
A falta de definição da arquitetura de baixo nível está afetando a implementação de eventos, exigindo refactory e centralização. O esforço para reverter o código foi pausado enquanto a equipe decide o próximo passo para resolver o caos inicial.

**Aprovação de PRs e Próximos Passos**
Devido a dependências de aprovação, decidiu-se avançar com as Pull Requests (PRs) e estruturas MFE para evitar atrasos no cronograma. O foco imediato mudou para a criação de endpoints de BFF e a definição de contratos de backend para alinhar o fluxo de dados.

## Detalhes

- **Ajustes de Escopo do Roadmap e Planejamento**: Andre Da Silva Cardoso comunicou que houve uma resposta no canal e que a equipe deve se concentrar em fazer o "mínimo do mínimo" no \*tradição\* neste mês, pois há outras atividades em andamento. Lucas Souza defendeu a ideia de que a equipe pode escorregar uma semana no cronograma e acredita que o Sérgio entenderá, já que a prioridade é o funcionamento do auto \*equity\* existente. Foi levantada a necessidade de levar em consideração as estimativas durante os próximos planejamentos, e que o \*roadmap\* atual foi inicialmente montado pela equipe de orquestradores, sendo agora ajustado com base no refinamento de cada \*squad\* para evitar \*deadlines\* rígidos.
  - **Desafios de Definição de Arquitetura e Eventos**: Rudolfo Borges Oliveira destacou que a falta de definição de arquitetura de baixo nível tem sido um problema recorrente, afetando a implementação de eventos. Thiago Kido relatou que já precisou abrir uma tarefa para reverter o código devido a uma discussão sobre a centralização de eventos, mas está segurando a reversão enquanto a equipe decide o próximo passo. A complexidade e o "caos" na organização inicial ainda estão presentes, com solicitações para \*refactory\* em andamento.
  - **\*\*Status das \*Pull Requests\* (PRs) e Dependências\*\***: David Alves Pereira informou que sua \*PR\* está travada, pois Aurélio fez um comentário sobre o nome do módulo (\*bank details\* em inglês) dentro do IDC, mas não aprovou nem reprovou o código. Rudolfo Borges Oliveira subiu uma estrutura do MFE com o mesmo nome para tentar destravar o trabalho de David Alves Pereira, e também puxou o \*branch\* de David Alves Pereira para começar a tela de \*loading\*, que depende da estrutura que está sendo criada. Existe uma dependência da aprovação de Aurélio para evitar a duplicação de \*PRs\*.
  - **Conflito de Nomenclatura e Ações Imediatas**: Thiago Kido mencionou que criou uma tarefa para o repositório \*bank details\*, mas está segurando o \*Credit\* para evitar trabalho extra caso o nome tenha que ser alterado após o comentário de Aurélio. Após o Alcova aprovar a \*PR\* de David Alves Pereira, houve uma discussão sobre se eles deveriam seguir em frente sem a aprovação de Aurélio ou esperar. David Alves Pereira e Rudolfo Borges Oliveira concordaram em avançar, com Rudolfo Borges Oliveira assumindo a responsabilidade por ter subido sua parte do MFE, pois esperar a aprovação atrasaria o cronograma, deixando apenas uma semana para terminar a atividade.
  - **\*\*Priorização de Atividades no \*Backend\* e BFF\*\***: David Alves Pereira levantou a questão de qual seria a próxima atividade, sugerindo que fosse algo relacionado a BFF ou \*backend\* para definir contratos. Rudolfo Borges Oliveira sugeriu focar no BFF, que atualmente não tem nada, permitindo que David Alves Pereira comece a criar os \*endpoints\*. Rudolfo Borges Oliveira, que está trabalhando nas telas, afirmou que pode avançar no \*layout\* do Figma e puxará uma reunião à tarde para alinhar os contratos e a estrutura de \*backend\*.
  - **\*\*Dúvidas sobre o Fluxo de Dados e \*Backend\*\*\***: Thiago Kido questionou o fluxo de dados, especificamente como a aplicação \*long application\* consumirá e armazenará as informações de \*bank details\*. Rudolfo Borges Oliveira explicou que haverá dois momentos: a inserção inicial dos dados bancários não validados na \*loan application\*, e depois a alteração do \*status\* para validado após o retorno do SIGA, possivelmente via \*endpoint\* ou tópico Kafka. David Alves Pereira expressou dúvidas sobre a definição final do \*backend\*, incluindo a necessidade de verificar se o \*loan application\* já está preparado para receber e salvar os dados.

## Próximos passos

- Rudolfo Borges Oliveira vai criar um convite hoje à tarde para discutir sobre a estrutura, contrato e integração entre o BFF, backend (bank details) e a tela.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GgUia517ukRyJRC3TPiWDxIOOAIIigIgABgFCA&detailid=standa

---
title: "[User Account] Daily"
date: 2026-03-19
datetime_madrid: "2026-03-19 14:43"
datetime_brt: "2026-03-19 10:43"
source: gemini-meet-notes
drive_id: 19NGUd4URdtvUAjTTy4Kf0AZcCSjZnZcqAZq9n7x7HxI
drive_url: "https://docs.google.com/document/d/19NGUd4URdtvUAjTTy4Kf0AZcCSjZnZcqAZq9n7x7HxI/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-19_user-account-daily/gemini-9n7x7HxI.md
raw_id: reu-2026-03-19-user-account-daily
---

# [User Account] Daily

## Resumo

A equipe revisou o status das tarefas pendentes e debateu o risco de retrabalho devido à ausência de Aurélio no projeto Pix.

**Status das tarefas e PRs**
Rudolfo Borges Oliveira confirmou que um pull request será aberto para um patch e que o mapeamento das tarefas básicas do Pix, como componentes e infraestrutura, foi iniciado. Eles planejaram a discussão sobre a criação de telas para a tarde.

**Estrutura BFF e Front-end**
Foi confirmado que o BFF e o front-end serão desenvolvidos no mesmo repositório edit, com David Alves Pereira se comprometendo a estruturar o BFF. Thiago Kido solicitou tempo para ajustar tarefas de eventos e tirar dúvidas sobre o planejamento.

**Risco de Retrabalho**
A equipe expressou preocupação com o retrabalho se iniciassem tarefas sem a direção clara de Aurélio, que estava ausente, mas concordaram em avançar com a estrutura de deploy e criação de telas. A decisão foi iniciar a criação de estruturas e telas enquanto aguardam o retorno de Aurélio no início da próxima semana.

## Detalhes

- **Atualizações de status e planejamento de tarefas (Rudolfo Borges Oliveira)**: Rudolfo Borges Oliveira relatou que uma tarefa referente à cobertura de Lut não progrediu, mas que eles finalizaram outra tarefa e abrirão um \*pull request\* (PR) no canal para concluir a chamada relacionada a um \*patch\* (P) subido por David Alves Pereira. Eles começaram a mapear as tarefas básicas do Pix que não dependem do Aurélio, como a criação de componentes, infraestrutura e Kong, e mapearam tarefas para discussão à tarde, principalmente a criação de telas.
  - **Dúvidas sobre o BFF e o Front-end (David Alves Pereira)**: David Alves Pereira relatou que puxou uma tarefa e perguntou se havia algo sobre o componente de autenticação (OTP) para ser feito, mas como a tarefa atual estava em alta prioridade, eles a puxaram. Eles confirmaram que o \*Back-end for Front-end\* (BFF) e o \*front-end\* serão criados no mesmo repositório (no \*edit\*), e David Alves Pereira se comprometeu a criar e estruturar o BFF.
  - **Status da tarefa de eventos (Thiago Kido)**: Thiago Kido está trabalhando em tarefas relacionadas a eventos e precisa de tempo para ajustar alguns pontos. Thiago Kido solicitou a Rudolfo Borges Oliveira um tempo à tarde para tirar dúvidas sobre o que eles estão planejando.
  - **Discussão sobre a tela "Voltar para Início" (Rudolfo Borges Oliveira)**: Rudolfo Borges Oliveira mencionou que todas as telas, exceto a tela "voltar para o início" (\*back to start\*), estão prontas para serem discutidas no \*refinamento\*. Eles preferem discutir a ideia do "voltar para o início" à tarde para entender melhor a abordagem.
  - **Dependências do OTP e ausência do Aurélio (Lucas Souza e Rudolfo Borges Oliveira)**: Lucas Souza questionou se os pontos do OTP dependem apenas do Pix e Rudolfo Borges Oliveira confirmou que não há dependência. Rudolfo Borges Oliveira levantou pontos de discussão com Aurélio sobre quem chamará a \*signing\* e se a estrutura AB já existe, além de saber se haveria um \*endpoint\* na \*loan application\* para receber dados bancários ou se seria um evento.
  - **Status da ausência de Aurélio e o risco de retrabalho (Erika Miwa Takahama, Lucas Souza, e Rudolfo Borges Oliveira)**: Erika Miwa Takahama levantou a hipótese de que Aurélio estaria em licença paternidade e voltaria na semana seguinte. Rudolfo Borges Oliveira expressou preocupação de que começar a implementar as tarefas sem o direcionamento claro de Aurélio poderia levar a um retrabalho, citando um caso anterior em que David Alves Pereira teve que descartar o trabalho realizado. Eles concordaram que ainda é possível começar a criar algumas coisas, como a construção da estrutura de \*deploy\* e as telas, enquanto aguardam o retorno de Aurélio no início da próxima semana.
  - **Incertezas sobre o escopo de trabalho de Aurélio (Andre Da Silva Cardoso e Rudolfo Borges Oliveira)**: Rudolfo Borges Oliveira mencionou que Aurélio havia dito que implementaria a parte do \*loan application\* e que tinha um plano avançado, mas não ficou claro se eles fariam todo o \*backend\*. Andre Da Silva Cardoso observou que Aurélio não respondeu a algumas comunicações e a equipe não tinha sido notificada oficialmente sobre a ausência, dificultando a tomada de decisão. Eles concordaram que, caso Aurélio não retorne na próxima semana, terão que tomar uma decisão sobre como proceder.

## Próximos passos

- Thiago Kido e Rudolfo Borges Oliveira terão uma conversa mais tarde para tirar dúvidas sobre o plano de Thiago Kido para o negócio.
  - Rudolfo Borges Oliveira abrirá um PR no canal para finalizar a chamada do P que David Alves Pereira subiu.
  - David Alves Pereira criará e deixará a estrutura do BFF e do front prontas no edit, conforme combinado.
  - Rudolfo Borges Oliveira conversará com o grupo à tarde sobre a ideia da tela de 'voltar para o início'.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=08kp1IH87hiRRmrbsPhbDxIOOAIIigIgABgFCA&detailid=standa

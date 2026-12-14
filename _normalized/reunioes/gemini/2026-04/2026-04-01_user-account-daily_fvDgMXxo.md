---
title: "[User Account] Daily"
date: 2026-04-01
datetime_madrid: "2026-04-01 15:40"
datetime_brt: "2026-04-01 10:40"
source: gemini-meet-notes
drive_id: 1ctWFgKN1DylEmRrExgG7v3sciHVzV23EUSVfvDgMXxo
drive_url: "https://docs.google.com/document/d/1ctWFgKN1DylEmRrExgG7v3sciHVzV23EUSVfvDgMXxo/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-01_user-account-daily/gemini-fvDgMXxo.md
raw_id: reu-2026-04-01-user-account-daily
---

# [User Account] Daily

## Resumo

Revisão das tarefas em andamento incluiu separação de itens para worker, aprovação de código para produção e discussões sobre o backlog do Pix BFF e pendências de dados adicionais, com considerações sobre dependências de aprovação para testes futuros.

**Atualizações de Thiago e David**
Thiago Kido está configurando a separação de tarefas de web para worker e David Alves Pereira teve uma tarefa aprovada, já subindo para produção, enquanto investiga um erro 400 em outra tarefa em andamento.

**Dados Adicionais e Pix BFF**
A última tarefa de dados adicionais está em revisão, mas o aprovador está indisponível; Rudolfo Borges Oliveira planeja subir o grande PR do Pix BFF, que estava em rascunho, para evitar mais conflitos, apesar de não totalmente testado. A indisponibilidade de Mateus, o aprovador, pode impactar testes posteriores, especialmente no que tange ao web.

**Planejamento de Ajustes e Testes**
Rudolfo Borges Oliveira planeja criar tarefas para investigar a manutenção de mensagens fixas e realizar ajustes de 'perfumaria' na tela de erro do Pix, integrando-o à correção da primeira versão do protótipo. Funcionalidades como OTP e dados adicionais foram validadas como funcionando corretamente, mantendo o Pix como foco de atenção.

## Detalhes

- **Atualizações de Thiago Kido**: Thiago Kido iniciou a reunião e compartilhou sua tela para apresentar as atualizações. Ele mencionou que duas tarefas estão no mesmo PR, que ele abriu pela manhã, e que está configurando a separação desses itens do \`web\` para um \`worker\`, conforme sugerido pelo Renato. Ele também espera mais comentários, possivelmente do Aurélio, mas o PR já está em revisão (CVW).
  - **Atualizações de David Alves Pereira**: David Alves Pereira confirmou que uma tarefa que estava em "Code Review" foi aprovada e já subida para produção. Eles irão mover as tarefas de "Validate" e "Code Review" e estão trabalhando em uma que está em "Doing", para a qual estão abrindo um PR, apesar de terem encontrado um erro 400 que planejam investigar.
  - **Atualizações de Rudolfo Borges Oliveira (Dados Adicionais e Pix BFF)**: Rudolfo Borges Oliveira relatou que a última tarefa de dados adicionais está em revisão, mas o aprovador (Mateus) pode estar sem notebook. Sobre as tarefas que estavam em "DO" (Doing), Rudolfo mencionou que a do BFF do Pix é uma PR grande e antiga, que estava em rascunho, e ele planeja subir para evitar mais conflitos, apesar de ainda não ter sido totalmente testada de forma integrada. Rudolfo aguarda a finalização do \`Callet Gate\` para notificar que a tarefa está disponível para testes e mencionou que não tem mais nada pendente no momento.
  - **Tarefas de Ajuste Futuras**: Rudolfo Borges Oliveira planeja criar uma tarefa para investigar um ponto levantado por Erika sobre manter uma mensagem fixa na tela. Ele também pretende fazer ajustes de "perfumaria" relacionados à tela de erro do Pix, que subiu com a primeira versão do protótipo, integrando esta correção à outra tarefa mencionada.
  - **Discussão sobre Testes e Dependências**: Lucas Souza expressou ansiedade sobre os testes da tarde. Rudolfo Borges Oliveira e Andre Da Silva Cardoso discutiram que a indisponibilidade do notebook de Mateus pode impactar alguns testes, pois muitas tarefas dependem dele, especialmente no que tange ao web, já que somente ele entende o funcionamento. Andre Da Silva Cardoso expressou otimismo, não achando que o time terá problemas significativos, mas que outras áreas podem ter mais.
  - **Validação de Funcionalidades Existentes**: Rudolfo Borges Oliveira mencionou que testou o OTP pela manhã e que ele está funcionando corretamente, assim como os dados adicionais, ficando o Pix como o principal ponto de atenção. A reunião foi encerrada, com os participantes desejando bom dia.

## Próximos passos

- \[David Alves Pereira\] Investigar Erro: Verificar o erro 400 recebido durante a validação do PR. Entender a origem do problema.
  - \[Rudolfo Borges Oliveira\] Subir PR: Enviar a Pull Request grande do BFF do Pix. Lidar com possíveis conflitos.
  - \[Rudolfo Borges Oliveira\] Ajustar Mensagem Fixa: Criar tarefa para analisar o ponto da mensagem fixa na tela. Fazer os ajustes necessários.
  - \[Rudolfo Borges Oliveira\] Atualizar Tela Erro: Implementar a versão correta da tela de erro do Pix. Utilizar a sugestão de Erika no canal ProTech.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Z_WZRyYqLK-vObHOgZtADxIOOAIIigIgABgFCA&detailid=standa

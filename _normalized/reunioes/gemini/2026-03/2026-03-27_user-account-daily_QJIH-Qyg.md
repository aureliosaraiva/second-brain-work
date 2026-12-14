---
title: "[User Account] Daily"
date: 2026-03-27
datetime_madrid: "2026-03-27 14:44"
datetime_brt: "2026-03-27 10:44"
source: gemini-meet-notes
drive_id: 1Km1nPyb942byubcegy0d-6_5svTM-9ZI3fJQJIH-Qyg
drive_url: "https://docs.google.com/document/d/1Km1nPyb942byubcegy0d-6_5svTM-9ZI3fJQJIH-Qyg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-27_user-account-daily/gemini-QJIH-Qyg.md
raw_id: reu-2026-03-27-user-account-daily
---

# [User Account] Daily

## Resumo

Atualizações de layout e front-end foram concluídas, com ajustes pendentes na cópia de texto e desenvolvimento de back-end avançando para permitir testes de integração em staging antes do feriado.

**Layout e Front-end Atualizados**
As telas de dados bancários e de loading foram atualizadas com o pull request da tela de feedback aguardando apenas o ajuste final no texto. A integração das telas de front-end com o BFF (Backend For Frontend) já foi iniciada.

**Desenvolvimento Backend e Endpoints**
A tarefa de adicionar o campo de status do deposit account foi concluída, e o endpoint de validação (/validate) está em desenvolvimento para ser finalizado. O endpoint de criação (create) foi testado localmente, mas os testes em staging dependem do endpoint validate.

**Previsão de Entrega e Retentativa**
Foram mapeados novos fluxos de retentativa com 3 testes complementares necessários para o fluxo básico. O time concordou que o objetivo de disponibilizar o produto para testes integrados em staging antes do feriado é viável, apesar do risco de retrabalho na aprovação do Luana Application.

## Detalhes

- **Atualizações de Layout e Desenvolvimento Front-end**: Rudolfo Borges Oliveira relatou que as telas de dados bancários e de \*loading\* foram atualizadas no dia anterior, com as três telas subindo. Eles mencionaram que a tela de \*feedback\* (tela de erro) havia sido puxada, mas precisou de um ajuste no texto, pois Erika Miwa Takahama o alterou recentemente. Rudolfo Borges Oliveira também indicou que o \*pull request\* para essa tela está aberto e aguarda apenas o ajuste do texto, além de ter iniciado a integração das telas com o BFF (Backend For Frontend).
  - **Ajustes de Texto e Opinião sobre a Nova Cópia**: Erika Miwa Takahama solicitou que a nova cópia de texto fosse enviada ao canal para que os participantes pudessem dar uma olhada e opinar, permitindo o fechamento dessa nova cópia. Rudolfo Borges Oliveira confirmou que estava aguardando o envio para realizar o ajuste no texto e seguir adiante com o \*pull request\*.
  - **Atualizações nas Tarefas de Backend (Thiago Kido)**: Thiago Kido informou que a tarefa de adicionar o campo de \*status\* do \*deposit account\* foi concluída no dia anterior e que eles estão atualmente trabalhando na criação do \*endpoint\* de validação (o \`/validate\`). Eles esperam finalizar essa tarefa no dia de hoje, restando apenas a tarefa do Kafka e a nova atividade relacionada à adição dos dados da conta.
  - **Conclusão e Teste do Endpoint de Criação**: David Alves Pereira confirmou que terminou os testes locais do \*endpoint\* de criação (\*create\*) na manhã, notando que a chamada para Luana está funcionando corretamente. Eles abriram o PR, embora o teste em \*staging\* não seja possível até que o \*validate\* esteja completo.
  - **Mapeamento de Contratos e Criação de Atividades Adicionais**: David Alves Pereira relatou que mapearam mais contratos e outras necessidades de implementação, além de planejar a criação de uma atividade para o \*delete\* no BFF. Eles pretendem clonar a atividade do \*get\* para criar a atividade de \*delete\*.
  - **Novos Mapeamentos de Fluxos de Retentativa**: Rudolfo Borges Oliveira atualizou Erika Miwa Takahama e Lucas Souza sobre a reunião matinal, onde foram mapeados novos pontos relacionados aos fluxos de retorno e retentativa. Foram identificados mais três testes complementares necessários para garantir um fluxo de retentativa básico.
  - **Previsão de Data de Entrega (Target Date)**: Lucas Souza questionou se os novos três itens comprometeriam o objetivo de terminar antes do feriado da próxima sexta-feira. David Alves Pereira e Thiago Kido concordaram que o objetivo de disponibilizar o produto para testes integrados em \*staging\* antes do feriado é viável. No entanto, David Alves Pereira ressaltou que a aprovação do Luana Application pode impactar o cronograma devido ao rigor de Aurélio.
  - **Discussão sobre Aprovação e Nomenclatura no Luana Application**: Rudolfo Borges Oliveira apontou que Aurélio estava alinhado com as atividades e que a criação do fluxo foi, na verdade, sugestão dele, o que diminuiria a probabilidade de bloqueio. No entanto, David Alves Pereira mencionou que Aurélio pode não concordar com alguma decisão de implementação ou nomeclatura, o que geraria retrabalho. Eles também discutiram que Aurélio não gostou do nome "Bank TOS", mas concordou que a alteração do nome poderia ser feita posteriormente.

## Próximos passos

- Erika Miwa Takahama enviará no canal a nova cópia para o grupo opinar e fechar a nova versão.
  - Rudolfo Borges Oliveira puxará o item do 'pulling' assim que terminar o item de integração das telas com BFF.
  - David Alves Pereira puxará o 'get' agora e criará a atividade do 'delete' (clonando a do 'get') para o BFF.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=CKEiJomxuvvbo10h8_OUDxIPOAIIigIgABgFCA&detailid=standa

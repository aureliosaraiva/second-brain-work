---
title: "Arquitetura: Steering Committee"
date: 2026-02-19
datetime_madrid: "2026-02-19 12:57"
datetime_brt: "2026-02-19 08:57"
source: gemini-meet-notes
drive_id: 141X1GL5RT6ur0gYvmomNjAM4o1fePu-hsEHkkWTwzs8
drive_url: "https://docs.google.com/document/d/141X1GL5RT6ur0gYvmomNjAM4o1fePu-hsEHkkWTwzs8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Ana Lucia, Aurelio Saraiva, Eduardo Costa, Eduardo Maçan, Renato Zannon, Sergio Orugian Scudelari Telles]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-19_arquitetura-steering-committee/gemini-kkWTwzs8.md
raw_id: reu-2026-02-19-arquitetura-steering-committee
---

# Arquitetura: Steering Committee

## Resumo

Eduardo Maçan, Aurelio Saraiva e Renato Zannon discutiram a falta de progresso na reestruturação de *banking* e confirmaram a primeira *monthly review* de arquitetura. O principal tópico arquitetural discutido foi a "Visão Única do Cliente", com Aurelio Saraiva destacando a complexidade da comunicação e a fragmentação dos dados do cliente, enquanto Eduardo Maçan e Aurelio Saraiva expressaram receio de que a discussão sobre a Visão do Cliente possa resultar na criação de um produto de dados unificado ou soluções de *CRM* que replicariam problemas históricos. Além disso, Renato Zannon e Aurelio Saraiva esclareceram a separação entre a base de *Persons* e a autenticação, a natureza espalhada da experiência de *login*, e a necessidade de padronizar a integração com a plataforma de comunicação para que seja reutilizável por outros produtos.

## Detalhes

- **Discussão sobre Tópicos Pendentes e Reestruturação**: Eduardo Maçan iniciou a reunião perguntando sobre a evolução das discussões propostas por Nalu e o progresso da reestruturação de *banking*. Aurelio Saraiva afirmou que a discussão sobre a agenda de reestruturação de *banking* proposta por Nalu não avançou, sendo que as conversas anteriores ocorreram em um nível muito alto.
  - **Cerimônias e Próximos Tópicos de Arquitetura**: Eduardo Maçan mencionou que a primeira *monthly review* de arquitetura ocorrerá na próxima sexta-feira, e Gabi já criou um documento de trabalho para isso, que seria compartilhado com Aurelio Saraiva. Outros tópicos na mente de Eduardo Maçan incluíam o *monthly review* de *KLO* e o *PI Planning*. Aurelio Saraiva mencionou a existência de vários *monthly reviews*, incluindo o de *KLO*.
  - **Discussão sobre Visão Única do Cliente**: O próximo tópico agendado é a "Arquitetura Visão do Cliente", marcada para a próxima segunda-feira, dia 23. Aurelio Saraiva sugeriu que seria importante levantar os pontos de complexidade em torno de uma visão única do cliente no Creditas, especialmente no que diz respeito à comunicação. A ausência de uma visão única e centralizada do cliente impacta diversas áreas.
  - **Autenticação,** ***Persons*** **e Experiência de Login**: Eduardo Maçan levantou dúvidas sobre a gestão de *Persons* e a experiência de login, notando que a experiência de login não possui um responsável único, ficando dividida entre o aplicativo (*App*) e a *Platform* de *Foundation*. Renato Zannon esclareceu que *Persons* e autenticação são separados na implementação, sendo *Persons* uma base de conhecimento sobre a pessoa, enquanto a autenticação é unificada no *backend* pela *Platformation*. A experiência de login historicamente tem sido espalhada, com a *web* sendo tratada pela *Acquisition* e o aplicativo (*App*) pelo time do *App*.
  - **Modelos de Autenticação e Fricção de Login**: Eduardo Maçan comparou o cenário atual do Creditas com sua experiência anterior, notando que a separação entre dados do usuário e experiência de login já existe, mas falta um único responsável pela experiência de login. A discussão se aprofundou na fricção do login, onde o ideal seria que o usuário só precisasse se autenticar após a conclusão do processo de financiamento, para evitar a fricção. Renato Zannon observou que a fricção no login é uma dor histórica e que o ponto de fricção é político, relacionado ao quanto de coleta de dados inicial (*frontload*) é exigida.
  - **Estratégias para Validação e Redução de Fricção**: Aurelio Saraiva mencionou que a validação de autenticação está sendo implementada desde o início no novo *Loan Form* de consignado, com um *drop* de conversão inferior a 5%. A ideia é colocar a validação desde o momento zero para evitar um parâmetro de comparação negativo (*loss aversion*) se fosse introduzida mais tarde no fluxo. Aurelio Saraiva também indicou que é preciso criar mecanismos para reduzir a fricção, como oferecer opções de *login* via Google, Microsoft ou Apple, em vez de eliminar a etapa de *OTP* (Senha de Uso Único).
  - **Login Social e Implicações para Instituições Financeiras**: Renato Zannon expressou ceticismo sobre o uso de *login social* (como Google) para gerenciar dados sensíveis, como cartão de crédito, argumentando que instituições financeiras normalmente não utilizam esse método. Eduardo Maçan esclareceu que só usaria o *login* do Google devido ao e-mail validado que vem junto. Aurelio Saraiva concordou que o objetivo é garantir uma autenticação verificada, independentemente do método (OTP ou *login social*). Eduardo Maçan, no entanto, alertou sobre as complicações do *login* com a Apple, pois ele pode gerar e-mails anônimos, impossibilitando o vínculo com a identidade real da pessoa.
  - **Foco da Reunião "Visão do Cliente" e Riscos Arquiteturais**: Aurelio Saraiva enfatizou que o foco da próxima reunião de Visão Única do Cliente é mais amplo e estratégico do que apenas autenticação, abordando a fragmentação do cliente em diferentes produtos (*consignado*, *auto*, *seguro*, etc.) e a falta de uma visão unificada de comunicação e dados. Eduardo Maçan expressou o receio de que, sem o envolvimento da arquitetura, a discussão possa ser direcionada para a criação de um produto de dados unificado, o que poderia replicar problemas históricos, como o estrangulamento do *Core* de *Auto*. Aurelio Saraiva compartilhou o receio de que a discussão possa tender a soluções baseadas em ferramentas de *CRM* de mercado.
  - **Padronização da Integração de Comunicação**: Aurelio Saraiva solicitou a Renato Zannon uma discussão sobre como padronizar a integração com a plataforma de comunicação para que seja reutilizável por outros produtos. O objetivo é alcançar uma integração de 60-70% automatizada e padronizada, usando um orquestrador e possivelmente o *Loan Application* (*LAP*), para sincronização básica de dados de contato e eventos. Eles concordaram em usar o ID do *LAP* para manter um forte vínculo e rastreabilidade nas comunicações.
  - **Risco de Orquestração Paralela na** ***AI Factory***: Eduardo Maçan expressou preocupação com a *AI Factory* e o Decker, que estão planejando construir um modelo de orquestração e dados paralelo para vendas agenciadas em *Auto Equity*. Se a *AI Factory* construir em cima do legado, isso criará um novo débito técnico a ser migrado posteriormente. Aurelio Saraiva sugeriu que eles usem o Temporal IO, a solução de orquestração já contratada, mas em um *space* isolado, para evitar amarras com a solução de orquestração atual da *LAP*.
  - **Reavaliação da Frequência da Reunião**: Aurelio Saraiva levantou a questão se a reunião atual ainda faz sentido, dado que ela não tem tido um fórum e organização adequados, e muitos participantes precisam começar a trabalhar às 8h para participar. Eduardo Maçan concordou em discutir um novo horário, possivelmente às 9h, para facilitar a participação.

## Próximos passos

- Aurelio Saraiva e Renato Zannon vão trocar uma ideia para discutir o que está acontecendo em comunicação e quais recursos estão disponíveis para criar uma integração reutilizável e padronizada com a plataforma de comunicação.
  - Aurelio Saraiva vai marcar um papo com Renato Zannon para conversar sobre a padronização e envolver quem for necessário.
  - Eduardo Maçan vai tentar puxar uma conversa com Decker amanhã para falar sobre a visão de 2026 e abordar o risco de o AI Factory construir um modelo de orquestração e centralização de dados paralelo baseado no legado.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZXuELOateil08AGhOE-lDxIUOAIIigIgABgFCA&detailid=standa

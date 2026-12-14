---
title: "[User Account] Daily"
date: 2026-03-02
datetime_madrid: "2026-03-02 14:45"
datetime_brt: "2026-03-02 10:45"
source: gemini-meet-notes
drive_id: 13pXXXZi86zbY6PeauR1DSINyT6Ft7nkPVNyny03_M3E
drive_url: "https://docs.google.com/document/d/13pXXXZi86zbY6PeauR1DSINyT6Ft7nkPVNyny03_M3E/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-02_user-account-daily/gemini-ny03_M3E.md
raw_id: reu-2026-03-02-user-account-daily
---

# [User Account] Daily

## Resumo

A equipe finalizou a migração do componente web para o repositório oficial, com aprovação de *PRs* e planejamento de implantação, e David Alves Pereira e Rudolfo Borges Oliveira se coordenaram para garantir a execução eficiente da migração. Lucas Souza e Andre Da Silva Cardoso discutiram a minimização de atendimentos via *Slack* para otimizar métricas, enquanto Rudolfo Borges Oliveira e Samuel abordaram ajustes nas regras de validação de contatos no *backoffice*. Além disso, Lucas Souza se ofereceu para apoiar a equipe no refinamento técnico de futuros projetos.

## Detalhes

- **Atualização da migração do componente web**: O componente web foi subido no repositório oficial na sexta-feira, mas houve um problema inicial com a \`pipe\` que precisou ser ajustado. O próximo passo é migrar os componentes criados no repositório antigo para o repositório oficial, o que envolverá tempo para aprovação das \`PRs\`. Os itens restantes a serem finalizados são o \`account recovers\` no \`RFine\`, o \`dashboard\` de acompanhamento e os monitores de métricas.
  - **Necessidade de acompanhamento de métricas e novo fluxo**: É importante ter um \`dashboard\` para acompanhar métricas, pois há preocupações de que o volume de recuperação de fluxo possa estar caindo, exigindo estudos de dados. Um novo fluxo está sendo criado, com um diagrama de sequência em desenvolvimento, e a equipe pode começar a criar \`tasks\` de \`TP\` (Technical Project) pela tarde para a próxima semana. A decisão é focar no \`TP\` agora, e a ação sobre outro assunto ficará para depois.
  - **Status da migração e aprovação de código**: A \`PR\` para a migração que estava em \`code review\` foi aprovada, e a implantação e migração devem começar em breve. O David Alves Pereira separou arquivos em lotes de 5.000 para testar a execução e verificará se o processo está travando. Se houver travamento, o Rudolfo Borges Oliveira se ofereceu para assumir a execução para evitar paralisias, e é possível acompanhar as métricas de sucesso da migração por meio do \`dashboard\` "Migration V2".
  - **Cronograma e paralelização da migração**: Se tudo correr bem, a migração pode ser concluída até o meio da semana, permitindo que a equipe comece a trabalhar no \`TP\`. A migração não deve exigir duas pessoas para a execução, o que permite que a equipe se dedique a outras tarefas em paralelo. O Kid já deixou dois \`PRs\` em \`draft\` para ligar novamente o SGM e o \`Invos\` logo após a migração.
  - **Processo de reativação de serviços após migração**: As \`PRs\` para o SGM e \`Invos\` são \`commits\` que não alteram o código, mas servem para \`buildar\` novamente, pois os parâmetros de \`war\` são incluídos na \`build\`. O Rudolfo Borges Oliveira sugeriu que, em caso de dificuldade na aprovação, o David Alves Pereira deve comunicar, observando que a aprovação do SGM geralmente requer o Manuel. Após a migração e reativação, é importante comunicar o canal de \`collections ops account\` sobre o processo de ligação dos serviços.
  - **Minimizar atendimentos via Slack e a criação do N2**: O Lucas Souza comunicou que a tribo recebeu uma orientação para minimizar o atendimento de chamados via \`Slack\`, pedindo que as pessoas sejam orientadas a abrir um chamado no "minha ajuda tec" para que a equipe possa ter métricas e montar um plano de ação. O Andre Da Silva Cardoso adicionou que a equipe está tentando criar uma estrutura de N2 para filtrar chamados antes que cheguem ao N3, pois muitos não são de responsabilidade direta da equipe. O Rudolfo Borges Oliveira relatou que os chamados frequentes geralmente estão relacionados a problemas no \`backoffice\`, como a inserção de contatos do mesmo tipo.
  - **Ajustes de regras no backoffice para validação**: O Samuel subiu uma \`PR\` na sexta-feira para tentar resolver o problema de validação de contatos duplicados, mas o Rudolfo Borges Oliveira levantou a questão de que a regra foi implementada no \`backoffice\`, enquanto se acredita que essa validação deva ser feita em \`person\`. O Lucas Souza, como PM do outro lado, está ciente do assunto, e o Samuel está ajustando as validações, tendo resolvido a parte do telefone e trabalhando na parte do e-mail.
  - **Suporte do PM no refinamento de projetos**: O Lucas Souza se ofereceu para auxiliar no refinamento técnico, especialmente na estruturação de \`features\` e fluxos para futuros tópicos como \`assets\` e dados bancários. Eles entendem que o refinamento pode ser técnico, mas podem ajudar a encontrar \`tradeoffs\`, reduzir escopo e fazer perguntas importantes. O Lucas Souza observou que o envolvimento é bem-vindo, especialmente porque anteriormente não havia um PM, e eles desejam apoiar a equipe.

## Próximos passos

- David Alves Pereira deve compartilhar com Rudolfo Borges Oliveira o processo de execução da migração se estiver travado, para que Rudolfo Borges Oliveira possa executar.
  - Rudolfo Borges Oliveira deve orientar as pessoas que solicitarem atendimento via Slack a abrir um chamado via Minha Ajuda Tec, a fim de ter métricas e controle sobre as demandas.
  - Lucas Souza irá se envolver e apoiar a estruturação de feature e fluxo de refinamento técnico, principalmente nos assuntos de assets e dado bancário.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6OXSJ9BdJYCphVSiKFVsDxITOAIIigIgABgFCA&detailid=standa

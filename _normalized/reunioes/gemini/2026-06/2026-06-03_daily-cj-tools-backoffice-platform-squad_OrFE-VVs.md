---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-03
datetime_madrid: "2026-06-03 16:36"
datetime_brt: "2026-06-03 11:36"
source: gemini-meet-notes
drive_id: 1QztMH4Tr0EbLyvC4OK5B0G6G9lOILiOzhM_OrFE-VVs
drive_url: "https://docs.google.com/document/d/1QztMH4Tr0EbLyvC4OK5B0G6G9lOILiOzhM_OrFE-VVs/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-03_daily-cj-tools-backoffice-platform-squad/gemini-OrFE-VVs.md
raw_id: reu-2026-06-03-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião abordou gargalos do Greencare, refatoração de extensões, estratégias de permissão e otimização do fluxo operacional.

**Desafios técnicos e operacionais**
O projeto Greencade enfrenta bloqueios por falta de comunicação. Decidiu-se refazer a extensão de navegador para a versão 3 do Manifesto para restaurar o funcionamento do sistema.

**Estratégia de permissões**
Definiu-se adotar um modelo de acesso macro tipo guarda-chuva para o portal de operações. A estrutura evitará granularidade excessiva inicial para simplificar a implementação técnica.

**Otimização de fluxos**
Discutiu-se a automação da distribuição de propostas para reduzir ociosidade. A equipe iniciará um estudo técnico para avaliar a viabilidade de redistribuição automática versus manual.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Status do projeto Greencade**: Naionara Ramos De Maceda iniciou a reunião relatando uma falta de progresso nas tarefas do Greencade, mencionando a dificuldade de obter respostas da equipe responsável. Andre Da Silva Cardoso afirmou que irá marcar as pessoas individualmente no sistema para tentar destravar o fluxo de trabalho e, caso necessário, entrará em contato diretamente com as pessoas envolvidas durante o evento interno mencionado como "Imperson".
  - **Atualizações nas funcionalidades de busca**: Kauan Takeda apresentou o andamento das tarefas de busca nas páginas de tarefas e de laboratório, informando que o código está atualmente em fase de revisão (code review). Kauan Takeda confirmou que realizou a sincronização com a master e que as duas tarefas foram agrupadas na mesma solicitação de integração (Pull Request).
  - **Refatoração da extensão de navegador**: Naionara Ramos De Maceda explicou um desafio técnico em uma extensão que puxa dados de um arquivo compactado (ZIP) no Confluence. A extensão, desenvolvida em 2021, utiliza uma versão do Manifesto (versão 2) que não é mais reconhecida, impossibilitando seu funcionamento no backoffice. Foi identificado que será necessário refazer o código para a versão 3 do Manifesto, subir um novo arquivo compactado e solicitar a reinstalação da extensão pelos usuários para que ela volte a funcionar tanto no sistema MDO quanto no backoffice.
  - **Clarificação sobre o Spike de permissionamento**: Tulio Coelho Lemos Freitas e Kauan Takeda discutiram a falta de clareza em relação ao objetivo do Spike de permissionamento. Tulio Coelho Lemos Freitas explicou que o intuito é segmentar os acessos dentro do portal de operações. A estratégia definida é consultar Aurélio para entender o que já existe de permissionamento e o que precisa ser implementado, focando inicialmente em um modelo "guarda-chuva", que define de forma macro quem tem acesso ou não a determinadas funcionalidades, sem a necessidade de granularidade excessiva neste momento.
  - **Arquitetura do modelo de permissões**: Andre Da Silva Cardoso detalhou o funcionamento do modelo de permissões "guarda-chuva". A abordagem proposta foca em níveis de acesso amplos (visualização ou não visualização), em vez de permissões altamente detalhadas por componente. O objetivo é estabelecer a estrutura base e, caso necessário, evoluir para níveis mais granulares no futuro. Andre Da Silva Cardoso se colocou à disposição para apoiar na definição dessas regras com base na experiência adquirida com o projeto Autofim.
  - **Ajustes no fluxo de comunicação (Link Flow)**: Eduardo Alves Leonardo informou que, ao analisar a dificuldade das tarefas, identificou que os ajustes no agente do Link Flow no chat do backoffice eram mais simples do que o esperado. Eduardo Alves Leonardo está finalizando a implementação do envio de links para a página de busca e planeja subir as alterações para o ambiente de staging hoje para validação, comprometendo-se a criar o card correspondente no quadro de tarefas.
  - **Problema de carteirização no Autofim**: Tulio Coelho Lemos Freitas apresentou um problema relatado pela equipe do Autofim: a ineficiência na distribuição de propostas. Como os analistas precisam clicar manualmente para receber propostas de uma fila e o volume diminuiu, ocorrem momentos de ociosidade seguidos por perda de oportunidade se o analista estiver ausente. Foram propostas duas soluções: registrar um registro de data e hora quando um analista clica sem sucesso para priorização futura, ou automatizar a entrega das propostas sem a necessidade de clique manual. O grupo discutiu a necessidade de avaliar a complexidade técnica dessas soluções.
  - **Considerações estratégicas sobre a carteirização**: Kauan Takeda pontuou que a discussão deve equilibrar os interesses do consultor e a experiência do cliente, evitando situações em que um cliente aguarde por um consultor que não está disponível. Andre Da Silva Cardoso reforçou a importância de considerar esse cenário técnico antes de decidir. Tulio Coelho Lemos Freitas sugeriu a criação de um novo Spike no quadro de tarefas para investigar tecnicamente as soluções propostas e avaliar a viabilidade de descarte e redistribuição automática de propostas.
  - **Coordenação com a equipe de Auto Equity**: Tulio Coelho Lemos Freitas abordou a necessidade de uma reunião com a equipe de Auto Equity para alinhar o projeto de carteirização, visto que o time de WebPC gerencia as configurações no sistema Zorro. Como a sugestão de horário inicial enviada por Mônica não funcionou para Tulio Coelho Lemos Freitas, Andre Da Silva Cardoso orientou o colega a sugerir novos horários no e-mail, garantindo que o alinhamento ocorra na próxima semana.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=zfVVAJHczHlv-U_fseHoDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

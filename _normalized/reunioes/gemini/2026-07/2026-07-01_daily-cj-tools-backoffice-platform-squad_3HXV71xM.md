---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-07-01
datetime_madrid: "2026-07-01 16:22"
datetime_brt: "2026-07-01 11:22"
source: gemini-meet-notes
drive_id: 19FNOTfZbG3tknj3alCocVRewa4MaO0JcazG3HXV71xM
drive_url: "https://docs.google.com/document/d/19FNOTfZbG3tknj3alCocVRewa4MaO0JcazG3HXV71xM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Gabriela Marques, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-01_daily-cj-tools-backoffice-platform-squad/gemini-3HXV71xM.md
raw_id: reu-2026-07-01-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de alinhamento técnico cobriu integrações do sistema Zorro e mudanças organizacionais na gestão da equipe.

**Configuração de IAM e autorização**
Decidiu-se restringir o acesso ao portal via criação de times no sistema de Gestão de Identidade e Acesso. A implementação técnica será validada via pull request.

**Integração Zorro e carterização**
O desenvolvimento do permissionamento foi concluído e a carterização do Auto Equity será migrada para o sistema Zorro. A equipe avançará com o modelo de inner source para seguros.

**Atualizações de produto e gestão**
Desenvolvimento de decisões assistidas foi finalizado, enquanto a nova funcionalidade de aba de documentos entrou em fase de descoberta. A liderança será definida através de reestruturação interna.

## Detalhes

- **Configuração de times e controle de acesso**: Andre Da Silva Cardoso planeja criar novos times no sistema de Gestão de Identidade e Acesso (IAM) nesta manhã e compartilhar as informações com Kauan Takeda para a abertura de uma solicitação de \*pull request\* (PR) na parte de autorização. O objetivo é restringir o acesso à página, permitindo que apenas esses times criados visualizem e interajam com o conteúdo, bloqueando o restante no primeiro momento. Andre Da Silva Cardoso pretende refinar essa configuração com base em feedbacks e na colaboração com Aurélio, que revisará o PR para verificar o que está sendo implementado.
  - **Iniciativas do terceiro trimestre e projeto de autorização**: Andre Da Silva Cardoso destaca que o permissionamento do portal de operações está concluído do ponto de vista de desenvolvimento. Kauan Takeda e Naionara Ramos De Maceda ficarão responsáveis pela parte técnica, abrindo um PR para o projeto de autorização, uma tarefa estimada em um a dois dias. Adicionalmente, o time está colaborando com Dalton para refinar um documento sobre a formalização da carterização, visando deixar as orientações claras para que a equipe da Webpic possa implementar o que é necessário no sistema Zorro.
  - **Integração com Zorro e Webpic**: Gabriela Marques questiona a necessidade do envolvimento da Webpic, ao que Andre Da Silva Cardoso esclarece que o processo atual de carterização para Auto Equity é realizado externamente e precisa ser migrado para o Zorro, que funciona como a integração com o portal de operações. Sobre a carterização para seguros, Andre Da Silva Cardoso menciona que o time de seguros seguirá um modelo de \*inner source\*, onde desenvolverão a própria solução seguindo a estrutura estabelecida, com a possibilidade de conversas futuras com a Webpic para definição técnica.
  - **Status do projeto e próximos passos**: O time discute o progresso das tarefas, com Kauan Takeda confirmando que os próximos passos envolvem a continuidade da carterização para Auto Equity nas frentes de formalização, crédito e comercial, além da finalização do permissionamento. Andre Da Silva Cardoso pontua que o desenvolvimento depende das definições de regras por parte do time de Auto Equity e da criação de recursos pela Webpic. É necessário validar se as solicitações do time de Auto Equity são compatíveis com as capacidades do sistema Zorro, que possui opções diferentes das encontradas no Salesforce, sistema utilizado anteriormente pela equipe.
  - **Funcionalidade de decisões assistidas**: Gabriela Marques consulta sobre o status das decisões assistidas, e Andre Da Silva Cardoso confirma que o desenvolvimento está finalizado. Atualmente, existe um botão de "assumir" que permite que quem estiver logado realize a tarefa, sem estar carterizado. Uma vez que a carterização for implementada, uma pessoa líder poderá gerenciar as atribuições, substituindo a visualização atual onde todos têm acesso a tudo. Kauan Takeda acrescenta que, embora a base tenha sido entregue, o desenvolvimento de abas específicas, como formalização e crédito, segue ocorrendo por parte de outros \*squads\*.
  - **Funcionalidade de aba de documentos**: Andre Da Silva Cardoso e Kauan Takeda abordam a nova demanda trazida por Érica para a criação de uma aba de documentos, permitindo aos usuários adicionar arquivos. Embora não estivesse previsto originalmente, o time avalia a tarefa como viável. Será realizada uma fase de descoberta para definir a implementação, sendo que Kauan Takeda já começou a revisar os primeiros PRs relacionados a essa funcionalidade.
  - **Visão de futuro para o portal agentico**: Andre Da Silva Cardoso discute o futuro do portal agentico, reconhecendo que, embora o objetivo seja desenvolver uma torre de controle com gráficos e indicadores-chave de desempenho (KPIs) para acompanhar o trabalho dos agentes, a visão ainda é incerta. Questões sobre o escopo e a integração técnica, especificamente sobre como a interface do Twilio flex será conectada ao portal, permanecem indefinidas, sendo uma ambiguidade presente desde o início do ano.
  - **Atualizações organizacionais e suporte ao time**: Gabriela Marques informa que não haverá novas contratações no momento, mas sim uma reestruturação interna para designar uma pessoa responsável por liderar o tema. Até que essa definição ocorra, possivelmente até a próxima semana, Gabriela Marques oferece suporte direto e solicita ser incluída em reuniões e comunicações via Slack. Andre Da Silva Cardoso expressa que o trabalho atual está alinhado com as necessidades de negócio pontuadas por Tati e reforça a disponibilidade para auxiliar em tarefas técnicas ou no acompanhamento de histórias de usuário.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3Nt5lNlbGYo8K29r04I3DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

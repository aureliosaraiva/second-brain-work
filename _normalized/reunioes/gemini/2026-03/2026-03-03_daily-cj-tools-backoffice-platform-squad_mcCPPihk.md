---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-03
datetime_madrid: "2026-03-03 15:35"
datetime_brt: "2026-03-03 11:35"
source: gemini-meet-notes
drive_id: 1uQ5rg0fo9bCKRkRcXI3xV_66i97K7j0WiALmcCPPihk
drive_url: "https://docs.google.com/document/d/1uQ5rg0fo9bCKRkRcXI3xV_66i97K7j0WiALmcCPPihk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas]
absent: [Gabriel Mocelin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-03_daily-cj-tools-backoffice-platform-squad/gemini-mcCPPihk.md
raw_id: reu-2026-03-03-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Andre Da Silva Cardoso, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas, Erika Miwa Takahama, Eduardo Alves Leonardo e outros participantes discutiram o status das tarefas, incluindo o *Pull Request* de migração de Naionara Ramos De Maceda, e o desafio de distinguir problemas do *Autofin* para a correta distribuição de *tickets*. Eles definiram prioridades para a implementação da IA, optando por adiar o menu lateral e o *header* unificado devido a desafios técnicos, como a separação da tela *home* em outro projeto. Como alternativa, Eduardo Alves Leonardo propôs um *workaround* usando um ícone na *home* para acessar uma nova tela de IA com menu e *header*, e Andre Da Silva Cardoso solicitou a Eduardo Alves Leonardo e Anais (ou Mateus Alcova) um *Spike* para estudar a implementação de um *Bread Crumb* genérico. As prioridades para o Q2 incluem a construção de componentes para migrações (*Autoeconomia* e *Seguros*), com o mês de março dedicado ao *Discovery* e prototipagem.

## Detalhes

- **Acompanhamento do Board e Status de Tarefas**: O Andre Da Silva Cardoso abriu a reunião mencionando que a nova pessoa para a equipe, substituindo Mariana, só começará na próxima semana. A Naionara Ramos De Maceda atualizou que enviou um \*Pull Request\* (PR) para o time de Serviço e Aurélio sobre a migração de serviço, mas eles ainda não puderam revisar. A Naionara Ramos De Maceda também relatou problemas no \*Autofin\* e uma queda no \*backoffice\* no dia anterior, mas está começando a analisar o código para ver o que precisa ser feito.
  - **Discussão sobre Propriedade e Criação de Boards**: O Andre Da Silva Cardoso mencionou que está criando um board para definir a propriedade dos tickets gerados pelos problemas do \*Autofim\*. O Tulio Coelho Lemos Freitas levantou uma dúvida sobre a distinção entre problemas de \*carterização\* (que cairiam para a equipe) e problemas que vão além disso, pertencentes ao \*Autofim\*, o que gera uma linha tênue para o usuário saber para onde abrir o chamado. O Andre Da Silva Cardoso esclareceu que a criação de boards separados permitirá o envio correto das \*issues\* para a equipe responsável.
  - **Definição de Prioridades para o Desenvolvimento da IA**: O Andre Da Silva Cardoso sugeriu que o desenvolvimento da interface da busca da IA, especificamente "Sugestões e Atalhos" (Interface de busca), fosse priorizada em relação ao menu lateral e ao \*header\*, que deveriam ser adiados por complexidade. O Tulio Coelho Lemos Freitas concordou em adiar, mas pontuou que a tela de busca da IA é um "passo dois," e o ideal seria começar pela tela inicial. A Erika Miwa Takahama e o Tulio Coelho Lemos Freitas notaram que, sem um menu lateral, o usuário precisaria de uma forma de retornar à \*home\*, sugerindo que o resultado da busca ficasse na própria \*home\*.
  - **Desafios Técnicos na Implementação de Menu e Header**: O Eduardo Alves Leonardo destacou uma limitação técnica: a tela \*home\* pertence a outro projeto (\*backoffice\*) e não à \*backoffice platform\*, o que dificulta a incorporação do menu na \*home\*. O Tulio Coelho Lemos Freitas enfatizou que a falta de menu lateral dificultará a experiência do usuário, pois não haverá como voltar à tela inicial sem um \*refresh\*. O Andre Da Silva Cardoso confirmou a dificuldade técnica, explicando que a \*home\* em um projeto e as funcionalidades em outro criam uma "dependência cíclica".
  - **Proposta de Workaround para Acesso à IA e Navegação**: Como alternativa, o Eduardo Alves Leonardo sugeriu ter um ícone na \*home\* que, ao ser clicado, direcionaria o usuário para uma nova tela dentro do projeto \*platform\* (a tela de IA) que teria o menu e o \*header\*. O Tulio Coelho Lemos Freitas considerou essa sugestão um "bom \*work around\*", já que a tela inicial está travada e não há planos de mexer no menu agora. O plano alternativo inclui ter o ícone na nova página de IA e nas páginas já incorporadas, como \*benefícios\* e \*Pip\*, para permitir o retorno à tela inicial.
  - **\*\*Estratégia de Implementação e Estudo Técnico (\*Spike\*)\*\***: O Andre Da Silva Cardoso sugeriu que a equipe não comece o menu agora devido à grande dificuldade e que, em vez disso, procure uma solução que utilize o menu superior para acessar a IA. Foi decidido reverter as tarefas de "Menu lateral" e "\*Header\* unificado" para \*To Do\* e criar um \*Spike\* para estudar a implementação genérica de um \*Bread Crumb\* para retornar à tela inicial. O Andre Da Silva Cardoso solicitou ao Eduardo Alves Leonardo que ele e a Anais (ou Mateus Alcova) conduzissem o \*Spike\* para buscar uma solução técnica viável para a integração com a IA, mesmo que simples, para garantir uma entrega rápida no Q1.
  - **Próximos Passos e Planejamento de Entregas**: O Andre Da Silva Cardoso planeja usar a semana presencial seguinte para discutir o menu e definir expectativas mais realistas para as entregas de março. O Tulio Coelho Lemos Freitas ressaltou a importância de entregar algo que gere valor, mesmo que simples, e confirmou que o consumo de conteúdo da IA é a parte mais fácil do projeto. O Eduardo Alves Leonardo mencionou que pode ser necessário criar um agente para integrar a IA em alguma aplicação, e uma nova pessoa pode ser focada nesse \*task\*.
  - **Alinhamento sobre Conteúdo da IA e Componentes de Migração**: O Tulio Coelho Lemos Freitas informou que o foco da equipe será a construção de componentes para as migrações que estão ocorrendo (\*Autoeconomia\* e \*Seguros\*) e que isso deve compor o \*backlog\* do Q2. A Tati agendou uma reunião para discussão sobre o \*design\* dos componentes necessários, como a \*ficha de cliente\*, e o mês de março será dedicado ao \*Discovery\* e prototipagem para que as entregas possam começar em abril.
  - **Dúvidas sobre Ficha de Cliente versus Person**: A Erika Miwa Takahama expressou confusão sobre a diferença entre a \*ficha de cliente\* e a \*Person\*, argumentando que todas as informações deveriam estar na \*Person\* para evitar duplicação. O Andre Da Silva Cardoso concordou que não deve haver replicação de informação na \*Creditas\*. O Tulio Coelho Lemos Freitas sugeriu a presença de alguém com conhecimento técnico (como o Mateus ou alguém do time de \*Assets\*) na reunião da tarde para sanar essas dúvidas.

## Próximos passos

- Andre Da Silva Cardoso enviará o board que está criando para Tulio Coelho Lemos Freitas e Igor.
  - Eduardo Alves Leonardo conversará com Anáis e Mateus Alcova, marcando 15 a 30 minutos, para discutir a implementação genérica de crader (Spike BPCT-165) para voltar à tela inicial.
  - Andre Da Silva Cardoso conversará presencialmente na próxima semana para forçar a barra em relação à entrega de março e definir expectativas realistas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=o9Pi66ajvC_uDhnN1kPvDxIXOAIIigIgABgFCA&detailid=standa

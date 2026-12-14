---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-07
datetime_madrid: "2026-04-07 16:35"
datetime_brt: "2026-04-07 11:35"
source: gemini-meet-notes
drive_id: 1dou80DgUCtctE8UPlGI8eUcYrYZcbUncNCzHvGCwoWk
drive_url: "https://docs.google.com/document/d/1dou80DgUCtctE8UPlGI8eUcYrYZcbUncNCzHvGCwoWk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-07_daily-cj-tools-backoffice-platform-squad/gemini-HvGCwoWk.md
raw_id: reu-2026-04-07-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O encontro debateu o design do painel, as atualizações do *Pull Request* e a resolução de desafios processuais na tarefa Saga, resultando na decisão de dividir o trabalho em *PRs* menores para isolamento de aplicações.

**Discussão de Design e Acoplamento**
Levantou-se a sugestão de design para o painel, com preocupações sobre o acoplamento e a funcionalidade de modal. Concordaram em adiar essa discussão para não antecipar o problema.

**Desafios do Processo da Saga**
A tarefa Saga ainda não está funcional devido a problemas de processo e alinhamento com a equipe de *machine learning*, exigindo uma comunicação direta para evitar ineficiências. O time está aguardando uma nova resposta após a 11ª rodada de ajustes para resolver o problema.

**Revisão e Otimização do Código**
As customizações no *PR* de *home* para incorporar 3 *microfrontends* geraram preocupações sobre a inserção de código de alto risco no *backoffice*. Decidiu-se dividir o trabalho em *PRs* menores, um para cada aplicação, para focar na configuração isolada do *proxy*.

## Detalhes

- **Discussão sobre o design do painel e acoplamento**: Aurelio Saraiva levantou uma sugestão sobre o painel, expressando incerteza sobre a sua ideia. A preocupação principal estava relacionada ao acoplamento e à possibilidade de abrir o painel em um modal em outro local, apesar de reconhecer que a funcionalidade básica funcionaria. Eles concordaram que talvez fosse prematuro se aprofundar nesse ponto e que poderiam lidar com isso como um problema futuro.
  - **\*\*Atualizações sobre o \*Pull Request\* (PR) de Nai e a tarefa de Edu\*\***: Kauan Takeda iniciou a discussão sobre o \*PR\* de Naionara Ramos De Maceda, que havia sido submetido para revisão com ressalvas da Thaís e do Aurelio Saraiva no \*backoffice\*. Kauan Takeda também mencionou que André Da Silva Cardoso estava atrasado. Eduardo Alves Leonardo forneceu uma atualização sobre sua tarefa "Saga", que está no que eles consideraram a "11ª rodada", onde eles acharam um problema e o repassaram para o time de \*machine learning\*.
  - **Desafios no Processo da Tarefa "Saga"**: Eduardo Alves Leonardo explicou que a tarefa "Saga" ainda não está funcional, apesar de terem ajustado uma variável que faltava. Eles realizaram uma \*Ceremony\* (C) para tentar uma solução definitiva, mas estão esperando por uma nova resposta, pois o problema parece ser mais de processo e alinhamento do lado do time de \*machine learning\*, onde eles não têm clareza sobre o que é necessário para o projeto funcionar corretamente. Eduardo Alves Leonardo expressou estranheza, pois outros times já estão usando o \*Lengflow\* e outras BUUS, e eles criaram um canal para comunicação direta entre os times, a fim de evitar a comunicação ineficiente de "pombo-correio".
  - **Alocação de Tarefas e Bloqueios**: Eduardo Alves Leonardo retomou uma tarefa secundária (\*subtesk\*) pela manhã e afirmou que ela estava bem adiantada, mas sugeriu que alguém a assumisse se começasse a bloquear novas tarefas para não haver impedimentos. Naionara Ramos De Maceda, no entanto, indicou que, devido aos ajustes que precisou fazer, ela ainda não havia começado essa \*subtesk\*. Kauan Takeda confirmou que a tarefa não estava bloqueada e que era possível prosseguir sem a parte de Eduardo Alves Leonardo, focando na configuração do \*Graph QL\*.
  - **Atualizações de Kauan Takeda e Avisos de Reuniões**: Kauan Takeda informou que estava quase finalizando sua parte, que envolvia a interface de cliente do \*board\*, e que daria para o time revisar o código no mesmo dia. Eles também avisaram que à tarde haveria uma conversa com Seguros para alinhar a arquitetura que está sendo desenvolvida dentro da plataforma \*backoffice\*.
  - **\*\*Revisão do PR de \*Home\* e Otimização do Código\*\***: Aurelio Saraiva levantou preocupações sobre o \*PR\* de \*home\* de Naionara Ramos De Maceda, observando que exigia muitas customizações no \*backoffice\*. O objetivo era discutir a necessidade de todas essas alterações, já que o \*home\* já executa o MDO por já estar configurado. Naionara Ramos De Maceda explicou que isso foi necessário porque três \*microfrontends\* (\*carteiritas\*, \*tarifitas\* e \*closing loance\*) não haviam sido migrados, e \*carteiritas\* deu muito trabalho para funcionar no \*backoffice\*.
  - **\*\*Questões Técnicas sobre a Implementação de \*Carteritas\*\*\***: Aurelio Saraiva e Naionara Ramos De Maceda aprofundaram a discussão no código, especificamente sobre a criação de um arquivo \`carteiretas compact\`, que Naionara Ramos De Maceda criou seguindo a sugestão do \*Copilot\* para fazer a aplicação funcionar, já que as configurações originais estavam sendo ignoradas. Aurelio Saraiva questionou a necessidade dessa customização, sugerindo que as modificações deveriam ser feitas no próprio \*code base\* do \*carteiritas\*, e expressou preocupação com o alto risco de inserir código não compreendido em uma aplicação crítica como o \*backoffice\*.
  - **Decisão sobre a Divisão do Trabalho e Próximos Passos**: Aurelio Saraiva sugeriu que o trabalho fosse dividido em \*PRs\* menores, um para cada aplicação (\*carteiritas\*, \*control long\*, etc.), focando primeiramente em configurar o \*proxy\* para cada um isoladamente. A ideia é fazer com que uma única aplicação funcione corretamente e, em seguida, aplicar o mesmo processo às demais, pois todas são aplicações isoladas. Eles também concordaram que era necessário revisar a dependência do \*Cloud Flare\* no código, pois o sistema deveria depender apenas do \*Auth\* e não criar dependências com serviços externos de segurança.

## Próximos passos

- \[O grupo\] Pesquisa Satisfação: Olhar pesquisa satisfação; completar documento.
  - \[Naionara Ramos De Maceda\] Logar Refatoração: Registrar dependência Cloudflare como refatoração, não bug.
  - \[Naionara Ramos De Maceda\] Dividir PRs: Quebrar PR original em PRs menores, 1 por serviço. Configurar proxy para cada aplicação separadamente.
  - \[Naionara Ramos De Maceda, Aurelio Saraiva\] Analisar Proxy: Investigar motivo da falha na configuração proxy. Determinar substituição de variáveis customizadas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pPYHoii0HlpmPR83ezVVDxIOOAIIigIgABgFCA&detailid=standa

---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-23
datetime_madrid: "2026-03-23 15:18"
datetime_brt: "2026-03-23 11:18"
source: gemini-meet-notes
drive_id: 117S9J6LM7s6nNKYTrP-VPmVRvqLCemu8WVT2QYCt-wc
drive_url: "https://docs.google.com/document/d/117S9J6LM7s6nNKYTrP-VPmVRvqLCemu8WVT2QYCt-wc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-23_daily-cj-tools-backoffice-platform-squad/gemini-2QYCt-wc.md
raw_id: reu-2026-03-23-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O alinhamento estratégico do CJ Tools decidiu priorizar o desenvolvimento paralelo da POC de IA e do visualizador de LAPs para auto equity, permitindo uma entrega inicial focada no valor de negócio.

**Atualização e Código Frontend**
Naionara Ramos De Maceda comparou a tarefa atual com "carteritas", enquanto Kauan Takeda finalizou a tarefa no frontend e enviou um PR, testando a comunicação com o LLM não personalizado Gemini. Erika Miwa Takahama solicitou que o código fosse colocado em staging para testes de resposta do sistema.

**Alinhamento Estratégico CJ Tools**
Andre Da Silva Cardoso confirmou com o diretor Túlio que a POC de IA continuará em desenvolvimento paralelo, apesar da complexidade, e o visualizador de LAPs será focado inicialmente apenas para auto equity. A equipe decidiu que o visualizador de LAPs tem maior valor de negócio e será priorizado caso a POC de IA emperre.

**Escopo e Refinamento Técnico**
A equipe planeja entregar uma Versão 0 do visualizador de LAPs até 6 de abril, exibindo apenas o resultado de um endpoint de LAP, com dados de usuário adicionados posteriormente. Um refinamento técnico foi agendado para o dia seguinte, das 16:00 às 17:00, para melhor definição do trabalho.

## Detalhes

- **Status da Sinusite e Início da Reunião**: Andre Da Silva Cardoso informou que estava lidando com sinusite devido ao calor do Rio de Janeiro e ao uso de ar condicionado. A reunião começou com a presença de Naionara Ramos De Maceda, Andre Da Silva Cardoso e Kauan Takeda, com Erika Miwa Takahama entrando logo em seguida. O grupo decidiu começar, pois Eduardo estava de licença, e mencionaram que era a terceira reunião do dia, sendo ainda segunda-feira.
  - **Atualizações sobre Tarefas e Código**: Naionara Ramos De Maceda mencionou que puxou a tarefa de "tarefitas" e observou que o projeto é muito semelhante a "carteritas", sugerindo que a mesma solução pode ser aplicada. Kauan Takeda relatou ter finalizado uma tarefa pela manhã, enviando um Pull Request (PR) para revisão, e está trabalhando em outra, que seria a última no \*front\*. Essa tarefa em andamento permitiria a comunicação com um Large Language Model (LLM) não personalizado, como o Gemini, e eles planejam testar isso.
  - **Discussão sobre Staging e Testes**: Erika Miwa Takahama perguntou se o código seria colocado em \*staging\* para que ela pudesse testar e ver como o sistema responde, mesmo sabendo que a LLM não é personalizada para a equipe. Kauan Takeda afirmou que provavelmente colocaria em \*staging\* e enviaria o ID. Andre Da Silva Cardoso fez uma observação casual sobre o corte de cabelo de Kauan Takeda.
  - **Alinhamento Estratégico do Projeto CJ Tools**: Andre Da Silva Cardoso comunicou que buscou orientação sobre a direção do CJ Tools, conversando com o diretor, Túlio, devido à frustração com as múltiplas expectativas sobre o que o CJ deveria fazer. A decisão foi que a Prova de Conceito (POC) de IA deve continuar sendo desenvolvida em paralelo, apesar de ser mais complexa do que o esperado. O visualizador de LAPs também deve ser desenvolvido em paralelo, mas será focado inicialmente apenas para o pessoal de \*auto equity\*, já que no momento não pode ser 100% agnóstico.
  - **Definição de Responsabilidades e Próximos Passos**: Andre Da Silva Cardoso indicou que, com o retorno de Eduardo no dia seguinte, a equipe precisará se dividir para trabalhar na POC de IA e no visualizador de \*auto equity\*. O plano é definir, até a Daily do dia seguinte ou na parte da tarde, quem continuará com a POC de IA e quem trabalhará no visualizador. Erika Miwa Takahama questionou se seria iniciada uma \*spike\* ou se iriam direto para tarefas, sugerindo um refinamento técnico prévio.
  - **Esclarecimento sobre a Complexidade da POC de IA e o Visualizador de LAPs**: Andre Da Silva Cardoso reforçou para Tulio Coelho Lemos Freitas que a POC de IA se mostrou mais complexa do que o esperado, exigindo a criação de um assistente próprio, o que foi corroborado por outras pessoas que já usaram a tecnologia. Em relação ao visualizador de LAPs, o time decidiu focar no pessoal de \*auto equity\* porque eles são os únicos com a nova estrutura, embora o time de seguros já estivesse manifestando interesse. Erika Miwa Takahama explicou que a equipe de seguros vai criar o próprio visualizador deles devido à estrutura do \*back-end\* de \*low application\* não estar preparada para seguros, um alinhamento que havia sido feito com a equipe deles.
  - **Alinhamento com a PM de Seguros e Status da POC de IA**: Tulio Coelho Lemos Freitas concordou com o plano, ressaltando a necessidade de alinhar com Natalie, a PM de seguros, que eles serão responsáveis pela criação das LAPs de seguros. Andre Da Silva Cardoso confirmou que Natalie tinha conversado com a equipe na sexta-feira. Tulio Coelho Lemos Freitas destacou que a POC de IA, apesar de sua complexidade e da burocracia, ainda está no radar para ser executada.
  - **Priorização da Entrega do Visualizador de LAPs**: Erika Miwa Takahama levantou preocupações sobre a data limite de 6 de abril para a entrega do visualizador de LAPs, considerando a necessidade de paralelizar o trabalho com a POC de IA. Andre Da Silva Cardoso sugeriu que seria possível entregar uma "versão mongoloide" (V0) do visualizador, que envolveria apenas bater em um \*endpoint\* de LAP e exibir o resultado no design. A equipe planeja adicionar gradualmente dados de usuário e histórico em versões posteriores.
  - **Escopo e Próxima Prioridade para o Visualizador**: Erika Miwa Takahama lembrou que já existe uma ordem definida para o visualizador, incluindo tela de busca, resumo (dados da proposta) e histórico. Tulio Coelho Lemos Freitas confirmou que a parte do histórico seria uma versão inicial mais simples (V0). Andre Da Silva Cardoso propôs que se a POC de IA continuar emperrada, o foco será totalmente transferido para o visualizador de LAPs, pois ele tem maior valor de negócio, conforme indicado pelo Maçã.
  - **Planejamento de Refinamento Técnico e Próximos Passos**: Kauan Takeda sugeriu que um refinamento técnico fosse agendado para o dia seguinte (terça-feira) para obter uma visão mais clara do trabalho. Andre Da Silva Cardoso tentou agendar esse refinamento, movendo o \*one-on-one\* com Kauan Takeda para quarta-feira, e planejou o refinamento técnico para amanhã, entre 16:00 e 17:00. Andre Da Silva Cardoso estabeleceu a Naionara Ramos De Maceda, Kauan Takeda e Erika Miwa Takahama como participantes obrigatórios e Tulio Coelho Lemos Freitas como opcional para o refinamento.
  - **Confirmação da Priorização e Flexibilidade de Datas**: Tulio Coelho Lemos Freitas concordou que o Plano A é manter o desenvolvimento da POC de IA e do visualizador em paralelo, mas confirmou que a data de entrega da POC de IA pode ser estendida, mesmo além de 6 de abril, em favor da priorização do visualizador. A data para a POC de IA pode se estender até 15 de abril, se necessário.

## Próximos passos

- Erika Miwa Takahama e Kauan Takeda se avisarão sobre quando o projeto for para staging para que Erika Miwa Takahama possa dar uma olhada e mexer lá.
  - Tulio Coelho Lemos Freitas irá alinhar com Natalie que a equipe dela será responsável pela criação das laps de seguros.
  - Kauan Takeda e Andre Da Silva Cardoso marcarão o refinamento técnico para amanhã, com Andre Da Silva Cardoso remarcando seu one-on-one com Kauan Takeda para quarta-feira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=LK6b-gNq2eU3zFG_bzlcDxIOOAIIigIgABgFCA&detailid=standa

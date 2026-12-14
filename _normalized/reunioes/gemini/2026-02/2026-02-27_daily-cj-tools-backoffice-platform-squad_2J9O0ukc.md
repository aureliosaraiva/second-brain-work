---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-02-27
datetime_madrid: "2026-02-27 15:26"
datetime_brt: "2026-02-27 11:26"
source: gemini-meet-notes
drive_id: 14I_JILTG6J9IOqrStWJzx4ve3xVqWCeNPXd2J9O0ukc
drive_url: "https://docs.google.com/document/d/14I_JILTG6J9IOqrStWJzx4ve3xVqWCeNPXd2J9O0ukc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas]
absent: [Erika Miwa Takahama, Gabriel Mocelin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-27_daily-cj-tools-backoffice-platform-squad/gemini-2J9O0ukc.md
raw_id: reu-2026-02-27-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas discutiram ceticamente o planejamento matinal de priorização no Jira devido à burocracia, enquanto Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas decidiram prosseguir a reunião sem Eduardo Alves Leonardo, focando no acompanhamento de tarefas. Naionara Ramos De Maceda atualizou sobre a migração do C, mencionando a dinamização de códigos *hardcoded* e a expectativa de finalização da implementação na próxima semana, enquanto Mariana Munari Sampaio informou que ainda está analisando a integração da Mari unificada e será transferida para o time da Auto, sendo substituída por Kauan Taqueda. Andre Da Silva Cardoso, Eduardo Alves Leonardo e Tulio Coelho Lemos Freitas concordaram em focar no *header* e em uma Prova de Conceito (POC) de IA, deixando o menu lateral de lado por demandar muito tempo, o qual Tulio Coelho Lemos Freitas planeja discutir com Maçã junto com a necessidade de detalhamento de negócios para as LAPs e a componentização das migrações de Auto. Tulio Coelho Lemos Freitas mencionou as demandas do portal de operações (telas da Zorro) e expressou preocupação com a falta de dedicação ao CJ Tools devido às suas responsabilidades em Communication, informando que as lideranças (Carol Gansv, Gabi, Igor, Marcos Mazuk, e Renato, que levará o assunto a Forcano) estão cientes da necessidade de um novo PM para o CJ Tools.

## Detalhes

- **Priorização e Burocracia**: Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas discutiram uma reunião de planejamento matinal focada na priorização e no gerenciamento do fluxo de trabalho no Jira, que envolveria muita burocracia. Eles expressaram ceticismo sobre a eficácia de colocar pessoas em uma sala para definir prioridades, pois isso envolveria debates sobre quem é mais importante, o que provavelmente não funcionará. Tulio Coelho Lemos Freitas argumentou que o mapeamento de dependências não deve ser feito de forma síncrona e que esse processo é mais orgânico do que uma decisão tomada em uma única reunião.
  - **Acompanhamento de Eduardo e Próximos Passos**: Andre Da Silva Cardoso notou que Eduardo Alves Leonardo havia se ausentado para levar seu filho ao médico e sugeriu iniciar a reunião sem eles para não atrasar a todos, pois não queriam pressionar o Eduardo a se apressar. Eles decidiram continuar com os itens de pauta e acompanhar o progresso das tarefas pendentes.
  - **Atualização da Migração do C**: Naionara Ramos De Maceda relatou que, durante a montagem das \*pull requests\*, identificou partes que estavam \*hardcoded\* para o ambiente de \*staging\* e agora estava trabalhando para dinamizar essa seção, evitando erros em produção. Eles também conseguiram duas pessoas que usam o sistema normalmente para realizar testes no \*backend\*, e a expectativa é que a implementação possa ser finalizada na próxima semana.
  - **Análise da Integração da Mari Unificada**: Mariana Munari Sampaio informou que ainda está analisando como realizar a integração da Mari unificada, após o Eduardo Alves Leonardo ter postado sobre o SLE no grupo e o pessoal ter sugerido algumas ideias. Como não houve resposta ao pedido de um exemplo de como fazer a integração, Mariana Munari Sampaio planeja conversar com o Eduardo Alves Leonardo quando eles chegarem para discutir as etapas seguintes, já que as duas partes parecem estar interligadas.
  - **Mudança de Time de Mariana Munari Sampaio**: Andre Da Silva Cardoso comunicou que Mariana Munari Sampaio será transferida para o time da Auto, mas que lhes foi solicitado para que finalizassem a história em que já tinham trabalhado bastante. O substituto da Mariana Munari Sampaio no time será Kauan Taqueda, que é mais focado em \*frontend\* e deve ajudar nas integrações da \*home\*.
  - **Discussão sobre o Header e o Menu Lateral**: Andre Da Silva Cardoso sugeriu que seria mais produtivo se concentrar em fazer o \*header\* e uma Prova de Conceito (POC) de IA, ignorando o menu todo por um tempo, pois desenvolver o menu lateral demandaria muito tempo. Eduardo Alves Leonardo comentou que não encontrou uma forma viável de implementar o menu como havia sido sugerido pelo Aurélio, especialmente na tela inicial. Tulio Coelho Lemos Freitas concordou em deixar o menu de lado e focar na tela inicial e na POC da IA, preparando a casa para essa implementação.
  - **Alinhamento sobre a POC de IA e o Menu Lateral**: Tulio Coelho Lemos Freitas planeja cobrar o Maçã sobre o menu lateral, pois Maçã parece acreditar que o time já está trabalhando nisso, e discutir a complexidade do assunto. A necessidade de quem está solicitando a POC da Lapa, que veio do Maçã e tem a Creditas como cliente, foi destacada, e Andre Da Silva Cardoso planeja trazer esse ponto para a reunião de lideranças da BU com Maçã e Ronaldo. O objetivo é que essa reunião forneça a informação necessária para tomar uma decisão sobre o menu lateral e dar seguimento ao trabalho.
  - **Necessidade de Detalhamento de Negócios para as LAPs**: Tulio Coelho Lemos Freitas destacou que qualquer trabalho nas LAPs, especialmente se o menu lateral for cancelado, precisa de um detalhamento de negócios mais sólido, incluindo requisitos, prioridades de BU e valor gerado. O trabalho não pode ser baseado apenas na ideia do Maçã sem validação e é necessário definir um cliente inicial e uma versão mínima esperada. Se Maçã decidir cancelar o menu lateral e seguir com as LAPs, ele precisará fornecer esses detalhes para evitar que o time tenha que fazer o trabalho de descoberta por conta própria.
  - **Componentização e Migrações de Auto**: Tulio Coelho Lemos Freitas pediu que Andre Da Silva Cardoso trouxesse ao Maçã a questão da componentização das migrações de Auto, que está no radar, mas ainda não está materializada e não tem demanda clara. Eles concordaram que não se deve despriorizar o menu lateral para iniciar um trabalho de componentização que ainda está na fase de descoberta, pois isso resultaria em correr sem saber para onde ir.
  - **Telas da Zorro e Desafios de PM de Tulio Coelho Lemos Freitas**: Tulio Coelho Lemos Freitas mencionou a demanda de incorporar telas da Zorro no portal de operações de forma embutida como outro item pendente no radar. Tulio Coelho Lemos Freitas revelou que, como PM de CJ Tools e de Communication, as responsabilidades de Communication, que envolvem muitos \*stakeholders\* e diversas reuniões de alinhamento e planejamento, consomem 90% a 95% do seu tempo.
  - **Falta de Dedicação ao CJ Tools e Necessidade de um Novo PM**: Tulio Coelho Lemos Freitas expressou preocupação porque a falta de dedicação ao CJ Tools está gerando impactos como desalinhamentos e indefinições, como a do menu lateral. Eles afirmaram que a liderança já reconheceu que a situação não é sustentável e que há a necessidade de um novo PM dedicado ao CJ Tools para dar vazão às demandas e planejar o próximo trimestre, já que o produto pode crescer muito no H2. A solução mais lógica, na perspectiva de Tulio Coelho Lemos Freitas, seria trazer um PM novo ou um de outra \*value stream\* que esteja mais tranquilo.
  - **Status da Decisão Estratégica**: Tulio Coelho Lemos Freitas informou que as lideranças, incluindo Carol Gansv, Gabi, Igor e o VP de Produto Marcos Mazuk, estão cientes da situação e buscando uma solução. O Renato disse que levaria o assunto para o Forcano para definir se o CJ Tools é relevante e se deve ser priorizado. Tulio Coelho Lemos Freitas garantiu que continuará contribuindo com o possível e sendo transparente sobre sua dedicação limitada, e Andre Da Silva Cardoso afirmou que irá abordar o assunto com Maçã no mesmo dia.

## Próximos passos

- Mariana Munari Sampaio irá terminar a história atual antes de mudar de time.
  - Eduardo Alves Leonardo irá começar a analisar a POC da IA e pausar a questão do menu lateral.
  - Andre Da Silva Cardoso irá conversar com o Maçã sobre a complexidade da demanda do menu lateral e sobre a componentização das migrações de autoecos para o Q2, dada a falta de definição das BUs.
  - Andre Da Silva Cardoso irá obter informações com o Maçã, antes da reunião de lideranças, sobre o detalhamento e alinhamento da demanda das LAPIs, para definir os próximos passos.
  - Andre Da Silva Cardoso irá trazer para o Maçã a questão da falta de dedicação do Túlio Coelho Lemos Freitas em CJ Tools devido ao foco em communication, para endossar a necessidade de uma decisão sobre o PM de CJ Tools.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xctBvOubaURGJ7Cqd_JnDxIXOAIIigIgABgFCA&detailid=standa

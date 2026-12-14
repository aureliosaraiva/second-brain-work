---
title: "[Weekly] - User Account tática"
date: 2026-03-23
datetime_madrid: "2026-03-23 14:25"
datetime_brt: "2026-03-23 10:25"
source: gemini-meet-notes
drive_id: 1hV9FtsnSDXME8TLmxJUWLWH-qRFz198-Dxz_8V0mf40
drive_url: "https://docs.google.com/document/d/1hV9FtsnSDXME8TLmxJUWLWH-qRFz198-Dxz_8V0mf40/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Daniely Luz Santos, Erika Miwa Takahama, Lucas Souza, Rudolfo Borges Oliveira]
absent: [Eduardo Costa, Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-23_weekly-user-account-tatica/gemini-_8V0mf40.md
raw_id: reu-2026-03-23-weekly-user-account-tatica
---

# [Weekly] - User Account tática

## Resumo

A reunião cobriu preocupações com a implementação ABL por Aurélio, seguido pela necessidade de alinhar o planejamento do Q2 em torno de Vistoria e melhorias no OTP.

**ABL, Polling e Requisitos de Segurança**
Rudolfo levantou preocupações sobre Aurélio rejeitar a abordagem de polling, decidindo por ABL, que é difícil de obter a tempo devido aos requisitos de segurança. A equipe decidiu prosseguir com a abordagem de polling para usuários atuais, pois a troca para ABL levaria 2 semanas ou menos, o que é um esforço de risco aceitável.

**Gargalo de Decisão em Aurélio**
Preocupações foram compartilhadas com a liderança sobre Aurélio ser um potencial gargalo nas decisões, reconhecendo-o como um ponto único de falha. A liderança se comprometeu a trabalhar com Aurélio para promover um trabalho mais assíncrono e criar documentação de orientação para a equipe.

**Planejamento e Prioridades do Q2**
Os 3 principais temas para o Q2 são Vistoria, melhorias no OTP, e edição de dados, sendo priorizados na ordem de dados bancários, dados adicionais, OTP e Vistoria. A liderança concordou em focar primeiro no Auto, adiando o trabalho de discovery com o Home para o Q3.

## Detalhes

- **Discussão Matinal e Rotinas de Exercício**: O início da reunião foi marcado por conversas leves sobre rotinas matinais, incluindo o consumo de café e a prática de exercícios. Lucas Souza mencionou que tem aderido à academia pela manhã e concorda que isso fornece energia, apesar de ter sido inicialmente resistente à ideia. Andre Da Silva Cardoso e Lucas Souza discutiram que o exercício é frequentemente chato, com Andre preferindo se exercitar no horário de almoço ou pela manhã, notando que o exercício funciona melhor em casa para eles.
  - **Segurança e Infraestrutura para Exercício ao Ar Livre**: O tópico da prática de exercícios estendeu-se para preocupações com a segurança ao ar livre, com Lucas Souza destacando os riscos de correr na rua em Cotia, devido ao que eles chamaram de motoristas "barbeiros". Andre Da Silva Cardoso apoiou essa preocupação, mencionando incidentes graves relatados no Rio de Janeiro envolvendo motoristas e pedestres ou ciclistas. A discussão também abordou a ineficácia das ciclovias, que frequentemente são mal planejadas ou usadas indevidamente, tornando-se "motociclovias" ou parando abruptamente em cruzamentos.
  - **Preocupações com a Decisão do Aurélio sobre a Implementação ABL**: Rudolfo Borges Oliveira levantou a preocupação de que Aurélio pudesse rejeitar a abordagem de \*polling\* para a implementação, favorecendo a ABL, apesar das dificuldades conhecidas em obter a ABL em tempo hábil devido a requisitos de segurança, permissões e \*tokens\*. A equipe discutiu que, embora a ABL seja essencial para a escalabilidade, o \*polling\* seria suficiente para os poucos usuários atuais e permitiria que a arquitetura fosse validada antes de uma transição para a ABL. Rudolfo Borges Oliveira afirmou que a troca do \*polling\* para a ABL não seria complexa e levaria cerca de duas semanas de trabalho ou menos.
  - **Estratégias de Comunicação com o Aurélio**: Foi sugerido a Rudolfo Borges Oliveira que ressuscitasse o tópico no canal Prodtech, resumindo os pontos acordados com outras pessoas e então pedindo a definição final de Aurélio, para agilizar a decisão. Andre Da Silva Cardoso e Rudolfo Borges Oliveira identificaram três pontos a serem resolvidos: a preocupação com a ABL, a necessidade de ter ou não um componente \*backend\*, e a persistência de dados (seja por um \*endpoint\* ou um evento Kafka).
  - **Discussão sobre o Potencial de Aurélio se Tornar um Gargalo**: Andre Da Silva Cardoso compartilhou preocupações levantadas com a liderança sobre Aurélio ser um potencial gargalo na centralização de decisões, especialmente devido aos compromissos pessoais e a possibilidade de se tornar um ponto único de falha. A liderança concordou que ele é atualmente um ponto único de falha, mas se comprometeu a trabalhar com ele para promover um trabalho mais assíncrono e criar documentação de orientação para a equipe.
  - **Considerações sobre o Volume de Usuários no Marco 2 e a Implementação ABL**: Erika Miwa Takahama perguntou se o volume esperado de usuários no Marco 2 (nova estrutura de autoelevação) exigiria uma implementação imediata da ABL. Lucas Souza confirmou que o volume aumentaria e que seria necessário incluir a componente de dados bancários no planejamento do Q2, mesmo que o ABL já exista e o trabalho para mudar de \*polling\* para ABL fosse relativamente rápido.
  - **Visão Geral do Planejamento do Q2 e Priorização de Temas**: Lucas Souza delineou os três principais temas do Q2: Vistoria, melhorias no OTP (trocar \*passwordless\* pela nova estrutura) e a possibilidade de edição de dados. Eles propuseram dedicar um mês para cada tema para evitar otimismo excessivo nas estimativas, e mencionaram que ajustes menores, como a mudança do OTP, seriam incluídos no pacote de trabalho.
  - **Necessidade de Focar no Auto e na Necessidade de "Gordura" no Planejamento**: Andre Da Silva Cardoso alertou que o Q2 será o primeiro trimestre completo de reorganização, o que pode levar a um aumento de demandas de outros times que agora estão alinhando processos e descobrindo novas necessidades. Lucas Souza concordou, mas afirmou que a liderança já alinhou o foco no Auto primeiro, com o trabalho de \*discovery\* com o Home planejado para o Q3. Eles notaram que, a princípio, o \*board\* de dependências não mapeava iniciativas que dependiam do time deles, mas ressaltaram que a evolução do Auto depende do componente de vistoria.
  - **\*\*Estrutura Proposta para o \*Roadmap\* e Próximos Passos\*\***: Lucas Souza sugeriu que a ordem de priorização deveria ser: finalizar os dados bancários, abordar os dados adicionais, depois trocar o \*passwordless\* no OTP, e só então focar na Vistoria. A equipe planeja começar o \*discovery\* para Vistoria imediatamente. Rudolfo Borges Oliveira confirmou que as dependências técnicas entre os componentes do time deles são mínimas, exceto pela dependência com a criação do \*endpoint\* de autenticação.
  - **Ajustes no Planejamento Devido a Férias**: Rudolfo Borges Oliveira informou que eles estarão de férias em meados de junho, solicitando que o planejamento considere essa ausência. Andre Da Silva Cardoso também anunciou que estará ausente por uma semana em abril, e Lucas Souza se comprometeu a garantir que as definições técnicas importantes sejam concluídas antes das férias de Rudolfo Borges Oliveira. Lucas Souza finalizou informando que fará um rascunho do \*roadmap\* e o compartilhará com a equipe .

## Próximos passos

- Rudolfo Borges Oliveira e Lucas Souza farão a ressurreição da thread com o Aurélio, mencionando os pontos discutidos e a decisão de seguir com o pulling.
  - Lucas Souza precisará incluir a componente de dados bancários e a inclusão no JIRA da troca do OTP do Passwordless na priorização do Q2.
  - Lucas Souza levará o planejamento do Q2 (Auto e Seguros) na reunião de quinta-feira com todo o time de produto de modernização.
  - Lucas Souza gastará tempo esta semana para identificar os campos necessários para dados adicionais e alinhará com Erika Miwa Takahama o desenho da jornada.
  - Lucas Souza fará um ping no Zanon na thread do JIRA vinculada para pedir uma estimativa de quando a criação do endpoint vai rolar.
  - Lucas Souza colocará uma linha 'férias Rudolfo' no planejamento para que a equipe tenha as definições técnicas antes das férias de Rudolfo Borges Oliveira.
  - Lucas Souza fará um rascunho da visão do Roadmap e compartilhará com a equipe para alinhamento.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8iQWhxrgG-IeeKVE9XDEDxIOOAIIigIgABgFCA&detailid=standa

---
title: Novo AE - crédito
date: 2026-03-31
datetime_madrid: "2026-03-31 21:07"
datetime_brt: "2026-03-31 16:07"
source: gemini-meet-notes
drive_id: 173EK1JlrDaT92LlKVbKxrChnz3QtVtU8JLnbSAsgW38
drive_url: "https://docs.google.com/document/d/173EK1JlrDaT92LlKVbKxrChnz3QtVtU8JLnbSAsgW38/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Gabriela Marques, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Tega, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Aurelio Saraiva, Luccas Speranzini]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-31_novo-ae-credito/gemini-bSAsgW38.md
raw_id: reu-2026-03-31-novo-ae-credito
---

# Novo AE - crédito

## Resumo

Reavaliação do prazo de entrega para dia 6 levou a uma decisão de retornar ao Plano A, utilizando o driver da Transunion, com o compromisso de escalar e monitorar de perto o fornecedor.

**Estratégia e Prazo de Entrega**
A equipe debateu o prazo de entrega para o dia 6 e a mudança na estratégia de implementação, onde a priorização do prazo sobre a preparação dos drivers estava sendo reavaliada. O Plano B, que geraria retrabalho para o time de motores para cumprir o prazo, foi inicialmente considerado, mas a diferença de dias para o Plano A se mostrou pequena.

**Decisão Final e Ação**
A decisão final foi seguir com o Plano A, utilizando o driver da Transunion, com a equipe se comprometendo a buscar um comprometimento maior do fornecedor e paralelizar o máximo de trabalho possível. A entrega mínima esperada para o dia 6 é a implementação de um lead de perfil ouro em produção.

**Ganhos da Nova Arquitetura**
Os maiores ganhos da nova arquitetura são a reconstrução da Creditas em uma plataforma única, viabilizando a multicanalidade, a visão centralizada do usuário e a capacidade de integrar agentes. A nova engine centralizada permitirá exportar métricas detalhadas para o process mining, identificando gargalos no processo.

## Detalhes

- **Alinhamento Inicial de Prazo e Estratégia de Implementação**: Gustavo De Paschoa Nolasco De Castro iniciou a reunião questionando o prazo de entrega para o dia 6. O grupo discutiu a possibilidade de não seguir com a implementação via \*driver\*, uma abordagem que havia sido planejada na semana anterior, mas que agora parecia estar sendo reavaliada, com o prazo sendo priorizado. Essa mudança de visão, onde o prazo é mais importante do que ter os \*drivers\* prontos, foi atribuída a Aurélio, e a equipe buscaria confirmar a origem dessa decisão.
  - **Impacto da Mudança de Estratégia nos Esforços de Desenvolvimento**: A mudança de estratégia implica que a equipe precisará buscar os dados da fonte (LAP e Personal) para enviar às três novas políticas (AC, renda e residência). Gustavo De Paschoa Nolasco De Castro confirmou que, seja via \*driver\* ou via requisição, o esforço para a equipe é muito semelhante, estimado em cerca de três dias. A única diferença seria a origem dos dados.
  - **Reconfirmação do Prazo de Entrega e Dependência do Fornecedor**: Renan Santos resumiu que o prazo para o dia 6 é provável que não seja alcançado caso dependam da entrega do \*driver\* pela Transunion. O prazo oficial da Transunion para o desenvolvimento do \*driver\* é de 10 dias, e mesmo que tentem entregar antes, é incerto. O \*driver\* representa a versão ideal onde as políticas buscam os dados diretamente.
  - **Decisão e Risco de Retrabalho com o Plano B (Priorização do Prazo)**: Para não impactar o prazo do dia 6, a equipe definiu que continuará enviando os dados para que o time de motores os consuma, ajustando apenas a nomenclatura para simplificar a futura conexão com o \*driver\*. Essa decisão implica um trabalho adicional para o time e para o time de motores, que será feito em uma fase posterior. Andre Sanches Baliulevicius expressou concordância com a perseguição do prazo, mas notou que o Plano B geraria trabalho dobrado para a área de motores.
  - **Análise da Incerteza do Prazo da Transunion**: Um dos motivos para a adoção do Plano B (enviar os dados diretamente) é a falta de uma data firme da Transunion, que poderia causar atrasos de 7 ou 8 dias, e com possíveis erros, estender o prazo para o dia 15. Gustavo De Paschoa Nolasco De Castro reforçou que a perda do prazo do dia 6 era um risco, pois envolveria desenvolvimento e refatoração das políticas por motores.
  - **Definição da Entrega para o Dia 6**: A entrega projetada para o dia 6 é a implementação de um \*lead\* em produção, do perfil ouro, ponta a ponta na nova esteira de análise de crédito. Gustavo De Paschoa Nolasco De Castro estimou que, mesmo começando o desenvolvimento imediatamente, a entrega poderia ocorrer apenas no final do dia 6, ou seja, dia 7.
  - **Discussão sobre o Custo de Retrabalho (Plano B) versus o Atraso (Plano A)**: Andre Sanches Baliulevicius levantou preocupações sobre o Plano B dobrar o trabalho da área de motores, requerendo novos testes. Tatiana Nogueira sugeriu que, se o Plano A (com o \*driver\*) levasse até 17 de abril (considerando gordura de prazo da Transunion), enquanto o Plano B levaria até 7 ou 8 de abril, o Plano B ainda seria preferível. Renan Santos observou que a diferença de dias entre as duas abordagens, mesmo considerando a priorização, estava se tornando muito pequena.
  - **Priorização de Tarefas e Testes Integrados**: Renan Santos explicou que o time está priorizando o desenvolvimento para ter a esteira funcional em \*stage\*, o que significa que o desenvolvimento relacionado a políticas está sendo deixado para depois. Para que motores comece o trabalho (estimado em 3 dias), a equipe de Renan Santos precisaria priorizar as políticas, o que impactaria o teste integrado interno planejado para amanhã.
  - **Teste Integrado e Risco de Surpresas Futuras**: O teste planejado para amanhã é mais focado na orquestração da esteira e não incluirá todas as novas políticas, o que pode levar a surpresas no momento do fluxo integrado 100%. Tatiana Nogueira sugeriu manter o foco atual e realizar o teste amanhã, pois surpresas ali poderiam invalidar o prazo do dia 6 de qualquer forma.
  - **Confirmação do Prazo Mínimo de Entrega**: Renan Santos estimou que, mesmo priorizando políticas e fechando os \*inputs\* na mesma semana, o prazo mínimo para a entrega final seria o dia 9. Com apenas um dia de diferença entre o Plano A (com \*driver\*) e o Plano B (sem \*driver\*) (dia 9 \*versus\* dia 10-13), a equipe preferiu seguir com a solução direta com o \*driver\* (Plano A), voltando atrás na decisão anterior.
  - **Busca por Data Firme da Transunion e Próximos Passos**: Flávio Costa Schechter informou que a equipe buscaria uma data de entrega mais formalizada da Transunion, aproveitando um momento de renegociação contratual, e sugeriu reagendar a discussão. Gustavo De Paschoa Nolasco De Castro reportou uma comunicação da Transunion indicando que os \*drivers\* seriam entregues até o meio da próxima semana. A equipe decidiu que Tatiana Nogueira, Andre Sanches Baliulevicius e outros (Ronaldo Dias e Renan Santos) fariam uma reunião à tarde para alinhar os cenários com Lucas.
  - **Definição da Estratégia Final**: A decisão final foi de seguir com o Plano A (usando o \*driver\*) e tentar paralelizar o máximo de trabalho possível, além de acompanhar diariamente a Transunion. Andre Sanches Baliulevicius se comprometeu a escalar o pedido de um comprometimento maior da Transunion.
  - **Análise dos Ganhos da Nova Arquitetura**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou como o impacto da nova arquitetura seria medido além da redução no número de políticas (de 14 para 7 ou 8). Eduardo Maçan explicou que o maior ganho é a reconstrução da Creditas em uma plataforma única, viabilizando a multicanalidade, a visão centralizada do usuário e a capacidade de integrar agentes. O foco é no médio e longo prazo, para escala de 2027 em diante.
  - **Estratégias de Garantia e Avanço em Plataformas**: Andre Sanches Baliulevicius mencionou que, ao mudar ou realizar grandes alterações em uma plataforma, o foco inicial é garantir que o estado atual (asis) seja mantido, assegurando que o novo sistema atenda às mesmas regras e funcionalidades existentes. Esse passo inicial é crucial, pois, embora não pareça ter impacto imediato, permite avançar significativamente depois que a equivalência é confirmada. Ronaldo Dias reforçou que essa abordagem de garantia é muito comum e permitirá sentir mais os efeitos das mudanças, especialmente em produtos como "home", que poderão aproveitar componentes generalistas criados para "auto".
  - **Visão Unificada do Cliente e Desafios de Risco**: Ronaldo Dias destacou que, na Creditas, a experiência atual faz com que o cliente, ao entrar em um produto, não exista necessariamente para outro, resultando em cadastros separados e uma falta de visão unificada dos dados do cliente entre os produtos. Andre Sanches Baliulevicius complementou que essa fragmentação é alarmante para a área de risco, pois dificulta a visão unificada de risco do cliente, impedindo a automação e exigindo decisões manuais e pesquisas em diferentes sistemas. A nova arquitetura visa resolver esse desafio de estruturas apartadas que não se comunicam integralmente, buscando a transparência observada em outras instituições.
  - **Reutilização de Drivers e Multicanalidade**: Gustavo De Paschoa Nolasco De Castro aproveitou para explicar que os drivers em construção já estão sendo pensados para multicanalidade, o que significa que os mesmos drivers criados para "auto" poderão ser reutilizados para consultas básicas em outros produtos futuros, como "home". Essa reutilização será um ganho percebido pelos times de tecnologia, pois eles serão responsáveis por construir essas integrações e poderão reutilizar informações básicas (default) do cliente em diferentes BUs.
  - **Integração de Agentes de IA e APIs Fundacionais**: Fernando Guimaraes De Andrade Ferreira Dos Santos buscou esclarecer se os "agentes" mencionados seriam componentes soltos para uso em qualquer parte da esteira, e Eduardo Maçan respondeu que os agentes de IA não estão no escopo imediato de construção, mas que são necessárias APIs para habilitá-los. Atualmente, a implementação exigiria que cada agente de IA se integrasse a quatro plataformas distintas, o que adiciona uma complexidade e dificuldade de implementação significativas. O trabalho fundacional desta nova arquitetura é crucial para simplificar essas integrações e permitir que a Creditas expanda para outros produtos de forma mais fácil e com maior colaboração entre desenvolvedores.
  - **Benefícios da Nova Arquitetura e Orquestração da Esteira**: Eduardo Maçan enfatizou que a nova arquitetura é um trabalho fundacional de grande importância para a Creditas, pois, entre outros benefícios, facilitará a contribuição de desenvolvedores de um produto para outro e unificará a compreensão sobre o funcionamento da Creditas. Marcelo Rodrigues (Marcelinho) acrescentou que haverá uma facilidade muito maior na orquestração da esteira e na mudança de etapas do processo, visto que a experiência se torna toda desconectada e com gestão centralizada. A revisão de políticas e o desacoplamento da política da experiência também permitirão paralelizar processos, como solicitar documentos enquanto o cliente espera o término de outra fase, otimizando o tempo.
  - **Centralização de Dados e Métricas de Processos**: Marcelo Rodrigues (Marcelinho) informou que a nova \*engine\* centralizada e padronizada de processos permitirá exportar cada passo de cada \*lead\* para o \*process mining\*, que analisará e identificará gargalos no processo. Essa análise fornecerá métricas para identificar e solucionar problemas em etapas demoradas do \*lead\*, permitindo a melhoria contínua do processo. Eduardo Maçan e Marcelo Rodrigues (Marcelinho) concluíram que, embora seja um grande trabalho técnico, a motivação principal não é o ganho técnico, mas o impacto e os benefícios que emergem com a padronização e a nova arquitetura.

## Próximos passos

- \[Gustavo De Paschoa Nolasco De Castro\] Ligar Bruna: Ligar para Bruna, contato TransUnion, entender esforço/cronograma entrega drivers.
  - \[Flávio Costa Schechter\] Formalizar Prazo: Tentar obter prazo entrega TransUnion formalizado por meio email.
  - \[Tatiana Nogueira\] Alinhar Aurélio: Alinhar com Aurélio sobre extensão prazo manhã seguinte.
  - \[Tatiana Nogueira\] Agendar Reunião: Agendar reunião tarde para discutir novo prazo entrega com stakeholders chave.
  - \[Andre Sanches Baliulevicius\] Ligar TransUnion: Ligar TransUnion solicitar comprometimento maior entrega driver.
  - \[Eduardo Costa\] Enviar Planilha: Reenviar planilha contendo nomes campos TransUnion.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=301tL9pYCKDxwKz_pKIZDxIWOAIIigIgABgFCA&detailid=standa

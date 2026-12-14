# **ð Observações**  

 jul. 3, 2026

## **GT Estratégico Novo AE**

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Fabio Zveibil~~](mailto:fabio.zveibil@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Andre Sanches Baliulevicius~~](mailto:andre.sanches@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Renato Gonçalves~~](mailto:renato.goncalves@creditas.com.br) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com)

Anexos [GT Estratégico Novo AE](https://calendar.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjA3MDNUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit)

  
  

### **Resumo**

Reunião de transição de trimestre alinhou entregas técnicas e prioridades estratégicas para escalar a originação de crédito.  
  
**Transição e marcos técnicos**  
O cronograma do segundo marco foi estendido para 13 de julho devido a desafios na implementação da estrutura de cartão de crédito. A equipe decidiu priorizar a implementação focada no público de cartão enquanto resolve gargalos operacionais na formalização.  
  
**Performance e novas prioridades**  
Dados de conversão na tela de proposta subiram para 35% com ajustes de interface. O foco para o terceiro trimestre inclui o portal de operações comercial e a automação do agente de vendas para reduzir fricções.  
  
**Desafios de originação**  
A taxa de pagamentos sobre aprovados está em 3,2%, abaixo da meta de 6%. O grupo priorizará iniciativas de refluxo para corrigir esse desvio de performance.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira, Renan Santos, Guilherme Malinski\] Alinhar Cartões: Organizar o fluxo de cartões e a estrutura de Cédula de Crédito Bancário mãe na esteira nova. Apresentar um posicionamento sobre a viabilidade de ligação na nova esteira.
  - \[Tatiana Nogueira\] Realizar Discovery: Investigar o escopo e o esforço de desenvolvimento necessários para a jornada de retorno. Mapear as necessidades técnicas e operacionais para implementar a funcionalidade.
  - \[Tatiana Nogueira\] Envolver Luccas Speranzini: Convidar Luccas Speranzini para validar as discussões sobre a régua de comunicação relacional e CRM. Garantir o alinhamento estratégico antes do início do desenvolvimento.
  - \[Guilherme Malinski\] Definir Prazos: Fornecer a previsão para a conclusão dos ajustes nos processos manuais de formalização. Viabilizar o escalonamento da operação de Cédula de Crédito Bancário mãe.
  - \[Rodrigo Silva De Carvalho\] Discutir Drivers TransUnion: Analisar alternativas técnicas para criar drivers genéricos e reduzir o tempo de implementação.
  - \[Rafaela Grochewski\] Analisar Dados Mixpanel: Cruzar as informações sobre criação de propostas com a visualização de interfaces pelos usuários.
  - \[Tatiana Nogueira\] Contatar Decker: Solicitar a antecipação da implementação do agente de vendas para auxiliar no autoatendimento.
  - \[Lucas Satiro\] Definir Bases Dados: Acionar o time de dados para envolver a Dani nas discussões sobre as fontes de dados do agente.
  - \[Tatiana Nogueira\] Alinhar Resultados: Reunir com Luccas Speranzini para validar as métricas de volumetria após o fechamento da proposta.
  - \[Renan Santos\] Preparar Refluxos: Estruturar os dados sobre refluxos operacionais para apresentação na próxima reunião.

  
  

### **Detalhes**

  - **Abertura da Reunião**: A reunião foi iniciada com uma breve interação casual sobre a Copa do Mundo, seguida pela verificação da presença dos participantes e a definição da pauta, focada na transição do segundo para o terceiro trimestre (Q2 para Q3).
  - **Status do Programa e Milestone 2**: Leonardo Sciola apresentou o panorama geral do programa, confirmando a conclusão do portal de operações de sessões assistidas e dos componentes para novos perfis, itens previstos para o segundo "milestone". O objetivo do time é concluir as entregas do segundo "milestone" até o dia 13 de julho de 2024.
  - **Implementação de Cartão de Crédito e CCB Mãe**: Embora o desenvolvimento da funcionalidade de cartão de crédito esteja concluído, a subida para produção está pendente devido a definições sobre a estrutura de "CCB mãe". Tatiana Nogueira e Gabriela Marques discutiram a ausência de uma "Feature Flag" que permitiria controlar o lançamento dessa funcionalidade, o que impede a bifurcação do tráfego e pode forçar a migração de todos os clientes para a nova estrutura de uma só vez.
  - **Gestão de Riscos e Volume na CCB Mãe**: Houve um debate sobre a complexidade da estrutura de CCB mãe e os riscos associados ao volume de operações. Gabriela Marques e Eduardo Maçan expressaram preocupação com o impacto operacional, sugerindo que, inicialmente, a implementação seja focada apenas no público de cartão de crédito, enquanto o time resolve questões de formalização antes de escalar para todos os perfis.
  - **Controle de Elegibilidade**: Ronaldo Dias e Aurelio Saraiva esclareceram que o controle de elegibilidade pode ser gerenciado tecnicamente dentro da aplicação ("L application") e do "BSP Cont", sem depender exclusivamente de uma "Feature Flag" de cartão de crédito, o que simplificaria a arquitetura do processo.
  - **Desafios na Formalização**: Guilherme Malinski explicou que o aumento no volume de leads com CCB mãe sobrecarrega o fluxo manual da equipe de formalização no "banquinho". O time está realizando um "spike" (descoberta técnica) para mapear os ajustes necessários, sendo essencial resolver esse gargalo antes de liberar o fluxo para todos os perfis.
  - **Ajuste de Cronograma**: Devido a mudanças de escopo e definições técnicas pendentes sobre a CCB mãe, a conclusão do segundo "milestone" foi ajustada de 6 de julho para 13 de julho de 2024.
  - **Régua Relacional e CRM**: O time discutiu a implementação da régua relacional no sistema Braz, pendência trazida do Q2 para o Q3. Há uma necessidade de alinhar a comunicação entre as réguas transacional e relacional para evitar impactos negativos, especialmente para leads descartados da nova arquitetura.
  - **Fluxo de "Returning" de Leads**: Foi discutida a necessidade de tratar leads que retornam à jornada ("returning"). Aurelio Saraiva sugeriu restaurar propostas antigas em vez de criar novos leads, permitindo o reaproveitamento de dados, embora isso exija orquestração adicional que ainda será mapeada.
  - **Prioridades para o Q3**: Tatiana Nogueira listou as prioridades para o terceiro trimestre, incluindo novos perfis (garantidor externo, parcerias), evolução de débitos veiculares e o tratamento de refluxo e edição de dados, reforçando a importância do alinhamento constante com os interessados.
  - **Regras de Elegibilidade e Estratégia de Retorno**: Lucas Satiro e o time abordaram a possível remoção da regra de "new account" para aumentar a volumetria de leads. Discutiu-se como essa mudança deve ser integrada à estratégia de "returning" para garantir a consistência dos dados do usuário.
  - **Visão Geral das Entregas do Programa**: Leonardo Sciola informou que, das 34 iniciativas em andamento, 24 já estão concluídas e 10 seguem em fase de execução.
  - **Status da Primeira Jornada de Empréstimo (First Loan)**: Foi reportada a conclusão dos novos componentes para comprovação de endereço, renda e vistoria. Testes de ponta a ponta foram realizados com sucesso, e o time está pronto para a implementação em produção na segunda-feira seguinte.
  - **Testes e Identificação de Problemas**: Durante os testes integrados, foram identificados problemas técnicos, incluindo a indisponibilidade de biometria da Serasa e erros de redirecionamento de login. A equipe está avaliando esses comportamentos, mas mantém a expectativa de conclusão dos ajustes no meio da semana seguinte.
  - **Bottlenecks em Políticas e Drivers**: Eduardo Maçan levantou preocupações sobre o SLA de 15 dias da TransUnion para alterações nos "drivers" de política. O time discutiu alternativas, como a criação de "drivers" mais genéricos ou um orquestrador de políticas, para evitar a dependência recorrente de solicitações customizadas que impactam o cronograma.
  - **Métricas de Conversão**: Lucas Satiro apresentou dados semanais mostrando um aumento na conversão da tela de proposta (de 26% para 35%), atribuído a estratégias de mensagens e ajustes na interface.
  - **Insights de Experiência do Usuário (UX)**: Rafaela Grochewski e Ronaldo Dias discutiram melhorias na experiência de carregamento, onde alterações na tela de "loading" reduziram a frustração do usuário e aumentaram a taxa de sucesso na visualização de propostas. O time trabalha para melhorar a precisão dos dados do Mixpanel para validar se os usuários visualizam a interface de proposta com mais clareza.
  - **Critérios de Filtro de Leads e Taxa de Aprovação**: Luccas Speranzini e Lucas Satiro discutiram a taxa de aprovação de crédito, mantendo-se na faixa de 75% a 80%. Luccas Speranzini explicou que a estratégia mudou para captar apenas leads diretos, removendo o filtro de tripla isenção. Lucas Satiro esclareceu que a análise atual foca exclusivamente no perfil "Ouro" e que os resultados continuarão sendo segmentados para diferenciar perfis com e sem vistoria.
  - **Priorização do Portal de Operações Comercial**: O portal de operações comercial está priorizado para o Q3. Tatiana Nogueira observou que, embora seja uma das últimas prioridades, é possível alinhar com Miriam para incluir a calculadora e as tarefas necessárias, pois a complexidade do desenvolvimento parece ser baixa. Luccas Speranzini antecipou que, ao remover as fricções de comprovação, espera-se aumentar o volume de clientes elegíveis em pelo menos oito vezes.
  - **Performance de Autosserviço e Conversão**: Lucas Satiro apresentou dados comparativos entre o autosserviço atual e a esteira antiga, indicando que a escolha da proposta está em 30,6%, superando os 26% a 27% observados anteriormente. O grupo discutiu a variação na métrica de PEF devido à volatilidade da volumetria semanal. Luccas Speranzini expressou confiança nos resultados e reforçou que o foco agora deve ser no aumento da escala, considerando que a volumetria atual de 30 leads por semana é considerada baixa.
  - **Antecipação do Agente de Vendas e Fluxos Conversacionais**: Tatiana Nogueira planeja discutir com Decker a antecipação do Agente de Vendas para auxiliar na resolução de problemas via autosserviço, incluindo a edição de dados. Luccas Speranzini confirmou que o time de Decker já iniciou o discovery técnico, com uma agenda marcada para o dia 14. Existe um consenso de que o fluxo conversacional automático deve ser priorizado antes mesmo do portal de operações, pois clientes frequentemente buscam ajuda para contornar fricções de comprovação.
  - **Integração de Base de Dados e Originação**: Lucas Satiro recomendou envolver Dani para garantir visibilidade da base de dados no Agente de Vendas. Em relação à originação, os resultados mostram uma conversão de 3,2% de pagamentos sobre os aprovados, abaixo da meta esperada de 6%, resultando em 790 perdas frente às 842 projetadas com o fluxo anterior. Tatiana Nogueira encerrou a reunião reforçando a necessidade de focar nas iniciativas de Q3, que estão ligeiramente atrasadas, começando pelas frentes de refluxo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TT-FclmwskpBQg8FjTMYDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
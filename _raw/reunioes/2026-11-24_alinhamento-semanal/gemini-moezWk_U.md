# **ð Observações**  

 nov. 24, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjExMjRUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

  
  

### **Resumo**

Controle de acessos alinhado com reestruturação financeira e portfólio de produtos  
  
**Controle de acessos e financeira**  
Deploy recente falhou devido à falta de mapeamento prévio de aplicações. Fechamento de outubro exigiu cálculos complexos para saldo devedor de contratos.  
  
**Estratégia de produtos e infraestrutura**  
Produto consignado apresenta poucas frentes de evolução na originação. SCD possui lacunas de ferramentas de PSP defasadas em relação à Fintec.  
  
**Adoção do Harness e produtividade**  
Ferramenta Harness foi bem integrada aos processos pelos desenvolvedores. Lideranças precisam avaliar a performance individual e identificar entregas insuficientes.

  
  

### **Decisões**

## **Alinhada**

  - **Gestão de portfólio como frente perene** A gestão de portfólio foi adotada como uma frente perene de trabalho para o próximo ano em substituição ao antigo modelo de collections.
  - **Recriação de produtos legados sem modernização** Ficou decidido que os produtos legados não passarão por modernização arquitetural, sendo em vez disso recriados com uma nova estratégia de produto.

  
  

### **Próximas etapas**

  - \[Rodrigo Silva De Carvalho\] Organizar folgas: Coordenar o descanso da equipe durante esta semana para garantir a qualidade do trabalho e evitar exaustão.
  - \[Miriam, Eliz\] Definir visão de produtos: Categorizar demandas entre estruturação de servicing, bugs e frentes específicas de consignado para o planejamento do primeiro trimestre.
  - \[Ana Lucia, Rodrigo Silva De Carvalho\] Mapear banking: Analisar profundamente o estado da frente de banking para traçar um plano de atuação e priorização no primeiro trimestre.
  - \[Aurelio Saraiva\] Desidratar sistemas: Remover partes inutilizadas e desidratar sistemas legados de consignado para reduzir a superfície de ataque e a complexidade técnica.
  - \[Eduardo Costa\] Elaborar plano SCD: Levantar o cenário atual da Sociedade de Crédito Direto para estabelecer um plano de manutenção e evolução de médio a longo prazo.

  
  

### **Detalhes**

**Controle de Acesso em Deploys no Cong**: Eduardo Costa relatou que um deploy recente falhou devido à falta de mapeamento prévio e configuração explícita das aplicações permitidas a acessar o Persons no Cong. Aurélio Saraiva avaliou positivamente o bloqueio como um teste real de permissões, enquanto Eduardo Costa sugeriu que, no futuro, a própria aplicação poderá validar e aprovar ou questionar tais acessos. Aurélio Saraiva destacou que a mera rastabilidade já representa um ganho expressivo para a infraestrutura.

-----

**Fechamento de Outubro e Reestruturação de Novembro**: Rodrigo Silva De Carvalho explicou que o fechamento de outubro exigiu discussões intensas sobre matemática financeira e o cálculo de juros para determinar o saldo devedor de cada contrato com o Endbank. Após a validação da contraparte utilizando a mesma versão, os arquivos de reestruturação para novembro foram gerados e compartilhados, aguardando validação final. Rodrigo Silva De Carvalho apontou que a estratégia adotada para a renegociação das banguelas ainda gera debates sobre sua sustentabilidade a longo prazo, motivo pelo qual a Miriam acionará Gabriela e Isabela para repactuar impactos com o time do Endbank.

-----

**Sobrecarga da Equipe e Prazos de Insumos**: Diante do desgaste decorrente do trabalho contínuo durante o final de semana para fechar outubro, Ana Lucia enfatizou a necessidade de organizar folgas para evitar a queda na qualidade do trabalho. Ana Lucia questionou se a definição de prazos fixos para a entrega de insumos pelas áreas em novembro havia funcionado, ao que Rodrigo Silva De Carvalho respondeu que a situação melhorou com a cobertura exercida pela Miriam para auxiliar a Elisa na demanda de trabalho.

-----

**Estratégia de Produtos e Frentes de Consignado**: Ana Lucia avaliou que o produto consignado apresenta poucas frentes de evolução na originação, concentrando as discussões principais em conciliação, reestruturações e resolução de bugs de service, funding e com o Endbank. Ana Lucia solicitou que a Miriam e a Elisa estruturem uma visão para separar a infraestrutura de servicing, os bugs específicos e as frentes próprias de consignado, definindo se essas prioridades entrarão no portfólio do início do Q1. Rodrigo Silva De Carvalho ponderou que o programa de modernização de negociação e a unificação das calculadoras deverão endereçar boa parte dos problemas estruturais de pós-originação.

-----

**Gestão de Portfólio e Estrutura de Equipes para o Próximo Ano**: Ana Lucia propôs renomear o programa de modernização para gestão de portfólio, configurando-o como uma frente perene para o próximo ano, e sugeriu alterar a nomenclatura de collections para negociações e reestruturação. Rodrigo Silva De Carvalho questionou se a gestão de portfólio funcionará como um time único ou se desdobrará em múltiplos squads, considerando o escopo da gestão inteligente de portfólio e do programa de risco. Ana Lucia concluiu que a quantidade exata de times dependerá da visibilidade das dependências e do volume de demandas que surgirem no decorrer do período.

-----

**Lacunas de Infraestrutura e Ferramental na SCD**: Eduardo Costa apontou que a SCD possui lacunas e ferramentas de PSP defasadas em relação à Fintec, reflexo de uma cultura histórica de não priorizar melhorias na SCD. Ana Lucia sugeriu acionar a foundation para replicar tecnologias da Fintec na SCD, enquanto Aurélio Saraiva ponderou que o maior problema reside em aplicações desatualizadas e no escopo inadequado de sistemas legados dentro da SCD, e não na falta de todo o ferramental da Fintec.

-----

**Escopo de Aplicações e Descomissionamento na SCD**: Aurélio Saraiva e Ana Lucia debateram o escopo ideal da SCD, concordando que a infraestrutura deveria limitar-se a desembolsos, alienação, registro na CERC e obrigações regulatórias do ficadoc. Eduardo Costa e Ana Lucia apontaram que produtos como o antecipo e o cartão de benefício foram historicamente alocados na SCD por interpretações jurídicas e comerciais da época. Aurélio Saraiva esclareceu que o antecipo roda integralmente na Fintec sem dependência direta da SCD, e Ana Lucia acrescentou que as aplicações atuais serão recriadas com novas estratégias de produto, servindo o descomissionamento da arquitetura antiga como um efeito colateral desse processo.

-----

**Adoção do Harness e Avaliação de Desempenho**: Ana Lucia consultou os participantes sobre a recepção do time em relação ao uso do Harness e ao papel dos embaixadores, obtendo de Eduardo Costa a avaliação de que a ferramenta foi bem compreendida e integrada aos processos. Rodrigo Silva De Carvalho levantou dúvidas sobre a produtividade esperada por posição com o uso do Harness, ao que Ana Lucia esclareceu que não existe um número fixo de entregas exigido, mas que um desenvolvedor sênior entregar zero, dois, três ou quatro PRs mensais é um volume excessivamente baixo. Ana Lucia enfatizou que as lideranças dos times precisam ter a capacidade crítica de avaliar a performance individual e identificar entregas insuficientes, independentemente de metas numéricas rígidas.

-----

**Análise de Throughput e Eficácia das Reuniões Diárias**: Ana Lucia destacou que a avaliação de produtividade deve considerar métricas de throughput no JIRA, apontando que um ritmo de dois a quatro cards por desenvolvedor ao mês é insuficiente. Eduardo Costa observou que as lideranças já falhavam em acompanhar essas métricas antes mesmo da adoção do Code Climate. Por fim, Ana Lucia criticou a condução das reuniões diárias, argumentando que os times frequentemente utilizam o momento apenas para cumprir formalidades com relatos repetitivos no gerúndio, sem promover alinhamentos reais ou destravar impedimentos rapidamente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=MkyjoB4zZoaKjm8GeK3ZDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
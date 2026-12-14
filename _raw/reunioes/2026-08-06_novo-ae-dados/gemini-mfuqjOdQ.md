# **ð Observações**  

 ago. 6, 2026

## **Novo AE \<\> dados**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Felipe Garcia De Oliveira](mailto:felipe.garcia@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Weverton De Souza Cruz](mailto:weverton.cruz@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Max Barroso~~](mailto:max.barroso@creditas.com) [~~Elisama Santana Freitas~~](mailto:elisama.freitas@creditas.com) [~~Ana Peres~~](mailto:ana.peres@creditas.com.br) [~~Damares Gois~~](mailto:damares.gois@creditas.com)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA4MDZUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

  
  

### **Resumo**

Reunião de análise técnica avaliou custos de infraestrutura e viabilidade de ferramentas com ajustes operacionais definidos.  
  
**Análise de infraestrutura e custos**  
Uma prova de conceito do Databricks projetou redução de 40% nos custos em comparação ao Redshift. O Mixpanel permanece como solução intermediária devido a limitações de capacidade técnica atual.  
  
**Otimização de processos e cadência**  
A equipe focará na criação de tabelas canônicas para simplificar o consumo de dados no Redshift. Decidiu-se alterar a frequência das reuniões de status para quinzenal.  
  
**Melhorias no fluxo de vendas**  
Discutiu-se a redução de atrito no funil de vendas através da simplificação do processo de senha de uso único. A otimização da jornada para usuários recorrentes foi identificada como prioridade.

  
  

### **Próximas etapas**

  - \[Dri\] Agendar treinamento Mixpanel: Organizar sessao de capacitacao sobre o uso da ferramenta para a equipe.
  - \[Daniely Luz Santos\] Apresentar resultados Databricks: Compartilhar as conclusoes dos testes realizados com o ambiente na proxima reuniao.
  - \[Daniely Luz Santos\] Apresentar backlog: Detalhar as entregas planejadas das tabelas canonicas para a equipe.
  - \[Leonardo Sciola\] Ajustar agenda: Alinhar com Tati a mudanca da periodicidade da reuniao para quinzenal.
  - \[Ronaldo Dias\] Cruzamento de Leads: Gerar lista com os leads em aberto e realizar o cruzamento com as informacoes de aquisicao. Verificar a representatividade desses dados no fluxo atual.
  - \[O grupo\] Analise de Retorno: Levantar o volume de CPFs que entraram mais de uma vez na esteira nova. Utilizar a metrica para embasar melhorias na conversao.

  
  

### **Detalhes**

  - **Dinâmica da equipe e nomes corporativos**: A equipe iniciou a reunião com conversas informais sobre apelidos e preferências de como ser chamado no ambiente de trabalho, citando o exemplo de "Ricardo" que prefere ser chamado pelo nome em vez de "Forcano". Além disso, discutiram como o compartilhamento de nomes comuns, como "Renan Santos" ou "Ronaldo Dias", pode gerar desafios na comunicação, na gestão de e-mails e na identidade corporativa dentro da empresa.
  - **Atualização sobre análise de custos e prova de conceito (POC)**: Daniely Luz Santos apresentou uma atualização sobre a prova de conceito utilizando o Databricks como uma possível alternativa ao Redshift, projetando uma redução de custo de aproximadamente 40%. Foi explicado que o custo elevado atual provém do consumo de dados brutos do Segment diretamente no Redshift, tornando o Databricks uma opção mais eficiente e sustentável para o processamento de eventos e dados de frontend.
  - **Ferramentas de análise e visões de negócio**: O grupo discutiu o papel das ferramentas Mixpanel e Databricks. Daniely Luz Santos sugeriu que o Databricks é a ferramenta do futuro para a área, permitindo consultas via linguagem natural ou SQL. Contudo, Lucas Satiro e Rafaela Grochewski expressaram receios sobre a capacidade do Mixpanel de realizar quebras de perfil específicas e análises de funil complexas necessárias para o acompanhamento de testes e decisões de negócio, ressaltando que o Redshift ainda oferece maior facilidade para essas demandas atuais.
  - **Estratégia de curto prazo para o Mixpanel**: Ficou acordado que, embora o Databricks seja o foco de longo prazo, não há capacidade no backlog para migrar os dados de frontend imediatamente. A decisão foi manter o Mixpanel como uma solução intermediária e investir em treinamento para que a equipe utilize melhor a ferramenta, enquanto o teste com Databricks continua para avaliar a viabilidade técnica e a sustentabilidade de custos.
  - **Capacidades técnicas e segurança no Databricks**: Daniely Luz Santos detalhou que o Databricks é uma ferramenta focada em análise de dados, diferenciando-se de outras plataformas, pois permite a geração de dashboards e consultas SQL de forma integrada. Foi esclarecido que os dados estão mascarados na prova de conceito para garantir a segurança e conformidade, permitindo testes funcionais sem comprometer dados sensíveis.
  - **Roadmap e otimização de tabelas**: Foi apresentado um status sobre a modelagem de dados, com foco em otimizar o consumo no Redshift. A equipe está desenvolvendo "tabelas canônicas" que unificarão dados de fontes diferentes, como o "Auto Equity" novo e antigo, visando simplificar as consultas e remover a necessidade de envolvimento constante da equipe de dados em manutenções específicas, com previsão de kickoff e apresentação para a próxima semana.
  - **Ajuste na cadência das reuniões**: O grupo concordou em alterar a frequência das reuniões de status para quinzenal, reconhecendo que a operação atual se tornou mais pontual. Leonardo Sciola se comprometeu a validar essa mudança com Tati, garantindo que assuntos sensíveis possam ser tratados em reuniões específicas caso necessário.
  - **Análise de atrito no fluxo de vendas e OTP**: Ronaldo Dias propôs avaliar a redução de atrito no funil de vendas, especificamente na etapa de OTP (One-Time Password), para usuários que já são considerados "novas contas". O objetivo é entender se seria possível simplificar a experiência eliminando a necessidade de revalidar o OTP para usuários que já passaram pelo processo de autenticação.
  - **Viabilidade técnica para o bypass do OTP**: Renan Santos e Ronaldo Dias discutiram a possibilidade técnica de identificar o status de "nova conta" nas bases de dados para permitir que o sistema reconheça usuários confiáveis e ignore a etapa de OTP. Eles notaram que o componente de OTP atual força a validação para todos, mas exploraram a possibilidade de implementar um desvio lógico ("bypass") caso o usuário já tenha validado sua identidade anteriormente.
  - **Melhorias na experiência para usuários recorrentes**: A equipe explorou ideias para melhorar a jornada de leads recorrentes, incluindo a possibilidade de reaproveitar dados válidos de sessões anteriores para evitar a repetição de preenchimento. Ronaldo Dias e Renan Santos concluíram que, embora complexa, a ideia de persistir dados válidos e otimizar a etapa de revisão para o usuário é uma alavanca importante para aumentar a conversão, devendo ser mantida no radar para futuras evoluções.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Es5LJf-FUQp0i3OswIhODxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
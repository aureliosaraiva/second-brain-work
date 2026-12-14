# **ð Observações**  

 nov. 17, 2026

## **Alinhamento Novo AE \[prodtech e design\]**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~rafaela.grochewski@creditas.com~~](mailto:rafaela.grochewski@creditas.com) [~~leonardo.sciola@creditas.com~~](mailto:leonardo.sciola@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjExMTdUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### **Resumo**

Atualizacoes de collections e analise de dados comerciais via revisao de metricas.  
  
**Atualizacoes comerciais e trust**  
Apresentacao de dados de 10 tarefas comerciais e habilitacao de analise manual para biometria.  
  
**Inconsistencias em dados**  
Relato de comportamento anomalo em callback e queda do tikete medio para 7.  
  
**Analise de debitos**  
Avaliacao de encargos e verificacao de eventos de debito na versao 4.15.

  
  

### **Decisões**

## **Alinhada**

  - **Tratamento para Greyzone de biometria e documentoscopia** O time de Trust subiu o tratamento para Greyzone de biometria e documentoscopia para análise e aprovação em mesa.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Enviar nomes dos passos: Disponibilizar a lista com os nomes corretos dos novos passos comerciais adicionados recentemente.
  - \[Ronaldo Dias\] Verificar pendencias Trust: Consultar o time de Trust sobre eventuais dificuldades no processamento de tarefas relacionadas a casos de grayzone.
  - \[Lucas Satiro\] Agendar reuniao Rodrigo: Marcar conversa com Rodrigo para discutir dados de BSP e resolver inconsistencias nos numeros do funil.
  - \[Ronaldo Dias\] Validar CCB mae: Investigar junto a equipe de contratos a informacao sobre CCB mae e comunicar o resultado para Lucas Satiro.

  
  

### **Detalhes**

**Atualizações na Squad de Collections e Novos Passos de Comercial**: Tatiana Nogueira informou que entraria temporariamente na squad de Collections e ausentou-se momentaneamente da reunião. Em seguida, Ronaldo Dias apresentou a Lucas Satiro os dados iniciais dos novos passos comerciais implementados, totalizando 10 tarefas (nove de renda e uma de residência), com um envio de renda, três descarte de leads (dois por capacidade de pagamento/IK superior ao valor disponível e um por desistência do cliente) e seis contatos sem sucesso aguardando maturação. Adicionalmente, Ronaldo Dias detalhou que o time de Trust habilitou o tratamento de zona cinza (Greyzone) para biometria e documentoscopia, permitindo análise manual em vez de descarte automático, cuja distribuição foi iniciada no dia anterior sem tarefas concluídas até o momento.

-----

**Inconsistências em Dados de Fallback e Esteira Nova**: Lucas Satiro relatou problemas no acompanhamento de dados de funil na esteira nova após a inclusão de top-up, apontando comportamentos anômalos e não determinísticos em números de callback/fallback, além de questionar a coluna de débitos da aplicação de empréstimo (LAP) quanto à originação líquida. Ronaldo Dias respondeu que o processo de fallback não sofreu alterações planejadas e sugeriu possíveis variações em réplicas de banco de dados. Sobre a originação líquida de top-up, Ronaldo Dias explicou, com base em conversas com Speranzini e a equipe de Imperson, que o imposto interno (IK) aparentemente não fica na LAP para empréstimos iniciais, diferentemente de débitos externos e veiculares. Diante da divergência de dados e da queda do tíquete médio para cerca de 7 (anteriormente entre 10 e 11), Lucas Satiro indicou a intenção de agendar uma reunião com Rodrigo para solucionar os impactos nos relatórios da unidade de negócio (BU).

-----

**Análise de Débitos e IPVA em Operações de Top-up**: Ronaldo Dias avaliou que encargos como IPVA e multas deveriam ser contabilizados como originação adicional, visto que a clientela é obrigada a quitá-los para a subida do gravame, o que pode explicar parte do volume na estrutura de débitos. Como hipótese complementar para o tíquete médio reduzido e o aumento de volume, Lucas Satiro levantou a possibilidade de leads de cédula de crédito bancário (CCB) mãe facilitarem o fechamento de valores menores com maior volumetria. Diante da dificuldade de identificar marcações de CCB mãe e top-up nas bases de dados, Ronaldo Dias comprometeu-se a consultar a equipe para verificar a existência de bases replicadas com essa informação, enquanto Lucas Satiro continuou filtrando os débitos veiculares internos na última versão da LAP.

-----

**Verificação de Eventos de Débito e Encerramento de Alinhamentos**: Ronaldo Dias investigou os eventos da aplicação de empréstimo (LAP) na versão 4.15 e confirmou a existência de registros de tipos de débitos e credores (como IK interno e externo), embora a materialização no ambiente de inteligência e relatórios (RSI) necessitasse de confirmação. Para solucionar os impedimentos analíticos levantados, Ronaldo Dias assumiu como executor a tarefa de consultar os colegas sobre os contratos de CCB mãe e retornar com os dados solicitados para Lucas Satiro, encerrando a conversa em seguida.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Rfq-ZHjLeDNNE4-K_R_yDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
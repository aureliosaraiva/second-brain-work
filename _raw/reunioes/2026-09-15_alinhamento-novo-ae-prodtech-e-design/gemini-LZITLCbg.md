# **ð Observações**  

 set. 15, 2026

## **Alinhamento Novo AE \[prodtech e design\]**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~rafaela.grochewski@creditas.com~~](mailto:rafaela.grochewski@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjA5MTVUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### **Resumo**

Problemas na esteira de Auto Equity e queda de conversão com ajustes de processos e priorização de desenvolvimento  
  
**Problemas na esteira e IQ**  
Falhas no motor de regras de IQ geram quedas na conversão de Auto Equity e aumento de análises manuais.  
  
**Comparação de esteiras**  
Esteira nova supera a antiga no autoserviço, mas apresenta desempenho inferior no perfil ouro.  
  
**Ajustes e priorização**  
Desenvolvedores focam em correções da nova esteira para elevar a taxa de crédito.

  
  

### **Decisões**

## **Alinhada**

  - **Condicionar aumento de tráfego à performance da esteira** O tráfego só será aumentado quando a esteira alcançar a mesma performance de crédito de 6%.
  - **Inclusão da tag de IQ no backoffice** A tag de IQ será incluída no backoffice para visualização da equipe, com base nos dados do lead form.
  - **Desenvolvimento da edição de oferta na revisão** Será desenvolvida a edição de oferta na tela de revisão da esteira.
  - **Foco total no lançamento da nova esteira** O foco total dos desenvolvedores deve ser direcionado para liberar a nova esteira, despriorizando testes secundários como o pressure test.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Adicionar tag quitação: Criar funcionalidade no backoffice para identificar o status de quitação externa.
  - \[Renan Santos\] Alinhar fluxo formalização: Definir com a equipe de formalização o processo operacional para leads com gravame ativo e possível quitação.
  - \[Renan Santos\] Consolidar lista funcionalidades: Consolidar e compartilhar no canal de liderança a lista completa de requisitos funcionais pendentes para a esteira.
  - \[Lucas Satiro\] Verificar perfis isenção: Consultar a equipe de motores sobre a previsão de implementação dos perfis de isenção na nova esteira.
  - \[Renan Santos\] Corrigir variável quitação: Ajustar a passagem do parâmetro de quitação externa para a política de risco no motor de decisão.

  
  

### **Detalhes**

  - **Problemas na esteira com a regra de IQ do motor**: Renan Santos relatou um problema na esteira de Auto Equity relacionado ao motor de regras de IQ, onde o parâmetro de IQ externo estava sendo retornado como falso para todos os leads, apesar de já ter sido destravado no início do processo. A discussão abordou que a regra de gravame ativo pode indicar a presença de IQ, embora nem todo gravame signifique financiamento com IQ. Renan Santos mencionou que alinhou com a equipe de política para verificar se essa regra de gravame funciona como indicativo confiável, facilitando a automação caso o cliente informe que possui IQ.
  - **Análise de métricas de volume e confiabilidade de dados**: Houve discussão sobre como o aumento no volume de leads com IQ impacta as métricas gerais e a proporção de leads que concluem a assinatura versus os que chegam até ela, com Renan Santos apontando inconsistências aparentes em dados anteriores de analíticos que exigem maior confiabilidade.
  - **Impacto do IQ na conversão e gargalos de Auto Equity**: A conversão de Auto Equity sofreu queda após a ativação do IQ na quinta-feira, fazendo com que grande parte dos leads que chegam à análise de formalização caia em análise manual devido a gravames e sejam descartados. Renan Santos e Lucas Satiro discutiram os gargalos de débitos veiculares e garantidores, sendo que a expectativa era que a entrega dessas melhorias alavancasse a taxa de crédito de 2% para 6%.
  - **Comparação de desempenho entre a esteira nova e a antiga**: Lucas Satiro esclareceu que a taxa de conversão de 6% refere-se ao perfil de diretos com e sem isenção na esteira antiga com consultor e autoserviço, enquanto o perfil ouro na esteira antiga atinge 16%. A esteira nova apresenta melhor desempenho no autoserviço (cerca de 1% a 1.8% contra 0.6% na antiga), mas o perfil ouro na esteira nova apresenta desempenho inferior devido à falta de funcionalidades de suporte para documentação e acompanhamento em tempo hábil.
  - **Transbordo de clientes e fallbacks para a esteira antiga**: Renan Santos e Lucas Satiro debateram sobre os descartes e fallbacks que enviam leads para a esteira antiga. Lucas Satiro informou que os leads que passam pelo callback na esteira nova ainda fecham negócios, representando cerca de 4% dos transbordados, o que totalizou cerca de 3,7 milhões em agosto. Renan Santos questionou se seria viável desligar essa opção de fallback para forçar a resolução na esteira nova, embora haja receio de perder originação.
  - **Problemas de pós-implantação e queda recente de fechamentos**: Foram relatados problemas recentes de pós-implantação, como falhas no envio de SMS para token, erros de implementação em refluxo de vistoria, e clientes enviando documentos incorretos repetidamente. Lucas Satiro apresentou números de fechamentos entre 11/09 e 15/09 (seis contratos assinados no período analisado), indicando que a conversão está temporariamente baixa devido a esses gargalos e fricções na formalização.
  - **Ajustes de processo e funcionalidades para o time comercial**: Renan Santos explicou que planeja incluir manualmente uma tag de IQ no backoffice e alinhar com o time de formalização e CJ Tools para que, ao identificarem gravame ativo sem confirmação de IQ, realizem o refluxo para o comercial entrar em contato e confirmar a informação. Além disso, discutiu-se a priorização de funcionalidades para os consultores, como edição de ofertas na tela de revisão, enquanto outras edições complexas (como dados bancários, biometria e pessoa jurídica) continuam limitadas.
  - **Priorização de desenvolvimento e perfis de isenção**: Renan Santos propôs despriorizar testes de pressão para focar todos os desenvolvedores na liberação das funcionalidades e correções da nova esteira. Por fim, Lucas Satiro levantou a questão sobre a implementação dos perfis de isenção pela equipe de motor e risco, apontados como fundamentais para elevar a conversão e abrir mais a esteira, combinando o envio de listas de features mapeadas pelos participantes nos canais de liderança.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=WHo_7ovhicjmpL04Vop9DxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
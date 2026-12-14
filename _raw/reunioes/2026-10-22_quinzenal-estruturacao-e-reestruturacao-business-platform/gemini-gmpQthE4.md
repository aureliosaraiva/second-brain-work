# **ð Observações**  

 out. 22, 2026

## **Quinzenal Estruturação e Reestruturação \<\> Business Platform**

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Jovana Caetano~~](mailto:jovana.peres@creditas.com)

Anexos [Quinzenal Estruturação e Reestruturação \<\> Business Platform](https://calendar.google.com/calendar/event?eid=OW83a2EzODEycmYxc2oxZGZxaXNvajA2cGlfMjAyNjEwMjJUMTczMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião abordou planejamento e problemas em esteiras via analise de fluxos e canais.  
  
**Planejamento e dados**  
Planejamento da iniciativa de negociação e monitoramento de dados de negócio foram discutidos.  
  
**Status de esteiras**  
Problemas nas esteiras de top-up exigiram o desligamento temporário para correções.  
  
**Fluxo e suporte**  
Validou-se o fluxo de trabalho e a gestão de canais de suporte operacional.

  
  

### **Decisões**

## **Alinhada**

  - **Descarte temporário de leads top-up externos** Os leads de top-up oriundos de canais alternativos devem ser descartados na nova esteira e direcionados ao fluxo antigo até que um fluxo de conversão adequado seja desenvolvido.

  
  

### **Próximas etapas**

  - \[Eduardo Costa\] Finalizar Proposta: Concluir o rascunho com o desenho da iniciativa de negociação e compartilhar uma prévia com o time amanhã.
  - \[Tatiana Nogueira\] Criar Controle de Métricas: Desenvolver um novo painel de acompanhamento mais preciso e verificar se o time de analytics pode apoiar.
  - \[Tatiana Nogueira\] Incluir no Canal: Adicionar Vinny e Marcelo ao canal de rollout operacional a partir do momento em que a iniciativa for religada.
  - \[Renan Santos\] Enviar Exemplos Tag: Encaminhar os exemplos de array e objeto de tags de cross-sell para que Marcelo Lucio Onofre Nogueira valide o formato técnico.
  - \[Marcelo Lucio Onofre Nogueira\] Validar Tags: Analisar os exemplos de objetos e arrays enviados para confirmar como devem ser estruturados para a interface do Decision.
  - \[The group\] Ajustar Workflow: Modificar o fluxo de trabalho assim que o desenvolvimento das validações de crédito e Gray Zone estiver concluído.

  
  

### **Detalhes**

**Planejamento da Iniciativa de Negociação**: Eduardo Costa começou a trabalhar no material para dividir o desenho da iniciativa de negociação, mas o documento ainda não foi finalizado. Eduardo Costa reservou um horário na agenda para o final da tarde e planeja enviar uma prévia para as demais pessoas participantes no dia seguinte antes de fechar a versão final. Tatiana Nogueira confirmou que nenhum auxílio imediato era necessário para o momento.

-----

**Monitoramento de Dados de Negócio e Funil de Conversão**: Vinny Albuquerque relatou a falta de dados de negócio e de produto, como a quantidade de contratos efetivados versus não efetivados, e mencionou a ausência de acesso à ferramenta Redesh. Tatiana Nogueira explicou que Giovana montou um funil da jornada no dia anterior e forneceu um prompt para atualização diária, embora o painel precise de ajustes e de validação com Ronaldo Renan. Tatiana Nogueira planeja estruturar um painel aprimorado com visão de CCB mãe e sem CCB mãe, possivelmente contando com o apoio do time de analytics.

-----

**Status da Iniciativa Top-up e Problemas nas Esteiras**: Tatiana Nogueira apresentou a Renan Santos um panorama sobre os problemas ocorridos nas esteiras de top-up para clientes com e sem CCB mãe. Para clientes com CCB mãe, a nova arquitetura perdia o vínculo ao chegar em BSP, afetando clientes com cartão, um caso que a equipe de cartões liderada por Lucas está tratando, mantendo a linha de crédito fechada. Para clientes sem CCB mãe, o travamento ocorria na escolha da oferta devido à ausência do identificador LP ID, problema que também impactava quem possuía CCB mãe. Ambas as esteiras foram desligadas e a religação está prevista para o dia seguinte, após a subida de uma nova lista por Credit Strategy com o identificador LP ID.

-----

**Apresentação da Jornada Simplificada de Top-up no Aplicativo**: Tatiana Nogueira demonstrou a Renan Santos as telas da jornada simplificada de top-up, que contempla a recepção da campanha, acesso pelo aplicativo, seleção de valor e prazo, tela comparativa de propostas, biometria e confirmação de dados via Pix. A jornada inclui uma tela de resumo para assinatura com o mesmo componente e uma central de acompanhamento, sendo que a análise de formalização manual ocorre apenas em casos atípicos (corner cases). Vinny Albuquerque também destacou a necessidade de incluir os demais canais de entrada no roadmap futuramente.

-----

**Validação do Fluxo de Trabalho e Tratamento de Exceções**: Tatiana Nogueira detalhou o fluxo operacional que engloba a execução da política de top-up em paralelo com a consulta do identificador LP ID anterior para validar e-mail, telefone, status de documentoscopia e renda. Inconsistências nas validações podem gerar direcionamentos para formalização a analisar, crédito para análise de renda, ou comercial para atualização de DUT. Eduardo Costa e Marcelo Lucio Onofre Nogueira discutiram a incerteza sobre o direcionamento automático de zonas cinzentas (gray zones) de e-mail e telefone para a formalização, exigindo validação na construção do fluxo. Adicionalmente, o fluxo prevê desembolso e geração de boleto automáticos, atualmente operados manualmente via BSP por meio de uma chave (flag) que será desativada posteriormente.

-----

**Gestão de Canais de Suporte Operacional e Transição de Equipes**: Renan Santos alertou sobre o alto volume de mensagens em canais do Slack utilizados pela operação, que funcionam sem o controle de acordos de nível de serviço (SLA) comparáveis a tickets. Tatiana Nogueira planeja incluir Vinny Albuquerque e Marcelo Lucio Onofre Nogueira no canal operacional assim que o serviço for religado, com a expectativa de transferir a sustentação para o time de catálogo até o final do mês para evitar sobrecarga na equipe de desenvolvimento. Marcelo Lucio Onofre Nogueira confirmou que verificará no fluxo de trabalho a implementação do direcionamento para formalização.

-----

**Tratamento de Leads Cross-sell e Canais Web/B2B**: Eduardo Costa apontou que a esteira nova ainda não sabe tratar fluxos provenientes de B2B ou formulários web (Lform) que chegam incorretamente. Renan Santos explicou que, caso um lead seja identificado como top-up por esses canais, o procedimento atual é o descarte para que seja recriado na esteira antiga, visto que o top-up não possui mecanismo de retorno (fallback) na nova arquitetura. Renan Santos mencionou que o motor de crédito e a ferramenta de análises (PQ) geralmente identificam a origem e direcionam o lead adequadamente para a esteira antiga.

-----

**Implementação de Tags Cross-sell e Limitações de Motores**: Renan Santos destacou que as tags de cross-sell são obrigatórias para que o motor derive a análise manual, com entrega estimada para o final de outubro ou início de novembro. Diante de dúvidas sobre como os motores recebem listas como campos, Marcelo Lucio Onofre Nogueira explicou que o componente Decision realiza automaticamente a interface e transformação de objetos complexos e listas no formato de chave-valor esperado pelos motores. Marcelo Lucio Onofre Nogueira orientou Renan Santos a enviar exemplos de estrutura via Slack para definir a melhor implementação conjunta.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Fn5z2uEzAFYwJYPnYEexDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
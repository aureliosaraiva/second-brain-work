# **ð Observações**  

 dez. 9, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjEyMDlUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Revisão de crédito e rollout discutidos com ajustes definidos para o primeiro trimestre.  
  
**Bloqueio de Reanálise de Crédito**  
Implementação atual impede a mesa de efetuar recusas se houver crédito aprovado anteriormente. Correção na lógica de idempotência permitirá sobrescrever dados e recusar conforme necessário.  
  
**Metricas e Rollout**  
Rollout avançará para 10 por cento no dia seguinte e 30 por cento na terça feira. Decisão conjunta determinou prosseguir com ajustes em vez de pausar o processo.  
  
**Planejamento do Primeiro Trimestre**  
Diretrizes priorizam conclusão de funcionalidades pendentes e estímulo ao autoserviço via web. Unificação de workflows de pessoa consolidará as iniciativas no planejamento de janeiro.

  
  

### **Decisões**

## **Alinhada**

  - **Ajuste de ID na reanálise de crédito** Ficou alinhado que a lógica de backend será aprimorada para verificar o One ID, permitindo a sobrescrita de dados e a reprovação pela mesa de crédito em cenários de reanálise.
  - **Migração de PQ e unificação no Q1** Ficou alinhado que a migração de PQ e a unificação dos workflows serão incluídas no planejamento do backlog para o primeiro trimestre.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Ajustar lógica de bloqueio: Aprimorar a lógica do long application para permitir reprovações em cenários de reanálise, garantindo que o sistema valide o novo identificador de análise em vez de bloquear o processo.
  - \[Gustavo Bertolino\] Investigar bloqueio de edição: Investigar a origem do bloqueio na edição de dados de limitadores e dívidas na interface, confirmando se o impedimento decorre de questões de permissão ou de regras de negócio no backend e BFF.
  - \[Gustavo Bertolino\] Alinhar com Vini: Consultar Vini sobre a implementação anterior do fluxo de análise de crédito para esclarecer se o comportamento de bloqueio atual é um bug ou uma regra omitida.
  - \[Gustavo Bertolino\] Atualizar mensagens de status: Atualizar as mensagens de status exibidas no cartão de escolha da proposta seguindo as orientações fornecidas pela Érica.
  - \[A equipe\] Aumentar rollout: Aumentar a taxa de rollout para 30% na próxima terça-feira.
  - \[Renan Santos, Tatiana Nogueira\] Revisar Garantidor: Analisar o status atual do fluxo de garantidor para identificar pendências. Verificar se o processo está pronto para a retomada.
  - \[Renan Santos, Tatiana Nogueira\] Alinhar contratos: Discutir com a equipe de contratos as particularidades das assinaturas do garantidor. Garantir que as pendências técnicas de comportamento estejam resolvidas.
  - \[Tatiana Nogueira\] Criar tarefas Jira: Criar tickets no Jira para as pendências mapeadas durante o encontro. Formalizar as tarefas necessárias para o fluxo de crédito.
  - \[O grupo\] Finalizar Rollout: Concluir os itens ativos de edição de dados e tickets de alto valor. Priorizar estas entregas para finalizar o ciclo atual antes de iniciar novas demandas.

  
  

### **Detalhes**

**Bloqueio de Recusa na Reanálise de Crédito**: Gustavo Bertolino relata que no novo fluxo de reanálise de crédito, caso o lead seja aprovado automaticamente mas encaminhado para a mesa de crédito, a implementação atual impede a mesa de efetuar a recusa se houver um crédito aprovado anteriormente. O problema decorre de regras na low application que bloqueiam recusas e desabilitam limitadores e dívida BASSEM, gerando erro 409 que se traduz em erro 500 no backoffice. Como solução, Gustavo Bertolino ajustará a lógica de idempotência para verificar o identificador da análise (ANID) no low application, permitindo que novas reanálises permitam sobrescrever dados, aprovar ou recusar conforme necessário.

-----

**Restrições de Edição e BFF na Tela de Backoffice**: Gustavo Bertolino observa que a interface de backoffice não disponibiliza a opção para modificar limitadores ou salvar novos dados nesse cenário. Discute-se se o comportamento resulta de restrições de permissão ou de bloqueios impostos pelo BFF e pelo backend. Renan Santos orienta a checagem direta do código para validar a restrição, e o time conclui que o BFF e o backend bloqueiam alterações quando há uma análise de crédito aprovada, exigindo correção na regra de código.

-----

**Métricas e Cronograma de Rollout**: Tatiana Nogueira conduz a avaliação do andamento do rollout, propondo elevar o percentual para 10% no dia seguinte e para 30% na terça-feira. Os principais entraves técnicos levantados envolvem a edição de renda, a aprovação de tickets altos e o bloqueio de reanálise na mesa de crédito. Embora Tatiana Nogueira considere pausar temporariamente frentes adicionais, Renan Santos argumenta que interromper o processo agora geraria erros operacionais no fluxo em andamento, motivando a decisão conjunta de prosseguir com a finalização dos ajustes atuais.

-----

**Fluxo de Assinatura de Contrato com Garantidor**: O time discute a experiência de assinatura de contratos envolvendo o solicitante e o garantidor. O solicitante assina diretamente na interface web, enquanto o garantidor recebe um link automático via Clicksign. Marcelo Rodrigues (Marcelinho) aponta que a ausência de um campo específico para o garantidor na interface de tarefas do backoffice pode dificultar o rastreio do status de assinatura. Para mitigar o problema, o grupo combinará um alinhamento prévio com a equipe de contratos na próxima segunda-feira para validar o comportamento e a visibilidade dos fluxos.

-----

**Planejamento do Roadmap para o Primeiro Trimestre**: Tatiana Nogueira apresenta a proposta de planejamento estratégico para o primeiro trimestre da squad de orquestração. As diretrizes priorizam a conclusão das funcionalidades pendentes, a migração de PQ transferida para janeiro, e o estímulo ao autoserviço via web para fluxos como IQ garantidor e licenciamento, com o objetivo de reduzir custos e dependência de atendimento humano. Mateus Alcova sugere otimizações de performance com a adoção de um novo design system nos widgets, enquanto Marcelo Rodrigues (Marcelinho) reforça a necessidade de unificar os workflows de pessoa, consolidando as iniciativas no planejamento de janeiro.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=OSLSzSpNHGUXVaE31RcZDxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
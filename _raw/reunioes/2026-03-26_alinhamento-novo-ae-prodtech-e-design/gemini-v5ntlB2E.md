# ð Observações  

 26 de mar. de 2026

## Alinhamento Novo AE \[prodtech e design\]

Convidados [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://www.google.com/calendar/event?eid=NnNwNjJwMzQ2Y3NqNGI5aDcxZ2o2YjlrNzBvbTRiYjI2Z3NqOGJiMjZsZ202b2htNzByNjJjYjJjZ18yMDI2MDMyNlQxMzMwMDBaIHJlbmFuLnNhbnRvczJAY3JlZGl0YXMuY29t) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit) 

  

### Resumo

Reunião de alinhamento tratou da remoção da edição da tela de resumo do Q1 e da priorização de um hub de refluxo para o Q2, adiando perfis complexos para o Q3.  
  
**Ajuste na Tela de Resumo**  
Foi confirmado que a entrega do Q1 não incluirá a opção de edição na tela de resumo, mantendo-a como um componente de contratos que apenas permite confirmar a solicitação. A ausência de edição é devida à versão 1 (V1), onde não há retorno ao fluxo após a confirmação para evitar recálculo.  
  
**Priorização do Refluxo Orquestrador Q2**  
O roadmap do Q2 priorizará a integração de novos componentes, o fluxo de fallback para o consultor, e o desenvolvimento de um hub de refluxo, que permitirá o autosserviço para clientes. Foi decidido que a resolução técnica do refluxo (lógica de reflow) é fundamental para flexibilizar o orquestrador.  
  
**Escopo Q3 e Elegibilidade**  
Perfis complexos, como o cliente IQ (quitação) e Não Dono, foram adiados para Q3, pois exigem adaptações nas telas e no processo de análise de crédito. A remoção total do filtro de elegibilidade também foi movida para Q3, visto que apenas 3 novos componentes não cobrem todos os perfis existentes.

### Detalhes

  - **Remoção de Tela e Avaliação de Viabilidade**: Rafaela Grochewski iniciou a reunião questionando Tatiana Nogueira sobre o motivo da remoção de uma página específica, provavelmente ligada a componentes de contrato, um tópico polêmico no Neida. Tatiana Nogueira solicitou a opinião de Rafaela Grochewski e o acesso ao Figma para avaliar se seria possível iniciar o projeto sem a tela de resumo, mencionando a necessidade de verificar as telas intermediárias e se haveria necessidade de mudar algo na tela anterior, como o nome de um botão.
  - **Atraso em Dependências e Cobrança de Times**: Leonardo Sciola levantou a questão de quatro dependências em atraso, previstas para o dia 20, sendo duas relacionadas à MarTech (motores e CRM). Tatiana Nogueira confirmou que os times das áreas em questão estão cientes das dependências e que a cobrança está sendo feita nos canais criados, sendo a reunião de amanhã um momento oportuno para a cobrança ao vivo.
  - **Status de Dependências de Contracts**: Leonardo Sciola mencionou que, em reuniões anteriores, algumas dependências já estavam em andamento, citando que as de \*contracts\* para Q1 estavam prontas. Tatiana Nogueira afirmou que precisa confirmar o status com o Gui Malinsk, e eles alinharam que Tatiana Nogueira tinha seis dependências listadas, o mesmo número que Leonardo Sciola.
  - **Ajuste na Tela de Resumo (Q1 Delivery)**: Com a entrada de Renato Filippelli, Tatiana Nogueira trouxe dois temas, sendo o primeiro a descoberta de que a entrega do Q1 não incluiria mais a tela do componente de resumo, que fica antes do contrato. O objetivo era entender a mudança, checar se era preciso adaptar algo em outras telas e obter a percepção de Rafaela Grochewski.
  - **Clarificação sobre a Tela de Resumo e Edição**: Renato Filippelli esclareceu que a ausência do resumo se devia ao fato de que, na V1, não há como editar as informações, o que foi definido pelo time. Rafaela Grochewski confirmou que a tela de resumo existe no fluxo após a confirmação do Pix e antes da política de contratos (BSP), e Renato Filippelli afirmou que essa tela de resumo vai continuar existindo e é um componente de contratos, responsável por não permitir a edição.
  - **Confirmação da Experiência e Ausência de Edição**: Tatiana Nogueira confirmou que a tela de resumo existirá, porém sem a opção de edição, diferentemente do que havia sido planejado no material do \*kickoff\*. O botão da tela de resumo será "confirmar a solicitação", e o cliente terá que seguir em frente ou a proposta será cancelada, pois não haverá a opção de retorno ou edição na V1.
  - **Roadmap de Q2 e Escopo do Time**: O segundo tópico principal foi a discussão do \*roadmap\* de Q2 para as \*squads\* de \*Business Platform\*, pois o escopo para as \*squads\* de \*core components\* (vistoria, renda, residência, portal de operações) já estava claro. O time de Formalização planeja a integração dos novos componentes no orquestrador, a criação de um fluxo de \*fallback\* para o consultor, e a remoção do filtro de elegibilidade após a implementação dos novos perfis.
  - **Discussão sobre o Filtro de Elegibilidade e Perfis Adicionais**: Aurélio Saraiva comentou que a política de elegibilidade deve durar mais tempo, pois apenas a criação dos três componentes não é suficiente para a remoção total do filtro. Eles precisam tratar outros perfis, como o de não proprietário do veículo e o de quitação (IQ), que não são cobertos pelos componentes de vistoria, renda e residência, indicando que essas experiências precisam ser adaptadas e construídas.
  - **Desafios na Experiência do Cliente IQ e Não Dono**: Renan Santos observou que os temas IQ (quitação) e Não Dono não possuem um componente visual pronto, o que exigirá adaptação das telas existentes. Para IQ, seria necessário pedir a quitação da dívida, possivelmente solicitando um documento ao cliente sem depender do Comercial. Para o Não Dono, seriam necessários os dados da pessoa garantidora e uma análise de crédito correspondente, o que requer o entendimento do processo completo.
  - **Priorização de Refluxo no Orquestrador para Q2**: Aurélio Saraiva sugeriu que IQ e Não Dono fossem adiados para Q3, e Renan Santos destacou que os times de Orquestração e Arquitetura não têm grandes entregas (\*epics\*) para Q2, o que abre espaço para antecipar o tratamento de refluxo. Aurélio Saraiva reforçou que a resolução do refluxo é fundamental, especialmente a flexibilização do orquestrador para permitir que o cliente refaça tarefas (como biometria ou dados bancários) que falharam após a política de risco rodar em \*background\*.
  - **Estratégia de Refluxo e Autosserviço**: Tatiana Nogueira está analisando a base atualizada de refluxos para identificar oportunidades de evitá-los ou, quando não for possível, habilitar o autosserviço. Eles concordaram que a resolução técnica do refluxo (a lógica de \*reflow\*) deve ser prioridade para o orquestrador, cabendo aos times de componentes estarem preparados para receber o cliente de volta na tela.
  - **Proposta da Hub para Tratamento de Refluxo**: Rafaela Grochewski propôs a criação de uma \*hub\* como solução para o refluxo, que forneceria visibilidade ao usuário sobre o processo, incluindo uma linha do tempo e o status atual, permitindo que eles voltassem para resolver pendências. O time de Orquestração seria o responsável pelo desenvolvimento dessa \*hub\*.
  - **Priorização da Hub para Redução de Descarte (Q2)**: O consenso foi priorizar a criação da \*hub\* em Q2 para evitar o descarte de clientes, facilitando o autosserviço no refluxo. Aurélio Saraiva sugeriu que temas que envolvem atendimento comercial (IQ e Não Dono) sejam deixados para Q3, enquanto se foca em refinar o fluxo de formalização e validações.
  - **Alinhamento do Roadmap para Q2 e Q3**: Tatiana Nogueira finalizou, resumindo as prioridades: Q2 focará no fluxo de \*fallback\* para o consultor, integração dos novos componentes e a \*hub\*; Q3 ficaria para a remoção do filtro de elegibilidade, IQ, Não Dono e o portal de operações para atendimento comercial. Eles também discutiram brevemente que a opção de edição na tela de resumo será adicionada posteriormente, mas isso depende da resolução do refluxo de recálculo de oferta.

### Próximas etapas sugeridas

  - Tatiana Nogueira irá atualizar o slide do kick-off para refletir que a tela de resumo de contrato existirá, mas sem a opção de edição.
  - Tatiana Nogueira irá se alinhar com Amanda TopUp para verificar como ficarão os perfis.
  - Tatiana Nogueira irá descobrir qual é o processo para o cenário 'não dono' do veículo.
  - Tatiana Nogueira irá desenhar a visualização do roadmap para Q2 e Q3 e enviar para os participantes da reunião.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=yIpQurz94R8HxNmPo1yBDxIWOAIIigIgABgFCA&detailid=standa
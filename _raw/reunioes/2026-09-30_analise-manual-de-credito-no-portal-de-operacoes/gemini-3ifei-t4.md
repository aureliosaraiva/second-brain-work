# **ð Observações**  

 set. 30, 2026

## **Análise manual de crédito no portal de operações**

convidado [Julia Santos](mailto:julia.santos@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Carolina Panissa](mailto:carolina.panissa@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Vilka Beckler](mailto:vilka.beckler@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Flávio Costa Schechter~~](mailto:flavio.costa@creditas.com.br) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com)

Anexos [Análise manual de crédito no portal de operações](https://calendar.google.com/calendar/event?eid=MHNuOWs2aXNrMnNjdHNkaWo1ZW8ycHQwMGcgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

Revisão da esteira de crédito com debates sobre limitadores e flexibilização de regras.  
  
**Fallback e ajuste de valores**  
Divergências no valor de quitação de veículo exigem confirmação comercial no momento da assinatura.  
  
**Análise manual e limitadores**  
Equipe debateu opções técnicas para centralizar limitadores e garantir autonomia em ajustes de crédito.  
  
**Soberania do motor de crédito**  
Decisão de governança sobre a soberania do motor foi encaminhada para alinhamento com lideranças.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura para limitadores na esteira nova** A definição da arquitetura para manipulação de limitadores de crédito manual na esteira nova foi deferida para alinhamento com um colegiado maior e com o time de pricing.
  - **Revisão da regra de soberania do motor** O time de crédito remeteu a discussão aos gestores para definir como viabilizar simulações manuais e flexibilizar a regra de soberania do motor.

  
  

### **Próximas etapas**

  - \[Tatiana\] Ajustar processo comercial: Contatar o cliente antes da assinatura do contrato para confirmar os valores de IQ.
  - \[O grupo\] Atualizar tela oferta: Incluir o desconto dos valores de IQ na tela de oferta baseando-se nas informações fornecidas pelo cliente no momento do lead.
  - \[Renan\] Refinar portal operações: Realizar a reunião de refinamento sobre o portal de operações para Greyzone com o time.
  - \[Renan\] Validar fluxo core: Confirmar se o core suporta tecnicamente o novo fluxo de análise manual de crédito proposto.
  - \[Renan\] Verificar outputs política: Consultar Fernando para confirmar se os outputs da política retornados no estado Greyzone são idênticos aos da política aprovada.
  - \[O grupo\] Definir armazenamento limitadores: Organizar uma reunião com os stakeholders relevantes para definir onde os dados dos limitadores de crédito serão armazenados.
  - \[Marcelo Lucio Onofre Nogueira, Renan Santos, Marcelo Rodrigues (Marcelinho), Renato Filippelli\] Revisar regra motor: Revisar a regra de soberania do motor de política em cenários de simulação e análise manual para permitir sobreposição de parâmetros conforme necessidade do time de crédito.
  - \[Julia Santos, Carolina Panissa, Vilka Beckler\] Agendar Reunião Crédito: Agendar reunião com Flávio e o time de crédito para discutir a viabilidade da simulação de crédito e pricing.
  - \[A equipe\] Envolver Miriam: Envolver Miriam na discussão sobre as regras de crédito e a necessidade de flexibilização para simulações.
  - \[Renan Santos\] Informar Tatiana: Informar Tatiana sobre os resultados da conversa com o time de crédito para manter o alinhamento da engenharia.

  
  

### **Detalhes**

  - **Problemas com Fallback e Divergência no Valor de Quitação de Veículo**: Julia Santos relatou um caso em que um valor liberado de R$ 1.300 deu fallback para o MDO e chegou com um valor de quitação de veículo (IQ) de R$ 23.000, sem que o sistema recusasse a operação previamente por falta de limite. Tatiana Nogueira explicou que algumas pessoas informam o IQ e outras não na consulta inicial, e quando o boleto chega com valor superior, não é possível editar o valor solicitado. Como consenso e proposta de melhoria, Tatiana Nogueira sugeriu que o comercial entre em contato no momento da assinatura para confirmar valores e permitir edições.
  - **Ausência de Recusa Automática para Limites Insuficientes de IQ**: Julia Santos argumentou que, caso o valor liberado não cubra o IQ informado no início da jornada, a proposta deveria ser recusada automaticamente em vez de avançar para a tela de oferta. Carolina Panissa avaliou que o problema pode decorrer da política não computar o máximo da operação, comparando o IQ com zero. Tatiana Nogueira reconheceu que existem ajustes pendentes para tratar esses cenários de forma adequada.
  - **Transição para o Portal de Operações para Greyzonia**: Tatiana Nogueira indicou o direcionamento para discutir o portal de operações voltado a Greyzonia, informando que Renan Santos realizou ajustes para que o time refine o tema no período da tarde. Renan Santos apresentou um panorama geral das opções debatidas para lidar com análises manuais e limitadores.
  - **Dinâmica de Análise Manual de Crédito e Limitadores**: Renan Santos detalhou que na esteira antiga, limitadores de crédito (como LTV, valor mínimo e valor máximo) definidos na política podem ser alterados manualmente por analistas no core, sobrescrevendo as regras padrão de pricing. Renan Santos exibiu uma tela do MDO para ilustrar como analistas manipulam o LTV, critérios operacionais e limites de aprovação.
  - **Proposta da Opção A para Centralização de Limitadores na LAP**: Na opção A apresentada por Renan Santos, todos os dados de limitadores seriam gravados na Low Application Proposal (LAP), estabelecendo-a como a fonte da verdade para o Proposal Plan e o Pricing. Renan Santos destacou que esta alternativa é a mais complexa e requer alterações profundas na forma como o pricing busca dados de motores.
  - **Proposta da Opção B com Reexecução da Política de Crédito**: Na opção B detalhada por Renan Santos, nenhum dado de limitador seria gravado na LAP. A tarefa de análise manual manipularia os dados e, ao confirmar, acionaria novamente a política de crédito com os parâmetros ajustados para que o Proposal Plan consumisse o resultado. Julia Santos questionou se a reexecução constante da política geraria custos desnecessários.
  - **Condicionantes para Execução e Resposta Assíncrona da Política**: Renan Santos e Renato Filippelli discutiram que a reexecução da política ocorreria especificamente quando o retorno indicasse Grey Zone. Renan Santos pontuou que o fluxo exigiria que a tarefa aguardasse o retorno assíncrono da execução da política antes de ser concluída.
  - **Escopo Transversal e Específico dos Limitadores por Produto**: Renato Filippelli questionou se os limitadores aplicam-se a múltiplos produtos, ao que Renan Santos e Marcelo Rodrigues (Marcelinho) esclareceram que restrições como o comprometimento de renda funcionam transversalmente em empréstimos de veículos, imóveis e motos, enquanto outras regras de risco variam conforme o produto financeiro.
  - **Riscos de Interrupção em Fornecedores na Opção B**: Marcelo Rodrigues (Marcelinho) alertou que, na opção B, eventuais falhas em fornecedores externos (como bureaus) paralisariam a esteira por completo, removendo a capacidade de aprovação manual fora do sistema. Renato Filippelli e Renan Santos ponderaram que indisponibilidades de fornecedores já afetam o processo atual de forma semelhante.
  - **O Crivo como Fonte da Verdade e Flexibilidade Operacional**: Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que o Crivo foi adotado como fonte da verdade para limitadores na esteira nova para permitir que o time de crédito altere regras por propostas específicas sem exigir modificações complexas de código. Fernando Guimaraes De Andrade Ferreira Dos Santos sugeriu que a opção B poderia utilizar uma flag para reexecutar apenas os limitadores alterados manualmente.
  - **Autonomia e Auditoria nas Sobrescritas Manuais de Crédito**: Fernando Guimaraes De Andrade Ferreira Dos Santos, Renan Santos e Marcelo Lucio Onofre Nogueira debateram se as alterações manuais exigiam tickets para a equipe de motores ou se ocorreriam automaticamente. Julia Santos e Marcelo Lucio Onofre Nogueira enfatizaram que analistas de crédito precisam de autonomia para definir valores dentro de limites aceitáveis, garantindo rastreabilidade nas plataformas.
  - **Centralização e Rastreabilidade via Chamadas ao Pricing**: Marcelo Lucio Onofre Nogueira defendeu que manter a chamada ao Pricing após a execução da política assegura rastreabilidade e mantém o motor de precificação agnóstico em relação às unidades de negócio (BUs). Renato Filippelli sugeriu que a Low Application Proposal (LAP) gerenciasse a chamada dupla, mas Marcelo Rodrigues (Marcelinho) contestou a necessidade de manutenção de estado na LAP.
  - **Desafios de Simulação em Tela com Overrides de Parâmetros**: Marcelo Rodrigues (Marcelinho) apontou que simulações com overrides manuais aumentam a complexidade sistêmica, pois componentes como o Low Application Proposal precisariam conhecer todos os limitadores possíveis. Renan Santos esclareceu que as simulações utilizariam os valores padrão obtidos na primeira execução da política em Grey Zone.
  - **Soberania do Motor e Restrições para Sobrescrita de Inputs**: Marcelo Lucio Onofre Nogueira ressaltou que o motor de pricing e crédito é soberano, priorizando os cálculos da política sobre inputs externos, exceto em fluxos específicos. Renan Santos argumentou que seria necessária uma versão de pricing que permitisse a sobreposição de inputs para fins de simulação, enquanto Marcelo Lucio Onofre Nogueira alertou sobre os riscos de governança ao conceder essa prerrogativa.
  - **Soberania do Motor de Crédito e Regras de Override**: O problema central debatido foi a premissa de que o motor de crédito é soberano, a qual Marcelo Lucio Onofre Nogueira defendeu como regra padrão do sistema arquitetural. Em contrapartida, Marcelo Rodrigues (Marcelinho) e Renan Santos argumentaram que essa soberania não atende às necessidades reais do produto, pois impede ajustes e simulações adequadas na esteira. Marcelo Rodrigues (Marcelinho) apontou que o motor não deveria ser tratado como soberano absoluto, visto que a prática operacional exige quebras nessa regra para atender corretamente ao negócio. Renan Santos complementou a discussão focando inicialmente em cenários de alta, enquanto a equipe avaliava os impactos operacionais e as consultas externas que podem gerar riscos não previstos pelo motor automatizado. Como consenso preliminar, a equipe identificou a necessidade de reavaliar essa premissa arquitetural em instâncias superiores.
  - **Necessidade de Autonomia para Ajustes Manuais e Casos Específicos**: A discussão abordou a dificuldade de lidar com cenários em "zona cinzenta" (Greyzone) e a necessidade de autonomia humana para modificar parâmetros definidos pelo motor de crédito. Carolina Panissa explicou que existem cenários específicos, como o atendimento a taxistas, onde o motor calcula um indicador de LTV (Loan-to-Value) de 90%, mas a operação requer a redução para 30% por questões de risco e enquadramento. Carolina Panissa e Marcelo Rodrigues (Marcelinho) enfatizaram que a esteira não pode operar 100% de forma automática, havendo inclusive exigências regulatórias mencionadas por Carolina Panissa que obrigam a existência de uma mesa de análise humana para tomar decisões, impedir fraudes ou tratar exceções. A decisão foi de que a equipe precisa manter a capacidade de alterar valores e limitadores para baixo conforme a análise de risco individual.
  - **Impacto da Soberania do Motor nas Simulações da Mesa de Crédito**: O problema levantado foi a inviabilidade de realizar simulações livres na mesa de crédito caso a dependência do motor seja estritamente soberana. Renan Santos explicou que, sem a possibilidade de alterar temporariamente os parâmetros para teste sem gravar na fonte oficial, a opção de simulação é completamente perdida. Carolina Panissa reforçou que os ajustes de valores e limitadores funcionam como ferramentas de análise de risco para enquadrar um lead viável em perfis aceitáveis, e Julia Santos pontuou que o debate estava se estendendo. Como consenso, concluiu-se que o modelo atual impede a simulação livre de preços e propostas, exigindo uma revisão sobre como flexibilizar a regra sem eliminar a soberania técnica defendida por Marcelo Lucio Onofre Nogueira.
  - **Encaminhamento da Decisão de Governança para André e Flávio**: A discussão recaiu sobre a responsabilidade de alterar as regras de política de crédito. Marcelo Lucio Onofre Nogueira sugeriu retornar à prancheta junto com a equipe de Pricing e consultar Miriam, observando que a autonomia de limitar LTVs já era uma diretriz antiga de política de crédito que não considerou as necessidades operacionais da mesa de análise. Julia Santos esclareceu a estrutura hierárquica, informando que a equipe de políticas de crédito responde a André (via Tega), enquanto a mesa de crédito responde a Flávio, que por sua vez também reporta a André. Diante disso, Renan Santos e o grupo decidiram direcionar o problema para a alçada de André e Flávio, combinando levar o tópico para o canal de crédito e risco para definir se a regra de soberania do motor pode ser flexibilizada.
  - **Avaliação de Unificação de Etapas e Próximos Passos Técnicos**: O grupo avaliou soluções técnicas alternativas, incluindo a proposta de unificar as etapas de crédito e Pricing discutida anteriormente em reuniões com Miriam e Gustavo, embora Renan Santos tenha ressaltado que tal unificação ainda não resolveria o problema específico da simulação manual. Marcelo Rodrigues (Marcelinho) lembrou que a unificação serviria para evitar ciclos duplicados de execução (rodar crédito, depois Pricing, depois crédito novamente). Renan Santos mencionou uma alternativa hipotética de criar uma política de simulação separada (PAC), mas descartou a ideia por ser lenta e ineficiente. Ficou decidido que a equipe de crédito (com Julia Santos e outras pessoas participantes) articulará uma conversa direta com Flávio, Miriam e Gustavo para buscar uma solução de flexibilização, enquanto o time de engenharia (representado por Renan Santos, Marcelo Lucio Onofre Nogueira e Tati) aguardará o desfecho para implementar os ajustes técnicos necessários na orquestração.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-5F_m1QdUy9VGSpCXtx0DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# **ð Observações**  

 ago. 3, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA4MDNUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Gravação](https://drive.google.com/file/d/1W5wrGR0p-Cwi4kJFP_LEXuDFV-45GZv2/view?usp=drive_web) 

  
  

### **Resumo**

A reunião definiu o fluxo técnico do Interveniente Quitante, alinhando integração de sistemas e processos de formalização.  
  
**Definição do fluxo operacional**  
O fluxo inicial prioriza uma entrega rápida mantendo a estrutura atual para evoluir em automações futuras. Dados do Banco Central servirão apenas como indicador devido à possível defasagem das informações.  
  
**Integração técnica de sistemas**  
Ficou decidido o armazenamento de um valor booleano no ativo para indicar a existência do Interveniente Quitante. O time comercial deve classificar documentos na plataforma para garantir a integração com sistemas de pagamento.  
  
**Validação e formalização contratual**  
A assinatura do contrato ocorrerá após a validação da formalização para garantir a segurança jurídica do processo. O desembolso financeiro precede a baixa do gravame antigo com monitoramento automatizado.

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama\] Validar aprovação contrato: Confirmar com o time de formalização se a assinatura do contrato ocorre automaticamente ou se requer aprovação manual.
  - \[Renan Santos\] Verificar uso LAP: Validar se a equipe utiliza dados da plataforma LAP para dar suporte a análise de IQ no novo sistema.
  - \[Renan Santos\] Confirmar política AC: Confirmar se a nova política de análise de crédito gera output com informações de IQ.
  - \[Ronaldo Dias\] Ajustar backoffice: Implementar funcionalidade no backoffice para permitir a classificação e o input de tipos de documentos durante o upload.
  - \[Mateus Alcova\] Listar documentos: Consultar a Citas dev para mapear as listagens de documentos necessárias para o seletor do portal.
  - \[Erika Miwa Takahama\] Mapear motivos de recusa: Identificar a necessidade de adicionar novos motivos de recusa ou pendencia para tarefas de formalizacao de debito. Confirmar se os motivos vigentes sao suficientes ou se um novo motivo deve ser criado.
  - \[Erika Miwa Takahama\] Validar regras de recusa: Agendar reuniao com Thai ou Dalton para revisar o mapeamento dos motivos de pendencia. Incluir Julia ou Carol para garantir o alinhamento com as regras do time de credito.
  - \[Erika Miwa Takahama\] Validar interface: Concluir a interface das decisoes assistidas voltada para comercial e formalizacao. Confirmar os campos necessarios para que as equipes consigam finalizar as operacoes.

  
  

### **Detalhes**

  - **Fluxo da V0 para Interveniente Quitante Externo**: Erika Miwa Takahama apresentou o fluxo planejado para a V0 do Interveniente Quitante (IQ) externo, definido como o lead que possui um financiamento de veículo ativo em outra instituição financeira que a Creditas quitará. O objetivo é priorizar uma entrega rápida, mantendo a estrutura próxima à atual e evoluindo para automações em versões futuras.
  - **Identificação do Interveniente Quitante**: Discutiu-se a dúvida sobre o momento e o método de identificação do IQ, com incertezas se a política de crédito ou o sistema MDO realiza essa verificação. Atualmente, o sistema aprova ou recusa com base no valor da dívida informado pelo cliente, sendo que a confirmação detalhada ocorre apenas na fase de formalização.
  - **Utilização de dados do Banco Central**: O grupo analisou a viabilidade de usar dados do Banco Central (BACEN) na política de crédito para identificar dívidas. Gustavo Bertolino e Renan Santos observaram que, embora a política antiga utilizasse o BACEN, não há certeza se a nova política de Análise de Crédito (AC) incorpora esses dados, sendo essencial verificar se existe uma saída específica para o IQ.
  - **Momentos do acionamento da tarefa de vendas**: Houve um debate sobre o melhor momento para criar a tarefa de "decisões assistidas" para o time comercial. O consenso foi de manter o acionamento próximo ao final do funil, antes do contrato, para evitar o contato comercial precoce e minimizar o custo operacional de tarefas desnecessárias.
  - **Limitações dos dados do BACEN**: Vinicius Rodrigues explicou que o BACEN indica dívidas, mas não garante que se referem ao veículo usado como garantia. Utilizam-se cálculos aproximados para inferir a relação entre a dívida e o veículo, mas essa análise não é 100% precisa, necessitando de validações posteriores.
  - **Confiabilidade e atualização das informações**: Aurelio Saraiva e Ronaldo Dias destacaram que os dados do BACEN não são em tempo real, podendo haver uma defasagem de até três meses. Portanto, esses dados servem como um indicador ("proxy") e não como verdade absoluta, exigindo confirmações adicionais no decorrer do processo.
  - **Definição técnica de Interveniente Quitante**: A equipe diferenciou o IQ de outras dívidas condicionadas. O IQ refere-se especificamente ao veículo alienado. Outras dívidas, embora possam ser quitadas para liberar comprometimento de renda, não constituem um "Interveniente Quitante" no contexto do contrato do veículo.
  - **Validação via Detran e Gravame**: Renato Filippelli e Aurelio Saraiva discutiram a possibilidade de consultar o Detran para verificar o gravame do veículo. Embora seja uma boa prática, a equipe ponderou sobre custos e a viabilidade técnica de consultar essa informação de forma independente ou via sistema de gestão de ativos.
  - **Armazenamento da informação de IQ**: Ficou definido que, no asset, seria armazenado apenas um valor booleano (sim ou não) indicando a existência de IQ, visto que o valor monetário da dívida é variável e depende do boleto fornecido pelo cliente para o pagamento.
  - **Processo de formalização e validação de documentos**: Erika Miwa Takahama detalhou que, após a submissão dos documentos pelo comercial, a tarefa é encaminhada para o time de formalização. Este time realiza verificações de fraude e conformidade do boleto utilizando a plataforma da CETIP/B3.
  - **Fluxo de pagamento e liberação de recursos**: O desembolso ocorre antes da baixa no gravame antigo para viabilizar a quitação da dívida anterior, assumindo-se o risco operacional dessa ordem. Após o pagamento, um sistema robô ("teimosinha") verifica periodicamente a baixa do gravame e a inclusão da Creditas.
  - **Assinatura do contrato**: Ronaldo Dias e Mateus Alcova concordaram que o cliente deve assinar o contrato após a aprovação da formalização, seguindo o padrão atual para garantir segurança jurídica e processual, evitando que o cliente assine antes de haver uma validação do débito.
  - **Upload e classificação de documentos**: Foi identificado que, na tela de upload de documentos, o time comercial precisará de um campo de seleção para categorizar o arquivo (ex: relacionado a IQ ou outro motivo), permitindo que o sistema processe as informações corretamente através da API de documentos.
  - **Exibição do valor de liquidação ao cliente**: A equipe discutiu a necessidade de exibir na tela de resumo o valor líquido que o cliente receberá, após a dedução do valor do IQ. Esta medida visa transparência sobre o montante que será descontado para a quitação da dívida.
  - **Integração com BSP Contracts**: Renato Filippelli esclareceu que o sistema BSP Contracts precisa receber os dados do débito (valor, boleto, banco de origem) via sub-recurso de débitos da LAP (Lead Application Platform). Sem essas informações estruturadas, o processo de pagamento automático não ocorre.
  - **Pagamento do débito pelo cliente ou Creditas**: Vinicius Rodrigues e Renan Santos abordaram o cenário onde o cliente pode optar por quitar a dívida por conta própria. Nesse caso, o fluxo comercial muda, pois a tarefa fica pendente até que o cliente comprove a quitação, sem a necessidade da atuação da Creditas para realizar o pagamento.
  - **Dados necessários para integração**: Ficou estabelecido que o time comercial precisará coletar e inserir informações como nome do banco, CNPJ e valor do débito para garantir a integração com o BSP Contracts e a viabilidade da automação futura.
  - **Evolução para V1 e V2**: Erika Miwa Takahama explicou que, na V1 e V2, o foco será mover a coleta de documentos para um modelo de autoatendimento, onde o próprio cliente envia a documentação necessária, reduzindo a complexidade de regras de negócio manuais.
  - **Gestão de múltiplas pendências no comercial**: Renan Santos esclareceu que, caso haja mais de uma pendência (ex: IQ e "UF divergente"), o sistema gerará uma única tarefa. As orientações específicas sobre como resolver cada problema serão inseridas nas notas ou comentários da tarefa, garantindo que o comercial saiba o que deve ser tratado.
  - **Utilização de ferramentas de validação**: Erika Miwa Takahama confirmou que o time de formalização utiliza o sistema Crivo da B3 para validações de CETIP. A equipe discutiu a necessidade de mapear se esse acesso é automatizado ou manual e como integrar esses resultados ao portal da Creditas.
  - **Mapeamento de motivos de recusa e pendência**: A equipe concordou em revisar e mapear os motivos de recusa e pendência na tarefa de formalização, garantindo que as categorias existentes sejam suficientes ou criando novas caso necessário, para evitar tarefas desnecessárias ao time de crédito.
  - **Fluxo de refluxo de contratos para o comercial**: Renan Santos esclarece que o processo de "refluxo" para a política de contrato destina-se ao setor comercial para a resolução de pendências, permitindo o avanço das etapas. A medida é apresentada como uma solução temporária, dado que a estrutura para o comercial ainda está em fase de implementação; uma vez que a equipe comercial esteja plenamente capacitada para realizar a caracterização da clientela, o processo será integrado à rotina desse setor, substituindo as tarefas de decisões assistidas por fluxos diretos na carteira de cada cliente.
  - **Integração com a carteirização**: A estratégia de otimização dos fluxos de trabalho está alinhada ao trabalho realizado por Kauan e Ionara no que diz respeito à carteirização, sendo uma pauta de acompanhamento conjunto.
  - **Processo de emissão e anexação de boletos**: Gustavo Bertolino e Renan Santos revisam o fluxo operacional, confirmando que a pessoa cliente gera o boleto a partir de uma tarefa do comercial, e a equipe comercial fica responsável por anexar o documento à decisão. Posteriormente, a etapa de formalização realiza o pagamento do boleto.
  - **Análise de riscos e processo de gravame**: Gustavo Bertolino questiona a existência de risco caso a proposta de negócio não prossiga após o pagamento do boleto. Ronaldo Dias esclarece que, como o contrato já foi assinado pela parte cliente, a desistência não é um fator de risco; a única exceção seria uma falha técnica no processo de registro de gravame.
  - **Encerramento da reunião**: Após a validação do fluxo e do entendimento sobre os riscos envolvidos, Renan Santos encerra a gravação da reunião e as pessoas participantes despedem-se, com exceção de Kauan, que permanece no ambiente virtual para auxiliar Ronaldo Dias.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ytfQdxhFQzyfF9xqQ6gmDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
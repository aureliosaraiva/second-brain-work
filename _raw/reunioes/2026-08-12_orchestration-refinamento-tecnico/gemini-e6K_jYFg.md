# **ð Observações**  

 ago. 12, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA4MTJUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião definiu foco na 1 fase sequencial do fluxo de revisão para otimizar entrega inicial.  
  
**Definição da fase inicial**  
O alinhamento técnico prioriza a entrega da 1 fase sequencial do fluxo, postergando a complexidade da edição. Essa abordagem simplifica a implementação inicial via feature flags internas.  
  
**Lógica de fluxo orquestrado**  
O orquestrador gerencia organicamente a sequência dos passos sem necessidade de marcações explícitas. A detecção de alterações utiliza versões de aplicação para disparar atualizações.  
  
**Integração de interface web**  
Widgets de contrato operarão de forma autônoma ao identificar passos concluídos, garantindo fluidez na experiência do usuário. O mapeamento de rotas assegura redirecionamentos precisos para assinatura.

  
  

### **Próximas etapas**

  - \[O grupo\] Criar steps contrato: Implementar a criação dos novos passos de contrato no orquestrador como parte da entrega do fluxo de revisão. Garantir a inclusão dessa demanda no cronograma de desenvolvimento da iniciativa.
  - \[Gustavo Bertolino\] Atualizar tarefas: Corrigir a quebra de tarefas com base na decisão de remover a necessidade da marcação reflow e simplificar a lógica do fluxo. Ajustar o planejamento do escopo da iniciativa conforme o alinhamento definido.
  - \[Gustavo Bertolino\] Revisar Desenho: Analisar o desenho do fluxo e priorizar as tarefas da fase 2.
  - \[O grupo\] Implementar Flag Interna: Configurar flag interna no orquestrador para o controle do fluxo da versão do contrato.
  - \[O grupo\] Implementar Comparação: Desenvolver a lógica no orquestrador para comparar a versão da LAPP entre os passos e direcionar para formalização ou contrato.
  - \[Gustavo Bertolino\] Analisar Roteamento: Analisar a estrutura de roteamento da hub para as etapas finais. Avaliar as alternativas de implementação entre o Customer Journey Web e o widget de contrato.
  - \[Gustavo Bertolino\] Mapear Tarefas: Mapear as etapas e tarefas no épico referentes ao novo widget. Vincular as ações corretas de geração de contrato e edição de proposta ao fluxo automático.
  - \[Gustavo Bertolino\] Gerar PDF: Gerar um arquivo em formato PDF contendo os artefatos e a estrutura de tarefas definidos na reunião.
  - \[Gustavo Bertolino\] Registrar Lemonp: Registrar o uso do Lemonp nas tarefas de front-end e web. Criar sub-tarefas específicas para o layout gerado por inteligência artificial para viabilizar a medição de tempo de ciclo.
  - \[Gustavo Bertolino\] Validar Arquitetura: Discutir com a equipe de BSP e Renan a estratégia de autonomia do widget. Validar a abordagem técnica para evitar redirecionamentos inconsistentes entre fluxos novos e antigos.

  
  

### **Detalhes**

  - **Abertura e Verificação de Áudio**: A reunião teve início com ajustes técnicos de áudio realizados por Gustavo Bertolino, Ronaldo Dias, e Renato Filippelli, seguido pela definição dos artefatos de descoberta e quebra de tarefas a serem discutidos.
  - **Introdução à Iniciativa de Revisão de Proposta**: Gustavo Bertolino apresentou o estudo da iniciativa de revisão de proposta, detalhando um plano dividido em duas fases: uma focada no fluxo sequencial (sem edição) e outra permitindo a edição e o loop para reexecução da política de formalização.
  - **Escopo da Fase 1 e Fase 2**: O escopo inicial foca na bifurcação após a etapa de análise de crédito, direcionando para a revisão de proposta e, posteriormente, para a geração de contrato, excluindo inicialmente a complexidade de edição de dados e loops de formalização.
  - **Alinhamento sobre Steps de Contrato**: Houve uma discussão sobre a inclusão dos steps de contrato na entrega atual, com Renato Filippelli e Marcelo Rodrigues (Marcelinho) esclarecendo a necessidade de criar esses steps no orquestrador para garantir o funcionamento do fluxo novo, superando a visão inicial de que seriam iniciativas separadas.
  - **Necessidade de Marcador de "Reflow"**: Gustavo Bertolino levantou a dúvida sobre a necessidade de um marcador "reflow" para determinar o caminho do fluxo após a análise de formalização, recebendo esclarecimentos de que o próprio orquestrador (Temporal) gerencia essa sequência organicamente sem a necessidade de uma marcação explícita.
  - **Contexto de Execução no Temporal**: Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Gustavo Bertolino discutiram como o orquestrador (Temporal) mantém o contexto da execução, permitindo que o sistema saiba para onde derivar após uma tarefa (como a análise de formalização) ser concluída, sem confusão entre instâncias de execução.
  - **Lógica de Reexecução da Política**: Foi debatido em que cenário a política de contrato deve ser reexecutada, concluindo-se que a política deve ser delegada para decidir sobre aprovação ou geração de tarefas (como de backoffice) com base em valores ou edições, sem que o código precise conter regras fixas como limites de 50.000.
  - **Posicionamento da Tela de Revisão**: Discussões conduzidas por Renan Santos, Raul Sobota e Renato Filippelli confirmaram que a revisão da proposta deve ocorrer após a execução da política de formalização, devido à necessidade de incluir dados de débitos e garantir que o crédito esteja disponível antes de apresentar a opção de edição ao cliente.
  - **Preocupações com Edição de Dados**: O grupo abordou o desafio técnico de identificar edições na proposta em sistemas assíncronos e a necessidade de travas (guardrails) para evitar alterações indesejadas após a etapa de formalização, sendo decidido manter o foco inicial na fase de fluxo sequencial.
  - **Implementação da Fase 1 e Controle via Feature Flags**: Gustavo Bertolino detalhou a implementação da fase 1, utilizando uma feature flag para bifurcar o fluxo entre o modelo antigo (BSP) e o novo, garantindo que o widget de revisão delegue o "complete" do step para o contexto da aplicação (CJ Web).
  - **Gerenciamento de Rollout e Flags**: A equipe discutiu se o controle de rollout da nova versão deveria utilizar Flagsmith ou apenas uma flag interna no orquestrador, optando-se, em consenso, por manter uma flag interna simples, dado que o deploy pode ser controlado sem a complexidade adicional do Flagsmith, a menos que seja necessário um controle percentual.
  - **Foco na Edição de Dados (Fase 2)**: Renato Filippelli enfatizou a importância de priorizar a entrega da fase 1 para destravar o fluxo antes de avançar para a fase 2, que envolve a complexidade da edição de dados, a qual será rediscutida com dados mais precisos.
  - **Mecanismo de Gatilho para Reflow**: Analisou-se como detectar alterações na proposta para disparar um "reflow". Vinicius Rodrigues e Gustavo Bertolino concluíram que é possível utilizar a versão da aplicação (LAP) presente nos steps para comparar o estado atual com o anterior, sem necessidade de atividades externas ou novas requisições.
  - **Semântica de "Completed" em Etapas de Cliente**: Houve um debate sobre a semântica dos status das etapas (Completed vs. Approved/Rejected) para o cliente. Marcelo Rodrigues (Marcelinho) argumentou que, para o cliente, o "completed" é suficiente, independentemente de ter escolhido uma opção ou outra, visto que não se trata de uma aprovação/reprovação técnica como no backoffice.
  - **Fluxo de Rejeição do Usuário**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutem o cenário de rejeição do usuário no fluxo de ofertas, concluindo que o comportamento padrão quando o cliente não concorda com a oferta é abandonar a experiência. Não há um tratamento explícito de rejeição além do abandono do carrinho, sendo essa a expectativa atual para o comportamento do cliente.
  - **Tratamento de Gray Zones no Backoffice**: Vinicius Rodrigues levanta preocupações sobre como diferenciar leads que retornam ao backoffice devido à reexecução de políticas, especialmente em casos de "gray zone" onde a política não resolve a pendência. Gustavo Bertolino e Renan Santos observam que, atualmente, não há uma marcação específica para informar ao consultor o motivo exato do retorno, sendo necessário consultar o histórico ou as notas. Existe uma discussão futura sobre a criação de uma tarefa específica de "formalization analysis backoffice" para separar esses casos de propostas genéricas.
  - **Fluxo de Processamento de Dados**: Mateus Alcova esclarece que, quando o fluxo não é de "customer pending", o orquestrador envia a atividade para a tela de "processando dados" automaticamente por um minuto, antes de encaminhar para o hub. Existe uma possibilidade de otimização futura para reduzir esse tempo de espera de um minuto, visto que o processo de análise de backoffice é conhecido por ser mais demorado.
  - **Lógica do Orquestrador e Versão da Aplicação**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutem a necessidade de o orquestrador identificar alterações na versão da aplicação (LAP) para decidir o próximo passo de forma inteligente. Eles concordam que o orquestrador já possui acesso à versão da LAP e que, futuramente, seria ideal ter um sumarizador de metadados de alterações, permitindo que o sistema identifique ativamente se houve mudança nos dados, em vez de depender apenas de eventos assíncronos que podem ser imprevisíveis.
  - **Roteamento e Integração com a Hub**: Gustavo Bertolino discute com Mateus Alcova a integração do "CJ web" com a "hub" durante o passo de "formalization backoffice". O objetivo é garantir que o cliente aguarde a aprovação e, uma vez aprovado, o fluxo siga automaticamente para a "contract generation automatic", sem habilitar o contrato antes de sua disponibilidade.
  - **Geração e Assinatura de Contratos**: Foi decidido que a regra de habilitação do botão de assinar contrato deve verificar se a etapa de assinatura está pendente. Mateus Alcova explica que o CJ web é responsável por definir as rotas amigáveis e renderizar o widget correto com base no passo devolvido pela hub.
  - **Inteligência do Widget de Contrato**: O grupo discute se o widget de contrato deve ser inteligente o suficiente para identificar se a proposta já foi revisada, pulando a tela de resumo caso o passo "proposal review customer" esteja como "completed". Marcelo Rodrigues (Marcelinho) e Mateus Alcova concordam que o widget deveria ser autônomo para tomar essa decisão, em vez de depender de propriedades customizadas passadas pelo CJ web, pois isso garante um fluxo mais robusto para produtos futuros.
  - **Mapeamento de Rotas no CJ Web**: Gustavo Bertolino alinha que irá mapear o passo específico no CJ web para garantir que, ao final do fluxo de backoffice e aprovação, o sistema encaminhe o usuário corretamente para a assinatura de contrato, evitando exibir telas de resumo obsoletas de outros produtos. A lógica de redirecionamento deve considerar o passo pendente de assinatura para que o botão de assinatura funcione corretamente.
  - **Métricas de Ciclo de Vida para IA**: Gustavo Bertolino e Mateus Alcova discutem a necessidade de medir com precisão o tempo de ciclo ("cycle time") para tarefas que envolvem a criação de layouts com auxílio de IA ("Lemonp"). A decisão é quebrar essas atividades em sub-tarefas específicas para o layout, permitindo isolar o tempo de desenvolvimento da IA das demais atividades, garantindo que as métricas reflitam corretamente o desempenho do processo de automação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=079p9ymH04dpd-qsTD1SDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
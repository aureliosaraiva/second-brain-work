# **ð Observações**  

 ago. 4, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=b2J2YjY1b3I4cWU5N3V0OGJkamQzOHFqNWtfMjAyNjA4MDRUMTcwMDAwWiBndWlsaGVybWUubWFsaW5za2lAY3JlZGl0YXMuY29t)

  
  

### **Resumo**

A equipe definiu a migração incremental para a Fintec e planejou a arquitetura do produto Home.  
  
**Migração para Fintec**  
A equipe decidiu adotar uma estratégia de migração incremental para a conta da Fintec, descartando abordagens complexas e reduzindo o escopo inicial da migração do banco de dados.  
  
**Arquitetura e Contratos**  
A arquitetura do componente de contratos será adaptada para permitir assinaturas em tela, removendo funções acopladas e focando na integração de novos fornecedores.  
  
**Processos e Conformidade**  
O fluxo de assinaturas e a inclusão de endereços no sistema do Banco Central foram validados, mantendo a robustez e atendendo às exigências regulatórias.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Analisar relatório contábil: Investigar a thread sobre o bug dos relatórios contábeis. Identificar as causas apontadas para resolver a pendência.
  - \[Guilherme Malinski\] Comunicar Ivan: Dar devolutiva ao Ivan sobre os novos campos de endereço no BSP. Agendar uma reunião posterior com o Ivan para alinhamento da solução.
  - \[Maicon Barbosa Fiuza\] Mapear migração SQS: Mapear a estratégia de migração do SQS para Kafka ou alternativa técnica. Garantir conformidade com as novas diretrizes de comunicação entre infraestruturas.
  - \[Henrique Luiz Sousa\] Verificar priorização envio: Consultar o Ivan sobre a priorização do envio via SNS para Cing. Entender se a demanda será realizada no terceiro ou quarto trimestre.
  - \[Henrique Luiz Sousa\] Abrir chamado FDES: Abrir ticket único para o time de Foundation e Network. Detalhar a infraestrutura atual e as restrições necessárias para a migração entre contas AWS.
  - \[Guilherme Malinski\] Discutir Autofim: Puxar a conversa sobre o roadmap de Autofim. Definir os próximos passos de implementação com base no que foi discutido.
  - \[Guilherme Malinski, Ronaldo Dias\] Mapear Fluxos Home: Mapear os fluxos de negócio e perfis de clientes do segmento Home para realizar o estudo de jornadas. Esta tarefa envolve identificar as necessidades específicas de cada perfil de participante na esteira de contratos.
  - \[Ronaldo Dias\] Validar Perfil Topap: Verificar com a equipe de Analytics a expressividade numérica do perfil Topap com menos de 12 meses. O objetivo é validar se este perfil é representativo o suficiente para o objetivo de contratos de Home.
  - \[Guilherme Malinski\] Discovery Formalização Home: Realizar o discovery contínuo sobre o fluxo de formalização de Home. Isto inclui investigar o fornecedor atual, as possibilidades de migração para a solução da Click e o mapeamento das necessidades de cada perfil de participante.
  - \[Guilherme Malinski, Maicon Barbosa Fiuza\] Registrar Atividades Spike: Formalizar o registro das atividades de estudo sobre o envio de dois endereços (residencial e garantia) para o bancarizador. O detalhamento deve contemplar a validação do funcionamento do gravame automático com o endereço do ativo.
  - \[Guilherme Malinski\] Comunicar Solução Endereços: Informar Ivan e Miriam sobre a solução desenhada para o envio de endereços para o bancarizador e solicitar apoio na revisão e aprovação dos ajustes. A comunicação deve detalhar os motivos da mudança e os ganhos esperados.

  
  

### **Detalhes**

  - **Problema com a alienação da Cédula de Crédito Bancário (CCB) Mãe**: Guilherme Malinski esclareceu que a CCB Mãe apresenta um problema na desalienação ao finalizar um contrato. A responsabilidade por este ajuste está com Leandro Zacarias e o time de cartões, que realizaram o estudo sobre o comportamento de desalienação de veículos independentemente de o cliente possuir operações de cartão em aberto, não exigindo ações imediatas da equipe atual.
  - **Relatório contábil da equipe de cartões**: Natan Rodrigues De Oliveira questionou sobre um erro em relatórios contábeis mencionado por Nai. Guilherme Malinski confirmou que o contexto dessa demanda pertence ao time de cartões, especificamente a Igor, que possui maior conhecimento sobre a área contábil, e ficou de verificar a "thread" da solicitação.
  - **Migração para Fintec e abordagem de RFC**: Maicon Barbosa Fiuza apresentou uma solicitação de comentários (RFC) para a migração da estrutura da Wesp para a conta da Creditas Fintec. A decisão inicial é seguir com uma abordagem incremental, migrando partes do sistema aos poucos, em vez de uma migração "Big Bang", que foi considerada perigosa e desnecessária.
  - **Limitações de AWS e comunicação entre contas**: Aurelio Saraiva apontou restrições técnicas ao operar entre a conta da SCD e a nova conta Fintec, especificamente em relação ao uso de SQS e bancos de dados, que não possuem suporte nativo para comunicação entre contas. Foi sugerido o uso de SNS (Simple Notification Service) para trafegar mensagens entre as estruturas da Amazon Web Services.
  - **Desafios de Rede e Banco de Dados (Mongo)**: Henrique Luiz Sousa e Aurelio Saraiva discutiram as restrições de Nuvem Privada Virtual (VPC) para o cluster do MongoDB. Foi concluído que será necessário abrir um chamado para as equipes de Rede e Fundação (Foundation) para verificar a viabilidade de interligar as contas ou gerenciar o acesso ao banco de dados durante o processo de migração.
  - **Acesso ao Metabase e aplicações externas**: Renato Filippelli levantou dúvidas sobre aplicações externas, como o Metabase, que acessam componentes da SCD. Aurelio Saraiva orientou que, se houver conexão com o banco de dados, o acesso deve ser reavaliado, e a migração deve ser tratada com cuidado para garantir a continuidade operacional.
  - **Estratégia de roteamento com Kong**: Renato Filippelli questionou se seria necessário que os clientes alterassem as URLs de suas aplicações durante a migração. Aurelio Saraiva explicou que, como o Kong (Kong API Gateway) atende tanto a SCD quanto a Fintec, é possível realizar as alterações de rota de forma transparente, sem impacto para o consumidor da API.
  - **Redução do escopo da migração do banco de dados**: Após discussão sobre a complexidade de migrar o cluster do MongoDB, Henrique Luiz Sousa e Aurelio Saraiva concordaram em postergar essa etapa específica, mantendo o banco de dados na estrutura atual e reduzindo o risco e o escopo da entrega inicial.
  - **Priorização da migração do SNS para o Banco**: Natan Rodrigues De Oliveira solicitou atualização sobre a migração do envio de SNS para o Banco, visando reduzir dependências da estrutura de "Contracts". Henrique Luiz Sousa informou que conversou com Ivan e que a priorização dessa atividade será verificada para o terceiro ou quarto trimestre.
  - **Conformidade de infraestrutura (SQS vs. Kafka)**: Natan Rodrigues De Oliveira e Aurelio Saraiva debateram a necessidade de separar o SQS em Kafka. Aurelio Saraiva explicou que o SQS deve ser usado para processamento em segundo plano dentro da própria aplicação, enquanto o Kafka seria o ideal para comunicação entre aplicações, sugerindo a refatoração antes da migração para manter a conformidade.
  - **Atualização da arquitetura de Contracts**: Guilherme Malinski detalhou as adequações na arquitetura do componente de "Contracts", incluindo a funcionalidade de assinatura em tela para o produto consignado, permitindo que o cliente visualize e assine o contrato sem a necessidade de acessar e-mail ou SMS.
  - **Discovery do projeto "Home" e orquestração**: Foi discutido o próximo passo para o produto "Home". Aurelio Saraiva sugeriu não iniciar o desenvolvimento imediato, mas realizar um trabalho de descoberta (discovery) para integrar novos fornecedores de assinatura e orquestrar o processo dentro do componente de "Contracts".
  - **Eficiência em processos manuais de Home**: Ronaldo Dias destacou que, após a geração do contrato, os processos de "Home" são atualmente manuais e controlados por planilhas e ferramentas como Pipefy. A implementação de soluções sistêmicas trará ganhos significativos de eficiência.
  - **Desacoplamento de serviços (Pagamento e Onboarding)**: Guilherme Malinski, Henrique Luiz Sousa e Aurelio Saraiva discutiram a remoção de funções como "solicitação de pagamento" do escopo do "Contracts". A orientação é que o orquestrador deve chamar serviços separados, e não manter essa lógica acoplada, o que exigirá a definição de responsabilidades entre as equipes.
  - **Estratégia para Autofim**: Aurelio Saraiva aconselhou a não focar em mudanças específicas para "Autofim" agora, pois o produto deve ser reconstruído naturalmente após a migração do "Autocet" para a nova arquitetura.
  - **Fluxos de contrato e validação de documentos**: Renato Filippelli e Aurelio Saraiva discutiram a complexidade do fluxo de assinatura em relação às validações de biometria e documentoscopia. Foi reafirmado que o contrato pode ser gerado e assinado antes da validação documental, com o fluxo de "vai e vem" sendo gerido apenas em caso de divergência nos dados.
  - **Metas e volumetria para Home**: Ronaldo Dias mencionou a meta de atingir 5% dos contratos de "Home" no quarto trimestre, sugerindo focar em perfis de "Topup" com menos de 12 meses, que possuem um fluxo mais simples e podem ser um bom ponto de partida para o discovery.
  - **Fornecedores de assinatura digital**: Foi discutido que o fornecedor atual para "Home" pode ser a Valid, mas que o processo é manual. O grupo precisará estudar como integrar novos fornecedores e como lidar com as variações de contratos e assinaturas, considerando as limitações dos fornecedores atuais.
  - **Requisito de área logada para participantes**: Guilherme Malinski perguntou se os participantes da assinatura (como cônjuges ou garantidores) precisariam de uma área logada na Creditas. Ronaldo Dias esclareceu que, por ser uma ação pontual, não parece ser necessário o desenvolvimento de uma área logada específica para esses participantes.
  - **Complexidade de participantes em operações Home**: Ronaldo Dias explicou que operações de "Home" podem envolver múltiplos participantes (solicitante, cônjuge, parentes, múltiplos donos de imóvel), diferentemente do crédito automotivo. O sistema atual possui limitações de modelagem que o time precisa mapear antes de implementar a nova estrutura.
  - **Próximos passos e pontos de contato para Home**: Guilherme Malinski planejará agendas para o discovery contínuo. Ronaldo Dias recomendou Jéssica Gonçalves (formalização) e Susana Nogueira (operações cartorárias e desembolso) como pontos de contato chave para entender o fluxo de "Home".
  - **Requisito regulatório de endereços no BSP**: Guilherme Malinski e Maicon Barbosa Fiuza discutiram a necessidade regulatória do Banco Central de incluir tanto o endereço residencial quanto o endereço do veículo (garantia) no sistema do bancarizador (BSP). Compliance vetou a substituição do endereço residencial, exigindo o envio de ambos.
  - **Implementação dos novos campos de endereço**: Maicon Barbosa Fiuza apresentou uma alteração rápida no código para incluir o endereço da garantia na API do BSP. Henrique Luiz Sousa reforçou a importância de garantir que, caso o endereço do veículo não esteja disponível, o fluxo continue utilizando o endereço da pessoa, garantindo a robustez da solução.
  - **Processo de Registro de Gravame**: Maicon Barbosa Fiuza abordou a necessidade de tratar a integração com o sistema bancário referente ao Gravame. Foi alinhado entre Maicon Barbosa Fiuza e Guilherme Malinski que a equipe deve iniciar o envio dos dados do veículo para esse sistema, sendo esta uma etapa necessária para o prosseguimento das atividades.
  - **Criação de Spike e Validação Técnica**: Guilherme Malinski se comprometeu a criar uma "spike" (tarefa de pesquisa técnica) e vinculá-la ao estudo previamente iniciado por Maicon Barbosa Fiuza. O objetivo desta atividade é validar se o gravame automático está sendo extraído corretamente do "asset da garantia" e não do "asset da residência". Esse fluxo de informações exige a validação do que é buscado no sistema de Asset, além de uma verificação no sistema de Person quanto a possíveis mudanças ou atualizações referentes ao endereço residencial do cliente.
  - **Comunicação com Stakeholders**: Guilherme Malinski detalhará os pontos técnicos na tarefa e comunicará Ivan sobre o estudo e a solução proposta. Para atender ao pedido de Renato, Guilherme Malinski decidiu não agendar uma reunião formal neste momento, optando por detalhar as informações diretamente para Ivan, garantindo que o time esteja ciente da solução e possa oferecer suporte na aprovação dos ajustes e na revisão de testes, caso necessário.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=qQSfi9Qo3SLXkMRjtZFzDxIUOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# **ð Observações**  

 ago. 18, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=b2J2YjY1b3I4cWU5N3V0OGJkamQzOHFqNWtfMjAyNjA4MThUMTcwMDAwWiBndWlsaGVybWUubWFsaW5za2lAY3JlZGl0YXMuY29t)

  
  

### **Resumo**

Reunião de migração discutiu padronização técnica via Kafka e alinhamento estratégico com o time do Banquinho.  
  
**Arquitetura de Mensageria**  
Decidiu-se migrar a comunicação entre as aplicações para Kafka visando padronização. A proposta visa unificar as dependências do Simple Queue Service e Simple Notification Service.  
  
**Otimização de Processos**  
Equipe validará a necessidade de filas de atualização de contratos. O objetivo é reduzir complexidade e evitar discrepâncias de dados entre o banco de dados e sistemas externos.  
  
**Alinhamento de Migração**  
Planejamento exige validação com o time do Banquinho e suporte da equipe de DevOps. Reutilizar tópicos Kafka existentes simplificará a infraestrutura de ativação de contratos.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Analisar filas: Investigar se as filas de Participant Update e Collateral Update na plataforma ABSP são utilizadas por outros serviços ou se podem ser removidas.
  - \[Maicon Barbosa Fiuza\] Mapear dependências: Mapear quais aplicações consomem o BSP Contract para garantir visibilidade dos impactos durante a migração.
  - \[Maicon Barbosa Fiuza\] Contatar DevOps: Entrar em contato com a equipe de DevOps via chamado para verificar a viabilidade técnica de liberação de IPs para testes e o processo de migração de Parameter Stores ou Config Maps para a Fintec.
  - \[The group\] Reunião com Banking: Agendar uma reunião com o pessoal do setor de Banking para discutir a migração das filas para Kafka e alinhar a solução técnica.
  - \[Maicon Barbosa Fiuza\] Documentar sugestões: Elaborar um documento com sugestões de implementação para centralizar os eventos de ativação de contrato no tópico Kafka existente de atualização de contratos.

  
  

### **Detalhes**

  - **Configuração de Monitores e Discussão Informal**: Os participantes conversaram inicialmente sobre o fluxo de trabalho durante o segundo semestre e sobre dificuldades técnicas com a configuração de dois monitores no Linux. Maicon Barbosa Fiuza relatou estar com dificuldades de navegação espacial entre as telas, ao que Natan Rodrigues De Oliveira orientou a utilizar a configuração "displays" no sistema operacional para alinhar corretamente as telas. Renata Dias Batista relatou um problema técnico com a sua segunda tela, que desliga inesperadamente, exigindo que a mesma seja desconectada e reconectada da tomada. Também houve uma breve discussão sobre a ergonomia e o uso de monitores ultra-wide versus setups padrão de duas telas.
  - **Mapeamento de Filas SQS e SNS**: Maicon Barbosa Fiuza apresentou o levantamento das dependências atuais de SQS (Simple Queue Service) e SNS (Simple Notification Service) existentes entre o sistema atual, o "Banquinho" e a "BSP account", com o objetivo de migrar para a "Fintec". Foi identificado que o sistema consome quatro SQS diferentes do "Banquinho" (ativação de contrato, pagamento, atualizações de colateral e dados da plataforma BSP) e publica um SNS para a "BSP account". Maicon sugeriu que a comunicação entre essas aplicações passe a ser feita via Kafka, uma vez que ambos os projetos já possuem configurações para isso e tal padronização foi recomendada anteriormente por Aurélio.
  - **Análise de Relevância das Filas de Atualização**: Natan Rodrigues De Oliveira levantou questionamentos sobre a necessidade das filas de "participant update" e "collateral update", sugerindo que a equipe avalie se elas são realmente consumidas. Natan argumentou que, caso não sejam essenciais, a remoção dessas filas seria benéfica para evitar discrepâncias entre os dados do contrato assinados pelo cliente e as informações contidas no banco de dados. Maicon Barbosa Fiuza concordou em realizar essa pesquisa para verificar a real utilização dessas informações antes de decidir pelo descarte.
  - **Integração com a Conta BSP e Processos de Contabilidade**: Natan Rodrigues De Oliveira observou que o fluxo atual de ativação de contrato, que envolve contabilidade e integração com o ERP da Oracle, deveria idealmente ser responsabilidade do "Banquinho", que já possui todos os dados necessários. Embora a transição de responsabilidade seja ideal, Natan reconheceu a dificuldade de implementação no momento devido a mudanças na equipe. Renato Filippelli reiterou que, embora o SNS seja uma opção para comunicação entre contas AWS diferentes via VPN, o uso de Kafka é preferível para garantir a padronização das comunicações da empresa.
  - **Dependências de Infraestrutura e DevOps**: Foi discutida a necessidade de alinhamento com a equipe de Tech Devops para a migração. Maicon Barbosa Fiuza mencionou que aguarda a definição dos IPs por parte de Rafael, e Renato Filippelli sugeriu que a equipe tente realizar testes antes da subida da aplicação. Além disso, Renato solicitou que Maicon verifique se é possível migrar as configurações de "Secrets" e "Parameter Store" da SCD para o novo ambiente "Fintec", visando um processo mais nativo.
  - **Próximos Passos e Planejamento da Migração**: A equipe definiu que, apesar do modelo de "Inner Source" adotado, será necessária uma conversa com o time do "Banquinho" para alinhar as mudanças nas filas e garantir o apoio deles na validação. Para o fluxo de ativação de contrato, Natan sugeriu reutilizar o tópico Kafka existente de atualização de contrato em vez de criar uma nova infraestrutura, reduzindo o escopo. Maicon Barbosa Fiuza ficou responsável por documentar estas sugestões de implementação em um documento para facilitar a apresentação e alinhamento com o time do "Banquinho".

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=D4cQ_EG-_CDJzLXhW9ZvDxIUOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
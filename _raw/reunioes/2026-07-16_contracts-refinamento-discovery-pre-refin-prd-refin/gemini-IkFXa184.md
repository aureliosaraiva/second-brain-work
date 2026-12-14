# **ð Observações**  

 jul. 16, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=b2J2YjY1b3I4cWU5N3V0OGJkamQzOHFqNWtfMjAyNjA3MTZUMTcwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

Discussão sobre arquitetura de novos fluxos de contratos, migração para a versão 3 e padronização no Toolkit.  
  
**Integração de novos fluxos**  
O fluxo de processamento de contratos evoluiu para 3 etapas distintas com gerenciamento de tempo de resposta. A integração com o sistema de pagamentos será disparada após a conclusão da assinatura.  
  
**Padronização da arquitetura técnica**  
A implementação deve ser centralizada no Microservice Toolkit para garantir padronização entre unidades de negócio. A migração para a versão 3 do ClickSign é obrigatória devido à incompatibilidade estrutural.  
  
**Refinamento do fluxo técnico**  
A equipe estabeleceu a necessidade de um diagrama de sequência para validar a orquestração entre os sistemas. O tratamento de casos legados exige planejamento cuidadoso para evitar erros em produção.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Implementar Endpoints: Implementar passos para barra contracts, assinatura e ISAs no adapter.
  - \[O grupo\] Atualizar Toolkit: Disponibilizar as novas rotas no Microservice Toolkit para centralizar a integração.
  - \[O grupo\] Configurar Templates: Configurar o versionamento e os identificadores de template no ambiente da BU.
  - \[Renata Dias Batista\] Validar WiGit: Validar o funcionamento do WiGit e garantir o sucesso da integração em ambiente de staging.
  - \[Renata Dias Batista\] Desenhar Fluxo: Documentar o fluxo de orquestração através de um diagrama de sequência detalhado.
  - \[Guilherme Malinski\] Discovery CCB: Realizar discovery técnico para identificar o momento correto de baixar o gravame da CCB mãe.
  - \[Renata Dias Batista\] Criar diagrama: Elaborar um diagrama de sequencia para detalhar o fluxo da unidade de negocio ate a contratacao.
  - \[Renata Dias Batista\] Agendar reuniao: Organizar uma agenda conjunta com Renato Filippelli para revisar o diagrama de sequencia.
  - \[Renata Dias Batista\] Analisar fluxo: Revisar o processo atual e separar as etapas que ainda nao estao claras na estrutura.
  - \[O grupo\] Verificar flag: Pesquisar se existe uma flag de funcionalidade automatica para o pagamento de assinaturas.

  
  

### **Detalhes**

  - **Introdução da reunião e ferramentas**: Renata Dias Batista iniciou a reunião confirmando a utilização de ferramentas de notas para registrar a discussão, validando que o fluxo de trabalho seria apresentado passo a passo para o alinhamento da equipe.
  - **Integração de projetos**: Foi apresentado o contexto dos projetos que interagem entre si, incluindo indicet, web/low applications, auto equity e BSP Contracts, destacando a necessidade de todos estarem cientes da arquitetura atual.
  - **Nova experiência de interface**: A equipe discutiu a implementação de uma nova tela no fluxo, que incluirá um estado de carregamento para os dados do ClickSign, garantindo que o tempo de resposta seja gerenciado adequadamente.
  - **Novo fluxo de processamento de contratos**: Foi detalhada a transição de uma chamada única para um processo de três etapas: a criação de um contrato através do endpoint \`/contracts\`, o uso de polling para obter a \`provider key\`, e a finalização via endpoint \`/assinatura\`.
  - **Integração com API de pagamento**: Maicon Barbosa Fiuza questionou o momento correto para chamar a API de pagamento (Isans). A equipe discutiu se isso deveria ocorrer após o evento de assinatura concluída, confirmando que a aplicação auto equity deve escutar os eventos apropriados.
  - **Orquestração e Microservice Toolkit**: Foi definido que a implementação deve ser centralizada no Microservice Toolkit para facilitar o uso por outras unidades de negócio, padronizando as chamadas HTTP.
  - **Necessidade de Kafka Consumer**: Houve uma discussão sobre a implementação de um Kafka Consumer para lidar com a orquestração de pagamentos. Ficou decidido que isso permanece no escopo como uma preparação para fases futuras, mas não bloqueia o progresso atual.
  - **Migração obrigatória para V3**: A equipe reiterou que a migração para a versão V3 do ClickSign é um pré-requisito técnico absoluto, visto que contratos gerados na V1 não são compatíveis com a nova estrutura de dados.
  - **Gestão de sinalizadores em produção**: Renato Filippelli ressaltou a necessidade de criar tarefas específicas (no Jira ou similar) para gerenciar o acionamento de flags em produção, garantindo que a migração não ocorra sem as devidas validações.
  - **Gerenciamento de templates**: Foi esclarecido que os templates devem ser cadastrados via endpoint de plataforma, e os IDs correspondentes devem ser armazenados e geridos pela unidade de negócio, pois o payload da nova API depende dessas referências.
  - **Templates para CCB mãe e filha**: Guilherme Malinski e a equipe discutiram a lógica de templates para CCB mãe e filha. Foi estabelecido que, ao haver uma CCB mãe, um template adicional é necessário, mantendo o vínculo com a CCB filha existente.
  - **Descoberta técnica sobre CCB mãe**: Guilherme Malinski identificou um bloqueador técnico envolvendo a baixa de gravame prematura em casos onde o empréstimo é quitado rapidamente, mesmo com cartão ativo na CCB filha. Uma agenda específica será marcada para tratar desse fluxo com a área de cartões.
  - **Implementação e rollback do widget**: Renata Dias Batista discutiu o rollback do código em produção devido a erros na interface, reforçando a importância de validar corretamente o funcionamento no ambiente de staging antes de qualquer novo merge.
  - **Tratamento de contratos em andamento**: A equipe debateu como lidar com contratos que já foram iniciados no legado. Maicon Barbosa Fiuza sugeriu que, para quem ainda não atingiu a etapa de assinatura, o impacto pode ser reduzido, mas a estratégia de rollout precisa ser planejada.
  - **Planejamento do diagrama de sequência**: Renato Filippelli e Renata Dias Batista concordaram na necessidade de desenhar um diagrama de sequência claro. Esse artefato servirá para identificar como a orquestração deve ocorrer entre a unidade de negócio e o BSP Contracts.
  - **Eventos e status do contrato**: Maicon Barbosa Fiuza e Renata Dias Batista analisaram os eventos de estado, como \`proposed state\` e \`contract generation completed\`, discutindo como o sistema reage a essas transições e quando a interface deve ser acionada.
  - **Análise de código e adapter**: Foi revisada a interação atual do sistema com o adapter. Renata Dias Batista observou que os passos atuais no \`idgit\` precisam de refinamento para acomodar a nova lógica de chamadas, garantindo que o fluxo não quebre a experiência do usuário.
  - **Consenso sobre o fluxo**: A reunião encerrou-se com o compromisso de Renata Dias Batista de redesenhar o fluxo e realizar uma nova agenda com Renato Filippelli para validar a orquestração, garantindo a clareza sobre como a unidade de negócio deve interagir com os novos endpoints.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qpGy-dXZ3eblVEfKAUXtDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
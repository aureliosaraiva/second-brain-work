# **ð Observações**  

 ago. 17, 2026

## **Perfis de cliente Auto Equity - Definição de Engenharia**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Perfis de cliente Auto Equity - Definição de Engenharia](https://calendar.google.com/calendar/event?eid=N3YzaXU1Nmw2djU3bDA0dDdtNm1kMzY3ODAgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

Discussão técnica sobre alinhamento operacional, fluxo de Integração Contínua e arquitetura de dados na plataforma.  
  
**Otimização do fluxo CI**  
Ajustes implementados na versão 1 garantem a integridade do código. Comandos específicos permitem correções automáticas via interface do GitHub.  
  
**Estrutura da plataforma LAP**  
Debates técnicos levaram à decisão de descartar tipos de operação rígidos na arquitetura. A equipe priorizará modelos flexíveis de armazenamento para evitar dependência excessiva de classificações.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Executar correção de CI: Executar os comandos de fix CI nos PRs que falharem nos testes integrados para tentar resolver problemas automaticamente.
  - \[O grupo\] Analisar limitações do Acrível: Investigar quais dados ou drivers faltam no Acrível que impedem a busca automática de informações sobre o perfil do cliente. Identificar se a limitação é técnica ou de permissão de acesso aos dados necessários.
  - \[Renan Santos\] Refinar estrutura de tags: Desenvolver a estrutura de tags na aplicação Lap para permitir a classificação de perfis de clientes sem criar campos fixos. Definir o padrão de organização das tags para evitar a poluição visual na interface.
  - \[Renan Santos\] Pesquisar tag repetível: Investigar a viabilidade de utilizar uma estrutura de tag repetível para o projeto.
  - \[O grupo\] Analisar estruturas: Avaliar alternativas técnicas para o armazenamento das informações operacionais.

  
  

### **Detalhes**

  - **Verificação de agenda e fusos horários**: Renato Filippelli e Aurelio Saraiva alinham seus horários de trabalho entre o Brasil e a Espanha, discutindo a necessidade de adaptação até a reunião presencial agendada para o dia 5 de setembro.
  - **Dificuldades em revisão de código**: Renato Filippelli relata problemas na revisão de pull requests (PR) que exigem validação em ambiente de staging, observando que os testes integrados não estão sendo executados conforme o esperado.
  - **Ajustes no fluxo de Integração Contínua (CI)**: Aurelio Saraiva explica que foram adicionadas novas regras ao workflow de CI na versão 1 para todos os repositórios, garantindo que as correções automáticas do robô não invalidem regras de linting ou quebrem o código. O time é instruído a utilizar o comando "@i agent fix CI" nos comentários do GitHub para reexecutar as correções quando necessário.
  - **Definição de perfis de cliente**: Renan Santos apresenta uma proposta para definir perfis de cliente na plataforma da Creditas (LAP), visando categorizar as operações entre primeiro empréstimo, reestruturação e repetição, com o objetivo de atender a uma necessidade de negócio identificada na operação.
  - **Contexto das estruturas da LAP**: Renan Santos descreve a estrutura atual da LAP, que difere do sistema antigo, e sugere a criação de campos específicos para "tipo de operação" e "tipo de reestruturação" para suportar as necessidades de negócio.
  - **Crítica à estrutura de operações**: Aurelio Saraiva questiona a proposta, argumentando que o campo de tipo de operação deveria estar ligado a questões técnicas de orquestração e não necessariamente a perfis de negócio, que podem mudar conforme a política da empresa.
  - **Discussão sobre reaproveitamento de dados**: Renan Santos e Aurelio Saraiva concordam que funcionalidades como o reaproveitamento de documentos ou dados de clientes não devem depender de uma classificação de perfil, mas sim serem desenhadas como recursos padrão da esteira de operação.
  - **Nova proposta de classificação**: Renan Santos propõe descartar as opções anteriores e utilizar uma estrutura de etiquetas (tags) na LAP para classificar os tipos de repetição, evitando alterar o orquestrador e as políticas a cada nova mudança de perfil de negócio.
  - **Necessidades do time de crédito e comercial**: Renan Santos esclarece que, do ponto de vista de crédito e comercial, a diferenciação entre perfis (como cliente antigo ou novo) é necessária para decidir comunicações e fluxos de aprovação, embora a política de crédito devesse idealmente buscar essas informações na fonte.
  - **Decisões baseadas em políticas**: Aurelio Saraiva reforça que as políticas de crédito devem utilizar seus próprios condutores (drivers) para obter dados sobre o cliente, em vez de depender de marcadores na LAP, que podem se tornar obsoletos ou confusos.
  - **Riscos operacionais do uso de tags**: Marcelo Rodrigues (Marcelinho), Renan Santos e Aurelio Saraiva discutem o risco de criar uma "nuvem de palavras" ou um excesso de tags não gerenciadas, o que poderia prejudicar a legibilidade da interface para a equipe de operação.
  - **Encerramento da discussão**: O grupo descarta a inclusão dessas informações como tipos de operação rígidos e concorda em explorar a utilização de tags ou outra estrutura flexível de armazenamento, com o compromisso de revisar o tema em uma conversa futura.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ymm-UMv8NChYIBOhjI8XDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
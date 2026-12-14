# **ð Observações**  

 ago. 18, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjA4MThUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Reunião definiu estratégia de atendimento comercial e implementação de notificações via Slack para abandonos de leads.  
  
**Estratégia de atendimento comercial**  
O foco principal reside no autosserviço com intervenção humana apenas como exceção. A meta estabelecida é alcançar 30% dos leads assinando contratos na nova arquitetura até o final do trimestre.  
  
**Definição de abandono comercial**  
Decisão de adotar notificações via Slack para alertar sobre abandonos de clientes no processo. A solução prioriza a agilidade operacional frente à complexidade de outras ferramentas de monitoramento.  
  
**Integração de canais técnicos**  
Discussões técnicas sobre o uso da plataforma Multi-Channel Platform para transbordo de atendimentos. A equipe manteve o alinhamento sobre a necessidade de validação dos esforços de desenvolvimento com responsáveis.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Criar tarefa abandono: Criar a história ou tarefa no sistema para o novo fluxo de atendimento comercial de clientes que abandonaram etapas da jornada.
  - \[Renan Santos\] Limpeza no JIRA: Realizar um pente fino no JIRA para revisar as pendências e definir a prioridade das tarefas atuais.
  - \[Tatiana Nogueira\] Alinhar cronograma: Alinhar as datas do roadmap com o Renan para garantir que estejam condizentes com o refinamento realizado.
  - \[O grupo\] Criar material apoio: Desenvolver material de apoio e treinamento para o time comercial instruir os clientes e utilizar o portal de operações.
  - \[O grupo\] Traduzir etapas backoffice: Padronizar e traduzir as nomenclaturas das etapas exibidas no backoffice para facilitar a compreensão pelo time comercial.
  - \[Ronaldo Dias\] Ligar Leads Contrato: Identificar os 7 leads parados na etapa de contrato e solicitar que o time comercial entre em contato para verificar a conversão.
  - \[Renan Santos\] Avaliar esforço IA: Consultar o canal da Air Factor para determinar o esforço técnico necessário para integrar o reengajamento da IA no processo de abandono.
  - \[O grupo\] Notificar via Slack: Implementar uma notificação automática no Slack contendo o ID da proposta, o link do backoffice e a etapa abandonada pelo cliente como entrega inicial.
  - \[Isabella Sakis\] Validar transbordo esteira: Verificar se a funcionalidade de transbordo para a nova esteira está operante e se requer modificações adicionais.
  - \[Renan Santos\] Validar prioridade: Enviar mensagem no canal para confirmar com Decker e Bia se a demanda entra no backlog semanal.
  - \[O grupo\] Alinhar atrasos: Decidir se o método atual para lidar com atrasos será mantido ou se um paliativo será adotado.

  
  

### **Detalhes**

  - **Abertura da Reunião e Definição de Pauta**: Tatiana Nogueira, Renan Santos e os demais participantes iniciam a reunião, estabelecendo o objetivo de realizar um refinamento do roadmap e discutir os próximos passos operacionais.
  - **Revisão do Roadmap e Prioridades**: Tatiana Nogueira apresenta a visão atual do produto, destacando que o foco está no "atendimento comercial" para viabilizar as operações, enquanto outras funcionalidades como "carterização" já foram concluídas.
  - **Estratégia de Atendimento**: Tatiana Nogueira reforça a estratégia central de que o cliente deve sempre tentar utilizar o autosserviço primeiro, com a intervenção humana ocorrendo apenas como exceção, visando alcançar a meta de 30% dos leads assinando contrato na nova arquitetura até o final do trimestre.
  - **Fluxo de Atendimento Comercial**: O grupo discute a implementação de uma tarefa no backoffice para quando um cliente abandonar uma etapa, permitindo que um consultor entre em contato para auxiliar na retomada do processo.
  - **Regras de Comunicação**: Ronaldo Dias esclarece que, devido às políticas da plataforma, os consultores podem iniciar conversas pelo WhatsApp utilizando templates padrão, caso o cliente não tenha iniciado o contato anteriormente.
  - **Definição de Abandono**: A equipe concorda que o abandono será parametrizado por tempo, sendo que o consultor será acionado após o cliente ficar inativo por um período específico em uma determinada etapa da jornada.
  - **Evolução do Fluxo com Inteligência Artificial**: Tatiana Nogueira explica que o objetivo final é um fluxo onde o cliente tenta o autosserviço, se não conseguir, o agente de IA atua, e somente se a IA não resolver, o caso transborda para o atendimento humano.
  - **Implementação Técnica**: Renan Santos sugere a criação de uma nova etapa de backoffice específica para "abandono", em vez de adaptar etapas existentes, para permitir um controle e identificação mais claros dessa tarefa.
  - **Treinamento e Suporte**: Tatiana Nogueira destaca a necessidade de criar material de apoio para os consultores, ensinando-os a ler o histórico de etapas e a instruir os clientes em diferentes cenários, como no caso de autenticação de dois fatores ou biometria.
  - **Melhoria na Clareza do Backoffice**: Os participantes concordam na importância de melhorar a nomenclatura e a visibilidade das etapas no sistema de backoffice, facilitando o trabalho do consultor ao identificar onde o cliente parou.
  - **Dinâmica do Fluxo de Trabalho**: A equipe discute e define que a tarefa do consultor não deve mover automaticamente o cliente na esteira; o fluxo de progresso do cliente deve continuar dependendo das ações realizadas pelo próprio cliente no autosserviço.
  - **Reavaliação da Solução de Abandono**: Surge um debate sobre a complexidade de construir uma funcionalidade robusta de decisão assistida que possa ser temporária, levando a equipe a buscar alternativas mais simples.
  - **Consenso sobre Notificação via Slack**: A equipe decide adotar uma solução mais simples e de curto prazo: enviar notificações via Slack para os consultores quando ocorrer um abandono, contendo o nome do cliente, ID da LAP e a etapa abandonada.
  - **Limitação e Escopo da Notificação**: Tatiana Nogueira e Renan Santos concordam que essa solução via Slack deve incluir um link para a LAP (backoffice) e não deve expor dados sensíveis do cliente, focando apenas no necessário para o consultor atuar.
  - **Desafios de Escalabilidade**: Renan Santos expressa preocupação com o volume de leads abandonados à medida que a operação crescer, ressaltando que, eventualmente, o volume exigirá uma solução mais automatizada e escalável do que apenas notificações manuais.
  - **Integração com a Inteligência Artificial**: Isabella Sakis participa da conversa para explicar como a IA lida com o engajamento e o transbordo de leads, fornecendo informações essenciais sobre como as conversas ativas funcionam na plataforma.
  - **Gestão de Canais e Consultores**: Isabella Sakis confirma que já existem canais no Slack utilizados pelos consultores para receber alertas de conversas com a IA, sugerindo que esses canais podem ser aproveitados para a nova demanda de abandono.
  - **Gerenciamento de Atendimento Ativo**: O grupo discute o risco de um consultor entrar em contato com um cliente que já esteja sendo atendido pela IA. A conclusão é que, inicialmente, os consultores deverão utilizar a comunicação interna no Slack para se organizarem e verificarem quem está atendendo cada caso.
  - **Próximos Passos**: O grupo finaliza a reunião validando a estratégia de notificação via Slack como a primeira entrega funcional, priorizando a velocidade de implementação enquanto avaliam a evolução do atendimento comercial.
  - **Solução Atual e Desafios de Abandono na Nova Esteira**: Renan Santos esclarece que a solução vigente para a nova esteira envolve o encerramento da conversa, permitindo o envio de uma nova interação para a área de TI. Isabella Sakis confirma que o processo funciona para leads da nova esteira, embora exija validação contínua. O grupo analisa o comportamento de abandono, observado em casos onde clientes escolhem uma proposta de crédito, mas interrompem o fluxo após a etapa de OTP e biometria da Acreditas. Isabella Sakis explica que uma "conversa ativa" significa que o canal permanece aberto para interações, tornando necessário distinguir entre clientes que abandonaram o processo e aqueles que ainda podem responder, o que justifica a necessidade de transbordo para um consultor.
  - **Integração e Estratégia de Notificação**: Renan Santos discute a necessidade de definir um formato para notificações, destacando que usar apenas o Slack para alertar sobre abandonos geraria um volume excessivo de notificações irrelevantes, uma vez que a IA pode ainda estar em conversa ativa com o cliente. Renan Santos argumenta que é essencial manter a integração com a IA para que a equipe comercial tenha acesso ao histórico e possa decidir entre continuar o atendimento pelo WhatsApp ou realizar uma ligação, evitando a complexidade de estruturas alternativas que não ofereçam essas opções.
  - **Opções Técnicas no MCP**: Isabella Sakis sugere que a identificação de abandono e o transbordo podem ser implementados diretamente no MCP (Multi-Channel Platform). A equipe dispõe de dois endpoints: um para verificar se há uma conversa ativa e outro para realizar o transbordo. Isabella Sakis ressalta que, embora a estrutura de agendamento (schedulers) para follow-up já exista no MCP, ainda é necessário validar se o transbordo funciona especificamente para a nova esteira.
  - **Próximos Passos e Alinhamento de Prioridades**: Renan Santos pretende consultar Ronaldo e o canal de IA Factor para avaliar o esforço de desenvolvimento necessário e o impacto no foco da equipe. Isabella Sakis recomenda validar a prioridade dessa implementação com Decker e Bia para verificar a viabilidade de inserção no backlog da semana. O grupo concorda que, como existem outras tarefas em andamento sob responsabilidade de diversas pessoas, não é necessário tomar uma decisão imediata, permitindo a continuidade dos projetos atuais até que o tema seja rediscutido.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=poiZUasNE2HsjDAFLnG3DxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
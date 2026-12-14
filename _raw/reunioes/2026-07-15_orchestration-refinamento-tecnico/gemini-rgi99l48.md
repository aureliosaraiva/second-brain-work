# **ð Observações**  

 jul. 15, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA3MTVUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião definiu arquitetura para fluxos de reanálise via orquestrador centralizado, simplificando integrações e interfaces de usuário.  
  
**Integração e erros sistêmicos**  
Debateu-se a localização de reanálises e a correção de erros de documentoscopia para permitir tentativas de processamento mais eficazes.  
  
**Centralização da lógica refluxo**  
O orquestrador assumirá o processamento de identificadores de razão para simplificar o front-end, garantindo escalabilidade através de objetos JSON estruturados.  
  
**Melhorias na navegação**  
Validou-se a implementação de telas dinâmicas e o suporte à navegação entre etapas, otimizando a experiência do usuário conforme diretrizes de design.

  
  

### **Próximas etapas**

  - \[A equipe\] Agendar Reunião: Agendar reunião com o time de motores para entender as capacidades de consulta de lápis ativas por CPF.
  - \[Ronaldo Dias\] Ajustar Tratamento de Erro: Validar a alteração do retorno de erro de documentoscopia na camada de decisão para evitar o status greyzone.
  - \[A equipe\] Realizar Avaliações: Realizar a avaliação de 6 meses de desempenho no sistema.
  - \[Mateus Alcova\] Criar Campo Refluxo: Criar tarefa para adicionar o campo de descrição referente ao refluxo na base de dados.
  - \[Marcelo Rodrigues (Marcelinho)\] Limpar Orquestrador: Remover a configuração hardcoded de sistema no código do orquestrador de etapas.
  - \[A equipe\] Documentar Requisitos Hub: Atualizar a página no Confluence para manter o rastreamento das pendências e requisitos do hub.
  - \[Mateus Alcova\] Ajustar BFF: Adicionar regra para informar se o redirecionamento e necessario. Isso abstrai a logica de redirecionamento para o backend.
  - \[Mateus Alcova\] Centralizar tela inicial: Implementar a tela introdutoria do problema na Hub de forma centralizada. A interface deve ser dinamica para receber o identificador de analise.
  - \[O grupo\] Estruturar Reference Source: Implementar o campo reference source como um objeto JSON contendo o identificador da analise. Essa abordagem garante a escalabilidade do campo para futuras necessidades.
  - \[Vinicius Rodrigues\] Criar Tarefa Orquestrador: Implementar a logica no orquestrador para buscar e propagar informacoes via JSON conforme definido.
  - \[Mateus Alcova\] Atualizar Tarefas: Atualizar as pendencias no board de tarefas com base nas definicoes estabelecidas durante a reuniao.
  - \[Mateus Alcova\] Criar Tarefa Navegacao: Elaborar tarefa de desenvolvimento referente ao redesign da navegacao entre steps e resolucao de casos de borda.
  - \[Mateus Alcova\] Abrir chamado de acesso: Criar um chamado para ajustar a organizacao do ambiente no Cloud e garantir o acesso compartilhado aos artefatos.
  - \[Mateus Alcova\] Habilitar visualizacao: Criar a tarefa para habilitar a visibilidade de todos os passos pendentes aos usuarios no artefato.
  - \[Mateus Alcova\] Criar tarefas restantes: Criar as tarefas restantes discutidas durante a reuniao.

  
  

### **Detalhes**

  - **Investigação de Laps no Decision Data Provider**: Vinicius Rodrigues e Renato Filippelli discutiram a localização de informações sobre "laps" (re-análises) no projeto de "Decision Data Provider" ou "Risk Data". Vinicius mencionou a necessidade de consultar por CPF e produto se existe uma "lap" ativa, visando integrar a esteira antiga com a nova, e Renato sugeriu verificar o projeto "Risk Data Analysis".
  - **Estratégia para o Time de Motores**: Renato Filippelli sugeriu que a equipe entre em contato com o time de motores para validar se o recurso de consulta de "lap" por CPF já existe, para evitar trabalho desnecessário ou suposições incorretas sobre as capacidades do sistema atual.
  - **Erro de Documentoscopia na Política**: Ronaldo Dias relatou problemas com a "documentoscopia" na política de contrato, onde o sistema retorna "Greyzone" em vez de um erro explícito. A equipe concordou que o comportamento ideal seria retornar um erro para permitir que a camada de "decision" execute uma nova tentativa (retry), em vez de falhar silenciosamente.
  - **Validação de Documentos e Resiliência**: Ronaldo Dias, Marcelo Rodrigues (Marcelinho), e Vinicius Rodrigues esclareceram o fluxo do "Identity Document Validation". Foi confirmado que o sistema aciona um "manager" que inicia e escuta a resposta da validação. A equipe observou que a resiliência foi aumentada na política de contrato para cobrir intermitências de drivers internos e externos.
  - **Lembrete de Avaliações**: Ronaldo Dias fez um lembrete para que todos os membros da equipe realizem suas avaliações de desempenho, destacando a necessidade de concluir as pendências dentro do prazo.
  - **Fluxo de Refluxo no Hub**: Mateus Alcova apresentou o fluxo de "refluxo" (rework) no Hub, focado em pendências de renda, residência e vistoria. Renato Filippelli questionou se seria entregável uma versão sem clareza sobre o motivo da pendência para o cliente, argumentando que a falta de explicação poderia prejudicar a experiência do usuário.
  - **Controle de Guarda de Rota**: Mateus Alcova discutiu a manutenção do "guarda de rota" (guard rails), que redireciona o usuário para o primeiro passo pendente. A equipe debateu a possibilidade de flexibilizar essa trava no futuro para permitir que o usuário selecione etapas antecipadamente, mas concordou em manter a lógica atual por enquanto.
  - **Identificação de Refluxo via Referência**: A equipe discutiu como identificar se um passo é um "refluxo". Mateus Alcova explicou que usa o campo "reference source" e o status do step (diferente de "completed"). Vinicius Rodrigues sugeriu que, para garantir a precisão, deve-se usar o ID recebido no "reference source" para buscar a análise correspondente.
  - **Overhead de Consultas de Análise**: Mateus Alcova expressou preocupação com a necessidade de fazer múltiplas requisições (uma para cada step) para confirmar se é um refluxo. Vinicius Rodrigues sugeriu restringir essas consultas apenas aos steps que potencialmente são de refluxo.
  - **Desativação do Parâmetro System**: Discutiu-se o campo "reference source" e o valor "system". Marcelo Rodrigues (Marcelinho) e Mateus Alcova notaram que o valor "system" está "chumbado" (hardcoded) no orquestrador e não deveria ser utilizado, concordando em removê-lo para limpar a estrutura.
  - **Semântica de Refluxo vs. Descarte**: Gustavo Bertolino questionou se a presença do "reference source" garante que é um refluxo e não um descarte. A equipe debateu a necessidade de, no futuro, basear essa decisão em um parâmetro específico de motivo (rework ou descarte) em vez de inferir pelo ID.
  - **Definição de Refluxo**: Renan Santos e outros discutiram se "refluxo" deve ser um status ou um step novo. Marcelo Rodrigues (Marcelinho) defendeu que refluxo não é um step, mas sim uma tarefa que precisa ser refeita. Gustavo Bertolino reforçou que o orquestrador deveria usar o motivo da análise para definir se é refluxo.
  - **Responsabilidade do Componente Front-end**: Houve debate sobre se o front-end deve inferir o refluxo ou receber a informação pronta do orquestrador. A equipe concordou que o componente deve ser capaz de se adaptar, mas que o orquestrador (BFF/Backend) deve fornecer as informações necessárias.
  - **Uso de Objeto JSON no Reference Source**: Para garantir escalabilidade e flexibilidade (como em cenários automáticos onde não há análise manual), a equipe decidiu que o "reference source" conterá um objeto JSON com o ID da análise. Isso permite que, no futuro, outras informações sejam adicionadas sem quebrar a estrutura.
  - **Rota da Hub para Refluxo**: Mateus Alcova planejou usar uma tela dinâmica no Hub que recebe o ID da análise. Discutiram-se as implicações técnicas de recarregar a página (F5) e manter o contexto. Foi decidido que o BFF informará se o redirecionamento é necessário, centralizando a lógica e evitando contornos complexos no front-end.
  - **Problemas de Nomenclatura no Hub de Ofertas**: Renan Santos e Mateus Alcova discutiram o problema de nomenclatura na interface do hub de ofertas, onde a replicação de nomes de etapas causa confusão, sugerindo uma melhoria na clareza da interface. Marcelo Rodrigues (Marcelinho) argumentou que a entrada precisa de uma lógica para analisar a tarefa e decidir para onde encaminhar a solicitação, em vez de ser uma rota estática.
  - **Identificação da Análise vs. Razão**: Houve uma discussão sobre como o componente de interface deve identificar a tarefa correta. Vinicius Rodrigues sugeriu que o identificador da análise seria suficiente, mas Renan Santos esclareceu que o título e a descrição não estão na análise, mas sim na estrutura de razões (reasons), sendo necessário que o front-end acesse essa informação de razões, não necessariamente da análise.
  - **Independência do Reason ID**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram cenários onde o refluxo ocorre automaticamente sem passar pelo backoffice. Foi acordado que o identificador de razão (reason ID) não depende de uma análise, permitindo que o orquestrador gerencie casos automáticos e mantenha a rastreabilidade necessária, mesmo sem uma tarefa de backoffice criada.
  - **Simplificação da Requisição para o Front-end**: O grupo entrou em consenso de que o front-end não precisa de informações complexas da análise, apenas do identificador de razão para exibir os textos corretos. Renan Santos propôs que o orquestrador processe a informação e forneça diretamente o identificador de razão, simplificando o trabalho do front-end e eliminando chamadas desnecessárias.
  - **Rastreabilidade Futura e Análise de Dados**: Gustavo Bertolino levantou a preocupação sobre manter o vínculo com o identificador de análise para futuras consultas e auditorias de quem executou a ação. Renan Santos concordou em manter essa possibilidade para o futuro, embora o foco atual seja a implementação do identificador de razão para garantir que o sistema seja escalável sem sobrecarregar a implementação atual.
  - **Responsabilidades do Orquestrador**: O grupo definiu que o orquestrador assumirá a responsabilidade de buscar a informação necessária, ou seja, o identificador de razão, e disponibilizá-la, poupando o front-end de múltiplas consultas. Vinicius Rodrigues enfatizou que isso centraliza a lógica no serviço de back-end, tornando o processo mais eficiente e confiável.
  - **Planejamento de Tarefas no Orquestrador**: Mateus Alcova e Vinicius Rodrigues confirmaram a criação de uma tarefa para o orquestrador processar a informação e propagá-la via arquivo JSON, garantindo que o sistema preencha os dados corretamente em vez de depender de consultas externas complexas.
  - **Navegação Livre entre Etapas Pendentes**: O time discutiu a possibilidade de permitir que o usuário navegue livremente entre qualquer etapa marcada como pendente. Renan Santos e Mateus Alcova concordaram que isso está alinhado com as premissas de design e será implementado, desde que a ordem sequencial seja respeitada quando não houver escolhas específicas do usuário.
  - **Tratamento de Refluxo e Telas Intermediárias**: Mateus Alcova expressou preocupação sobre como lidar com o refluxo quando o usuário navega entre etapas. Foi discutido se o sistema deveria redirecionar para a hub ou exibir uma tela intermediária. A conclusão foi que o componente deve ser capaz de identificar se a tarefa é um refluxo e decidir a experiência adequada, ajustando a lógica de exibição para evitar cliques desnecessários.
  - **Interface de Carrossel**: Houve um debate sobre a interface do usuário, especificamente a implementação de um carrossel para exibir tarefas. Mateus Alcova confirmou que o recurso será implementado seguindo as diretrizes de design, e o time discutiu a terminologia e a experiência do usuário para garantir que o componente funcione conforme o esperado no Figma.
  - **Finalização de Tarefas e Acesso à Documentação**: Mariana Munari Sampaio reportou sucesso na aplicação das configurações de design e na remoção de folhas de estilo em cascata antigas. O grupo planeja seguir com as tarefas de implementação e alinhamento com a equipe de design, mesmo com a ausência de alguns membros por férias.
  - **Resolução de Acesso a Artefatos e Ferramentas**: O grupo discutiu dificuldades de acesso a documentos e artefatos de código, constatando que isso se deve a diferenças nas organizações dos usuários na plataforma. Mateus Alcova se comprometeu a abrir um chamado para ajustar as permissões de acesso, garantindo que todos os envolvidos possam colaborar na mesma organização.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VxjawlUbfHp7Yi4yD8uvDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
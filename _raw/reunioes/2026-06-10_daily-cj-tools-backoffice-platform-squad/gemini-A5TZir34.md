# ð Observações  

 jun. 10, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Eduardo Alves Leonardo~~](mailto:eduardo.leonardo@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA2MTBUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Equipe definiu estratégias de integração via CRM Bridge para o projeto Auto Equity e contornou limitações da Zorro.  
  
**Arquitetura e Estrutura Técnica**  
A discussão focou na arquitetura de integração do sistema Zorro com o CRM Bridge. Definiram a adoção de uma estrutura baseada em etapas para o novo produto.  
  
**Limitações e Fluxo Operacional**  
Identificaram falhas críticas de auditoria na Zorro e limitações no histórico de produtividade dos analistas. Debateram a transição para um modelo de distribuição de tarefas automático.  
  
**Adaptação do CRM Bridge**  
Decidiram adaptar o CRM Bridge para capturar eventos específicos do Auto Equity devido à falta de automação nativa na plataforma. Essa estratégia visa otimizar a distribuição de leads.

  
  

### Próximas etapas

  - \[Kauan Takeda\] Assistir aos vídeos: Visualizar os vídeos sobre formalização, operações e Salesforce para compreender o comportamento do sistema. O objetivo é utilizar esse conhecimento para reproduzir fluxos similares no backoffice.
  - \[Naionara Ramos De Maceda\] Atualizar materiais: Remover o vídeo de crédito da lista de conteúdos necessários para o treinamento do projeto. Este material foi identificado como irrelevante para o escopo atual.
  - \[O grupo\] Criar novo workspace: Configurar um novo workspace no sistema Zorro dedicado exclusivamente para o Auto Equity. O ambiente deve ser preparado para receber as novas regras e fluxos do produto.
  - \[O grupo\] Definir campos: Identificar e definir todos os campos necessários para as propostas do Auto Equity. Essa etapa é essencial para garantir que os dados corretos sejam salvos no sistema.
  - \[O grupo\] Desenvolver fluxos: Desenvolver fluxos de trabalho e funções específicas para gerenciar a troca de filas no Auto Equity. O mapeamento deve considerar as necessidades operacionais identificadas durante o estudo.
  - \[Naionara Ramos De Maceda\] Buscar mapeamento de steps: Localizar o mapeamento de passos enviado anteriormente para o Auto Equity e comparar com o C Bridge.
  - \[O grupo\] Mapear CRM Bridge: Identificar as necessidades do CRM Bridge e as novas filas necessárias na Zorro para o novo projeto.
  - \[Kauan Takeda\] Consultar sobre status: Conversar com as partes interessadas sobre a implementação do botão de status disponivel ou indisponivel para os consultores.
  - \[O grupo\] Esclarecer conceitos: Perguntar ao Aurelio sobre a distinção técnica entre analises e steps dentro do sistema.
  - \[O grupo\] Verificar capacidade de filas: Investigar se é possível que um analista participe de mais de uma fila simultaneamente sem causar erros no sistema.
  - \[Kauan Takeda, Naionara Ramos De Maceda\] Reuniao de definicoes: Determinar as proximas acoes na Zorro e no Serring Bridge. Planejar as possibilidades de fluxo de trabalho para os leads.
  - \[O grupo\] Consultar Aurelio: Perguntar sobre a diferenca entre os termos tarefa e analises na aplicacao. Garantir que as definicoes estejam documentadas no card da historia.
  - \[Kauan Takeda, Naionara Ramos De Maceda\] Revisar videos: Analisar conteudos anteriores para obter uma visao clara do que pode ser executado.
  - \[O grupo\] Levantar questoes: Mapear problemas potenciais da proposta empurrada. Discutir alternativas e necessidades com a equipe de autofim.

  
  

### Detalhes

  - **Documentação de Processos e Contexto**: Naionara Ramos De Maceda e Kauan Takeda discutem a organização de materiais de referência para o projeto "Auto Equity", focando em documentação de "Autofim" para facilitar o entendimento do fluxo de trabalho. Os participantes decidem centralizar os vídeos de treinamento, optando por descartar conteúdos relacionados a crédito e benefícios por não serem relevantes para o escopo atual, focando apenas nos registros de formalização e operações.
  - **Arquitetura e Integração do CRM Bridge**: A discussão aborda a arquitetura de comunicação entre o "Backoffice", o "CRM Bridge" e o sistema "Zorro". É esclarecido que o "CRM Bridge" atua como um ouvinte de eventos, realizando a conexão necessária sem que a lógica de negócio principal resida nele, sendo a comunicação com o "Zorro" feita por meio de envio de dados e escuta de eventos da plataforma.
  - **Conceitos Técnicos: Etapas vs. Análises**: Kauan Takeda e Naionara Ramos De Maceda debatem a distinção técnica entre "Etapas" (steps) e "Análises", concluindo que o "Zorro" opera principalmente baseado nas "Etapas" para controlar as filas de trabalho. O grupo concorda em manter a abordagem baseada em "Etapas" para o "Auto Equity", alinhando-se ao modelo utilizado anteriormente no "Autofim".
  - **Limitações de Histórico e Auditoria no Zorro**: É identificado um problema recorrente onde o sistema "Zorro" falha em salvar o histórico de quem realizou determinadas ações, frequentemente atribuindo as atividades ao usuário padrão "Platform Manager". Essa lacuna, ausente na experiência anterior com o Salesforce, dificulta a metrificar a produtividade dos analistas e a rastreabilidade das ações executadas.
  - **Fluxo de Trabalho e Pendência**: Os participantes detalham como uma proposta é movimentada: quando um consultor marca uma pendência no "Backoffice", um evento é emitido, o "CRM Bridge" processa essa mudança e envia para o "Zorro", que por sua vez altera a fila da proposta. O processo atual depende de intervenções manuais caso ocorram erros ou se a proposta precisar ser redirecionada, devido à falta de automação nativa no "Zorro" para lidar com retrocessos no fluxo.
  - **Planejamento para Auto Equity**: Para o produto "Auto Equity", a equipe planeja criar um novo espaço de trabalho no "Zorro", replicando a estrutura do "Autofim" enquanto adaptam campos, funções e fluxos de trabalho específicos para a nova realidade do produto. Eles reconhecem que a complexidade do "Auto Equity" é inferior à do "Home", o que sugere um processo mais direto.
  - **Desafios de Depuração e Logs**: Kauan Takeda e Naionara Ramos De Maceda expressam dificuldades em depurar o sistema, observando que os logs são pouco informativos e não registram erros de comunicação com clareza, frequentemente retornando status de sucesso mesmo quando há falhas no processamento.
  - **Mecanismos de Distribuição de Tarefas**: O grupo discute a transição de um modelo onde os consultores puxam tarefas ("pull") para um modelo onde as tarefas são empurradas para os consultores ("push"). Debatem-se soluções alternativas para notificar os consultores sobre novas propostas, como o uso de notificações em ferramentas como o Slack, em vez de depender da atualização constante da interface.
  - **Considerações de Disponibilidade do Consultor**: É debatida a necessidade de um mecanismo para indicar se um consultor está disponível ou não para receber novas tarefas, visando evitar o acúmulo de trabalho fora do horário de expediente. A equipe pondera como tratar propostas que chegam ao final do dia e a viabilidade técnica dessa implementação.
  - **Análise de Endpoints e Estrutura de Dados**: Kauan Takeda compartilha uma exploração técnica dos pontos de extremidade (endpoints) da interface de programação de aplicações, analisando a relação entre "Análises", "Contexto" e "Etapas". Eles investigam como os dados estão estruturados no sistema e discutem as diferenças entre a estrutura de "Autofim" e a necessidade de mapeamento para o "Auto Equity".
  - **Eventos de Sistema e Definições de Análise vs. Step**: Kauan Takeda e Naionara Ramos De Maceda discutiram a identificação de eventos "Step Created" em versões V0, V1 e V2, observando que o sistema de Autofin não registra claramente o histórico da mesma forma que outras plataformas. Eles debateram a diferença conceitual entre "análises" e "steps", onde análises parecem marcar o histórico, decisões (aprovar, rejeitar, pendenciar) e o contexto, enquanto "steps" parecem ser apenas etapas de processo.
  - **Limitações do LAP e Necessidade de Adaptação do CRM Bridge**: Foi observado que a LAP V0 não armazena adequadamente o histórico de produtividade dos consultores que outras plataformas possuem. Naionara Ramos De Maceda sugeriu que, como a Zorro não realiza esse registro, será necessário adaptar o CRM Bridge para escutar novos eventos específicos do AutoEquity para absorver essa funcionalidade, já que a estrutura atual do sistema não gerencia esse histórico de forma completa.
  - **Gestão de Filas e Distribuição de Leads na Zorro**: Os participantes discutiram como a Zorro associa usuários a filas específicas e entrega leads com base no e-mail do analista. Naionara Ramos De Maceda explicou que o sistema opera associando o e-mail do usuário à fila de formalização ou operação de forma automatizada, destacando o risco de erros se um analista estivesse alocado em múltiplas filas, algo que o sistema atual não parece gerenciar explicitamente.
  - **Complexidade das Etapas de Processo e Filas em Home Equity**: Kauan Takeda expressou preocupação sobre o fluxo de negócios no Home Equity, onde um analista pode atender a diversas etapas, diferentemente do que ocorre no Autofin. Naionara Ramos De Maceda esclareceu que as filas são divididas por entidades (operações e formalização), mas que, apesar de existirem múltiplas etapas, cada grupo de pessoas geralmente atende a uma única fila específica.
  - **Risco de Conflitos na Atribuição de Leads**: Naionara Ramos De Maceda alertou que, se um analista estivesse presente em mais de uma fila (como operação e formalização simultaneamente), a Zorro poderia apresentar erros ou comportamentos imprevisíveis ao entregar um lead. Foi discutido que, embora existam divisões como jurídico, crédito e operação, não há uma regra clara no sistema para lidar com analistas que possuam múltiplas responsabilidades.
  - **Alinhamento de Papéis (Operações, Comercial e Jurídico)**: Kauan Takeda e Naionara Ramos De Maceda esclareceram as distinções entre as equipes de operações e comercial, concluindo que o time de operações foca na verificação de documentos, enquanto o comercial gerencia o contato com o cliente ou lojista para resolver pendências. Foi mencionado que o processo de Home Equity também envolve etapas de análise de garantia, embora ainda persistam dúvidas sobre se há uma fila dedicada exclusivamente para essa atividade ou se ela é distribuída entre o jurídico.
  - **Priorização Manual e Filas Específicas**: Naionara Ramos De Maceda explicou que, no contexto de formalização, existem três divisões de filas e que a priorização manual é utilizada quando há problemas em uma proposta que precisa ser agilizada. A falta de clareza sobre o propósito de cada fila de formalização foi destacada, já que não há documentação clara sobre por que essa divisão existe se o destino final é sempre a operação.
  - **Mecânica de Prioridade no Sistema**: Kauan Takeda identificou que o sistema utiliza uma lógica de prioridades (0, 1, 2) para definir a entrega de leads aos analistas que estão em múltiplas filas. Eles teorizaram que o sistema deve processar essa hierarquia de prioridade para entregar o lead mais urgente primeiro, embora não tenham certeza de como essa função é executada internamente pela Zorro.
  - **Proposta de Modelo de Distribuição (Puxado vs. Empurrado)**: Os participantes debateram a viabilidade de um modelo "empurrado" (onde o sistema envia o lead) versus o modelo "puxado" (onde o analista solicita o lead). Kauan Takeda sugeriu uma experiência de usuário onde um botão único alternaria entre "quero um lead" e "sair da fila", dependendo da disponibilidade do lead, visando otimizar a experiência sem depender de eventos em tempo real da Zorro.
  - **Desafios Técnicos de Integração e Notificação**: Foi discutido que a Zorro não notifica o CRM Bridge sobre a chegada de leads, apenas responde a requisições, o que limita as opções de automação. Como alternativa, Kauan Takeda propôs a implementação de um agendador (scheduler) que verificaria a cada minuto se há leads disponíveis nas filas para realizar a distribuição, o que garantiria a entrega sem a necessidade de o sistema emitir um evento ativo.
  - **Custos de Requisições e Limites de API**: Naionara Ramos De Maceda alertou sobre o alto custo de requisições à Zorro, mencionando que cada chamada feita pelo CRM Bridge pode contar como quatro requisições, o que levou a problemas anteriores de esgotamento de limites durante o rollout. Foi ressaltado que, com a expansão para novas unidades de negócio como o AutoEquity, será necessário otimizar essas chamadas para evitar o estouro da cota de 400.000 requisições.
  - **Viabilidade Operacional de Consultas Periódicas**: Os participantes avaliaram a ideia de rodar o verificador de leads a cada minuto, concluindo que, embora viável, precisa ser limitado ao horário comercial para evitar chamadas desnecessárias. Foi levantada a preocupação sobre analistas esquecerem de sair da fila fora do expediente, o que poderia gerar a atribuição de leads para pessoas não disponíveis, aumentando a complexidade de uma solução "empurrada".
  - **Dificuldades na Análise de Métricas e Contagem de Leads**: Naionara Ramos De Maceda explicou que as ferramentas de análise atuais na CJ Tools são limitadas, fornecendo apenas uma contagem bruta de leads criados sem distinção de estado (rejeitado, aprovado, pendenciado). Kauan Takeda questionou a visualização das filas no sistema, e foi esclarecido que a interface reflete o status da proposta (ex: aguardando análise, documento) em vez de uma etapa específica do processo, o que dificulta o rastreamento preciso.
  - **Confusão entre Status e Etapas de Proposta**: Os participantes concordaram que a forma como a Zorro exibe as filas é confusa, misturando status da proposta com passos do workflow. Foi concluído que o sistema atual não possui um padrão, o que cria dificuldades tanto para a operação quanto para a equipe de analytics extrair dados fidedignos, resultando em uma implementação que carece de organização.
  - **Planejamento de Próximas Etapas e Reunião de Alinhamento**: Naionara Ramos De Maceda comentou que a implementação atual foi feita de forma apressada, gerando problemas técnicos e de usabilidade. Eles decidiram agendar uma reunião para o dia seguinte, às 9:30, para discutir com mais detalhes as adaptações necessárias no CRM Bridge, a integração com a Zorro e definir o fluxo de trabalho para o AutoEquity.
  - **Definição de Termos Técnicos**: Kauan Takeda e Naionara Ramos De Maceda discutiram a necessidade de esclarecer, junto a Aurélio, a diferença técnica entre "tarefas", "análises" e "steps" no sistema. Eles notaram que o termo "análise" no histórico da plataforma continua sendo ambíguo e que perguntar diretamente ajudará a documentar corretamente as funcionalidades da história no card do projeto.
  - **Revisão da Estratégia de Implementação e Encaminhamento**: Foi discutido que, embora desejem replicar processos anteriores do Salesforce, a equipe deve evitar erros passados, como permitir que analistas escolham propostas de maior valor. Eles concordaram que já é possível iniciar a adaptação do código do CRM Bridge para o AutoEquity, focando em como os leads serão recebidos, enquanto aguardam definições sobre o backoffice para o próximo trimestre. A reunião foi encerrada com a confirmação do encontro para o dia seguinte, com o objetivo de desenhar a solução técnica.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NOUcczw9wv91Kw4fYyW2DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
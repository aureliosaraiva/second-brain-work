# ð Observações  

 jun. 3, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA2MDNUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

A reunião abordou discrepâncias técnicas e a padronização da nomenclatura para o orquestrador de fluxos.  
  
**Problemas técnicos e monitoramento**  
Discrepâncias em taxas de juros e erros na tela de carregamento foram relatados para investigação. O monitoramento do projeto será centralizado no DataDog.  
  
**Padronização da orquestração**  
A equipe debateu a separação entre coleta e validação, focando na micro-orquestração onde o sistema gerencia atores sem expor complexidade interna.  
  
**Definição de nomenclatura**  
Ficou decidido adotar a estrutura de nomenclatura baseada em Domínio, Ação e Executor para simplificar a modelagem e evitar a proliferação excessiva de etapas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Mateus Alcova\] Analisar tela erro: Mapear cenários de exibição da tela de erro e propor melhorias no tratamento da mensagem.
  - \[Ronaldo Dias\] Identificar LAP cliente: Buscar a LAP do cliente Vinicius utilizando os registros de tempo do incidente.
  - \[Ronaldo Dias\] Verificar suporte Temporal: Explorar o status do contrato de suporte do Temporal e contatar o Rian para atualizações.
  - \[Marcelo Rodrigues (Marcelinho)\] Padronizar nomenclatura: Implementar as definições de nomenclatura discutidas (domain action executor) no front end para garantir a padronização dos steps.

  
  

### Detalhes

  - **Problemas na Tela de Carregamento**: Ronaldo Dias relata que uma pessoa usuária, ao passar por uma jornada de contratação que resultou em "grayzone" ou negação na política de contratos, foi redirecionada para a tela de oferta da esteira antiga em vez de exibir a mensagem de "precisamos de mais tempo para análise". Mateus Alcova observa que a tela de reprocessamento não possui um limite de tempo (timeout) automático e exige interação da pessoa usuária. A hipótese levantada é que, ao atualizar a página, o fluxo foi interrompido e redirecionado devido a uma resposta de "descartada" (discarded) no controlador de fluxo. Mateus Alcova compromete-se a investigar o código para identificar os cenários exatos de exibição dessa tela e se há tratamentos necessários.
  - **Discrepância de Taxas de Juros**: Ronaldo Dias aponta uma diferença significativa na taxa aplicada a um mesmo caso de cliente, identificando 6.17% na esteira antiga e 4.99% na esteira nova. Ronaldo sugere a possibilidade de testes de precificação ou um erro sistêmico, enquanto Marcelo Rodrigues questiona se os grupos de controle de teste de preço poderiam justificar a diferença. Ronaldo solicita uma análise desse caso, ocorrido em 2 de junho, para descartar falhas na precificação.
  - **Modelo de Sustentação da Tribo**: Ronaldo Dias discute o modelo de sustentação da unidade de negócios, mencionando que a preferência seria pelo modelo de "design commit" (quem constrói, cuida), embora sigam o modelo de "components" atualmente devido a diretrizes corporativas. Como a equipe de componentes está sobrecarregada, a expectativa é que a manutenção da nova esteira de crédito caia para o time atual.
  - **Monitoramento e Dashboards**: Renato Filippelli e Marcelo Rodrigues esclarecem as dúvidas sobre o monitoramento do projeto Temporal. Fica alinhado que os eventos estarão disponíveis no DataDog e que o time do Temporal também fará parte do monitoramento.
  - **Contrato de Suporte do Temporal**: Marcelo Rodrigues questiona sobre a evolução do contrato de suporte com a empresa Temporal e a possibilidade de realizar revisões de código (code review) por parte deles. Ronaldo Dias informa que ainda não avançou com esse contato, mas planeja retomar a conversa com Ryan.
  - **Interação Social e Promoção iFood**: O grupo discute brevemente uma promoção do iFood envolvendo a coleção de selos e o resgate de bichos de pelúcia temáticos da Copa. Ronaldo Dias detalha o funcionamento da campanha, esclarecendo que não se trata de um pedido padrão, mas de uma compra com retirada que exige o pagamento adicional de R$ 50,00.
  - **Padronização de Nomenclatura de Etapas**: A equipe discute a necessidade de padronizar a nomenclatura das etapas (steps) no orquestrador. Aurélio Saraiva defende a flexibilidade de poder associar múltiplas políticas a uma única etapa, evitando limitar o sistema a um modelo de um para um. Marcelo Rodrigues levanta a preocupação sobre como nomear novas etapas sem um padrão definido, sugerindo que o nome deve refletir claramente a ação executada.
  - **Relação entre Nome da Etapa e Tipo de Execução**: Debate-se se a nomenclatura da etapa deve conter informações sobre quem a executa ou se isso deveria ser delegado ao campo de "tipo de execução" (execution type). Renato Filippelli argumenta que incluir detalhes de execução no nome da etapa dificulta a escalabilidade e o agrupamento, sugerindo que o nome da etapa deve ser genérico (macro) e o tipo de execução deve ser tratado separadamente.
  - **Granularidade entre Coleta e Validação**: Ronaldo Dias propõe separar as etapas de coleta (collecting) das etapas de análise ou validação (validation/analysis) para evitar ambiguidades. O grupo concorda que, embora a coleta possa ser feita por diferentes atores (cliente, equipe de backoffice), a análise pode ter diferentes níveis de automação, exigindo que o sistema diferencie essas ações.
  - **Exposição de Informações na Interface**: A equipe discute o quanto de detalhamento técnico deve ser exposto na plataforma ("hub") para a pessoa usuária. Marcelo Rodrigues e Renato Filippelli divergem sobre o nível de transparência necessário, com Renato defendendo que a pessoa usuária deve saber o status (ex: em análise), enquanto Marcelo alerta sobre a necessidade de não expor detalhes que possam facilitar fraudes.
  - **Parametrização por Produto vs. Configuração Global**: Marcelo Rodrigues explica que as etapas são definidas de forma genérica na aplicação (Low Application), mas a orquestração depende de parametrização específica por produto. Existe um consenso de que é necessário separar o fluxo de negócio e a experiência de tela da definição técnica do passo (step) do workflow.
  - **Tratamento de Agentes e Escalamento**: Discute-se a interação entre agentes de inteligência artificial e humanos. Aurélio Saraiva e Ronaldo Dias descrevem cenários onde um agente de inteligência artificial pode tentar realizar a tarefa (como validar documentos) e, caso não consiga, delegar o trabalho para uma equipe humana através de mecanismos de escalonamento.
  - **Micro-Orquestração de Tarefas**: O grupo concorda que a aplicação deve gerenciar a "micro-orquestração" de tarefas, onde uma etapa pode envolver múltiplos atores sem que o orquestrador principal precise conhecer a complexidade de quem está executando. O mecanismo de "análises" dentro da aplicação cria uma entidade que mantém o status da tarefa, permitindo que agentes ou humanos assumam a responsabilidade pela conclusão.
  - **Consenso sobre Estrutura de Nomenclatura**: Ao final, a equipe alinha a preferência por uma estrutura de nomenclatura baseada em "Domínio, Ação e Executor". A compreensão é que focar em poucas etapas bem definidas, com a variação sendo tratada pelos tipos de execução (automático, backoffice, cliente), reduz a ambiguidade e simplifica a modelagem futura.
  - **Desafios de versionamento e complexidade de componentes**: Aurelio Saraiva levanta preocupações sobre o surgimento inevitável de variações de componentes no futuro, citando exemplos como "Ecam Proof V2" e "Inkant V3", e a dificuldade de controle associada a isso. É discutida a possibilidade de criar interfaces ou widgets diferentes, ou manter a mesma base de código com parâmetros V1 ou V2 para gerenciar essas mudanças. Aurelio Saraiva pondera sobre a dificuldade de definir um padrão no momento atual, embora sugira que começar com V1 seja uma possibilidade.
  - **Abordagem para evitar a proliferação de etapas**: Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva debatem sobre a criação de campos separados para gerenciar as variações de componentes. Vinicius Rodrigues propõe a introdução de um novo campo além da execução, sugerindo que, em vez de criar múltiplos nomes de etapas, seja utilizado um único nome de etapa com um identificador interno para distinguir ações como coleta ou análise. Essa estratégia visa reduzir a proliferação de nomes de etapas e facilitar processos de reversão.
  - **Impacto na usabilidade e na equipe de marketing**: Marcelo Rodrigues (Marcelinho) expressa preocupação sobre o impacto que alterações na estrutura dos dados podem ter na equipe de marketing, alertando que o uso de chaves compostas pode prejudicar a usabilidade para quem consome esses dados. Vinicius Rodrigues argumenta que ter uma única etapa com atributos internos é mais simples do que forçar a equipe de marketing a lidar com múltiplas etapas e explicações sobre seus significados. Marcelo Rodrigues (Marcelinho) ressalta que a equipe de marketing frequentemente reconstrói os modelos baseados no fluxo de trabalho, o que torna a granularidade importante.
  - **Contexto atual de implementação e impacto da refatoração**: A equipe discute a viabilidade de uma refatoração, com Mateus Alcova observando que o momento é favorável, dado que o produto possui poucos clientes em produção, permitindo testes mais seguros. Marcelo Rodrigues (Marcelinho) pondera sobre o risco de impactar a V1, que já está em uso. A equipe discute o uso do padrão "executor de ação de domínio" (domain action executor) e a necessidade de não atingir os perfis que já estão utilizando o sistema em ambientes como AutoEquity.
  - **Definição de premissas arquiteturais**: Vinicius Rodrigues sugere focar nas premissas e no que as etapas precisam resolver, em vez de tentar prever todos os cenários futuros, o que evitaria o bloqueio do progresso do projeto. Marcelo Rodrigues (Marcelinho) revisa a arquitetura atual, identificando três macropeças: o orquestrador (configurável por produto), o CJ Widget (agnóstico a produto e plataforma) e o AutoEquity/Luna (fixo a produto).
  - **O papel do agrupamento de etapas**: Marcelo Rodrigues (Marcelinho) analisa o problema do agrupamento dentro da LAP, argumentando que a configuração da experiência de front-end deve ocorrer no orquestrador e não na LAP. O orquestrador define a ordem e a usabilidade, enquanto a etapa atual é mais genérica. Vinicius Rodrigues concorda que o orquestrador trabalha no nível micro e não avalia conjuntos agrupados, reforçando a visão de Marcelo Rodrigues (Marcelinho) de que o agrupamento não deve ser feito na camada de componentes.
  - **Padronização da nomenclatura e próximos passos**: A equipe decide adotar uma abordagem simplificada, definindo a nomenclatura como "executor de ação de domínio" (domain action executor). Mateus Alcova e Marcelo Rodrigues (Marcelinho) discutem que qualificadores opcionais (como V1 ou retry) podem ser adicionados no futuro, se necessário, sem a necessidade de definir isso imediatamente. Marcelo Rodrigues (Marcelinho) assume a responsabilidade de consolidar essas definições de nomenclatura e atualizar o front-end, finalizando a decisão de seguir o padrão proposto.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8WbrQbs08RW8h3ouXzZPDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
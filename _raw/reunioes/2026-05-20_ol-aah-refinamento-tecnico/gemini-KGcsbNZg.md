# ð Observações  

 mai. 20, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA1MjBUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

O grupo definiu a estratégia da Hub de acompanhamento priorizando autenticação segura e entregas faseadas.  
  
**Estrutura e segurança Hub**  
A Hub servirá como ponto central de status exigindo autenticação obrigatória via refresh tokens. O grupo priorizou a clareza nas tarefas de usuário e evitará expor análises internas complexas.  
  
**Fluxo e desenvolvimento técnico**  
O sistema manterá a ordem lógica da esteira mesmo com navegação não linear. A equipe focará no desenvolvimento da interface da Hub enquanto o refluxo complexo fica para depois.  
  
**Integração e validações finais**  
A equipe implementará o mecanismo de polling para monitorar etapas automáticas garantindo fluidez. Foi decidido priorizar a entrega da Hub e timeline sem o sistema de refluxo completo.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Raul Sobota\] Enviar material: Enviar o material do teste de usabilidade para a equipe de desenvolvimento.
  - \[O grupo\] Consultar Vitinho: Discutir com Vitinho os riscos de segurança e a transparência de informações exibidas na tela da hub.
  - \[Raul Sobota\] Alinhar escopo refluxo: Validar com Tati a exclusão do refluxo na entrega inicial do Hub. Confirmar o cronograma de implementação para etapas futuras.
  - \[Mateus Alcova\] Ajustar navegação fluxo: Implementar ajustes no sistema para permitir acesso a rotas independentes a partir do Hub. Remover o bloqueio de progressão linear rígida.
  - \[O grupo\] Definir orquestrador refluxo: Planejar a lógica de tratamento de refluxos após a entrega inicial. Mapear as dependências do back office para o desenvolvimento futuro.
  - \[O grupo\] Confirmar entrega inicial: Validar o escopo da primeira entrega do Hub contendo apenas timeline e status de ação do usuário. Excluir fluxos complexos de refluxo da fase atual.
  - \[Vinicius Rodrigues, Gustavo Bertolino\] Apoiar time NR: Monitorar Pull Requests e sanar duvidas tecnicas do time de reestruturacao durante a ausencia do Marcelinho.
  - \[Vinicius Rodrigues\] Adicionar etapa cartao: Incluir a nova etapa de cartao de credito no arquivo de mapeamento do BFF para garantir o carregamento correto na tela.

  
  

### Detalhes

  - **Contexto e Visão Geral da Hub**: Raul Sobota apresentou a visão sequencial do fluxo de integração, destacando que a "Hub" serve como um ponto de retorno para o usuário caso o progresso seja interrompido. A ideia principal é que, a qualquer momento de queda no envio de documentos, reconhecimento facial ou etapas similares, o usuário retorne à Hub para visualizar o status do processo, entender o progresso e identificar os próximos passos necessários antes de retomar a experiência sequencial.
  - **Autenticação para Acesso à Hub**: O grupo discutiu a necessidade de autenticação obrigatória para acessar a tela da Hub. Renato Filippelli e Renan Santos confirmaram que, para consultar dados sensíveis e o status do progresso, o usuário deve estar logado, seja via token válido ou através de um processo de refresh token, que mantém a sessão ativa por aproximadamente 14 a 15 dias.
  - **Segurança e Acesso a Informações**: Mateus Alcova, Gustavo Bertolino e Renato Filippelli debateram preocupações sobre segurança, notando o perigo de expor informações de usuários sem a devida autenticação, embora tenham reconhecido que tokens de consultor ou serviços internos poderiam, em teoria, acessar tais dados. Renan Santos reforçou que a Hub deve ser tratada como uma área logada, impossibilitando a exibição de status sem a validação da identidade do usuário.
  - **Estrutura e Linha do Tempo da Hub**: Raul Sobota detalhou que a Hub apresentará uma visão de linha do tempo personalizada, mostrando todas as etapas do usuário com status claros, como "aguardando sua ação" ou "em análise". O botão de ação principal incentivará a continuidade do fluxo, enquanto etapas pendentes serão marcadas como "disponível em breve" para guiar a interação do usuário.
  - **Estratégia de Feedback de Status**: Renato Filippelli e Raul Sobota debateram a complexidade de exibir status de tarefas de sistema (como "em análise") versus tarefas de usuário. Houve um consenso sobre o risco de exibir informações detalhadas que poderiam ser exploradas por fraudadores, sugerindo que o foco deve ser nas tarefas onde o usuário possui controle direto.
  - **Antecipação de Recursos para o Segundo Trimestre**: Tatiana Nogueira destacou que funcionalidades críticas, como vistoria, comprovação de renda e de residência, estão previstas para o segundo trimestre (Q2) e precisarão ser integradas à lógica de refluxo da Hub, permitindo que o usuário reacesse esses componentes caso haja pendências.
  - **Tarefas de Usuário versus Tarefas Automáticas**: Renan Santos esclareceu a diferença entre tarefas de coleta (onde o usuário envia documentos) e tarefas de validação (executadas automaticamente pelo sistema), sugerindo que a Hub foque principalmente nas tarefas de usuário para evitar confusão sobre o que foi validado com sucesso versus o que foi apenas enviado.
  - **Trade-off entre Transparência e Fraude**: Vinicius Rodrigues e Raul Sobota discutiram o equilíbrio necessário para manter o usuário informado sem fornecer insumos para fraudadores. Raul Sobota mencionou que pesquisas de usabilidade indicam que os usuários desejam saber o andamento do processo, e a falta de feedback claro gera chamados desnecessários ao suporte.
  - **Política de Comunicação de Análise**: Renan Santos argumentou que não é necessário explicitar para o usuário cada etapa de análise técnica interna, propondo que a Hub mantenha o foco na conclusão da tarefa pelo usuário (coleta), mantendo a fase de análise de forma implícita. Tatiana Nogueira sugeriu envolver especialistas em risco, como o Vitinho, para definir o que pode ou não ser exibido.
  - **Gestão de Pendências e Rejeições**: Raul Sobota explicou que, em casos de "não aprovado" (onde há possibilidade de refluxo), a Hub deve ocultar a ação principal e priorizar as pendências que o usuário precisa resolver, garantindo que ele entenda que houve um problema e precise atuar novamente, conforme validado em testes de usabilidade.
  - **Fluxos de Análise e Independência**: Renan Santos esclareceu que, embora algumas etapas pareçam independentes, muitas dependem de políticas finais, como a política de contrato. O grupo concluiu que o sistema deve ser adaptável para lidar com a natureza variável da validação, que nem sempre é instantânea para todos os documentos.
  - **Validação de Documentos e Dados**: Vinicius Rodrigues e Renan Santos discutiram que fornecedores de tecnologia extraem dados, mas nem sempre validam a veracidade em tempo real (como verificar se um contracheque pertence ao cliente), o que reforça a necessidade de evitar o status "validado" antes da conclusão final do processo.
  - **Comportamento em Caso de Drop-off**: O grupo alinhou que, se um usuário sair e retornar à mesma tela, ele continuará no fluxo sequencial. O redirecionamento para a Hub ocorrerá especificamente quando o usuário retornar através de comunicações externas ou quando for necessário contextualizá-lo sobre o status geral ao final do processo.
  - **Estratégia de Redirecionamento via Comunicação**: Renan Santos sugeriu que as comunicações externas sempre direcionem o usuário para a Hub, simplificando a lógica de redirecionamento, já que a Hub possui a capacidade de consultar a API e direcionar o usuário para a tela correta conforme o estado da jornada.
  - **Hub Substituindo a Tela de Carregamento**: Vinicius Rodrigues e Renan Santos discutiram a possibilidade de a Hub substituir as atuais telas de "processamento" ou "carregamento", oferecendo uma visão completa e menos frustrante para o usuário enquanto as análises de background são executadas.
  - **Consenso sobre Nomenclatura de Status**: Raul Sobota e Renan Santos chegaram a um consenso de que status como "em análise" ou "validado" podem gerar ambiguidades. A sugestão é utilizar termos como "enviado" ou "concluído" para sinalizar que a parte do usuário foi finalizada, evitando a exposição desnecessária da complexidade das validações automáticas internas.
  - **Considerações Técnicas sobre Agrupamento**: Renato Filippelli e Renan Santos ressaltaram que, tecnicamente, o sistema pode precisar de grupos de etapas para associar tarefas de usuário a tarefas automáticas de backoffice, garantindo que a Hub exiba o status correto mesmo em cenários de reprocessamento ou análise manual.
  - **UI de Pendências e Status de Análise**: Vinicius Rodrigues e Renan Santos discutem a interface do usuário, definindo que, quando houver pendências, um card deve aparecer para o usuário. Caso as tarefas estejam concluídas e sob análise, uma mensagem geral deve ser exibida no topo da tela, sem atrelar a um passo ou etapa específica, tornando a interface mais dinâmica.
  - **Abordagem de Status e Comunicação**: A equipe concorda que os passos na parte inferior da tela devem representar apenas tarefas de usuário. Mateus Alcova e Renato Filippelli reforçam que o status "em análise" deve ser tratado via mensagem no cabeçalho, comunicando claramente ao usuário que ele completou sua parte e agora aguarda a conclusão da análise pela empresa.
  - **Dinâmica dos Passos de Usuário**: Gustavo Bertolino e Vinicius Rodrigues esclarecem que os passos exibidos refletem tanto processos automáticos quanto intervenções manuais. O consenso é que a análise exibida no topo refere-se à proposta completa, podendo levar ao avanço para o contrato ou ao retorno para uma pendência, caso a análise não seja aprovada.
  - **Navegação e Fluxo da Esteira**: Vinicius Rodrigues questiona como o sistema de Backend for Frontend (BFF) lidará com a conclusão de etapas não lineares, considerando que hoje o fluxo é padrão. Mateus Alcova explica que o sistema atual já possui inteligência para entender o fluxo de passos, mas ajustes serão necessários para suportar a nova navegação de "Hub".
  - **Lógica de Ordenação de Tarefas**: Renan Santos argumenta que, embora o usuário deva ter liberdade para acessar qualquer etapa da Hub, a ordem lógica da esteira deve ser mantida. O sistema deve identificar a próxima etapa sequencial correta, mesmo que o usuário opte por resolver etapas fora da ordem original.
  - **Refluxo de Tarefas**: Raul Sobota detalha os tipos de refluxo, incluindo refazer tarefas, resolver divergências e novas tarefas. Renan Santos propõe separar a entrega, focando inicialmente na Hub e na timeline sem o sistema de refluxo completo, deixando o desenvolvimento dessa funcionalidade complexa para um momento futuro.
  - **Entrega Faseada e Backoffice**: A equipe decide priorizar a entrega da Hub e timeline, visto que a funcionalidade completa de refluxo depende do backoffice, previsto apenas para o início do terceiro trimestre. Vinicius Rodrigues nota que essa entrega já agrega valor ao mitigar quedas por inatividade.
  - **Segurança na Autenticação**: Mateus Alcova expressa preocupação com usuários que caem em fluxos de login ao acessar a Hub via link. Renan Santos reforça a necessidade de manter a segurança rigorosa, vetando o acesso sem autenticação devido a riscos de exposição de dados de terceiros.
  - **Uso de Refresh Tokens**: A equipe define o uso de refresh tokens como a solução principal para manter a sessão do usuário ativa. Mateus Alcova destaca que isso melhorará a experiência, evitando quedas desnecessárias para a tela de login, e será crucial para a funcionalidade.
  - **Riscos de Segurança em Links**: Vinicius Rodrigues sugere o uso de links pré-assinados, mas Renan Santos e Gustavo Bertolino vetam a ideia, citando um incidente de segurança anterior onde um link autenticado enviado para a pessoa errada permitiu o acesso a dados confidenciais. A equipe decide manter o padrão de autenticação atual.
  - **Métricas de Dashboards Web**: Raul Sobota e Mateus Alcova discutem a escassez de métricas sobre o comportamento de usuários que acessam via dashboard web. Raul nota que, em alguns casos, o fluxo de login é obscuro, dificultando a análise de dados precisos sobre a jornada.
  - **Integração com Cartões**: Renan Santos atualiza a equipe sobre a reunião com o time de Cartões, destacando a necessidade de garantir que a geração de contratos considere corretamente os dados da aplicação e não gere contratos indevidos.
  - **Reestruturação e Workflow**: Renan Santos e Gustavo Bertolino discutem o suporte ao projeto de reestruturação. O plano é desenvolver um workflow específico, utilizando classes abstratas para manter a compatibilidade com o fluxo atual de automotivo, permitindo o reaproveitamento de componentes.
  - **Suporte Frontend na Reestruturação**: Como a equipe de reestruturação não possui desenvolvedores frontend, Renan Santos planeja manter o time atual próximo para tirar dúvidas e assegurar que a implementação não desvie da visão arquitetural, contando com o apoio de Mateus Alcova e Vinicius Rodrigues.
  - **Férias e Continuidade**: Gustavo Bertolino avisa que estará de férias pelas próximas duas semanas. Renan Santos define que, após o encerramento das atividades de Cartões nesta semana, Vinicius Rodrigues ficará disponível para dar suporte pontual à equipe de reestruturação.
  - **Ajuste na Gravação de Dados**: Gustavo Bertolino confirma que finalizou os testes e integrou o ajuste para que dados de cartões só sejam gravados na aplicação quando o modal estiver habilitado, eliminando o risco de geração indevida de contratos.
  - **Mapeamento de Steps de Plataforma**: Mateus Alcova e Vinicius Rodrigues alinham a inclusão da nova etapa de cartão de crédito no arquivo de mapeamento do Backend for Frontend. A equipe confirma que o mecanismo de polling (processando dados) aguardará a conclusão desta e das demais etapas automáticas antes de prosseguir para o contrato.
  - **Polling e Validação Automática**: A equipe discute a inclusão de outras etapas automáticas, como a validação de identidade, no mecanismo de polling. Mateus Alcova e Vinicius Rodrigues concordam que, sendo tarefas automáticas, elas devem ser monitoradas pelo sistema de processamento para garantir a fluidez da experiência do usuário até que tudo esteja finalizado.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=G7iST-bsS5lRBOlDyO2HDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
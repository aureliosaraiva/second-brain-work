# ð Observações  

 jun. 10, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA2MTBUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

O encontro definiu prioridades para a plataforma Hubi e estabeleceu diretrizes técnicas para o fluxo de orquestração.  
  
**Escopo da plataforma Hubi**  
O grupo optou por manter o escopo atual para evitar retrabalho, adiando a migração total para o design system.  
  
**Estratégia de roteamento técnico**  
A arquitetura de roteamento prioriza o redirecionamento de operações do tipo automóvel para a plataforma, aplicando um intervalo de 1 minuto antes de exibir alertas de espera.  
  
**Tratamento de falhas sistêmicas**  
A estratégia de tratamento de erros foca em evitar bloqueios ao usuário, priorizando a continuidade do fluxo mesmo diante de falhas de processamento.

  
  

### Próximas etapas

  - \[Raul Sobota\] Criar comparativo: Montar no Figma um comparativo entre o layout antigo e o novo para facilitar a visualização de nomenclaturas e textos.
  - \[Raul Sobota\] Renomear entregas: Ajustar os títulos das fases 2, 3 e 4 no cronograma oficial de trabalho.
  - \[Mariana Munari Sampaio, Mateus Alcova\] Adaptar conteúdo: Atualizar etiquetas e textos no sistema após a conclusão das alterações visuais.
  - \[O grupo\] Criar mapeamento: Definir uma nova atividade para realizar o registro da etapa de customização e coleta de vistoria.
  - \[Renan Santos\] Ajustar processamento: Remover a validação de pulo na lista de atividades automáticas dentro do arquivo de processamento de etapas.
  - \[Renan Santos\] Alinhar experiências: Discutir com a equipe de design e com o Raul os cenários de experiência para a hub garantindo a cobertura dos casos de erro e novos fluxos de operações.
  - \[A equipe\] Alterar fallback: Substituir a lógica de redirecionamento para tela de erro para que o sistema direcione para a hub quando não houver tarefas pendentes para o usuário.
  - \[The group\] Ajustar exibição na Hub: Implementar a regra de exibição na Hub para diferenciar auto vistorias de outros erros operacionais, mantendo o comportamento atual para o restante das operações.
  - \[Renan Santos\] Alinhar com produto e design: Agendar reunião com o time de design e o pessoal de produto para alinhar a régua de comunicação e o comportamento esperado do sistema perante falhas ou atrasos na análise de isenção.
  - \[Marcelo Rodrigues (Marcelinho), The group\] Criar história de comunicação: Criar história para implementar a comunicação via CRM que notifica o usuário sobre o status de etapas pendentes ou atrasos no processamento, definindo gatilhos por tempo.
  - \[The group\] Refatorar fluxo de isenção: Ajustar o fluxo de workflow para mover a tarefa de isenção de vistoria para o final da esteira, garantindo que o front end não trave caso o processamento demore.
  - \[Renan Santos\] Consultar time CRM: Verificar com Tati se a comunicação de descarte ou atraso já possui uma história criada na fila do time de CRM.
  - \[The group\] Tratar erro na isenção: Incluir o tratamento de erro na tarefa de workflow de isenção para evitar o descarte incorreto do lead quando o processamento falhar.
  - \[Renan Santos\] Remarcar reunião: Agendar o assunto in person para a sexta-feira.
  - \[O grupo\] Criar tarefa: Abrir um novo ticket no sistema para realizar a alteração dos textos.
  - \[Renan Santos\] Cobrar layout: Solicitar a Raul o envio do material de depara.

  
  

### Detalhes

  - **Introdução e foco da reunião**: Tatiana Nogueira e o time iniciam a reunião focando no orquestrador e no alinhamento da "Hubi" (plataforma), decidindo seguir o plano da segunda entrega (Q2).
  - **Design System e ícones na Hubi**: Raul Sobota explica que a alteração nos ícones e layout da Hubi é necessária para adequação ao novo design system, pois os componentes antigos não eram padronizados. Mariana Munari Sampaio relata ter desenvolvido a timeline e o "status label" seguindo o design system.
  - **Decisão sobre o escopo de desenvolvimento**: O time delibera que, para evitar replanejamento e perda de trabalho, manterá o escopo atual já refinado, deixando a migração completa para o novo design system como um backlog de melhoria para um incremento futuro.
  - **Próximas entregas de funcionalidades**: Fica definido que, por ora, a implementação segue sem as funcionalidades de "renda", "garantia" e "residência", que serão incluídas na próxima entrega. Os status confirmados para a jornada são: "validado", "aguardando sua ação" e "disponível em breve".
  - **Reorganização da prioridade das entregas**: Tatiana Nogueira e o time decidem renomear as entregas para refletir a nova prioridade: a entrega das "etapas livres" foi movida para o final, e as entregas subsequentes foram reordenadas (2, 3, 4) para ajustar o fluxo de desenvolvimento.
  - **Comportamento do orquestrador e condicionais**: O time discute que a Hubi deve ocultar etapas como comprovante de residência caso não sejam necessárias, aguardando a finalização da política de isenção, evitando assim que o cliente veja ações desnecessárias.
  - **Análise da garantia e débitos**: Raul Sobota esclarece que, no momento, a etapa de "análise da garantia" refere-se à coleta de fotos do veículo. Débitos serão tratados como um componente futuro, não havendo definição clara se farão parte deste ou de outro componente.
  - **Simplificação da jornada de vistoria**: Vinicius Rodrigues e o time concordam em simplificar o fluxo: a ação de vistoria só será exibida ao usuário quando a política de isenção for finalizada como "rejeitada". A sequência definida é: dados adicionais e, posteriormente, a vistoria.
  - **Definição de datas para entregas**: Tatiana Nogueira, após alinhar com o time, estabelece o dia 12 de julho como data de referência para a disponibilidade das funcionalidades de renda e residência.
  - **Ajustes técnicos no orquestrador**: Marcelo Rodrigues (Marcelinho) identifica a necessidade de criar uma tarefa específica para exibir o card de vistoria na Hubi, uma vez que a lógica deve verificar se a etapa de coleta está como "pending" (pendente) antes da exibição.
  - **Remoção de atividades automáticas**: Renan Santos propõe remover o "skip" da lista de atividades automáticas no arquivo "processing steps". Isso permitirá que o sistema rode em paralelo; assim, se as outras etapas concluírem, o usuário verá a tela de oferta mesmo com o processamento de análise em andamento.
  - **Estratégia de fallback para a Hubi**: O time discute o risco de telas de erro ou carregamento infinito caso a análise demore. A decisão é criar um mecanismo de fallback: se não houver tarefas de usuário para exibir, o sistema deve redirecionar para a Hubi em vez de gerar um erro, garantindo melhor experiência.
  - **Impacto em outras operações (Top-up)**: Vinicius Rodrigues e o time expressam preocupação com o impacto dessas mudanças em outras operações, como o "top-up". O consenso é focar na "first loan" (primeiro empréstimo) agora, evitando complicar o código com exceções, mas desenhando a solução de forma a ser agnóstica a longo prazo.
  - **Roteamento baseado em operação**: Mateus Alcova e Vinicius Rodrigues sugerem utilizar o campo de "operation" para definir o roteamento. Isso permite que o sistema decida, com base no tipo de operação, se redireciona para a Hubi ou apresenta comportamento padrão, evitando impactos negativos em fluxos de outras operações.
  - **Necessidade de fluxogramas de cenários**: Renan Santos reforça a importância de desenhar e documentar os cenários (ex: erro, isenção, análise demorada). O time concorda que visualizar o comportamento da Hubi em cada situação é essencial para evitar dúvidas na implementação e garantir que não haja erros na experiência do usuário.
  - **Comportamento de Espera do Usuário**: Mateus Alcova, Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram a postura do sistema quanto à espera do usuário. Foi sugerido adotar uma regra de 1 minuto; caso não haja resposta nesse período, o sistema deve exibir uma tela de "aguardando" (Hub) para evitar que o usuário desista do processo por achar que o sistema travou, diferenciando o perfil que busca rapidez do perfil que aguarda avaliação de um consultor.
  - **Funcionalidade de Atualização (F5)**: A equipe esclareceu que o uso da tecla F5 pelo usuário não interrompe o processamento, pois o sistema continua em execução no processo de fundo. O \*polling\* é interrompido após 1 minuto e o componente de "aguardando" é exibido; se o \*step\* for concluído nesse intervalo, o F5 pode apresentar o resultado com sucesso.
  - **Atraso na Inspeção Veicular**: Marcelo Rodrigues (Marcelinho) pontuou que o \*step\* de inspeção (skip) pode levar cerca de 2 minutos para processar. Existe a preocupação de que usuários avancem no fluxo e cheguem ao final antes da conclusão dessa tarefa.
  - **Estratégia de Sequenciamento de Tarefas**: Vinicius Rodrigues sugeriu mover a tarefa de isenção de inspeção veicular para o final do fluxo, logo antes da etapa de QAC (QAC), permitindo que outras tarefas do usuário avancem sem bloqueios imediatos. Mateus Alcova mencionou que, embora viável, isso pode aumentar a complexidade de condicionais no Backend for Frontend (BFF).
  - **Limitações de Ordem no BFF**: Mateus Alcova explicou que o BFF possui uma ordem de procedência definida para os passos do cliente (\*customer steps\*), mas os passos de plataforma não seguem essa mesma ordem. Alterar a sequência exige cautela para não criar amarras excessivas nas condicionais do sistema.
  - **Desafios de Comunicação e Visibilidade no Hub**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram que redirecionar usuários para uma tela de Hub sem um aviso de conclusão cria um problema de falta de comunicação. Além disso, a Hub não está configurada para todas as operações, o que pode levar a telas de erro para o usuário caso o catálogo não esteja configurado corretamente.
  - **Decisão de Roteamento**: A equipe decidiu manter um comportamento específico para operações como "auto", enviando para a Hub, enquanto outras operações seguirão o comportamento padrão de erro, conforme discutido por Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho).
  - **Gap de Comunicação de Processos**: A equipe identificou que a mensagem atual, "Suas informações estão em análise", não especifica como o usuário será notificado sobre a conclusão. Existe uma carência de uma régua de comunicação eficaz para avisar o usuário sobre o progresso.
  - **Implementação de Cadência de Comunicação**: Vinicius Rodrigues propôs implementar uma cadência de comunicação, similar à utilizada no produto de Crédito, para notificar o usuário sobre atualizações de status. Marcelo Rodrigues (Marcelinho) concordou que essa iniciativa deve ser formalizada, possivelmente criando uma nova história ou tarefa específica.
  - **Alinhamento com Design e Produto**: Renan Santos informou que organizou uma reunião para as 17:00 com o objetivo de alinhar as expectativas com as equipes de design e produto, dado o desalinhamento entre as promessas de funcionalidade e o que é tecnicamente viável hoje.
  - **Tratamento de Timeouts e Políticas**: Vinicius Rodrigues e Renan Santos discutiram o risco de \*timeouts\* na execução de políticas (como o Crivo). Se um retorno nunca ocorrer, o lead pode ficar parado no limbo. A equipe debateu se seria melhor forçar a conclusão do fluxo ou manter o bloqueio.
  - **Forçar Conclusão do Fluxo**: Marcelo Rodrigues (Marcelinho) questionou se forçar o usuário ao final do fluxo, sem a conclusão de todas as etapas (como a inspeção), é uma modelagem caótica. Renan Santos ponderou que, caso o usuário já tenha finalizado todas as ações manuais possíveis, permitir que prossiga pode ser preferível a manter o bloqueio, embora isso dependa de decisão de negócio.
  - **Esclarecimento sobre Geração de Contrato**: Houve uma confusão sobre a sequência das telas. A equipe esclareceu que a tela atual é de confirmação da proposta, e não a geração efetiva do contrato, que ocorre apenas posteriormente.
  - **Criação da Tarefa de Isenção**: Renan Santos confirmou a criação da tarefa (parent H278, tarefa 311) para remover a validação de skip do processo atual e movê-la para o final da fila, garantindo que o \*frontend\* não dependa dela para liberar o usuário.
  - **Gestão de Erros versus Rejeições**: A equipe debateu como lidar com erros de processamento. A conclusão foi que, para algumas etapas, um erro não deve necessariamente resultar no descarte do lead. Eles precisam ajustar o fluxo para que, em caso de erro, o usuário não seja indevidamente bloqueado ou forçado a sair.
  - **Monitoramento de Erros no Frontend**: Marcelo Rodrigues (Marcelinho) e Renan Santos notaram que alguns \*customer steps\* não suportam status de erro e permanecem em \*pending\*. A estratégia será monitorar as taxas de erro e, quando possível, realizar o tratamento adequado no \*frontend\* sem depender da mudança de status da \*step\*.
  - **Encerramento e Próximos Passos**: A equipe concordou com o escopo atual, incluindo a criação da nova tarefa de ajuste de textos. Renan Santos reagendou uma conversa individual para sexta-feira para liberar a agenda de Marcelo Rodrigues (Marcelinho), finalizando o alinhamento sobre as próximas implementações.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=CXUHrra_BB_xlNwearP1DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
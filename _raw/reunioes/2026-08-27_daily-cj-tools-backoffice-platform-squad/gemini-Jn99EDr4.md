# **ð Observações**  

 ago. 27, 2026

## **Daily CJ Tools - Backoffice Platform Squad**

convidado <tulio.freitas@creditas.com> [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cmI4NWRqbmdxdjgxOWNzOWtxaGZhaXA0cThfMjAyNjA4MjdUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Análise de fluxos operacionais e performance do sistema junto com o refinamento técnico da tela de ofertas.  
  
**Ajustes em fluxos operacionais**  
Quedas no fechamento de contratos motivaram revisões na biometria e no tratamento de erros bancários. Implementou-se 3 tentativas automáticas para mitigar falhas de autenticação e consulta.  
  
**Otimização de painéis internos**  
O painel de projetos passou por uma limpeza, reduzindo épicos ativos de 30 para 15. Investigou-se também a performance do sistema para identificar lentidões em serviços de back-end.  
  
**Refinamento da interface**  
Decidiu-se que a seleção de uma proposta não concluirá automaticamente o passo da tarefa. A conclusão da etapa será realizada exclusivamente por meio de um botão dedicado no sistema.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação de conclusão em refluxo** A estratégia para validar se uma tarefa foi concluída ou se houve refluxo permanece em aberto, exigindo análise adicional sobre a implementação da guarda de segurança.

  

## **Alinhada**

  - **Inclusão de etapa nos registros de payload** O processo de registro de dados foi atualizado para incluir a informação de etapa (step) no payload, permitindo a atualização de registros existentes em vez da inserção de novas duplicatas para o mesmo cliente.
  - **Estratégia de tratamento de erros e retentativas** A política de tratamento de erros foi definida para executar três tentativas (retries) com intervalo de 15 minutos para erros de autenticação e verificação de etapas, e realizar o abandono da operação (skip) em caso de erro na consulta da LAAP.
  - **Requisitos funcionais da tela de oferta** A tela de oferta deve exibir os dados da proposta, o bloco da calculadora com o botão definido como secundário, e o fluxo de conclusão de tarefa deve exigir confirmação via modal seguida de atualização (refresh) dos dados da tela.
  - **Remoção da calculadora da tela** A calculadora de ofertas foi removida da tela de oferta para simplificar o processo.
  - **Regras de conclusão e proposta separadas** A regra de conclusão de tarefa foi desvinculada da escolha da proposta, sendo que a escolha agora apenas salva a nova proposta na LAP e exibe as condições atualizadas.
  - **Fluxo de conclusão de tarefa definido** O fluxo de conclusão de tarefa foi definido para incluir a abertura de um modal de confirmação, seguido pela execução da tarefa no orquestrador e exibição de um toast caso a tarefa já tenha sido concluída ou ocorra um erro.

  

## **Arquivada**

  - **Funcionalidade de reabrir steps** A funcionalidade de reabrir steps foi movida para o backlog, por não ser considerada necessária no momento.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=NdaUEHACyURGt8NyrT0DDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=NdaUEHACyURGt8NyrT0DDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Naionara Ramos De Maceda\] Verificar leitura de coluna: Verificar se o CL consegue ler o conteúdo de uma coluna ocultada na planilha.
  - \[Ronaldo Dias\] Adicionar tratamento de erro: Adicionar tratamento de erro para as requisições, implementando retentativas com 15 minutos de intervalo.
  - \[Naionara Ramos De Maceda\] Organizar backlog: Mover a tarefa da V2 para o backlog.
  - \[Renan Santos\] Atualizar escala de incidentes: Investigar a documentação de escala de incidentes e atualizar a lista de responsáveis no Confluence.
  - \[Renan Santos\] Centralizar iniciativas: Avaliar se as iniciativas de nova arquitetura devem estar centralizadas no TCORE.
  - \[The group\] Refinar história de oferta: Refinar a história da tela de oferta, especificando o fluxo de conclusão da tarefa e os dados exibidos na modal de confirmação.
  - \[Renan Santos\] Discutir Sugestões: Discutir com Erica as sugestões de layout para o acordeão e a calculadora.
  - \[Renan Santos\] Confirmar Regra: Confirmar com Erica a regra de salvar a nova proposta na plataforma.
  - \[Renan Santos\] Enviar Requisitos: Enviar a lista de requisitos de implementação para o Kauan.
  - \[Kauan Takeda\] Atualizar Descrição: Atualizar a descrição da tarefa com os requisitos recebidos.
  - \[Kauan Takeda\] Ajustar Componentes: Incluir os dados da proposta e a calculadora no bloco de conteúdo e alterar o botão da calculadora para secundário.
  - \[Kauan Takeda\] Remover Calculadora: Remover a calculadora da tela de aba de proposta.
  - \[Kauan Takeda\] Implementar Conclusão: Implementar o fluxo de conclusão de tarefa com modal de confirmação, chamada de backend e atualização de tela.
  - \[Kauan Takeda\] Ativar Etapa: Configurar lógica para ativar a primeira etapa pendente sempre que o componente for aberto.
  - \[Kauan Takeda\] Desabilitar Etapas: Adicionar regra para desabilitar o clique em etapas que já foram concluídas.
  - \[Kauan Takeda\] Implementar Erro: Implementar exibição de toast de erro caso a tarefa já tenha sido concluída por outro processo.
  - \[Renan Santos\] Documentar tarefa oferta: Adicionar tarefa de oferta na documentação de documentos.
  - \[O grupo\] Discutir pauta: Prosseguir para o próximo tópico durante a daily de amanhã.
  - \[O grupo\] Reportar escalonamento: Notificar Renan Santos caso ocorra escalonamento no BOP.

  
  

### **Detalhes**

  - **Queda na taxa diária de fechamento de contratos e fluxo de biometria**: Ronaldo Dias comentou sobre a redução no fechamento de contratos, passando de uma média de quatro para dois por dia, registrando dois contratos concluídos no dia. Naionara Ramos De Maceda relatou um caso em que um cliente travou na etapa de biometria e, após tentativas de contato sem sucesso por parte de Lucas, o cliente prosseguiu para a inspeção veicular. Naionara Ramos De Maceda explicou que, como a listagem (LAP) já constava na planilha, o sistema não inseriu o registro novamente com a nova etapa, gerando um debate sobre a necessidade de atualizar o step ou gerar um novo registro.
  - **Tratamento de erros em dados bancários e reenttentativas automáticas**: Ronaldo Dias apontou a existência de um bug na etapa de dados bancários e sugeriu mapear clientes travados nessa fase para aplicar procedimentos de correção e avaliar novos contatos. Ronaldo Dias detalhou a implementação de tratamento de erros no sistema de automação, configurando três tentativas (\*retries\*) com intervalo de 15 minutos entre elas para falhas de autenticação, consulta de listagem (LAP) ou planilha.
  - **Leitura de colunas ocultas no Cloud e verificação de duplicidade**: Naionara Ramos De Maceda e Ronaldo Dias discutiram sobre a remoção ou ocultação da coluna de pendência e etapas na planilha. Ronaldo Dias esclareceu que a coluna foi apenas ocultada visualmente para a equipe e que o Cloud consegue ler o conteúdo de colunas ocultadas, preservando dados necessários para checagem de duplicidade.
  - **Limpeza e organização de épicos no painel de projetos**: Renan Santos relatou o progresso na limpeza do painel (\*board\*), reduzindo o número de épicos ativos de mais de trinta para cerca de quinze, além de avaliar épicos duplicados ou em aberto desde o ano passado. Renan Santos mencionou que pretende ajustar a visualização por pessoa em curto prazo e revisar a associação de iniciativas com o T-Core para fins de métricas de rateio e PPMA.
  - **Investigação de lentidão e alertas no Backoffice**: Ronaldo Dias e Kauan Takeda discutiram sobre o aumento de logs de aviso (\*warning\*) e \*timeouts\* em serviços de portfólio e propostas, avaliando se incidentes de performance no Backoffice estão atrelados a sistemas de back-end como seguros ou consignado trabalhador. Renan Santos destacou que o Front-end em Node possui alta performance e que eventuais lentidões costumam se originar em serviços de back-end ou fornecedores externos.
  - **Revisão de documentação e canais de acionamento para incidentes**: Renan Santos e Naionara Ramos De Maceda consultaram a documentação no Confluence e planilhas de plantão para acionamento de incidentes (\*BOPs\*), constatando que várias informações de responsáveis (\*@s\*) e papéis operacionais estavam desatualizadas. Ronaldo Dias reforçou a importância de manter os canais de contato alinhados para incidentes de nível crítico (P0/P1), pontuando que o escopo de Backoffice raramente gera chamados urgentes aos fins de semana.
  - **Alinhamento sobre chamados incorretos direcionados ao time**: Renan Santos e Kauan Takeda discutiram sobre chamados de suporte abertos indevidamente para o time de Backoffice em demandas pertencentes a outros produtos ou fornecedores, a exemplo de problemas de índice em \*Insurance Applications\* apontados por Renato. Renan Santos sugeriu que, no futuro, a equipe exija a abertura formal de tickets (\*BOPs\*) para evitar interrupções desnecessárias nas análises técnicas.
  - **Refinamento da tela de oferta e componentes no Backoffice**: Renan Santos conduziu uma sessão de refinamento de tarefas com Kauan Takeda, abordando os requisitos para a tela de oferta no Backoffice. A discussão detalhou a exibição de dados da oferta, calculadora, condições escolhidas e o botão de calculadora, avaliando se os elementos devem operar como componentes isolados ou renderizados condicionalmente a partir da mesma chamada GET de dados.
  - **Ajustes de layout e padronização visual no Figma**: Renan Santos e Kauan Takeda debateram divergências entre prints antigos e o layout atualizado no Figma, decidindo remover capturas de tela obsoletas para mitigar confusões durante o desenvolvimento. Renan Santos estipulou que o botão da calculadora deve passar a ser secundário e integrado aos blocos de conteúdo da proposta.
  - **Lógica de conclusão de tarefas, atualização de tela e steps pendentes**: Renan Santos e Kauan Takeda definiram as regras de interface e orquestração para a conclusão de tarefas, especificando que o clique em concluir deve disparar um modal de confirmação, seguido pela criação de um novo step concluído na listagem (LAP) e pela atualização (\*refresh\*) dos dados na tela. Renan Santos e Kauan Takeda também estipularam que o sistema deve ativar automaticamente o primeiro step pendente da lista ao abrir o componente e gerenciar estados vazios quando não houver pendências.
  - **Ajustes nas Tarefas e Regras de Componentes**: Renan Santos alinhou com Kauan Takeda a transferência de listas de tarefas pendentes e descrições, destacando que os componentes devem impedir cliques quando o primeiro passo estiver pendente ou já concluído. Além disso, Renan Santos decidiu passar diretamente a lista de tarefas para Kauan Takeda para otimizar o processo e remover a calculadora da tela de oferta.
  - **Integração e Endpoints para Criação de Passos**: Renan Santos e Kauan Takeda discutiram a utilização de chamadas via plataforma GraphQL, mutações de API e o Backend para Frontend para gerenciar a criação de passos e o fluxo completo de conclusão de etapas.
  - **Regras para Seleção de Propostas e Conclusão de Tarefas**: Renan Santos determinou que a escolha da proposta não deve mais concluir o passo automaticamente, separando essa ação em duas partes: a proposta será salva na LAP com atualização dos dados exibidos, enquanto a conclusão do passo passará a ser realizada exclusivamente pelo botão de concluir tarefa.
  - **Validação de Concorrência e Estado Atual das Etapas**: Renan Santos e Kauan Takeda discutiram a necessidade de validação no Backend para Frontend para verificar se o passo atual coincide com o passo real, prevenindo conflitos de concorrência onde um passo pode ser concluído simultaneamente por outro processo ou usuário, o que é especialmente crítico para fluxos como documentoscopia.
  - **Fluxo de Confirmação e Tratamento de Erros na Conclusão**: Renan Santos detalhou o fluxo ao clicar em concluir tarefa, que inclui abrir um modal de confirmação, validar se o passo continua pendente e prosseguir com a conclusão. Em caso de divergência onde a tarefa já foi concluída, será exibida uma notificação informando o ocorrido.
  - **Uso de Componentes de Interface e Material UI**: Renan Santos e Kauan Takeda discutiram a implementação de modais e notificações utilizando a biblioteca Material User Interface, avaliando também as limitações de versões mais recentes baseadas em componentes nativos e Shadow DOM.
  - **Tratamento de Refluxos e Tarefas Paralelas**: Renan Santos e Kauan Takeda debateram como lidar com refluxos e checagem da última etapa pendente, reforçando que o orquestrador não deve permitir a abertura de passos duplicados em paralelo para a mesma tarefa, exceto quando explicitamente diferenciados por escopo.
  - **Planejamento de Tarefas Futuras e Alinhamentos Operacionais**: Renan Santos definiu que a tarefa de oferta servirá de modelo para as próximas tarefas de documentos e dados adicionais, com o item de reabertura de passos ficando para o backlog. Por fim, Renan Santos orientou Naionara Ramos De Maceda sobre como proceder em caso de escalonamentos excessivos no Back Office.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NdaUEHACyURGt8NyrT0DDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
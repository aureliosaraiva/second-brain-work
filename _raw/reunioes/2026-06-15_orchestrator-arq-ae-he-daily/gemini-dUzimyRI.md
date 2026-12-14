# ð Observações  

 jun. 15, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA2MTVUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?usp=drive_web&tab=t.tm3smdmuw927) 

  
  

### Resumo

O encontro tratou de atualizações técnicas de fluxo, integração de componentes e a unificação das estruturas operacionais.  
  
**Evolução técnica de fluxos**  
O time avançou no desenvolvimento do layout da central e nos estudos de refluxo. As discussões focaram na estruturação técnica necessária para categorizar futuras pendências.  
  
**Integração e interface operacional**  
A integração do componente de vistoria avança com ajustes em autenticação. A interface de decisão assistida priorizará a distinção entre notas públicas e privadas para evitar exposição indevida.  
  
**Unificação operacional das equipes**  
A decisão de consolidar todos os quadros e canais de comunicação foi tomada para centralizar a estrutura operacional. Essa estratégia visa resolver problemas de alocação e clareza.

  
  

### Próximas etapas

  - \[Renato Filippelli\] Mapear motivos pendencia: Definir estrutura do novo subrecurso na L application para gerenciar a lista de motivos de pendencia. Estabelecer colunas e objetivos claros para os dados.
  - \[Tatiana Nogueira\] Confirmar fluxo comunicacao: Validar com a Yasmin o redirecionamento dos usuarios para a hub em vez dos componentes atuais. Verificar se a regua de comunicacao precisa de adaptacoes.
  - \[Tatiana Nogueira\] Revisar historia: Revisar a documentacao da historia de motivos de pendencia.
  - \[Renato Filippelli\] Criar spike dependencias: Desenhar e mapear as dependencias de eventos entre sistemas para evitar que ajustes na L application quebrem fluxos futuros.
  - \[Renan Santos\] Renomear formalization analyses: Renomear o componente de analise de formalizacao para solucionar problemas imediatos sem realizar mudancas estruturais profundas.
  - \[Gustavo Bertolino\] Alinhar interface de notas: Reavaliar com as equipes de design e produto o comportamento de espelhamento e visibilidade entre notas privadas e publicas na interface.
  - \[O grupo\] Documentar decisoes: Registrar e documentar as descobertas sobre decisoes assistidas em chamadas ou wikis para facilitar o trabalho de equipes futuras. Registrar o maximo de informacoes possivel sobre os processos e integracoes.
  - \[Renan Santos\] Atualizar agendas: Adicionar o colaborador Thiago Kido nas agendas de reunioes de historias de usuario.
  - \[O grupo\] Definir motivos: Estruturar a lista de motivos de recusa e pendencia para viabilizar a integracao com a plataforma.
  - \[Renan Santos\] Alinhar agendas: Alinhar com Andre e o time para reduzir a sobrecarga de compromissos. Priorizar as atividades do time US de forma centralizada.
  - \[Renan Santos\] Unificar Tina: Integrar os quadros e canais do projeto Tina. Concluir a unificacao ao longo desta semana.
  - \[Renan Santos\] Remarcar retrospectiva: Reagendar a reuniao de retrospectiva para a proxima semana. Ajustar os horarios na agenda para evitar sobrecarga de compromissos.

  
  

### Detalhes

  - **Atualização de tarefas e dependências**: Marcelo Rodrigues (Marcelinho) relatou a finalização de uma frente no "toolkit" e o envio de uma "Pull Request" (PR) para o time de reestruturação, mencionando uma quebra de compatibilidade técnica que foi previamente alinhada com os interessados. Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram e corrigiram uma associação incorreta de tarefas no sistema (passagens 320 vs 214).
  - **Estudo de refluxo**: Marcelo Rodrigues (Marcelinho) comentou sobre o estudo (Spike) de refluxo, explicando que o foco inicial será no caso de uso mais simples antes de explorar cenários complexos, como mudanças de dados de veículos que poderiam disparar refluxos automáticos no orquestrador ([00:01:34](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.m3hzizbob3xd)).
  - **Status das tarefas de layout da HUB**: Mariana Munari Sampaio informou que criou o layout da "HUB" e está testando a comunicação dos botões, aguardando a finalização da tarefa de Mateus Alcova para concluir os testes de integração. Mateus Alcova confirmou que está finalizando a conexão entre os componentes e fará o deploy em ambiente de "stage" em breve ([00:02:31](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.l5fvrfnwvqb8)).
  - **Integração da HUB e comunicação**: Ronaldo Dias e Tatiana Nogueira discutiram a estratégia de fluxo para a HUB, avaliando se o cliente deve ser direcionado diretamente ao componente ou passar pela HUB para identificar o progresso da etapa, utilizando a régua de comunicação. Tatiana Nogueira planeja adaptar a comunicação para incluir os novos componentes de vistoria e de renda e residência futuramente ([00:03:38](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1rq6uge80419)).
  - **Ajuste de fluxo para vistoria de backoffice**: Vinicius Rodrigues propôs uma alteração no "workflow" para evitar o descarte de leads quando rejeitados na isenção de vistoria, passando a acionar a etapa de coleta e, consequentemente, a etapa de "backoffice" ([00:05:51](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.lh99s5x661mb)).
  - **Estrutura de motivos de pendência**: Renan Santos abordou a necessidade de criar uma estrutura de dados para gerenciar uma "lista de motivos de pendência". Essa estrutura permitiria categorizar pendências por tarefa ou unidade de negócio (BU), sendo necessária tanto para o "backoffice" de vistoria quanto para futuros fluxos de refluxo. Foi decidido que a estrutura residirá na "Application" (L Application) ([00:07:08](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.44xfo4vk3qt8)).
  - **Definição de estrutura de dados para pendências**: Aurélio Saraiva enfatizou que a definição da estrutura do subrecurso na "L Application", contendo as colunas e objetivos corretos, é mais urgente do que o preenchimento da lista completa, permitindo que o time avance com a implementação em "stage" mesmo utilizando dados fictícios inicialmente ([00:09:39](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.853g4o93puct)) ([00:12:52](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.y29k6likrhm9)).
  - **Autonomia no gerenciamento de pendências**: O time discutiu a necessidade de criar um "CRUD" (Create, Read, Update, Delete) simples no "backoffice" para que as operações possam gerenciar essa lista de pendências com autonomia, evitando dependência técnica constante para atualizações, embora o cadastro inicial possa ser feito via carga de planilha ([00:13:44](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.dgtox1qncphg)).
  - **Automação de pendências**: Tatiana Nogueira e Aurélio Saraiva debateram a viabilidade futura de usar agentes para aprender e sugerir novos motivos de pendência automaticamente, embora tenham concordado que, inicialmente, o gerenciamento manual é necessário para garantir a validade e a clareza das validações ([00:16:23](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.mpok5uw9jvkl)).
  - **Problemas de nomenclatura em formalização**: Ronaldo Dias e Vinicius Rodrigues notaram conflitos de nomenclatura na etapa de "formalization analysis" entre diferentes sistemas (BSP e o orquestrador), causando "pending" (pendências) duplicadas. Vinicius Rodrigues sugeriu que, como o fluxo de "BSP" parece ser pouco utilizado, talvez seja possível excluir a etapa de lá em vez de renomear ([00:18:02](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.167eig62hkvc)).
  - **Mapeamento de dependências de eventos**: Renato Filippelli propôs criar uma "Spike" para mapear os consumidores dos eventos (como os de "segment" ou "L Application") para entender os impactos de alterações. Renan Santos concordou com a necessidade, mas destacou a dificuldade de prever todos os consumidores, citando o exemplo do "B2B" que está começando a consumir os dados ([00:20:08](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.odrn2scv8jhp)).
  - **Padronização de nomes de etapas**: O time discutiu a padronização dos nomes das etapas ("steps"). Renato Filippelli e Vinicius Rodrigues lembraram de um plano para renomear todas as etapas para um padrão unificado. Foi decidido adiar a mudança em massa para evitar quebrar integrações, a menos que seja para corrigir conflitos específicos imediatos ([00:22:17](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.wcal9e3lu7lt)).
  - **Gestão de impacto de mudanças**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli concordaram que a estratégia deve ser assumir que toda alteração de evento ou etapa é passível de impacto, focando o monitoramento nas dependências internas da jornada transacional, que são as mais críticas ([00:24:49](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.hkzuyei0rwlr)).
  - **Arquitetura de contratos (BSP)**: A discussão evoluiu para a estratégia de interação com o sistema "BSP". Marcelo Rodrigues (Marcelinho) e Renato Filippelli esclareceram que o objetivo de longo prazo é inverter a lógica: o orquestrador passará a chamar as APIs do "BSP" em vez de reagir a elas, permitindo maior controle e customização do fluxo ([00:26:47](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.bpuw41brrldq)) ([00:29:23](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.m8q3t8h0ufjb)).
  - **Centralização de atualizações de status**: Marcelo Rodrigues (Marcelinho) confirmou que a comunicação com o "BSP" será simplificada através de um único tópico "Kafka", que consolidará as atualizações de status, tornando o código de completação mais eficiente ([00:30:11](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.jwzzmb5eihk)) ([00:31:59](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.hdmthgo38z2r)).
  - **Integração do componente de vistoria (Autovist)**: Thiago Kido relatou que os bloqueios anteriores no iframe e na autenticação de token foram resolvidos em ambiente de "stage". Atualmente, eles estão realizando testes manuais e ajustando o fluxo, pois o "Autovist" bloqueou a autenticação por usuário e senha, exigindo novas formas de criação de vistorias ([00:33:29](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.te0nd4e8bdb)).
  - **Decisão assistida no backoffice**: Gustavo Bertolino explicou o fluxo de decisão assistida, onde analistas aprovam, reprovam ou pendenciam vistorias. Ele está trabalhando para reutilizar componentes existentes de botões e modais, garantindo que as informações sejam persistidas corretamente no subrecurso de análises da "L Application" ([00:38:33](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.5twkj2ay68nw)).
  - **Gerenciamento de notas (públicas vs. privadas)**: Aurélio Saraiva alertou sobre a necessidade de distinguir entre notas privadas (internas do time de formalização) e notas públicas (que podem ser vistas pelo comercial ou cliente). Gustavo Bertolino alinhará com a área de design (Érica) para garantir que a interface reflita essa distinção claramente, evitando a exposição indevida de dados ([00:41:54](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.kj29astekoj9)).
  - **Segurança e acesso a dados**: Aurélio Saraiva ressaltou que, embora o controle de acesso na interface seja importante, o problema mais profundo é a API estar aberta para todos os tokens. O time concordou em resolver a interface agora para evitar retrabalho, deixando o bloqueio específico do "endpoint" para uma etapa posterior ([00:45:16](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.ty1o70de5l8o)).
  - **Fluxo do modal de decisão**: O time esclareceu que o botão de "concluir tarefa" será removido por redundância, pois a ação de aprovar ou reprovar já finaliza a tarefa. Gustavo Bertolino confirmou que as ações de aprovar, reprovar e pendenciar serão tratadas como recursos separados ([00:47:39](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.udivdftgl42a)).
  - **Documentação e refinamento**: Ronaldo Dias solicitou que o time registre o conhecimento adquirido sobre o processo de decisão assistida para facilitar o trabalho de outros times, como o de "Trust". Gustavo Bertolino agendará o refinamento para apresentar os detalhes ([00:49:49](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.gn4bocoua2qf)).
  - **Implementação de "pendenciar"**: O time concluiu que, embora não haja um mecanismo de refluxo ativo agora, a estrutura da lista de motivos de pendência deve ser implementada para suportar a ação de rejeição e manter a consistência, mesmo que o "pendenciar" inicialmente descarte a proposta como um "fall" ([00:51:46](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.aruu3cklfjj4)) ([00:54:08](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.ajcrlv8qfdcn)).
  - **Replicação automática de status**: Marcelo Rodrigues (Marcelinho) esclareceu que a entidade da "L Application" já replica automaticamente o status de "análises" para a etapa ("step"), portanto, não será necessário criar lógica extra de orquestração para isso, desde que a estrutura de motivos esteja configurada corretamente ([00:56:16](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.btv9tomvefx)) ([00:57:43](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.jwso3w3wo4w2)).
  - **Planejamento do Refinamento e Agenda**: Renan Santos define a pauta do próximo refinamento, que incluirá uma visão geral do épico de "lista de motivos", a ser conduzido por Renato, além de uma discussão sobre "Shot Discovery" focada no refluxo. Marcelinho apresentará as informações atuais disponíveis na Confluence, seguidas pela contribuição de Gustavo Bertolino sobre a interface do projeto. Renan Santos incluirá Kido nas agendas relevantes e orienta que, em caso de conflitos relacionados a agendas de usuários, os participantes devem conversar com Lucas para alinhar o nível de envolvimento e a priorização necessária ([00:59:20](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.ivbkmamhn20x)).
  - **Redução de Conflitos de Agenda**: Renan Santos pretende alinhar com Lucas e André a diminuição da quantidade de agendas dos participantes, visando minimizar a fragmentação do tempo e a confusão causada por conflitos entre as agendas atuais. A estratégia visa permitir que o time priorize suas tarefas principais, contando com o suporte de outros colaboradores apenas quando necessário para fornecer contexto adicional ([01:00:18](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1sw6j172mo4w)).
  - **Unificação de Quadros e Canais de Comunicação**: Renan Santos comunica a decisão de unificar todos os quadros (boards) e canais de comunicação, com o objetivo de centralizar a estrutura das duas equipes atuais. Atualmente, a existência de dois canais e dois quadros gera confusão na alocação de tarefas e na definição de responsabilidades entre os times, e a unificação proposta busca resolver esses problemas operacionais ([01:00:18](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1sw6j172mo4w)).
  - **Definição do Nome da Equipe Unificada**: O grupo discute a escolha do nome para a equipe unificada, com Renan Santos destacando a dificuldade em encontrar um nome que seja memorável e que diferencie o grupo de outros times, como "Contract Trust" ou "Offer Pricing" ([01:00:18](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1sw6j172mo4w)) ([01:02:14](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1s34y5hgdmm9)). Renan Santos sugere nomes como "Platform Core" ou "Journey Platform Core", enquanto Mateus Alcova propõe "Tribe Core Components", ressaltando que o grupo já atua como uma tribo. Renan Santos enfatiza que a definição ocorrerá ao longo da semana, sendo provável a adoção de um nome relacionado a "Platform Core" para manter a clareza durante o terceiro e quarto trimestres (Q3 e Q4) ([01:01:19](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.apxgadm3s9fp)).
  - **Ajuste no Cronograma da Retrospectiva**: Renan Santos opta por cancelar a reunião de retrospectiva agendada para o dia, visando priorizar a sessão de refinamento e evitar uma carga excessiva de reuniões para a equipe. A retrospectiva será transferida para a semana seguinte, momento em que Renan Santos buscará realizar os ajustes necessários nas agendas para acomodar as reuniões pendentes ([01:02:14](https://docs.google.com/document/d/19nvY97NlGu99S2h5Tx5k1qKxzwbIm59-ftsdUzimyRI/edit?ouid=108913238464406425154#heading=h.1s34y5hgdmm9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iCAD4T9xHpieaVB7G641DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 15, 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:00

  

**Marcelo Rodrigues (Marcelinho):** E a gente quebrou ali em duas partes, né? Uma frente para adicionar lá no to kit enquanto eu fazia a parte lá da própria L application, né? Eh, tá finalizado lá o dele também. Acho que o vídeo já tá pronto. Eu já mandei o meu primeiro PR, tô esperando o time lá de restructuring dar uma olhada também e já vou mandar lá na lá. Só um ponto de atenção é quebrou lá a compatibilidade, tá? Mas tá alinhado com o time lá que não tem problema, que eles não estão usando. É uma compatibilidade só com operation type, esse campo aí que muda o comportamento lá, tá? Eh,

**Renan Santos:** Eu

**Marcelo Rodrigues (Marcelinho):** aí em development, eh, eu tô olhando essa parte do da, na verdade, o de o de

**Renan Santos:** eh eu ia perguntar se o de baixo é a mesma coisa que tá em overview que também tem relate de

**Marcelo Rodrigues (Marcelinho):** cima

**Renan Santos:** compra para operações de reestruturaçãoar campo.

**Marcelo Rodrigues (Marcelinho):** eh é que no fim, desculpa, eu acabei falando invertido, né?

  
  

### 00:00:59

  

**Marcelo Rodrigues (Marcelinho):** É esse que acabei de falar, era aquele lá. Esse de cima aí é da instrumentação do do templo,

**Renan Santos:** Ah, então acho que a tes que ficou associada errada aqui,

**Marcelo Rodrigues (Marcelinho):** tá?

**Renan Santos:** né? Essa dele deveria estar aqui nessa,

**Marcelo Rodrigues (Marcelinho):** Isso tem que tá é isso.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Tem que tá associada com a É,

**Renan Santos:** Depois eu ajudo ele.

**Marcelo Rodrigues (Marcelinho):** mas tá ali, ó, 320, né?

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** Ou L

**Renan Santos:** ele tá na ele tá na 214.

**Marcelo Rodrigues (Marcelinho):** 3204.

**Renan Santos:** Ele não é, eu acho que ele não é independente ele.

**Marcelo Rodrigues (Marcelinho):** É que tem um quadradinho em volta, ó.

**Renan Santos:** Isso

**Marcelo Rodrigues (Marcelinho):** Se olhar, ó, tem um quadradinho em volta 320, ó, logo em cima.

**Renan Santos:** Ah, entendi, entendi. Tá,

**Marcelo Rodrigues (Marcelinho):** O L 320 ele tá,

**Renan Santos:** desculpa, eu que me confundi. Achei que tava grudadinho na do outro. Boa.

  
  

### 00:01:34

  

**Renan Santos:** Fechou.

**Marcelo Rodrigues (Marcelinho):** ele tá relacionado com a outra.

**Renan Santos:** Beleza. Daí essa aqui. Então, comentando da

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** SP.

**Marcelo Rodrigues (Marcelinho):** E essa daí da spike é é para olhar para aquele aspecto do refluxo, né? Aí, na verdade, esse estudo aí é um pouco mais amplo, né? Eu vou começar a focar só no refluxo mais simples que a gente tem primeiro e depois vou começar a olhar na na estrutura lá que nem o tava propondo da gente eh fazer uma estrutura paraa gente conseguir fazer esses ensaios aí de forma mais fácil, eh para explorar esses reclusos mais complexos. Por exemplo, ah, troquei um dado de veículo, isso aí já causaria refluxo automático pro orquestrador, entendeu? Mas eu vou cadenciar dessa forma primeiro, tá? Vou fazer o simples, depois eu vou pro mais avançado.

**Renan Santos:** Вот.

**Marcelo Rodrigues (Marcelinho):** Acabei pegando esse paralelo. Não gosto de muito paralisar muita coisa, mas é que como algumas coisas são dev, né? Então, tipo, gera muito travamento ali esperando e tal.

  
  

### 00:02:31

  

**Marcelo Rodrigues (Marcelinho):** tão fazendo pelos agentes aqui.

**Renan Santos:** Na então, Mari.

**Mariana Munari Sampaio:** Eu já consegui criar a PEF, o PEF da hubo aquela tela que tá com os componentes, que acho que é a tarefa do Mateus, que deixa ela bonitinha lá, o layout certinho. E eu tô terminando de fazer os testes dele, só que precisa testar a parte do da comunicação, né, do dos botões de fazer a quando clicar no botão continuar para ele jogar pra tela, que eu acho que é dentro dessa tarefa também, por conta de ser o CJ web, né, que faz essa parte. E aí que também tá no na parte na tarefa do Mateus lá, que é a questão do layout. Pronto. Aí eu vou continuar nessa tarefa ainda hoje.

**Renan Santos:** Mas não tá, você não tá travada por essas que estão na tesca do

**Mateus Alcova:** Угуm.

**Mariana Munari Sampaio:** Não,

**Renan Santos:** Mateus.

**Mariana Munari Sampaio:** eu tô fazendo outras coisas enquanto

**Renan Santos:** Boa, Bel.

**Mariana Munari Sampaio:** isso.

**Renan Santos:** Mas é bom saber de que é dependência, né? Então, Mateus tem que fechar dele para você poder concluir essa aqui depois. É isso.

  
  

### 00:03:38

  

**Renan Santos:** Beleza.

**Ronaldo Dias:** Pessoal, só para garantir que a gente pensou nesse ponto, eu sei que a gente tá meio que já reta final ali da V1 do da hub, né? A gente já estruturou, pensou como que a gente linca para ela. Eh, a gente vai jogar via comunicação, a gente vai jogar pelo topo, tá combinado com a

**Tatiana Nogueira:** É o papo que eu tenho hoje com a hoje ou amanhã com a Yasmin, tá?

**Ronaldo Dias:** Yasmin.

**Tatiana Nogueira:** Mas é acho que tem dois caminhos, né? Daí Raú e Cor, se eu tiver errado, tá? Um caminho é o cliente fez todo o processo, a última etapa ele cai na hub, mas aí vai tá lá como tudo concluído, né? Eh,

**Ronaldo Dias:** Aha.

**Tatiana Nogueira:** o outro caminho é a régua de comunicação. Então, a gente tem os eventos ali de início e fim de cada etapa e aí a gente já tem uma régua de comunicação ali, só que daí a gente tem que adaptar ela, na minha visão. Vou ver se qual a Yasmin, se é isso que ela acha. E aí, Raul, não sei se você concorda, de ao invés de eu jogar ele direto pro componente, que é o que a gente faz hoje, eu jogo paraa hub.

  
  

### 00:04:36

  

**Tatiana Nogueira:** Aí lá ele vai ver o que que aconteceu e a de lá ele vai pro de volta pro componente.

**Mateus Alcova:** Так.

**Raul Sobota:** É isso que que é o que a gente chamava ali do drop, né? Tipo, se a pessoa parou de fazer,

**Tatiana Nogueira:** É isso.

**Raul Sobota:** depois quando ela retornar vai para Hub.

**Tatiana Nogueira:** Isso. E aí a gente já vai contemplar os novos componentes ali de vistoria, que daí acho que o quido tá mais a par também, né?

**Mateus Alcova:** Вот.

**Tatiana Nogueira:** Eh, e o de renda e residência. Daí eu já vou deixar a comunicação pronta ali para quando entrar o componente a gente já coloca nessa nesse mesmo nessa mesma cadência, né? Mas não tá pronto ainda.

**Ronaldo Dias:** ب

**Mateus Alcova:** Do meu lado,

**Renan Santos:** Mateus.

**Mateus Alcova:** eu peguei essa tesque conecta tudo que o pessoal fez, a Mari e o Vini, né? Eh, eu já fiz isso, né? Já já tá carregado ali, só que eu vi uma diferença de layout só bem básica. É só pintar um o fundo ali de uma de uma div, basicamente. E tô fazendo isso agora para subir em stage e a gente testar. Aí eu desbloqueio você também, tá, Mari?

  
  

### 00:05:51

  

**Renan Santos:** Renato tá voltando de evento aí para sem tesque. Sim, mas tá procurando tão tô puxando alguma coisa em

**Renato Filippelli:** Boa. Na verdade, eu queria propor se eu ajudo alguém. Eh, não queria puxar um tema novo,

**Renan Santos:** conta.

**Renato Filippelli:** não. Se eu consigo, se alguém tiver precisando de ajuda para seguir algum tema, é isso que eu ia comentar. senão eu puxo alguma outra atividade. Что?

**Marcelo Rodrigues (Marcelinho):** Eu tenho, eu tenho algumas em paralelo.

**Renan Santos:** Esperar.

**Marcelo Rodrigues (Marcelinho):** Se se ninguém tiver, a gente pode conversar aí, Renato. Так.

**Renato Filippelli:** M.

**Vinicius Rodrigues:** Boa. Eh, essa tesque ela altera o workflow para acomodar lá a vistoria do backofice, tá? Então, basicamente, a gente vai parar de descartar o lead quando ele é rejeitado na isenção de vistoria. E agora a gente vai passar a trigar a step de coleta e consequentemente na sequência a step do backofs. Então esse ajuste é só solter workflow, tá? E a gente já vai aí, como a gente já fez uma estrutura ali para facilitar o versionamento de workflow, a gente já consegue ter esse código lá meiado, só não tá, só não vai est habilitado.

  
  

### 00:07:08

  

**Vinicius Rodrigues:** Aí no segundo momento a gente só vira a flag ali para isso, para essas mudanças passarem a fazer parte do workflow, tá?

**Renan Santos:** Acho que fechou. Deixa eu ver só na Sara se tem alguma aqui. É, são nada em andamento. Beleza. O que eu ia comentar, Renato, até abrindo pro time ali, porque o Marcelinho tá puxando aqui, a Spike, ela já tem relação com refluxos, tá? Que é um tema que a gente não decidiu considerando que hoje já é dia 15, provavelmente a gente vai ficar deixar pro Q13, tá? Mas tem um tema relacionado a a não diretamente a refluxo, tá? Mas são a questão dos motivos de pendência que a gente tem que adiantar porque não é só dependência aqui da do refluxo, né? Então para outro refluxo eu preciso que alguém marque esse refluxo lá para pro caso de refluxos manuais, mas também vai ser dependência agora para pro backoffice de mais ou menos dependência, tá? Pro backoffice de vistoria. Eh, e os dois componentes novos lá. Eh, talvez vale puxar isso daí, Ren? Deixa eu mostrar aqui. Acho que eu já tenho é como, só quero ver se ele já tá com alguma descrição para poder mostrar agora.

  
  

### 00:08:30

  

**Renan Santos:** Senão trago depois, que é isso aqui, tá? Então o que a gente tem andamento aqui é hub inclusão dos componentes de vistoria e de residência na esteira, tá? Tem outros dois que são melhorias no geral que a gente puxa eventualmente. E esse de observabilidade aqui que Marcelinho tava tocando quase que exclusivamente ali que tem relação com o orquestrador e o e o temporal, tá? Eh, na sequência a gente vai ter essa questão que eu falei aqui, lista de motivos de pendência que abriu de novo. Lista de motivo de pendência, uns eventos CRM aqui que na verdade seriam vários, a gente consegui reduzir para um só, tá? Eh, não sei se o Aurélio chegou a responder atlética, não vi ainda, mas a gente pode ver assim aqui também, tá? Eh, e coisas da Hub. Mas esse lista de motivos de pendência, ele é aquela listinha, acho que Renato já viu o backof, né? Não sei se todo mundo viu, mas você já sabe aquela parte de decisões assistidas lá no se já viu alguma vez o layout. Você tem basicamente a opção lá de rejeitar e aprovar, né, a tarefa, concluir a tarefa. Tem uma opção de pendências que vai abrir o modal, uma lista de pendências para cada uma das ações ali.

  
  

### 00:09:39

  

**Renan Santos:** Eh, o cada tarefa que a gente tiver vai ter uma lista própria de pendências possíveis que ela tem ali e pode ser que varie por BU também. Então, a gente tá eh numa fase de spike aqui ainda para o que que a gente precisa de uma base onde eu possa cadastrar essa essa lista de de pendências e poder marcar ali, né, tipo categorizar elas ali de acordo com a tarefa, de acordo com a BU, se fizer sentido, e com alguma descrição. Eh, o que que eu falei com a Tati, né? a gente não precisa sair dessa entrega aqui com uma lista completa já cadastrada numa base. A gente pode fazer tipo include, por exemplo, e cadastrando aos poucos, mas a gente precisa da estrutura, precisa saber qual que vai, qual vai ser a fonte do dado ali, a onde a gente vai buscar e uma forma de filtrar por, por tarefa e tudo mais. Eh, a gente já sabe que a ideia ficar na L application mesmo, seria um recurso novo da AL application, eh, seria mais bater certinho quais vão ser os campos dessa tabela, como é que funciona a estrutura, tá? A, o épico aqui ele tá com pouca descrição, aliás não foi descrito, mas tem um um miro esse lista de motivo de dependência, ele já tem um pouquinho de de contexto ali do que que a gente conversou na semana passada, tá?

  
  

### 00:10:54

  

**Renan Santos:** Acho que foi eu, Marcelinho, Aurélio, acho que foi só nós ali, não lembro se tinha mais alguém, tá? Eh, e aí tem a spike aqui, tá? Então, ia sugerir puxar essa aqui, mas para fechar o escopo de como vai ficar se lista de dependências. Eh, por que que eu falei que é quase uma dependência ali, tá? Para paraofs a lista de a lista vai aparecer lá já no backofice, caso clic em penciar, tá? Mas como a gente não vai ter refluxo nessa entrega ainda desses três componentes, não vai ter a permissão do refluxo, eu não preciso necessariamente marcar a qual foi a pendência. Se a pessoa pendar, ou a gente até pode tirar o botão de pendência e deixar só rejeitada, se ela rejeitar, a gente tem um fluxo de fall. Eh, mesmo que a gente implemente a a lista de tendências agora, tá? Eh, ainda vai para FBEC, a gente não vai fazer um refluxo. Então, se a gente tiver a lista pronta lá, o time ele componente de vistoria, por exemplo, a gente conseguir finalizar ele com o modal, com a lista, buscando os dados, mesmo que o a pessoa de formalização ali eh marque uma pendência, a gente não vai gerar um refluxo ainda.

  
  

### 00:11:55

  

**Renan Santos:** A gente vai descartar a proposta e fazer um o um fall, mas vai tá marcado pelo menos já na ficha ali qual foi a pendência. Então, seria só essa a vantagem a princípio, tá? Por isso que é uma uma semideência, tipo, se a gente conseguir fechar essa lista aqui antes dos componentes finalizarem a parte do backofice, dá para eles já implementarem lá. Mas se não der tempo eles e eles implementarem 100, não é um problema, tá? A gente implementaria no começo de Q3 já na sequência. Desculpa que eu falei muito aí, mas é que contexto já de uma

**Tatiana Nogueira:** É, eu consegui terminar terminar lá com os times o mapeamento dos refluxos que a gente tem

**Aurelio Saraiva:** Ah.

**Renan Santos:** vez.

**Tatiana Nogueira:** hoje. E aí não sei se a gente definiu de começar com essa lista estática ali, não sei como que o orquestrador vai se comportar, mas daí eu coloco aí na eh como é que é o número dessa história? Como é que é o número do pal? Qual que é?

**Renan Santos:** É o decor 308.

**Tatiana Nogueira:** Tá bom. Aí de repente eu coloco aí. Eu só preciso dar uma revisada nela,

  
  

### 00:12:52

  

**Aurelio Saraiva:** Eh,

**Tatiana Nogueira:** tá?

**Aurelio Saraiva:** eh, assim, como a gente vai colocar um novo subrecurso na Lap para ter a lista de motivos e pendências ali, né? Eh, para mim, eu acho que a estrutura dos dados é mais importante do que a lista, tá? Então, assim, eu não preciso ter a lista completa, né?

**Renan Santos:** Perfetto.

**Aurelio Saraiva:** Eu preciso ter o subcurso com as colunas corretas que a gente vai e a e o objetivo correto de cada coluna, né? E aí sim, né? Aí depois é uma questão de preencher, tá? Preencher os dados ali, tá? Mas eu acho que mais importante aqui é definir essa estrutura inicial, né?

**Renan Santos:** Perfeito. É, a inclusive o entregável pode ser uma estrutura vazia lá, não precisa nem ter informação ainda de refluxo,

**Aurelio Saraiva:** Sim, em stage pode ser qualquer coisa,

**Renan Santos:** porque

**Aurelio Saraiva:** sabe? A galera pode escrever qualquer coisa lá e funcionaria, sabe? Então,

**Renan Santos:** isso é,

**Aurelio Saraiva:** antes de para prodir da lista,

**Marcelo Rodrigues (Marcelinho):** Eh,

  
  

### 00:13:44

  

**Renan Santos:** na lista a gente até tem já uma lista lá,

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** E

**Renan Santos:** tá? Mas tem mais que bater ali. Eh, eu acho que a gente subiria por componente, né?

**Marcelo Rodrigues (Marcelinho):** s\*\*\*.

**Renan Santos:** Tipo, a vistoria vai subir, a gente já cadastraria toda a lista de vistoria, já sobe com essa lista funcional quando indo por componente.

**Aurelio Saraiva:** Угуm.

**Renan Santos:** A gente cadastrar tudo de uma vez que acho que ainda tem um uma discussão ali em relação ao que que ainda é válido, o que que não é. Então, acho que meus poucos. Desculpa, Marcelinho. Sorteio.

**Marcelo Rodrigues (Marcelinho):** Não, o ponto que eu ia falar é assim, acho que pelo menos a gente tem a visão de quais tipos diferentes de refluxo a gente vai ter assim no sentido de acionamento, sabe? Tudo vai ser derivado e em que momento vai disparar esse refluxo? Eu acho que essa é uma pergunta principal, porque, por exemplo, ah, se for a parte de uma análise é uma coisa, se for de repente uma alteração de um dado, é outra. Isso daí vai influenciar na na solução.

  
  

### 00:14:35

  

**Aurelio Saraiva:** Eh, eu lembro que isso aí a gente tinha até comentado, né, de ter eh motivos específicos com objetivos claros, né, ou seja, motivos que vão diretamente pro comercial, motivos que vão diretamente pro cliente, né? Pra gente inclusive diferenciar isso na hora que a gente tá mostrando a ruba, né? Para garantir que a gente não tá mostrando o motivo que não pode mostrar pro cliente, né? Então é melhor que eu tenha às vezes dois motivos que teoricamente são muito parecidos, né? Mas e um é para interno e outro para pro cliente externo, né? Pra gente restringir o que pode mostrar na hub, né? Até. Eh, e aí, aí o orquestrador consegue gerenciar, tá? Mas o que eu ia comentar também aí, tá? Eh, eu acho que para essa tarefa aí, tá, Renan, vale um vale uma tarefa também no backoffice muito simples de crude para gerenciar essa lista, sabe? Listar é um formulário simples que a pessoa vai ali, consegue cadastrar, consegue editar, né? E assim, dá autonomia na mão da Tati aí, né? aí da e da Érica depois para editar essa lista junto com a operação, sabe?

  
  

### 00:15:42

  

**Aurelio Saraiva:** Para não depender. Eu acho que assim, o primeiro cadastro, beleza, a gente pega uma lista,

**Ronaldo Dias:** A carga

**Aurelio Saraiva:** uma planilha, né, uma carga inicial,

**Ronaldo Dias:** inicial.

**Aurelio Saraiva:** mas assim,

**Renan Santos:** As

**Aurelio Saraiva:** eh, eu acho que vale já entregar essa autonomia, tá? Essa lista tende a modificar com muita frequência,

**Tatiana Nogueira:** Aurélio,

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** e a gente não conseguiria ao longo do tempo criar uma inteligência nesse orquestrador para ele não

**Ronaldo Dias:** Eu sei

**Tatiana Nogueira:** precisar dessas atualizações? Tô pedindo mágica aqui,

**Ronaldo Dias:** que eu

**Tatiana Nogueira:** eu sei, né? Mas não sei se dá para tipo você fala,

**Ronaldo Dias:** perce

**Tatiana Nogueira:** às vezes tem coisa que vai precisar de agente.

**Aurelio Saraiva:** Não, não,

**Tatiana Nogueira:** Será que esse não seria um caso de Ah,

**Aurelio Saraiva:** não, não, né, gente? Eh, vai precisar de de modificar,

**Tatiana Nogueira:** humanos?

**Aurelio Saraiva:** né? Vai precisar de vocês, né? Ou seja, a operação que tá cadastrando ali com a frequência,

**Tatiana Nogueira:** Isso é não, eu sei.

  
  

### 00:16:23

  

**Tatiana Nogueira:** É que eu queria não depender da operação cadastrando,

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** tipo, acho que para começar não tem como fugir muito, mas não sei se a gente conseguiria criar futuramente um agente que ele iria aprendendo ali com os fluxos que acontecerem e criar esses motivos.

**Aurelio Saraiva:** Não, isso é possível, tá? Ali junto com o Deck ali, né? A medida que vão fazendo junto com a Maria também,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** né? Eles podem criar automaticamente,

**Tatiana Nogueira:** Ah, cara,

**Aurelio Saraiva:** eles vão usar o mesmo recurso.

**Tatiana Nogueira:** do lado deles. Tá bom.

**Aurelio Saraiva:** É,

**Tatiana Nogueira:** Acho que é algo legal para depois a gente puxar com eles.

**Aurelio Saraiva:** não tá,

**Ronaldo Dias:** M.

**Aurelio Saraiva:** mas eh mas assim, de qualquer forma a durante um bom tempo a gente vai precisar dessa lista manual aqui, sabe? Sendo gerenciada. Eh, colocar um agente para criar listas automaticamente. Ele vai colocar uma lista para qualquer coisa que ele der um motivo lá de de erro,

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** é, é que eu não sei se ficou claro também, Tati, o que que seria Seria isso, né?

  
  

### 00:17:16

  

**Marcelo Rodrigues (Marcelinho):** A gente tá falando de um motivo. Eu acho que para ter um motivo a gente tem que ter uma validação clara. Então, por exemplo, alguém fez uma validação iu eu concordo que dá para criar automaticamente se eu tenho alguma coisa falou: "Não, é um motivo novo que não tá nessa lista e se agente ele criar sozinho, né?" Mas eu acho que de certa forma a gente vai começar assistindo durante bom tempo, senão é proliferar

**Renan Santos:** É, mas acho que o Cart trouxe para nem criar novos motivos automaticamente,

**Marcelo Rodrigues (Marcelinho):** errado.

**Renan Santos:** ele decidir qual é o motivo da pendência automaticamente, né, para aquela tarefa.

**Aurelio Saraiva:** É,

**Renan Santos:** Acho que qual que

**Aurelio Saraiva:** mas isso aí é mas isso é a mesma análise que um humano faria,

**Marcelo Rodrigues (Marcelinho):** Mais

**Aurelio Saraiva:** sabe?

**Ronaldo Dias:** อ

**Aurelio Saraiva:** Alguém que tá avaliando.

**Renan Santos:** é

**Aurelio Saraiva:** Então eu vou ter o agente lá que tá fazendo a decisão de sobre aquela tarefa, né?

**Renan Santos:** isso?

**Aurelio Saraiva:** Não e aí que tá, ele vai ter que seguir os motivos que tem disponível, né?

**Renan Santos:** Isso.

**Aurelio Saraiva:** E não vai inventar nada novo,

  
  

### 00:18:02

  

**Marcelo Rodrigues (Marcelinho):** Iso.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** Eh, turma, vou só mudar de assunto rapidinho que eu só queria deixar um tema aqui com vocês e eu vou fugir para Daily de Trust. Eh, eu a gente fechou mais um contrato pago no sábado, então é uma boa notícia. Agora, esse contrato me chamou atenção por um motivo, tá? Eh, ele abriu dois steps pendings de da política de formalização, formalization análisis ali, e ele teve dois pendings e dois approveds. Aí eu achei

**Marcelo Rodrigues (Marcelinho):** Dois ping. S.

**Renan Santos:** Tem tem o problema que o Vini comentou ali para mim,

**Ronaldo Dias:** confuso.

**Vinicius Rodrigues:** É,

**Renan Santos:** se quiser explicar, Vini, não sei se é se é o mesmo.

**Vinicius Rodrigues:** isso é o mesmo. É porque a essa essa polícia de contrato ela é executada através daquela step de formalization que também existe em VSP.

**Ronaldo Dias:** Ah, sei. É o mesmo nome.

**Vinicius Rodrigues:** Daí que que acontece?

**Ronaldo Dias:** Perfeito.

**Vinicius Rodrigues:** Eles trigam e a gente que

**Ronaldo Dias:** Não. Perfeito. Então,

**Vinicius Rodrigues:** executa.

**Ronaldo Dias:** matou o mistério. Lembrei desse assunto. Então, boa, gente.

  
  

### 00:19:11

  

**Ronaldo Dias:** Então, só dividindo a boa notícia. Fechamos mais um.

**Vinicius Rodrigues:** Bom, mas a isso isso,

**Ronaldo Dias:** Belê.

**Vinicius Rodrigues:** isso é interessante, né? Porque quando a gente identificou o problema tava passando pouquíssimo, ninguém quase ninguém chegava nessa etapa de pós assinatura, né? Agora que passou a chegar mais contratos, talvez seja o momento de revisar isso aí. e tomar uma decisão, né? Ou BSP excluir a step ou a gente talvez precise renomear ou ou coisa do tipo,

**Renato Filippelli:** a gente ia mudar o nome, né,

**Vinicius Rodrigues:** sabe?

**Renato Filippelli:** do nosso lado. Acho que era,

**Ronaldo Dias:** Yeah.

**Renato Filippelli:** pelo menos é o que eu me recordo, a gente na reestruturação dos steps ia ficar diferente do que BSP usa hoje.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Mas a gente não mudou ainda, né? Eu vi, eu vi que tem uma coluna nova de nomes novos,

**Vinicius Rodrigues:** Ainda ainda não.

**Renan Santos:** a gente não mudou, né? Tem só que ter esse cuidado, tá?

**Vinicius Rodrigues:** M.

**Renan Santos:** Porque já tem gente consumindo isso aí, tanto em evento lá, base de dados para mandar para CRM. Não sei se depende, depende de qual a gente usa, né?

  
  

### 00:20:08

  

**Renan Santos:** CRM, por exemplo, vai pegar acho que os os de usuário ali, principalmente, mas para dados lá eles já mapearam esses nomes que a gente passou de steps, tá? Então é, se a gente for fazer a mudança, tem que ser bem alinhado para quem tá consumindo. Quando for fazer mudança,

**Renato Filippelli:** Bom, esse é um ponto que eu queria levantar e até fazer um estudo e mapear as dependências de eventos, mas eu vejo que vale para todo mundo, né? Assim, na verdade, a gente não tem visão clara em único lugar do que que o os eventos tanto de segment ou da Lap afetam sistemas ou fluxos paraa frente. Eu queria propor a gente desenhar isso e deixar mais claro essas dependências assim, né? Aí eu tô querendo criar uma spike para isso. Faz sentido?

**Renan Santos:** Eu acho que faz,

**Marcelo Rodrigues (Marcelinho):** O o

**Renan Santos:** é difícil listar consumidor, né? Porque consumidor vai mudando, né? Tipo, a gente tem, por exemplo, hoje da e tal, mas, cara,

**Marcelo Rodrigues (Marcelinho):** Бля,

**Renan Santos:** BB2B vai começar a consumir, eles estão já desenvolvendo lá para poder fazer comunicação com com eh comunicação com parcerias, tá? Então, é difícil de prever quem pode vir a consumir, tanto quem tá consumindo quem pode vir.

  
  

### 00:21:16

  

**Renan Santos:** Eh, a LAP em teoria ela é que a gente não versiona do modo clássico, né, de cada alteração uma versão nova, né, mas eu considero que mudar os as steps ali, principalmente agora que a gente tem steps fixas na lap, eh, pelo menos pro nosso fluxo, né, já seria um breaking change, a gente já tem que fazer, sei lá, um comunicado, não sei se dá para versionar, tá, vamos ver nosso nosso GV V1 V1.1, com alguma coisa assim, mas no mínimo a gente tem que fazer um comunicado antes pedindo pra galera ó quem consome da LAAP e tal atualizar, mas eu concordo que seria bom a gente ter um mapeamento, tá? a gente já sabe. Tão deira é meio claro que sempre vai ter ali algum alguma informação. B2B é novo, eles estão fazendo ainda. Acho que vale o tema doc e tentar manter atualizado, que é a parte com isso. M.

**Vinicius Rodrigues:** Eh, agora, só para finalizar esse assunto da step de formalization, eh, quando eu conversei com o Nathan, aparentemente essa essa era um step que existia do lado deles, mas que não causava efeito algum no fluxo deles, tá? É tanto que tomara, tomara que realmente não não causeem, né?

  
  

### 00:22:17

  

**Vinicius Rodrigues:** Porque se porque se eles deram pending e a gente que aprovou, significa que não passou pelo processo do lado deles de formalização, né? Porque fomos nós que aprovamos. Então tem um gap aqui que precisa ser selecionado, mas o Natan havia salientado que era um fluxo quase morto. Então se realmente for, talvez seja mais barato eles excluírem a step pra gente não ter que renomear do nosso lado, sabe?

**Renato Filippelli:** Aí eu volto a pergunta de novo. a gente não tinha definido e mudar o

**Vinicius Rodrigues:** Porque não, mas é,

**Renato Filippelli:** nome,

**Vinicius Rodrigues:** acho que acho que a gente mudaria o nome, vale, acho que só vale mudar o nome se realmente o time de BSP não puder apagar essa step,

**Renato Filippelli:** mas é, tinha tem vários outros steps,

**Vinicius Rodrigues:** sabe?

**Renato Filippelli:** né, que a gente aproveitou para renomear, para reformular, não é só esse.

**Vinicius Rodrigues:** Hum. Tá,

**Renato Filippelli:** Posso estar com a visão errada,

**Vinicius Rodrigues:** né?

**Renato Filippelli:** mas eu eu lembro que a gente decidiu.

**Ronaldo Dias:** É que tinha uma padronização de nomes, né?

**Vinicius Rodrigues:** Ah, quer quer voltar pro padrão,

**Ronaldo Dias:** A gente com os nomes padronizados.

**Renato Filippelli:** Exato.

  
  

### 00:23:12

  

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** É.

**Vinicius Rodrigues:** Vam realmente perfeito.

**Renato Filippelli:** Então eu acho

**Marcelo Rodrigues (Marcelinho):** Ótimo ponto.

**Vinicius Rodrigues:** Uhum.

**Aurelio Saraiva:** É,

**Renan Santos:** Mas em

**Aurelio Saraiva:** se for renomear uma,

**Renan Santos:** teoria,

**Aurelio Saraiva:** renomeia tudo já a gente e aí comunica uma vez só,

**Renato Filippelli:** que

**Aurelio Saraiva:** né? Você não deixa para depois, né?

**Vinicius Rodrigues:** Boa.

**Aurelio Saraiva:** Se eu já tem uma tarefa para isso,

**Renan Santos:** é,

**Aurelio Saraiva:** já faz tudo.

**Renan Santos:** só ia comentar que se se a a gente quer renomear os nossos,

**Gustavo Bertolino:** Ja.

**Renan Santos:** isso deveria influenciar o deles também, né? a gente teria mesmo problema de qualquer forma,

**Marcelo Rodrigues (Marcelinho):** Não, não, mas aí a ideia muda,

**Renan Santos:** Ok.

**Marcelo Rodrigues (Marcelinho):** tipo, eh, assim, eles vão ter que fazer, é que assim, vamos voltar que são várias camadas, né? Eh, hoje, pelo que eu entendo, eles não reagem, eles criam esse step aí só em caráter informativo, mas eles não olham o compled para dar continuidade nas coisas. A gente tá acionando via end point, não é, V?

  
  

### 00:23:56

  

**Marcelo Rodrigues (Marcelinho):** Tipo, lá internamente ele faz o processo dele, ele só tá avisando pra gente via step. Se a gente der completed nesse step, ele não vai escutar para tomar uma decisão lá. Então acho que esse bypass não rola, tá?

**Vinicius Rodrigues:** А

**Marcelo Rodrigues (Marcelinho):** Só precisa confirmar com eles. Mas pelo que eu lembro,

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** por que é isso fixo? Porque eu lembro que a gente tava até falando que a gente ia ter que mudar essa característica pra gente conseguir fazer a inversão, que nem autofim lá que eu quero fazer tudo, só que não paga o cliente ainda, porque aí eu vou fazer todo o processo. Primeiro faço, né, preparo tudo para mostrar exatamente a foto do contrato tudo e depois então a gente consegue fazer essa

**Gustavo Bertolino:** No.

**Marcelo Rodrigues (Marcelinho):** inversão. Eh, mas enfim, acho que é acho que é por aí. É só se a gente for renomear ali, tem uma tarefa já aberta para isso, realmente, tá ali no backlog. Só que aí o outro ponto que ia comentar é que eu acho que é difícil a gente eh manter esse rastreamento ativo, viu, Renato?

  
  

### 00:24:49

  

**Marcelo Rodrigues (Marcelinho):** Porque imagina, a gente tá fluindo tudo, né, paraa CRM, toda alteração de step. A gente não sabe se amanhã ou depois alguém vai colocar passar a monitorar um novo step e a gente não vai ser avisado disso. Então acho que é mais fácil a gente ir no caminho de, olha, todos são passíveis de impacto e a gente vê com o time se alguém tá

**Renato Filippelli:** É, eu acho que pelo menos a camada macro, sei lá, eh,

**Marcelo Rodrigues (Marcelinho):** usando.

**Renato Filippelli:** data em alguma camada Ada a gente eh tem o consumidor desse evento, sabe? Não, não especificamente a aplicação em si, mas de uma forma entender que qualquer ajuste que a gente faça aqui, a gente precisa sinalizar quem usa a plataforma de de eventos CAFCA,

**Marcelo Rodrigues (Marcelinho):** Ah, sim,

**Renato Filippelli:** por

**Marcelo Rodrigues (Marcelinho):** concordo. Não é quem quem eu acho que é importante fazer,

**Renato Filippelli:** exemplo.

**Marcelo Rodrigues (Marcelinho):** mas o que qual evento específico acho que aí já foge, porque ele pode passar a usar,

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** É, eu acho que assim,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** eh, para mim é bastante difícil, tá?

  
  

### 00:25:41

  

**Aurelio Saraiva:** a gente usar, saber o que tá sendo usado em dados, marketing, CRM do gênero aí, tá? Então assim, acho que é como Marcelin comentou aí, eh, assume que toda alteração alguém pode estar utilizando, tá? O que faz sentido a gente ter do nosso lado, assim, onde as estes são usadas no fluxo transacional, sabe? Ou seja, dentro da regra de negócio, né, do nosso workflow, né, onde é utilizado, por exemplo, autoe la longi, né, eh, coisas assim. Eh, o que faz parte da nossa jornada, jornada transacional, mesmo como a comunicação não esteja sendo enviada, né? Eh, é mais importante que o nosso fluxo não quebre, tá? Então, esse sim faz sentido a gente manter mapeado e bem de perto, tá?

**Renan Santos:** Boa. Eh, sobre essa mudança dos nomes lá que a gente comentou, né? A gente anotou na planilha, mas não tem uma tarefa ainda para mudar todos. Eh, ou tem, Marcelinho, essa você comentou que tem é para essa step específica que tá com problema ou é seria a mudança para todas

**Marcelo Rodrigues (Marcelinho):** Eu é a mudança para todos, eu acho.

**Renan Santos:** já?

  
  

### 00:26:47

  

**Marcelo Rodrigues (Marcelinho):** Deixa eu pegar aqui. Ela tá lá na no backlog, porque assim, tem uma que é realmente a gente tava olhando, a gente tava indo na linha, porque assim, essa que tá aqui nova é só para que a gente tá criando do zero. Ela já nasce com o nome novo certinho, mas eu lembro que tem uma no backlog que é para

**Renan Santos:** Boa,

**Marcelo Rodrigues (Marcelinho):** geral.

**Renan Santos:** boa. Porque olhando aqui, só para ficar claro para todo mundo, né, que a gente tá falando é de incluir na no nome da das steps a o step type dela aqui também.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Então ficaria o que a gente das atuais, a gente incluiria um automático e customer ou na verdade é automático customer porque são as que tem, né? E os backofice já começariam com backoffice também. Eh, e o problema que a gente tá falando, a questão nova, se a gente não deira, o problema que a gente tá falando é da formalization analises, né, que é essa aqui, que o tipo de cartão eh gera um pending de formalization analis lá no fluxo deles. É isso. Mas que mas que para eles é um formalization analis de BSP,

**Marcelo Rodrigues (Marcelinho):** Isso,

  
  

### 00:27:45

  

**Renan Santos:** né? Não é o mesma coisa que o nosso,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** é outra coisa. Que que eu falei aqui, ó? Por que que não vai resolver se a gente colocar só formalization análise automático? Porque em teoria, se a gente tá colocando todos com essa informação, quando chegar nos deles, que são esses quatro aqui, teria também, ó, eles teriam que mudar para automática lá também, por exemplo, o formalization deles ficaria com o mesmo nome, né?

**Marcelo Rodrigues (Marcelinho):** Não, não,

**Renato Filippelli:** Não.

**Marcelo Rodrigues (Marcelinho):** mas aí aí aqui tá o pulo do gato.

**Renan Santos:** Sol,

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** Eh, eles não seguem o nosso roteiro, tá vendo? Tá com aí aí, ó. STP gerenciado por BSP Contracts. Tá vendo? Ou seja,

**Renan Santos:** certo.

**Marcelo Rodrigues (Marcelinho):** a gente quer descontinuar esse fluxo deles, eles seguirem nosso orquestrador. Quem deve criar a tarefa como pending é só o nosso orquestrador. Hoje ele tá lá porque a esteira antiga funciona dessa

  
  

### 00:28:25

  

**Renan Santos:** Mas boa,

**Marcelo Rodrigues (Marcelinho):** forma.

**Renan Santos:** mas não tá no escopo da mudança de nome. Não, então em teoria essa tesca de mudar os nomes agora, a gente chegaria até um board aqui que é nosso. E essas alterações que estão aqui de automatic e custom, automátic, automátic deles a gente não mudaria agora. É

**Marcelo Rodrigues (Marcelinho):** Isso. Eu acho que a gente vai ter que deixar isso de lado porque depende dessa outra mudança de abordagem

**Renan Santos:** isso.

**Marcelo Rodrigues (Marcelinho):** deles, deles passarem a ouvir o orquestrador ao invés

**Renato Filippelli:** na verdade da gente chamar as vers as APIs deles,

**Marcelo Rodrigues (Marcelinho):** de isso

**Renato Filippelli:** né, Marcelinho? a evolução de de BSP Conto novo ali.

**Marcelo Rodrigues (Marcelinho):** é é verdade.

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** Tem tem essa questão aí da gente fazer uma inversão até de eles não reagirem, né, a gente chamar. É isso

**Renan Santos:** É, então o que aconte enfim eh acho que é papo para outra hora pra gente entrar mais no detalhe talvez o

**Marcelo Rodrigues (Marcelinho):** aí.

**Renan Santos:** define, mas em teoria a gente já bate no end point deles nessa etapa aqui onbarding que

  
  

### 00:29:23

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** inicia o generation deles lá aí daqui paraa frente eles fazem automático generation contract

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** signatur e a gente tinha concordado que esse caminho funciona a gente não precisa bater no end point

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** pro contra signature de novo, sabe? Eles eles gerariam lá o que você tá

**Renato Filippelli:** Isso era paliativo. Eh, isso foi paliativo.

**Renan Santos:** comentando.

**Renato Filippelli:** uma arquitetura de BSP contra,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** se eles vão disponibilizar as APIs e o orquestrador que em teoria vai gerar as atividades,

**Renan Santos:** Boa. Mas aí para tudo, todos eles,

**Renato Filippelli:** sabe?

**Renan Santos:** eu vou bater no point generation, depois signatura, cliente assinou, eu vou bater para gerar o debit payment. Aliás, desculpa, orquestrador vai ter que gerar o débit payment, mas eu tenho que bater lá neles point, eles não vão reagir direto para cada uma das

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. O que que a gente aprendeu até agora que é melhor fazer dessa forma porque a gente consegue

**Renan Santos:** stats.

**Marcelo Rodrigues (Marcelinho):** customizar?

  
  

### 00:30:11

  

**Marcelo Rodrigues (Marcelinho):** Era o ponto que tinha uma entrada lá atrás. Eh, se a gente faz ele tudo reativo por lá, a gente não consegue customizar aquela etapa, entendeu? O produto não consegue customizar o jeito que vai rodar aquela etapa. Por exemplo,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** eu quero que faça o pagamento, mas eu quero que faça um pagamento com,

**Renan Santos:** eu

**Marcelo Rodrigues (Marcelinho):** sei lá, alguma, algum dado diferente. Eu não consigo customizar isso porque ele ia ser tudo automático, entendeu?

**Renan Santos:** pô, mas eu eu concordo que deveria ser individual, né? O meu ponto é que se a gente for ficar batendo end point para cada uma delas,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** então a gente acionar contrast em cada uma delas, a gente vai precisar de uma duplicata de cada uma delas para que o nosso sistema escute para poder bater lá. Tipo, eu vou ter uma uma tarefa aqui, sei lá, pr generation, que daí ela vai,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** ô, já tenho um bird, né? Eu vou ter um pressature que ele vai só acionar signature. Cliente assinou.

  
  

### 00:31:03

  

**Renan Santos:** Daí vou ter um pré-payment que é para eu ouvir que finalizou para eu acionar lá.

**Renato Filippelli:** Não tô em esse pré de fato. Vai ser essa etapa step new name,

**Renan Santos:** Tipo,

**Renato Filippelli:** por exemplo. Eh, o cliente assinou o fez o onboarding. Qual que é a próxima etapa? orquestrador que

**Renan Santos:** isso, mas ele vai gerar o débit payment.

**Marcelo Rodrigues (Marcelinho):** Quem

**Renato Filippelli:** gera.

**Renan Santos:** Daí a gente voltou pro fato do contract acionar ou não?

**Marcelo Rodrigues (Marcelinho):** escuta

**Renan Santos:** Tipo, eu vou Ah, acho que entendi. Tá. A gente vai gerar o deb, o debit payment é nosso.

**Marcelo Rodrigues (Marcelinho):** isso,

**Renan Santos:** O debit payment bate point de contact e contact não gera eh nada na lap step nenhum.

**Marcelo Rodrigues (Marcelinho):** isso a gente vai lá e completa isso.

**Renan Santos:** Não tem essa. Ah, perfeito. Só a gente bate, tá? Agora entendi.

**Marcelo Rodrigues (Marcelinho):** E assim, eles já até criaram o evento, tá?

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** Já existe um evento que é status contract, status update, se eu não me engano, que ele caminha para não ter que criar um cáfica para cada item desse, um tópico para não criar é um tópico cáfica único que vai ditar o que que tá rolando no workflow lá dentro.

  
  

### 00:31:59

  

**Marcelo Rodrigues (Marcelinho):** é um único tópico cfka que aí a gente escuta e vai fazendo isso daí.

**Renan Santos:** Boa

**Marcelo Rodrigues (Marcelinho):** Então o complit vai ser bem mais tranquilo porque você vai falar: "Ah, é tapa tal". Então o stack que eu tenho que completar é o generation, é o signature, é tudo o mesmo ponto. Você só faz um deparazinho, mas é o mesmo código

**Renan Santos:** boa. E última dúvida, só pra gente não perder esses 15 minutos para para ir pro Bard,

**Marcelo Rodrigues (Marcelinho):** chamando.

**Renan Santos:** tá? Eh, qual que é a nossa dependência dessa mudança de nome agora? Tipo, a gente precisa mudar esse nome agora, sei lá, paraa vistoria já ou a gente consegue conviver com isso mais tempo? Porque eu tô pensando na no no que o Aurélio falou ali, tipo, talvez seria o ideal primeiro fechar essa questão do contract, eh, resolver tudo isso aqui para da gente mudar todos os steps de uma vez só mesmo, sabe? Para não precisar mudar, tipo, agora só até contrato, daí ajusta contrato, depois muda de novo, sabe?

**Marcelo Rodrigues (Marcelinho):** É o o que dá para fazer. É o que dá para fazer é o contrário.

  
  

### 00:32:49

  

**Marcelo Rodrigues (Marcelinho):** A gente mudar só esse formalization análises aí, ó. Esse aí, ó. Isso.

**Renan Santos:** Só para só para resolver o problema atual.

**Marcelo Rodrigues (Marcelinho):** Isso. Uhum.

**Renan Santos:** Bom, é bom.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Impacto impacto é menor,

**Marcelo Rodrigues (Marcelinho):** é basicamente tudo. A gente pode fazer tudo para trás e deixar BSP como TRX como tá.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Só do fato de renomear acho que já resolve.

**Renan Santos:** Boa. Beleza,

**Marcelo Rodrigues (Marcelinho):** Mas mas de imediato a gente pode priorizar essa,

**Renan Santos:** então.

**Marcelo Rodrigues (Marcelinho):** por exemplo. Uhum.

**Renan Santos:** Tá. Beleza, depois a

**Marcelo Rodrigues (Marcelinho):** Que essa daí provavelmente ninguém tá escutando porque essa é muito interna,

**Renan Santos:** gente

**Marcelo Rodrigues (Marcelinho):** né? Não faz sentido o time lá tá CRM não vai escutar isso aí para reagir. Ele nem pode falar pro cliente disso daí.

**Renan Santos:** não se RM é pouco provável, der mais leira mesmo para dados analíticos ali que talvez vai

  
  

### 00:33:29

  

**Marcelo Rodrigues (Marcelinho):** Isso da zonz.

**Renan Santos:** ter.

**Marcelo Rodrigues (Marcelinho):** É, vai impactar só o Zé lá. Ele falou: "Zé, ó, põe um hora aí, já era."

**Renan Santos:** Boa. Vamos então pro board aqui de usern, só pra gente aproveitar o tempo. São um pouco que não tá por aí, né? Tá, por

**Thiago Kido:** Você vocês querem que eu dou um um pouco do contexto

**Renan Santos:** favor.

**Thiago Kido:** histórico aqui só para antes da gente falar dessas quebras, dessas tarefas aí vale a pena,

**Renan Santos:** Acho legal, cara.

**Thiago Kido:** tá? Eh, essa essa entrega de vistoria, ela tava quebrada em três grandes partes, tá? A primeira parte era o componente em si, que era a parte de capturar as imagens, o cliente que ia ter a experiência da Autovist ali no iframe da componente de vistoria. A segunda parte era a consulta dentro do do backoffice. E a terceira parte era o a parte de decisões assistidas, que éonde aquela etapa de aprovar a vistoria, penciar e rejeitar, tá? até quinta-feira. Até quinta-feira ali, mais ou menos no final da tarde, a gente tava com dois blocos.

  
  

### 00:34:41

  

**Thiago Kido:** Então, um bloque era o iframe, que o fronte da autovist não tava permitindo a gente colocar a experiência deles no nosso componente ali. E o segundo bloque era uma questão do laudo, do para consultar a vistoria dentro ali do backoffice. Então o que eles passaram na documentação paraa gente para consultar o laudo era de que a gente precisava pegar um token e passar esse cara como um parâmetro na URL e aí conseguir acessar. Só que essa essa autenticação pro pra gente, né, do lado deles, ela tava bloqueada, então a gente tava com esses dois caras que eles precisavam atuar. Eh, em tese, o do iframe tá resolvido, o do token também, só que o que aconteceu foi que eles liberaram essa autenticação para para conseguir pegar o laudo, mas eles bloquearam o outro formato de autenticação que era por pro usuário e senha que a gente usa em inspection. Então, a gente tá com esse outro ponto ali que o o Lucas tá em contato com eles para eles conseguirem ajustar. E também a gente precisa ver como que eles vão retornar esse link, porque para resolver o iframe, o que que eles fizeram? Eles criaram um outro outro tipo de URL que a gente vai precisar consumir. Então a gente só precisa ver como que eles vão retornar isso pra gente ou se a gente vai ter que alterar do nosso lado, tá?

  
  

### 00:36:21

  

**Thiago Kido:** Eh, bom, esse é um resumo bem bem rapidão assim. Eh, agora falando do board, aquela tarefa que tá comigo. Então, como eles liberaram na na sexta-feira, eu voltei com a com a tarefa ali do iframe e aí eu já tô, como é a última tarefa do componente, eh eu tô aproveitando para testar o componente inteiro local, para ver se tá seguindo tudo certinho aqui.

**Renan Santos:** Boa. Então, só para entender aquele problema da da do iframe resolveu, você já tá conseguindo fazer experiência com o iframe esteja ali.

**Gustavo Bertolino:** Ча.

**Thiago Kido:** Sim, sim. A, o único ponto é que eu tô tendo que criar as vistorias na mão e porque como eles alteraram, eles bloquearam uma autenticação que tava até lá, não tá criando em stage. Então tô criando na mão e vendo como fazer o fluxo certinho ali, mas já tá abrindo na no testing

**Renan Santos:** Да.

**Thiago Kido:** stage.

**Aurelio Saraiva:** Qual que é a expectativa deles de ele resolver a auticação?

**Thiago Kido:** Cara, acho que o Lucas mandou para eles agora de manhã, assim,

**Aurelio Saraiva:** Ah,

**Thiago Kido:** posso perguntar para ele,

**Aurelio Saraiva:** tá.

  
  

### 00:37:32

  

**Aurelio Saraiva:** Não,

**Thiago Kido:** mas não

**Renan Santos:** Essa autenticação eles mudaram stage, né? Você comentou ali no Ah,

**Thiago Kido:** é, foi só em stage,

**Renan Santos:** tá. Não, só para saber porque a gente usa a para distoria na esa,

**Thiago Kido:** tá?

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que a vistoria da atual é só por link,

**Renan Santos:** Gustavo.

**Marcelo Rodrigues (Marcelinho):** não é? Ela não muda. A gente não tem bed.

**Gustavo Bertolino:** É lá por link

**Renan Santos:** Mas acho que não autentica não autenticação pro front que comentou,

**Ronaldo Dias:** Eh

**Gustavo Bertolino:** e

**Renan Santos:** né? Autenticação paraa PI lá,

**Thiago Kido:** É,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Thiago Kido:** é para criar Ne.

**Marcelo Rodrigues (Marcelinho):** para criar o Ah, entendi.

**Gustavo Bertolino:** boa. Bom dia, pessoal. Eh, bom, essa encode review Spike, o estudo que eu fiz, eu até publiquei lá no canal de Prodtec aqui de components. Eh, aí se vocês puderem dar uma olhada, eu pretendo apresentar o que eu mapei lá no no refim de hoje, mas é basicamente para detalhar as integrações que a gente precisa ter, eh, na verdade, mostrar o mapeamento que eu fiz, né, de integrações para essa parte de decisão assistida.

  
  

### 00:38:33

  

**Gustavo Bertolino:** que que vem a ser decisão assistida? Nada mais é do que a tarefa de análise do analista dessa vistoria que já foi realizada pela lá na eh na Autovist. Então, lá no backoffice, no portal de operações, vai ter uma tela, primeiro, uma listagem de atividades, né? já existe isso implementado e depois o um analista qualquer vai pegar essa atividade, vai atribuir para ele e aí vai cair nessa tela eh para a fazer a aprovação, reprovação ou pienciamento da da vistoria. E aí isso também já tem os botões e já tem as coisas meio que prontas, só precisa encaixá-las nessa tela nova aí. Então, eh, uma vez que ele faz essa atuação, ele ele tem as essas essa análise persistida na Lap lá no subrecurso de análises e também tem um subrecurso notes, que aí também nessa nessa parte vai ter vai ter persistido esse essas informações. Aí, esse mapeamento inclui justamente só pra gente ter a mesma visão sobre quais integrações vão ter, pra gente saber, ah, em que momento que vai atualizar ou que vai eh vai repercutir ali o step de backoffice, por exemplo, eh o subrecurso de análise com os motivos eh vão estar persistidos ali.

  
  

### 00:39:57

  

**Gustavo Bertolino:** E aí, como que isso vai ser lido pela BU para ela conseguir dar andamento ali na nova hub, por exemplo? Então, coisas desse tipo, tá? E aí a outra tarefa que tá ali em desenvolvimento é justamente o adiantamento dessa casca que eu falei para vocês agora, tipo fazer essas telas que o design já alinhou ali, já atualizou inclusive a como que vai ser a as três telas ali, né? Aprovar, reprovar, opiniciar. E como já tem bastante coisa pronta, eu tô adiantando essa parte de pelo menos ter as telas ali dessa desse dessa atividade de vistoria para para já ter um pelo menos o front preparado ali enquanto a gente bate o martelo nas integrações ali de step, coisas da LAP do e e detalhes assim.

**Mateus Alcova:** Eh, no lado de front end, você tá falando com o pessoal lá ou

**Gustavo Bertolino:** Falei com o Kauan agora às 10 e aí a gente pegou algumas, ele me deu algumas,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** alguns detalhes, alguns alinhamentos ali. Então tô conversando com o pessoal de backoffice também, tá?

**Mateus Alcova:** boa. Importante, cara, porque tem muita coisa reutilizável ali, eu acho.

  
  

### 00:41:01

  

**Gustavo Bertolino:** Inclusive tem arquivos de skills e

**Mateus Alcova:** Aquela tela ali em si, né? Boa. Manda

**Ronaldo Dias:** He.

**Mateus Alcova:** bem.

**Gustavo Bertolino:** MDS ali no na pasta docs de backoffice que já orienta do dev a usar esses componentes inutilizáveis. Então esse componente aí, por exemplo, eu não precisei criar botão nenhum,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** não precisei criar nenhum modal, porque isso tá meio que servido via strategy. Então pra vistoria eu crio um um strategy que vai pegar esses botões e vai montar eles dinamicamente, entendeu?

**Mateus Alcova:** cara. M.

**Aurelio Saraiva:** Oh. notas também é um componente reutilizadas, né? Sim,

**Gustavo Bertolino:** Sim,

**Aurelio Saraiva:** né? Porque eh notas deveria estar salvando na na lap, né?

**Gustavo Bertolino:** isso. Já

**Aurelio Saraiva:** Eh, isso deveria ser um tipo específico lá, né?

**Gustavo Bertolino:** salvo.

**Aurelio Saraiva:** Porque e o importante para só para levar em consideração aqui, né? Que não pode listar todas as notas, né? Eu deveria salvar as notas com tipo específico lá, né?

  
  

### 00:41:54

  

**Aurelio Saraiva:** E filtrar somente as que diz respeito a esse tipo aqui,

**Gustavo Bertolino:** Vistoria.

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** É, o que a gente vai fazer também é que nesse modal a gente já tem a persistência, a gente já tem, né, a persistência lá em análises, a gente tá pux, o Kauan também sugeriu da como a gente vai precisar persistir essa nota que é salva, que é colocada no modal, a gente vai persistir precisar persistir em notas. Então a gente tá vendo de nesse modal já chamar análises e também chamar o notes

**Renan Santos:** Да.

**Gustavo Bertolino:** também,

**Aurelio Saraiva:** Tá? Não é porque é porque são são dois momentos diferentes aqui,

**Gustavo Bertolino:** mas

**Aurelio Saraiva:** tá? Notes, né? O notes é na parte de trás ali, tá? naquela lateral e isso salva somente na no notes da eh da lapis,

**Gustavo Bertolino:** sim,

**Aurelio Saraiva:** ou seja,

**Gustavo Bertolino:** só sim,

**Aurelio Saraiva:** eu posso colocar nos comentários ali, o quanto quiser,

**Gustavo Bertolino:** mas por exemplo,

**Aurelio Saraiva:** tá?

**Gustavo Bertolino:** o que foi decidido aqui por por design e produto é que essa nota colocada no modal Aí ela gere uma nota lá em nesse nesse dív da esquerda da direita aí depois.

  
  

### 00:42:51

  

**Gustavo Bertolino:** Então eu vou chamar eu já chamo análises nesse modal. Aí a ideia que o Kauan até sugeriu foi nesse momento o modal também chamar notes para

**Renan Santos:** Угу.

**Gustavo Bertolino:** salvar essa nota também lá em notes, entendeu? Porque não é salvo eh em análise essa nota aí.

**Aurelio Saraiva:** Tá? Eh, é porque aí a gente tem que tomar cuidado com algumas coisas, tá? Porque existe notas que são privadas e notas que são públicas.

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** Porque é o que tá na lateral ali é público, o que tá dentro do modalzinho é privado,

**Gustavo Bertolino:** Ah, tá,

**Aurelio Saraiva:** tá? Ou seja, né? Eu posso colocar ali, ó,

**Gustavo Bertolino:** entendi.

**Aurelio Saraiva:** o cliente foi recusado por fraude e isso é somente uma informação do time de de formalização. Não é uma informação que eu posso exibir pro comercial, sabe por quê? Porque senão eles passam essa informação sem querer às vezes e informam o cliente com informação que não pode.

**Gustavo Bertolino:** Boa.

**Aurelio Saraiva:** Então por isso que eh são dois momentos, tá? E tanto que essas essa nota do modal aqui, né, ela é salva na análise, né, lá em observation.

  
  

### 00:43:47

  

**Gustavo Bertolino:** É verdade. É, eu falei que não salva,

**Aurelio Saraiva:** Isso,

**Gustavo Bertolino:** mas salva assim dentro de análise também é salva esse esse esse esses itens de de esse texto de notas aí,

**Aurelio Saraiva:** isso,

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** Aí o controle de acesso fica só em análises,

**Aurelio Saraiva:** esse aí salva de você, né?

**Ronaldo Dias:** porque na no notas a gente vai ter um acesso mais livre, né? Qualquer um pode ver em teoria,

**Gustavo Bertolino:** Boa,

**Ronaldo Dias:** né?

**Gustavo Bertolino:** boa. É,

**Ronaldo Dias:** Por isso que não deveria estar replicado

**Gustavo Bertolino:** vou,

**Aurelio Saraiva:** Sim.

**Ronaldo Dias:** lá.

**Gustavo Bertolino:** então vou dar esse contexto lá pro pessoal de user a a Érica de design e o Lucas de produto, porque eles falaram: "Ó, para toda a nota que for colocada aí no modal, eu vou precisar que ela seja espelhada lá no nesse nesse div de notas

**Ronaldo Dias:** Eh, nesse caso tem seis com segurança.

**Aurelio Saraiva:** Isso é,

**Gustavo Bertolino:** aí.

**Aurelio Saraiva:** eu tinha eh eu tinha eu tinha comentado da gente eh em alguma, algumas vezes que a gente tem que separar, né, o que é privado, o que é público, né, e não só isso, né, deixar claro na interface,

  
  

### 00:44:31

  

**Gustavo Bertolino:** Boa.

**Aurelio Saraiva:** né, que eu tô escrevendo uma nota privada e que eu tô escrevendo uma nota pública, né, para não gerar confusão ali, né,

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** do que que eu posso mostrar pro comercial e o que que eu tô colocando como uma observação do time interno,

**Renan Santos:** É, eu ia comentar isso de mudar o nome aqui,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** então,

**Aurelio Saraiva:** né?

**Renan Santos:** cara, porque dá a entender que quando você fala adicionar uma nota,

**Gustavo Bertolino:** É,

**Renan Santos:** dá para entender que é uma nota aqui do lado. Então o própria for adicionar pode

**Gustavo Bertolino:** é, é. E e lá no Figma já tá representado dessa forma, tá? Tipo, uma vez que ele adicionou essa nota e deu o reprovar aí confirmando,

**Renan Santos:** confundir.

**Gustavo Bertolino:** né,

**Aurelio Saraiva:** Угуm.

**Gustavo Bertolino:** o que ele fez modal, a próxima tela mostra justamente essa mesma esse mesmo texto que ele colocou lá no nesse divid de notas. Então realmente precisa, eu vou vou realinhar isso com eles, então

**Renan Santos:** Pô, comenta com a Érica ali só.

**Gustavo Bertolino:** tá.

**Renan Santos:** Cara, o usern é a gente aqui agora, tá?

  
  

### 00:45:16

  

**Renan Santos:** Não sei, acho que o Gustavo não tava aqui. Não sei se o pessoal avisou lá também

**Gustavo Bertolino:** É, avisou assim, avisou.

**Renan Santos:** para Sim,

**Gustavo Bertolino:** É que assim aí como eles estão tocando isso,

**Ronaldo Dias:** Так.

**Gustavo Bertolino:** eu tenho que deixar ele,

**Aurelio Saraiva:** Угуm.

**Gustavo Bertolino:** como eles estão atuando nisso,

**Renan Santos:** sim.

**Gustavo Bertolino:** né? Entendo que tem que deixar eles cientes

**Renan Santos:** Eh, acho que vale vale um alinhamento mesmo, tá?

**Gustavo Bertolino:** lá.

**Renan Santos:** com a Érica daí sobre o que o Aurélio falou, talvez para questão da interface aqui ficar mais claro. Eh, eu só tenho uma dúvida, Aurélio, tipo, você falou análises e notes, né? São dois duas estruturas dentro da da application que a gente retorna, né? Da mesma estrutura.

**Aurelio Saraiva:** Угу.

**Renan Santos:** Eh, quando você fala que um é privado, outro é público, teoricamente quem bater na LAP pega todos os dados. O ALAP consegue retornar o conteúdo de acordo com um token que a pessoa tá trazendo

**Aurelio Saraiva:** Ah, não,

**Renan Santos:** ali hoje.

**Aurelio Saraiva:** não, não consegue, tá?

  
  

### 00:45:57

  

**Aurelio Saraiva:** Hoje a gente tá tá aberto, tá? Então, qualquer qualquer toque de consultor conseguiria acessar,

**Renan Santos:** Então é

**Aurelio Saraiva:** tá? Mas é algo é uma é uma deficiência que a gente vai ter que resolver ali na análise,

**Renan Santos:** pronto.

**Aurelio Saraiva:** né, para restringir a análise ali só para eh para um time específico, tá? Tem que gercer permissionamento ali, tá? Mas tá aberto esse esse problema ainda.

**Renan Santos:** Pronto. A a gente resolve a interface pelo menos,

**Aurelio Saraiva:** Tá

**Renan Santos:** né? Tipo, não vai ficar público na interface para quem não for bater na PI direto, mas se alguém bater na PI consegue pegar os

**Ronaldo Dias:** Por enquanto a gente ainda não resolveu,

**Aurelio Saraiva:** isso eu conseguiria ainda,

**Marcelo Rodrigues (Marcelinho):** Não, o cliente

**Ronaldo Dias:** tá?

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** CJS vai resolver isso depois de carterização.

**Renan Santos:** dados.

**Aurelio Saraiva:** É, é que eu acho que o mais importante da interface é que gera retrabalho, sabe? O end point a gente vai lá e bloqueia, né? E todo mundo funciona. Agora, se eu se eu bloquear o end point e a interface tiver trabalhando já diferente, eu quebro a interface, né?

  
  

### 00:46:39

  

**Renan Santos:** Tá.

**Gustavo Bertolino:** E uma dúvida,

**Aurelio Saraiva:** Tá?

**Gustavo Bertolino:** toda nota, toda, todo motivo, texto aí que é colocado no modal, não é para aparecer na em notas?

**Aurelio Saraiva:** Não, não é assim, tudo que é colocado no modal é para é é privado, tá? Aí assim, se a pessoa considera que a informalização,

**Gustavo Bertolino:** Entendi.

**Aurelio Saraiva:** se ela considerar que aquela informação é útil e ela pode ser público, ela replica pro para notes,

**Gustavo Bertolino:** Então,

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** mas aí ela tem que ir notes e colocar essa informação, certo?

**Aurelio Saraiva:** Isso,

**Gustavo Bertolino:** É separado do modal.

**Aurelio Saraiva:** isso, isso. Não,

**Gustavo Bertolino:** Beleza?

**Aurelio Saraiva:** não de forma automática, tá? Outra coisa rapidinho aqui é que esse reprovar ele esse o modal modal veio da onde aí, né? De qual botão?

**Gustavo Bertolino:** do botão da tela anterior aí, se quem tá compartilhando aí,

**Aurelio Saraiva:** É.

**Gustavo Bertolino:** é da tela anterior que tem os botões ali logo no rodapé, tá? Pode mais para cima aí, ó. Então, esses esses três botões abaixo aí no rodapé, eles vão chamar o modal.

  
  

### 00:47:39

  

**Aurelio Saraiva:** Ah, tá, entendi. É porque é porque quando apareceu o modal lá, apareceu lá, por exemplo, reprovar, né? Mas aí lá embaixo o botão foi mudado para concluir tarefa, né?

**Gustavo Bertolino:** Tá,

**Aurelio Saraiva:** Apareceu um botão. Quer ver se você olha lá na

**Gustavo Bertolino:** aquele botão aquele botão não deveria aparecer porque não vai ter mais essa essa ação de

**Aurelio Saraiva:** interface?

**Gustavo Bertolino:** concluir tarefa. O pessoal entendeu que era meio redundante,

**Aurelio Saraiva:** Ah, tá. Então é só só um risc ali,

**Gustavo Bertolino:** tá?

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** É isso

**Aurelio Saraiva:** Pô, não,

**Gustavo Bertolino:** daí.

**Aurelio Saraiva:** porque quando a gente faz o reprovar e o aprovar, ele já vai automaticamente finalizar, né? Não

**Gustavo Bertolino:** Isso aí.

**Aurelio Saraiva:** tem,

**Renato Filippelli:** Mas aí como que fica adicionar notas nesse fluxo?

**Aurelio Saraiva:** tá? Eu posso adicionar notas depois ainda,

**Renato Filippelli:** Porque Mas aí eu vou ter que entrar na análise de novo porque se vai fechar ou

**Aurelio Saraiva:** não tem problema.

  
  

### 00:48:16

  

**Gustavo Bertolino:** Depois

**Renato Filippelli:** não.

**Aurelio Saraiva:** по

**Renato Filippelli:** Entendi que não vai ter nenhuma ação na na

**Ronaldo Dias:** Não, não, ele ele conclui a tarefa,

**Renato Filippelli:** principal.

**Ronaldo Dias:** mas ele continua, o o notas continua disponível para ele poder interagir.

**Gustavo Bertolino:** vamos

**Renato Filippelli:** Aí ele fica nessa tela ainda depois sair do modal.

**Gustavo Bertolino:** lá.

**Ronaldo Dias:** É.

**Aurelio Saraiva:** antes, não sei. Aí a gente tem que ver só fácil,

**Gustavo Bertolino:** É, entendi que são coisas totalmente separadas,

**Renato Filippelli:** Boa.

**Gustavo Bertolino:** né?

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** Tipo, são recursos totalmente separados, tanto no back como no front, né? Então acho que é meio que o cara fica livre ali para fazer antes ou depois.

**Aurelio Saraiva:** Tá. Não, beleza. Eu acho que é só mais esse ponto só para alinha, tá? E aí

**Gustavo Bertolino:** Boa. Não, muito bom. Aureli não tinha essa visão, tá?

**Aurelio Saraiva:** é

**Gustavo Bertolino:** Obrigado pelo contexto.

**Ronaldo Dias:** Boa,

**Gustavo Bertolino:** Eu vou repassar pra Érica lá e a gente eu trago

  
  

### 00:48:58

  

**Ronaldo Dias:** galera.

**Gustavo Bertolino:** novidades.

**Aurelio Saraiva:** a a lista desses motivos, tá? Deveria ser comportizada também, tá? Então, só para comentar.

**Gustavo Bertolino:** Ah, é isso.

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** Eu pretendo até tirar dúvida hoje no refim de onde vai vir, qual que onde que vai ser onde que vai morar esses motivos, né?

**Aurelio Saraiva:** Então é,

**Renan Santos:** Você

**Aurelio Saraiva:** esse daí é o que fica salvo na LAP,

**Gustavo Bertolino:** Se

**Aurelio Saraiva:** é o que a gente tava discutindo no magisto anterior ali, né?

**Renan Santos:** não tem ainda sua

**Aurelio Saraiva:** Eh,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** é, não tenho

**Renan Santos:** estrutura.

**Ronaldo Dias:** a gente foi um foi pedido até talvez para uma possível priorização aqui com o Renato que voltou

**Gustavo Bertolino:** não tem.

**Aurelio Saraiva:** M.

**Ronaldo Dias:** agora

**Gustavo Bertolino:** É porque eu e o Can conversando hoje, ele ele falou: "Ó, o ideal é que isso fique no backend num contexto de plataforma,

**Ronaldo Dias:** do

**Gustavo Bertolino:** né, na Lap coisa do tipo." Aí eu falei, ó, o time de orquestração vai vai fornecer isso para que o front possa mostrar isso na hora que essa esse modal for acionado.

  
  

### 00:49:49

  

**Ronaldo Dias:** Eh, galerinha, só um pedido rápido aqui para eu poder fugir paraa outra Eh, como a gente vai ter mais squads trabalhando em decisões assistidas e vai ser o primeiro contato, se vocês puderem registrar o máximo possível, eu sei que vocês criaram um spike aí ou eventualmente até gravar algumas callas que vocês fizeram, facilita o trabalho para quem vem depois, tá? Que aí o pessoal já tem documentação para para consumir, pensando principalmente em trust aqui que vai ter atividade ali no backoffice também, tá?

**Gustavo Bertolino:** Угу.

**Ronaldo Dias:** Acho que o que a gente desbravar aqui pode facilitar a jornada deles depois,

**Renan Santos:** Boa.

**Ronaldo Dias:** belê?

**Renan Santos:** Até complementando a experiência dos outros componentes, vai ser muito provavelmente bem parecida com essa aqui, tá? Vai ter a questão dos botões de pendência, rejeitar, provar. O que deve mudar talvez esse miolo aqui que vão ser informações diferentes, né? São eh componentes que tratam de dados diferentes. Mas a questão de notas, essa questão que o Aurélio falou de ser nota é mais público, é mais privado, isso tudo vale pros demais também, né? Então eles conseguem reaproveitar muito no que vocês construírem aqui, viu? Eh, acho que fechamos aqui. Eh, passou bastante tempo, a gente conseguiu passar pros dois times.

  
  

### 00:51:01

  

**Renan Santos:** Eu ia comentar, você falou refim hoje, Gustavo, que vocês vão fazer, que hora que é esse refim normalmente aí?

**Gustavo Bertolino:** Pretendo fazer no mesmo horário que vocês colocaram aí de segunda.

**Renan Santos:** Ah, boa. Então, é isso que eu ia perguntar, você queria usar o nosso ali,

**Gustavo Bertolino:** M.

**Renan Santos:** tá? Porque a gente pode aproveitar o o horário do refim também. Eh, a gente tem aqui, acho que temas novos, como eu mostrei ali, seria só a lista de pendências lá que o Renato vai, acho que ficou ficou combinado, né, Renato? Puxa ali, então aquela aquela spike, eu falei que já tava, cara, mas spike, aquela que eu mostrei tava com o Marcelinho, não sei se você viu, criei uma nova ali que tá sem nome no mesmo épico, tá? Aquela do Marcelinho, na verdade, é de um outro épico IC porque eu não lembro se eu criei ainda, tá? Que daí já é dos refluxos mesmo. Depois eu ajusto aqui, Marco. Aí fica essa específica pra lista de pendências ali, tá? Eh,

**Gustavo Bertolino:** É.

**Renan Santos:** só que acho que a gente não vai conseguir trazer no refim ainda porque o Renato vai puxar, pegar contexto.

  
  

### 00:51:46

  

**Renan Santos:** Acho que não sei se até o refim vai ter algo pronto. Então a gente pode falar desse dessa parte de vistoria, tá? É legal que o time começa a pegar contexto aqui já também desse tema.

**Gustavo Bertolino:** É dúvida rápida. Por enquanto a gente não vai ter refluxo, né, nessa.

**Renan Santos:** Isso fluxo a

**Gustavo Bertolino:** Tá.

**Marcelo Rodrigues (Marcelinho):** Isso continua descartando.

**Renan Santos:** gente

**Gustavo Bertolino:** E outra dúvida, o penciar não tem no backend aind na lap, né? É uma coisa também que

**Renan Santos:** tendenciar no no na lap.

**Gustavo Bertolino:** eu

**Renan Santos:** É, não tem,

**Aurelio Saraiva:** Não tem,

**Renan Santos:** tá?

**Aurelio Saraiva:** não

**Renan Santos:** É questão de status que

**Marcelo Rodrigues (Marcelinho):** Não, a a ideia é não ter mesmo assim assim o step não,

**Aurelio Saraiva:** tem.

**Gustavo Bertolino:** ué porque não a gente precisa deor não step,

**Renan Santos:** vocês

**Marcelo Rodrigues (Marcelinho):** o step não é só em análise, viu?

**Gustavo Bertolino:** mas a o dentro do subcurso análises não tem o a ação de de pendar,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** só prove rejected,

**Renan Santos:** ele ele tem que ser criado.

  
  

### 00:52:33

  

**Renan Santos:** Vocês vão ter essa dependência ali da lista de motivos daí,

**Gustavo Bertolino:** tá?

**Renan Santos:** tá? Mas não é não faz parte,

**Marcelo Rodrigues (Marcelinho):** Кри

**Renan Santos:** até tava falando mais cedo que você não tava aqui, né? Tipo, a gente não faz parte do escopo da entrega obrigatoriamente, tá? A gente pode entregar sem a lista de pendências, porque a gente não vai ter refluxo ainda. E a lista de pendências, ela é mais importante pra parte de refluxo. Eh, se a gente conseguir ter a lista pronta e o componente já entregar com a lista, melhor. A gente adiantou uma entrega, mas ela vai seguir sem refluxo de qualquer forma, vai continuar descartando, tá? Então não precisa correr para tentar entregar se a se a gente tiver outras coisas para priorizar, tá? Então deixa acho que deixa essa questão da lista dependentes da ação de perenciar mais pro final da entrega ali também.

**Gustavo Bertolino:** Então eu mostraria o pendenciar, mas ele seria ele teria a mesma ação de um

**Renan Santos:** É, você pode nem mostrar, cara,

**Gustavo Bertolino:** rejeitar.

**Renan Santos:** que se a gente não tiver lista, não tem porque ter ação de pendência. Sem a lista, ela não ela não é que ela é inútil, tá?

  
  

### 00:53:24

  

**Renan Santos:** Mas não vale a pena ter ela ali. Então, acho que deixaria até o botão, o botão de perenciar, o modal que abre com a pendência ali, tá? E e aí eu tô falando diferenciar, mas eu tô com receio aqui. Eh, senhoré, você tem o contexto, porque os outros Ah, não, o aprovar só tem o o só tem a nota,

**Gustavo Bertolino:** Não tem notas. O o reprovar que tem motivos e notas.

**Renan Santos:** mas o reprovar também tem motivo, cara.

**Gustavo Bertolino:** Isso é reprovar e

**Renan Santos:** Eu posso reprovar? Eh,

**Gustavo Bertolino:** tendenciar.

**Renan Santos:** eu posso reprovar sem motivo. Será? Hoje a gente acho que não tem como, né? é obrigatório selecionar o

**Gustavo Bertolino:** É pelí. Eu já não sei, mas o o que foi alinhado com o

**Aurelio Saraiva:** Eh, sim,

**Renan Santos:** motivo.

**Aurelio Saraiva:** tem que ter que ter um motivo ali, tá? Tanto para reprovar e regitar. E aí que tá, por isso que essa lista de dados ali da Lap, né, ela é importante porque ela vai ter os motivos tanto de reprovar o todo, né?

  
  

### 00:54:08

  

**Aurelio Saraiva:** Então tem que ter a classificação correta do que que vai carregar, né?

**Renan Santos:** Tá? Então o meu discurso muda aqui, tá? A gente precisa ter a lista pronta de qualquer forma, mesmo que não bate pendência, tá? Eles precisam, você vai precisar da lista paraa parte de rejeição, pelo menos aqui. E é mais um ponto que a gente

**Aurelio Saraiva:** Ah, não, não, não. Sim, sim. Precisa para parte de rejeição,

**Renan Santos:** não

**Aurelio Saraiva:** mas o que eu digo é que eu não preciso da lista pronta para finalizar o end point e uma piada para fazer ele funcionar, sabe?

**Renan Santos:** Isso, isso. Sim, sim,

**Aurelio Saraiva:** Isso, tipo, o time consegue fazer o end point tranquilamente e integrar,

**Renan Santos:** sim.

**Aurelio Saraiva:** integrar na interface, cadastrar qualquer coisa em stage e testar se tá funcionando, sabe? Eh, eu vou precisar dos motivos depois para colocar em propção e definir os fluxos no orquestrador.

**Renan Santos:** Pô, mas a é comentei, a estrutura de lista de motivos a gente tem que ter, tem que ter a base, tem que ter o recurso ali para eles poderem consultar.

  
  

### 00:54:53

  

**Aurelio Saraiva:** Ja.

**Renan Santos:** Eh, uma coisa que a gente não entrou no detalhe lá e eu não tenho certeza aqui, Marcelinho, eh, Aurélio também sobre a lista, a gente não segmentou por o que que é pendência e o que que é rejeição. A gente não falou sobre isso, tá? Eh, talvez tenha que ter também lá, Renato, para poder diferenciar lá. Isso não tá no exemplo do confluence lá, tá?

**Marcelo Rodrigues (Marcelinho):** É, é um bom ponto. Inclusive,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** tá estranha essa tela, né? Tá escrito reprovar o botão. Não é reprovar, éciar,

**Renan Santos:** não,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** não, esse esse esse é reprovar mesmo,

**Marcelo Rodrigues (Marcelinho):** Eu acho que mais Ah,

**Gustavo Bertolino:** Não, não. lugar

**Renan Santos:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** é reprovar. Ah, tá. Desculpa.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** É a tela de reprovação.

**Renan Santos:** tem o é o penciar tá embaixo aqui,

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

  
  

### 00:55:23

  

**Gustavo Bertolino:** mesmo.

**Renan Santos:** ó.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Então, tá certo.

**Renan Santos:** Eles são iguais, mudam o penciar.

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renan Santos:** Mas o ponto é que a gente comentou muito sobre lista de refluxos, mas a gente não falou sobre lista de recusa,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** motivo de recusa, tá? E tem mais

**Gustavo Bertolino:** E sobre o E sobre o penciar, ficou entendido que teria o modal penciar e o botão.

**Renan Santos:** o

**Gustavo Bertolino:** Só que a BU e o orquestrador não reagiriam por hora fazendo o refluxo, só faria o fall.

**Renan Santos:** é o o BS vai fazer o que ele tem que fazer, ele vai concluir a tarefa dele. O orquestrador vai decidir o que que ele faz com essa tarefa. Então hoje o orquestrador decidiria se for pendência ou rejeit por rejeição. Ele vai rejeitar, descartar a proposta e vai pro pro fall. Depois que a gente tiver refluxo, não muda nada aqui. O orquestrador toma uma decisão diferente com base no que for eh acionado aqui,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** tá?

  
  

### 00:56:16

  

**Marcelo Rodrigues (Marcelinho):** precisa de um step novo, realmente, um status novo de step e precisa alterar o orquestrador para ele considerar esse dependenciar, né? Além do análisis ter essa coisa

**Gustavo Bertolino:** É, eu tô, eu quis dizer que,

**Marcelo Rodrigues (Marcelinho):** dependenciar.

**Gustavo Bertolino:** tipo, pro para design produto, eles entenderam, ó, já faz a tela, já faz o que o Bend precisa, o só que o o único ponto é que a BU por enquanto não vai fazer nada com isso.

**Marcelo Rodrigues (Marcelinho):** Então vai, vai descartar o lead ainda.

**Gustavo Bertolino:** Isso,

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Gustavo Bertolino:** por isso que por isso eu tô dizendo,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** ah,

**Marcelo Rodrigues (Marcelinho):** isso,

**Gustavo Bertolino:** então já seria interessante implementar isso, entendeu? Pendiciar láp e o penci e já deixar pronto o penciar aí do modal e

**Renan Santos:** Pode Tá.

**Marcelo Rodrigues (Marcelinho):** sim.

**Gustavo Bertolino:** botão.

**Renan Santos:** Sim, isso pode. Acho que o que o Marcelino comentou é que a gente não tem um estato, a, qual que é o ponto, tá? Quando for ter refluxo, a gente vai ter um status diferente para indicar refluxo.

  
  

### 00:57:04

  

**Renan Santos:** Isso tá na spike que o Marcelinho tá puxando lá. Como é que a gente vai lidar com essa questão? Esse status não tem ainda aí. Se for ter agora, Marcelinho, aí acho que já pode combinar ali com eles depois para ver o que que eles marcam. Mas eu acho que não é, é que a Láp marca automático, né? Pelo que eu lembro lá, eles atualizam aqui, a própria LAP reage ao que foi atualizado para atualizar stepday, né? Uma coisa assim,

**Marcelo Rodrigues (Marcelinho):** Sim, mas aí assim, qual que é o como é que funciona?

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** é o mesmo nome. Se você deu um status, eh, por exemplo, completed, isso daí vai ser propagado para pro step da LAP.

**Renan Santos:** Ah, então já tem que ajustar agora, cara, porque o status,

**Marcelo Rodrigues (Marcelinho):** Já tem que ajustar.

**Renan Santos:** o status dele é pending quando eles forem pendenciar. E o nosso pending é tipo em andamento, né? diferente no conceito ali.

**Marcelo Rodrigues (Marcelinho):** Exatamente. É, é tornar pendente. Só que aí eu não posso falar que ah,

  
  

### 00:57:43

  

**Renan Santos:** Вот.

**Marcelo Rodrigues (Marcelinho):** esse cara é pendente porque sen não dá a entender que o becof pendente vai ficar um loop infinito. É pendenciar, não é que tá pendente aí o status pendente, aí quem vai cuidar é o orquestrador. Você pendou esse, ele vai lá no relativo a ele e coloca

**Gustavo Bertolino:** É que aí um outro ponto também,

**Marcelo Rodrigues (Marcelinho):** pendo.

**Gustavo Bertolino:** o que a gente tá prevendo nesse modal aqui, uma vez que ele pendar, ele vai atualizar o sobrecurso análise da LAP, ele não vai fazer nada com step,

**Renan Santos:** Tá certo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** tá?

**Marcelo Rodrigues (Marcelinho):** Mas é porque ele replica isso aí já vai acontecer automaticamente. Por isso que é o ponto que vocês vão ter que cadastrar o step lá, senão vai dar pau. Porque quando você cadastra no análises, ele vê o associado e replica o status pro step. A própria entidade já faz isso

**Gustavo Bertolino:** Hum. É,

**Marcelo Rodrigues (Marcelinho):** hoje.

**Gustavo Bertolino:** eu entendi que isso ficaria aqui com orquestra, quer dizer, que agora a gente é orquestração, né?

  
  

### 00:58:38

  

**Gustavo Bertolino:** Mas entendi que

**Marcelo Rodrigues (Marcelinho):** Não, não, mas não, não é orquestrador, é, é antes do orquestrador. É para você avisar o orquestrador, eu vou ter que dar esse sinal.

**Gustavo Bertolino:** seria

**Marcelo Rodrigues (Marcelinho):** Lembra que eu tenho uma step, certo? Eu não tô falando da step que vai ser aberta, é step do backofice. A partir de hora que você entrou aqui, criou a step de backofice, ele cria o análisis. Criou análise, você completou o análisis, ele vai devolver o compete de para essa step de backofice,

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Gustavo Bertolino:** É, a gente pode,

**Marcelo Rodrigues (Marcelinho):** Mas aí você que só

**Gustavo Bertolino:** não, se tiver isso, maravilha, porque eu tava prevendo um outro fluxo,

**Marcelo Rodrigues (Marcelinho):** cadastrar

**Gustavo Bertolino:** tipo, olhar a BU, olhar aquele evento de updated, uma vez que foi atualizado sobre recurso análise, mas aí a gente conversa lá no no

**Marcelo Rodrigues (Marcelinho):** isso não precisa fazer nada disso.

**Gustavo Bertolino:** refinamento.

**Marcelo Rodrigues (Marcelinho):** É assim que já funciona hoje. Se você completar step, ele replica pro step.

  
  

### 00:59:20

  

**Marcelo Rodrigues (Marcelinho):** Aí completou análise, ele replica pro

**Gustavo Bertolino:** É, entendi.

**Marcelo Rodrigues (Marcelinho):** step.

**Renan Santos:** Bom, eu comentar isso mesmo, tá? Pra gente seguir com o assunto no refim, eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** fechar aqui para poder liberar vocês,

**Gustavo Bertolino:** Boa.

**Renan Santos:** né? Ah, acho que no refinamento, então, eu dou um overview rapidão ali só da do épico de lista de motivos, que é o que o Renato vai puxar, tá? Shot Discovery. A gente pode dar uma visão do que que a gente tá conversando sobre refluxo já, que acho que vai entrar em um pouquinho de o que a gente tava falando até agora. Aí o Marcelinho pode mostrar ali, mas é bem bem cru que a gente tem na confluência ali ainda, só para dar uma visão mais geral e daí a gente entra nos detalhes do que o Gustavo quer trazer de para refinar da parte da interface, tá? Eh, eu vou incluir o Kido, acho que o Gustavo já tava nas agendas, né? Vou incluir K você nas outras agendas, tá? Por enquanto estava só na na dele, vou incluir nessas outras. Se tiverem ainda agendas de useris, tá, que conflitam ali, eh, cara, conversa lá com o Lucas, que que ele acha, se se ele, o quanto ele quer se envolver ainda para ver qual que é a priorização, tá?

  
  

### 01:00:18

  

**Renan Santos:** Eu vou tentar alinhar com ele e o André também ali pra gente começar a reduzir um pouquinho as agendas de de vocês ali o time us para começar a priorizar aqui e no pior dos casos eles entram com a gente eventualmente para dar algum contexto,

**Gustavo Bertolino:** M.

**Renan Santos:** alguma coisa, né? Para vocês não ficarem tipo dividido entre agendas lá, agendas aqui, fica meio confuso. Eh, sobre a questão da unificação do Tina, tá te perguntando no começo ali, tá? Eu pretendo unificar tudo, unificar board, unificar canal, eh, virar tudo um só, tá? A gente já tem esse problema hoje com os dois times nossos aqui. Tem dois canais, dois boards, tudo. A gente resolveu parcialmente de algumas formas ali para reduzir, tá usando mais um canal do que outro, tá usando um board que unifica os dois projetos, tá? Mas ainda na hora de criar tesca fica aquela confusão de tipo, ah, vai para qual time eh que fica ali, a gente vai unificar. Eh, para variar, o que tava segurando para nós é o a parte difícil da programação, que é dar nome às coisas, né? Então precisava de um nome pro time que todo mundo concordasse. Eh, fiz uma sugestão pro Ronaldo, ele já falou aqui, ah, vamos tomar nós meses a decisão e vai ser alguma coisa com platform core, cara, vai ser um nome que não vai dizer nada, tá?

  
  

### 01:01:19

  

**Renan Santos:** Que não tem como, assim, tipo, a gente é orquestração, lap, asset, person, eh, para não ficar um ano comprido, a gente vai pegar um um mais simples ali e e aí eu vou tentar ao longo dessa semana unificar, tá? Então, colocar no no esse não é um mau nome não, cara. Eh, enfim, o bonificado longo da semana

**Mateus Alcova:** Não.

**Renan Santos:** ali.

**Mateus Alcova:** Que você acha de manter tribe core components mesmo? Tipo,

**Renan Santos:** Não,

**Mateus Alcova:** a gente é a própria tribe.

**Renan Santos:** a a é a tribo não muda,

**Mateus Alcova:** É,

**Renan Santos:** mas vai ser algo parecido, cara. Vai

**Mateus Alcova:** não, tipo, a gente é a tribe, tipo,

**Renan Santos:** ser

**Mateus Alcova:** é todo mundo junto, é a tribe que tá surgindo e depois quando começar é igual o microservice,

**Renan Santos:** por enquanto.

**Mateus Alcova:** entendeu?

**Renan Santos:** Por enquanto é 26 Q3, cara. Até o Q4 pode ser que a gente vire só try compon do jeito que as coisas estãoficação.

**Mateus Alcova:** Entendi.

**Renan Santos:** Mas vamos vamos manter enquanto a gente tem mais times ainda, vamos ter um nome específico, mas vai ser platforme.

  
  

### 01:02:14

  

**Renan Santos:** Acho que o Ronaldo achou mais legal ali. As sugestões da era Journey, usar o Journey, porque ele provavelmente pegou dos projetos que é Journey lá do web. Journey core. Cara, era Journey Platform Core. Ele só fez uma brincadeira com esses três ali. A gente vai decidir um desses aí. Eu não queria usar core no nome, cara, porque já tem na tribo e tudo, mas enfim. nome, cara, só um nome que diferencia a gente nos outros times, e seja fácil de lembrar ali, tá? Então, não vai ser tão claro quanto os outros que a gente tem, que é contract trust, basicamente aqui do do nosso contexto de de componentes, tá? E o acho que o offer pricing também tem o nome, não é? Trust and contract daí no final aí. Boa. É isso, galera. Então, até mais tarde.

**Gustavo Bertolino:** Valeu,

**Renan Santos:** Acho que é ah, a gente tinha uma retro, cara. Eu vou tentar,

**Gustavo Bertolino:** M.

**Renan Santos:** eu vou desmarcar também, deixar para semana que vem ou para outra, tá? Porque pra gente focar um pouco nessa nessa ponta de refinamento, tá? Deixa eu até ver o que que eu fiz com agenda aqui. Não, ela tá aqui ainda, tá? A retro seria as duas, o refim às quatro. Eu vou pular a retro aqui por enquanto. Eh, a gente deixa ela paraa semana que vem, porque a gente tá com duas agendas. Mas eu acho que essa aqui é de uma que a gente não fez de alguma semana anterior e veio para cá ou algum problema de agenda, mas tinha uma outra marcada já pra semana que vem. Aí eu vou tentar ajustar os horários na semana que vem aí pra gente fazer também. Então as duas horas estão livre também porque hoje como a gente ia estender muito, eu não queria fazer tanta reunião do dia, tá? E aí botar mais o o refim ainda, vocês iam perder três 4 horas, aí onerar muito. Então semana que vem a gente faz o a retrospectiva daí, tá? Fechou? Era isso.

**Gustavo Bertolino:** Bora. Valeu,

**Renan Santos:** Até mais.

**Mateus Alcova:** Valeu, galera. Até mais aí.

**Marcelo Rodrigues (Marcelinho):** Valeu, Yes.

  
  

### A transcrição foi encerrada após 01:04:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
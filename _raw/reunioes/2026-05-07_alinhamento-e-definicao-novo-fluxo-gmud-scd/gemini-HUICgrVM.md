# ð Observações  

 mai. 7, 2026

## Alinhamento e Definição - Novo Fluxo GMUD  (SCD) 

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento e Definição - Novo Fluxo GMUD (SCD) ](https://calendar.google.com/calendar/event?eid=NGV1aHEyaHZhaWU4a2hhdnNnMTR1bDA3NDQganVsaWEubGFnZUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?usp=drive_web&tab=t.nafknv4davv4) 

  
  

### Resumo

Reunião definiu estruturação de fluxo GMUD para auditoria via integração de Jira e GitHub com rollforward.  
  
**Contexto e Fragilidades**  
Auditoria externa e Banco Central solicitaram melhorias no relatório 3040 devido à fragilidade no processo de produção. A equipe buscou elevar a oficialização e o controle das requisições de mudança.  
  
**Fluxo e Governança**  
Implementação prioriza registro via Pull Request com arquivo de plano de rollback obrigatório e versionado. Aprovações serão validadas tecnicamente pelo Pull Request Analyzer e gerencialmente para garantir conformidade.  
  
**Padronização e Cronograma**  
Definida a utilização de Conventional Commit e matriz de aprovação para assegurar qualidade técnica. A implementação do novo processo deve ser concluída até o final de junho.

  
  

### Próximas etapas

  - \[Rafael Leonardo\] Compartilhar Notas: Enviar anotações da reunião para Julia.
  - \[Rodrigo Silva De Carvalho\] Validar Práticas: Verificar práticas de rollout para produção. Determinar se múltiplas features são incluídas em apenas uma única alteração.
  - \[Ariel Kauan\] Ajustar Automação: Modificar automação para fechar cards automaticamente após o merge do PR. Aplicar regra condicional que valida vínculos antes de encerrar.
  - \[O grupo\] Definir Matriz: Estabelecer matriz de aprovação para tipos de mudança. Classificar quem aprova: Peer, Liderança ou Liderança Sênior.
  - \[Julia Campos Torres Lage\] Agendar Checkpoint: Programar reunião de checkpoint na próxima semana. Compartilhar o progresso das ações na quinta ou sexta-feira.
  - \[Rodrigo Silva De Carvalho\] Ajustar Convite: Modificar convite existente. Alterar horário da reunião para as 4.

  
  

### Detalhes

  - **Contextualização e Origem do Problema Gemud**: O tópico sobre Gestão de Mudanças (Gemud) foi levantado devido a uma inconsistência em um relatório contábil (3040 e 3044) detectada por uma auditoria externa em setembro. A inconsistência levou a um apontamento do Banco Central (Bacen) em janeiro, questionando as medidas adotadas para evitar a recorrência do erro no relatório 3040. Um plano de ação foi criado, envolvendo a contabilidade, compliance e engenharia, mas o processo de requisição de mudança para engenharia ainda está pendente ([00:01:34](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.5numti8dhf4t)).
  - **Fragilidades do Processo Atual de Engenharia**: O processo existente para oficializar artefatos em PRD (Produção) era considerado simplista ([00:01:34](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.5numti8dhf4t)). Uma análise revelou a fragilidade do processo, onde um \*pull request\* (PR) entregue em PRD estava vinculado a um \*card\* no Jira sem nenhuma descrição. O objetivo é garantir um registro e oficialização da requisição de mudança, incluindo aprovações técnicas e validações, além de um plano de \*rollback\* ([00:02:53](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.q5ob7twgjuaw)).
  - **Proposta Inicial de Fluxo de Requisição de Mudança (GMUD)**: A proposta inicial concentra-se na SCD (Sociedade de Crédito Direto), embora seja discutível a sua aplicação mais ampla. Foram analisados os sete repositórios mais usados da SCD e os tipos de PRs (sendo \*feature\* o maior volume), notando-se que alguns já possuem mecanismos de segurança como \*code owners\* e proteção de \*branch\* ([00:05:30](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.pexnymlwmfc5)). O foco da análise é assegurar que o novo fluxo não afete negativamente processos críticos ([00:07:18](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.57pryj3jnnia)).
  - **Estrutura do Novo Fluxo de GMUD Proposto**: O novo fluxo proposto adiciona quatro novas etapas ao processo existente de engenharia. A mudança principal envolve a criação de um formulário de GMUD no Jira, preenchido pela pessoa desenvolvedora, que deve vincular o PR gerado no GitHub ([00:08:33](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.t4shy6sapu4j)). O fluxo propõe que o formulário do Jira passe por uma aprovação gerencial (análise de impacto no negócio), enquanto o PR no GitHub requer uma aprovação de nível mais sênior ([00:09:58](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.8ul91qvzvu0l)).
  - **Desafio Técnico da Aprovação no Novo Fluxo**: Foi identificada uma problemática na proposta que envolve a codependência das duas aprovações (Jira e GitHub) ([00:09:58](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.8ul91qvzvu0l)). O desejo é que o \*merge\* (execução da mudança) só seja realizado após a aprovação dessas duas etapas, mas a forma de fazer essa validação conjunta no ambiente atual não está clara ([00:11:38](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.exosx943kzx0)).
  - **Detalhes do Fluxo de Aprovação Proposto**: Após a identificação da necessidade pela área requisitante e o alinhamento com a engenharia ([00:11:38](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.exosx943kzx0)). A pessoa desenvolvedora gera o formulário GMUD no Jira e o PR no GitHub. A automação do Jira deve enviar o formulário para aprovação gerencial, revisando o impacto no negócio. A aprovação do PR no GitHub ocorreria após a aprovação do formulário GMUD, seguida da execução do \*merge\* ([00:13:00](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.wipmkrhj1ga2)).
  - **Melhoria no Fechamento Automático de Cards**: Uma melhoria sugerida é a automação no fechamento dos cards de notificação gerados pelo GitHub ([00:13:00](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.wipmkrhj1ga2)). O GitHub pode enviar um card de notificação sobre a mudança que pode ser encerrado automaticamente com as informações do PR mergeado ([00:14:20](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.yab7ww200wen)).
  - **Localização e Nível da Aprovação Gerencial**: A aprovação do gestor mencionada no passo 7 permanece dentro do contexto de produto e tecnologia, não sendo uma aprovação externa. O objetivo dessa aprovação é avaliar o impacto no negócio e a consistência das informações preenchidas ([00:14:20](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.yab7ww200wen)).
  - **Ferramenta para Requisição de Mudança**: A escolha inicial do Jira para o formulário de requisição de mudança se deu por ser a ferramenta atual de mapeamento de atividades e demandas, além de já ter vínculo com o GitHub ([00:15:17](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.4l8h8nz5tcfs)). No entanto, manter o registro no GitHub foi sugerido como uma alternativa, desde que a requisição de mudança, seu contexto e o plano de \*rollback\* sejam garantidos para fins de auditoria ([00:19:51](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.2wxjn3wgv97l)).
  - **Alinhamento com o Processo de Gestão de Mudanças da FINTECH**: Foi levantada a preocupação de manter um processo coeso de gestão de mudanças para toda a \*Fintech\*, e não apenas para a SCD. A sugestão foi manter o uso de \*pull requests\* como forma de registrar mudanças, adaptando os níveis de exigência e alçada de aprovação às necessidades da SCD, em vez de criar um formulário de GMUD separado ([00:17:09](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.oks0g4kmfzyr)).
  - **Capacidade de Rollback e Rollforward**: Foi discutido que, tecnicamente, a Creditas não realiza \*rollback\* (retorno a uma imagem anterior), mas sim \*rollforward\* (um novo commit para a frente) ([00:21:14](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.4650rcpj03al)). A capacidade de \*rollback\* é vista como um desenvolvimento à parte do fluxo de GMUD, para evitar atrasos na implementação do processo ([00:25:00](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.q7z4dcqumtmo)).
  - **Plano de Rollback e Documentação**: Foi debatido se o plano de \*rollback\* deve ser especificado por implementação (\*pull request\*) ou por projeto ([00:22:29](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.2khsg49wi0gk)). A solução proposta e preferida é ter um arquivo de \*Rollback Plan\* (.MD) residindo no projeto, para reduzir a carga cognitiva das pessoas desenvolvedoras, sendo este arquivo passível de validação ([00:27:28](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.enormfs44ql3)).
  - **Garantia de Revisão do Plano de Rollback**: Para garantir a conformidade e a auditabilidade do plano de \*rollback\*, foi proposta a implementação de um \*code owner\* dedicado para o arquivo do \*Rollback Plan\*. Isso impediria que o arquivo fosse alterado sem a revisão e aprovação de um grupo específico, como a Liderança Sênior da BSP ([00:30:21](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.yn47k5t67ko1)).
  - **Requisitos e Ferramentas para o Novo Fluxo no GitHub**: A implementação deve utilizar o \*Pull Request Analyzer\* (um componente compartilhado) e o Safe Sings para governar regras do GitHub. O fluxo deve garantir que o \*merge\* para a \*branch\* principal só ocorra se vinculado a uma requisição de mudança (PR) e com as aprovações necessárias ([00:31:44](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.chdzabc9j318)) ([00:45:16](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.c83egqfqzocm)).
  - **Validação e Controle de Qualidade do Pull Request**: Para melhorar a qualidade, foi sugerido aplicar o uso de \*Conventional Commit\* e garantir que cada PR esteja vinculado a uma \*issue\* do Jira ([00:34:37](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.unteok3gqvgc)). O \*Pull Request Analyzer\* pode ser configurado para negar PRs que não sigam o \*Conventional Commit\* ou que tenham títulos incompatíveis ([00:38:34](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.g9d6gtogd3nl)).
  - **Proposta para Validação de Contexto com IA (Opcional)**: Como próximo passo para a governança da BSP, foi mencionada a possibilidade de usar inteligência artificial (IA) para validar se a descrição do PR e as alterações feitas são condizentes. Essa validação automática quebraria o \*build\* se a descrição não estivesse correta, servindo como uma camada de \*enforcement\* complementar à revisão gerencial ([00:40:15](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.980y0norw37m)).
  - **Próximos Passos e Âmbito de Aplicação**: O foco imediato é o SCD/BSP, aumentando o nível de controle, mas utilizando componentes compartilhados como o \*Pull Request Analyzer\* para evitar distorções no processo de gestão de mudanças ([00:42:49](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.78ji04uhv8kk)). Uma vez madura na BSP, a solução pode ser estendida para o restante da empresa ([00:44:17](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.v59o055hlu2k)).
  - **Matriz de Aprovação e Tipos de Mudança**: Foi levantada a necessidade de definir uma matriz de aprovação com base nos tipos de mudança (planejada, não planejada, emergencial) e nos níveis de liderança. A proposta é definir quem deve aprovar o quê (Peer, Leadership, Senior Leadership) para cada tipo de mudança, evitando assim gargalos no processo de revisão ([00:54:46](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.rbreqt5l6pbm)).
  - **Meta de Implementação e Evoluções Futuras**: O prazo limite para o processo estar implementado é o final de junho ([00:41:47](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.hh35ffmktepy)). Para futuras evoluções, foi mencionada a possibilidade de aprovação automática baseada em sucesso de mudanças e \*error budget\* (SLO/SLI) ([00:56:08](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.6ir0w8m4uj85)).
  - **Checkpoint e Acompanhamento**: Foi agendado um \*checkpoint\* para a próxima semana (quinta ou sexta) para compartilhar o progresso da implementação e das definições ([00:58:23](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.m9q5nj8w916a)). As notas da reunião serão compartilhadas para acompanhamento ([00:45:16](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.c83egqfqzocm)) ([00:48:23](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.14e0rznucfz4)).
  - **Ajuste de Horário para Reunião Recorrente**: O grupo decidiu utilizar o horário da reunião quinzenal existente para um tema prioritário, inicialmente agendado para quinta-feira às 17:30. Devido ao conflito de horário com a terapia de Rafael Leonardo, a possibilidade de antecipar a reunião foi discutida, com Rafael Leonardo sugerindo as 16:00 como ideal, e Rodrigo Silva De Carvalho indicando que conseguiria remanejar compromissos para acomodar a mudança, pois o tema é prioritário para eles. A mudança foi confirmada para as 16:00, pois Matheus Albarello também tem horário livre nesse período, o que facilita a participação de todos ([00:59:29](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.pbxb6zgkz7m0)).
  - **Confirmação e Importância do Tema**: Foi acordado que o invite de reunião existente será ajustado para o novo horário das 16:00. Matheus Albarello enfatizou que o tema regulatório é importante e precisa de alinhamento para garantir que o resultado seja "redondo" e tenha impactos positivos. O grupo agradeceu e encerrou a discussão ([00:59:29](https://docs.google.com/document/d/1JBsu94HnLMM0KHyfQLqe5zvf7C7c0ZTT6kkHUICgrVM/edit?ouid=108913238464406425154#heading=h.pbxb6zgkz7m0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7RqCsYs2mCOW2L5xWOJnDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 7 de mai. de 2026

## Alinhamento e Definição - Novo Fluxo GMUD  (SCD)  - Transcrição

### 00:00:00

   
**Julia Campos Torres Lage:** trazer um contexto aí pro Rafal.  
**Rodrigo Silva De Carvalho:** Claro. Vamos lá. Eh, assim, acho que o histórico de Gemud é um histórico antigo, né? Acho que todo mundo já deve ter passado por uma discussão mínima ou extensa aqui na na própria Creditos, mas por que que esse tema voltou a ser ventilado? Eh, eu cheguei em janeiro, acho que foi em janeiro mesmo. Em janeiro a gente tem um processo aqui de reporte pro Basem, que é um relatório do 3040, 30 40 e 3044, relatório contábel. E aí, eh, por uma auditoria externa foi apontado em consistência nesse relatório e na no exercício de setembro, se eu não me engano. Eh, e aí chegaram os apontamentos pra gente em janeiro paraa correção do relatório. Eh, e aí foi feito um trabalho interno técnico, engenharia, contabilidade, entre outras áreas, paraa correção do relatório. Isso aconteceu e aí os próximos reportes já estavam dentro da do que se esperava, né? Isso falando do que aconteceu, onde que foi pego o problema e quais foram as medidas eh aplicadas naquele momento. E aí quando foi em janeiro, chegou um ofício pra gente, apontamento do Bassem, em cima daquele relatório que tinha sido pego divergência e que nos foi questionado quais eram as medidas que a gente tinha adotado para corrigir todo o processo para evitar que  
   
 

### 00:01:34

   
**Rodrigo Silva De Carvalho:** aquele erro no relatório 30 40 voltasse a acontecer. Com base nesse apontamento que o Bassin fez, foi criado um um documento oficial de resposta e dentro desse documento de resposta tinha um plano de ação. Dentro desse plano de ação tinham atividades distribuídas em áreas diferentes. Então foi criado um processo de validação lá na contabilidade, foi criado um processo de validação time de compli e assim por diante. consequentemente desdobramento dentro do time de engenharia também. Dentro desse desdobramento tem uma série de coisas, né? Não vou me estender aqui, mas assim, tem todo o fluxo de revisão de PR, eh, a organização da requisição que deve vir pelo Gira, uma história bem escrita, documentada, justificada e assim por diante. Então, esse processo ele já tá sendo melhorado porque é o dia a dia do time fatalmente. Mas aí quando a gente entra no detalhe para entender como é que a gente oficializa um artefato entregue em PRD, olhando pro processo que a gente executou naquele naquela época e pro processo atual, naturalmente, eh, é um processo que ele é ele é simplista colocado dessa forma. Então, na época, que que a gente foi fazer?  
   
 

### 00:02:53

   
**Rodrigo Silva De Carvalho:** Deu uma olhada no Gira para ver a história que tinha sido criada. Enfim, todo o track, né, do desenvolvimento, o PR, o vínculo do PR com o Ticket do Gira e assim por diante. Resumindo, no final das contas, a gente tinha um PR em PRD entregue, né, mergiado em PRD, com uma história que não tinha escrita absolutamente nada, era só um card criado. E aí isso nos apresentou a fragilidade do processo. E aí, entre outras discussões aqui sobre dar visibilidade do que tá indo paraa PRD, não existe nenhum fluxo de aprovação. a gente já discutiu que não há uma necessidade de ter um cab aqui para aprovação de mudança. Enfim, é uma conversa que já foi até exaurida aqui, acho que em todos que estão nesse fórum, mas a gente precisa da, de acordo com a devolutiva por BAC, a gente precisa concluir o plano de ação. Dentro de plano de ação, só retomando, tem várias áreas que vários processos foram criados. E paraa engenharia, o que ainda está pendente é esse processo de requisição de mudança. A gente não entra no detalhe nesse processo de mudança se é uma aprovação precisa passar por cabo.  
   
 

### 00:04:04

   
**Rodrigo Silva De Carvalho:** Mas o que a gente colocou lá que vai garantir como output lá no final é que a gente tem um registro, uma oficialização de uma requisição de mudança e que ele passa para um processo de aprovação, desde as aprovações técnicas, o PR, revisão por mais de uma pessoa, entre outras coisas, mas também uma aprovação de requisição de mudança, segregando ali, especificando o que é que tá indo para PRD, eh, né, o o que tá subindo de fato com a validação necessária, com a aprovação necessária e dentro dessa requisição também ter um plano de rollback, que seria o mínimo que a gente entendeu para garantir como uma solicitação de mudança num ambiente produtivo. Então assim, muita coisa aconteceu durante esse período. a gente, né, exercitou esse modelo de requisição de mudança bastante aqui, tentando tomar cuidado para não inessar nenhum processo, garantir a velocidade idade que a gente sempre teve, mas ter algumas garantias que sejam auditadas, que tenham o mínimo de aprovação. E aí a gente esbarrou em algumas discussões técnicas, que acho que é por isso que o Rafael tá aqui também para nos ajudar. Então assim, de maneira muito resumida, foi o que originou essa discussão, o que foi discutido durante esse período e aí cá estamos com uma proposta que tem os seus percalços técnicos e aí a gente vai precisar de ajuda.  
   
 

### 00:05:30

   
**Julia Campos Torres Lage:** Isso. Eh, até aqui tudo bem, Rafa? Se fazer alguma coisa. Eu vou compartilhar minha tela aqui. Eh, deixa eu, deixa eu compartilhar minha tela aqui para trazer a o que a gente já tem discutido e também o fluxo que a gente tá propondo. Vocês estão vendo minha tela? Beleza? Que que é esses dados, né? Para chegar até aqui, a gente montar um fluxo que atenda o que a gente reportou pro Banco Central, mas também preocupado ali com os riscos e o impacto para acreditas. Nesse momento, a nossa proposta é a gente implementar o novo fluxo para SCD, mas é discutível, eh, e é uma, né, um ponto que a gente tá trazendo aqui é levantamos os dados e os sete repositórios da SCD mais usados hoje são esses aqui. E com base nesses aqui, eu também fiz levantamento do quais são os tipos de mudança que são mais abertos, né, quais tipo de PR por label. A gente sabe que o maior volume, pelo menos nos em PRs, é eh são PRs de feature, né, que são mudanças ali dentro da do ambiente. Eh, eu também fiz um mapeamento desses PRs, quais já tem ali dentro do GitHub, eh, designados ali codeers ou proteção de brand, que já é uma camada ali de segurança que a gente tem dentro do nosso fluxo hoje atual,  
   
 

### 00:07:18

   
**Julia Campos Torres Lage:** OK? Por que que esses dados são importantes? Se a gente precisa conhecer esses dados para discutir se o fluxo que a gente vai implementar e que a gente propõe, a gente vai decidir assim, eh, de fato, podemos aplicar para todos esses, eh, repositórios, né? Eh, a o Rodrigo trouxe aí uma uma narrativa e uma necessidade que seja implementado para SCD, vamos colocar assim, mas a gente também tem a preocupação de onde afetar, né, tendo em vista que são eh repositórios críticos e e a gente afeta, né, todo um processo. Então, por isso que eu trouxe esse primeiro dados aqui para todo mundo ter ciência do que estamos falando e o que analisamos, tá? Pode falar rápido.  
**Rafael Leonardo:** dúvidas. Você analisou isso na mão?  
**Julia Campos Torres Lage:** Não, a gente contou com o Claudinho. O meu acesso é restrito. Então eu fiz um primeiro levantamento com o Claudinho, só que a minha minha visibilidade não chegava nessa camada e aí eu pedi a ajuda do Rodrigo,  
**Rafael Leonardo:** Boa,  
**Julia Campos Torres Lage:** mas eu fiz pelo pelo CLI,  
**Rafael Leonardo:** boa.  
**Julia Campos Torres Lage:** tá? Eu fui boa. Eh, até aqui eh assim, primeiro a gente vai visualizar, né?  
   
 

### 00:08:33

   
**Julia Campos Torres Lage:** Não tem muito que ser discutido. Eu vou apresentar agora o novo fluxo e aí eu acho importante a gente voltar depois no final nesses dados pra gente, né, se possível, sair daqui pelo menos com uma direcionamento. Qual que é a nova a nossa proposta, tá? Eh, eu tenho o desenho do Miro mais visual, mas aqui pelo menos eu consegui trazer no homepage. Ele atribui quatro novas etapas dentro do fluxo que já existe hoje. E o que eh muda, né, do fluxo atual para o que a gente tá propondo é exatamente essas etapas de validação e aprovação que o Rodrigo mencionou. Então assim, vai ter a parte da área requisitante, vai entender a necessidade, né? vai eh entrar em contato com a área de engenharia para falar o que precisa ser o projeto, né, que vai entrar em vigor. E aí o engenharia define ali o que que precisa de fato ser desenvolvido ou não. E aí entra a nossa primeira etapa que seria diferente a partir de agora, que é ao invés da gente ter um card lá no time mesmo de engenharia que o próprio deve vai lá e de lá já destrincha um PR e aí pode ou não ter uma descrição, enfim, a gente teria ali o dev abrindo eh um formulário de GMUD ali dentro do Gira.  
   
 

### 00:09:58

   
**Julia Campos Torres Lage:** Ele vai lá, vai preencher com todas as informações do por request, necessidade e afins. Eh, vai vincular ali, né, o currquest que ele for gerar, que ele gerar dentro do GitHub. E esse formulário vai ir para uma aprovação gerencial a nível de análise de impacto do negócio. Então, exemplificando, alguém abre uma um PR, né, envia pro abre o Gemmud, abre o PR, envia e essa Gemmud, automaticamente lá do Gira vai paraa aprovação, por exemplo, do Rodrigo. Rodrigo vai analisar se ele eh o que ele tá sendo sugerido para entrar em PRD, eh qual que é a motivação, qual que é o impacto do negócio, se tá tudo preenchido, enfim. E com isso, a a o GitHub, né, o PR do GitHub também vai considerar uma aprovação a nível mais eh mais alto, né, mais sênior, vamos dizer assim. Então tem uma uma lista ali, até não trouxe aqui, mas a gente definiu ali dentro do nosso reporte pro Banco Central ter uma aprovação mais sênor, então se deor, teclead ou eh considerando níveis de código TF, principal e etc. E aí, eh, com esse novo fluxo, né, a gente vai ter um formulário do Gira com essas descrições, o PR aberto dentro do GitHub e, eh, a o MED, né, execução da mudança só executada pós aprovação de dessas duas etapas, né, que é uma problemática, tá, Rafa?  
   
 

### 00:11:38

   
**Julia Campos Torres Lage:** E aí a gente tem esse ponto de problemática que é ter as duas aprovações eh codependentes, né? A gente não sabe hoje como isso funciona, se teria uma forma ou não, tá? Mas o desejo seria esse de alguma forma ter essas duas validações para que depois fosse feito o merge e o ambiente estar em produção. É isso.  
**Rafael Leonardo:** Pô, eu tenho algumas dúvidas, alguns comentários, algumas sugestões, mas antes eu queria ver esse fiquei bem curioso.  
**Julia Campos Torres Lage:** Ah, tá. Beleza.  
**Rafael Leonardo:** É, mas não acho que é tão problema, tá? Acho, enfim. Eh, mas entender, calibrar a expectativa  
**Julia Campos Torres Lage:** Claro.  
**Rafael Leonardo:** mesmo.  
**Julia Campos Torres Lage:** É porque trazer ele como print ali no na apresentação, ele fica muito difícil, tá? aqui eh eu trouxe o para caso alguém tivesse dúvida,  
**Rafael Leonardo:** Entendi.  
**Julia Campos Torres Lage:** mas basicamente, né, a área requisitante identifica a necessidade ali de um projeto, alguma demanda, né, faz o levantamento das informações do que que vai ser preciso para aquele projeto. Aí chega na parte de engenharia, né, e existe ali uma reunião, seja a de alinhamento de que ou qual for, mas de repasse, né, da área solicitante pra área que vai desenvolver.  
   
 

### 00:13:00

   
**Julia Campos Torres Lage:** E aí aqui eh começa as etapas que a gente tem como novo. Essa, eh, nessa etapa que engenharia identificar a necessidade de isso se tornar uma PR, esse dev já vai, né, ele tem capacidade ali técnica de entender que isso vai ser um PR no futuro. Então ele mesmo já vai gerar o formulário do gira, vai lá, vai preencher tudo e vai gerar o request no GitHub. E aí ele preenchendo tudo vai ter as duas coisas geradas. Com isso, e aí eu já falei das duas etapas, tá?  
**Rafael Leonardo:** Так.  
**Julia Campos Torres Lage:** Com isso, eh, a automação do Gira vai enviar o formulário de remun do Gira para uma aprovação, né, para essa revisão de impacto do negócio, das informações preenchidas e o gestor passa pela aprovação ali, eh, desse formulário. Aqui não está categorizado como novas etapas, uma vez que hoje o nosso fluxo já tem essa aprovação do GitHub, tá? a gente só vai melhorar ou talvez mudar o critério ali de aprovação, mas depois da aprovação, né, tendo a aprovação ali do formulário de remoode, ocorre a aprovação do GitHub ali pro PR, executa o MED. E aí tem a última automação que hoje até já acontece, que é o próprio Git Hub envia lá um card assim de notificação daquela mudança, né?  
   
 

### 00:14:20

   
**Julia Campos Torres Lage:** O que a gente veio conversando com Ariel que é possível aquele card ele ter gerado e já ser encerrado com as informações que foram emergeadas dentro do PQU. Então isso seria uma melhoria também. É  
**Rafael Leonardo:** Boa, pô.  
**Julia Campos Torres Lage:** isso.  
**Rafael Leonardo:** As dúvidas que eu fiquei são eh se você puder voltar na apresentação, no primeiro slide dela.  
**Julia Campos Torres Lage:** Tá beleza. Deixa eu depois eu compartilho isso aqui com você.  
**Rafael Leonardo:** Oi, deixou,  
**Julia Campos Torres Lage:** Então,  
**Rafael Leonardo:** deixou.  
**Julia Campos Torres Lage:** beleza.  
**Rafael Leonardo:** Na verdade, nesse slide,  
**Julia Campos Torres Lage:** Primeiro,  
**Rafael Leonardo:** eh,  
**Julia Campos Torres Lage:** ah,  
**Rafael Leonardo:** nesse antes, boa. Eh, não, eu que falei errado. Eh, pô, a minha primeira dúvida é,  
**Julia Campos Torres Lage:** perdão.  
**Rafael Leonardo:** a gente tá falando no passo sete de aprovação do gestor, mas a gente ainda tá falando dentro da engenharia, no caso, né? Então tô falando do do lead, do head, enfim, do manager ou do principal, mas eu ainda tô falando de alguém no contexto de produto e tecnologia e não  
**Julia Campos Torres Lage:** Isso é me cor se eu tiver errada.  
**Rafael Leonardo:** fora,  
**Rodrigo Silva De Carvalho:** É isso mesmo. A proposta aqui é o manager ou essa camada fazer aprovação numa perspectiva de impacto  
   
 

### 00:15:17

   
**Julia Campos Torres Lage:** Rodrigo.  
**Rodrigo Silva De Carvalho:** de negócio.  
**Rafael Leonardo:** tá? E aí, nesse sentido, eh, dúvida, a gente tá escolhendo gira, eh, por questão de, sei lá, eh, como a gente se comprometeu a registrar isso pro Bassen, eh, ou por uma questão de comodidade. E pô, tudo bem se fosse no GitHub, por exemplo.  
**Julia Campos Torres Lage:** H, por uma questão de comodidade, porque não a gente não atribuiu qual ferramenta a gente vai fazer essa etapa, mas escolhemos o Giro, uma vez que hoje o Giro é a nossa ferramenta ali de mapeamento, né, de atividades, demanda, e a gente tem uma coisa trelada com a outra, assim, a tarefa com o GitHub.  
**Rodrigo Silva De Carvalho:** Eh, e acho que para complementar é onde estaria a requisição da mudança, né?Onde onde a gente abriria o formulário da requisição da mudança.  
**Julia Campos Torres Lage:** Isso é isso.  
**Rafael Leonardo:** Pô, perfeito. Eu eu tô perguntando porque eh p\*\*\*\*, é difícil conectar as paradas já final do dia, eu tô perdendo muito pacote. É, mas e eu tava eu tô tentando entender se Rodrigo, você já conhece o fluxo do P request analyzer, né? Boa.  
**Rodrigo Silva De Carvalho:** Угуm.  
**Rafael Leonardo:** Eh, eu eu tô hoje no que a gente faz de report pro Banco Central, não pro Banco Central, mas talvez pro Banco Central, mas eh o que a gente faz de reporte paraa auditoria, por exemplo, eh a gente justifica que a gente utiliza por requests como formas de  
   
 

### 00:17:09

   
**Rafael Leonardo:** registrar mudanças que estão acontecendo. É, e aí as perguntas que eu tô fazendo estão indo no sentido e de entender a viabilidade da gente continuar não tendo um processo de gestão de mudanças diferente para um determinado contexto. Então, eu, eu entendo que a gente tem eh níveis de exigências diferentes eh em relação à qualidade, à revisão, eh a alçada de aprovação e tudo mais dentro do contexto da BSP. Eh, mas ao mesmo tempo, eh, a minha preocupação é em ter um processo de gestão de mudanças específico da BSP que diverge do restante da FINTEC. Por quê? Por mais que o contexto da BSP esteja debaixo de um CNPJ diferente e, pô, consequentemente são duas empresas, então posso ter dois processos são diferentes, tá tudo bem. Eh, ao mesmo tempo, a Fintec faz parte de um conglomerado prudencial em conjunto com SCD. Isso, eh, é a visão do próprio Rômulo, inclusive, eh, que é o que tem de riscos e tal. Eh, e aí, nesse sentido, os mesmos controles de segurança, de conformidade e e etc, que se aplicam a FINTEC, deveram se aplicar SD, deveram se aplicar a Fintec. Eh, e a nesse sentido, se a gente conseguisse manter um único processo coeso, mas adaptado às necessidades da SCD, a gente um teria menos fricção para implementar isso, tá?  
   
 

### 00:18:31

   
**Rafael Leonardo:** Eh, tipo, seria mais fácil fazer isso no request analyzer, obviamente respeitando as necessidades que vocês estão trazendo aqui, que, p\*\*\*\*, fazem total sentido. São uma baita evolução pro processo. E a gente já deveria ter feito isso há muito tempo. Eh, mas ao mesmo tempo não cria uma ramificação diferente no contexto da CD. Eh, e aí, pô, eu trouxe esse contexto todo para para entender com vocês, no caso, com com você, se a gente não poderia não ter um formulário de gestão de mudanças, por, mas seguir utilizando por requestes, garantindo que eh, putz, a gente vai exigir uma aprovação do do gestor de uma liderança senior em mudanças em projetos específicos ou eh, que a gente vai eh ter mecanismo que previnam o time de dar sequência no merge, eh, e que previna que o time tenha permissão para ir lá e ajustar brand protection rule, por exemplo, dá bypass nesse tipo de aprovação. Tipo,  
**Rodrigo Silva De Carvalho:** Ка.  
**Rafael Leonardo:** tecnicamente, com a implementação atual, a gente tem condições de fazer isso, eh, sem necessariamente criar uma ramificação diferente naquilo que a gente reporta para auditoria e consequentemente pro BASAEN, é, de como o processo funciona na prática. pô, quais são as etapas e tal, porque essencialmente a gente tá falando de adicionar uma etapa para um contexto específico aqui.  
   
 

### 00:19:51

   
**Rodrigo Silva De Carvalho:** Eh, talvez a gente tenha ido na linha do gira, porque assim, eh, enviazado por experiências anteriores E nessa linha assim, não necessariamente seria o melhor caminho. Eu acho fantástico se a gente conseguir manter tudo no Git. a gente só precisaria garantir o que foi assim discutido aqui e e revisar o que tá no documento, assim, garantir de que houve uma requisição de mudança em PRD, qual é o contexto de toda essa mudança, o que de fato tá subindo. E aí acho que o mais importante dessa etapa toda, indiferentemente de independentemente de qual é a ferramenta que a gente vai usar, é garantir que uma vez o artefato colocado em PRD, e aí fiquem à vontade para divergir, tá? O artefato colocado em PRD, eh, a gente garanta que nessa requisição de mudança a gente também já tem previsto o plano de rollback dentro daquela solicitação, que o que eu vejo muito acontecer aqui e é por comodidade mesmo, por velocidade que a gente tem. Eh, não não é muito rback que é aplicado assim, não existe uma janela determinada, por exemplo, de só fazer o hback dentro de 24 horas, senão depois já é uma nova mudança. Acho que isso ainda tá meio eh incipiente, acho que pode ser discutido, mas assim, para mim é diferente a ferramenta, tá, Rafael?  
   
 

### 00:21:14

   
**Rodrigo Silva De Carvalho:** Acho que a gente pode chegar no melhor caminho aqui, o que for mais prático inclusive. Mas é só a preocupação é mais garantir que a gente cubra nesse aspecto de auditoria e de ter todas as informações necessárias se formos questionados, do que eventualmente definir qual é a ferramenta, se é o giro ou se é o git.  
**Rafael Leonardo:** Boa, boa. Perfeito. Isso me trazem mais eh algumas perguntas e e até um comentário que eu ia fazer em cima do do HBEC e tal. Eh, hoje a gente eh em linhas gerais a gente não faz rollback, acredito? a gente não tem essa capacidade. Eh, tecnicamente o que a gente faz é um home forward, porque, tipo, pensando em, enfim, eh, eh, alterações em cadeados e ciclos de request e tal, depois que você emerger em uma alteração, eh, o fato do rollback é você fazer um git revert alteração e abrir um novo request, que pro git essencialmente vai ser um comit paraa frente na árvore do tempo,  
**Rodrigo Silva De Carvalho:** Угу.  
**Rafael Leonardo:** não um comite para trás. Então, eh, pô, perfeito. assim, rollback é algo do ponto de vista de de processo, de como a gente executa, que é uma capacidade que a gente não tem dentro da plataforma, eh, e que se e se eventualmente a dinâmica de RFOR não funciona, eh, a gente com certeza deveria, eh, estressar isso e, eh,  
   
 

### 00:22:29

   
**Rodrigo Silva De Carvalho:** อ  
**Rafael Leonardo:** até ter um novo offering, um novo, ter uma nova capacidade, eh, e aí até entender se isso é uma eh se isso é um requisito nesse momento ou não. Quanto menos requisito, acho que mais rápido a gente consegue sair do outro lado. Eh, a primeira pergunta que eu ia fazer era sobre eh como a gente lida com plano de rollback no contexto, pô, principalmente daquelas top 10 apps que vocês analisaram, se o plano de rback deveria ser um plano de rollback D por implementação ou se o plano de rollback deveria ser um por projeto, por exemplo, ou os dois, tipo, ah, no contexto é porque todos os projetos da BSP tão essencialmente rodando no Núcon. Então, eh, virtualmente, o modelo de de RBAC de todos é muito semelhante. Eh, me eu tô perguntando isso para entender se isso é algo que as pessoas desenvolvedoras, no caso, deveram especificar a nível de p request, tipo, ó, para essa implementação é assim que eu vou desfazer se d m\*\*\*\*. Eh, ou se isso é algo que deveria residir a nível do projeto. Como é que você vê isso, N?  
**Julia Campos Torres Lage:** Pode, eu posso pode falar,  
**Rodrigo Silva De Carvalho:** Eh,  
**Julia Campos Torres Lage:** Rodrig  
**Rodrigo Silva De Carvalho:** assim, diante de como a gente faz hoje, Eh, é comit paraa frente, como você falou, não, o plano de Robec, ele não existe hoje.  
   
 

### 00:23:56

   
**Rodrigo Silva De Carvalho:** Se der ruim, a gente vai lá e no máximo dá um revert na branch e e faz o novo convite para entregar aquele artefato novamente em PRD. Simples assim. Eu não sei se isso garantiria o plano de RBEC dentro da requisição da mudança. Eu entendo que sim, tá? Se a gente vai voltar um artefato que estava em É, não vai voltar um artefato, né? Porque vai ser um novo comit que eu tô tentando fazer uma analogia de eu tenho uma imagem PRD, imagem A, meu plano de Robeck é entreguei a imagem B como como entrega e eu volto à imagem A pro ambiente. Mas é é muito diferente da estrutura que a gente tem hoje, né?  
**Rafael Leonardo:** É, na verdade, eh, você entrega a imagem A, só que a imagem A vai virar a imagem C, na verdade, Porque ela vai vir depois da  
**Rodrigo Silva De Carvalho:** Exato. Então, mas é isso que eu tô querendo dizer.  
**Rafael Leonardo:** B.  
**Rodrigo Silva De Carvalho:** Eu tenho imagem A em PRD. Hoje eu entrego a B num plano de RBEC. Essencialmente eu deveria voltar a A, não ser,  
**Rafael Leonardo:** Eh,  
**Rodrigo Silva De Carvalho:** que é o que a gente faz hoje, entendeu?  
   
 

### 00:25:00

   
**Rafael Leonardo:** fer essa capacidade, dá para desenvolver. Eh, só talvez minha recomendação é não de forma vinculada a um ajuste no processo de Gem,  
**Rodrigo Silva De Carvalho:** Угуm.  
**Rafael Leonardo:** porque uma coisa na prática não implica na outra. Assim, o eh a adição de quatro etapas no processo de GMUD é uma alteração do P request analyzer. A adição de uma nova capacidade de modelo de deployment, no caso de rollback é uma modificação no núcleo nucleita. São componentes diferentes, então a gente consegue paralelizar. Por isso que eu não vincularia se desse uma coisa na outra. E aí o plano de rollback seria essencialmente documental como a gente faz forward. E aí eu me pergunto se isso deveria residir. Aí é é que tem implementações que talvez não sejam forward, né? Tipo, porque sei lá, se eu fiz uma migration que não é retrocompatível, eu não deveria fazer, mas se eu eventualmente fiz uma migration que não é retrocompatível, eu não posso simplesmente dar um rollback, ou mesmo não posso simplesmente dar um roll for, eu vou precisar ter algum tipo de ajuste eh na próxima  
**Rodrigo Silva De Carvalho:** É, em teoria isso deveria estar previsto no plano de RBEC,  
**Rafael Leonardo:** versão. Ex. Não. Exato. E aí,  
**Rodrigo Silva De Carvalho:** né?  
   
 

### 00:26:13

   
**Rafael Leonardo:** nesse sentido, para essa implementação específica, eu preciso de um plano de rback diferente.  
**Rodrigo Silva De Carvalho:** Sim.  
**Rafael Leonardo:** E aí, essencialmente o plano de Hback vai ser muito parecido em toda alteração, salvo em alterações em que eu tenho alguma particularidade, como por exemplo, uma migration não retrocompatível, que, pô, de novo, uma migration deveria ser essencialmente sempre retrocompatível, mesmo quando colocando uma breaking change no ar, mas às vezes não dá para fazer.  
**Rodrigo Silva De Carvalho:** É assim, talvez estejamos sendo preciosistas demais, mas se a gente cai numa auditoria aqui, que que acontece? O cara vai nos questionar, tá? Você colocou o artefato B em produção. Legal. Seu plano de Robback era você fazer um commite pra frente. Tudo bem, mas como é que como é que vocês garantem que o o commit que foi pra frente é o código que já estava em PRD? Se a gente chegar nessa informação, se ela for auditável dessa maneira, eu não vejo o  
**Rafael Leonardo:** Tá boa.  
**Rodrigo Silva De Carvalho:** problema.  
**Rafael Leonardo:** É assim, isso a gente consegue garantir via branch protection rule e audit event no gitub, porque eu gero um evento quando rola um bypass de de branch protection rule e a gente tem branch protection rle que conibe comite na default branch a nível de organization.  
   
 

### 00:27:28

   
**Rafael Leonardo:** Então virtualmente iso é inviolável. eh, salvo para pessoas específicas, tipo, sei lá, acho que pro Auréli e pros anão, basicamente, eh, que a gente pode rever no contexto da BSP, mas a ideia é justamente para que se eventualmente a gente precisa fazer um rollback ou r for eh, em uma situação muito emergencial e caótica, a gente tem pessoas que consigam. Dito isso, eh, por que que eu perguntei? Porque tanto lidar com bom iso sem contexto é outra coisa. Lidar com plano de rollback, garantir que as pessoas pensem nisso a cada nova implementação. Pode ser um um pode ser duas coisas. ou pode ser um documento que reside no projeto e que eu garanto que você não vai seguir se esse documento não existe no projeto. E aí no dia zero eu vou forçar que todos os projetos da BSP tenham um projeto tipo tem um arquivo tipo rbackplan. MD. Cara, se você não tem esse arquivo, você não faz deploy. Eu essencialmente posso até validar o conteúdo dele para dizer se faz sentido ou não. E ele essencialmente vai ser igual entre todos os projetos. Eh, mas isso reduziria a carga cognitiva paraa pessoa desenvolvedora a cada resolve o problema de ter um plano de rback por eh para cada PRD, mas isso essencialmente não resolve o problema de fazer as pessoas pensarem em como é o plano de RBC, porque ela vai ver isso uma vez e depois nunca mais.  
   
 

### 00:29:07

   
**Rafael Leonardo:** Segunda opção,  
**Rodrigo Silva De Carvalho:** Eh,  
**Rafael Leonardo:** eh, eu posso tornar o campo de o processo de rollback um campo obrigatório do da  
**Rodrigo Silva De Carvalho:** Ja.  
**Rafael Leonardo:** descrição do P request. E aí todo por request você vai ter que ir lá e preencher qual que é o campo, o o plano de RBAC para aquela mudança. Isso gera mais fricção pra pessoa desenvolvedora que vai ter que preencher a mesma coisa toda vez,  
**Rodrigo Silva De Carvalho:** Eu  
**Rafael Leonardo:** mas ao mesmo tempo, putz, eh, gera uma responsabilidade tanto pra pessoa desenvolvedora de pensar no que ela tá colocando lá para não simplesmente fazer copy paste e pra pessoa gestora que aprovou o rolê lá no passo set que eventualmente foi conivente com plano de rback que não era condizente com tipo de de mudança.  
**Rodrigo Silva De Carvalho:** eu eu gosto da ideia da gente ter o arquivo. Vou já com a premissa do que é o plano de RBEC. Acho que isso tira de fato a carga cognitiva do dev que vai subir a mudança. Eh, se a gente conseguisse garantir que ele não vai conseguir submeter um comite por cima e e lançar isso paraa frente, acho que a gente resolve.  
**Rafael Leonardo:** Dá para fazer via enforcing de code, tipo, eu tenho grupo específico no GitHub, eh, sei lá, Senior Leadership DSP, por exemplo.  
   
 

### 00:30:21

   
**Rafael Leonardo:** E aí a gente cria uma convenção de grupo Senior Leadership, porque se alguns contextos se aplica projetos da Fintec que são sensíveis também. Eh, principalmente agora que a gente tá lidando com aquele rolê de tier scoring, de aplicação e tal, eh, para que arquivos específicos tenham um coderner dedicado. Então, pro arquivo de de eh de revert planback plan, enfim, eh para esse para esse arquivo eu vou requerer um codeer diferente, porque aí quando rolar um request mexendo nesse arquivo, cara, ele não vai seguir se aquele codeer não revisar. Eh, pô, isso tecnicamente é mais fácil de fazer. Bom, não é mais fácil, mas tecnicamente eh, é mais fácil se no contexto do P request analyzer de garantia que tá acontecendo e do GitHub que tá acontecendo, se isso ficar no próprio GitHub, daí dá para fazer.  
**Rodrigo Silva De Carvalho:** Boa, boa. Então, acho que assim, a gente consegue de fato cercar aqui em todos os aspectos, porque se a gente tem obrigatoriamente para colocar uma requisição, um artefato novo em PRD, abrir essa essa essa PR com formato de requisição de mudança, certo? E aí ali acho que no analis ideal é que a gente conseguisse ver tudo que tá subindo.  
**Rafael Leonardo:** M.  
**Rodrigo Silva De Carvalho:** Sei como é que a gente ia compor isso para ficar legível e e auditável, tá?  
   
 

### 00:31:44

   
**Rodrigo Silva De Carvalho:** Essa é só a minha preocupação, mas que o cara pode estar subindo quatro, cinco cards ao mesmo tempo na mesma mudança. Então, pode ser que isso gereão. eh garante que ele não vai simplesmente submeter esse pacote para PRD sem as aprovações necessárias, que o plano de Robec vai estar previsto lá, que seja um comit paraa frente, como a gente falou aqui. Bacana, isso funciona. Eh, e aí acho que a gente já cobriu, né? que ele não vai conseguir fazer nenhum mergem na master se não estiver vinculada a uma requisição de mudança. Então ele vai conseguir submeter um PR por cima de uma mudança que o ambiente tá instável, por exemplo.  
**Rafael Leonardo:** F. Eh, putz. Daí e tem até um ponto que eu adicionei aqui que adiciona alguma fricção, mas que, enfim, de certa forma, eh, não tanta, que é tendo um arquivo de Hback Plan com codeer dedicado, eh, e aí eu garanto que só pessoas específicas conseguem rever o plano de RBEC. Eh, a gente pode ter um PR template default que, enfim, reflete o que deveria ser a estrutura de gestão de mudanças para esses projetos. Eu consigo de novo enforçar isso via request analyzer, tipo enforçar via request analyzer que qualquer repositório dentro do organization creditas acd no gitub e utilizem um outro PR template ao invés do PR template default, tipo, beleza,  
   
 

### 00:33:08

   
**Rodrigo Silva De Carvalho:** Boa.  
**Rafael Leonardo:** dá para fazer. Eh, e aí dá para colocar um item de checklist no PR template eh, sobre eh o arquivo, o hback plan de escrito nesse arquivo aqui, se aplica esse a a essa PR, se não você eh tipo especifique na sessão plano de rollback opcional do request. Aí, e aí, pô, se a pessoa ou a pessoa marca um ou a pessoa preenche o outro, serem eh serem dinâmicas mutuamente exclusivas, tipo, ou eu descrevo o plano de rollback dedicado para isso aqui, que é útil pro caso de uma migration não retrocompatível.  
**Rodrigo Silva De Carvalho:** Mhm.  
**Rafael Leonardo:** Eh, mas ao mesmo tempo, pô, não preciso preencher aquilo se eu marquei que eh plan se aplica para esse caso aqui, só tem que ter responsabilidade, né, para, enfim, de fato tudo conhecer o plano de rollback daquele projeto. Eh,  
**Rodrigo Silva De Carvalho:** Sì.  
**Rafael Leonardo:** dá para fazer isso. Deixa eu marcar aqui for na SCD. E aí, eh, tem coisas que eu percebi aqui que me chamaram atenção. Você pode voltar no slide agora? Sim, anterior, Jinha, por favor. Boa. Eh, pô, esse primeira coisa assim, se lance de distribuição de PR baseado em label, eh, a gente pode enforçar no contexto da SCD o uso de conventional commit, se fizer sentido.  
   
 

### 00:34:37

   
**Rafael Leonardo:** Eh, só tipo, eh, você comentou que às vezes a galera chipa mais de uma alteração dentro de uma mesma PR. Nesse contexto, assim, tem um aspecto cultural que a gente precisaria adaptar, que é isso não deveria acontecer. Eh, essencialmente, se acontecer, a gente pelo menos deveria eh referenciar todas as giraxos que tão eh e eu não sei se isso acontece hoje.  
**Rodrigo Silva De Carvalho:** dentro daquele pacote.  
**Rafael Leonardo:** Exatamente.  
**Rodrigo Silva De Carvalho:** honestamente não  
**Rafael Leonardo:** É porque daí e daí o lance de ter uma camada adicional de  
**Rodrigo Silva De Carvalho:** acontece.  
**Rafael Leonardo:** revisão, no caso do gestor ajudaria a coibir isso assim de tipo eh só que aí você acaba aumentando a carga cognitiva pro gestor que vai revisar aquilo de ter contexto sobre o projeto, sobre o domínio, sobre a linguagem para conseguir avaliar se as mudanças que estão ali de fato tão condizentes com o que tá sendo mudado. Eh, e aí, enfim, abrir a a a iso do gira e ter a disciplina de olhar e falar: "p\*\*\*\*, não, isso daqui tá corretamente preenchido, faz sentido e vai filhão. Então, não, ó, isso daqui não tá preenchido, então eu não vou aprovar." Eh, mas tem um aspecto de ou de mudança cultural do ponto de vista de quem tá abrindo a PRD, eh, ou de abdição de carga cognitiva para quem tá sendo esse gatekeeper, digamos assim, que vai revisitar se, eh, se a mudança é atômica em relação a a a Ixudo do  
   
 

### 00:36:08

   
**Rafael Leonardo:** Gira que tá sendo linkcada e se a ISO do Gira tem o contexto necessário que ela deveria ter. Mas assim, fora isso, cara, eu consigo garantir que entre entre um approve e outro da pessoa que do gestor, no caso, que não vai ter comit subsequente. Consigo garantir, por exemplo, uma branch protection rule default para CD, eh, de novo, só pro domínio da CD, mas que essencialmente deveria ser extensível, garantindo que a gente vai requerer reviews sempre no comitado,  
**Rodrigo Silva De Carvalho:** Угуm.  
**Rafael Leonardo:** porque, pô, daí tem projeto que eh aceita comits sem dar dism de review, que furaria isso aqui, assim, acho que é essencial que a gente seja eh dê esse passo a mais de restrição no contexto dessa cedena. Dá para  
**Rodrigo Silva De Carvalho:** Eh,  
**Rafael Leonardo:** fazer.  
**Rodrigo Silva De Carvalho:** eu acho que a gente pode exercitar essa questão do vínculo da da Ixugira dentro do PR. Eh, preciso entender como é que tá sendo a prática dentro dos times, assim também, como é que eles estão, qual que é essa dinâmica dotada hoje. Eu confesso que eu teria que dar um dip lá para entender, porque eu não sei se eles eles abrem per subsequentes, sabe? Eu vou merergeando à medida que eu vou concluindo cada eixo gira e depois eu faço um PR só com uma porrada de arquivo para pra mudança que vai pra Prod.  
   
 

### 00:37:31

   
**Rodrigo Silva De Carvalho:** Mas aí nada que a gente não consiga eh culturar as pessoas a Se tem cinco cartas para subir, abre cinco mudanças, já que o processo é agora um processo mais  
**Rafael Leonardo:** É,  
**Rodrigo Silva De Carvalho:** fluido.  
**Rafael Leonardo:** e aí talvez até faça sentido mudar de git para trend based development, porque daí acaba facilitando.  
**Rodrigo Silva De Carvalho:** É porque hoje é um real train, basicamente vai tudo.  
**Rafael Leonardo:** Exatamente. Exatamente. Eh, e aí tem uma outra coisa que eu anotei aqui que é o não uso de conventional commit. Putz, se for algo que faz sentido, eh, dá para enforçar o Gapu Request Analyer também. Eu tinha quase certeza que isso já tá, me chamou atenção eh os perros que tão sem label, confesso, porque se a gente enforça o uso de conventional commit, perres cuja o título não é eh minimamente compatível deveriam ser negados.  
**Rodrigo Silva De Carvalho:** O que a gente usa alguma coisa hoje aqui?  
**Rafael Leonardo:** Eh,  
**Rodrigo Silva De Carvalho:** Algum link da vida para  
**Rafael Leonardo:** a gente usa,  
**Rodrigo Silva De Carvalho:** isso?  
**Rafael Leonardo:** tem uma que é o o request analyzer, que ela roda em todo PR, ela é um stop check required por organization inteira. E aí se alguma das validações que ela faz falhar,  
**Rodrigo Silva De Carvalho:** Uhum.  
   
 

### 00:38:34

   
**Rafael Leonardo:** o PR não segue. Simples assim. Um dos eh a gente tem uma convenção que é títulos de PR deveram seguir aquela aquela literatura do conventional commit. Então, p\*\*\*\*, ter o prefixo refector, o prefixo fixo, o prefixo fit, enfim, de acordo com que aquele E aí se você não tá usando conventional commit, tipo, o tipo do commit do PR, dois pontos e aí uma breve descrição do que o que tá sendo, eh, você não segue e se você tem coisas que estão sem label aqui  
**Rodrigo Silva De Carvalho:** Entendi.  
**Rafael Leonardo:** e p\*\*\*\*, commissions, 97% é muita coisa, eh, significa que essa validação não foi aplicada. Nesses casos eu marquei um uma oportunidade de revisão nisso aqui, porque isso deveria estar sendo enforcer, mas tem RFC sobre isso, tipo, é algo que ela deveria tá gerando zero dúvida para pra engenharia, mas eh mas mas oportunidade também. E aí sobre o lance de isicho sem contexto, eh, assim, acho que num primeiro momento, eh, a alternativa que vai fazer com que a gente saia mais rápido do outro lado e eh a gente a gente delegar isso pra pessoa que tá lá no passo sete sendo responsável pela aprovação e aí clica no eixo do gira e vê como é que tá o contexto. Mas se se tipo como um próximo passo, eh, dado que a, pô, a BSP tem um nível de requisito maior em relação à governança, cara, a gente já queria testar o uso de IA para fazer esse tipo de validação.  
   
 

### 00:40:15

   
**Rafael Leonardo:** Eh, e a gente consegue acelerar isso no backlog, assim, minimamente e eh fazer uma validação e aí garantir que a gente tem um status cheque sobre isso, que te diz se o se o o a descrição do PR e as se a descrição do PR e as alterações que estão sendo feitas são estão condizentes, porque, pô, eu posso, sei lá, falei que a na descrição do PR que eu tava adicionando a feature a, mas Eu mexi na feature B, C e não documentei isso. Eh, enfim, a gente tava olhando para eh quebrar a validação e aí forçar a pessoa a ajustar a descrição se ela eventualmente fizer isso, viac. E a gente tava pensando em ver se a descrição do PR, que é uma segunda camada de de enforcement, faz sentido com as issos do gira que tão resolve só tem, enfim, relação, não necessariamente resolve, mas resolve um pedaço das issas do gira que estão sendo referenciadas, caso seja, porque daí, cara, eu criei uma dupla validação que serve que é mutuamente exclusiva eh e complementar mutualmente exclusiva não, que é complementar a aprovação do gestor, porque, tipo, Se o se a pessoa desenvolvedora não preencheu a PR corretamente a descrição, seja porque a ISO não tá refinada, ou seja, porque a descrição não bate com alteração, pô, eu quebro a validação, o gestor nem precisa revisar, porque, cara, enquanto não passa no C request analyzer, não faz sentido o gestor revisar e depois que passa,  
   
 

### 00:41:47

   
**Rodrigo Silva De Carvalho:** Uhum.  
**Rafael Leonardo:** daí o gestor vai e revisa, porque se o gestor vem e revisa antes, ele tá sendo conivente com uma alteração que não vai passar pra frente. Ele nem  
**Rodrigo Silva De Carvalho:** Não. E aí a aprovação do gestor aqui é mais a nível de comunicação e impacto de negócio do  
**Rafael Leonardo:** precisava.  
**Rodrigo Silva De Carvalho:** que necessariamente uma revisão se o PR tá condizente com a história que tá escrita, entendeu?  
**Rafael Leonardo:** Exato. E aí a gente delega para algo que a gente não tava olhando para fazer agora, porque depende de integração com o time de MLE.  
**Rodrigo Silva De Carvalho:** Eu  
**Rafael Leonardo:** E aí, putz, como a gente começou a dar uns tapas recentes no request analyzer por conta do modelo de classificação scoring, a gente tá começando a molhar o pé nisso. Mas eh, putz, se vocês toparem beta tester, já tenho eh já tenho já tenho justificativa para priorizar.  
**Rodrigo Silva De Carvalho:** acho que vale sim. Eu gostaria, inclusive, eu só tenho, eu não sei se a Júlia falou aqui, mas tem um ponto que a gente tem um deadline, né? Esse esse processo aqui tem que tá em pé até o final de  
**Julia Campos Torres Lage:** Eh,  
**Rodrigo Silva De Carvalho:** junho.  
**Rafael Leonardo:** Tá bom. Eh, não dá para fazer revisão automática,  
   
 

### 00:42:49

   
**Julia Campos Torres Lage:** verdade.  
**Rafael Leonardo:** mas dá para garantir o restante.  
**Julia Campos Torres Lage:** Bom, eh, deixa eu ver aqui só para ver se eu entendi.  
**Rodrigo Silva De Carvalho:** Beleza.  
**Julia Campos Torres Lage:** Então, eh, né, a gente entende que é super viável fazer pelo Git Ruben na live. Eh, e aí a gente tá considerando então fazer essa essa modificação de melhorias, considerando acreditos como um todo, né, e não só olhando para SCD. É isso mesmo, né,  
**Rafael Leonardo:** Eh num primeiro momento focado n CD,  
**Julia Campos Torres Lage:** R?  
**Rafael Leonardo:** porque a gente tá aumentando o nível de controle. E aí, cara, fazer isso na acredito, eu no mínimo ia precisar de uma RFC e no caso de readequação assim. E aí,  
**Julia Campos Torres Lage:** Beleza.  
**Rafael Leonardo:** mas ao mesmo tempo, eh, a gente faz isso no P request Analyer, que é um componente compartilhado, a gente não distorce o nosso processo de gestão de mudanças atual, ele continua exatamente igual do ponto de vista do regulador. Eh, talvez com a nota de que específic eh além desses requisitos aqui, que é o que é aplicável para critas inteiro, a gente tem esses outros requisitos que também são validados. Eh, e aí, putz, uma vez isso estando rodando na BSP, sem problema e tal, a gente ganhando maturidade operacional, daí a gente rola pro restante da firma e aumenta o grau de maturidade do processo como um  
   
 

### 00:44:17

   
**Idamar Bochnia:** E Rafa, nesse boto que você trouxe,  
**Rafael Leonardo:** todo.  
**Idamar Bochnia:** acho que é super interessante que o Rômulo sempre fala isso mesmo. E a gente olhando comomerado prudencial e olhando um IPO lá na frente, a gente ganha muito.  
**Rafael Leonardo:** É, é isso, assim, tipo, pô, seria muito bom resolver só o problema da BSP, mas cara, se dá para reaproveitar um componente que já é cross e putz, tá conectado em todo o GitHub e não só naquilo que tem workload na Amazon, por exemplo, se a gente padroniza o ciclo de desenvolvimento como um todo, né, independente de onde tá sendo em Tribes, se aplica minuto, por exemplo.  
**Rodrigo Silva De Carvalho:** É,  
**Julia Campos Torres Lage:** Eh,  
**Rodrigo Silva De Carvalho:** essa era a provocação.  
**Rafael Leonardo:** Então,  
**Rodrigo Silva De Carvalho:** começar por por pela ECD e tentar criar um processo que fosse agnóstico, né? A gente pudesse roloutar para para os  
**Idamar Bochnia:** Não.  
**Rafael Leonardo:** perfeito.  
**Rodrigo Silva De Carvalho:** demais.  
**Idamar Bochnia:** Ha.  
**Rafael Leonardo:** Eh, cara, achei sugestão de próximos passos aqui.  
**Julia Campos Torres Lage:** Isso  
**Rafael Leonardo:** A gente, eh, se você quiser, Julinho, eu, minhas notas estão péssimas, mas eu compartilho elas com você. Eh, você não gareta que você vai entender.  
   
 

### 00:45:16

   
**Julia Campos Torres Lage:** por favor.  
**Rafael Leonardo:** Bom, você vai conseguir entender porque tá em plen português assim e não foi escrito à mão. Então, beleza, mas que elas vão fazer sentido é outra coisa. E aí, putz, a gente já tem um canal sobre sobre isso. Acho que próximos próximos passos e a gente falou sobre a lógica do plano de rollback, plano de de r forward da arquivo dedicado versus PR, eh, request template com checks, mutuaments. Eh, pô, isso é uma coisa que vai precisar acontecer no P request analyzer. A outra coisa que vai precisar acontecer no P request analyzer, eh, não, na verdade é só isso. E aí tem a tem a mudança no codeer, que aí, enfim, a gente vai ter que adicionar um codeer específico para um arquivo que é o de HBC plan e o de P request template para garantir que ele não seja mudado e eu eventualmente consiga baixar a barra daquilo que eu tô validando. Eh, isso é um novo componente que curiosamente a gente tá subindo agora em Foundation, que vai ajudar a gente a governar. Eh, inclusive, Mateus, eu preciso que você e o time de APSEC participe na semana que vem do D do, tá? hoje, beleza, eu mandei em cima da hora, mas semana que vem não. Eh, porque a gente tá colocando um componente no ar para governar rules do GitHub eh, como código e a gente já usa, como isso está acontecendo agora, a gente já usa a BSP como como piloto.  
   
 

### 00:46:50

   
**Rafael Leonardo:** Eh, enfim, isso ajuda a segmentar as coisas. Ah, preciso ver porque que conventional commit não tá funcionando. E branch protection rule, tipo, garantir dismiz no próximo push. eh e todas aquelas paradas que a gente comentou, eh, um codowner dedicado em todos os em todos os projetos da BSP, eh, que vai tá sendo garantido pelo Safe Sings, eh, mas com cross check por parte do com approve necessário por parte do purcash  
**Rodrigo Silva De Carvalho:** Угуm.  
**Rafael Leonardo:** analyzer. Então ele também validando isso. E daí acho que o único ponto que ficou pro Rodrigo na real era validar com o time como é que a galera tá fazendo em relação a rolout pra produção, se a galera táando diversas features em uma alteração só porque isso pode ter impacto ou na cultura do time ou no processo de de release para produção, que também impacta na cultura do  
**Rodrigo Silva De Carvalho:** Beleza, cominado.  
**Julia Campos Torres Lage:** Beleza.  
**Rafael Leonardo:** E aí o Ariel, eh, pô, para não dizer que ele passou ileso, ele vê o lance da automação lá fechar automaticamente os cards depois  
**Julia Campos Torres Lage:** Eu ia comentar isso agora,  
**Rafael Leonardo:** Да.  
**Julia Campos Torres Lage:** se tava OK eh para você a gente fazer essa parte de encerrar aquele cards automáticos que ele atualmente ficou no limbo e aí acho que ajuda todos nós se a automação já jogar lá as informações do BR mediado  
   
 

### 00:48:23

   
**Rodrigo Silva De Carvalho:** É excelente oportunidade para tentar amarrar o aixo gira com o PR que foi feito. Se não tiver o vínculo, a gente não encerra a tesque no gira. E aí precisamos criar uma forma de comunicar que não que não foi que não foi  
**Ariel Kauan:** Boa, boa. É, a gente pode fechar tudo que for ligado primeiro,  
**Rodrigo Silva De Carvalho:** vinculado.  
**Ariel Kauan:** né, já para deixar tudo fechadinho.  
**Julia Campos Torres Lage:** Uhum.  
**Ariel Kauan:** E aí depois que que for desenvolvido esse restante,  
**Julia Campos Torres Lage:** Sim.  
**Ariel Kauan:** aí a gente pode aplicar essa regra condicional dele validar se tem itens vinculado para poder fechar. para mim. Tá certo.  
**Julia Campos Torres Lage:** Beleza. Ah, se você quiser compartilhar suas anotações super descritivas comigo, ótimo. Depois eu vou ver também o resumo aqui da reunião, mas pra gente ter atualizado e acompanhar aí e assim, né? Eh, acho que você tá com a maioria dos próximos passos, mas qualquer coisa você chama. a gente se ajuda aqui para poder eh implementar essas melhorias aí. Eu acho que é um ganho para todo mundo. Deixou.  
**Rodrigo Silva De Carvalho:** Maravilha.  
**Julia Campos Torres Lage:** É isso.  
   
 

### 00:49:36

   
**Julia Campos Torres Lage:** Então,  
**Rodrigo Silva De Carvalho:** Você foi otimista nos seus 30 minutos,  
**Julia Campos Torres Lage:** pessoal, muito,  
**Rodrigo Silva De Carvalho:** hein?  
**Julia Campos Torres Lage:** Olha,  
**Rodrigo Silva De Carvalho:** Pegou,  
**Julia Campos Torres Lage:** então eu fui otimista e respeitosa  
**Rodrigo Silva De Carvalho:** pegou dois caras que gostam de falar bastante aqui,  
**Julia Campos Torres Lage:** porque eu fui otimista e respeitosa porque as  
**Rodrigo Silva De Carvalho:** eu e o Rafael.  
**Rafael Leonardo:** Pois é,  
**Rodrigo Silva De Carvalho:** Tá.  
**Rafael Leonardo:** cara.  
**Julia Campos Torres Lage:** agendas estavam complexas, mas aí eu fui agraciada com o aceite do Rafa e do Zanó.  
**Rafael Leonardo:** Pô, mas já não foi clickbait,  
**Julia Campos Torres Lage:** Aí não,  
**Rafael Leonardo:** você viu, né?  
**Rodrigo Silva De Carvalho:** Угу.  
**Julia Campos Torres Lage:** eu quando eu vi o seu, meu coração ficou assim tranquilo. Aí veio dele também. Eu falei: "Esse assunto é muito importante. Boa,  
**Matheus Albarello:** Show de bola, eu fiquei quietinho aqui porque hoje acho que a galera tava tava fiada  
**Julia Campos Torres Lage:** legal".  
**Matheus Albarello:** aí, mas eu já tinha falado com o Rafa, né, que a gente ia precisar da ajuda dele aqui nesse tema. Eh, legal, Rafa. É importantíssima a tua participação aí pra gente conseguir evoluir isso, né?  
   
 

### 00:50:29

   
**Matheus Albarello:** A gente realmente na última conversa tinha travado ali no tema de encontrar uma alternativa técnica de ter aprovação da Gemmud lá no Gira, né, ou aprovação ou não, né, ou negação da Gemud. E e um vínculo disso com a minha PR lá no GitHub, né, no enfim, na pipeline, né, porque eu posso ter reprovado o GMUT e alguém ir lá aprovar o PR, entende?  
**Rafael Leonardo:** É, e aí nesse caso assim até daria para chegar nisso, eh, mexendo no PQU Analyzer. por exemplo, fazendo com que,  
**Matheus Albarello:** Угуm.  
**Rafael Leonardo:** putz, o board de gemmude tenha etapas de transição e aí eu tenho uma etapa de aprovada e isso desbloqueia o request. Qual que é o problema disso? É que se você der um aprovado lá na GMU, porque você olhou a request agora e a pessoa foi deu um push de um commit que muda completamente o conteúdo do request, você já provou a Gemud. E aí, tipo, putz,  
**Matheus Albarello:** Ла.  
**Julia Campos Torres Lage:** Bom,  
**Rafael Leonardo:** você acaba tendo que lidar com gestão de estado de qual foi o código que eu aprovei quando o GitHub já faz isso de forma nativa.  
**Rodrigo Silva De Carvalho:** F.  
**Julia Campos Torres Lage:** legal. É, eu tenho uma última dúvida que me surgiu aqui.  
   
 

### 00:51:41

   
**Julia Campos Torres Lage:** Aqui a gente tá eh eu entendo que quando a gente tá falando de melhorias ali dentro do Renalizando primeiramente o obd, a gente tá considerando eh no modelo que já acontece hoje para cada tipo de mudança, né? Não planejada, planejada e emergencial. Tô fazendo essa pergunta só porque eu pensei que num contexto que o Mateus trouxe na última reunião que era pensando em casos de exceção, assim, uma mudança que não deveria passar por esse fluxo todo por algum motivo.  
**Rafael Leonardo:** Eu  
**Julia Campos Torres Lage:** Eh, eu entendo que mudanças emergenciais já não estejam configuradas para esse trâmite todo de aprovações e afins, porque são acontecem de forma emergentes, mas só para garantir que a gente tá olhando para isso.  
**Rafael Leonardo:** tinha entendido que a gente seguiria com aprovação de liderança para todas as mudanças.  
**Rodrigo Silva De Carvalho:** É, eu tinha pensado assim também.  
**Julia Campos Torres Lage:** É, não, eu entendo que sim, tá? O meu cheque é mais no sentido de hoje mudanças emergenciais também tem esse esse fluxo complexo ou a  
**Matheus Albarello:** O que o que é liderança? Um red vai ter que aprovar todas as  
**Julia Campos Torres Lage:** gente  
**Matheus Albarello:** pernas.  
**Rafael Leonardo:** Eh, a gente pode definir isso num momento posterior, tipo,  
   
 

### 00:52:59

   
**Julia Campos Torres Lage:** tá tá  
**Rafael Leonardo:** te entrego um grupo no GitHub e você me fala quem pode estar ou te entrego dois grupos, tipo, eh, sei lá,  
**Matheus Albarello:** Uhum.  
**Rafael Leonardo:** BSP Leadership, BSP senior leadership, e aí você me diz quem deveria estar em cada um deles e o que que cada um deveria provar. Fazer as duas  
**Julia Campos Torres Lage:** Beleza. M.  
**Matheus Albarello:** Porque qual que foi a minha preocupação na última agenda,  
**Rafael Leonardo:** funcionam.  
**Matheus Albarello:** Rafa? Aqui em especial que eu a Julinha saiu da agenda e buscou essas informações, né, da gente pegar um um número médio de PRs nesse escopo de scd, tá? E cara, hoje a média que a gente chegou ali na linha é na casa dos 150 meses, né? Isso é um volume bem alto,  
**Julia Campos Torres Lage:** Isso. Ja.  
**Matheus Albarello:** né? Tipo, se a gente pensar que talvez a gente vai ter só poucas pessoas aprovando aqui no contexto SCD, né? Put, 150 PRS no mês é uma coisa bem bem agressiva. A gente tá falando de várias e várias no dia, né? Muitas, né?  
   
 

### 00:53:54

   
**Matheus Albarello:** E a gente não quer criar um gargalo aqui, né? daqui a pouco colocar o, sei lá, a Julinha, colocar o Mateus, colocar o Rafa. Não sei quem são as pessoas, tô dando exemplos, tá? Mas colocar algum uma liderança, vou dizer o Rodrigo, por exemplo. Ah, o Rodrigo vai ser o aprovador das PS, o Rodrigo vai se tornar um gargalo e aí eu quero subir uma PR. Eu não sei se isso acontece aqui, tá? Corre se eu tiver errado, mas sei lá, tem uma PR para rodar sábado, 6 da tarde, 8 da noite. O Rodrigo não tá. Putz, ferrou, né?  
**Idamar Bochnia:** Ok.  
**Matheus Albarello:** Origão pode ser esse cara, né, que vai tá lá. Eu tenho um hotfix para aplicar meia-noite de terça de um bo. Não dá para ser o Rodrigo que vai ser o cara que vai lá provar, por exemplo, né? A pessoa que vai est ali não se tornaram pessoa ou grupo, né? Não se se o grupo for muito pequeno, se restringe a pessoas, né?  
   
 

### 00:54:46

   
**Matheus Albarello:** E se tornar um gargalo dentro desse processo e tipo o processo de gemud engessçar a companhia de uma forma que p 150 média mesmo não é pouco, né? né? Bastante mesmo mesmo se a gente olhar só no contexto de SCD ainda é o volume significativo,  
**Rafael Leonardo:** Bom, nesse caso eu queria eh propor por um último action item,  
**Matheus Albarello:** né?  
**Rafael Leonardo:** que é que é o seguinte, imagina que a gente tem três grupos de pessoas. a gente tem o grupo de eh squad peer, tipo, tenho eu sou pleno dentro de um contexto e eu tenho outras pessoas que são pleno, junior, séor, eh, eu tenho eh o contexto, enfim, eu tenho a pessoa do e aí eu tenho duas ramificações. Eh, eu tenho leadership e aí eu tô considerando essencialmente spec lead e eu tenho senior leadership, onde eu tô considerando essencialmente manager e principal. Eh,  
**Matheus Albarello:** Boa simples.  
**Rafael Leonardo:** para cada tipo de mudança, quem pode eh quem deveria provar o quê? Tipo, para uma mudança planejada, só peer e leadership é o suficiente? Para uma mudança não planejada, senior leadership é o suficiente? Para uma mudança emergencial, só peer review ou só leadership review é o suficiente. Me diz como deveria tá.  
   
 

### 00:56:08

   
**Rafael Leonardo:** Eu enforço isso no GitHub Analyer.  
**Matheus Albarello:** Boa.  
**Julia Campos Torres Lage:** Beleza.  
**Rafael Leonardo:** E aí eu acho que vocês conseguem trocar melhor com o Rodrigo. Então definir esse essa matriz de é essencialmente como é que as coisas deveriam se conectar.  
**Matheus Albarello:** Boa.  
**Rafael Leonardo:** Eh, a gente começa com fork disso somente para CD, para BSP e daí put segue o processo de RFC, etc para roloutar isso pro restante da firma inteira. Mas enfim,  
**Rodrigo Silva De Carvalho:** É, e aí acho que tem algumas evoluções que a gente pode trazer também,  
**Matheus Albarello:** Так.  
**Rodrigo Silva De Carvalho:** a exemplo, por exemplo, scorp de time e aí sei lá, cinco mudanças com sucesso em PRD, a gente passa a fazer aprovação automática e aí se tiver um RBEC aí volta a ter aprovação. Acho que tem alguns exercícios que a gente pode fazer nesse aspecto. A emergencial, que me preocupa um pouco mais, porque se ela tá categorizada como emergencial,  
**Matheus Albarello:** Так.  
**Rodrigo Silva De Carvalho:** de fato, um BO aconteceu e aí deveria ter o crime maior de validação, mas as normais ou outros tipos que a gente identificar aqui, elas deveriam ter um pouco mais de flexibilidade. Acho que dá pra gente trabalhar nessa, fazer esse exercício.  
   
 

### 00:57:09

   
**Rafael Leonardo:** Bom, até spoiler, a gente eh tá trampando nesse momento em foundation em uma frente de observabilidade que a gente pretende no final do ano integrar dentro desse fluxo. Eh, que que acontece? A gente usa muito pouco dentro do datadog o conceito de SLO, eh, SO de jornada, enfim, principalmente dentro de de microsserviços. a gente tá começando a mapear isso, eh, levando aquele conceito deing aplicação e consideração. Então, a gente tá priorizando os contextos que são eh, mais de tiar mais baixos e com maior impacto no negócio para poder junto com os times mapear o que quais são os SLOs daquela jornada, entendendo quais metadados a gente coloca em cada um dos SLOs lá na plataforma. Porque o que que isso dá de margem pra gente?  
**Idamar Bochnia:** Ja.  
**Rafael Leonardo:** Eh, cara, eu consigo falar de eh de autoaprove baseado em error budget, tipo, putz, se se o seu SL tá lá em cima, você não tá queimando error budget, tipo, sua meta de disponibilidade é 99.5 e você tá batendo no 99.9, eh, cara, só vai autoaprove, vai, filhão. Putz, error budget começou a cair. Eh, não vai entrar não, cara. Ah, tipo, o error budget caiu muito.  
   
 

### 00:58:23

   
**Rafael Leonardo:** p\*\*\*, não planejado não, hein? eh, bateu o her budget do mês, só vai entrar determinado tipo de de alteração. a gente tá eh fazendo o trampo fundacional para que esse tipo de conversa seja possível ainda esse ano.  
**Julia Campos Torres Lage:** Boa, respondi. Acho que ficou claro. Obrigada. R. É isso. Então, pessoal, não só 30 minutos que eu vou conseguir uma hora da atenção do Rafo. Então assim, sou grata. Mas é isso, muito obrigada a todo mundo, Rodrigo aí por ter me dado apoio para as informações, Ariel por ter apoiado sobre a automação, enfim, meio na pela orientação esporte e é isso.  
**Rodrigo Silva De Carvalho:** Show.  
**Matheus Albarello:** de  
**Rodrigo Silva De Carvalho:** Tô ansioso,  
**Julia Campos Torres Lage:** Uma questão demais.  
**Rodrigo Silva De Carvalho:** tô ansioso para ver  
**Matheus Albarello:** bola.  
**Rafael Leonardo:** Bom, também eu justamente isso como roler time extensity,  
**Julia Campos Torres Lage:** Sim.  
**Rodrigo Silva De Carvalho:** funcionando.  
**Rafael Leonardo:** o que que vocês acham da gente ter um checkpoint na semana que vem, na quinta ou na sexta, para compartilhar progresso e tal,  
**Julia Campos Torres Lage:** Feito.  
**Rodrigo Silva De Carvalho:** Que vale. Tem,  
   
 

### 00:59:29

   
**Julia Campos Torres Lage:** Fechou.  
**Rodrigo Silva De Carvalho:** acho que a gente pode usar inclusive o slot da quinzenal que a gente já tinha desse tema.  
**Rafael Leonardo:** beleza?  
**Julia Campos Torres Lage:** Hum.  
**Idamar Bochnia:** É verdade.  
**Julia Campos Torres Lage:** É mesmo?  
**Rodrigo Silva De Carvalho:** Se vocês conseguirem Uhum.  
**Julia Campos Torres Lage:** Na  
**Idamar Bochnia:** El tá na agenda,  
**Julia Campos Torres Lage:** quinta.  
**Idamar Bochnia:** né?  
**Rafael Leonardo:** nessa agenda aí. Deixa eu ver.  
**Rodrigo Silva De Carvalho:** invite. Eu não sei se eu tinha aceitado.  
**Julia Campos Torres Lage:** Na quinta 5:30.  
**Rafael Leonardo:** Ah, p\*\*\*  
**Rodrigo Silva De Carvalho:** É,  
**Rafael Leonardo:** que 5:30 é justamente no meu horário de terapia, por isso que eu não participei das anteriores.  
**Rodrigo Silva De Carvalho:** se vocês quiserem puxar 5 minutos mais cedo,  
**Rafael Leonardo:** Eh,  
**Rodrigo Silva De Carvalho:** é aí cinco eu consigo. para mim tá  
**Rafael Leonardo:** boa,  
**Rodrigo Silva De Carvalho:** tranquilo.  
**Rafael Leonardo:** eh,  
**Idamar Bochnia:** Agora  
**Rafael Leonardo:** se fosse as quatro seria perfeito, mas aí eu acho que eu já tô pedindo demais.  
**Rodrigo Silva De Carvalho:** Ó, honestamente o tema é prioritário para mim,  
**Matheus Albarello:** K  
**Rodrigo Silva De Carvalho:** então eu consigo remanejar aqui o que eu  
**Julia Campos Torres Lage:** É  
**Rafael Leonardo:** Oi.  
**Rodrigo Silva De Carvalho:** preciso.  
**Matheus Albarello:** Eh, eu consigo as quatro também tenho horário livre também de  
**Julia Campos Torres Lage:** beleza.  
**Rafael Leonardo:** Ah, já é.  
**Matheus Albarello:** boa.  
**Rafael Leonardo:** Então fica bom para todo mundo, po. Aí semana que vem a gente já começa com umas  
**Julia Campos Torres Lage:** Legal.  
**Matheus Albarello:** Top demais. É, eu acho que o tema é importante.  
**Rafael Leonardo:** demo.  
**Julia Campos Torres Lage:** Maravilha.  
**Matheus Albarello:** A gente regulatório, a gente, né, tem que tá bem superalinhados aqui para que ele nasça redondo e sem impactos, né, negativos para impactos positivos.  
**Rodrigo Silva De Carvalho:** Vou vou ajustar o invite que já existe paraas 4.  
**Rafael Leonardo:** De preferência.  
**Rodrigo Silva De Carvalho:** Fechou?  
**Julia Campos Torres Lage:** Beleza,  
**Matheus Albarello:** Fechou.  
**Rodrigo Silva De Carvalho:** Então, beleza.  
**Julia Campos Torres Lage:** deixou, pessoal. Obrigadinhos.  
**Rodrigo Silva De Carvalho:** Valeu, até mais. Falou.  
**Matheus Albarello:** Valeu,  
**Rodrigo Silva De Carvalho:** M.  
**Matheus Albarello:** Té  
**Ariel Kauan:** Ciao.  
   
 

### A transcrição foi encerrada após 01:01:04

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
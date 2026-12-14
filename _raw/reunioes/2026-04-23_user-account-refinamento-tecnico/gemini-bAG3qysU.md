# ð Observações  

 abr. 23, 2026

## \[User Account\] Refinamento Técnico

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MGlhYjhsMXJ1bWg2cWtkZTZzc205dG9xZGtfMjAyNjA0MjNUMTgwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Equipe avaliou o uso de IA e definiu a modernização da vistoria com integração de iframe.  
  
**Uso estratégico de IA**  
O time validou a automação de tarefas técnicas com Claude e discutiu melhorias em histórias de usuário. A ferramenta otimizou investigações no banco de dados e a geração de relatórios semanais.  
  
**Modernização da vistoria**  
A iniciativa visa reconstruir a estrutura de vistoria com foco em autosserviço e eficiência operacional. A equipe decidiu implementar um iframe para integrar a experiência do fornecedor na jornada Creditas.  
  
**Portal e fluxos operacionais**  
O novo portal de backoffice centralizará as tarefas e automatizará a gestão de refluxos. A estratégia prioriza a integração via API para evitar retrabalho e garantir uma experiência fluida.

  
  

### Próximas etapas

  - \[Lucas Souza\] Perguntar Orquestração: Questionar time Orquestração sobre fluxo após coleta imagens vistoria. Determinar se usuário volta ao Hub ou segue próximo passo.
  - \[Erika Miwa Takahama\] Listar Melhorias: Listar melhorias front-end para fornecedores. Enviar lista, perguntar sobre possibilidade implementação.
  - \[Lucas Souza\] Solicitar Documentação: Obter documentação técnica de fornecedores. Priorizar coleta via Formalização para agilizar processo.
  - \[David Alves Pereira\] Verificar Webhook: Investigar local recebimento de webhooks. Confirmar uso inspection ou Autovist direto.
  - \[Lucas Souza\] Investigar Componente: Avaliar reuso componente inspection existente. Assegurar que nenhuma esteira atual seja impactada pela mudança.
  - \[Erika Miwa Takahama\] Compartilhar Protótipo: Compartilhar protótipo Figma com a equipe.

  
  

### Detalhes

  - **Revisão das Histórias de Usuário Criadas pelo Claude**: Lucas Souza e Thiago Kido discutiram as histórias criadas pelo Claude, concordando que as descrições estavam detalhadas e faziam sentido no geral, embora pudesse haver um ou outro detalhe a ser ajustado. Thiago Kido observou que a quebra das histórias foi feita corretamente e que as descrições estavam mais bem elaboradas do que o material anterior.
  - **Utilização do Claude e Testes Futuros**: Lucas Souza mencionou que estava gravando todas as vistorias e usando o Claude ou o Faton para processar o conteúdo, planejando utilizá-los para quebrar futuras tarefas. Thiago Kido indicou que a licença do Claude foi liberada e Lucas Souza relatou estar "fritando" o Claude em diversas tarefas, como investigar a base de dados para metrificar entradas sem nome em Person V2.
  - **Casos de Uso do Claude e Geração de Relatórios**: Lucas Souza detalhou que o Claude executou com sucesso a tarefa de vasculhar o banco de dados e quantificar a porcentagem de pessoas sem nome no V2 (10%), evitando uma tarefa para a equipe. Além disso, Lucas Souza configurou o Claude para acessar discussões e \*pull requests\* do Git, gerando resumos semanais (toda sexta-feira) em linguagem natural para relatórios executivos.
  - **Uso do Claude em Contextos Técnicos e Melhoria da Compreensão**: Lucas Souza explicou que tem usado o Claude para traduzir discussões técnicas complexas em uma linguagem mais acessível para eles mesmos ou para outras pessoas. Um exemplo foi dado em que o Claude explicou o que estava sendo mudado em uma discussão, o que ajudou Lucas Souza a entender rapidamente o contexto.
  - **Início da Discussão sobre a Iniciativa de Vistoria**: Erika Miwa Takahama se juntou à reunião e iniciou a apresentação dos avanços do projeto de vistoria, compartilhando a tela para mostrar o Miro e o Figma. Lucas Souza solicitou que o Faton fosse usado para tomar notas da reunião.
  - **Contexto e Objetivos da Iniciativa de Vistoria**: Lucas Souza forneceu um contexto para a iniciativa de vistoria, que visa reconstruir a estrutura de vistoria, atualmente baseada no \*core code\*, e trazê-la para a nova estrutura de \*assets\* da Creditas. Os dois principais objetivos são maximizar o autosserviço para o cliente e criar uma experiência mais eficiente para os agentes (\*agentic experience\*) e a equipe de formalização no \*backoffice\*.
  - **Mapeamento da Jornada Atual de Vistoria**: Lucas Souza descreveu o fluxo manual e cheio de atritos da vistoria atual, que começa com o cliente recebendo um link por SMS e acessando um portal de parceiro para a captura de imagens. As imagens são enviadas para a plataforma do fornecedor, onde a equipe de formalização faz a análise, define o fluxo (aprova ou refluxo), copia o laudo e finaliza a aprovação no portal MDO.
  - **Pilares de Modernização e Experiência do Usuário**: Os pilares da modernização incluem modularidade, autosserviço e operação \*agentic\*. A modularidade visa um componente agnóstico que possa ser inserido em qualquer etapa da jornada, e o autosserviço se concentra em melhorar a experiência do cliente, que hoje só consegue fazer o envio inicial das fotos. A experiência \*agentic\* será abordada no novo portal de operações, focando inicialmente na experiência do time de formalização.
  - **Próximas Etapas e Complexidade da Entrega**: Após mapear a jornada com a operação e conversar com dois fornecedores, o foco atual é o mapeamento e o desenho da solução para o componente do cliente e o portal de operações. Lucas Souza enfatizou que a entrega completa só será concluída com o lançamento dessas duas partes simultaneamente, exigindo cautela no \*Discovery\* para evitar retrabalho.
  - **Melhorias no Autosserviço e Comunicação Automática**: Thiago Kido questionou sobre as limitações do autosserviço atual, e Lucas Souza esclareceu que o foco é melhorar a comunicação automática com o cliente. O autosserviço ideal permitiria ao cliente saber de imediato se uma foto é inválida e dar-lhes a capacidade de corrigi-la (trocando a foto ou fazendo um vídeo 360) sem depender da análise do time de formalização.
  - **\*\*Soluções Propostas para Captura de Fotos e \*Backoffice\*\*\***: Erika Miwa Takahama apresentou as soluções para a captura de fotos e para a automação do \*backoffice\*, que atualmente envolve a análise manual da vistoria pela equipe interna. As opções de captura incluíam manter o link externo (descartado), usar um iframe com o fornecedor na experiência Creditas, construir um \*front\* próprio usando API ou integrar um novo fornecedor (Nimblu).
  - **\*\*Decisão e Soluções para Integração e \*Backoffice\*\*\***: A equipe decidiu, para a primeira versão, seguir com a utilização do \*iframe\* para incorporar a experiência do fornecedor (Autovist e Planetum) na jornada Creditas, o que foi confirmado como viável por ambos os fornecedores. Para o \*backoffice\*, a nova fornecedora Nimblu é promissora por oferecer análise com IA, detectando avarias, lendo placas e chassis, o que poderia automatizar a análise manual.
  - **Automatização de Tarefas e Refluxo**: A equipe listou soluções para o \*backoffice\* que não dependem da Nimblu, incluindo a integração com a API dos parceiros para criar tarefas no portal de operações, alertando os analistas sobre novas vistorias (o que hoje é manual). Outras automações propostas incluem o refluxo de chassi e vídeo 360, que hoje dependem da comunicação manual de um consultor para o cliente final.
  - **Integração de Informações e Definição da Primeira Versão**: David Alves Pereira e Lucas Souza esclareceram que a validação das informações do veículo no portal dos parceiros com o CRIO deve ser automatizada, em vez de manual, e o CRIO deve apenas mostrar se a vistoria foi aprovada ou reprovada. A primeira versão do projeto seguirá com a integração via API dos parceiros, a criação de tarefas no portal de operações e, possivelmente, a automação do refluxo de chassi e vídeo 360, embora esta última ação possa ser de responsabilidade da equipe de orquestração.
  - **Verificação de Notificações Existentes**: Thiago Kido levantou a questão de que a aplicação \*inspection\* pode já avisar sobre a conclusão da vistoria pelo parceiro, citando uma documentação anterior do Edu. Lucas Souza confirmou que, em conversas com Autovist e Planetum, eles afirmaram que já avisam via \*webhook\*, o que indica que a notificação pode não estar sendo usada.
  - **\*\*Fluxo Atual de Notificação no Portal e Uso do \*iFrame\*\*\***: David Alves Pereira confirmou que no \*Autovist\* a equipe recebe um \*webhook\* que cria uma nova tarefa para formalização, mas a equipe ainda precisa interagir com o link ou anexar documentos. Erika Miwa Takahama apresentou o protótipo usando o \*iframe\*, mostrando que o usuário verá uma tela introdutória, seguido pelo \*iframe\* da Autovist ou Planetum para a captura de fotos.
  - **Melhorias na Mensageria Pós-Coleta**: A experiência do cliente finaliza com um \*loading\* e uma mensagem de sucesso, voltando ao componente Creditas. Lucas Souza sugeriu que a mensagem de sucesso deveria ser "coleta de imagens realizada com sucesso", em vez de "vistoria realizada com sucesso", pois a vistoria em si (a análise) ocorre posteriormente pela equipe de formalização.
  - **Melhorias e Desafios com a Experiência dos Parceiros**: Erika Miwa Takahama destacou que as orientações de captura se repetem, pois estão na tela introdutória da Creditas e na experiência do fornecedor (iframe). David Alves Pereira e Erika Miwa Takahama discutiram a possibilidade de o usuário retornar ao \*Hub\* se não quiser concluir a vistoria no momento, o que Erika Miwa Takahama considerou um bom ponto para adicionar um botão de "voltar".
  - **\*\*Desafios da Geolocalização e Captura no \*iFrame\*\*\***: Lucas Souza perguntou se a geolocalização era um problema, o que Erika Miwa Takahama confirmou, especialmente no Safari, onde a autorização falha. Lucas Souza sugeriu que a Creditas coletasse a geolocalização e a compartilhasse com o fornecedor, mas Erika Miwa Takahama alertou que a Autovist não compartilha informações de API nem permite que a Creditas crie o \*front\* de captura.
  - **\*\*Portal de \*Backoffice\* (Tarefador) e Visão Geral\*\***: Erika Miwa Takahama apresentou o protótipo do portal de \*backoffice\* (chamado de Tarefador), que listará as tarefas de vistoria para o time de formalização. O portal terá um resumo da proposta (cliente, produto, status, etc.) e abas específicas para cada tipo de tarefa.
  - **Funcionalidades do Portal de Operações para Vistoria**: No portal, a aba "Vistoria" mostrará o status, fornecedor, data de criação e um link direto para o laudo do fornecedor (removendo a necessidade de anexo manual no MDO). As ações principais serão reprovar, pendenciar ou aprovar a vistoria. Um ponto pendente é definir se as imagens da captura do veículo serão exibidas no portal Creditas ou apenas no fornecedor.
  - **Fluxo de Refluxo e Orquestração da Jornada**: Erika Miwa Takahama detalhou que os refluxos (foto incorreta, chassi com problema, vídeo 360) hoje exigem a emissão de um novo link de vistoria para o cliente. O time de formalização, ao "pendenciar" uma vistoria, precisará indicar o motivo para que o usuário seja direcionado novamente para o componente de vistoria para a nova captura.
  - **\*\*Relação da Vistoria com o \*Hub\*\*\***: Thiago Kido e Lucas Souza discutiram a orquestração da jornada após a finalização da captura, concordando que o usuário deve ser mandado para o \*Hub\* (a tela que lista todas as etapas pendentes, como biometria, documentoscopia e vistoria). Isso é crucial porque a vistoria não é a etapa final da contratação e o cliente precisa continuar dali ou esperar pela análise.
  - **Investigação Técnica Necessária**: Lucas Souza solicitou que a equipe investigue a fundo as documentações dos fornecedores para saber se existem requisitos técnicos específicos para a implementação do \*iframe\* embutido na jornada. David Alves Pereira e Thiago Kido concordaram que qualquer documentação seria útil.
  - **\*\*Estratégia de Reutilização da Aplicação \*Inspection\*\*\***: Thiago Kido questionou se seria criada uma nova aplicação \*inspection\* ou se a existente seria reaproveitada. Lucas Souza afirmou que o ideal seria reaproveitar a aplicação existente (que já contém a lógica de divisão entre Autovist e Planetum) desde que isso não impacte a esteira atual de processos.
  - **Risco de Manter a Planetum na Integração**: Lucas Souza e Erika Miwa Takahama levantaram preocupações sobre a Planetum, já que as informações do contato comercial pareciam muito flexíveis e incertas. Eles observaram que a Autovist representa 78% do volume de vistorias, enquanto a Planetum (mais barata) é usada principalmente como \*backup\*. Eles concordaram que, se a Planetum gerar atrito na implementação do \*iframe\*, pode fazer sentido focar apenas na Autovist.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=X66VZtCKUg3bSJnzxAYUDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
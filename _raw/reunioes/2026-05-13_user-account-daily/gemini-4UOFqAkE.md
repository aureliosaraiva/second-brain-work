# ð Observações  

 mai. 13, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA1MTNUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião abordou fluxos de inspeção e aprovações de código com decisão sobre grupos de revisão.  
  
**Status técnico e aprovações**  
A equipe identificou instabilidade na branch de staging para inspeções. Ficou decidido manter o grupo Tribe Core Components como padrão para aprovações de Pull Request.  
  
**Integração e orquestração**  
Discussões sobre o possível adiamento da Hub exigiram ajustes no fluxo de usuário e interface. O backend de inspeção emitirá eventos para a plataforma de aplicação local.  
  
**Governança de aplicações**  
A equipe aguarda definição sobre a responsabilidade pelas aplicações Vehicle e Inspection. Stakeholders serão consultados para formalizar a estrutura de governança e sustentação.

  
  

### Próximas etapas

  - \[David Alves Pereira\] Enviar PRs: Enviar pull requests das etapas 1 e 2 (módulo e app) do PFF.
  - \[David Alves Pereira\] Documentação: Prosseguir com a criação da documentação (docens) após os PRs serem enviados.
  - \[Lucas Souza\] Criar Thread: Criar thread para discutir a comunicação de eventos entre o inspection e o orchestrator.
  - \[Lucas Souza\] Definir CODEOWNERS: Abrir thread de discussão maior com Edu e Aurélio para definir quem aprova PRs nos módulos Vehicle e Inspection.

  
  

### Detalhes

  - **Disponibilidade da Equipe**: Thiago Kido informou que terá uma consulta médica entre 14:30 e 16:30. David Alves Pereira comunicou que levará o filho à terapia entre 15:00 e 16:00, praticamente todos os dias.
  - **Status da Tarefa de Inspeção**: Thiago Kido está com a tarefa de inspeção, que envolve a adição de um novo solicitante de produto, em ambiente de staging para testes. Eles relataram dificuldades devido à desorganização da branch de staging e commits de teste, indicando a intenção de realizar um reset na branch para garantir a integridade dos testes.
  - **Desenvolvimento do Módulo BFF e Configuração Git**: David Alves Pereira está criando o módulo BFF e a estrutura do aplicativo. Eles questionaram a necessidade de criar um novo grupo no Git para aprovações de Pull Request, em vez de usar o grupo existente, visto que não fazem parte do grupo de contas de usuário atual.
  - **Estratégia de Aprovação por Codeowners**: David Alves Pereira explicou que o grupo Tribe Core Components atua como padrão para aprovações de Pull Request no widget de cliente, mas que é possível atribuir grupos específicos de Codeowners por módulo. Houve uma discussão sobre a responsabilidade de aprovação, debatendo se deveria ser realizada pela equipe de desenvolvimento ou pela equipe responsável pela sustentação (KTLO).
  - **Consenso sobre o Grupo de Aprovação**: A equipe decidiu manter o grupo Tribe Core Components como padrão por enquanto, visto que membros como Alcova estarão ausentes até o dia 19. Eles optaram por não realizar alterações imediatas para evitar retrabalho, considerando possíveis reestruturações futuras nas equipes.
  - **Conclusão do Quadro de Tarefas**: Erika Miwa Takahama confirmou que a revisão das tarefas no quadro foi concluída.
  - **Integração com o Orquestrador e Impacto na Hub**: Erika Miwa Takahama compartilhou pontos de uma reunião com Tati e Renan, destacando a necessidade de alinhar novos componentes com a equipe de Orquestração para criação de etapas (steps). Foi discutido um possível adiamento da Hub, o que exigirá uma reavaliação do fluxo do usuário e da interface, pois sem a Hub, pode ser necessário permitir o acesso direto dos clientes aos componentes de vistoria após a captura.
  - **Fluxo de Usuário e Tratamento de Erros**: David Alves Pereira enfatizou a importância de manter o controle sobre os passos do processo, mesmo sem a Hub, garantindo que o sistema direcione o usuário corretamente. Eles discutiram o comportamento do sistema em cenários de recusa de proposta e erros, confirmando que a equipe de Orquestração utiliza telas genéricas pré-configuradas para lidar com essas situações. Thiago Kido e Erika Miwa Takahama refletiram sobre a necessidade de dividir o processo em etapas claras para o usuário e para o backoffice na ausência da Hub.
  - **Comunicação de Eventos do Backend**: Lucas Souza participou da discussão sobre a integração entre o componente de inspeção e o Orquestrador. Foi esclarecido que o backend de inspeção deve ser o responsável por emitir eventos, que serão escutados pela plataforma de aplicação local (LAP), e esta, por sua vez, comunicará o Orquestrador, em vez de uma comunicação direta do Orquestrador com a inspeção. Lucas Souza se comprometeu a criar uma tarefa para documentar essa estrutura.
  - **Definição de Responsabilidade pelas Aplicações Vehicle e Inspection**: Thiago Kido questionou se a equipe assumirá de fato as aplicações de Vehicle e Inspection, conforme mencionado por Edu. Lucas Souza informou que está investigando se essas aplicações passarão para o contexto do time ou se permanecerão com a equipe de Auto Finance. Devido à incerteza sobre quem deve aprovar os Pull Requests nessas aplicações, Lucas Souza sugeriu uma reunião com stakeholders como Edu e Aurélio para definir a estrutura de governança e sustentação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=QpIbHmh3ytoIkTOPbqKhDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
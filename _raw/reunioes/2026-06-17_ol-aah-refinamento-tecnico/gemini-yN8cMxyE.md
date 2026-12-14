# ð Observações  

 jun. 17, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA2MTdUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

Equipe revisou integrações, fluxo de backoffice e esteira de vistoria, decidindo centralizar a política de descarte.  
  
**Atualizações de integrações técnicas**  
Projetos de integração do CJ Web e Hub avançam com revisões de código. A arquitetura para fluxos de refluxo e ingestão de documentos segue em desenvolvimento.  
  
**Estratégia de vistoria backoffice**  
A equipe definiu que a política de contrato executará o descarte de leads. O sistema registrará ações de auditoria para garantir flexibilidade operacional na versão 1.  
  
**Padronização técnica e gestão**  
O projeto centraliza épicos em um novo ambiente enquanto a equipe mapeia estados de inspeção. A implementação focará na consistência de componentes visuais para toda a plataforma.

  
  

### Próximas etapas

  - \[Marcelo Rodrigues (Marcelinho)\] Enviar PR de métricas: Submeter o PR para exportação de métricas ao DataDog após a finalização das configurações pelo time de Foundation.
  - \[Renato Filippelli\] Detalhar estratégia refluxo: Finalizar o detalhamento das histórias relacionadas à estratégia de refluxo até amanhã.
  - \[Mateus Alcova\] Atualizar projeto: Atualizar o projeto para validar a implementação da feature flag.
  - \[Mateus Alcova\] Criar ADR widgets: Redigir o documento de decisão arquitetural referente aos widgets.
  - \[Gustavo Bertolino\] Deploy tela casca: Subir a tarefa de criação da tela de casca de aprovação e reprovação para o ambiente de staging.
  - \[Tatiana Nogueira\] Confirmar habilitação cartão: Verificar se a definição de habilitar o cartão na nova esteira permanece conforme planejado.
  - \[Renato Filippelli\] Verificar armazenamento contratos: Consultar o time responsável sobre o armazenamento de subcontratos no Document.
  - \[Gustavo Bertolino\] Preencher Tarefas: Detalhar descrições das tarefas criadas para o projeto.
  - \[Gustavo Bertolino\] Documentar Solução: Publicar visão de engenharia e desenho técnico no Confluence.
  - \[Renan Santos\] Migrar Épicos: Centralizar épicos de usuário e de decisão assistida no projeto OL.
  - \[Gustavo Bertolino\] Validar Requisitos: Confirmar com Erika sobre a natureza opcional do campo de descrição e a alteração do termo utilizado.

  
  

### Detalhes

  - **Conclusão de conversas informais**: Renan Santos, Renato Filippelli, Gustavo Bertolino e Vinicius Rodrigues iniciaram a reunião com interações informais sobre gostos musicais, incluindo Blink-182 e Amado Batista, antes de transicionarem para os assuntos pautados.
  - **Monitoramento de métricas e backlog**: Marcelo Rodrigues reportou que uma tarefa sobre monitoramento retornou ao backlog. A equipe de foundation indicou que o ideal seria uma configuração específica, mas esta apresentou falhas na coleta de dados para o Datadog, aguardando ajustes.
  - **Validação de ambiente em staging**: Marcelo Rodrigues mencionou dificuldades em validar o campo de "relateds" em ambiente de staging, pois não há consumo desses dados, e solicitou revisão de código para finalizar a tarefa.
  - **Estratégia de refluxo**: Marcelo Rodrigues explicou que a arquitetura para o refluxo está definida e que a equipe está criando um ambiente com o produto DAM para explorar os cenários desejados.
  - **Integração da Hub no CJ Web**: Mariana Munari Sampaio submeteu a integração para revisão de código, incluindo ajustes na navegação de retorno. A tarefa encontra-se atualmente com status de validação.
  - **Implementação do Skeleton da Hub**: Mateus Alcova enviou para revisão o "skeleton" (estado de carregamento) da Hub e realizou ajustes no fluxo de assinatura da jornada do usuário, corrigindo o comportamento de indicadores de status.
  - **Spike de arquitetura**: Renato Filippelli planeja finalizar o detalhamento das histórias e o direcionamento de API para o refluxo, com previsão de refinamento para o dia seguinte.
  - **Workflow de renda e residência**: Vinicius Rodrigues está adaptando o fluxo para as etapas de renda e residência, parametrizando o endpoint do Auto Loans. O foco inicial será a residência devido à maior complexidade da etapa de renda.
  - **Ingestão de documentos não estruturados**: Vinicius Rodrigues informou que o ID para documentos não estruturados está pronto para testes iniciais e que a equipe está trabalhando na adaptação para reaproveitamento de cenários no CJ Web.
  - **Fluxo de descarte e política de contrato**: Marcelo Rodrigues e o time discutiram a necessidade de rodar a política de contrato mesmo quando um lead é rejeitado ou descartado, para fins de registro e antifraude. O consenso é que a política de contrato será responsável por executar o descarte.
  - **Criação de tela de aprovação e reprovação**: Gustavo Bertolino está subindo para staging a tela de casca de aprovação e reprovação e desmembrou tarefas derivadas do estudo de spike para refinar o desenvolvimento.
  - **Ajustes no Document**: Thiago Kido revisou código para incluir novos tipos de documentos para laudos de vistoria. Confirmou-se que o escopo de gestão de documentos está sob responsabilidade do time "Trust".
  - **Visão de Decisão Assistida**: Gustavo Bertolino apresentou o mapeamento da "decisão assistida", onde a conclusão da vistoria pelo cliente na esteira dispara etapas de backoffice.
  - **Triggers de tarefas de backoffice**: Marcelo Rodrigues e a equipe alinharam que o orquestrador gerará tarefas de backoffice automaticamente ao identificar o passo correspondente, garantindo que o sistema reconheça o tipo de ação.
  - **Modelagem da esteira de vistoria**: Marcelo Rodrigues e Vinicius Rodrigues esclareceram que a tarefa de backoffice será criada apenas após a conclusão da etapa de coleta, assegurando que o laudo do cliente esteja disponível.
  - **Interface e componentes da vistoria**: Gustavo Bertolino detalhou a implementação da tela de vistoria no backoffice, utilizando componentes existentes e o design atualizado do Figma, com botões para aprovar, reprovar ou pendenciar.
  - **Integração com Autovist e Laudos**: Gustavo Bertolino e Thiago Kido discutiram a integração. A automação processará o laudo via webhook após a aprovação ou rejeição na Autovist, convertendo-o para PDF e armazenando-o no Document.
  - **Processo de análise na V1**: Thiago Kido pontuou que, na V1, o analista precisará acessar o portal da Autovist para tomar a decisão, pois a integração completa ainda não está finalizada.
  - **Independência na ação de aprovação**: Renan Santos e o time concordaram em não criar uma trava técnica que impeça a ação de aprovar/reprovar no backoffice caso o laudo ainda não esteja disponível, permitindo flexibilidade na V1.
  - **Logs e auditoria**: Tatiana Nogueira, Marcelo Rodrigues e Renan Santos reforçaram que o sistema de auditoria (audit) registrará quem assumiu a tarefa (assignee) e as ações executadas, garantindo o rastreamento necessário.
  - **Comportamento assíncrono de status**: Gustavo Bertolino levantou questões sobre o possível delay na atualização de status via webhook. Renan Santos orientou priorizar a simplicidade na V1 e não implementar mecanismos complexos de polling agora.
  - **Configuração de motivos e comentários**: Gustavo Bertolino e Renan Santos definiram que a descrição de motivos será manual. Não haverá preenchimento automático de comentários, e o campo de descrição será opcional para o analista.
  - **Divisão de tarefas e implementação**: Gustavo Bertolino realizou a divisão das tarefas relacionadas à tela de vistoria, incluindo a implementação da estrutura básica (shell), a busca por motivos no Back-end for Front-end (BFF) e na LAP, além do mapeamento das consultas de vistoria para integrar com a solução. O objetivo desta etapa é garantir que os detalhes da vistoria estejam corretamente conectados nos modais e nas consultas de backoffice, assegurando a amarração correta das informações.
  - **Mapeamento de status da Autovist**: Gustavo Bertolino levantou dúvidas sobre a divergência entre os status recebidos da Autovist e as ações disponíveis no backoffice, destacando que alguns status legados da Autovist, como o de "finalizada", não são pertinentes para o fluxo atual. Thiago Kido explicou que os status já possuem um mapeamento realizado pela equipe e sugeriu reaproveitar o componente de cartão de vistoria utilizado no detalhe de propostas do backoffice para manter a consistência visual em toda a plataforma.
  - **Padronização dos status de inspeção**: Renan Santos orientou a equipe a mapear todos os status possíveis da Autovist, mesmo aqueles considerados irrelevantes, para evitar erros técnicos ou dados inesperados no sistema. Em relação aos status "performed" (realizado) e "validated" (validado), Thiago Kido esclareceu que ambos indicam a mesma condição no sistema de inspeção, apenas variando o momento do disparo. Ficou acordado que ambos serão traduzidos para "Análise Pendente" no front-end, com uma nota explicativa inserida no código para documentar a lógica adotada e evitar interpretações equivocadas por outros desenvolvedores.
  - **Migração e atualizações de projeto**: Renan Santos informou que está centralizando todos os épicos de projetos em um novo projeto central e aguarda a confirmação do nome do time para formalizar a comunicação. Essa transição pode resultar em ajustes nas colunas do quadro de tarefas e em possíveis variações nos tipos de solicitações (wish types), embora a estrutura geral de status deva permanecer consistente. A equipe foi orientada a monitorar a migração e reportar quaisquer inconsistências para ajustes pontuais.
  - **Documentação e automação de status**: Gustavo Bertolino planeja preencher as descrições das tarefas recém-criadas e elaborar um documento de desenho de solução no Confluence para consolidar o alinhamento técnico da implementação. Adicionalmente, Gustavo Bertolino confirmou com Renan Santos que a funcionalidade que altera automaticamente o status da etapa quando a tarefa é concluída já está implementada e em pleno funcionamento.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7ipENcnMl6yaGARa-0cEDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
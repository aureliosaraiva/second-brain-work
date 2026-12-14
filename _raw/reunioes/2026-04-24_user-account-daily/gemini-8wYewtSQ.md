# ð Observações  

 abr. 24, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MjRUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Revisão das métricas de documentoscopia com alinhamento sobre falhas do SDK e integração de iframes.  
  
**Mudanças nas métricas documentoscopia**  
A equipe analisou a ausência de erros antigos após a migração para o SDK unificado. O grupo investigou se problemas anteriores foram solucionados ou apenas substituídos por novas categorias.  
  
**Investigação falhas SDK Serasa**  
O erro de inicialização do SDK foi identificado como a falha principal. A equipe aguarda uma correção técnica fornecida pelo parceiro Serasa para normalizar a jornada de biometria.  
  
**Uso de iframes vistoria**  
Foi decidido utilizar iframes para a vistoria dada a ausência de SDKs nativos nos parceiros. A implementação segue o padrão já adotado pelo componente de assinaturas.

  
  

### Próximas etapas

  - \[Lucas Souza\] Questionar Erros: Questionar a equipe na daily das 11 sobre mudanças em erros de documentoscopia. Investigar o sumiço dos erros antigos.
  - \[David Alves Pereira\] Contato Renata: Falar com Renata sobre o desenvolvimento de iframe para o processo de contrato. Verificar o status e detalhes do andamento.
  - \[Erika Miwa Takahama\] Enviar Contato: Enviar o nome completo de Renata para David. Facilitar a comunicação sobre o projeto de contrato.

  
  

### Detalhes

  - **Atualização nas Métricas de Documentoscopia**: Erika Miwa Takahama levantou uma dúvida sobre atualizações nas métricas de documentoscopia feitas pela equipe de componentes, notando que alguns erros antigos, como "usuário excedeu o número de tentativas permitidas" e "falha ao atualizar captura de documento", não estavam mais presentes. Lucas Souza sugeriu que a mudança poderia ser devido à troca para um SDK unificado do Serasa, que ocorreu há cerca de um a dois meses, substituindo os SDKs separados que existiam antes para biometria e documentoscopia. Eles discutiram a possibilidade de os erros antigos terem sido quebrados em erros mais específicos ou até mesmo terem sido solucionados, embora Lucas Souza considere a segunda opção "loucura".
  - **Análise de Erros do SDK e Problemas com o Serasa**: Erika Miwa Takahama notou que o erro "Erro ao iniciar SDK" estava significativamente alto e questionou se ele poderia ter substituído os erros genéricos anteriores. Lucas Souza confirmou que este é o principal problema que a equipe enfrenta, no qual a pessoa clica para fazer a biometria, mas a jornada não é aberta. O problema está no SDK (que parece ser para web, identificando o \*browser\*) e eles estão aguardando um \*fix\* do Serasa, que é o responsável pelo problema.
  - **Discussão sobre Iframe e Parcerias**: David Alves Pereira informou que precisava se ausentar para participar de testes e mencionou que eles começaram a analisar o assunto da vistoria que a equipe havia enviado. David Alves Pereira questionou se haviam verificado se os parceiros possuíam SDKs antes de considerarem o uso de \*iframes\* para a vistoria, o que Lucas Souza confirmou que os parceiros disseram não ter. Erika Miwa Takahama mencionou que o uso de \*iframe\* está em andamento para o componente "Contract" (clique e assine) e recomendou que David Alves Pereira conversasse com Renata sobre o desenvolvimento atual.
  - **Questão Pendente sobre Erro de Atualização**: Antes do encerramento temporário da conversa por David Alves Pereira, Erika Miwa Takahama levantou uma última dúvida para Lucas Souza sobre o significado do erro "falha ao atualizar". O restante da discussão sobre este erro específico foi interrompido, mas Lucas Souza se comprometeu a perguntar sobre as mudanças nas métricas de erros na reunião diária com a equipe.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=O9QKlOXQ_q6i_TiXtdhfDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
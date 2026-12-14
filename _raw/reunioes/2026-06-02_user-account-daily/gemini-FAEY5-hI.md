# ð Observações  

 jun. 2, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA2MDJUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Discussão técnica cobriu progresso de código e integração, além do redirecionamento estratégico para o back-end for front-end.  
  
**Bloqueios na Integração Técnica**  
A revisão do controle de status segue em andamento. O bloqueio na integração via iframe foi registrado para monitoramento devido a restrições de cabeçalhos.  
  
**Revisão contratual e erros**  
O contrato de parceria passa por revisão para garantir a inclusão de itens de suporte. O padrão de erro genérico existente atende às necessidades dos componentes atuais.  
  
**Foco estratégico no backoffice**  
A estratégia de desenvolvimento foi alterada para priorizar o back-end for front-end e o portal de operações. Essa decisão contorna os atuais problemas de impedimento técnico.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Lucas Souza\] Cobrar iframe: Cobrar o contato externo via WhatsApp caso não haja resposta sobre o iframe até o final do dia.
  - \[Thiago Kido\] Criar tarefas: Criar as tarefas referentes ao portal de operações e ao back end. Iniciar o desenvolvimento da parte do portal de operações para evitar bloqueios.
  - \[Thiago Kido\] Marcar tarefa: Marcar a tarefa pendente do iframe com uma flag de bloqueio.

  
  

### Detalhes

  - **Atualizações de Tarefas e Código**: David Alves Pereira informou que a atividade sobre controle de status está em revisão de código, incluindo os ajustes solicitados anteriormente por Thiago Kido. David Alves Pereira também solicitou que Thiago Kido verifique se a entrega está completa e se não falta nenhum detalhe.
  - **Bloqueio de Integração com Iframe**: Thiago Kido relatou que o "front-end" parceiro não está funcionando dentro de um iframe devido a restrições nos cabeçalhos de resposta. Lucas Souza informou que já entrou em contato por e-mail e, caso não obtenha resposta até o final do dia, enviará uma mensagem via WhatsApp para acelerar o processo, visto que uma dúvida enviada na terça-feira passada ainda não foi respondida. A equipe expressou estranheza pelo fato de o líder técnico da contraparte não ter mencionado essa limitação durante a reunião anterior. Thiago Kido solicitou que Lucas Souza marque esta tarefa com uma etiqueta de bloqueio no sistema para monitoramento.
  - **Desenvolvimento do Módulo de Laudo**: Thiago Kido apontou incertezas sobre o "token" do laudo, pois a equipe não consegue verificar se o HTML retorna corretamente ou se o ponto de extremidade (endpoint) permanecerá estável, o que pode impactar o desenvolvimento. Apesar disso, a equipe planeja seguir com o trabalho no "back-end". Além disso, uma falha visual que cortava a tela devido a um rodapé já foi corrigida, garantindo a exibição adequada.
  - **Status do Contrato Nimb**: Lucas Souza comunicou que o contrato com a Nimb está em fase de revisão. A equipe solicitou ajustes para assegurar que itens de suporte, como tempos de resposta, estejam explicitamente cobertos pelo contrato, algo que havia sido acordado verbalmente, mas não constava no documento original.
  - **Tela de Erro Genérica e Testes**: Thiago Kido e David Alves Pereira confirmaram que não é necessária uma tela de erro específica para o componente atual, pois o orquestrador já utiliza uma tela de erro genérica aplicada a outros componentes, como o de dados adicionais. David Alves Pereira explicou que, como se trata de uma tela "web", o teste local é limitado quando um erro é acionado, mas o comportamento atual é consistente com o padrão do sistema.
  - **Planejamento de Desenvolvimento do Backoffice**: Thiago Kido sugeriu avançar com o desenvolvimento do "back-end for front-end" (BFF) e do portal de operações, focando na inspeção e na conversão de laudos em PDF, para evitar bloqueios devido ao problema do iframe. Sobre a subida para o ambiente de "stage", Lucas Souza sugeriu conversar com Renato para viabilizar o processo. Thiago Kido esclareceu que a equipe pode testar localmente apontando para o BFF de "stage" e que as alterações necessárias não devem interferir nos componentes atuais, apenas exigindo o envio de parâmetros padrões. Thiago Kido se comprometeu a criar as tarefas necessárias para este desenvolvimento do backoffice.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OGWVaynKJKepGJCIW0gxDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
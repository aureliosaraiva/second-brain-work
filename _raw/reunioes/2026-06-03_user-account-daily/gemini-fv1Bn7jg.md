# ð Observações  

 jun. 3, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA2MDNUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião focada no desenvolvimento de artefato em nuvem e estratégias para integração com Autovist.  
  
**Artefato e portal Backend for Frontend**  
Desenvolvimento do artefato em nuvem centraliza serviços da equipe com métricas detalhadas. Refinamento das tarefas do portal Backend for Frontend prossegue com foco em novos esquemas.  
  
**Status da tarefa QR Code**  
Tarefa de QR Code foi aprovada em revisão de código e aguarda finalização do deploy.  
  
**Estratégia para integração Autovist**  
Equipe definiu que aguardará retorno da Autovist até quarta-feira e implementará plano B de eventos de sistema caso não haja resposta.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Thiago Kido\] Implementar esquemas BFF: Desenvolver os esquemas e pacotes iniciais para o portal de operações utilizando a nova pipeline.
  - \[Thiago Kido\] Organizar desenhos técnicos: Preparar representações visuais sobre o fluxo alternativo para embasar a discussão com Renato.
  - \[Lucas Souza\] Cobrar Autovist: Enviar uma nova solicitação de retorno para a equipe da Autovist sobre a pendência técnica.
  - \[O grupo\] Avaliar plano B: Realizar uma reunião na próxima quarta-feira para definir a implementação da alternativa caso não haja retorno dos parceiros.

  
  

### Detalhes

  - **Desenvolvimento de Artefato em Tempo Real na Nuvem**: Lucas Souza apresentou um novo artefato desenvolvido na nuvem com o objetivo de centralizar todos os serviços atendidos pela squad de KL. A ferramenta realiza o mapeamento de dependências entre serviços, além de exibir a volumetria e métricas provenientes do Datadog. Ao identificar erros em serviços, como no caso do serviço de trust, a solução fornece orientações sobre a origem do problema e sugestões de investigação. A ideia principal consiste em utilizar essa visualização para identificar padrões de consumo e guiar o roadmap de evolução, estando a ferramenta em fase de refinamento final antes da implementação definitiva.
  - **Refinamento de Tarefas do Portal de Operações e BFF**: Thiago Kido relatou o trabalho de refinar as tarefas vinculadas ao portal de operações, com foco no BFF (Backend for Frontend). O plano de trabalho inclui a geração de esquemas e pacotes iniciais seguindo o novo pipeline de nuvem, embora o funcionamento ainda não tenha sido validado por testes. Uma tarefa específica envolvendo um iframe permanece sinalizada (flagged) e aguarda uma resposta externa para prosseguir.
  - **Status da Tarefa de QR Code**: David Alves Pereira informou que a tarefa relacionada ao QR Code passou pelo processo de revisão de código (code review) e obteve aprovação. O progresso da tarefa depende apenas da finalização do deploy após a atualização para ser dada como concluída.
  - **Pendência de Integração com Autovist**: A equipe discutiu o bloqueio na integração com a Autovist, que ainda não forneceu respostas conclusivas sobre a solicitação enviada. Dada a ausência de retorno, a equipe avaliou a necessidade de definir um plano B para garantir a continuidade das operações, visto que o funcionamento atual do iframe apresenta incertezas.
  - **Discussão Técnica sobre o Plano B e Eventos de Sistema**: O plano B discutido envolve manter o funcionamento do link conforme o padrão atual, porém com ajustes na comunicação entre os componentes. Thiago Kido explicou que, ao finalizar um componente de vistoria, seria necessário que o sistema web recebesse um evento de conclusão, em vez de depender apenas da ação do usuário. David Alves Pereira sugeriu que o fluxo de assinatura de contrato já opera de forma similar, e seria necessário alinhar com o time da Lap para que essa área escute os eventos de inspeção e processe a finalização da etapa.
  - **Análise de Alternativas de Fluxo de Usuário e Orquestração**: Erika Miwa Takahama questionou se abrir o fornecedor em uma nova aba do navegador seria uma solução viável para a experiência do usuário, mas levantou preocupações sobre garantir o retorno à página original. O grupo debateu que, independentemente do retorno do usuário à aba anterior, o sistema de orquestração deve ser robusto o suficiente para detectar a conclusão da etapa de vistoria. Thiago Kido e Lucas Souza concordaram sobre a importância de envolver Renato na discussão para validar a abordagem técnica, considerando as particularidades entre as esteiras de auto refim e auto fim.
  - **Definição de Cronograma para Resolução da Integração**: Ficou estabelecido que a equipe aguardará um retorno da Autovist até a próxima quarta-feira, reconhecendo a baixa probabilidade de resposta antes disso devido ao feriado e emenda. Caso não haja uma solução por parte da Autovist até a data definida, a equipe iniciará a implementação do plano B, com Thiago Kido organizando os desenhos e a documentação técnica necessária para uma discussão alinhada com Renato.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_ffxoixLerNfMmc9W_c0DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
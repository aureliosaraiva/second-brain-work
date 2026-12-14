# ð Observações  

 7 de abr. de 2026

## Alinhamento Novo AE \[prodtech e design\]

Convidados [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://www.google.com/calendar/event?eid=NnNwNjJwMzQ2Y3NqNGI5aDcxZ2o2YjlrNzBvbTRiYjI2Z3NqOGJiMjZsZ202b2htNzByNjJjYjJjZ18yMDI2MDQwN1QxMzMwMDBaIHJlbmFuLnNhbnRvczJAY3JlZGl0YXMuY29t) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit) 

  

### Resumo

A revisão de escopo detalhada para V1 revelou 26 tarefas pendentes, mas a equipe se comprometeu a manter a data de entrega para amanhã, enquanto o fluxo de fallback e a implementação de steppers foram movidos para a V2 e o Q2, respectivamente, adiando a apresentação técnica da hub.  
  
**Status da Entrega e Escopo**  
A equipe testou o redirecionamento da esteira e passou por todos os componentes até a parte de contrato, decidindo enxugar o escopo pois a entrega não foi concluída no prazo esperado. Um exercício de revisão foi realizado para identificar 26 tarefas ainda pendentes para a V1, apesar de questionamentos sobre a real criticidade de todas as tarefas listadas.  
  
**Pendências e Nova Data**  
Foi identificado que uma tarefa de atualização de dependências com vulnerabilidades está impedindo um deploy relacionado a uma versão específica que não pode ser instalada, mas a equipe acredita que a entrega final de todas as tarefas é factível até amanhã. A implementação dos steppers não fará parte da V1, pois as etapas de documentoscopia e biometria ainda não se tornarão um componente dentro do widget.  
  
**Próximas Iniciativas e Hub**  
Foi decidido priorizar a implementação dos steppers na V2, possivelmente no Q2, em paralelo com o fluxo de fallback, assim que a equipe atual terminar a V1. A discussão sobre a hub indicou que faltam todos os cenários de refluxo, e a apresentação de sua viabilidade técnica foi adiada devido ao tempo limitado.

### Detalhes

  - **Status da Primeira Entrega e Visão Geral**: Ronaldo Dias compartilhou um resumo indicando que a equipe conseguiu testar o redirecionamento da esteira antiga para a nova e passou por todos os componentes até a parte de contrato. O time está focado agora em chamadas para políticas e na questão do \*loading\* para renderizar o contrato. Tatiana Nogueira observou que um exercício de revisão foi realizado para enxugar o escopo, pois a entrega não foi concluída no prazo esperado.
  - **Revisão de Escopo e Tarefas Pendentes (V1)**: Tatiana Nogueira mencionou que o item "customer journey web and widget" estava sinalizado com "bandeira vermelha". Renan Santos compartilhou uma visualização com 26 tarefas pendentes consideradas necessárias para a V1, englobando ambos os \*boards\*. Ronaldo Dias questionou se todas as tarefas listadas na V1 eram realmente cruciais para essa versão, sugerindo uma nova revisão do escopo.
  - **Detalhamento das Tarefas e Vulnerabilidades**: Renan Santos informou que algumas tarefas já resolvidas foram canceladas da V1, mas ainda restam 26 itens em andamento ou pendentes. Ele observou que uma tarefa de atualização de dependências com vulnerabilidades está impedindo um \*deploy\* de Marcelinho, relacionado a uma versão específica que não pode ser instalada. Ronaldo Dias e Renan Santos discutiram a possível duplicação de \*endpoints\*, já que a jornada estava funcionando, levantando a possibilidade de alguns itens já terem sido concluídos.
  - **Expectativas de Data de Entrega**: Tatiana Nogueira reconheceu que não é possível fazer mágica e que o foco é definir uma nova data de entrega. Renan Santos afirmou que a finalização de todas as tarefas provavelmente não ocorrerá hoje, mas acredita que a entrega até amanhã é factível. Tatiana Nogueira se comprometeu a sinalizar a Gabi, informando que a equipe ainda trabalha com a data de amanhã, mas reconhecendo a possibilidade de que algo não se encaixe.
  - **Próximas Iniciativas e Fluxo de Fallback**: Tatiana Nogueira informou que está trabalhando nas próximas entregas, incluindo o fluxo de \*fallback\*, para o qual o refinamento poderá ser iniciado assim que o time atual terminar a V1. Eles conversaram sobre começar a proposta da \*hub\* com Raul Sobota para priorizar o desenvolvimento subsequente.
  - **Discussão sobre Steppers e Documentoscopia**: Raul Sobota lembrou que uma equipe externa mencionou a impossibilidade de implementar os \*steppers\* na parte de documentoscopia. Renan Santos confirmou que o \*stepper\* é responsabilidade da equipe e que pode ser centralizado com eles. A implementação dos \*steppers\* não fará parte da V1, pois as etapas de documentoscopia e biometria ainda não se tornarão um componente dentro do \*widget\*.
  - **Planejamento dos Steppers e Integração Q2**: Renan Santos explicou que os \*steppers\* serão implementados na V2, assim que os times responsáveis integrarem biometria e documentoscopia nos \*widgets\*. A questão dos \*steppers\* pode ser encaixada nas iniciativas do Q2, pois não deve ser um trabalho complexo. Tatiana Nogueira concordou em priorizar a implementação dos \*steppers\* em paralelo com o fluxo de \*fallback\*.
  - **Status da Hub e Cenários de Refluxo**: Tatiana Nogueira discutiu com Raul Sobota e Rafaela Grochewski a necessidade de a \*hub\* não apenas monitorar o status da proposta, mas também direcionar o usuário para tratar o refluxo via autoatendimento. Raul Sobota e Rafaela Grochewski concordaram que a \*hub\* está bem avançada, mas não está pronta, pois ainda faltam todos os cenários de refluxo. A equipe decidiu que, devido ao tempo limitado, a apresentação da viabilidade técnica da \*hub\* e seus cenários será adiada para uma próxima reunião.

### Próximas etapas sugeridas

  - \[Renan Santos, Ronaldo Dias\] Revisitar Tarefas V1: Realizar uma última checagem das 26 tarefas pendentes da V1. Confirmar itens necessários para entrega.
  - \[Tatiana Nogueira\] Sinalizar Gabi: Informar Gabi que a data de entrega alvo permanece amanhã. Alertar sobre possíveis ressalvas.
  - \[Raul Sobota, Tatiana Nogueira\] Mapear Portal Operações: Sentar e mapear as evoluções necessárias para o portal de operações e visualização. Entender o esforço para futura discussão.
  - \[Tatiana Nogueira\] Priorizar Steppers: Colocar a implementação dos steppers no radar de prioridades do Q2. Considerar execução paralela ao fluxo de fallback.
  - \[Rafaela Grochewski, Raul Sobota\] Preparar Hub: Preparar a apresentação da proposta da Hub de serviço. Incluir todos os cenários de uso e refluxo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RJ6jqmvRB10oKWEEz1pWDxIWOAIIigIgABgFCA&detailid=standa
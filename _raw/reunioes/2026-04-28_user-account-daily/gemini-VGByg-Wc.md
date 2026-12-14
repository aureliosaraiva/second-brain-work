# ð Observações  

 abr. 28, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MjhUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião abordou fusão de equipes com discussões técnicas sobre integração de iframe e padronização arquitetural necessária.  
  
**Possível reestruturação de equipes**  
Equipes podem ser fundidas para otimizar contexto compartilhado e reduzir dependências operacionais. O objetivo é mitigar pressões individuais em times reduzidos.  
  
**Desafios do iframe e polling**  
Implementação via polling gera ineficiência técnica. Busca-se notificação direta via front-end dos fornecedores para substituir métodos obsoletos de verificação.  
  
**Busca por arquitetura unificada**  
A equipe prioriza soluções padronizadas para evitar implementações isoladas de socket ou polling. Decidiu-se aguardar orientações dos parceiros antes de definir a implementação técnica.

  
  

### Próximas etapas

  - \[Lucas Souza\] Acompanhar Respostas: Acompanhar respostas das parceiras Netum e Autovist sobre a forma de notificação da finalização da vistoria via iframe (redirect ou post message).
  - \[O grupo\] Discutir Arquitetura: Iniciar thread no canal Core Components Prodtech para debater soluções arquiteturais (ex: Socket IO, AB) caso as parceiras não forneçam notificação via frontend.
  - \[Lucas Souza\] Atualizar Documentação: Continuar atualizando a página do Confluence com as discussões em curso e incluir o protótipo assim que estiver pronto.

  
  

### Detalhes

  - **Discussão sobre Estrutura de Equipes e Transparência**: Andre Da Silva Cardoso iniciou a reunião levantando a possibilidade de fundir equipes devido à redução da equipe atual para apenas duas pessoas, David Alves Pereira e Thiago Kido, e a falta de uma visão clara sobre novas contratações. O objetivo dessa reestruturação seria aumentar o contexto compartilhado entre as pessoas e reduzir a dependência, minimizando a pressão para que as pessoas se sintam incapazes de tirar folga devido a entregas urgentes. Esta é uma consideração interna para melhorar a situação atual de equipes menores, mas ainda não há garantia de que essa fusão será implementada.
  - **Atualizações sobre Tarefas de Inspeção e Iframe**: Thiago Kido compartilhou que enviou uma tarefa para Dani e estava finalizando outra que envolvia a análise da aplicação de inspeção, que teve menos foco devido à primeira tarefa. David Alves Pereira mencionou que estava trabalhando na parte de \*front-end\* relacionada ao iframe e tinha dúvidas sobre como determinar a conclusão da vistoria pelo cliente, o que exigiria comunicação externa com a Planetum e a Autovist. A equipe identificou que o método atual de \*polling\* para verificar a conclusão da vistoria enquanto o cliente usa o iframe resultaria em uma experiência ruim e ineficiente, com potencial para inúmeras requisições.
  - **Necessidade de Notificação de Conclusão de Vistoria via Iframe**: A equipe precisa de um mecanismo para saber quando a vistoria é concluída dentro do iframe, sugerindo que uma solução como \*redirect\* ou \*post message\* facilitaria a transição para a tela de espera subsequente. David Alves Pereira e Thiago Kido observaram que, se não houver um mecanismo de notificação de \*front-end\* dos parceiros, a equipe teria que manter o \*polling\* contínuo, pois o \*webhook\* atual só atualiza o banco de dados e cria um evento no \*back-end\*. Lucas Souza informou que cobrou os fornecedores novamente, pedindo o envolvimento de outras pessoas na formalização após os e-mails terem sido ignorados.
  - **Questão do Uso de AB e Visão Estratégica**: Andre Da Silva Cardoso recomendou não tomar decisões técnicas de implementação do \*polling\* até que a definição do parceiro seja clara, pois a experiência seria "horrível". David Alves Pereira mencionou que a equipe tinha feito melhorias para usar o AB, mas Aurélio desautorizou o uso do AB após terem feito o trabalho, o que resultou em tudo continuar usando \*polling\*. Andre Da Silva Cardoso expressou preocupação sobre a falta de uma visão clara de longo prazo (\*roadmap\*) para a equipe, comparando a situação a estar em um submarino operando máquinas sem saber o destino, e confirmou que está trabalhando para melhorar essa visibilidade.
  - **Estratégia para Obter Informações do Fornecedor e Soluções**: A equipe discutiu a possibilidade de retomar o uso do AB ou considerar o Socket IO, que foi mencionado como uma possível alternativa por Aurélio. Andre Da Silva Cardoso sugeriu que a equipe envie uma mensagem ao canal Core Components Prodtech para buscar a melhor prática de arquitetura para lidar com o problema, enfatizando a importância de uma arquitetura unificada. David Alves Pereira reforçou que o primeiro passo é Lucas Souza pedir aos fornecedores a documentação sobre como eles notificam o fim da interação via iframe (seja por \*redirect\* ou \*post message\*), para evitar a necessidade de discutir a solução interna se uma notificação de \*front-end\* já existir.
  - **Esclarecimento da Dúvida e Necessidade de Notificação de Front-end**: Lucas Souza confirmou que sua dúvida a ser estruturada para os parceiros é sobre como eles informarão a finalização da vistoria, se por \*post message\* ou se a equipe terá que usar o \*webhook\* (o que implica em \*polling\*). David Alves Pereira explicou o fluxo atual, onde o cliente recebe um SMS, realiza a autovistoria, e o parceiro aciona o sistema da equipe via \*webhook\* para avisar os \*status\*. Com a transição para o uso de iframe, a questão é como o sistema saberá que o cliente finalizou no \*front-end\* do parceiro, uma vez que o \*webhook\* só é acionado para o \*back-end\*.
  - **Busca por Arquitetura Unificada e Experiências Similares**: A equipe concordou que a implementação de soluções de forma diferente por cada um (Socket IO, AB, iframe com \*polling\*) contraria o princípio de uma arquitetura unificada. A busca por soluções mais amplas é necessária, mas David Alves Pereira observou que, até onde eles sabem, ninguém na Creditas implementou o uso de iframe nesse contexto. Andre Da Silva Cardoso questionou se o fato de ninguém ter usado iframe significa que a solução pode não ser ideal, sugerindo que um SDK seria o ideal, mas os fornecedores (Autovist e Planetum) não o oferecem. Erika Miwa Takahama informou que a solução de iframe para assinatura de contrato em Auto Equity já foi implementada e que o time de Contracts está replicando isso.
  - **Próximos Passos e Centralização de Informações**: Lucas Souza enviou o e-mail de questionamento aos fornecedores (Planetum e Autovist) e copiou Andre Da Silva Cardoso, incluindo também o Dalton para ajudar na cobrança. Lucas Souza também centralizou todas as informações de vistoria no Confluence, que ele planeja manter atualizado como referência para as discussões da equipe. David Alves Pereira mencionou que criou uma subpágina para o refinamento do BFF e \*front-end\* e, enquanto aguarda a resposta sobre o iframe, focará no \*backoffice\*.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hQWHDPNtxsYLRIMc-koaDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
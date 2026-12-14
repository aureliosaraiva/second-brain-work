# ð Observações  

 4 de mar. de 2026

## \[Orchestrator\] Refinamento Técnico

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com)

Anexos [\[Orchestrator\] Refinamento Técnico](https://www.google.com/calendar/event?eid=NDJkb2NucHNiZ2s0NWZnczdxYTFjb2pmbDBfMjAyNjAzMDRUMTcwMDAwWiByZW5hbi5zYW50b3MyQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.olg5mxz4b15v) 

  

### Resumo

A discussão focou na arquitetura de comunicação em tempo real e na gestão do *workflow* de *steps*, com Renan Santos, Mateus Alcova, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino debatendo a localização do Ably e a preferência por *Server-Sent Events* (SSE) em vez de *WebSockets* diretamente no *front-end*, para notificar o *front* sobre mudanças de estado assíncronas. Aurélio Saraiva interveio, reforçando que o orquestrador (Temporal IO) deve focar no ponto de negócio, delegando a ordem de exibição das tarefas ao *front-end* (possivelmente gerenciada via *FlagSmith* no BFF), e sugeriu que o *Low Application* (LAP) deve ser a fonte da verdade para o estado atual e futuro do processo, com *endpoints* inteligentes encapsulando a complexidade dos *steps*. A equipe concluiu que o *front-end* deve consultar o *endpoint* do BFF no *load* inicial e em cada avanço para manter o estado sincronizado, utilizando o Ably apenas para atualizações em *background* e telas de espera, e que a arquitetura visa isolar a complexidade do *workflow* do *front-end*.

### Detalhes

  - **Discussão da arquitetura Ablá para comunicação em tempo real**: O Ably é um ponto de discussão sobre sua localização na arquitetura, com a sugestão de que ele esteja integrado ao \*front\*, seguindo o fluxo comentado por Aurélio. Renan Santos sugere que o Ably deve ter um \*provider\* e um \*consumer\*, ficando o \*provider\* no \*backend\* da LAP \*auto equity\*. A comunicação seria por meio de eventos que atingiriam o \*front\*, e a preferência seria usar \*Server-Sent Events\* (SSE) em vez de \*WebSockets\* diretamente no \*front\* ([00:00:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.unwsy8u4ryr1)).
  - **\*\*Utilização de \*Server-Sent Events\* (SSE) em vez de \*WebSockets\*\*\***: Mateus Alcova explica que o SSE (também conhecido como \*server sends\*) é mais adequado para o \*front\*, pois este não envia informações ao Ably. Esse mecanismo é utilizado em cenários como Uber ou iFood para informar a posição do carro ou eventos. Marcelo Rodrigues (Marcelinho) esclarece que, por baixo dos panos, o Ably gerencia \*WebSockets\*, mas atua como uma mega infraestrutura, direcionando o evento ([00:01:21](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.uvlf8q5y6da5)).
  - **\*\*Fluxo de eventos e orquestração \*backend\*\*\***: O fluxo seria o \*backend\* LAP emitindo um evento (\*nova step\*), o \*auto equity\* escutando esse evento, acionando o Ably, que por sua vez informaria o \*front\*. O \*front\* teria um \*listener\* global para redirecionar o fluxo ([00:01:21](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.uvlf8q5y6da5)). O \*front\* se comunicaria com o \*BFF\* (Backend for Frontend), o \*backend\* principal e o Temporal IO, e escutaria o Ably em processos assíncronos ([00:02:16](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.5i7plq7pa16c)).
  - **\*\*Primeiro \*load\* e atualização em tempo real\*\***: Renan Santos esclarece que no primeiro \*load\* da tela, o \*front\* deve consultar o \*backend\* (BFF) para obter o \*status\* atual. O Ably serviria para mudanças em tempo real; se uma pessoa estiver na tela e o \*step\* mudar, o \*front\* escutaria o evento para redirecionar. O fluxo de atualização da tela sempre envolverá o BFF ([00:02:16](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.5i7plq7pa16c)).
  - **\*\*Inteligência no \*front\* para gerenciamento de eventos\*\***: Existe a necessidade de planejar a inserção da comunicação do Ably, garantindo que não se retire a tela da pessoa que está preenchendo ([00:02:16](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.5i7plq7pa16c)). Renan Santos confirma que o \*backend\* enviará apenas o evento, cabendo ao \*front\* decidir o que fazer com ele, o que pode exigir alguma inteligência de empilhamento de tarefas no \*front\* ([00:03:18](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.jd3azvqomog5)).
  - **\*\*Função do \*frontend\* em relação ao Temporal IO e Ably\*\***: Mateus Alcova levanta a questão se o \*frontend\* não deveria conhecer o Ably a ponto de reagir a ele e enviar algo de volta para o Temporal IO, refletindo uma mudança abrupta no fluxo ([00:03:18](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.jd3azvqomog5)). O Temporal IO orquestraria, mas poderia receber um evento do Ably que alteraria o fluxo de orquestração, e ao o usuário avançar, o sistema saberia para onde direcionar ([00:04:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.vj22ez9btpze)).
  - **Necessidade e momento de uso do Ably**: Marcelo Rodrigues (Marcelinho) sugere que é preciso avaliar a real necessidade do Ably, sendo uma ferramenta a ser usada quando não houver mais nada a ser feito, como evitar \*polling\* durante o processamento do servidor ([00:04:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.vj22ez9btpze)). O Ably seria útil em estados de \*parking\* (espera), notificando o \*front\* para sair da inércia ([00:04:50](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.wjsy86ojozlb)).
  - **Fonte de notificação do Ably e o orquestrador**: Gustavo Bertolino questiona se o Ably se comunicaria com o orquestrador ou o \*auto equity\* para notificar o \*front\* durante uma tela de espera ([00:04:50](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.wjsy86ojozlb)). O \*front\* é orientado ao orquestrador e deve reagir aos seus comandos, mas o Ably precisaria de uma fonte de evento. Marcelo Rodrigues (Marcelinho) sugere que é necessário revisar qual peça cuidará disso, ouvindo os \*steps\* e acionando o Ably, e essa peça poderia ser uma tarefa paralela do orquestrador ([00:05:54](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.dvn56oicc13k)).
  - **\*\*\*Load\* inicial e consulta de \*steps\*\*\***: Ao carregar a tela, o \*front\* precisa saber o \*step\* atual, consultando o BFF. O BFF, por sua vez, deve consultar a LAP para obter o \*get\* de \*steps\* ([00:06:51](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ngtpser26x63)). Marcelo Rodrigues (Marcelinho) acredita que a consulta não deve ser direta à LAP, mas sim a uma visualização filtrada ([00:07:39](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.20w4dqx0uv5j)).
  - **\*\*Localização da estruturação dos \*steps\*\*\***: A visualização de \*timeline\* da esteira atual pode ser replicada ([00:07:39](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.20w4dqx0uv5j)). Renan Santos argumenta que o BFF pode estruturar os \*steps\* para o \*front\*. No entanto, se essa estruturação for útil para outros canais além do \*front\*, deveria estar no \*backend\*. O receio é que a LAP retorne uma lista de \*steps\* muito grande, incluindo tarefas de \*backend\* ([00:08:23](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.zb6k5tdrqyo4)).
  - **Filtragem de tarefas e o papel do orquestrador/BFF**: As tarefas devem ser filtradas por tipo (\*usuário\*, \*consultor\* ou \*sistema\*), enviando ao \*front\* apenas o que for relevante para o cliente. Há uma dúvida se essa abstração deve ser feita pelo BFF ou se deve ser centralizada no orquestrador, para isolar a responsabilidade e fornecer uma visualização focada em tarefas de cliente ([00:09:04](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.pdknlzq2nfge)).
  - **\*\*Abstração da regra de negócio de \*steps\*\*\***: Mateus Alcova e Gustavo Bertolino sugerem que seria bom tirar a regra de negócio do BFF, deixando-o como uma camada mais sucinta. O BFF poderia atuar como tradutor do que a LAP retorna para um contrato minucioso que o \*front\* necessita. Gustavo Bertolino compara isso à função que o \*Autorefim\* faz hoje, traduzindo \*steps\* brutos para uma visão de \*timeline\* ([00:09:57](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.1ytd4d35dazv)).
  - **\*\*O orquestrador como fonte de visualização de \*steps\*\*\***: Marcelo Rodrigues (Marcelinho) sugere que o orquestrador poderia ter a responsabilidade de dar a visualização completa da orquestração. O serviço de tradução e visualização deveria ser centralizado, talvez como um módulo dentro do orquestrador, para gerenciar as tarefas de cliente versus \*backoffice\* ([00:11:51](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.15ht3kpjpmpf)).
  - **\*\*Timeline como visualização e consulta inicial do \*front\*\*\***: A ideia é que o orquestrador forneça uma visão de \*timeline\* (\*view\*) das \*steps\*, que é uma transformação da entidade bruta. Gustavo Bertolino aponta que, no fluxo atual, o \*front\* reage a eventos de \*timeline\* via \*polling\*, e a nova estrutura traria o caminho oposto reativo via Ably ([00:11:02](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.7se4yuqqblsq)) ([00:12:40](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.pn6212bmslbq)). O \*pulling\* deve ocorrer no avanço do \*widget\*, e não para processos demorados como políticas ([00:13:28](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.i3yndh4nvun7)).
  - **\*\*LAP como fonte de \*status\* e a vantagem do orquestrador\*\***: Gustavo Bertolino lembra que Aurélio não viu problema no \*front\* consultar a LAP diretamente para obter o \*status\* ([00:13:28](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.i3yndh4nvun7)). Renan Santos questiona a vantagem de usar o orquestrador, em vez da LAP, para essa função ([00:14:37](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.tkzygi4ihpdt)). Marcelo Rodrigues (Marcelinho) defende que a consulta passe pelo orquestrador para ter um domínio mais forte e controlado sobre os \*steps\* ([00:15:25](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.cpcgwiry0eqj)).
  - **\*\*Orquestrador como \*entry point\* REST e abstração da complexidade\*\***: O orquestrador funcionaria como um \*entry point\* REST, que consultaria a LAP e aplicaria filtros e transformações ([00:15:25](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.cpcgwiry0eqj)). Ele filtraria apenas os \*steps\* de cliente, ordenaria e pegaria o mais recente (última foto da tarefa) ([00:16:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.308p4zpypkdm)). Isso abstrai a complexidade de saber o que está pendente, informando apenas as próximas atividades ([00:15:25](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.cpcgwiry0eqj)).
  - **Cenário de múltiplas etapas paralelas e o papel do orquestrador**: Renan Santos concorda que a abstração é necessária devido ao cenário de múltiplas etapas paralelas (que não são sequenciais) ([00:16:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.308p4zpypkdm)). A dúvida é se o orquestrador deveria atuar como REST, visto que ele está sincronizado com a LAP ([00:17:14](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.8krvrdjsmwwl)). Renan Santos conclui que se o orquestrador já souber tudo o que está pendente sem precisar fazer toda a filtragem da LAP, ele seria o melhor para o papel ([00:18:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.o0m9bjp2tbph)).
  - **\*\*Benefício do agrupamento e contexto de \*steps\* no orquestrador\*\***: Debora Araujo Pereira reforça que o orquestrador (ou \*autoectance\*) traz o benefício do agrupamento e do contexto. Ele pode fornecer os \*steps\* pendentes no contexto do cliente, o que simplifica o trabalho do BFF ([00:18:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.o0m9bjp2tbph)).
  - **\*\*Visão de futuras \*steps\* (\*stepper\*) e macroetapas\*\***: A necessidade de mostrar um \*stepper\* no \*layout\* (indicando as etapas futuras do processo) requer que o sistema saiba quais são as etapas futuras ([00:19:05](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.hjjuvlbyh4o8)). Marcelo Rodrigues (Marcelinho) sugere que o orquestrador poderia determinar isso com base em sua configuração. Renan Santos concorda que o orquestrador deve ser sensível à modificação, sabendo quais \*steps\* serão necessários para um determinado \*lead\*, mesmo que a definição dependa de análises (isenção) ([00:19:45](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.gr14hyafps9m)).
  - **Modelagem de macroetapas no orquestrador**: O orquestrador conhece todos os \*steps\* no código, mas em voo sabe apenas o subsequente ([00:20:38](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.n7snvz455iqa)). Marcelo Rodrigues (Marcelinho) propõe ter uma modelagem de macroetapas fixa e estática dentro do orquestrador, relacionada ao \*step\* que as conclui ([00:21:32](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.m0hjsunrn5ks)). O orquestrador retornaria essas \*macro steps\* e o \*client tasks\*, oferecendo o contexto geral e a situação atual ([00:22:34](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.g343tymdpkyy)).
  - **\*\*Definição de \*client tasks\* e sua complexidade\*\***: O \*endpoint\* \`/client/tasks\` retornaria os próximos passos e as \*macro steps\*. Essa informação tem a ver com a modelagem do orquestrador e precisaria de validação com Aurélio ([00:22:34](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.g343tymdpkyy)). Mateus Alcova reforça a necessidade de o \*front\* ser "burro" (agnóstico/reativo) aos retornos do orquestrador, mesmo em \*tasks\* paralelas ([00:23:32](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.yc8w52i05v6y)).
  - **\*\*Uso de \*FlagSmith\* e testes A/B\*\***: Mateus Alcova sugere o uso de \*FlagSmith\* para testes A/B, como a ordem de \*steps\* em um fluxo não sequencial ([00:23:32](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.yc8w52i05v6y)). A dúvida é se o \*FlagSmith\* deveria ser configurado no \*front\* ou no orquestrador, para manter o \*front\* reativo ([00:24:33](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.epgxwkt6pcu0)). Renan Santos e Mateus Alcova veem o \*FlagSmith\* para definir a ordem das tarefas, permitindo que a BU defina o que aparece primeiro ([00:25:35](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.mnqnivz3bmp3)).
  - **\*\*Separação de responsabilidades: Orquestrador versus \*Front\*\*\***: Aurélio Saraiva entra na discussão e concorda que o orquestrador deve focar no ponto de negócio (o que é permitido fazer). O teste A/B e a sequência de telas são detalhes do \*front\*. No cenário de tarefas paralelas, o \*front\* decide a ordem de exibição ([00:26:16](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.hu9h98d3hg8i)). O orquestrador deve delegar o processamento das tarefas ([00:26:59](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.rqhay0gpvf94)).
  - **Flexibilidade e controle da ordem de exibição**: Aurélio Saraiva explica que, como as tarefas são obrigatórias, o avanço só ocorre quando todas são concluídas. A ordem de solicitação depende da experiência \*web\*, que é responsabilidade do \*front\*. Ele sugere que o orquestrador poderia enviar uma lista de prioridades para os \*steps\* para o \*front\* usar como sugestão, mas o \*front\* deveria ter a liberdade de mudar o fluxo ([00:27:57](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.gsciq6orahra)).
  - **Impacto da mudança de ordem no orquestrador (Temporal IO)**: A mudança de ordem no orquestrador (Temporal IO) geraria um \*workflow\* diferente (V2), o que exigiria processos rodando simultaneamente ([00:29:22](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.h72t8t4zvy5j)). Aurélio Saraiva conclui que não faz sentido ter essa ordem no orquestrador, pois isso traria complexidade e desorganização, sendo melhor que o \*front\* controle a ordem de exibição ([00:30:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.n33itg6tp3jk)).
  - **\*\*Sugestão de \*FlagSmith\* no BFF e retorno completo de \*steps\*\*\***: Mateus Alcova sugere o \*FlagSmith\* no BFF para gerenciar a ordem e o identificador de fluxo para métricas. Aurélio Saraiva enfatiza que o crucial é carregar tudo de uma vez, sem consultar o \*FlagSmith\* a cada decisão ([00:30:13](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.n33itg6tp3jk)). A fluidez da experiência do usuário seria destruída se fosse necessário esperar o Temporal IO, a LAP e a escuta de eventos a cada avanço ([00:31:12](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ayw5y2rnmje7)).
  - **\*\*Ordem de exibição e teste A/B no \*FlagSmith\*\*\***: A ideia é que o \*front\* saiba o \*workflow\* completo e carregue em memória as próximas etapas. Renan Santos propõe que o \*FlagSmith\* poderia retornar uma lista fixa da ordem das etapas ([00:32:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ve9lcj3is9y9)). O problema é que o \*FlagSmith\* precisaria de uma \*flag\* adicional para fazer teste A/B, embora o \*Analytics\* possa se virar comparando períodos. Aurélio Saraiva afirma que o \*Flagsmith\* permite o teste A/B usando audiência, mas é crucial que a ordem de execução persista para o usuário durante toda a jornada ([00:32:44](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.p3c6hdpl93dg)).
  - **Abstração da experiência do canal**: Marcelo Rodrigues (Marcelinho) argumenta que o orquestrador é agnóstico ao canal, então a experiência não deve estar nele. Ele se preocupa que a estrutura de priorização/ordenação possa ser centralizada em um serviço de experiência separado, parametrizado por canal, para ser compartilhado por vários canais (como web e WhatsApp) ([00:34:40](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.tnqxicju7r47)).
  - **\*\*LAP como fonte da verdade e o \*end point\* para \*steps\*\*\***: Aurélio Saraiva reitera que cada canal terá seu próprio BFF ([00:36:36](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.x0egr4cbujb0)). Ele sugere que, para a primeira entrega, a ordem de execução seja fixa e configurada no BFF ([00:37:35](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.1pbwbxnz9sjl)). A LAP deve ser a fonte da verdade para o estado atual, histórico e futuro ([00:47:20](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.sfhgu5epyl6u)). Aurélio Saraiva afirma que a inteligência de \*steps\* (como \*max date\* e filtros) deve ser encapsulada na LAP, criando \*endpoints\* inteligentes ([00:41:21](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.v8tq3khab77f)) ([00:43:39](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.eijc0acqmyf5)).
  - **\*\*Modelo de comunicação e \*endpoint\* LAP/Orquestrador\*\***: Aurélio Saraiva sugere que a LAP deve ter a inteligência de \*steps\* para evitar um sistema misto (metade consultando orquestrador, metade reagindo a eventos da LAP) ([00:43:04](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ghg862j41ngk)). Para obter futuras tarefas (\*stepper\*), a LAP teria um \*endpoint\* que acessaria o orquestrador, traduzindo e devolvendo os dados estruturados ([00:46:27](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.pr5knd7dh8a8)).
  - **\*\*\*Load\* inicial e o problema do \*delay\* no \*front\*\*\***: Mateus Alcova questiona se, após avançar \*steps\* e dar F5, a LAP conseguiria remover os \*widgets\* concluídos do \*workflow\* ([00:50:55](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.gmvm9eqyu817)). Marcelo Rodrigues (Marcelinho) aponta que há um problema de \*delay\* na atualização e que o \*front\* deve gerenciar seus próprios estados para evitar telas \*bugadas\* ([00:51:53](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.tvucflmiyyby)). O Ably é para processamento em \*background\* e telas de espera, não para \*steps\* sequenciais ([00:52:46](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.evgq6md133ps)).
  - **\*\*Uso do Ably para processos \*background\* e isenção\*\***: O Ably é usado quando a fila de \*tasks\* do \*front\* zera, para sair do modo de espera e receber atualizações assíncronas ([00:53:21](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.v53oxk5tqrfp)). Ele é especialmente útil para notificar sobre eventos de \*background\*, como o resultado de políticas de crédito ou isenção ([00:52:46](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.evgq6md133ps)) ([00:55:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.urynvymuiooo)).
  - **\*\*Natureza efêmera do Ably e a necessidade de \*end point\*\*\***: Aurélio Saraiva esclarece que o Ably é \*broadcast\* e efêmero; se não houver consumidores conectados, a mensagem se perde ([00:55:40](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ml09fe4zadi5)). Ele não persiste dados e não sobreviveria a um F5 ([00:56:16](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.k8llqmnua36)). Portanto, é necessário um \*endpoint\* (consulta inicial) para o \*load\* e o Ably para as atualizações em tempo real ([00:55:00](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.urynvymuiooo)) ([00:56:58](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.2cn3gsruq3nd)).
  - **Integração do Orquestrador e Tratamento de Erros:**:  Renan Santos discutiu o papel do orquestrador no processo de crédito e como a dependência de um serviço externo (EBLE) que não utiliza \*polling\* pode levar a erros não informados ou maltratados, causando travamentos na tela e exigindo que a pessoa force um F5. Gustavo Bertolino, Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) esclareceram que o principal problema nessas integrações é a falta de garantia de entrega e a ausência de confirmação do dado, o que poderia impactar como o \*front-end\* lida com esses cenários ([00:57:38](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.qh3dody5z3g7)). Aurelio Saraiva enfatizou que a biblioteca utilizada é robusta e garante a entrega, mas o foco deve ser garantir que a conexão no \*browser\* esteja estabelecida ([00:58:22](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.yh4o6aaugdag)).
  - **Gestão do Workflow pelo Front-end e Armazenamento de Dados (Store):**:  Mateus Alcova levantou preocupações sobre a necessidade de o \*front-end\* manter o \*workflow\* inteiro, sugerindo que teriam que usar um \*store\* para guardar esses passos, mas expressou receio em relação à perda de controle em casos mais graves, comparando com experiências passadas onde a esteira de processos travou ([00:59:11](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.dl56rs8ldf6v)). Aurelio Saraiva propôs que a lista de etapas, que inicialmente estaria no \*front-end\*, deveria residir no BFF (Backend For Frontend); ele explicou que, ao recarregar a tela (F5), o sistema deve bater no \*pod\*, carregar a lista completa de etapas (concluídas e pendentes) e permitir que o \*front-end\* prossiga com autonomia ([01:00:25](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.eelva3ckxtt1)).
  - **Estratégia de Persistência e Sincronização do Estado:**:  A equipe concordou que é importante evitar salvar informações críticas do \*workflow\* no \*local storage\* ou \*session storage\* do navegador, pois isso pode levar à persistência de dados defasados e a inconsistências com o \*back-end\*. Aurelio Saraiva reforçou que, em caso de F5, o BFF deve sempre retornar o estado atualizado do processo ([01:01:20](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.8q05pxg2hfeb)). Marcelo Rodrigues (Marcelinho) e Mateus Alcova discutiram o uso de um \*store\* em memória para manter a experiência fluida, concordando que a cada conclusão de tarefa, o sistema pode consultar novamente o \*endpoint\* para atualizar o \*store\* de forma assíncrona, garantindo que o estado não fique defasado ([01:02:40](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.1kuowud9ohhi)).
  - **Escopo e Próximos Passos do Desenvolvimento:**:  Renan Santos e Aurelio Saraiva concordaram que a sincronização de \*status\* em tempo real não é estritamente necessária para a primeira entrega e que o foco deve ser no caminho feliz do contrato, com a sincronização do \*status\* ocorrendo por requisições manuais a cada nova tela ou quando for necessário verificar uma mudança de \*status\*. Renan Santos confirmou que a lista de etapas para o \*front-end\* (o workflow) deve ser um \*enum\* fixo com a ordem, podendo residir no BFF, e preparou-se para discutir outro refinamento ([01:04:52](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.ne06zy8q7s)).
  - **Função do Orquestrador e Separação de Responsabilidades:**:  Gustavo Bertolino questionou por que o \*Low Application\* precisaria ir ao Orquestrador para obter as etapas, já que o \*Low Application\* já teria o \*status\* atual. Renan Santos explicou que o \*front-end\* precisa saber de todas as etapas possíveis (visão futura), mesmo daquelas que ainda não foram criadas, e que o Orquestrador é quem detém a informação de todas as etapas necessárias para fechar o item ([01:05:37](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.1w4oplouyy54)). Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino concluíram que essa arquitetura visa separar as responsabilidades, garantindo que o sistema consumidor conheça apenas o \*Low Application\* e não precise interagir com duas fontes da verdade (Low Application e Orquestrador) ([01:07:14](https://docs.google.com/document/d/16qVeu3P24Ti9r4nKt8KoWKNiros_ZpUgaM5D5JTc-zM/edit?ouid=108913238464406425154#heading=h.awccnhe3cgid)).

### Próximas etapas sugeridas

  - O grupo precisará desenhar como será a inserção exata do Ably, incluindo a inteligência de roteamento para evitar interrupção da tela de preenchimento.
  - Marcelo Rodrigues (Marcelinho) validará com Aurélio se faz sentido o orquestrador ser responsável pela visualização completa da orquestração e a tradução dos steps.
  - O grupo evoluirá o serviço da LAP para incluir inteligência, regras e validações (como max date e status pending) para que ele retorne dados mais completos, como as steps pendentes e próximas etapas, em vez de ser apenas um repositório de dados.
  - Mateus Alcova vai estressar o ponto de receio sobre o workflow e o store, e depois trará a SNC para o grupo.
  - Renan Santos vai mostrar a visão do front e como o time quer fazer para o pessoal do outro time, incluindo Mari.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0VqOAyhKWz1hWvnCtWhTDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## \[Orchestrator\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Mateus Alcova:** Ah, tá.  
**Marcelo Rodrigues (Marcelinho):** เ  
**Mateus Alcova:** Eh, nossa, o a aqui basicamente, eh, cara, esse é um outro ponto também que eu também tô em dúvida. Eh, pelo que eu entendi, o Ably ele Ah, boa, da hora. Eh, eu acho que o Abl é entre o front mesmo, tá integrado com ele. Eh, e segue o fluxo que o Aurélio tinha comentado, né, em algum lugar aqui que eu Deixa eu fiz pegar aqui onde ele tinha  
**Renan Santos:** Mas o Ablá ele deve ter um provider e um consumer ali,  
**Mateus Alcova:** comentado.  
**Renan Santos:** né? Imagina o provider ficaria lá na lápica no backend.  
**Mateus Alcova:** Ele vai ter que ficar no backend de auto equity.  
**Gustavo Bertolino:** de auto de L,  
**Mateus Alcova:** Isso. Auto actance.  
**Gustavo Bertolino:** né?  
**Mateus Alcova:** É, seria algum evento que eles eles iriam se comunicar ali e isso ia atingir o fronte,  
**Renan Santos:** Eu  
**Mateus Alcova:** né? E uma coisa importante que eu vi, Renan, eh, o ideal é a gente não trabalhar com Socket no lado do front, porque não faz muito sentido, porque não tem nada do front enviando o o que que o Ably, ele tem o eh server sends, que é o SSE, sabe?  
   
 

### 00:01:21

   
**Mateus Alcova:** Eh,  
**Renan Santos:** vi atrás.  
**Mateus Alcova:** isso vai funcionar, cara. Esse negócio é usado até para, sabe, WFood, Uber que fica informando aonde o carro tá.  
**Renan Santos:** La,  
**Mateus Alcova:** É assim que ele que o Frontend se comunica, cara. Acho achei muito legal, quer dizer, que o Fronchend recebe o evento, né? Achei muito massa esse o server sentí. Então, acho que pr pra gente vai ser muito bom assim, eh, ao invés de web socket, né?  
**Marcelo Rodrigues (Marcelinho):** É, por baixo dos panos, na verdade é um web socket que ele gerencia, né?  
**Mateus Alcova:** É,  
**Gustavo Bertolino:** Ah.  
**Marcelo Rodrigues (Marcelinho):** Imagina se uma mega infra que ele gerencie e já tem tudo pronto,  
**Mateus Alcova:** mas Uhum.  
**Marcelo Rodrigues (Marcelinho):** mas ele direciona, né, pra gente. Что?  
**Renan Santos:** Boa. Aí voltando ali,  
**Mateus Alcova:** Boa.  
**Renan Santos:** então a gente backend LAP vai emitir um evento nova step. Aut escutaria esse evento, acionaria o Abl ali para ele informar o front.  
**Mateus Alcova:** É. E o front tem algum listener ouvindo e de forma global mesmo e aí saberia  
   
 

### 00:02:16

   
**Renan Santos:** Ser o caminho.  
**Mateus Alcova:** redirecionar. Mas pelo que eu entendi com Aurélio,  
**Renan Santos:** Вот.  
**Mateus Alcova:** é só em alguns momentos, né, que esse Abol iria. Então assim, o front end tá entre se se comunicar com BFF, BFF, nosso back end e temporal IO e e outros momentos escutando o Abline, né, em processos mais assíncronos, pelo que eu entendi. Deixa eu  
**Renan Santos:** É o primeiro load, você vai olhar o back end mesmo para ver o status atual.  
**Mateus Alcova:** Aham.  
**Renan Santos:** O ABL vai servir pra mudança em tempo real, né? Pessoa tá na tela e mudou alguma coisa na step, você escuta para redirecionar, mas sempre que ele atualizar a tela, você vai olhar o BFF, tipo caminho BFF daqui.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Mateus Alcova:** Так.  
**Marcelo Rodrigues (Marcelinho):** é que eu acho que a gente vai precisar só desenhar como é que vai ser exatamente essa inserção da coisa, né? Eu acho que aqui, inclusive a gente não vai ser assim, tipo, ah, ele vai fazer o roteamento, né? Ele tem uma inteligênciazinha ali de saber qual o momento que vai rotear para não tirar a tela do da pessoa que tá preenchendo ainda.  
   
 

### 00:03:18

   
**Marcelo Rodrigues (Marcelinho):** De repente, ah, ele toma decisão, acaba tirando a tela,  
**Mateus Alcova:** Eh, Eh,  
**Renan Santos:** Boa. É,  
**Marcelo Rodrigues (Marcelinho):** vai ter uma fila,  
**Renan Santos:** ele ele na verdade vai só mandar o evento,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** né? Isso. O front vai decidir o que fazer com esse evento,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** né?  
**Marcelo Rodrigues (Marcelinho):** Acho que a gente vai ter que ter alguma inteligênciazinha no frontio que de empilhar essas coisas. Eu tenho até lá A, B e C para fazer. Ele meio que gerencia isso, né? Ah, beleza. Eu sei que tem, mas agora é  
**Mateus Alcova:** Cara, e Marcelinho, você tocou num ponto muito crucial, cara.  
**Marcelo Rodrigues (Marcelinho):** essa.  
**Mateus Alcova:** E se então o frontend não conheceu o Ably de tipo assim, eh, ter alguma coisa de volta pro temporal IO e reagir ali no temporal IO por conta desse desse dessa mudança bruta no fronto, sabe? Eh, entendeu?  
**Gustavo Bertolino:** Eh  
**Mateus Alcova:** Aí,  
**Marcelo Rodrigues (Marcelinho):** Então,  
   
 

### 00:04:00

   
**Mateus Alcova:** tipo assim, imagina assim, um temporal eu, beleza? ia orquestrar ali certinho, mas ele recebeu um evento do Abl que mudou ali o fluxo para ele orquestrar, entendeu? E aí fica gravado. E aí se o assim que o usuário avançar a gente sabe onde direcionar, entendeu?  
**Marcelo Rodrigues (Marcelinho):** É, é que eu acho que fala aí,  
**Mateus Alcova:** С.  
**Marcelo Rodrigues (Marcelinho):** fala aí,  
**Mateus Alcova:** Ah, faz  
**Gustavo Bertolino:** Não, pode ir.  
**Marcelo Rodrigues (Marcelinho):** Gus.  
**Gustavo Bertolino:** Depois eu eu acho que vou cortar o raciocínio aí. Pode  
**Marcelo Rodrigues (Marcelinho):** Não, é que é que eu acho que na verdade a gente precisa ver,  
**Gustavo Bertolino:** falar.  
**Marcelo Rodrigues (Marcelinho):** Mateus, assim a necessidade do Ablai. Eu acho que o Ably é uma excelente ferramenta, cara.  
**Mateus Alcova:** sentido.  
**Marcelo Rodrigues (Marcelinho):** Tá no cinto do Batman aqui pra gente usar. Agora a gente precisa ver se tem necessidade realmente, que nem você falou. E aí eu começaria primeiro a gente tentando estressar esse desenho ali, eh, para ver se faz sentido realmente ali, né?  
   
 

### 00:04:50

   
**Marcelo Rodrigues (Marcelinho):** É, porque eu acho que assim, faz sentido a partir do momento que não tem mais nada para fazer. Por exemplo, ao invés de ficar fazendo poling, vamos supor que acabou a a quantidade de tesques, certo? Acabou as as tarefas de usuário, eu tô esperando o processamento do server, eu vou ficar alguma tela de load, alguma tela de espera. Para eu sair dessa inércia da tela de espera, não compensa ficar fazendo polingidor. Aí que acho que entra a necessidade do apply.  
**Gustavo Bertolino:** M.  
**Mateus Alcova:** Agora entendi. Aham.  
**Marcelo Rodrigues (Marcelinho):** Então, quando a gente tá num estado de parking ali, tipo, ó, eu tô em espera, opa, agora acho que o Ablai entra em jogo porque eu ativo e deixo o listner lá. Na hora que tiver pelo menos uma, opa, abai me manda, eu pego aqui, carrego e já já dou redireir Ч.  
**Gustavo Bertolino:** Mas a dúvida agora para mim assim, eh nesse momento que o Ably precisa, eh, notificar o front para ele reagir eh diante de uma tela de aguardo, por exemplo, para ele não justamente para ele não ficar fazendo pulling ali no backend, o Ablia com o orquestrador ou com autoecity longe?  
   
 

### 00:05:54

   
**Gustavo Bertolino:** Porque agora eu fiquei na dúvida se é que se é de fato o sistema que ele tem que escutar,  
**Marcelo Rodrigues (Marcelinho):** E é um é um ótimo ponto.  
**Gustavo Bertolino:** sabe?  
**Marcelo Rodrigues (Marcelinho):** Acho que a gente tem que revisar assim qual pecinha que vai cuidar dessa parte, tá?  
**Gustavo Bertolino:** Porque eu entendi que a princípio o front ele é orientado ao orquestrador,  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Gustavo Bertolino:** a orquestração também, né?  
**Marcelo Rodrigues (Marcelinho):** isso  
**Gustavo Bertolino:** Então ele tem que ser muito eh ele tem que ser muito pautado nessa linha, tipo ele tem que reagir ao que o o orquestrador comanda, sabe? E aí, beleza? Para esse us case específico, a gente tem uma um case que eu não quero que o front fica fazendo pulling, eu quero que ele reaja a um a um evento que chega aqui por intermédio do Ably. Mas o Ably precisa dessa fonte, né? Tipo do evento que vai fazer o Ably notificar o front,  
**Marcelo Rodrigues (Marcelinho):** Sim, ótimo ponto.  
**Gustavo Bertolino:** né?  
**Marcelo Rodrigues (Marcelinho):** esse evento aí eu entendo que na verdade a gente tá falando aqui, né, de ah, ter ali o temporal, tal, mas na verdade a reação é tudo em cima do steps, né?  
   
 

### 00:06:51

   
**Gustavo Bertolino:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Então a gente precisa realmente de uma pecinha que escuta o steps e aciona o  
**Gustavo Bertolino:** Да.  
**Marcelo Rodrigues (Marcelinho):** ablai. E acho que esse é é o ponto. E aí a dúvida que fica é onde que vai est essa pecinha. É uma perninha do orquestrador, por exemplo. Pode ser uma tarefa,  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** uma paralela ali do orquestrador que ele vai escutar o step, ele vai amarrar as as pontas, sabe? Me parece fazer sentido. Acho que pode confirmar com Aurélio o que ele tava pensando nisso.  
**Renan Santos:** Tô tendo desenhar aqui, mas já vou trazer uma dúvida no primeiro item aqui, tá?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Eh, front carregou a tela inicial, usuário logou lá, ele vai fazer um get step, ele tem que saber qual que é step que tem para poder mostrar a rota.  
**Marcelo Rodrigues (Marcelinho):** Perfeito.  
**Renan Santos:** Vai bater no BFF. BFF vai saber isso de quem? A LAP tem um get de steps,  
**Marcelo Rodrigues (Marcelinho):** Sim, tem o get de steps.  
   
 

### 00:07:39

   
**Renan Santos:** imagina.  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
**Renan Santos:** Aí eu consigo pegar tipo last step, por exemplo.  
**Marcelo Rodrigues (Marcelinho):** Então, ela tem o step,  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** só que eu não sei, a gente precisa só entender aqui, porque eu acho que ele não vai consultar direto a LAP. Eu acho que ele vai consultar alguma visualização filtrada da LAP. Não faz sentido a gente expor. Bom, enfim, aí assim, é que tem o BFF, né?  
**Renan Santos:** Aqui é backend entre  
**Marcelo Rodrigues (Marcelinho):** É back end, né? É. Não, então beleza. Como tem o backend ainda, ainda daria.  
**Renan Santos:** isso.  
**Marcelo Rodrigues (Marcelinho):** Eu acho que sabe aquela visualização de timeline que a gente tem na na esteira atual de alta? É tipo  
**Renan Santos:** É, eu comentei lá, né?  
**Gustavo Bertolino:** Mas a gente replicaria essa estrutura pro pra nova  
**Marcelo Rodrigues (Marcelinho):** aquilo.  
**Renan Santos:** Mas assim,  
**Gustavo Bertolino:** esteira.  
**Renan Santos:** o BFF ele pode ter, tá? Ele pode fazer isso. Não precisa que o backend faça essa estruturação.  
   
 

### 00:08:23

   
**Renan Santos:** O próprio BFF poderia estruturar porque eu tô estruturando para o front. Se a gente entender que essa estruturação vai ser útil,  
**Marcelo Rodrigues (Marcelinho):** E  
**Renan Santos:** por exemplo, para outros canais que não estejam front, especificamente, aí deveria ficar no backend.  
**Gustavo Bertolino:** Perfetto.  
**Marcelo Rodrigues (Marcelinho):** exato.  
**Renan Santos:** Acho que é mais esse Mas poderia ficar no front inicial eu não faria,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** E e  
**Renan Santos:** tá, Marcel? Acho que sabendo a última step já é o suficiente. Eh, se vier uma lista de step, sem problema também.  
**Marcelo Rodrigues (Marcelinho):** isso uma lista.  
**Renan Santos:** O meu receio é que venha uma lista muito grande,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** cara.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** Venha toda a lista sempre.  
**Marcelo Rodrigues (Marcelinho):** não é exato. Não faz sentido. Assim, a gente não pode expor pro fronte nenhuma tarefa de back. Acho que vem aí. Aí aí que meio que as coisas se amarram, né? Lembra que eu tinha colocado lá que a gente tinha comentado, gas lá do de ter o type dela?  
   
 

### 00:09:04

   
**Marcelo Rodrigues (Marcelinho):** O step, ele vai ter um tipo de step que é é tarefa de usuário,  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** é tarefa de consultor ou é tarefa de sistema. E a gente vai filtrar e só vai mandar pro BFF ali pro Front nesse cenário o que for de cliente, é só o que for de cliente. Então já começa o primeiro filtro.  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** Aí acho que a gente ter a visão só de tarefas de cliente fluindo por esse canal. Agora o meu ponto de dúvida é se a gente deveria centralizar no orquestrador,  
**Mateus Alcova:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** por exemplo, o orquestrador dizer pra gente, sabe? ter essa visualização, porque eu entendo que hoje realmente é só o front, mas será que vai ser só o front ou será que é uma responsabilidade que deveria ser do orquestrador de repente para ele isolar essa coisa e já trazer essa visualização? Olha, eu quero uma visualização só de tarefas de  
**Gustavo Bertolino:** Ah, tá.  
**Marcelo Rodrigues (Marcelinho):** cliente.  
**Gustavo Bertolino:** Você tá com dúvida se é o BFF ou se é o orquestrador que tem que abstrair isso,  
**Mateus Alcova:** É,  
   
 

### 00:09:57

   
**Gustavo Bertolino:** né?  
**Mateus Alcova:** talvez seria legal tirar essa regra de negócio.  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Mateus Alcova:** do BFF, deixar ele bem só uma camada,  
**Gustavo Bertolino:** Bem sucinto.  
**Mateus Alcova:** uma camada assim que até,  
**Gustavo Bertolino:** Так.  
**Mateus Alcova:** sei lá, poderia criar novos tipos eh que o frontange precisa, sabe? Tipo, sei lá, um body, um contrato mais minucioso com eh com uma rota step, sabe? Uma tradução do que a LAAP retorna, entendeu? que só o front entende entre o front e o bfff entende. Eh, é assim que a gente tem feito em controle de fluxo, tá, pessoal? Mas esse nível aqui é um nível que eu nunca vai ser bacana criar e diferente.  
**Gustavo Bertolino:** que é uma tradução parecida com o que Autorfim faz,  
**Mateus Alcova:** Aham.  
**Gustavo Bertolino:** né, Marcelinho? Ele pega as coisas lá de step e para cada step no sentido de etapa mesmo de negócio, por exemplo, step de contract, ele pega a step bruta,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** auto refim, tá? Ele pega a step bruta e traduz para um step de contract mais na visão de timeline, ou seja, na visão que o app front tá interessado.  
   
 

### 00:11:02

   
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Gustavo Bertolino:** O orquestrador nosso aqui faça algo parecido nesse novo cenário,  
**Marcelo Rodrigues (Marcelinho):** Exatamente. Isso. Aquele conceito de timeline,  
**Gustavo Bertolino:** né?  
**Marcelo Rodrigues (Marcelinho):** ele é como se fosse uma view, né? Uma um modo de visualização,  
**Gustavo Bertolino:** Isso é uma uma modo de visualização do step,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Gustavo Bertolino:** né? são é a mesma entidade,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** porém vista de maneiras  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
**Gustavo Bertolino:** diferentes.  
**Marcelo Rodrigues (Marcelinho):** Acho que essa transformação aí. E aí me parece que fazer sentido.  
**Gustavo Bertolino:** Aí, aí, aí uma outra pergunta, tipo, aí você entende que eh nessa nova esteira o essa tradução ficaria no nosso orquestrador de fato?  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Gustavo Bertolino:** Aí uma uma dúvida tipo para todos,  
**Marcelo Rodrigues (Marcelinho):** eu acho que faz, acho que faria sentido,  
**Gustavo Bertolino:** tá?  
**Marcelo Rodrigues (Marcelinho):** tá? Acho que vale a gente só rever ali, eh, rever assim o que que o que que o Ar tinha pensado nesse componente, tá?  
   
 

### 00:11:51

   
**Marcelo Rodrigues (Marcelinho):** se ele é se a ideia dele é só a manipulação para falar os próximas etapas ou se ele seria responsável também por dar visualização completa de orquestração.  
**Gustavo Bertolino:** É,  
**Marcelo Rodrigues (Marcelinho):** E eu  
**Gustavo Bertolino:** eu tô pensando nisso assim, porque se é é responsabilidade do de fato do orquestrador também cuidar dessa do modo de  
**Marcelo Rodrigues (Marcelinho):** isso  
**Gustavo Bertolino:** visualização do seu dos seus interessados ali pro pelo do de um determinado step,  
**Marcelo Rodrigues (Marcelinho):** eu acho que sim, tá? Eu acho que esse serviço ele deveria ser centralizado,  
**Gustavo Bertolino:** sabe?  
**Marcelo Rodrigues (Marcelinho):** porque senão a gente vai criar um terceiro serviço para cuidar disso. Acho que uma uma responsabilidade dividida,  
**Gustavo Bertolino:** É, é, é. talvez um módulo dentro do orquestrador ele separadinho,  
**Marcelo Rodrigues (Marcelinho):** entendeu?  
**Gustavo Bertolino:** né, para ele saber tipo, ó, eu preciso traduzir pro fronte. Isso aqui, ah, é uma step de é como como você falou, né? Tem a tem as tesques de cliente, as tesques de backoffice, então o orquestrador saber também gerenciar isso,  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
   
 

### 00:12:40

   
**Marcelo Rodrigues (Marcelinho):** A fonte dele é quem?  
**Gustavo Bertolino:** né?  
**Marcelo Rodrigues (Marcelinho):** Steps do application. Então ele é uma visualização no ponto de vista de orquestrador,  
**Gustavo Bertolino:** É, é.  
**Marcelo Rodrigues (Marcelinho):** é que nem você falou aqui na autorrefim pé faz, né? Então ele você traz ali, mas ele traz uma visão de orquestrador,  
**Gustavo Bertolino:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** né, em cima da daqueles steps soltos lá que a lap tá só  
**Gustavo Bertolino:** Ja.  
**Marcelo Rodrigues (Marcelinho):** armazenando. Eu acho que faz sentido, sim, tá? Então acho que vai a gente seguir por essa proposta e a gente só valida ali com Aurélio se tá junto, mas eu acredito que em algum lugar vai ter que tá, né? Se não for nele, vai ser no BFF de repente, mas acho que existe  
**Mateus Alcova:** M.  
**Gustavo Bertolino:** É, é, e é interessante, né,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Gustavo Bertolino:** porque no no fluxo atual o a gente tem já o front ali, né, reagindo a eventos de timeline, né, a diferença é que ele faz o pulling, né? Então, ele faz o pulling a cada carregamento de tela.  
   
 

### 00:13:28

   
**Gustavo Bertolino:** Aí, nessa nova estrutura,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** a gente teria a vantagem de ter essa esse caminho oposto, né, com a BL ali ou essa estrutura de mais reativa  
**Mateus Alcova:** Boa, Gustavo. E benefícios é um pullem eh sempre tipo entre o próximo Widget,  
**Gustavo Bertolino:** mesmo.  
**Mateus Alcova:** sabe? Tipo, ele eh ele tá na etapa de Pix,  
**Gustavo Bertolino:** M.  
**Mateus Alcova:** preencheu o Pix ali e deu um continuar. Aí ele a gente envia pro BFF isso aí, retorna com sucesso. Beleza. Aí já começa o pull a próxima etapa de novo. Eh, mas é muito rápido, né?  
**Gustavo Bertolino:** Ага.  
**Mateus Alcova:** Uma Mas tem na parte de políticas realmente demora um pouco. Mas Renan, bem ótimo ponto que você colocou ali, porque eu fiquei na dúvida mesmo, BFF ia direto na Lap ou não? É isso tudo que a gente tá discutindo, né? Eh, ou será que é BFF e em auto e de lowans  
**Gustavo Bertolino:** Olha,  
**Mateus Alcova:** ali, no caso?  
**Gustavo Bertolino:** eu lembro que o Aurélio até tinha até tinha comentado sobre isso e ele falou que não havia problema do do front ir direto na na camada ali de da Lap,  
   
 

### 00:14:37

   
**Mateus Alcova:** Na lápina, né?  
**Gustavo Bertolino:** sabe? Do sistema Lap mesmo para pegar essa informação.  
**Mateus Alcova:** Aham.  
**Gustavo Bertolino:** Agora aí porque é uma chamada de ATI,  
**Mateus Alcova:** É.  
**Gustavo Bertolino:** né?  
**Marcelo Rodrigues (Marcelinho):** Eh  
**Renan Santos:** É,  
**Gustavo Bertolino:** De qualquer forma.  
**Renan Santos:** o meu ponto aqui,  
**Mateus Alcova:** Sì.  
**Renan Santos:** eu eu talvez não vi tudo da discussão, acho que Marcelinho pode até responder, já que ele comentário, eh, qual que é a vantagem de eu ter orquestrador especificamente aqui? Tipo, precisa ser especificamente o orquestrador ou poderia ser auto. Acho que esse que é o ponto, tá? Por não pode ser lap direto e quem deveria ser se não for ela, né? Acho que esse é o ponto.  
**Gustavo Bertolino:** É, não, para buscar de fato o status, eu aí eu eu entendo que poderia ser direto. Agora, a questão de reagir o ao ao evento, ao step, aí teria essa tradução feita pelo intermediada  
**Renan Santos:** Ah,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Renan Santos:** não.  
**Marcelo Rodrigues (Marcelinho):** mas isso é eh não,  
**Renan Santos:** Aí tá aqui embaixo. A de baixo aqui.  
   
 

### 00:15:25

   
**Marcelo Rodrigues (Marcelinho):** mas eu acho que até a consulta faz sentido passar pelo orquestrador,  
**Gustavo Bertolino:** pelo  
**Marcelo Rodrigues (Marcelinho):** tá? Porque lembra que a gente tava falando da questão de steps, de ter domínio dos steps de forma mais forte e controlada. Como é que eu vou, como é que eu sei o que que é pendente?  
**Gustavo Bertolino:** m.  
**Marcelo Rodrigues (Marcelinho):** Ó, o BFF ele vai me falar: "Me dá os steps pendentes do cliente". O orquestrador, ele sabe que o pendente é pending, por exemplo, ele tem a condição de saber que o step type é pending. Então ele abstrai isso para ele. Em nenhum momento você precisa passar que é um step type pending. Você só acessa essa rota, ele já sabe que é o pending que eu vou ter que mandar aqui. É uma rota exclusiva de saber, olha, me dá as próximas atividades.  
**Mateus Alcova:** Já.  
**Renan Santos:** Tem um outro  
**Gustavo Bertolino:** E pro e pro orquestrador seria um entry point rest ao invés do de  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** um consumer  
**Marcelo Rodrigues (Marcelinho):** Exato. o entry point lá que vai est o rest.  
   
 

### 00:16:13

   
**Gustavo Bertolino:** cáfica.  
**Marcelo Rodrigues (Marcelinho):** E aí o que que ele faz? Ele faz uma camadinha de abstração. Ele vai lá, consulta, por exemplo, os steps de low application. Só que aqui ele aplica o filtro e transformação. Por ele vai ter que ordenar, pegar o mais, vai ter que filtrar só os client, vai ter que pegar só as tesques, a última foto da tesque, né? Porque eu imagina que eu tenho lá pende. Eu tenho que pegar a mais recente e olhar se ela tá como pending. Então tem uma complexidade um pouquinho, não é simplesmente pegar o step do jeito que tá e traduzir e trazer.  
**Renan Santos:** Eh, cara, eu concordo. Eu até ia dar um argumento a favor, mas na minha cabeça agora virou não tomo a favor também. Tanto faz, tá? Porque eu ia falar que tem o cenário de mais de uma mais de uma etapa disponível.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Renan Santos:** Então, ah, foi aprovado em crédito, vai pra próxima etapa. A próxima etapa é offer, vistoria, documento, dados adicionais. Todas essas são eh paralelas, elas não precisam ser sequenciais.  
   
 

### 00:17:14

   
**Renan Santos:** Então, realmente eh eu precisaria filtrar. Eu consigo fazer isso direto na lap? Consigo. Eu posso pegar na láp tudo que tá pending. Então essa é minha dúvida, tá? Tipo do orchestrator funcionar como rest, porque na teoria tudo que o orchestrator sabe, ele tá sincronizado com a lap. Tudo que o orquestrator tomar de decisão,  
**Marcelo Rodrigues (Marcelinho):** Sì.  
**Renan Santos:** eh, ele vai avisar lá, tipo, ó, step agora é pending, agora bota step e tal. Eh, talvez esse filtro seja ruim, porque pro pro BFF fazer nesse momento, tá? Aí a gente vê o que que faz mais sentido, porque na prática eu posso ter replicado várias vezes o mesmo step, né? Pending p e refluxo, pending de novo e fica tipo vários itens. Eu teria que sempre buscar qual que é o último de cada uma das etapas para saber, para ter aquela visão de timeline que a gente fala, né, que é o que hoje a nossa timeline faz, algo assim. Só que na minha cabeça não era o restrator, cara, que devia fazer. Eu não acho que ele deveria, a não ser que ele tenha uma inteligência melhor de já me falar específico que acho que é o que você falou, né?  
   
 

### 00:18:13

   
**Renan Santos:** Oestrador já sabe tudo que é pending sem precisar fazer todo o filtro de lápis. Aí para mim ele é bem melhor mesmo para fazer esse papel. Aí a minha dúvida é só tipo se ele deveria funcionar dessa forma com rest mesmo, consultar  
**Debora Araujo Pereira:** Mas aí eh,  
**Renan Santos:** coisas.  
**Debora Araujo Pereira:** o orquestrador tem o benefício do do agrupamento, né? Porque imagina que o BFF pega direto da LAAP e faz esse filtro de, ah, eu quero só o pendente, eu sei como é que pega, é o mais recente, mas esse step faz sentido para mim, sabe? vai vir um monte de step para ele que talvez nem faça sentido.  
**Marcelo Rodrigues (Marcelinho):** Exato. Ele vai ter que filtrar a client, né?  
**Debora Araujo Pereira:** E se a gente usa eh se tem se tem algum orquestrador fazendo isso,  
**Marcelo Rodrigues (Marcelinho):** O type ele vai ter que filtrar.  
**Renan Santos:** Sì.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Debora Araujo Pereira:** ou seja lá o autoectance também fazendo isso, ele vai com uma cerra de exemplo, ele vai trazer os pendentes. Vai trazeros pendentes de que contexto? Do contexto que eu quero. Ah, é do contexto do cliente.  
   
 

### 00:19:05

   
**Debora Araujo Pereira:** Beleza? Então, só tenho essas etapas aqui agora. Essas aqui já estão concluídas.  
**Marcelo Rodrigues (Marcelinho):** Exato. Exatamente. Aqui, na verdade, eu coloquei pain aqui, mas seria vai client e ps next steps.  
**Renan Santos:** Talvez next steps,  
**Debora Araujo Pereira:** Просто  
**Marcelo Rodrigues (Marcelinho):** Boa,  
**Renan Santos:** cara,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renan Santos:** available steps, sei lá,  
**Marcelo Rodrigues (Marcelinho):** Pend  
**Renan Santos:** porque o eu entendi que o na verdade o orquestrador não, a lápis vai ser assim, né? Orquestrador ele já sabe quais são todas as steps, né? Ou não,  
**Marcelo Rodrigues (Marcelinho):** orquestrador.  
**Renan Santos:** o orquestrador sabe, né?  
**Marcelo Rodrigues (Marcelinho):** As pendentes,  
**Renan Santos:** Ah,  
**Marcelo Rodrigues (Marcelinho):** sim, as pendentes ele sabe.  
**Renan Santos:** é bom ponto tá desc.  
**Marcelo Rodrigues (Marcelinho):** Ele não sabe as futuras. Ninguém sabe as  
**Renan Santos:** Então,  
**Marcelo Rodrigues (Marcelinho):** futuras.  
**Renan Santos:** talvez ele tenha que saber as futuras, cara, porque lá no layout a gente tá prevendo colocar um stepper que vai contar em qual etapa a pessoa tá.  
   
 

### 00:19:45

   
**Marcelo Rodrigues (Marcelinho):** Então, mas a é que eu acho que assim,  
**Renan Santos:** Eh, isso varia,  
**Marcelo Rodrigues (Marcelinho):** aí depende, tá? O, eu acho que o orquestrador aqui,  
**Renan Santos:** né?  
**Debora Araujo Pereira:** Pronto.  
**Marcelo Rodrigues (Marcelinho):** a gente poderia fazer esse stepper aqui. Aí, que entra o ponto do orquestrador aqui na jogada também, porque aí vai depender da configuração dele. Isso é sensível à mudança de configuração, porque ele chega aqui, então talvez sim, pode colocar lá, um macro step, né? Talvez a gente colocar uma indicação,  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** então isso que eu falar, ele ser sensível à modificação não tem problema, desde que para determinado lead ele saiba me dizer quais vão ser as steps para aquele lead. Talvez ele não saiba, não saiba desde o começo, porque ele depende das análises também,  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Renan Santos:** né? Tipo, se faz, se for ser exemplo em vistoria,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** não precisa step de vistoria. ele vai tentar, ele vai ter que ser eh ouvir esses eventos de isenção, mas em algum momento ele sabe quais são daí, porque ele sabe todas as que existem e ele sabe em quais eu não vou precisar.  
   
 

### 00:20:38

   
**Renan Santos:** Então ele consegue limitar, né? Tipo de pós oferta, vamos dizer que o stepper começa só pós oferta, pelo que eu lembro do layout agora, tá? Eh, então na tela de oferta é onde normalmente, antes de entre a tela de oferta ali, é normalmente onde a gente roda essas análises para identificar o que que vai ser isento ou não, que é basicamente o que muda ali na ordem, né? Acho que daria para ele fazer até essa visão timeline.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** Não precisa ser exatamente como uma timeline que a gente tem, sabe? Mas ele poderia retornar tipo os steps mesmo, não nem não só next, né? Podia trazer esses steps porque já foram,  
**Gustavo Bertolino:** É, e uma dúvida também,  
**Renan Santos:** enfim.  
**Gustavo Bertolino:** tipo, quando vocês falam o orquestrador não sabe o que vai vir no futuro, ele só sabe o próximo passo, certo? A partir de um de um step, ele sabe qual o próximo próximo passo a ser feito, certo?  
**Marcelo Rodrigues (Marcelinho):** Isso. Ele só sabe o imediato porque assim,  
**Gustavo Bertolino:** É,  
**Marcelo Rodrigues (Marcelinho):** não que ele não saiba, tá?  
**Gustavo Bertolino:** é porque ele ele ele conhece assim,  
   
 

### 00:21:32

   
**Marcelo Rodrigues (Marcelinho):** Dá,  
**Gustavo Bertolino:** ele tem o ele tem ele tem abarcado ali no código todos os steps,  
**Marcelo Rodrigues (Marcelinho):** ele tem o código.  
**Gustavo Bertolino:** né? Assim,  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Gustavo Bertolino:** é só em voo que ele vai saber apenas o step subsequente,  
**Marcelo Rodrigues (Marcelinho):** isso, exatamente.  
**Gustavo Bertolino:** né?  
**Marcelo Rodrigues (Marcelinho):** É que o que que é que acontece? Isso aqui implica você ter duas modelagens. uma modelagem do do coiso lá, por exemplo, da do temporal ali, como que ele funciona, mas de repente um cadastro, um cadastro só fixo, estático de macroetapas, por exemplo, relacionadas a qual step fala que aquela macroetapa tá concluída, por exemplo, sabe? Algum cadastro que fica ali junto no orquestrador,  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** eh, para determinar isso, sabe? Mas aí esse cara aqui, ó, que é o clientks, ele poderia de repente ter que nem o Renan falou, next steps, mas tem macro steps, entendeu? Eh, tipo macro steps, o contexto geral, sabe? Não, só os pending.  
   
 

### 00:22:34

   
**Marcelo Rodrigues (Marcelinho):** E aí, então,  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** toda vez que ele consultar isso aqui, ele vai consultar esse metadado aqui de quais são a as tarefas macro para fazer, quais já estão concluídas ou não. Esse tipo de informação ele obteria aqui. E realmente eu acho que isso aqui tem muito a ver com o orquestrador porque é na modelagem dele. Então acho que a gente expande um pouquinho aquele aquela configuração que a gente tem de produto. Não fica só o desenho do temporal, a gente teria um cadastrinho dessas macroatividades visão front end para desenrolar, né? E o relacionamento de qual step, por exemplo,  
**Gustavo Bertolino:** Ага.  
**Marcelo Rodrigues (Marcelinho):** que concluído ele vai marcar a macrostep como concluída. Aí aqui assim, eu tô falando da minha leitura, tá? Acho que vale tudo. A gente vai lidar com Aurélio depois se isso faz sentido, tal, porque acho que isso que mais detalhe técnico, a gente não discutiu  
**Gustavo Bertolino:** S  
**Marcelo Rodrigues (Marcelinho):** ainda. Mas aqui eu acho que faria sentido a gente ter então algo como barra client/ks, né?  
   
 

### 00:23:32

   
**Marcelo Rodrigues (Marcelinho):** E aqui ele retornar esse tipo de coisa. Quais são os próximos passos e quais são os macresteps? Vai que no meio do caminho mudou. De repente a gente atualiza na tela já automaticamente. Gente,  
**Renan Santos:** Isso.  
**Mateus Alcova:** E pessoal, eh também eu queria entrar no ponto que o Renan comentou das tesques em paralelo ali, que ele, tipo assim, não é obrigatório, não tem um fluxo para ele seguir, né? Eh, ele só tem que completar essa essa aqueles steps, aquele exemplo que você deu, né, Renan? Você consegue voltar que eu esqueci dos exemplos? Eh,  
**Renan Santos:** Eh Eh Eh  
**Mateus Alcova:** lembra aquelas aquelas caixinhas que ficam Ah, tá ali em cima, né? Verdade. Isso. Isso aí,  
**Marcelo Rodrigues (Marcelinho):** is  
**Mateus Alcova:** ó. Ó. E aí, pensando nesse nesse ponto, o que que vocês acham de deixar o front burro? Eh, e até se for implementar alguma, a ideia é essa, né? Desde sempre, né? Deixar o front change bem reativo ao que o o orquestrador retorna, né?  
   
 

### 00:24:33

   
**Mateus Alcova:** Mas esse é um ponto muito bom pra gente colocar eh teste AB, né? para garantir, sei lá, vai que uma etapa antes, ela é ela tá convertendo mais, esse tipo de coisa assim. Só que aí nesse ponto que a gente tá usando o flag smith,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Mateus Alcova:** né? Eh, a gente poderia colocar o flag smith direto no no orquestrador, talvez, entendeu? Não,  
**Renan Santos:** Eu  
**Mateus Alcova:** no fronte, tipo, deixar o front tipo, mano, o que você mandar para mim eu tô redirecionando e não configurar algo lá dentro dele. Deu, não sei se vocês concordam com isso,  
**Renan Santos:** só não entendi o Flexmit aí, o que que ele  
**Mateus Alcova:** tá? Ó, por eh,  
**Renan Santos:** faria.  
**Mateus Alcova:** a gente tem um processo que esse esse exemplo mesmo, eh, ele não é ele não é um fluxo claro assim, né? Eu posso escolher o que eu quiser redirecionar, certo? Mas e se negócio quiser deixar ele claro,  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Mateus Alcova:** entendeu? E tipo, pô, para para mim tá convertendo mais colocar dados de endereço antes,  
**Renan Santos:** Ah,  
   
 

### 00:25:35

   
**Mateus Alcova:** entendeu?  
**Renan Santos:** o flexmate seria para fazer um teste AB se diz ali,  
**Mateus Alcova:** Exato. Entre esse fluxo aí, sacou? Só que ao invés de configurar ele no front end,  
**Renan Santos:** tá?  
**Mateus Alcova:** configuraria ele no cara aí. Aí eu não sei, é no orquestrador, talvez, entendeu?  
**Renan Santos:** Bom,  
**Mateus Alcova:** Eh,  
**Renan Santos:** eu quero eu quero complementar a dúvida também, tá?  
**Mateus Alcova:** Aham.  
**Renan Santos:** Eh,  
**Gustavo Bertolino:** Ja.  
**Renan Santos:** onde a BU vai conseguir mudar o que que aparece primeiro, o que que aparece depois, se é no orquestrador,  
**Mateus Alcova:** Legal.  
**Renan Santos:** se vai ter que ter um sistema, um flexmit, o que, onde que vai ficar esse  
**Marcelo Rodrigues (Marcelinho):** acho que assim,  
**Renan Santos:** domínio?  
**Marcelo Rodrigues (Marcelinho):** pelo que eu entendi, né, que o também trouxe, é que a gente não pode misturar uma coisa com a outra, tá? Acho que são dois separados. Ó, chegou em boa hora.  
**Mateus Alcova:** Aê, orelha entrou, velho. Que bom.  
**Marcelo Rodrigues (Marcelinho):** Me corrige aí o meu ponto de vista,  
   
 

### 00:26:16

   
**Mateus Alcova:** Aí,  
**Aurelio Saraiva:** Oi,  
**Marcelo Rodrigues (Marcelinho):** Aurélio.  
**Mateus Alcova:** pô,  
**Marcelo Rodrigues (Marcelinho):** Se eu falar besteira aqui, eh, a gente tava falando assim da diferença,  
**Mateus Alcova:** da hora.  
**Marcelo Rodrigues (Marcelinho):** onde que a gente vai atuar em cada coisa,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** o que que orquestrador vai fazer e o que que front vai fazer. Pelo que eu entendo, é o orquestrador, ele vai focar nesse ponto de negócio. O que que negócio permite fazer? Eu posso pegar o documento de identificação, eu posso pegar isso tudo ao mesmo tempo. Agora, teste de tela AB, sequência de tela, aí é detalhe de front end, teria que ficar parametrizado no front end. Acho que o orquestrador não vai entrar nesse ponto. É um detalhe mais micro.  
**Aurelio Saraiva:** Isso.  
**Renan Santos:** Tá aí.  
**Aurelio Saraiva:** Correto.  
**Renan Santos:** Então, nesse cenário, então, o front, eu tenho quatro etapas que que eu posso mostrar na ordem que eu quiser.  
**Mateus Alcova:** Entendi.  
**Marcelo Rodrigues (Marcelinho):** Exo.  
   
 

### 00:26:59

   
**Renan Santos:** Fronte decide a ordem.  
**Gustavo Bertolino:** É, por exemplo, você quer você quer rodar só você quer,  
**Mateus Alcova:** Legal.  
**Gustavo Bertolino:** tipo, fazer um teste AB eh mostrando as quatro tarefas de usuário e um teste AB mostrando só duas tarefas de usuário. Ah, vamos ver qual que vai ter mais conversão aqui. Eu acho que isso é uma regra do fronte, porque é a maneira como ele quer exibir as telas. Agora, o orquestrador,  
**Mateus Alcova:** Perfeito.  
**Gustavo Bertolino:** ele vai se encarregar de pegar essas tarefas e fazer eh delegar o processamento dessas tarefas,  
**Aurelio Saraiva:** Isso, porque o que acontece,  
**Gustavo Bertolino:** né?  
**Mateus Alcova:** Legal.  
**Aurelio Saraiva:** tá? Essas tarefas aqui, tá? Eh, assim, são tarefas que o usuário precisa concluir, tá? Em que etapa, eh, isso depende da da experiência, tá? E, por exemplo, assim, eh, quando a gente tá olhando pra jornada web, a gente tá falando de telas, mas quando eu tiver falando de IA em processo, eu tenho fluxo não linear. de tela, sabe? Eu posso estar coletando dados, de repente coletar dados bancárias, de repente coletar mais outras coisas, né?  
   
 

### 00:27:57

   
**Aurelio Saraiva:** E talvez eu tenha que avisar que eu completei aquela aquela etapa em momentos distintos, certo? O ponto é, eu só vou avançar quando as quatro tarefas foram concluídas, porque elas são obrigatórias, né? Aí como elas foram foram solicitadas pela experiência web, né? Isso é responsabilidade da da web, tá? O que eu acho que talvez ela pode ter, tá, só pra gente também reduzir a carga, a carga do front, porque às vezes eu não quero também fazer teste AB. Eh, o orquestrador pode enviar um atributo lá para step com tipo uma lista de prioridades, beleza? A prioridade eh é é documentoscopia, depois biometria, depois bá bá bá. Aí o frontend, beleza, ele vai receber essas prioridades, ele pode ele pode ordená-la e assim, mas ele pode também, né, eh, por conta própria mudar o o fluxo, tá? Então, tava imaginando alguma coisa assim, tá? Mas eh eu deveria ter ser livre para pra gente experimentar nesse nesse fluxo aqui, tá?  
**Renan Santos:** Nesse caso aí do orquestrador, se ficasse com o orquestrador, por exemplo, e a BU quer mudar, tipo, ah, o agora eu quero que a que vá para boto biometria primeiro, eles iriam lá no temporal, no temporal.  
   
 

### 00:29:22

   
**Renan Santos:** seria feita essa configuração, tipo, alguém da BU teria que ir no temporal ou seria não seria código, imagino, né? Acho que é algo configurável daí,  
**Aurelio Saraiva:** É, e tal, deveria ser no próprio no frontend,  
**Renan Santos:** né?  
**Aurelio Saraiva:** eu acho, né? É que talvez é que sim, se deixar esse priority ali no Isso,  
**Renan Santos:** Se deixar no front, eu vou ter B de código. Eu preciso para fazer uma B,  
**Aurelio Saraiva:** isso,  
**Renan Santos:** eu preciso ir lá no código e mudar.  
**Aurelio Saraiva:** mas do orquestrador também.  
**Renan Santos:** Ah, esse cara que era dúvida. Orquestrador eu tenho tipo um um dashboard lá do temporal que eu tenho uma lista, eu posso ir lá e só mover a lista para cima e tapa ser essa agora.  
**Aurelio Saraiva:** Isso, isso.  
**Renan Santos:** Não vai ter isso,  
**Aurelio Saraiva:** Eh, e não só eh,  
**Renan Santos:** né?  
**Aurelio Saraiva:** não só vai ter que mudar o código, mas se eu mudar essa uma numeração ali, eu vou gerar um workflow diferente, né? Se eu não me engano, é isso, né, Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** P assim, se eu troquei qualquer coisa de valor ali assim, né, ele vai mudar o tipo de workflow, ele vai ter que ter entender que é uma V2, né?  
   
 

### 00:30:13

   
**Aurelio Saraiva:** E eu vou ter que ter processos rodando os dois simultâneos, né? Talvez a gente tem que pensar aí,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** né? É, talvez não faça sentido ter esse não, tá? A gente pode acabar trazendo coisas para cá. Ah, muda o valor aqui e começa a gerar vários subversões do workflow, né? rodando e a gente vai virar uma bagunça, hein? É melhor que o frontend tenha uma ordem lá do do que exibir.  
**Mateus Alcova:** É, que vocês acham então de um flag smith no lado do BFF ali, no caso, aí o front, o app em si, camada de client fica bem bem agnóstico mesmo ao que é retornar. do dele, né?  
**Renan Santos:** Você diz para ter a ordem do que vai aparecer nesse flag smit  
**Mateus Alcova:** É,  
**Renan Santos:** flag.  
**Mateus Alcova:** talvez isso e e o identificador de fluxo também para enviar via evento para alguma plataforma nossa, né? O segment, por exemplo, pra gente conseguir metrificar que o fluxo que eu escolhi ali a ordem é Y.  
**Aurelio Saraiva:** Isso. Acho que o ponto é só carregar toda eh tudo de uma vez só,  
   
 

### 00:31:12

   
**Renan Santos:** É que eu entendi,  
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** tá? Eu acho que esse é o ponto importante, tá? Eh,  
**Mateus Alcova:** ah, legal.  
**Aurelio Saraiva:** e não consultar o flagsmit a cada a cada decisão,  
**Mateus Alcova:** A cada próximo Модгать.  
**Aurelio Saraiva:** tá? Porque por que que a gente não colocou isso dentro do do orquestrador, tá? É porque, cara, fluxo de tela, imagina só, eu cliquei no botão avançar lá, né? Aí eu avancei o o processo, eu bato na lap, né? faça o processo, manda para pro temporal. Temporal tem que depender da LP e aí depois tem que escutar um evento. Ou seja, o usuário tá esperando. Eu acabei, eu eu destruí, né, eh, a experiência do usuário com uma fluidez de avançar de tela,  
**Mateus Alcova:** Ah, entendi. Agora mais a fundo também a sua ideia, Aurélio,  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** é tipo já retornar tudo, né?  
**Aurelio Saraiva:** Porque já já deveria já deveria  
**Mateus Alcova:** Todo as caixinhas já o fluxo completo que ele Ah,  
   
 

### 00:32:00

   
**Aurelio Saraiva:** retornar, por exemplo,  
**Mateus Alcova:** entendi,  
**Aurelio Saraiva:** qual que é o eh qual que é a ideia?  
**Mateus Alcova:** cara. Sim.  
**Aurelio Saraiva:** Então o front end eu acho que tem que ter já cara, qual que seria a ideia de de workflow, né? Eh, cara, carregar em memória ali, né? Claro, se der F, ele carrega novamente, né? Mas já carregar em memória, cara, terminei essa etapa, qual que é a próxima,  
**Marcelo Rodrigues (Marcelinho):** Quais as próximas,  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** e aí aí são dois são dois duas possibilidades,  
**Aurelio Saraiva:** né?  
**Renan Santos:** tá? Dá para ter um fixo, uma flag fixa que retorna só uma lista de etapa de ordem de etapas, tá?  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** Ele não vai retornar status nem nada porque é fixo. Não seja tipo isso aqui, ó. Eu vou ter uma listinha lá que vai ter os status aqui na ordem. Se alguém quiser trocar da BU, basta eles irem lá no FlexMIT e trocar, tipo, ah, eu quero Pix agora antes de dados adicionais, salvo, acabou, passa para todo mundo.  
   
 

### 00:32:44

   
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** Qual que é o problema aqui? Eles não conseguem fazer a B nesse formato, caso eles queiram testar, tipo, putz, metade dos usuários para um, metade pro outro, não teria como.  
**Aurelio Saraiva:** Uh.  
**Renan Santos:** Eles precisariam ainda de uma flag adicional, tá? É o único ponto assim, acho que de dúvida, mas cara, Analytics consegue se virar com temporal, eh, temporal no não i com dados temporais no caso,  
**Aurelio Saraiva:** Aham.  
**Renan Santos:** né? Tipo, pega a última semana, deixa uma semana ao contrário e compara o que que foi.  
**Aurelio Saraiva:** É, não.  
**Renan Santos:** Não é o ideal,  
**Aurelio Saraiva:** Sim,  
**Renan Santos:** mas funciona.  
**Aurelio Saraiva:** mas dá para dá para fazer isso aí no flag smit também, tá?  
**Renan Santos:** Funciona  
**Aurelio Saraiva:** Assim, porque assim, eu posso ter uma única flag, tá? Eh, e vários valores para ela, sabe? E aí é,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** com segmento lá.  
**Marcelo Rodrigues (Marcelinho):** você pode botar um Jon,  
**Aurelio Saraiva:** eu tô controlando,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** eu tô controlando pelo fluxo, né, pela, pela transação, até porque, né, porque assim, se eu tenho uma ordem de execução aqui, né, eu tenho que garantir que aquela ordem de execução é a mesma e pro usuário até o fim,  
   
 

### 00:33:35

   
**Aurelio Saraiva:** enquanto a LAP tá ativa, sabe? enquanto aquela a translação tá ativa, porque imagine só se eu tenho uma única fonte aqui,  
**Gustavo Bertolino:** Yeah.  
**Aurelio Saraiva:** né, e eu não tô fazendo associação com o usuário diretamente, né, eh, alguém vai lá no Flexmit, moda ordem agora Pix é é agora antes de de identidade, né? Eh, aí o usuário já passou ali pro processo, de repente mudou, mudou a ordem ali, né? Ou talvez a interface, não, cara, não vai conseguir gerenciar corretamente, sabe? Eu eu mudei a ordem de execução, né, de de alguém que tava em andamento. Então é importante que é que uma jornada ela começou, né, e elas persiste até o final, né? Então a gente tem que pensar nessa estrutura do Flagsmith aí para ter isso, tá? Porque o Flexmit não é não é para ser tugle, né? Ele é para ser o recurso de de testa B mesmo, que é usando audiência para fazer bifocação. Aí sim, aí a gente consegue fazer isso que você citou, tá, Renan? Lá, Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** É, não tô pensando aqui ainda.  
   
 

### 00:34:40

   
**Marcelo Rodrigues (Marcelinho):** Eu acho que até mudou um pouquinho assim, né? Eh, eu eu ia falar talvez no orquestrador, mas realmente acho que não faz sentido tá no orquestrador porque aquilo, a experiência é inerente ao canal. O orquestrador é agnóstica canal. Eh, eu não sei se de repente faria sentido ele abarcar alguma coisa de experiência ou se a gente vai centralizar, porque o meu receio é o BFF. Eh,  
**Renan Santos:** Eu  
**Marcelo Rodrigues (Marcelinho):** ele tá separado aqui no canal, mas será que essa estrutura de priorização, ordenação, ela não poderia ser compartilhada através de canais a estrutura em si de parametrização e talvez ele ser como se fosse uma perninha do orquestrador aqui, um pedacinho que seja experiência.  
**Renan Santos:** acho que as duas coisas funcionam, tá? Eu poderia ter a mesma ordem em todos os canais e eu poderia querer ter ordens diferentes também. Por exemplo, pode ser que na web pedir o Pix primeiro é melhor do que no WhatsApp. No WhatsApp deveria pedir o Pix por último e converte mais. Acho que eles teriam essa liberdade, sabe? Quem for implementar uma interface para fazer isso aqui via WhatsApp, por exemplo,  
   
 

### 00:35:35

   
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** seja com a, enfim, eh, eles teriam essa liberdade de poder ordenar lá também conforme a necessidade.  
**Gustavo Bertolino:** Mas quem quem faria essa quem faria essa ordenação?  
**Renan Santos:** Então, acho que isso camisa  
**Gustavo Bertolino:** Quem a a ordenação estaria no Flagmit para cada um desses canais?  
**Renan Santos:** poderia aí de novo,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** tipo aqui o flexmit ainda é só a ideia, né? Eu nem tenho certeza se é a melhor ideia ter isso fixo no no flexmit ainda, se não é ideal ficar,  
**Gustavo Bertolino:** M.  
**Renan Santos:** sei lá, fica fixo no código mesmo e se alguém quiser testar, implementa uma flag só para fazer o AB, testar e fechar com tals,  
**Marcelo Rodrigues (Marcelinho):** É, é que nesse ponto aqui a a experiência,  
**Renan Santos:** sabe?  
**Marcelo Rodrigues (Marcelinho):** por exemplo, poderia ser uma coisa apartada doistrador, ela não tem relação, apesar de poder nascer, por exemplo, como se fosse o o um uma coisa única ali de monolito,  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** né? E aí o BFF se comunicaria aqui e essa gestão de experiência, ela pode ser parametrizada por canal. Então ela que lida com a complexidade do Flexmi e passa para cá.  
   
 

### 00:36:36

   
**Marcelo Rodrigues (Marcelinho):** E aí qualquer outro canal, não necessariamente BFF,  
**Renan Santos:** Eu  
**Marcelo Rodrigues (Marcelinho):** pode ser o canal de AA, ela bate aqui e também aproveita da mesma experiência, conforme a configuração do canal dela.  
**Renan Santos:** acho que funciona também. Eh, o ponto é, o orquestrador deveria fazer esse trâmite de ir no flagsmit, pegar isso para poder montar a ordem. Se não tiver problema, que ele faça isso,  
**Gustavo Bertolino:** É dúvida,  
**Renan Santos:** acho que funciona bem.  
**Gustavo Bertolino:** os diversos canais vão passar por o mesmo BFF ou cada BF cada canal tem um BFF específico?  
**Aurelio Saraiva:** Cada canal tem o seu próprio  
**Gustavo Bertolino:** Ah, então é,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** PFF.  
**Gustavo Bertolino:** então parece que fazer mais sentido ter uma caixinha no orquestrador para eles lidar com esses multicanais mesmo.  
**Aurelio Saraiva:** Eh, eh, eu ten eu tenho dúvida disso aí, tá, gente? Porque eh, por exemplo, se eu tô usando, se eu tenho um agente de a, eu tenho workflow sendo gerenciado por IA otimizado de forma dinâmica e não tô usando flexmit aqui,  
**Marcelo Rodrigues (Marcelinho):** Ah, sim. É verdade. A fonte pode mudar,  
   
 

### 00:37:35

   
**Aurelio Saraiva:** sabe? É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** então assim, eh,  
**Gustavo Bertolino:** No.  
**Aurelio Saraiva:** o que que eu o que que eu sugiro aqui, tá? Eh, nesse primeiro, nessa primeira entrega, para mim faz muito mais sentido eu ter talvez o ter no BFF ali retornando point com as steps pro front. Cara, ó, tá aqui a ordem de execução fixa, sabe? Sem sem flag smit,  
**Marcelo Rodrigues (Marcelinho):** Flag, né?  
**Aurelio Saraiva:** sem flag smit, tá?  
**Gustavo Bertolino:** Угуm.  
**Aurelio Saraiva:** Porque assim, a gente não tem,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** F.  
**Aurelio Saraiva:** a gente não vai fazer teste de desse processo agora, então talvez não faça sentido a gente aumentar essa complexidade. Agora, o que faz sentido é o front endrutura de ordem de execução, onde eu possa trocar essa ordem de execução por alguma coisa que vem ou do BFF ou do Flex Limit. Depois posso alimentar esse ponto aí, tá? Eu acho que esse que é talvez o que precise nesse momento e não deixar flexível, né? Eh, pra gente fazer teste abrir agora,  
   
 

### 00:38:32

   
**Marcelo Rodrigues (Marcelinho):** Eh, Renan, só um ponto aqui,  
**Renan Santos:** Beleza.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Renan.  
**Renan Santos:** Por mim ficaria no BFF aqui,  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Renan Santos:** tá?  
**Marcelo Rodrigues (Marcelinho):** eu acho que só voltar um pouquinho só pra gente não perder isso aqui, tá? Eu acho que essa configuração aqui que você colocou da lista,  
**Renan Santos:** Eu  
**Marcelo Rodrigues (Marcelinho):** tem como dar um conttrl Z nela? Só pra gente não perder isso.  
**Renan Santos:** tiro  
**Marcelo Rodrigues (Marcelinho):** Eu acho que isso é uma outra discussão que a gente não teve ainda, que acho que vale.  
**Renan Santos:** daqu,  
**Marcelo Rodrigues (Marcelinho):** Isso é isso aí, ó. O da o da o dois volta um mais um aí. Esse aí.  
**Renan Santos:** mas tá aqui em cima,  
**Marcelo Rodrigues (Marcelinho):** Ah, tá aqui em cima.  
**Renan Santos:** né?  
**Marcelo Rodrigues (Marcelinho):** Desculpa,  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** eu tinha visto. Era que eu queria.  
**Renan Santos:** se eu não tirei.  
**Marcelo Rodrigues (Marcelinho):** Boa. Tá aqui em cima.  
   
 

### 00:39:01

   
**Renan Santos:** É, eu achei que você queria voltar com o da Fleg.  
**Marcelo Rodrigues (Marcelinho):** Ah, não, não. Tá certo.  
**Renan Santos:** Eh, mas aqui eu entendi ali o que trouxe por mim ficaria no próprio BFF. Daí a lista fixa,  
**Aurelio Saraiva:** É que assim,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** pode ser um arquivo de emo lá. configuração, cara, a ordem ali, sabe, padrão,  
**Renan Santos:** De  
**Aurelio Saraiva:** fluxo padrão, né?  
**Gustavo Bertolino:** Так.  
**Aurelio Saraiva:** Mas que eu consigo depois substituir essa aí para uma para uma fonte depois de flexit ou ou uma aplicação que gerenicia experiência, né? Alguma coisa do gênero, tá?  
**Renan Santos:** boa.  
**Aurelio Saraiva:** Eu eu acho que eu acho que não vale a pena a gente avançar nessa evolução agora,  
**Renan Santos:** Antes do Mateus falar,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** beleza? Antes do Mateus falar, eu mudei de ideia já aqui, tá? Para mim fica no front, porque quando for o fluxo do AB, é melhor que o front já saiba a ordem do que ele tem que consultar no BFF para poder montar ali, porque o ABL vai vir direto pro fronte,  
   
 

### 00:39:44

   
**Aurelio Saraiva:** Ah, o BFF eu tinha falado de,  
**Renan Santos:** entendeu?  
**Aurelio Saraiva:** na verdade, era talvez o PT retornar todas as steps já pronta, não perguntar, né?  
**Renan Santos:** Não, isso sim,  
**Mateus Alcova:** No.  
**Renan Santos:** isso vai vir daqui que acho que é o que o Marcelinho quer trazer aqui, tá?  
**Aurelio Saraiva:** Ah,  
**Renan Santos:** Eh,  
**Aurelio Saraiva:** tá.  
**Renan Santos:** a nossa ideia é o front fazer um get no BFF. BFF um get para pegar as tesques daquele para aquele usuário específico. Aí o orquestrador retorna a lista de etapas com seus  
**Aurelio Saraiva:** Isso. Só que aqui só a ordem é diferente, tá?  
**Renan Santos:** status.  
**Aurelio Saraiva:** O BFF baixo na lap, tá? Eh, em si, tá? Assim, eh, nada conhece orquestrador, ninguém conhece o orquestrador aqui, tá? Só os serviços só conhece a LAP. Então, ele bate nas step, pega as tarefas que estão abertas, pendentes, tá? Que já foi inserida via orquestrador eh automaticamente lá no fluxo, tá?  
**Mateus Alcova:** É, você tinha falado mesmo,  
**Marcelo Rodrigues (Marcelinho):** Esse é o ponto de discussão.  
   
 

### 00:40:31

   
**Mateus Alcova:** né, Auréalo, que o aseps não conhecem o orquestrador, né?  
**Marcelo Rodrigues (Marcelinho):** É que eu aqui é só o ponto que eu queria colocar era justamente isso,  
**Mateus Alcova:** Verdade.  
**Marcelo Rodrigues (Marcelinho):** questionar esse ponto, tá, Aurélio? Porque eu vi um problema aqui, tá? Mas aí fala aí,  
**Aurelio Saraiva:** Ah,  
**Marcelo Rodrigues (Marcelinho):** Mateus,  
**Aurelio Saraiva:** traz aí então.  
**Marcelo Rodrigues (Marcelinho):** depois retomar.  
**Mateus Alcova:** Não, já já traz já que eu ia falar de outra coisa. M.  
**Marcelo Rodrigues (Marcelinho):** Ah, beleza. Então, o que acontece? Imagina que nas steps a gente tem essa questão de pending, essa nomenclatura, o type dela,  
**Renan Santos:** Ja.  
**Marcelo Rodrigues (Marcelinho):** isso vai ficar espalhado para todo mundo que consumir, tipo essa complexidade de pegar, dar um max da data e tudo mais, sabe? Me parece um código reaproveitável. Por que que foi essa sugestão do Nextsteps? está no orquestrador, por exemplo, ele abstrairia esse essa complexidade que é lidar com steps e trazer uma visão mais correta do steps.  
   
 

### 00:41:21

   
**Marcelo Rodrigues (Marcelinho):** Ordenar pelo max date, filtrar pelo type client e trazer só os pending, por exemplo. Aí quem tá consumindo aqui não precisa filtrar por nada disso. Ela só fala assim: "Me dá as tarefas do dos clientes aberta". Isso fica centralizada essa coisa aqui.  
**Gustavo Bertolino:** É o é o que é só complementando,  
**Aurelio Saraiva:** É, mas aí tem outro.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Pode falar  
**Gustavo Bertolino:** é que o Marcelinho tá traz,  
**Aurelio Saraiva:** aí.  
**Gustavo Bertolino:** eu acho que o Marcelinho tá trazendo ponto de pô, isso tudo ficaria Eh, se a gente fosse ir fazer o BFF e buscar na Lap, essa abstração, essa lógica, ficaria toda no BFF, né, de ter que lidar com esse com essa inteligência,  
**Aurelio Saraiva:** É, é mais ou menos,  
**Gustavo Bertolino:** né?  
**Aurelio Saraiva:** porque a gente pode abstrair isso dentro da lápida, tá?  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** Eu posso ter um end point que me retorno me retorna as steps pendentes naquele momento ali,  
**Marcelo Rodrigues (Marcelinho):** boir na lápis,  
**Gustavo Bertolino:** Ah,  
**Aurelio Saraiva:** tá? E aí é eu lá dentro eu tenho a lógica,  
   
 

### 00:42:08

   
**Gustavo Bertolino:** hum.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** eu acho que assim, acho que a gente tem que trazer inteligência mais para láp para sentar,  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Aurelio Saraiva:** sabe? eh eh colocar mais regra dentro,  
**Marcelo Rodrigues (Marcelinho):** Aqui,  
**Aurelio Saraiva:** mais validações,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** mais restrições, né, para ela devolver as coisas mais ponto. Eh, e não é só um repositório de dados, né? Eu acho que é isso que a gente tem que tirar de frente, tá?  
**Marcelo Rodrigues (Marcelinho):** Вот.  
**Aurelio Saraiva:** O outro ponto é que eh acaba que muitos locais vão ter que conhecer o orquestrador e a LAP, sabe? E aí como é que eu vou reagir a eventos da Lap? Ou seja, o BFF vai conhecer o orquestrador, então ele vai bater no end point. Só que o sistema de offers, por exemplo, lá que vai calcular a oferta e vai iniciar as tarefas, vai ter que reagir a step, entende? Aí ele vai ter que reagir a step ele, porque ele não vai bater na lápis para verificar a próxima tarefa, ele vai reagir, né?  
   
 

### 00:43:04

   
**Aurelio Saraiva:** Então, eh, eu acabo eu acabo tendo um misto,  
**Gustavo Bertolino:** Mm.  
**Aurelio Saraiva:** né? coisas que às vezes eu bato no orquestrador, às vezes eu tenho que bater na lap, ou seja, eu não eu não consigo criar um padrão, né, de como é que eu sei a próxima tarefa, né,  
**Marcelo Rodrigues (Marcelinho):** Mas por que que bateria no orquestrador?  
**Aurelio Saraiva:** seja via evento ou  
**Marcelo Rodrigues (Marcelinho):** Eu não entendi o ponto do orquestrador. Por que que bateria no  
**Gustavo Bertolino:** Não,  
**Aurelio Saraiva:** hã,  
**Gustavo Bertolino:** ele ele reagiria ao arquistrador,  
**Marcelo Rodrigues (Marcelinho):** orquestrador?  
**Gustavo Bertolino:** mas ao mesmo tempo ele bateria na lápis para pegar algumas coisas. É isso,  
**Aurelio Saraiva:** é porque assim, o BFF,  
**Gustavo Bertolino:** Aurélio?  
**Aurelio Saraiva:** por exemplo, no modelo que tava aí, né, o BFF ele bateria no orquestrador para pegar as próximas steps,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** né,  
**Marcelo Rodrigues (Marcelinho):** sim.  
**Aurelio Saraiva:** sabe?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Gustavo Bertolino:** Isso.  
**Aurelio Saraiva:** Só que eu tenho um monte de outras tarefas que deveriam reagir a evento da Lap.  
   
 

### 00:43:39

   
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** Aí acontece,  
**Gustavo Bertolino:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** aí eu tenho metade no meu sistema reagindo a evento da Lap e uma outra metade batendo no orquestrador. Aí eu comecei a criar um misto de de regra. Então é melhor que a gente encapsula essas regras na lap,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** tá? Queria point lá com essa inteligência que você citou aí, tipo max dat, analisa se tá pendente ou não tá pendente, né? E eu centralizo tudo lá, sabe?  
**Marcelo Rodrigues (Marcelinho):** É um ótimo ponto. É, é que eu tava em dúvida justamente nesse mesmo.  
**Debora Araujo Pereira:** Você  
**Marcelo Rodrigues (Marcelinho):** Alguma coisa aqui, mas eu não tava enxergando que era láp. Eu concordo.  
**Debora Araujo Pereira:** fala no serviço aquele L application.  
**Marcelo Rodrigues (Marcelinho):** Isso. Vou  
**Gustavo Bertolino:** Isso não sistema LW application, porque aí ele faria algo similar ao que Autorfim faz hoje,  
**Marcelo Rodrigues (Marcelinho):** aplication.  
**Gustavo Bertolino:** do tipo, ele tem Autorfim hoje tem toda essa lógica de ver qual que é o último o último último status de cada step, né?  
   
 

### 00:44:27

   
**Gustavo Bertolino:** Aí ele pega, faz o max ali por D, por data e tudo mais, ele faz toda essa filtragem, ele tem toda essa inteligência que para essa nova esteira a gente entendeu que ficaria numa caixinha ali dentro de do sistema de low application.  
**Aurelio Saraiva:** É, gente, é assim e assim, vamos evoluir lá gente, assim, se tiver falando coisa lá dentro que a gente olha que se não,  
**Marcelo Rodrigues (Marcelinho):** Perfeito.  
**Aurelio Saraiva:** cara, isso é é deveria ter uma regra lá dentro e não quero a bestia do meu lado, cara. Vamos colocar a regra lá dentro, sabe?  
**Gustavo Bertolino:** E e é até legal você falar e é até legal  
**Aurelio Saraiva:** Eh, e vamos deixá-lo inteligente.  
**Gustavo Bertolino:** você falar isso, Aurélio, porque no fluxo atual essa caixinha que Auto Refim faz deveria não estar em Auto Refim,  
**Aurelio Saraiva:** Что?  
**Gustavo Bertolino:** deveria estar na na low application. Tipo, a refim tem que fazer todo esse rodeio para fazer uma tradução ali,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** um filtragem das láp da das steps, né, e dos status. Então, realmente até pro fluxo atual faz sentido morar na Lápia essa estrutura, sabe?  
   
 

### 00:45:19

   
**Marcelo Rodrigues (Marcelinho):** Eh, Ja.  
**Gustavo Bertolino:** Pelo menos para mim faz mais sentido agora olhar dessa maneira,  
**Aurelio Saraiva:** Угу.  
**Gustavo Bertolino:** tá? Pode pode ser que não esteja 100% certo, mas eu acho que é um bom caminho assim, sabe?  
**Mateus Alcova:** Okay.  
**Renan Santos:** Boa. Vou passar na frente então ali do Mateus. Eh, outro outra vantagem que a gente tava falando ali do orquestrador, tá, antes da do ponto de que ele não deveria ser consultado por ninguém, ninguém deveria conhecer, é sobre a gente ter o conhecimento de qual que é toda a toda a esteira para aquele cliente, quais são todas as etapas para aquele cliente dali paraa frente, tá? Eh, inicialmente dá para começar com isso fixo, porque vai ser fixo, a gente não vai ter mudanças porque não vai ter mudança de isenção, tá? Mas olhando lá paraa frente, quando a gente tiver residência, vistoria e e renda, eh, pode variar. Então, aquele stepper, até só para ficar claro aqui, quando eu falo stepper, tá? Deixa eu pegar um um layout rapidão aqui da a gente trouxe aqui eh esse stepperzinho que tá aqui, ó, tipo documentos, primeira etapa, social, segunda etapa.  
   
 

### 00:46:27

   
**Renan Santos:** Eu tenho uma visão de quantas etapas o cliente tem para preencher. A LAP conseguiria entregar isso no futuro?  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** Quando tiver a questão das isenções também eu consigo de alguma forma fixar?  
**Aurelio Saraiva:** No modelo,  
**Renan Santos:** Essa aqui é minha dúvida,  
**Aurelio Saraiva:** no modelo tá desenhado atualmente, não, porque eu não sei quais são as próximas etapas de fronte se eu tiver uma um orquestrador,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** tá? Mas aí que tá, se a gente precisar esse tipo de de situação, tá? O que que na minha visão a gente devia, cara? a gente abre o point na lap que acessa o orquestrador e devolve os dados tutorados, tá? Então, se for belezar, eu quero saber tarefas fut possíveis tarefas futuras, então eu poderia, né, abrir o end point lá que aí sim ele vai bate na no orquestrador, traduz o resultado de uma forma que eh compatível com a plataforma que a gente tem, né, e devolve essa informação, tá? Mas aí que tá, eh eu coloquei a LAP na frente do processo, tá? Ou seja,  
**Renan Santos:** Então seria  
   
 

### 00:47:20

   
**Aurelio Saraiva:** AP como fonte da verdade da ainda de qualquer do estado da do estado atual,  
**Renan Santos:** tipo  
**Marcelo Rodrigues (Marcelinho):** F.  
**Aurelio Saraiva:** do histórico e do futuro. Ah.  
**Renan Santos:** seria o contrário do que a gente tinha feito lá,  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Renan Santos:** Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Talvez ver se o orquestrator custa Lap consulta orquestrator aqui para poder trazer o a  
**Marcelo Rodrigues (Marcelinho):** Exato. Ótimo ponto. É, aí eu só fico em dúvida se esses steps eh a gente devolveria nessa pegada aqui,  
**Renan Santos:** estrutura.  
**Marcelo Rodrigues (Marcelinho):** ó, macro steps ou steps detalhados que podem acontecer.  
**Renan Santos:** Eu entendo que aqui é macro, né? O orquestrador retorna o macro, a laptra. A LAP pega o que? status do que a gente tem ali, de cada um dos itens que tá no macro para poder levar pro  
**Marcelo Rodrigues (Marcelinho):** Ou seja,  
**Renan Santos:** BF.  
**Marcelo Rodrigues (Marcelinho):** esse macro steps acho que seria meio que uma representação assim de stepper para montar basicamente uma visão de stepper ou de, enfim, de atendimento, ó, os próximos passos no atendimento.  
   
 

### 00:48:15

   
**Marcelo Rodrigues (Marcelinho):** E ele relacionaria com alguma coisa de, é que eu fico só em dúvida com isso.  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** A gente quer uma visão macro e acho  
**Aurelio Saraiva:** eu acho que não. Acho que não step, né? Mas eu teria talvez o point,  
**Renan Santos:** Да.  
**Marcelo Rodrigues (Marcelinho):** que  
**Aurelio Saraiva:** cara, quais são as próximas eh quais são as tarefas futuras de  
**Marcelo Rodrigues (Marcelinho):** tarefas no macro  
**Aurelio Saraiva:** de usuários que ainda não foi habilitada? Eu olharia por esse cenário. E aí, quem é responsável criar stepper, né,  
**Marcelo Rodrigues (Marcelinho):** tarefas.  
**Aurelio Saraiva:** é o BFF junto com Front. Ele tô consumindo essa informação, né? Aí eu eu ele tem que ele tem que se virar ali, né? Eh, com o que tem para construir isso aí, né? Tipo,  
**Gustavo Bertolino:** Mas nesse  
**Aurelio Saraiva:** eu posso porque eu vou olhar o estado atual das step, que que já passou e o que que eu tenho em futuro. E e tudo bem, talvez eu tenha que bater em dois de point da Láp para saber essa informação.  
   
 

### 00:49:03

   
**Renan Santos:** que eu fiz errado. Ah, só para dar uma representação do que que eu tava imaginando, tá? Eu imagino o workflow só me falar quais são as etapas, poderia ser até uma rei, tá? Ele não precisa de detalhe nenhum. Eh, é só porque ele que conhece que para esse usuário, para essa lap.  
**Gustavo Bertolino:** Угу.  
**Renan Santos:** Ah, e quem faria o incremento aqui que transformaria de fato objeto, na verdade seria um arrostos. Não, deixa eu fazer com objeto que fica mais fácil para eu dar o exemplo aqui. Seria o credit. Aí, sei lá, aqui sim eu teria um status, por exemplo,  
**Gustavo Bertolino:** Угу.  
**Renan Santos:** tem algo assim, sabe? Tipo, ela confirmaria. Aí lá pro BFF, o BFF ia ordenar, ele ia pegar a, desculpa, o front, na verdade, né, que eu que eu coloquei que o front teria lista,  
**Aurelio Saraiva:** M.  
**Renan Santos:** né? Quem saberia a ordem de exibição é o front. Então eu posso ter, tipo, aqui é um exemplo ruim, mas eu poderia ter mais de um aqui pending, o status pend, eh, e o front saberia qual desses itens que o status pendia exibir, né?  
   
 

### 00:50:06

   
**Renan Santos:** Talvez cada um ter um pouquinho assim. Nesse caso, BFF, eu tô um pouco na dúvida se ele precisaria fazer alguma coisa aqui ainda. Talvez ele poderia retornar cru assim pro fronte ou caso a gente não queira mostrar.  
**Aurelio Saraiva:** Mhm.  
**Renan Santos:** É que é f\*\*\*. É, é um problema que a gente tem na tela atual lá, tá? A, o Fron tem que saber a lista, por exemplo, de tudo que tem de etapa, né? Então não tem muito como eu esconder isso no network lá, tipo, alguém que olhar o network vai ver quais são todas as etapas, dier o status, o nome do status que a gente usa, né,  
**Aurelio Saraiva:** M.  
**Renan Santos:** no front. Eh, então não tem muito fugir, mas só se a gente quisesse obcar alguma informação aqui mais sensível, aí o BFF acho que faria isso, sei lá, essa isso aqui traz também um ID que não me interessa pro front, eu não quero expor. Aí o BFF filtraria para tirar, mas seria mais isso,  
**Aurelio Saraiva:** Tá.  
**Renan Santos:** tá? E iria pro front ordenaria.  
**Aurelio Saraiva:** É, eu acho, eu acho que faz sentido, tá? a gente pode modelar ali um pads um contrato, né, para retornar.  
   
 

### 00:50:55

   
**Aurelio Saraiva:** Aí a gente decide ali, né? Mas eh, mas eu acho que assim, eu acho que partindo da ideia assim que o LAP vai ter um point para bater no orquestrador para eu acho que tá OK aí.  
**Mateus Alcova:** Boa.  
**Renan Santos:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** Aí depois a gente desce no É,  
**Mateus Alcova:** E aí o Foi Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** depois a gente desce no detalhe técnico,  
**Mateus Alcova:** desculpa.  
**Marcelo Rodrigues (Marcelinho):** né, se a gente vai ter uma visão mais macro ou se de repente são os próprios steps,  
**Aurelio Saraiva:** Ja.  
**Mateus Alcova:** Ah, tá.  
**Marcelo Rodrigues (Marcelinho):** talvez filtrados, algo assim, né? M.  
**Mateus Alcova:** Aham. Eu queria entrar num ponto que é o que o Aurélio comentou, né, de tipo o front end, o clientista, né, do workflow que ele deve seguir. Então eu queria estressar um pouco mais esse assunto até para por definições técnicas ali no no lado do cliento, tá? Imagine que ele retornou essa lista e eu andei dois steps. Eh, se eu der um F5 ali, eh, tipo, o orquestrador ou a lap vai conseguir entender que eu avancei um pouco?  
   
 

### 00:51:53

   
**Mateus Alcova:** Acho que vai, né? Porque o o Widgate ele é ele é único ali, né? Ele centraliza toda a regra para ele, né? Então, sabe se comunicar com as plataformas, né? Então a Lap saberia me retornar para não, tipo, saberia retirar esses dois widgets do workflow, né? Deu para entender minha dúvida? Você você tá mutado, Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** Opa, foi mal. Valeu. Eh, eu acho que assim,  
**Mateus Alcova:** falando  
**Marcelo Rodrigues (Marcelinho):** a gente tem só um problema do delay, tá? Eu acho que a gente vai ter que ter uma certa sincronização ali. O fronte, acho que vai ter que se virar um pouquinho sozinho também com estados dele aqui, porque não é imediato, a gente tem um delay de atualização, senão aí vai ficar aquela tela bugada, ele avança e volta para uma tela e  
**Mateus Alcova:** tá  
**Marcelo Rodrigues (Marcelinho):** entendeu?  
**Mateus Alcova:** Ja.  
**Renan Santos:** Ah, acho que daí entra entra isso aqui, né? Entra o ali,  
**Gustavo Bertolino:** É isso que isso quer  
   
 

### 00:52:46

   
**Renan Santos:** tá? Se o cliente tá em tela,  
**Gustavo Bertolino:** comentar.  
**Renan Santos:** a gente não troca ele de tela até que o AB avise a gente, tipo, ó, mas nove step surgiu, Fronte processa essa nova step e saiba direcionar,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Aurelio Saraiva:** Então, eh,  
**Marcelo Rodrigues (Marcelinho):** mas isso se secar  
**Aurelio Saraiva:** é que tá esse que a gente não precisa,  
**Renan Santos:** né?  
**Aurelio Saraiva:** tá, Renan? Assim, se a gente sabe quais são as próximas telas,  
**Marcelo Rodrigues (Marcelinho):** é  
**Aurelio Saraiva:** não preciso esperar o AB ali,  
**Mateus Alcova:** Não.  
**Aurelio Saraiva:** né? O AB ele tá muito mais para processamento background.  
**Marcelo Rodrigues (Marcelinho):** exato.  
**Aurelio Saraiva:** Por exemplo, eu tenho uma tela de espera, né? Porque eu tô rodando uma política por baixo, né? E eu não quero ficar fazendo pulling para saber a hora que essa tela de loading terminou, né? Então eu tô usando lá nesse  
**Mateus Alcova:** Так.  
**Renan Santos:** É, não, mas eu quis dizer no sentido de dependência mesmo,  
**Aurelio Saraiva:** sentador.  
**Renan Santos:** tá?  
   
 

### 00:53:21

   
**Renan Santos:** Então, tipo, por exemplo, pessoal tá na tela de crédito, eh, hoje na tela de crédito a gente fica no pulling até mostrar a oferta,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** não precisa do pulling. Eu poderia esperar que o AB me informe que mudou step para para ir mandou status para ir pra tela de crédito,  
**Aurelio Saraiva:** Isso.  
**Renan Santos:** onde não é dependência, onde eu posso escolher. Aí realmente não tem porque o front não já não gerenciar,  
**Gustavo Bertolino:** เ  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Renan Santos:** porque ele é ele pode escolher qual que ele vai atualizar primeiro aqui,  
**Marcelo Rodrigues (Marcelinho):** tenho uma,  
**Renan Santos:** né?  
**Mateus Alcova:** Так.  
**Renan Santos:** Vai muito nessa questão de desculpa.  
**Marcelo Rodrigues (Marcelinho):** eu tenho até uma leitura um pouco diferente,  
**Aurelio Saraiva:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Renan. Eu acho que não precisaria assim: "Ah, essa tela precisa e aquela não." Eu acho que é assim, eu tenho, eu front endi que tenho, eu tenho tarefas aqui, eu tenho sempre uma, no meu front lista de tarefas para fazer A, B, C e D. Zerou essa minha lista?  
**Aurelio Saraiva:** Угу.  
**Marcelo Rodrigues (Marcelinho):** Ale, puf, na hora.  
   
 

### 00:54:02

   
**Marcelo Rodrigues (Marcelinho):** Fica esperando alguma coisa aparecer lá no AB para me atualizar essa lista. Ah, tem um item na lista. Beleza, vou lá, navego e ele põe. Eu acho que toda vez que secar minha fila de tesques, eu aciono o AB para ficar em modo de espera, independente da tela que for,  
**Renan Santos:** É, eu eu concordo,  
**Marcelo Rodrigues (Marcelinho):** sabe?  
**Renan Santos:** cara. Eh, nesse molde que a gente tá fazendo aqui, que na prática a única coisa que depende dos outros é o contrato, que é esse desenho aqui de baixo tá? Eh, a gente vai ter pouco uso do ali pro orquestrador. Só que aí acho que, Mateus, importante, do que a gente tá falando, talvez seja interessante para pros componentes da tela, porque a o loading da tela de oferta que vai mostrar a tela de oferta, ele tá dentro do escopo do componente, não tá no orquestrador. Então ele vai ter benefício disso. Lá em contrato, a mesma coisa. Então talvez seja legal padronizar com eles também, tá? Ah, no caso, oferta a gente vai fazer aqui, ó, mas já padronorizar lá com o contrato contrato, acho que seria a outra tela, sabe, que fica nesse processo.  
   
 

### 00:55:00

   
**Renan Santos:** Seriam essas. E pro orquestrador eu concordo com Marcelinha daí, tá? Tipo, talvez um cenário, talvez isenção, Marcelinho, tipo, eu tô na tela de oferta e do nada rodou isenção,  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Renan Santos:** o AB pode me informar para eu já saber, tipo, ó, então a etapa renda não precisa mais porque o cliente é exento de renda,  
**Aurelio Saraiva:** Eu  
**Renan Santos:** aí eu corto, alguma coisa assim,  
**Marcelo Rodrigues (Marcelinho):** Mas,  
**Renan Santos:** aí seria mais livre  
**Mateus Alcova:** dire  
**Marcelo Rodrigues (Marcelinho):** mas parando para pensar, o vai trabalhar no sentido empurrado.  
**Renan Santos:** orquestrador.  
**Marcelo Rodrigues (Marcelinho):** A gente precisa de um end point para complementar ou o não poderia ser autossuficiente?  
**Aurelio Saraiva:** preciso de ponte se o cara der  
**Mateus Alcova:** Onde?  
**Aurelio Saraiva:** F5.  
**Renan Santos:** É o load inicial que é esse aqui, ó. Esse de cima aqui é o que vai consumir point.  
**Marcelo Rodrigues (Marcelinho):** Então, mas você não vai conectar no AB?  
**Renan Santos:** Eu não tenho,  
**Marcelo Rodrigues (Marcelinho):** Você não poderia no  
**Aurelio Saraiva:** O Apple é o AB é broadcast,  
**Renan Santos:** mas é que o ab ele não  
   
 

### 00:55:40

   
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** canal,  
**Aurelio Saraiva:** Ou seja, é é efêmero. Eu mandei a informação, né? Se eu não consumi ela naquele momento,  
**Renan Santos:** isso.  
**Aurelio Saraiva:** eu perdi ela.  
**Marcelo Rodrigues (Marcelinho):** mas ele não é bidirecional ou não? Ele é um broadcast server client.  
**Aurelio Saraiva:** Ele é, ele é assim,  
**Renan Santos:** Ele faz as duas,  
**Aurelio Saraiva:** serve cliente.  
**Renan Santos:** ele faz as duas coisinas.  
**Marcelo Rodrigues (Marcelinho):** Ele faz os dois, né? É, é  
**Renan Santos:** Aquele papo inicial que o Mateus trouxe lá,  
**Aurelio Saraiva:** Faz  
**Renan Santos:** tipo aquele aquele esquema que ele falou, seria unidirecional.  
**Marcelo Rodrigues (Marcelinho):** porque  
**Renan Santos:** A gente só recebe,  
**Mateus Alcova:** Exato.  
**Renan Santos:** não devolve,  
**Mateus Alcova:** Não, não devolve.  
**Renan Santos:** sabe,  
**Mateus Alcova:** É aqui,  
**Renan Santos:** informações.  
**Mateus Alcova:** ó, o server S  
**Aurelio Saraiva:** isso.  
**Mateus Alcova:** events,  
**Aurelio Saraiva:** Mas mesmo se tivesse o outro o outro modelo via web socket funciona da mesma forma, sabe?  
   
 

### 00:56:16

   
**Aurelio Saraiva:** Se eu se eu não tenho ninguém conectado na escutando,  
**Mateus Alcova:** tá? Что?  
**Aurelio Saraiva:** eu perco a mensagem.  
**Marcelo Rodrigues (Marcelinho):** a requisição quando eu tenho esse canal tem a possibilidade de eu pedir, né, e ele emitir para mim, pelo menos com cliente. fazer isso para não ficar essa coisa bidirecional. Eu tenho que fazer um end point e eu tenho o client. Eu mando um sinal falando: "Olha, eu quero saber o que que rolou e ele manda uma lista atualizada".  
**Aurelio Saraiva:** Isso. Mas a questão é que ele não tem, ele não persiste isso. O Abe, por exemplo,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** as mensagens dentro do dos chêners,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** né? Aí por isso que assim, se eu se eu não tenho consumidores conectados naquele canal,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** né, a informação ela se perde,  
**Marcelo Rodrigues (Marcelinho):** Entendi. Você  
**Aurelio Saraiva:** ela ela se apaga automaticamente, né?  
**Marcelo Rodrigues (Marcelinho):** perde.  
   
 

### 00:56:58

   
**Aurelio Saraiva:** Ela tem uma retenção, ela tem uma retenção ali, se eu não me engano, de cara, eu acho que é uns 10 segundos, tá?  
**Marcelo Rodrigues (Marcelinho):** P é  
**Aurelio Saraiva:** Porque pode rolar em consistência de rede e tudo mais,  
**Marcelo Rodrigues (Marcelinho):** mais  
**Aurelio Saraiva:** né? E tem esse ponto, mas ele não sobreviveria, por exemplo, talvez a um F5.  
**Marcelo Rodrigues (Marcelinho):** entendi agora. Entendi o ponto.  
**Aurelio Saraiva:** Então,  
**Marcelo Rodrigues (Marcelinho):** Faz  
**Aurelio Saraiva:** então não dá, não dá para confiar, tá?  
**Marcelo Rodrigues (Marcelinho):** sentido.  
**Aurelio Saraiva:** É aqui, pensa que aqui é é UTP, tá? Se for pensar,  
**Marcelo Rodrigues (Marcelinho):** Uhum. O TP, né? Uhum. É,  
**Aurelio Saraiva:** é UTP.  
**Marcelo Rodrigues (Marcelinho):** ainda corre o risco da tela ficar travada, então, né?  
**Aurelio Saraiva:** Cor a tela fica travada porque ele não sabe para onde  
**Gustavo Bertolino:** Ja.  
**Aurelio Saraiva:** ir.  
**Renan Santos:** É, não vai acontecer porque a gente não vai depender dele necessariamente.  
   
 

### 00:57:38

   
**Renan Santos:** O que vai eh no orquestrador, tá? Eh, pro crédito seria isso,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Renan Santos:** tá? Se o eh se a se a gente for usar o EBLE ali nesse nesse exemplo que eu não tô eu não faço pulling, eu dependo do EBLE. Se der um erro e ele não me informar, ou se ele informar e eu tratar errado a mensagem, seria acho que esse cenário, né? Eu perderia e ficaria travado na tela. A pessoa teria que forçar um F5,  
**Gustavo Bertolino:** Eh  
**Renan Santos:** mas com o puling poderia acontecer a mesma coisa, tá? Se eu configurar errado, pode dar errado. Então é só não configurar errado o e se der problema no pull também deria um problema. Então, no fim das contas,  
**Gustavo Bertolino:** Só cortando o Mateus rapidinho aí. Quando você fala o TP,  
**Renan Santos:** M.  
**Gustavo Bertolino:** or no sentido de essa integração não garante a integridade da do dado ali  
**Marcelo Rodrigues (Marcelinho):** A entrega é não  
**Gustavo Bertolino:** que  
**Aurelio Saraiva:** Não garanto a entrega.  
**Marcelo Rodrigues (Marcelinho):** garanti.  
**Aurelio Saraiva:** Eu não tenho confirmação de entrega.  
**Gustavo Bertolino:** é  
**Marcelo Rodrigues (Marcelinho):** É isso.  
   
 

### 00:58:22

   
**Marcelo Rodrigues (Marcelinho):** Isso é um problema, tá? Eu acho que a gente pode falar daqui a pouco,  
**Gustavo Bertolino:** verdade,  
**Mateus Alcova:** Boa.  
**Marcelo Rodrigues (Marcelinho):** então.  
**Gustavo Bertolino:** porque aí como que o front lidaria com esses cenários, né, em que não  
**Mateus Alcova:** É,  
**Aurelio Saraiva:** Não, assim,  
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** a a biblioteca a biblioteca é bem robusta,  
**Mateus Alcova:** cara.  
**Aurelio Saraiva:** ela garante isso, tá? O ponto é a gente garantir que o tá conectado no browser, tá?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Esse que é o ponto. Eu tô conectado, conectado no ch, o cara vai vai funcionar, tá? E aí que tá, ele tem a ele tem o modelo dele ali de retenção de uns 10 segundos mais ou menos, né? para instabilidade de rede, né? Mas assim, funciona, porque isso é a gente usa isso, essa biblioteca cara massivamente. Agora nem tanto mais, né? A gente tava usando na plataforma de comunicação, cara, para fluxo de de conversacional de chat de WhatsApp, sabe? Vai e volta de informação o tempo inteiro ali, tá?  
   
 

### 00:59:11

   
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Mateus Alcova:** Ah, nessa ideia pessoal do front end ter todo workflow ali e tudo mais, eu vou ter que não vou conseguir fugir de um de um store mesmo e ir guardando esse workflow dentro dele ali, né? Eh, eu só tenho alguns receios com isso. Eh, mas eu acho que eu vou estressar mais esse ponto depois. Eh, aí eu trago a SNC lá para vocês, porque assim, é meu a primeira vez que eu vou criar um fluxo que mediante uma request ali, um retorno, eu já tenho todos os passos para seguir,  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Mateus Alcova:** né? Eu fico com receio porque no conseguir nada trabalhador. Ah, a gente tem um pulling lá, claro, e a gente não sabe o fluxo, o próximo fluxo, né? Sempre tem que ficar perguntando, né? E já ocorreu de, tipo, a gente ter que aconteceu algumas coisas de, tipo, travar a esteira pela metade, a gente ter que subir e travar a esteira mesmo, sabe? Porque deu algum BO lá, eles eles tiveram que resolver. Eh, nesse caso, ah, não sei se a gente vai conseguir fazer isso. Ah, vai, né?  
   
 

### 01:00:25

   
**Marcelo Rodrigues (Marcelinho):** Eh Pera  
**Mateus Alcova:** Só subir uma PR falando para não avançar nos nos próximos passos.  
**Marcelo Rodrigues (Marcelinho):** aí.  
**Mateus Alcova:** Sei lá, parece que a gente perde um controle se caso mais grave ocorra. Não sei, porque o FID vai ir,  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** né?  
**Aurelio Saraiva:** Eh, eu acho que assim, eh, a lista tá, eh, a gente botou a lista que tá no front, tá? Para mim, eu acho que ela tem que tá no BFF, tá? A lista nesse momento eu dei F5 na tela, carreguei todo o root, né? Eu bati nopod e carreguei a lista inteira, tá? Carreguei lá, tem quatro etapas para para fazer, tá? Dessas quatro etapas aqui, né? O BF também já perguntou para long, ó, quais são as etapas aqui concluídas. Então eu vou trazer aqui, ó. Eu tenho quatro etapa, duas concluídas, duas pendente, tá? E o front ele vai se virar agora com essa com esse workflow, mostrar as duas tarefas que estão pendentes ali, tá? E aí ele vai seguir.  
   
 

### 01:01:20

   
**Aurelio Saraiva:** Então ele tem autonomia para seguir. Identificamos algum problema, cara. a gente vai corrigir no BFF, qualquer F5 que der, ele vai bater no ed. Ou seja, eu não tô logando, eu não tô usando store, o local storage, nem session storage do do navegador para salvar isso aí, tá? Ele tá sempre em memória dentro do do navegador sempre, tá? Então esse que é um ponto importante.  
**Mateus Alcova:** Maravilha.  
**Aurelio Saraiva:** Se a gente salvar em local storage e session storage, a gente corre o risco de persistir essa informação lá,  
**Mateus Alcova:** É,  
**Aurelio Saraiva:** né? Tem um fluxo que não é validado, uma tela que foi removida ou uma correção que acabou que eu apliquei e não foi refletida no frontend.  
**Mateus Alcova:** cara. Exatamente.  
**Aurelio Saraiva:** E é importante. Então é importante que cara deu o F5,  
**Mateus Alcova:** Pronto.  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Aurelio Saraiva:** baixa no BFF e retorna a lista completa,  
**Marcelo Rodrigues (Marcelinho):** isso é,  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** Tá top.  
**Marcelo Rodrigues (Marcelinho):** mas é que acho  
   
 

### 01:02:02

   
**Aurelio Saraiva:** Para não precisar para não precisar bater no para não precisar bater no BFF,  
**Marcelo Rodrigues (Marcelinho):** que  
**Aurelio Saraiva:** né? Toda vez que eu precisar mostrar pra próxima tela, tá?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Mas se eu der F5 o BFF vai retornar ao estado atual da do processo sempre.  
**Marcelo Rodrigues (Marcelinho):** É, acho que o ponto do do Mateus era era store, na verdade, né?  
**Aurelio Saraiva:** entendeu?  
**Marcelo Rodrigues (Marcelinho):** Não, o store de do de navegador, o store do coiso, né? Do mesmo princípio,  
**Mateus Alcova:** Mas segue o mesmo princípio, tá, Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Mateus Alcova:** No fim é um storage que vai ficar persistido mesmo.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Mateus Alcova:** Não tem como não fugir do storage mesmo.  
**Marcelo Rodrigues (Marcelinho):** Isso, isso. Mas é,  
**Mateus Alcova:** Eh,  
**Renan Santos:** É que não não tem persistência,  
**Marcelo Rodrigues (Marcelinho):** mas é sim,  
**Mateus Alcova:** mas ag tá é agora ele não,  
**Renan Santos:** né, cara?  
**Mateus Alcova:** ele não persiste mais.  
**Marcelo Rodrigues (Marcelinho):** verdade.  
**Mateus Alcova:** Daí deu, agora ficou claro,  
   
 

### 01:02:40

   
**Marcelo Rodrigues (Marcelinho):** Então, mas eh ele realmente não persiste eh porque eu acho que é aquele problema que  
**Mateus Alcova:** tipo,  
**Marcelo Rodrigues (Marcelinho):** a gente falou, né? Eu acho que tá, eu acho que, vamos lá, eu acho que precisaria ter o store, mas não, não exatamente no sentido de store,  
**Mateus Alcova:** sim,  
**Marcelo Rodrigues (Marcelinho):** o store paraa gente ter uma visão e dar uma coisa fluída.  
**Mateus Alcova:** sim, sim. Yeah.  
**Marcelo Rodrigues (Marcelinho):** Mas pode ser que a cada a cada completar de tarefa,  
**Mateus Alcova:** Vai  
**Marcelo Rodrigues (Marcelinho):** a gente pode muito bem acionar,  
**Mateus Alcova:** ter  
**Marcelo Rodrigues (Marcelinho):** por exemplo, end point para consultar de novo e assincronamente ele atualizar o store, se a gente tem esse receio do store ficar defasado por algum motivo, mas ele fica em background,  
**Aurelio Saraiva:** Não, mas é que o É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Mateus Alcova:** gostei da ideia.  
**Aurelio Saraiva:** mas é que o Store aqui, mas é,  
**Mateus Alcova:** Yeah.  
**Aurelio Saraiva:** mas que o ST aqui é uma variável memória, né? Se for pensar, né? Se eu se eu der um F5, né?  
   
 

### 01:03:24

   
**Aurelio Saraiva:** Se eu der um F5,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** ele não ele não deveria pegar essa informação de lugar nenhum, né? Aí ele vai bater no end point e vai gerar essa essa variável em memória novamente,  
**Renan Santos:** M.  
**Gustavo Bertolino:** É,  
**Aurelio Saraiva:** né?  
**Gustavo Bertolino:** ele recarrega a a o valor da da  
**Marcelo Rodrigues (Marcelinho):** Sim, sim.  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Não, sim. É,  
**Gustavo Bertolino:** variável.  
**Marcelo Rodrigues (Marcelinho):** o de F5 eu concordo. É que eu falo assim, imagina que eu esse eu acho que é importante ainda porque a gente não vai ficar dando F5 toda hora na página. A pessoa quando ela vai tiver, ela vai ter que ter experiência fluída. Até ela precisa trocar rapidamente. Ela não precisa esperar um request, ver a resposta inteira,  
**Aurelio Saraiva:** Ah, sim, sim.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Não, e não concordo. Mas isso aí é isso aí.  
**Marcelo Rodrigues (Marcelinho):** Mantor.  
**Aurelio Saraiva:** O próprio aí o root da aplicação frontend root deveria a por mais que ele salvou o estado inicial, né,  
   
 

### 01:04:05

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** o root deveria estar modificando o estado inicial à medida que eu vou avançando,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** né,  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
**Mateus Alcova:** Isso e consultando também, Aurélio.  
**Aurelio Saraiva:** consultando.  
**Marcelo Rodrigues (Marcelinho):** Con em paralelo.  
**Aurelio Saraiva:** Isso.  
**Mateus Alcova:** Entendeu isso que o Marcelinho tá falando é de forma Não,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Mateus Alcova:** perfeito, Marcelinho. Gostei, cara. Vou anotar aqui também.  
**Renan Santos:** É, na prática é uma sincronização comum assim,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** cara, que a gente tem que ter com status assim, tipo, eu concordo que não é assim, não é obrigatório criar uma store no molde ali do context do React e tal,  
**Aurelio Saraiva:** Yes.  
**Renan Santos:** para ficar sincronizado com backend, mas é importante, cara. Na teoria, se você eh é aquela questão de confiança, né? Eu tenho um submit na tela de oferta e redirecionei paraa próxima tela. Pode ter dado certo, pode não ter dado certo a o save ali da tela de oferta, né? Talvez eu tenha que esperar um pouquinho para garantir que aquele save funcionou, esperar uma resposta, se for síncrono e tal para daí avançar.  
   
 

### 01:04:52

   
**Renan Santos:** Mas acho que essa sincronização de status e tempo real não é tão necessário, cara. Eu eu eu no molde com o Marcelinho falou que é tipo cada tela que eu passar eu requerito de novo. Se precisar assim, sabe? Tipo, se eu precisar saber se o estatus mudou, faz uma request na tela nova ali, só para sincronizar manual. Não precisa ser em tempo real,  
**Aurelio Saraiva:** É sim.  
**Mateus Alcova:** É, exato.  
**Aurelio Saraiva:** É, eu nem iria para um modelo muito robusto por esse primeiro entrega,  
**Renan Santos:** sabe?  
**Aurelio Saraiva:** tá gente? Eh, eu assim, a gente pensa que ali a gente vai fazer a primeira jornada, contrato com caminho feliz, né? E aí a gente vai identificando e vai melhorando esse ponto aí, tá? Acho que é, acho que não, não vale a pena a gente pensar em todo esse processo nesse,  
**Marcelo Rodrigues (Marcelinho):** Iso.  
**Aurelio Saraiva:** nessa primeira entrega,  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** E aí quando eu falei em lista fixa aqui, cara, para mim é um N1, tá? É fixo fixo mesmo. Assim, por isso que eu falei de memória, é um N1 ali só com a ordem.  
   
 

### 01:05:37

   
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Is  
**Renan Santos:** Aí você vai só pegar, tipo, pega esse objeto e reordena conforme essa ordem fixa que eu tenho aqui. É isso aí. Retorna pro fronte para ele saber qual que é a sequência.  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** Pode ficar no BFF também. Eu vou pular para outro lá que tem outro refin também, tá?  
**Aurelio Saraiva:** Eh, tem que lá para outro também.  
**Renan Santos:** Só de falar primeiro aí, Gustavo.  
**Gustavo Bertolino:** É uma uma dúvida pontual. Eh, por que que a Low Application precisa ir no Orchestrator para pegar esses macroeps? Porque assim, eu entendo que a lá, a Low Application já vai ter o status atual da desses steps, dado que vai ter sempre uma gravação até inclusive feita pela pelo próprio orquestrador para cada etapa que for que for consultada ali nessa lista de de clients.  
**Renan Santos:** é que ela não sabe todas que existem, cara. Então, por exemplo, não existe uma step contract ainda enquanto tiver na tela de oferta ou na identidade. Aqui essa step contract vai existir só quando eu chegar na etapa de contrato. Só que o front já tem que saber que existe uma etapa de contrato para ele saber quais são todas as etapas possíveis, tá?  
   
 

### 01:06:38

   
**Marcelo Rodrigues (Marcelinho):** uma visão  
**Renan Santos:** É mais por isso. Isso.  
**Marcelo Rodrigues (Marcelinho):** futura.  
**Renan Santos:** Quem quem vai saber isso? Ququestrador. Questrador sabe todas as etapas necessárias para fechar o o item ali. Aí, óbvio, tem que ter o cuidado com coisas que o front não precisa saber. Vamos dizer que tem payment aqui, que acho que hoje existe lá na timeline,  
**Gustavo Bertolino:** Ha.  
**Renan Santos:** não sei se é payment o nome, ou onboard, sei lá. Eh, o front não tem uma tela para ele sincronizar com payment. Aí quem vai responder isso aqui é o BFF.  
**Marcelo Rodrigues (Marcelinho):** Isso é,  
**Renan Santos:** BFF corta fora porque para pro front diferença, sabe? Mas seria  
**Marcelo Rodrigues (Marcelinho):** mas na verdade já caí porque aí ele vai pegar só de cliente.  
**Renan Santos:** isso.  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** Então acho que aí é vai ter o tipo,  
**Aurelio Saraiva:** a gente vai ter esse tipo lá, vai tá tipado, né? Eh, tarefa, eh,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** usuário, automático e backofice,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
   
 

### 01:07:14

   
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Gustavo Bertolino:** E aí, por exemplo, se é o orquestrador que sabe todas as etapas de fato e os steps, a gente tá colocando a Low application no meio só para o orquestrador não ter, não, o o BFF não conhecer o orquestrador e não ter essa esse tipo de de contato. É  
**Marcelo Rodrigues (Marcelinho):** É, é para não ficar com duas fontes da verdade, né? Assim,  
**Gustavo Bertolino:** isso.  
**Marcelo Rodrigues (Marcelinho):** tipo, imagina que cada sistema consumidor, acho que colocou importante, um sistema consumidor, ele vai conhecer só a Láp, ele não precisa conhecer Láp e orquestrador, ele conhece só a Láp e fala com a Láp.  
**Gustavo Bertolino:** Tá.  
**Marcelo Rodrigues (Marcelinho):** Pronto.  
**Gustavo Bertolino:** Não, então é separar separar as responsabilidades,  
**Marcelo Rodrigues (Marcelinho):** Simples.  
**Gustavo Bertolino:** mas entendi. Beleza.  
**Marcelo Rodrigues (Marcelinho):** Exato. Muito bom. Acho que evolu bem.  
**Renan Santos:** Resumindo bem isso aqui.  
**Marcelo Rodrigues (Marcelinho):** Acho que tá clarificou muita coisa,  
**Renan Santos:** Esse aqui  
**Mateus Alcova:** Caraca, galera, sensacional,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** conhece.  
**Mateus Alcova:** hein, velho? Já dá para sair já criando as tarefas já aí, D?  
**Renan Santos:** Boa. Vou até acho que mostrar um pouco disso aqui lá pro pessoal do outro time ali que acho que é legal pra Mari pegar um pouquinho essa visão do front também, como a gente quer fazer. Mas eh entendo que lá pode ter outros assuntos feedback também. Aí acho que vocês vão também, né, Marcelinho ou Aurélio? Tranquilo. Beleza. Tô pulando lá já.  
   
 

### A transcrição foi encerrada após 01:08:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
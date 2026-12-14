# ð Observações  

 27 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMjdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.2isdlawt8cqe) 

  

### Resumo

Reversão da refatoração do contrato BSP e a manutenção da arquitetura atual definiram a prioridade do desenvolvimento, com foco na migração para a API V2 do Auto Equity e a criação do endpoint de cancelamento.  
  
**Refatoração do Contrato BSP Adiada**  
A equipe decidiu adiar a refatoração do BSP Contract que o tornaria orquestrado, mantendo a regra de estado no contrato para gerenciar e informar o status dos steps para a LAP. Essa decisão permitiu manter a estrutura de front-end já desenvolvida e simplificar a implementação para o Auto Equity.  
  
**Migração para API V2**  
A equipe deve migrar toda a esteira do Auto Equity para a arquitetura da API V2 até o final do ano, atualmente usada apenas para perfil ouro e para receber o LAP ID. Guilherme deve verificar com Sony os ajustes para alimentar a LAP e migrar, enquanto Henrique precisa confirmar o plano de descontinuação da V1 com Aurélio.  
  
**Priorização do Cancelamento e Contratos**  
Guilherme priorizou a criação do endpoint de cancelamento, essencial para a V1 de Auto Equity a ser lançada em abril, antes da assinatura em tela e dos widgets. Foi confirmado que o novo endpoint de criação de contrato já garante a idempotência, retornando o contrato e CCB se já existirem, resolvendo a preocupação sobre a persistência de dados.

### Detalhes

  - **Discussão de Refatoração do Contrato BSP**: A equipe discutiu as alterações propostas para o BSP Contract, inicialmente visando que o orquestrador o comandasse, mas essa refatoração foi considerada mais complexa e adiada para um momento futuro ([00:08:02](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.3llm60k1y8ra)). A decisão foi manter o BSP Contract gerenciando os \*steps\*, informando o \*status\* (pendente, finalizado, completado ou rejeitado) para o \*low application steps\*, como já ocorre no novo consignado ([00:09:06](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.j96v0esm25l7)).
  - **Impacto das Alterações no Back-end e Front-end**: As alterações no escopo significam que o código já desenvolvido não será perdido, mas sim reservado para uso posterior, o que foi considerado tranquilo ([00:09:06](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.j96v0esm25l7)). Foi confirmado que a estrutura de front-end para o novo consignado será mantida, e a tarefa de ser orquestrado não será implementada agora, permanecendo a regra de estado em BSP Contract e a ideia de informar a LAP desses \*steps\* ([00:11:09](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.omvoxqpr1sim)).
  - **Atualização sobre a Estrutura do BSP Contract para Auto Equity**: Renato informou que, após conversas com Aurélio, a reestruturação do BSP Contract sendo orquestrado por fora foi revertida por enquanto, e a ideia é que continue como está, mas informando a LAP dos eventos/steps. Henrique confirmou que, se a atualização de \*step\* informativo para a LAP já está no ar (como no novo consignado), isso simplifica o trabalho para o Auto Equity ([00:13:06](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.g6uhyxotyrzn)).
  - **Estrutura da API V1 e V2 para Auto Equity**: Foi discutida a coexistência das APIs V1 e V2 para Auto Equity, sendo a V2 atualmente apenas para perfil ouro e com o objetivo de receber somente o LAP ID ([00:14:42](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.fl563gz7jxe8)). A equipe tem até o final do ano para migrar toda a esteira de Auto Equity para a nova estrutura, e a nova arquitetura utilizará a V2 ([00:15:42](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.oiwr1bwj1um6)). Henrique mencionou a necessidade de confirmar com Aurélio o plano para descontinuação da V1, enquanto Guilherme precisa verificar com Sony se eles estão ajustando a esteira deles para alimentar a LAP e migrar para a V2 ([00:16:39](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.d6fe7e3qa7vq)).
  - **Status das Tarefas de Desenvolvimento**: Maicon confirmou que algumas tarefas em \*validation\* e a de implementar \*states\* serão descartadas, e ele irá ajustar e reenviar o \*PR\* de refatoração do \*contract user\* ([00:16:39](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.d6fe7e3qa7vq)). Natan informou que está finalizando uma \*task\* que encerra a parte de bifurcação e prepara a esteira para aceitar outros perfis, e sugeriu que o time ignore as \*tasks\* em TDU criadas por Renata, que concordou ([00:17:35](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.xr0jaq71mmua)).
  - **Prioridade para Assinatura em Tela e Cancelamento**: Natan questionou se o foco deveria ir para o \*iframe\* e \*widgets\* de assinatura em tela, já que a orquestração foi adiada. Guilherme sugeriu priorizar a criação do \*endpoint\* de cancelamento, pois isso é crucial tanto para a V1 de Auto Equity (que será lançada em abril) quanto para a esteira antiga, já que atualmente não é possível cancelar o contrato total ([00:18:32](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.onfptsnk5mz)). Após o cancelamento, a assinatura em tela será a próxima prioridade ([00:19:32](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.71to32gwu8op)).
  - **Migração de Histórias para Outra Equipe**: Natan solicitou a migração das histórias de \*redrive\* automático da DLQ (para evitar documentos pendentes no SGM) para a equipe de Kató, pois eles já possuem os acessos necessários para a implementação ([00:19:32](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.71to32gwu8op)). Henrique concordou que faz sentido mover as tarefas para lá, pois não é uma questão de urgência extrema, já que os alertas de DLQ já estão configurados e o tratamento manual é possível ([00:21:18](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.z6vttb6y2ega)).
  - **Geração de Contrato e Persistência de Dados**: Renato levantou uma preocupação sobre a geração de contrato e a falta de persistência de dados no Auto Equity, o que poderia causar erros caso o cliente voltasse à tela de contrato ([00:22:04](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.t9o5bvf5nrpn)). Maicon esclareceu que o novo \*endpoint\* de criação já lida com a idempotência: se o contrato já existe para a mesma origem, ele retorna o contrato e o CCB, atendendo à necessidade sem a exigência de um \*endpoint\* GET específico ([00:22:04](https://docs.google.com/document/d/1fGyDQCqrckKWSsQyAzskWjeWUvxyme8IspHW8PI9j70/edit?ouid=108913238464406425154#heading=h.t9o5bvf5nrpn)).

### Próximas etapas sugeridas

  - \[Maicon Barbosa Fiuza\] Refatorar Contrato: Apontar o PR para si mesmo, aplicar alterações necessárias. Enviar a atualização no canal de comunicação.
  - \[Henrique Luiz Sousa\] Discutir API V1: Puxar conversa com Aurélio sobre a API V1. Entender o uso e status dessa API.
  - \[Guilherme Malinski\] Verificar Sony: Puxar assunto com Sony. Verificar se eles estão ajustando esteira para alimentar a LAP e migrar para V2.
  - \[Guilherme Malinski\] Escrever História: Criar história de cancelamento para o endpoint. Deve atender V1 e esteira antiga de auto equity.
  - \[Henrique Luiz Sousa\] Mover Card: Mover card da história de redrive automático da DLQ/SGM. Transferir para o backlog da equipe Cató.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=E1gBqZm6sL7jMQrt2EJ1DxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 27 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, Renato? Beleza,  
**Renato Filippelli:** Hello.  
**Guilherme Malinski:** bom dia. Beleza.  
**Renato Filippelli:** Beleza.  
**Guilherme Malinski:** Tá de boa ou não?  
**Renato Filippelli:** Suave.  
**Maicon Barbosa Fiuza:** E aí, gente? Bom dia.  
**Renato Filippelli:** Bom  
**Guilherme Malinski:** E aí, Mar?  
**Maicon Barbosa Fiuza:** Beleza,  
**Guilherme Malinski:** Ле.  
**Renato Filippelli:** dia.  
**Natan Rodrigues De Oliveira:** E pessoal, bom dia.  
**Maicon Barbosa Fiuza:** Dia Ja.  
**Renato Filippelli:** Пи. Ah.  
**Renata Dias Batista:** pessoal.  
**Maicon Barbosa Fiuza:** Jan.  
**Renato Filippelli:** Bom dia, M.  
**Guilherme Malinski:** Bom, pessoal, não sei se o Henrique vem, mas se quiserem começando já pode  
**Natan Rodrigues De Oliveira:** Acho faz sentido.  
**Guilherme Malinski:** puxar.  
**Natan Rodrigues De Oliveira:** Vou compartilhar aqui então. Beleza. Pera aí. Tá aqui. Eu tô em outra aba aqui. Qual que é a aba? Essa aqui. Vamos lá, gente. Eh, em Dani, tem alguma coisa que alguém quer comentar que finalizou ontem que seja relevante.  
   
 

### 00:08:02

   
**Natan Rodrigues De Oliveira:** Beleza, vamos lá. Validation mapear a criação do evento. Ô,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Michael.  
**Maicon Barbosa Fiuza:** Esse cara eu alterei. Acho que ontem teve aquela aquele direçamento lá da gente parar de ouvir aquele contract generation, né? Só ficar com o disburment e com o oweight signature. Aí eu alterei esse PR, subi novamente agora de manhã sem a parte do contenation.  
**Natan Rodrigues De Oliveira:** Tá. Ô Renato,  
**Renato Filippelli:** Tem mais, tem mais novidades sobre  
**Natan Rodrigues De Oliveira:** você quer é boa.  
**Renato Filippelli:** isso.  
**Maicon Barbosa Fiuza:** Tem,  
**Natan Rodrigues De Oliveira:** Eu ia te pedir isso mesmo. Você quer comentar agora, mano?  
**Renato Filippelli:** vocês acharem pertinente.  
**Natan Rodrigues De Oliveira:** Acho que vale.  
**Maicon Barbosa Fiuza:** pode dar.  
**Renato Filippelli:** Eh, a gente conversou hoje de manhã com Aurélio e a gente acabou identificando alguns pontos que podem que vocês já  
**Maicon Barbosa Fiuza:** F.  
**Renato Filippelli:** trouxeram, né, de ter mais complexidade do lado de BSP Conos diversos fluxos, cada um seguindo um caminho e ele achou melhor a gente eh deixar essa refatoração de do BSP contract ser eh como fala?  
   
 

### 00:09:06

   
**Renato Filippelli:** me fugiu a palavra. Eh,  
**Natan Rodrigues De Oliveira:** Ле.  
**Renato Filippelli:** orquestrador mandar no BSP Contracts. Nesse momento, eh, a gente entendeu que não faz sentido para ver um de auto equity, tá? Então, qual que é a estratégia aqui? BSP Contra, acho que vai gerenciar os steps, como já é feito pelo menos ali no novo consignado aí na esteira de de autorrefim, se eu não me engano. O que a gente precisa é que seja informada para low application steps o os steps como pendente e finalizado com o status de completado ou rejeitado no final do processamento. Eh, eu sei que é meio chato falar isso depois de refinamento, de tudo, né? Mas acho que por conta ali do do da complexidade que isso tornaria para depois a gente conseguir de fato ajustar BSP contr, é melhor a gente fazer isso em outro momento. Faz sentido para  
**Maicon Barbosa Fiuza:** Justo. Uhum.  
**Renato Filippelli:** vocês?  
**Maicon Barbosa Fiuza:** Acho que a gente não perde o código. Só vamos deixar ali para mais pra frente utilizar. Então, tá, tá tranquilo também.  
   
 

### 00:10:11

   
**Renato Filippelli:** Aí talvez o que que a gente precisa entender? Eh, bom, tinha, a gente tinha um escopo de dessas alterações ali,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Renato Filippelli:** né?  
**Maicon Barbosa Fiuza:** aqui.  
**Renato Filippelli:** E a princípio eu não sei o que que a gente precisa fazer para voltar da forma como é como era antes, se tem desenvolvimento ou não. Aí eu preciso de ajuda de vocês. Iso.  
**Natan Rodrigues De Oliveira:** Não tem não, né, Michael?  
**Maicon Barbosa Fiuza:** Acho que não. Eu acho que o único que vai subir ali é aquele per ali,  
**Renato Filippelli:** Ja.  
**Maicon Barbosa Fiuza:** o primeiro que tá em code review, porque ele tá lidando com alguns no labels ali, que se eles forem entrar naquele end point V2, que é só a LAP e o e a version, aí na hora de montar o contract que a gente salva aqui no nosso contrato, tem alguns campos vão estar vazios, né? porque não tá buscando na lap ainda. Aí como já ajustou para buscar na AP, aí só PR aí subindo que ele tá adicionando o pricing ID lá que não tinha mapeado nosso lado, tal, já fica tudo certo já.  
   
 

### 00:11:09

   
**Maicon Barbosa Fiuza:** Aí o de baixo ali, ele acaba morrendo também do draft ali signatur, então só o do aquele refactor ali contra case ali, mas é só esse ajustinho pequeno assim de mapear um campo do nosso lado.  
**Natan Rodrigues De Oliveira:** Beleza,  
**Renato Filippelli:** M.  
**Maicon Barbosa Fiuza:** Так.  
**Natan Rodrigues De Oliveira:** fechou. Só tem um um ponto que eu queria perguntar então sobre o frontend. A gente não vai, a gente não precisa mais fazer aquela tarefa de ser orquestrado para agora. Isso vai ficar mais pro futuro.  
**Renato Filippelli:** Eu entendo que vale para back e front end. Sim, esquece. Posso sim.  
**Natan Rodrigues De Oliveira:** Fechou? Então a gente mantém, a gente vai manter aquele aquela estrutura do do nosso componente atual, né? Eh,  
**Renato Filippelli:** é do do novo consignado,  
**Natan Rodrigues De Oliveira:** primeiro tem a Isso,  
**Renato Filippelli:** né? Os steps ficam ficam gerenciados por BSP  
**Natan Rodrigues De Oliveira:** exatamente. Boa. Então,  
**Guilherme Malinski:** Mas  
**Natan Rodrigues De Oliveira:** a gente vai ter aquela tela de revisão.  
**Renato Filippelli:** Cont.  
   
 

### 00:11:58

   
**Natan Rodrigues De Oliveira:** Aí da tela de revisão, a gente já linca com a tela de assinatura.  
**Guilherme Malinski:** ainda vai ter que associar, não vai? Essas telas lá nos nossos steps atuais,  
**Renato Filippelli:** Eu  
**Natan Rodrigues De Oliveira:** Vai ter que o quê?  
**Guilherme Malinski:** né? Ou não.  
**Natan Rodrigues De Oliveira:** Não, acho que não.  
**Guilherme Malinski:** Então tá bom.  
**Natan Rodrigues De Oliveira:** Acho que não. M.  
**Renato Filippelli:** não entendi essa essas telas, os steps assim, na prática hoje, o que que é, qual que é a ideia, né? a gente não ser orquestrado pelo orquestrador, mas o a regra de de eh de estado está em Bespont, certo? Ele que tem o os passos dentro dele ali. A ideia nesse momento é pelo menos informar a LAP desses  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** steps e não mudar o fluxo que que hoje já funciona para novo  
**Natan Rodrigues De Oliveira:** É isso.  
**Renato Filippelli:** consignado e para essa nova esteira de alta.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Tá, acho que não tem, não tem impacto não no que eu falei mesmo. E teria só se fosse nesse caso aí de a gente ouvir os steps de alta mesmo pro microfrontend lá, mas assim, acho que não mesmo porque daí usa a mesma estrutura que tem consignado lá,  
   
 

### 00:13:06

   
**Natan Rodrigues De Oliveira:** Угуm.  
**Guilherme Malinski:** né? Tá  
**Renato Filippelli:** É só trazendo o twit que o Henrique entrou.  
**Guilherme Malinski:** bom.  
**Renato Filippelli:** Henrique, a gente conversou ali com o Aurélio, eu, o Marcelinho Aurélio, ele achou melhor dar um um passo para trás ali nesse momento, pelo menos dessa reestruturação de best contract, sendo orquestrado por fora, sabe?  
**Henrique Luiz Sousa:** Uhum. Certo. Então não vai aquela aquela questão dos eventos, aquilo não vai mais pilotar a gente. Então o  
**Renato Filippelli:** Não, na verdade a ideia é continuar como é hoje,  
**Henrique Luiz Sousa:** Hum.  
**Renato Filippelli:** mas a gente informar LAAP desses  
**Henrique Luiz Sousa:** Mas aí não é não é já o que a gente fazia,  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Renato Filippelli:** eventos.  
**Henrique Luiz Sousa:** que a gente atualizava já a lap com os steps. O nosso do nosso lado não muda nada.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** Então  
**Renato Filippelli:** É, eu eu não lembro se isso tá,  
**Henrique Luiz Sousa:** agora  
**Natan Rodrigues De Oliveira:** Entrou.  
**Renato Filippelli:** acho que entrou depois do novo consignado, né? Eu não sabia aqui direto.  
   
 

### 00:13:56

   
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** Entrou.  
**Renato Filippelli:** Então, acho que é isso aí.  
**Henrique Luiz Sousa:** tá  
**Renato Filippelli:** Eu não tava, eu não sabia que já tava no ar a atualização de step informativo,  
**Henrique Luiz Sousa:** bom.  
**Renato Filippelli:** né? Informando o step na lap, mas a ideia é pelo menos isso a gente conseguir no autoecut.  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** Legal.  
**Henrique Luiz Sousa:** Não. Beleza. Para nós melhorou então, né?  
**Natan Rodrigues De Oliveira:** Sim,  
**Henrique Luiz Sousa:** Simplificou tudo aqui.  
**Natan Rodrigues De Oliveira:** ficou. É, ficou mais fácil. Eu  
**Renato Filippelli:** Aí eu só uma uma pergunta,  
**Natan Rodrigues De Oliveira:** tenho,  
**Renato Filippelli:** a gente tem já de onboarding desse disso,  
**Henrique Luiz Sousa:** É.  
**Renato Filippelli:** né? BP contract,  
**Natan Rodrigues De Oliveira:** temos  
**Renato Filippelli:** a gente consegue utilizar em auto a mesma.  
**Natan Rodrigues De Oliveira:** autec. Eh, a gente tem a gente tem a API de V1 autoecut, eh, que ainda recebe um monte de coisa e a gente tem a V2 que só recebe a LAP. E aí, eh, eh,  
   
 

### 00:14:42

   
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** tem alguns ajustes que o Michael acabou de comentar aqui para SPR, né? E aí, subindo esses ajustes,  
**Renato Filippelli:** Mas é boa.  
**Natan Rodrigues De Oliveira:** a gente estaria preparado para  
**Renato Filippelli:** A ideia é receber só a lapit,  
**Natan Rodrigues De Oliveira:** esse  
**Renato Filippelli:** mas a gente não sabe outros produtos se a gente vai ter os dados dentro da LAP. Então, por isso que a gente acabou dando esse passo para trás também, explicando para vocês, tá?  
**Natan Rodrigues De Oliveira:** Ah,  
**Henrique Luiz Sousa:** Tá. Eh, tá.  
**Natan Rodrigues De Oliveira:** tá.  
**Henrique Luiz Sousa:** Mas esa aí, ô, ô, Renato. Aí, só um ponto. Eh, a gente tem a V2 que entra com a LAAP, né? Beleza. A esteira antiga de alto tá na V1 ainda que entrava com dados adicionais lá, com informações lá. né, de de aquí shidi, por exemplo, né? Ahã.  
**Renato Filippelli:** А  
**Henrique Luiz Sousa:** Essa da a a esteira antiga de alto tá migrando para V2 também, mas a gente deve então manter a V1 para algum outro produto.  
**Renato Filippelli:** Nesse é que assim, o V2 é só perfil ouro por enquanto, né?  
   
 

### 00:15:42

   
**Renato Filippelli:** A gente vai levar um tempo, a gente tem até o final do ano para migrar toda a esteira de auto equity para essa nome estrutura.  
**Henrique Luiz Sousa:** Угуm.  
**Renato Filippelli:** Então esse V1 e V2 vai continuar até a gente migrar todos os eh todas as regras de negócio de auto de Autoep.  
**Henrique Luiz Sousa:** Tá,  
**Renato Filippelli:** Mas a o que do ajuste específico aqui,  
**Henrique Luiz Sousa:** tá bom.  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** né, que a gente tá falando nova arquitetura a ideia é usar a V2 mesmo.  
**Henrique Luiz Sousa:** Não, beleza. Não é só eu só perguntei da V1 porque a gente no último imperson teve um papo com  
**Natan Rodrigues De Oliveira:** Kom.  
**Henrique Luiz Sousa:** o Aurélio e ele não queria nem deixar o perfil ouro na esteira atual de auto entrar por causa dessa dessa PIV1 que deveria est tudo na lap, né? Aí nós saímos ali com um hard date ali de fazer a virada para V2 em alto até o final desse mês e matar V1. É por isso que eu até por isso que eu perguntei.  
**Renato Filippelli:** Cara, eh,  
**Henrique Luiz Sousa:** Mas beleza.  
**Renato Filippelli:** eu não entrei nesse detalhe,  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** tá?  
   
 

### 00:16:39

   
**Renato Filippelli:** E você acha uma atividade que eu não tô não tô muito por dentro,  
**Henrique Luiz Sousa:** Tá  
**Renato Filippelli:** então é só no contexto de da nova arquitetura de autoec que eu tô trazendo,  
**Henrique Luiz Sousa:** tá bom.  
**Renato Filippelli:** tá?  
**Henrique Luiz Sousa:** Eh, beleza, beleza. Eh, vale a gente puxar depois um papo com Aurélio sobre sobre a V1 e entender. Eh, esse essa essa parte eu puxo com ele depois.  
**Renato Filippelli:** Boa.  
**Henrique Luiz Sousa:** Eh, aí ainda sobre esse tema, Gui, você puxa depois com o Sony se eles já tão ajustando do lado  
**Natan Rodrigues De Oliveira:** Так.  
**Henrique Luiz Sousa:** deles a a esteira para para alimentar a LAP e migrar para V2 também. Valeu,  
**Natan Rodrigues De Oliveira:** Fechou. Vamos. Eu tenho uma pergunta também, mas vou deixar pro final para não quebrar tanto aqui a dele. Eh, o code review. Michael, você chegou a comentar, né? Você quer comentar alguma coisa mais?  
**Maicon Barbosa Fiuza:** Ah, não. Acho que o o de baixo ali e o que tá invalidation acaba morrendo, né? O implementar states.  
   
 

### 00:17:35

   
**Maicon Barbosa Fiuza:** E vai ficar só esse de refatorar ali o contr user. Eu vou apontar ele para mim agora, fazer alteração e eu mando de novo ali na no nosso canal.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Maicon Barbosa Fiuza:** M.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, indo em aqui, eu tenho a história que tem as tesques dentro dela, né? Eu tô fazendo essa última tesque, acabando ela, a gente já acaba essa parte de bforcação, tá? Aí a gente consegue adaptar a nossa esteira para passar outros perfis. Inclusive, fica aqui o aviso. Eh, Maon, tem um indumin aqui também. Ah, é a história,  
**Maicon Barbosa Fiuza:** É,  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** é isso mesmo. Esqueci.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, TD, temos coisas em TDU aqui, mas beleza. Acho que podemos skipar, né? Ô, ô, R, você quer comentar alguma coisa dessas histórias que você criou?  
**Renata Dias Batista:** Não, por enquanto não.  
**Natan Rodrigues De Oliveira:** Fechou?  
   
 

### 00:18:32

   
**Natan Rodrigues De Oliveira:** Beleza, gente, de board. É isso aí. O que eu queria perguntar para vocês eh sobre a questão do front, como a gente não vai ser mais orquestado, pelo menos por enquanto, né? não vamos ser mais orquestrado pelo pelo orquestrador pelos eventos. Eh, é esperado que a gente então possa focar ali na questão do iframe já pensando nos widgets, a gente esquece o nosso microfrontend, nosso componente que ele tá OK. Se auto V1 quiser usar cliente ouro, em teoria eles vão poder, só que sem assinatura em tela. Aí a gente já faria todo esse fluxo, esse novo fluxo de assinatura em tela lá em widgets ou não? Manda  
**Guilherme Malinski:** Eu acho que ainda antes da gente trabalhar na assinatura em tela,  
**Natan Rodrigues De Oliveira:** aqui.  
**Guilherme Malinski:** Natã, eu queria tentar trazer pro board do do end point de cancelamento, tá? Porque isso daí vai ter bastante prioridade tanto para V1 de autoecote, que vai nascer agora em abril, quanto paraa esteira antiga de autoecity, usando o perfil ouro lá, que não dá para cancelar o contrato total,  
**Natan Rodrigues De Oliveira:** Cancelamento.  
**Guilherme Malinski:** entendeu?  
   
 

### 00:19:32

   
**Natan Rodrigues De Oliveira:** Tá fechou.  
**Guilherme Malinski:** E eu vou escrever essa história ainda, eu não escrevi, tá? Porque ontem eu fiquei com tom lá na na gila, não consegui.  
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** Mas aí eu acho que vem essa primeiro e aí na sequência a gente puxa assinatura em tela mesmo,  
**Natan Rodrigues De Oliveira:** Beleza. Não, ela ela é até mais fácil, tá? Não vai consumir muita coisa não.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Ô, ô, Henrique, eu só queria aproveitar aqui também, cara, para falar sobre Ô, Mael, você me mandou o Você me mandou aquele Opa, pode falar alguém manda aí.  
**Maicon Barbosa Fiuza:** Acho que o Renato puxou ali.  
**Henrique Luiz Sousa:** Угуm.  
**Renato Filippelli:** Eu ia voltar em outro tema,  
**Natan Rodrigues De Oliveira:** Perdoa,  
**Renato Filippelli:** acho melhor vocês finalizarem.  
**Maicon Barbosa Fiuza:** Угуm.  
**Natan Rodrigues De Oliveira:** tá? Ô Maon, você me mandou o Eepico 3 aqui, só que eu eu não consigo ver ele naquela visualização. Mas beleza, isso não é o o ponto não. Ô Henrique, eu fiz a as histórias aqui do redrive automático da DLQ lá pro SGM, pra gente não ter aquelas surpresas, né, de deixar documentos pendente aqui sem saber muito o que tá acontecendo.  
   
 

### 00:20:35

   
**Natan Rodrigues De Oliveira:** E aí, só que eu conversando com o pessoal de Cató ontem,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** eu vi que eles já têm os acessos necessários para mexer com essa história.  
**Henrique Luiz Sousa:** Tá  
**Natan Rodrigues De Oliveira:** Aí eu queria ver contigo se tem como a gente migrar para lá para eles  
**Henrique Luiz Sousa:** bom.  
**Natan Rodrigues De Oliveira:** implementarem.  
**Henrique Luiz Sousa:** Hum.  
**Natan Rodrigues De Oliveira:** Que que você acha?  
**Henrique Luiz Sousa:** Tá bom. Deixa eh deixa eu pensar um pouquinho, analisar um pouquinho,  
**Natan Rodrigues De Oliveira:** Ah, bem,  
**Henrique Luiz Sousa:** tá?  
**Natan Rodrigues De Oliveira:** bem,  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** vou te  
**Henrique Luiz Sousa:** acho que faz sentido a gente mover para lá.  
**Natan Rodrigues De Oliveira:** mandar.  
**Henrique Luiz Sousa:** Eu só me preocupa um pouco a questão da urgência e de roadmap deles,  
**Natan Rodrigues De Oliveira:** Não, não é tão  
**Henrique Luiz Sousa:** não é? É, é.  
**Natan Rodrigues De Oliveira:** urgente.  
**Henrique Luiz Sousa:** Tá, tá bom. Ah, essa é o é o tratamento do que do dos problemas, né?  
**Natan Rodrigues De Oliveira:** Isso aí. O que que eu fiz?  
**Henrique Luiz Sousa:** Porque é fala aí.  
   
 

### 00:21:18

   
**Natan Rodrigues De Oliveira:** Ah, perdão. Que se comentar?  
**Henrique Luiz Sousa:** Pode falar, pode falar. Não.  
**Natan Rodrigues De Oliveira:** Não, o que que eu fiz hoje? Eh, a gente já tinha um alerta pra DLQ, DLQ com mensagens lá no SGM aí, só que ele tava no canal antigo de Finops, eu só direcionei pro nosso. Então, assim, eh, sem essa história aqui, a gente não vai ficar totalmente no cego, a gente vai ter os alertas ali, a gente só não vai ter essa automação. Por isso que eu acho que não é tão urgente assim,  
**Henrique Luiz Sousa:** Ah, beleza.  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** Uhum. Beleza. Dá para tratar manual, né? Tranquilo.  
**Natan Rodrigues De Oliveira:** Isso.  
**Henrique Luiz Sousa:** Eh, acho que a observaram o que acontece sim, né? Alertado, mas o tratamento em si a gente pode mover para lá sim, que quando a gente encaixa no no backlog deles. Beleza?  
**Natan Rodrigues De Oliveira:** Beleza,  
**Henrique Luiz Sousa:** me passa esse card,  
**Natan Rodrigues De Oliveira:** fechou o link.  
**Henrique Luiz Sousa:** por favor, aqui, só para facilitar.  
   
 

### 00:22:04

   
**Natan Rodrigues De Oliveira:** Mandei,  
**Henrique Luiz Sousa:** Eu eu movo para lá.  
**Natan Rodrigues De Oliveira:** mandei no seu privado lá.  
**Henrique Luiz Sousa:** Valeu,  
**Natan Rodrigues De Oliveira:** Fechou. Valeu,  
**Henrique Luiz Sousa:** valeu.  
**Renato Filippelli:** que eu ia comentar, eh, a gente tem alguma rota de hoje ainda é potente, nossa, eu falei três coisas ao mesmo tempo, né? Deixa eu dar um pause para trás. na hora de gerar o contrato, né, onde a BU chama o API de BSP Contrasht para gerar intenção ali, eh, eu eu me lembro que pelo menos em benefícios, que era só poderia ser um para um eh uma proposta, um contrato, né? E se e se já tivesse gerado o contrato, ele retorna a 409, se eu não me engano, ou 412, não me recordo o status. O meu ponto é é aqui o seguinte, a gente tem uma rota para saber qual que é o contrato de um external ID. Hoje a conseguiria ter acesso a uma rota para pegar o o CCN, o CCB para conseguir chamar o microfront? Qual que é a problemática no novo, no Autoe equity, a gente não tem persistência de dados nenhum. Então, se o cliente voltar na etapa de contrato ali, se ele cair na tela de novo, a gente vai chamar a geração de contrato de novo e vai dar erro,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Maicon Barbosa Fiuza:** Hum.  
**Renato Filippelli:** né?  
**Maicon Barbosa Fiuza:** Aqui acho que nesse novo end point pode até me complementar depois falando best,  
**Natan Rodrigues De Oliveira:** Ja.  
**Maicon Barbosa Fiuza:** tá? A gente quando já existe contrato pela pelo origem lá, a gente devolve o contrato e a CCB também. Então se a pessoa bater no mesmo end point de criação ali, mas com o mesmo mesma origem ali, ele vai retornar já o número do contrato. Aí não é bem um get ali, né? Mas ele acaba nesse caso dando como que um get.  
**Renato Filippelli:** Não, mas acho que atende, não precisa de um point get, no caso, ele já já tá essa regra já tá no BSP cont.  
   
 

### A transcrição foi encerrada após 00:24:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
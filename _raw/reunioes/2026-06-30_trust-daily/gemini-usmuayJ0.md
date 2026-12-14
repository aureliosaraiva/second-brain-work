# **ð Observações**  

 jun. 30, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA2MzBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?usp=drive_web&tab=t.oq9gykjk06rf) 

  
  

### **Resumo**

Reunião de alinhamento técnico definiu estratégias para orquestração de documentos e validou prazos para entrega final.  
  
**Integração de documentos técnicos**  
Equipe padronizou consultas de renda e residência via API reutilizando componentes existentes. Solicitações de mudança foram fragmentadas para facilitar integração e aprovação.  
  
**Status de validação operacional**  
Funcionalidade de pendência foi mantida para fins visuais sem disparar automações. Testes de revisão para Decision Data Provider seguem em curso para PJ e funcionários públicos.  
  
**Planejamento e estratégia futura**  
Decidido o uso de Mock Service para contornar bloqueios de integração do orquestrador. Integração completa da documentoscopia foi adiada para o terceiro trimestre para evitar retrabalho.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Implementar aba de documentos: Implementar a aba de documentos no backoffice para permitir a visualização dos arquivos anexados.
  - \[Mateus Alcova\] Generalizar query de busca: Alterar a query de busca de documentos para aceitar grupos como parâmetros na última Pull Request. Isso permitirá a reutilização da função.
  - \[Luiz Morais\] Renomear aba: Renomear a aba para tarefa seguindo o padrão definido para evitar conflitos.
  - \[Gustavo Akira Uekita\] Gravar vídeo demonstrativo: Gravar um vídeo demonstrativo do funcionamento dos testes de documentos de renda para validação da equipe.
  - \[Gustavo Akira Uekita\] Criar mock em staging: Criar um cenário de teste em staging para permitir que o time da TAT realize as requisições necessárias.
  - \[Gustavo Akira Uekita\] Submeter PR para aprovação: Encaminhar a Pull Request do Microsoft Toolkit para Jonathan Pedroso revisar e aprovar.
  - \[Guilherme Malinski\] Formalizar thread: Formalizar a thread com Tati sobre as definições de fallback para documentoscopia e biometria.

  
  

### **Detalhes**

  - **Discussão inicial sobre futebol**: Luiz Morais, Mateus Alcova, e Gustavo Akira Uekita iniciam a reunião comentando o desempenho recente das seleções do Japão e do Brasil, com menções ao jogador Casemiro e ao estilo de comando do técnico Carlo Ancelotti ([00:00:08](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.v3im3llln5on)). A equipe também discute jogadores de futebol, mencionando Haaland e o contexto de uma jogada envolvendo o atleta referido como "vicken" ([00:01:57](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.844bnkp11u9o)).
  - **Atualização sobre PRs e modais**: Luiz Morais informa que as solicitações de mudança (PRs) referentes às modais de aprovar, reprovar e "pendenciar" para renda e residência estão parcialmente aprovadas e que o progresso foi documentado em vídeo ([00:02:56](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.ceihg6cbz32c)). Algumas tarefas foram devolvidas ao backlog para alinhamento com a segunda fase do orquestrador ([00:04:09](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.deqnw9sfjc63)).
  - **Integração da página de documentos**: Mateus Alcova e Luiz Morais conversam sobre a tabela de documentos na parte de renda, confirmando a existência do grupo \`income statement\` na API. A equipe concorda em tornar a consulta genérica, utilizando o grupo como parâmetro, baseando-se no trabalho anterior de Mateus Alcova com comprovantes de residência ([00:05:32](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.gvl76xq5ewbe)).
  - **Padronização de consultas**: Gustavo Akira Uekita esclarece que, independentemente do tipo de documento (CT, PJ, TIG ou funcionário público), o grupo e o tipo são os mesmos na API. Consequentemente, a consulta de residência pode ser reutilizada para a renda, bastando alterar o filtro do grupo ([00:08:22](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.rlo9uafm0n5)).
  - **Divisão de PRs e renomeação de abas**: Mateus Alcova comunica que sua PR foi dividida em três partes para facilitar o processamento e que duas já foram mescladas. A equipe entra em consenso para nomear a aba como "tarefa" para evitar conflitos, uma prática que Luiz Morais concorda em seguir ([00:09:24](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.wsxs3c1yqipe)).
  - **Atualizações sobre Thiago e aprovações**: Gustavo Akira Uekita informa que Thiago submeteu PRs para o Microsoft Toolkit e para um novo tipo de execução de política. Como Eduardo Costa e Aured estão ausentes, a equipe identifica a necessidade de obter aprovação de Jonathan Pedroso para essas tarefas ([00:10:20](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.2f2ud636gors)).
  - **Testes e validações em staging**: Gustavo Akira Uekita relata que está realizando code review para o Decision Data Provider e testando a parte de PJ e funcionário público, além de já ter testado documentos de renda e compartilhado os resultados com Luiz Morais, Thaago e Vinícius ([00:06:42](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.iyo4dtau819)) ([00:11:50](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.dabankcufasu)).
  - **Status de "pendenciado"**: Luiz Morais e Mateus Alcova discutem a funcionalidade dos botões de status, notando que a opção "pendenciar" será mantida por questões de utilidade visual, conforme defendido por Tati, sem gerar efeitos colaterais automáticos nas etapas subsequentes por enquanto ([00:12:58](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.g3lw2zoftjka)).
  - **Avaliação de riscos para o prazo de 6 de dezembro**: Henrique Luiz Sousa coordena uma revisão para mapear riscos antes do prazo de entrega em produção. Luiz Morais e Mateus Alcova confirmam que suas partes estão encaminhadas e que não veem grandes impedimentos para concluir o trabalho a tempo ([00:15:18](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.3hioyj2u6rhh)).
  - **Definição da tag "Análise Pendente"**: A equipe discute a definição da tag "Análise Pendente" exibida na renderização do cartão de documento ([00:17:20](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.w82rovfm5zim)). Eles confirmam, com a validação de Erika Miwa Takahama, que a tag deve refletir o status da tarefa, utilizando o mesmo conceito e hook dos botões de análise ([00:19:05](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.4rjs06ezv9jt)).
  - **Desafios de testes integrados**: Gustavo Akira Uekita destaca riscos relacionados aos testes integrados entre o orquestrador e os componentes de renda e residência ([00:19:58](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.sdnvkak3v73r)). Embora o orquestrador apresente desafios, Mateus Alcova menciona sucesso no processo de residência e oferece suporte para Luiz Morais resolver problemas de renderização ([00:20:55](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.nen5nwk0l0gf)).
  - **Estratégia de Mock Service**: A equipe concorda que o uso do serviço de "mock" (simulação) permitirá avançar com o orquestrador e o componente de decisão, mesmo sem a liberação imediata do driver da TransUnion, garantindo que o fluxo não fique bloqueado ([00:22:28](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.c4kfawwcf93m)).
  - **Planejamento de documentoscopia para o Q3**: Guilherme Malinski levanta a questão da documentoscopia, sugerindo separar as políticas antes de construir o backoffice para evitar retrabalho. A equipe decide que, no momento, a geração de status "Greyzone" ou recusa disparará um retorno para a esteira antiga, reservando a integração completa dessas funcionalidades para o terceiro trimestre (Q3) ([00:23:53](https://docs.google.com/document/d/1LRaYr9MnfpBxjsPgO6OX4Eb2oCjvMnBg_EGusmuayJ0/edit?ouid=108913238464406425154#heading=h.i2nxmvtbkh2n)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=o2jpu3d1oMVdqqJ_VNlBDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 30, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:08**

  

**Erika Miwa Takahama:** Bom dia,

**Luiz Morais:** pessoal.

**Mateus Alcova:** E aí, turma? B

**Luiz Morais:** O Japão do trabalho ontem, não foi?

**Mateus Alcova:** Foi complicado, cara.

**Gustavo Akira Uekita:** Forte.

**Luiz Morais:** E aí,

**Gustavo Akira Uekita:** Jesus.

**Luiz Morais:** como é suas emoções aí dobradas aí?

**Gustavo Akira Uekita:** Cara, eu tava com raiva porque o Japão não queria jogar e o Brasil não conseguia fazer nada também.

**Luiz Morais:** Mas tem um momento que o Japão deu trabalho, cara.

**Gustavo Akira Uekita:** Nossa Senhora.

**Luiz Morais:** Aquele aquele primeiro gol ali foi

**Gustavo Akira Uekita:** Também Casemir tem de concreto. Fo foi tentar um passe no meio de campo, errou o passe.

**Luiz Morais:** falhou feio.

**Gustavo Akira Uekita:** Nossa,

**Luiz Morais:** A sorte que se redimiu depois, né?

**Gustavo Akira Uekita:** cara, é famoso. É por isso que o Anelot tem umas cinco champions, porque eu não teria deixado Casemiro e não teria colocado Martinell.

**Mateus Alcova:** Verdade, cara.

**Gustavo Akira Uekita:** Assim, pelo menos das últimas temporadas que eu tô acompanhando os dois, nossa senhora. teria que colocar ninguém.

**Luiz Morais:** Anchelote é meio robótico, né?

  
  

### **00:01:57**

  

**Luiz Morais:** O gol bom massa

**Gustavo Akira Uekita:** Ah, não,

**Luiz Morais:** ali.

**Gustavo Akira Uekita:** que eu acho que ele tava meio assim. Hum. Se nós pegar um time mais forte, é, nós tá ferrado.

**Luiz Morais:** Aquela comemoração dele é meio fria assim, né?

**Gustavo Akira Uekita:** Não, que eu acho que ele já tem, deve estar pensando no próximo jogo, né? Que não é um jogo fácil não.

**Luiz Morais:** Ah.

**Gustavo Akira Uekita:** O próximo jogo é ou Noruega ou Costa do Marf. Eh, as duas seleção tá jogando bem, claro, com as suas limitações, etc., mas estão jogando bem.

**Luiz Morais:** E aquele vicken lá que tem até uns do cara al o cara vem,

**Gustavo Akira Uekita:** É o Rand.

**Luiz Morais:** cara vem derrubar ele e o cara sai na

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** maca.

**Gustavo Akira Uekita:** é o Rand que é um gigante de trem metro, trem bala maluco. Slot também é outro gigante 3 m.

**Luiz Morais:** O cara foi tentar dar um carrinho nele e saiu na maca.

**Mateus Alcova:** complicado,

**Gustavo Akira Uekita:** Você vai bater no Rand e você sai todo

**Mateus Alcova:** né, cara?

**Gustavo Akira Uekita:** quebrado.

  
  

### **00:02:56**

  

**Gustavo Akira Uekita:** Opa, bom dia,

**Guilherme Malinski:** E aí, galera? Bom dia.

**Gustavo Akira Uekita:** Guilherme.

**Luiz Morais:** Qu vai entrar aqui? Henrique ver que vocês falam alguma coisa. Não tava pendo aqui um pingo já

**Guilherme Malinski:** Beleza,

**Luiz Morais:** entrou.

**Guilherme Malinski:** Bom dia.

**Luiz Morais:** D horário aqui.

**Guilherme Malinski:** Bom dia.

**Luiz Morais:** Vamos começ Bom dia. Bom dia. Acho que dá do horário aqui. Vamos começando nessa outra ordem aqui. Se o Thaago

**Gustavo Akira Uekita:** Uhum. Ah, não. O Thaago falou,

**Luiz Morais:** entrar.

**Guilherme Malinski:** Вот

**Gustavo Akira Uekita:** eu acho que falou que não ia entrar.

**Luiz Morais:** Ah, ele falou que ele mandou no grupo também. Eh, então da esquerda pra direita primeiros pegou eu. Eu ainda tinha ainda tava pendente mandar esse, na verdade tava já o PR aberto de residência das modais de aprovar, reprovar, reproduenciar. E aí eu fiz uns ajustes do PR porque teve um certo retrabalho com a mudança que teve ontem, mas já coloquei, tem até um vídeo aqui, quiser dar uma olhada.

  
  

### **00:04:09**

  

**Luiz Morais:** Esse PR está já parcialmente aprovado, acho que falta só um aproveito. Eh, depois eu fiz a mesma coisa das modais para renda também. Deixei um videozinho aqui para vocês verem. tem pequenas diferenças de do protótipo. Eh, algumas coisas eu segui porque já tinha lá no no backoffice porque tinha vistoria, já tava usando também, viu? Mas são coisas bem sutis, tipo a legenda de quando termina, eh, a cor, tem uma corzinha que tá um pouco diferente, mas se vocês puderem depois comparada, mas as modais já estão OK. Esse daqui já tá quase aprovado. Isso daqui tá em draft esperando isso daqui, mas tá na fila. Só aguardar. Eh, passando rapidamente por essas outras aqui, acho que eu vou devolver pro backlog, apesar delas já terem o PR, porque ficou pra segunda fase do orquestrador com a mudança que teve ontem, mas não sei se backlog porque ela já tem o PR pronto, né? A talvez deixa em blocos mesmo. Enfim, depois a gente vai ver nessa. Aí puxei essa daqui que o Mateus queria puxar sobre a TB de documentos em renda, mas na C de orquestrador a gente conversou para puxar essa daqui e o Mateus puxar outra lá do orquestrador para a gente luir mais.

  
  

### **00:05:32**

  

**Luiz Morais:** Eh, tudo indo aqui na parte do backs de residência. Eh, não tenho muito contexto ainda dessa tábua de documentos, mas considerando que o Mateus já fez a de renda, a de residência, eu acredito que vai ser rápido. Vou tentar aqui correr para desejar a zero de hoje para mão.

**Mateus Alcova:** Boa, Luiz, qualquer dúvida você me fala, cara. Sim, a gente só precisa eh ver uma coisa rápida, tá, galera? Eh, na Page Documents, a gente só precisaria ver o grupo que é referente à renda. Isso existe lá, né, na PI.

**Gustavo Akira Uekita:** Existe já é o income statement que é o grupo de renda.

**Mateus Alcova:** É,

**Gustavo Akira Uekita:** Hum.

**Mateus Alcova:** aí se eu mandar esse grupo é para vir todos os arquivos de renda do cliente, né? Então é isso, Luiz. Eu criei uma uma carry específica,

**Gustavo Akira Uekita:** Yes.

**Mateus Alcova:** mas eu nomei ela como search residence proof. Eu vou só trocar ela para deixar ela mais genérica na minha na minha última, é na minha última PR aqui.

**Luiz Morais:** documenta,

**Mateus Alcova:** E aí você passa o grupo como parâmetro e aí dá para reutilizar isso, sabe?

  
  

### **00:06:42**

  

**Mateus Alcova:** Então se baseia muito no último merge que eu vou fazer aqui, tá bom?

**Luiz Morais:** boa.

**Mateus Alcova:** também na análise da tarefa aí, mas enquanto isso dá para ir criar na tab e tudo mais,

**Luiz Morais:** Bom,

**Mateus Alcova:** sem problema nenhum.

**Luiz Morais:** vou focar no na questão do pron do layout,

**Mateus Alcova:** Beleza.

**Luiz Morais:** vou levar aqui.

**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu já tô com já passei a parte de a primeira parte do inchastings. Eu tô fazendo agora, eu tô code review da segunda parte que é no Decision Data Provider pra gente disponibilizar o o driver pro crio. Depois eu coloco uma uma descrição melhor na tarefa, mas já tem o code review lá, é pro time de test que vocês estão fazendo code review para mim. H, da parte de testes em staging para documentos de renda. Agora eu vou testar a parte de PJ, tanto a parte de funcionário público, depois que tir fim de PJ. Aí, mas por enquanto já tem as, mas eu já testei a de documento de para série T, tanto que eu já mandei até print pro Luiz e pro Thaago, que eles já viram os print e eu vou gravar um vídeo depois, mas eu também já falei pro Vinícius, já testando no orquestrador, já mandei todos os detalhes para ele, como testar, qual person usar e etc.

  
  

### **00:08:22**

  

**Luiz Morais:** Aquira vai chegar lá como documentos também vai a mesma p de documentos vai puxar esses documentos aí, né? são diferentes, mas o vai tá tudo no mesmo grupo.

**Gustavo Akira Uekita:** Esse

**Luiz Morais:** E aí como a a tesque lá vai puxar da do lead e aí pela lapes vão chegar pelo mesmo grupo,

**Gustavo Akira Uekita:** pela AP grupo.

**Luiz Morais:** vai fazer diferença basicamente,

**Gustavo Akira Uekita:** É, não vai fazer muita diferença aqui.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Por exemplo, vocês vão pesquisar pelo grupo e pelo LP, né? Então vocês vão pegar todos os documentos de renda daquela com aquele externo ID e com aquele grupo e daquele grupo, né? Então não faz tanta diferença assim, não. Eh, tanto que todos os grupos vão ser iguais, na verdade todos os tipos vão ser iguais. Então, para tanto para CT, quanto para PJ, quanto para TIG, quanto para públ funcionário público, são o mesmo tipo e mesmo grupo. Então não precisa se preocupar com esses detalhes,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** beleza?

**Luiz Morais:** Isso implica que a mesma consulta de residência já vai servir para renda, né?

**Gustavo Akira Uekita:** Praticamente sim. É só mudar o tipo de, é só mudar o grupo lá que como o Mateus

  
  

### **00:09:24**

  

**Luiz Morais:** É só um grupo.

**Mateus Alcova:** É uma outra request, é o grupo daí.

**Gustavo Akira Uekita:** falou,

**Mateus Alcova:** É, é uma outra request. É o grupo daí.

**Gustavo Akira Uekita:** é só muda o grupo.

**Mateus Alcova:** É isso.

**Gustavo Akira Uekita:** A request é praticamente a mesma, só mudou o grupo.

**Luiz Morais:** Ar o filtro também.

**Gustavo Akira Uekita:** Yes.

**Mateus Alcova:** Sei.

**Luiz Morais:** Cuba

**Mateus Alcova:** Ah, do meu lado daí, eh, como a PR ficou enorme, galera, ficou 90 arquivos,

**Luiz Morais:** Угуm.

**Mateus Alcova:** eu dividi em três, né? E aí eu já consegui em mergear duas. E aí, nessa última PR, eu tô fazendo essas alterações necessárias. A gente, a Erica também entrou em consenso, né? A Éca trouxe para mim, né, para nomear a TEB como tarefa, né, Érica? Eh, eu já adicionei isso. Acho que seria ideal você também fazer isso, tá, Luiz? Eh, nomear a TEB como tarefa, porque ela vai conflitar quando a gente trazer aba de documentos,

**Luiz Morais:** Угу.

**Mateus Alcova:** entendeu?

  
  

### **00:10:20**

  

**Mateus Alcova:** são de certa forma os anexos ali. E aí é isso aí. Acabando sua última tesque, eu vou pegar a aba documentos que já existem prod, né? Mas adicionar o botão mesmo e alinhar com end point que o que o Kid tá fazendo lá, né? E continuar o essa fit aí.

**Luiz Morais:** Boa. Eh, se puder quando tu mandar esse PR me avisar, porque aí mesmo sem ele meado dá para fazer com a estratégia de estaque de PR. Aí o o meu já sai empilhado no teu mesmo com draft.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Opa. Eh, vocês que eh tu que leu a mensagem lá do Thaago Aquira, sabe se ele deixou algum aviso, alguma

**Gustavo Akira Uekita:** Ah, tá. Então, pessoal,

**Luiz Morais:** coisa?

**Gustavo Akira Uekita:** o Thiago falou que ele colocou para PR esse do Microsch do kit da nova chamada, né, de execução da política. Ele também vai fazer a da exec, ele vai também colocar o novo tipo que eu fiz pro time de reestruturação no Microsoft Tol Kit. Ele já pegou a tarefa também. Eh, desses casos, a gente precisa de alguém principal mais. Então, provavelmente a gente vai ter que falar lá como o Rodol Ronaldo

  
  

### **00:11:50**

  

**Henrique Luiz Sousa:** Jonathan Pedroso.

**Gustavo Akira Uekita:** falou. Isso, Jonato, a gente vai ter que falar com ele para ele aprovar, já que o Eduardo Costa e o Aured estão fora. E dessa da parte do Thiago é isso. E ele vai me ajudar nos testes, provavelmente quando ele acabar essas duas tarefas.

**Luiz Morais:** Boa. Tem um uma parte de tocate aqui também.

**Gustavo Akira Uekita:** É que é aquele tipo novo que eu falei de reestruturação de restrut restrut, né, que é top que tá M.

**Luiz Morais:** Boa. Então, terminamos só um último resumo bem rápido aqui. Henrique entrou agora. Ara fazendo os testes avalidações de renda, né? Aqui

**Gustavo Akira Uekita:** Eh, eu tô fazendo tanto os testes de validação em stage de renda,

**Luiz Morais:** eu

**Gustavo Akira Uekita:** eu tô conversando com o time de 10 para ver a parte do do coloquei de iners.

**Luiz Morais:** é o source.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Boa. Eu acabei as mudagem de aprovar, reprovar e penciar tanto de renda quanto de residência.

**Henrique Luiz Sousa:** Yeah.

**Luiz Morais:** Está no PR, na fila aí.

  
  

### **00:12:58**

  

**Luiz Morais:** Ã, puxei a tab de que aparece os documentos que são anados no lá no backofice que o Alcov ia pegar. O Alco vai tá terminando de mandar um PR para essa aí de renda e vai puxar a o anexo de documentos lá

**Mateus Alcova:** Boa. Ô Luiz,

**Luiz Morais:** no

**Mateus Alcova:** eh sobre as ações ali, você já comentou o botão eh penciar, pelo menos será que faz sentido fazer o merge?

**Luiz Morais:** tinha ontem o pessoal tinha discutido a questão de tirar,

**Mateus Alcova:** Hum.

**Luiz Morais:** voltar para iniciar porque o fluxo, as etapas subsequentes não poderiam ser entregues até a até essa esse release.

**Mateus Alcova:** É, não vai

**Luiz Morais:** E aí na discussão foi aquela questão de a gente tira, a gente coloca. Aí eu falei que já tava pronto isso daí.

**Mateus Alcova:** ter,

**Luiz Morais:** Pessoal, então se já tá pronto, deixa seria mais expulso a gente ficar tirando, fazendo o teste de novo. Então tá com uma pendencial lá todas duas

**Mateus Alcova:** entendi.

**Luiz Morais:** já, tanto renda quanto residência. Aí, o bom é que quando a gente for fazer o próximo já

**Mateus Alcova:** É, beleza. A gente vai testar e aí vamos ver lá também,

  
  

### **00:14:05**

  

**Luiz Morais:** tá.

**Mateus Alcova:** né? Não, tudo bem. Então,

**Luiz Morais:** Uhum.

**Mateus Alcova:** beleza. É

**Luiz Morais:** Eles falaram só que não vai fazer nada pro futuro, só vai ficar o comentário quando alguém penciar.

**Mateus Alcova:** mais

**Luiz Morais:** aqueles duas caixinhas que preenchem, vai servir apenas visualmente pro alguém lá na frente entender o que aconteceu, mas não vai ter efeitos colaterais

**Mateus Alcova:** Ah, legal.

**Luiz Morais:** ainda.

**Mateus Alcova:** Pelo menos vai ter um um campo ali para salvar. Então

**Luiz Morais:** Isso.

**Mateus Alcova:** beleza.

**Luiz Morais:** A Tati tava defendendo isso por causa do da utilidade visual da

**Mateus Alcova:** Sim.

**Luiz Morais:** mensagem.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Então, fechou, né, pessoal?

**Henrique Luiz Sousa:** Gente, eu tenho um ponto também. Eh, eu, desculpa, eu perdi o começo daily, minha minha energia caiu aqui. Minha internet demorou séculos para voltar, mas vamos lá. Eh, eu queria pegar uns minutinhos com vocês pra gente eh mapear o que tá o que tem risco ainda da gente de conclusão, né? Eh, a gente tem eh dia 6 como data, corte ali para subir tudo em prod.

  
  

### **00:15:18**

  

**Henrique Luiz Sousa:** E aí eu queria coletar a percepção de vocês, se vocês o que vocês enxergam que tem risco e como a gente consegue mitigar isso.

**Luiz Morais:** Vamos lá. Eh, da minha parte, não falando de mim assim, mas só para checkpoint mesmo. A parte que eu puxei já zerou, tá? E como ela trabalha com a tesque, eu acredito que as coisas que estão sendo feitas não vão influenciar, porque ela basicamente faz um crude na tesqu. Eh, então tá bem tranquilo, já zerou. Vou pegar essa outra daquira, eu vou correr aqui para ver se até amanhã eu termino.

**Henrique Luiz Sousa:** Você tá

**Luiz Morais:** Não tenho certeza porque eu não tenho tanto contexto ainda, mas eu acredito que vai se basear.

**Henrique Luiz Sousa:** pegando?

**Luiz Morais:** Desculpe, eu falar aqui, mas Alcov, a parte que o Alcov ia fazer hoje de documentos,

**Henrique Luiz Sousa:** Ah, tá bom.

**Luiz Morais:** que agora vai ser chamado tesque para a renda que ele já fez em residência,

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** ele ia fazer, mas eu vou fazer para ele já ir puxar outra coisa lá do apestador que é o anexo documento.

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** Eu acho que tá tranquilo também,

  
  

### **00:16:25**

  

**Mateus Alcova:** Nossa, muito tranquilo.

**Henrique Luiz Sousa:** Show.

**Mateus Alcova:** Eh, vai ser batata assim.

**Luiz Morais:** né?

**Mateus Alcova:** Acho que a gente já criou o módulo de trush dentro do backoffice,

**Henrique Luiz Sousa:** Угуm.

**Mateus Alcova:** tá, Henrique? Então, toda a regra de trush fica dentro desse desse módulo lá dentro, que aí tem tanto componentes quanto BFF, integrações com plataformas. E aí eu já tenho um serviço ali que se conecta com a plataforma de documents e sabe filtrar o documento e já tem um serviço de download dele, de, na verdade, é visualização, né? Não é download. Eh, você visualiza primeiro e depois se quiser fazer o download, você consegue.

**Henrique Luiz Sousa:** Mm.

**Mateus Alcova:** Então o é mais eh com a IA ali o Luiz vai matar rapidinho, basicamente, tipo,

**Luiz Morais:** É, com

**Mateus Alcova:** criar a tab ali e saber filtrar esses esses dados,

**Luiz Morais:** certeza.

**Mateus Alcova:** sabe?

**Henrique Luiz Sousa:** Uh.

**Luiz Morais:** Já tendo referência,

**Mateus Alcova:** Eh,

**Luiz Morais:** o Claudinho vai pegar bem rápido.

**Mateus Alcova:** é,

**Luiz Morais:** Em resumo, que eu tinha puxado para mim,

**Mateus Alcova:** eu não,

  
  

### **00:17:20**

  

**Luiz Morais:** ah, desculpa. M.

**Henrique Luiz Sousa:** О.

**Mateus Alcova:** tranquilo. Eu acho que o que mais fica é mais o teste final mesmo. Acho que vai casar muito com amanhã. e os testes que o pessoal vai fazer integrado, a gente pode participar junto. E o que eu fico com receio é mais a TEB, a a tagzinha, cara, de análise pendente e tudo mais, sabe? Essa tagzinha ainda acho que é um bom ponto da gente se estressar.

**Henrique Luiz Sousa:** Uhum.

**Mateus Alcova:** A gente focou muito mais na visualização, funcionalidade,

**Henrique Luiz Sousa:** Boa.

**Mateus Alcova:** renderizar o componente, aprovar, reprovar, mas tem essa tagzinha de análise pendente do doc.

**Henrique Luiz Sousa:** Tá.

**Mateus Alcova:** Eh,

**Henrique Luiz Sousa:** essa tag, eh, eu acabei, acho que eu perdi um pouquinho dela. Você dá um, dá um contexto,

**Mateus Alcova:** é,

**Henrique Luiz Sousa:** por favor.

**Mateus Alcova:** então eu também não não consegui entender ainda.

**Henrique Luiz Sousa:** Não tô bem definido ainda.

**Mateus Alcova:** Eh,

**Henrique Luiz Sousa:** Tá

**Mateus Alcova:** não tá bem definido como o que que a o crude de análises reflete

  
  

### **00:18:10**

  

**Henrique Luiz Sousa:** bom,

**Mateus Alcova:** nela, sabe?

**Henrique Luiz Sousa:** tá, tá bom.

**Mateus Alcova:** Eh,

**Luiz Morais:** Trouxer is onde mesmo cor pra gente correr atrás.

**Henrique Luiz Sousa:** Это Ok.

**Luiz Morais:** Parece que eu também tô sem contexto dessa tag,

**Mateus Alcova:** tá bom. Eh, ela fica na renderização do card do documento assim, sabe? Eu posso streamar aqui.

**Luiz Morais:** Ah,

**Mateus Alcova:** Eh, se você não tiver nada para apresentar e mais luz fica

**Luiz Morais:** boí,

**Mateus Alcova:** aqui, ó. Ah, deve eh essa parte aqui, ó. Análise pendente, sabe? O Eric, a

**Luiz Morais:** eu acho que pode pegar do se esses botões aí, ó, estão ativos,

**Mateus Alcova:** ideia

**Luiz Morais:** é porque tá pendente se ele já foi aprovado, reprovado pendenciado, acho que já pode usar essa informação. da tesquec, o status da tesquec, não,

**Mateus Alcova:** é, acho que pode, eu acho que é isso mesmo,

**Luiz Morais:** inclusive é o mesmo,

**Mateus Alcova:** né, Érica? É isso mesmo,

**Luiz Morais:** é o

**Mateus Alcova:** né?

**Erika Miwa Takahama:** Perdão, gente, eu não não entendi o

  
  

### **00:19:05**

  

**Mateus Alcova:** Tá.

**Luiz Morais:** mesmo

**Mateus Alcova:** O ponto aqui é mais essa essa tag de análise pendente.

**Erika Miwa Takahama:** ponto.

**Mateus Alcova:** Eh, basicamente ela é reflexo da análise aqui mesmo, né? Se eu reprovar e tal,

**Erika Miwa Takahama:** Isso,

**Mateus Alcova:** eu pego um status aqui, certo?

**Erika Miwa Takahama:** isso. Tá.

**Luiz Morais:** só fazer um adendo nessa pergunta que acho que já vale na resposta.

**Mateus Alcova:** Tá?

**Luiz Morais:** Tá vendo lá em cima no canto direito abaixo do Mateus Acuba? Tem a guarda análise. Essa esse componente aí já utiliza status da Tesc. Aí talvez a gente possa utilizar o mesmo até o mesmo é a mesma mesmo hook

**Mateus Alcova:** mesmo conceito. Beleza, fechou.

**Luiz Morais:** lá.

**Mateus Alcova:** Matou. Fica isso mesmo.

**Henrique Luiz Sousa:** Boa. Beleza. Então, backofice, backofice, decisõ decisões assistidas, a gente vê que o que praticamente não tem risco,

**Mateus Alcova:** Beleza.

**Henrique Luiz Sousa:** a gente consegue concluir aqui nos próximos dias, beleza? Aí, a Kira da parte que tá com

  
  

### **00:19:58**

  

**Gustavo Akira Uekita:** Eh, no comprovante de renda,

**Henrique Luiz Sousa:** você,

**Gustavo Akira Uekita:** basicamente a gente já tá terminado também. Eu já fiz os testes locais, tem alguns riscos dos testes integrados. Sim, como a gente teve alguns problemas com as a integração entre o orquestrador e o próprio

**Henrique Luiz Sousa:** tá?

**Gustavo Akira Uekita:** componente de renda de residência, no caso, né? Eh, eu tô esperando,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** mas eu já entreguei para eles todas as informações para eles testarem staging, né? Eles estão fazendo alguns persem, né? Tanto que o Vinícius está fazendo essa parte. Ã,

**Henrique Luiz Sousa:** p\*\*\*\*.

**Gustavo Akira Uekita:** de componente de renda é mais pela questão da dos testes integrados. Da parte de de política. Eu tô esperando eles verificarem o meu PR.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Aí eu vou fazer um mocking staging. Não, que o mocking stage, né? Eu vou fazer um um leading staging lá para só para o time de da tu poder fazer a request, né?

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:20:55**

  

**Gustavo Akira Uekita:** E é mais isso. Eu tô só esperando o time de 10 que eles já estão analisando,

**Henrique Luiz Sousa:** Tá,

**Gustavo Akira Uekita:** né? você, você, eu tô falando com a Lívia e com o Max sobre isso,

**Henrique Luiz Sousa:** tá bom. Uhum.

**Gustavo Akira Uekita:** tanto que eu tô falando naquele grupo lá que você criou pra gente falar sobre isso.

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** Da minha parte é isso. Eu acho que não tem. Os ciscos são testes integrados, né, com novo componente e o que é um risco mais do orquestrador de que nossos

**Henrique Luiz Sousa:** Tá.

**Luiz Morais:** Ainda hoje a gente não consegue rodar tudo esse link ainda.

**Gustavo Akira Uekita:** e eh não por causa do orquestrador em si,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** né, que o problema é que parece basicamente,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** né, o step existe, só que o step não é automaticamente colocado dentro da experiência ainda, né? Você tem que fazer aquele negócio lá que o Vinícius tava fazendo de

**Luiz Morais:** até fez, eu fiz o que ele passou, mas não aparece.

**Gustavo Akira Uekita:** coloco.

  
  

### **00:21:46**

  

**Luiz Morais:** Ele vai dentro para processando. Acho que Mateus também não conseguiu, né, Mus?

**Mateus Alcova:** Não, o meu deu certo, tá? Eu fiz isso de renda.

**Luiz Morais:** Já,

**Mateus Alcova:** Eh, desculpa,

**Luiz Morais:** já abriu,

**Mateus Alcova:** de residência. Sim, eu no meio do processo.

**Luiz Morais:** já consegue renderizar,

**Mateus Alcova:** Aham. Eu posso te ajudar aí no que no que

**Luiz Morais:** ó. Então, vou até tentar de novo.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** Eu, na verdade,

**Mateus Alcova:** aconteceu?

**Luiz Morais:** eu não tentei ontem. Pode ser. Tem resolvido já.

**Gustavo Akira Uekita:** Mas eh,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** basicamente é isso, né? Então não tá integrado ainda 100% na experiência. E segundo na parte de política,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** й

**Gustavo Akira Uekita:** é mais com time de 10 e com o própria próprio time de Tatu.

**Henrique Luiz Sousa:** Tá. Tá bom. Então, renda e residência tão OK. Já estão liberados.

  
  

### **00:22:28**

  

**Henrique Luiz Sousa:** a renda, você tem algum detalhe ainda mexer que você tá mexendo,

**Gustavo Akira Uekita:** Isso,

**Henrique Luiz Sousa:** mas já liberou para eles e a gente tem só o teste integrado,

**Gustavo Akira Uekita:** isso.

**Henrique Luiz Sousa:** mas a gente já não é bloque para pessoal de orquestração, eles já conseguem seguir.

**Gustavo Akira Uekita:** Não,

**Henrique Luiz Sousa:** Maravilha. E aí,

**Gustavo Akira Uekita:** isso.

**Henrique Luiz Sousa:** apesar da gente não ter a política pronta ainda, a gente tem o MOK, né?

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** A gente já tem o MOC ali que retorna sempre play

**Gustavo Akira Uekita:** Grayone. Só que ainda estamos esperando o microservice do kit,

**Henrique Luiz Sousa:** zone.

**Gustavo Akira Uekita:** tá?

**Luiz Morais:** Так.

**Gustavo Akira Uekita:** que aquele de ponto que o Vinícius

**Henrique Luiz Sousa:** Ah, tá bom.

**Gustavo Akira Uekita:** falou

**Henrique Luiz Sousa:** Aí o Microsoft Service to kit a PR já está aberta e a gente precisa da aprovação. Eh,

**Gustavo Akira Uekita:** isso e

**Henrique Luiz Sousa:** você vai mandar pro Jonathan agora, beleza? Depois a dele.

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** Show. Eh, saindo isso, não tem mais pendência do nosso lado.

  
  

### **00:23:12**

  

**Henrique Luiz Sousa:** Beleza, gente. Fala aí,

**Gustavo Akira Uekita:** Isso

**Henrique Luiz Sousa:** Luiz.

**Luiz Morais:** Com esse moque vai funcionar até se a trans não liberar o

**Gustavo Akira Uekita:** tá, não tem problema.

**Luiz Morais:** drive,

**Gustavo Akira Uekita:** E a transunão é indiferente pro pro orquestrador, né?

**Luiz Morais:** ele vai fazer o vai valer o moque,

**Gustavo Akira Uekita:** Por causa que a gente emite,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a gente emite o evento de qualquer forma.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Boa. Nossa. M.

**Gustavo Akira Uekita:** A gente só não vai ter todo o fluxo com 10, etc., mas a gente vai ter o moque dentro de trecho para pelo menos liberar pro

**Henrique Luiz Sousa:** é,

**Gustavo Akira Uekita:** orquestrador.

**Henrique Luiz Sousa:** graças a Deus, a gente vai começar o componente sempre, sempre indo pra mesa para análise, né,

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** que aí permitiu a gente fazer o e abstrair a parte da política.

**Gustavo Akira Uekita:** política,

**Henrique Luiz Sousa:** É mais boa.

**Luiz Morais:** roundí

**Gustavo Akira Uekita:** graças a

**Henrique Luiz Sousa:** Fala aí,

**Guilherme Malinski:** Pô, aí uma dúvida, eh,

  
  

### **00:23:53**

  

**Gustavo Akira Uekita:** Deus.

**Henrique Luiz Sousa:** Gui.

**Guilherme Malinski:** paraa documentoscopia é melhor a gente separar primeiro as políticas para depois fazer lá a parte do backofice de documentoscopia, né? Porque se a gente constrói agora o mecanismo para criar uma tarefa Greyzone lá, consultando da política atual, a gente vai ter retrabalho para mudar depois,

**Luiz Morais:** Seria retrabalho.

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** Sim.

**Guilherme Malinski:** Tá bom? Então, beleza. Eu já alinhei com a TAT,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** tá, para um primeiro momento lá. Eh, documentoscopia e biometria, uma vez que gera a GR zone ou recusa, ele já faz o paback para esteira antiga, tá? Eu só vou formalizar a trad lá com ela e com o pessoal e aí para Q3 a gente inclui esses carinhas aí quando a gente separar as políticas, tá boa? Só para alinhar com vocês que eu falei ontem um pouco sobre,

**Gustavo Akira Uekita:** О.

**Guilherme Malinski:** mas tá tranquilo, tá?

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Fechou, galera. É isso.

**Henrique Luiz Sousa:** Bom,

**Guilherme Malinski:** Muito bom aí.

**Henrique Luiz Sousa:** beleza,

**Guilherme Malinski:** Parabéns,

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** vocês estão voando aí.

**Luiz Morais:** Valeu, pessoal.

**Henrique Luiz Sousa:** time, hein?

**Gustavo Akira Uekita:** PS Pessoal,

**Henrique Luiz Sousa:** Valeu,

**Mateus Alcova:** Top, galera,

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** Valeu, gente.

**Mateus Alcova:** top demais.

**Gustavo Akira Uekita:** pessoal.

**Mateus Alcova:** Valeu aí,

**Guilherme Malinski:** valeu.

**Henrique Luiz Sousa:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:24:54**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
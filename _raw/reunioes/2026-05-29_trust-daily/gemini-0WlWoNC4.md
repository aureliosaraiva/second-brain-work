# ð Observações  

 mai. 29, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?usp=drive_web&tab=t.i8jy09lsiszg) 

  
  

### Resumo

Reunião abordou eficiência de IA, fluxos de trabalho técnicos e padronização de documentação via Markdown.  
  
**Otimização de Ferramentas IA**  
Implementação do plugin Cloud Memo aumentou a velocidade de execução. Ajustes no agente de revisão reduzirão comentários irrelevantes.  
  
**Status dos Projetos Técnicos**  
Migrações de biometria e documentoscopia avançam com estratégia paralela. Revisões de spikes e PRs pendentes seguem em curso.  
  
**Decisão de Documentação Técnica**  
Equipe adotou padrão de documentação em arquivos Markdown para otimizar contexto de IA e agilizar processos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Luiz Morais\] Revisar Spike: Revisar o segundo spike apresentado pelo Gustavo para permitir a finalização do planejamento técnico.
  - \[Thiago Lobo Da Silva\] Revisar Pendências: Priorizar a revisão dos spikes do Akira e dos PRs do Luiz durante o período da manhã.
  - \[O grupo\] Finalizar Revisão: Finalizar a revisão dos spikes do Akira até o fim do dia para permitir o início do desenvolvimento na próxima segunda feira.
  - \[Gustavo Akira Uekita\] Criar Plano: Montar o plano de ação baseado nas decisões do spike assim que a revisão for concluída por todos.
  - \[Gustavo Akira Uekita\] Ajustar Metadados: Conversar com a equipe de Decisioning para adicionar os metadados dos provedores dentro da análise.

  
  

### Detalhes

  - **Ferramentas de IA e Engenharia de Contexto**: Luiz Morais relata melhorias significativas na velocidade de execução de tarefas após a instalação do plugin Cloud Memo. Ao criar um arquivo de contexto local contendo o escopo do projeto, dependências e referências técnicas, a ferramenta de IA agora necessita de pouca ou nenhuma interação adicional para compreender as tarefas ([00:00:00](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.har8a3tcaic3)).
  - **Limitações da IA e Débitos Técnicos**: Gustavo Akira Uekita e Luiz Morais discutem casos em que a IA faz inferências excessivas ou não identifica corretamente débitos técnicos previamente aceitos pela equipe. Para resolver isso, Luiz Morais sugere que, ao documentar adequadamente esses débitos e decisões de arquitetura em futuras especificações, a IA deixará de apontá-los incorretamente como problemas, evitando retrabalho ([00:04:45](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.ir6cqlwy3fb3)).
  - **Excesso de Comentários em PRs Gerados por IA**: A equipe debate o funcionamento dos agentes de revisão automática (referidos como "clones"). Embora sejam precisos ao identificar pontos críticos, esses agentes geram um volume excessivo de comentários não críticos, o que consome tempo desnecessário da equipe para leitura e filtragem. Luiz Morais está refinando o agente para focar apenas em feedbacks críticos para otimizar o fluxo de trabalho ([00:06:03](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.n1n1t2r5de55)).
  - **Atualização de Status: Luiz Morais**: Luiz Morais informa que concluiu a migração de código da biometria e está com 75% da migração de documentoscopia finalizada. Atualmente, Luiz Morais está gerenciando 14 PRs em fila e adotou a estratégia de paralelizar o envio de PRs de documentoscopia enquanto testa a parte de biometria. Apesar do tamanho dos PRs, Luiz Morais destaca que o processo está sendo realizado com maior rapidez após a implementação do plugin de IA ([00:08:39](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.rorseaengo5a)).
  - **Atualização de Status: Gustavo Akira Uekita**: Gustavo Akira Uekita confirma que realizou as correções solicitadas no spike inicial e aguarda uma segunda revisão. O foco atual é adicionar metadados de provedores no evento de documentoscopia (Trust), uma alteração classificada como subversão (1.1) que não impacta consumidores. Após a aprovação dos PRs atuais, Gustavo Akira Uekita pretende discutir a inclusão desses metadados na análise de decisão ([00:12:42](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.ny9rmaihz11l)).
  - **Atualização de Status: Thiago Lobo Da Silva**: Thiago Lobo Da Silva informa que abriu o PR para a tarefa de limite de cota da Único e aguarda a revisão da equipe. Thiago Lobo Da Silva também iniciou a atualização da coleção de documentos e planeja priorizar a revisão dos spikes de Gustavo Akira Uekita e dos PRs de Luiz Morais durante o período da manhã ([00:15:37](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.pt99mf14mcb)).
  - **Registros de Decisão de Arquitetura (ADRs)**: Luiz Morais recomenda que a equipe não siga um determinado ADR que está demorando para ser aprovado. Em vez disso, a orientação é seguir as diretrizes de estrutura de projetos Kotlin, evitando refatorações neste momento e focando em desenvolvimentos novos, com planos para realizar um spike no futuro para tratar de questões arquiteturais ([00:15:37](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.pt99mf14mcb)).
  - **Padrões de Documentação e Integração com IA**: A equipe discute a padronização de documentação utilizando arquivos Markdown (MD) em conjunto com o Confluence. Gustavo Akira Uekita e Luiz Morais concordam que os arquivos MD facilitam a revisão e permitem que a IA consuma o contexto com maior eficiência de tokens, operando de forma similar a uma arquitetura de Geração Aumentada por Recuperação (RAG). A decisão conjunta é criar os spikes inicialmente em Markdown e, posteriormente, migrar para o Confluence para fins de documentação formal ([00:18:15](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.vdnf4l4d1t25)).
  - **Próximos Passos e Priorização**: Henrique Luiz Sousa orienta que o foco dos spikes deve ser a documentação técnica da solução, em vez de um detalhamento exaustivo de histórias. O grupo concorda em priorizar a finalização das revisões dos spikes ainda hoje para permitir o início do desenvolvimento. Gustavo Akira Uekita ficará responsável por criar o plano de ação após a aprovação dos spikes. A equipe decide focar no spike de componentes, deixando o spike de políticas para a próxima semana ([00:21:44](https://docs.google.com/document/d/1JwQk8nPahBy3eIq_0Aq0g4pFflQWe_ghCco0WlWoNC4/edit?ouid=108913238464406425154#heading=h.mn7i795kbpv2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BZaJo8LSLjtGTYYXEGYpDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Bom dia, Viqueira.  
**Gustavo Akira Uekita:** Dia dois.  
**Luiz Morais:** Tranquilo,  
**Gustavo Akira Uekita:** Tranquilo.  
**Luiz Morais:** eu não sei o que aqu lá quando fala o teu nome, eu lembro de um filme que tinha Aquiles.  
**Gustavo Akira Uekita:** Ah, sim. Muito bom.  
**Luiz Morais:** Aí tinha um cara do rei que chamava assim Aquiles para chamar ele. Aí toda vez que teu nome eu lembro dessa cena.  
**Gustavo Akira Uekita:** Justo.  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Eu fiz duas modificações que você pediu lá no no  
**Luiz Morais:** vi, já vou dar uma uma olhada aqui.  
**Gustavo Akira Uekita:** Spike.  
**Luiz Morais:** Tava acompanhando o Claudinho porque o bispo tá muito rápido. Depois que eu instalei essa cloud mem, ele fica mais rápido ainda, porque ele já entra na sessão já sabendo de um monte de coisa.  
**Gustavo Akira Uekita:** Ele já ele já entra assim como se fosse como se ele soubesse de contexto já  
**Luiz Morais:** E é cara,  
**Gustavo Akira Uekita:** inteiro.  
**Luiz Morais:** você é doida. É basicamente uma interação para fazer uma tesque aqui. Mas óbvio, tem que ter a preparação.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** E eu criei um arquivo local com contexto do projeto todo spike,  
   
 

### 00:03:30

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** a lista de tesque, o que é o escopo, a dependência, eh as referências técnicas todas. Aí depois as referências agrupad por cada categoria relacionando com a tesca. Ou seja, é um engenharia de contexto bem legal, fica bem chutinho um arquivo aí tem umas 200 linhas só. E aí eu peço para ele ler, assim que eu abro a sessão, peço para ele ler, aí mandoo para tesc e aí ele acaba a tesque rapidinho, gasto mais tempo revisando do que eles fazendo.  
**Gustavo Akira Uekita:** Bom dia,  
**Luiz Morais:** Bom dia. Bom dia.  
**Gustavo Akira Uekita:** normal fazer hoje em dia, o que mais toma tempo da gente é fazer planejamento e go de review.  
**Luiz Morais:** Eh, quando o contexto ele não acha suficiente, ele faz o Briston daquelas super powers automaticamente. Aí ele faz umas perguntinhas, mas antes ele fazia umas 10 perguntas,  
**Gustavo Akira Uekita:** Se  
**Luiz Morais:** agora ele faz duas, três, cara. Impressionante. O que é que vai acontecer com a aprende muito rápido,  
**Gustavo Akira Uekita:** é isso.  
**Luiz Morais:** cara?  
**Gustavo Akira Uekita:** É verdade. A gente só a gente só tem que ir verificando se tá tudo certinho mesmo, né?  
   
 

### 00:04:45

   
**Gustavo Akira Uekita:** às vezes, às vezes, pode, pode inferir algo que talvez seja muito over por enquanto.  
**Luiz Morais:** É demais.  
**Gustavo Akira Uekita:** É o único problema da Às vezes ela acha, às vezes ela acha que nós temos mãos infinitas daqui a pouquinho.  
**Luiz Morais:** Aí quando tudo tá documentado, ela é muito precisa, mas minha voz tá dentro da panela de ouvir. Mas quando eh, por exemplo, a questão dos débitos técnicos que a gente tinha aceitado deixar porque é dinheiro e tudo, ela fica acusando que ela não sabe disso, né?  
**Gustavo Akira Uekita:** Ah, sim. Mas sempre vai ser assim, né? Tipo, é, tem ter um débito técnico deixado por outra squad, porque sei lá,  
**Luiz Morais:** Isso. Agora, quando nós aplicarmos o spec Divelping,  
**Gustavo Akira Uekita:** 2020  
**Luiz Morais:** essas decisões, esses tradeoffice vão ficar documentados dentro das specs, né? E aí vai facilitar para ela,  
**Gustavo Akira Uekita:** para ela não  
**Luiz Morais:** ela pode criar uma lista de débito técnicos aceito.  
**Gustavo Akira Uekita:** fugir.  
**Luiz Morais:** Pronto. Aí esse problema ela já não faz mais.  
**Gustavo Akira Uekita:** É para ela não tentar  
**Luiz Morais:** Meu Deus, até faz medo,  
   
 

### 00:06:03

   
**Gustavo Akira Uekita:** colocar,  
**Luiz Morais:** né? O tanto que ela aprende,  
**Gustavo Akira Uekita:** senão ela vai tentar refatorar tr a partir de clean architature.  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** Daqui a pouquinho a gente vai ver tras uma hora a gente vai ter que migrar.  
**Luiz Morais:** Agora tem uns robôs aí,  
**Gustavo Akira Uekita:** O  
**Luiz Morais:** meu, que passa aí, deixa um monte de coisa só pra gente ler aí. introduzindo trabalho desnecessário, né?  
**Gustavo Akira Uekita:** o daurel por deixa 1 milhão de comentários no seu PR  
**Luiz Morais:** Eu não queria falar,  
**Gustavo Akira Uekita:** hoje.  
**Luiz Morais:** mas tem uns clone que precisa  
**Gustavo Akira Uekita:** Eu eu eu falo não,  
**Luiz Morais:** ajustes  
**Gustavo Akira Uekita:** os clones da Auré é maravilhoso, eles fazem um monte de coisa, mas tipo, caramba, tem alguns clone que eu falo assim, Jesus  
**Luiz Morais:** e faz muita coisa pra gente ler lá e ter que olhar e dizer:  
**Gustavo Akira Uekita:** não  
**Luiz Morais:** "Não é porque a gente já tinha visto isso, é um débito que não vamos fazer".  
**Gustavo Akira Uekita:** é um débito antigo.  
**Luiz Morais:** Mas refinando isso daí,  
**Gustavo Akira Uekita:** Eu tô quase ficar mais fica muito  
   
 

### 00:06:51

   
**Luiz Morais:** cara, fica top. Eu perguntei a ele,  
**Gustavo Akira Uekita:** bom.  
**Luiz Morais:** ele disse que tem uma rotina que fica cada 30 minutos,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** vai lá, busca PRs abertos e vai lá, chama o agente de review e posta os comentários e responde sozinho. Ele nem entra. A gente pensa que ele tá de olho,  
**Gustavo Akira Uekita:** Caraca,  
**Luiz Morais:** mas ele nem entra.  
**Gustavo Akira Uekita:** interessante. Interessante.  
**Luiz Morais:** Eu pensei que isso também,  
**Gustavo Akira Uekita:** Legal.  
**Luiz Morais:** só que eu disse, rapaz, eu vou ter cuidado porque senão daqui a pouco eu vou vou sujar o TR de todo mundo aí,  
**Gustavo Akira Uekita:** Vai  
**Luiz Morais:** então tem que refinar o agente direitinho. Mas funcionando. Isso aí é interessante. Acho que dá para começar com algo menos agressivo assim, colocar o agente para fazer só comentários e eh só críticos,  
**Gustavo Akira Uekita:** ser críticos.  
**Luiz Morais:** né? Só críticos.  
**Gustavo Akira Uekita:** É o que eu faço hoje em  
**Luiz Morais:** O problema é os baixos, o problema é os não críticos. os críticos,  
**Gustavo Akira Uekita:** dia.  
   
 

### 00:07:37

   
**Luiz Morais:** ele tá acertando todos praticamente. Agora, os não críticos é muito eh trabalho pra gente ler,  
**Gustavo Akira Uekita:** Muito e é que tipo,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** teve um PR que ele que ele comentou do seu que eu olhei assim, falei o nossa senhora, eu não conseguia ler o perro, eu tive que ficar fechando os comentários para eu conseguir ler.  
**Henrique Luiz Sousa:** Ne.  
**Luiz Morais:** Foi muitos comentários que rodou duas vezes ali.  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Para quem para quem chegou agora, pessoal, nós estamos conversando sobre os clones do Aurélio. Eh, ele tem uma rotina que aquele lá fica buscando abertos, vai lá e chamar a gente e revisa sozinho. Isso é muito massa. Os críticos, principalmente pontos críticos, ele é muito preciso. Agora a gente estava comentando também que a questão do baixo é de qualidade ainda tá gerando  
**Gustavo Akira Uekita:** H  
**Luiz Morais:** muito e faz muita gente ler ali, gastar um tempão quando não precisa fazer nada, mas ajustando isso aí fica massa.  
**Henrique Luiz Sousa:** Acho que é bom ir sinalizando para ele esses pontos,  
**Luiz Morais:** Dando feedback.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** Isso eu já dei feedback,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** já deixei feedback para ele lá.  
   
 

### 00:08:39

   
**Henrique Luiz Sousa:** Ah, boa.  
**Luiz Morais:** Eu tô até usando um plugin que ele criou.  
**Henrique Luiz Sousa:** Ja.  
**Luiz Morais:** Quem quiser baixar lá lá pelo pelo próprio cloud desktop, indo em customizações, aí aí tem a opção plugins da empresa e aí  
**Henrique Luiz Sousa:** Ja.  
**Luiz Morais:** aparece.  
**Gustavo Akira Uekita:** é o de decisões técnicas, arquitetura, não lembro qual era o nome direito.  
**Luiz Morais:** É, tem ar, arguma coisa, não sei o que architect. Alguém tava puxando aí porque apareceu um botão  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** aqui. Vamos para começou por a pro  
**Gustavo Akira Uekita:** Bora.  
**Henrique Luiz Sousa:** Bora.  
**Luiz Morais:** Thaago começar da dire da esquerda agora da  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** esquerda direita agora. Eu, mano, sério, eu perdi as contas de quantas tes que eu fiz ontem. Eu vou notar aqui porque eu passei umas duas agora perto da dele. Eu terminei as testes que tinha de biometria e fiz uns 75% das testes de migração de documentoscopia. De biometria só falta documentação, essas coisas que não é de código e aquela tela de sucesso que é nova. Eu posso lá paradooscopia. Eh, precisa ler todas, Henrique, para deixar registrado na transcrição aqui, ó.  
   
 

### 00:10:08

   
**Henrique Luiz Sousa:** Não,  
**Luiz Morais:** Não, né?  
**Henrique Luiz Sousa:** não.  
**Luiz Morais:** Pronto. Eh, eu mandei três para Don,  
**Henrique Luiz Sousa:** No.  
**Luiz Morais:** duas depois da Tele de ontem e uma hoje pela manhã. Eh, aí fez ess 75%, como eu falei, de documentoscopia. Estou com 14 PRs na fila, é porque já passou um, hoje não era 15. E o que, qual a diferença, né? A de documentoscópia tá indo muito mais rápido do que biometria, assim, quase 2x. Depois que eu instalei o o plugin do Cloud Memo, parece que ele tá aprendendo assim um nível surpreendente. Quando entra na sessão, ele já tende muito rápido. Aquele Briston, que às vezes ele pedia cinco, de cinco a oito a média de perguntas. Agora, às vezes ele faz uma, duas perguntas, no máximo três, e na maioria das tescas ele não pergunta nada, como se ele já soubesse. Eu também criei um arquivo de contexto do projeto, tava falando aqui que tem a lista de tes dependências. Gastei muito tempinho para fazer isso, mas foi rápido, na meia hora. a lista de tes dependências,  
   
 

### 00:11:16

   
**Henrique Luiz Sousa:** que  
**Luiz Morais:** todas as documentações relacionadas, todas as referências técnicas, eh as documentações relacionadas por categoria e entre outras coisas de engenharia de contexto e ajuda também ele a entender mais rápido. E é isso, tô aproximadamente 75% do widget de documentoscopia. Por que eu não parti para validação de biometria? Porque eu pensei, a latência do review tá alta, então acho que eu vou terminar. de mandar os PRs na pila de documentoscopia. Enquanto fico despachando os PR de documentoscopia, eu vou fazendo teste de biometria e assim eu paralelizo e tem um resultado melhor. Eh, mas em resumo é isso. Finalizada a migração do código biometria, 75% de documentoscopia e tals.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** 14 PRs aí tô despachando, despachei um agora, quer dizer, fiz o M de um agora, o pessoal já revisaram hoje. Opa. E já tem outro que o pessoal tá fazendo review aqui. Eh, os PRs não tão pequenos, apesar de ter a a eu já lembrar a palavra, apesar de ser de docum do do mini do BFF, já ter aprendido a aumentar mais CPO, mas ainda tem per aqui 30 arquivos, 20 arquivos.  
   
 

### 00:12:42

   
**Luiz Morais:** Então eu achei melhor seguir do que ficar replanejando tudo, que é algo que gasta muito tempo. E aí nessa estratégia de ir testando biometria enquanto despacho aos pés de documentoscopia, acredito que funciona bem. Então toda a minha parte foi isso, pessoal, sem impedimento, só isso mesmo. Eh, fiz também a revisão do Spike do Akira, revisei PR do Revisei alguns PR também. Fiz a revisão do spike do Akira. Eh, vou fazer a segunda revisão do segundo spike agora.  
**Gustavo Akira Uekita:** Boa. Ontem eu fiz a parte de adicionar o adicionar as coisas que o Luiz colocou de comentário no meu pé, no meu spike, né? Eu já fiz as correções que ele fez que ele falou para eu fazer. Eu tô esperando segundo fazer o segundo segunda revisão do  
**Thiago Lobo Da Silva:** Ah.  
**Gustavo Akira Uekita:** Spike, certo? E junto com Spike da política também já coloquei para os meninos darem uma revisada. Hã,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** em relação a padrão de spike, eu não sei mais se a gente vai continuar indo confluence ou se a gente vai manter em MDS. Aí vai do que a gente decidir como  
   
 

### 00:14:08

   
**Luiz Morais:** gostei que tu fez ali.  
**Gustavo Akira Uekita:** padrão.  
**Luiz Morais:** Acho que vale no po dele a gente discutir também para adotar e fica legal para ficar.  
**Gustavo Akira Uekita:** Sei. Eh, em relação à parte dos spikes, é isso. Tô, já peguei a tarefa de events, ou seja, trusth, adicionar aos metadados provedores no no na parte de document manager autenticity, ou seja, a gente colocar todos os metadados de dos provedores no evento de documentoscopia. Ã, já tô acabando ela, já, já testei stagem, só tô esperando agora o PR de event para eu abrir o PR de Trust. E quando esses dois Ps passarem, a gente já vai ter os metadatados dos provedores no evento. Isso não quebra nenhum dos nossos consumidores, por isso que ele é um uma subversão, né? Ele é 1.1. Então os e os consumidores não vão ter nenhum problema. E depois eu vou conversar com Decisioning para adicionar esses metadatados lá dentro da análise. Fiz fiz vários reviews ontem, principalmente dos P do Luiz e do Thaago. E é isso.  
**Thiago Lobo Da Silva:** Beleza, bom dia, pessoal.  
   
 

### 00:15:37

   
**Thiago Lobo Da Silva:** Eh, em code review, tá? A última tarefa, né, do rate Ladmint da quota da Único. Eu abri o PR ontem, tô esperando aí o o review do pessoal. Eh, sem impedimentos também. Acho que ontem na 4.1 teve bastante comentários. a gente conseguiu fazer um fluxo bem legal. E aí eu já aproveitei também e peguei ali a outra tarefa que é de atualizar a collection do de documents e que tá em development ali, como eu atualizei recentemente, a de trust. Vou fazer uma resum documents, mas eu vou reservar hoje de manhã para revisar os spikes do Akira. Ontem eu não tive tanto tempo para isso, vou priorizar isso hoje de manhã, assim como os PRS do Luiz também, sem impedimentos no  
**Luiz Morais:** falar em PR,  
**Thiago Lobo Da Silva:** geral.  
**Luiz Morais:** esse ADR aqui tá relacionado, ele não foi mergeado ainda não, pessoal. demora semanas ou meses para ter um ADR. Eh,  
**Thiago Lobo Da Silva:** Aham.  
**Luiz Morais:** aí tu não é bom seguir ainda o essa essa essa esse método aqui,  
**Thiago Lobo Da Silva:** Tá  
**Luiz Morais:** mas tem outro ADR que ele tá seguindo que tem que seguir que é o  
   
 

### 00:17:01

   
**Thiago Lobo Da Silva:** bom.  
**Luiz Morais:** de estrutura de projetos eh Cotle, mas com cuidado de não fazer refatoração, só coisas novas aí também, viu? É bom só dar uma lida lá para ver tem algum feedof, mas também não refaturar agora porque eu acho que a gente vai precisar fazer um spike no  
**Thiago Lobo Da Silva:** Boa.  
**Luiz Morais:** futuro. Valeu. Aquela aquele PR de ontem foi bem grande,  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** né? Se não tinha mais de 20 arquivos aquele teu, demorou mais porque era, além de ser grande, ele era o mais crítico, né? Mas acho que esses outros agora ficou mais rápido tanto para revisar.  
**Thiago Lobo Da Silva:** Uhum. Show.  
**Luiz Morais:** Fechou a da, né? Eh, essa questão que o Akira colocou, pessoal, deixa eu ver aqui. Eu acho legal que eu tinha lá no pós dele. Vocês estão vendo aí, ó? Antes o arqueiro fez o MD, a se postar lá e se de postar lá no confluência.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Isso já é first, porque a gente pode aqui, ó, já pedir pro para ir ajudar a revisar, já acelera bastante.  
   
 

### 00:18:15

   
**Luiz Morais:** Eu concluío também, mas eu me dei mais. E aqui bem interessante que ficou enxuto e ficou com algumas técnicas de context engineering. A invés de colocar coisas, tem muitos muitas referências, muitos, vamos lá, referências para arquivos, eh, de documentações aqui também. Eh, ficou bem chuto e bem completo. Eu achei muito interessante. Eh, dá para documentar aqui no concluso porque senão a gente a gente perde, né, ficar trabalhando com MDS. Acho que dá para colocar jeitar aqui,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** se vocês concordarem no concluência, eh, mantendo os links também. E aí você tendo algum outro MD auxiliar, querida, como eu fiz,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** eh, a migração teve um plano de imitação e lá dentro do próprio spike eu coloquei lá o plano de imigração no MD, mas coloquei só arrastei porque ele fica com linkzinho bem chute. Se a pessoa clicar, abre e vê o MD. Então, tanto deixa o Spike com a documentação mais formal,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** mais estruturada e limpa, quanto também o MD. E se vocês eh olharem, eu coloquei o MD também dentro da do spike, eh, porque aí AI first, o o a IA vai olhar o spike, ela vai pegar SMD, ela vai entender o contexto mais rápido, gastando pouco tokens.  
   
 

### 00:19:38

   
**Luiz Morais:** Eh, acreditem, esses 14 PR que eu fez de ontem para cá, não estouri o limite de tokens, né? Então, funciona muito bem essas técnicas. Esse contex engenheiro, além de ficar muito mais rápido para ele entender e usando a memória persistida, fica melhor ainda, porque ele aprende, ele guarda a memorinha, instuta. Esse cloud, ele funciona igual um hag. Ele só não é um hag porque hag é um padrão arquitetural, mas a mecânica é a mesma. O hag é uma retríva de base de conhecimento. Ele faz a mesma coisa. Ele tem um banco vetorial onde ele vai lá e persiste as coisas, faz todas as estratégias de chanta, indexação, eh, aquelas coisas todas que faz a mesma coisa que faz no hag, a diferença conceitual porque ele persiste memória da sessão. Um hag persiste conhecimento que vai confrontar, né, fazer o agravement, triving agravement. Então,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** a diferença é só conceitual de arquitetura mesmo, mas a mecânica é a mesma. E ele já faz tudo automaticamente. Você rota dois comandos e ele já instala o banco vetorial, já cria toda essa mecânica aí. Muito  
**Gustavo Akira Uekita:** Boa.  
   
 

### 00:20:38

   
**Luiz Morais:** bacana.  
**Gustavo Akira Uekita:** Muito bom. Era essa questão mesmo, por exemplo, da gente fazer os MDS primeiro, porque fica mais fácil de revisão, sendo bem sincero, porque senão é vai ter vai ter que conectar na no concluence, né, pelo MCP, vai ter que fazer as coisas, então eh gera um pouco mais de gasto de token de qualquer forma, né? Os MDS eu achei mais fácil de revisar também. Eu já faço a própria criação pela IA e já faço as revisões pela IA também. Então fica mais fácil que a IA criticar os eventos, ela consegue montar de uma forma com que ela entenda,  
**Luiz Morais:** Daqui aí ama,  
**Gustavo Akira Uekita:** então fica mais fácil.  
**Luiz Morais:** ó, daqui, ó.  
**Gustavo Akira Uekita:** E então o que vocês acham desse padrão pra gente?  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Se a gente fazer os spikes primeiros em MD pra gente fazer esse smartd, se a gente fazer as revisões, depois a gente passa por confluência só por questões de documentação.  
**Luiz Morais:** achei perfeito.  
**Thiago Lobo Da Silva:** Eu gosto.  
**Luiz Morais:** Acho que tem muita técnica,  
**Henrique Luiz Sousa:** Eu acho  
**Luiz Morais:** muita boa prática aqui.  
**Henrique Luiz Sousa:** que vale vale a pena a gente testar esse esse modelo.  
   
 

### 00:21:44

   
**Henrique Luiz Sousa:** E eu queria sugerir também pra gente nos spikes não se preocupar tanto com a aquela parte de de quebra em histórias e e tudo que a gente faz. É mais a documentação técnica da solução mesmo, né? e a gente pensar eh eh explicar o que a gente tá fazendo na linha que a gente já faz mesmo, mas deixando a as tarefas mais para pro MD e e pro  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** Perfeito.  
**Henrique Luiz Sousa:** gira.  
**Gustavo Akira Uekita:** Eh, em cima desse spike, quando a gente terminar de revisar, eu vou montar o plano de ação. Então, basicamente, esse spike é realmente só para entender mais, dá uma sugestão de como vai quebrar.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Mas quando tudo tiver certinho, todo mundo tiver de acordo com o Spike, eu vou montar o plano de ação em si e já vamos já vamos discutir em cima dele  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** também que  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** aí  
**Henrique Luiz Sousa:** Minha minha sugestão é já a gente focar para para fechar essa revisão hoje, tá? Eh, Luiz e Thaago,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** eh, pega o o background aí enquanto o Cláudio tá tá trabalhando.  
   
 

### 00:22:48

   
**Henrique Luiz Sousa:** Vai focando nisso. Vamos tentar fechar o quanto antes para pra gente dar andamento nesse desenvolvimento.  
**Luiz Morais:** Vidar dele  
**Henrique Luiz Sousa:** Boa. E aí, se vocês tiverem algum algum ponto, surgiro até abrir uma salinha. eh entre vocês. Vamos, se eu conseguir entrar também eu entro, mas vamos tentar discutir ao máximo ali a solução e já na segunda já começar o desenvolvimento dela.  
**Gustavo Akira Uekita:** Ah, a política também que spike da política também,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** senão a gente pode focar no componentes e a gente deixar política para  
**Henrique Luiz Sousa:** a gente é a gente pode focar no decomponente e a política puxar na e  
**Gustavo Akira Uekita:** depois.  
**Henrique Luiz Sousa:** e ir avançando com ela na próxima semana, tá? Eh, bom,  
**Luiz Morais:** O sea,  
**Gustavo Akira Uekita:** Era só para uma questão de foco mesmo,  
**Henrique Luiz Sousa:** beleza.  
**Gustavo Akira Uekita:** porque eu mandei pros meninos dois MDS, né? Então se capaz, senão o Luiz podia, sei lá, pegar o segundo spike, já que ele revisou o primeiro.  
**Henrique Luiz Sousa:** Uhum. Tá. Não, vamos fechar isso, vamos começar a construção das telas e aí na na segunda a gente começa,  
**Gustavo Akira Uekita:** Что?  
**Henrique Luiz Sousa:** na segunda ou terça a gente começa ah em background ali e fechando a a das políticas também. Beleza, fechou. Valeu pessoal, bom dia para todos.  
**Gustavo Akira Uekita:** Pessoal, bom dia para todos também.  
**Erika Miwa Takahama:** Valeu,  
**Henrique Luiz Sousa:** Boa sexta.  
**Erika Miwa Takahama:** gente.  
   
 

### A transcrição foi encerrada após 00:24:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
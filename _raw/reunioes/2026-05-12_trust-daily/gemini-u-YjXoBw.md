# ð Observações  

 mai. 12, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTNUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?usp=drive_web&tab=t.5mmu6mbft1zl) 

  
  

### Resumo

Revisão de estratégia de migração técnica e validação de riscos operacionais para o trimestre Q2.  
  
**Riscos da replicação técnica**  
A replicação direta do código apresentava riscos de quebra de compatibilidade e exigia ajustes complexos. Equipe identificou incompatibilidades entre bibliotecas e padrões de linting no pipeline.  
  
**Análise de impactos operacionais**  
A implementação demandaria testes extensivos e readequação de código, comprometendo os prazos do Q2. Equipe priorizou a viabilidade técnica e a segurança do cronograma atual.  
  
**Decisão estratégica adotada**  
A equipe decidiu seguir a abordagem alternativa de apontar para o BFF de Trust e adiar a migração completa. Essa decisão mitiga riscos de entrega e bloqueios de build.

  
  

### Próximas etapas

  - \[Luiz Morais\] Preparar Comunicação: Listar bloqueios técnicos (libs, lint, build) e risco de não entrega de componentes (renda, endereço). Propor seguir abordagem do BFF CJ Tools apontando para o BFF Trust e marcar Aurélio e Mateus.

  
  

### Detalhes

  - **\*\*Discussão da Orientação de Aurélio e os Riscos de \*Break Changes\*\*\***: Luiz Morais informou que Henrique estava propenso a seguir a orientação de Aurélio para replicar o código, que seria um "Ctrl+C, Ctrl+V", mas o time identificou \*break changes\*, incluindo a mudança de \*Fastify\* para \*Craft\* e diferenças de versão, o que exigiria mudanças no código. Luiz Morais buscou a ajuda de Gustavo Akira Uekita para mapear os possíveis impactos, com o objetivo de apresentar a Henrique e decidir se era melhor seguir a recomendação de Aurélio ou manter o plano original de adiar a mudança do BFF ([00:00:00](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.10oubvt49ul8)) ([00:02:23](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.nwnz1a34kxys)). A principal preocupação era realizar um movimento não calculado, especialmente porque a equipe não havia avaliado o novo BFF completamente ([00:03:39](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.mtcfzgkclgdz)).
  - **Análise dos Impactos de Tempo e Testes**: Gustavo Akira Uekita apontou que implementar as mudanças do BFF demandaria mais tempo, mesmo se fosse um "Ctrl+C, Ctrl+V", pois exigiria a alteração dos testes, provavelmente devido a um estilo de teste diferente, e o aumento do tempo para testes de integração ([00:02:23](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.nwnz1a34kxys)). Ambos concordaram que seguir a sugestão de Aurélio sem um cálculo completo representava um risco de cair em uma "fria", pois o prazo para o Q2 já estava apertado ([00:03:39](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.mtcfzgkclgdz)). Eles também reconheceram que Aurélio, embora competente em visão macro, tinha menos contato com o \*Trust\* e, portanto, menos visão dos pormenores técnicos ([00:04:47](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.n69hsxq0xx2m)).
  - **Estratégia para Comunicar os Riscos a Henrique**: Luiz Morais planejou mostrar os \*break changes\* a Henrique e enfatizar o alto risco de um movimento não calculado, buscando uma forma muito educada de apresentar a situação ([00:04:47](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.n69hsxq0xx2m)). O principal argumento da equipe para não seguir o plano de Aurélio era o prazo apertado para o Q2, e que qualquer mudança não planejada exigiria uma reanálise, demandando mais tempo ([00:05:49](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.di8k62v9tfln)). Eles concluíram que convencer Henrique, e consequentemente Aurélio, era a abordagem mais segura e preferível a tomar um risco de tempo não calculado, visto que não tinham contexto suficiente sobre o repositório ([00:06:54](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.e2qemas73w76)).
  - **Identificação de Bloqueios de Build e Padrões de Código**: Luiz Morais verificou que havia um bloqueio de \*build\* devido a padrões de código diferentes, especificamente porque o \*linter\* fazia parte do \*pipeline\* e não permitia a quebra dos padrões. Essa descoberta reforçou o argumento contra a replicação direta do código, pois a equipe teria que realizar refatorações significativas nas funções e lidar com diferenças de bibliotecas ([00:10:24](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.2qkdo2t2ta4d)). Eles constataram que Aurélio recomendou a mudança sem conhecimento desse bloqueio ([00:15:19](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.y0pxgn2cm54k)).
  - **Proposta Final de Abordagem e Argumentos Chave**: Após a discussão, Henrique Luiz Sousa concordou com Luiz Morais e Gustavo Akira Uekita em seguir a abordagem alternativa, que envolvia fazer o BFF apontar para o BFF de \*Trust\* e adiar a migração completa, conforme sugerido por Mateus Alcovo, considerado a pessoa com mais conhecimento sobre o repositório ([00:25:34](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.77rwkjpp3lam)). Henrique Luiz Sousa sugeriu que a mensagem para Aurélio deveria listar os bloqueios (libs e bloqueio do \*lint\*), a proposta de seguir a abordagem alternativa, e destacar o risco de não entregar os componentes de renda e endereço ([00:26:27](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.fcnnh0ac8dr4)). A abordagem alternativa foi considerada mais rápida e segura por adiar a lida com padrões e bloqueios ([00:25:34](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.77rwkjpp3lam)) ([00:28:45](https://docs.google.com/document/d/1GmoxzAP41NzxunkV2Q0N-ksi8zOLxePJXisu-YjXoBw/edit?ouid=108913238464406425154#heading=h.1gvvair8y2rj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=116WHmUXpNXoXi5acnMcDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 12 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Opa,  
**Gustavo Akira Uekita:** Opa,  
**Luiz Morais:** Kira.  
**Gustavo Akira Uekita:** falou isso. Opa, agora tô te  
**Luiz Morais:** Pronto,  
**Gustavo Akira Uekita:** vendo.  
**Luiz Morais:** cara. Eh, tu me ajudar a pensar aqui,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** compartilhar.  
**Gustavo Akira Uekita:** Beleza. Bora ver.  
**Luiz Morais:** Ó, o seguinte.  
**Gustavo Akira Uekita:** Eu marquei o pessoal, né? Falei assim, marquei o pessoal aí.  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** Fitar.  
**Luiz Morais:** Eh, depois da cal, eh, troquei um papo com o Henrique aqui e ele, cara,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** tá querendo que a gente siga a orientação do Aurélio aqui. Replicar pelo que o Aurélio tá falando, é que basicamente o contrtrol C,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** conttrl V. Só que, mano, eu tô verificando algumas coisas aqui. Eu tenho alguns break changes.  
**Gustavo Akira Uekita:** Como é? Como era? esperado,  
**Luiz Morais:** É como é esperado, como eu falei para ele,  
**Gustavo Akira Uekita:** né?  
   
 

### 00:01:11

   
**Luiz Morais:** ela até perguntou assim, tipo, a qual a diferença? Quanto tempo muda? Nossa, é praticamente um spike.  
**Gustavo Akira Uekita:** Não, realmente é outro spike, porque por exemplo, vamos ver, a gente vai ter que mudar de festy para craft, que já é uma grande mudança. Ã, ZOD,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** não sei se usa ZOD no DFF, não tive tempo de ver, mas se não usar é outra coisa que a gente vai ter que mudar. Por causa que os validadores de Zoide eles são bem específicos e estão a nossas regras de negócio, sendo bem sincero no BFF, principalmente. Ã, vamos ver outros pontos muito ruins dessas mudanças que pode ter  
**Luiz Morais:** Tem mudanças aqui que pode exigir mudança de código. Por exemplo, o Festf tá diferente, versão diferente, ó.  
**Gustavo Akira Uekita:** também.  
**Luiz Morais:** Então a gente pode alterar que até acóo. Eh, mas assim, mas terminando de trazer o contexto lá na Di, eh, eu tinha falado, conversado sobre tentar mostrar lá onde para convencer eles a seguir com planejado e deixar a mudança do  
**Gustavo Akira Uekita:** BFF para depois.  
**Luiz Morais:** depois. O Henrique lendo aqui, o Henrique tá muito propensar.  
   
 

### 00:02:23

   
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Não, vamos só confirmar com Auréel aqui que a gente vai seguir a alteração dele e tudo.  
**Gustavo Akira Uekita:** Tá.  
**Luiz Morais:** E aí, mano? Eu queira devido tempo assim para não gastar muito tempo, poder me ajudar aqui a mapear possíveis impactos pra gentear primeiro  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** para Henrique e a gente combinar se dá pra gente tentar seguir aqui com a recomendação do Aurélio ou  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** se vai ser melhor a gente tentar propor mesmo que mantenha o plano. M.  
**Gustavo Akira Uekita:** Eh, eh, vamos pelos pontos, eh, vamos pelos pontos positivos e negativos. Eh, o primeiro ponto negativo da de a gente adicionar as mudanças do BFF seria a questão de que a gente ia demandar mais tempo, porque mesmo que for rápido, tá? Mesmo que a gente fosse um contrtrol C, conttrol V, a gente teria que mudar os testes, provavelmente, por causa que ã o o estilo de testes provavelmente difere do nosso. A gente teria tempo para testes também. a gente ter que aumentar o tempo de testes por causa que uma coisa é chamar a gente chamar o BFF que já existe, tá tudo bem, né? Outra coisa que a gente chamar outro BFF que ainda a gente teria que fazer a integração.  
   
 

### 00:03:39

   
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Eh, os testes de integração teriam mais pontos a serem vistos. Temos outras questões também que nos relação a isso, é que sendo bem sincero, eu nem vi o BFF  
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** ainda.  
**Luiz Morais:** O que mais me preocupa é isso, é a gente fechar em algo que a gente não calculou 100%, entendeu?  
**Gustavo Akira Uekita:** Sim. E é e  
**Luiz Morais:** Acho que só para tentar seguir o Aurélio a gente pode acabar caindo uma fria de tipo fazer algo, movimento não  
**Gustavo Akira Uekita:** não. Sim.  
**Luiz Morais:** calculado.  
**Gustavo Akira Uekita:** Eu eu eu não recomendo a gente fazer nenhum tipo de movimento não calculado, porque a gente já tá com um prazo apertadíssimo para Q2. Eh,  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** a gente, sendo bem sincero que é do é um vai ser bem  
**Luiz Morais:** porque também o que Aurélio coloca aqui,  
**Gustavo Akira Uekita:** complicadinho.  
**Luiz Morais:** mano. entendeu que era um control C, control V.  
**Gustavo Akira Uekita:** Não, não, não. Calma lá também. e replicar.  
**Luiz Morais:** Verdade que Aurélio teve menos contato com esse mundo do que eu e você.  
   
 

### 00:04:47

   
**Gustavo Akira Uekita:** eu já falei, o Auré, ele tem a visão macro, ele é muito bom em visão macro, ele tem todas as questões dele lá, extremamente competente. A a única questão é que ele teve menos contato com o Trust do que todo mundo. Tipo, o Aurélio, na verdade eu nem sei se ele tocou em trust, porque desde que eu tô aqui, eu nunca vi ele muito próximo da gente.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Às vezes ele veio, mas você sabe, tipo, fazer decisão macro. Nunca vi ele fazer decisão tão micro assim,  
**Luiz Morais:** O que eu tô é bem isso. O que eu tô pensando em fazer é o seguinte, mostrar para Henrique os break change,  
**Gustavo Akira Uekita:** não.  
**Luiz Morais:** falar para ele que é o risco de a gente fazer um movimento não calculado é muito alto e para achar uma forma muito educada de falar.  
**Gustavo Akira Uekita:** Falar que não não cara,  
**Luiz Morais:** Não tô entendendo isso  
**Gustavo Akira Uekita:** o que que o que que dá para fazer?  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** Ã, a gente pode verificar somente o BFF por desincar de consciência, né? A gente pode assim, não, olha Auré, a gente tem esses pontos aqui,  
   
 

### 00:05:49

   
**Luiz Morais:** Aham.  
**Gustavo Akira Uekita:** não seria? Eh,  
**Luiz Morais:** quis colocar isso aqui.  
**Gustavo Akira Uekita:** e a gente já eh que a gente tá com prazo  
**Luiz Morais:** Talvez ele concorde aí de seguir,  
**Gustavo Akira Uekita:** apertado, só e pior que estamos mesmo  
**Luiz Morais:** mas eu propus pro propus pro acha que não vai virar pessoal,  
**Gustavo Akira Uekita:** comitadíssimo.  
**Luiz Morais:** não vai  
**Gustavo Akira Uekita:** É, é, é o,  
**Luiz Morais:** acertar.  
**Gustavo Akira Uekita:** o, o grande, o grande, a grande questão para mim é que, tipo assim, o nosso maior argumento, o nosso argumento mais forte é que a gente tá com prazo apertado, Q2, Q2, tem mais de um mês aí. E tipo, ainda tem mais dois meses, né? Mas ã, a grande questão é, a gente determinou um prazo a partir de uma análise. Se eles quiserem outra coisa, a gente vai ter que fazer uma reanálise, certo? a gente vai ter que fazer mais uma análise, a gente vai ter demandar mais tempo e e assim não são análises fáceis, nós não temos tanto contexto sobre o repositório. Por exemplo, a gente teria que parar um templo do Alcova.  
   
 

### 00:06:54

   
**Luiz Morais:** conta a  
**Gustavo Akira Uekita:** Eh, piorou. Eu não sei nem quem chamar mais.  
**Luiz Morais:** diferença.  
**Gustavo Akira Uekita:** Eh, eh, realmente eu não sei quem chamar mais também não. Taqueda, será o cara que tava fazendo esses s St Journeys?  
**Luiz Morais:** É, basicamente ele fez e deixou pro pessoal testando aí.  
**Gustavo Akira Uekita:** Então, a grande questão para mim é, ã, eu posso até fazer uma análise aqui do meu lado, porque, tipo, eu tô fazendo a o negócio da UAI, mas a maioria do Claudinho tá  
**Luiz Morais:** táando comigo, né, que é melhor,  
**Gustavo Akira Uekita:** fazendo muito  
**Luiz Morais:** primeira é melhor convencer o Henrique é convencer o Aurélio do que fazer um um  
**Gustavo Akira Uekita:** mais do que e é muito mais fácil a gente convencer um Henrique,  
**Luiz Morais:** movimento não calculado aqui, né?  
**Gustavo Akira Uekita:** convencer a do que a gente falar falar assim, eh, vamos tomar, vamos tomar a o risco de fazer o movimento que a gente não faz a menor ideia do tempo, porque sejamos sinceros, né, mesmo a gente com experiência, né, mesmo com a gente sabendo como funciona,  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** ã, a gente não consegue dar certeza sobre tempo nesses casos, porque a gente não sabe nem como funciona o repositório.  
   
 

### 00:07:59

   
**Gustavo Akira Uekita:** Sendo bem sincero, eu nem toquei no repositório direito em PF, eu tô mais concentrado na parte a etc. Então eu não faço a menor ideia de como funciona. E em relação à parte de tomar medidas que não são calculadas, isso impacta muito o prazo. E assim, querendo ou não, a gente já tá com um prazo muito al muito apertado e muito alto, entre aspas. Então, é bom a gente dar umas uma certa fala, falar com o Henrique,  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** falar sobre os pontos. eh, expor todos nossos expor todas essas, eh, nuancias, né, de risco entre entre a entre a medida que o Aurélio quer que nós tomemos e o e o que a gente realmente tá fazendo no momento. E segundo, nada impede da gente chegar lá no final da migração e fal aqui a gente vai fazer essa migração do BFF e a gente faz as duas migrações do BFF. Eh, tecnicamente não faz nenhum sentido. Eu eu tipo, ah, tem que migrar agora, não tem nenhum tipo de ganho muito forte se vai se manter a mesma coisa, só para se manter num padrão, entre muitas aspas.  
**Luiz Morais:** Eu  
   
 

### 00:09:23

   
**Gustavo Akira Uekita:** Eh, acho que é muito preciosismo para para no meu ver, né? Eu acho um pouco de preciosismo demais por uma questão que tá muito apertada,  
**Luiz Morais:** acho a gente só fazer isso só para seguir a hora.  
**Gustavo Akira Uekita:** né, cara?  
**Luiz Morais:** A gente pode fizer mal. Eu vou chamar se você até ficar aí a gente ajudar a  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** convencer de que a forma mais educada do  
**Gustavo Akira Uekita:** Não, obviamente, né? Vamos ser Vamos ser cautelosas. Eh, eh, é assim, né? Vamos ser cautelosos.  
**Luiz Morais:** Eh, olha,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** o Maurélio pediu isso porque não tá vendo isso.  
**Gustavo Akira Uekita:** que eh o o o Auré o Aurélio tem a visão macro, a gente tá nos pormenores. Eh, o Aurélio tem outros times,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** ele cuida de muita coisa, a gente tá responsável só por C, então a gente tem que pensar no que é melhor pra gente.  
**Luiz Morais:** é, deixa eu chamar ele. Vai, pode ficar mais um pouco aí só no banheiro aqui rapidinho que tá  
   
 

### 00:10:24

   
**Gustavo Akira Uekita:** Ah, tranquillo.  
**Luiz Morais:** Opa, querida, voltei. Eu só ver essa última aqui. Questão de bloqueio de build, viu?  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** Tem uma skill que ela lá na skill fala assim, não pode fazer esses padrões diferentes aqui, mas pesquisar para ver se tem coloquei em  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** builda,  
**Gustavo Akira Uekita:** só só se o Aurélio deixar a gente quebrar todos os padrões que existem dentro do do BF do projeto aí.  
**Luiz Morais:** ele já deixou o Na verdade vai quebrar todos os padrões.  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** O problema é mais o break change de diferenças aqui, ó, de de libs, né? Pode ser que a gente tenha que refaturar muitas  
**Gustavo Akira Uekita:** As coisas, né?  
**Luiz Morais:** funções  
**Gustavo Akira Uekita:** A gente a gente teria que ver, tipo, por exemplo, tem tem diferenças bem significantes, né? principalmente na questão do do  
**Luiz Morais:** aí. Ah, ele tem aqui,  
**Gustavo Akira Uekita:** Z.  
**Luiz Morais:** ó. Ó, vai ter bloqueio de build com pro padrão diferente. Ach, não está na lista permitida de CF. Ah, tem sim umas coisas de build, ó.  
   
 

### 00:15:19

   
**Luiz Morais:** E tem umas tagzinhas aqui, ó, que você seguir os padrões, ele bloqueia o build. Deixa eu ver.  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** Target não alto problema alto ausentes. Pera aí. Bloqueio de build por padrão. Pá, configurado erro.  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Residentar.  
**Gustavo Akira Uekita:** aí a gente vai ter que fazer ref.  
**Luiz Morais:** É, ó, minha link faz parte do pipeline,  
**Gustavo Akira Uekita:** Então,  
**Luiz Morais:** né? Pronto, perfeito. Não tem como quebrar o patrão. Ele recomendou, ele não sabe disso. Vamos chamar Henrique. Vou chamar o Henrique aqui.  
**Gustavo Akira Uekita:** chamaqu sacanagem.  
**Luiz Morais:** O homem recomendou, mas não pode.  
**Gustavo Akira Uekita:** Você bloquear a build  
**Luiz Morais:** Tá bloqueando build.  
**Gustavo Akira Uekita:** já. Uma coisa é tipo assim, ah, quebramos todo o padrão e funciona. Aí beleza, a gente só copia e cola tudo ali. A gente faz as mudanças de biblioteca depois. Mas beleza, de build, senão a gente vai ter que fazer muito ref  
   
 

### 00:16:28

   
**Luiz Morais:** Confirmei Liga para break tá escrito break.  
**Gustavo Akira Uekita:** Break change. É break. Ah, não é break e a c é  
**Luiz Morais:** R C  
**Gustavo Akira Uekita:** break. É,  
**Luiz Morais:** breakes  
**Gustavo Akira Uekita:** é com e ali no antes do é B R E  
**Luiz Morais:** changes assim, né?  
**Gustavo Akira Uekita:** A C. Tem um ali no meio, mas tudo bem. Seria assim.  
**Luiz Morais:** Break change. Está certo. Breaking break.  
**Gustavo Akira Uekita:** Por aí que se quebrar,  
**Luiz Morais:** Break BR  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** James  
**Gustavo Akira Uekita:** Seria de quebrar coisas, né? Então é  
**Luiz Morais:** mudanças quebrantes.  
**Gustavo Akira Uekita:** break.  
**Luiz Morais:** É, vamos lá então. É isso, cara. Ó, o build. Eu sabia que tinha lá na documentação. O build bloqueia. Bloqueia. only deep only 10  
**Gustavo Akira Uekita:** Daily contracts.  
**Luiz Morais:** de copas.  
**Gustavo Akira Uekita:** A gente pode também esperar a nossa planina. Tem as duas também que o Henrique tem reunião até às mei-dia que ele tinha da de components, a daily de contracts, o almoço dele, mano.  
   
 

### 00:20:13

   
**Luiz Morais:** almoço agora que ele queira. Espremer o almoço. É, agora ele só tá liberado no pleno, então no almoço esprem um pouco. Então vamos, né? Vou preparar aqui os a  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** defesa  
**Gustavo Akira Uekita:** já já prepara a defesa de doutorado, já vai defend defesa da tese.  
**Luiz Morais:** PC. É, tem que pensar se conseguiu o Aurélio. Se eu consegui o Aurélio depois de Parece que o Mateus recomendou, né?  
**Gustavo Akira Uekita:** É, se o Mateus Alcovo, que é o cara que fez,  
**Luiz Morais:** Vocês  
**Gustavo Akira Uekita:** praticamente fez o repositório, tá falando que não é tão não.  
**Luiz Morais:** acham que não rola seguir com a sugestão do Aurélio? Eh, chamamos querendo não pois devido ele estáu a tua tela macro. Eh, tem muitos break changes que ele está vendo, está vendo Mateus o Mateus Alcoba Melhor não fazer isso não vai acho que tá boa,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** é isso daí.  
**Luiz Morais:** As coisas não,  
**Gustavo Akira Uekita:** Tá bom.  
**Luiz Morais:** não tem.  
   
 

### 00:22:00

   
**Luiz Morais:** Acho que não, pô. Achamos que não porque ainda está em visão má break que ele não está vendo colocar além desta que a liv de build  
**Gustavo Akira Uekita:** Ou  
**Luiz Morais:** tem também as diferenças deles. Qui é barril, mano. Você é doido. Entrar no problema sério, mais sério do mundo. Isso aqui ia dar é doido,  
**Gustavo Akira Uekita:** Nossa Senhora  
**Luiz Morais:** mano. A gente entrar lá depois, tá bom, vamos fazer assim. A gente fechava num prazo que a gente tinha feito para outro spike e chegava lá dava o triplo prazo. Aí quanto será que ia ser demitido?  
**Gustavo Akira Uekita:** É oss forças  
**Luiz Morais:** Boa. Nesse caso, vale listar os pontos e propor na tradagem.  
**Gustavo Akira Uekita:** a Deus. Eles estão falando tanto.  
**Luiz Morais:** Isso aí deve só seguir o líder com senão depois aí pode  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** ferrar o líder também, senão depois a gente se ferra, né?  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Pronto. Valeu. Aqu me ajudou bastante a pensar aqui nos argumentos aqui.  
**Gustavo Akira Uekita:** c\*\*\*\*\*\*,  
   
 

### 00:23:31

   
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** cara.  
**Luiz Morais:** Você é doido. Esse tipo de coisa  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** aqui  
**Gustavo Akira Uekita:** esse tipo de coisa aqui é pisar em ovos, sabe? Você tem que tomar muito cuidado que  
**Luiz Morais:** paraar aqui porque é aquela coisa,  
**Gustavo Akira Uekita:** senão  
**Luiz Morais:** até o certo pode ficar errado, né?  
**Gustavo Akira Uekita:** Ah, não.  
**Luiz Morais:** Seí  
**Gustavo Akira Uekita:** O certo, errado, o certo, errado é modo de dizer. Depende de como você fala,  
**Luiz Morais:** eh tem alguns certos e errados que são absolutos fazer o  
**Gustavo Akira Uekita:** mas  
**Luiz Morais:** eh porque assim é algo que impacta, por exemplo, algo que gera consequência para todo mundo, não pode serizado,  
**Gustavo Akira Uekita:** não assim e nesses pontos que geram  
**Luiz Morais:** mas Eh,  
**Gustavo Akira Uekita:** consequência só pra gente. A gente tem que tomar muito cuidado porque senão Aurélio fala: "Ah, mas vocês são time,  
**Luiz Morais:** e o pior nem é o certo e o errado. A gente seguir o certo,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** errado, relativizar. Muitas vezes o pior é trocar o certo, o errado por al informações incompletas e depois  
   
 

### 00:24:31

   
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** que há o certo viatona aí clarear, né?  
**Gustavo Akira Uekita:** A gente leva a culpa.  
**Luiz Morais:** Aí fica mais claro que foi escolhida a opção errada,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** o ruim. Então,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** realmente, nesse ponto, tem que ter cuidado e delicadeza, tanto para não seguir por emoção,  
**Gustavo Akira Uekita:** são e nem por e nem quebrar coisas já estabelecidas.  
**Luiz Morais:** se também tem muita assertividade na comunicação, porque senão você pode fazer o certo de jeito errado.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Senão fica muito complicado.  
**Henrique Luiz Sousa:** E aí, jovens,  
**Gustavo Akira Uekita:** Opa, Henrique, tudo bem?  
**Henrique Luiz Sousa:** tudo  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** bem?  
**Luiz Morais:** em resumo, os pontos são esses que eu já passei lá, break de bloqueio de links e bibliotecas  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** que vai,  
**Gustavo Akira Uekita:** Tex  
**Luiz Morais:** eh, seria um movimento não calculado se a gente fizer um contrtrol C, conttrol V,  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** porque muita diferença de biblioteca, olha, é muito, é maior, tem versões marg, é, muitas leads.  
   
 

### 00:25:34

   
**Luiz Morais:** o que pode causonar muita refatoração,  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** muitos métodos que não funcionam. Eh, a gente, o ideal seria um spike para isso.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Se a gente fechasse um spike, estaríamos fazendo movimento não calculado muito arriscado, já com muitas eminências de problemas,  
**Henrique Luiz Sousa:** Tá  
**Luiz Morais:** viu?  
**Henrique Luiz Sousa:** bom.  
**Luiz Morais:** Aí vamos aqui eh resumir isso daqui para colocar lá na trgue.  
**Henrique Luiz Sousa:** Aham.  
**Luiz Morais:** Nós estamos concordando, se você concordar aqui também, e a gente tentar convencer a seguir nessa abordagem que o Mateus Alcovo, inclusive recomendou. Mateus Alcovo é quem mais se conhece lá, inclusive o cara que mais fez a eh,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** realmente a abordagem mais segura e mais rápida. Mais rápida por quê? a gente não vai ter que lidar com padrões por a gente adiando.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** A gente não vai também fazer padrões.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** A gente só tá adiando padrão, né?  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** e um bloqueante. Então,  
**Henrique Luiz Sousa:** Uhum.  
   
 

### 00:26:27

   
**Luiz Morais:** e a gente vai  
**Henrique Luiz Sousa:** Concordo com vocês. E eu vou vou trazer uma sugestão. Coloque na mensagem o risco é não entregar  
**Luiz Morais:** resumir  
**Henrique Luiz Sousa:** a os componentes de renda e de endereço, tá? Eh, a nossa proposta então é seguir essa segunda, essa abordagem, a segunda lá, né, que é o BFF de CJ Tools, apontando pro pro BFF de Trust,  
**Gustavo Akira Uekita:** para nós.  
**Henrique Luiz Sousa:** né? Então,  
**Luiz Morais:** isso.  
**Henrique Luiz Sousa:** tá. Então, eh, eh, organiza assim, ó,  
**Luiz Morais:** Угу.  
**Henrique Luiz Sousa:** lista os bloqueios, já marca Aurélio, eh essa abordagem traz, tem esses bloqueios aqui, a questão das libs, tal, tu, tal, esses pontos. A nossa proposta eh vai ser seguir essa essa abordagem de de fazer o BFF apontando pro BFF de trust e a gente deixa o  
**Luiz Morais:** Presidente,  
**Henrique Luiz Sousa:** o um débito técnico aberto para tratar. Eh, eh, essa eh, e aí pode colocar no fim, risco, eh, eh, alterações diferentes no BFF agora vão impactar na entrega do componente de renda e de endereço. Então,  
**Luiz Morais:** boa.  
**Gustavo Akira Uekita:** Sì.  
   
 

### 00:27:42

   
**Luiz Morais:** E você ac três riscos aí,  
**Henrique Luiz Sousa:** e  
**Luiz Morais:** o impacto na renda residência e o os break changes de Lips e o  
**Henrique Luiz Sousa:** hum  
**Luiz Morais:** bloqueio aqui do lint. Eu acho que esses três argumentos ficam vincente,  
**Henrique Luiz Sousa:** eh esses esses dois pontos eles  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** são o os bloqueios que fazem com que a gente  
**Gustavo Akira Uekita:** É, botei técnico.  
**Henrique Luiz Sousa:** opte por outra abordagem, né? porque eles vão fazer aumentar o tempo de desenvolvimento.  
**Luiz Morais:** Sim.  
**Henrique Luiz Sousa:** O risco desse caminho, dessa decisão, é não entregar os componentes.  
**Luiz Morais:** impacta na renda, no componente renda  
**Henrique Luiz Sousa:** É exatamente. Então a a gente vai começar a conversa e falar: "Olha, Aurélio,  
**Gustavo Akira Uekita:** Yes.  
**Luiz Morais:** res.  
**Henrique Luiz Sousa:** o ESIS que você recomendou não é eh vai gerar impacto, vai gerar mais tempo de desenvolvimento, porque a gente tem que atualizar as bibliotecas, fazer, né, fazer, é, os links, links também, né,  
**Gustavo Akira Uekita:** É bado a parte de  
**Henrique Luiz Sousa:** os ajustes dos links." É, então a gente a gente tem esses esse esse esse e esse ponto que vai aumentar o  
**Gustavo Akira Uekita:** lintas,  
   
 

### 00:28:45

   
**Henrique Luiz Sousa:** tempo. Qual é o risco dessa desse caminho? Não entregar os componentes em que três. É,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** entendeu?  
**Gustavo Akira Uekita:** Faz faz muito sentido que o impacto é maior,  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** Perfeito.  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** O ris o risco desse impacto é bem  
**Henrique Luiz Sousa:** É. Uhum. Aí,  
**Luiz Morais:** Boa sorte.  
**Henrique Luiz Sousa:** eh, aí marca o Mateus também.  
**Gustavo Akira Uekita:** relevante.  
**Henrique Luiz Sousa:** Fala, ó, nossa proposta segue na sugestão do Mateus aqui do que é fazer o BFF aqui, apontar pro outro, tal, tal, tal. E vamos ver o que ele fala. Na pior das hipóteses, a gente chama ele para um papo, mas eh tá tá bastante arriscado.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** E aí agora tô totalmente de acordo da gente seguir essa  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** Perfeito.  
**Henrique Luiz Sousa:** abordagem.  
**Luiz Morais:** Eu acho que ele vai concordar porque essa abordagem realmente é mais rápida e é mais segura.  
**Henrique Luiz Sousa:** É, ele vai concordar porque tem risco de não entregar o os componentes, tá?  
   
 

### 00:29:42

   
**Henrique Luiz Sousa:** senão ele iria com certeza querer que fizesse da da forma que ele que ele orientou. Boa. Mas beleza,  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** vamos seguir esse caminho. Sim, gente. Valeu. Vou vou precisar sair aqui.  
**Luiz Morais:** Obrigadão.  
**Henrique Luiz Sousa:** Valeu. Tchau. Tá.  
**Luiz Morais:** Tchau. Tchau. Pronto. Valeu aquira. Vou botar essa mensagem aí pra gente já essa página,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** né? Graças a Deus. Tô mais alivado. Primeiro o  
**Gustavo Akira Uekita:** Cara, mas assim, coloca mensagem lá,  
**Luiz Morais:** segundo.  
**Gustavo Akira Uekita:** a gente a gente conversa com o seer recusar de novamente alegando outros pontos, a gente pode, como o Henrique falou, a gente marca com ele paraa conversão, porque é um risco muito grande,  
**Luiz Morais:** Eu acho ele é muito racional.  
**Gustavo Akira Uekita:** cara. Eu acho que ele não vai falar nada,  
**Luiz Morais:** Isso aí a decisão  
**Gustavo Akira Uekita:** não. Aedo 100% racional. e ele e o Eduardo Costa, eles sabem dos riscos e sabem dos impactos que teria no por exemplo no entregar da  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** residência. É um impacto bem grande. Então, cara, eu acho que a abordagem tá certíssima e bora que bora.  
**Luiz Morais:** Bora lá. Obrigadão aqui.  
**Gustavo Akira Uekita:** Valeu,  
**Luiz Morais:** Tem mais.  
**Gustavo Akira Uekita:** Luí, até,  
**Luiz Morais:** Valeu.  
**Gustavo Akira Uekita:** até mais tarde.  
**Luiz Morais:** Tá. Yeah.  
   
 

### A transcrição foi encerrada após 00:31:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
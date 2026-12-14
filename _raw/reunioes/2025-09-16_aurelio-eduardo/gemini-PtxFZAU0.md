# ð Anotações  

 16 de set. de 2025

## Aurelio / Eduardo

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://www.google.com/calendar/event?eid=Zml2OGIxNWxjcDNiNDNmNG8xYjYya2w2MzJfMjAyNTA5MTZUMTQwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.4c0a3btza4y5) 

  

### Resumo

Eduardo Maçan descreveu sua frustração com a interface do Mac, especialmente em relação à maximização de janelas, enquanto Aurelio Saraiva forneceu uma solução para esse problema. Eles também discutiram aspectos pessoais e planos futuros, incluindo a organização de dados e a necessidade de um corte temporal para a migração de dados.

Em relação à gestão de dados e refatoração de código, Eduardo Maçan e Aurelio Saraiva discutiram a duplicação de dados, o levantamento de tabelas e estratégias para identificar e remover "dead code", como o uso de monitoramento via Datadog. Eduardo Maçan propôs a criação de duas equipes para otimizar o fluxo de trabalho e evitar a paralisação.

Os participantes também discutiram a necessidade de otimizações e centralização de processos, como a unificação de equipes de validação de documentos, e os próximos passos para a implementação do plano, incluindo a revisão do MDO e a extinção do Camunda. Por fim, Aurelio Saraiva e Eduardo Maçan expressaram dúvidas sobre a estratégia "Vior", temendo que seja um "overdo" que não resolva o problema centralizado.

### Detalhes

  - **Problemas com a Interface do Mac** Eduardo Maçan descreveu sua frustração com a interface do Mac, especialmente em relação à maximização de janelas, que cria múltiplos espaços virtuais e causa confusão ao alternar entre eles ([00:00:00](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.9refyngskrn5)). Aurelio Saraiva esclareceu que clicar na bolinha verde maximiza para tela cheia (full screen), criando um novo espaço virtual, enquanto o correto para maximizar uma janela na mesma tela é dar dois cliques na borda superior da janela ([00:04:34](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.cu37a75rzu2l)). Eduardo expressou gratidão por essa dica, que resolveu uma fonte de frustração diária ([00:05:35](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.q2ytz8umwps8)).
  - **Vida Pessoal e Planos Futuros** Aurelio Saraiva mencionou que seus dias têm sido cansativos, mas que a creche de sua filha está começando a aliviar a rotina ([00:06:46](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.8yamkcxxum69)). Eduardo Maçan compartilhou seu desejo de planejar a chegada de um filho, diferentemente de sua primeira experiência, e expressou empolgação com a ideia de comprar e reformar um apartamento antigo em São Paulo, próximo à região da Paulista, que seria mais espaçoso para uma criança ([00:07:59](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.algec4yayne)).
  - **Análise de Documentos e Cronogramas** Aurelio Saraiva leu o documento e planeja fazer pequenos ajustes, especialmente na parte de cronogramas, pois algumas tarefas parecem duplicadas, como a migração de componentes de documento que já tornam o "core" um proxy. Eduardo Maçan levantou dúvidas sobre o modelo de dados do "core", que não possui um modelo único para leads, resultando em duplicação e cópias incrementais, o que dificulta a implementação de APIs ([00:10:21](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.454fx4b4ymho)). Aurelio explicou que essa duplicação não é um histórico, mas sim o resultado de replicações de dados devido a migrações incompletas e falta de planejamento, não servindo para auditoria ([00:11:31](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.zhdwqvgiswlc)).
  - **Gestão de Dados e Corte Temporal** Eduardo Maçan perguntou sobre a existência de "snapshots" no sistema, usados para análises de crédito, que Aurelio Saraiva confirmou serem dados duplicados, salvos em formato JSON ([00:12:26](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.869es757g5me)). Aurelio também enfatizou a necessidade de definir uma data de corte para os dados retroativos a serem levados para os componentes de plataforma, sugerindo talvez um ano, pois o serviço tem quase 10 anos de dados ([00:13:28](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.dhx88ky3jmvw)). Eduardo sugeriu manter um histórico do "core" para recuperação em necessidades específicas ([00:14:44](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.e2yh5w9lug5d)).
  - **Levantamento de Tabelas e Monitoramento de Código** Eduardo Maçan mencionou que o Edu fez um levantamento das tabelas do "core" no Confluence, mas Aurelio Saraiva apontou que todas as tabelas do "core" já são replicadas para o Redshift, tornando o levantamento desnecessário, embora o uso dessas tabelas não seja conhecido ([00:14:44](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.e2yh5w9lug5d)). Eduardo perguntou sobre a possibilidade de instrumentar o "core" para identificar "dead code" (código não utilizado) automaticamente ([00:15:45](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.vc6kv5cgx9fo)). Aurelio expressou incerteza devido à natureza dinâmica do Ruby, que dificulta o mapeamento explícito de chamadas de métodos, e planeja consultar a comunidade sobre ferramentas de contagem de execuções ([00:17:23](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.c0gbe220kfwx)).
  - **Estratégias para Refatoração de Código** Aurelio Saraiva compartilhou sua estratégia para código dinâmico, que consiste em mapear rotas e monitorar seu uso via Datadog para identificar e remover código não utilizado, como fez no Dexter ([00:19:45](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.fbema0gf4nfu)). Eduardo Maçan concordou com a abordagem, comparando-a à introspecção de métodos em Java com New Relic, e sugeriu que o Datadog, por ter evoluído, pode ser uma boa ferramenta para isso ([00:21:00](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.2wp9kdnnc1of)).
  - **Estrutura de Equipes e Otimização do Fluxo de Trabalho** Eduardo Maçan propôs a criação de duas equipes: uma para construir o proxy do "core" e outra para orquestração, com três a quatro pessoas em cada uma ([00:22:03](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.jfy962eaivx)). Ele explicou que o time de orquestração facilitaria a vida dos times de "customer facing" ao evitar que precisem alternar entre experiência e manipulação do "core", otimizando o fluxo de trabalho e evitando a sensação de paralisação. Eduardo visualiza uma linha de valor contínua do cliente final até a infraestrutura interna, com o time de "foundation" (novo nome para "core") conectando a estrutura de BU e a plataforma ([00:23:23](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.l55pd59aw94l)). Ele sugeriu que, no futuro, esse time poderia se tornar um time de plataforma, mas evitou essa terminologia para não sensibilizar áreas de produto e negócio ([00:24:56](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.b6condfcnsii)).
  - **Otimizações e Centralização de Processos** Aurelio Saraiva e Eduardo Maçan discutiram a dificuldade de ter esteiras de originação diferentes consumindo da mesma base sem uma organização melhorada e APIs internas ([00:26:14](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.knmgtbnyrygq)). Aurelio exemplificou otimizações perdidas, como a duplicação de equipes de validação de documentos e análise de crédito, que poderiam ser centralizadas independentemente do produto, evitando a duplicação de pessoas e processos ([00:27:23](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.wi9w9f7b3lnx)). Eles concordaram que, embora não seja a otimização principal no momento, a modularização e centralização são caminhos futuros para a inteligência e o plug-in de ferramentas ([00:28:11](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.grljp4dczk86)).
  - **Próximos Passos e Implementação do Plano** Eduardo Maçan mencionou que a visão do plano inclui a revisão do MDO e a extinção do Camunda com uma solução de carterização. Aurelio Saraiva concordou, afirmando que a carterização resolverá boa parte das estruturas duplicadas e que precisa avançar com as Provas de Conceito (POCs) ([00:28:11](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.grljp4dczk86)). Eduardo planeja organizar as informações e, à tarde, refinar o plano com Mauryk e outras pessoas, para apresentá-lo novamente ao Sérgio e começar a mover as peças. Eles pretendem iniciar a equipe em duas semanas, buscando aproveitar o "vento favorável" vindo do Sérgio e da Eno ([00:29:51](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.j9n8lluhz34g)).
  - **Dúvidas sobre a Estratégia "Vior"** Aurelio Saraiva expressou dúvidas sobre a estratégia "Vior", temendo que seja um "overdo" que ficará pela metade, e não conseguiu convencer a equipe a pensar em uma solução diferente ([00:31:08](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.ykbrzycjzpcc)). Eduardo Maçan compartilhou suas próprias dúvidas, citando o exemplo da OLX, que tentou separar o "blocket" (um banco de dados centralizado) por equipes responsáveis por partes da jornada, resultando em idas e vindas no processo e na criação de outro "monstro", sem resolver o problema centralizado ([00:32:04](https://docs.google.com/document/d/196VoruYyg-Al0GtSa6A5jq9hVWeiasM9J6DPtxFZAU0/edit?ouid=108913238464406425154#heading=h.cqrb9lrbucta)).

### Próximas etapas sugeridas

  - Aurelio Saraiva fará alguns pequenos ajustes no documento e as POCs da solução de carterização.
  - Aurelio Saraiva verificará com a comunidade se alguém conhece alguma forma de monitorar execuções de código em Ruby, já que a linguagem é dinâmica.
  - Eduardo Maçan organizará as informações semiestruturadas em uma estrutura lógica e chamará Mauk e outras pessoas para refiná-la, antes de apresentar ao Sérgio para iniciar as ações.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-qPuWfB-Uos5XdHoA6KLDxIXOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 16 de set. de 2025

## Aurelio / Eduardo - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Mas  
**Eduardo Maçan:** E aí, Arel? Beleza. Tava mandando umas mensagens aqui, tinha deixado a o em outra em outra tela aí até encontrar nos 500 ambientes que o Mac abre. Só assim, anos usando e só agora que comecei a me a a ficar com raiva e prestar atenção qual que é a lógica da interface dele. Se você coloca um browser, por exemplo, se você maximiza, ele abre um outro espaço virtual. E aí assim, esse espaço virtual, ele ele pode ser se você tem duas telas, na tela A ou na tela B. Só que quando você troca de espaço virtual, ele só troca em uma das telas ou troca nas  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** duas. Eu não, eu acho que era em uma. O Linux ele ele mantém uma coerência, tipo, você tem duas telas e vai para outro espaço virtual, você vai as duas telas pro novo espaço virtual.  
**Aurelio Saraiva:** Ага.  
**Eduardo Maçan:** O Mac não, ele vai uma só. Então, se você maximizou vários browers ou várias coisas, eh, ele cria vários e depois você tem que ficar alternando o de cima. E se você tem em cima e embaixo, vai no monitor A e no monitor B, mais de um ambiente virtual, você tem que ficar no final da Aham.  
   
 

### 00:04:34

   
**Aurelio Saraiva:** Ah, mas você tá, mas mas assim, não sei, você tá eh é que assim, tem dois recursos no no MEC, tá? Uma coisa é maximizar, né? E você ocupa a tela inteira. Outra coisa é usar o recurso de fus queen. Aí o Fus Queen ele cria espaço virtual. O ponto, talvez, se você tiver usando a versão full screen, aí vai gerar essas confusões todas aí, né?  
**Eduardo Maçan:** Será? Porque assim, a única coisa que eu faço é clicar na bolinha no na janela e aí maximiza.  
**Aurelio Saraiva:** A bolinha verde, se você clicar na bolinha verde, é fuspin.  
**Eduardo Maçan:** Ah, é?  
**Aurelio Saraiva:** Sim. Não é maximizar.  
**Eduardo Maçan:** É porque as outras duas bolinhas são basicamente minimizar e fechar.  
**Aurelio Saraiva:** Minimizar, minimizar, fechar. Aí quando você quer eh eh maximizar, você dá dois cliques, sabe? na bordinha, na parte de cima, ele maximiza na tela, né?  
**Eduardo Maçan:** Today I learned P acabou de  
**Aurelio Saraiva:** É, tem umas tem umas pegadinhas ali. Eu não sei por que tem aquele ali, cara.  
   
 

### 00:05:35

   
**Aurelio Saraiva:** Você, eu coloco, eu eu uso esse ali quando eu quero eh pontualmente uma tela, né, para fazer por fim, né? Mas não para usar ela maximizada, né?  
**Eduardo Maçan:** sabe aquelas coisas que te incomodam, mas você nunca para para parar para olhar como funciona de verdade? você acabou de de me abrir uma de de eliminar frustrações aqui.  
**Aurelio Saraiva:** resolveu o problema aí.  
**Eduardo Maçan:** E o que eu fazia eh para me encontrar no meio dessa bagunça era ir até o a busca do browser, porque geralmente é o browser é o que tem mais coisa aberta, né? E sei lá, aí o Chrome faz o favor de deixar eh em destaque o que tem as últimas atualizações, né? Se tem uma chamada em andamento, etc, etc.  
**Aurelio Saraiva:** Ага.  
**Eduardo Maçan:** E aí clicando ali na próprio flechinha para baixo do canto direito do do no da barrinha do Chrome, aí você me encontrava e ia. Aí ele mudava as telas todas e ia para onde eu queria.  
**Aurelio Saraiva:** Entendi. É, eu acho que você jogou tudo como full screen aí. Aí aí vira uma zona aí o o desktop do Mac. Ah,  
   
 

### 00:06:46

   
**Eduardo Maçan:** Pois é, eu vivia nessa zona agora. organizar um pouco a vida aqui. E aí, tudo bem? Como é que foi esses dias?  
**Aurelio Saraiva:** os dias foram cansativos aí, mas eh voltando para trabalhar, dá para dar uma aliviada agora aí, principalmente agora com guerreria da minha filha, né, a creche, né?  
**Eduardo Maçan:** Hum. É que legal.  
**Aurelio Saraiva:** É, já tá começando a ir, tá indo 3 horas por dia, aí semana que vem vai 4 horas, né? E a partir de outubro fica lá até às 5 da tarde, né?  
**Eduardo Maçan:** Essa é uma experiência que eu quero que eu quero ter, mas eu ainda tô meio distante dela, apesar da tô tentando encontrar o caminho aqui de convencimento com a com a esposa, porque eu tive o meu assim, sem planejar, né? Foi no meio da faculdade e tudo mais. E eu queria ter essa experiência de tá assim e aí foi uma correria para conseguir make, né? E aí eu, pô, agora eu tô com a minha vida mais equilibrada. Eu eu queria ter planejar, ter toda aquela experiência, né? desde ano.  
   
 

### 00:07:59

   
**Eduardo Maçan:** Aí agora tem que achar o ponto ali de acordo com a com a esposa. Uma coisa que eu decidi, eh, e eu comecei a me empolgar aqui recentemente, foi com a possibilidade de comprar um apartamento mais, eh, mais perto ali da da vida de São Paulo ali, mas ali na região ali da Paulista, da linha amarela ali, eu tava dando uma olhada, achei uns apartamentos que eu conseguiria comprar com uma metragem boa, bem antigos, sabe? tipo para comprar e reformar, fazer uma coisa, aquelas plantas antigas feitas com chão de taco ainda.  
**Aurelio Saraiva:** Uhum. Nossa, esses ch tacos são raras, né? Tem mai bom reformar isso aí, fica maior bonito.  
**Eduardo Maçan:** Pois é. E aí eu falei assim, pois eu comecei a a vislumbrar ali, de repente ir para lá, fica mais perto do do trabalho, né? Mais dos trabalhos, né? Independente de se acredita de outro lugar. Tudo que eu fiz na minha vida foi da Paulista até a Vila Olímpia e a Morumbi. Ali foi naquele quadrado, né? Então assim, morando longe disso aqui há 20 anos. Aí eu comecei a me empolgar um pouquinho com isso também.  
   
 

### 00:09:14

   
**Eduardo Maçan:** Vamos ver se de repente já engata uma dessas de fazer reformar, fazer uma casa espaçosa, porque essa daqui seguramente não comportaria uma uma criança. Quem sabe aí as coisas se encaminham.  
**Aurelio Saraiva:** Ah, que bom, né? É mor pegar um centro é bom centro de de São Paulo, né?  
**Eduardo Maçan:** Mas vamos lá, vamos, vamos falar de crianças. Oi. É.  
**Aurelio Saraiva:** Não, ma bom aí assim reformar, comprar um apartamento, reformar ele. Divertido. Eu gosto, eu gosto. M.  
**Eduardo Maçan:** Ah, eu eu não sei. Eu eu eu sou meio avessos a grandes mudanças, sabe assim? Então, mas eu tô me sentindo bem empolgado para para abraçar uma dessas. Mas vamos vamos falar de outros filhos aqui. Vamos falar do nosso filho digital que a gente quer criar. Você você chegou a dar uma olhadinha no no nos pontos que a que eu fui anotando lá naquela sessão de riscos e etc da nas sessões ali. Aquilo tudo foi meio que é quatro mãos com o Edu.  
**Aurelio Saraiva:** Uhum. Não, eu eu li o documento aqui, tá?  
   
 

### 00:10:21

   
**Aurelio Saraiva:** Eh, acho que para mim tá OK assim. Eu vou fazer alguns pequenos ajustes aqui só, né? Mas tá, tá OK. Aí só a parte de cronogramas ali que eu deixei mais eh coisas, né? Porque eu acho que a gente tem algumas coisas ali que são tão duplicadas, né?  
**Eduardo Maçan:** M. Ah, sim.  
**Aurelio Saraiva:** Eh, duplicada porque uma faz parte do escopo de uma, né? Como, por exemplo, fazer o core prox componente de plataforma, né? A partir do momento que eu tô migrando um componente de document, né? Eu já tô tornando o o cor eh eh proxy, né, para aquilo ali, né?  
**Eduardo Maçan:** Aí a minha dúvida só, a gente tava discutindo com o Edu ali, eu ele tava me dando alguns insightes sobre os internos ali do do core, né, que por exemplo, a gente não tem um modelo único para para  
**Aurelio Saraiva:** อ  
**Eduardo Maçan:** um lead, por exemplo, a gente tem ali um modelo que é meio que da do estágio que o lead tá. Então se ele passa de uma fase para outra, meio que ele leva uma cópia e tem um ele ele ele tem meio que um espírito de incremental ali, né, que ele ele vai mantendo todo histórico.  
   
 

### 00:11:31

   
**Eduardo Maçan:** E daí eu comecei a a pensar, pô, por isso que é tão difícil colocar uma API em cima desse desse negócio, né?  
**Aurelio Saraiva:** É mais mais ou menos, tá? Não é que ele vai mantendo histórico, tá? Isso aí é eh são informações que são duplicadas, né? Eh, são duplicadas porque alguém falou assim: "Ah, vamos criar uma nova uma nova tabela, uma nova escritura aqui para fazer uma migração para um negócio melhor". Aí, beleza. Aí vai lá e eh faz o processo, replica de um lugar pro outro, né? e ficou pela metade. Aí vem um outro time. Beleza. Ah, vamos criar uma terceira aqui porque essa vai ser a a a melhor forma.  
**Eduardo Maçan:** Aqui vaiificar tudo.  
**Aurelio Saraiva:** E aí a gente vai duplicando. Parece que é uma estrutura de histórico, tá? Mas não é uma estrutura de de histórico, tá? Eh, não é uma estrutura histórica, é apenas uma replicação de dados, né? Porque é dado o fluxo do processo, mas não foi pensado para para isso, né?  
   
 

### 00:12:26

   
**Aurelio Saraiva:** foi pensado porque eh duplicaram a estrutura mesmo ali para facilitar na desenvolvimento, não pensaram nessa nessa questão, tá? Então não dá pra gente confiar nisso aí como se fosse uma linha do tempo de auditoria, né?  
**Eduardo Maçan:** Tá? e não serve para isso. Então não dá para comprar e nunca serviu para isso.  
**Aurelio Saraiva:** É, não, isso é isso podemos usar para uma auditoria alguma coisa muito artesanal, né? Ah, beleza. Eu quero olhar aqui artesanalmente, né? Eu vou olhar o que aconteceu aqui, né? Beleza, posso lá e olhar. Mas ele não é estruturado para fazer isso, né? Eh, ele permite eu fazer isso porque tá tá duplicado.  
**Eduardo Maçan:** E e ele falou que tem uma espécie de snapshots que acontecem cada vez que existe uma análise de crédito, uma coisa assim, tipo que eles tiram snapshots e salvam um estado ali, depois você tem outra análise de crédito, aí acontece um outro snapshot.  
**Aurelio Saraiva:** Ah, tá. Sim. É, isso é a parte que eh duplica o dados. se não me engano, acho que é salvo, tipo como se fosse um Jason, tá?  
   
 

### 00:13:28

   
**Eduardo Maçan:** He. M.  
**Aurelio Saraiva:** Eu não lembro se mudaram isso agora, tá? Mas eu lembro que era tipo um J, criava uma linha na tabela lá só para ah, qual que é o estado atual do lead nesse nesse momento aqui, tá? Mas que é algo que a gente não precisa, não precisaria mais, né? Porque a as versões de Pon application todas elas são questionadas, né, automaticamente. Então, a gente já sabe isso, né? Eu só tenho que depois ver com o Edu, né, e com o time de de dados, né, eh, o quanto que a gente vai querer levar de dados retroativos, né, pros compas plataformas, né?  
**Eduardo Maçan:** Sim.  
**Aurelio Saraiva:** Eh, que não faz sentido pegar dados, por exemplo, de desde o começo, né, porque a gente tá falando desde o começo, a gente tá falando lá da, eu tem 10 anos de essa esse serviço quase, né? Eh, tem que estabelecer um um uma data de corte aí, talvez um ano atrás, talvez coisas assim. Tem que pensar, né?  
**Eduardo Maçan:** É, e deixar uma e sei lá, estabelecer ali um de repente um dado histórico mesmo até, sei lá, dando do core e ao longo do do caminho pra gente poder recuperar alguma coisa no caso de  
   
 

### 00:14:44

   
**Aurelio Saraiva:** É auditoria, né?  
**Eduardo Maçan:** no caso de alguma necessidade específica, né? O Leandro do time do Thiago já começou a se envolver. O Edu fez um, eu linquei no final ali um documento que ele criou no Confluence de com tabelas, porque qual que foi a história? A gente se questionou o que que a gente vai, vocês sabem o que que a gente vai precisar, o que que é usado do core que a gente vai mexer nele? Aí eles inverteram a pergunta: "Vocês podem dizer que tabelas que existem pra gente poder analisar aqui?" Aí o Edu fez esse levantamento lá que tá no finalzinho. Eh, então e ele tá um para um.  
**Aurelio Saraiva:** Ah, mas era só eles ter olhado o esquema lá de o esquema do headshift, ó, tá aqui todas as tabelas, não tudo que tem no C vai para lá, ou seja, é só pegar tudo que tá no R  
**Eduardo Maçan:** Tudo que tem no cor vai para lá.  
**Aurelio Saraiva:** shift, né? Eh, tá eh tá direto pro headshift, né? Não precisava nem ter feito esse levantamento, né?  
**Eduardo Maçan:** Ah, bom. E e como e como é que É, então, pois é.  
   
 

### 00:15:45

   
**Aurelio Saraiva:** Que ele tá tá lá. O que a gente não sabe é onde que essas tabelas são usadas, tá?  
**Eduardo Maçan:** E uma outra dúvida que eu que eu a outra coisa que eu perguntei pro pro Edu, ele não ele falou que precisava olhar e ele foi hoje ele fez uma cirurgiazinha. Então ele fez uma correção, né, de visão e vai ficar essa semana fora.  
**Aurelio Saraiva:** Ah, ele comentou.  
**Eduardo Maçan:** Aí eu brinquei com ele. É, depois a gente vê. Então é o E aí a que que é que eu tava falando?  
**Aurelio Saraiva:** Depois a gente vê, né? É literalmente do có da migração ali dos dados Угу.  
**Eduardo Maçan:** Eu parei para fazer a piada, eu perdi a linha de raciocínio. É dos dados. e Leandro de olhar para isso. Ah, sim. Eh, porque será que a gente não conseguiria cortar alguns caminhos se a gente fizesse ali um eh desse uma instrumentada no no core e buscasse eh algum algum tipo de identificação de de dad code mais automático ali pra gente? Tipo, eu eu até procurei para ver se eu achava alguma gem que poderia fazer isso nesse nesses esquemas de monkey pet louco que Ruby tem de entrar no meio lá da dos métodos e ficar sinalizando, contando chamadas e botando isso no rediz, alguma coisa assim, pra gente acompanhar que realmente métodos e estruturas de dados e poderiam realmente estar sendo mais usados, mais críticos e menos usados na nas chamad adas que a gente tem.  
   
 

### 00:17:23

   
**Eduardo Maçan:** Ele falou que tal que provavelmente pelo pela camada de dados eh pelo RMOS mesmo, se a gente teria alguma coisa assim para ajudar a orientar a gente no avançar.  
**Aurelio Saraiva:** Eh, eu confesso que eu não sei, tá? Eu posso perguntar para alguns amigos rubistas aí para ver se se ele sabe alguma forma de de monitor de monitorar isso, né? O o mais complicado ali é que como Rou é linguagem dinâmica, né? Eh, não necessariamente alguma coisa é eh eh é chamada explicitamente, né? Aí a gente não consegue saber onde que ela tá sendo mapeada, né? Por quê? Porque às vezes é uma variável com uma string o nome da do método.  
**Eduardo Maçan:** Ok, Desculp.  
**Aurelio Saraiva:** Às vezes pode ser uma variável com uma stringa, o nome do método, né? Aí a gente não consegue nem saber se o nome do método é usado.  
**Eduardo Maçan:** Ah, entendi. M.  
**Aurelio Saraiva:** Eu posso ter uma composição de, por exemplo, uma variável com uma valor mais uma contaminação de alguma coisa, né? Por exemplo, eh, chamando como se fosse o nome do método, né?  
   
 

### 00:18:33

   
**Aurelio Saraiva:** Eh, como a linguagem dinâmica, né? É, é um pouco mais complexo, então o melhor seria alguma forma de contar, como você citou aí, né? Contar execuções, né? Ah, e só que eu não eu não conheço nenhuma que faça isso, né? Eu vou verificar com o pessoal da comunidade se alguém sabe alguma coisa.  
**Eduardo Maçan:** Boa. faça isso, porque acho que assim, se a gente tiver uma um, eu acho que uma coisa que vai que guia bastante a gente a gente tentar, bom, primeiro, pra gente conseguir ter sucesso nisso, a gente vai ter que cortar o máximo que a gente tiver certeza que pode e talvez um pouquinho além.  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** Eh, a gente até algumas coisas que a gente não tem certeza que pode cortar ali para poder fazer alguma coisa útil. Então assim, se a gente tiver uma uma maneira de pelo menos delimitar, não lembro, não lembro quem é em qual livro que eu tava lendo sobre refactoring de de código um tempo atrás, que eh que ele tava tinha um capítulo inteiro sobre refactor que ele tava falando das maneiras, né, de aconselhadas de quebrar uma aplicação, né, que era pela modelo de dados, pelo eh por pelas jornadas de negócio e tal t.  
   
 

### 00:19:45

   
**Eduardo Maçan:** Eu lembro que tinha ali um que tinha algumas coisas assim, algumas sugestões nesse caminho de mapear a estrutura dinâmica do do código para ajudar nessas tomadas de decisão. Por isso que eu tava também vendo se a gente acha um alguma coisa Да.  
**Aurelio Saraiva:** Uhum. É, assim, eu eu eu acabo usando outras estratégias quando o código é dinâmico, assim, eu consigo saber exatamente o que tá sendo usado para ir deletando coisas do da aplicação, né? Eh, tipo, uma coisa que a gente tem ali é rotas, tá? Rotas a gente consegue saber, a gente consegue mapear todas as rotas, né?  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** E a gente consegue saber no datadog o que que é usado, que que não é usado. Eu usei essa mesma estratégia no Dexter, tá? eh lá que PHP, né, eh para remover um monte de estrutura de código dele, né? Então, eu olhei todas as rotas que não eram utilizadas, né, eh, durante o, sei lá, algumas alguns meses, né, e se ela nunca foi chamada, né, eu desativava ela, né, desativava ela, deixava lá mais umas semanas, né, com ela totalmente desativada, ou seja, não existe uma rota, né, e depois eu removia todo o código que ela chamava encata, né, tudo que ela tinha.  
   
 

### 00:21:00

   
**Aurelio Saraiva:** É, assim, é um pouco mais arcaico, eh, mas funciona bem, tá? Porque funciona, eu eu pego uma estrutura de dados gigantesca de coisas que são dependentes, né?  
**Eduardo Maçan:** funciona? Não funciona. Funciona. E acho que é é bem o que eu tô tentando sugerir mesmo, porque uma coisa que na gostava do Ó, eu vou vou ser honesto com você. Eu nunca fui amigo de Java e nem do Ai, meu Deus, fugiu agora o nome do do da ferramenta lá.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** de APM lá que a gente usava na Globo, New Relic. Eu nem fui, eu nunca fui nem amigo de Java, nem amigo do New Relic, mas uma coisa que eu gostava, que a gente tinha lá na na Globo, nos sistemas legados lá, era que eles eram em Java e  
**Aurelio Saraiva:** Ah, foi muito ruim.  
**Eduardo Maçan:** New Relic.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** E aí o a introspecção do New Relic em cima dos métodos de Java, da cara, ele dava uma visão sobre o funcionamento interno da aplicação que que era putz, muito maneira. Acho que de repente o Data Dog é uma é uma boa.  
   
 

### 00:22:03

   
**Eduardo Maçan:** Acho que eu não sei o quanto. Quando eu conheci o Data Dog, ele ainda era uma coisa meio de incidente assim, meio de monitoramento de de log básico, né, de evento do sislog do Unix, sabe? Eh, mas eu pelo que eu vejo, então ele evoluiu para ser uma coisa bem bem bem mais bem mais interessante. Pode ser uma, pode ser uma. Acho que é, se a gente conseguir alguma coisa mais introspectiva da aplicação, eu acho legal, mas seria uma coisa que eu acho que valeria a gente já instrumentar ali para fazer.  
**Aurelio Saraiva:** Ah, com certeza.  
**Eduardo Maçan:** E aí, eh, a estrutura que eu tô querendo apresentar do do problema e do e do e do plano inicial é basicamente aquela, falar, vamos fazer isso daqui do cor, esse julgamento, vamos ter dois times que eu eu chutei da da minha cabeça e perguntei pro pro Edu também o que que ele achava, né? Eu fal, acho que eu precisar de umas três pessoas. Eu imaginava algo entre três e quatro pessoas para cada frente. Eu acho que pode ser que a gente não tenha esse esse privilégio, mas eh é sempre bom pedir e aí a gente tentar paralelizar, né, a parte de de construção desse proxy e tal.  
   
 

### 00:23:23

   
**Eduardo Maçan:** e uma outra que é essa do da orquestração, que no final das contas essa camada de de orquestração é o que mexer nessa ter alguém entendendo aquilo e trabalhando em prol daquilo vai ser o que vai facilitar a vida dos times que vão fazer o customer facing, porque eles não vão ter que parar ficar alternando entre fazer experiência e mexer no se a gente se coordenar bem esse esse time que cuida da orquestração, eh, consegue atuar  
**Aurelio Saraiva:** Угу. Угуm.  
**Eduardo Maçan:** enquanto trabalha na na orquestração. Então, a gente, o grande segredo aí a gente fazer otimizar a nossa eh o nosso fluxo de trabalho, visando essa entrega de valor para pros times de customer facing, para pra gente evitar que aquela sensação de que a gente tá parado, tem que esperar uma coisa ficar pronta antes de tirar o resultado disso, né? Então por isso que eu falei, vamos colocar um pouquinho mais. Eu falei três para um, quatro para outro para porque esse time e depois eu quero que ele se torne e definitivo na na estrutura de alta. E aí a gente, eu até tava explicando para Eno qual que é a minha visão aqui da organização do que tá quebrado. Imagina que a gente deveria ter uma linha de valor sendo trabalhada desde o cliente final, lá no browserzinho dele ou no telefone dele até a nossa infraestrutura interna aqui.  
   
 

### 00:24:56

   
**Eduardo Maçan:** Isso tudo deveria desinhado para atender esse cliente lá na lá em cima.  
**Aurelio Saraiva:** Ага.  
**Eduardo Maçan:** e no meio a os nossos componentes de plataforma, entre a infraestrutura, componentes de plataforma, as os a estrutura das beus, o produto em cima. A gente chega, a gente tá fazendo de uma maneira que a gente chega na estrutura do do produto e para essa linha, quebra essa linha na BU. Depois a gente começa uma linha nova que é a plataforma. Não tem ninguém olhando a cola entre a estrutura da BU e a estrutura da plataforma. Então, o que eu expliquei para ela, o que que esse movimento de criar esse time de foundation, eu chamei assim para evitar o nome core, ele ele conecta essas coisas.  
**Aurelio Saraiva:** Ah.  
**Eduardo Maçan:** E aí eu falei para ela, ó, e a conclusão lógica que eu não tô falando para ninguém, eh, exceto para as pessoas de tecnologia que chegam essa conclusão óbvia aí para você, é que assim, esse também acaba sendo um time de plataforma. Eventualmente isso que a gente tá fazendo vira um componente e o time de BU mesmo customer faceim é bem pequeno, é fino. Mas eu tô evitando essa isso para evitar sensibilizar pessoas de produto e negócio que que olham pra estrutura como sendo um indicador, sabe, de importância.  
   
 

### 00:26:14

   
**Aurelio Saraiva:** É sim. É. E depois a gente pode mover mover para lá e vira um time de plataforma, sabe? Simplesmente move ele silenciosamente.  
**Eduardo Maçan:** É, entendeu? E e aí a gente tem e por quê? Porque tem um monte de coisas. Hoje à noite eu vou num evento lá com o com o Renato, né? E ele tá de novo o evento da Gênesis, mais sabe essas coisas, empresas grandes de atendimento e tal que eu, eu eu tava olhando para para isso que a gente tá construindo aqui, né?  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Cara, é muito difícil. Eu não vejo a gente plugando, criando APIs ao redor do cor para que permitam a gente plugar coisas na nossa originação. Se a gente fosse um pouquinho melhor organizado em termos de de componentização e APIs internas nisso, não deveria ser difícil a gente ter, por exemplo, duas esteiras diferentes de originação consumindo da mesma do mesmo público. E eu poderia ter uma originação sendo feita por uma na Gênesis e outra no MDO, compartilhando a mesma base.  
**Aurelio Saraiva:** É, e não só isso, né? Por exemplo, eu tenho coisas compartilhadas, né?  
   
 

### 00:27:23

   
**Aurelio Saraiva:** Eu consigo ter times de operações compartilhadas, tá? Vou dar um exemplo. Eh, por que que eu tenho estruturas de pessoas duplicadas em várias estruturas para analisar se o documento do cliente bate com os dados ou não? Tipo, o pessoal precisa saber se é empréstimo de auto home? Não, não precisa saber. Eu poderia, se eu tenho tour centralizado, eu posso criar uma ferramenta e eu posso ter um time de validação do documento, independente do produto. Tudo que chega ali, ele valida e dá um OK e segue o fluxo de J parou depois no processo. Ele não precisa saber em que etapa tá ou qualquer coisa do gênero. Posso só centralizar ali. Mesma coisa, análise de crédito, né? Se bate com a renda, mas posso ter fic centralizado também, né? Ou seja, eu não consigo ter esse tipo de otimizações, né? Sabe?  
**Eduardo Maçan:** É, então isso é uma outra coisa que, óbvio que a gente não pode otimizar por muitas, tentar otimizar por muitas variáveis ao mesmo tempo, mas essa é uma variável secundária que é a perificação  
   
 

### 00:28:11

   
**Aurelio Saraiva:** Aí eu tenho que ter pessoas duplicadas no processo, né? Eh, fazendo processo diferente para tecnicamente só a mesma coisa.  
**Eduardo Maçan:** e a modularização do que a gente vai construir, que óbvio, eu vou te eu acho que no momento a a gente otimizar por entrega de valor e por e por simplificação da nossa estrutura. Mas é eh de de toda forma isso é caminho pra gente poder fazer essa modalização e a perificação depois pra gente poder pensar em ter um pull de inteligência aqui e plugar as ferramentas que foram interessantes nela.  
**Aurelio Saraiva:** Não, legal.  
**Eduardo Maçan:** Esse em linhas gerais, essa é a visão do do plano e tinha só mais uma coisa assim, customer journey tools, porque aí é eu acho que é o o eu vou tentar montar uma timeline que o o MDO  
**Aurelio Saraiva:** Oh.  
**Eduardo Maçan:** ele acaba sendo revisto, reestruturado dentro da visão de customer journey Tools e o camunda morre se a gente tiver uma solução de caracterização, que é o que você tava propondo.  
**Aurelio Saraiva:** Uh. É isso mesmo.  
**Eduardo Maçan:** E aí, eu acho que isso completa o a o overlook ali, a visão, o plano.  
**Aurelio Saraiva:** Não, legal. Acho que a solução é a solução da carterização resolve uma boa parte aí do das estruturas que a gente tem, né, duplicadas inclusive, né?  
   
 

### 00:29:51

   
**Aurelio Saraiva:** Eh, preciso só executar ver como fazer as poques aí que não conseguir avançar com elas ainda.  
**Eduardo Maçan:** Oi. Não, beleza.  
**Aurelio Saraiva:** M. Угуm.  
**Eduardo Maçan:** E mas ok, acho que para isso agora, eh, dá uma olhada, dá uma dedicada, dá uma pensada ali, vê o que você quer eh acrescentar, remover o que faz sentido ali, que eu vou organizar aquele aquela aquele semiestruturado de informações numa estrutura lógica ali. E aí depois eu vou vou fazer isso agora à tarde e depois eu vou já chamar o Mauk e o pessoal pr pra gente dar uma última refinada, provavelmente apresentar de novo pro Sérgio para como e já começar  
**Aurelio Saraiva:** Aham.  
**Eduardo Maçan:** a colocar as peças em movimento.  
**Aurelio Saraiva:** Tá legal. Aí a gente a gente quer tentar colocar esse time para rodar agora já em P4 já.  
**Eduardo Maçan:** já não, agora, tipo, já eh já quero começar a puxar as pessoas paraa gente já fazer os discoveries, já fazer os levantamentos de dados, pra gente já começar com eh agora derivar tarefas mesmo pra gente. E agora, deixa eu ver, a gente tá no dia 16, o próximo trimestre começa daqui a duas semanas.  
**Aurelio Saraiva:** Daqui é duas semanas.  
   
 

### 00:31:08

   
**Aurelio Saraiva:** É, duas semanas já.  
**Eduardo Maçan:** É, eu já já eu quero já semana que vem já começar a rodar esse negócio. Tirou.  
**Aurelio Saraiva:** Não, não.  
**Eduardo Maçan:** Tem que aproveitar, tem que aproveitar o vento favorável que veio do Sérgio e da Ena gente desperdiçar.  
**Aurelio Saraiva:** Fantástico. Colocar isso para rodar o mais rápido possível. Melhor aí.  
**Eduardo Maçan:** E do SV também tá questionando quando é que a gente vai pôr. Aí a gente vai chamar o quem vai tá à frente disso vai ser o de de gestão para para ajudar a gente a dar um punch ali, cobrar e puxar. Vai ser o Ronaldo. E aí na na sequência a gente já vai ter ali uma uma baita base para fazer o mesmo em home depois.  
**Aurelio Saraiva:** Não, fechou. É, eu acho que a gente vai ter bastante insumo ali para Roma depois, tá, esse processo, tá? É, eh, porque assim, eh, eu ainda não tô muito confiante no na estratégia do Víor ainda lá, tá? Eh, eu acho que para eu acho que vai ser um over de ali que vai ficar pela metade, sabe?  
   
 

### 00:32:04

   
**Eduardo Maçan:** Então, Não. Sabe  
**Aurelio Saraiva:** Eh, eu tenho bastante dúvida ainda, né? Mas eu não consegui convencer ele a pensar numa solução diferente sem eh sem falar que é, cara, vai dar m\*\*\*\* esse negócio. Угуm.  
**Eduardo Maçan:** se eh, mas talvez a gente tenha que falar. Eu eu também eu tô na dúvida do do desse caminho também. Eu tô não tô convencido, sabe? Eu a OLX funcionava assim. A OLX eles tinham um core da que chamava blocket db e chamava blocket. Eu falei: "Que que que banco é esse?" Eu procurava, né? Tentando descobrir que tecnologia era. É que era na verdade era um posto de guerra giganta que era Blocket era o nome da empresa sueca que eles fizeram contrtrol c controll v para entrar no Brasil. Blocket.se ainda tinha lá o Blocket, era um banco de 44 terapes com não sei quantas instâncias que tinha tudo, né? E aí assim, ah, precisa sair do blocket, precisa sair do blocket. Isso foi ficando desse jeito. E aí eles falaram: "Não, vamos fazer o seguinte, vamos separar o tudo que tá no blocketada e cada time é responsável por uma parte da jornada. cada  
   
 

### 00:33:27

   
**Eduardo Maçan:** time vai ser responsável pela sua eh pelo seu escopo ali, pelo seu domínio. Então, aí tinha o time lá de aquisição, né? Tipo, ou quando você eh cria uma um novo anúncio, aí tinha o time de uma vez que você criava o novo anúncio, eh, qual como eles modelaram? Vamos ter o time que foi cuidado da criação do anúncio, a inserção do anúncio, etc, etc. Beleza? Isso vai para um banco desse time, né? para uma estrutura desse time. Esse time notifica o próximo de que chegou um anúncio.  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** O próximo é o time da moderação. Então eu ia lá para ver se não é fraude, para não sei o quê, não sei o quê. Aí o time da moderação, uma vez que tá tudo feito, passa pro próximo eh pro próximo que vai paraa publicação. Ah, não, de desculpa, ia paraa indexação. Aí o time de busca, né? O time de busca fala: "Ó, esse anúncio tá moderado, tá pronto para subir". Aí o time de busca fal cuidava da indexação, tá indexado, não sei o quê. Aí vai para finalizar na publicação.  
**Aurelio Saraiva:** Ô, ô, desculpa interromper, é que eu tô me chamando numa outra qual preciso preciso ir, desculpa.  
**Eduardo Maçan:** Ah, desculpa.  
**Aurelio Saraiva:** É, também aqui.  
**Eduardo Maçan:** Tá. Então, só para só para concluir. Então, no final das contas, o que aconteceu?  
**Aurelio Saraiva:** Então, aí nunca nunca saiu, né? Só criou mais um criou mais um monstro ali, né?  
   
 

### A transcrição foi encerrada após 00:35:18

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
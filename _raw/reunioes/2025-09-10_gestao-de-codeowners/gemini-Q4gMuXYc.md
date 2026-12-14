# ð Anotações  

 10 de set. de 2025

## Gestão de CodeOwners

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br)

Anexos [Gestão de CodeOwners](https://www.google.com/calendar/event?eid=MmIwbGw1a3B1bDEyMzQyaGRha2JyMWZwNXYgcmFmYWVsLmxlb25hcmRvQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.fg4c5lpsg66d) 

  

### Resumo

Aurelio Saraiva e Rafael Leonardo discutiram ferramentas de transcrição e automação, levantando preocupações éticas sobre seu uso em entrevistas. Eles abordaram a migração de dados de pessoas para o Quicksite, a organização de tribos e squads no GitHub e a automação da criação de grupos e atribuição de "coders" via Backstage, buscando integração com o Google Workspaces. As principais discussões incluíram os desafios do IAM em gerenciar acessos, a necessidade de padronização e sincronização de acessos entre GitHub e G Suite, e os próximos passos para envolver IAM e FASK para alinhar a visão e resolver os problemas de engenharia com a gestão de acessos.

### Detalhes

  - **Ferramentas de Transcrição e Automação** Aurelio Saraiva e Rafael Leonardo discutiram ferramentas de transcrição de áudio e vídeo, como o Gini e o Notion, que interceptam chamadas sem que a outra parte perceba ([00:00:00](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.8umx3k750ewx)). Rafael Leonardo mencionou ferramentas semelhantes usadas para "hackear" entrevistas, gerando respostas em tempo real com base em modelos de linguagem. Eles debateram as implicações éticas dessas ferramentas, com Rafael Leonardo relatando uma experiência em que percebeu um candidato usando uma ferramenta de pesquisa durante uma entrevista ([00:01:07](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.3qjvkg8v94xq)).
  - **Gerenciamento de Acesso e Dados de Pessoas** Rafael Leonardo levantou a preocupação com a descontinuação da planilha de "people" e a necessidade de migrar para o Quicksite para gerenciar dados de pessoas. Aurelio Saraiva sugeriu usar o G Suite para essa finalidade, mas Rafael Leonardo explicou que a equipe de IAM não possui a estrutura de pessoas lá ([00:02:05](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.t9mingtwepbe)). A transição para o Quicksite pode gerar latência na replicação de informações para o Backstage e GitHub, impactando a experiência de onboarding de novas pessoas ([00:03:20](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.nylgxf82hag2)).
  - **Tribos e Squads no GitHub** Rafael Leonardo compartilhou um feedback de líderes de engenharia, como Pedro, Marcan e Analu, indicando que a organização por "tribe" no GitHub não é suficiente para o gerenciamento de acesso, sugerindo uma organização por "squad" para melhor medição de performance ([00:04:48](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.116i113iml1i)). Aurelio Saraiva perguntou se o Quicksite também traria dados de pessoas, e Rafael Leonardo indicou que a atualização é problemática, levando à pressão para permissões de administrador no GitHub para gerenciar acessos. Aurelio Saraiva revelou ter cortado o acesso de Pedro após descobrir que ele o usou para além do gerenciamento de times ([00:06:13](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.yike5dvtwg3r)).
  - **Automação e Integração de Grupos** Rafael Leonardo sugeriu investir em automação via Backstage para orquestrar a criação de grupos no GitHub e a atribuição de "coders" a projetos, visando à integração com o Google Workspaces para gerenciamento de grupos. Ele destacou que o Google Workspaces já possui suporte para grupos aninhados, o que evitaria a reimplementação de funcionalidades ([00:07:24](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.t274e2ojtwwu)). Rafael Leonardo também abordou o problema de manter os grupos relevantes, como renomear ou excluir squads, e a possibilidade de ter múltiplos grupos por pessoa ([00:08:53](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.brtlscrajn8r)).
  - **Desafios do IAM e Autonomia dos Times** Aurelio Saraiva expressou a preocupação de que a migração para o G Suite exigiria gerenciamento manual pelo time de IAM e a abertura de tickets ([00:10:04](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.4x0b6ew7yauj)). Rafael Leonardo argumentou que isso inverteria a ordem do caos atual, onde tickets já são abertos para inclusão em grupos e criação de novos times, e que daria mais autonomia aos times ao permitir que mantenedores gerenciem os grupos ([00:11:12](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.ygf3nr6rch9d)). Eles também discutiram a necessidade de automatizar o trabalho do IAM e a importância de que o Quicksite comece a considerar a dimensão "tribe" para automatização no Google Workspaces ([00:12:42](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.n60cii4zwood)).
  - **Padronização e Sincronização de Acessos** Aurelio Saraiva sugeriu a sincronização inicial dos times do GitHub com o G Suite e a atribuição de projetos a esses grupos, mesmo que a adição automática de pessoas não ocorra imediatamente, pois isso normalizaria os grupos no GitHub e os "coders" ([00:14:08](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.vstjsbq3c8q1)). Rafael Leonardo mencionou casos de pessoas em tecnologia sem "tribe", como o time de People Analytics e Data Science, que representam desafios para a sincronização estrita com a planilha de "people" ([00:15:33](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.nvnurhr4faei)). Eles concordaram que é crucial envolver o time de IAM e People para alinhar a visão e discutir a dor da engenharia em relação à falta de "squads" no Quicksite.
  - **Próximos Passos e Desafios do Time de IAM** Rafael Leonardo propôs atualizar a discussão existente, incluindo as opções de Quicksite automatizado e Google Workspaces, e envolver IAM e FASK para uma perspectiva realista de esforço ([00:21:59](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.hcadm6wv96li)). Aurelio Saraiva também mencionou a necessidade de discutir o permissionamento de aplicações com o IAM, destacando que o time atual não possui a expertise em engenharia para lidar com permissões granulares e a complexidade de ferramentas de tecnologia. Ele enfatizou a importância de ter uma parte do time de IAM especializada em tecnologia para atender às expectativas de produto e tecnologia ([00:23:35](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.d3173xf8x1ah)) ([00:26:21](https://docs.google.com/document/d/1SPsA2AR-6Mwn8aekVjmuYHy3F9a3TKTbQoMQ4gMuXYc/edit?ouid=108913238464406425154#heading=h.nhn5p62xna9i)).

### Próximas etapas sugeridas

  - Rafael Leonardo irá atualizar a discussão sobre o tema, incluindo as opções de olhar para o Quicksite e para o Google Workspaces, com seus respectivos tradeoffs.
  - Rafael Leonardo conversará com IAM e FASK para ter uma perspectiva mais realista sobre o esforço necessário para implementar as mudanças.
  - Aurelio Saraiva conversará com a Fá sobre o gerenciamento de permissões com IAM no próximo encontro.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=utb43TUgamW2-mO5Y6dwDxIROAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 10 de set. de 2025

## Gestão de CodeOwners - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Não, ele tem outro.  
**Rafael Leonardo:** Boa. Eh, liguei o Gini. Acho que aí chegou sério?  
**Aurelio Saraiva:** O Notion agora também tá fazendo isso. Sim, eu tô com Notion aqui. Aí ele fala assim: "Olha, eu detectei uma uma chamada de stream e por vídeo aí assim, você quer monitorar aí? Aí sabe o que ele tá fazendo, cara? Cara, ele intercepta assim, tipo, quem tá do outro lado não sabe que tá tá ele tá transcrevendo.  
**Rafael Leonardo:** É, c\*\*\*\*\*\*, que f\*\*\*,  
**Aurelio Saraiva:** Ele intercepta, cara. É muito bom. Eu achei muito bom isso aí, porque ele simplesmente, cara, intercepta automaticamente meu do o áudio e o vídeo do do notebook.  
**Rafael Leonardo:** pô. É tipo, é tipo aquelas ferramentas que a galera tem usado para hackear a entrevista, né? Que é, ô, não, sério, assim, não sei se você chegou a ver essa treta, mas eh tem umas ferramentas que, pô, eu tô aqui trocando ideia com você, você me faz uma pergunta sobre domain driven design.  
**Aurelio Saraiva:** Não.  
**Rafael Leonardo:** Eh, e aí, tipo, a começa a me lançar uns resumo do que que é aquilo que a gente tá trocando ideia e tal.  
   
 

### 00:01:07

   
**Rafael Leonardo:** E e se eu não sei, eu eu posso fingir que eu sei, cara, porque eu tô tendo uma resposta gerada via LLN que eh recalcula a rota com base nas provocações que você vai trazendo em cima e que vai falando na onde eu mandei bem ou na onde eu não mandei.  
**Aurelio Saraiva:** Так. Sério? Não tinha não, cara.  
**Rafael Leonardo:** Pô, bizarro.  
**Aurelio Saraiva:** Da hora.  
**Rafael Leonardo:** E é assim, é ruim para quem tá entrevistando, né?  
**Aurelio Saraiva:** Não posso dizer que foi uma ideia ruim, tá? É assim, para quem tá entrevistando, para quem tá entrevistando é uma ideia ruim.  
**Rafael Leonardo:** Não, cara, mas enfim, né? Eu acho que isso é só mais uma vertente. Nas umas duas semanas atrás eu entrevistei uma pessoa para uma vaga no time e que a pessoa, tipo, eu sei lá, eu perguntei, cara, qual que é a diferença entre o serviço A, B e C? Aí o barulho de teclado, cleque, cleque, e a pessoa falou: "Então, o serviço tal ele faz não sei o quê, o serviço tal faz não sei o que lá". E eu falei, p\*\*\*\*, tipo, na minha cara, velho.  
   
 

### 00:02:05

   
**Rafael Leonardo:** Beleza. Eh, tá, deixa para lá. A pessoa acabou não seguindo, não fez sentido, mas tudo bem. Eh, assim, acho que os pontos que você trouxe não fogem muito do que do que a gente vinha discutindo. Acho pequenos eh coisas que me parecem um problema no momento. Primeiro deles é que a planilha de people tá sendo descontinuada e a gente, na verdade, deveria estar olhando pro backstage. Eh, pro backstage não, pô. Backstage onde a gente atualizou. A gente deveria est olhando pro quicksite.  
**Aurelio Saraiva:** Por Ah, e o G su por que que a gente não usa G suit?  
**Rafael Leonardo:** Eh, é, people não vai mais disponibilizar aquela planilha marotona que a gente usa como base. E aí a gente é um Oi, cara.  
**Aurelio Saraiva:** Eu não tenho estrutura no G suit das pessoas.  
**Rafael Leonardo:** Então, isso é uma dor do time de IAM também, porque não, a gente não tem estrutura de pessoas lá. Se a gente tivesse isso ajustado no G suitch, a gente poderia simplesmente replicar de um lado pro outro.  
**Aurelio Saraiva:** Угу.  
**Rafael Leonardo:** seria mais simples do que integrar com quicksite, mas não temos. E aí o caminho que vem sendo sugerido no momento pelo time de hipoanalics junto com data products, eh, para de usar a planilha e começa a usar o Quicksite.  
   
 

### 00:03:20

   
**Rafael Leonardo:** Eh, então assim, esse me parece ser um problema quando, sei lá, quando eu olho para ele, não vou nem entrar no ponto de vista de latência, tá? de tipo da informação estar ser atualizada no quickite e aí a gente tem uma latência até isso ser replicado no backstage e a gente vai ter uma latência até isso ser replicado no GitHub. A experiência, sei lá, pro pegar um exemplo aqui, tá? pro Pedro Correa, que tá trazendo duas pessoas novas pro time dele e aí, p\*\*\*\*, vai querer que as pessoas recebam acesso e talvez as pessoas só recebam acesso no repositório no dia seguinte ao chamado ser fechado, eh, será uma parada mega frustrante, mas enfim, eh, ainda dá para trabalhar e tal.  
**Aurelio Saraiva:** Угу.  
**Rafael Leonardo:** Eh, mas acho que o grande problema é esse, assim de tipo eh eh a fonte que a gente tá consultando a fonte errada num primeiro momento. E e acho que, pô, o o caminho não me parece aí opinião. Eh, eu acho que a gente tá seguindo um caminho meio na contramão do que o recente do mercado faz, que é a gente deveria estar consumindo de IAM. Eh, e a M ter uma integração mais próxima com Picol, mas a gente não tem isso no momento.  
**Aurelio Saraiva:** É, eu imag na minha visão, a gente deveria estar usando muito bem O ad do G Suit, el tem as pessoas cadastradas lá dentro e com atributos, sabe?  
   
 

### 00:04:48

   
**Aurelio Saraiva:** Com atributos de que eu pudesse ler e consumir de forma VIP, né?  
**Rafael Leonardo:** É, cara. E o Blue Work Spacs e Amaz não tem esporte para isso assim. né? Mas eh foi a nossa estratégia com relação à condição de Aim até aqui.  
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Eh isso isso vai mudar em algum momento, mas eu acho que não há tempo pro tá querendo, o que a gente tá discutindo aqui. Eh, só essa grande observação, assim. Eh, mas beleza. Acho que a gente pelo menos concordou com o macro assim. Daí me vem uma me vem um ponto que é um input que eu recebi tanto de algumas pessoas da engenharia, como do André Paz, quanto eh de algumas pessoas eh da engenharia, mas específicas em lideranças de pessoas, como Pedro, Marcan e Analu, que é cara só tribe pros times, principalmente no que diz respeito à acesso ao Git Hub, não é o suficiente. eh, de tipo, a gente deveria estar olhando pra organização do ponto de vista de squad, porque para eles fazem sentido. É como a gente mede eh performance usando o code climate, por exemplo, ou se ferramentas correlatas, eh não faz sentar para a nível de trib um espectro muito amplo para isso gerar valor para essas personas nesse contexto.  
   
 

### 00:06:13

   
**Aurelio Saraiva:** Mas o que site traria a da pessoa também?  
**Rafael Leonardo:** Então, não, e aí a experiência de atualização disso é meio problemática atualmente.  
**Aurelio Saraiva:** B  
**Rafael Leonardo:** a ponto de, tipo, eh, a gente tem o Pedro, por exemplo, fazendo uma pressão muito forte para brother, me dá permissão de adminitub e eu mantenho as pessoas atualizada lá, porque eh simplesmente não tem como atualmente, assim, tipo, não é que não tem como, né, que o processo é amoroso, ele precisa abrir um ticket eh para IAM e aí, enfim, depois de um de um time XPTO, vai lá e ajusta. Isso não é refletido por IAM em estruturas como, sei lá, planilha de People, por exemplo. Eh, acho que a assim, possivelmente, possivelmente isso aí.  
**Aurelio Saraiva:** Ah, então foi foi assim que ele ganhou acesso admin no GitHub. Aí eu fui lá e cortei o acesso dele. Aí eu fui lá, eu fui lá e cortei o acesso dele. A partir do momento que ele fez o bypass no merre de de de JR usou para pediu acesso para poder gerenciar time, mas usou para outras coisas.  
**Rafael Leonardo:** Exatamente. Exatamente. É, já eu não queria, mas já que tá aqui, né?  
   
 

### 00:07:24

   
**Rafael Leonardo:** Eh, e e assim, cara, até sei lá, me parece, não me parece, mas eu acho que faz sentido eh investir em tour automação, olhando pro backstage para orquestrar a criação de grupos no GitHub. e o assign desses coders dentro do projeto, por exemplo, acho que isso é mais difícil conseguir via automação. Eh, algum nível de de eh de componentes construídos dentro de casa. Eh, para mim tá muito claro que a gente vai precisar. Eh, eu só não acho que seria eficiente do ponto de vista de de custo mesmo a gente desenvolver essa integração entre Tribe e Squad, eh, e a gente Foundation operar isso, eh, enquanto isso poderia estar sendo grupo no Google Workspaces, automaticamente sendo replicado como grupo e Nestad Groups dentro do dos grupos no GitHub, porque no nosso contrato de enterprise isso é suportável, tipo, a a gente vai estar reimplementando algo que a gente não usa no momento,  
**Aurelio Saraiva:** Ага.  
**Rafael Leonardo:** tá ligado? Eh, e aí, p\*\*\*\*, beleza. Tipo, eu sei que eu tenho uma convenção entre os grupos que estão lá no Google Workspaces e o Backstage, então eu consigo sair dando eh commit de Codeer em repositório baseado na tribe que tá assinada para aquele para aquele time no no backstage, no developer hub.  
**Aurelio Saraiva:** Угу.  
   
 

### 00:08:53

   
**Rafael Leonardo:** Eh, mas a criação, mas tipo, eu assumo que o grupo já existe, porque a M tá gerenciando o grupo lá no no Google workspage. E aí seria até mais fácil de resolver o problema de pessoas como Pedro, que é tipo, brother, tá bom, você associa a pessoa num grupo.  
**Aurelio Saraiva:** Ja.  
**Rafael Leonardo:** Eh, a gente cria um outro problema aqui que é como é que eu mantenho os grupos relevantes, assim, ah, uma squad foi renomeada, eu deveria est renomeando squad ou excluindo ou criando uma nova, mas se eu criar uma nova, eh, como é que eu faço uma antiga ser apagada? É porque eu posso tomar relação de uma pessoa com n grupos, né? E aí, enfim, eh, talvez essa eh essa representação baseada em grupos não funcione tão bem quanto famosa árvore hierárquica que a gente tinha no AD, que a gente tem no Google Workpaces, mas que, cara, se a gente não usa grupo bem atualmente, eu não vou nem entrar no mérito de instrutor organizacional do workshpace.  
**Aurelio Saraiva:** Aham. Eh, tá. Mas, mas por, mas usar o G suitch, eh, a gente teria que migrar toda a estatura de protect pro G su e passar a utilizar lá, né?  
   
 

### 00:10:04

   
**Rafael Leonardo:** Basicamente,  
**Aurelio Saraiva:** E aí, é, e aí o time de A vai ter que gerenciar manualmente, né? De qualquer jeito vai ter que ter uma vai ter que ter uma abertura de ticket, né? Porque em algum momento vai est desatualizado e alguém precisa, olha, associar fulano pro pra estrutura, né?  
**Rafael Leonardo:** Cara, eu tenho a impressão de que não. A verdade é é que eu acho que isso inverte um pouco a ordem das coisas, porque assim, o que a gente tem hoje é caos, então eu tenho as pessoas abrindo ticket para M, para ir a M para  
**Aurelio Saraiva:** Uhum. Угуm.  
**Rafael Leonardo:** ser incluídas em grupos de times. Eh, então todo onboarding isso acontece e eu tenho pessoas abrindo tickets para IAM para criar novos times. Isso não tem relação nenhuma com o developer hube. são coisas completamente descoladas. Eh, e aí em alguns casos a gente tem pessoas que não abrem ticket, mas porque elas receberam acesso. Eh, tipo, eu tenho acesso em foundation, mas eu faço as pessoas abrirem ticket quando elas entram. Mas eh enfim, não é não é todo mundo que que tem esse costume e talvez eu já tenha eu mesmo eh feito essa alteração na mão, porque é mais prático, porque  
   
 

### 00:11:12

   
**Aurelio Saraiva:** É, eu não, eu se as pessoas estão próximas de mim alguma times que eu tô trabalhando, eu resolvo a atribuição das pessoas pro time automaticamente, né? ou ou que não tem ninguém para não tem ninguém para gerenciar, eu atribuo alguém alguma liderança na que lá para gerenciar o as pessoas, né?  
**Rafael Leonardo:** exatamente eh um outro bom eu eu a gente pode voltar depois no problema de pessoas sem tribe. Eh, mas por que que eu acho que a gente não teria um overhead maior em Bom, é achismo mesmo.  
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Eh, na bom, não, por que que eu acho que a gente não teria um overhead muito maior se a gente muda para esse formato de grupos baseados em estruturas de grupos no Google Workspaces? Eh, porque assim, o fluxo hoje é baseado em ticket, ele vai continuar sendo baseado em ticket, que a gente já tem atualmente. Eh, o que a gente poderia ter eh pessoas específicas como a gerenciador de pessoas dentro de um grupo, esqueci o nome dessa permissão em grupos no Google Workspaces, mas desculpa, mantenedor.  
**Aurelio Saraiva:** É o mantenor, né? Mã Угу.  
**Rafael Leonardo:** Mantenedor. Eu posso ter pessoas como mantenedores daqueles grupos, então sei lá, pessoas que são E ou engineer manager X, eh, mas que dentro daquela estrutura podem ter permissão para fazer o que o Aurélio pode fazer hoje como eh organization o Enterprise o no GitHub, que é incluir pessoas novas.  
   
 

### 00:12:42

   
**Rafael Leonardo:** Então, na verdade, a gente não aumenta, a gente diminui a quantidade de tickets para IAM e dá mais autonomia pros times, que é justamente tipo o que a gente queria, o problema que a gente queria resolver, eh, levando as paradas pro backstage hoje. Ah, e eu acho que uma coisa não anula outra, porque daí se eu tenho o se o GitHub confia na estrutura de grupos do Google Workspaces, o que eu tô economizando de trabalho aqui, na verdade, é de foundation, porque a gente não vai ter que manter uma automação que faz essa tradução de um lado pro outro.  
**Aurelio Saraiva:** Ah.  
**Rafael Leonardo:** Eh, a gente leva para Eam, que é com quem de fato isso deveria estar. E aí, num segundo momento, o que a gente pode discutir é, tá, como é que eu automatizo o trampo de AM? Eh, como é que eu faço com que pessoas que estão entrando dentro da estrutura do Pedro, por exemplo, automaticamente recebam os grupos que estão associados à estrutura do Pedro?  
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Eh, e aí, e aí, e aí eu acho que faz sentido olhar assim para planilha de people ou pro quickite. E, eh, inclusive o Quicksite precisaria começar a considerar tribe, algo que a gente não faz hoje, mas me parece um problema maior para ser resolvido com people, eh, que olhar para uma dimensão que people não tá interessado em, bom, não tá interessado, é forte, mas que people não tá olhando no momento, eh, para que isso seja automatizável no Google Workspaces.  
   
 

### 00:14:08

   
**Rafael Leonardo:** E aí acho que assim, a gente não vai escapar de ter que escrever um tour em customizado, mas pelo menos a gente não vai ter que se preocupar com detalhes de implementação do Git Hub e dessa taxonomia, eh,  
**Aurelio Saraiva:** Так.  
**Rafael Leonardo:** de manter essa taxonomia entre, pô, em uma plataforma isso é uma coisa, mas na outra isso é outra.  
**Aurelio Saraiva:** Não, eu acho que assim, se a gente conseguisse inicialmente, tá, eh, inicialmente manter uma sincronização dos times no Git Hub que tá no Gsite e eu atribuir os projetos acord a esses grupos, né, eh, eu já eu já tenho um ganho expressivo, mesmo que, beleza, mesmo que eu não tenha uma adição automaticamente da das pessoas início de grupo, né, eu acabo tendo que dar autonomia, por exemplo, pro Pedro ir lá e adicionar as pessoas no grupo, né? Podemos eh eu acho que já é um ganho. Por quê? Porque a gente tira toda a bagunça que existe em termos de grupos do GitHub, né? a gente começa a normalizar e a gente começa a normalizar eh os codeer, tá? E não só os code, eu posso criar uns grupos adicionais, né, no G Suitch, que são grupos com spec eh autorizado, por exemplo, a assim, como é que eu gerencio eh alçados?  
   
 

### 00:15:33

   
**Aurelio Saraiva:** Posso gerenciar alçadas? Quem que pode estar nesse grupo de alçados? Ah, beleza. O principal e o spec do time, talvez, né? são as pessoas que poderiam aprovar o PR não planejado, né? Se eles vão aprovar o PR não planejado, né? Não vai paraa frente. Eh, coisa desse gênero. E aí depois a gente pensa a automatização das pessoas. Isso aí eu acho que já traria ganho pra gente. Que que você acha?  
**Rafael Leonardo:** É, mas daí você tocou num ponto importante. A gente quer, pô, eu esqueci de falar, mas a gente tem pessoas em tecnologia que não tem tribe, tá? Eh, isso, pô, esse caso talvez seja mais problemático que a gente não tá considerando.  
**Aurelio Saraiva:** Eu, eu, e  
**Rafael Leonardo:** Para além de você, a gente tem um time de people analytics, eh, que não faz parte, não formalmente, pelo menos da estrutura de tecnologia. Eh, eles são de people para todos os efeitos, inclusive na planilha de people.  
**Aurelio Saraiva:** Uhum.  
**Rafael Leonardo:** E a gente tem a galera de data science, que faz parte da estrutura de risco com Rômulo, eh, e não da estrutura de dados com Thaago.  
   
 

### 00:16:34

   
**Aurelio Saraiva:** Sério?  
**Rafael Leonardo:** É isso, isso me pegou também.  
**Aurelio Saraiva:** Oh, sabia?  
**Rafael Leonardo:** Eu descobri não tem mais de um mês, cara. Eh, e aí, pô, tem esses ed cases que eh em uma eh eh confiar estritamente na planil people faria com que com que a gente tivesse que se preocupar com esse tipo de detalhes de implementação. Eh, que seria mais tranquilo de resolver com grupos no Google Workspaces, né? Eh, pô, tenho, sei lá, eh, tem essa fador organização de nome.  
**Aurelio Saraiva:** Aha.  
**Rafael Leonardo:** Se o nome do grupo é GitHub traço Creditas ou GitHub traço SCD, eh, o que vier depois, eu sei que é um grupo que eu preciso replicar e aí talvez eu só desconsidere o começo e assuma que a sequência de, enfim, X, que é como a gente faz com a Amazon hoje. Eh, tudo que tem AWS traço creditas, AWS traço SCD, a gente automaticamente sincroniza. Se não tem, a gente não sincroniza.  
**Aurelio Saraiva:** Ага.  
**Rafael Leonardo:** Mas, mas a gente traria esse tipo de ganho do ponto de vista de de automação mesmo. Eh, só que p\*\*\*\* aí e são, enfim, são são dois, não acho que esses dois casas em específico justifiquem uma decisão tão grande, eh, que eu acho que, enfim, manter uma uma automação baseada no developer hub trazer mais ganhos pra gente no geral, cara, a gente faz um puxadinho para atender esses dois casos de uso menores.  
   
 

### 00:18:01

   
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Eh, assim, uma coisa não me parece anular outra. E a gente eh a minha maior preocupação dentro, sei lá, desse eh dentro dessa discussão como um todo, é a gente precisa puxar IAM para dentro do papo e fazer com que a M esteja mais próxima, assim, porque a gente tá resolvendo um problema de acesso que a não tá entrando. Eu acho que isso, enfim, acaba sendo confortável paraa IAM e prejudicial pro restante da engenharia como um todo, mas principalmente paraa foundation, assim, porque a gente vai ter algo que funciona muito bem pro GitHub, mas itimizando o Data Dog, por exemplo, a gente não deveria estar orquestrando também.  
**Aurelio Saraiva:** É, então o que eu o que o que eu penso o que eu penso é encontrar uma forma de de paralisar, né, pra gente replicar isso pro develop, replicar pro GitHub, replicar pro DataD e qualquer outro.  
**Rafael Leonardo:** Eh,  
**Aurelio Saraiva:** lugar que a gente possa tá querendo estudar, ou seja, a toda aquela questão que você tinha levantado uma outra cola aí sobre observabilidade ali assim de de padronizar quem que eu vou notificar as coisas, né, automaticamente, né, e cara, alguma forma parronizada, como é que eu sei quem são as pessoas, né, eh, seja a usuária do Bitrub, seja usuária do Git, para eu fazer as notificações corretas de todo, né, eh, e fazer as automações precisar em qualquer camada, né?  
   
 

### 00:19:28

   
**Aurelio Saraiva:** Ou seja, eu posso ler essa estrutura, né, e replicar ela, né, com segurança, né? Eh, tipo, o G suitch é eu eu gosto da ideia do G suite, tá? Eh, pode trazer um pouco mais de complexidade, mas também se se for o caso também, a gente poderia começar com alguma coisa mais simples também, né? A gente pode tentar começar talvez com eh alguma coisa um pouco mais arcaica, manual. o que seria eh algum repositório de configuração do mapeamento disso aí poderia ser, sabe? Entrega autonomia pros times lá e associando o nome das pessoas nos lugares, né? E a própria automação já replica essas informações com permissão pro GitHub, né? Poderia ser um caminho até aqui que oi e pro data Dog e pro develop também, sabe?  
**Rafael Leonardo:** E pro data dog também, por exemplo, e pro data doog também, por exemplo.  
**Aurelio Saraiva:** poder pensar algumas coisas de de sincronização aí, tá? Até a gente ter claro que talvez o que que a gente quer fazer em termos. Eu vou ler essas informações do Git, eu vou ler essas informações da People ou eu vou ler de uma alguma estrutura mista, né?  
   
 

### 00:20:38

   
**Aurelio Saraiva:** Eh, porque depois que eu trocar, eu posso trocar essa esse ponto, né, por qualquer coisa, né? Só que tudo que eu preciso desenvolver de integrações de de padronização, que é grupos do GitHub, eh, Data Dog, Develop Hub, Cer, né? Tudo tá além dessa desse ponto, por mais que ele seja manual.  
**Rafael Leonardo:** Total.  
**Aurelio Saraiva:** E a gente não tem tanto de pessoas assim, é, é, seria seria como a gente tinha lá o Optin, né? Criar alguma coisa tipo opin, cara, um pouco mais fácil, né? E as pessoas vão ali, abre o PR e adiciona as pessoas nos times automaticamente, né?  
**Rafael Leonardo:** Eh, pô, muito louco que a gente divergiu para algumas eh para algumas alternativas diferentes e tal e Google Workspaces no loop e a gente acabou voltando exatamente pra proposta de de eh de criação de um rap para orquestrar esse tipo de info. Eh, talvez só, enfim, a a questão do de quais metadados seriam necessários e tal e se aquilo tenha eh ficado mais ahã mais em aberto quando a gente tava nessa discussão. Mas é curioso que a gente acabou, enfim, talvez eu tenha plantado essa sementinha, ela deu frutas agora, mas cara, fechou.  
   
 

### 00:21:59

   
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Acho que eh acho que temos um caminho ou pelo menos uma hipótese. O que eu ia sugerir de próximos passos e pô, eu acho que IAM precisa estar nesse look.  
**Aurelio Saraiva:** Угуm.  
**Rafael Leonardo:** Eh, e enfim, a gente deveria estar envolvendo people, senão eh para falar, p\*\*\*\*, seis não começou a olhar para squad, é pelo menos sinalizar que isso é uma dor paraa engenharia no momento, porque se eventualmente é algo que a gente consegue levar pro quickite, por exemplo, eh, seria ótimo. E e aí, enfim, a forma de manter isso atualizado depois é algo que a gente consegue evoluir em conjunto. Mas, ah, mas acho que pelo menos esse compartilhar esse alinhamento ou compartilhar essa discussão é algo relevante.  
**Aurelio Saraiva:** Угу.  
**Rafael Leonardo:** Eu vou dar um tapa naquela discussion que a gente tinha eh sobre esse tema. Ah, colocar essas outras duas opções consideradas também. Eh, no caso, no caso, eh, olhar pro Quicksite de forma automatizada e os tradeoffs disso e olhar pro Google Workspaces e os tradeoffs disso com base no que o Fatum vai conectar aqui depois.  
**Aurelio Saraiva:** Угу.  
**Rafael Leonardo:** Eh, e cara, daí conversando com a com IAM e com a FASK, a gente consegue ter uma perspectiva mais eh mais realista de tipo quando e como a gente consegue colocar esforço nisso, porque a gente tem um spec chegando num time que tá completamente não enviezado.  
   
 

### 00:23:35

   
**Rafael Leonardo:** Então, eh, bom, a gente conseguiria mãos para colocar a mão na massa. Eh, acho que a o grande ponto é que nesse momento, exatamente, a gente tá olhando pra questão da do Harden e da BSP e enfim, e é para isso com um pouco mais de de afinco, mas dado que  
**Aurelio Saraiva:** G  
**Rafael Leonardo:** você vai estar no próximo inerson, eh, cara, acho que a gente consegue ter material para discutir lá em conjunto. até só garantir que teremos uma s de principles para poder, enfim, abrir isso para mais pessoas depois, mas ou pelo menos compartilhar o que tá acontecendo, né?  
**Aurelio Saraiva:** Uhum.  
**Rafael Leonardo:** Perfeito.  
**Aurelio Saraiva:** Não, legal. É, e assim tem outras coisas, por exemplo, esse negócio de IM, cara, tem outras coisas que preciso puxar com IAM aí, que é permissionamento, né, permissionamento de aplicações, né, como é que a gente gerencia isso, né, porque assim, eh, beleza, eu tô usando OPA lá, né, comecei os testes com Opa, tô avançando ali, né, é uma solução, né, ou seja, as permissões estão comitadas no repositório, né, só que, por exemplo, ã, e aí não olha isso, talvez IM deveria tá olhando, por exemplo, as alterações que a gente insere ali de coisa.  
   
 

### 00:24:50

   
**Aurelio Saraiva:** Eh, assim, eu tô colocando também a mesma coisa, tá? O GitHub como como configuração ali, né? Por quê? Porque eu não tenho uma interface, não tem gerenciamento. A mesma coisa a gente poderia ir com caminho de do gitub também aí, né? De de associar a grupo, coloca ali. Mas e aí deveria estar provando, deveria estar por dentro, como é que eles estão? Quais são as alternativas que vocês me dão para eh além disso, né? Tem várias coisas aí, mas o time tá pequeno e tá muita coisa também.  
**Rafael Leonardo:** Eh, porque apesar do time de M cuidar de ferramentas de tecnologia atualmente, eh, cara, é um time que não tem tanto Exatamente.  
**Aurelio Saraiva:** Um operacional.  
**Rafael Leonardo:** Exatamente.  
**Aurelio Saraiva:** É um tipo operacional.  
**Rafael Leonardo:** Não é o time de técnicamente.  
**Aurelio Saraiva:** Assim, ele tem um passo a passo, entrar na ferramenta, clicar no botão, fazer isso e liberar aquilo. É, é isso que aqui para mim.  
**Rafael Leonardo:** E ah, e aí quando a gente fala de tá mais próximo de um contexto de a engenharia de software, então começar a operar no GitHub, contexto do que que é Opa, entender como funciona permissionamento em ferramentas de tec, tipo a WS, por exemplo, e por que você não pode dar um asterisco, dois pontos asterisco para um usuário quando ele pede, eh, cara, eu acho que é algo que a gente não consegue fazer no momento com o  
   
 

### 00:26:21

   
**Rafael Leonardo:** time que a gente tem e tá tudo bem assim, mas Eh, enfim, algo que a gente sinalizou para f, acho que se tivesse, se a gente tivesse outras visões de outras pessoas relacionadas a essa temática, ajudaria muito ela a conseguir eh mapear os próximos passos do time. Isso para mim tá bem claro que para que a M consiga atender o que a gente tem de expectativa do ponto de vista de produto e tecnologia, a gente vai precisar ter uma parte do time especializada em tecnologia.  
**Aurelio Saraiva:** É assim, o time hoje não não tem engenharia. né? Eh, e por exemplo, ah, como que eu vou gerenciar permissão?  
**Rafael Leonardo:** Exatamente.  
**Aurelio Saraiva:** O pessoal não não passa paraa cabeça que eu tenho MPI, que eu tenho que gerenciar grupos, que eu tenho pensão em granulares, né?  
**Rafael Leonardo:** Exatamente.  
**Aurelio Saraiva:** É, mas eu aproveitar para conversar isso com a Fá, eu não conheço ela ainda, né? Eh, no próximo impressa.  
**Rafael Leonardo:** Boa. Perfeito, mano. E aí, vou te mandar agora o moedor que eu comentei. Deixa eu ca só o link aqui na Shopee mais, mas show de bola, pô.  
**Aurelio Saraiva:** Boa. E aí, e as saídas de falde, cara? Tem muita gente, né? Como é que tão lidando?  
**Rafael Leonardo:** Foi, foi. Ah, foi. Estamos lidando naquelas, né? A gente tirou o pé total assim do do acelerador e tal. E, pô, não tem muito eh não tem muito o que fazer, cara. Eh, acho que o pior já passou, não parece que mais pessoas estão considerando mercado. Pô, a Fá deu uma eh jogada de dinheiro no problema, digamos assim.  
   
 

### A transcrição foi encerrada após 00:28:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
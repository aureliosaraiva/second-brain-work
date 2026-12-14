# ð Observações  

 mai. 28, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjhUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?usp=drive_web&tab=t.3v6i0e7fw51g) 

  
  

### Resumo

Reunião focada na integração de documentos via metadados para otimização da escalabilidade de políticas antifraude.  
  
**Integração de documentos e metadados**  
Decidiu-se enviar todos os metadados dos fornecedores ao sistema de decisões para permitir a diferenciação e gestão eficaz de políticas de documentos estruturados e não estruturados.  
  
**Performance e arquitetura técnica**  
Proposta de encapsulamento de rotinas em corrotinas visa evitar travamentos por latência. A equipe também foca na correção de débitos técnicos na migração de 88 componentes de interface.  
  
**Atualização de fluxos sistêmicos**  
Finalizados os fluxos de substituição e adição de cartões via biometria e documentoscopia. O foco migra para o alinhamento de metadados entre os times técnico e de fraude.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Alinhar com Fraude: Discutir a estratégia de políticas com o time de fraude para alinhar os metadados e os requisitos de integração com o sistema de decisão.
  - \[Gustavo Akira Uekita\] Atualizar Evento: Incluir os metadados necessários no evento para que o sistema de decisão possa processar as informações corretamente.
  - \[Luiz Morais\] Ajustar Internacionalizacao: Finalizar a correção do suporte ao idioma internacionalizável e revisar o escopo dos pedidos de alteração de código.
  - \[Gustavo Akira Uekita\] Criar Plano de Acao: Criar o plano de ação no Jira para as tarefas relacionadas ao componente de residência e renda.

  
  

### Detalhes

  - **Análise do componente de residência e "spikes"**: Gustavo Akira Uekita está trabalhando na análise de componentes ("spikes"), especificamente focando no componente de residência e na política de chamadas para o sistema de decisões, dado que atualmente não há execução de políticas para essas funcionalidades. Gustavo Akira Uekita aponta uma preocupação técnica: o sistema de decisões, que é alimentado por um único ponto de extremidade (\*endpoint\*) para todos os documentos, não diferencia nativamente o tipo de documento (estruturado ou não estruturado), o que pode causar problemas quando a documentoscopia da "Verify AI" for integrada junto às existentes ([00:00:00](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.j1j3ourr0g58)).
  - **Integração de documentos e lógica de fraude**: Luiz Morais e Gustavo Akira Uekita discutem como o sistema de decisões trata os eventos, observando que ele atualmente não faz diferenciação baseada no evento em si, colocando todos na mesma categoria ([00:04:06](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.quxdbjnjcsjl)). Existe um risco de a política atual (estruturada) tentar processar documentos não estruturados caso os dois tipos coexistam, uma vez que o time de fraude trata essas como políticas distintas, mas o sistema de decisão atual não as separa ([00:03:03](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.d2i1y086dgoh)).
  - **Estratégia de escalabilidade e metadados**: Para solucionar a questão da escalabilidade e a diferenciação de documentos, a decisão tomada é enviar todos os metadados recebidos dos fornecedores para o sistema de decisões, permitindo que a equipe de fraude gerencie as políticas conforme necessário. Luiz Morais sugere o uso de linguagem comum para facilitar a manutenção e a identificação de problemas futuros na investigação, e o grupo concorda em adicionar identificadores de tipo de documento para auxiliar nessa classificação ([00:06:16](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.tveqkrpnnkv1)).
  - **Revisão de código e latência**: Luiz Morais propõe o encapsulamento de rotinas em corrotinas para evitar o travamento do sistema caso ocorra latência no sistema de decisão, evitando que a interrupção de um serviço trave o fluxo completo ([00:09:57](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.ktv6xnyd4w32)). Gustavo Akira Uekita concorda com a abordagem, visando otimizar a performance e reduzir a dependência de constantes limpezas de cache durante incrementos de provedores ([00:08:42](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.agt9y06k1d1j)).
  - **Migração de componentes de interface de usuário**: Luiz Morais está liderando a migração de 88 arquivos de componentes de interface de usuário, dividindo a tarefa em quatro solicitações de integração (\*pull requests\*) para facilitar a revisão e evitar conflitos ([00:10:54](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.54wcfghpoxtx)). Durante o processo, foi identificado um débito técnico relacionado à internacionalização (18N), que estava presente no código, mas não era utilizado, apresentando comportamentos inesperados; o plano é corrigir essa questão prontamente ([00:11:55](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.mtro7dlze19z)).
  - **Atualização de fluxos de cartões**: Gustavo Akira Uekita confirmou a conclusão de dois fluxos importantes: a substituição de cartão (\*card replacement\*) e o fluxo aditivo, ambos utilizando biometria e documentoscopia. Foi discutida a necessidade de sincronizar essas mudanças no "Microsoft Tool Kit" para garantir que o sistema reflita as alterações automaticamente, com sugestões de automatizar o processo de abertura de solicitações de integração para evitar perda de tempo ([00:14:05](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.hv3kesebapk1)).
  - **Alinhamento do "Spike" de residência e próximos passos**: Gustavo Akira Uekita está finalizando o "spike" do componente de residência e planeja alinhar com o time de fraude os metadados necessários para as chamadas de política ([00:15:10](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.q0vhdrbrzyf)). A equipe concorda que, uma vez definidos os dados, será necessário garantir que o sistema de decisões processe e salve esses metadados, com Gustavo Akira Uekita assumindo a responsabilidade de incluir esses metadados no evento e realizar a comunicação com a equipe responsável pela decisão ([00:17:31](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.kj9iimr24oqa)).
  - **Planejamento de demandas futuras**: A equipe discutiu o plano de ação para os componentes de residência e renda. Henrique Luiz Sousa sugere que, se possível, as tarefas sejam paralelizadas para acelerar a entrega, o que implicaria que Luiz Morais e Gustavo Akira Uekita pudessem trabalhar simultaneamente, caso a estrutura dos componentes permita essa independência ([00:19:39](https://docs.google.com/document/d/14uFl_RYVF455Pcw4TMjffMYbwupa88jqzUG4DAzShFo/edit?ouid=108913238464406425154#heading=h.cibmiwbqg2ue)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ihQtKzQonT5Pq8ONVZBfDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom, Erica,  
**Erika Miwa Takahama:** Bom dia. Tudo bom? Tudo bom?  
**Gustavo Akira Uekita:** Cou.  
**Erika Miwa Takahama:** Cansada já esperando a sexta-feira. Tá difícil.  
**Gustavo Akira Uekita:** Eu só, eu só tô analisando as coisas, fazendo os spikes.  
**Erika Miwa Takahama:** Tá muita, muito  
**Gustavo Akira Uekita:** Ah,  
**Erika Miwa Takahama:** spike.  
**Gustavo Akira Uekita:** tô fazendo do componente residência, né? Aí depois eu tô fazendo também da política chamada para 10, né? por causa que a gente não executa poder políticas em 10 até  
**Erika Miwa Takahama:** Ah, sim.  
**Gustavo Akira Uekita:** hoje.  
**Erika Miwa Takahama:** Preta isso aí.  
**Gustavo Akira Uekita:** Eh, tô além disso, eu tô pensando nos spikes, tá? percebi algumas outras coisas que a gente vai ter que falar com o pessoal de fraude,  
**Erika Miwa Takahama:** Eit sobrou de residência.  
**Gustavo Akira Uekita:** eh, é por causa de algumas coisinhas, mas assim, eh, pensa assim,  
**Erika Miwa Takahama:** Угуm.  
**Gustavo Akira Uekita:** a política hoje em dia ela pega de um end point que pega tudo, né, de todas as documentoscopias manager que a aquela pessoa fez, certo?  
   
 

### 00:01:42

   
**Gustavo Akira Uekita:** H, mas hoje só existe documentos com pias manager de documento estruturado, certo?  
**Erika Miwa Takahama:** Угу.  
**Gustavo Akira Uekita:** Quando a gente colocar o de residência, vai ter também os documentos CPS managers verify mas  
**Erika Miwa Takahama:** Угу.  
**Gustavo Akira Uekita:** que no é o mesmo end point, é o mesmo evento. Então, ou a política vai ter que saber como lidar com cada tipo de provedor ou cada tipo de documento, ela naturalmente tem que saber, mas ela normalmente não faz a diferenciação, né? Ou seja, ela sabe, por exemplo, na biometria, ela sabe lidar com as informações da Único e da Cerasma, por exemplo. Então, se não for nenhuma das duas, ela meio que descarta,  
**Erika Miwa Takahama:** Hum,  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** entendi.  
**Gustavo Akira Uekita:** Como são informações muito diferentes, a gente tem que conversar com fraude se isso não vai dar problema e também se não vai dar problema na política, porque as o que que fraude acha que é, né? Eh, Freud dividiu isso em documentos estruturados e não estruturados. A gente não, a gente analisa como autenticidade de documento,  
**Erika Miwa Takahama:** Tá aí.  
**Gustavo Akira Uekita:** que são dois conceitos diferentes, né?  
   
 

### 00:03:03

   
**Gustavo Akira Uekita:** Se eu for pensando,  
**Erika Miwa Takahama:** É que eu pensei que a gente também tava fazendo essa divisão. E aí, bom  
**Gustavo Akira Uekita:** bom dia. É,  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** tecnicamente a gente faz,  
**Erika Miwa Takahama:** dia.  
**Gustavo Akira Uekita:** mas não lógica, eh, não em domínio. A gente faz isso em diferenciação de provedor  
**Erika Miwa Takahama:** Ah, tá. Tipo, para único, é, para único não, para certa tem essa divisão.  
**Gustavo Akira Uekita:** para um docum Exato. Por exemplo, se é um documento não estruturado, vai para certo, se não for estruturado, vai para ser. Assim, é um problema, mas temos que eh eh falar com o fraud e discutir aqui internamente o que a gente pode fazer, né?  
**Luiz Morais:** Tá vendo como é que f isso aí? É para para distribuição,  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** esse é o menor problema, sendo bem sincero. Eh, a questão é, pensa assim, Luiz, a gente hoje em dia tem os drivers, né, lá do crio. Pro crio, é tipo assim,  
   
 

### 00:04:06

   
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** pro driver do crio, é debate em decisioning, certo? Decision não faz diferenciação por evento, do evento, né? Ou seja, o que tá dentro do evento tanto faz para decision. É o mesmo evento, eles coloca na mesma caixinha. Então pensa assim, quando a gente colocar documentoscopia de o verify AI, né? A gente colocou verify AI, é uma documentoscopia manager. Então se a é a mesma lap tiver dois duas documentoscopiadas manager, a política vai pegar as duas, mesmo ela sendo de documentos diferentes, né? Pode ser que aquela política seja documentos não estruturados e ela pegue documento o documento estruturado.  
**Luiz Morais:** Ele tá indo pela Lap. É, hoje ele trabalha com a o bio, com o doid, né?  
**Gustavo Akira Uekita:** Não, hoje em dia ele trabalha com a Láp de qualquer forma por causa que ele bate em decision não em não em trust. as políticas de  
**Luiz Morais:** você fala porque hoje hoje uma lápis só tem, por exemplo, uma documentoscopia com documento estruturado.  
**Gustavo Akira Uekita:** Isso no futuro.  
**Luiz Morais:** Aí pode ter também um documento não estruturado e e aí ele vai ter que discernir,  
   
 

### 00:05:18

   
**Gustavo Akira Uekita:** Isso quando a gente coloca é exato.  
**Luiz Morais:** não, ele não faz essa diferenciação ainda, né?  
**Gustavo Akira Uekita:** Por primeiro não precisa e segundo o time de fraude trata isso como coisas diferentes, né? ele trata como políticas diferentes. Então,  
**Luiz Morais:** E hoje é um só provedor,  
**Gustavo Akira Uekita:** poder,  
**Luiz Morais:** praticamente uma possivelmente uma só política,  
**Gustavo Akira Uekita:** exato.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Mas pensa assim, ã, a gente tava conversando sobre política de documentos não estruturados. H, se continuar do mesmo jeito, primeiro vai começar pode começar a falar documentos estruturados, a política de documentos estruturados, porque pode ser que pode ser que misture.  
**Luiz Morais:** vai misturar,  
**Gustavo Akira Uekita:** Ou seja, se eles pegarem o primeiro,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** como é possivelmente vocês estão fazendo hoje, ou seja, mais recente, eles podem pegar uma documentoscopia de documento não estruturado e eles farem por causa  
**Luiz Morais:** E aí, como faz?  
**Gustavo Akira Uekita:** disso.  
**Luiz Morais:** inclui um novo campo, por exemplo, tipo, alguma coisa assim, para eles eh discernirem lá na política, para eles considerarem,  
**Gustavo Akira Uekita:** Pode ser,  
   
 

### 00:06:16

   
**Luiz Morais:** né,  
**Gustavo Akira Uekita:** a gente pode incluir um novo um  
**Luiz Morais:** o tipo estruturado,  
**Gustavo Akira Uekita:** novo  
**Luiz Morais:** não estruturado, pensa direito de uma forma escalável que futuramente vá mudar.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Acho que depende da quantidade de de providers que a gente pode ter no futuro, né? Porque se for dois tipos, talvez tem que ser duas dois driver lá, duas políticas. Se pode ter mais do que duas políticas já do tipo, não sei, pode mudar, tem que pensar algo assim que consiga escalar quando tiver novos prováveis ou novas eh políticas, se precisar de mais política, né?  
**Gustavo Akira Uekita:** novos providers sempre vão ser um problema por causa que na política eles gostam de ter todas as variáveis. Não tem muito que a gente consiga fazer sobre isso. A única coisa que a gente pode fazer é a gente disponibilizar todo o metadata que chega dos nossos fornecedores.  
**Luiz Morais:** É, é uma boa. E deixa que eles organizem.  
**Gustavo Akira Uekita:** Eles se virem.  
**Luiz Morais:** Se a gente conseguir pensar em algum parâmetro que fique fácil da gente e eles entenderem qual é o critério, é bom para trobos etc.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Mas eu gosto,  
   
 

### 00:07:23

   
**Gustavo Akira Uekita:** A gente pode pensando Uhum.  
**Luiz Morais:** eu gostei da ideia de mandar e deixar mandar todos os metadatados.  
**Gustavo Akira Uekita:** É, a gente pode mandar todos os metadatados, adicionar alguns nossos, né, por exemplo, como você falou, do tipo de documento, mas isso tem que tá combinado com fraude. Então, tipo, de qualquer forma, a gente vai ter que conversar com fraude, conversar com motores, fazendo as modificações, principalmente no que já tá existente, né, em produção,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** pra gente não quebrar ninguém, né, no processo de subida.  
**Luiz Morais:** Isso aí só um último comentário, não querendo overendir, mas só para facilitar a manutenção trobo de futuro. Aí ter alguns campos com linguagem bíqua que tanto a gente entenda quanto eles entendam facilita no futuro de algum a gente for investigar.  
**Gustavo Akira Uekita:** Eh, a gente pode fazer o seguinte,  
**Luiz Morais:** Eu não vou direito.  
**Gustavo Akira Uekita:** eh, temos algumas coisas que eles entendem, como, por exemplo, se a gente colocar que foi pelo verify AI, eles vão entender. por exemplo, lá no motores. Temos alguns conceitos que a gente considera diferente, mas eu não importa tanto para esse fluxo, né? por exemplo, eles entendem documentoscopia como processo inteiro, não conções, eles não dividem em gestão em documentoscopia, mas no geral, se a gente colocar verify documento estruturado, eu acho que eles já conseguem entender o que que a gente tá  
   
 

### 00:08:42

   
**Gustavo Akira Uekita:** fazendo.  
**Luiz Morais:** Entrou  
**Gustavo Akira Uekita:** Boa, vamos para Da para não também não tirar passar. A gente tá já pegando pro pós da pro da préda né pessoal?  
**Luiz Morais:** no  
**Gustavo Akira Uekita:** Desculpa aí pegar um tempo, pegar um tempinho antes. Eh, bora. Ó o Thiago já  
**Luiz Morais:** Thiago avisou e ele avisou que não ia entrar.  
**Gustavo Akira Uekita:** falou.  
**Luiz Morais:** Eu deixei um review último no TR dele. Aí ele disse que ia fazer lá o ajuste.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** eu eu ia colocar eu vou colocar um comentário em cima depois, só para gente pensar no em alguns pontos, mas eh tá bom. Eh, no geral não é uma solução ruim, só me incomoda a gente tá descartando caixa toda vez que a gente fizer um incremento, né? Tipo, você faz o incremento, dá invalidate e não ressar, como são muitas vezes que vai inconementar o provider, né, durante a sessão, durante o durante o tempo, eu acho que a gente começa a invalidar muito o cachê,  
**Luiz Morais:** Essa aí já na outra parte,  
**Gustavo Akira Uekita:** tá?  
**Luiz Morais:** né?  
   
 

### 00:09:57

   
**Luiz Morais:** A parte que eu coloquei é mais é uma uma parte lá que seria bem barato colocar  
**Gustavo Akira Uekita:** Ah, não.  
**Luiz Morais:** o e o o rotines porque ia travar quando a latência aumentar  
**Gustavo Akira Uekita:** Sim, sim, sim, sim. Eu vi.  
**Luiz Morais:** e pode aumentar o risco de travar. É uma coisa até rápida, só encapsular no corrotinos.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Aí essa parte aí  
**Gustavo Akira Uekita:** E é é só por uma questão de a gente não ficar batendo toda hora no mundo,  
**Luiz Morais:** também  
**Gustavo Akira Uekita:** né? Tipo, eu tô pensando mais no fluxo inteiro,  
**Luiz Morais:** é aquele que eu que eu sugeri também é para se tiver latência e não ficar  
**Gustavo Akira Uekita:** tipo,  
**Luiz Morais:** travando caso o MO não responda. Ô, não responda não,  
**Gustavo Akira Uekita:** é sim,  
**Luiz Morais:** caso fique lento, né?  
**Gustavo Akira Uekita:** é só uma questão de, tipo, a gente vai bater bastante no mundo do jeito que tá feito, mas bora lá. Yes.  
**Luiz Morais:** Eh, eu movi essa de configurar o roteamento para block porque tinha dependência nessa outra. Então, deixei pausada.  
   
 

### 00:10:54

   
**Luiz Morais:** Isso, deixei pausada e puxei essa outra aí. Migrar os componentes de UI. Eh, essa daí é a maior, tem 80, a maior assim, maior que envolve criação, migração, porque tinha um envolvia até 100, mas era muito scap, que é boiler plateado criado pelo próprio eh monorre. Mas essa daí 88 arquivos nossos mesmo, tinha que migrar e aí ia ficar muito pesado o review. Eu quebrei em quatro review média 22 cada um. ainda ficaram grandes. Por exemplo, tem um PR só que vai mandar todos os SDK juntos e já está  
**Gustavo Akira Uekita:** Foi só para mim ou Luiz?  
**Luiz Morais:** na  
**Gustavo Akira Uekita:** Foi para debaixo do arquá.  
**Luiz Morais:** fila.  
**Henrique Luiz Sousa:** É, o seu, o áudio ficou ficou bem abafado,  
**Gustavo Akira Uekita:** Seu áudio ficou bem ruim.  
**Henrique Luiz Sousa:** estranho.  
**Luiz Morais:** Fado, né?  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** Então que é isso?  
**Gustavo Akira Uekita:** Pensei que tinha sido sido só para mim.  
**Luiz Morais:** Melhorou agora?  
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** Melhorou.  
**Henrique Luiz Sousa:** eu vi a Érica até mexendo no fone ali também.  
   
 

### 00:11:55

   
**Luiz Morais:** Melhorou.  
**Gustavo Akira Uekita:** Foi, foi, foi, foi.  
**Luiz Morais:** Agora eu vou ver aqui porque tem uma configuração de abafamento de ruído.  
**Henrique Luiz Sousa:** Melhorou.  
**Luiz Morais:** Pode posso ter alterado aqui sem querer. Eh,  
**Gustavo Akira Uekita:** О.  
**Luiz Morais:** sim, como eu falei, quebrei quatro PRs, já coloquei já o primeiro PR aberto. Aprendi mais uma coisa legal que foi o staker de PR. Ele separa o PR da melhor forma, a melhor prática para mandar eh isso. Fica tudo separadinho lá, facilita, evita conflitos. Eh, tô vendo lá o Aurélio já colocou um questionamento sobre 18N. O Cláudio aqui alucinou porque uma hora ele falou que tinha, outra hora ele falou que não tinha. A hora ele falou que tinha, mas não tá sendo usado. Mais um débito técnico do nosso mini, do nosso eh antigo aí que tinha,  
**Gustavo Akira Uekita:** Microfon.  
**Luiz Morais:** mas não usava. E tinha um fallback que ele ele engolia o inglês. Aí então ele tinha um 8N, mas não se via nada,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** só.  
   
 

### 00:12:52

   
**Luiz Morais:** Aí eu acho que eu vou já arrumar isso aqui que vai ser rápido, mas é só comentário rápido aí. Então a a o escopo da p gente aumentar, eu tô sentindo que ajuda, obviamente a revisão, mas se a gente aumentar demais vai evitar que perceba coisas assim como a I alucina, né? Então a gente vai dar mais brecha para ir alucinar e e o humano não vê. Então ficou equilibrada aí a o escopo.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Então é isso, tô nesses quatro aí até o final do dia eu zero ele porque é o maior de todos aí e estamos muito próximos já de zerar já o fronte da biometria também, a migração de fronte. Falta acho que dois ou três cardson. Eu estou também agora revisando o  
**Gustavo Akira Uekita:** o meu pike e vai já já vai ter o  
**Luiz Morais:** Barir.  
**Gustavo Akira Uekita:** segundo. Daqui a pouquinho eu libero de política.  
**Luiz Morais:** Ла. Yeah.  
**Gustavo Akira Uekita:** Falando nos meus cards, ã, esse cara foi para Don, que dois cards foram para Don, que foi adicional fluxo de eh card replacement e de aditive, ou seja, tem o se top up de aditivo que vai utilizar biometria e documentoscopia.  
   
 

### 00:14:05

   
**Gustavo Akira Uekita:** E também temos o card replacement lock flow, que é um novo fluxo de cartões, eh, que é um fluxo aonde o cliente tinha um cartão, ele perdeu ou sei lá, aconteceu alguma coisa com o cartão e ele precisa de um replacement, né, que é um novo. Ah, eu acho, já adicionei tanto no Microsoft Tool Kit quanto em Trust. Beleza, Claudinho? tava fazendo isso enquanto fazer o PR, então a gente não perdemos  
**Luiz Morais:** É uma coisa que a gente poderia,  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** quando a gente for implantar harness colocar o Microsoft do kit para refletir  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** automaticamente.  
**Gustavo Akira Uekita:** Flow, ir no platform biometric Trouflow, abrir os dois PR ao mesmo tempo, ficaria mais  
**Luiz Morais:** Isso. ou então escutar PR, se tiver mudança de contrato,  
**Gustavo Akira Uekita:** rápido.  
**Luiz Morais:** ele já vai e reflete pro Microsoft do kit, já deixa o PR aberto.  
**Gustavo Akira Uekita:** Também as mudanças no Microsoft Kit em relação ao que a gente tem test, mas era bom a gente uma hora dar uma olhada. A em relação ao componente de residência, eu deixei pros meninos, né, o MD para eles darem uma lida.  
   
 

### 00:15:10

   
**Gustavo Akira Uekita:** Eh, ao mesmo tempo que eu tava vendo as coisas da política, a integração com 10, eh, maioria das coisas do do desse spike já estão prontos, tá? Eu tô vendo só alguns pontos a alinhar com 10 e com a o time de fraude, eu já tô colocando eles no spike, propósito de soluções, etc., Mas tem alguns pontos que realmente não dá pra gente decidir aqui internamente. E também tem alguns outros pontos, como por exemplo, tem política para que dá erro, fica com status de erro. Eu tô escrevendo lá como a gente vai fazer o fall. Se vocês aí depois quando eu terminar, se vocês concordarem com tudo, a gente pode ir conversar com com o time de Felud, porque querendo ou não, sem a sem a política tá pronta, eu não sei muitas informações, por exemplo, ã, metadados que a gente vai mandar, assets, qualquer coisa em relação a isso, se é para mandar todas as persions que tem relação, ou seja, se tiver um uma external ID com todas com multipersion, né, que é possível. Eh, é para mandar todos como participantes. Aí umas algumas dúvidas. Pode falar,  
**Henrique Luiz Sousa:** Boa.  
   
 

### 00:16:30

   
**Henrique Luiz Sousa:** Eh, a gente precisa só precisa fechar o que a gente vai mandar no no evento,  
**Gustavo Akira Uekita:** Henrique.  
**Henrique Luiz Sousa:** tá? De de conclusão. E Deci nem vai consumir isso e a política vai se basear no que a gente passou. Então, eu acho que o alinhamento é com o time de fraude. Aí me passa o que a gente precisa. Me, ou melhor, a gente pode abrir uma uma trades, eh,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** alinhando o que eles precisam na resposta pro no evento, pro driver, né? Se a gente entende que já vai mandar os metadados, já vai mandar as informações, talvez já esteja completo para eles. E aí eles quem vão mapear o que o que eles precisam ali na criação com driver,  
**Gustavo Akira Uekita:** Ah, sim. Eh,  
**Henrique Luiz Sousa:** tá?  
**Gustavo Akira Uekita:** era só uma questão em relação a informações que manda diretamente na política que isso porque tem  
**Henrique Luiz Sousa:** Na execução da política,  
**Gustavo Akira Uekita:** duas coisas,  
**Henrique Luiz Sousa:** tá?  
**Gustavo Akira Uekita:** né? Tem a chamada paraa política,  
**Henrique Luiz Sousa:** Uhum. Uhum.  
   
 

### 00:17:31

   
**Gustavo Akira Uekita:** que é lá onde a gente manda os participantes, tudo que a gente manda,  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** tipo assets.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** E temos o driver, beleza? o driver.  
**Henrique Luiz Sousa:** Tá. Não, beleza.  
**Gustavo Akira Uekita:** Realmente a gente vai mandar tudo tanto que tem uma tarefa para isso.  
**Henrique Luiz Sousa:** Uhum. Tá. Entendi seu ponto. Eh,  
**Gustavo Akira Uekita:** Mas  
**Henrique Luiz Sousa:** aí acho que vai ser mais no momento da construção da política, como que a gente identifica aquela proposta,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** né? Eh,  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** como então vai vai ser prov vai ter provavelmente a LAP, né?  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** H, você falou dos participantes, né? Então, talvez vai ter que mandar o a person dela. Boa. Mas entendi agora, eh, nesse caso, a gente vai descobrir só quando a política tiver sendo criada. Ainda assim, é um, vai ser um alinhamento no junto ali com o time de fraude para identificar,  
**Gustavo Akira Uekita:** Beleza.  
   
 

### 00:18:21

   
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** beleza?  
**Gustavo Akira Uekita:** são esses os praticamente os últimos pontos de do Spike. Eu eu à tarde provavelmente já vou mandar para o time analisar. E se der, aí eu já mando pro time o Aí eu já vou pegar a tarefa de colocar o metadado no  
**Henrique Luiz Sousa:** no  
**Gustavo Akira Uekita:** evento. Eu tava tentando lembrar o nome. Eu vou colocar o metadata no evento e conversar com Decision,  
**Henrique Luiz Sousa:** evento.  
**Gustavo Akira Uekita:** porque 10 precisa ouvir o metadato. Vocês precisam salvar aumentadato lá dentro do deciso.  
**Henrique Luiz Sousa:** Ah, boa. Beleza.  
**Gustavo Akira Uekita:** Beleza? Mais algum ponto, pessoal?  
**Luiz Morais:** Não. M.  
**Gustavo Akira Uekita:** Boa. Eh, terminando terminando tudo isso aí, a gente pode começar a falar sobre o plano de plano de ação da da IA, né? Pra gente, eu vou criar o plano de ação, a gente pode ir discutindo em cima. Tendo isso pronto, praticamente vai aí a gente precisa decidir como a gente vai, o plano de ação vai criar as tarefas em si, né, pro giro.  
   
 

### 00:19:39

   
**Gustavo Akira Uekita:** E aí eu já salvo todas as tarefas e a gente alguém começa a atacar, né, que a ideia é uma pessoa só atacar. Eu entendi.  
**Luiz Morais:** Daí é de qu mesmo?  
**Gustavo Akira Uekita:** Componente, componente de residência.  
**Luiz Morais:** Ah, entendi. Você falou plano de ação da EL que a gente fazer outra demanda aí.  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** Entendi. Boa.  
**Henrique Luiz Sousa:** o se o componente de residência for paralelizável, a gente pode atacar em dois, tá? Então, eh, a nossa prioridade é fechar componente de renda, ô, de endereço e depois e renda também, né? Então, se a gente tá num momento que dá para paralelizar, aí o o Luís para um pouquinho essa migração do de biometria e documentoscopia, entra junto na na atividade pra gente entregar o quanto antes.  
**Erika Miwa Takahama:** Mas aí o Luiz puxando renda e o a Kira puxando residência.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** at  
**Erika Miwa Takahama:** É  
**Henrique Luiz Sousa:** Pode ser uma estratégia também.  
**Erika Miwa Takahama:** isso?  
**Henrique Luiz Sousa:** Se se der para paralelizar a um componente primeiro, a gente entregaria mais rápido, né?  
   
 

### 00:20:48

   
**Henrique Luiz Sousa:** Então, av,  
**Erika Miwa Takahama:** Eu não sei se tem uma problema só porque a estrutura da página,  
**Henrique Luiz Sousa:** eh,  
**Gustavo Akira Uekita:** Угуm.  
**Erika Miwa Takahama:** pensando em fronte, tá? Não sei se também teria essa dependência, mas é muita coisa vai pegar referência ao outro assim.  
**Henrique Luiz Sousa:** tá.  
**Luiz Morais:** Ô  
**Erika Miwa Takahama:** Então, se a gente fizer o eh residência, ela isso seria viria como base para renda e vice-versa, né? esse problema.  
**Henrique Luiz Sousa:** É, é, mas é aí que a gente vai precisar avaliar no refinamento o que o que é possível paralelizar. Se não for possível, tudo bem. Uma pessoa puxa e depois a gente coloca outro na sequência. Mas só pra gente ter essa atenção da de olhar para essa paraa prioridade primeiro e ver o como  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** que a gente consegue garantir a conclusão dela,  
**Gustavo Akira Uekita:** Mas, mas provavelmente vai dar para paralisar por causa que a gente tá tratando como dois spikes diferentes,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** tá pessoal? a questão da política em si, ou seja, a integração com 10 que a gente vai precisar para integar o componente e o componente em si são eu dividi em dois spikes.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Ô, valeu pessoal, um bom dia,  
**Luiz Morais:** Valeu,  
**Gustavo Akira Uekita:** um bom trabalho e um bom almoço.  
**Henrique Luiz Sousa:** Valeu,  
**Luiz Morais:** bom dia,  
**Erika Miwa Takahama:** Valeu,  
**Luiz Morais:** pessoal.  
**Erika Miwa Takahama:** gente.  
**Henrique Luiz Sousa:** gente.  
**Erika Miwa Takahama:** Tchau. Tak.  
**Luiz Morais:** Ciaau coau  
**Gustavo Akira Uekita:** Ciao. Ciao.  
**Apresentação de Gustavo Akira Uekita:** M.  
   
 

### A transcrição foi encerrada após 00:22:10

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
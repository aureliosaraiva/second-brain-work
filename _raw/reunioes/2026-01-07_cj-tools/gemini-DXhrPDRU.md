# ð Anotações  

 7 de jan. de 2026

## CJ Tools

Convidados [Andre Zandona](mailto:andre.zandona@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Luiza Ronzani](mailto:luiza.ronzani@creditas.com.br) [Leonardo Luciano Da Silva](mailto:leonardo.silva1@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Mariane Luiz Alves Costa](mailto:mariane.costa@creditas.com) [Pedro Freitas](mailto:pedro.freitas@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~igor.oliveira@creditas.com~~](mailto:igor.oliveira@creditas.com) [~~Renato Gonçalves~~](mailto:renato.goncalves@creditas.com.br) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [CJ Tools](https://www.google.com/calendar/event?eid=N2MxNWU3YW1hbjkxczRwZjQ2ODcyMjhuYTVfMjAyNjAxMDdUMTIxNTAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.4b06m7l33mck) 

  

### Resumo

Luiza Ronzani levantou a existência de cerca de 20 oportunidades de ajuste com a operação e a necessidade de apoio de Eduardo Maçan e Igor para a priorização da ingestão de dados da API Zorro no ambiente analítico, um tópico já discutido com Fernanda Teixo e Dani Luz. Eduardo Maçan concordou em envolver Igor e a equipe de dados para definir uma estratégia de ETL "de trás para frente" para a Zorro, focada em extrair dados brutos e traduzi-los para o modelo analítico desejado, evitando repetir problemas passados causados pela adoção do modelo do fornecedor. Gabriel Mocelin sugeriu que a extração total de dados brutos da Zorro pode não ser necessária para o produto Auto Fin, mas é crucial para o produto Benefícios. Luiza Ronzani ficou responsável por agendar uma conversa com Gabriel Mocelin e Dani Luz sobre a necessidade de dados da Zorro por produto. Eduardo Maçan alertou sobre a iniciativa de revisão arquitetural geral das BUs (que afetará autos e home, já em curso em seguros) e a necessidade de reestruturar MDOs e substituir aplicações legadas, como o "minutador de home," com o foco em 2026 sendo a "reconstrução interna" e melhoria da estrutura de dados, sendo o Portal de Operações o local ideal para substituir essas aplicações. Luiza Ronzani também planeja reviver o material sobre o mapa de ferramentas para dar continuidade ao plano de migração gradual de ferramentas.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Problemas e Priorização de Dados** Luiza Ronzani levantou que existem cerca de 20 oportunidades de ajuste com a operação, sem serem críticas, e a necessidade de apoio para a priorização da ingestão de dados no ambiente analítico. O problema já havia sido discutido com Fernanda Teixo e depois com Dani Luz, que solicitou mais informações, ciente da complexidade da API da Zorro para ingestão de dados. Luiza Ronzani pediu apoio de Eduardo Maçan e Igor para essa priorização, já que a equipe precisa utilizar esses dados.
  - **Estratégia para Ingestão de Dados da Zorro** Eduardo Maçan concordou com a necessidade de envolver Igor e o time de dados para definir uma estratégia para o ETL, mencionando que a abordagem deve ser de "trás para frente", definindo primeiro o que precisa ser acompanhado e qual o modelo Creditas de dados para isso ([00:01:04](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.e94bot59flcc)). Ele argumentou que adotar o modelo de dados do fornecedor (como aconteceu com a Salesforce, gerando problemas na migração) não é sustentável e gerou acoplamento excessivo no core de auto e equity, impedindo melhorias na aplicação ([00:02:28](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.5w28ueja9hmt)). O consenso é extrair a informação bruta da Zorro e traduzir para o formato analítico desejado, seguindo três passos: definir a informação, definir a estrutura de dados necessária, e determinar como puxar e traduzir os dados brutos da Zorro ([00:03:41](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.56z718uk005d)).
  - **Análise da Necessidade de Dados da Zorro por Produto** Gabriel Mocelin sugeriu que talvez não seja necessário extrair todos os dados brutos da Zorro, especialmente para o produto Auto Fin, que utiliza o Loan Application e onde grande parte dos dados de evento e de etapas de troca podem ser obtidos a partir dos dados já existentes internamente ([00:04:56](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.qi16uakivt0t)). No entanto, para o produto Benefícios, que tem a esteira e parcerias rodando dentro da Zorro, será necessário entender a extração de dados brutos ([00:06:06](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.fsdqrqetpvvb)). Eduardo Maçan reforçou que deseja evitar a extração bruta e levar o formato externo diretamente para a área de dados, para não repetir problemas passados, priorizando o controle sobre o esquema e o modelo de dados ([00:07:13](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.y8m2zgydbaup)). Luiza Ronzani ficou responsável por agendar uma conversa com Gabriel Mocelin e Dani Luz sobre este tema ([00:08:25](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.166ed7w05xw3)).
  - **Continuação do Plano de Migração de Ferramentas** Luiza Ronzani mencionou o ponto de Túlio sobre a construção e continuação do plano de migração gradual das ferramentas. A tarefa é finalizar o mapa das ferramentas utilizadas, incluindo perfis de uso e custos, para definir as prioridades de ataque. Luiza Ronzani planeja reviver este material durante a semana ([00:08:25](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.166ed7w05xw3)).
  - **Revisão Arquitetural e Impacto em MDOs** Eduardo Maçan compartilhou que a empresa está definindo prioridades e a estrutura para 2026, com uma das iniciativas prioritárias sendo a revisão da arquitetura geral das BUs. Isso já está em curso em seguros e será discutido para autos e home. Essa revisão implicará na necessidade de reestruturar os MDOs e possivelmente substituir aplicações legadas, como uma aplicação desktop em Home ([00:09:41](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.35wb5claoboq)). Ele alertou que isso resultará em um "tsunami de trabalho" de apoio para as outras equipes, e que a expectativa para 2026 é de um foco na "reconstrução interna", na melhoria de backends e da estrutura de dados para habilitar automação e IA ([00:12:44](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.6xjqnv1hc8bn)).
  - **Exemplo de Aplicação Legada em Home** Luiza Ronzani e Eduardo Maçan discutiram a "ferramenta que é instalada no desktop em home" — o "minutador de home" — que é uma aplicação antiga e nunca foi integrada, sendo um exemplo de "gambiarra" ou "puxadinho" de uma área extinta de "producto hacking" ([00:12:44](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.6xjqnv1hc8bn)). Eduardo Maçan enfatizou que, como parte da revisão arquitetural, o Portal de Operações deverá ser o local para substituir essas aplicações ([00:11:25](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.vbved8o1pxzv)).
  - **Impacto da Revisão de Seguros no Portal de Operações** Eduardo Maçan explicou que na revisão de arquitetura de seguros, a ideia é ter um processo de vendas mais online e com maior autosserviço, reduzindo a necessidade do consultor de seguros. Isso implica na necessidade de substituir o sistema OGM por um admin mais básico, que para Eduardo Maçan, faria sentido ser construído como interface dentro do Portal de Operações para os profissionais de seguros. Essa dependência já foi considerada no planejamento, e o trabalho deve começar no primeiro trimestre ([00:09:41](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.35wb5claoboq)) ([00:16:42](https://docs.google.com/document/d/1YQe0t0D-B7W6Bo08LML5yqMHV9wFEQ_61XmDXhrPDRU/edit?ouid=108913238464406425154#heading=h.7bkc8q10x8hd)).

### Próximas etapas sugeridas

  - Luiza Ronzani, Eduardo Maçan e Gabriel Mocelin agendarão um horário esta semana para discutir a priorização da ingestão de dados e as necessidades da Dani Luz.
  - Luiza Ronzani reviverá e finalizará o mapa da construção e continuação do plano de migração gradual das ferramentas para ter uma noção prática dos perfis que utilizam, os custos e onde atacar.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9Cdd_07dwzUHf9fRpFLSDxIQOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 7 de jan. de 2026

## CJ Tools - Transcrição

### 00:00:00

   
**Luiza Ronzani:** umas 20 oportunidades aí de coisas que a gente já tá tocando e ajustando junto com a operação. Eh, nada eh absurdo e crítico para pausar qualquer coisa, mas são coisas aí que fazem parte. Eh, a gente só tá precisando aí,  
**Eduardo Maçan:** Sim.  
**Luiza Ronzani:** hoje eu puxei a webque só para conversar com eles, porque a gente tem algumas dúvidas aí, alguns problemas que eles vão conseguir solucionar um pouco mais rápido. Eh, e aí a outra coisa que tava já no radar e aí tava com o Túlio, mas eu acho que a gente vai precisar de um esforço aí tanto seu quanto do Igor, que é a priorização da ingestão de dados na nosso ambiente analítico, tá? a gente já tinha levado essa essa essa pauta paraa Fernanda Teixo enquanto a Dani Luz estava de férias, mas o Túrio levou pra Dani e aí ela ainda quer um pouco mais de informação e se realmente vale a pena, uma vez que ela sabe que a API da Zorro para injeção de dados é um pouco mais complexa. Eh, e aí o pessoal ele vai precisar realmente utilizar essa eh esses dados aí no nosso ambiente. Então eu queria mais esse apoio assim, não sei o que falta ou não sei se o Igor também já começou a tocar alguma coisa em paralelo com a Dani.  
   
 

### 00:01:04

   
**Eduardo Maçan:** Tá. Não, não, não, não sei. Eh, não sei dizer. A gente teria que checar com ele aqui. O Marcelin comentou comigo, a gente teve um papo ontem. Eh, acho que primeiro eu não tenho muita muita noção da nossa estrutura para para ETL aqui dentro,  
**Luiza Ronzani:** อ  
**Eduardo Maçan:** se a gente tem ali alguma ferramenta, porque em geral essas coisas não tem muito segredo. Você tem, sei lá, a Seos Force tinha um modelo de consulta para exportação de dados, a Zorro vai ter outra. A gente, o que eu tava falando pro pro Mcirin é, a gente precisa definir, eu eu acho que a gente tem que olhar de trás para frente isso, ver o que que a gente precisa acompanhar. Eh, a partir do que a gente precisa acompanhar, a gente tem um modelo Creditas de dados para para essas coisas e aí a gente vê como é que a gente faz para traduzir o que a gente recebe da Zorro para esse formato, pra gente importar no no nos no ambiente analítico. Por quê? Porque senão a gente cai no cenário que a gente que eu entendi que a gente caiu com a Salos Force. A gente simplesmente pegou o modelo de dados que a Seos Force oferecia, importou para dentro do nosso modelo analítico e começou a fazer tudo a partir dali.  
   
 

### 00:02:28

   
**Eduardo Maçan:** Quando a gente migrou para outro para outro fornecedor, aquele modelo analítico não fazia mais sentido. Isso a gente tá a gente tá sofrendo isso também. Eh, ou aliás, sofreu, né? Agora o caminho vai ser outro em eh na substituição do core de autoe equity. A gente fala, vamos mexer no core a gente descobriu que a gente não podia mexer no core porque senão a gente ia quebrar o modelo de dados que ia para para pro para pro ambiente analítico e e gerava também um monte de coisa. Então assim, dois cenários ruins. A gente migrou um fornecedor, ele perdeu o modelo analítico no nesse nosso aqui e no outro o acoplamento era tão grande com o modelo analítico que a gente não podia mexer na aplicação mais eh sobre o risco de melhorar a aplicação sobre o risco de quebrar esses modelos. Então, o jeito certo da gente fazer isso, ao meu ver, é olhar que necessidade a gente tem, levantar que necessidade de relatórios e e acompanhamento que a gente tem, criar um modelo de dados junto do pessoal de de dados lá, porque eles têm uma eh uma expertise muito mais concentrada nisso do que o time de engenharia. E aí depois a gente fazer a integração.  
   
 

### 00:03:41

   
**Eduardo Maçan:** Então agora precisamos, acho que a gente começa puxando o fio a partir daí, na minha opinião, ver o que que a gente precisa oferecer de de informação, de analítica em cima dessa do do que tá rolando lá dentro do Zorro agora. Não sei se vocês concordam, tem alguma faz sentido para vocês?  
**Gabriel Mocelin:** Faz bastante sentido para mim. Mas bom, a gente já convergido já para para essa ideia, né? Legal. Ouv do dos demais.  
**Eduardo Maçan:** É, você não vale porque a gente já debateu isso.  
**Gabriel Mocelin:** É, exato.  
**Luiza Ronzani:** Faz sentido, mas eu não sei até que ponto que a Zorro ela ela consegue trazer informação da maneira que a gente  
**Eduardo Maçan:** E então, pois é, eh,  
**Luiza Ronzani:** precisa.  
**Eduardo Maçan:** a gente precisa definir o que a gente precisa de informação. Azorro provavelmente não vai dar informação nesse formato. A gente vai precisar extrair a informação bruta dentro da Zorro,  
**Gabriel Mocelin:** M.  
**Eduardo Maçan:** traduzir para um formato que atende esse modelo de de de analítico que a gente quer. E só que a gente precisa primeiro definir é qual que é a informação que a gente quer, qual que é a estrutura de dados que a gente precisa ter para oferecer essa informação.  
   
 

### 00:04:56

   
**Eduardo Maçan:** E aí como é que a gente puxa isso bruto da Zorro e traduz para esse formato. Acho que são esses três passos aqui que a gente precisa ter. E eu não sei aqui na Creditas se a gente tem alguma eh sei lá,  
**Luiza Ronzani:** О.  
**Eduardo Maçan:** em outras empresas que eu trabalhei, a gente usava o Ach airflow. Aí você definia lá suas fontes de dados, que tipo de transformação ele precisava fazer e para onde ele carregava essa informação transformada, né, que é o ETL, extract loads, né? Eu não sei o que que a gente usa aqui, se eu acho que tem alguns times que usam o próprio make para fazer isso, pelo que eu me lembro, não sei se a gente tem um padrão, isso que eu queria entender melhor com o time de dados, mas eu fiquei sabendo disso ontem também, né? Então acho que a gente a gente pode puxar o pessoal lá de de dados para entender isso.  
**Gabriel Mocelin:** Perfeito, perfeito. Eu acho que tem tem grandes possibilidades e a gente talvez nem precisar é bater no azul. Aí, por isso vale o aprofundamento do time de de data, porque a Zoro tá sendo, por exemplo, para alto fim, para benefício sim, mas para alto fim, por exemplo, que é o case mais complexo, ela é só um carterizador.  
   
 

### 00:06:06

   
**Gabriel Mocelin:** Então tem troca de etapa ali dentro que eu posso pegar pelos steps de low application e essa análise pode ser feita a partir dos dados que a gente já tem dentro de casa, não necessariamente ali. Agora, benefícios, não, benefícios de fato,  
**Eduardo Maçan:** Eh,  
**Gabriel Mocelin:** a gente vai ter que olhar dentro.  
**Eduardo Maçan:** Autofim usa lo application, né? Tá tentando recuperar da memória aqui.  
**Gabriel Mocelin:** Isso,  
**Eduardo Maçan:** Então, é,  
**Gabriel Mocelin:** isso,  
**Eduardo Maçan:** tá.  
**Gabriel Mocelin:** isso. Autofim usual application e as informações estão lá. Eh, troca de step. que é conforme a as etapas foram avançando, a gente consegue ter um se a gente entender quais steps efetivamente e a gente tem isso bem bem endereçado na Zorro, a gente pode até usar o Zorro como uma cola agora, eh, quando ele é atribuído para alguém e quando ele é desatribuído. A gente consegue ter métricas, que é algo que o pessoal eh ficou um pouco cego nesse momento de quanto tempo tá levando uma análise, por exemplo. Então esse tipo de de coisa acho que a gente consegue fazer via low application mesmo, os dados que de eventos de lication, mas obviamente precisa do time e a expertiz do time de dados. Eu tô só levantando uma possibilidade aqui.  
   
 

### 00:07:13

   
**Gabriel Mocelin:** Benefícios não, benefícios não tem muito o que fazer. A gente vai ter que de fato entender porque a esteira tá rodando e parcerias tá rodando dentro da Z, né? Então não tem muito para onde correr mesmo. Então esse tipo de coisa a gente é interessante que a gente comece talvez trocar uma ideia ali com com o time de data, não sei, talvez municiar um pouco mais a de informações a Dani Luz ali para ela conseguir nos  
**Eduardo Maçan:** Eh, o que eu gostaria de evitar a tentação o máximo possível seria a gente fazer,  
**Gabriel Mocelin:** auxiliar  
**Eduardo Maçan:** tipo, uma extração bruta de um formato do externo, tipo da Zorro,  
**Gabriel Mocelin:** da Z.  
**Eduardo Maçan:** levar desse jeito para dados e extrair informação a partir daí, porque aí a gente cai no mesmo cenário que a gente caiu com a C lá com com o cord de autos também.  
**Gabriel Mocelin:** Uhum.  
**Eduardo Maçan:** Então vamos tentar fazer de um jeito que a gente tem essa o controle sobre o esquema, sobre o modelo de  
**Gabriel Mocelin:** Uhum.  
**Eduardo Maçan:** dados.  
**Gabriel Mocelin:** De acordo. Boa. Acho que esse talvez seja o ponto mais latente assim que o pessoal tem reclamado mais. Não, não, pessoal, pelo menos para mim, não tem chegado muita gente reclamando, mas algumas pessoas me acabaram questionando após a nossa virada, né?  
   
 

### 00:08:25

   
**Gabriel Mocelin:** Mas acho que de qualquer forma quase nenhum bug a gente teve. Isso é assim trazendo pros demais aqui, pro André, pro Léo, pra Mari também que tá aí. Então, quase nenhum bug nas nossas entregas, assim, eh, uma que outra coisinha fácil de resolver e as melhorias que a que a Lua ali tem tem mapeado já, a gente tem puxado enquanto a gente está num momento um pouco mais tranquilo depois dessa loucura toda aqui de final de  
**Luiza Ronzani:** Vamos,  
**Andre Zandona:** M.  
**Luiza Ronzani:** eu puxo então,  
**Gabriel Mocelin:** ano.  
**Luiza Ronzani:** Marcelinha, eu fica eu, você e Dani para conversar sobre isso. Eh, tento puxar alguma coisa essa semana, tá bom?  
**Gabriel Mocelin:** combinado  
**Luiza Ronzani:** E o outro ponto que o Túlio tinha eh me passado para conseguir dar um pouco mais de sequência aí na na licença dele é daquela construção e continuação do plano de migração gradual das ferramentas, né, que eh acho que todo mundo já colocou a mão em nas ferramentas nois e quais são as outras as outras quebras. E aqui é realmente finalizar esse mapa pra gente conseguir ter uma uma noção um pouco mais prática de quais são os perfis que utilizam, os custos e aonde que a gente gostaria de atacar, tá? Então eu devo começar a reviver esse material aí essa semana.  
   
 

### 00:09:41

   
**Gabriel Mocelin:** Perfeito.  
**Eduardo Maçan:** Beleza.  
**Gabriel Mocelin:** Boa. Acho que é isso, gente. Não tem mais muita muitos pontos aqui, pelo menos do meu lado. Tranquilo.  
**Eduardo Maçan:** Tá, a gente eh a gente tá definindo ainda a, né, as prioridades e a estrutura que a gente vai ter eh nos diversos times para 2026 aqui para atacar a o nosso ongoing aqui do do negócio e as novas eh iniciativas prioritárias, né, da da empresa. Essas iniciativas prioritárias, uma delas que já sabemos que é uma revisão da da arquitetura eh geral das BUUS ali. Então, a gente tá a gente já tem isso acontecendo em seguros, que já começou no ano passado. A gente vai tá começando a discutir aqui, se estruturar para fazer isso, como é que a gente vai fazer isso agora em autos também. Então, o pessoal lá já tá tem um grupo de trabalho falando sobre uma nova, uma nova esteira com uma nova arquitetura, etc. E a gente deve chegar a home muito cedo. E por que que eu tô falando isso aqui? Porque uma boa parte dessas revisões dizem respeito também a revisar os MDOs e a, entendeu? E e no caso da da de seguros, o OGM, eh que a gente não gostaria de ter um nessa revisão escrever um novo um novo AGM dentro do portal de operações.  
   
 

### 00:11:25

   
**Eduardo Maçan:** Eh, e nem necessariamente migrar o AGM pro portal de operações. Integral, OK? Eu acho que isso era uma coisa que já tava no no roadmap lá, que eu já tinha pedido desde o ano passado que a gente entendesse como é que a gente poderia fazer, mesmo sendo stacks diferentes, né? O OGM é outra tecnologia bem bem diferente do que a gente tem no nos MDOs e tal. Como é que a gente faria para fazer um single signon dele com o portal de operações? Já tava lá endereçado com o arquiteto lá, com o principal lá. Eh, mas o que o que eu tô vendo acontecer é a gente vai ter uma enchurrada de de revisões de arquitetura e de eh sei lá, a gente vai ter em home, por exemplo, a gente tem um monte de aplicações que são eh independentes, que se integram com as coisas ali. Até desktop a gente tem, tipo, alguém pegou, fez uma aplicação em Python, gerava um executável e isso instala num computador de um consultor. Então assim, quando a gente for rever isso dentro desse das Bus, a gente vai precisar criar aplicações e colocar em algum lugar para substituir essa essas coisas. E o portal de operações vai ser o lugar onde onde a gente quer que isso aconteça.  
   
 

### 00:12:44

   
**Eduardo Maçan:** Então assim, eu eu tô vendo que eh a gente não tem ainda esse essa visibilidade, mas vai chegar meio que tudo de uma vez pra gente logo logo sobre essas evoluções de arquitetura das be e as consequências pros MDOs disso que que vai acontecer. Então, esperem meio que um tsunami de trabalho aqui, de apoio para para esses outros times. Eh, e aí a gente vai vendo como é que como é que a gente se adequa o que que a gente vai precisar de para para para poder entregar isso também. Então, tá tudo meio que em movimento no momento. Eu queria só compartilhar essa visibilidade aqui para vocês, tá?  
**Luiza Ronzani:** Esse essa ferramenta que você falou que é instalada no desktop em home é aquele  
**Eduardo Maçan:** Eu acho que  
**Luiza Ronzani:** analisador?  
**Eduardo Maçan:** é  
**Luiza Ronzani:** Esse daí ele vive há séculos e a gente nunca conseguiu tirar ele do ar e e integrar em algum  
**Eduardo Maçan:** Pois é.  
**Luiza Ronzani:** lugar.  
**Eduardo Maçan:** E aí a eh como a gente tá a gente não discutiu home ainda, a gente falou no final do ano muito sobre insurance que já tava começando o trabalho e sobre autos que a gente, né, queria eh priorizar para 2026. Eh, mas já que o ano é um ano em que a gente vai ter menos eh eh demanda ali, menos de crescimento, a gente vai olhar muito pro crescimento inercial que a gente já tem, né?  
   
 

### 00:14:18

   
**Eduardo Maçan:** e a gente vai olhar muito para dentro e habilitar a empresa e melhorar os nossos backends, melhorar nossa estrutura de dados e e de e de acompanhamento transacional até para poder implementar coisas mais automatizadas e usando IA. Então esse vai ser um o acho que o humor de 2026 vai est muito voltado nessa eh reconstrução interna. E aí eh pode parecer agora,  
**Luiza Ronzani:** Так.  
**Eduardo Maçan:** tá? a gente tá meio que num momento fizemos uma entrega e a gente agora precisa ver o que a gente  
**Luiza Ronzani:** M.  
**Eduardo Maçan:** vai fazer, mas esse ver o que a gente vai fazer vai chegar como uma onda pra gente. Então assim, vamos, eu acho estratégico que a gente aproveite agora esse momento pra gente estruturar o que a gente quer fazer e e para e pra gente inclusive aproveitar e e fazer esses últimos arremates dessa dessa primeira entrega, porque depois a gente vai ter um roadmap todo para se adequar. É, esse analisador é um, eu nem lembrava o nome dele, eu só lembrava que que eu tinha visto várias aplicações e essa foi a que mais me chamou atenção, porque caramba, eh, eu, eu sei lá, eu acho que eu fiz umas brincadeiras dessas em 15 anos atrás de fazer um programinha em Python, geral executável.  
   
 

### 00:15:38

   
**Eduardo Maçan:** Nem sei se como se esse tipo de coisa ainda é suportado e a gente ainda  
**Gabriel Mocelin:** É o minutador de home.  
**Eduardo Maçan:** usa.  
**Luiza Ronzani:** É homem,  
**Gabriel Mocelin:** É isso aí mesmo.  
**Luiza Ronzani:** é só é só a  
**Eduardo Maçan:** Então  
**Gabriel Mocelin:** É,  
**Luiza Ronzani:** gambiarra.  
**Gabriel Mocelin:** tem muita coisa que foi feita por pela extinta área de producto hacking na época,  
**Eduardo Maçan:** é  
**Gabriel Mocelin:** eh, e que era resolve rápido e faz o produto rodar.  
**Eduardo Maçan:** e depois a gente faz aí.  
**Gabriel Mocelin:** É. E depois a gente vê o que faz. E daí?  
**Eduardo Maçan:** A gente nunca  
**Gabriel Mocelin:** Aí já é exato.  
**Eduardo Maçan:** viu.  
**Gabriel Mocelin:** Então o home tem bastante disso, desses puxadinhos.  
**Eduardo Maçan:** Então eu, apesar da gente não ter tido nenhuma conversa estruturada sobre home ainda, eu acho que isso vai acontecer provavelmente num tempo posterior ao que vai acontecer em alto, que já tá andando. E e nessa revisão de insurance, eh eles vão precisar de uma aplicação nova para qual que qual que é a ideia em seguros? A ideia em seguros é a gente ser mais online. Hoje toda a o ciclo de vendas depende de um consultor cutucando o processo para ele andar, né?  
   
 

### 00:16:42

   
**Eduardo Maçan:** E a gente quer ter aumentar a fatia de de autoserviço do do cliente lá. Nesse cenário de autoserviço, a gente não precisa de uma estrutura como a gente tem hoje lá do OGM, que é para um para um humano operar. A gente vai precisar de um de um admin mais básico em que alguém para resolver um corner case precisa editar alguma coisa, tal, tal tá tal. Isso eh para mim faz todo sentido ser construído mais simples e tal, como interface dentro do do portal de operações pro profissional de seguros, né? Mas entendem a diferença ali de mentalidade, né? E de um ã um CRM próprio para um admin, né? Para para uma coisa em que você vai e conserta alguma coisa que saiu ali do do caminho correto e ficou travado, né? Então eles vão precisar construir isso e isso eu acho que vai ser provavelmente já no no primeiro trimestre. Então, a gente chegou a a colocar na essa dependência, né, na quando a gente fez o planejamento ali de das diversas BU. Então, o Igor, eu, a gente tava eh ciente disso tudo, mas a gente ainda não desdobrou aqui para para vocês, creio eu. Então, acho importante ter esse contexto. É, da minha parte acho que é que é isso, mas pelo jeito, então, foi tudo bem. O o Zandonaná comentou ali que não no news is good news, né?  
   
 

### A transcrição foi encerrada após 00:19:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr